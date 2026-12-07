> Maintained in [chirag127/tiktok-seek-controls-userscript](https://github.com/chirag127/tiktok-seek-controls-userscript). [Install](https://raw.githubusercontent.com/chirag127/tiktok-seek-controls-userscript/main/tiktok-seek-controls.user.js) · [Catalog](https://chirag127.github.io/userscripts/)

# TikTok Seek Controls

Arrow-key seeking, J/L jumps, frame nudges and speed steps with an on-screen readout.

## Install

Follow the [install guide](https://github.com/chirag127/userscript-install-guide), then install:

```
https://raw.githubusercontent.com/chirag127/tiktok-seek-controls-userscript/main/tiktok-seek-controls.user.js
```

## Usage

Install; keys work on any video. Alt-less by design so it does not clash with TikTok shortcuts.

## Keys

| Key | Action |
| --- | --- |
| Left / Right | Seek -5 s / +5 s |
| Shift + Left / Right | Seek -10 s / +10 s |
| J / L | Seek -10 s / +10 s |
| K | Play or pause |
| , / . | Pause and step one frame back / forward |
| < / > | Step speed down / up (0.25x to 3x) |
| 0 | Reset speed to 1x |

Keys are ignored while typing in inputs, or when Ctrl or Meta is held. A small button at the bottom right shows the key list.

## Configuration

Settings are read from the userscript storage key `cfg`. Defaults: `step: 5`, `bigStep: 10`, `frame: 1/30`, `remember: true`. There is no settings UI. With `remember` on, the last speed is saved under `rate` and re-applied when TikTok swaps the video element.

## Test

No build and no test suite. Syntax check:

```
node --check tiktok-seek-controls.user.js
```

It prints nothing and exits 0 when healthy. Live behavior needs a manual check on tiktok.com.

## Project layout

- `tiktok-seek-controls.user.js` - the userscript (the product).
- `tiktok-seek-controls-userscript.user.js` - byte-identical copy.
- `AGENTS.md` - agent rules.
- `okf/` - knowledge bundle.

## Limits

- TikTok already binds some arrows on the feed
- Frame step depends on the element frame rate
- Speed resets if you reload without remembering enabled

## Risk

Clean: playback only.

Part of the [userscript collection](https://github.com/chirag127/userscript-install-guide).
