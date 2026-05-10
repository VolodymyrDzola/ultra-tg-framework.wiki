# 🚀 Ultra Telegram Framework (UTF)

**Ultra Telegram Framework (UTF)** is a lightweight, modular, and strictly typed framework for building Telegram bots in TypeScript. It is specifically engineered to run seamlessly across multiple environments: from classic **Node.js** servers to **Google Apps Script (GAS)** and **Edge Computing** (Cloudflare Workers, Bun, Vercel).

## ✨ Key Features

- 🌍 **Multi-Runtime Architecture:** Specialized API adapters (`NodeApiClient`, `GasApiClient`, `WebApiClient`) ensure your bot's core logic runs anywhere without modification.
- 🔘 **Declarative UI:** Build complex, multi-page inline keyboards effortlessly with our state-based `InlineMenu` routing system.
- 🤖 **AI-Ready:** Exclusive `replyWithDraft` support allows you to simulate real-time AI typing and message streaming natively in Telegram.
- 🛡 **Strictly Typed:** 100% TypeScript coverage for all Telegram API methods and objects. Enjoy perfect IDE IntelliSense.
- 🪶 **Modern & Fast:** Built on modern Web Fetch API standards, keeping the framework incredibly fast with minimal overhead.

## 📦 Installation

```bash
npm install ultra-tg-framework

```

## 🏁 Quick Start (Node.js)

Here is a minimal example using the Node.js adapter with long polling:

```typescript
import { TelegramBot, NodeApiClient } from 'ultra-tg-framework';

// 1. Initialize the specific client and the bot
const client = new NodeApiClient('YOUR_BOT_TOKEN');
const bot = new TelegramBot(client);

// 2. Register commands
bot.command('start', async (ctx) => {
  await ctx.reply('Hello! I am powered by Ultra Telegram Framework 🚀');
});

// 3. Listen to text messages
bot.on('text', async (ctx) => {
  await ctx.reply(`You said: ${ctx.text}`);
});

// 4. Launch the bot
bot.launch();
console.log('Bot is running!');

```

## 📚 Documentation & Guides

Explore the Wiki to learn how to unlock the full potential of UTF:

* **[[Core Concepts & Context](https://gemini.google.com/gem/coding-partner/Context.md)](Context.md)** — Understand the `bot` engine and the `ctx` object.
* **[[Inline Menus](https://www.google.com/search?q=InlineMenu.md)](https://www.google.com/search?q=InlineMenu.md)** — Learn how to build declarative multi-page interactive menus.
* **[[Deploying to Google Apps Script](https://www.google.com/search?q=DEPLOY_GAS.md)](https://www.google.com/search?q=DEPLOY_GAS.md)** — Run your bot for free on Google's serverless infrastructure.
* **[[Session Management](https://gemini.google.com/gem/coding-partner/Session.md)](Session.md)** — Handle user states with `MemoryStorage` or `GasHybridStorage`.
* **[[Wizard Scenes](https://www.google.com/search?q=Wizard-Scenes.md)](https://www.google.com/search?q=Wizard-Scenes.md)** — Create step-by-step interactive user flows and forms.
* **[[Edge Computing](https://www.google.com/search?q=Edge-Computing.md)](https://www.google.com/search?q=Edge-Computing.md)** — Deploying to Cloudflare Workers and Webhooks.

---

*Built with ❤️ for the TypeScript community.*
