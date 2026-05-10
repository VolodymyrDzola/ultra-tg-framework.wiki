# 🚀 Ultra Telegram Framework (UTF)

**Ultra Telegram Framework (UTF)** is a modern, lightweight, and strongly typed Telegram Bot API framework built for **TypeScript**. 

Designed with flexibility in mind, UTF breaks away from the traditional Node.js-only approach. It features a unique **adapter-based architecture** that allows your bot to run seamlessly across various environments—from classic Node.js servers to Serverless Edge functions and Google Apps Script—without rewriting your core logic.

---

## ✨ Why Choose UTF?

### 🌍 Write Once, Run Anywhere
UTF provides dedicated API clients optimized for specific runtimes:
- **`NodeApiClient`**: Uses native `fetch` for Node.js 18+, featuring Webhook Reply optimizations.
- **`WebApiClient`**: A universal client built for Edge Computing (Cloudflare Workers, Vercel Edge, Bun, Deno).
- **`GasApiClient`**: An exclusive adapter that brings the full power of modern bot development to **Google Apps Script (GAS)**.

### 🔘 Declarative UI & Menus
Say goodbye to messy callback queries and spaghetti code. UTF introduces a powerful **Page-Based Inline Menu System**. You can define menus declaratively using `.page()` and `.action()`, complete with automatic state management and inter-menu navigation.

### 🤖 AI-Ready & Streaming Support
Building an AI bot? UTF natively supports message streaming simulations. The `replyWithDraft` method allows you to continuously edit a message (e.g., streaming LLM tokens) with built-in rate-limit protection and fallback mechanisms.

### 🛡️ 100% Type-Safe
Built entirely in TypeScript, UTF provides exhaustive typings for all Telegram API objects, methods, and parameters. Enjoy rich auto-completion in your IDE and catch errors at compile time.

### 🎭 Built-in Scenes & Sessions
Manage complex user flows effortlessly with our `SceneManager`, `Stage`, and `WizardScene`. UTF also ships with versatile session storage adapters, including an exclusive `GasHybridStorage` that combines Google Cache and PropertiesService for blazing-fast GAS bots.

---

## 📦 Installation

```bash
npm install ultra-tg-framework
```

---

## 🏁 Quick Start

### Example 1: Standard Node.js (Polling)

Running a bot locally or on a standard VPS is straightforward.

```typescript
import { TelegramBot, NodeApiClient } from 'ultra-tg-framework';

// 1. Initialize the bot with the Node adapter
const bot = new TelegramBot(new NodeApiClient('YOUR_BOT_TOKEN'));

// 2. Add some logic
bot.command('start', async (ctx) => {
  await ctx.reply('Hello! I am an Ultra Telegram Framework bot 🚀');
});

bot.on('text', async (ctx) => {
  await ctx.reply(`You said: ${ctx.text}`);
});

// 3. Launch polling
bot.launch()
  .then(() => console.log('Bot is running...'))
  .catch(console.error);
```

### Example 2: Google Apps Script (Webhook)

UTF makes building for GAS feel like modern development. Just use `esbuild` to bundle this code.

```typescript
import { TelegramBot, GasApiClient } from 'ultra-tg-framework';

// Initialize with the GAS adapter
const bot = new TelegramBot(new GasApiClient('YOUR_BOT_TOKEN'));

bot.command('ping', async (ctx) => {
  await ctx.reply('Pong from Google Apps Script! ☁️');
});

// GAS Entry point
globalThis.doPost = (e: any) => {
  if (e?.postData?.contents) {
    const update = JSON.parse(e.postData.contents);
    bot.handleUpdate(update);
  }
  // Return OK to acknowledge Telegram's webhook
  return ContentService.createTextOutput("OK");
};
```

---

## 📚 Documentation & Guides

Explore the detailed guides in our Wiki to unlock the full potential of the Ultra Telegram Framework:

### 🚀 Getting Started
* **[Home](./Home.md)** — The main landing page with an overview and quick start examples.
* **[Migrating to UTF](./Migrating-to-UTF.md)** — A step-by-step guide to upgrading your bot from older or legacy scripts to UTF.
* **[Architecture](./Architecture.md)** — Understand the adapter-based design and how UTF runs seamlessly across different environments.
* **[Local Dev (Polling vs Webhooks)](./Local-Dev.md)** — Learn the best practices for running and testing your bot locally.
* **[Deploy to GAS](./Deploy-to-GAS.md)** — A comprehensive tutorial on hosting your bot serverless on Google Apps Script.
* **[Deploy to Cloudflare](./Edge-Computing.md)** — Instructions for deploying your bot to modern Edge runtimes like Cloudflare Workers.

### 🧠 Framework Deep Dive
* **[Core & Context](./Core-and-Context.md)** — Master the `TelegramBot` class and learn how to leverage the powerful `Context` object.
* **[Sessions & Storage](./Sessions-and-Storage.md)** — Explore memory, GAS Cache, and Hybrid storage adapters for managing user data.
* **[Middleware & Routing](./Middleware-and-Routing.md)** — Learn how to intercept, filter, and route incoming Telegram updates.
* **[Error Handling](./Error-Handling.md)** — Best practices for catching and managing API errors gracefully in production.

### 🧰 UI & Tools
* **[Inline Menus](./Inline-Menus.md)** — Build interactive, paginated inline keyboards with declarative state management.
* **[Wizard Scenes](./Scenes.md)** — Create multi-step forms and complex conversational flows using the Scene Manager.
* **[Handling Files](./Downloading-Files.md)** — A guide to working with Telegram files, buffers, and multipart data.

### 🔗 Resources
* **[TypeDoc API Reference](https://volodymyrdzola.github.io/ultra-tg-framework/)** — The complete, auto-generated TypeScript API documentation for all classes and methods.
---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](https://github.com/VolodymyrDzola/ultra-tg-framework?tab=MIT-1-ov-file) file for details.