# System Architecture and API Architecture

## System architecture

The recommended initial architecture is a modular monolith:

```text
Web/PWA
  |
  v
API Gateway or application router
  |
  v
Application modules
  |-- Identity
  |-- Organizations
  |-- Taxonomy
  |-- Marketplace
  |-- Commerce
  |-- Booking
  |-- Education
  |-- Events
  |-- Employment
  |-- Opportunities
  |-- Community
  |-- Reviews
  |-- Notifications
  |-- Verification
  `-- Administration
  |
  v
PostgreSQL
  |
  +-- Object storage
  +-- Search index
  +-- Queue/scheduler
  `-- External integrations
```

Microservices are not recommended for the initial release because there is no current implementation or evidence of independent scaling needs. Module boundaries must remain sufficiently explicit for later extraction.

## Module boundaries

Modules communicate through application services and interfaces, not direct table access across domain boundaries. Domain state changes that span modules should use explicit application transactions or outbox events.

| Module | Owns |
|---|---|
| Identity | Accounts, profiles, devices and consents |
| Organizations | Organizations, memberships and branches |
| Authorization | Roles, permissions and policy decisions |
| Taxonomy | Categories, attributes and localizations |
| Marketplace | Listings and discovery metadata |
| Commerce | Carts, orders, payment records and deliveries |
| Booking | Availability, slots and booking lifecycle |
| Education | Courses, enrollments and learning progress |
| Events | Event schedules, tickets and attendance |
| Careers | Vacancies, applications and interview workflow |
| Opportunities | Grants, mentorship and business opportunities |
| Community | Groups, posts and moderation |
| Reviews | Eligible reviews and reputation summaries |
| Verification | Verification cases and credential evidence |
| Notifications | Preferences, templates and delivery logs |
| Administration | Feature settings, support and audit operations |

## API architecture

REST is the initial recommended API style because the context does not mandate another approach. The API should have:

- Versioning.
- OpenAPI documentation.
- Consistent resource names and error shapes.
- Pagination and filtering.
- Idempotency for payment, checkout and booking operations.
- Server-side authorization at every mutation and sensitive read.
- Organization and profile scope parameters derived from trusted server state.
- Localization through locale headers or explicit locale fields.
- Rate limiting and abuse protection.
- Correlation and audit IDs.

## Recommended API resource groups

| Group | Example resources |
|---|---|
| Auth identity | `/auth`, `/users/me`, `/contacts`, `/sessions`, `/consents` |
| Organizations | `/organizations`, `/memberships`, `/branches`, `/teams` |
| Taxonomy | `/categories`, `/subcategories`, `/attributes` |
| Discovery | `/search`, `/listings`, `/favorites`, `/saved-searches` |
| Commerce | `/cart`, `/checkout`, `/orders`, `/returns`, `/payments` |
| Booking | `/availability`, `/booking-slots`, `/bookings`, `/cancellations` |
| Education | `/courses`, `/enrollments`, `/lessons`, `/progress`, `/certificates` |
| Events | `/events`, `/sessions`, `/ticket-types`, `/registrations`, `/attendance` |
| Careers | `/jobs`, `/applications`, `/saved-jobs`, `/interviews` |
| Community | `/communities`, `/posts`, `/comments`, `/reports`, `/moderation-cases` |
| Reviews | `/reviews`, `/review-responses`, `/review-reports` |
| Verification | `/verification-requests`, `/credentials`, `/documents` |
| Notifications | `/notifications`, `/preferences`, `/templates` |
| Administration | `/admin/users`, `/admin/categories`, `/audit`, `/support` |

Exact URL conventions are implementation decisions and will depend on the selected framework.

## Integration requirements

### Authentication

- Phone-number authentication and OTP are preferred candidates.
- OTP delivery must be rate-limited and auditable.
- Session/device management and logout/revoke support are required.
- Password or alternative authentication may be added, but it is not approved as an initial requirement.

### Payment

- Use an abstraction rather than payment-provider-specific business logic.
- Store provider references, status and reconciliation data.
- Never store card details or security codes.
- Webhooks must verify signatures and support duplicate/reordered delivery.
- Refund and payout flows require separate immutable records.

### SMS, email and push

- Templates must be localized and centrally managed.
- Delivery logs must track status and provider references.
- Consent and notification preferences must be enforced.

### Maps and shipping

- Store normalized addresses with optional geocoordinates.
- Shipping integrations must be isolated behind provider adapters.
- Public profiles must not expose private location precision.

### Analytics

- Track explicit business events.
- Separate anonymous discovery events from sensitive identity data.
- Use consent and retention controls.
- Sponsor clicks and organic clicks must be distinguishable.

### Object storage

- Public media may use CDN delivery.
- Verification documents and private communications use restricted paths and signed access.
- Uploaded files require type, size and malware checks.
- Media processing must generate optimized derivatives.
