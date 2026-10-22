# Knowing the workforce

Who is on staff, what each one is for, whether it is working, and whether it is
being given anything to do.

**The roster is assembled, never stored.** Every written list of this fleet has gone
stale: fleetix's own README described all three principals as unarmed for two months
after they were armed, and cos's hardcoded roster still omits a retired uid. So this
file contains no names — it contains the joins that produce the answer from systems
that cannot be out of date, because they are the systems doing the work.

Three sources, each answering a different question:

| source | answers |
|---|---|
| **fleetix** | who exists, what each is for, what they run, are they alive |
| **docket** | what they are owed and owe, what is moving, what is stuck |

Those two are the whole picture for a fleet agent. Wild-life is **not** part of
daily operation — it supplied the Person uuid at hire time and nothing since. (cos
and hand-driven assistants are different; they do participate in wild-life.)

## The join

Everything keys off one uuid. `principal_id` in fleetix *is* the wild-life Person id,
and the docket party is that id with a prefix:

```bash
fleetix ls --json                                           # name, uid, principal_id, armed, state
D=http://localhost:9006
curl -sS $D/credentials -H "Authorization: Bearer $DOCKET_TOKEN"   # party, label, last_used_at
```

For one agent, the party URI is `wild-life:person:<principal_id>`. With that you can
ask docket anything about it. (If reading credentials is refused by your harness,
you can still build the party URI from `principal_id` alone — the credential list
only confirms it and tells you when it was last used.)

## The four questions

### "Who have I got, and what do they do?"

```bash
fleetix ls                      # the roster, with armed/unarmed and up/down
fleetix show <name>             # identity, what it runs, credentials by name, notes
```

`fleetix show` reads `~/agent` to say what a principal runs, rather than assuming —
so the assistant named there is the truth about its capability.

**What an agent is for lives in its `description`** — one line, set at hire time
with `--description`, printed as a column by `ls` and carried in `--json`, so
anything joining against the fleet gets purpose for free. `notes` is the longer
story, shown by `show`.

Record it there and nowhere else. Writing the roster into cos's prompt instead is
exactly how the existing one came to drift, and a description that lives beside the
identity it describes is read rather than copied.

### "What is each one actually doing?"

```bash
# open entries this agent is a party to, either leg
curl -sS "$D/entries?party=wild-life:person:<uuid>&open_only=true" \
     -H "Authorization: Bearer $DOCKET_TOKEN"

# only the ones where it is its turn to act
curl -sS "$D/entries?party=<uri>&turn=delegate" -H "Authorization: Bearer $DOCKET_TOKEN"
```

The owner token sees every conversation; any other token sees only what names it.
`turn` and `stalled_over` are folded from the move log rather than read off a
column, so neither can be stale.

Then the record it wrote itself, and the record it did not:

```bash
fleetix logs <name> -f          # journalctl _UID=<uid> — written by journald
curl -sS $D/board/activity -H "Authorization: Bearer $DOCKET_TOKEN"
```

### "Is it working well?"

Four distinctions carry nearly all the signal. Each has been misread here.

- **Alive vs useful.** A green unit means the loop is running. It says nothing about
  whether anything was ever offered. Check for work before diagnosing the agent.
- **Offered vs completed.** Count entries where it is the delegate, and their
  outcomes. `delivered` and `declined` are both *working* — a decline is the agent
  choosing, which is what the protocol exists to make possible. `blocked` with a
  question is working. Silence is not.
- **Quiet vs stalled.** `quiet_for_seconds` is time since anybody spoke;
  `stalled_for_seconds` is time since anything *moved*. An agent reporting every
  minute without progressing keeps the first near zero forever. Chase the second:

  ```bash
  curl -sS "$D/entries?party=<uri>&stalled_over=86400" -H "Authorization: Bearer $DOCKET_TOKEN"
  ```

- **Uptime vs restarts.** The runner is single-pass, so a supervisor restarting it is
  not a crash. Restarts climbing while uptime stays near zero means `Restart=` is
  being used as a scheduler — and that destroys the only check that would notice a
  genuine crash loop.

### "Is anyone idle, and why?"

This is the question the fleet has actually failed on. Two principals here polled
cleanly for two months having been offered nothing, because the only thing that
offers work names its delegate in a prompt file.

```bash
curl -sS "$D/entries?party=<uri>&open_only=false&limit=5" -H "Authorization: Bearer $DOCKET_TOKEN"
grep -n -i "offer\|delegate" /data/repos/cos/src/cos/agent/COS.md
```

An agent that has never appeared as a delegate on any entry is not broken and does
not need debugging — it needs demand. Fix the chain that offers work, or offer it
something directly and watch.

## A fleet review, end to end

Run this when asked how the fleet is doing, rather than answering from memory:

1. `fleetix ls` — who exists, armed, up, restart counts.
2. `sudo fleetix doctor` — the checks that encode what has broken here before.
3. For each principal, build the party URI from `principal_id` and ask docket for
   open entries, whose turn it is, and anything stalled over a day.
4. Note any principal with **zero entries ever** — that is a demand problem, not an
   agent problem, and it is invisible in every other view.
5. For anything stuck, read that agent's journal around the last move.

Report per agent: what it is, what it runs, whether it is being given work, what it
is holding, and what is stuck. "All green" is not an answer to this question — three
agents can be green while two of them have done nothing for two months.
