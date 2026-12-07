---
type: Reference
description: Design decisions visible in the userscript code.
tags: [userscript, decisions]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- Single file, no dependencies, no build. Easy to install from a raw URL.
- CSS hides end cards instead of removing DOM nodes. It is cheap and survives SPA navigation.
- Timed attempts, because the autoplay button mounts late: one 1500 ms after script start, plus 500 ms and 2000 ms after each `yt-navigate-finish`. A slow load can still miss them.
- Dialog matching uses English button text (`yes`, `continue`, `keep watching`) in any visible `yt-confirm-dialog-renderer`; it does not verify the dialog is the idle-check modal. Other locales need labels added.
- Toggles apply only after reload. The code reads config once at start.
- GM API checks prevent errors when GM functions are missing, but features degrade: no persistence without `GM_getValue`/`GM_setValue`, no menu without `GM_registerMenuCommand`, and no end-card hiding without `GM_addStyle` (even though `hideEndCards` defaults to `true`).
