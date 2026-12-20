# MVP Prioritization, Risks and Readiness

> **Current governance clarification (2026-12-20):** Technical-spike, scaffolding and migration recommendations in this document are historical/conditional planning analysis, not an active milestone or authorization. The active sequence and gates are controlled by [PROJECT_EXECUTION_ROADMAP.md](../PROJECT_EXECUTION_ROADMAP.md). Do not create application code, migrations, install dependencies or initialize infrastructure before Stage 10 is approved and the project owner separately gives explicit development authorization. Django is the approved backend direction (DEC-005); PostgreSQL/database (DEC-006) and frontend (DEC-007) remain `IN_ANALYSIS`. This document does not change those statuses.

## MVP principle

Build the common infrastructure and one or a small number of demand-validated categories before expanding to the full ecosystem. Do not build all twelve categories in the first release.

## MVP feature priority

### P0: required for a credible launch

1. Responsive web/PWA foundation.
2. Uzbek Latin interface baseline.
3. Phone/OTP account and secure session management.
4. Account, profile, role and organization data model.
5. Server-side authorization and organization permissions.
6. Localized category and subcategory management.
7. Listing discovery and search.
8. Product or service listings, selected according to validated demand.
9. Provider and organization verification workflow.
10. Transparent prices and listing terms.
11. Favorites and notifications.
12. Reviews linked to verified participation.
13. Reporting, moderation and basic support.
14. Administration for categories, verification and abuse cases.
15. Privacy, consent and basic security controls.

The master roadmap also lists course, event and booking discovery for the Marketplace MVP. The final MVP category mix remains open.

### P1: add after core demand is validated

1. Bookings and availability.
2. Cart and order lifecycle.
3. Payment integration.
4. Refunds and returns.
5. Shipping/logistics integration.
6. Inventory management.
7. Business Studio CRM and analytics.
8. Russian and Uzbek Cyrillic interfaces.
9. Education course enrollment and LMS.
10. Event registration/ticketing.
11. Job postings and applications.
12. Advanced verification.

### P2: ecosystem expansion

1. Communities and discussion.
2. Mentorship and business opportunities.
3. Institutional partnerships.
4. Native mobile applications.
5. Advanced search and recommendations.
6. Sponsored listings and monetization configuration.
7. Subscription and SaaS billing.
8. Analytics and demand forecasting.

## Historical, conditional candidate milestone (not the active roadmap)

The following Phase 0 technical-readiness outline is retained as conditional historical planning, not as the current next task. Follow the active roadmap and its gates.

Before feature implementation:

1. Select one or two limited categories based on interviews and provider supply.
2. Confirm the remaining database, frontend and hosting choices; Django is already the approved backend direction.
3. Confirm launch city and language scope.
4. Define MVP listing and transaction workflows.
5. Conduct Uzbek legal/privacy assessment.
6. Create initial product decision records.
7. (Conditional future implementation) Scaffold a modular monolith and database migrations.
8. Implement identity, roles, organization membership and permission model.
9. Implement category taxonomy and one real listing domain.

This outline was proposed because it could resolve architectural dependencies and avoid premature full-ecosystem implementation. Its implementation steps remain unauthorized until Stage 10 approval and separate explicit project-owner authorization.

## Technical risks

| Risk | Impact | Mitigation |
|---|---|---|
| Repository has no implementation baseline | Technology and conventions are not fully established | A bounded foundation spike was proposed as a historical/conditional option only; it is not authorized before Stage 10 approval and separate explicit project-owner authorization |
| Twelve-category scope expands too early | Delivery and trust quality degrade | Launch one limited, demand-validated category slice |
| Universal listing/transaction model | Domain behavior becomes distorted | Use shared discovery records and separate domain workflows |
| Weak provider verification | Harmful trust claims | Separate verification levels and evidence |
| Payment and booking state bugs | Financial loss and double booking | Idempotency, transactions, atomic capacity and reconciliation |
| Healthcare/legal/financial misinformation | Regulatory and physical harm | Licensed experts, disclaimers and strict content controls |
| Minor exposure | Safety and legal risk | Age controls, consent and restricted communication |
| Insecure sensitive documents | Privacy breach | Private storage, signed access and audit |
| Poor localization | Low Uzbek/Russian usability | Database-managed translations and locale testing |
| Hardcoded category/permission logic | Product becomes unmaintainable | Configurable taxonomy and permission scopes |
| Premature microservices | Operational cost and distributed complexity | Modular monolith with explicit module boundaries |
| Provider-supply mismatch | Empty marketplace | Validate supply and category demand before launch |

## Dependencies

- Product/business model decisions.
- Local market and provider research.
- Qualified Uzbek legal review.
- First category and launch-city validation.
- Final technology-stack selection.
- Hosting, storage and backup decision.
- Payment, SMS, shipping and map providers.
- Verification and support process design.
- UX research and multilingual content strategy.

## Unresolved business decisions

The following must not be invented:

- Brand name, logo and visual identity.
- Database (PostgreSQL remains subject to approval), frontend and hosting; Django backend is approved under DEC-005.
- Exact database schema and provider choices.
- Payment and shipping providers.
- Commission rates and subscription prices.
- Final MVP categories.
- Launch city.
- Marketing and development budgets.
- Launch date.
- North Star KPI calculation and deduplication rules.
- Age/consent and regulated-service policies.
- Sponsored-listing and promotions policy.
