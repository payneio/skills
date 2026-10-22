# opencode

**The weakest of the four for unattended work**, and not currently installed for
any principal — arming one on it today would exit 127 every tick. That is not a
judgement on opencode as a tool; it is about how little its *wrapper* can do when
nobody is watching.

## What it lacks that the others have

- **No `report_outcome` MCP tool.** Outcomes come only from a fenced block in the
  response.
- **No prose fallback.** The Claude wrappers grep the reply for a blocker as a last
  resort; this one does not. An assistant that says "I'm blocked, I need a decision"
  without emitting the block is recorded as **`progressed`** — and will be, every
  pass, indefinitely. Nothing on the board will say it is stuck, because it keeps
  reporting progress.
- **No turn cap and no permission flag.** The Claude wrappers pass
  `--permission-mode acceptEdits`; this passes nothing, so unattended behaviour
  depends entirely on the permission policy in the principal's own
  `~/.config/opencode/opencode.json(c)`.
- **Continuation that looks broken.** The wrapper falls back to `--continue` when
  `<workspace>/.opencode` exists, but opencode keeps sessions in
  `~/.local/share/opencode/project/<slug>` — so that branch essentially never
  fires, and continuity rests on a captured session id taken from the first event's
  `.sessionID // .session_id // .id`. If `.id` is a message id rather than a session
  id, every run quietly falls through to the fresh-start retry, costing one wasted
  invocation per tick. **Verify this before relying on continuation.**

```bash
opencode run --dir "$WS" --format json [--model provider/model] [--agent persona] "$PROMPT"
```

Its entire configuration surface from the harness is two variables:
`OPENCODE_MODEL` (as `provider/model`) and `OPENCODE_AGENT`.

## When you would still pick it

- You specifically want **opencode's agent personas** or its own skills and
  commands, which are its real strength and are configured in its own home rather
  than through the harness.
- You are running the output of **`amplifier2opencode`**, which projects a resolved
  Amplifier bundle into a standalone opencode workspace with no Amplifier at
  runtime. That is a genuine reason, and it is why the tool exists.
- The work is short and self-contained enough that a missed blocker costs nothing.

For a plain local-model agent, `pi` does the same job with less to go wrong.

## If you do arm one

- Install opencode into the principal's own home; it is not installed by
  `install.sh` and the operator's copy is unreachable from another uid.
- State lives in `~/.config/opencode` (config, personas, skills) and
  `~/.local/share/opencode` (a SQLite database with WAL, project dirs, logs). A
  read-only `~/.local/share/opencode` breaks the WAL and opencode will not start at
  all — `failed` every tick.
- The `~/.config` ownership rule bites hardest here: the canonical failure on this
  box was `EACCES: permission denied, mkdir '/home/researcher/.config/opencode'`,
  waiting behind the first offer the agent accepted after four green days.
- Set a permission policy in its own config, since the wrapper sets none.
- Make the workspace `AGENTS.md` do the work the missing channels cannot: opencode
  reads it, and the fenced `outcome` block is the only way it can report anything
  other than progress.

**What would change this assessment:** a wrapper that installs the outcome tool,
adds the prose-blocker fallback, and fixes the session-id capture. None of that is
deep work — it is three changes to one file in `docket/harness/wrappers/`. If
opencode matters to you, that is a better investment than working around the gaps
per-principal.
