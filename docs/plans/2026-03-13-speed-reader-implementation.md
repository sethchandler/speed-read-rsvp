# Speed Reader (RSVP) Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build a single-file RSVP speed reader that displays text one word at a time with adjustable speed, font size, ORP highlighting, and multi-format file support.

**Architecture:** Single `index.html` with embedded CSS and JS. Two screens (input/reader) toggled via JS. External CDN deps for PDF.js and Mammoth.js only.

**Tech Stack:** Vanilla HTML/CSS/JS, PDF.js (CDN), Mammoth.js (CDN)

---

### Task 1: HTML Structure & Input Screen

**Files:**
- Create: `index.html`

**Step 1: Create the HTML skeleton with both screens**

Write the full HTML structure with:
- `<div id="input-screen">` containing:
  - App title/description
  - Drag-and-drop zone with file picker button (accepts .txt, .md, .pdf, .docx, .rtf)
  - Paste textarea with placeholder text
  - "Start Reading" button (disabled until text is loaded)
- `<div id="reader-screen" class="hidden">` (empty for now)
- CDN script tags for PDF.js and Mammoth.js
- Meta viewport tag for mobile
- System font stack (sans-serif)

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Speed Reader</title>
  <!-- styles will go here -->
</head>
<body>
  <div id="input-screen">
    <h1>Speed Reader</h1>
    <p>Load text to begin reading</p>
    <div id="drop-zone">
      <p>Drag & drop a file here</p>
      <p>TXT, MD, PDF, DOCX, RTF</p>
      <input type="file" id="file-input" accept=".txt,.md,.pdf,.docx,.rtf" hidden>
      <button id="file-btn">Choose File</button>
    </div>
    <textarea id="paste-area" placeholder="Or paste text here..."></textarea>
    <button id="start-btn" disabled>Start Reading</button>
  </div>
  <div id="reader-screen" class="hidden">
    <!-- Task 3 -->
  </div>
  <div id="toast" class="hidden"></div>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/mammoth/1.6.0/mammoth.browser.min.js"></script>
  <script>
    // JS will go here
  </script>
</body>
</html>
```

**Step 2: Add CSS for input screen**

Style the input screen:
- Centered layout, max-width 600px
- Drop zone: dashed border, 200px height, hover highlight
- Textarea: full width, 150px height
- Dark theme by default (dark bg, light text)
- `body[data-theme="light"]` override
- `.hidden { display: none; }`
- Toast: fixed bottom-center, fades in/out

**Step 3: Add drag-and-drop + file picker JS**

Wire up:
- `file-btn` click triggers `file-input` click
- `drop-zone` dragover/dragleave/drop events (visual feedback on drag)
- Both file input and drop deliver file to a `handleFile(file)` function (stub for now — just logs filename)
- Paste area `input` event enables start button when non-empty
- Start button click calls `startReading()` (stub for now)

**Step 4: Verify in browser**

Open `index.html` in browser. Verify:
- Drop zone shows, drag highlights it, file picker opens on button click
- Pasting text enables Start button
- Dark background, centered layout

**Step 5: Commit**

```bash
git add index.html
git commit -m "feat: add HTML structure and input screen with drag-drop and paste"
```

---

### Task 2: File Parsing (TXT, MD, RTF, PDF, DOCX)

**Files:**
- Modify: `index.html` (JS section)

**Step 1: Implement text extraction functions**

Add these functions to the JS:

- `extractTxt(file)` — FileReader as text, return content
- `extractRtf(file)` — FileReader as text, strip RTF codes with regex: remove `{\*\...}` groups, `\parN`, `\'XX` hex chars (convert to actual chars), all `\keyword` tokens, remaining `{` and `}`. Return cleaned text.
- `extractPdf(file)` — Use PDF.js: `pdfjsLib.getDocument(arrayBuffer)`, iterate pages, `page.getTextContent()`, join items with spaces. Return full text.
- `extractDocx(file)` — Use Mammoth: `mammoth.extractRawText({arrayBuffer})`, return `.value`
- `handleFile(file)` — Switch on file extension, call appropriate extractor, store result in `words` array (split on `/\s+/`, filter empty), enable start button. Show toast on error or unsupported type.

**Step 2: Wire paste area**

On paste area input, split content into `words` array directly. Enable start button.

**Step 3: Add CDN failure detection**

After DOM load, check if `pdfjsLib` and `mammoth` are defined. Store flags. In `handleFile`, if PDF requested but `pdfjsLib` unavailable, show toast "PDF support unavailable (offline?)". Same for DOCX/mammoth.

Set `pdfjsLib.GlobalWorkerOptions.workerSrc` to the CDN worker URL.

**Step 4: Verify in browser**

Test each format:
- Paste text → Start button enables
- Drop a .txt file → Start button enables
- Drop a .pdf → text extracted (check console.log for word count)
- Drop a .docx → text extracted
- Drop a .rtf → text extracted, control codes stripped

**Step 5: Commit**

```bash
git add index.html
git commit -m "feat: add file parsing for TXT, MD, RTF, PDF, DOCX"
```

---

### Task 3: Reader Screen & Core RSVP Engine

**Files:**
- Modify: `index.html` (reader-screen div, CSS, JS)

**Step 1: Build reader screen HTML**

Inside `<div id="reader-screen">`:

```html
<div id="word-display">
  <span id="word-pre"></span><span id="word-focus"></span><span id="word-post"></span>
</div>
<div id="controls">
  <div id="progress-bar-container">
    <div id="progress-bar"></div>
  </div>
  <div id="progress-text">0 / 0</div>
  <div id="control-row">
    <button id="rewind-btn" title="Rewind 5 words (←)">⏪</button>
    <button id="play-btn" title="Play/Pause (Space)">▶</button>
    <button id="forward-btn" title="Forward 5 words (→)">⏩</button>
    <label>WPM: <input type="range" id="wpm-slider" min="50" max="1000" value="300"><span id="wpm-value">300</span></label>
    <label>Font: <input type="range" id="font-slider" min="24" max="96" value="48"><span id="font-value">48px</span></label>
    <button id="orp-btn" title="Toggle ORP">ORP: On</button>
    <button id="theme-btn" title="Toggle theme">🌙</button>
    <button id="new-text-btn" title="Load new text (Esc)">New Text</button>
  </div>
</div>
```

**Step 2: Style the reader screen**

CSS:
- `#reader-screen`: full viewport, flexbox center, position relative
- `#word-display`: font-size from slider (default 48px), font-weight bold, letter-spacing slight
- `#word-focus`: color red (the ORP letter)
- `#controls`: fixed bottom, full width, padding, semi-transparent background, transition opacity
- Auto-hide: controls get `opacity: 0` after 3s of playing, `opacity: 1` on mousemove/pause
- `#progress-bar-container`: full width, 4px height, gray bg, clickable
- `#progress-bar`: fill bar, accent color

**Step 3: Implement RSVP engine**

Core state:
```javascript
let words = [];
let currentIndex = 0;
let isPlaying = false;
let wpm = 300;
let timer = null;
let orpEnabled = true;
let controlsTimeout = null;
```

Functions:
- `startReading()` — Hide input screen, show reader screen, reset index to 0, call `displayWord()`
- `displayWord()` — If `orpEnabled`, calculate ORP index (roughly `Math.floor(word.length / 2) - 1`, min 0), split word into pre/focus/post spans. If ORP off, put whole word in pre span, leave focus/post empty. Update progress bar and text.
- `play()` — Set `isPlaying = true`, update button to ⏸, start interval: `timer = setInterval(() => { currentIndex++; if (currentIndex >= words.length) { pause(); return; } displayWord(); }, 60000 / wpm)`
- `pause()` — Clear interval, `isPlaying = false`, update button to ▶, show controls
- `toggle()` — play or pause
- `rewind(n)` — `currentIndex = Math.max(0, currentIndex - n)`, displayWord()
- `forward(n)` — `currentIndex = Math.min(words.length - 1, currentIndex + n)`, displayWord()
- `jumpTo(ratio)` — From progress bar click, `currentIndex = Math.floor(ratio * words.length)`, displayWord()

**Step 4: Wire controls**

- Play button → toggle()
- Rewind/Forward buttons → rewind(5) / forward(5)
- WPM slider → update `wpm`, update display, if playing restart interval
- Font slider → update `#word-display` font-size
- ORP button → toggle `orpEnabled`, update button text, re-display current word
- Theme button → toggle `body[data-theme]` between "dark" and "light", update icon
- New Text button → pause, show input screen, hide reader screen
- Progress bar click → jumpTo(click position ratio)

**Step 5: Add controls auto-hide**

On play: start 3s timeout to set controls opacity to 0.
On mousemove over reader-screen: reset timeout, show controls.
On pause: clear timeout, show controls.

**Step 6: Verify in browser**

- Paste text, click Start → reader screen shows first word
- Click play → words advance at 300 WPM
- Adjust WPM slider → speed changes
- Adjust font slider → size changes
- Toggle ORP → middle letter highlighting on/off
- Rewind/forward → jumps 5 words
- Click progress bar → jumps to position
- Theme toggle → switches dark/light
- New Text → returns to input screen

**Step 7: Commit**

```bash
git add index.html
git commit -m "feat: add reader screen with RSVP engine, controls, and ORP"
```

---

### Task 4: Keyboard Shortcuts

**Files:**
- Modify: `index.html` (JS section)

**Step 1: Add keydown listener**

```javascript
document.addEventListener('keydown', (e) => {
  // Only handle shortcuts when reader screen is visible
  if (document.getElementById('reader-screen').classList.contains('hidden')) return;
  // Don't capture if user is typing in an input
  if (e.target.tagName === 'INPUT' || e.target.tagName === 'TEXTAREA') return;

  switch (e.code) {
    case 'Space': e.preventDefault(); toggle(); break;
    case 'ArrowLeft': e.preventDefault(); rewind(5); break;
    case 'ArrowRight': e.preventDefault(); forward(5); break;
    case 'ArrowUp': e.preventDefault(); adjustWpm(25); break;
    case 'ArrowDown': e.preventDefault(); adjustWpm(-25); break;
    case 'Escape': e.preventDefault(); backToInput(); break;
  }
});
```

- `adjustWpm(delta)` — clamp wpm to 50-1000, update slider and display, restart interval if playing
- `backToInput()` — pause, hide reader, show input

**Step 2: Verify in browser**

- Space pauses/plays
- Arrows rewind/forward
- Up/Down changes WPM (visible on slider)
- Escape returns to input

**Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add keyboard shortcuts for reader controls"
```

---

### Task 5: Polish & Edge Cases

**Files:**
- Modify: `index.html`

**Step 1: Toast notification system**

```javascript
function showToast(message, duration = 3000) {
  const toast = document.getElementById('toast');
  toast.textContent = message;
  toast.classList.remove('hidden');
  setTimeout(() => toast.classList.add('hidden'), duration);
}
```

CSS: fixed bottom center, dark bg, white text, rounded, z-index above controls, fade transition.

Wire into file parsing errors, empty content, unsupported types, large file warning (>10MB).

**Step 2: Handle edge cases**

- Empty file / paste → show toast, don't enable Start
- Single word file → works but show "1 word loaded"
- Reaching end of text → pause, show "Done!" toast, reset to beginning
- Double-clicking Start → no-op if already on reader screen
- Drag non-file items → ignore gracefully
- File with only whitespace → treat as empty

**Step 3: Loading state for PDF/DOCX**

Show "Processing..." text on drop zone while parsing large files (PDF.js and Mammoth are async). Disable start button until processing complete.

**Step 4: Final visual polish**

- Smooth transitions between screens (brief fade)
- Progress bar subtle animation
- Control hover states
- Ensure mobile-friendly (controls stack on small screens)
- Add a subtle guide line/marker at the ORP position so the eye knows where to focus even between words

**Step 5: Verify full flow in browser**

Complete end-to-end test:
1. Open file, see input screen in dark mode
2. Paste text → Start → words display with ORP
3. Keyboard controls all work
4. Switch to light mode
5. Toggle ORP off/on
6. Adjust speed and font
7. Click progress bar to jump
8. Escape back, drag a .txt file
9. Test a .pdf if available
10. Test edge cases (empty paste, unsupported file)

**Step 6: Commit**

```bash
git add index.html
git commit -m "feat: add toast notifications, edge cases, and visual polish"
```

---

## Summary

| Task | Description | Key Deliverable |
|------|-------------|-----------------|
| 1 | HTML structure & input screen | Working input screen with drag-drop and paste |
| 2 | File parsing | TXT, MD, RTF, PDF, DOCX extraction |
| 3 | Reader screen & RSVP engine | Core speed reading with all controls |
| 4 | Keyboard shortcuts | Full keyboard control |
| 5 | Polish & edge cases | Error handling, transitions, mobile |
