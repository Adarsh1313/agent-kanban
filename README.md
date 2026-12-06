# Agent Kanban

*Every AI coding chat you have running, on one board.*

> Three agents are working in three different windows. One has been waiting for your "yes" for twenty minutes. Another just ran out of usage, and you can't remember which.

Agent Kanban is a local app that puts your Claude Code, Codex and Antigravity chats on one Kanban board, with your live usage limits beside it.

![The board with chats in Running, Needs you, Review and Done, then the Connections page](docs/assets/tour.gif)

*Demo data only. No real chats or accounts are shown.*

## Why I built it

I use more than one coding agent. Each lives in its own app, with its own history and its own idea of how much of my plan is left.

So I kept losing things. A chat sat blocked on a permission prompt behind another window. A 5-hour limit ran out in the middle of a task. I would finish work and not remember which tool I had done it in.

I wanted one calm place to see it all: what is running, what needs me, what is ready to review, and where there is still room to work.

## What it does

- **One board for every agent.** Cards move on their own through Running, Needs you, Review and Done as the agent works.
- **Your usage limits, always visible.** The 5-hour and weekly room left for each plan sits in the top bar, and New chat suggests the agent with the most left.
- **It keeps going when a limit hits.** A chat that runs out of usage resumes at the reset, and follow-up messages queue up until then.
- **Connections that look after themselves.** Install, sign in, update and sign out from the app, and see at a glance if anything is down or out of date.
- **Your agents, not a copy of them.** It drives each provider's own official app on your computer. Your sign-in stays inside that app.

## How it's built

TypeScript throughout: a local Node server, a React and Vite web app, and an Electron shell for the Windows app.

- **Official tools only.** One adapter per provider (Claude Agent SDK, `codex app-server`, Google's Antigravity server). The app never calls a provider's API with your subscription.
- **Local first.** Chats, board state and usage history live in a SQLite file in `~/.agent-kanban`. Nothing leaves your machine.
- **One server, two doors.** The same server runs inside the desktop app or on its own in a browser tab, sharing the same data.

The reasoning behind each choice: [DECISIONS.md](DECISIONS.md). The terms I use: [GLOSSARY.md](GLOSSARY.md). Design system: [design/DESIGN.md](design/DESIGN.md).

## Run it yourself

Needs Node 22.18 or newer. Install and sign in to any of the agents from the app's Connections page.

```bash
npm install
```

```bash
npm run build
```

```bash
npm start
```

The server prints a link with a one-time token. Open it. Set `AGENT_KANBAN_PORT` to choose a port.

<details>
<summary><b>Desktop app, development and tests</b></summary>

### Desktop app (Windows)

| | |
|---|---|
| `npm run desktop` | build the web app and run the desktop app from source |
| `npm run desktop:dist` | build the installer into `apps/desktop/dist` |
| `npm run desktop:icons` | re-render the app and tray icons from `design/assets` |

The installer needs no admin rights. It is unsigned, so Windows may warn: More info, then Run anyway. Closing the window keeps the app in the tray; **Quit Agent Kanban** in the tray menu stops it and every chat.

The desktop app and browser mode share `~/.agent-kanban` (override with `AGENT_KANBAN_HOME`). Only one runs at a time.

### Development

| | |
|---|---|
| `npm test` | server, web and desktop tests |
| `npm run typecheck` | type-check the server and shared code |
| `npm run dev:web` | Vite on 3005, talking to a server on 3006 |

### Design prototype

```bash
python -m http.server 3007 --directory design
```

Then open http://localhost:3007/board.html.

More: [design spec](docs/specs/2026-10-22-agent-kanban-design.md) · [research notes](docs/research/) · [ADR: Electron](docs/adr/0001-electron-desktop-shell.md)

</details>

## Where it's going

- Side-by-side boards to compare a few projects at once.
- A signed installer, so updates arrive on their own.

---

The board is quiet when the agents are working, and loud only when they need me. That was the whole idea.

Parts of the provider logic are ported from [T3 Code](https://github.com/pingdotgg/t3code) (MIT); see `THIRD_PARTY_LICENSES`.
