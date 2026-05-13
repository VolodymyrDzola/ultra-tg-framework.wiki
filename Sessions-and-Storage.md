# 💾 Sessions & Storage

In Telegram bot development, each incoming update is completely independent — the bot has no built-in memory. **Sessions** bridge this gap by providing persistent or temporary state for each user (or chat), enabling complex features like multi-step forms, shopping carts, and user preferences.

The Ultra Telegram Framework (UTF) provides a robust, fully-typed session system with specialized storage adapters designed for different environments.

---

## 🚀 How Sessions Work

To enable sessions, register the `sessionManager()` middleware and provide a storage engine. UTF automatically injects a `ctx.session` object into your context, loads data before your handlers run, and saves it after they finish.

```typescript
import { TelegramBot, NodeApiClient, sessionManager, MemoryStorage } from 'ultra-telegram-framework';
import { Context } from 'ultra-telegram-framework';

// 1. Define your session data shape
interface MyContext extends Context {
  session: {
    counter: number;
    language?: string;
  };
}

const bot = new TelegramBot<MyContext>(new NodeApiClient('TOKEN'));

// 2. Register the session middleware with a storage backend
bot.use(sessionManager({
  initial: () => ({ counter: 0 }),  // Default state for new users
  storage: new MemoryStorage()       // Storage engine
}));

// 3. Use ctx.session in your handlers
bot.command('count', async (ctx) => {
  ctx.session.counter++;
  await ctx.reply(`You called this command ${ctx.session.counter} times!`);
});
```

### How the Lifecycle Works

1. **Before handlers:** UTF generates a session key (default: `chatId:userId`) and loads data from storage.
2. **During handlers:** Your code reads/writes `ctx.session` freely.
3. **After handlers:** UTF saves the modified session data back to storage.
4. **Deletion:** If you set `ctx.session = null`, UTF deletes the session from storage entirely.

---

## 📦 Built-in Storage Adapters

### 1. `MemoryStorage` — In-Memory (Node.js / Edge)

Stores session data in a JavaScript `Map` in RAM. Extremely fast, but **volatile** — all data is lost when the process restarts.

```typescript
import { sessionManager, MemoryStorage } from 'ultra-telegram-framework';

bot.use(sessionManager({ storage: new MemoryStorage() }));
```

**Best for:** Local development, simple polling bots, or stateless Edge workers where you only need session data within a single request lifecycle.

---

### 2. `PropertiesStorage` — Google Apps Script (Persistent)

Uses Google's `PropertiesService` for reliable, persistent key-value storage. Data survives script restarts and is available across all executions.

```typescript
import { sessionManager, PropertiesStorage } from 'ultra-telegram-framework';

bot.use(sessionManager({
  storage: new PropertiesStorage()
}));
```

**Characteristics:**
- ✅ Persistent — data never disappears unexpectedly.
- ⚠️ Relatively slow compared to CacheService.
- ⚠️ Limits: max 9 KB per value, 500 KB total per script.

---

### 3. `CacheStorage` — Google Apps Script (Fast, Volatile)

Uses Google's `CacheService` for blazing-fast reads and writes. However, data can be evicted at any time and has a maximum TTL of 6 hours (21,600 seconds).

```typescript
import { sessionManager, CacheStorage } from 'ultra-telegram-framework';

bot.use(sessionManager({
  storage: new CacheStorage()
}));
```

**Characteristics:**
- ✅ Very fast.
- ⚠️ Data may disappear before the TTL expires (Google can evict cache entries under memory pressure).
- ⚠️ Not suitable for critical data (like WizardScene progress).

---

### 4. `GasHybridStorage` — Google Apps Script (Best of Both Worlds) 🌟

This is UTF's exclusive solution for the GAS platform. It elegantly combines both Google services under the hood:

```typescript
import { sessionManager, GasHybridStorage } from 'ultra-telegram-framework';

bot.use(sessionManager({
  storage: new GasHybridStorage()
}));
```

**How it works:**

| Operation | Behavior |
| :--- | :--- |
| **Read** | Tries `CacheService` first (fast path). If cache miss, falls back to `PropertiesService`. |
| **Write** | Writes to **both** `CacheService` and `PropertiesService` simultaneously. |
| **Delete** | Deletes from **both** services. |

```mermaid
graph TD
    subgraph Read Operation
        R[get key] --> C1{In Cache?}
        C1 -->|Yes - Fast| D1[Return Data]
        C1 -->|No - Miss| P1{In Properties?}
        P1 -->|Yes - Slow| D2[Return Data &<br/>Restore Cache]
        P1 -->|No| D3[Return Undefined]
    end

    subgraph Write Operation
        W[set key, value] --> C2[Write to CacheService]
        W --> P2[Write to PropertiesService]
    end

    style C1 fill:#0284c7,stroke:#38bdf8,color:#fff
    style P1 fill:#1e293b,stroke:#334155,color:#fff
```

**Why this matters:** If the cache is evicted (e.g., during a long WizardScene flow), the data is safely recovered from Properties. But for most requests, the fast cache is used, keeping latency low.

**Configuration:**

```typescript
new GasHybridStorage({
  cache: CacheService.getScriptCache(),        // Default
  properties: PropertiesService.getScriptProperties(), // Default
  ttl: 21600,       // Cache TTL in seconds (6 hours default)
  prefix: 'session:' // Key prefix (default)
});
```

---

## 🛠 Building Custom Storage Adapters

UTF's session system is fully abstracted behind the `Storage<T>` interface. If you need a database-backed storage (Redis, MongoDB, PostgreSQL, etc.), simply implement the interface:

```typescript
import { Storage } from 'ultra-telegram-framework';

export class RedisStorage<T> implements Storage<T> {
  constructor(private redis: RedisClient) {}

  async get(key: string): Promise<T | undefined> {
    const raw = await this.redis.get(key);
    return raw ? JSON.parse(raw) : undefined;
  }

  async set(key: string, value: T): Promise<void> {
    await this.redis.set(key, JSON.stringify(value));
  }

  async delete(key: string): Promise<void> {
    await this.redis.del(key);
  }
}
```

Then swap it in:

```typescript
bot.use(sessionManager({ storage: new RedisStorage(redisClient) }));
```

**Zero changes to your bot logic, scenes, or menus are required.**

---

## 🔑 Session Keys & Scoping

By default, sessions are keyed by `chatId:userId`. This means:
- A user has **different** session data in a private chat vs. a group chat.
- Different users in the same group have **independent** sessions.

You can customize the key generation logic:

```typescript
bot.use(sessionManager({
  storage: new MemoryStorage(),
  // Key by user only (shared across all chats)
  getSessionKey: (ctx) => ctx.from?.id?.toString()
}));
```

---

## 🎭 Sessions & Scenes

When using `WizardScene`, the scene's internal state (current step index and `ctx.scene.state`) is stored inside the session under a special `__scene` key. When `ctx.scene.leave()` is called, this data is automatically cleaned up.

> [!IMPORTANT]
> The `sessionManager()` middleware **must** be registered **before** the `Stage` middleware. Otherwise, scenes will not have access to session data and will fail silently.

```typescript
// ✅ Correct order
bot.use(sessionManager({ storage: new MemoryStorage() }));
bot.use(stage.middleware());

// ❌ Wrong order — scenes will not work!
bot.use(stage.middleware());
bot.use(sessionManager({ storage: new MemoryStorage() }));
```