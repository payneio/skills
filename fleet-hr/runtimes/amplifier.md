# amplifier, and amplifier-agent

**These are two different programs** from two different upstreams, with two
different state trees, two different contracts and two different wrappers. Blurring
them is the most common mistake made about this pair.

| | `amplifier` (the CLI) | `amplifier-agent` |
|---|---|---|
| upstream | `microsoft/amplifier` | `microsoft/amplifier-agent` |
| what it is | a modular platform you drive | **an engine built to be driven** |
| state | `~/.amplifier/` | `~/.amplifier-agent/` |
| bundles | yes — the whole point | **none**; one sealed manifest shipped in the wheel |
| provider modules | any, including third-party | a closed set of nine |

The wrapper's own first line puts it best: *"amplifier-agent — the engine, not the
`amplifier` CLI beside it. They are different programs; this is the one built to be
driven."*

**For a fleet agent, use `amplifier-agent`.** The CLI is the richer system, but its
setup (`amplifier init`) is interactive and has no documented non-interactive
bootstrap, so arming a principal on it means hand-writing `~/.amplifier/settings.yaml`
and `keys.env`. That is the single biggest obstacle to the CLI as a fleet runtime,
and it is why `researcher` runs the engine instead.

## amplifier-agent

```bash
amplifier-agent run -y --session-id <id> [--resume] \
  --cwd "$WS" --config "$WS/.harness/amplifier-agent/host-config.json" \
  --output json --display ndjson "$PROMPT"
```

- **`-y` is not optional.** The approval gate is `-y` > `-n` > host config >
  TTY prompt > **exit 2 `approval_unconfigured`**. A headless run with no declared
  policy runs nothing at all.
- **Resuming needs both parts.** The session id is chosen by the caller *and*
  `--resume` is a separate boolean. Passing the id without the flag silently starts
  a fresh conversation — which reads as an agent with no memory rather than as a
  bug. The wrapper keeps a `ran` sentinel purely to decide whether to pass it.
- Stdout is **one envelope line** and streams are strictly separated, so parsing
  needs none of the guessing the other wrappers do.
- It has the **`report_outcome` MCP tool** — one of only two assistants here that
  does.

Capability is tuned entirely through **host config**, because the bundle is sealed:
`approval`, `provider`, `mcp.configPath`, `skills.skills[]` (host roots append to
the bundle's), `skills.visibility`, `debug.rawLlmPayloads`. There is no `--bundle`
flag and no bundle discovery.

Environment: `AMPLIFIER_AGENT_PROVIDER`, `AMPLIFIER_AGENT_MODEL`,
`AMPLIFIER_AGENT_MODE` — deliberately distinct from the CLI's names so a box
running both never has one variable meaning two things.

## The provider asymmetry — and the trap it creates

`amplifier-module-provider-litellm` fronts the proxy properly: it fetches per-model
capabilities, gates unsupported parameters, handles prompt caching, and **repairs
tool sequences** by injecting a synthetic result for an orphaned tool call, which
otherwise wedges a session permanently.

**It only works with the CLI.** `amplifier-agent` accepts nine provider modules
(`anthropic, openai, azure-openai, ollama, github-copilot, openai-chatgpt,
chat-completions, gemini, vllm`) and refuses anything else with
`config_invalid_provider_module`.

So for amplifier-agent, use the **`anthropic`** module pointed at the proxy's
native endpoint:

```bash
AMPLIFIER_AGENT_PROVIDER=anthropic
AMPLIFIER_AGENT_MODEL=${AGENT_MODEL:-claude-sonnet}
ANTHROPIC_BASE_URL=https://litellm.civil.payne.io   # no /v1
```

The wrapper never sets `base_url`, so the module passes `None` through and the
vendored Anthropic SDK reads `ANTHROPIC_BASE_URL` itself and appends
`/v1/messages` — landing on the proxy's native Anthropic path, where no tool-shape
translation happens. Adding `/v1` yourself pushes it onto the translation path and
it raises `AnthropicException - 'tool_call_id'` the moment a tool is used, while
plain questions keep working. See `../model-access.md`.

## amplifier (the CLI), if you do use it

```bash
amplifier run --output-format json --mode single [-B bundle] [-p provider] [-m model]
```

Its strength is composition. A **bundle** is a `bundle.md` — frontmatter plus prose
— declaring providers, tools, orchestrator, context and hooks, each fetched by git
clone and cached. Bundles include *behaviors* and nest as *sub-bundles*;
`/data/repos/payne-amplifier` is the worked example.

The **routing matrix** is the piece worth knowing even if you never run the CLI: it
maps semantic roles (`general`, `fast`, `coding`, `reasoning`, `vision`,
`critical-ops`, …) to ranked provider/model candidates, and a hook rewrites each
agent's preferences at session start. It is the same idea as `auto` at the proxy,
one layer up.

Two practical notes. Its stdout opens with a banner before the JSON, so anything
parsing it must skip to the first line beginning an object — two real incidents are
recorded in the wrapper's comments. And `--provider` takes the *settings id*
(e.g. `litellm-proxy`), not a vendor name.

## Installing either for a principal

Both are **uv tools**, installed as the user that will run them — installing as root
while the service runs unprivileged leaves the binary undiscoverable. Both need
`git` at runtime, because modules and bundles are cloned.

```bash
uv tool install --from "git+https://github.com/microsoft/amplifier-agent@<tag>" amplifier-agent
amplifier-agent-post-install     # primes the bundle cache; without it the first run stalls 30–60s
amplifier-agent doctor && amplifier-agent verify
```

Pin a tag. `researcher` was installed from `@main`, so its engine has drifted from
the operator's pinned version — fine until it isn't, and invisible until you look.
