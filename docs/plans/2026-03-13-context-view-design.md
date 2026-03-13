# Context View Design

**Goal:** Add a "context view" that freezes the RSVP reader and shows the current word centered in a paragraph block of surrounding words, with an adjustable radius.

## Trigger & Activation

- **Keyboard:** `C` toggles context view on the reader screen
- **Button:** "Context" button in the control row
- Activating pauses playback automatically
- Dismissing (`C`, `Escape`, or click outside) returns to RSVP reader paused on the same word

## Layout

Full-screen overlay with semi-transparent dark backdrop. Centered text block (max-width ~700px) showing the current word surrounded by context as a flowing paragraph. Current word is bold + red. Radius slider at the bottom.

## Font Auto-Scaling

Font size scales with radius to keep text fitting on screen:
- Radius 1–10: 32–36px
- Radius 11–30: 22–28px
- Radius 31–60: 16–20px
- Radius 61–100: 12–15px

Linear interpolation between breakpoints. Vertical scroll if text still overflows.

## Radius Slider

- Range: 1–100, default 25
- Live adjustment — dragging updates visible text in real-time
- Radius N = N words before + N words after current word

## Edge Cases

- Near start/end of text: asymmetric context
- Very short texts: show entire text
- Radius 1: previous word, current word, next word
