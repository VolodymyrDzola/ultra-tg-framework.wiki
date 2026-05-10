# ☁️ Deploying to Google Apps Script (GAS)

Google Apps Script (GAS) is a fantastic, free, serverless environment for hosting Telegram bots. However, it has a major limitation: the V8 engine in GAS expects the `doPost(e)` webhook entry point to be **synchronous**, while modern bot development relies heavily on `async/await`.

The **Ultra Telegram Framework (UTF)** solves this elegantly using a custom `esbuild` wrapper and a dedicated `GasApiClient`.

---

## 🛠 Prerequisites

1. Initialize a Node.js project: `npm init -y`
2. Install dependencies: 
   ```bash
   npm install ultra-tg-framework
   npm install --save-dev esbuild @google/clasp @types/google-apps-script
```

3. Authenticate with Google: `npx clasp login`
4. Create a new GAS project: `npx clasp create --type webapp --title "My UTF Bot"`

---

## 🏗 Step 1: Write Your Bot Logic

Create a file named `src/bot.ts`. Here, we use the `GasApiClient` for network requests and `GasHybridStorage` for lightning-fast sessions.

```typescript
// src/bot.ts
import { TelegramBot, GasApiClient, GasHybridStorage, SessionManager } from 'ultra-telegram-framework';

// Initialize the bot with the GAS Adapter
const client = new GasApiClient('YOUR_BOT_TOKEN');
const bot = new TelegramBot(client);

// (Optional) Setup Session using GAS Hybrid Storage
// This uses CacheService for speed and PropertiesService for persistence
const storage = new GasHybridStorage();
bot.use(SessionManager(storage));

bot.command('start', async (ctx) => {
  await ctx.reply('Hello from Google Apps Script! ☁️');
});

bot.on('text', async (ctx) => {
  await ctx.reply(`You said: ${ctx.text}`);
});

// Export the bot instance for the build script
export { bot };
```

---

## ⚙️ Step 2: The Build Script (`build.js`)

Since GAS cannot run raw TypeScript or resolve `node_modules`, we must bundle the code into a single file.

Create a `build.js` file in your project root. This script uses `esbuild` to inject a specialized `doPost` wrapper that satisfies Telegram's webhook requirements.

```javascript
// build.js
import { build } from 'esbuild';
import { existsSync, copyFileSync } from 'fs';

// This code is injected as the entry point of your bundle.
// It bridges the synchronous GAS environment with our async bot.
const autoEntryCode = `
import { TelegramBot, GasApiClient } from './src/index';

globalThis.doPost = async (e) => {
  try {
    if (!e || !e.postData || !e.postData.contents) return;
    const update = JSON.parse(e.postData.contents);

    const Bot = new TelegramBot(new GasApiClient('token'));
    await Bot.handleUpdate(update);
  } catch (err) {
    console.error("Critical Webhook Error: " + err);
  }
};
`;

build({
  stdin: {
    contents: autoEntryCode,
    resolveDir: process.cwd(),
    loader: 'ts',
  },
  bundle: true,
  outfile: 'dist/bundle.js',
  format: 'iife', // Immediately Invoked Function Expression
  footer: {
    // This connects the injected globalThis.doPost to the native GAS doPost
    js: 'function doPost(e) { return globalThis.doPost(e); }'
  },
}).then(() => {
  // Copy the manifest file to the dist folder
  if (existsSync('appsscript.json')) {
    copyFileSync('appsscript.json', 'dist/appsscript.json');
  }
  console.log('✅ GAS Bundle created in dist/bundle.js');
}).catch(() => process.exit(1));
```

---

## 📄 Step 3: Project Manifest

GAS requires a manifest file to allow your script to make external HTTP requests (to the Telegram API). Create an `appsscript.json` file in your project root:

```json
{
  "timeZone": "Europe/Kyiv",
  "dependencies": {},
  "exceptionLogging": "STACKDRIVER",
  "oauthScopes": [
    "[https://www.googleapis.com/auth/script.external_request](https://www.googleapis.com/auth/script.external_request)"
  ],
  "runtimeVersion": "V8",
  "webapp": {
    "executeAs": "USER_DEPLOYING",
    "access": "ANYONE_ANONYMOUS"
  }
}
```

---

## 🚀 Step 4: Build & Deploy

Add the following scripts to your `package.json`:

```json
"scripts": {
  "build": "node build.js",
  "deploy": "npm run build && clasp push && clasp deploy"
}
```

Now, run the deployment command:

```bash
npm run deploy
```

`clasp` will output a **Deployment ID** and a **Web App URL**. It will look something like this:
`https://script.google.com/macros/s/AKfycbw.../exec`

---

## 🔗 Step 5: Set the Webhook

Finally, you need to tell Telegram to send updates to your new GAS Web App URL. You can do this easily by opening your browser and pasting the following URL (replace `<YOUR_BOT_TOKEN>` and `<YOUR_WEBAPP_URL>`):

```text
[https://api.telegram.org/bot](https://api.telegram.org/bot)<YOUR_BOT_TOKEN>/setWebhook?url=<YOUR_WEBAPP_URL>
```

If successful, you will see:

```json
{
  "ok": true,
  "result": true,
  "description": "Webhook was set"
}
```

🎉 **Congratulations! Your UTF bot is now running natively and serverless on Google Apps Script!**