---
type: Reference
description: Local checks for the userscript and their healthy output.
tags: [commands, check]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

## Syntax check

```
node --check tiktok-seek-controls.user.js
```

Healthy output: nothing printed, exit code 0. Verified 2026-12-07. This checks syntax only, not live-site behavior.

## Copy check

```
cmp tiktok-seek-controls.user.js tiktok-seek-controls-userscript.user.js
```

Healthy output: nothing printed, exit code 0 (files identical). Verified 2026-12-07.

No build, package manager, or test suite exists.
