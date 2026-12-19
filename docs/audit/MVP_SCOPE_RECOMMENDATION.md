# MVP Scope Recommendation

**Status:** Recommendation only
**Final MVP scope:** Requires product-owner approval

## Prioritization model

| Priority | Meaning |
|---|---|
| P0 | Required for the first usable, trust-preserving release |
| P1 | Important after initial demand and operations are validated |
| P2 | Long-term ecosystem capability |
| Out of scope | Explicitly not required for initial release |

## P0 candidate features

| Feature | User problem | Target user | Business value | Dependencies | Complexity | Operational need |
|---|---|---|---|---|---|---|
| Registration and secure sessions | Create and retain a personal account | Individuals/providers | Foundation for all activity | OTP, session policy | Medium | Fraud and account support |
| Multi-role profiles | Avoid duplicate accounts | Individuals/providers | Retains one identity across activities | Identity, organization model | Medium | Verification support |
| Organization membership | Manage business and team work | Managers/staff | Enables provider operations | RBAC and branch scope | High | Membership and revoke process |
| Category taxonomy | Find and filter relevant offerings | All users | Discovery quality | Category governance | Medium | Content and translation operations |
| Public search and listings | Discover trusted supply | Customers | Marketplace activation | Listing data and media | Medium-high | Content moderation |
| Uzbek localization baseline | Use the platform clearly | Uzbek users | Adoption | Terminology and content | Medium | Translation quality |
| Provider and business profiles | Understand who is offering a service | Customers/providers | Trust | Verification and media | Medium | Verification operations |
| Transparent price and terms | Avoid hidden or unclear costs | Customers/providers | Trust and reduced disputes | Listing schema | Medium | Listing policy |
| Favorites/follows | Return to relevant providers | Individual users | Retention | Identity | Low | None |
| Notifications | Communicate important updates | All users | Operational reliability | Templates and delivery | Medium | Delivery monitoring |
| Reviews and reports | Judge and report experience | Customers/providers | Trust and safety | Transaction or participation link | Medium | Moderation |
| Verification submission/status | Establish limited trust claims | Providers/admin staff | Trust | Private storage and workflow | High | Reviewer staffing |
| Basic administration | Manage categories, reports and support | Staff | Safety and quality | Audit and RBAC | High | Support/on-call staffing |
| Privacy consent controls | Collect and manage personal data lawfully | All users | Legal and trust | Consent records | Medium | Policy/legal review |

## P1 expansion

- One or more category-specific booking flows.
- Cart, checkout and order lifecycle.
- Payment and refund integration.
- Shipping and delivery workflow.
- Inventory and atomic stock updates.
- Business Studio CRM and analytics.
- Uzbek Cyrillic and Russian navigation/content.
- Education enrollment and LMS.
- Event registration and ticket validation.
- Job listings and application pipeline.
- Advanced verification and credentials.

## P2 ecosystem expansion

- Community groups and moderation.
- Mentorship and grants.
- Advanced sponsored listings and premium plans.
- Personalized recommendations.
- AI-assisted discovery.
- Native mobile applications.
- Advanced BI and forecasting.
- Institutional integrations.

## Out of scope for initial release

- Building all twelve categories.
- Full social network behavior.
- Native mobile applications.
- Autonomous AI advice.
- Complex promotion and subscription billing.
- Advanced ML personalization.
- Physical healthcare records, unless explicitly approved after legal and security review.
- Microservices.

## Possible MVP approaches

### A. Product marketplace only

**Advantages:** Clear cart, payment and fulfillment lifecycle; measurable GMV.
**Disadvantages:** Becomes too close to ordinary e-commerce and may miss the broader ecosystem.
**Costs:** Payment, shipping, inventory, returns and dispute operations.
**Dependencies:** Seller supply, SKU/content quality, delivery providers.

### B. Local service discovery and booking

**Advantages:** Strong provider demand and appointment use case; limited cart/commerce complexity.
**Disadvantages:** Scheduling rules vary by service; stronger verification and cancellation operations.
**Costs:** Availability, slot consistency, CRM and provider onboarding.
**Dependencies:** Provider supply, qualified-category rules, cancellation policy.

### C. Education and course discovery

**Advantages:** Clear course catalog and enrollment journey; aligns with women’s development.
**Disadvantages:** LMS and certificate authority add significant operational requirements.
**Costs:** Learning content, student support, payments and certificate verification.
**Dependencies:** Accredited or authorized providers, curriculum and progress model.

### D. Hybrid discovery-only MVP

**Advantages:** Lower transaction and operational risk; can validate demand across two categories.
**Disadvantages:** Limited monetization and weaker transactional outcome metrics.
**Costs:** Listing quality, search, verification and provider onboarding.
**Dependencies:** Clear direct-contact disclosure and category-specific provider rules.

No approach is selected. The product owner must choose the MVP category and transaction boundary after market, provider and legal validation.
