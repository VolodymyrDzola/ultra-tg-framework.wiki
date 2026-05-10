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

## 🔀 Routing & Filtering

While `bot.use()` catches **every** update, you usually want to execute code only for specific events. UTF's `Composer` provides built-in routing methods.

### `.command(name, ...handlers)`

Matches messages starting with `/`. Supports single commands and arrays. Automatically strips `@bot_username` in group chats.

```typescript
bot.command('start', async (ctx) => {
  await ctx.reply(`Welcome! Your payload: ${ctx.payload}`);
});

// Multiple commands → same handler
bot.command(['help', 'info'], async (ctx) => {
  await ctx.reply('Here is some help...');
});
```

### `.action(pattern, ...handlers)`

Matches `callback_data` from inline keyboard buttons. Accepts exact strings or RegExp patterns.

```typescript
// Exact match
bot.action('accept_terms', async (ctx) => {
  await ctx.answerCbQuery('Terms accepted!');
});

// RegExp match — extract dynamic data
bot.action(/^product_(\d+)$/, async (ctx) => {
  const productId = ctx.callbackQuery?.data?.match(/^product_(\d+)$/)?.[1];
  await ctx.reply(`You selected product #${productId}`);
});
```

### `.on(filter, ...handlers)`

Filters updates by type, message content, or entity presence. UTF provides strict TypeScript autocompletion via the `UpdateFilter` type, and the context is automatically **narrowed** to guarantee the existence of specific fields.

```typescript
// Text messages only — ctx.message.text is guaranteed to be string
bot.on('text', async (ctx) => {
  await ctx.reply(`You said: ${ctx.text}`);
});

// Photo messages only — ctx.message.photo is guaranteed to be PhotoSize[]
bot.on('photo', async (ctx) => {
  await ctx.reply('Nice picture!');
});

// Callback queries only — ctx.callbackQuery is guaranteed to exist
bot.on('callback_query', async (ctx) => {
  await ctx.answerCbQuery('Received!');
});

// Multiple filters
bot.on(['photo', 'video', 'document'], async (ctx) => {
  await ctx.reply('Thanks for the file!');
});
```

**Available Filters:**

| Category | Values |
| :--- | :--- |
| **Update Types** | `message`, `edited_message`, `channel_post`, `edited_channel_post`, `callback_query`, `business_connection`, `business_message`, `edited_business_message`, `deleted_business_messages`, `message_reaction`, `message_reaction_count`, `chat_boost`, `removed_chat_boost`, `guest_message` |
| **Message Fields** | `text`, `photo`, `document`, `audio`, `video`, `voice`, `animation`, `sticker`, `contact`, `location`, `live_photo` |
| **Entity Types** | `command`, `bot_command`, `hashtag`, `url`, `mention`, `email`, `phone_number` |

---

## 🧩 Modular Composition

As your bot grows, you can split handlers into separate files using standalone `Composer` instances. Each composer acts as an independent mini-router that you can plug into the main bot.

**File: `admin.ts`**
```typescript
import { Composer } from 'ultra-tg-framework';

const admin = new Composer();

admin.command('ban', async (ctx) => {
  await ctx.reply('User banned!');
});

admin.command('stats', async (ctx) => {
  await ctx.reply('Bot stats: ...');
});

export { admin };
```

**File: `main.ts`**
```typescript
import { TelegramBot, NodeApiClient } from 'ultra-tg-framework';
import { admin } from './admin';

const bot = new TelegramBot(new NodeApiClient('TOKEN'));

// Plug the entire admin module into the bot
bot.use(admin);

bot.command('start', async (ctx) => {
  await ctx.reply('Hello!');
});

bot.launch();
```

---

## 🧬 Context Hydration (Injecting Data)

Middleware is the perfect place to inject custom data into the context for downstream handlers. Because UTF is strictly typed, extend the `Context` interface first:

```typescript
import { Context, TelegramBot, NodeApiClient } from 'ultra-tg-framework';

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

## 🛡️ Error Handling in Middleware

UTF provides two ways to handle errors:

### 1. The `bot.catch()` Method (Recommended)

Register a global error handler that catches any error thrown in the middleware chain:

```typescript
bot.catch(async (err, ctx) => {
  console.error(`Error for update ${ctx.update.update_id}:`, err);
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