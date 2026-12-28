# The hive: how BBX agents work as a team

The hive is the folder and the rules that turn separate AI processes into one team with memory, mail
and a shared task board. The product as a whole is in [`SPEC.md`](./SPEC.md).

> **This file describes the hive. It does not control it.** Agents never read it. What agents read is
> `PROTOCOL.md` and `COMMANDS.md` inside the office folder, and BBX writes both from text in
> `src/main/hive.ts`. To change how agents behave, change that text, rebuild, and restart the app. An
> edit made directly to `PROTOCOL.md` is replaced at the next start.

---

## 1. The ideas behind it

| What you see | The idea |
|---|---|
| Each agent keeps its own notes | Long-term memory the agent manages |
| Agents send each other mail | A mailbox for each agent |
| One shared plan | A blackboard with a single writer |
| Michael runs the floor | One orchestrator |

Words used here and in the code: an **agent** has a lasting session, a **temp** does one job and
leaves, and **god** is the internal id of the orchestrator, shown as Michael.

---

## 2. Rules that must stay true

1. **Only the app runs git in the hive.** Agents write files; the main process commits them, one
   commit at a time. Many agents committing at once would corrupt the repository.
2. **One writer per file.** An agent writes only inside `agents/<its id>/`. The app moves mail
   between folders.
3. **People decide what matters.** Michael handles routine questions. Spending, deletions and changes
   of scope go to the *Ask me* tab.
4. **Markdown first.** Memory is readable text. Search by meaning is an extra on top, and the hive
   works without it.
5. **Mail reaches an agent at a safe moment.** An agent that is working is not interrupted. Mail is
   typed when it is idle and you have no unsent text there.
6. **Never assume Claude Code.** Twelve engines share the hive. Rules for one engine sit behind a
   check on its provider.

---

## 3. The folder

`<office folder>/hive/`, a git repository on your computer:

```
hive/
  PROTOCOL.md           rules for agents, written by the app
  COMMANDS.md           command reference, written by the app
  registry.json         every agent: id, role, engine, folder, session
  fleet.json            live state: tokens, cost, status, context, waiting mail
  board.md              the shared plan, written only by Michael
  tasks.json            the task board
  tasks-archive.json    finished tasks that were moved out
  log.jsonl             event log, one line per event
  cost-ledger.jsonl     token and cost records
  memory-index.md       list of every agent's memory file
  spawn-requests/       requests to start a temp
  compact-requests/     requests to shrink an agent's context
  archive-requests/     requests to remove a temp that has no session
  bin/                  small helper scripts the app writes
  agents/<id>/
    identity.md         who the agent is, written by the app
    memory.md           its notes, with rules that are never moved out
    handoff.md          state of each piece of work, for the next session
    memory-archive*.md  older notes, moved word for word, and their index
    inbox/              mail to the agent; handled mail is in inbox/.done/
    outbox/             mail from the agent; delivered mail is in outbox/.sent/
    spawn-requests/     its own requests for a temp
```

Files that change all the time or may hold private output, such as `log.jsonl`, are left out of git.
The list is in `src/shared/hiveRepo.ts`.

---

## 4. Messages

An agent sends mail by writing one JSON file into its `outbox/`:

```json
{
  "to": "<agent id> | god | broadcast",
  "act": "request | inform | note | propose | query | agree | refuse | done",
  "subject": "one line",
  "body": "the details",
  "work": "a work id (optional)",
  "conversation": "keeps a thread together (optional)",
  "in_reply_to": "message id (optional)"
}
```

The app adds `id`, `from`, `hops` and the time.

- `request`, `query` and `propose` expect a reply. The others end the exchange.
- `note` needs no action.
- When mail cannot be delivered it is passed to Michael, and each pass counts as a hop. After 12 hops
  the message is dropped and logged.
- Mail to `human` goes to Michael.
- Mail to an engine that cannot receive it (Kimi, Copilot or a custom command) goes to Michael.

---

## 5. How a message travels

```
agent B writes  agents/B/outbox/<name>.json
        ▼
router (src/main/hive.ts) checks it, adds id and sender,
moves it to  agents/C/inbox/ , logs it, queues a commit
        ▼
is agent C free, with no unsent text from you?
        │ no: the mail waits
        ▼ yes
the app types the message into C's terminal
        ▼
C works and its turn ends; the app files the mail in inbox/.done/
```

Everything the app types goes through one queue, described in
[`docs/message-queue.md`](./docs/message-queue.md).

### Where status comes from

Engines report events such as `SessionStart`, `UserPromptSubmit`, `PreToolUse`, `PostToolUse`, `Stop`
and `PreCompact` to the hook server (`src/core/hookServer.ts`). Recent Claude Code versions post most
events over HTTP on this computer. Older ones, and the bridges for other engines, use a small script
and a local socket. Engines with no hooks are covered by a proxy or by reading their terminal.

The floor shows a short demo loop (`store/mockEvents.ts`) only for cards that have no terminal.

---

## 6. Michael, the orchestrator

Michael is an ordinary engine process with a longer brief. The app is the mechanism (files, mail,
git); Michael is the judgement. Michael:

- hands work to an agent already on the floor first, and starts a temp only when nobody fits;
- answers routine questions from other agents;
- is the only writer of `board.md`, and keeps `tasks.json` accurate;
- watches `fleet.json` for agents that are stuck or spending too much;
- puts a question on a task card when only a person can answer. It appears in *Ask me*.

The engine and model are chosen in Settings. The brief is built in `src/main/hive.ts`.

---

## 7. Temps

A temp is started by a JSON file in `spawn-requests/`, with at least an `objective` and a `cwd`. It
gets its own git worktree unless `isolate` is false. `cloneOf` makes it a copy of another agent. When
it finishes, uncommitted work is committed to its branch, the folder is removed and the branch is
kept if it holds work. A temp cannot start another temp. Limits are in Settings, *Autonomy &
Budgets*.

---

## 8. Memory and long sessions

| Part | What it does | Code |
|---|---|---|
| Notes | `memory.md`; the Rules part never moves | `src/main/hive.ts` |
| Trim | Moves old notes word for word into the archive. No model rewrites them | `src/main/reflect.ts` |
| Handoff | Saves the state of each piece of work before a session is cleared | `src/shared/handoff.ts` |
| Compact | Shrinks a long session at 50% of a normal context window, 30% of a very large one | `src/shared/triggers.ts` |
| Search | Finds notes by meaning with the MemPalace CLI, when installed | `src/main/memory.ts` |

---

## 9. Guard rails

| Risk | What stops it |
|---|---|
| Damaged git repository | One committer, retries, clean-up of old lock files |
| Two agents replying forever | Only three message types expect a reply; undeliverable mail stops after 12 hops |
| An agent repeating itself | Circuit breaker (`src/main/breaker.ts`): steer, restrict, and stop if you allow it |
| Overspending | Token limits for the office and caps for each agent |
| Damaged `tasks.json` | The app refuses to write over a file it cannot read |
| Mail lost to a closed agent | The sender is told, and it is logged |
| Keys in the repository | Private folders are ignored; REST keys stay behind the local broker |

---

## 10. Changing the hive

| To change | Edit |
|---|---|
| What agents are told | `PROTOCOL_MD` and the briefs in `src/main/hive.ts` |
| Message fields or delivery | `src/main/hive.ts`, and the protocol text with it |
| When a message is typed | `src/renderer/src/hooks/useHive.ts`, `queueDelivery.ts` |
| Which engines take part | `src/shared/agentProvider.ts` |
| Breaker limits | `src/main/breaker.ts` |

Follow [`WORKFLOW.md`](./WORKFLOW.md). The tests that cover this layer start with `hive-` in `test/`.
