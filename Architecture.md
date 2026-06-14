# 🏗 Architecture of Ultra Telegram Framework (UTF)

The Ultra Telegram Framework is built on the core principle of **Separation of Concerns**. Its primary goal is to completely decouple the bot's business logic from the underlying network environment, allowing the exact same code to run on Node.js, Google Apps Script, Cloudflare Workers, Deno, and Bun.

---

## 📐 High-Level Overview

```mermaid
graph TB
    subgraph "Network Layer (Adapters)"
        A1["NodeApiClient<br/><i>native fetch + Webhook Reply</i>"]
        A2["GasApiClient<br/><i>UrlFetchApp</i>"]
        A3["WebApiClient<br/><i>Web Fetch API</i>"]
    end
    
    subgraph "Engine Layer"
        B["TelegramBot<br/><i>extends Composer</i>"]
    end

    subgraph "Abstraction Layer"
        C["Context (ctx)<br/><i>Update Hydration</i>"]
    end
    
    subgraph "Routing Layer"
        D["Composer<br/><i>.command() .on() .action()</i>"]
    end
    
    subgraph "Feature Layer"
        E1["Stage + WizardScene"]
        E2["InlineMenu"]
        E3["Session + Storage"]
    end

    A1 & A2 & A3 --> B
    B --> C
    C --> D
    D --> E1 & E2 & E3
```

---

## 🧱 The Five Architectural Layers

### Layer 1: Network (Adapters)

Unlike traditional frameworks that hardcode HTTP requests using `axios`, `node-fetch`, or Node's `http` module, UTF delegates **all** communication with the Telegram API to **Client Adapters**.

Every adapter extends `BaseTelegramClient`, an abstract class that defines a single contract:

```typescript
abstract class BaseTelegramClient {
  protected readonly baseUrl: string; // https://api.telegram.org/bot<TOKEN>

  abstract callApi<T>(method: string, payload?: Record<string, unknown>): Promise<T>;

  get raw(): TelegramBotApi; // Dynamic Proxy for type-safe method dispatch
}
```

The `raw` property returns a `Proxy` object that dynamically intercepts method calls (e.g., `client.raw.sendMessage(...)`) and routes them to the underlying `callApi` transport. This provides full type-safe access to every Telegram Bot API method without manually writing wrapper functions.

#### Adapter Implementations

| Adapter | Runtime | Transport | Special Features |
| :--- | :--- | :--- | :--- |
| **`NodeApiClient`** | Node.js 18+ | Native `fetch` | **Webhook Reply optimization** — can intercept the first API call and return it directly as the HTTP response body, saving a round-trip. Automatic `Blob`/`Buffer` detection for file uploads via `FormData`. |
| **`GasApiClient`** | Google Apps Script | `UrlFetchApp` | Uses Google's synchronous HTTP client. Detects `GoogleAppsScript.Base.Blob` objects for native GAS file uploads. Automatically fetches `BOT_TOKEN` from `PropertiesService`. `muteHttpExceptions: true` for controlled error handling. |
| **`WebApiClient`** | Cloudflare Workers, Deno, Bun, Vercel Edge | Standard Web `fetch` | Universal adapter using the Web Fetch API. Automatic `Blob`/`Buffer` → `FormData` conversion for multipart file uploads. |

#### File Upload Detection

All three adapters share a common pattern: a recursive `extractFiles()` function that traverses the payload, detects binary objects (`Blob`, `Buffer`, GAS Blob), replaces them with `attach://<name>` references, and automatically constructs a `FormData` multipart request when files are found. For JSON-only payloads, a standard `application/json` POST is used.

---

### Layer 2: Engine (`TelegramBot`)

The `TelegramBot<C>` class is the central orchestrator. It extends `Composer<C>`, which means it is both the bot instance **and** a fully-featured middleware router.

```typescript
class TelegramBot<C extends Context = Context> extends Composer<C> {
  constructor(private readonly client: BaseTelegramClient) { ... }

  async handleUpdate(update: Update): Promise<void>;  // Webhook mode
  async launch(options?): Promise<void>;               // Long Polling mode
  
  // + 100+ Telegram Bot API methods (sendMessage, sendPhoto, etc.)
}
```

**Key responsibilities:**

| Capability | Method | Description |
| :--- | :--- | :--- |
| **Webhook Processing** | `handleUpdate(update)` | Creates a `Context` from the raw JSON, then dispatches it through the middleware chain. |
| **Long Polling** | `launch(options?)` | Starts a continuous `getUpdates` loop, processing updates sequentially. |
| **Context Hydration** | Internal | Creates a base `Context` instance and casts it to your custom type `C`. Custom fields are populated by middleware (sessions, DB connections, etc.). |
| **Direct API Access** | `bot.sendMessage(...)`, etc. | 100+ typed wrapper methods that delegate to the adapter's `callApi`. |

---

### Layer 3: Abstraction (`Context`)

The `Context` object wraps the raw Telegram `Update` and provides a developer-friendly interface. It automatically resolves `chat_id`, `message_id`, and `user_id` from any update type.

```typescript
class Context {
  readonly update: Update;
  readonly message?: MaybeInaccessibleMessage;
  readonly callbackQuery?: CallbackQuery;
  readonly api: TelegramBotApi;

  // Smart getters
  get chatId(): number | undefined;
  get from(): User | undefined;
  get senderId(): number | undefined;
  get text(): string | undefined;      // message text OR media caption
  get payload(): string;               // command arguments ("/start ref" → "ref")
  get isMessageAccessible(): boolean;

  // 40+ helper methods
  reply(text: string, options?): Promise<Message>;
  editMessage(text: string, options?): Promise<Message | boolean>;
  deleteMessage(): Promise<boolean>;
  answerCbQuery(params?: string | object): Promise<boolean>;
  replyWithDraft(draftId: number, options?): Promise<boolean>;
  // ... and many more
}
```

**Unified message resolution:** The constructor automatically searches for the message across all update types:

```typescript
this.message =
  update.message ||
  update.edited_message ||
  update.channel_post ||
  update.edited_channel_post ||
  update.callback_query?.message ||
  update.business_message ||
  update.edited_business_message ||
  update.guest_message;
```

This means `ctx.reply()` works identically whether the trigger was a direct message, a channel post, a business message, or a callback query.

---

### Layer 4: Routing & Middleware (`Composer`)

The `Composer` class implements the **"onion" middleware pattern** (inspired by Koa):

```typescript
class Composer<C extends Context> {
  use(...middlewares): this;           // Universal handler / mount modules
  command(name, ...handlers): this;    // /command matching (strips @bot_username)
  action(pattern, ...handlers): this;  // callback_data matching (string | RegExp)
  on(filter, ...handlers): this;       // Type-safe update filtering with narrowing
  catch(handler): this;                // Global error handler

  static compose(middlewares): Middleware;  // Chain composition engine
  middleware(): Middleware;                 // Returns the composed chain with error handling
}
```

**Type Narrowing:** The `.on()` method uses advanced TypeScript generics (`NarrowedContext<C, F>`) to automatically narrow the context type based on the filter. When you write `bot.on('photo', handler)`, TypeScript guarantees that `ctx.message.photo` is `PhotoSize[]` — no manual type assertions needed.

**Composition Engine:** `Composer.compose()` implements the classic recursive dispatch pattern:
1. Start with middleware at index 0.
2. When `next()` is called, dispatch to index 1, and so on.
3. Multiple `next()` calls in the same middleware throw an error.
4. After the last middleware, the final `next()` propagates to the parent chain.

---

### Layer 5: Features (Scenes, Menus, Sessions)

#### 🎭 State Machine (Scenes)

Multi-step conversational flows are managed by three components:

| Component | Role |
| :--- | :--- |
| **`Stage`** | A middleware router that checks `session.__scene.name`. If a scene is active, routes the update to it; otherwise, passes to normal bot handlers. |
| **`SceneManager`** (`ctx.scene`) | Injected into context by Stage. Provides `enter()`, `leave()`, `next()`, `selectStep()`, and temporary `state` storage. |
| **`WizardScene`** | Extends `Composer`. Defines a linear sequence of step handlers. Also supports its own `.command()` and `.action()` handlers that take priority over steps. |

**Scene state lifecycle:**
```
ctx.scene.enter('name') → session.__scene = { name, step: 0, state: {} }
ctx.scene.next()        → session.__scene.step++
ctx.scene.leave()       → delete session.__scene
```

#### 🔘 Declarative UI (Inline Menus)

`InlineMenu` reimagines inline keyboards with a **page-based system**:

| Concept | Description |
| :--- | :--- |
| **Pages** | UI states defined as `{ text, keyboard }` render functions. |
| **Actions** | Button handlers registered via `.action()` (inherited from `Composer`). |
| **Navigation** | `InlineKeyboard.menu(text, menuId, pageId)` generates `callback_data` in the format `menu:<menuId>:<pageId>`. The menu middleware intercepts this and auto-navigates. |
| **Back Buttons** | Setting `{ back: 'parentPage' }` in page options automatically appends a "⬅️ Back" button. |
| **Smart Rendering** | `ctx.menu.setPage(id)` detects context: from a button press → `editMessage()` + `answerCbQuery()`; from a command → `ctx.reply()`. |

#### 💾 Persistence (Sessions)

Sessions load/save state per update using the `session()` middleware. Four built-in storage adapters:

| Storage | Persistence | Speed | Environment |
| :--- | :--- | :--- | :--- |
| `MemoryStorage` | ❌ Volatile (RAM) | ⚡ Fastest | Node.js, Edge |
| `PropertiesStorage` | ✅ Persistent | 🐢 Slow | GAS |
| `CacheStorage` | ⚠️ Volatile (6h TTL) | ⚡ Fast | GAS |
| `GasHybridStorage` | ✅ Persistent + Fast | ⚡ Fast reads | GAS |

`GasHybridStorage` reads from `CacheService` first (fast), falls back to `PropertiesService` (reliable), and writes to **both** simultaneously.

---

## 🔄 The Update Lifecycle

```mermaid
sequenceDiagram
    participant T as Telegram
    participant A as Adapter
    participant B as TelegramBot
    participant C as Context
    participant MW as Middleware Chain
    participant H as Handler

    T->>A: JSON Update (Polling or Webhook)
    A->>B: handleUpdate(update)
    B->>C: new Context(update, api)
    B->>MW: dispatch(ctx)
    
    Note over MW: 1. Error Boundary (bot.catch)
    Note over MW: 2. Session Load
    Note over MW: 3. Stage (Scene Check)
    
    alt Scene Active
        MW->>H: WizardScene Step Handler
    else No Scene
        MW->>H: Command / Filter / Action Handler
    end
    
    H->>C: ctx.reply("Hello!")
    C->>A: callApi("sendMessage", payload)
    A->>T: HTTP POST → api.telegram.org
    
    Note over MW: 4. Session Save
    Note over MW: 5. Error Boundary (after next)
```

### Step-by-Step Breakdown

1. **Ingestion:** The adapter receives an update — either from `getUpdates` (polling) or an HTTP POST (webhook).
2. **Context Creation:** `TelegramBot.handleUpdate()` creates a `Context` instance, mapping the raw update to `message`, `callbackQuery`, and `api`.
3. **Middleware Dispatch:** The composed middleware chain fires. Typically:
   - Error boundary (`bot.catch()`) wraps everything.
   - Session middleware loads `ctx.session` from storage.
   - `Stage` checks if the user is in an active scene.
4. **Handler Execution:** The matching handler (command, text filter, callback action, or wizard step) runs.
5. **API Response:** The handler calls `ctx.reply()` or similar, which delegates to the adapter's `callApi()`. The adapter formats the request (JSON or FormData) and sends it to Telegram.
6. **Cleanup:** Session middleware saves the modified session back to storage. The error boundary catches any thrown errors.

---

📁 Project Structure

```
bin/
└── utf-build.js           # CLI tool for bundling and GAS deployment
src/
├── core/
│   ├── context/           # Context class hierarchy
│   │   ├── base-context.ts    # Core getters (from, text)
│   │   ├── reply-context.ts   # All reply/edit methods & payload
│   │   ├── channel-context.ts # Channel-specific helper sub-context
│   │   ├── group-context.ts   # Group-specific helper sub-context
│   │   ├── game-context.ts    # Game-specific helper sub-context
│   │   └── index.ts           # Main Context class & ESM entry
│   ├── base-api.ts        # Abstract BaseTelegramClient + Proxy API
│   ├── bot.ts             # TelegramBot class (100+ API methods)
│   ├── composer.ts        # Middleware engine, routing, type narrowing
│   ├── keyboard.ts        # InlineKeyboard + ReplyKeyboard builders
│   └── menu.ts            # InlineMenu + InlineMenuManager
├── adapters/
│   ├── node.ts            # NodeApiClient (fetch + webhook reply)
│   ├── gas.ts             # GasApiClient (UrlFetchApp)
│   └── web.ts             # WebApiClient (Web Fetch API)
├── scenes/
│   ├── wizard.ts          # WizardScene (step-by-step flows)
│   ├── stage.ts           # Stage (scene router middleware)
│   └── scene-manager.ts   # SceneManager (ctx.scene API)
├── session/
│   ├── index.ts           # session() middleware + MemoryStorage
│   ├── gas-cache-storage.ts      # CacheStorage (GAS CacheService)
│   ├── gas-storage.ts            # PropertiesStorage (GAS Properties)
│   ├── gas-hybrid-storage.ts     # GasHybridStorage (Cache + Properties)
│   └── memory-storage.ts         # MemoryStorage (In-memory Map)
├── types/
│   └── telegram.ts        # Complete Bot API 10.1 type definitions
└── index.ts               # Public API exports
```

---

## 🎯 Design Principles

1. **Adapter Pattern** — The network layer is fully abstracted. Swapping `NodeApiClient` for `GasApiClient` requires zero changes to business logic.
2. **Composition over Inheritance** — Context is extended via middleware hydration, not class inheritance. `Composer` instances act as mountable sub-routers.
3. **Batteries Included** — Scenes, sessions, menus, keyboards, and error handling are part of the core. No external plugins needed.
4. **Type Safety First** — Every Telegram API type, method parameter, and return value is fully typed. The `NarrowedContext` system provides compile-time guarantees about available fields.
5. **Zero Dependencies** — The framework has no runtime dependencies. Only dev dependencies (TypeScript, esbuild, typedoc) are needed.