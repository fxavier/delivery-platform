# Architecture Decisions

Key decisions made for this project, with rationale and trade-offs.

---

## ADR-1: Modular Monolith over Microservices

**Decision**: Use Spring Modulith (modular monolith) instead of separate microservices.

**Rationale**:
- The team is small and the product is early-stage. Microservices add significant operational overhead (service discovery, distributed tracing, inter-service auth, deployment complexity) that isn't justified yet.
- Spring Modulith enforces module boundaries at compile time without the network overhead.
- Migrating to microservices later is possible by extracting modules — the boundaries are already defined.

**Trade-offs**:
- Single deployable unit means all modules scale together. Acceptable for now.
- A bug in one module can affect others. Mitigated by module isolation and good test coverage.

---

## ADR-2: No Hexagonal Architecture Inside Modules

**Decision**: Each module has a flat structure: controller, service, repository, entity. No domain/application/infrastructure sub-layers.

**Rationale**:
- Hexagonal architecture adds indirection (ports, adapters, use cases) that is valuable in large teams with complex domains. For this project it creates boilerplate without clear benefit.
- A flat structure is easier to navigate, onboard new developers, and maintain.
- If a module grows complex enough to warrant layering, it can be refactored independently.

**Trade-offs**:
- Less strict separation between business logic and infrastructure. Mitigated by code review discipline.

---

## ADR-3: PostgreSQL as Primary Database (No Separate Read Store)

**Decision**: Use a single PostgreSQL database for all reads and writes. No separate read replicas or CQRS read models at this stage.

**Rationale**:
- PostgreSQL handles the expected load well with proper indexing.
- Adding a separate read store (e.g., Elasticsearch, read replicas) adds operational complexity.
- Analytics queries use read-optimized SQL views and are acceptable with slight latency.

**Trade-offs**:
- Heavy analytics queries could impact write performance. Mitigated by running analytics queries on a read replica when needed, or scheduling them off-peak.

---

## ADR-4: Redis for DCC State and Short-Lived Cache

**Decision**: Use Redis for DCC attempt counters/lockout state and short-lived catalog cache. Not for primary data storage.

**Rationale**:
- DCC lockout state needs fast atomic increment operations — Redis is ideal.
- Catalog data changes infrequently and benefits from caching to reduce DB load.
- Keeping Redis scope narrow reduces the risk of cache/DB inconsistency.

**Trade-offs**:
- Redis restart clears in-memory state. DCC attempt counts are also persisted in `dcc_attempts` table as the source of truth.

---

## ADR-5: No NgRx in Angular Backoffice

**Decision**: Use Angular services with RxJS `BehaviorSubject` for state instead of NgRx.

**Rationale**:
- NgRx adds significant boilerplate (actions, reducers, effects, selectors) for a backoffice with relatively simple state.
- The backoffice is used by merchants managing their own store — state complexity is low.
- Services with `BehaviorSubject` are simpler to write, test, and understand.

**Trade-offs**:
- Less structured state management. Acceptable for the scope of this backoffice.

---

## ADR-6: BLoC Pattern for Flutter Apps

**Decision**: Use BLoC (Business Logic Component) for state management in both Flutter apps.

**Rationale**:
- BLoC is the most widely adopted pattern in the Flutter ecosystem with strong tooling support.
- Clear separation between UI and business logic.
- Testable without UI.

**Trade-offs**:
- More boilerplate than simpler solutions like `Provider`. Acceptable given the app complexity.

---

## ADR-7: Guest Checkout Without a Separate Guest Table

**Decision**: Store guest orders in the same `orders` table with `user_id = NULL` and a `tracking_token`.

**Rationale**:
- A separate guest table duplicates order logic and complicates queries.
- A single table with nullable `user_id` and a `tracking_token` is simple and queryable.
- The constraint `CHECK (user_id IS NOT NULL OR (guest_phone IS NOT NULL AND tracking_token IS NOT NULL))` enforces data integrity.

**Trade-offs**:
- Nullable foreign key requires careful handling in queries. Mitigated by service-layer checks.

---

## ADR-8: Service-Layer Merchant Isolation (No Row-Level Security)

**Decision**: Enforce merchant data isolation in the service layer by always filtering on `merchant_id`, rather than using PostgreSQL Row-Level Security (RLS).

**Rationale**:
- RLS is powerful but adds complexity to debugging, testing, and connection pooling (requires setting session variables per request).
- Service-layer filtering is explicit, easy to test, and visible in code review.

**Trade-offs**:
- A bug in the service layer could expose cross-merchant data. Mitigated by property-based tests (P1) and code review.

---

## ADR-9: DCC as 4-Digit PIN (Not UUID/Long Token)

**Decision**: Delivery Confirmation Codes are 4-digit numeric PINs, not long tokens.

**Rationale**:
- Couriers enter the code manually on a mobile device. A 4-digit PIN is fast to type.
- Security is provided by attempt limits (max 3), lockout, and expiry — not by code length.
- A UUID would be impractical for manual entry.

**Trade-offs**:
- 10,000 possible codes. With 3 attempts and expiry, brute force is not feasible.

---

## ADR-10: Firebase for Push Notifications

**Decision**: Use Firebase Cloud Messaging (FCM) for push notifications to mobile apps.

**Rationale**:
- FCM is already integrated in the Flutter app (firebase_messaging plugin present in the codebase).
- Reliable, free at scale, and well-supported on both Android and iOS.

**Trade-offs**:
- Dependency on Google infrastructure. Acceptable for the target market.
