# Veil — desktop app releases

Veil is an AI-powered website blocker for deep work. You write your goal in plain English, and an AI judges every page you open against it — same site, different verdict depending on the task. It also hides every thumbnail across YouTube, Reddit, Pinterest, and the rest, and locks the off-switch behind enough friction that you can't disable it on a whim.

This repo hosts the Windows installer. The browser extension lives on the Chrome Web Store and is loaded automatically into supported Chromium browsers (Chrome, Edge, Brave, Vivaldi, Opera, Arc, Comet) by the desktop app's setup screen.

## Download

Grab the latest `.msi` from [Releases](../../releases/latest).

## System requirements

- Windows 10 or 11 (64-bit)
- A Chromium-family browser

macOS and Linux builds are not yet available — Windows is alpha-only for now.

## First-run notes

The installer is currently **unsigned** while code signing is being arranged. When you double-click the `.msi`, Windows SmartScreen will warn you. Click **More info** → **Run anyway**.

On first launch the app asks for admin permission once to register a background service. This is what lets the focus rules survive a reboot. It's a one-time prompt; you won't see it again.

## Roadmap

- Signed builds (Q2)
- macOS support (post-public-launch)
- Auto-updater (next release)

## Get notified at public launch

[veil-focus.com](https://veil-focus.com) — early signups get the first year free.

## Issues / feedback

Open an issue on this repo or email `feedback@veil-focus.com`.

## License

The desktop binary is closed-source for now. The browser extension source is published [on the Chrome Web Store listing](https://chromewebstore.google.com/detail/jaoehkmcamigglagkbaebdafljgdineh) and the underlying privacy policy is at [veil-focus.com/privacy](https://veil-focus.com/privacy).