---
name: agent-desktop
description: "Computer use for native desktop apps on macOS via the accessibility tree (no screenshots needed). Use when the user wants to see, read, click, type into, or otherwise operate a desktop app (Finder, System Settings, Mail, Notes, Xcode, any native or Electron app window), manage windows, read/dismiss notifications, or use the clipboard. For web pages prefer agent-browser."
allowed-tools: Bash(agent-desktop:*)
---

# agent-desktop

This is a discovery stub. Before the first `agent-desktop` command in a session, load the version-matched guides:

```bash
agent-desktop skills get desktop    # the loop, refs, verification and retry rules
agent-desktop skills get platform   # macOS specifics: what works headless vs --headed
```

Then follow them. Key rules:
- Every command prints one JSON envelope; check `ok`.
- Refs are snapshot-scoped (`@<snapshot_id>:eN`). On `STALE_REF`/`AMBIGUOUS_TARGET`, re-snapshot.
- Retry only when `error.disposition.retry` is `safe`.
- Snapshots/clipboard/screenshots can contain private data; don't paste them anywhere public.
- If `agent-desktop status` shows accessibility `denied`, ask the user to grant Accessibility to the terminal app (Rex) via `agent-desktop permissions --guide`.
