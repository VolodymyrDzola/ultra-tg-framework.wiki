# 🎭 Wizard Scenes (Step-by-Step Dialogues)

Standard bot commands are one-shot: user sends a command, bot replies. But many real-world use cases require collecting data across **multiple messages** in a specific order — registration forms, surveys, onboarding flows, order checkouts.

The Ultra Telegram Framework (UTF) solves this with **Scenes**. Specifically, the `WizardScene` class provides a linear, step-by-step conversation engine.

---

## ⚠️ Prerequisite: Sessions

Scenes must "remember" which step the user is on between messages. This state is stored in the **session**. You **must** register a `session()` middleware before the `Stage`.

*See the [[Sessions & Storage|Sessions-and-Storage]] guide for setup details.*

---

## 🏗 Architecture Overview

The Scene system consists of three components:

| Component | Role |
| :--- | :--- |
| **`WizardScene`** | Defines a linear sequence of step handlers. Each step is a middleware function. |
| **`SceneManager`** (`ctx.scene`) | Injected into the context by `Stage`. Provides methods to enter/leave scenes, advance steps, and access temporary state. |
| **`Stage`** | A middleware router that checks if the user is currently in a scene. If yes, it routes the update to the active scene's current step. If not, it passes control to the normal bot handlers. |

---

## 🚀 Creating a Wizard Scene

Let's build a 3-step **User Registration** flow:
1. Ask for the user's name.
2. Ask for the user's age (with validation).
3. Confirm and save.

### Step 1: Define the WizardScene

A `WizardScene` takes a unique ID and a list of handler functions (steps). Steps are executed sequentially as the user provides input.

```typescript
import { WizardScene, SceneContext } from 'ultra-telegram-framework';

export const registrationScene = new WizardScene<SceneContext>(
  'registration', // Unique scene ID

  // Step 0: Greeting & first question
  async (ctx) => {
    await ctx.reply("Welcome! Let's get you registered.\n\nWhat is your name?");
    ctx.scene.next(); // Advance the pointer to Step 1
  },

  // Step 1: Handle name, ask for age
  async (ctx) => {
    const name = ctx.text;
    if (!name || name.length < 2) {
      return ctx.reply('Please enter a valid name (at least 2 characters):');
      // NOT calling ctx.scene.next() — user stays on this step
    }

    ctx.scene.state.name = name; // Save to temporary scene state
    await ctx.reply(`Nice to meet you, ${name}! How old are you?`);
    ctx.scene.next(); // Advance to Step 2
  },

  // Step 2: Handle age, finish
  async (ctx) => {
    const age = parseInt(ctx.text || '');

    if (isNaN(age) || age < 1 || age > 150) {
      return ctx.reply('Please enter a valid age (1-150):');
    }

    const name = ctx.scene.state.name;
    await ctx.reply(
      `✅ Registration complete!\n\n` +
      `Name: ${name}\n` +
      `Age: ${age}`
    );

    // IMPORTANT: Always leave the scene when finished
    ctx.scene.leave();
  }
);
```

### Step 2: Register the Stage

Scenes live inside a `Stage`. The Stage acts as a global middleware that intercepts updates and routes them to the active scene.

```typescript
import { TelegramBot, NodeApiClient, sessionManager, MemoryStorage, Stage } from 'ultra-telegram-framework';
import { registrationScene } from './scenes';

const bot = new TelegramBot(new NodeApiClient('TOKEN'));

// 1. Sessions MUST be registered first
bot.use(sessionManager({
  storage: new MemoryStorage(),
  initial: () => ({})
}));

// 2. Create a Stage with all your scenes
const stage = new Stage([registrationScene]);

// 3. Register Stage as middleware
bot.use(stage.middleware());
```

### Step 3: Enter the Scene

Trigger the scene from anywhere using `ctx.scene.enter()`:

```typescript
bot.command('register', async (ctx) => {
  ctx.scene.enter('registration');
  // Step 0 will execute automatically on the NEXT update.
  // If Step 0 sends a message, it runs immediately.
});
```

---

## 🧰 The `ctx.scene` API (SceneManager)

When the `Stage` middleware is active, UTF injects a `ctx.scene` object into every context:

| Method / Property | Description |
| :--- | :--- |
| `ctx.scene.enter(name, initialState?)` | Enter a scene by name. Optionally pass initial state data. If currently in a scene, exits it first. |
| `ctx.scene.leave()` | Exit the current scene. Clears all temporary scene data (`state`, `step`). |
| `ctx.scene.next()` | Advance the step pointer by 1. The next update from this user will trigger the next step handler. |
| `ctx.scene.selectStep(index)` | Jump to a specific step by its index. `selectStep(0)` restarts the scene. |
| `ctx.scene.state` | A temporary `Record<string, any>` for sharing data between steps. Automatically destroyed on `leave()`. |
| `ctx.scene.session` | The raw scene session data (`{ name, step, state }`). |

---

## 🔄 The Scene Lifecycle

```mermaid
sequenceDiagram
    participant User
    participant Stage
    participant WizardScene
    participant Session

    User->>Stage: Sends /register
    Stage->>Session: Check __scene (empty)
    Stage-->>Stage: No active scene → pass to bot handlers
    Note over Stage: bot.command('register') calls ctx.scene.enter('registration')
    Stage->>Session: Save { name: 'registration', step: 0 }
    
    User->>Stage: Sends "John"
    Stage->>Session: Read __scene → { name: 'registration', step: 0 }
    Stage->>WizardScene: Execute Step 0 handler
    WizardScene->>Session: ctx.scene.next() → step: 1

    User->>Stage: Sends "25"
    Stage->>Session: Read __scene → { step: 1 }
    Stage->>WizardScene: Execute Step 1 handler
    WizardScene->>Session: ctx.scene.leave() → delete __scene
```

---

## 💡 Best Practices

### 1. Use `ctx.scene.state` for Temporary Data

Do **not** save partial form data into `ctx.session` or your database. Use `ctx.scene.state` instead.

**Why?** If the user abandons the scene (by typing `/cancel` or just stopping), calling `ctx.scene.leave()` automatically destroys `ctx.scene.state`, keeping your storage clean from garbage data.

```typescript
// ✅ Correct — temporary data in scene state
ctx.scene.state.name = 'John';
ctx.scene.state.age = 25;

// ❌ Wrong — pollutes the main session with incomplete data
ctx.session.registrationName = 'John';
```

### 2. Handle Cancellations

Users often change their minds. Always provide a way out of a scene:

```typescript
async (ctx) => {
  // Check for cancel at the beginning of each step
  if (ctx.text === '/cancel' || ctx.text === '❌ Cancel') {
    await ctx.reply('Registration cancelled.');
    return ctx.scene.leave();
  }

  // ... normal step logic
}
```

**Pro tip:** You can also register a command handler directly on the `WizardScene` (since it extends `Composer`):

```typescript
const myScene = new WizardScene('form',
  // ... steps
);

// This handler has priority over the current step
myScene.command('cancel', async (ctx) => {
  await ctx.reply('Cancelled!');
  ctx.scene.leave();
});
```

### 3. Input Validation Without Throwing

If the user enters invalid data, **do not throw an error** and **do not call `ctx.scene.next()`**. Simply send a warning message. The user stays on the same step and their next message triggers the same handler:

```typescript
async (ctx) => {
  const email = ctx.text || '';

  if (!email.includes('@')) {
    // ← No ctx.scene.next() — user stays here
    return ctx.reply('Please enter a valid email address:');
  }

  ctx.scene.state.email = email;
  ctx.scene.next();
  await ctx.reply('Email saved! What is your phone number?');
}
```

### 4. Jumping Between Steps

Use `ctx.scene.selectStep(index)` to implement non-linear flows:

```typescript
async (ctx) => {
  if (ctx.text === 'edit name') {
    ctx.scene.selectStep(1); // Go back to the name input step
    return ctx.reply('Please re-enter your name:');
  }
  // ... normal flow
}
```

### 5. Passing Initial State

You can pass data into a scene when entering it:

```typescript
bot.command('edit_profile', async (ctx) => {
  ctx.scene.enter('profile_editor', {
    existingName: ctx.session.name,
    existingAge: ctx.session.age
  });
});

// Inside the scene:
async (ctx) => {
  const existing = ctx.scene.state.existingName;
  await ctx.reply(`Your current name is "${existing}". Enter a new name or send /skip:`);
  ctx.scene.next();
}
```

---

## 🎭 Multiple Scenes

You can register as many scenes as you need. Users can transition between scenes using `ctx.scene.enter()`:

```typescript
const registerScene = new WizardScene('register', /* ... */);
const surveyScene = new WizardScene('survey', /* ... */);
const orderScene = new WizardScene('order', /* ... */);

const stage = new Stage([registerScene, surveyScene, orderScene]);
bot.use(stage.middleware());

// Transitioning between scenes
bot.command('register', (ctx) => ctx.scene.enter('register'));
bot.command('survey', (ctx) => ctx.scene.enter('survey'));
bot.command('order', (ctx) => ctx.scene.enter('order'));
```