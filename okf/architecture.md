---
type: Architecture
description: Structure of the single-file TikTok Seek Controls userscript.
tags: [userscript, tiktok, video]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

- One IIFE in `tiktok-seek-controls.user.js`. Matches `https://www.tiktok.com/*`, runs at `document-idle`, no frames.
- Grants `GM_getValue` and `GM_setValue` only. No network calls.
- `player()` returns the first `<video>` on the page.
- A capture-phase `keydown` listener maps keys to `seek`, play/pause, frame step, and `speed`. Handled keys call `preventDefault` and `stopPropagation`.
- `seek` clamps `currentTime` between 0 and `duration`.
- `speed` walks the `SPEEDS` list (0.25 to 3). Unknown rates start from 1.
- `flash` shows a fixed readout that fades after 900 ms.
- A `MutationObserver` on the document re-applies the saved rate when the video is at 1x.
- A fixed help button shows the key list on click.
- `tiktok-seek-controls.user.js` is the only script file and the `@updateURL`/`@downloadURL` target. The old byte-identical copy `tiktok-seek-controls-userscript.user.js` was removed on 2026-12-10.
