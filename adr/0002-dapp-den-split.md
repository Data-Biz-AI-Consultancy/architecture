# ADR 0002: DAPP is a product; Den is the private controller

- Status: Accepted
- Date: 2026-12-23

## Context

DAPP is the closest current system to the intended private-machine deploy setup. It owns both the headless data plane and the production deploy workflow, secrets, and `fedora` runner.

## Decision

- Keep **DAPP** as the headless data-plane product.
- DAPP becomes a public image publisher.
- Create private **Den** as the controller that deploys to private machine(s).
- Move the current DAPP deploy pipeline and secrets into Den.
- Den pulls published DAPP images from GHCR.

## Consequences

- DAPP no longer deploys itself.
- Nexus stops owning DAPP deploy.
- A lake-first DAPP production release is required before Den treats GHCR production as source of truth.
