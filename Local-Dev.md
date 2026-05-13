# 💻 Local Development: Polling vs Webhooks

When building a Telegram bot, your application needs a way to receive updates (messages, button clicks, etc.) from Telegram's servers. The Bot API provides two mutually exclusive methods: **Long Polling** and **Webhooks**.

The Ultra Telegram Framework (UTF) fully supports both. This guide explains the differences and shows how to set up an optimal local development workflow.

---

## 🆚 Quick Comparison

| Feature | Long Polling | Webhooks |
| :--- | :--- | :--- |
| **How it works** | Bot continuously asks Telegram: "Any new messages?" | Telegram actively pushes updates to your server's URL. |
| **Direction** | Bot → Telegram (pull) | Telegram → Bot (push) |
| **Best for** | Local development, testing, VPS bots. | Production, Serverless (GAS, Cloudflare, Vercel). |
| **Local setup** | Instant. Works behind firewalls and NAT. | Requires a public URL (ngrok, Cloudflare Tunnels). |
| **Latency** | Slightly higher (poll interval). | Lowest possible (instant push). |
| **Infrastructure** | None. Just run your script. | Web server required (Express, Hono, etc.). |

---

## 🔄 Method 1: Long Polling (Recommended for Local Dev)

Long Polling is the simplest way to run a bot. No public IP, no SSL, no web server. Just run your script and it connects to Telegram.

### Basic Setup

```typescript
import { TelegramBot, NodeApiClient } from 'ultra-telegram-framework';

const bot = new TelegramBot(new NodeApiClient('YOUR_BOT_TOKEN'));

bot.command('start', async (ctx) => {
  await ctx.reply('Bot is running via Long Polling! 🔄');
});

bot.on('text', async (ctx) => {
  await ctx.reply(`Echo: ${ctx.text}`);
});

// Start the polling loop
bot.launch()
  .then(() => console.log('✅ Bot is polling for updates...'))
  .catch(err => console.error('Failed to start:', err));
```

### Running with TypeScript

Add a dev script to your `package.json`:

```json
{
  "scripts": {
    "dev": "npx tsx src/dev.ts"
  }
}
```

```bash
npm run dev
```

> [!IMPORTANT]
> You **cannot** use `bot.launch()` if a webhook is currently set. Delete it first:
> ```typescript
> await bot.api.deleteWebhook();
> bot.launch();
> ```
> Or manually: `https://api.telegram.org/bot<TOKEN>/deleteWebhook`

### Local Dev with Sessions

For local development, use `MemoryStorage` instead of GAS-specific storages:

```typescript
import { TelegramBot, NodeApiClient, sessionManager, MemoryStorage } from 'ultra-telegram-framework';

const bot = new TelegramBot(new NodeApiClient('TOKEN'));

// MemoryStorage — fast, in-RAM, resets on restart (perfect for dev)
bot.use(sessionManager({
  storage: new MemoryStorage(),
  initial: () => ({ counter: 0 })
}));

bot.command('count', async (ctx) => {
  ctx.session.counter++;
  await ctx.reply(`Count: ${ctx.session.counter}`);
});

bot.launch();
```

---

## 🪝 Method 2: Webhooks (Testing Locally)

In production (GAS, Cloudflare Workers), Webhooks are mandatory. To test webhook behavior locally, you need to expose your local server to the internet.

### Step 1: Create a Local Express Server

```typescript
import express from 'express';
import { TelegramBot, NodeApiClient } from 'ultra-telegram-framework';

const TOKEN = 'YOUR_BOT_TOKEN';
const client = new NodeApiClient(TOKEN);
const bot = new TelegramBot(client);

bot.command('start', async (ctx) => {
  await ctx.reply('Bot is receiving Webhooks locally! 🪝');
});

const app = express();
app.use(express.json());

app.post('/webhook', async (req, res) => {
  try {
    await bot.handleUpdate(req.body);
    res.json({ ok: true });
  } catch (error) {
    console.error('Webhook error:', error);
    res.status(500).json({ error: 'Internal Server Error' });
  }
});

app.listen(3000, () => {
  console.log('Express server listening on port 3000');
});
```

### Step 2: Expose with ngrok

```bash
# Install ngrok: https://ngrok.com/download
ngrok http 3000
```

ngrok will give you an HTTPS URL like:
```
https://a1b2c3d4.ngrok-free.app
```

### Step 3: Register the Webhook

```bash
# Set webhook to your ngrok URL
curl "https://api.telegram.org/bot<TOKEN>/setWebhook?url=https://a1b2c3d4.ngrok-free.app/webhook"
```

### Webhook Reply Optimization

`NodeApiClient` supports an exclusive optimization: intercepting the first API call and sending it back inside the webhook HTTP response, saving a round-trip to Telegram:

```typescript
app.post('/webhook', async (req, res) => {
  // Enable interception for this request
  client.enableWebhookReply();

  await bot.handleUpdate(req.body);

  // Check if a reply was captured
  const replyPayload = client.consumeWebhookReply();

  if (replyPayload) {
    res.json(replyPayload); // Send directly via HTTP response
  } else {
    res.json({ ok: true });
  }
});
```

> [!WARNING]
> When Webhook Reply is used, the captured `ctx.reply()` returns an empty `{}` object because Telegram does not send an API response back for webhook replies. Avoid relying on the return value (e.g., `msg.message_id`) when this optimization is active.

---

## 🔀 The Recommended Workflow

The ideal development setup uses **Polling locally** and **Webhooks in production**, with shared bot logic:

### Project Structure

```
src/
├── bot.ts          # Shared bot logic (commands, scenes, menus)
├── dev.ts          # Local entry point (Polling + MemoryStorage)
├── index.ts        # GAS entry point (Webhook + GasHybridStorage)
└── edge-entry.ts   # Edge entry point (Webhook + KV Storage)
```

**`src/bot.ts`** — Shared logic:
```typescript
import { TelegramBot } from 'ultra-telegram-framework';

export function setupBot(bot: TelegramBot) {
  bot.command('start', async (ctx) => {
    await ctx.reply('Hello! 🚀');
  });

  bot.command('help', async (ctx) => {
    await ctx.reply('Available commands: /start, /help');
  });
}
```

**`src/dev.ts`** — Local development:
```typescript
import { TelegramBot, NodeApiClient, sessionManager, MemoryStorage } from 'ultra-telegram-framework';
import { setupBot } from './bot';

const bot = new TelegramBot(new NodeApiClient('TOKEN'));
bot.use(sessionManager({ storage: new MemoryStorage() }));

setupBot(bot);

bot.launch().then(() => console.log('Dev bot running via Polling'));
```

**`src/index.ts`** — Production GAS (built with `utf-build`):
```typescript
import { TelegramBot, GasApiClient, sessionManager, GasHybridStorage } from 'ultra-telegram-framework';
import { setupBot } from './bot';

// GasApiClient will auto-fetch the token from PropertiesService
const bot = new TelegramBot(new GasApiClient());
bot.use(sessionManager({ storage: new GasHybridStorage() }));

setupBot(bot);

// No need to write globalThis.doPost! 
// Just run `npx utf-build src/index.ts` and the CLI handles the webhook boilerplate.
```

**Zero changes to your business logic!** Only the adapter and storage differ.

---

## 💡 Best Practices

| ✅ | Practice |
| :--- | :--- |
| ☐ | Use **Polling** (`bot.launch()`) for local development — it's instant and requires zero configuration. |
| ☐ | Use **MemoryStorage** locally. Switch to `GasHybridStorage` or KV in production. |
| ☐ | Keep your bot logic in a shared file. Only the entry point should change between environments. |
| ☐ | Delete the webhook before switching to polling: `bot.api.deleteWebhook()`. |
| ☐ | Always return HTTP `200 OK` from webhook endpoints. Telegram retries on failures. |
| ☐ | Use `ngrok` or Cloudflare Tunnels only when you specifically need to test webhook behavior. |