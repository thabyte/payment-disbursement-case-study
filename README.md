# Social-protection payment disbursement platform

A multi-tenant Spring Boot platform that disburses cash transfers to beneficiaries across 5+ African subsidiaries of a tier-one East African bank — one codebase, country-specific configuration, per-jurisdiction data isolation, full maker-checker controls.

> **Client work — code is private.** This README is the design and decision log; the live portfolio case study lives at [kalunge-io.vercel.app/work/payment-disbursement](https://kalunge-io.vercel.app/work/payment-disbursement).

## The problem

Five subsidiaries, five regulators, five sets of compliance rules — and one bank that didn't want to maintain five forks of the same code. The platform has to satisfy each country's audit requirements, isolate beneficiary data per jurisdiction, and let an operator in Country A do nothing to Country B's records (even by accident), while engineering keeps a single codebase.

## What it is

```
+--------------------+     +----------------------+     +------------------+
|  Operations UI     |<--->|  Spring Boot API     |<--->|  MySQL (per-     |
|  Vue 3 + Vite + TS |     |  Java 23 · multi-    |     |  jurisdiction    |
|                    |     |  tenant · 60+ ctrls  |     |  schemas)        |
+--------------------+     +----------------------+     +------------------+
                                |        |
                                v        v
                             Redis    Elasticsearch 8
                            (cache)   (Hibernate Search)
```

- **API** — Java 23, Spring Boot 3.5, 150+ JPA entities, 60+ controllers, 76+ services, 100+ repositories
- **Data isolation** — per-jurisdiction schemas with a tenant resolver in the data layer; cross-tenant queries are not expressible
- **Search** — Elasticsearch 8 indexed by Hibernate Search 7
- **Cache** — Redis for hot lookups and session state
- **Migrations** — Flyway, with per-tenant migration runners
- **Auth** — JWT with role-based access (SUPERADMIN, BANK_ADMIN, COUNTRY_ADMIN, …)
- **Frontend** — Vue 3 + Vite + Tailwind, real-time updates via STOMP/WebSocket, PDF generation for receipts

## Key decisions

**Multi-tenancy at the schema level, not the row level.** Row-level tenancy is cheaper to set up and a long-term tax forever — every query has to remember to filter, and one missing `WHERE` is a data-leak incident. Schema-level isolation makes it structurally impossible: the connection itself is tenant-scoped before the query is built.

**Maker-checker as a first-class state machine, not a flag.** Sensitive operations (beneficiary enrolment, large disbursements, terminal de-provisioning) move through `PENDING → APPROVED|REJECTED` states owned by the service layer. The UI just renders state; it doesn't enforce it. This means a rogue API client can't bypass approval by hitting the endpoint directly.

**Fingerprint authentication for cashiers** with a quality threshold (60%) — high enough to keep false-accepts low, low enough that a tired worker on a humid day doesn't get locked out four times in a row. The threshold is configurable per jurisdiction because what's acceptable in one regulatory regime isn't in another.

**Duplicate detection** at the transaction level — same card, same amount, same terminal within 2 minutes is flagged and held for review. Catches both genuine double-tap mistakes and fraud attempts that try to exploit timing windows.

## Scale signals

- 5+ subsidiaries on the same codebase, each with its own data and configuration
- 150+ JPA entities reflecting the real complexity of beneficiary, card, account, transaction, terminal, and policy domains
- 7 scheduled background jobs handling dormant-account deactivation, balance reconciliation, activity logging
- Integrations with the core banking platform, the identity / eligibility system, S3 for file storage, and a transactional email provider

## Stack

`Java 23 · Spring Boot 3.5 · Spring Data JPA · Hibernate 6 · MySQL 8 · Redis · Elasticsearch 8 · Hibernate Search 7 · Flyway · JWT · MapStruct · Vue 3 · Vite · TypeScript · Tailwind · Pinia · STOMP/WebSocket`

## What I'd do differently

- **Outbox + CDC** for cross-system propagation. We use direct API calls today; Debezium + Kafka would decouple us from downstream availability.
- **Per-tenant feature flags** baked in earlier. We bolted them on; ideally they'd be a first-class part of the tenant config object.
- **OpenAPI-first contracts** for the operations dashboard. The dashboard and the API drifted in places; generating one from the other would have prevented it.

---

*Currently with a tier-one East African bank via Riverbank Solutions Ltd. Portfolio: [kalunge-io.vercel.app](https://kalunge-io.vercel.app/) · LinkedIn: [linkedin.com/in/kalunge](https://www.linkedin.com/in/kalunge/)*
