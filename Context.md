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

## 🧩 Modular Sub-contexts

To keep autocompletion clean and code well-organized, specific methods for Channels, Groups, and Games are grouped into lazy-loaded sub-contexts:

### 📢 Channel Sub-context (`ctx.channel`)
Provides operations specific to channels. It automatically resolves the channel's `chat_id` and is backward-compatible.
- `ctx.channel.postMessage(text, options?)` — Post a message to the channel.
- `ctx.channel.editPost(text, options?)` — Edit a posted message.
- `ctx.channel.deletePost(messageId?)` — Delete a post.
- `ctx.channel.approveJoinRequest(userId)` — Approve a chat join request.
- `ctx.channel.declineJoinRequest(userId)` — Decline a chat join request.
- `ctx.channel.sendJoinRequestWebApp(userId, webAppUrl, options?)` — Show a Mini App to the user for joining requests.
- `ctx.channel.answerJoinRequestQuery(queryId, approve, options?)` — Answer a join request query.
- `ctx.channel.createInviteLink(options?)` — Create a new invite link.
- `ctx.channel.editInviteLink(inviteLink, options?)` — Edit an existing invite link.
- `ctx.channel.revokeInviteLink(inviteLink)` — Revoke an invite link.
- `ctx.channel.getMemberCount()` — Get the channel's subscriber count.
- `ctx.channel.getMember(userId)` — Get subscriber info.
- `ctx.channel.promote(userId, permissions?)` — Promote a user in the channel.
- `ctx.channel.setPostAuthorName(authorName)` — Set the author name for posts.
- `ctx.channel.approveSuggestedPost(options?)` — Approve a suggested post.

### 👥 Group Sub-context (`ctx.group`)
Provides operations for groups and supergroups (including Forums and Topic management).
- **Forums & Topics**:
  - `ctx.group.createForumTopic(name, options?)` — Create a forum topic.
  - `ctx.group.editForumTopic(messageThreadId, options?)` — Edit a forum topic.
  - `ctx.group.closeForumTopic(messageThreadId)` — Close a forum topic.
  - `ctx.group.reopenForumTopic(messageThreadId)` — Reopen a closed forum topic.
  - `ctx.group.deleteForumTopic(messageThreadId)` — Delete a forum topic.
  - `ctx.group.editGeneralForumTopic(name)` — Edit the name of the General forum topic.
  - `ctx.group.closeGeneralForumTopic()` — Close the General forum topic.
  - `ctx.group.reopenGeneralForumTopic()` — Reopen the General forum topic.
  - `ctx.group.hideGeneralForumTopic()` — Hide the General forum topic.
  - `ctx.group.unhideGeneralForumTopic()` — Unhide the General forum topic.
  - `ctx.group.unpinAllForumTopicMessages(messageThreadId)` — Unpin all messages in a topic.
  - `ctx.group.unpinAllGeneralForumTopicMessages()` — Unpin all messages in the General topic.
  - `ctx.group.getForumTopicIconStickers()` — Get custom emoji stickers for topic icons.
- **Moderation & Permissions**:
  - `ctx.group.ban(userId, options?)` — Ban a user from the group.
  - `ctx.group.unban(userId, options?)` — Unban a user.
  - `ctx.group.restrict(userId, permissions, options?)` — Restrict a member's permissions.
  - `ctx.group.promote(userId, permissions?)` — Promote a member to administrator.
  - `ctx.group.setPermissions(permissions, options?)` — Set default chat permissions.
  - `ctx.group.banSenderChat(senderChatId)` — Ban a channel/chat from posting in the group.
  - `ctx.group.unbanSenderChat(senderChatId)` — Unban a channel/chat.
- **Group Settings & Profile**:
  - `ctx.group.setTitle(title)` — Change group title.
  - `ctx.group.setDescription(description)` — Change group description.
  - `ctx.group.setPhoto(photo)` — Change group photo.
  - `ctx.group.deletePhoto()` — Delete group photo.
  - `ctx.group.setStickerSet(stickerSetName)` — Set group sticker set.
  - `ctx.group.deleteStickerSet()` — Remove group sticker set.
  - `ctx.group.setCustomTitle(userId, customTitle)` — Set a custom title for an admin.
- **Reactions**:
  - `ctx.group.setMessageReaction(reactions, options?)` — Set a reaction on a message in the group.
  - `ctx.group.deleteMessageReaction(options?)` — Remove the bot's reaction from a message.
  - `ctx.group.deleteAllMessageReactions(options?)` — Remove all reactions for a user.

### 🎮 Game Sub-context (`ctx.game`)
Provides helper methods for sending and managing games.
- `ctx.game.replyWithGame(shortName, options?)` — Send a game.
- `ctx.game.setScore(userId, score, options?)` — Set a game high score for the user.
- `ctx.game.getHighScores(userId, options?)` — Get high scores for the user.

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
| `ctx.replyWithLivePhoto(photo, livePhoto, options?)` | `Promise<Message>` | Send a Live Photo (Bot API 10.1). |
| `ctx.replyWithPoll(question, pollOptions, options?)` | `Promise<Message>` | Send a poll or quiz. `pollOptions` can be plain strings or `InputPollOption` objects. |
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
import { Context, TelegramBot, NodeApiClient } from 'ultra-telegram-framework';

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

---

*For details on the `TelegramBot` class, keyboards, and adapters, see the [Core](https://github.com/VolodymyrDzola/ultra-telegram-framework/wiki/Core) page.*
