# CI/CD contract

## Product repos

Use CDB and DAPP as the starting template, then remove deploy jobs from product repos.

### CI

Workflow: `ci.yml`

- Run on pull requests and pushes to `main`
- Tests plus compose/image smoke
- On merge to `main`, publish:
  - `ghcr.io/data-biz-ai-consultancy/<repo>:staging`
  - `ghcr.io/data-biz-ai-consultancy/<repo>:sha-<short>`
  - optionally the full SHA tag

Staging images are for integration. Controllers do not treat `:staging` as production.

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

### License

Add a LICENSE before any visibility change. Default OSS license is still TBD.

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
- Own CGE, n8n, and other operator extensions
- Stop deploying DAPP from a stale checkout path
- Remove CDB leftovers from Caddy and docs
- Consume satellite products over HTTP or GHCR; do not absorb those repos
- Deploy the personal AI Biz instance from a pinned `:vX.Y.Z` image onto the Hetzner machine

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
