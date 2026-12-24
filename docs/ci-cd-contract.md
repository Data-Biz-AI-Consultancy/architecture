# CI/CD contract

## Product repos

Use CDB and DAPP as the starting template, then remove deploy jobs from product repos. InShort is now locked onto this contract; implementation is in progress. See [ADR 0010](../adr/0010-inshort-publish-and-regia-host.md).

### CI

Workflow: `ci.yml`

- Run on pull requests and pushes to `main`
- Tests plus compose/image smoke
- On merge to `main`, publish:
  - `ghcr.io/data-biz-ai-consultancy/<repo>:staging`
  - `ghcr.io/data-biz-ai-consultancy/<repo>:sha-<short>`
  - optionally the full SHA tag

Staging images are for integration. Controllers do not treat `:staging` as production.

InShort publishes two packages on that staging path:

- `ghcr.io/data-biz-ai-consultancy/inshort` (API)
- `ghcr.io/data-biz-ai-consultancy/inshort-web` (UI)

### Release

Workflow: `release.yml`

- Trigger: `workflow_dispatch` only
- Semantic release from Conventional Commits
- Publish:
  - `:vX.Y.Z`
  - `:X.Y.Z`
  - `:production`
  - `:latest`
- Product repos stop after publishing. They do not SSH, rsync, or `compose up` on a host.

InShort follows the same release tags on both packages. The product repo does not SSH, rsync, or compose-up the hosted instance.

### Runtime artifacts

A production release must carry the files a controller needs:

- compose file(s)
- env/secret contract
- health endpoints
- image name and tag policy

The API image alone is not the stack. DAPP, for example, also needs SeaweedFS or external S3-compatible storage, volumes, and secrets.

### Pins and platforms

- Regia and Den pin `:vX.Y.Z`
- Floating `:production` is an alias, not a deploy pin
- Build multi-arch when a Den machine may be Apple Silicon
- DAPP production is currently `linux/amd64` only
- InShort images build `linux/amd64` for the Fedora host plus `linux/arm64` for OSS ARM self-host

### License

Add a LICENSE before any visibility change. Default OSS license is still TBD ([OD-3](open-decisions.md)). InShort OSS license is MIT. See [ADR 0010](../adr/0010-inshort-publish-and-regia-host.md). The InShort GitHub visibility flip is a later operator step.

## Utils repos

Utils CI is lighter:

- markdown / skill lint
- link checks

No GHCR publish by default.

This repo runs Markdown lint on every push and pull request. `main` requires that check before a pull request can merge.

## Controllers: Regia and Den

Both controllers:

- Keep host secrets and runner labels
- Check out or download the product release’s compose/runtime files
- `docker compose pull && up -d` with `IMAGE_TAG=vX.Y.Z`
- Smoke `/healthz` and any product-specific ready check
- Never rebuild product images on the host

### Regia

- Private operator monolith and Hetzner deploy owner
- Own n8n and other private operator extensions
- Stop deploying DAPP from a stale checkout path
- Remove CDB leftovers from Caddy and docs
- Consume satellite products over HTTP or GHCR; do not absorb those repos
- Deploy the personal AI Biz instance from a pinned `:vX.Y.Z` image onto the Hetzner machine. Marketing owns the public CGE product surface inside AI Biz. Private CGE runtime stays in Regia. Buffer stays a channel adapter behind CGE. See [ADR 0011](../adr/0011-cge-to-ai-biz-marketing.md).
- Deploy the hosted InShort instance from pinned `:vX.Y.Z` images onto the current Fedora x64 box. InShort Caddy cannot bind 80/443 there. Regia Caddy fronts `app.inshort.databizaitech.com`. The CAX11 ARM64 box is retired after cutover. Until that cutover, production still runs on CAX11. Runtime `jager_*` names and hostname `nexus.databizaitech.com` stay until the later production cutover.

### Den

- Private-machine services only
- First service: DAPP
- Later: any product that should run locally, including a private DAPP instance for Hermes data

### La Passione

- Deploy Hermes only
- Call DAPP / Regia / Den over HTTP
- Do not become a second GitOps hub

## Network

Replace hardcoded `jager_network` with a node-local network name owned by Regia or Den. Product compose should accept the network name as config.

## Secrets

- Product repos do not hold production host secrets
- Node repos hold deploy secrets for their machines
- Prefer process-env injection over writing a host `.env`, matching current DAPP production deploy
- Document secret **names** only
