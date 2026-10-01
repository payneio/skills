---
name: wild-pc
description: >-
  How to create, run, deploy, expose and debug software on a Wild PC node (the
  `wildpc` CLI) — Paul's personal software platform. Use this whenever the task
  is to make something run on this machine: a new service/API/daemon, a CLI tool
  on PATH, a cron or scheduled job, a static frontend or site, adopting an existing
  repo, giving something a URL or subdomain, choosing a port, wiring env vars or
  secrets into a service, or when something on the box isn't running, a
  `wildpc-*` systemd unit is failing, or an `https://<name>.<domain>` URL doesn't
  work. Use it even if the user doesn't say "Wild PC" — "deploy this", "put this
  on my box", "run this every night", "make this a service" all qualify. Not for
  changing Wild PC's own code (see docs/developing-wildpc.md in its repo).
---

# Wild PC

Wild PC manages the software on a node **from source**: every program has a repo
(usually `/data/repos/<name>`), and every way it runs is declared in YAML that
`wildpc apply` converges into systemd user units and a Caddy gateway config. Using
it is the convenience path, not a requirement — but when something should keep
running, be reachable, or survive a reboot, this is how it's done here.

Discover what exists before creating anything:

```bash
wildpc status              # health of everything
wildpc list                # every deployment (service/job/tool/static/reference)
wildpc tool list           # CLIs already on PATH
wildpc doctor              # diagnose + fix hints
```

This node's settings (domain, data dir, secrets backend) are in
`~/.wildpc/wildpc.yaml` — read it rather than guessing.

## Mental model

Two layers, both YAML under `~/.wildpc/`:

- **`programs/<name>.yaml`** — *what software exists*: source path, stack, build
  and dev commands.
- **`deployments/<kind>/<name>.yaml`** — *how it runs on this node*, discriminated
  on `manager`. Kind folders: `services/`, `jobs/`, `tools/`, `statics/`,
  `references/`.

| manager | + `schedule`? | kind | is |
|---|---|---|---|
| `systemd` | no | service | long-running daemon |
| `systemd` | yes | job | scheduled task (`.timer`) |
| `path` | — | tool | a CLI on PATH |
| `caddy` | — | static | a built frontend the gateway serves from `<source>/dist` |
| `none` | — | reference | an external service on another node |

A program can have zero, one or several deployments.

**Prime directive: programs never depend on Wild PC.** They read their config
(port, data dir, URLs, keys) from **env vars**, and the deployment maps Wild PC's
values into those vars. No `wildpc` imports in program code — that keeps every
program runnable on its own (`uv run <name>`) and testable without the platform.

## The loop: edit config, then converge

There is no start/stop/enable. Edit YAML, then:

```bash
wildpc apply <name> --plan   # what would change
wildpc apply <name>          # render units + gateway routes, start/restart what changed
```

To turn something off durably: `enabled: false`, then `apply`. The one imperative
verb is `wildpc restart <name>`.

**Code changes need a restart, not an apply.** Python services run from source
(`uv run --project <source>`), so `apply` sees no config change and reports
"converged" — the old code keeps running. After editing a program's code:
`wildpc restart <name>`. Static frontends: `wildpc program build <name>` (the
gateway serves `dist/` in place, so no restart).

## Recipes

### HTTP service — new code

```bash
wildpc program create my-svc --stack python-fastapi --description "Does X"
cd /data/repos/my-svc && uv sync      # implement; uv run pytest
```

`program create` with a service stack **already writes**
`deployments/services/my-svc.yaml` and picks a free port — but with no `reach`,
so it's port-only. Don't run `service create` on top of it; edit the file:

```yaml
program: my-svc
defaults:
  env:
    MY_SVC_PORT: ${port}
    MY_SVC_DATA_DIR: ${data_dir}
    MY_SVC_API_KEY: ${secret:MY_SVC_API_KEY}
manager: systemd
run: { launcher: python, program: my-svc }
expose:
  http:
    internal: { port: 9012 }
    health_path: /health
reach: internal        # off (port only) | internal | public
```

```bash
wildpc apply my-svc
curl -sS https://my-svc.<domain>/health
```

### HTTP service — existing repo

`program add` only writes the catalog entry (`programs/<name>.yaml`); the
deployment is a second step. `service create --port` defaults to
`reach: internal` (`--no-proxy` for port-only):

```bash
wildpc program add /data/repos/hello-time --description "Returns the time"
ss -ltn | grep -q ':9012 ' || echo free          # pick a port no one uses
wildpc service create hello-time --program hello-time --port 9012 \
  --health /health --env 'HELLO_TIME_PORT=${port}'   # single quotes: wildpc fills ${port}
wildpc apply hello-time --plan && wildpc apply hello-time
```

Read the program's settings first to find the env vars it actually reads (e.g. a
pydantic-settings `env_prefix`) and map each one with `--env`; its own defaults
(often port 8000) are rarely free here.

### CLI tool

```bash
wildpc program create my-tool --stack python-cli --description "Does Y"
wildpc apply my-tool                  # installs onto PATH
```

### Scheduled job

```bash
wildpc job create nightly-x --program my-tool --schedule "0 2 * * *" --launcher command
wildpc apply nightly-x
wildpc job logs nightly-x
```

### Static frontend

```bash
wildpc program build my-frontend      # Vite/React or Hugo → dist/
wildpc apply                          # served at https://my-frontend.<domain>
```

### Adopt an existing repo (any kind)

```bash
wildpc program add /data/repos/some-tool
wildpc program add https://github.com/me/widget.git --name widget
```

Then declare how it runs: `service create` (above), `job create`, or a `path`
deployment for a tool.

Dev verbs (`wildpc program build|test|lint|format|type-check|check <name>`) come
from the stack, auto-detection (pyproject → uv/ruff/pytest, Cargo.toml → cargo),
or a `commands:` block in the program YAML. Python uses **uv**; frontends use
**pnpm**.

Stack guides: `/data/repos/wild-pc/docs/stacks/{python-fastapi,python-cli,react-vite,hugo,supabase}.md`.

## Exposure

`reach` on a service (or static) decides who can get to it:

- **`off`** — only `localhost:<port>`. The default when `reach` is omitted from the
  YAML (`service create --port` writes `internal` instead).
- **`internal`** — `https://<name>.<gateway.domain>` on the LAN, real TLS.
- **`public`** — also on the internet via the Cloudflare tunnel, at
  `<name>.<gateway.public_domain>`.

The subdomain is always the deployment name; rename it to change the URL. There
are no path-prefix routes. Routing doesn't add auth — **don't make a service
public unless it authenticates or is meant to be open.** `wildpc gateway` shows
the route table.

DNS, TLS modes, the tunnel and raw-TCP exposure:
`/data/repos/wild-pc/docs/{dns-and-tls,tunnel-setup,tcp-exposure}.md`.

## Env, secrets, dependencies

A deployment's `defaults.env` is the **only** env its process gets. Placeholders:

| placeholder | becomes |
|---|---|
| `${port}` | `expose.http.internal.port` |
| `${data_dir}` | the node's data dir + `/<name>` (see `data_dir` in `wildpc.yaml`) |
| `${name}` | the deployment name |
| `${public_url}` | `https://<name>.<domain>` |
| `${secret:NAME}` | secret `NAME` from the active backend |

Secrets:

```bash
wildpc secret list
python3 -c 'import secrets; print(secrets.token_urlsafe(32))' | wildpc secret set MY_TOKEN
wildpc secret get MY_TOKEN
```

Always write through `wildpc secret set` — it targets the active backend (this
node uses OpenBao), so the value lands where `${secret:…}` reads. Never put secret
values in YAML or repos. `apply` refuses to converge a deployment with an
unresolved `${secret:…}` and names it.

Depending on another deployment (ordering, and optionally its URL in an env var):

```yaml
requires:
  - kind: deployment
    ref: litellm
    bind: MY_SVC_LLM_URL     # optional: env var gets the dependency's URL
```

## When something's wrong

```bash
wildpc status
wildpc service logs <name> -n 100          # or: journalctl --user -u wildpc-<name>
systemctl --user status wildpc-<name>
wildpc apply <name> --plan                 # config drift?
wildpc doctor
```

Common causes: code changed but no `restart`; `reach: off` (so no subdomain);
a missing secret; the port taken by something else (`ss -ltnp | grep :<port>`);
a dependency down.

## Going deeper

All under `/data/repos/wild-pc/docs/`:

- `registry.md` — every field of `wildpc.yaml`, programs and deployments
- `design.md` — why it's shaped this way
- `relationships.md` — `requires` and dependency binding
- `fleet-mesh-plan.md` — multi-node mesh (NATS, OpenBao, cross-node routing)
- `developing-wildpc.md` — changing Wild PC itself

`/data/repos/wild-pc/AGENTS.md` is the long-form guide, but parts predate `reach`
(it still describes `proxy:`/`public:` flags and a flat `deployments/` folder) —
where it disagrees with this skill or with `core/src/wildpc_core/manifest.py`,
the manifest wins.
