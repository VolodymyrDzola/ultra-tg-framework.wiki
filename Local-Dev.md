# 💻 Local Development: Polling vs Webhooks

When developing a Telegram bot, your application needs a way to receive updates (messages, button clicks, etc.) from the Telegram servers. The Telegram API provides two mutually exclusive methods for this: **Long Polling** and **Webhooks**.

The Ultra Telegram Framework (UTF) fully supports both methods. This guide will help you understand the differences and how to use them effectively during local development.

---

## 🆚 Quick Comparison

| Feature | Long Polling | Webhooks |
| :--- | :--- | :--- |
| **How it works** | Bot continuously asks Telegram: "Any new messages?" | Telegram actively pushes new messages to your server's URL. |
| **Best used for** | Local development, testing, bots running on a VPS. | Production, Serverless (Google Apps Script, Cloudflare Workers). |
| **Local Setup** | Instant. Works behind firewalls and NAT routers. | Requires a public URL (e.g., using `ngrok` or `localtunnel`). |
| **Latency** | Slightly higher (milliseconds). | Lowest (instant push). |

---

## 🔄 Method 1: Long Polling (Recommended for Local Dev)

Long Polling is the easiest way to start building your bot. You don't need a public IP address, SSL certificates, or a web server. You just run your script, and it reaches out to Telegram.

### How to use Polling in UTF

To start polling, simply use the `bot.launch()` method. Under the hood, UTF manages the polling loop and automatically handles network timeouts and reconnections.

```typescript
import { TelegramBot, NodeApiClient } from 'ultra-tg-framework';

const bot = new TelegramBot(new NodeApiClient('YOUR_BOT_TOKEN'));

bot.command('start', async (ctx) => {
  await ctx.reply('Bot is running via Long Polling! 🔄');
});

// Start the polling loop
bot.launch()
  .then(() => console.log('Polling started...'))
  .catch(err => console.error('Failed to start polling', err));
```

*⚠️ **Note:** You cannot use `bot.launch()` if a webhook is currently set for your bot. You must delete the webhook first by calling `await bot.api.deleteWebhook()` or by manually hitting the Telegram API endpoint.*

---

## 🪝 Method 2: Webhooks (Testing Locally)

In production environments like Serverless Edge functions or Google Apps Script, Webhooks are mandatory because these environments cannot run continuous background loops.

To test Webhooks locally, you must expose your local development server to the internet so Telegram can reach it.

### Step 1: Expose your local server

Use a tool like [ngrok](https://ngrok.com/) to create a secure tunnel to your local machine:

```bash
# Expose port 3000 to the internet
ngrok http 3000
```

*ngrok will give you an HTTPS URL like `https://1234-abcd.ngrok-free.app`.*

### Step 2: Set up a local Express server

Here is how you handle Webhook requests using Node.js and Express:

```typescript
import express from 'express';
import { TelegramBot, NodeApiClient } from 'ultra-tg-framework';

const TOKEN = 'YOUR_BOT_TOKEN';
const WEBHOOK_URL = '[https://1234-abcd.ngrok-free.app/webhook](https://1234-abcd.ngrok-free.app/webhook)'; // Your ngrok URL

const app = express();
app.use(express.json());

const client = new NodeApiClient(TOKEN);
const bot = new TelegramBot(client);

bot.command('start', async (ctx) => {
  await ctx.reply('Bot is receiving Webhooks locally! 🪝');
});

// The webhook endpoint
app.post('/webhook', async (req, res) => {
  try {
    // Optional: Optimize response times by intercepting the first API call
    client.enableWebhookReply();
    
    // Pass the raw update to the bot engine
    await bot.handleUpdate(req.body);
    
    // Check if we captured a reply to send back in the HTTP response
    const replyPayload = client.consumeWebhookReply();
    
    if (replyPayload) {
      res.json(replyPayload);
    } else {
      res.json({ ok: true }); // Always acknowledge the webhook
    }
  } catch (error) {
    console.error('Webhook error:', error);
    res.status(500).send('Internal Server Error');
  }
});

// Start the server and tell Telegram where to send updates
app.listen(3000, async () => {
  console.log('Local Express server listening on port 3000');
  
  // Register the webhook with Telegram
  await client.setWebhook({ url: WEBHOOK_URL });
  console.log(`Webhook set to: ${WEBHOOK_URL}`);
});
```

---

## 💡 Best Practices Summary

1. **Develop Locally with Polling:** Use `bot.launch()` and `MemoryStorage` to iterate quickly without worrying about `ngrok` or routing.
2. **Test Webhooks Before Deploying:** Before pushing to Google Apps Script or Cloudflare, set up an Express wrapper and use `ngrok` to ensure your webhook logic (`bot.handleUpdate`) works perfectly.
3. **Always Acknowledge Webhooks:** If your webhook endpoint does not return an HTTP `200 OK` (like `res.json({ ok: true })`), Telegram will assume your server is down and will retry sending the same update repeatedly.