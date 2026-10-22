# Claude Code — the `claude` and `claude-coder` wrappers

**One assistant, two wrappers.** Both run the same `claude` binary on PATH, against
the same endpoint, with the same model. If you remember one thing: `claude-coder`
is not a different assistant and does not do anything with git.

| | `claude` | `claude-coder` |
|---|---|---|
| allowed tools | `Read,Write,Edit,Glob,Grep,Bash,TodoWrite` | the same **+ `LSP,Task,WebFetch,WebSearch`** |
| max turns | 40 | 80 — "a real change is read-edit-build-test, and each is a turn" |
| briefing | the shared prompt | the same, plus a `CODING.md` written into the workspace every run |

`CODING.md` is prose, not mechanism: it tells the assistant the directory is its
own and persists (pull, don't re-clone), to prefer `LSP` over grep, to run the
tests, to treat a missing toolchain as `blocked` rather than `delivered` with a
caveat, and — the line people misread — *"do not commit or push unless you were
asked to; if you were, work on a branch, never the default one."*

**Nothing enforces that.** Neither wrapper runs git, creates a branch, commits,
pushes or opens a PR, and no verifier inspects git afterwards. Git happens only if
the model does it inside `Bash`. Documenting `claude-coder` as "the one that pushes
branches" would be wrong.

**So what actually makes `coder` able to clone and `planner` not?** `GITHUB_TOKEN`
is in coder's `~/.config/fleet/env` and not planner's. Neither wrapper sets it;
it is inherited. Capability here is a provisioning decision, not a wrapper choice.

## Picking between them

Pick `claude` unless the work genuinely needs a language server or web access, and
grant `GITHUB_TOKEN` separately and narrowly if it needs a repository. The extra
four tools and the doubled turn budget are not free — they widen what a loose
instruction can reach and double the worst-case spend per pass.

## Configuration

```bash
CLAUDE_MODEL          # unset → no --model flag at all, Claude Code's own default
CLAUDE_MAX_TURNS      # 40 / 80
CLAUDE_MCP_CONFIG     # a JSON string, merged with the harness's own server
CLAUDE_ALLOWED_TOOLS  # replaces the default list entirely
```

Plus whatever Claude Code reads from the environment itself — `ANTHROPIC_BASE_URL`,
`ANTHROPIC_API_KEY` — which the wrapper passes through untouched. See
`../model-access.md`; the short version is the bare proxy domain, no `/v1`.

**The footgun:** `CLAUDE_ALLOWED_TOOLS=""` behaves differently between the two.
On `claude` the flag is dropped entirely and Claude Code's own defaults apply. On
`claude-coder` the flag is passed unconditionally, so an empty value is an empty
allowlist and **the agent is locked out of every tool**. If you want to narrow the
list, name the tools you want; never blank it.

## How it reports an outcome

Claude Code is one of only two assistants here with the **`report_outcome` MCP
tool** — validated, and a bad call comes back as an error it can correct in the same
turn rather than a silently-wrong register entry. That makes it the best choice when
a wrong outcome actually costs something.

The tool is installed into the workspace per run, and the server command is
`$(command -v python3)` captured at install time. **If `python3` is not on the
principal's PATH, the command is empty, the server never starts, and the only
symptom is that outcomes quietly fall back to parsing the response.** Check
`python3` when arming, not when debugging.

`--strict-mcp-config` is always passed, so project and user `.mcp.json` files are
ignored — the only MCP servers are the ones in `CLAUDE_MCP_CONFIG` plus the
harness's own.

## Sessions

The session id is **captured from the run's own output** and stored at
`<workspace>/.harness/<wrapper>/session`. If `claude` exits non-zero and a session
file exists, the wrapper deletes it and retries once from a fresh session — so an
expired session costs one wasted invocation rather than becoming a task that never
runs again.

State lives in `~/.claude` and `~/.claude.json`. If those are not writable the
resume fails every tick, every pass starts a fresh session, and each tick costs a
doubled invocation. Feedback given three days later then arrives at an assistant
with no memory of having done the work.

## Installing it for a principal

`install.sh` **does not install Claude Code** — it prints a note to stderr and
carries on, so an armed principal without `claude` on PATH loops forever emitting
`failed` moves. Install it into the principal's own home (both live principals have
`~/.local/bin/claude` → `~/.local/share/claude/versions/…`), and check `python3`,
`jq`, `curl` and `git` are reachable as that user too.

`HARNESS_ASSISTANT_TRACES=1` turns on Claude Code's own telemetry so its model and
tool calls appear underneath the wrapper's span instead of as a gap.
