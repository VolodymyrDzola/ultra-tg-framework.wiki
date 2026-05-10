# 🧠 Core & Context

The **Core** layer is the foundation of the Ultra Telegram Framework (UTF). It contains the classes that handle every stage of processing a Telegram update: receiving the raw JSON, wrapping it in a developer-friendly object, routing it through middleware, and sending API responses.

---

## 🤖 `TelegramBot` — The Entry Point

The `TelegramBot` class is the central orchestrator. It extends `Composer`, which means it is both the bot instance *and* a fully-featured middleware router.

### Key Responsibilities

| Capability | Description |
| :--- | :--- |
| **Long Polling** | `bot.launch()` starts a continuous loop that fetches updates from Telegram. Best for local dev. |
| **Webhook Handling** | `bot.handleUpdate(update)` processes a single update received via an HTTP POST request. |
| **Adapter Agnostic** | Accepts any `BaseTelegramClient` adapter (`NodeApiClient`, `GasApiClient`, `WebApiClient`). |
| **Generics Support** | `TelegramBot<MyContext>` allows you to define a fully custom, type-safe context. |

### Initialization

```typescript
import { TelegramBot, NodeApiClient } from 'ultra-tg-framework';

const client = new NodeApiClient('YOUR_BOT_TOKEN');
const bot = new TelegramBot(client);
```

### Custom Context (Generics)

UTF uses a **hydration** approach for extending the context. Instead of creating a custom class, you define an interface and populate its fields via middleware:

```typescript
interface MyContext extends Context {
  db: Database;
  session: { step: number };
}

const bot = new TelegramBot<MyContext>(client);

// Hydration middleware
bot.use(async (ctx, next) => {
  ctx.db = new Database();
  ctx.session = { step: 0 };
  await next();
});
```

---

## 🧬 `Context` — The Update Wrapper

Every time Telegram sends an update, UTF creates a `Context` instance that wraps the raw JSON and provides convenient helper methods. The Context automatically resolves `chat_id` and `message_id`, so you never have to extract them manually.

### Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| `ctx.update` | `Update` | The raw Telegram Update object. |
| `ctx.message` | `MaybeInaccessibleMessage` | The unified message (from `message`, `edited_message`, `channel_post`, `callback_query.message`, `business_message`, `guest_message`). |
| `ctx.callbackQuery` | `CallbackQuery \| undefined` | The callback query data (if the update was triggered by an inline button press). |
| `ctx.api` | `TelegramBotApi` | Direct access to all raw Telegram Bot API methods. |
| `ctx.text` | `string \| undefined` | The message text or media caption. |
| `ctx.chatId` | `number \| undefined` | ID of the chat where the event occurred. |
| `ctx.from` | `User \| undefined` | The user who initiated the event. |
| `ctx.senderId` | `number \| undefined` | Shortcut for `ctx.from?.id`. |
| `ctx.payload` | `string` | Command arguments (e.g., for `/start ref_123`, returns `"ref_123"`). |
| `ctx.isMessageAccessible` | `boolean` | Whether the message is accessible (not deleted or inaccessible). |

### Reply Methods

| Method | Description |
| :--- | :--- |
| `ctx.reply(text, options?)` | Send a text reply to the current chat. |
| `ctx.replyWithKeyboard(text, keyboard)` | Send a message with an `InlineKeyboard` or `ReplyKeyboard`. |
| `ctx.replyWithInlineKeyboard(text, buttons)` | Send a message with an inline keyboard (accepts raw arrays or `InlineKeyboard`). |
| `ctx.replyWithPhoto(photo, options?)` | Send a photo (URL, `file_id`, or `InputFile`). |
| `ctx.replyWithVideo(video, options?)` | Send a video. |
| `ctx.replyWithDocument(document, options?)` | Send a document/file. |
| `ctx.replyWithLivePhoto(photo, livePhoto)` | Send a Live Photo (API 10.0). |
| `ctx.replyWithPoll(question, options)` | Send a poll or quiz. |
| `ctx.replyWithMediaGroup(media)` | Send an album (photo, video, audio, document mix). |
| `ctx.replyWithPaidMedia(starCount, media)` | Send media payable via Telegram Stars ⭐️. |
| `ctx.replyWithDraft(draftId, options?)` | Stream a temporary "draft" message (ideal for AI streaming). |
| `ctx.replyWithChatAction(action)` | Send a chat action status ("typing", "upload_photo", etc.). |
| `ctx.replyWithGame(shortName)` | Send a game. |
| `ctx.replyWithInvoice(params)` | Send an invoice for payments. |

### Edit & Delete Methods

| Method | Description |
| :--- | :--- |
| `ctx.editMessage(text, options?)` | Edit the text of the current message. |
| `ctx.editCaption(caption, options?)` | Edit the caption of a media message. |
| `ctx.editReplyMarkup(markup?)` | Change only the inline keyboard of the current message. |
| `ctx.deleteMessage()` | Delete the current message. |

### Interaction Methods

| Method | Description |
| :--- | :--- |
| `ctx.answerCbQuery(text?)` | Answer a callback query (removes the loading spinner). Accepts a string shorthand or a full params object. |
| `ctx.react(reactions)` | React to the current message with emoji. |
| `ctx.deleteReaction(options?)` | Remove a specific reaction from the current message. |
| `ctx.deleteAllReactions(options?)` | Remove all reactions of a user in the current chat. |
| `ctx.forwardTo(chatId)` | Forward the current message to another chat. |
| `ctx.copyTo(chatId)` | Copy the current message to another chat (without "Forwarded from" header). |
| `ctx.sendGift(giftId, options?)` | Send a gift to the current user. |
| `ctx.answerGuest(result)` | Answer a Guest Mode query. |

### Payments & Games

| Method | Description |
| :--- | :--- |
| `ctx.answerShippingQuery(ok, options?)` | Answer a shipping query. |
| `ctx.answerPreCheckoutQuery(ok, errorMessage?)` | Answer a pre-checkout query. |
| `ctx.setGameScore(score, options?)` | Set a game high score. |
| `ctx.getGameHighScores()` | Get the high scores table. |

### Chat Administration

| Method | Description |
| :--- | :--- |
| `ctx.getAdministrators()` | Get a list of chat administrators. |
| `ctx.getMember(userId)` | Get information about a specific chat member. |
| `ctx.leaveChat()` | Leave the current group/channel. |

---

## ⌨️ Keyboards

UTF ships with fluent builders for creating Telegram keyboards without dealing with raw JSON.

### `InlineKeyboard` (Buttons Under Messages)

```typescript
import { InlineKeyboard } from 'ultra-tg-framework';

const keyboard = new InlineKeyboard()
  .text('👍 Like', 'like_callback')
  .text('👎 Dislike', 'dislike_callback')
  .row()
  .url('🌐 Website', 'https://example.com')
  .row()
  .webApp('📱 Open App', 'https://app.example.com');

await ctx.reply('Rate this bot:', { reply_markup: keyboard });
```

**Available Methods:** `.text()`, `.url()`, `.webApp()`, `.loginUrl()`, `.switchInlineQuery()`, `.switchInlineCurrentChat()`, `.switchInlineChosenChat()`, `.copyText()`, `.game()`, `.pay()`, `.menu()`.

**Styling:** `.customEmoji(emojiId)` adds a custom emoji icon. `.style('danger' | 'success' | 'primary')` sets the button color.

### `ReplyKeyboard` (Buttons Replacing the Phone Keyboard)

```typescript
import { ReplyKeyboard } from 'ultra-tg-framework';

const keyboard = new ReplyKeyboard()
  .text('📞 Share Contact').requestContact('📱 Phone')
  .row()
  .requestLocation('📍 Send Location')
  .resized()        // Fit keyboard to content
  .oneTime()         // Hide after first press
  .placeholder('Choose an option...');

await ctx.reply('What would you like to share?', { reply_markup: keyboard });
```

**Static Helpers:** `ReplyKeyboard.remove()` removes the keyboard. `ReplyKeyboard.forceReply()` forces a reply from the user.

---

## 📡 `BaseTelegramClient` — The Transport Layer

At the lowest level, `BaseTelegramClient` is an abstract class that defines the contract for making HTTP requests to the Telegram API. Each adapter implements the `callApi<T>(method, payload)` method according to its environment.

The `raw` property on the client returns a `Proxy` object that dynamically dispatches any method call (e.g., `client.raw.sendMessage(...)`) to the underlying `callApi` transport. This means you have full, type-safe access to every Telegram Bot API method.

---

## 🔄 The Update Lifecycle

```mermaid
graph LR
    A[Telegram] -->|JSON Update| B[Adapter]
    B --> C[TelegramBot.handleUpdate]
    C --> D[Context Created]
    D --> E[Middleware Chain]
    E --> F{Scene Active?}
    F -->|Yes| G[SceneManager → WizardScene Step]
    F -->|No| H[Command / Filter Handler]
    G --> I[ctx.reply / ctx.api.*]
    H --> I
    I --> B
```

1. **Ingestion:** The adapter receives a JSON update from Telegram (via Polling or Webhook).
2. **Context Creation:** `TelegramBot` creates a `Context` instance, populating `message`, `callbackQuery`, `api`, etc.
3. **Middleware Execution:** The update flows through all registered middleware (session loading, auth checks, logging).
4. **Routing:** The `Composer` matches the update against registered filters (`.command()`, `.on()`, `.action()`).
5. **Scene Interception:** If the user is inside a `WizardScene`, the `Stage` intercepts the update and routes it to the current step.
6. **Response:** The handler calls `ctx.reply()` or `ctx.api.*`, which delegates to the adapter for the actual HTTP request.

# 🧬 Context — The Update Wrapper

Every time Telegram sends an update to your bot, the Ultra Telegram Framework (UTF) wraps the raw JSON in a `Context` object. This object travels through your entire middleware chain and provides a rich, developer-friendly API that abstracts away the complexity of the Telegram Bot API.

---

## 🎯 Why Context?

Without Context, replying to a message requires manually extracting IDs and constructing payloads:

```typescript
// ❌ Raw API — verbose and error-prone
api.sendMessage({
  chat_id: update.message.chat.id,
  text: 'Hello!',
  reply_parameters: { message_id: update.message.message_id }
});
```

With Context, the same operation becomes a single method call:

```typescript
// ✅ UTF Context — clean and concise
await ctx.reply('Hello!');
```

The Context automatically resolves `chat_id`, `message_id`, and `user_id` from the incoming update, regardless of whether it was a regular message, a channel post, a business message, or a callback query.

---

## 📦 Properties

### Core Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| `ctx.update` | `Update` | The raw, immutable Telegram Update object. |
| `ctx.message` | `MaybeInaccessibleMessage \| undefined` | The unified message, automatically extracted from `message`, `edited_message`, `channel_post`, `callback_query.message`, `business_message`, `guest_message`, etc. |
| `ctx.callbackQuery` | `CallbackQuery \| undefined` | Present when the update was triggered by an inline button press. |
| `ctx.api` | `TelegramBotApi` | Direct, type-safe access to **all** Telegram Bot API methods. |

### Smart Getters

| Getter | Type | Description |
| :--- | :--- | :--- |
| `ctx.chatId` | `number \| undefined` | The chat where the event occurred. Extracted from messages, chat member updates, or join requests. |
| `ctx.from` | `User \| undefined` | The user who initiated the event. Sourced from the message, callback query, inline query, or chat member update. |
| `ctx.senderId` | `number \| undefined` | Shortcut for `ctx.from?.id`. |
| `ctx.text` | `string \| undefined` | **Smart getter:** returns the message text OR the media caption. Works for text messages, photos with captions, videos with captions, etc. |
| `ctx.payload` | `string` | Command arguments. For `/start ref_123`, returns `"ref_123"`. For `/start`, returns `""`. |
| `ctx.isMessageAccessible` | `boolean` | Whether the message can be read/replied to (not an `InaccessibleMessage` with `date === 0`). |

---

## 💬 Reply Methods

All reply methods automatically resolve the target `chat_id` and include `reply_parameters` when possible.

| Method | Return Type | Description |
| :--- | :--- | :--- |
| `ctx.reply(text, options?)` | `Promise<Message>` | Send a text reply. |
| `ctx.replyWithKeyboard(text, keyboard, options?)` | `Promise<Message>` | Send text with an `InlineKeyboard` or `ReplyKeyboard`. Automatically calls `.build()`. |
| `ctx.replyWithInlineKeyboard(text, buttons, options?)` | `Promise<Message>` | Send text with inline buttons (raw arrays or `InlineKeyboard`). |
| `ctx.replyWithPhoto(photo, options?)` | `Promise<Message>` | Send a photo (URL, `file_id`, or `InputFile`). |
| `ctx.replyWithVideo(video, options?)` | `Promise<Message>` | Send a video. |
| `ctx.replyWithDocument(doc, options?)` | `Promise<Message>` | Send a document/file. |
| `ctx.replyWithLivePhoto(photo, livePhoto, options?)` | `Promise<Message>` | Send a Live Photo (Bot API 10.0). |
| `ctx.replyWithPoll(question, options, extra?)` | `Promise<Message>` | Send a poll or quiz. Options can be plain strings or `InputPollOption` objects. |
| `ctx.replyWithMediaGroup(media, options?)` | `Promise<Message[]>` | Send an album (photos, videos, audio, documents). |
| `ctx.replyWithPaidMedia(starCount, media, options?)` | `Promise<Message>` | Send media payable via Telegram Stars ⭐️. |
| `ctx.replyWithDraft(draftId, options?)` | `Promise<boolean>` | Stream a temporary draft message (AI-style). Lives for 30 seconds. |
| `ctx.replyWithChatAction(action)` | `Promise<boolean>` | Send chat action status (`"typing"`, `"upload_photo"`, etc.). |
| `ctx.replyWithInvoice(params)` | `Promise<Message>` | Send a payment invoice. |
| `ctx.replyWithGame(shortName, options?)` | `Promise<Message>` | Send a game. |
| `ctx.sendGift(giftId, options?)` | `Promise<boolean>` | Send a Star Gift to the current user. |

---

## ✏️ Edit & Delete Methods

These methods require the message to be accessible (not deleted or inaccessible).

| Method | Return Type | Description |
| :--- | :--- | :--- |
| `ctx.editMessage(text, options?)` | `Promise<Message \| boolean>` | Edit the text of the current message. |
| `ctx.editCaption(caption, options?)` | `Promise<Message \| boolean>` | Edit the caption of a media message. |
| `ctx.editReplyMarkup(markup?)` | `Promise<Message \| boolean>` | Change only the inline keyboard. Pass `undefined` to remove it. |
| `ctx.deleteMessage()` | `Promise<boolean>` | Delete the current message. |

---

## 🔄 Forwarding & Copying

| Method | Return Type | Description |
| :--- | :--- | :--- |
| `ctx.forwardTo(chatId)` | `Promise<Message>` | Forward the current message to another chat (with "Forwarded from" header). |
| `ctx.copyTo(chatId)` | `Promise<MessageId>` | Copy the current message (without "Forwarded from" header). |

---

## 🎛️ Interaction Methods

| Method | Return Type | Description |
| :--- | :--- | :--- |
| `ctx.answerCbQuery(params?)` | `Promise<boolean>` | Answer a callback query. Accepts a `string` (shorthand for notification text), a full params object, or nothing. Removes the loading spinner. |
| `ctx.react(reactions)` | `Promise<boolean>` | React to the current message with emoji. Example: `[{ type: 'emoji', emoji: '👍' }]`. |
| `ctx.deleteReaction(options?)` | `Promise<boolean>` | Remove a specific reaction from the message. Defaults to the current user. |
| `ctx.deleteAllReactions(options?)` | `Promise<boolean>` | Remove all reactions of a user in the chat. |
| `ctx.answerGuest(result, options?)` | `Promise<SentGuestMessage>` | Answer a Guest Mode query. |

---

## 💳 Payments

| Method | Description |
| :--- | :--- |
| `ctx.answerShippingQuery(ok, options?)` | Answer a shipping query with approval or rejection. |
| `ctx.answerPreCheckoutQuery(ok, errorMessage?)` | Answer a pre-checkout query. |

---

## 🎮 Games

| Method | Description |
| :--- | :--- |
| `ctx.replyWithGame(shortName, options?)` | Send a game to the current chat. |
| `ctx.setGameScore(score, options?)` | Set a game high score for the current user. |
| `ctx.getGameHighScores()` | Get the high scores table. |

---

## 👥 Chat Administration

| Method | Description |
| :--- | :--- |
| `ctx.getAdministrators()` | Get a list of chat administrators. |
| `ctx.getMember(userId)` | Get info about a specific chat member. |
| `ctx.leaveChat()` | Leave the current group/channel. |

---

## 🚀 Extending Context (Generics)

UTF uses a **hydration** approach: instead of subclassing `Context`, you define an interface and populate fields via middleware.

```typescript
import { Context, TelegramBot, NodeApiClient } from 'ultra-tg-framework';

// 1. Define your custom context shape
interface MyContext extends Context {
  session: { step: number; data: Record<string, any> };
  db: DatabaseClient;
  isAdmin: boolean;
}

// 2. Pass it as a generic
const bot = new TelegramBot<MyContext>(new NodeApiClient('TOKEN'));

// 3. Hydrate the context in middleware
bot.use(async (ctx, next) => {
  ctx.db = new DatabaseClient();
  ctx.isAdmin = ctx.from?.id === 123456789;
  await next();
});

// 4. All downstream handlers have full type-safe access
bot.command('admin', async (ctx) => {
  if (!ctx.isAdmin) return ctx.reply('Access denied.');
  const stats = await ctx.db.getStats();
  await ctx.reply(`Users: ${stats.total}`);
});
```

---

## 🧠 The `ctx.api` Escape Hatch

While Context helpers cover common use cases, `ctx.api` gives you direct access to **every** Telegram Bot API method with full type safety:

```typescript
// Direct API access for methods not wrapped by Context
const chatInfo = await ctx.api.getChat({ chat_id: ctx.chatId! });
const botInfo = await ctx.api.getMe();
const stickerSet = await ctx.api.getStickerSet({ name: 'MyStickers' });

// Set bot commands
await ctx.api.setMyCommands({
  commands: [
    { command: 'start', description: 'Start the bot' },
    { command: 'help', description: 'Show help' }
  ]
});
```

---

## 💡 Usage Examples

### Unified Text & Caption Handling

The smart `ctx.text` getter works for both text messages and media captions:

```typescript
bot.use(async (ctx, next) => {
  // This fires for BOTH: "Hello" as text AND "Hello" as photo caption
  if (ctx.text === 'secret') {
    await ctx.reply('🔐 Secret access granted!');
    return;
  }
  await next();
});
```

### Callback Query with Message Editing

```typescript
bot.action('confirm_order', async (ctx) => {
  await ctx.answerCbQuery('Order confirmed! ✅');
  await ctx.editMessage('✅ Your order has been confirmed. We will notify you when it ships.');
  await ctx.editReplyMarkup(); // Remove the inline keyboard
});
```

### AI Streaming with Drafts

```typescript
bot.command('ai', async (ctx) => {
  const draftId = Date.now();

  // Show a temporary "thinking" message
  await ctx.replyWithDraft(draftId, { text: '🤔 Thinking...' });

  // Simulate LLM processing
  const response = await generateAIResponse(ctx.text);

  // Send the final response (the draft auto-expires after 30s)
  await ctx.reply(response);
});
```