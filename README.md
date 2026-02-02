# PDF to Markdown API

Node.js API that converts PDF files to Markdown. Designed for deployment on [Render](https://render.com) and integration with [Airtable](https://airtable.com) automations.

## Package: @opendocsg/pdf2md

Uses [@opendocsg/pdf2md](https://www.npmjs.com/package/@opendocsg/pdf2md) — a mature, actively maintained library (20k+ weekly downloads) built on Mozilla's PDF.js. No API keys or external services required.

## Local development

```bash
npm install
npm start
```

Server runs on port 3000 (or `PORT` env var).

## API

### `POST /convert`

Convert a PDF to Markdown by URL.

**Request:**
```json
{
  "pdfUrl": "https://example.com/document.pdf"
}
```

**Response (success):**
```json
{
  "success": true,
  "markdown": "# Document Title\n\nContent..."
}
```

**Response (error):**
```json
{
  "success": false,
  "error": "Error message"
}
```

## Deploy on Render

1. Push this repo to GitHub/GitLab/Bitbucket.
2. In [Render Dashboard](https://dashboard.render.com) → **New** → **Web Service**.
3. Connect your repo.
4. Settings:
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
   - **Instance Type:** Free (or paid for no cold starts)
5. Deploy. Your API will be at `https://your-app-name.onrender.com`.

> **Note:** Free tier services spin down after ~15 minutes of inactivity. The first request after idle may take 30–60 seconds (cold start).

## Airtable Integration

Use the **Run a script** automation to call this API when a PDF is added.

### 1. Base setup

- **Table:** e.g. "Documents"
- **Fields:** 
  - `PDF` (Attachment)
  - `Markdown` (Long text)

### 2. Automation

- **Trigger:** "When record matches conditions" (e.g. PDF field is not empty) or "When record is created"
- **Action:** Run a script

### 3. Input variables

Add an input variable from the trigger record:

| Variable name | Type   | Source                    |
|---------------|--------|---------------------------|
| `pdfUrl`      | String | Your table's PDF field → URL |

If your PDF field returns an array of attachments, you may need to pass the first item's URL (see script below).

### 4. Script

```javascript
// Get the PDF URL from the record (adjust field name to match yours)
let inputConfig = input.config();
let pdfUrl = inputConfig.pdfUrl;

// If your attachment field returns an array, take the first item's url:
// let attachments = inputConfig.pdfAttachments;
// let pdfUrl = attachments && attachments[0] ? attachments[0].url : null;

if (!pdfUrl) {
  output.set('markdown', '');
  output.set('error', 'No PDF URL provided');
  throw new Error('No PDF URL');
}

const API_URL = 'https://your-app-name.onrender.com/convert';

const response = await fetch(API_URL, {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ pdfUrl })
});

const data = await response.json();

if (data.success) {
  output.set('markdown', data.markdown);
  output.set('error', null);
} else {
  output.set('markdown', '');
  output.set('error', data.error || 'Conversion failed');
  throw new Error(data.error);
}
```

### 5. Update record action

Add an **Update record** action after the script:

- Update the triggering record
- Set **Markdown** field = `markdown` (from script output)
- Optionally set an **Error** field = `error` for debugging

### 6. Airtable attachment URLs

Airtable attachment URLs from the Run Script are **expiring download URLs** (valid ~2 hours). For automations that run immediately when a record is created/updated, this is fine—the Render API fetches the PDF within seconds.

For **private bases**, the expiring URL is still accessible to external services (no login). If you hit CORS or access issues, consider adding a multipart file-upload endpoint to this API and having Airtable fetch the attachment and POST the binary instead.

### 7. Timeout note

Airtable scripts have a ~30 second fetch timeout. Keep PDFs reasonably sized. For very large PDFs, consider processing in batches or using a queue.

## License

MIT
# Render-pdf2md
