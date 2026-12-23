# ADR 0001: Nodes, products, and utils

- Status: Accepted
- Date: 2026-12-23

## Context

Data Biz repositories currently mix product code, deploy controllers, demos, docs, and agent runbooks. That mix made deploy ownership and consumption paths hard to see.

## Decision

Classify org repos into three primary classes:

1. **Private nodes** decide where workloads run: La Passione, Nexus, Den.
2. **Product repos** build runnable services and publish images.
3. **Utils repos** store shared architecture and, later, shared skills.

Sites, generated docs, demos, stubs, and archived leftovers are outside those three classes until they are archived, deleted, or reclassified.

## Consequences

- Product repos stop owning host deploy.
- Utils repos do not hold production secrets or self-hosted runners.
- New repos should declare their class in the README.
