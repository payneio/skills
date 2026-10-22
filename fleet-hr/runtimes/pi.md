# pi

Often the right default for a fleet agent, for a reason that only shows up in
unattended use: **it stores no continuation state and it is assembled from parts.**
You can build an agent that does exactly one job and nothing else, and reason about
what it can reach by reading one directory.

It is a Node package (`@earendil-works/pi-coding-agent`), installed per user, with
its own documentation shipped inside it — `<install>/docs/` has 44 files including
`packages.md`, `mcp.md`, `providers.md`, `skills.md` and `json.md`. Read those for
depth; this file is what bears on running it as a principal.

## Why it suits a fleet

- **The session id is chosen by the caller**, not captured from output. The harness
  derives it from the subject's hash, so continuity survives with nothing stored
  anywhere — a subject declined and re-offered months later resumes the same
  conversation.
- **It speaks OpenAI natively**, so the local model works without any translation
  layer to break on tool calls.
- **Capability is additive.** You start from nothing and name what you want.

## Assembling one that does a single job

The composable parts are declared in `settings.json` under `packages[]`, from
`npm:`, `git:`, a git URL, or a local path. A package contributes exactly four
kinds of thing: **extensions, skills, prompts (slash commands) and themes**. There
is no "agent" or "persona" concept — a persona is a system prompt
(`--system-prompt`, `--append-system-prompt`, or `SYSTEM.md` in the agent dir).

For an unattended principal, prefer naming capability explicitly over letting it be
discovered:

```bash
export PI_CODING_AGENT_DIR=/home/<name>/pi-agent    # its own config dir
export PI_SKIP_VERSION_CHECK=1
pi --print --mode json \
   --session-id <derived> --session-dir "$WS/.harness/pi" \
   --no-extensions --no-mcp --no-skills --no-prompt-templates \
   --no-context-files --no-approve \
   --system-prompt /home/<name>/SYSTEM.md \
   --tools read,bash \
   --provider litellm --model claude-haiku \
   "$PROMPT"
```

Then add back one flag at a time: `-e ./one-extension.ts`, `--skill /path/to/skill`.
`--tools` with plain names **replaces** the defaults (`read,bash,edit,write`);
`--tools +codemode,-write` is a delta; `--exclude-tools 'mcp__*'` is a denylist.

## Two traps that cost a day each

**Skills are keyed to `$HOME`, not to the agent dir.** pi loads
`$HOME/.agents/skills` regardless of `PI_CODING_AGENT_DIR`. A fleet agent that
points `PI_CODING_AGENT_DIR` somewhere private but inherits the operator's `HOME`
**silently picks up the operator's personal skills**. Set `HOME` as well, or pass
`--no-skills`.

**The agent *directory* must be writable, not just its files.** pi takes lockfiles
by `mkdir`-ing inside it. A read-only directory does not produce a permission
error — it degrades to `No API key found for the selected model`, exit 1, with no
mention of permissions anywhere. Custom providers from `models.json` simply vanish.

## Providers and the model

Providers come from `models.json` in the agent dir:

```json
{"providers": {"litellm": {
  "baseUrl": "https://litellm.civil.payne.io/v1",
  "api": "openai-completions",
  "apiKey": "$LITELLM_MASTER_KEY",
  "models": [ … ]
}}}
```

`apiKey` accepts `$VAR`, `${VAR}`, a literal, or `!command` — use the env form so no
secret is written to disk. Credential precedence is `--api-key` → `auth.json` →
`models.json` → provider env var.

**`pi auth check --provider <id> --json` is the readiness probe** — `ready` and
exit 0, or `not_ready`/`invalid` and exit 1/2. Run it when arming, before spending
anything on a model.

## MCP, and the context-window lever

Servers are declared in `<agent-dir>/mcp.json` in the Claude-Desktop shape.
`command` means stdio, `url` means HTTP; `sse` is rejected. Values in `env` and
`headers` support `${VAR}` and whole-value `!command`.

The part worth knowing is **exposure**, which decides how much of a server's
surface costs you context: `codemode` (default — reachable only from code, never
declared), `deferred` (declared only once a tool search matches), `direct`
(declared like a built-in), `hidden`. A server with fifty tools on `direct` will
dominate the prompt; the same server on `codemode` costs nothing until used.

`pi mcp list [--json]` connects to every enabled server and **exits 1** if one is
down — a usable health check that needs no model.

## The output stream, and where wrappers go wrong

`--mode json` emits strict JSONL on stdout, **diagnostics on stderr**. Two rules:

- **Never merge stderr into stdout.** On a session's first run pi writes
  `Warning: No project session found with id …; creating a new session` to stderr.
  Merging it corrupted the JSONL and sent a slice of the prompt to the register as
  the agent's report. The wrapper captures stdout only, deliberately.
- **`agent_end` is not the end — `agent_settled` is.** Retry, compaction recovery,
  steering and queued follow-ups all continue past `agent_end`.

`message_update` records are delta-only; rebuild from deltas or just take
`message_end.message`, which is what the wrapper does.

## Installing it for a principal

pi is installed **per user** and the operator's `~/.nvm` is unreachable from another
uid (`/home/payne` is `0700`). Options: install globally against the system node
(v22.22.1, which satisfies pi's `>=22.19.0`), give the principal its own node, or —
as `cos` does — run under an existing account with `PI_CODING_AGENT_DIR` pointed
elsewhere.

A fresh `$HOME` needs almost nothing: pi creates its own agent dir, and two files
make it work end to end — `models.json` (the provider) and `settings.json`
(`defaultProvider`, `defaultModel`, `quietStartup`). **pi never writes
`settings.json` itself.**

## The worked example on this box

`/data/repos/cos/src/cos/pi.py` runs pi unattended and is worth reading before you
write anything new. It uses its own `PI_CODING_AGENT_DIR` so the operator's config
"is neither read nor written", derives session ids with `uuid5`, takes completion
from `agent_settled`, raises asyncio's stream limit to 64 MB because one large tool
result on one JSONL line kills a 64 KB `readline` and surfaces as "network error",
and **prepends the node bin directory to `PATH`** — because pi is a node script and
a systemd unit's PATH is not a login shell's. That last one will bite any fleet
principal running pi.
