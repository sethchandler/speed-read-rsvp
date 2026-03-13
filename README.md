# Speed Reader

A browser-based speed reading app that uses Rapid Serial Visual Presentation (RSVP) to display text one word at a time at a fixed focal point. No installation required — just open `index.html` in any modern browser.

## How It Works

RSVP eliminates the eye movements (saccades) that account for a significant portion of reading time. Instead of scanning left-to-right across lines of text, each word appears at the same location on screen. Your eyes stay fixed in one spot while words flash in sequence at your chosen speed.

The app also highlights the **Optimal Recognition Point (ORP)** — the character position within each word where the eye naturally focuses for fastest recognition. This letter is shown in red and aligned to a vertical guide, so your gaze locks onto the most informative part of every word without conscious effort.

## Getting Started

1. Open `index.html` in a browser
2. Load text by either:
   - **Dragging and dropping** a file onto the drop zone
   - **Clicking "Choose File"** to pick a file from your system
   - **Pasting text** directly into the text area
3. Click **Start Reading**

### Supported File Formats

| Format | Extension | Notes |
|--------|-----------|-------|
| Plain text | `.txt` | Read directly |
| Markdown | `.md` | Read as plain text |
| Rich Text | `.rtf` | Control codes stripped automatically |
| PDF | `.pdf` | Extracted via PDF.js (requires internet for first load) |
| Word | `.docx` | Extracted via Mammoth.js (requires internet for first load) |

## Controls

### Buttons

| Control | Description |
|---------|-------------|
| **Play/Pause** (▶/⏸) | Start or stop word advancement |
| **Rewind** (⏪) | Jump back 5 words |
| **Forward** (⏩) | Jump ahead 5 words |
| **ORP: On/Off** | Toggle Optimal Recognition Point highlighting. When on, one letter per word is highlighted in red at the recognition sweet spot. When off, words display in a uniform color. |
| **Context** | Open the context view — freezes playback and shows the current word highlighted in a paragraph of surrounding text. A radius slider (1–100) controls how many words of context are shown. Font size auto-scales with the radius. Press `C`, `Escape`, or click outside to dismiss. |
| **Theme** (🌙/☀️) | Switch between dark and light mode |
| **New Text** | Return to the input screen to load different text |

### Sliders

| Slider | Range | Default | Description |
|--------|-------|---------|-------------|
| **WPM** | 50–1000 | 300 | Words per minute. Start around 250–300 and increase as you get comfortable. |
| **Font** | 24–96px | 48px | Display font size. Larger sizes reduce recognition time but show fewer characters. |

### Progress Bar

The thin bar at the top of the controls shows your position in the text. Click anywhere on it to jump to that point.

### Keyboard Shortcuts

| Key | Action |
|-----|--------|
| **Space** | Play / Pause |
| **Left Arrow** | Rewind 5 words |
| **Right Arrow** | Forward 5 words |
| **Up Arrow** | Increase speed by 25 WPM |
| **Down Arrow** | Decrease speed by 25 WPM |
| **C** | Toggle context view |
| **Escape** | Close context view / Return to input screen |

### Auto-Hide

During playback, the control bar fades out after 3 seconds to reduce visual distraction. Move your mouse to bring it back. Controls always remain visible when paused.

## The Research on RSVP

### Advantages

RSVP has been studied since the 1970s and offers several documented benefits:

- **Faster reading speeds.** By eliminating saccadic eye movements and return sweeps (the jump from the end of one line back to the beginning of the next), RSVP removes the mechanical bottleneck of traditional reading. Trained users commonly reach 400–700 WPM, well above the typical 200–300 WPM of conventional reading (Forster, 1970; Potter, 1984).

- **Reduced regression.** In normal reading, the eyes frequently jump backward to re-read words (regressions account for 10–15% of all fixations). RSVP makes regression impossible during playback, which forces forward momentum. While this can be a disadvantage for difficult material, it helps break the habit of unnecessary re-reading on straightforward text.

- **Small-screen efficiency.** RSVP requires minimal screen space — just enough to display a single word — making it particularly effective on phones, watches, and other constrained displays where line-by-line reading is impractical (Öquist & Lundin, 2007).

- **Focused attention.** The fixed focal point and rhythmic pacing create a flow state that can reduce mind-wandering compared to traditional reading, where the eyes may drift or lose position.

### Disadvantages and Limitations

The research also identifies meaningful tradeoffs:

- **Reduced comprehension at high speeds.** While RSVP can increase raw WPM, studies consistently show comprehension declines at very high speeds (above ~500-600 WPM), particularly for complex or technical material (Rayner et al., 2016). The speed gains may come partly at the expense of deeper understanding.

- **No regressions or skimming.** The inability to look back is a double-edged sword. For dense, unfamiliar, or poorly written text, readers benefit from being able to re-read a phrase. RSVP makes this possible only by manually rewinding, which breaks the reading rhythm.

- **Loss of spatial memory.** In traditional reading, readers develop a spatial map of where information appeared on the page. This aids recall — you might remember that a key fact was "near the top of the left page." RSVP eliminates this spatial context entirely (Masson, 1983).

- **Fatigue.** Sustained RSVP reading can be more mentally taxing than conventional reading because the reader cannot self-pace within a sentence — every word gets equal time regardless of its complexity or the reader's need to process it. Variable pacing (slowing for long or unusual words) can help, though this app uses fixed timing.

- **Limited benefit for already-fast readers.** Skilled readers already minimize fixation duration and regressions. For these readers, the gains from RSVP are smaller, and the loss of preview benefit (seeing upcoming words in peripheral vision) can actually slow effective processing (Schotter et al., 2014).

### Practical Recommendations

RSVP works best for:
- Light to moderate reading material (articles, fiction, news)
- Mobile or small-screen contexts
- Building comfort with faster reading paces
- Focused reading sessions without distractions

For academic papers, legal documents, or technical references where comprehension and retention are critical, traditional reading with the ability to re-read and annotate is generally more effective.

### References

- Forster, K. I. (1970). Visual perception of rapidly presented word sequences of varying complexity. *Perception & Psychophysics*, 8(4), 215–221.
- Masson, M. E. J. (1983). Conceptual processing of text during skimming and rapid sequential reading. *Memory & Cognition*, 11(3), 262–274.
- Öquist, G., & Lundin, K. (2007). Eye movement study of reading text on a mobile phone using paging, scrolling, leading, and RSVP. *Proceedings of the 6th International Conference on Mobile and Ubiquitous Multimedia*, 176–183.
- Potter, M. C. (1984). Rapid Serial Visual Presentation (RSVP): A method for studying language processing. In D. Kieras & M. Just (Eds.), *New Methods in Reading Comprehension Research*, 91–118.
- Rayner, K., Schotter, E. R., Masson, M. E. J., Potter, M. C., & Treiman, R. (2016). So much to read, so little time: How do we read, and can speed reading help? *Psychological Science in the Public Interest*, 17(1), 4–34.
- Schotter, E. R., Tran, R., & Rayner, K. (2014). Don't believe what you read (only once): Comprehension is supported by regressions during reading. *Psychological Science*, 25(6), 1218–1226.

## Technical Details

The entire app is a single `index.html` file with embedded CSS and JavaScript. External dependencies (loaded from CDN) are used only for file format support:

- **PDF.js** — Mozilla's PDF rendering library, used to extract text from PDF files
- **Mammoth.js** — Converts DOCX files to plain text

Both are optional — the app works fully offline for plain text, Markdown, and RTF files. PDF and DOCX support require an internet connection on first load (the browser may cache the libraries afterward).
