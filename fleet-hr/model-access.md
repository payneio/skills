# Model access and credentials

Every agent needs two things the operator must arrange: a way to reach a model, and
a credential to do it with. Both are the same shape for all the runtimes, which is
why they live here rather than being repeated per-wrapper.

## The proxy

LiteLLM is at **`https://litellm.civil.payne.io`** and fronts every model this box
can reach — Anthropic, OpenAI, Google, GitHub Copilot, and the local vLLM. A principal does not need its own vendor
account; it needs a key for the proxy.

It speaks **two shapes on different paths**, and choosing the wrong one is the most
expensive mistake on this page:

| your assistant is | base URL | why |
|---|---|---|
| **Anthropic-shaped** (Claude Code, amplifier-agent) | `https://litellm.civil.payne.io` — **no `/v1`** | the SDK appends `/v1/messages` itself and lands on the proxy's native Anthropic endpoint, where tool blocks pass through untranslated |
| **OpenAI-shaped** (pi, opencode) | `https://litellm.civil.payne.io/v1` | the ordinary OpenAI-compatible path |

**Why `/v1` is a trap for Anthropic-shaped clients.** Setting the base URL to
`…/v1` pushes the client onto the chat-completions translation path, where the
proxy must synthesise `tool_call_id` round-trips between two schemas. It raises
`AnthropicException - 'tool_call_id'` **the moment a tool is used** — and a plain
question works fine. So the smoke test passes and the failure waits for real work,
which is the worst available shape for a bug.

## The local model

`qwen` is **Qwen3-30B-A3B** (int4, MoE — 30B total, ~3B active) on the box's RTX
4090, served by vLLM (`https://vllm.civil.payne.io`) and reachable through the
proxy like anything else — go through the proxy, not at vLLM directly.
Tool calling is on (Hermes parser) and it is genuinely usable for agent work.

Two constraints decide whether it fits:

- **32k context, hard.** This is the binding limit. A harness that ships a system
  prompt, `AGENTS.md`, tool schemas and history every turn will reach it quickly,
  and there is no larger local option. Long-running or repo-heavy work wants a
  hosted model; classification, triage, summarising and short tool loops do not.
- **Reasoning comes back out-of-band** as `reasoning_content`, not in `content`. A
  wrapper reading only `content` sees an empty answer from a thinking pass.

Two aliases, and the distinction matters: **`qwen`** thinks, **`qwen-nothink`** does
not. For tool loops prefer the non-thinking one — deliberation the wrapper cannot
use is latency you pay for twice. Note `qwen-nothink` is reserved for the intent
router's own internal calls and is deliberately **not** in the routable pool; if you
want it for an agent, name it explicitly.

## Choosing a model: name one today, `auto` eventually

`auto` is a sentinel the intent router rewrites per request, picking a model from
the intent rather than from whoever typed the config. That is the direction this
stack is going, and the destination is everything on `auto` — a fleet whose agents
each name a model is a fleet where every model decision is frozen at hire time and
has to be re-made by hand.

It is not there yet, and the gaps bite agent loops specifically:

- **The context constraint comes from the extracted intent, not your full payload.**
  `qwen` is in the routable pool at 32k, so a long conversation can be routed onto
  a model that cannot hold it.
- **The chosen model can change between turns.** Tool-call formats and
  `tool_call_id` handling differ by provider, and a loop whose provider changes
  mid-conversation produces bugs that are painful to reproduce.
- **The extractor is tuned for OpenClaw's payload shape.** Another harness's
  system-prompt-plus-history may extract badly and look "complex" every time —
  which is exactly the over-routing the router exists to avoid.
- **It adds a classifier call before every request**, so hosted-model traffic picks
  up a dependency on the local GPU being up.

So for a long-running agent loop, **name a model today**. For the one-shot,
stateless work an agent also does — classifying, summarising, triaging a single
item — `auto` is already the better choice, and using it there is how the router
gets the traffic it learns from.

**What would change this answer:** the learned overlay (`capabilities.learned.yaml`)
being validated and switched on, a context constraint computed from the whole
request rather than the extracted intent, and an extractor that handles agent-shaped
payloads. If you are reading this after those have landed, re-test `auto` on a real
agent loop before assuming the advice still holds — this section is a snapshot of a
system being actively improved, not a verdict on it.

Two things to know either way. Naming a model is a hard guarantee of pass-through
*today* (`route_only: [auto]`), but that is configuration, not law: if
`INTENT_ROUTER_ROUTE_ALL` is turned on, everything is routed regardless of what it
asked for. And a per-request escape hatch exists — `metadata.router_model` — for
pinning one call without pinning the agent.

## How a credential reaches a principal

Fleetix copies secrets in at provision time. The syntax is `--secret NAME=SECRET`,
where `NAME` is the env var the agent will read and `SECRET` is the Wild PC secret
to fetch; `--secret FOO` alone means both are `FOO`.

```bash
sudo fleetix provision <name> --principal-id <uuid> \
     --description "what this one is for" \
     --secret ANTHROPIC_API_KEY=AGENT_<NAME>_LITELLM_KEY
```

A fleet agent usually needs exactly one credential — a model key. Its docket
identity it buys for itself from a ticket, and it has no business in wild-life.

Mechanically, in order: every secret is resolved **before** a uid is allocated, so a
missing one fails cleanly rather than leaving half a principal. Values are written
to **`~/.config/fleet/env`, mode `0600`, owned by the principal**, as plain
`KEY=value` lines. The systemd unit carries `EnvironmentFile=%h/.config/fleet/env`
and **no `Environment=` at all** — that is deliberate, so every URL, directory and
runtime choice lives in `~/agent` and only credentials come from fleetix.

`~/.config/agent/env` is the agent's own file, sourced after systemd has injected
the fleet vars, so it can reference them with ordinary shell expansion. Use the `:?`
form so a missing credential fails loudly instead of sending an empty header:

```bash
ANTHROPIC_API_KEY=${AGENT_LITELLM_KEY:?no model credential}
ANTHROPIC_BASE_URL=https://litellm.civil.payne.io
```

**These are copies, not references.** Nothing revokes them when the agent is
retired — see `retire.md`.

## Give each agent its own key, not the master key

The habit on this box has been to hand principals `LITELLM_MASTER_KEY`. **Do not
continue it.** That key is the proxy's *admin* credential, shared by seven
deployments, and a principal holding it can call every model with no cap, read and
modify models in the database, and **mint, list and revoke every other service's
keys**. Rotating it means touching all seven at once. It is also aliased as
`ANTHROPIC_API_KEY` in at least one service, so grepping for who holds it by
variable name under-reports.

**LiteLLM already supports per-key scoping and the Postgres backing it needs is
already configured**, so the narrow path costs nothing to adopt:

```bash
# as the operator, once per agent
curl -sS -X POST https://litellm.civil.payne.io/key/generate \
     -H "Authorization: Bearer $LITELLM_MASTER_KEY" \
     -H 'Content-Type: application/json' \
     -d '{"key_alias":"agent-<name>",
          "models":["claude-haiku","qwen"],
          "max_budget":10, "rpm_limit":60, "duration":"90d"}'
```

Store the returned key as its own Wild PC secret (`AGENT_<NAME>_LITELLM_KEY`) and
provision with `--secret ANTHROPIC_API_KEY=AGENT_<NAME>_LITELLM_KEY`. Because the
`NAME=SECRET` indirection renames it on the way in, **nothing in `~/agent` or
`~/.config/agent/env` changes** — the agent still reads `ANTHROPIC_API_KEY`.

What this buys, concretely: retiring an agent becomes one `POST /key/delete`
instead of a seven-deployment rotation; an agent restricted to `["qwen"]` cannot
spend money at all; and per-agent spend becomes visible rather than pooled.

*(This is the recommended pattern, not yet the installed one. Verify the key works
with `--harness echo` before arming anything on it.)*

## What the proxy records

Everything a fleet agent sends through LiteLLM is written to the operator's disk:
full request and response logging is on (`/data/castle/litellm/full-logs`), and
roughly half of `auto` traffic is additionally sampled to the intent router's
training data. That is fine for this box — one owner, one machine — but it means an
agent's prompts are not private to it, and anything an agent is told is
operator-readable afterwards. Say so if you are ever asked to give an agent
something sensitive.
