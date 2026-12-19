# Technology Stack Comparison

**Status:** Proposed comparison
**No option is approved until an Architecture Decision Record is accepted.**

**Mandatory direction:** Django is the required backend framework under the project-owner master instructions. Node.js/TypeScript alternatives in this document are historical pre-development proposals only and must not be selected as a backend implementation.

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
| Django modular monolith | Mandatory framework; strong ORM, admin and ecosystem | Team Django expertise and configuration discipline required | Medium | **Required backend direction** |
| Django REST Framework or comparable API style | Mature API, authentication and schema ecosystem | DRF-specific conventions and dependencies | Medium | Proposed API implementation |
| Django plus server-rendered templates or a separate frontend | Flexible initial UI integration | Contract and separation choices remain | Medium | Proposed frontend integration option |

**Status:** Django is approved as the project-owner backend direction. Deployment details, API style and Django add-ons require later ADR approval.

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
| Django ORM | Native migrations, relations and transaction support | Django-specific conventions | Low-medium | **Recommended candidate** |
| Django ORM with SQL escape hatches | Supports advanced SQL where needed | Requires review of portability and migration state | Low-medium | Alternative |
| Raw SQL | Maximum database control | Loses normal ORM maintainability and migration integration | Medium-high | Restricted alternative |

**Status:** Django ORM is the recommended direction; final data-access conventions require a Django architecture ADR.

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
