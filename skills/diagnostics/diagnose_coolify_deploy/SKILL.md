---
name: diagnose-coolify-deploy
description: >-
  Diagnose a failed or flaky Coolify deployment by reading full deployment
  history (Coolify MCP list_deployments / diagnose_app) and correlating with
  local git history of compose/Dockerfile. Use when a Coolify deploy fails,
  the user asks to check deploy logs/history, or a compose/Tailscale sidecar
  app will not come up.
metadata:
  openclaw:
    requires:
      env:
        - COOLIFY_MCP_TOKEN
---

# Diagnose Coolify deploy

**Read-only.** Reconstruct why a Coolify deploy failed by combining Coolify
deployment history with local git history of deploy artifacts.

Use MCP server **`coolify-readonly` only**. Never deploy, restart, recreate,
or change env. Never print tokens (`COOLIFY_MCP_TOKEN`, `TS_AUTHKEY`, …).

## When to use

- `/diagnose-coolify-deploy <app-name-or-path>`
- “Why did the latest Coolify deploy fail?”
- “Check the entire deploy / log history”
- Compose + Tailscale sidecar apps (e.g. mission-control) stuck or failing build

## When not to use

- Bulk Coolify inventory → `inventory_coolify_apps`
- MagicDNS URL probe only → `check-tailnet-urls` / `diagnose-tailnet-service`
- Any Coolify **write** (redeploy, restart) → refuse; report the fix for a human

## Inputs

Resolve as many as available:

| Input | Source |
|-------|--------|
| App name / uuid | User, or `list_applications` match |
| Local clone path | User (e.g. `~/mission-control`) |
| Deploy files | `docker-compose.yml`, `Dockerfile`, `tailscale/` |

## Workflow

### 1. Coolify deployment history (MCP)

1. Confirm MCP id is `coolify-readonly`.
2. `list_applications` → match the target app (do not invent uuids).
3. `get_application` for status / domains / last deploy fields if present.
4. `list_deployments` for that application — walk **the entire returned history**, newest first.
5. If available: `diagnose_app` for the same uuid.
6. Extract from each deployment (when fields exist): status, created_at, commit/sha, branch, error/message, duration. Redact secrets.

Summarize:

```text
Coolify deployments (newest → oldest):
- <status> <time> <sha/branch> <error one-liner>
…
Latest failure: <status> at <time> — <error>
```

### 2. Local git deploy history (when clone path is known)

From the repo root:

```bash
git status -sb
git log --oneline -20
git log --oneline -15 -- Dockerfile docker-compose.yml docker-compose.yaml compose.yml tailscale/
```

For each recent commit that touches deploy files:

```bash
git show --stat <sha>
git show <sha> -- Dockerfile docker-compose.yml
```

Compare HEAD vs previous known-good compose:

```bash
git show HEAD:docker-compose.yml
git show <previous-sha>:docker-compose.yml
```

### 3. Validate compose locally

```bash
docker compose -f docker-compose.yml config
```

Treat validation errors as primary evidence (e.g. `services.restart must be a mapping`).

Also check common Coolify + Tailscale sidecar footguns:

| Check | Failure meaning |
|-------|-----------------|
| YAML key under `services:` that is not a service map | Indentation bug (e.g. `restart:` de-indented) |
| Bind mount without `./` or `/` | Named volume misparse; Serve JSON never mounts |
| `container_name:` set | Often conflicts with Coolify naming |
| `network_mode: service:tailscale` without healthy `tailscale` service | App shares dead netns |
| Missing `./tailscale/serve.json` or bad `TS_SERVE_CONFIG` | No HTTPS Serve to app port |
| `HEALTHCHECK` failing while app is slow to boot | Coolify marks unhealthy (prefer `HEALTHCHECK NONE` if Coolify probes) |
| Blank/`unset` `TS_AUTHKEY` in runtime | Sidecar `NeedsLogin` |

### 4. Correlate and conclude

1. Map Coolify failure time/sha → local commit(s).
2. Name the **breaking change** (commit + file + one-line cause).
3. Propose a **minimal fix** (patch text or exact indent). Do not apply Coolify mutations.
4. If local fix is ready, say so; commit/push only if the user asks.

## Output template

```markdown
## Coolify deploy diagnosis: <app>

### Verdict
<one sentence root cause>

### Coolify history
- …

### Breaking change
- Commit: <sha> <subject>
- File: <path>
- Evidence: <compose error or log line>

### Fix
<minimal patch or steps>

### Safety
No Coolify mutations performed. Secrets redacted.
```

## Case study: mission-control (2026-08-03)

App: Coolify compose deploy of `mission-control` (Tailscale sidecar +
`network_mode: service:tailscale`).

1. Coolify failed compose parse after commit `2d69d01` (“Test”).
2. That commit de-indented `restart: "no"` so it sat under `services:` as a
   fake service → `services.restart must be a mapping`.
3. Fix: re-indent `restart: "no"` under `mission-control:`; keep
   `./tailscale/serve.json` bind mount; leave `HEALTHCHECK NONE` in Dockerfile.

## Safety

- MCP: `coolify-readonly` allowlisted **read** tools only (`list_*`, `get_*`,
  `list_deployments`, `diagnose_app`, …). Never `deploy*`, restart, env writes.
- Do not print auth keys, tokens, or `.env` contents.
- Prefer evidence from MCP + `git show` + `docker compose config` over guesses.

## Related

- Safety contract: `coolify-readonly`
- Inventory: `inventory_coolify_apps`
- Runtime URL/Serve: `diagnose-tailnet-service`
- Tool audit: repo `docs/mcp-coolify-tools.md`
