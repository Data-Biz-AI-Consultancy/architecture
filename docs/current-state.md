# Current state

Review date: **2026-12-23**. Scope: every repository owned by [Data-Biz-AI-Consultancy](https://github.com/orgs/Data-Biz-AI-Consultancy/repositories).

This page is a historical snapshot. At review time the operator monolith was named Nexus. The current name is **Regia**. See [ADR 0007](../adr/0007-regia-operator-monolith-name.md).

At review time InShort built on its Hetzner box and did not publish GHCR. [ADR 0010](../adr/0010-inshort-publish-and-regia-host.md) now locks InShort as a publish-only MIT product, with Regia deploying the hosted instance onto the current Fedora Hetzner box and CAX11 retiring after cutover. Implementation is in progress. This page stays the 2026-12-23 review snapshot.

At review time the org had **19** repositories: 11 public, 8 private. Three were archived: `Jager-Deployment`, `lead-enricher`, `cdb-lineage-sync`.

## What already works

- GitHub org access covers all 19 repos, including private and archived ones.
- CDB and DAPP already publish GHCR images with a staging-on-merge and manual production-release shape.
- DAPP `main` is a headless FastAPI data plane: private lake, MotherDuck OLAP, Hermes memory/skills/state/config/backup over HTTP.
- DAPP production compose already describes a self-hosted VPS / Den target and pulls `ghcr.io/data-biz-ai-consultancy/dapp`.
- Nexus already deploys onto a Hetzner self-hosted runner labeled `hetzner`.
- La Passione already runs official Hermes Agent privately, with semantic-release and SSH deploy.
- InShort is already agent-first: Hermes agents and a CLI are the primary clients; the UI is optional.

## Gaps against the target model

### Deploy ownership is scattered

- DAPP deploys itself from `.github/workflows/release.yml` onto self-hosted runner `fedora`.
- Nexus `deploy.yml` still has a DAPP path that expects the old `docker/` compose layout, host port `8002`, VectorDB secrets, and smoke path `/run/pipelines`.
- InShort, `databiz`, and `cdb-hub` SSH/rsync or rebuild on the box.
- CDB `release.yml` still dispatches archived `Jager-Deployment`.
- La Passione deploys by rsync/SSH from a GitHub-hosted runner and rebuilds on the host.

### Two live runners, two hosts

- Nexus runner: `hetzner-fsn1`, labels `self-hosted`, `Linux`, `X64`, `hetzner`
- DAPP runner: `fedora`, labels `self-hosted`, `Linux`, `X64`

Nexus moved to the Hetzner 4GB Fedora box. DAPP’s last production deploy stayed on `fedora`. n8n still expects in-network `http://dapp-api:8000`.

Den should inherit the DAPP `fedora` runner and DAPP production secrets.

### Production images lag `main`

- DAPP GHCR `:production` is still `v1.3.0` (SeaweedFS + pgvector VectorDB). Lake-first Hermes work is on `main` / `:staging` only.
- Nexus production is `jager:v1.100.0`. `main` has later hostname/Caddy commits that were never released.

A Den pull of today’s DAPP `:production` image would not match lake-first `main`.

### Product CI is inconsistent

- CDB and DAPP publish staging and production images.
- InShort builds on the Hetzner box and does not publish GHCR.
- LM-Artifacts has a Dockerfile and MIT license, but no CI.
- ravioli, MeetingMinds, and famiglia-core still publish under old `AI-Passione` or personal GHCR namespaces.
- Several public products have no LICENSE: MeetingMinds, ravioli, databiz, famiglia-demo.

### The three planes are not wired

- La Passione runs Hermes compute.
- DAPP is documented as the durable store for Hermes memory, skills, state, and soul.
- Nexus n8n still calls older DAPP routes (`/run/ingest_*`, VectorDB connectors, `/run/pipelines`).
- La Passione has no DAPP URL or `HERMES_INSTANCE_ID` wiring in git.

### Shared knowledge is fragmented

There are 36 repo-local `SKILL.md` files under `.agents/skills/`. Several La Passione and Nexus skills still describe deleted files or `jager-*` names. There was no org-wide decisions repo. That home is now `codice`.

## Current GHCR packages

Org container packages at review time:

- `cdb-backend` (public)
- `cdb-frontend` (public)
- `cdb-hub-backend` (private)
- `cdb-hub-frontend` (private)
- `dapp` (private)
- `jager` (public; Nexus still pulls this name)
- `nexus` (private; unused by compose)

## Node snapshots

### la-passione

Private Hermes server: official image, Ollama Cloud, API gateway plus Desktop sidecar, auto-release, SSH deploy. Proprietary license. No GHCR package. Agent profiles live on the host volume.

### nexus

Private orchestration hub, formerly Jager. Owns n8n, Postgres, Caddy, Cloudflare Tunnel, and Hetzner GitOps. Runtime names remain `jager_network`, `jager-main`, and GHCR `jager`.

### DAPP

Private headless data plane. Closest current artifact to Den’s first workload, but it is a product, not the controller. Production deploy still lives in the DAPP repo.

### Jager-Deployment

Archived. GitOps moved to Nexus. Do not treat it as current architecture.

## Access confirmation

The review authenticated as org admin and successfully read default-branch contents and file trees for all 19 repositories.
