---
keywords:
  - Development
  - macOS
  - Screenshots
---

# A Slightly Better Screenshot Tool for macOS

I take screenshots often, usually to show something to other people.

Screenshots from iOS can sometimes be several megabytes. When one arrives on my Mac via AirDrop, I hesitate to paste it straight into Slack or an issue. macOS screenshots tend to get heavy in the same way, and I felt the small hassle every time I shared one.

So I built **PrintScreen**, a screenshot tool with the features I wanted, and I now use it in place of the standard shortcuts.

https://printscreen.morishin.me/

---

## Features I wanted

I had three problems in my daily work.

1. **I wanted smaller files.** Large files are hard to handle when pasting into Slack or issues. I wanted to save in WebP or WebM to cut the file size a lot.
2. **I wanted to annotate right away.** If I could add arrows, text, and mosaics immediately after capturing, I would not need to open another app.
3. **I wanted videos that show what I did.** In screen recordings, I wanted to overlay mouse clicks and pressed keys so viewers could follow the steps.

---

## How to use it

The shortcuts are almost the same as the standard ones.

- `⌘⇧3`: whole screen
- `⌘⇧4`: selection or window
- `⌘⇧5`: screen recording

After a capture, the editor opens, and you can add frames, arrows, text, and mosaics before saving. Screenshots are saved as WebP, and recordings as WebM.

---

## Size reduction

The site gives an example where converting a PNG (about 1407 KB) to WebP (about 119 KB) makes it about 92% smaller. For screen recordings, it gives an example where converting H.264 (about 2791 KB) to WebM (about 223 KB) reduces the size by about 92%. Results vary with the content, though.

---

## Installation notes

- It requires macOS 26 or later.
- Saving in WebM requires ffmpeg. You can install it with `brew install ffmpeg`.
- The source code is public on GitHub under the GPL v3 license.

---

## How my workflow changed

Before, I would take a screenshot, shrink the file, and then add arrows or mosaics in another app. Now the editing is finished right after capture, so there are fewer steps before I paste into Slack or an issue. The files are also lighter, so I no longer need to worry about their size when I share them.

---

## Bonus: a Finder tool for converting files

Before PrintScreen, I also made a tool that converts images and videos to WebP or WebM from the Finder's right-click menu. It is useful for making existing files lighter after they are already captured.

https://github.com/morishin/webp-webm-convert-finder-service

---

## Wrapping up

Screenshots are something I take many times a day, so even small savings add up. I hope this helps anyone who finds themselves thinking, "This is a bit inconvenient."
