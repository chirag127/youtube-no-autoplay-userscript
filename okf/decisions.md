---
type: Reference
description: Design decisions visible in the userscript code.
tags: [userscript, decisions]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- Single file, no dependencies, no build. Easy to install from a raw URL.
- CSS hides end cards instead of removing DOM nodes. It is cheap and survives SPA navigation.
- Timed retries (500 ms and 2000 ms) after navigation, because the autoplay button mounts late. A slow load can still miss it.
- Dialog matching uses English button text. Other locales need labels added.
- Toggles apply only after reload. The code reads config once at start.
- GM API checks let the script run with defaults when GM functions are missing.
