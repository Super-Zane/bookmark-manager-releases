# Bookmark Manager — Sync Bookmarks Across 15 Browsers

**Bookmark Manager by SuperZane** keeps your bookmarks in **two-way sync across 15 browsers**: Safari, Google Chrome, Microsoft Edge, Firefox, Brave, Arc, Dia, Vivaldi, Opera, Opera GX, Zen Browser, Chromium, Chrome Canary, LibreWolf, and Floorp. Available for macOS, Windows x64, Android (preview), and as Chrome, Chromium and Firefox extensions.

🌐 Website: https://bookmark.superzane.top
⬇️ Download: https://bookmark.superzane.top/download
🔒 Privacy policy: https://bookmark.superzane.top/privacy

## Why Bookmark Manager?

If you use Safari, Chrome, Arc, and Firefox on the same Mac, your bookmarks live in four separate silos. Exporting and importing HTML files only gives you a stale snapshot, and duplicates pile up.

Bookmark Manager keeps every browser in two-way sync automatically:

- **Two-way sync across 15 browsers** — add a bookmark in Safari, it appears in Chrome, Arc, and Firefox; delete it anywhere, it is removed everywhere.
- **Local deduplication** — duplicate URLs and empty folders are detected and cleaned on your Mac, while your folder tree is preserved.
- **Bring your own cloud backup** — snapshots go to iCloud Drive, Google Drive, a custom folder, or your own private GitHub Gist. You choose the storage.
- **Visual bookmark studio** — search, edit, and organize your whole bookmark library in a native SwiftUI macOS app, then push changes to every browser.
- **Official Chrome extension** — syncs locally with the macOS app via Chrome Native Messaging; only the last sync timestamp and summary are stored in `chrome.storage.local`.
- **12 interface languages** and Light/Dark mode.
- **Account security** — Google/GitHub sign-in, TOTP 2FA, WebAuthn Passkeys, up to 10 authorized devices.

## Privacy

Local-first by design: bookmark processing happens on your device. Bookmarks and browsing history are **not sold, rented, or transmitted to third-party advertising or analytics servers**. Cloud backup is opt-in and writes only to the storage account you choose.

## Pricing

Free to use during the beta. Bookmark Manager is a commercial product, not open source: a paid license will be required after the official launch, and pricing will be announced at launch.

## FAQ

**Which browsers are supported?**
Safari, Google Chrome, Microsoft Edge, Firefox, Brave, Arc, Dia, Vivaldi, Opera, Opera GX, Zen Browser, Chromium, Chrome Canary, LibreWolf, and Floorp — with two-way sync between them on macOS.

**How does deduplication work?**
It runs locally on your Mac, detecting duplicate URLs and empty folders while preserving your folder tree.

**Where are my bookmarks stored?**
On your device. If you enable cloud backup, snapshots go directly to storage you choose: iCloud Drive, Google Drive, a custom folder, or your own private GitHub Gist.

**Is it free or open source?**
Free during beta. It is a commercial product, not open source; this repository contains documentation and release notes only.

## Latest release — v2.6.0

Download the macOS installer, Windows app, Android preview, and browser extensions from the [v2.6.0 release](https://github.com/Super-Zane/bookmark-manager-releases/releases/tag/v2.6.0). The website always resolves the latest release automatically at https://bookmark.superzane.top/download.

If Safari bookmarks do not appear on your iPhone or iPad, follow the [Safari iCloud sync repair guide](https://bookmark.superzane.top/help?lang=en#safari-sync-fix). It covers checking the same Apple Account and Safari iCloud setting, restarting Safari and your devices, avoiding Delete when a merge prompt appears, and refreshing Full Disk Access after updating Bookmark Manager.

## Guides

- [How to sync bookmarks between Safari and Chrome on Mac](docs/how-to-sync-bookmarks-safari-chrome-mac.md)
- [How to remove duplicate bookmarks on Mac](docs/how-to-remove-duplicate-bookmarks-mac.md)
- [How to merge bookmarks from multiple browsers](docs/how-to-merge-bookmarks-from-multiple-browsers.md)

---

© SuperZane. All rights reserved. This repository does not contain source code.
