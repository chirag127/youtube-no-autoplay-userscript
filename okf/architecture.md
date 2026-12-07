---
type: Architecture
description: Structure of the single-file YouTube no-autoplay userscript.
tags: [userscript, youtube, architecture]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

One file: `youtube-no-autoplay.user.js`. It runs at `document-end` on `www.youtube.com` and `m.youtube.com`.

- Config: three booleans stored with `GM_getValue`/`GM_setValue` under keys `yt-nap-hide-endcards`, `yt-nap-kill-autoplay`, `yt-nap-dismiss-aysw`. All default to `true`. Without GM APIs, defaults are used and nothing persists.
- Menu: `GM_registerMenuCommand` adds three toggles. Each shows an `alert` and needs a tab reload.
- End cards: `GM_addStyle` hides `.ytp-ce-element` and `.ytp-endscreen-content`.
- Autoplay: clicks `.ytp-autonav-toggle-button` when `aria-checked="true"`. Runs 1500 ms after load, and 500 ms and 2000 ms after each `yt-navigate-finish`.
- "Continue watching?": a `MutationObserver` on the whole document finds visible `yt-confirm-dialog-renderer` dialogs and clicks a button labeled `yes`, `continue` or `keep watching` (lowercase match, English only).
