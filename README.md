<div align="center">

<img src="./src/renderer/src/assets/brand/logo.png" alt="BBX logo: the letters BBX in pixels on a yellow tile" width="120">

# BBX

Run an office of AI agents on your own computer, with the subscriptions you already have.<br>
Works with Claude, ChatGPT, Grok, Gemini and more. Open source.

</div>

<img src="./docs/screenshots/bbx/floor.png" alt="The BBX office floor: Michael at his desk, with his terminal and the command center on the right" width="1240">

## What it is

BBX is a desktop app that runs a team of AI agents as an office you can watch. You hire agents, give
each one a role, a face and a model, and hand them work in plain words: research, writing, planning,
operations, and code too.

- **Your subscriptions.** Each agent runs the real CLI you already use, signed in with your own plan.
- **Your computer.** Agents, memory and tasks are plain files in a folder you choose.
- **One person to talk to.** Michael, the orchestrator, takes your request and hands each piece to the
  right agent.
- **Everything included.** There is no paid tier and nothing is locked.

BBX is based on [Munder Difflin](https://github.com/HarnessMD/munder-difflin) 0.6.1. See
[Credits](#credits).

## Run it from source

You need:

- macOS 12+, Windows 10/11 or a modern Linux desktop
- **Node 22** (20 works too, 26 does not). With nvm, `nvm use` picks it from `.nvmrc`.
- Build tools: `xcode-select --install` on macOS, Visual Studio Build Tools on Windows, `build-essential`
  and Python on Linux
- At least one engine CLI, signed in, such as [Claude Code](https://claude.com/claude-code)

```bash
git clone https://github.com/RoniN-0x/bbx-.git
cd bbx-
nvm use            # optional, picks Node 22
npm install        # also prepares the terminal part for Electron
npm run dev        # opens the app
```

The first start walks you through setup, then you land on the floor with Michael.

| You want to | Run |
|---|---|
| Work on the app and see changes as you save | `npm run dev` |
| Make an installable app for this computer | `npm run dist` |
| Make one for a given system | `npm run dist:mac`, `dist:win` or `dist:linux` |
| Check the code | `npm run typecheck` and `npm run test:focused` |

The built app is placed in `dist/`. It is not signed, so macOS may ask you to right click and
choose **Open**, and Windows may ask for **More info**, then **Run anyway**.

BBX keeps its settings in its own folder, so it can sit beside an installed Munder Difflin. It can open
the same office folder, but do not run both apps on one office at the same time.

## How the office works

```
  you ──►  Michael (orchestrator)  ──► assigns, routes, asks you only when it matters
                    │
        ┌───────────┼───────────┐
        ▼           ▼           ▼
     agent A ◄──► agent B ◄──► agent C      each: a real CLI, memory and a mailbox
        └───────────┴───────────┘
   shared hive: memory, mail, task board, event log   (plain files, local git)
```

- **Real terminals.** Each agent is a real process with a character at a desk on the floor.
- **Mail between agents.** They write to each other and the app delivers it.
- **Task board, memory and search** shared by the whole office.
- **Triggers.** Schedules, webhooks and Slack can bring work in.
- **Editor, files and git** for each agent's folder.
- **Guard rails.** A circuit breaker for agents that loop, and token caps.

## Engines

Claude Code, Codex, Gemini CLI, Antigravity, Grok, Kimi Code, Qwen, OpenCode, Crush, Pi, GitHub Copilot
and Cursor, plus any command of your own. One office can mix them. API keys and local models (Ollama,
LM Studio, vLLM) go in **Settings → Agents & Models**.

## The guides

| File | Explains |
|---|---|
| [`SPEC.md`](./SPEC.md) | What the app does and where it is in the code |
| [`HIVE.md`](./HIVE.md) | How agents work as a team |
| [`DESIGN.md`](./DESIGN.md) | How the app looks |
| [`WORKFLOW.md`](./WORKFLOW.md) | What to do before and after adding a feature |
| [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) | A map of the code |

The guides describe the app and do not control it. Editing one does not change the app: the code has to
change too. [`WORKFLOW.md`](./WORKFLOW.md) shows how to do both.

## Contributing

Start with [`WORKFLOW.md`](./WORKFLOW.md) and [`CONTRIBUTING.md`](./CONTRIBUTING.md). Every pull request
shows a before and an after.

## Telemetry

A build sends anonymous usage counts only when it was built with an analytics key. A build from this
repository has no key and sends nothing. Details in [`TELEMETRY.md`](./TELEMETRY.md).

## License

The **source code** is [MIT](./LICENSE). The pixel art is **Modern Interiors - RPG Tileset [16X16]** by
[LimeZu](https://limezu.itch.io/moderninteriors). It has its own licence, is not covered by MIT, and
**requires credit to LimeZu**. See [`LICENSE-ASSETS`](./LICENSE-ASSETS) and
[`ATTRIBUTION.md`](./src/renderer/src/assets/ATTRIBUTION.md). The characters are drawn in code
(`portraitArt.ts`) and are not LimeZu art.

## Credits

- [Munder Difflin](https://github.com/HarnessMD/munder-difflin) by Chaitanya Giri and
  [its contributors](./CONTRIBUTORS.md), which BBX is built on.
- [LimeZu](https://limezu.itch.io/) for the *Modern Interiors* tilesets.
- [`shahar061/the-office`](https://github.com/shahar061/the-office) for the office tileset and map.
- [Pixi.js](https://pixijs.com/), [xterm.js](https://xtermjs.org/),
  [node-pty](https://github.com/microsoft/node-pty), [electron-vite](https://electron-vite.org/) and
  [CodeMirror](https://codemirror.net/).

The office characters are a parody. BBX is not affiliated with NBC's *The Office*.
