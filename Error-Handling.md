# 🚨 Error Handling

When building a production Telegram bot, errors are inevitable. Users block bots, messages get deleted before you can edit them, APIs time out, and rate limits are hit. Proper error handling is critical because:

1. **Node.js (Polling):** An uncaught error can crash the entire bot process.
2. **Webhooks (GAS / Cloudflare):** If your handler throws an unhandled exception and returns an HTTP 5xx, Telegram assumes your server is down and **retries** the same update, creating an infinite error loop.

The Ultra Telegram Framework (UTF) provides multiple layers of error handling to keep your bot resilient.

---

## 🛡️ Layer 1: `bot.catch()` — The Built-in Error Handler

UTF's `Composer` class has a built-in `.catch()` method. When registered, it wraps the entire middleware chain in a try/catch and invokes your error handler for any unhandled exception.

```typescript
import { TelegramBot, NodeApiClient } from 'ultra-telegram-framework';

const bot = new TelegramBot(new NodeApiClient('TOKEN'));

// Register a global error handler
bot.catch(async (err, ctx) => {
  console.error(`[Error] Update ID: ${ctx.update.update_id}`);
  console.error(err);

  // Attempt to notify the user gracefully
  try {
    await ctx.reply('Oops! Something went wrong. Please try again later.');
  } catch {
    // If we can't even send a message (e.g., user blocked the bot), just log it
    console.log('Could not send error message to user.');
  }
});

// This error will be safely caught by bot.catch()
bot.command('fail', async (ctx) => {
  throw new Error('Something went terribly wrong!');
});
```

---

## 🛡️ Layer 2: Middleware-Based Error Boundary

For more granular control, you can create a "Global Error Boundary" using a middleware at the top of the chain. This uses the onion model to wrap **all** downstream handlers:

```typescript
// Must be the FIRST middleware registered
bot.use(async (ctx, next) => {
  try {
    await next(); // Wait for all downstream handlers
  } catch (error: any) {
    console.error(`[Error] Update ${ctx.update.update_id}:`, error.message);

    try {
      await ctx.reply('An unexpected error occurred.');
    } catch { }
  }
});

// All handlers below are protected
bot.command('start', async (ctx) => { /* ... */ });
bot.command('risky', async (ctx) => { throw new Error('Bug!'); });
```

---

## 🚦 Handling Specific Telegram API Errors

Telegram's API returns descriptive error messages. You can inspect them to implement custom recovery logic:

```typescript
bot.catch(async (err, ctx) => {
  const message = String(err instanceof Error ? err.message : err);

  // 1. User blocked the bot
  if (message.includes('Forbidden: bot was blocked by the user')) {
    const userId = ctx.from?.id;
    console.log(`User ${userId} blocked the bot. Cleaning up...`);
    // await db.removeUser(userId);
    return;
  }

  // 2. Message was not modified (e.g., editing with identical text)
  if (message.includes('message is not modified')) {
    // Safe to ignore — this is not a real error
    return;
  }

  // 3. Message to delete/edit was already deleted
  if (message.includes('message to delete not found') || 
      message.includes('message to edit not found')) {
    console.log('Message was already deleted.');
    return;
  }

  // 4. Rate limit hit (429 Too Many Requests)
  if (message.includes('Too Many Requests')) {
    console.warn('Rate limited by Telegram. Consider adding request throttling.');
    return;
  }

  // 5. Chat not found (user deleted their account or group was disbanded)
  if (message.includes('chat not found')) {
    console.log('Chat no longer exists.');
    return;
  }

  // Unhandled error — log it for debugging
  console.error('Unhandled Bot Error:', err);
});
```

---

## 🎭 Scene Validation Errors

Inside a `WizardScene`, user input errors (e.g., entering text instead of a number) are **not exceptions**. They are expected parts of the conversation flow.

**❌ Do NOT throw:**
```typescript
// Wrong approach
async (ctx) => {
  const age = parseInt(ctx.text || '');
  if (isNaN(age)) {
    throw new Error('Invalid age'); // This would trigger the global error handler!
  }
}
```

**✅ DO validate and re-prompt:**
```typescript
// Correct approach
async (ctx) => {
  const age = parseInt(ctx.text || '');
  
  if (isNaN(age) || age < 1 || age > 150) {
    // Send a friendly error message. Do NOT call ctx.scene.next().
    // The user stays on the same step and can try again.
    return ctx.reply('That doesn\'t look like a valid age. Please enter a number between 1 and 150:');
  }

  ctx.scene.state.age = age;
  ctx.scene.next();
  await ctx.reply('Thank you! What city are you from?');
}
```

---

## ⚠️ Critical: Webhooks Must Always Return 200 OK

When Telegram sends an update to your webhook endpoint (Google Apps Script, Express, Cloudflare Worker), your server **must** return an HTTP `200 OK` response.

If an uncaught exception breaks your handler and returns a `500 Internal Server Error`:
- Telegram will **retry** the same update in a few minutes.
- This creates a loop of repeated failures, draining your GAS quotas or server resources.

**By using `bot.catch()` or a middleware error boundary, UTF ensures that errors are handled gracefully, and your endpoint always returns a successful response to Telegram.**

```typescript
// Google Apps Script example
globalThis.doPost = (e) => {
  try {
    const update = JSON.parse(e.postData.contents);
    bot.handleUpdate(update);
  } catch (err) {
    // Even if something breaks, we return 200 so Telegram stops retrying
    console.error('Fatal webhook error:', err);
  }
  return ContentService.createTextOutput('OK');
};
```

---

## 💡 Error Handling Checklist

| ✅ | Practice |
| :--- | :--- |
| ☐ | Register `bot.catch()` or a global error boundary middleware as the **first** handler. |
| ☐ | Always wrap `ctx.reply()` in the error handler inside a try/catch (the user might have blocked the bot). |
| ☐ | Validate user input in WizardScenes without throwing exceptions. |
| ☐ | On Webhook deployments, ensure the HTTP handler always returns `200 OK`. |
| ☐ | Log error details (update ID, user ID, error message) for post-mortem debugging. |
