# ADR 0003: Product image publish and pin policy

- Status: Accepted
- Date: 2026-12-23

## Context

Some products already publish GHCR images. Others rebuild on the host. Controllers cannot share one deploy path until products share one release contract.

## Decision

Product repos:

- On PR merge to `main`, publish `:staging` and `:sha-*` to the repo’s GHCR package
- On manual semantic release, publish `:vX.Y.Z` and `:production`
- Do not deploy themselves

Controllers:

- Regia and Den pull production images
- Production deploys pin `:vX.Y.Z`
- `:production` remains a floating alias only

## Consequences

- InShort and LM-Artifacts need CI before they can be controller-deployed
- Host rebuilds are transitional, not the target state
- Release tags must include compose/runtime files, not only the image
