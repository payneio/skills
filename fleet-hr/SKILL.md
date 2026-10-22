---
name: fleet-hr
description: >-
  Hire, inspect, improve and retire the agents that run as their own Unix users on
  this machine — a fleetix fleet driven by docket. Use this whenever someone wants a
  new agent ("make me an agent that watches the build", "hire another coder", "add a
  researcher"), wants to know how the fleet is doing ("is planner stuck?", "what are
  my agents doing", "why does coder keep restarting", "it polls but never does
  anything"), wants to change what an existing agent runs (its assistant, model,
  pacing, credentials), or wants one gone ("retire probe", "fire the researcher").
  Also use it when choosing between claude-code, pi, opencode and amplifier-agent
  for an agent. Not for changing fleetix's or docket's own source — that is each
  repo's AGENTS.md.
---

# Fleet HR

The fleet is agents that are **Unix principals**: each has its own uid, home,
credential and systemd user manager ([fleetix](https://github.com/payneio/fleetix)),
and is driven by what is owed to it ([docket](https://github.com/payneio/docket)).

Both repos document themselves unusually well, and this skill does not repeat them.
`fleetix/docs/` owns identity and the `~/agent` contract; `docket/harness/README.md`
owns the protocol, the runner and every wrapper. **Read them for mechanism** — an
hour of rediscovery is the alternative, and it is what this skill exists to save.

What is here instead is the part no single repo can own: the join across systems,
and the traps that stay invisible until they bite.

## Before anything: can you?

```bash
sudo -n true                       # provision/retire/doctor need root
wildpc secret get DOCKET_TOKEN     # minting a ticket needs the owner token
```

A shell with `no_new_privs` — an agent sandbox, typically — cannot use sudo at all,
so a fleet principal cannot hire, read another home, or retire anything. That is
fleetix working, not a misconfiguration.

**If either check is refused, say so and hand the step back rather than working
around it.** Harnesses commonly block reading credentials, including the party
check below. A verification you could not perform is not a verification; give the
operator the exact command and let them run it.

## Two facts that explain most confusion

**1. One agent is one uuid in three places.** Get it wrong anywhere and the agent
runs, polls, and is never offered anything:

| system | as |
|---|---|
| wild-life | a **Person** — its uuid is the root of the other two |
| fleetix | `--principal-id <uuid>` |
| docket | the party `wild-life:person:<uuid>` on its credential |

Optionally a fourth: a wild-life **worker token** if it will touch wild-life.

```bash
fleetix ls --json                                                  # principal_id
curl -sS $D/credentials -H "Authorization: Bearer $DOCKET_TOKEN"   # party
```

**2. Nothing in this stack routes work.** Fleetix schedules nothing; docket delivers
nothing — work is *offered* and the agent asks. So an agent with no source of work
polls forever, logs `nothing to answer`, and looks perfectly healthy. **This is the
normal failure, not the identity mismatch.** Provisioning creates capacity, never
demand.

On this box the thing that offers work is **cos**, and its standing prompt
(`/data/repos/cos/src/cos/agent/COS.md`) names its delegate explicitly. An agent
missing from that chain will never be given anything no matter how correct its
identity is. Check what will wake an agent before you check anything else.

## Look before acting

Every written description of this fleet goes stale, including this one — which is
why it names no agents and no uids. Ask the machine:

```bash
fleetix ls                  # who exists, armed or not, up or not, restarts
fleetix show <name>         # row, credentials (names only), unit, journal
sudo fleetix doctor         # the checks that encode what has actually broken here
fleetix logs <name> -f      # journalctl _UID=<uid> — provenance the agent did not write
```

`/var/lib/fleetix/principals.yaml` has been observed stale (rows claiming `unarmed`
when armed, and a `docket_identity` describing the uid-over-socket scheme docket
removed). **Diagnose from `fleetix ls`, not the file.** `next_uid` in that file is
the one field worth reading directly — never predict the next uid, because retired
probes consume numbers and the uid is never reused.

## The four verbs

| | |
|---|---|
| **Hire** | `hire.md` — the sequence, and the demand step people forget |
| **Check on** | below; `troubleshoot.md` when something looks wrong |
| **Improve** | mostly one file: `~/.config/agent/env`, below |
| **Retire** | `retire.md` — four systems, and `fleetix retire` revokes none of them |

### Check on

Two distinctions matter more than the green dot:

- **Uptime vs restarts.** The runner is single-pass by design, so a supervisor
  restarting it is not the same as an agent that cannot stay up. Restarts climbing
  while uptime sits near zero means `Restart=` is being used as a scheduler, which
  destroys the only signal that notices a real crash loop.
- **Quiet vs stalled.** Docket reports both. An agent reporting every minute without
  progressing keeps *quiet* near zero forever while *stalled* grows. Chase stalled.

### Improve

`~/.config/agent/env` is the principal's own, read on every start, written once and
never overwritten — model, endpoint, pacing, per-wrapper variables. Secrets are not
repeated there; they are in `~/.config/fleet/env` and may be referenced by name.

Changing the assistant means re-arming (`install.sh --harness <other> --arm
--force`, which keeps `~/agent.bak`), then restarting through the principal's own
manager:

```bash
sudo -u <name> XDG_RUNTIME_DIR=/run/user/<uid> systemctl --user restart fleet-agent
```

Credentials rotate rather than reappear: docket stores only a hash, so `rotate`
mints a replacement and revokes the old one in one act, leaving a record.

## Choosing an assistant

`runtimes.md` has the per-wrapper detail. The short opinion:

| want | use |
|---|---|
| general work on Anthropic models | `claude-code` |
| the same, but it must clone and push | `claude-coder` — note its token is usually broad; scope it |
| a local model (the box's own vLLM) | `pi`, or `opencode` if you want its personas |
| Amplifier bundles | `amplifier-agent`, on a **native** endpoint, never `/v1` |
| to prove the wiring, spending nothing | `echo` — always the first install |

Prefer the narrowest wrapper that does the job: the difference between `claude-code`
and `claude-coder` is the tool allowlist and the credential blast radius, not the
model, and switching later is one line.

## Traps

- **`--harness echo` first, always.** It separates "cannot reach the register" from
  "the assistant is misconfigured" — identical symptoms once a model is involved.
- **`~/.config` must be the principal's own.** A runtime that cannot create its
  state directory dies at `mkdir` the first time it is given real work, not at
  startup — so it tests green for days.
- **An error body is a value.** `jq length` on `{"detail":"Not Found"}` is 1, so a
  404 once counted as one item of work and a model ran every minute against a
  phantom. Check status before measuring payload.
- **A declarative system undoes an imperative `disable`.** If an agent ever ran as a
  Wild PC job, retire the manifest; a later `wildpc apply` re-arms it otherwise.
- **Through a proxy, use the provider's native endpoint.** On `/v1` an
  Anthropic-shaped assistant answers plain questions and fails the moment a tool is
  used — the worst way to be broken, because the smoke test passes.

`troubleshoot.md` indexes these by symptom, which is how you will arrive at them.
