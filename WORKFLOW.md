# Adding a feature: before and after

Every change to BBX goes through the same two lists. **Before** makes sure the right thing is built.
**After** makes sure it works and that the guides still tell the truth.

---

## Does editing a guide change the app?

No. The app does not read the guides in this repository. They tell people and AI agents how the app
works, so the code has to change too.

| You change | What happens |
|---|---|
| `SPEC.md`, `HIVE.md`, `DESIGN.md`, `WORKFLOW.md` | Nothing in the app. Ask for the matching code change |
| Code in `src/renderer/` while `npm run dev` is running | Shows in the window straight away |
| Code in `src/main/`, `src/preload/`, `src/core/` | Stop and start `npm run dev` |
| Any code, for the installed app | Build it again with `npm run dist` and install the result |
| `PROTOCOL.md` or `COMMANDS.md` in an office folder | Replaced at the next start. Edit `src/main/hive.ts` |
| An agent's `memory.md` in an office folder | The agent reads it. No build is needed |
| `CHANGELOG.md` | Packed into the app, so it needs a build |

A good way to work: write the change you want in the guide first, then ask for the code to match it.

---

## Before

1. **Say the goal in one sentence.** What can a person do afterwards that they cannot do now?
2. **Say how you will know it works.** One check that anyone can repeat.
3. **Read the guide it touches.**

   | The change is about | Read |
   |---|---|
   | What the app does, engines, settings, data | [`SPEC.md`](./SPEC.md) |
   | Agents, mail, memory, tasks, Michael | [`HIVE.md`](./HIVE.md) |
   | Anything you can see | [`DESIGN.md`](./DESIGN.md) |
   | Text typed into a terminal | [`docs/message-queue.md`](./docs/message-queue.md) |
   | Finding the right file | [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) |

4. **Say what must not change.** For example: the 2D floor keeps working, no new network calls.
5. **Start clean.** New branch from `main`, then `npm run typecheck` and `npm run test:focused`. Write
   down any test that already fails.
6. **Take the before picture.** The screen, the bug, or the test result as it is today.

## Build

- One change at a time. A second idea gets its own branch.
- Use what exists: tokens, components and shared rules.
- Keep it working on macOS, Windows and Linux, and for every engine.
- Add a test for new behaviour. For a bug, write the test that fails first.

## After

1. **Do the check from step 2 in the running app**, not only in the tests.
2. **Run the checks.**

   ```bash
   npm run typecheck
   npm run test:focused
   npm run build
   npm run check:links
   ```

3. **Take the after picture.** Same window size, theme and data as the before picture.
4. **Update the guides.** Skip a line only when it is still true.

   - [ ] `SPEC.md`: a feature, engine, setting or default changed
   - [ ] `HIVE.md`: a file, message, limit or rule of the hive changed
   - [ ] `DESIGN.md`: a token, component or floor behaviour changed
   - [ ] `README.md`: a new user would need to know
   - [ ] `CHANGELOG.md`: one line under *Unreleased*, for anything a user notices

5. **Read your own diff.** Remove debug output and unrelated edits.
6. **Open the pull request** with both pictures under `### Before` and `### After`. An automatic check
   looks for them.

---

## Copy this for a new feature

```markdown
## <feature name>

GOAL     what a person can do when it is finished
CHECK    how we see that it works
GUIDES   SPEC / HIVE / DESIGN sections it touches
KEEP     what must not change
BEFORE   picture or test result today

AFTER    picture or test result with the change
TESTED   system, steps, commands and results
GUIDES   what was updated
LEFT     what is not done
```

You can give the top half to an AI agent as its task. The bottom half is what it must bring back.
