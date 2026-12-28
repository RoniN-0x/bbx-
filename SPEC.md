# BBX: product spec

What BBX is, what it does today, and where each part lives in the code. The agent teamwork layer is
in [`HIVE.md`](./HIVE.md), the look is in [`DESIGN.md`](./DESIGN.md), and the way to add a feature is
in [`WORKFLOW.md`](./WORKFLOW.md).

> **This file describes the app. It does not control it.** The app never reads this file. To change
> what the app does, change the code, rebuild, and then update this file so it stays true.

---

## 1. What BBX is

A desktop app that runs a team of AI agents as an office you can watch. You hire agents, give each
one a role, a face, an engine and a model, and hand out work in plain words.

- **Every agent is a real CLI process.** BBX starts the engine you already use (Claude Code, Codex,
  Gemini CLI and others) in its own terminal, signed in with your own account.
- **One orchestrator.** Michael takes your request, hands pieces to the right agent, and asks you
  only when a person is needed.
- **Your computer, your files.** Agents, memory, mail and tasks are plain files in a folder you
  choose.
- **macOS, Windows and Linux**, built with Electron. Releases are source only: you build the app
  yourself.

### What it is not

- Not a model provider. BBX sells no model access and has no paid tier.
- Not a cloud service. There is no BBX account and no BBX server.
- Not a replacement for the engines. They do the thinking; BBX runs and connects them.

---

## 2. How it is built

```
┌──────────────────────── Renderer (React) ────────────────────────┐
│  Office floor (Pixi.js)   Terminals (xterm.js)   Panels and IDE  │
└───────────────▲─────────────────────▲────────────────────▲───────┘
                │        window.cth (src/preload)          │
┌───────────────┴─────────────────────┴────────────────────┴───────┐
│                     Main process (Node)                          │
│  Hive + mail router   Hook server   PTY manager   Triggers       │
│  Usage + breaker      Memory        Git + files   Integrations   │
└───────────────▲─────────────────────▲────────────────────────────┘
                │ lifecycle events    │ keyboard and screen
          ┌─────┴─────────────────────┴─────┐
          │  engine CLIs, one per agent     │
          └─────────────────────────────────┘
```

Two streams come out of every agent:

1. **The terminal stream.** `node-pty` runs the CLI and its bytes go to an xterm.js terminal, so
   what you see is the real program. Code: `src/main/pty.ts`, `components/terminalPool.ts`.
2. **The event stream.** The engine reports what it is doing (started a turn, used a tool, stopped).
   Those events set the agent's status and move its character on the floor. Code:
   `src/core/hookServer.ts`.

| Folder | What lives there |
|---|---|
| `src/main/` | The Electron main process: processes, files, hive, triggers, integrations |
| `src/core/` | Parts that do not depend on Electron: hook server, paths, spawning, secrets |
| `src/shared/` | Rules and types used by both sides, mostly pure functions with tests |
| `src/preload/` | The typed `window.cth` bridge. The window can reach nothing else |
| `src/renderer/src/` | The React app, the office floor, the IDE and the design tokens |
| `test/` | Tests, run with Node's own test runner |

---

## 3. Engines

Twelve engines, plus any command of your own. The table is `src/shared/agentProvider.ts`; an engine
is one entry there.

| Engine | How BBX hears from it | Gets mail in its inbox |
|---|---|---|
| Claude Code | Its own hooks | Yes |
| Codex, Grok, Gemini CLI, Antigravity, OpenCode, Pi | A hook bridge that BBX installs | Yes |
| Qwen, Crush | A local proxy beside the CLI | Yes, typed at an idle prompt |
| Cursor | Its terminal only | Yes, typed at an idle prompt |
| Kimi Code, GitHub Copilot, custom command | Its terminal only | No, mail goes to Michael instead |

If the CLI is missing, the agent's terminal shows a card with the install step. Shared behaviour
must work for every engine; anything for one engine sits behind a check on the provider.

---

## 4. An agent's life

1. **Hire.** You use *Add agent*, import a hire file, or approve a request from Michael. An agent has
   a name, role, character, accent colour, engine, model and working folder.
2. **Start.** BBX writes the agent's hive folder, prepares hooks, MCP servers, skills and keys, then
   starts the CLI. The working folder must be a full path that exists.
3. **Work.** Status follows the events: idle, thinking, working, waiting, blocked, compacting,
   looping, success or ghost.
4. **Sleep.** An idle agent sleeps after 60 minutes (Settings). Mail or the Wake button wakes it.
5. **Restart.** The session is resumed where the engine supports it.
6. **Archive.** The agent leaves the floor. Its files stay.

**Temps** are short lived agents for one job, each in its own git worktree. By default four may run
at once, and two per agent. An idle temp is closed after 20 minutes without output. The branch is
kept when it holds work.

---

## 5. What is in the app

| Area | What it does | Main code |
|---|---|---|
| Office floor | One character per agent, moving with its real status | `scene/office/` |
| Agent strip | One card per agent with status, model and context use | `components/AgentCard.tsx` |
| Agent panel | Tabs: terminal, history, git, messages, traces | `components/AgentDetailPanel.tsx` |
| Command center | Michael's panel: terminal, monitor, tasks, ask me, triggers, memory, graph, activity, skills, temps | `components/CommandCenterPanel.tsx` |
| Message queue | Holds what you send until the agent is free | [`docs/message-queue.md`](./docs/message-queue.md) |
| Task board | To do, doing, blocked, done | `components/TasksKanban.tsx` |
| Ask me | Questions that only you can answer | `components/AskMeTab.tsx` |
| Triggers | Schedules, webhooks and context rules | `components/triggers/` |
| IDE | File tree, editor, search, diffs, source control | `src/renderer/src/ide/` |
| Focus mode | One terminal fills the window | `components/FullscreenTerminal.tsx` |
| Voice | Talk to Michael, with your own OpenAI key | `src/renderer/src/realtime/` |
| Integrations | Slack, webhooks, and REST services through a local broker | `src/main/integrations.ts` |
| Skills and MCP | Tools given to one agent or to all | `src/main/skills.ts`, `src/shared/mcpCatalog.ts` |
| Usage | Tokens, cost, plan limits, token caps | `src/main/usage.ts`, `src/shared/tokenLimits.ts` |
| Floors | More than one office window | `src/main/floorGate.ts` |
| Languages | 11 languages, right to left included | `src/renderer/src/i18n/` |

Nothing in this table is locked. There is no Pro version, licence check or payment code in BBX. If a
paid tier is added later, it starts as its own feature through [`WORKFLOW.md`](./WORKFLOW.md).

---

## 6. Where data is kept

| Place | Holds |
|---|---|
| The office folder you choose | `hive/` (see [`HIVE.md`](./HIVE.md)) and `roster.json`, the cards on the floor |
| The app's data folder (`bbx-desktop`) | `config.json`, the SQLite file with window size and prompt history, encrypted keys |
| The agent's working folder | Your project. The agent edits it as the engine normally would |

BBX has its own data folder, separate from a Munder Difflin install. Settings do not carry over by
themselves, but BBX can open the same office folder.

---

## 7. Safety

- **Ask first or run alone.** Auto mode starts agents with the engine's own "do not ask" setting. It
  is on by default and can be turned off in Settings.
- **Circuit breaker.** Watches for the same tool call 8 times in a row, 5 errors in a row, runaway
  output and token caps. It steers, then restricts. Stopping an agent is off until you turn it on.
- **Keys.** Saved encrypted and never shown again. Calls to REST integrations go through a local broker,
  so the agent never sees that key.
- **Window sandbox.** The renderer has no Node access, only `window.cth`.
- **Network.** Hooks and the broker listen on this computer only. A webhook tunnel opens only when a
  feature that needs it is on. See [`SECURITY.md`](./SECURITY.md).
- **Telemetry.** A build without an analytics key sends nothing. A build from this repository has no
  key. See [`TELEMETRY.md`](./TELEMETRY.md).

---

## 8. Technology

| Layer | Choice |
|---|---|
| Shell | Electron, built with electron-vite and electron-builder |
| UI | React, TypeScript, zustand |
| Floor | Pixi.js with a Tiled map |
| Terminals | xterm.js and node-pty |
| Editors | Monaco (IDE) and CodeMirror |
| Storage | Plain files, git, and better-sqlite3 |
| Node | 22 for building (20 works, 26 does not) |

---

## 9. Not built

These are ideas, not features. Do not describe them as working.

- A 3D view of the office floor.
- Sounds.
- Agents on another computer.
- A paid tier.
