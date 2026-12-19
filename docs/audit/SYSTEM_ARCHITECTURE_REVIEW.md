# System Architecture Review

## Recommended architecture

Use a modular monolith for the initial release. This provides transactional simplicity and a single deployment while allowing future module extraction.

The architecture should use:

- Explicit module packages or directories.
- Application services and interfaces instead of direct cross-module database access.
- Server-side authorization.
- PostgreSQL transactions for synchronous state changes.
- Outbox-style events for eventually consistent notifications and search updates.
- Background workers for jobs that may retry.
- Private object storage for sensitive documents.
- Adapter interfaces for external integrations.

## Module ownership

| Module | Owns | Must not own |
|---|---|---|
| Identity | Accounts, profiles, sessions, consents | Organizations or domain records |
| Organizations | Organizations, memberships, branches, teams | Individual user identity |
| Authorization | Roles, permissions and policy evaluation | UI-only hiding |
| Taxonomy | Category hierarchy and attributes | Domain listing validation |
| Marketplace | Public listing/discovery metadata | Commerce or booking state |
| Commerce | Cart, orders, payment records, shipment | Booking or enrollment state |
| Booking | Slots, schedules and bookings | Product order records |
| Education | Courses, enrollments and progress | Commerce payment state |
| Events | Events, sessions, tickets and attendance | Course or booking state |
| Careers | Vacancies, applications and interviews | Orders or applications as payments |
| Opportunities | Grants, mentors and funding information | Guaranteed funding claims |
| Community | Groups, posts, membership and moderation | Commercial listings |
| Reviews | Eligible reviews and reputation summaries | Verification decisions |
| Verification | Verification cases and evidence | Public profile quality claims |
| Notifications | Preferences and delivery attempts | Domain state transitions |
| Administration | Staff scope, support and platform configuration | Unauthorized domain mutation |

## Dependency policy

Recommended dependency direction:

```text
Administration
  -> Domain modules -> Shared application/Authorization
Shared infrastructure
  -> Database, storage, search, queue, observability

Domain modules:
Commerce, Booking, Education, Events, Careers, Community
  -> Identity/Organizations/Authorization/Taxonomy
  -> Reviews/Notifications/Verification only through interfaces
```

Rules:

1. Shared infrastructure must not import domain modules.
2. Domain modules must not query another domain’s tables directly.
3. Identity and authorization must not depend on commerce or community.
4. Marketplace can index domain-owned summaries but should not own domain lifecycle.
5. Reviews are created only through a domain-specific eligibility service.
6. Notifications should consume events rather than mutate domain state.
7. External providers must be behind interfaces.
8. Circular package dependencies are prohibited.

## API boundaries

REST API groups should align with domain ownership. `/orders` belongs to commerce, `/bookings` to booking, `/enrollments` to education, `/registrations` to events and `/applications` to careers.

Public discovery may aggregate domain summaries, but it must not create a universal resource that hides lifecycle differences.

## Event handling

Use events for:

- Search and recommendation indexing.
- Notification creation.
- Analytics collection.
- Audit export.
- Reputation recalculation.

Domain state-changing events must include:

- Stable event ID.
- Aggregate ID.
- Event type and version.
- Occurred timestamp.
- Correlation ID.
- Idempotency behavior.

For a first release, synchronous application transactions are preferred for payment, stock and booking mutations. Event queues may be deferred until reliable workers and retries are required.

## Background processing

Background jobs are appropriate for:

- OTP provider delivery retries.
- Email/SMS/push delivery.
- Media processing.
- Scheduled cancellations and reminders.
- Search reindexing.
- Verification expiry.
- Reported-content escalation.
- Analytics aggregation.

Do not use background workers to make critical booking or payment state decisions without an immutable transaction and reconciliation process.

## Search architecture

Start with PostgreSQL full-text search and denormalized public search documents. Add a dedicated search engine only when language, relevance or scale requirements justify its cost.

Search documents must:

- Separate listing type.
- Include active status and expiry.
- Include localized fields.
- Record Uzbek Latin/Cyrillic and Russian mappings.
- Exclude private and expired records.
- Distinguish promoted and organic results.

## Integration architecture

Use provider adapters and explicit integration logs for:

- SMS/OTP.
- Payments and webhooks.
- Maps/geocoding.
- Shipping.
- Email.
- Push.
- Object storage.
- Search and analytics.

Webhook processing must verify signatures, store provider event IDs and be idempotent.
