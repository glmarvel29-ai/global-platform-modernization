# Technical & Business Complexity — Sample Mapping

This document maps every column from the enterprise complexity table into this repo.

## Legacy technology
- Changelog: `docs/CHANGELOG_LEGACY.md` (2010–2026)
- Acquired platforms: AcmeBill paths in `svc-billing`, ShopForge leftovers in monolith
- Hybrid: monolith + 4 services
- Polyglot: Java 8 / Node / React / jQuery
- Multi-cloud + k8s/VM under `infra/`

## Application scale (scaled)
Module list (5 product modules): Orders, Customers, Inventory, Billing, Notifications.

## Application complexity
Duplication: `shared/java/.../ValidatorsV1.java` vs `ValidatorsLegacy.java` vs Node `validate.js`.
Coupling: see `apps/svc-billing` HTTP clients hardcoded to monolith + inventory URLs.

## Integration complexity
REST everywhere. Kafka/RabbitMQ stubs in `apps/svc-notify`. CRM/ERP/Payments/Marketing/Analytics under `integrations/`.

## Security complexity
`security/` — OWASP backlog, pinned vulnerable deps notes, plaintext secrets, OAuth stubs, compliance checklist, Zero Trust WIP.

## Operational complexity
24x7 runbooks, multi-region manifests, HA/DR stubs, SLA 99.95% in `docs/SLA.md`.

## Business complexity
30+ country toggles in `apps/monolith-core/i18n_regions.py`, follow-the-sun roster.

## Release complexity
Weekly + hotfix pipelines, feature flags (`shared/`), canary & blue-green deploy scripts.

## Knowledge challenges
`docs/TRIBAL_KNOWLEDGE.md` — incomplete. SME dependency on former vendors (NexSoft → CloudPeak → in-house).
