# 🔘 Inline Menus

[![Interactive Demo](https://img.shields.io/badge/Play_with-Architecture-black?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB2aWV3Qm94PSIwIDAgMjQgMjQiIGZpbGw9Im5vbmUiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI%2BPHBhdGggZD0iTTEyIDguOTk5OTRMNC4wNjM4NiAxNC4xNTg0QzMuMzc2MDEgMTQuNjA1NSAzLjAzMjA5IDE0LjgyOTEgMi45MTI5NyAxNS4xMTI2QzIuODA4ODggMTUuMzYwMyAyLjgwODg4IDE1LjYzOTYgMi45MTI5NyAxNS44ODczTTEyIDguOTk5OTRMMTkuOTM2MSAxNC4xNTg0QzIwLjYyNCAxNC42MDU1IDIwLjk2NzkgMTQuODI5MSAyMS4wODcgMTUuMTEyNkMyMS4xOTExIDE1LjM2MDMgMjEuMTkxMSAxNS42Mzk2IDIxLjA4NyAxNS44ODczTTEyIDguOTk5OTRWMi40OTk5NE0xMiAxNC45OTk5TDQuMDYzODYgOS44NDE0NUMzLjM3NjAxIDkuMzk0MzUgMy4wMzIwOSA5LjE3MDggMi45MTI5NyA4Ljg4NzNDMi44MDg4OCA4LjYzOTU1IDIuODA4ODggOC4zNjAzMyAyLjkxMjk3IDguMTEyNThNMTIgMTQuOTk5OUwxOS45MzYxIDkuODQxNDVDMjAuNjI0IDkuMzk0MzUgMjAuOTY3OSA5LjE3MDggMjEuMDg3IDguODg3M0MyMS4xOTExIDguNjM5NTUgMjEuMTkxMSA4LjM2MDMzIDIxLjA4NyA4LjExMjU4TTEyIDE0Ljk5OTlWMjEuNDk5OU0yMS4yNzIgMTUuOTczMkwxMi44NzIgMjEuNDMzMkMxMi41NTY0IDIxLjYzODMgMTIuMzk4NSAyMS43NDA5IDEyLjIyODUgMjEuNzgwOEMxMi4wNzgyIDIxLjgxNjEgMTEuOTIxOCAyMS44MTYxIDExLjc3MTUgMjEuNzgwOEMxMS42MDE1IDIxLjc0MDkgMTEuNDQzNiAyMS42MzgzIDExLjEyOCAyMS40MzMyTDIuNzI4MDIgMTUuOTczMkMyLjQ2MjAxIDE1LjgwMDIgMi4zMjkwMSAxNS43MTM4IDIuMjMyNjUgMTUuNTk4NUMyLjE0NzM1IDE1LjQ5NjQgMi4wODMyNyAxNS4zNzgzIDIuMDQ0MTcgMTUuMjUxMkMyIDE1LjEwNzUgMiAxNC45NDg5IDIgMTQuNjMxNlY5LjM2ODI0QzIgOS4wNTA5OCAyIDguODkyMzUgMi4wNDQxNyA4Ljc0ODcxQzIuMDgzMjcgOC42MjE1NSAyLjE0NzM1IDguNTAzNDggMi4yMzI2NSA4LjQwMTRDMi4zMjkwMSA4LjI4NjA4IDIuNDYyMDEgOC4xOTk2MyAyLjcyODAyIDguMDI2NzNMMTEuMTI4IDIuNTY2NzNDMTEuNDQzNiAyLjM2MTU3IDExLjYwMTUgMi4yNTkgMTEuNzcxNSAyLjIxOTA5QzExLjkyMTggMi4xODM4MSAxMi4wNzgyIDIuMTgzODEgMTIuMjI4NSAyLjIxOTA5QzEyLjM5ODUgMi4yNTkgMTIuNTU2NCAyLjM2MTU3IDEyLjg3MiAyLjU2NjczTDIxLjI3MiA4LjAyNjczQzIxLjUzOCA4LjE5OTYzIDIxLjY3MSA4LjI4NjA4IDIxLjc2NzQgOC40MDE0QzIxLjg1MjcgOC41MDM0OCAyMS45MTY3IDguNjIxNTUgMjEuOTU1OCA4Ljc0ODcxQzIyIDguODkyMzUgMjIgOS4wNTA5OCAyMiA5LjM2ODI0VjE0LjYzMTZDMjIgMTQuOTQ4OSAyMiAxNS4xMDc1IDIxLjk1NTggMTUuMjUxMkMyMS45MTY3IDE1LjM3ODMgMjEuODUyNyAxNS40OTY0IDIxLjc2NzQgMTUuNTk4NUMyMS42NzEgMTUuNzEzOCAyMS41MzggMTUuODAwMiAyMS4yNzIgMTUuOTczMloiIHN0cm9rZT0id2hpdGUiIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIi8%2BPC9zdmc%2B)](https://codepen.io/volodymyrdzola/pen/WboGRpv)

Managing complex inline keyboards with raw `callback_data` strings quickly becomes unmaintainable as your bot grows. The Ultra Telegram Framework (UTF) introduces `InlineMenu` — a **page-based, declarative menu system** that handles state, navigation, and message editing automatically.

---

## 🎯 Why Use InlineMenu?

| Feature | Manual Approach | `InlineMenu` |
| :--- | :--- | :--- |
| **Button Routing** | Manual `bot.action('some_id', ...)` for each button. | Automatic — the menu middleware intercepts its own callback queries. |
| **Message Updates** | You must call `editMessageText` manually and track the message. | Automatic — `ctx.menu.setPage('id')` updates the message in place. |
| **Navigation** | You build and parse `callback_data` strings yourself. | Automatic — the `keyboard.menu()` helper generates navigation data. |
| **Back Buttons** | Manual state tracking and routing. | Built-in — set `{ back: 'parentPageId' }` in page options. |
| **Loading Spinner** | You must call `answerCallbackQuery` yourself. | Automatic — `setPage()` answers the callback query internally. |

---

## 🚀 Basic Example

Creating a working menu involves three steps: define the menu, register it as middleware, and trigger it.

```typescript
import { InlineMenu, InlineKeyboard, TelegramBot, NodeApiClient } from 'ultra-telegram-framework';

const bot = new TelegramBot(new NodeApiClient('TOKEN'));

// 1. Create a menu with a unique ID
const menu = new InlineMenu('settings');

// 2. Define a page
menu.page('main', (ctx) => ({
  text: '⚙️ Bot Settings:',
  keyboard: new InlineKeyboard()
    .text('🔔 Notifications', 'toggle_notify')
    .row()
    .text('🌍 Language', 'change_lang')
}));

// 3. Define button actions
menu.action('toggle_notify', async (ctx) => {
  await ctx.answerCbQuery('Notifications toggled!');
  // Re-render the current page to reflect changes
  await ctx.menu?.setPage('main');
});

// 4. Register the menu middleware
bot.use(menu.middleware());

// 5. Show the menu via a command
bot.command('settings', async (ctx) => {
  await ctx.menu?.setPage('main');
});
```

---

## 📄 Pages

A **page** is a combination of text content and an `InlineKeyboard`. Pages are defined using the `.page()` method on the `InlineMenu` instance.

### `.page(id, renderer, options?)`

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `id` | `string` | Unique identifier for the page within this menu. |
| `renderer` | `(ctx) => { text, keyboard }` | A function that returns the page content. Can be async. |
| `options` | `MenuPageOptions` | Optional settings like back button configuration. |

The renderer function receives the current `Context`, so you can build **dynamic, state-aware** pages:

```typescript
menu.page('profile', async (ctx) => {
  const name = ctx.session?.name || 'Unknown';
  const lang = ctx.session?.language || 'English';

  return {
    text: `👤 Your Profile:\n\nName: ${name}\nLanguage: ${lang}`,
    keyboard: new InlineKeyboard()
      .text('✏️ Edit Name', 'edit_name')
      .row()
      .text('🌍 Change Language', 'change_language')
  };
});
```

---

## 🗂️ Multi-Page Navigation

One of the most powerful features of `InlineMenu` is seamless navigation between pages. Use the `InlineKeyboard.menu()` method to create navigation buttons, and the framework handles the rest.

```mermaid
stateDiagram-v2
    [*] --> catalog: /shop command
    catalog --> electronics: .menu('Electronics')
    catalog --> clothing: .menu('Clothing')
    
    electronics --> catalog: Automatic "Back" button
    electronics --> buy: .action('buy_iphone')
    
    clothing --> catalog: Automatic "Back" button
    
    buy --> [*]: Complete
```

### Navigation Buttons

The `keyboard.menu(text, menuId, pageId)` method creates a button that, when pressed, automatically navigates to the specified page:

```typescript
const menu = new InlineMenu('shop');

// Main catalog page
menu.page('catalog', (ctx) => ({
  text: '🛒 Product Catalog:',
  keyboard: new InlineKeyboard()
    .menu('📱 Electronics', 'shop', 'electronics')
    .row()
    .menu('👕 Clothing', 'shop', 'clothing')
}));

// Electronics sub-page
menu.page('electronics', (ctx) => ({
  text: '📱 Electronics:',
  keyboard: new InlineKeyboard()
    .text('iPhone 16 - $999', 'buy_iphone')
    .row()
    .text('MacBook Pro - $2499', 'buy_macbook')
}), { back: 'catalog' }); // ← Automatic "⬅️ Back" button to 'catalog'

// Clothing sub-page
menu.page('clothing', (ctx) => ({
  text: '👕 Clothing:',
  keyboard: new InlineKeyboard()
    .text('T-Shirt - $25', 'buy_tshirt')
}), { back: 'catalog', backText: '⬅️ Return to catalog' });
```

### Automatic Back Button

When you set the `back` option on a page, the framework automatically appends a "⬅️ Back" button at the bottom of the keyboard. You can customize the text with `backText`.

```typescript
menu.page('details', renderer, {
  back: 'main',                  // Page ID to navigate back to
  backText: '← Return to Menu'  // Custom button text (default: "⬅️ Back")
});
```

---

## 🎮 Button Actions

Use `.action(pattern, handler)` (inherited from `Composer`) to define handlers for button presses. This works with exact strings or RegExp patterns:

```typescript
// Exact match
menu.action('buy_iphone', async (ctx) => {
  await ctx.answerCbQuery('Added to cart!');
  await ctx.menu?.setPage('cart');
});

// RegExp match — extract dynamic data
menu.action(/^buy_(.+)$/, async (ctx) => {
  const productId = ctx.callbackQuery?.data?.match(/^buy_(.+)$/)?.[1];
  await ctx.answerCbQuery(`Added ${productId} to cart!`);
});
```

---

## 🔧 The `ctx.menu` API

When the menu middleware is active, UTF injects a `ctx.menu` (`InlineMenuManager`) object into the context:

| Method | Description |
| :--- | :--- |
| `ctx.menu.setPage(pageId)` | Navigate to a page. If triggered by a button press, it edits the existing message. If triggered by a command, it sends a new message. Automatically answers the callback query. |
| `ctx.menu.url(pageId)` | Returns the raw `callback_data` string for a page (e.g., `menu:settings:main`). Useful for advanced custom routing. |

### Smart Behavior of `setPage()`

`setPage()` is context-aware:
- **From a callback query** (inline button press): It calls `editMessage()` + `answerCbQuery()` simultaneously. This updates the existing message in place and removes the loading spinner.
- **From a command** (no callback query): It calls `ctx.reply()` to send a new message with the menu.

```mermaid
sequenceDiagram
    participant U as User
    participant TG as Telegram API
    participant UTF as InlineMenu Middleware
    participant H as Page Renderer

    U->>TG: Presses "Electronics"
    TG->>UTF: callback_query (menu:shop:electronics)
    Note over UTF: Parse & intercept
    UTF->>H: Call page renderer
    H-->>UTF: { text, keyboard }
    UTF->>TG: editMessageText + answerCbQuery
    Note over TG: Spinner disappears,<br/>text updates
    TG-->>U: Updated interface
```

---

## 💡 Best Practices

### 1. Keep Menu IDs Unique
Every `InlineMenu` must have a completely unique ID string. This is how the framework knows which menu should handle which callback query. If two menus share the same ID, routing will break.

### 2. Register Middleware Early
Always register `menu.middleware()` via `bot.use()` **before** your fallback handlers. Otherwise, the menu won't be able to intercept its callback queries.

```typescript
// ✅ Correct order
bot.use(menu.middleware());
bot.on('callback_query', async (ctx) => {
  // Fallback for non-menu callbacks
});

// ❌ Wrong — the fallback handler catches everything first
bot.on('callback_query', async (ctx) => { /* ... */ });
bot.use(menu.middleware()); // Too late!
```

### 3. Always Answer Callback Queries
If you define a custom `.action()` handler, remember to call `ctx.answerCbQuery()` to dismiss the loading spinner on the button. `setPage()` does this automatically, but manual action handlers need it explicitly.

### 4. Combine with Sessions
For dynamic menus that change based on user state, combine `InlineMenu` with the [[Sessions & Storage|Sessions-and-Storage]] system. The renderer function has full access to `ctx.session`.