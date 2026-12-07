---
type: Reference
description: Design decisions evident in the TikTok Seek Controls code.
tags: [decisions]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- Single file, no build, no dependencies (see AGENTS.md).
- Capture-phase key handling so the script runs before TikTok handlers.
- Ctrl and Meta combos and typing contexts are ignored to avoid clashes.
- Speed is remembered by default and restored after TikTok swaps the video element.
- Settings live in userscript storage with code defaults; no settings UI.
- Playback only; no account writes, so no dry-run gate applies.
