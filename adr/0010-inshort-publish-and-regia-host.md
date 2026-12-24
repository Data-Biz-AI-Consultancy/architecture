# ADR 0010: InShort is publish-only; Regia hosts the instance

- Status: Accepted
- Date: 2026-12-24
- Related: [ADR 0003](0003-product-image-contract.md), [ADR 0004](0004-oss-and-rename-deferred.md), [ADR 0006](0006-nexus-operator-monolith.md), [ADR 0007](0007-regia-operator-monolith-name.md), [OD-3](../docs/open-decisions.md), [OD-6](../docs/open-decisions.md), [OD-11](../docs/open-decisions.md)

## Context

[ADR 0003](0003-product-image-contract.md) records that product repos publish GHCR images and leave host deploy to a controller. InShort still rsyncs or rebuilds on its own Hetzner CAX11 ARM64 box. [ADR 0006](0006-nexus-operator-monolith.md) keeps InShort as a satellite product and forbids Regia from absorbing that repo. [ADR 0004](0004-oss-and-rename-deferred.md) deferred OSS cleanup for current private products. The org default license is still [OD-3](../docs/open-decisions.md). The hosted instance needs a controller path, a Caddy front, and a license before it can follow the product contract.

## Decision

- InShort stays a satellite **Product**. Regia does not absorb the repo. [ADR 0006](0006-nexus-operator-monolith.md) still holds.
- InShort becomes a publish-only product. CI publishes:
  - `ghcr.io/data-biz-ai-consultancy/inshort` (API)
  - `ghcr.io/data-biz-ai-consultancy/inshort-web` (UI)
- Staging on merge to `main` publishes `:staging` and `:sha-*`. Manual semantic release publishes `:vX.Y.Z` and `:production`.
- The product repo does not SSH, rsync, or `compose up` on a host.
- Regia pins `:vX.Y.Z`. Floating `:production` is not a deploy pin.
- The hosted instance moves from CAX11 ARM64 onto the current Regia Fedora x64 box. InShort Caddy cannot bind 80/443 there. Regia Caddy fronts `app.inshort.databizaitech.com`.
- CAX11 is retired after cutover.
- Images build `linux/amd64` for the Fedora host plus `linux/arm64` for OSS ARM self-host.
- The InShort OSS license is MIT. Org-wide [OD-3](../docs/open-decisions.md) stays TBD for other repos.
- The GitHub visibility flip is a later operator step.
- Runtime `jager_*` names and hostname `nexus.databizaitech.com` stay until the later production cutover. See [ADR 0007](0007-regia-operator-monolith-name.md).

## Consequences

- Living codice docs record this contract as locked. Implementation is in progress. Production still runs on CAX11 until cutover.
- [ADR 0004](0004-oss-and-rename-deferred.md) is amended: InShort is the explicit OSS exception to the deferred cleanup. Other current private products stay deferred.
- [OD-11](../docs/open-decisions.md) is closed: the InShort product license is MIT. [OD-3](../docs/open-decisions.md) stays open for the org default.
- [OD-6](../docs/open-decisions.md) stays open for remaining current private products. The InShort GitHub visibility flip stays a later operator step.
- LM-Artifacts still needs CI before it can be controller-deployed. That gap stays on [ADR 0003](0003-product-image-contract.md).
- Docs may still mention Jager continuity names and `nexus.databizaitech.com` until the runtime cutover.
