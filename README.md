# FileForge — File Converter

A full-stack file conversion web app with React + Tailwind CSS frontend and Node.js + Express backend.

## Features

- **PDF → DOCX** — Text extraction with heading detection
- **PDF → TXT** — Digital text + Tesseract OCR fallback for scanned PDFs
- **PDF → PNG/JPG** — Page-by-page image rendering (2× scale, via Puppeteer + PDF.js)
- **PDF → HTML** — Clean, styled HTML with font-size-based heading detection
- **DOCX → PDF** — Print-quality PDF via mammoth + Puppeteer
- **Drag & Drop** — Multi-file upload with file type validation
- **Batch Convert** — Convert all files at once
- **ZIP Download** — Download all converted files as a single ZIP
- **Preview Modal** — PDF canvas render (zoom, page navigation), HTML iframe, text viewer
- **OCR Toggle** — Per-file Tesseract.js OCR for scanned PDFs
- **Dark Mode** — Persistent, system-aware theme toggle

---

## Project Structure

```
file-converter/
├── backend/
│   ├── src/
│   │   ├── server.js                  # Express entry point
│   │   ├── routes/
│   │   │   └── convert.js             # API routes + async job queue
│   │   ├── converters/
│   │   │   ├── pdfToDocx.js           # PDF → DOCX
│   │   │   ├── pdfToText.js           # PDF → TXT (+ OCR)
│   │   │   ├── pdfToImage.js          # PDF → PNG/JPG
│   │   │   ├── pdfToHtml.js           # PDF → HTML
│   │   │   └── docxToPdf.js           # DOCX → PDF
│   │   └── utils/
│   │       ├── cleanup.js             # Auto-delete temp files
│   │       └── ocr.js                 # Tesseract.js wrapper
│   ├── uploads/                       # Temp uploaded files
│   ├── outputs/                       # Converted output files
│   └── package.json
│
└── frontend/
    ├── src/
    │   ├── App.jsx                    # Root + dark mode
    │   ├── main.jsx                   # React entry point
    │   ├── index.css                  # Tailwind + global styles
    │   ├── services/
    │   │   └── api.js                 # Axios API client
    │   ├── hooks/
    │   │   └── useConversion.js       # Job state + polling
    │   ├── components/
    │   │   ├── Header.jsx             # Sticky header with theme toggle
    │   │   ├── DropZone.jsx           # Drag & drop upload area
    │   │   ├── FileCard.jsx           # Per-file card with controls
    │   │   ├── ProgressBar.jsx        # Animated progress bar
    │   │   ├── PreviewModal.jsx       # Full preview with zoom/pagination
    │   │   └── ConversionPanel.jsx    # Batch actions bar
    │   └── pages/
    │       └── Dashboard.jsx          # Main page layout
    ├── index.html
    └── package.json
```

---

## Setup & Running

### Prerequisites
- Node.js 18+
- npm 9+

### 1. Install Backend Dependencies

```powershell
cd file-converter\backend
$env:PUPPETEER_CACHE_DIR = "$env:LOCALAPPDATA\puppeteer-cache"
npm install
```

> Puppeteer will download Chromium (~170MB) into your LocalAppData directory.

### 2. Install Frontend Dependencies

```powershell
cd file-converter\frontend
npm install
```

### 3. Start the Backend

```powershell
cd file-converter\backend
npm run dev
# Running at http://localhost:5000
```

### 4. Start the Frontend

```powershell
cd file-converter\frontend
npm run dev
# Running at http://localhost:5173
```

Open http://localhost:5173 in your browser.

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/convert` | Upload file + start conversion job |
| `GET`  | `/api/status/:jobId` | Poll job status |
| `GET`  | `/api/download/:jobId` | Download single converted file |
| `POST` | `/api/download-zip` | Download multiple files as ZIP |
| `DELETE` | `/api/job/:jobId` | Delete job + files |
| `GET`  | `/health` | Health check |

---

## Conversion Details

| Input | Output | Method |
|-------|--------|--------|
| PDF | DOCX | pdfjs-dist text extraction → docx library |
| PDF | TXT | pdfjs-dist + Tesseract OCR fallback |
| PDF | PNG/JPG | Puppeteer + PDF.js canvas render |
| PDF | HTML | pdfjs-dist text → styled HTML |
| DOCX | PDF | mammoth HTML → Puppeteer print |

---

## Notes

- Files are auto-deleted 30 minutes after upload/conversion
- Max file size: 100MB
- OCR may take 5–30 seconds for dense scanned pages
- First Puppeteer launch may take a few seconds (Chromium cold start)
