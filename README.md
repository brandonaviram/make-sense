# Make Sense

**Turn 47-page PDFs into context cards in 8 seconds**

For developers tired of manually chunking documents for LLMs like it's still 2019.

![Make Sense Screenshot](screenshots/01-initial.png)

---

## What is this?

Drop any content—text, files, images, PDFs—and get instant visual understanding. Make Sense uses Claude AI to extract structured insights displayed as visual cards with title, summary, key points, entities, and tags.

That moment when you drop a research paper and instantly see the 3 key entities your LLM actually needs? That's every interaction now.

## Features

### Input Methods
- **Drag & drop** - Files, images, PDFs
- **Paste anywhere** - `⌘V` works globally
- **File browser** - Click to browse
- **URL analysis** - Domain and content type detection

### Extraction Modes
| Mode | Tokens | Use Case |
|------|--------|----------|
| **Ultra** | ~50 | Maximum compression, quick reference |
| **Standard** | ~200 | Balanced extraction (default) |
| **Detailed** | ~400 | Comprehensive analysis, full context |
| **Executable** | ~300 | Preserves steps, commands, exact syntax |

### Context Bundle Builder
Select multiple cards → Build Bundle → Get optimized markdown for LLM context injection:
- Deduplicates entities and tags across cards
- Groups by content type
- Shows token estimate
- One-click copy to clipboard

### Export & Import
- **JSON** - Full structured data, importable
- **CSV** - Spreadsheet-friendly format
- **Markdown** - Human-readable documentation
- **Copy for LLM** - Optimized context format

### Document Analysis
- **Images** - Full vision analysis with Claude Vision API
- **PDFs** - Multi-page analysis (up to 5 pages)
- **Text/Code** - Intelligent content type detection

## Quick Start

```bash
# Clone the repo
git clone https://github.com/brandonaviram/make-sense.git

# Open in browser (no build step!)
open make-sense/index.html
```

1. Click **Settings** → Add your [Anthropic API key](https://console.anthropic.com/)
2. Drop anything in
3. Get visual understanding

## Tech Stack

- **Vanilla JS** - Zero dependencies, no build tools
- **Claude API** - Direct browser calls
- **localStorage** - Persistence + export
- **PDF.js** - PDF rendering
- **CSS** - Glassmorphism, light/dark themes

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `⌘V` | Paste anywhere |
| `⌘K` | Focus drop zone |
| `⌘E` | Export all (JSON) |
| `⌘I` | Import JSON |
| `⌘,` | Open settings |
| `Esc` | Close modals |

## File Structure

```
make-sense/
├── index.html    # Complete app (single file)
├── CLAUDE.md     # Development context
└── README.md     # This file
```

## Use Cases

**Research & Reading**
- Drop papers, get key findings instantly
- Build reading list summaries
- Extract citations and entities

**LLM Context Preparation**
- Compress documents for context windows
- Bundle multiple sources into clean context
- Export in LLM-optimized format

**Code & Documentation**
- Analyze config files
- Extract API documentation
- Understand unfamiliar codebases

## Known Limitations

- URL analysis provides structure info only (CORS prevents direct fetch)
- PDF analysis limited to first 5 pages (performance optimization)
- API key stored in localStorage (browser-only)
- Max 25MB per file

## License

MIT

---

**Stop explaining your context to AI twice.** [Try Make Sense →](https://github.com/brandonaviram/make-sense)
