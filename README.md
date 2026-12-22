# PDFKit

**Free, private, browser-based PDF tools.** Merge, split, compress, convert, sign and more — right inside your browser.

- 🔒 **100% private** — files are processed locally in your browser and are never uploaded to any server
- ✨ **Free forever** — no signup, no daily limits, no watermarks on output
- 📱 **Mobile-friendly** — works on phones, tablets and laptops
- 🌐 **English + Hindi** — built-in language toggle, plus dark mode

## Tools (25)

### Core
Merge PDF · Split PDF · Compress PDF · PDF to JPG · JPG to PDF · Rotate PDF · Delete Pages · Extract Pages · Reorder Pages · PDF to Word · Word / Text to PDF · PDF to Excel (CSV) · PDF to PowerPoint (slide images)

### Edit & Security
Add Page Numbers · Add Watermark · Sign PDF · Fill PDF Form · Protect PDF · Unlock PDF · Redact PDF · Crop PDF

### Convert & Extract
Extract Text · Extract Images · HTML to PDF · Scan to PDF (phone camera)

Every tool has its own workspace with a short how-to guide in English and Hindi.

## How it works

PDFKit is a single static page (`index.html`) — no backend, no database, no tracking of your files. Everything runs client-side:

- [pdf-lib](https://pdf-lib.js.org/) — creating and modifying PDFs
- [pdf.js](https://mozilla.github.io/pdf.js/) — rendering pages and extracting text
- [JSZip](https://stuk.github.io/jszip/) — bundling multiple outputs into a ZIP
- [Tailwind CSS](https://tailwindcss.com/) — styling

## Run locally

Just open `index.html` in any modern browser, or serve the folder with any static file server:

```bash
npx serve .
```

## Privacy

Your documents never leave your device. There are no uploads, no accounts and no file storage — close the tab and nothing remains.
