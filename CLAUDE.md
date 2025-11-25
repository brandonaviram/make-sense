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
- **Drag & drop** - Files (text, CSV, JSON, images)
- **Paste** - Cmd+V anywhere to paste content
- **URL** - Analyze web pages
- **File browser** - Click to browse

### Output
- **Visual cards** - Title, summary, key points, tags
- **Data tables** - Auto-detected from CSV/JSON
- **Categories** - Auto-tagged content

### UX
- **Three-step flow** - Drop → Process → Understand (Napkin pattern)
- **Streaming feedback** - Never blocks UI
- **Light/dark mode** - System preference + toggle
- **Keyboard shortcuts** - Cmd+V paste, Esc close modals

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

- [ ] Export to CSV/JSON/Image
- [ ] Canvas layout (drag cards around)
- [ ] Chart generation from numeric data
- [ ] Relationship detection between cards
- [ ] Batch processing multiple items
- [ ] URL content fetching (proxy needed for CORS)

## Known Limitations

- URL analysis requires content to be pasted (CORS prevents direct fetch)
- Image analysis limited to metadata (full vision API integration TBD)
- API key stored in localStorage (user's browser only)

---

**Created:** 2024-11-24
**Style:** AVIRAM aesthetic
**Tagline:** Make sense of anything
