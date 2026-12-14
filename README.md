# VoicePDF — Browser-Based PDF Text-to-Speech Reader

VoicePDF is a self-contained, privacy-first web app that extracts text from PDF files directly in your browser and reads it aloud using the Web Speech API, with Smart OCR (Tesseract.js) for scanned PDFs and Hindi/Devanagari documents with corrupted font encodings.

## Quick Hosting on GitHub Pages

1. Create a new repository on GitHub (e.g., `voicepdf`).
2. Upload the contents of this archive (`index.html`, `README.md`, and `.nojekyll`) to the root of your repository.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select `main` (and `/ (root)`), and click **Save**.
5. Wait ~1 minute and open your live URL: `https://<your-username>.github.io/<repo-name>/`.

## Features

- **100% Client-Side**: Your PDFs never leave your device.
- **Smart OCR (Hindi + English)**: Built-in Tesseract.js OCR automatically detects and fixes garbled Hindi/Devanagari PDF font encodings or scanned pages.
- **Click-to-Speak & Live Highlighting**: Tap any sentence to jump straight to it, with auto-scrolling and auto-page-advance.
- **Voice, Speed & Pitch Controls**: Filter system voices by language, adjust reading speed (0.5x–2.0x), and customize pitch.
