# ☁️ Deploying to Google Apps Script (GAS)

Google Apps Script is a free, serverless JavaScript runtime provided by Google. It is an excellent platform for hosting Telegram bots because:
- **100% free** — No credit card, no billing.
- **Native Google integration** — Direct access to Google Sheets, Drive, Gmail, Calendar, and more.
- **Zero infrastructure** — No servers to maintain, no Docker, no DevOps.

However, GAS has a unique execution model: the V8 engine expects the `doPost(e)` webhook function to work synchronously, while modern bot development relies on `async/await` and ES Modules. The **Ultra Telegram Framework (UTF)** bridges this gap with a custom `esbuild` bundler and the dedicated `GasApiClient`.

---

## 📋 Prerequisites

1. **Node.js** (v18 or higher)
2. A **Google Account**
3. Install project dependencies:

```bash
npm init -y
npm install ultra-tg-framework
npm install --save-dev esbuild @google/clasp @types/google-apps-script typescript
```

4. Authenticate with Google:
```bash
npx clasp login
```

5. Enable the Apps Script API at [https://script.google.com/home/usersettings](https://script.google.com/home/usersettings) (toggle it **ON**).

6. Create a new GAS project:
```bash
npx clasp create --type webapp --title "My UTF Bot"
```

This creates a `.clasp.json` file with your Script ID.

---

## 🏗 Step 1: Write Your Bot Logic

Create `src/bot.ts`. Use the `GasApiClient` adapter and `GasHybridStorage` for reliable sessions:

```typescript
// src/bot.ts
import { TelegramBot, GasApiClient } from 'ultra-tg-framework';
import { session, GasHybridStorage } from 'ultra-tg-framework';

const TOKEN = 'YOUR_BOT_TOKEN';

const client = new GasApiClient(TOKEN);
const bot = new TelegramBot(client);

// Enable sessions with Hybrid Storage (CacheService + PropertiesService)
bot.use(session({
  storage: new GasHybridStorage()
}));

// Add your bot logic
bot.command('start', async (ctx) => {
  await ctx.reply('Hello from Google Apps Script! ☁️');
});

bot.command('sheets', async (ctx) => {
  // Direct access to Google Sheets!
  const sheet = SpreadsheetApp.openById('YOUR_SHEET_ID').getActiveSheet();
  const rowCount = sheet.getLastRow();
  await ctx.reply(`Your spreadsheet has ${rowCount} rows.`);
});

bot.on('text', async (ctx) => {
  await ctx.reply(`You said: ${ctx.text}`);
});

export { bot };
```

---

## ⚙️ Step 2: The Build Script (`build.js`)

GAS cannot run raw TypeScript or resolve `node_modules`. We use `esbuild` to bundle everything into a single IIFE file.

Create `build.js` in your project root:

```javascript
// build.js
import { build } from 'esbuild';
import { existsSync, copyFileSync } from 'fs';

const TOKEN = 'YOUR_BOT_TOKEN'; // Replace with your actual token

// This code is injected as the entry point of your bundle.
// It creates the bot instance and wires up the GAS doPost handler.
const autoEntryCode = `
import { TelegramBot, GasApiClient } from './src/index';

globalThis.doPost = async (e) => {
  try {
    if (!e || !e.postData || !e.postData.contents) return;
    const update = JSON.parse(e.postData.contents);

    const Bot = new TelegramBot(new GasApiClient('${TOKEN}'));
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
  format: 'iife',  // Immediately Invoked Function Expression — required for GAS
  footer: {
    // This bridges globalThis.doPost to the native GAS doPost function
    js: 'function doPost(e) { return globalThis.doPost(e); }'
  },
}).then(() => {
  // Copy the GAS manifest file to dist/
  if (existsSync('src/appsscript.json')) {
    copyFileSync('src/appsscript.json', 'dist/appsscript.json');
  }
  console.log('✅ GAS bundle created in dist/bundle.js');
}).catch(() => process.exit(1));
```

> [!IMPORTANT]
> The `footer` option is critical. GAS expects a top-level `function doPost(e)` declaration. The IIFE encapsulation hides `globalThis.doPost`, so the footer re-exports it as a native function.

---

## 📄 Step 3: GAS Manifest (`appsscript.json`)

GAS needs a manifest file to allow external HTTP requests (to the Telegram API). Create `src/appsscript.json`:

```json
{
  "timeZone": "Europe/Kyiv",
  "dependencies": {},
  "exceptionLogging": "STACKDRIVER",
  "oauthScopes": [
    "https://www.googleapis.com/auth/script.external_request"
  ],
  "runtimeVersion": "V8",
  "webapp": {
    "executeAs": "USER_DEPLOYING",
    "access": "ANYONE_ANONYMOUS"
  }
}
```

> [!NOTE]
> The `ANYONE_ANONYMOUS` access level is **required** — Telegram must be able to send POST requests to your script without authentication.

---

## 📁 Step 4: Configure Clasp

Update your `.clasp.json` to point to the `dist/` folder (where the bundled output goes):

```json
{
  "scriptId": "YOUR_SCRIPT_ID",
  "rootDir": "dist"
}
```

---

## 🚀 Step 5: Build & Deploy

Add these scripts to your `package.json`:

```json
"scripts": {
  "build": "node build.js",
  "push": "npm run build && clasp push",
  "deploy": "npm run push && clasp deploy -d 'Production'"
}
```

Run the deployment:

```bash
npm run deploy
```

`clasp` will output a **Web App URL** like:
```
https://script.google.com/macros/s/AKfycbw.../exec
```

---

## 🔗 Step 6: Set the Telegram Webhook

Tell Telegram to send all updates to your GAS Web App URL. Open your browser and paste:

```
https://api.telegram.org/bot<YOUR_BOT_TOKEN>/setWebhook?url=<YOUR_WEBAPP_URL>
```

If successful, you'll see:

```json
{
  "ok": true,
  "result": true,
  "description": "Webhook was set"
}
```

🎉 **Your bot is now running serverless on Google Apps Script!**

---

## 💡 Pro Tips

### Updating Your Bot
Every time you change your code:
1. Run `npm run push` to build and upload.
2. In the GAS editor, go to **Deploy → Manage Deployments → Edit** and create a **New Version** to make changes live.

### Google API Quotas
- `UrlFetchApp`: 20,000 calls/day (free tier).
- `PropertiesService`: 500 KB total storage, 9 KB per value.
- `CacheService`: 100 KB per value, 6-hour TTL max.
- Script execution timeout: 6 minutes per invocation.

### Always Use `GasHybridStorage`
Using `CacheStorage` alone for sessions will result in randomly dropped data when Google evicts cache entries. `GasHybridStorage` combines speed (Cache) with reliability (Properties).

### Accessing Google Services
One of the biggest advantages of GAS is native access to Google services:

```typescript
// Google Sheets
const sheet = SpreadsheetApp.openById('ID').getActiveSheet();
sheet.appendRow([new Date(), ctx.from?.id, ctx.text]);

// Google Drive
const file = DriveApp.createFile(blob);
const url = file.getUrl();

// Gmail
GmailApp.sendEmail('user@example.com', 'Subject', 'Body');
```