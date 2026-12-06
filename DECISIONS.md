# Decisions

The choices behind Agent Kanban, one line each. Longer write-ups: [ADR 1](docs/adr/0001-electron-desktop-shell.md), the [design spec](docs/specs/2026-10-22-agent-kanban-design.md), and the `*-decisions.md` files in [docs/specs/](docs/specs/).

## Platform

- **Electron over Tauri or a launcher plus browser tab**, because the server is Node either way, so Tauri would still need a bundled Node. Electron gives a real window and tray at ~100 MB. [ADR 1](docs/adr/0001-electron-desktop-shell.md)
- **The server runs on Electron's own Node**, so people install one thing and never need Node or a terminal.
- **The same server also runs standalone in a browser tab**, because it makes development easy and shares the same data folder.
- **SQLite in `~/.agent-kanban`, not a cloud service**, because chats are private and the app should work offline.
- **Ported code from T3 Code instead of vendoring it**, rewritten as plain TypeScript without its Effect runtime, with attribution and its licence kept.

## Agents

- **Drive each provider's official app, never call its API with your subscription**, because each provider's terms and login should stay with that provider.
- **The official binary owns sign-in.** The app starts it and opens the URL it gives, so Agent Kanban never sees a password or token.
- **Antigravity is pinned to one release that the app installs**, because it has no `--version` and a pinned build can't change under a running chat.
- **Usage is read from each provider, and the last good numbers are kept** when a read fails, so the bar never goes blank on a bad moment.
- **Your own API keys are used only when you choose**, never automatically, with a monthly spend cap that stops the chat. Keys stay in the desktop app's encrypted store. [spec](docs/specs/api-keys-decisions.md)

## The board

- **Four columns: Running, Needs you, Review, Done**, with cards moving by themselves as the agent's state changes.
- **Out of usage is a reason on a Needs you card, not a column**, so the board stays simple. [spec](docs/specs/limits-decisions.md)
- **Auto-resume at reset is on by default, per chat**, with a "Don't resume" switch. Queued follow-ups are sent first.
- **Several accounts per provider, one active at a time**, switched by hand and never in the middle of a running chat.
- **Chats started outside the app (Claude Code hooks) can be watched, then continued here**, and the hook fails silently so it never slows Claude Code. [spec](docs/specs/outside-sessions-decisions.md)

## Finding things

- **My projects is a sidebar shortlist, not a filter**, because most people work in a handful of projects out of dozens. Everything else stays reachable. [spec](docs/specs/my-projects-decisions.md)
- **Delete moves the session file to a 30-day Trash**, and a running chat can't be deleted, because an agent's history is hard to get back. [spec](docs/specs/chat-management-decisions.md)
- **Suggested next steps come from the agent's own reply**, with no extra model call. Clicking one fills the composer and does not send. [spec](docs/specs/composer-decisions.md)
- **Moving a chat between agents sends it recent messages and project notes**, and skills sync is marked so your own files survive. [spec](docs/specs/cross-provider-decisions.md)

## Design

- **A non-technical person should get from install to first chat without a terminal**, so install, sign-in and updates all live in the app. [design spec](docs/specs/2026-10-22-agent-kanban-design.md)
- **Own design system in `design/`**, with a clickable prototype built before the app. [design/DESIGN.md](design/DESIGN.md)
