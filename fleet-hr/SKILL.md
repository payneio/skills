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
id -nG | tr ' ' '\n' | grep -qx fleet-ops && echo "can operate the fleet"
ls /run/fleetix/fleetixd.sock                 # the privileged half
wildpc secret get DOCKET_TOKEN                # minting a ticket needs the owner token
```

**You do not need sudo.** Membership of `fleet-ops` is the authority: it reaches
every principal's home by ACL, and it opens `fleetixd`'s socket, which does the
things only root can — creating an account, resolving secrets into the credential
file, controlling units. A principal's unit sets `NoNewPrivileges`, so sudo could
never have worked from one anyway; asking the daemon is the path that exists.

Two things are still not yours: **minting a docket enrolment ticket** needs the
owner token, and **a principal may not operate on itself** — the daemon refuses
it, so your own changes go through the operator or through cos.

If reading a credential is refused by your harness, say the check is outstanding
and hand over the exact command. A verification you could not perform is not a
verification.

## Two facts that explain most confusion

**1. One agent is one uuid, in two places that matter plus one that named it.**
Get it wrong anywhere and the agent runs, polls, and is never offered anything:

| system | as | when |
|---|---|---|
| wild-life | a **Person** — its uuid is where the identity comes from | **setup only** |
| fleetix | `--principal-id <uuid>` | always |
| docket | the party `wild-life:person:<uuid>` on its credential | always |

**A fleet agent operates through fleetix and docket only.** Wild-life appears here
once, at hire time, because the Person id is the identity everything else points
at — the party string merely *contains* that uuid, and docket never calls
wild-life. Do not give a fleet agent a wild-life worker token: its work arrives as
things it is offered, and it answers by moving them.

The exceptions are **cos** and assistants driven by hand, which are a different
kind of party and deliberately do hold wild-life credentials.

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
fleetix ls                  # who exists, what each is for, armed or not, up or not
fleetix show <name>         # row, credentials (names only), unit, journal
sudo fleetix doctor         # the checks that encode what has actually broken here
fleetix logs <name> -f      # journalctl _UID=<uid> — provenance the agent did not write
fleetix rewrite-unit <name> # lay today's unit over an old one, keeping its RestartSec
```

`ls` reads liveness from the kernel, so it works without `sudo` and shows `?`
rather than guessing for anything it could not read. `doctor` refuses outright
without `sudo` instead of reporting checks it could not make.

`/var/lib/fleetix/principals.yaml` has been observed stale (rows claiming `unarmed`
when armed, and a `docket_identity` describing the uid-over-socket scheme docket
removed). **Diagnose from `fleetix ls`, not the file.** `next_uid` in that file is
the one field worth reading directly — never predict the next uid; `fleetix
provision --plan` names it (purged uids come back after a quarantine).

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

This is the frequent verb, and it needs no privilege. What an agent *is* lives in
`/srv/fleet/declared/<name>/` — `principal.toml` and a `home/` tree holding its
loop, its prompt, its skills, its settings. Edit that, then:

```bash
fleetix apply <name> --plan     # exactly what would change in its home
fleetix apply <name>            # write it, and restart so it takes
```

Keep the declared directory in git: then what an agent is has a history, a bad
prompt is reverted by applying an older commit, and the diff is the review.

You can also write into a home directly — `fleet-ops` reaches it — but prefer the
declaration, because a change made only in the home is invisible to everyone
afterwards, including you.

Credentials rotate rather than reappear: docket keeps only a hash, so `rotate`
mints a replacement and revokes the old one in one act.

Credentials rotate rather than reappear: docket stores only a hash, so `rotate`
mints a replacement and revokes the old one in one act, leaving a record.

## Choosing an assistant

`runtimes/` has a file each. The short opinion:

| want | use |
|---|---|
| to prove the wiring, spending nothing | `echo` — always the first install |
| a composable agent that does one job | `pi` — stores no session state |
| general work on Anthropic models | `claude` |
| the same, plus a language server and web access | `claude-coder` — same assistant, wider allowlist |
| an Amplifier engine | `amplifier-agent`, **not** the `amplifier` CLI |
| opencode specifically | read `runtimes/opencode.md` first — it is the weakest wrapper here |

Prefer the narrowest wrapper that does the job. `claude` and `claude-coder` are the
**same assistant** with different tool allowlists and turn budgets — neither does
anything with git; whether an agent can clone is decided by whether you gave it a
`GITHUB_TOKEN`.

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

## Reference files

| file | read it when |
|---|---|
| `hire.md` | making a new agent — the sequence and its checkpoints |
| `workforce.md` | who is on staff, what they do, whether it is working |
| `model-access.md` | wiring an agent to a model, and what credential to give it |
| `retire.md` | letting one go — the four-system checklist |
| `troubleshoot.md` | an agent exists but is not working, indexed by symptom |
| `runtimes/pi.md` | arming with `pi` — and composing one from parts |
| `runtimes/claude-code.md` | arming with `claude` or `claude-coder` |
| `runtimes/amplifier.md` | arming with `amplifier-agent`, or the `amplifier` CLI |
| `runtimes/opencode.md` | arming with `opencode` — read before choosing it |
