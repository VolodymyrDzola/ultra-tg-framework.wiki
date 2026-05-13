# 🧠 Core — The Engine

The **Core** layer is the foundation of the Ultra Telegram Framework (UTF). It contains the classes that handle every stage of processing a Telegram update: receiving the raw JSON, wrapping it in a developer-friendly object, routing it through middleware, and sending API responses.

---

## 🤖 `TelegramBot` — The Entry Point

The `TelegramBot` class is the central orchestrator. It extends `Composer`, which means it is both the bot instance *and* a fully-featured middleware router.

### Key Responsibilities

| Capability | Description |
| :--- | :--- |
| **Long Polling** | `bot.launch()` starts a continuous loop that fetches updates from Telegram. Best for local dev. |
| **Webhook Handling** | `bot.handleUpdate(update)` processes a single update received via an HTTP POST request. |
| **Adapter Agnostic** | Accepts any `BaseTelegramClient` adapter (`NodeApiClient`, `GasApiClient`, `WebApiClient`). |
| **Generics Support** | `TelegramBot<MyContext>` allows you to define a fully custom, type-safe context. |
| **Full API Coverage** | 100+ typed wrapper methods for every Telegram Bot API method (`sendMessage`, `sendPhoto`, `setWebhook`, etc.). |

### Initialization

```typescript
import { TelegramBot, NodeApiClient } from 'ultra-telegram-framework';

const client = new NodeApiClient('YOUR_BOT_TOKEN');
const bot = new TelegramBot(client);
```

### Custom Context (Generics)

UTF uses a **hydration** approach for extending the context. Instead of creating a custom class, you define an interface and populate its fields via middleware:

```typescript
interface MyContext extends Context {
  db: Database;
  session: { step: number };
}

const bot = new TelegramBot<MyContext>(client);

// Hydration middleware
bot.use(async (ctx, next) => {
  ctx.db = new Database();
  ctx.session = { step: 0 };
  await next();
});
```

Under the hood, `handleUpdate()` creates a base `Context` instance and casts it to your generic type `C`. Your middleware then "hydrates" it by assigning the extra fields.

---

## ⌨️ Keyboards

UTF ships with fluent builders for creating Telegram keyboards without dealing with raw JSON.

### `InlineKeyboard` (Buttons Under Messages)

```typescript
import { InlineKeyboard } from 'ultra-telegram-framework';

const keyboard = new InlineKeyboard()
  .text('👍 Like', 'like_callback')
  .text('👎 Dislike', 'dislike_callback')
  .row()
  .url('🌐 Website', 'https://example.com')
  .row()
  .webApp('📱 Open App', 'https://app.example.com');

await ctx.reply('Rate this bot:', { reply_markup: keyboard });
```

**Available Methods:** `.text()`, `.url()`, `.webApp()`, `.loginUrl()`, `.switchInlineQuery()`, `.switchInlineCurrentChat()`, `.switchInlineChosenChat()`, `.copyText()`, `.game()`, `.pay()`, `.menu()`.

**Styling:** `.customEmoji(emojiId)` adds a custom emoji icon. `.style('danger' | 'success' | 'primary')` sets the button color.

### `ReplyKeyboard` (Buttons Replacing the Phone Keyboard)

```typescript
import { ReplyKeyboard } from 'ultra-telegram-framework';

const keyboard = new ReplyKeyboard()
  .text('📞 Share Contact').requestContact('📱 Phone')
  .row()
  .requestLocation('📍 Send Location')
  .resized()        // Fit keyboard to content
  .oneTime()         // Hide after first press
  .placeholder('Choose an option...');

await ctx.reply('What would you like to share?', { reply_markup: keyboard });
```

**Static Helpers:** `ReplyKeyboard.remove()` removes the keyboard. `ReplyKeyboard.forceReply()` forces a reply from the user.

---

## 📡 `BaseTelegramClient` — The Transport Layer

At the lowest level, `BaseTelegramClient` is an abstract class that defines the contract for making HTTP requests to the Telegram API. Each adapter implements the `callApi<T>(method, payload)` method according to its environment.

```typescript
abstract class BaseTelegramClient {
  protected readonly baseUrl: string; // https://api.telegram.org/bot<TOKEN>

  abstract callApi<T>(method: string, payload?: Record<string, unknown>): Promise<T>;

  get raw(): TelegramBotApi; // Dynamic Proxy for type-safe method dispatch
}
```

The `raw` property returns a `Proxy` object that dynamically dispatches any method call (e.g., `client.raw.sendMessage(...)`) to the underlying `callApi` transport. This means you have full, type-safe access to every Telegram Bot API method without writing manual wrappers.

### Adapter Comparison

| Adapter | Runtime | Transport | Special Features |
| :--- | :--- | :--- | :--- |
| **`NodeApiClient`** | Node.js 18+ | Native `fetch` | **Webhook Reply** — intercepts the first API call and returns it directly as the HTTP response body, saving a round-trip. Detects `Blob`/`Buffer` for file uploads. |
| **`GasApiClient`** | Google Apps Script | `UrlFetchApp` | Uses Google's synchronous HTTP client. Detects `GoogleAppsScript.Base.Blob` for native GAS file uploads. Automatically fetches `BOT_TOKEN` from `PropertiesService`. |
| **`WebApiClient`** | Cloudflare, Deno, Bun, Vercel | Web `fetch` | Universal adapter. Automatic `Blob`/`Buffer` → `FormData` conversion. |

All adapters share a recursive `extractFiles()` pattern: they traverse the payload, detect binary objects, replace them with `attach://<name>` references, and construct `FormData` multipart requests automatically.

---

## 🔄 The Update Lifecycle

```mermaid
graph LR
    A[Telegram] -->|JSON Update| B[Adapter]
    B --> C[TelegramBot.handleUpdate]
    C --> D[Context Created]
    D --> E[Middleware Chain]
    E --> F{Scene Active?}
    F -->|Yes| G[SceneManager → WizardScene Step]
    F -->|No| H[Command / Filter Handler]
    G --> I[ctx.reply / ctx.api.*]
    H --> I
    I --> B
```

1. **Ingestion:** The adapter receives a JSON update from Telegram (via Polling or Webhook).
2. **Context Creation:** `TelegramBot` creates a `Context` instance, populating `message`, `callbackQuery`, `api`, etc.
3. **Middleware Execution:** The update flows through all registered middleware (session loading, auth checks, logging).
4. **Routing:** The `Composer` matches the update against registered filters (`.command()`, `.on()`, `.action()`).
5. **Scene Interception:** If the user is inside a `WizardScene`, the `Stage` intercepts the update and routes it to the current step.
6. **Response:** The handler calls `ctx.reply()` or `ctx.api.*`, which delegates to the adapter for the actual HTTP request.

---

*For a detailed reference of all `Context` methods, see the [Context](https://github.com/VolodymyrDzola/ultra-telegram-framework/wiki/Context) page.*