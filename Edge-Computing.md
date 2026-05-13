# ⚡ Deploying to Edge Runtimes (Cloudflare Workers, Deno, Bun)

Edge Computing platforms run your code globally, close to the user, with near-zero cold starts and generous free tiers. They are ideal for high-traffic bots that need low latency and massive scalability.

The Ultra Telegram Framework (UTF) works natively on Edge runtimes thanks to its `WebApiClient` adapter, which uses the standard **Web Fetch API** — the universal HTTP interface supported by all modern runtimes.

---

## 🌍 Supported Runtimes

| Runtime | Free Tier | Adapter |
| :--- | :--- | :--- |
| **Cloudflare Workers** | 100,000 requests/day | `WebApiClient` |
| **Vercel Edge Functions** | 1,000,000 invocations/month | `WebApiClient` |
| **Deno Deploy** | 1,000,000 requests/month | `WebApiClient` |
| **Bun** | Self-hosted (no limit) | `WebApiClient` |

---

## 🏗 Cloudflare Workers — Complete Example

### Step 1: Create a Worker Project

```bash
npm create cloudflare@latest my-bot -- --type="hello-world" --ts
cd my-bot
npm install ultra-telegram-framework
```

### Step 2: Write Your Bot (`src/index.ts`)

```typescript
import { TelegramBot, WebApiClient, sessionManager, MemoryStorage } from 'ultra-telegram-framework';

// Define your environment bindings (wrangler.toml secrets)
interface Env {
  BOT_TOKEN: string;
  BOT_SESSIONS: KVNamespace; // Optional: for persistent sessions
}

export default {
  async fetch(request: Request, env: Env, executionCtx: ExecutionContext): Promise<Response> {
    // Only handle POST requests from Telegram
    if (request.method !== 'POST') {
      return new Response('Ultra Telegram Framework Bot is running on the Edge ⚡', {
        status: 200
      });
    }

    try {
      const update = await request.json();

      // Initialize the bot with the WebApiClient
      const bot = new TelegramBot(new WebApiClient(env.BOT_TOKEN));

      // Setup middleware and handlers
      bot.use(sessionManager({ storage: new MemoryStorage() }));

      bot.command('start', async (ctx) => {
        await ctx.reply('Hello from the Edge! 🌍⚡');
      });

      bot.command('ping', async (ctx) => {
        const start = Date.now();
        await ctx.reply(`Pong! Response time: ${Date.now() - start}ms`);
      });

      bot.on('text', async (ctx) => {
        await ctx.reply(`Echo: ${ctx.text}`);
      });

      // Use waitUntil() for background processing
      executionCtx.waitUntil(
        bot.handleUpdate(update).catch(console.error)
      );

      // Return 200 OK immediately to Telegram
      return new Response('OK', { status: 200 });

    } catch (error) {
      console.error('Webhook error:', error);
      return new Response('Bad Request', { status: 400 });
    }
  }
};
```

### Step 3: Configure `wrangler.toml`

```toml
name = "my-telegram-bot"
main = "src/index.ts"
compatibility_date = "2024-01-01"

# Store your bot token as a secret (never hardcode it!)
# Run: npx wrangler secret put BOT_TOKEN

# Optional: KV Namespace for persistent sessions
# [[kv_namespaces]]
# binding = "BOT_SESSIONS"
# id = "your-kv-namespace-id"
```

### Step 4: Deploy

```bash
# Set your bot token as a secret
npx wrangler secret put BOT_TOKEN

# Deploy to Cloudflare
npx wrangler deploy
```

Wrangler will output a URL like:
```
https://my-telegram-bot.your-username.workers.dev
```

### Step 5: Set the Webhook

```
https://api.telegram.org/bot<YOUR_TOKEN>/setWebhook?url=https://my-telegram-bot.your-username.workers.dev
```

---

## 🧠 The `waitUntil()` Pattern

The most important Edge concept is `executionCtx.waitUntil()`. Here's why:

In a normal serverless environment, the moment you return an HTTP response, the runtime **kills** your script. Any in-progress database writes, AI API calls, or message edits would be interrupted.

By wrapping `bot.handleUpdate()` in `waitUntil()`:

```typescript
executionCtx.waitUntil(
  bot.handleUpdate(update).catch(console.error)
);
return new Response('OK', { status: 200 });
```

You tell the runtime: *"Return 200 OK to Telegram immediately (so it knows we received the update), but keep the Worker alive until `handleUpdate()` finishes processing."*

This is critical for bots that:
- Make multiple API calls per update.
- Call slow external APIs (LLMs, databases).
- Use `ctx.replyWithDraft()` for AI streaming.

---

## 💾 Persistent Sessions on Cloudflare (KV Storage)

Cloudflare Workers are stateless — `MemoryStorage` only persists data during a single warm invocation. For multi-step `WizardScene` flows or user preferences, use **Cloudflare KV**.

### Create a Custom KV Storage Adapter

```typescript
import { Storage } from 'ultra-telegram-framework';

export class CloudflareKVStorage<T = any> implements Storage<T> {
  constructor(
    private kv: KVNamespace,
    private ttl: number = 86400 // 24 hours default
  ) {}

  async get(key: string): Promise<T | undefined> {
    const data = await this.kv.get(key);
    return data ? JSON.parse(data) : undefined;
  }

  async set(key: string, value: T): Promise<void> {
    await this.kv.put(key, JSON.stringify(value), {
      expirationTtl: this.ttl
    });
  }

  async delete(key: string): Promise<void> {
    await this.kv.delete(key);
  }
}
```

### Wire It Up

```typescript
// Inside your fetch handler:
const storage = new CloudflareKVStorage(env.BOT_SESSIONS);
bot.use(sessionManager({ storage }));
```

---

## 🦕 Deno Deploy Example

```typescript
import { TelegramBot, WebApiClient } from 'ultra-telegram-framework';

const TOKEN = Deno.env.get('BOT_TOKEN')!;
const bot = new TelegramBot(new WebApiClient(TOKEN));

bot.command('start', async (ctx) => {
  await ctx.reply('Hello from Deno Deploy! 🦕');
});

Deno.serve(async (request: Request) => {
  if (request.method === 'POST') {
    const update = await request.json();
    await bot.handleUpdate(update);
    return new Response('OK');
  }
  return new Response('Bot is running on Deno Deploy');
});
```

---

## 🍞 Bun Example

```typescript
import { TelegramBot, WebApiClient } from 'ultra-telegram-framework';

const TOKEN = process.env.BOT_TOKEN!;
const bot = new TelegramBot(new WebApiClient(TOKEN));

bot.command('start', async (ctx) => {
  await ctx.reply('Hello from Bun! 🍞');
});

const server = Bun.serve({
  port: 3000,
  async fetch(request: Request) {
    if (request.method === 'POST') {
      const update = await request.json();
      await bot.handleUpdate(update);
      return new Response('OK');
    }
    return new Response('Bot is running on Bun');
  }
});

console.log(`Server running at ${server.url}`);
```

---

## 🆚 Edge vs Node.js vs GAS

| Feature | Node.js | Google Apps Script | Edge (Cloudflare) |
| :--- | :--- | :--- | :--- |
| **Adapter** | `NodeApiClient` | `GasApiClient` | `WebApiClient` |
| **Update Method** | Polling or Webhook | Webhook only | Webhook only |
| **Sessions** | `MemoryStorage` | `GasHybridStorage` | Custom KV adapter |
| **Cold Start** | ~0ms (always running) | 500ms–2s | ~0ms |
| **Free Tier** | Self-hosted | ✅ Full | ✅ 100K req/day |
| **Best For** | Development, VPS | Small bots, Google integration | High-traffic, global bots |

---

## 💡 Best Practices

1. **Always use `waitUntil()`** on Cloudflare Workers to prevent premature script termination.
2. **Store secrets securely** — never hardcode tokens. Use `wrangler secret put BOT_TOKEN`.
3. **Use KV for sessions** if your bot has multi-step flows (WizardScenes).
4. **Return 200 immediately** — Telegram retries on non-200 responses.
5. **Keep handlers fast** — Edge runtimes have CPU time limits (typically 10–50ms of CPU time per request).