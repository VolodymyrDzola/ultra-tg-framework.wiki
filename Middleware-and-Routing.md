# ⛓️ Middleware & Routing

The **Middleware** pattern is the backbone of the Ultra Telegram Framework (UTF). If you have experience with Express.js, Koa, or grammY, you will feel right at home.

The `Composer` class (which `TelegramBot` extends) organizes all update processing as a chain of functions. Each function can inspect the update, modify the context, handle the update, or pass control to the next handler.

---

## 🧐 What is Middleware?

A middleware is a function with two arguments:
1. **`ctx`** (`Context`) — The object containing the update data and API helpers.
2. **`next`** (`NextFunction`) — An async function that, when called, passes execution to the **next** middleware in the chain.

```typescript
bot.use(async (ctx, next) => {
  console.log('1. Before processing');
  
  await next(); // Pass control downstream
  
  console.log('4. After processing');
});

bot.use(async (ctx) => {
  console.log('2. Processing...');
  await ctx.reply('Hello!');
  console.log('3. Reply sent!');
});
```

**Console output:**
```text
1. Before processing
2. Processing...
3. Reply sent!
4. After processing
```

---

## 🧅 The "Onion" Model

Because `next()` returns a `Promise`, middleware executes in an "onion" (or "stack") pattern:
- Code **before** `await next()` runs on the way **in** (top → bottom).
- Code **after** `await next()` runs on the way **out** (bottom → top).

```mermaid
sequenceDiagram
    participant U as Update
    participant M1 as Middleware 1 (e.g. Timer)
    participant M2 as Middleware 2 (e.g. Auth)
    participant H as Command Handler

    U->>M1: Incoming Update
    Note over M1: 1. Before processing
    M1->>M2: await next()
    Note over M2: 2. Auth Check
    M2->>H: await next()
    Note over H: 3. ctx.reply()
    H-->>M2: returns
    Note over M2: 4. Post-auth logic
    M2-->>M1: returns
    Note over M1: 5. Calculate time
    M1-->>U: Finish
```

This is incredibly powerful for cross-cutting concerns like **response time logging**:

```typescript
bot.use(async (ctx, next) => {
  const start = Date.now();
  
  await next(); // Wait for all downstream handlers to finish
  
  const ms = Date.now() - start;
  console.log(`Update ${ctx.update.update_id} processed in ${ms}ms`);
});
```

### 🛑 Stopping the Chain

If you **do not** call `await next()`, downstream middleware will **never** execute. This is the foundation for authorization guards, rate limiters, and filters:

```typescript
// Block all updates from bots
bot.use(async (ctx, next) => {
  if (ctx.from?.is_bot) {
    return; // Chain stops here — no next() called
  }
  await next(); // Proceed for human users
});
```

---

## 🔀 Routing Methods

While `bot.use()` catches **every** update, you usually want to execute code only for specific events. The `Composer` provides built-in routing methods for this purpose.

### `.use(...handlers)` — Universal Handler

Catches **every** update, regardless of type. This is the foundation for middleware, session loading, logging, and global error handling.

```typescript
bot.use(async (ctx, next) => {
  console.log(`Update received: ${ctx.update.update_id}`);
  await next(); // Pass to the next handler
});
```

You can also mount entire `Composer` modules:

```typescript
import { adminRouter } from './admin';
bot.use(adminRouter); // All handlers inside adminRouter become part of the bot
```

---

### `.command(name, ...handlers)` — Command Handler

Reacts to messages starting with `/`. Automatically strips `@bot_username` in group chats (e.g., `/start@MyBot` → matches `'start'`).

```typescript
// Single command
bot.command('start', async (ctx) => {
  await ctx.reply(`Welcome! Your deep link payload: "${ctx.payload}"`);
});

// Multiple commands → same handler
bot.command(['help', 'info', 'about'], async (ctx) => {
  await ctx.reply('Here is some information about this bot...');
});
```

> [!TIP]
> Use `ctx.payload` to access everything after the command name. For `/start ref_123`, `ctx.payload` returns `"ref_123"`.

---

### `.match(pattern, ...handlers)` — Text Match Handler

Reacts to incoming text messages that match a specific string or `RegExp` pattern. This is perfect for building conversational bots, handling specific keywords, or validating user input (like emails or numbers).

```typescript
// Exact string match
bot.match('Hello', async (ctx) => {
  await ctx.reply('Hi there! 👋');
});

// RegExp match — great for validation or complex patterns
bot.match(/^[a-zA-Z0-9_.+-]+@[a-zA-Z0-9-]+\.[a-zA-Z0-9-.]+$/, async (ctx) => {
  await ctx.reply('Thank you for providing a valid email address!');
});

// Array of strings and RegExps
bot.match(['Yes', 'Yep', /^ОК/i], async (ctx) => {
  await ctx.reply('Confirmed! ✅');
});
```

---

### `.action(pattern, ...handlers)` — Callback Query Handler

Reacts to inline keyboard button presses by matching `callback_data`. Accepts exact strings or `RegExp` patterns.

```typescript
// Exact match
bot.action('accept_terms', async (ctx) => {
  await ctx.answerCbQuery('Terms accepted! ✅');
  await ctx.editMessage('Thank you for accepting the terms.');
});

// RegExp match — extract dynamic data
bot.action(/^product_(\d+)$/, async (ctx) => {
  const match = ctx.callbackQuery?.data?.match(/^product_(\d+)$/);
  const productId = match?.[1];
  await ctx.answerCbQuery(`Selected product #${productId}`);
});

// Match any callback that starts with "page_"
bot.action(/^page_/, async (ctx) => {
  const page = ctx.callbackQuery?.data;
  await ctx.answerCbQuery(`Navigating to ${page}`);
});
```

---

### `.on(filter, ...handlers)` — Type-Safe Update Filter

The most powerful routing method. Filters updates by their type, message content, or entity presence. UTF provides strict TypeScript autocompletion and **automatic context narrowing**.

```typescript
// Text messages — ctx.message is guaranteed to have .text
bot.on('text', async (ctx) => {
  await ctx.reply(`You said: ${ctx.text}`);
});

// Photos — ctx.message is guaranteed to have .photo
bot.on('photo', async (ctx) => {
  await ctx.reply('Nice photo!');
});

// Callback queries — ctx.callbackQuery is guaranteed to exist
bot.on('callback_query', async (ctx) => {
  await ctx.answerCbQuery('Received!');
});

// Multiple filters at once
bot.on(['photo', 'video', 'document'], async (ctx) => {
  await ctx.reply('Thanks for the file!');
});
```

#### Available Filters

| Category | Filters |
| :--- | :--- |
| **Update Types** | `message`, `edited_message`, `channel_post`, `edited_channel_post`, `callback_query`, `business_connection`, `business_message`, `edited_business_message`, `deleted_business_messages`, `message_reaction`, `message_reaction_count`, `chat_boost`, `removed_chat_boost`, `guest_message` |
| **Message Fields** | `text`, `photo`, `document`, `audio`, `video`, `voice`, `animation`, `sticker`, `contact`, `location`, `live_photo` |
| **Entity Types** | `command`, `bot_command`, `hashtag`, `url`, `mention`, `email`, `phone_number` |

#### Type Narrowing

When you use `.on('photo', ...)`, UTF's `NarrowedContext` type guarantees that `ctx.message.photo` is a `PhotoSize[]` — no more manual `if` checks or type assertions:

```typescript
// ❌ Without Composer — manual and unsafe
bot.use(async (ctx) => {
  if (ctx.update.message && 'photo' in ctx.update.message) {
    const photo = ctx.update.message.photo; // No type safety
  }
});

// ✅ With Composer — automatic narrowing
bot.on('photo', async (ctx) => {
  // TypeScript KNOWS ctx.message.photo exists and is PhotoSize[]
  const bestPhoto = ctx.message.photo[ctx.message.photo.length - 1];
  console.log(`Photo size: ${bestPhoto.width}x${bestPhoto.height}`);
});
```

---

## 🧬 Context Hydration (Injecting Data)

Middleware is the perfect place to inject custom data into the context for downstream handlers. Because UTF is strictly typed, extend the `Context` interface first:

```typescript
import { Context, TelegramBot, NodeApiClient } from 'ultra-telegram-framework';

// 1. Define your custom context
interface MyContext extends Context {
  user: { id: number; role: string };
}

const bot = new TelegramBot<MyContext>(new NodeApiClient('TOKEN'));

// 2. Hydration middleware — populates ctx.user
bot.use(async (ctx, next) => {
  const userId = ctx.from?.id;
  if (userId) {
    // Simulate a database lookup
    ctx.user = { id: userId, role: 'admin' };
  }
  await next();
});

// 3. Use the injected data downstream
bot.command('admin', async (ctx) => {
  if (ctx.user?.role === 'admin') {
    await ctx.reply('Welcome to the admin panel!');
  } else {
    await ctx.reply('Access denied.');
  }
});
```

---

## 🧩 Modular Architecture (Sub-Routers)

As your bot grows, you should split logic into independent modules. Each module is a standalone `Composer` instance with its own handlers.

### Example Structure

```
src/
├── index.ts          # Main entry, mounts all modules
├── modules/
│   ├── admin.ts      # Admin commands
│   ├── shop.ts       # Shopping features
│   └── support.ts    # Support ticket handlers
```

**`modules/admin.ts`**
```typescript
import { Composer } from 'ultra-telegram-framework';

export const adminModule = new Composer();

adminModule.command('ban', async (ctx) => {
  await ctx.reply('User banned.');
});

adminModule.command('stats', async (ctx) => {
  await ctx.reply('Active users: 1,234');
});
```

**`modules/shop.ts`**
```typescript
import { Composer } from 'ultra-telegram-framework';

export const shopModule = new Composer();

shopModule.command('catalog', async (ctx) => {
  await ctx.reply('Here is our product catalog...');
});

shopModule.action(/^buy_/, async (ctx) => {
  await ctx.answerCbQuery('Added to cart!');
});
```

**`index.ts`**
```typescript
import { TelegramBot, NodeApiClient } from 'ultra-telegram-framework';
import { adminModule } from './modules/admin';
import { shopModule } from './modules/shop';

const bot = new TelegramBot(new NodeApiClient('TOKEN'));

// Mount all modules
bot.use(adminModule);
bot.use(shopModule);

// Global fallback
bot.on('text', async (ctx) => {
  await ctx.reply('I don\'t understand. Try /help.');
});

bot.launch();
```

---

## 🛡️ Error Handling in Middleware

UTF provides two ways to handle errors:

### 1. The `bot.catch()` Method (Recommended)

Register a global error handler that catches any error thrown in the middleware chain:

```typescript
bot.catch(async (err, ctx) => {
  console.error(`Error on update ${ctx.update.update_id}:`, err);
  try {
    await ctx.reply('Something went wrong. Please try again.');
  } catch { }
});
```

### 2. Manual `try/catch` in Middleware

For more granular control, wrap `next()` in a try/catch block:

```typescript
bot.use(async (ctx, next) => {
  try {
    await next();
  } catch (error) {
    console.error('Global error:', error);
    await ctx.reply('Oops! An error occurred.');
  }
});
```

*For a deeper dive into error handling strategies, see the [[Error Handling|Error-Handling]] guide.*

---

## ⚙️ Under the Hood: `Composer.compose()`

The static `Composer.compose(middlewares)` method is the engine that chains multiple middleware functions into a single executable pipeline. It implements the classic "onion" dispatch pattern:

1. Starts with middleware at index 0.
2. When `next()` is called, dispatches to middleware at index 1, and so on.
3. If `next()` is called multiple times within the same middleware, an error is thrown.
4. After the last middleware, the final `next()` propagates up to the parent chain.

This is an internal implementation detail, but understanding it helps when debugging complex middleware chains.