# Make Sense

> "Make sense of anything" - Drop any content, get visual understanding

## Overview

Single-file web app that uses AI to analyze and visualize any content you throw at it.

## Tech Stack

- **Vanilla JS** - Zero dependencies, no build tools
- **Claude API** - Direct browser calls (user provides key)
- **localStorage** - Persistence + export
- **CSS** - Glassmorphism, light/dark themes

## Features

### Input Methods
- **Drag & drop** - Files (text, CSV, JSON, images, PDFs)
- **Paste** - Cmd+V anywhere to paste content
- **URL** - Intelligent URL analysis with helpful guidance
- **File browser** - Click to browse

### Document Analysis (Vision API)
- **Images** - Full vision analysis with Claude Vision API
  - Auto-resize images > 2048px
  - Base64 encoding in browser
  - Streaming response display
- **PDFs** - Multi-page document analysis
  - PDF.js for page rendering
  - Up to 5 pages analyzed per document
  - Vision API for OCR and understanding

### Output
- **Visual cards** - Title, summary, key points, tags
- **Data tables** - Auto-detected from CSV/JSON
- **Categories** - Auto-tagged content
- **URL cards** - Domain analysis, content type prediction

### Export & Import
- **JSON** - Full structured data export + import
- **CSV** - Tabular format (title, summary, key points, tags)
- **Markdown** - Human-readable document format
- **Per-card export** - Export individual cards
- **Bulk export** - Export all cards at once
- **Import** - Restore exported JSON files with merge/replace options

### UX
- **Three-step flow** - Drop → Process → Understand (Napkin pattern)
- **Streaming feedback** - Never blocks UI
- **Light/dark mode** - System preference + toggle
- **Keyboard shortcuts**:
  - `⌘V` - Paste anywhere
  - `⌘K` - Focus drop zone
  - `⌘E` - Export all cards (JSON)
  - `⌘I` - Import JSON
  - `⌘,` - Open settings
  - `Esc` - Close modals

### Data Integrity
- **localStorage error handling** - Warns on quota exceeded
- **Content truncation warning** - Shows toast when content exceeds 8000 chars
- **API key validation** - Validates format before saving
- **File size limits** - Max 25MB per file with clear feedback

## Design References

- **Napkin.ai** - Three-step simplicity, one-click transformation
- **Milanote** - Flexible canvas, user-agency focused
- **AVIRAM aesthetic** - Apple-like minimal beauty, glassmorphism

## Usage

1. Open `index.html` in browser
2. Click Settings → Add Anthropic API key
3. Drop anything in → Get visual understanding

## File Structure

```
make-sense/
├── index.html    # Complete app (single file)
└── CLAUDE.md     # This file
```

## Future Enhancements

- [x] Export to CSV/JSON/Markdown - Done!
- [x] Image analysis with Vision API - Done!
- [x] PDF document analysis - Done!
- [x] JSON Import with merge/replace - Done!
- [x] Data integrity guards - Done!
- [x] Keyboard shortcuts - Done!
- [ ] Canvas layout (drag cards around)
- [ ] Chart generation from numeric data
- [ ] Relationship detection between cards
- [ ] Batch processing multiple items

## Known Limitations

- URL analysis provides structure info only (CORS prevents direct fetch - paste content instead)
- PDF analysis limited to first 5 pages (performance optimization)
- API key stored in localStorage (user's browser only)

---

**Created:** 2024-11-24
**Style:** AVIRAM aesthetic
**Tagline:** Make sense of anything
