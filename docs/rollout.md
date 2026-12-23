# Rollout

This is the migration order agreed on 2026-12-23. Later phases start only after the previous success criterion is met.

## Phase 0 — write the decisions down

Status: **done in this repo**

- Utils repo `codice` exists and is public. It was created as `architecture`, then renamed.
- Record the three-node model, product vs utils split, image tag policy, DAPP/Den split, Regia as the private operator monolith with CGE inside it, OSS deferred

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
- Keep CGE inside Regia as an extension between Hermes and Buffer
- Stop absorbing satellite products into Regia
- Update n8n callers to current DAPP routes (`POST /run/ingest`, `POST /run/transform`, lake memory APIs)
- Point hosted n8n at the DAPP URL that actually exists after the host split
- GitHub repository rename from `nexus` to `regia` is done. Leave `jager_*` runtime names and hostname `nexus.databizaitech.com` until the production cutover
- Remove stale DAPP/CDB deploy docs and the CDB dispatch to `Jager-Deployment`

Success criterion: Regia owns the operator stack, CGE is an internal extension, satellite products stay separate, and n8n talks to the current DAPP API.

## Phase 4 — tighten La Passione

- Keep it private and focused on Hermes plus agent CI/CD
- Version agent profiles/skills, or document DAPP as the durable store and wire `HERMES_INSTANCE_ID` plus DAPP URL
- Align release/deploy discipline with the other nodes if auto-deploy on every merge is too loose
- Refresh stale `.agents` skills after the Hermes-image rewrite

Success criterion: a rebuilt Hermes host can recover agent durable data from DAPP, not only from a local Docker volume.

## Phase 5 — standardize remaining product repos

- Add the shared CI/release contract to InShort and LM-Artifacts first
- Move InShort off host builds onto GHCR pulls via Regia or Den
- Later: ravioli, MeetingMinds, LICENSE pass, GHCR namespace move into the org
- OSS visibility changes only after the later cleanup decision

Success criterion: active products publish staging and production images; controllers pull those images.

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

Success criterion: AI Biz publishes staging and production images, and Regia can pin and deploy a release.
