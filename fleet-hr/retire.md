# Retiring an agent

**`fleetix retire` is the step everyone remembers and the only one that revokes
nothing.** It stops the unit, disables linger, sets `valid_to`, and — without
`--purge-home` — leaves the Unix account entirely in place. Every credential the
agent holds stays valid, every commitment it is named on stays open, and everything
that references it keeps pointing at it.

Order matters: **revoke first, stop second.** A docket credential works from
anywhere that can reach the register, so stopping the unit does not stop the agent
acting; revoking does. Doing it the other way round leaves a window where the agent
is unsupervised and still authorised.

Set up:

```bash
D=http://localhost:9006
W=http://localhost:9005
DOCKET_TOKEN=$(wildpc secret get DOCKET_TOKEN)
WL_TOKEN=$(wildpc secret get WILD_LIFE_TOKEN)
```

## 1. Settle what it owes — in both directions

An agent does not stop owing things by ceasing to exist, and it may be the
*requester* as often as the delegate. Check both legs on the board:

- **As delegate** — redirect to somebody else, or withdraw. Leaving these is how a
  register accumulates work nobody is answering.
- **As requester or accountable** — entries it raised, including ones already
  `delivered` and awaiting settlement. **Only the requester or the owner token can
  settle**, so retiring the requester strands them permanently.

This has bitten: an agent here held three open entries as requester, two delivered
and unsettled, with another party waiting.

## 2. Revoke the docket credential

```bash
curl -sS $D/credentials -H "Authorization: Bearer $DOCKET_TOKEN"            # find id
curl -sS -X POST $D/credentials/<id>/revoke -H "Authorization: Bearer $DOCKET_TOKEN"
```

Revoked, never deleted — `moves.via_credential` points back, so revocation still
answers what that credential touched.

## 3. Revoke any wild-life token, and reassign its work

A fleet agent should not have one — its daily operation is fleetix and docket only,
and wild-life was touched once at hire time for the Person uuid. But the three
principals provisioned before that rule each hold one, so check rather than assume.
(cos and hand-driven assistants legitimately hold them and are retired differently.)

```bash
curl -sS $W/admin/tokens -H "Authorization: Bearer $WL_TOKEN"               # find id
curl -sS -X POST $W/admin/tokens/<id>/revoke -H "Authorization: Bearer $WL_TOKEN"
```

**Keep the Person.** History references it, and you could not remove it anyway:
`responsible_id` is `NOT NULL` with a `RESTRICT` foreign key, so the row cannot be
deleted while any task names it. That constraint is correct, and it means
**reassignment is mandatory, not tidiness** — find everything the agent is
responsible for and move it before you finish. A retired agent is a person who no
longer holds a token, which is also how it works for humans.

## 4. Deal with the secrets that nothing revokes

This is the step with the widest blast radius and the least visibility.
`~/.config/fleet/env` holds secrets that were *copied* into the principal, not
minted for it — on this box that has included the LiteLLM **admin** key (shared with
several deployments) and a blanket-`repo` GitHub PAT. Revoking the agent's docket
and wild-life credentials does not touch them, and if the account survives step 5
they are still sitting there, still valid.

For each entry in `fleetix show <name>`'s credential list, decide: scrub the file,
rotate the secret, or accept it. Rotating a shared secret forces a coordinated
re-apply across whatever else uses it, so decide deliberately — but decide. Also
remove `~/.docket/credential`, which fleetix never knew existed because the agent
minted it by spending a ticket.

## 5. Retire the principal

```bash
fleetix retire <name>                 # account LEFT IN PLACE; the unit is off
fleetix retire <name> --purge-home    # userdel -r as well
```

No sudo — it routes to `fleetixd`. The verb retires the *principal*; it revokes
nothing, which is why the rest of this list exists.

Without `--purge-home` there is no `userdel` at all — the account, the home, the
credential file and the fleet env all survive and remain usable. That is the
sharpest half-retired hazard there is, so choose explicitly rather than by default.

The uid stays **held** after retiring: `valid_to` is set, and nothing can be
given that number until the principal is purged.

## 6. Purge it, when nothing of it should remain

```bash
fleetix purge <name>                          # refuses if it left files outside its home
fleetix purge <name> --chown-leftovers payne:fleet-ops   # keep what it made, re-owned
fleetix purge <name> --delete-leftovers       # or delete it
```

Purge removes the account, home, crontab, its group, its subordinate id blocks,
its fleetix state and every ACL entry naming it, rotates the journal, and searches
the disks for files carrying its ids. Files in scratch space go; files anywhere
else stop the purge **with nothing changed** and are listed — an agent's output in
/data may be the work it was for, so look before choosing. When it passes, the
uid is free after a 30-day quarantine (`--scratch` principals: at once). The row
stays: `fleetix who <uid> --at <date>` says who held a number on a given day.
Purging deletes; it's the operator's call, not something to do on your own.

Think before purging: workspaces under the home hold whatever the agent was working
on, and a subject's workspace is meant to outlive any one conversation about it.

## 6. Clean what still names it

Nothing tells these that the agent is gone:

- **cos's roster.** `/data/repos/cos/src/cos/agent/tools-context.md` hardcodes the
  fleet, and `COS.md` names its delegate. It has already been observed drifting.
  Left stale, cos offers work to a revoked party — which presents as a *broken*
  agent rather than a retired one.
- **Wild PC manifests.** Retire the declaration, not the unit; a later `wildpc
  apply` re-arms it otherwise.
- **Pushed branches** like `agent/<name>/<timestamp>` on any remote it worked on.
- Anything it wrote to shared space such as `/srv/fleet`.
- `/var/lib/fleetix/state/<name>/last-exit` — leave this one. It is the unit's
  record of why it last stopped and costs nothing; `fleetix retire` keeps the row
  for the same reason.

## 7. Confirm

```bash
fleetix ls                          # no longer active
sudo fleetix doctor                 # no orphaned home, no uid about to be reused
curl -sS $D/credentials -H "Authorization: Bearer $DOCKET_TOKEN" | grep <name>
```

The credential should be **present with `revoked_at` set**, not absent — absence
means you were looking at the wrong register.

## You should be able to answer

- What did it still owe, in both directions, and who has it now?
- Which credentials were revoked, and which shared secrets did it hold that were
  not — what did you decide about those?
- Did it hold a wild-life token it should not have, and is it revoked?
- Does the account still exist?

If any of those is unanswerable, the retirement is incomplete regardless of what
`fleetix ls` shows.
