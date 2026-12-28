# Contributing to BBX

This guide covers setup, the gotchas, and the conventions that keep the codebase
coherent. The steps for a feature, from idea to pull request, are in
[`WORKFLOW.md`](./WORKFLOW.md).

## Code of Conduct

This project follows the [Contributor Covenant](./CODE_OF_CONDUCT.md). By
participating, you agree to uphold it.

## Before you start

These are the constraints most pull requests trip over. Reading them first is
much cheaper than finding out in review.

- **Keep the change scoped to one clear improvement, fix, or refactor.** A fix
  plus a rename plus a refactor is three pull requests, and all three merge
  faster than the one.
- **BBX targets macOS, Windows and Linux.** Every change has to work
  on all three unless it sits behind an explicit runtime platform check. Most
  of our cross-platform bugs are paths: use `path.join` and the Node path
  helpers, never a hand-built `"a/b"` string.
- **Paths with spaces are real.** Several shipped bugs came from a hive folder
  living under a directory with a space in its name. Quote, and test one.
- **We support twelve agent CLIs and counting.** Keep shared behaviour provider
  neutral and put provider specific logic behind an explicit check. Anything
  that assumes Claude Code specifically will break the other eleven.
- **Do not assume the local machine.** Agents run against their own working
  directories and their own environments; a process, file, credential or shell
  that exists on yours may not exist on theirs.
- **New UI derives from the design tokens.** [`DESIGN.md`](./DESIGN.md) is
  canonical. No ad-hoc colors, spacing or fonts.

## Development setup

### Prerequisites

- **macOS, Windows, or Linux.** Releases are source only, so everyone builds the app.
- **Node.js 20 or 22** and npm (`nvm use` reads `.nvmrc`). Node 26 cannot run the native rebuild in `postinstall`.
- A **C/C++ toolchain** to build `node-pty`'s native addon. On macOS:
  ```bash
  xcode-select --install
  ```
  On Windows/Linux, follow [`node-pty`'s own prerequisites](https://github.com/microsoft/node-pty#dependencies).
- **[Claude Code](https://claude.com/claude-code)** on your `PATH` if you want
  agents to actually run `claude` (the default command). Any other command works.

### Install & run

```bash
git clone https://github.com/RoniN-0x/bbx-.git
cd bbx-
npm install        # postinstall rebuilds node-pty against Electron's ABI
npm run dev        # live-reloading Electron build
```

> [!IMPORTANT]
> **The most common setup failure is the native `node-pty` rebuild.** The
> `postinstall` script runs `electron-rebuild` so `node-pty` matches Electron's
> ABI. If you see a "wrong ELF/Mach-O" or "NODE_MODULE_VERSION" error at launch,
> re-run `npm install` (which re-triggers `postinstall`) after confirming your
> C/C++ toolchain is installed.

## Evidence is mandatory

**Every pull request must show a before and an after.** Screenshots, or a screen
recording when the thing moves. They go in the PR description, under the
`### Before` and `### After` headings the template gives you.

This is enforced. The `PR evidence` check runs the moment you open a PR, and a
PR that fails it does not merge. Fix the description and the check re-runs on
save. It reads each heading separately, so two images dumped under one of them
will not pass — a reviewer has to be able to tell which is which.

**"My change has no UI" is not an exemption.** It changes the evidence, not the
requirement:

| Kind of change | What before/after looks like |
|---|---|
| Visual | The same view, twice. Same window size, same theme, same data. |
| Bug fix | The bug happening, then the same steps not producing it. |
| Terminal / CLI | A recording of the session, or the output pasted as text. |
| Performance | The measurement before and the measurement after, same machine. |
| Crash / hang | The failure, then the same path completing. |
| Test-only | The suite red, then the suite green. |

Make the two shots comparable. Different window sizes, a light shot against a
dark one, or different data means the reviewer is diffing your screenshots
instead of your change.

The only way out is the `no-visual-change` label, which a maintainer applies
for things with genuinely nothing observable: a CI tweak, a typo, a dependency
bump. You cannot add it yourself, and asking for it on a change that does
something visible will cost you more time than the screenshot would have.

## Before you open a PR

1. **Attach the before and after.** See above. This is the one that gets PRs
   closed unread, so do it first, not last.
2. **Keep the type-checker green:** `npm run typecheck` (runs both the node and
   web TS projects).
3. **Run the tests:** `npm run test:focused`. If you changed behaviour, add a
   test for it — a bug fix with no test is a bug fix that comes back.
4. **Confirm a production build works:** `npm run build`, and update the guides your
   change touches (the *After* list in [`WORKFLOW.md`](./WORKFLOW.md)).
5. **Match the aesthetic.** Any new UI **must** derive from the design tokens in
   [`DESIGN.md`](./DESIGN.md) / `src/renderer/src/design/tokens.ts` — no ad-hoc
   colors, spacing, or fonts. `tokens.ts` and `tokens.css` are mirrored; if you
   change one, change both.
6. **Read your own diff.** Every line of it. Debug logging, commented-out code,
   and reformatting of files you didn't otherwise touch all get a PR sent back.
7. **Run your coding agent over your own PR, and paste what it found.** We ship
   an agent harness; use one. Ask it to check specifically for cross-platform
   behaviour, paths with spaces, whether the change stays provider neutral
   across the supported CLIs, performance in hot paths, and obvious security
   risk. A short honest summary including what it flagged and you decided not to
   change is worth more than a clean one, and it usually saves a review round
   trip. This is asked for, not required.

## Where the bar is

We get more pull requests than we can review carefully, so the bar is high and
it is easier for everyone if it is written down. Clear the list above and you
are almost certainly fine. The items below are the ones we close rather than
negotiate, and every one of them is cheaper to avoid than to fix in review:

- **No before/after evidence**, and no `no-visual-change` label.
- **More than one change in one PR.** A fix plus a refactor plus a rename is
  three PRs. Split it and every one of them merges faster.
- **Wholesale reformatting** of files, or a diff where the real change is buried
  in whitespace and import reordering.
- **A rewrite nobody asked for.** Large architectural changes need an issue or a
  a comment with agreement **before** you write the code. We would rather say no to a paragraph
  than to a week of your work.
- **Generated or unattributed content** — art that isn't yours or compatibly
  licensed, or a description that doesn't match what the diff does.
- **Dependency additions** that aren't justified in the description. A new
  runtime dependency needs a reason a one-file helper wouldn't have solved.
- **No response for 14 days** on review feedback. Reopen whenever you're ready;
  nothing is lost.

None of this is aimed at first-timers. A small, focused, well-evidenced PR from
someone who has never contributed before gets reviewed ahead of a big one from
someone who has.

## Project layout

| Path | What lives there |
|---|---|
| `src/main/` | Electron main process — PTYs (`pty.ts`), fs/git bridges, the hive (`hive.ts`, `memory.ts`), triggers, integrations, config. |
| `src/core/` | Parts that do not depend on Electron: hook server, paths, spawning, secrets. |
| `src/shared/` | Rules and types used by both sides. |
| `src/preload/` | Context-bridge IPC surface. |
| `src/renderer/` | React UI, Pixi.js office scene (`scene/office/`), components, design system, stores. |
| `tools/mapgen/` | Python helpers for building/rendering the Tiled office map. |

See [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) for the data-flow overview,
the module by module layout, and the design system.

## Commit & PR conventions

- Branch off `main`. One change per PR — see
  [Where the bar is](#where-the-bar-is).
- Write a clear description of *what* changed and *why*. We can read the diff;
  we cannot read your reasoning.
- Say how you tested it, and on which OS. "Tested locally" tells us nothing.
- Link the issue you're fixing: `Closes #123`.
- Don't commit `node_modules/`, `out/`, or built artifacts (already gitignored).
- Don't force-push after a review has started. It throws away the comparison the
  reviewer was working from.
- **Never put credentials, tokens, internal metrics, or customer data in a
  commit message.** A pushed commit message is public and permanent, and no
  later rewrite retracts it once it has been fetched.

## A note on assets

The bundled tilesets are LimeZu's *Modern Interiors*, used under the **Complete
Version licence**. See [`ATTRIBUTION.md`](./src/renderer/src/assets/ATTRIBUTION.md).
That licence requires credit to LimeZu, so don't remove the acknowledgement from
the README, the app, or the website. The Office cast is drawn procedurally in
`portraitArt.ts` and carries no third-party licence.
If you contribute new art, it must be either your own work or compatibly
licensed, and you must add it to `ATTRIBUTION.md`. Don't add unlicensed assets.

## Questions

Open an [issue](../../issues).
