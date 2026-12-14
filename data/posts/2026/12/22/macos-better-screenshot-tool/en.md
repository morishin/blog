---
keywords:
  - Development
  - macOS
  - Screenshots
---

# A Slightly Better Screenshot Tool for macOS

I take screenshots often, usually to show something to other people.

The built-in macOS screenshot tool is handy, but the files it saves can be large, and annotating them means opening another app.

So I built **PrintScreen**, a free, open-source screenshot tool for macOS. I now use it in place of the standard shortcuts.

https://printscreen.morishin.me/

<video controls muted loop playsinline width="100%" poster="/assets/macos-better-screenshot-tool/en/demo-poster.webp">
  <source src="/assets/macos-better-screenshot-tool/en/demo.mp4" type="video/mp4">
  <source src="/assets/macos-better-screenshot-tool/en/demo.webm" type="video/webm">
</video>

This shows the flow: press ⌘⇧4, select an area, add boxes, arrows, text, and a mosaic, then save.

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

After a capture, the editor opens, and you can add frames, arrows, text, and mosaics before saving. By default, screenshots are saved as WebP and recordings as WebM. You can switch to PNG, JPEG, MP4, or MOV.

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

Screenshots from iOS can sometimes be several megabytes. When one arrives on my Mac via AirDrop, I hesitate to paste it straight into Slack or an issue.

So before PrintScreen, I made a tool that converts images and videos to WebP or WebM from Finder's right-click menu. It is useful for making existing files lighter after they are already captured.

https://github.com/morishin/webp-webm-convert-finder-service

![The "Convert to WebP & WebM" item in Finder's right-click menu](/posts/2026/12/22/macos-better-screenshot-tool/finder-menu.webp)

The right-click menu gets a "Convert to WebP & WebM" item.

---

## Wrapping up

Once you build a small tool you use every day yourself, you can make it real the moment you think, "It would be nice if it worked like this." That is hard to get from a tool someone else made. With AI, small tools like this have become cheap to build. Please build the little tools that make your daily life a bit nicer, and show them off on the internet!
