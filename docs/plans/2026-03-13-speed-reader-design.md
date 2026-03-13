# Speed Reader (RSVP) — Design Document

## Overview

A single-file, client-side RSVP (Rapid Serial Visual Presentation) speed reader. Presents text one word at a time at a user-controlled rate. No server, no build tools — just open `index.html` in a browser.

## Architecture

Single `index.html` file. Two screens:

1. **Input screen** — Drag-and-drop zone, file picker button, paste textarea. User loads content here.
2. **Reader screen** — Distraction-free. Single word displayed center-screen in large font. Semi-transparent controls along the bottom that auto-hide during reading.

Transition: user loads text → clicks "Start Reading" → input screen replaced by reader screen. "Load New Text" button returns to input.

## Reader Display

- Word displayed dead center of the viewport in large, adjustable font
- ORP (Optimal Recognition Point): middle letter of each word highlighted in accent color (e.g., red). Toggleable, default on.
- Controls auto-fade after a few seconds of reading, reappear on mouse move or pause

## Controls

Bottom bar (semi-transparent, auto-hides):

- Play/Pause button
- WPM slider: 50–1000, default 300, current value displayed
- Font size slider: 24px–96px, default 48px
- Progress bar: clickable to jump, shows "word N / total"
- Rewind/Forward buttons: jump 5 words
- ORP toggle: on/off
- Dark/Light theme toggle
- Load New Text button

### Keyboard Shortcuts

| Key | Action |
|-----|--------|
| Space | Play/pause |
| Left arrow | Rewind 5 words |
| Right arrow | Forward 5 words |
| Up arrow | Increase WPM by 25 |
| Down arrow | Decrease WPM by 25 |
| Escape | Back to input screen |

## File Parsing

| Format | Method |
|--------|--------|
| Paste text | Direct — split on whitespace |
| TXT / MD | FileReader API, treat as plain text |
| PDF | PDF.js (CDN) — extract text page by page |
| DOCX | Mammoth.js (CDN) — extract raw text |
| RTF | Strip RTF control codes with regex parser (no lib) |

Pipeline: extract raw text → strip markup/tags → split into words array → feed to reader.

Markdown formatting intentionally ignored — we just want the words.

## External Dependencies (CDN)

- **PDF.js** — PDF text extraction
- **Mammoth.js** — DOCX text extraction

## Error Handling

- Unsupported file type: toast message
- Empty content: toast message
- CDN load failure: graceful degradation (PDF/DOCX unavailable, other formats still work)
- Large files (>10MB): warning toast

## Visual Design

- Dark and light themes with toggle, default dark
- Minimal chrome — the word is the focus
- Large, clean sans-serif font (system font stack)
- Controls semi-transparent, auto-hide during active reading

## Tech Stack

- Vanilla HTML/CSS/JS
- No build tools, no framework
- Single file distribution
