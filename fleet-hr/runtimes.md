# The assistants, and which to pick

`docket/harness/wrappers/` is the authoritative list and `docket/harness/README.md`
documents the contract. This file carries only what bears on *choosing* one and
wiring it on this box.

Each wrapper knows exactly one assistant, because the four disagree about
everything that matters here — how to run non-interactively, how to resume, and
where the session handle comes from.

## The decision

Pick the narrowest wrapper that does the job. The difference between wrappers is
the tool allowlist and the credential blast radius far more than the model, and
switching later is one `--harness` re-arm.

| | pick when | avoid when |
|---|---|---|
| `echo` | always, as the first install | you need it to do anything |
| `claude-code` | general work on Anthropic models | the model should be local |
| `claude-coder` | it must clone, branch and push | a read-only job — its token is usually blanket `repo` |
| `pi` | local model; you want no stored state | you need MCP-validated outcomes |
| `opencode` | local model; you want its agent personas | nothing else needs them |
| `amplifier-agent` | the work is an Amplifier bundle | a simpler wrapper would do |

## How each is driven

| | non-interactive | continuation | handle |
|---|---|---|---|
| `claude` / `claude-coder` | `-p --output-format json` | `--resume <id>` | captured from output |
| `pi` | `-p --mode json` | `--session-id <id>`, created if missing | **chosen by the caller** |
| `opencode` | `run --format json` | `-s <id>` or implied by `--dir` | captured, or from the workspace |
| `amplifier-agent` | `run --output json --display ndjson` | `--session-id` **plus** explicit `--resume` | chosen |
| `amplifier` (CLI) | `run --output-format json` | `--resume <id>` | captured |

`pi` is the one that stores nothing: it derives a stable session id from the
subject, so a subject declined and re-offered later resumes without the runner
having remembered anything. `amplifier-agent` is the one most easily got wrong —
passing a session id without the resume flag silently starts fresh every pass,
which reads as an agent with no memory rather than as a bug.

## Variables, per wrapper

Prefixed per program on purpose, so a box running several does not have one name
meaning two things. Set them in the principal's `~/.config/agent/env`.

```
CLAUDE_MODEL  CLAUDE_MAX_TURNS  CLAUDE_MCP_CONFIG  CLAUDE_ALLOWED_TOOLS
PI_PROVIDER  PI_MODEL
OPENCODE_MODEL  OPENCODE_AGENT
AMPLIFIER_PROVIDER  AMPLIFIER_MODEL
AMPLIFIER_AGENT_PROVIDER  AMPLIFIER_AGENT_MODEL  AMPLIFIER_AGENT_MODE
HARNESS_DEBUG=1      keeps the assistant's raw stdout in the workspace
```

## Reaching a model on this box

**Anthropic-shaped assistants through litellm: use the native endpoint.**

```bash
ANTHROPIC_BASE_URL=http://127.0.0.1:4000        # no /v1
ANTHROPIC_API_KEY=${LITELLM_MASTER_KEY:?LITELLM_MASTER_KEY not set}
```

On `/v1` the proxy must translate tool results into Anthropic's shape and raises
`AnthropicException - 'tool_call_id'` the moment a tool is used. A plain question
works, so the smoke test passes and the failure waits for real work.

**OpenAI-native assistants (`pi`, `opencode`) can use the local model directly** —
point them at litellm and name a local alias. Prefer the non-thinking variant for
tool-loop work: thinking mode spends hundreds of tokens deliberating before acting
and the deliberation is not something a wrapper can use. Both call tools correctly.

**On credentials:** `LITELLM_MASTER_KEY` is the proxy's *admin* key and is shared
widely on this box. Handing it to a principal gives that uid the whole proxy. Where
a narrower credential exists, use it — this is the same argument as scoping
`claude-coder`'s GitHub token, and it is the argument `retire.md` cares about,
because a shared secret is not revoked by retiring the agent that held it.

## How outcomes come back

Three channels; the runner takes the first that answers:

1. **`report_outcome` MCP tool** — validated, a bad call refused with a reason it
   can act on. Only `claude-code` and `amplifier-agent` have it.
2. **An ````outcome```` block** in the final response — every assistant supports
   this, and it is the floor rather than the fallback.
3. **Its prose**, grepped for a blocker. Last resort; may only be wrong toward
   `progressed`.

For wrappers without the MCP tool, what the assistant is *told* matters more:
`AGENTS.md` is copied into every workspace on every run (and again as `CLAUDE.md`,
since not every tool follows a symlink) and asks for the block.
