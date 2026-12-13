# ADR-0001: Service and product monorepo boundaries

- Status: Accepted as repository organization policy
- Decision date: 2026-12-13
- Decision owners: corporate architecture authority and division leadership; named individuals remain to be assigned.

## Context
Separate reusable operational network capabilities from customer-facing product applications while keeping division governance discoverable.

## Decision
service-monorepo/ contains deployable services, APIs, workers, adapters and service infrastructure. product-monorepo/ contains product applications, product-specific API composition, SDKs and customer experience. Shared standards remain in docs/. Metadusk retains corporate product ownership.

## Consequences
Clarifies ownership and release responsibilities. Shared libraries need explicit maintainers. Cross-division integrations use documented contracts. Directory roots are organizational structure, not proof of implementation.
