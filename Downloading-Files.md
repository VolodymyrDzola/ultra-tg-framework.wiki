# 📂 Handling & Downloading Files

Bots often need to work with files — photos, documents, voice messages, videos. However, Telegram does **not** include the actual file binary data inside the webhook update. Instead, it sends a lightweight `file_id` identifier.

To download the file, you must follow a 3-step process. The Ultra Telegram Framework (UTF) makes this straightforward with strongly-typed update objects and the `ctx.api` interface.

---

## 🏗 The 3-Step Download Process

1. **Extract the `file_id`** from the incoming update.
2. **Request the `file_path`** from Telegram using `ctx.api.getFile()`.
3. **Download the binary data** from Telegram's file server.

---

## 📥 Step 1: Extract the `file_id`

Using UTF's typed `bot.on()` filter, TypeScript automatically narrows the context to guarantee the presence of specific media fields:

```typescript
// Documents
bot.on('document', async (ctx) => {
  const doc = (ctx.message as any).document;
  const fileId = doc.file_id;
  const fileName = doc.file_name || 'unknown.file';
  const fileSize = doc.file_size; // in bytes
  
  await ctx.reply(`Received: ${fileName} (${fileSize} bytes)`);
});

// Photos — sent as an array of different sizes
bot.on('photo', async (ctx) => {
  const photos = (ctx.message as any).photo;
  // The last element is always the highest resolution
  const bestPhoto = photos[photos.length - 1];
  const fileId = bestPhoto.file_id;
  
  await ctx.reply(`Photo received! Size: ${bestPhoto.width}x${bestPhoto.height}`);
});

// Voice messages
bot.on('voice', async (ctx) => {
  const voice = (ctx.message as any).voice;
  const fileId = voice.file_id;
  const duration = voice.duration; // seconds
  
  await ctx.reply(`Voice message received (${duration}s)`);
});

// Video
bot.on('video', async (ctx) => {
  const video = (ctx.message as any).video;
  const fileId = video.file_id;
  
  await ctx.reply(`Video: ${video.width}x${video.height}, ${video.duration}s`);
});
```

---

## 📋 Step 2: Request the File Path

Once you have the `file_id`, ask Telegram where the file is stored:

```typescript
const fileInfo = await ctx.api.getFile({ file_id: fileId });

// Telegram returns a file_path like "documents/file_123.pdf"
console.log(fileInfo.file_path);
console.log(fileInfo.file_size); // Total size in bytes
```

---

## 🔗 Step 3: Construct the Download URL

Telegram hosts files at a special URL that requires your bot token:

```
https://api.telegram.org/file/bot<YOUR_BOT_TOKEN>/<file_path>
```

How you download this file depends on your runtime environment.

---

## 💾 Downloading in Node.js

Use the native `fetch` API to download the file as a buffer and save it to disk:

```typescript
import { writeFileSync } from 'fs';

const TOKEN = 'YOUR_BOT_TOKEN';

bot.on('document', async (ctx) => {
  const doc = (ctx.message as any).document;
  const fileId = doc.file_id;
  const fileName = doc.file_name || 'download.file';

  try {
    // 1. Get the file path from Telegram
    const fileInfo = await ctx.api.getFile({ file_id: fileId });

    // 2. Construct the download URL
    const downloadUrl = `https://api.telegram.org/file/bot${TOKEN}/${fileInfo.file_path}`;

    // 3. Download the file
    const response = await fetch(downloadUrl);
    const buffer = Buffer.from(await response.arrayBuffer());

    // 4. Save to disk
    writeFileSync(`./downloads/${fileName}`, buffer);

    await ctx.reply(`✅ File saved: ${fileName} (${buffer.length} bytes)`);
  } catch (error) {
    console.error('Download failed:', error);
    await ctx.reply('❌ Failed to download the file.');
  }
});
```

### Processing in Memory (No Disk)

If you need to process the file without saving it (e.g., sending it to an external API):

```typescript
bot.on('photo', async (ctx) => {
  const photos = (ctx.message as any).photo;
  const bestPhoto = photos[photos.length - 1];
  
  const fileInfo = await ctx.api.getFile({ file_id: bestPhoto.file_id });
  const url = `https://api.telegram.org/file/bot${TOKEN}/${fileInfo.file_path}`;
  
  const response = await fetch(url);
  const arrayBuffer = await response.arrayBuffer();
  
  // Send to an external API (e.g., image recognition)
  const result = await analyzeImage(arrayBuffer);
  await ctx.reply(`Analysis: ${result}`);
});
```

---

## ☁️ Downloading in Google Apps Script (Saving to Google Drive)

This is where UTF's GAS support truly shines. When your bot runs on Google Apps Script, you have native, authenticated access to **Google Drive**, **Sheets**, and other Google services:

```typescript
const TOKEN = 'YOUR_BOT_TOKEN';

bot.on('document', async (ctx) => {
  const doc = (ctx.message as any).document;
  const fileId = doc.file_id;
  const fileName = doc.file_name || 'telegram_upload.file';

  try {
    // 1. Get the file path
    const fileInfo = await ctx.api.getFile({ file_id: fileId });
    const downloadUrl = `https://api.telegram.org/file/bot${TOKEN}/${fileInfo.file_path}`;

    // 2. Fetch using Google's UrlFetchApp
    const response = UrlFetchApp.fetch(downloadUrl);

    // 3. Convert to a Google Blob and set the filename
    const blob = response.getBlob().setName(fileName);

    // 4. Save directly to Google Drive!
    const driveFile = DriveApp.createFile(blob);
    const driveUrl = driveFile.getUrl();

    await ctx.reply(`✅ Saved to Google Drive!\n📎 ${driveUrl}`);
  } catch (error) {
    console.error(error);
    await ctx.reply('❌ Failed to upload to Drive.');
  }
});
```

### Saving to a Specific Folder

```typescript
// Get a specific folder by ID
const folder = DriveApp.getFolderById('YOUR_FOLDER_ID');
const driveFile = folder.createFile(blob);
```

### Saving to Google Sheets

```typescript
bot.on('text', async (ctx) => {
  const sheet = SpreadsheetApp.openById('SHEET_ID').getActiveSheet();
  sheet.appendRow([
    new Date(),
    ctx.from?.id,
    ctx.text
  ]);
  await ctx.reply('✅ Data saved to Google Sheets!');
});
```

---

## 📤 Sending Files

UTF supports sending files using multiple methods:

### By URL
```typescript
await ctx.replyWithPhoto('https://example.com/image.jpg', {
  caption: 'Check out this photo!'
});
```

### By `file_id` (Re-sending a Previously Uploaded File)
```typescript
await ctx.replyWithDocument(fileId, {
  caption: 'Here is your document back!'
});
```

### By Buffer / Blob (Uploading New Files)

In Node.js, you can upload files directly from memory:

```typescript
import { readFileSync } from 'fs';

const fileBuffer = readFileSync('./report.pdf');
const blob = new Blob([fileBuffer], { type: 'application/pdf' });

await ctx.replyWithDocument(blob as any, {
  caption: 'Your report is ready!'
});
```

UTF's adapter automatically detects `Blob` and `Buffer` objects, creates a `FormData` multipart request, and uploads the file to Telegram.

---

## ⚠️ Important Limitations

| Limitation | Details |
| :--- | :--- |
| **Download size** | Bots can only download files up to **20 MB** via the standard Bot API. |
| **Upload size** | Bots can upload files up to **50 MB** via multipart. |
| **Link expiration** | The `file_path` returned by `getFile()` is valid for **1 hour** only. Download immediately. |
| **GAS execution time** | Google Apps Script has a 6-minute execution limit. Large file operations may time out. |

---

## 💡 Tips

- **Cache `file_id`s:** If users send the same file repeatedly, store the `file_id` to avoid calling `getFile()` again.
- **Check file size first:** Before downloading, check `file_size` to avoid wasting time on files you can't process.
- **Use albums for multiple files:** If sending multiple photos/videos, use `ctx.replyWithMediaGroup()` instead of sending them one by one.