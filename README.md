# Desk panel for hooked

A [hooked](https://github.com/hookedlabs/hooked) extension. Install it from the Store tab of the
Extensions page, or with Install from git and `https://github.com/hookedlabs/hooked-ext-desk-panel`.

Pushes the state of your agents to [hooked panel](https://github.com/qjoly/hooked-panel), an
Android app for a tablet on the desk. Off by default.

- **Setup**: in Settings → Extensions, add the panel's address to Desk panel (`192.168.0.238`;
  port 4124 unless given). hooked connects to the panel, never the reverse, and reconnects on its own.
- **What the panel shows**: the sessions working, in the background or waiting for you (idle ones
  for 12 h after their last activity), at most 12, those waiting for you first. A tap opens the
  question, plan or PR waiting, the todo progress, the last prompt and reply, model, cost and age.
- **A signal** each time a session starts waiting for you.
- Read-only: the panel cannot act on a session yet.

Contributing: see [AGENTS.md](AGENTS.md).

## Develop

```bash
npm ci && npm test                        # the tests (vitest)
HOOKED_CHECKOUT=../hooked npm run check   # loads the extension into a real hooked
```

## Versions

A release is a tag `vX.Y.Z` on `main`, with the same version in `extension.json`.
