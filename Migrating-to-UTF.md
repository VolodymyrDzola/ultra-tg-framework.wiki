# 🔄 Migrating to UTF

Welcome to the **Ultra Telegram Framework**! This guide covers the core patterns you need to know when migrating your bot from another framework (grammY, Telegraf, custom scripts) or from a legacy prototype to UTF v1.0.

---

## 1. Initialization: The Adapter Pattern

UTF separates bot logic from the network layer. To create a `TelegramBot`, you must provide an **API Client Adapter** for your target environment.

```typescript
import { TelegramBot, NodeApiClient } from 'ultra-tg-framework';

const client = new NodeApiClient('YOUR_BOT_TOKEN');
const bot = new TelegramBot(client);
```

| Adapter | Environment | Transport |
| :--- | :--- | :--- |
| `NodeApiClient` | Node.js 18+ | Native `fetch`, Webhook Reply optimization |
| `GasApiClient` | Google Apps Script | `UrlFetchApp` (synchronous) |
| `WebApiClient` | Cloudflare Workers, Deno, Bun, Vercel Edge | Standard Web Fetch API |

**Migration from grammY/Telegraf:**

```typescript
// grammY
const bot = new Bot('TOKEN');

// UTF — explicit adapter injection
const bot = new TelegramBot(new NodeApiClient('TOKEN'));
```

The benefit: your bot logic stays identical, but you can swap the adapter to deploy anywhere without code changes.

---

## 2. Middleware & Commands — Familiar Syntax

If you've used grammY or Telegraf, the UTF syntax will feel like home:

```typescript
// Middleware — identical pattern
bot.use(async (ctx, next) => {
  const start = Date.now();
  await next();
  console.log(`Processed in ${Date.now() - start}ms`);
});

// Commands — identical syntax
bot.command('start', async (ctx) => {
  await ctx.reply('Hello!');
});

// Callback queries — identical syntax  
bot.action('accept', async (ctx) => {
  await ctx.answerCbQuery('Accepted!');
});

// Filter by update type
bot.on('text', async (ctx) => {
  await ctx.reply(`You said: ${ctx.text}`);
});
```

---

## 3. Sessions — Environment-Aware Storage

UTF ships with storage adapters optimized for each platform:

```typescript
import { session, MemoryStorage, GasHybridStorage } from 'ultra-tg-framework';

// Node.js (local dev)
bot.use(session({ storage: new MemoryStorage() }));

// Google Apps Script (production)
bot.use(session({ storage: new GasHybridStorage() }));
```

**Migration note:** No plugin installation required. Sessions, scenes, and menus are all built into the core.

---

## 4. Scenes — Built-in, No Plugins

In grammY, multi-step flows require installing `@grammyjs/conversations` or `@grammyjs/scenes`. In UTF, `WizardScene` and `Stage` are part of the core:

```typescript
import { WizardScene, Stage, SceneContext } from 'ultra-tg-framework';

const registration = new WizardScene<SceneContext>('register',
  async (ctx) => {
    await ctx.reply('What is your name?');
    ctx.scene.next();
  },
  async (ctx) => {
    ctx.scene.state.name = ctx.text;
    await ctx.reply(`Hello, ${ctx.text}! Registration complete.`);
    ctx.scene.leave();
  }
);

const stage = new Stage([registration]);
bot.use(stage.middleware());
```

---

## 5. Inline Menus — Declarative Pages

UTF introduces a page-based menu system instead of raw callback query management:

```typescript
import { InlineMenu, InlineKeyboard } from 'ultra-tg-framework';

const menu = new InlineMenu('settings');

menu.page('main', (ctx) => ({
  text: '⚙️ Settings:',
  keyboard: new InlineKeyboard()
    .text('🔔 Notifications', 'toggle_notify')
    .row()
    .menu('🌍 Language', 'settings', 'language') // Navigate to another page
}));

menu.page('language', (ctx) => ({
  text: '🌍 Choose language:',
  keyboard: new InlineKeyboard()
    .text('English', 'set_en')
    .text('Українська', 'set_uk')
}), { back: 'main' }); // Automatic "⬅️ Back" button

menu.action('toggle_notify', async (ctx) => {
  await ctx.answerCbQuery('Toggled!');
  await ctx.menu?.setPage('main');
});

bot.use(menu.middleware());

bot.command('settings', async (ctx) => {
  await ctx.menu?.setPage('main');
});
```

---

## 6. Google Apps Script — The `doPost` Entry Point

If deploying to GAS, your `doPost(e)` must be set up to pass updates to the bot:

```typescript
globalThis.doPost = (e) => {
  try {
    if (!e?.postData?.contents) return;
    const update = JSON.parse(e.postData.contents);
    bot.handleUpdate(update);
  } catch (err) {
    console.error(err);
  }
  return ContentService.createTextOutput('OK');
};
```

Bundle with `esbuild` (see [[Deploy to GAS|Deploy-to-GAS]] for the full guide).

---

## 7. Webhook Reply Optimization (Node.js)

`NodeApiClient` can intercept the first `ctx.reply()` and send it back inside the webhook HTTP response, saving an API round-trip:

```typescript
app.post('/webhook', async (req, res) => {
  const client = bot.api as NodeApiClient;
  client.enableWebhookReply();

  await bot.handleUpdate(req.body);

  const payload = client.consumeWebhookReply();
  res.json(payload || { ok: true });
});
```

> [!WARNING]
> When a reply is captured this way, `ctx.reply()` returns `{}` instead of a `Message` object, because Telegram doesn't send a response back for webhook replies.

---

## 8. AI Streaming with Drafts

UTF's `ctx.replyWithDraft()` sends a temporary "draft" message that auto-debounces edits, perfect for streaming LLM responses:

```typescript
bot.command('ai', async (ctx) => {
  const draftId = Date.now();

  // Show a thinking indicator (lives for 30 seconds)
  await ctx.replyWithDraft(draftId, { text: '🤔 Generating response...' });

  // ... call your LLM API ...
  const answer = await callOpenAI(ctx.text);

  // Send the final response
  await ctx.reply(answer);
});
```

---

## 📝 Migration Cheatsheet

| Feature | grammY / Telegraf | UTF |
| :--- | :--- | :--- |
| **Init bot** | `new Bot('TOKEN')` | `new TelegramBot(new NodeApiClient('TOKEN'))` |
| **Text filter** | `bot.on('message:text')` | `bot.on('text')` |
| **Photo filter** | `bot.on('message:photo')` | `bot.on('photo')` |
| **Callback query** | `bot.callbackQuery('id')` | `bot.action('id')` |
| **Command** | `bot.command('start', ...)` | `bot.command('start', ...)` ✅ Same |
| **Middleware** | `bot.use(fn)` | `bot.use(fn)` ✅ Same |
| **Context reply** | `ctx.reply('text')` | `ctx.reply('text')` ✅ Same |
| **Answer callback** | `ctx.answerCallbackQuery()` | `ctx.answerCbQuery()` |
| **Interactive menu** | `new Menu('id')` *(plugin)* | `new InlineMenu('id')` *(core)* |
| **Scenes** | `createConversation()` *(plugin)* | `new WizardScene('id', ...)` *(core)* |
| **Sessions** | `bot.use(session(...))` | `bot.use(session(...))` ✅ Same |
| **Error handler** | `bot.catch(handler)` | `bot.catch(handler)` ✅ Same |

---

## 🚀 Summary

Migrating to UTF takes minutes, not days. You get the same familiar syntax, but with:
- **Adapter-based architecture** — deploy anywhere without code changes.
- **Built-in scenes, menus, and sessions** — no external plugins.
- **Native GAS support** — no polyfills or fetch shims.
- **Full Bot API 10.0 coverage** — including Live Photos, Draft messages, Paid Media, and Guest Mode.

*Explore the full documentation:*
- [[Core & Context|Core-and-Context]]
- [[Sessions & Storage|Sessions-and-Storage]]
- [[Inline Menus|Inline-Menus]]
- [[Wizard Scenes|Scenes]]