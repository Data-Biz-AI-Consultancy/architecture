# Rollout

This is the migration order agreed on 2026-12-23. Later phases start only after the previous success criterion is met.

## Phase 0 — write the decisions down

Status: **done in this repo**

- Utils repo `codice` exists and is public. It was created as `architecture`, then renamed.
- Record the three-node model, product vs utils split, image tag policy, DAPP/Den split, Regia as the private operator monolith with CGE inside it, OSS deferred
- [ADR 0011](../adr/0011-cge-to-ai-biz-marketing.md) later reopened CGE placement. The public CGE product surface is AI Biz Marketing. Private CGE runtime stays in Regia. Living docs now record that split and the source-tree rule.

## Phase 1 — make DAPP a publish-only product

- Cut a lake-first DAPP production release so GHCR matches `main`
- Remove VectorDB leftovers from the DAPP release workflow (`POSTGRES_PASSWORD`, `SKILLS_BACKEND=local`)
- Keep staging publish on merge and manual semantic release
- Stop DAPP from deploying itself after Den can deploy it

Success criterion: DAPP can publish `:staging` and `:vX.Y.Z` without owning a self-hosted deploy.

## Phase 2 — create Den

- Create private repo `Den` or `The-Den`
- Move DAPP production environment secrets, vars, and the `fedora` self-hosted runner
- Deploy by pulling `ghcr.io/data-biz-ai-consultancy/dapp:vX.Y.Z` plus SeaweedFS/runtime compose from the matching DAPP release
- Pin tags; smoke `/healthz` and `/readyz`

Success criterion: Den can redeploy current DAPP without the DAPP repo owning deploy.

## Phase 3 — refactor Regia into the private operator monolith

- Keep Regia as the private operator monolith and Hetzner deploy owner
- Put the public CGE product surface in AI Biz Marketing as markdown documentation. Keep private CGE runtime in Regia: workflow JSON, Giusy, and brand prompts. Buffer stays a channel adapter behind CGE. See [ADR 0011](../adr/0011-cge-to-ai-biz-marketing.md). Until AI Biz exposes CGE over HTTP or MCP, Regia n8n remains the CGE runtime.
- Keep whatever stays in Regia private and proprietary. Move reusable workspace-product markdown to AI Biz. Operator JSON and almost all non-markdown stay in Regia. Satellite products keep their own reusable code.
- Stop absorbing satellite products into Regia
- Update n8n callers to current DAPP routes (`POST /run/ingest`, `POST /run/transform`, lake memory APIs)
- Point hosted n8n at the DAPP URL that actually exists after the host split
- GitHub repository slug is `Regia`, formerly `nexus`. Leave `jager_*` runtime names and hostname `nexus.databizaitech.com` until the production cutover
- Remove stale DAPP/CDB deploy docs and the CDB dispatch to `Jager-Deployment`

Success criterion: Regia owns the private operator stack and the private CGE runtime, AI Biz Marketing holds the public CGE product surface, satellite products stay separate, and n8n talks to the current DAPP API.

## Phase 4 — tighten La Passione

- Keep it private and focused on Hermes plus agent CI/CD
- Version agent profiles/skills, or document DAPP as the durable store and wire `HERMES_INSTANCE_ID` plus DAPP URL
- Align release/deploy discipline with the other nodes if auto-deploy on every merge is too loose
- Refresh stale `.agents` skills after the Hermes-image rewrite

Success criterion: a rebuilt Hermes host can recover agent durable data from DAPP, not only from a local Docker volume.

## Phase 5 — standardize remaining product repos

The InShort contract is locked. See [ADR 0010](../adr/0010-inshort-publish-and-regia-host.md). Implementation is in progress. Production still runs on CAX11 until cutover.

- Add the shared CI/release contract to InShort and LM-Artifacts first
- InShort publishes `ghcr.io/data-biz-ai-consultancy/inshort` (API) and `ghcr.io/data-biz-ai-consultancy/inshort-web` (UI). Staging on merge to `main` publishes `:staging` and `:sha-*`. Manual semantic release publishes `:vX.Y.Z` and `:production`
- The InShort product repo stops SSH, rsync, and compose-up
- Regia pins `:vX.Y.Z` and deploys the hosted instance onto the current Fedora x64 box. InShort Caddy cannot bind 80/443 there. Regia Caddy fronts `app.inshort.databizaitech.com`
- Images build `linux/amd64` for Fedora plus `linux/arm64` for OSS ARM self-host
- InShort OSS license is MIT. The GitHub visibility flip is a later operator step
- CAX11 is retired after cutover
- Later: ravioli, MeetingMinds, LICENSE pass for remaining products, GHCR namespace move into the org
- OSS visibility changes for remaining current private products only after the later cleanup decision
- Runtime `jager_*` names and hostname `nexus.databizaitech.com` stay until the later production cutover

Success criterion: active products publish staging and production images; controllers pull those images. For InShort, that also means Regia pins `:vX.Y.Z` on the Fedora box and CAX11 is retired after cutover.

## Phase 6 — create the skills Utils repo

- Create `skills` after the product CI contract is written down here
- Move only org-wide skills there
- Leave product-local `.agents/skills/` in each product repo
- Optionally publish selected runtime skill packages into DAPP later

Success criterion: shared operator skills have one home, and product runbooks still version with product code.

## Later — AI Biz workspace product

This work sits outside Phases 1 through 6. The repository [ai-biz](https://github.com/Data-Biz-AI-Consultancy/ai-biz) exists and stays private until a LICENSE is added.

- Follow the product CI/CD contract from day one
- Make the repository public after [OD-3](open-decisions.md) chooses the license
- Regia deploys the personal instance on Hetzner from a pinned `:vX.Y.Z` image
- Marketing owns the public CGE product surface inside AI Biz. Private CGE runtime stays in Regia. Buffer stays a channel adapter behind CGE. See [ADR 0011](../adr/0011-cge-to-ai-biz-marketing.md)

Success criterion: AI Biz publishes staging and production images, the public CGE product surface lives in AI Biz Marketing as markdown, and Regia can pin and deploy a release.
