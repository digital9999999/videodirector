# VideoDirector

**AI-powered desktop editor for music videos.** Direct a music video the way you'd brief an editor — describe the shots you want and let the built-in AI agent cut, time, and arrange your timeline, then refine everything by hand in a full visual editor.

🌐 **Website:** [videodirector.app](https://www.videodirector.app)

> This repository hosts the **downloads and release notes** for VideoDirector. Grab the latest build from the [**Releases**](https://github.com/digital9999999/videodirector/releases/latest) page — no GitHub account required.

---

## Download

### [⬇️ Download for macOS (Apple Silicon)](https://github.com/digital9999999/videodirector/releases/latest/download/VideoDirector-mac-arm64.dmg)

That link **always points at the newest release** — the file name never changes between versions, so it's safe to hard-link from anywhere (e.g. the website's download button):

```
https://github.com/digital9999999/videodirector/releases/latest/download/VideoDirector-mac-arm64.dmg
```

The app also **updates itself** — once installed, open **Settings → Updates** (or the **Update the app** button in the sidebar) and it checks here for the newest release.

---

## What it does

- **AI timeline editing** — a built-in agent builds and rearranges your cut from plain-language direction. While it's working, hand edits lock so you never fight the AI for the timeline.
- **Full visual editor** — timeline, canvas, and property panels for precise manual control of every clip, transition, and overlay.
- **Live preview** — scrub and play your edit with audio, backed by the HyperFrames render engine.
- **Projects stay on your computer** — your media and edits live in local project folders; nothing is uploaded except the AI calls you choose to make.

## Requirements

- **macOS on Apple Silicon** (M-series).
- An **OpenRouter API key** for the AI features (added in **Settings → OpenRouter**). You pay OpenRouter directly for what you use.

## Installing

Because the app isn't code-signed yet, macOS Gatekeeper will warn the first time:

1. Open the downloaded `.dmg` and drag **VideoDirector** to **Applications**.
2. The first launch: **right-click the app → Open**, then confirm. (After that it opens normally.)

## Updates

VideoDirector checks this repository's latest Release for a newer version. When one is available, the in-app updater downloads the installer and opens it for you to finish installing.

---

*VideoDirector is built on the [HyperFrames](https://hyperframes.dev) render engine.*
