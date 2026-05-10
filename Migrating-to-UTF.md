# 🔄 Migrating to UTF

Welcome to the Ultra Telegram Framework! Version 1.0 brings a modern architectural overhaul based on **Separation of Concerns**. If you are migrating your bot to UTF or updating from an early prototype, here are the core concepts and patterns you need to follow.

---

## 1. Initialization: The Adapter Pattern

UTF separates the bot logic from the network (HTTP) layer. To initialize the `TelegramBot`, you must provide an **API Client Adapter** specific to your environment. This allows the exact same bot logic to run anywhere without modifications.

```typescript
import { TelegramBot, NodeApiClient } from 'ultra-tg-framework';

// Explicitly define the environment adapter (e.g., Node.js)
const client = new NodeApiClient('YOUR_TOKEN');
const bot = new TelegramBot(client);
```

**Available Adapters:**

* `NodeApiClient` — For Node.js 18+ (uses native `fetch`).
* `GasApiClient` — For Google Apps Script (uses `UrlFetchApp`).
* `WebApiClient` — For Edge runtimes (Cloudflare Workers, Deno, Bun).
---

## 2. Declarative Inline Menus

Handling inline keyboards and callback queries manually is a thing of the past. UTF features a **Page-Based Menu System** (`InlineMenu`). You define pages and button actions declaratively, and the framework handles the state and message editing for you.

```typescript
import { InlineMenu, InlineKeyboard } from 'ultra-tg-framework';

// 1. Define the menu and its pages
const settingsMenu = new InlineMenu('settings')
  .page('main', (ctx) => ({
    text: '⚙️ Settings Menu:',
    keyboard: new InlineKeyboard()
      .text('Turn On Notifications', 'notify_on')
  }));

// 2. Define button actions
settingsMenu.action('notify_on', async (ctx) => {
  ctx.session.notify = true;
  await ctx.answerCbQuery('Turned on!');
  
  // Automatically updates the current menu page!
  await ctx.menu?.setPage('main'); 
});

// 3. Register middleware and trigger the menu
bot.use(settingsMenu.middleware());

bot.command('menu', async (ctx) => {
  await ctx.menu?.setPage('main');
});
```

*Read the full [[Inline Menus guide|Inline-Menus]] for advanced navigation and pagination.*

---

## 3. Google Apps Script (GAS) Entry Point

If you are deploying to Google Apps Script, your `doPost(e)` trigger must be synchronous to properly return a `200 OK` response to Telegram.

When bundling your code (e.g., with `esbuild`), inject the bot and call `handleUpdate` synchronously. Return `ContentService` immediately to prevent Telegram from retrying the webhook:

```javascript
// Inside your build.js stdin/autoEntryCode:
globalThis.doPost = (e) => {
  try {
    if (!e?.postData?.contents) return;
    const update = JSON.parse(e.postData.contents);

    // Call the bot synchronously (do not await)
    bot.handleUpdate(update);
    
    // Return OK immediately to satisfy Telegram webhook
    return ContentService.createTextOutput("OK");
  } catch (err) {
    console.error(err);
    return ContentService.createTextOutput("Error");
  }
};
```

*See the full deployment guide at [[Deploy to GAS|Deploy-to-GAS]].*

---

## 4. Webhook Reply Optimization (Node.js)

If you are running a Node.js Express/Fastify server, you can optimize your response times. `NodeApiClient` can intercept the first `ctx.reply()` and return it directly inside the Webhook HTTP response, saving an extra API request.

```typescript
app.post('/webhook', async (req, res) => {
  const client = bot.api as NodeApiClient;
  
  // Enable interception for this specific request
  client.enableWebhookReply();
  
  await bot.handleUpdate(req.body);
  
  // Extract the intercepted payload
  const replyPayload = client.consumeWebhookReply();
  
  if (replyPayload) {
    res.json(replyPayload); // Send to Telegram via HTTP response
  } else {
    res.json({ ok: true });
  }
});
```

*⚠️ **Note:** When a method is captured this way, `ctx.reply()` returns an empty object `{}` because Telegram does not send an API response back for webhook replies.*

---

## 5. Streaming & AI Drafts

If you are integrating LLMs (like OpenAI or Gemini) and want to simulate a "typing" effect, use the `ctx.replyWithDraft()` method. It automatically handles Telegram Rate Limits (`429 Too Many Requests`) by debouncing your edits.

```typescript
bot.command('ai', async (ctx) => {
  // Initiates a draft message that safely auto-updates
  await ctx.replyWithDraft('ai_draft', { text: 'Thinking...' });
  
  // ... inside your LLM stream callback:
  // bot.editMessageDraft('ai_draft', newChunk);
});
```

---

## Need Help?

Check out the [[Core & Context|Core-and-Context]] page to learn more about the updated `ctx` object, or refer to the [TypeDoc API Reference](https://volodymyrdzola.github.io/ultra-tg-framework/) for strict typings!