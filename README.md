> Maintained in [chirag127/youtube-no-autoplay-userscript](https://github.com/chirag127/youtube-no-autoplay-userscript). [Install](https://raw.githubusercontent.com/chirag127/youtube-no-autoplay-userscript/main/youtube-no-autoplay.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# YouTube — No autoplay + no end cards

Stops YouTube from queuing the next video on you. Three things in one script:

| Feature | What it does |
|---|---|
| **Kill autoplay** | Turns off the desktop player's autoplay toggle (`.ytp-autonav-toggle-button`) on first load and after each `yt-navigate-finish` |
| **Hide end cards** | CSS (via `GM_addStyle`) hides `.ytp-ce-element` and `.ytp-endscreen-content` overlays |
| **Auto-dismiss "Continue watching?"** | In any visible `yt-confirm-dialog-renderer`, clicks the first button whose text is exactly `Yes`, `Continue` or `Keep watching` (case-insensitive). It does not check that the dialog is the idle-check modal, so other confirm dialogs with such a button may also be auto-confirmed |

## Install

[![Install](https://img.shields.io/badge/install-userscript-blue)](https://raw.githubusercontent.com/chirag127/youtube-no-autoplay-userscript/main/youtube-no-autoplay.user.js)

Requires Tampermonkey, Violentmonkey, or Userscripts (Safari). The script degrades when GM APIs are missing: without `GM_getValue`/`GM_setValue` nothing persists, without `GM_registerMenuCommand` there is no menu, and without `GM_addStyle` end cards are not hidden. [GUESS] Safari Userscripts may lack some of these APIs; not verified.

## Config

Open your userscript manager's menu for this script (requires `GM_registerMenuCommand`):

- `Toggle: hide end cards`
- `Toggle: kill autoplay`
- `Toggle: auto-dismiss "Continue watching?"`

Each toggle persists via `GM_setValue`. If `GM_getValue`/`GM_setValue` are unavailable, the toggle alert still reports on/off but nothing is saved. **Reload the tab** to apply.

## Run and test

There is no build step and no test suite. Syntax check:

```sh
node --check youtube-no-autoplay.user.js
```

No output and exit code 0 means the syntax is valid. Manual test: install it, open a YouTube video, and confirm the autoplay toggle is off.

## Project layout

- `youtube-no-autoplay.user.js` - the whole userscript.
- `okf/` - knowledge bundle (architecture, commands, decisions).
- `LICENSE` - MIT.

## Known limitations

- End-card CSS matches YouTube's current class names — if YouTube rewrites the player, the selectors need updating.
- Autoplay kill runs once 1500 ms after script start, and 500 ms and 2 s after each `yt-navigate-finish`. If the toggle mounts later than these timers, it stays on.
- The script `@match`es `m.youtube.com`, but all selectors and the `yt-navigate-finish` event are desktop-player ones. [GUESS] The mobile web player uses different markup, so the features probably do nothing there.
- The AYSW dismissal button matches on label text `Yes` / `Continue` / `Keep watching` — locale-dependent. Non-English UIs need the labels added.

## License

MIT
