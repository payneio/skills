# Hiring an agent

Six steps. Each produces something the next one needs, so a failure stops the
sequence rather than being worked around — an agent half-hired is worse than none,
because it looks present and is never offered anything.

**The step most often skipped is the last one: arranging what will offer it work.**
Nothing in this stack routes anything. Fleetix schedules nothing, docket delivers
nothing, and cos — the thing that actually offers work here — names its delegate in
a prompt file. An agent nobody offers anything to is indistinguishable from a
healthy idle one, and two principals on this box sat that way for two months. Decide
where its work will come from before you provision, not after it is silent.

Set these once:

```bash
D=http://localhost:9006                      # docket; the board is the same origin
W=http://localhost:9005                      # wild-life — step 1 only
DOCKET_TOKEN=$(wildpc secret get DOCKET_TOKEN)
WL_TOKEN=$(wildpc secret get WILD_LIFE_TOKEN)
```

## 0. Decide what it is before allocating anything

A principal's name is permanent in practice: it is the uid's name, the home
directory, the journal's subject and the docket credential's label. Pick the role,
not the implementation — `researcher`, not `claude-researcher`, because the
assistant behind it is the thing most likely to change.

Settle the assistant too (`runtimes/` has a file each; SKILL.md has the table). You can arm with `echo`
and decide later, which is often the right move.

Decide where its work will come from: an entry you post by hand, a scheduled job
that offers one, or a place in cos's delegate chain. If the answer is "I'll sort
that out later", expect silence and do not mistake it for a fault.

Do not predict its uid: `fleetix provision --plan` names it (the lowest purged uid
past its quarantine, else `next_uid`).

**Never provision a principal to try something out.** Each real one takes a uid and
a subordinate id block, and keeps them until someone purges it. On 2026-12-08 one
hire made eight principals in eleven minutes (`test`, `financetest`, `finance2`,
`financecheck`, …) and used up the last free blocks, after which `useradd` failed
for everyone. `--plan` answers "what would this do" without allocating anything.
If you truly need a throwaway account, provision it with `--scratch`: retiring it
purges it and frees its uid at once.

**If a step needs something you don't hold** (`WILD_LIFE_TOKEN` for step 1, the
LiteLLM master key for a key, `DOCKET_TOKEN` for a ticket), stop there: say which
steps are done, which remain and the exact commands, and leave the entry for the
operator. Don't work around it by provisioning, retiring and re-provisioning.

## 1. A Person in wild-life — for the identity, and nothing else

Its uuid is what the other two systems point at. This is the only step that
touches wild-life, and the agent itself never will.

```bash
curl -sS -X POST $W/people -H "Authorization: Bearer $WL_TOKEN" \
     -H 'Content-Type: application/json' \
     -d '{"name":"<Name>","notes":"fleet agent"}'
```

Keep the returned `id`. That is all you need from wild-life.

**Do not mint a wild-life worker token for a fleet agent.** It has no reason to
read or write a life model: work reaches it as docket entries and it answers by
moving them, which is the whole point of the register. A token here widens the
agent's reach for no capability it needs, and becomes one more thing to revoke
later. `cos` and hand-driven assistants are the exception and are provisioned
differently.

## 2. Provision the principal

```bash
fleetix provision <name> --principal-id <uuid> \
     --description "<one line: what this agent is for — `ls` prints it>" \
     --secret ANTHROPIC_API_KEY=AGENT_<NAME>_LITELLM_KEY --plan
```

Run with `--plan` first; it prints the steps and changes nothing. Drop it to
apply, once. Nothing is recorded unless `useradd` succeeds, so a failure here
costs nothing — read the error rather than retrying under a new name. No sudo: `fleetix` routes this to `fleetixd`, which does the root half.
Secrets cross as **names** — the daemon resolves them — so you furnish a
credentialed principal without ever holding a credential.

Better still, declare it instead and let one command do the whole thing: put
`principal.toml` and a `home/` tree in `/srv/fleet/declared/<name>/` and run
`fleetix apply <name>`. That provisions if it is new, writes the files, and
restarts — and leaves a declaration anyone can read afterwards.

What you get: a uid from the never-reused range, a `0700` home, `~/.config/fleet/env`
at `0600` holding those secrets, a `fleet-agent` unit enabled at boot, and `~/agent`
as an unarmed stub that exits saying nothing is installed. `fleetix ls` will show it
as waiting for one.

**Check the home is the principal's own**, including `~/.config`. A runtime that
cannot create its own state directory dies at `mkdir` the first time it is given
real work and not one moment earlier — which means it tests green for days. `sudo
fleetix doctor` checks this now; run it.

## 3. A docket credential, by way of a ticket

The owner writes a ticket naming the party. The agent cannot choose who it is — a
ticket whose holder named its own party would be the owner's token with extra steps.

```bash
curl -sS -X POST $D/enrolments -H "Authorization: Bearer $DOCKET_TOKEN" \
     -H 'Content-Type: application/json' \
     -d '{"party":"wild-life:person:<uuid>","label":"<name>","expires_in_hours":1}'
```

That returns a `dke_…` ticket, short-lived and single-use. `/board/access` does the
same from a page if you would rather see it.

The principal spends it in the next step: the harness takes `DOCKET_API_KEY` as
either a credential (`dk_…`) or a ticket (`dke_…`), and given a ticket it enrols
once and writes the resulting credential to `~/.docket/credential`. So one variable
either *is* the identity or *buys* it, and you never have to handle the `dk_…`.

## 4. Prove the register before spending a token on a model

```bash
sudo -u <name> bash -lc 'curl -fsSL <install.sh url> | bash -s -- --harness echo'
sudo -u <name> bash -lc 'DOCKET_API_KEY=dke_… DOCKET_URL=http://127.0.0.1:9006 \
                         ~/.local/bin/docket-echo'
```

`echo` runs no assistant. A clean pass here means: the principal can reach docket,
the ticket was spendable, the credential was written, and the party it acts as is
the one you intended. A failure here is unambiguous, which it never is again once a
model is involved.

Confirm the party actually landed where you meant — compare it against the
principal_id, since those two agreeing is the whole point:

```bash
fleetix ls --json | grep -A2 <name>
curl -sS $D/credentials -H "Authorization: Bearer $DOCKET_TOKEN" | grep <name>
```

If your harness refuses to read credentials — many do — **that is not a pass.**
Hand the operator both commands and say the check is outstanding.

## 5. Arm it

Install the assistant for that account first (its own PATH, its own home — the
principal has none of the operator's tools), then:

```bash
sudo -u <name> bash -lc 'curl -fsSL <install.sh url> | bash -s -- --harness <assistant> --arm'
```

`--arm` replaces the stub at `~/agent` with the standard loop, mode `0700` as
`fleetix doctor` expects, and restarts `fleet-agent`. It refuses a non-stub `~/agent`
unless given `--force`, which keeps the old one as `~/agent.bak` — so re-arming is
safe but never silent.

Then write what is particular to this principal into `~/.config/agent/env`: the
model, the endpoint, pacing, and the wrapper's own variables. It is created with
commented defaults and never overwritten. Secrets are not repeated here — they are
already in `~/.config/fleet/env` and may be referenced by name:

```bash
DOCKET_URL=http://127.0.0.1:9006
ANTHROPIC_BASE_URL=https://litellm.civil.payne.io   # native endpoint, no /v1
ANTHROPIC_API_KEY=${LITELLM_MASTER_KEY:?LITELLM_MASTER_KEY not set}
OTEL_SERVICE_NAME=agent.<name>
```

See `runtimes/<assistant>.md` for which variables that wrapper actually reads.

## 6. Watch one real offer through

A hire is not done when the unit is green. Offer it something trivial and real, then
watch the board and the journal:

```bash
fleetix logs <name> -f
```

What you are looking for is a full round trip: the agent noticed, the wrapper ran,
and a move landed on the board — `delivered`, `progressed`, `blocked` or `declined`.
Any of them proves the loop. A `declined` is a success here: it means the wrapper
chose, which is the thing the protocol exists to make possible.

If nothing is ever offered, the party is wrong — go back to the uuid comparison in
SKILL.md before suspecting the runtime.

## The record

Say what was created, in terms someone can undo: the person uuid, the uid, the
credential id, the token label, and the assistant it was armed with. `retire.md`
needs exactly that list, and the only reliable time to write it down is now.
