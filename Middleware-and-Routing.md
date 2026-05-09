# ⛓️ Middleware & Routing

At the core of the **Ultra Telegram Framework (UTF)** lies the **Middleware** pattern. If you have ever used frameworks like Express.js, Koa, or grammY, you will feel right at home. 

The `Composer` and `TelegramBot` classes are built around this pattern. It allows you to process incoming Telegram updates through a sequence of functions (a chain) before they reach their final destination.

---

## 🧐 What is Middleware?

A middleware is simply a function that takes two arguments:
1. `ctx` (Context): The object containing the update data and API helpers.
2. `next`: A function that, when called, passes the execution to the **next** middleware in the chain.

```typescript
bot.use(async (ctx, next) => {
  console.log("1. Received an update!");
  
  // Pass control to the next middleware
  await next();
  
  console.log("4. Finished processing the update!");
});

bot.use(async (ctx) => {
  console.log("2. Processing business logic...");
  await ctx.reply("Hello!");
  console.log("3. Reply sent!");
});

```

**Output in console:**

```text
1. Received an update!
2. Processing business logic...
3. Reply sent!
4. Finished processing the update!

```

---

## 🧅 The "Onion" Architecture

Because `next()` is an asynchronous function (returning a Promise), UTF middlewares execute in a stack-like "onion" model. Code written *before* `await next()` runs on the way "in", and code written *after* `await next()` runs on the way "out".

This is incredibly useful for things like **measuring response times** or **global error handling**:

```typescript
// Response Time Logger Middleware
bot.use(async (ctx, next) => {
  const start = Date.now();
  
  // Wait for all downstream middlewares to finish
  await next();
  
  const ms = Date.now() - start;
  console.log(`Response time: ${ms}ms`);
});

```

### 🛑 Stopping the Chain

If you **do not** call `await next()`, the chain stops. Downstream middlewares will not be executed. This is useful for authorization or ignoring certain users:

```typescript
bot.use(async (ctx, next) => {
  if (ctx.update.message?.from.is_bot) {
    // Ignore updates from other bots by NOT calling next()
    return; 
  }
  await next(); // Proceed for normal users
});

```

---

## 🔀 Routing & Filtering (Composer)

While `bot.use()` catches *every* update, you usually want to execute code only for specific events. UTF's `Composer` provides built-in routing and filtering methods that act as specialized middlewares:

### 1. Commands

Reacts only to messages starting with `/`.

```typescript
bot.command('start', async (ctx) => {
  await ctx.reply("Welcome to UTF!");
});

```

### 2. Callback Queries (Inline Buttons)

Reacts to inline keyboard button presses.

```typescript
// Matches exact string or RegExp
bot.callbackQuery('accept_terms', async (ctx) => {
  await ctx.answerCbQuery("Terms accepted!");
});

```

### 3. Event Listeners

You can filter updates by their type using the `on()` method. UTF provides strict typing for these events:

```typescript
// Only runs if the update contains a message with text
bot.on('message:text', async (ctx) => {
  await ctx.reply(`You said: ${ctx.text}`);
});

// Only runs if the user sent a photo
bot.on('message:photo', async (ctx) => {
  await ctx.reply("Nice picture!");
});

```

---

## 🧬 Context Mutation (Passing Data)

Middlewares are perfect for injecting data into the `Context` so that downstream handlers can use it. Because UTF is strictly typed, you should extend the Context interface:

```typescript
import { Context, Bot } from 'tg-framework';

// 1. Define custom context
interface MyContext extends Context {
  user: { id: number; role: string };
}

const bot = new Bot<MyContext>('TOKEN', client);

// 2. Middleware to fetch user from DB
bot.use(async (ctx, next) => {
  const telegramId = ctx.update.message?.from.id;
  
  if (telegramId) {
    // Simulate DB call
    ctx.user = { id: telegramId, role: 'admin' }; 
  }
  
  await next();
});

// 3. Use the injected data downstream
bot.command('admin', async (ctx) => {
  if (ctx.user?.role === 'admin') {
    await ctx.reply("Welcome to the admin panel!");
  }
});

```

---

## 🛡️ Global Error Handling

You can catch errors globally by wrapping `next()` in a `try/catch` block at the very top of your middleware chain.

```typescript
bot.use(async (ctx, next) => {
  try {
    await next();
  } catch (error) {
    console.error("Global Error Caught:", error);
    
    // Notify the user gracefully without crashing the bot
    await ctx.reply("Oops! Something went wrong on our end.");
  }
});
```

# 🔀 Composer & Update Routing

While Middlewares allow you to execute code for *every* update, a real-world bot needs to react differently depending on what the user did (e.g., sent a text, pressed a button, or uploaded a photo).

In the **Ultra Telegram Framework (UTF)**, this routing logic is handled by the `Composer` class. 

The main `Bot` class actually extends `Composer`. This means all the routing methods available on a `Composer` are directly available on your `bot` instance.

---

## 🎯 Filtering Updates (`bot.on`)

The most powerful routing method is `.on()`. It allows you to filter incoming updates based on their Telegram API type using an `UpdateFilter` string.

### Strict Typing (Narrowed Context)
UTF uses advanced TypeScript features to automatically narrow down the `Context` type based on your filter. This means you get perfect autocomplete without manual type casting!

```typescript
// ❌ Catching a photo the hard (and unsafe) way
bot.use(async (ctx) => {
  if (ctx.update.message && 'photo' in ctx.update.message) {
    const photo = ctx.update.message.photo; // Manual check required
  }
});

// ✅ The UTF Composer way
bot.on('message:photo', async (ctx) => {
  // TypeScript already KNOWS that ctx.update.message.photo exists here!
  const photoId = ctx.update.message.photo[0].file_id;
  await ctx.reply("What a beautiful photo!");
});

```

### Common Update Filters

You can listen to high-level events or very specific ones:

* `'message'` - Any new message (text, photo, voice, etc.).
* `'message:text'` - Only text messages.
* `'message:voice'` - Only voice messages.
* `'callback_query'` - Any inline button press.
* `'my_chat_member'` - When the bot is added/kicked from a group.

*Tip: You can pass an array of filters to listen to multiple events at once: `bot.on(['message:photo', 'message:video'], handler)`.*

---

## ⌨️ Specific Route Helpers

For the most common bot interactions, `Composer` provides dedicated helper methods that make your code even cleaner.

### 1. Commands (`bot.command`)

Listens for messages starting with a specific `/command`. It automatically ignores the bot's username if the command was sent in a group (e.g., `/start@MyAwesomeBot`).

```typescript
// Listens for /start
bot.command('start', async (ctx) => {
  await ctx.reply("Hello there!");
});

// Multiple commands for the same handler
bot.command(['help', 'info'], async (ctx) => {
  await ctx.reply("Here is how to use this bot...");
});

```

### 2. Callback Queries (`bot.callbackQuery`)

Listens for inline keyboard clicks. You can filter by an exact string or a Regular Expression.

```typescript
// Exact match
bot.callbackQuery('buy_now', async (ctx) => {
  await ctx.answerCbQuery("Adding to cart...");
});

// RegExp match (Useful for dynamic IDs, e.g., "item_123")
bot.callbackQuery(/^item_(\d+)$/, async (ctx) => {
  const itemId = ctx.match[1]; // Extracts "123"
  await ctx.reply(`You selected item #${itemId}`);
  await ctx.answerCbQuery();
});

```

### 3. Custom Filters (`bot.filter`)

Sometimes you need to route an update based on complex business logic (e.g., is the user an admin?). Use `.filter()` to provide a custom boolean function.

```typescript
const isAdmin = (ctx: Context) => ctx.update.message?.from.id === 123456789;

bot.filter(isAdmin, async (ctx) => {
  await ctx.reply("Welcome to the secret admin dashboard.");
});

```

---

## 🧩 Modular Routing (Sub-routers)

As your bot grows, writing all commands in a single `index.ts` file becomes unmanageable.

`Composer` allows you to split your bot into independent modules (sub-routers). You create a new `Composer` instance, define its routes, and then attach it to the main bot.

### Example: Splitting into modules

**`admin.ts`**

```typescript
import { Composer } from 'tg-framework';

// Create an isolated router for admin features
export const adminRouter = new Composer();

adminRouter.command('ban', async (ctx) => {
  await ctx.reply("User banned.");
});

adminRouter.command('stats', async (ctx) => {
  await ctx.reply("Server is running smoothly.");
});

```

**`index.ts`** (Main file)

```typescript
import { Bot } from 'tg-framework';
import { adminRouter } from './admin';

const bot = new Bot('TOKEN', client);

bot.command('start', async (ctx) => {
  await ctx.reply("Normal user start command");
});

// Mount the admin router to the main bot
// Optional: You can wrap it in an admin-check middleware first!
bot.use(adminRouter);

bot.launch();

```

By heavily utilizing `Composer` instances, you can build massive, maintainable Telegram bots with perfectly organized codebases.

```