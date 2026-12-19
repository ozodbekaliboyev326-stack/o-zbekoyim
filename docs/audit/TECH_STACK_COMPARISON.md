# Technology Stack Comparison

**Status:** Proposed comparison
**No option is approved until an Architecture Decision Record is accepted.**

## Frontend

| Option | Advantages | Disadvantages | Operational complexity | Assessment |
|---|---|---|---|---|
| Next.js + React + TypeScript | SSR/SEO, PWA support, mature ecosystem | Framework and deployment decisions | Medium | **Recommended candidate** |
| Other React framework | Flexible routing/rendering | Less convention and ecosystem choice | Medium | Alternative |
| React without SSR | Simple client app | SEO and initial performance may be weaker | Low-medium | Alternative |

**Status:** Proposed.

## Backend

| Option | Advantages | Disadvantages | Operational complexity | Assessment |
|---|---|---|---|---|
| Node.js/TypeScript modular monolith | Shared type ecosystem, fast iteration | Runtime and architecture discipline | Medium | **Recommended candidate** |
| Other TypeScript framework | Faster setup or stronger conventions | Repository no preference | Medium | Alternative |
| Java/.NET/Python | Strong domain ecosystems | More stack diversity and staffing impact | Medium-high | Alternative |

**Status:** Proposed. The repository has no evidence of an existing implementation or team preference.

## Database

| Option | Advantages | Disadvantages | Operational complexity | Assessment |
|---|---|---|---|---|
| PostgreSQL | Relational integrity, JSON, search and indexing | Requires migration and tuning discipline | Medium | **Recommended candidate** |
| Managed PostgreSQL | Backups and operations | Vendor cost and lock-in | Low-medium | Recommended deployment option |
| Managed database abstraction | Reduced database operations | Migration and vendor constraints | Medium | Alternative |

**Status:** Recommended in master context, not an approved technology decision.

## ORM and data access

| Option | Advantages | Disadvantages | Operational complexity | Assessment |
|---|---|---|---|---|
| Prisma or comparable ORM | Type safety and migrations | Tooling/runtime constraints | Medium | Candidate |
| Drizzle or comparable SQL-first tool | SQL control and type safety | Schema/migration conventions to establish | Medium | Candidate |
| Knex/native SQL | Maximum SQL control | More manual type and migration work | Medium-high | Alternative |

**Status:** Deferred until backend framework and repository conventions are approved.

## Authentication

| Option | Advantages | Disadvantages | Operational complexity | Assessment |
|---|---|---|---|---|
| Phone/OTP + sessions | Fits initial market and low-friction registration | SMS cost, abuse and recovery risk | Medium | **Recommended candidate** |
| Password + OTP recovery | Familiar | More account credential security burden | Medium | Alternative |
| External identity provider | Security and recovery features | Vendor and integration cost | Medium-high | Future alternative |

**Status:** Open business/legal decision.

## Object storage

Use a private-by-default S3-compatible object storage API with public media CDNs only for approved assets.

Do not select a vendor until hosting, cost and Uzbekistan connectivity requirements are known.

**Status:** Deferred.

## Search

| Option | Advantages | Disadvantages | Operational complexity | Assessment |
|---|---|---|---|---|
| PostgreSQL search/indexes | Low complexity and sufficient MVP candidate | Language relevance limits | Low-medium | **Recommended initial candidate** |
| Dedicated search service | Better multilingual relevance and scaling | Additional data sync and operations | High | Future |

**Status:** Recommended for MVP, subject to multilingual test data.

## Background jobs

| Option | Advantages | Disadvantages | Operational complexity | Assessment |
|---|---|---|---|---|
| Hosted queue/worker | Managed retries and scaling | Vendor cost | Medium | Candidate |
| Database-backed jobs | Simple initial operation | Polling and schema complexity | Medium | Candidate for MVP |
| Full workflow platform | Advanced orchestration | Likely premature | High | Deferred |

**Status:** Deferred.

## Caching

Redis-like caching may be useful for sessions, rate limits and hot discovery. It should not be a source of truth.

**Status:** Proposed, to be introduced only after observed need.

## Testing

Use existing framework-compatible tools after framework selection:

- Unit tests for policies and state machines.
- Integration tests for database and external adapters.
- End-to-end tests for critical account, listing and transaction journeys.
- Contract tests for payment and webhook adapters.
- Accessibility checks for primary UI flows.

**Status:** Required, tooling open.

## Hosting and deployment

Candidate: containerized application with managed PostgreSQL and private object storage.

Before selection, compare:

- Data-residency and regional support.
- Backup and restore.
- Observability.
- SMS/payment connectivity.
- Cost at MVP scale.
- Vendor exit and migration.

**Status:** Deferred.
