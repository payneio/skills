# When an agent exists but isn't working

Indexed by symptom, because the symptom is what you arrive with. Each of these cost
real debugging on this fleet; none of them is hypothetical.

## "It's green, but it never does anything"

A journal full of `nothing to answer` is the runner reporting an empty inbox. It is
not an error, and reaching it at all proves the credential works — the runner calls
`GET /me` first and exits with `cannot reach docket … doing nothing` if no party
comes back. So an agent logging `nothing to answer` is authenticated by definition.

**Ask first: what is supposed to offer this agent work?** Nothing routes here.
Fleetix schedules nothing and docket delivers nothing; cos is the only thing that
offers work on this box, and `COS.md` names its delegate explicitly. An agent
missing from that chain is never given anything, however correct everything else is.
Two principals here polled cleanly for two months for exactly this reason.

```bash
grep -n -i "offer\|delegate" /data/repos/cos/src/cos/agent/COS.md
```

**Then rule out the identity mismatch.** If work *is* being offered and still never
lands, the party it authenticates as is not the party being named:

```bash
fleetix ls --json | grep -A2 <name>                                  # principal_id
curl -sS $D/credentials -H "Authorization: Bearer $DOCKET_TOKEN"     # party
```

Those two must agree. If your harness refuses the second command, say the check is
outstanding and hand it over — do not record it as passed.

**The decisive test is cheaper than either.** Post an entry naming the agent's party
and watch: `~/agent` uses `--wait`, so it should pick it up in about a second rather
than on the next sweep. If it does, nothing was ever wrong with the agent.

## "It ran green for days, then died the first time it got real work"

The home isn't fully the principal's. Runtimes keep state in `~/.config/<tool>`, and
if the principal cannot write `~/.config`, the runtime dies at `mkdir` the first time
it is given work — not at startup, which is why it tests clean.

```
EACCES: permission denied, mkdir '/home/researcher/.config/opencode'
```

`sudo fleetix doctor` checks this now. Fix the ownership of `~/.config`, not of the
individual tool directory, or the next runtime finds the same wall.

## "Restarts are in the hundreds and uptime is always a second"

Something is using the supervisor's restart as the schedule. The runner is
**single-pass** by design — it asks what is owed, works what is due, and exits — so
under `Restart=always` with a one-minute pass a principal reached `NRestarts=219` in
a few hours.

That is not merely untidy: it destroys the signal. `fleetix doctor` reports "running,
but not for long at a time" past ~20 restarts, so a real crash loop becomes
indistinguishable from an idle one, and uptime stops meaning anything.

The loop belongs in `~/agent`, which `install.sh --arm` writes:

```bash
while :; do
  timeout "${AGENT_TICK_TIMEOUT:-1800}" docket-<harness>
  docket-<harness> --wait || sleep "${AGENT_INTERVAL:-60}"
done
```

`--wait` follows the stream and returns when somebody else moves something you are
named on, so offered work is picked up in about a second instead of up to a minute.
A timer (`Type=oneshot` with `OnUnitInactiveSec=`) says the same thing correctly —
an activation is not a restart. Only `Restart=` as a scheduler is wrong.

## "Plain questions work, but anything with a tool fails"

An Anthropic-shaped assistant is pointed at an OpenAI-compatible endpoint. Through
litellm, `amplifier-agent` on `/v1` raises `AnthropicException - 'tool_call_id'` the
moment a tool is used, because the proxy has to translate tool results into
Anthropic's shape.

Use the provider's **native** endpoint — `ANTHROPIC_BASE_URL` without `/v1`. For a
local model, prefer a wrapper whose assistant speaks OpenAI natively (`pi`,
`opencode`) rather than translating.

## "It believed it had work forever"

A response body was measured instead of read. `jq length` on `{"detail":"Not Found"}`
is **1**, so a 404 counted as one item of work and a model ran every sixty seconds
against a phantom.

An error body is a value. Check the status before measuring the payload — and if an
agent is working impossibly steadily, look at what it thinks it was handed.

## "Two runners are polling at once"

An old Wild PC job was disabled rather than retired, and a later `wildpc apply`
re-armed it from the manifest still on disk. See `retire.md` step 4.

## "The journal only shows activity every 15 minutes"

That is `HARNESS_SWEEP_SECONDS` (900 by default), the idle sweep — not the pickup
latency. Staleness is the *absence* of events and nothing will ever be published
saying a delegate has gone quiet, so the sweep exists to notice that. Real offers
arrive through the stream in about a second. Do not shorten `AGENT_INTERVAL` to
"make it more responsive": it will not, and it muddies the restart counter.

## "I can't read the agent's home"

Check your groups: reaching a home needs `fleet-ops`, and **a group joined in this
session does not apply until the next login**. `id -nG` tells you what this process
actually has, which is the thing that matters — not `/etc/group`.

If you are not in it, hand the task over. A principal is never a member, and
`doctor` fails if one is: a principal in that group could read every other home,
and nothing else about the fleet would look different.

## "The credential stopped working"

Credentials are stored as a hash and shown once, so nothing can hand the original
back. `rotate` mints a replacement and revokes the old one in the same act, leaving
a record — the honest form of "I have lost it".

Check `last_used_at` on the credential before assuming it was revoked; an agent that
never had a working credential and one whose credential was pulled look the same
from the journal.

## Getting the assistant's side of the story

Every wrapper parses an output shape nobody documents, and when a guess is wrong the
only symptom is a strange note on the board — by which point the output that would
explain it is gone.

```bash
HARNESS_DEBUG=1     # keeps each assistant's raw stdout in the workspace
```

Set it in `~/.config/agent/env` while diagnosing, and take it out afterwards.
