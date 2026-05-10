# 🏗 Architecture of Ultra Telegram Framework (UTF)

The Ultra Telegram Framework is built on the core principle of **Separation of Concerns**. Its primary goal is to decouple the bot's logic from the underlying network environment (Node.js, Google Apps Script, Edge Workers, etc.).

This modular design ensures that you can write your bot once and deploy it anywhere.

---

## 🌓 The Four Architectural Layers

The framework is structured into four distinct layers that handle the lifecycle of a Telegram update.

### 1. Network Layer (Adapters)
Unlike traditional Node-centric frameworks, UTF does not hardcode HTTP requests using a specific library (like `axios` or Node's `http` module). Instead, it delegates all communication with the Telegram API to **Client Adapters**.

* **`BaseTelegramClient`**: An abstract base class that defines the contract for making Telegram API calls.
* **`NodeApiClient`**: Optimized for Node.js 18+. It uses native `fetch` and features an exclusive `enableWebhookReply()` method that optimizes response times by hijacking the HTTP webhook response.
* **`GasApiClient`**: Built exclusively for Google Apps Script. It uses Google's synchronous `UrlFetchApp`, allowing the bot to run natively in a serverless GAS environment without async/await compilation issues.
* **`WebApiClient`**: A universal client for Edge environments like Cloudflare Workers, Vercel Edge, Deno, and Bun.

### 2. The Engine (`TelegramBot`)
The **`TelegramBot`** class is the brain of the framework. Its responsibilities include:
* **Update Management**: Fetching updates from Telegram (via Long Polling) or receiving them via Webhook payloads.
* **Initialization**: Wrapping the raw Telegram JSON update into a powerful `Context` object.
* **Execution**: Passing the Context into the middleware chain and routing it to the appropriate handlers.

### 3. Abstraction Layer (`Context`)
The **`Context`** (`ctx`) object wraps the raw incoming update and provides a developer-friendly API.
Instead of manually extracting chat IDs and passing them to every API call, the Context automatically infers the target. For example, `ctx.reply('Hello')` automatically knows which chat triggered the update and routes the message accordingly.

### 4. Routing & Middleware (`Composer`)
The **`Composer`** class handles the filtering and routing of updates.
* **Middleware**: Functions that intercept updates before they reach your final handlers. Useful for authentication, session management, or logging. They receive the `ctx` object and a `next()` function to pass control down the chain.
* **Filters & Routers**: Methods like `bot.on('message:text')` or `bot.command('start')` allow you to easily filter the incoming stream of updates.

---

## 🔄 The Update Lifecycle

1.  **Ingestion**: The Adapter receives an update (via Polling or a Webhook).
2.  **Context Creation**: `TelegramBot` parses the payload and creates a `Context` instance.
3.  **Middleware Chain**: The update flows through registered middleware (e.g., Session data is loaded from the database).
4.  **Handler Execution**: The specific matched route (a command, a text handler, or an inline button action) is executed.
5.  **Response**: The bot calls an API method (e.g., `ctx.reply()`). The Adapter formats this request (automatically creating `FormData` for files if needed) and sends it to Telegram.

---

## 💾 Persistence (Sessions & Storage)

State management is crucial for complex conversational bots. UTF provides environment-specific storage adapters out of the box:
* **`MemoryStorage`**: In-RAM storage. Perfect for local development or long-running Node.js polling bots.
* **`PropertiesStorage`**: Uses Google Apps Script's `PropertiesService` for persistent, long-term storage.
* **`GasHybridStorage`**: A unique solution for GAS that combines the blazing speed of `CacheService` with the persistence of `PropertiesService` to minimize latency and avoid API quota limits.

---

## 🎭 State Machine (Scenes & Wizards)

To manage multi-step conversations (like data collection forms or complex onboarding), UTF includes a built-in Scene system:
* **`SceneManager`**: A middleware component that tracks which scene the user is currently in.
* **`WizardScene`**: A linear, step-by-step scene. It saves the user's "cursor" (current step) in the session and advances sequentially as the user provides input.

---

## 🔘 Declarative UI (Inline Menus)

UTF reimagines inline keyboards with a **Page-Based Menu System** (`InlineMenu`).
Instead of manually editing messages and handling raw callback query strings:
* **Pages**: You define UI states as "pages" (a combination of text and an `InlineKeyboard`).
* **Actions**: You define button actions that automatically manage the state.
* **Auto-Navigation**: The framework parses `callback_data` (e.g., `menu:settings:page2`) and seamlessly edits the message to display the correct page without writing routing logic.

---

## 🦾 AI-Ready (Message Streaming)

Designed for the AI era, UTF introduces the `ctx.replyWithDraft()` method. 
When streaming generated text from an LLM (like OpenAI or Gemini), repeatedly calling `editMessageText` will quickly trigger Telegram's `429 Too Many Requests` rate limits. The Draft system automatically debounces your edits and manages API limits, allowing you to simulate a smooth typing/streaming effect safely.