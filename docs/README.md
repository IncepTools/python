---
hide:
  - navigation
---

# inceptools for Python

**An opinionated application framework for Python services, on FastAPI.**

Modules with enforced encapsulation, typed dependency injection, guards,
interceptors, one response envelope, a tenant-scoped data layer, scheduling,
locks, idempotency and a transactional outbox.

[First steps :material-arrow-right:](first-steps.md){ .md-button .md-button--primary }
[Migrating an existing service](migrating.md){ .md-button }

---

<div class="grid cards" markdown>

-   :material-rocket-launch: **First steps**

    ---

    A running service with one module, one controller and one provider.

    [:material-arrow-right: Start building](first-steps.md)

-   :material-cube-outline: **Modules and DI**

    ---

    Enforced encapsulation, typed injection, dynamic modules, the Reflector.

    [:material-arrow-right: Modules](modules.md) · [Providers](providers.md)

-   :material-web: **HTTP pipeline**

    ---

    Controllers, guards, interceptors, middleware, validation and the envelope.

    [:material-arrow-right: Controllers](controllers.md)

-   :material-database: **Data**

    ---

    The tenant-scoped repository, idempotency and the transactional outbox.

    [:material-arrow-right: Database](database.md)

-   :material-chart-timeline-variant: **Observability**

    ---

    Telemetry, health checks and testing through the real pipeline.

    [:material-arrow-right: Telemetry](telemetry.md)

-   :material-swap-horizontal: **Adopting**

    ---

    Bring an existing FastAPI service across without a rewrite.

    [:material-arrow-right: Migrating](migrating.md)

</div>

---

Each page explains a capability and, more importantly, the failure it prevents.

**Architecture** — [First steps](first-steps.md) · [Modules](modules.md) ·
[Providers and injection](providers.md) ·
[Dynamic modules](dynamic-modules.md) ·
[Metadata and the Reflector](metadata.md)

**HTTP** — [Controllers and routes](controllers.md) ·
[Guards and interceptors](guards.md) · [Middleware](middleware.md) ·
[Errors and the envelope](errors.md) · [Validation](validation.md) ·
[Pipes and parameters](pipes.md) · [Pagination](pagination.md)

**Fundamentals** — [Configuration](configuration.md) ·
[Lifecycle](lifecycle.md) · [Telemetry](telemetry.md) ·
[Health checks](health.md) · [Testing](testing.md)

**Data** — [The scoped repository](database.md) ·
[Idempotency and the outbox](durability.md)

**Techniques** — [Events](events.md) · [Scheduling](scheduling.md) ·
[Queues](queues.md) · [Caching and locks](caching.md) ·
[Resilience](resilience.md)

**Adopting** — [Migrating an existing FastAPI service](migrating.md)
