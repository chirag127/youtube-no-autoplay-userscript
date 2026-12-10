# youtube-no-autoplay

A single-file userscript for YouTube. It turns off the player's autoplay
toggle, hides end-card overlays, and auto-dismisses the "Video paused.
Continue watching?" dialog. It is published as
`chirag127/youtube-no-autoplay-userscript` and listed in the parent
userscripts collection catalog.

## Layout

- `youtube-no-autoplay.user.js` - the whole script, metadata block included.
- `okf/` - knowledge bundle. Start at `okf/index.md`.
- `README.md` - user-facing features, install, config and known limits.
- `LICENSE` - MIT.

## Commands

There is no `package.json`, build step, test suite or CI in this repo.

Syntax check (the only automated check):

```sh
node --check youtube-no-autoplay.user.js
```

Healthy output: nothing printed, exit code 0.

Manual test: install the raw URL in Tampermonkey or Violentmonkey, open a
YouTube video, and confirm the autoplay toggle is off and end cards are hidden.

Install URL:
`https://raw.githubusercontent.com/chirag127/youtube-no-autoplay-userscript/main/youtube-no-autoplay.user.js`

## Constraints

- Keep it one file with no dependencies and no build. Users install from the
  raw URL, and `@updateURL` / `@downloadURL` point at `main`.
- Bump `@version` in the metadata block for every user-visible change, so
  userscript managers pick up the update.
- Settings live in the userscript manager menu (`GM_registerMenuCommand`).
  Do not add floating launchers or on-page panels.
- Guard every `GM_*` call with a `typeof` check. The script must not throw
  when a GM API is missing.
- Keep the existing features free and working. No paid services or API keys.
- Selectors target the desktop player. Note YouTube markup changes in
  `okf/architecture.md` when you update selectors.
- Commit on `main`. In the parent collection, commit and push this repo first,
  then update the gitlink.

## Knowledge

See `okf/index.md` for architecture, commands and design decisions.
