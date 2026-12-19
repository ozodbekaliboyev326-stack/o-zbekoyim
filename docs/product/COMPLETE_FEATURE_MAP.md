# Complete Functional Module Map

## Existing implementation

No functional application modules are implemented in the repository. The following map describes proposed functionality from the master context.

## Module map

| Module | Public/consumer capabilities | Provider capabilities | Shared dependencies |
|---|---|---|---|
| Identity | Registration, profiles, preferences, privacy | Professional and organization linkage | RBAC, permissions, consent |
| Organizations | View organizations and branches | Create/manage organizations and teams | Identity, verification, audit |
| Discovery | Search, filters, categories, favorites | Listing visibility and analytics | Taxonomy, search, media |
| Marketplace | Browse and compare products/services | Product/service catalog management | Listing, inventory, pricing |
| Commerce | Cart, checkout, order tracking, returns | Orders, refunds, inventory, payouts | Payments, shipping, notifications |
| Booking | Slots, appointments, rescheduling | Calendars, capacity, staff assignment | Availability, payments, CRM |
| Consultations | Specialist discovery and booking | Qualifications and consultation requests | Verification, messaging |
| Education/LMS | Course discovery, enrollment, progress | Course, lesson and assignment management | Payments, certificates, media |
| Events | Discovery, registration and ticketing | Event, session and ticket management | Booking, payments, messaging |
| Careers | Vacancies, applications and saved jobs | Job posting and applicant pipeline | Candidate documents, notifications |
| Opportunities | Grants, mentors and business programs | Publish opportunities and requests | Verification, taxonomy |
| Community | Groups, posts, replies, reactions | Community governance | Moderation, privacy, notifications |
| Reviews | Submit/report/compare reviews | Respond to eligible reviews | Transactions, verification |
| Business Studio | View provider public content | CRM, inventory, promotion and analytics | All provider domains |
| Messaging | In-app and provider communication | Inquiry and customer communication | Notifications, moderation |
| Verification | View verification meaning and status | Submit documents and credentials | Compliance, storage, audit |
| Administration | Report content/support | Configure provider operations | RBAC, audit, moderation |

## Domain boundaries

### Shared core

- Identity and accounts.
- Organizations and memberships.
- Roles and permissions.
- Localization and translations.
- Taxonomy.
- Media and private assets.
- Notifications.
- Search indexing.
- Reviews and reputation.
- Verification and compliance.
- Audit and administration.

### Domain-specific modules

- **Commerce:** cart, order, payment and shipment state machines.
- **Bookings:** schedule, capacity and booking state machines.
- **Education:** enrollments, lesson access and assessment.
- **Events:** sessions, ticket inventory and attendance.
- **Employment:** vacancies, applications and interview states.
- **Opportunities:** grants, mentorship and partnership records.
- **Community:** memberships, threads, moderation and privacy.
- **Business Studio:** organization-scoped operations and permissions.

The modules should share infrastructure but not a universal listing or transaction workflow.
