# Database Architecture Review

**Status:** Conceptual review
**Implementation status:** No schema or migrations exist

## Overall findings

The proposed PostgreSQL model is directionally sound: normalized entities, separate domain workflows and shared infrastructure are the correct initial pattern. It is not yet a schema and must not be implemented until entity ownership, constraints and lifecycle rules are resolved.

## Entity review

### Identity

**Existing concepts:** users, profiles, contacts, addresses, roles, permissions, assignments, organizations, memberships, sessions and devices.

**Missing or unresolved:**
- Consent purpose and legal-basis fields.
- Account status and suspension reasons.
- Password/OTP recovery entities if passwords are in scope.
- Identity verification evidence lifecycle.
- Permission audit history.
- Delegation and temporary permissions.
- Device trust and revocation.

**Main risk:** treating a user role or organization membership as a direct boolean can leak cross-organization data.

### Organizations

**Existing concepts:** organizations, memberships, invitations, branches and independent profiles.

**Missing or unresolved:**
- Team and branch membership scoping.
- Ownership transfer.
- Membership status and join/revoke history.
- Organization merge and deactivation.
- Branch-specific provider profiles.
- Organization-level data ownership boundaries.

### Discovery

**Existing concepts:** categories, subcategories, attributes, listings, media, locations and translations.

**Missing or unresolved:**
- Canonical category version or effective-dated taxonomy.
- Attribute value types and validation constraints.
- Listing-to-domain mapping constraints.
- Public and private location precision.
- Listing expiry and archival.
- Sponsored/organic ranking metadata.

**Risk:** category attributes should not become a generic JSON blob without types, validation and indexed search strategy.

### Commerce

**Existing concepts:** products, variants, SKUs, inventory, carts, orders, payments, refunds, shipments and commissions.

**Missing or unresolved:**
- Payment attempt and provider event records.
- Inventory reservation lifecycle.
- Settlement and payout ledger.
- Tax and fee components.
- Seller order aggregation and split payment.
- Currency precision policy.
- Cancellation and refund state ownership.

**Risk:** storing total amounts only can prevent reconciliation and dispute investigation.

### Services and booking

**Existing concepts:** services, packages, prices, schedules, slots, bookings and changes.

**Missing or unresolved:**
- Time zone and local recurrence storage.
- Availability exception and holiday rules.
- Resource capacity and staff assignment.
- Deposit and cancellation fee rules.
- Service area and travel fees.
- Locking strategy for concurrent slot selection.
- State-transition audit history.

**Risk:** provider availability and customer bookings can be stored inconsistently across UTC, local and provider time zones.

### Education

**Existing concepts:** courses, modules, lessons, enrollments, progress, assessments and certificates.

**Missing or unresolved:**
- Course version and published revision.
- Group versus individual enrollment.
- Offline and hybrid lesson records.
- Assignment deadlines and attempt limits.
- Certificate issuer and accreditation evidence.
- Content access entitlement.
- Withdrawal and archival behavior.

### Events

**Missing or unresolved:**
- Registration and ticket ownership.
- Ticket inventory reservation and expiry.
- Event session and venue capacity.
- Cancellation and transfer rules.
- Attendance and re-entry audit.
- Refund and payout lifecycle.

### Employment

**Missing or unresolved:**
- Candidate privacy and document retention.
- Employer verification and posting approval.
- Application status transition permissions.
- Interview participant access.
- Salary range unit and benefits.
- Duplicate application prevention.

### Community

**Missing or unresolved:**
- Tenant/community moderation state.
- Membership ban and mute lifecycle.
- Post edit history.
- Thread and restricted-content ownership.
- Report evidence and appeals.
- Minor-specific interaction restrictions.

### Reviews

**Missing or unresolved:**
- Exact qualifying transaction or participation.
- Review edit and deletion history.
- Business response and dispute state.
- Coordinated-fraud signals.
- Review version and moderation status.

### Verification and compliance

**Missing or unresolved:**
- Verification category and evidence policy.
- Review deadlines and expiry.
- Evidence access and retention.
- Reviewer conflict-of-interest rules.
- Appeal and re-verification process.

### Notifications and messaging

**Missing or unresolved:**
- Delivery attempt and deduplication keys.
- Provider message references.
- Conversation participant revocation.
- Attachment retention and access.
- User notification preferences at category/channel level.

## Conceptual ERD requirements

```text
Identity/Organizations
users -> role assignments -> scoped roles
users -> organization memberships -> organizations
organizations -> branches -> teams
users/professional_profiles/organizations -> listings

Discovery
categories -> subcategories -> attributes
listings -> category assignments -> attributes -> values

Commerce
carts -> cart items -> SKUs
orders -> order items -> SKUs
orders -> payment attempts -> provider events
orders -> shipments -> shipment events
orders -> refunds

Booking
provider schedules -> availability -> slots
bookings -> status history/cancellations/reschedules

Education
courses -> revisions/modules/lessons
courses -> enrollments -> progress
courses -> assessments -> attempts

Events
events -> sessions -> ticket types
registrations -> tickets -> attendance

Employment
employers -> vacancies
candidates -> applications -> status history/interviews
```

## Cross-cutting constraints

- Use UUID primary keys only where public/distributed IDs justify them.
- Use foreign keys for referential integrity.
- Use numeric or minor-unit values with explicit UZS and future-currency codes.
- Use timezone-aware timestamps plus a location or provider timezone for scheduling.
- Use database transactions for payment state, inventory and booking capacity.
- Use idempotency keys for external and repeated submissions.
- Use row-level locks or atomic state updates for concurrency.
- Use unique constraints for account contact identity, memberships and external provider references.
- Use soft deletion only where audit and legal retention require it.
- Archive or anonymize rather than hard-delete where history is required.
