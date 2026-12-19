# O‘zbekoyim Product Strategy

**Document status:** IN_REVIEW
**Current stage:** Phase I - Stage 1 - Product Strategy
**Canonical source:** [PROJECT_MASTER_CONTEXT.md](../PROJECT_MASTER_CONTEXT.md)
**Roadmap:** [PROJECT_EXECUTION_ROADMAP.md](../PROJECT_EXECUTION_ROADMAP.md)
**Active decisions:** [OPEN_DECISIONS.md](../OPEN_DECISIONS.md)

## 1. Purpose

O‘zbekoyim is a women-centered digital ecosystem for Uzbekistan that connects users with products, services, education, employment, entrepreneurship, events and communities through one account and a unified discovery experience.

This document defines Stage 1 strategy only. It does not approve an MVP category, launch city, transaction model, monetization model or final technology provider.

## 2. Approved strategic direction

The following direction is established by the master context and project-owner instructions:

- The primary market is Uzbekistan.
- Women and girls are the primary audience.
- Men and organizations may participate as providers when policies allow.
- One account may support multiple roles and organization memberships.
- Beauty is only one of twelve planned categories.
- The platform is not limited to beauty, commerce, booking or social networking.
- The complete ecosystem must be developed progressively.
- The MVP must be limited to validated demand and provider supply.
- The initial interface is a mobile-first responsive web/PWA.
- Uzbek Latin, Uzbek Cyrillic and Russian are initial language considerations.
- A modular, scalable architecture and server-side authorization are required.
- Django is the mandatory backend direction.
- PostgreSQL remains proposed, subject to final approval.

## 3. Product positioning

O‘zbekoyim should position itself as a trusted coordination and outcome platform, not a directory of unrelated links.

The core promise is to help users:

- Find relevant products and providers.
- Trust prices, terms and verification claims.
- Learn through courses and professional information.
- Grow through careers, entrepreneurship and consulting.
- Connect through communities, mentors and events.

The platform's differentiated proposition is ecosystem integration:

1. Broad relevance to women's life and opportunity needs.
2. Transparent prices and listing conditions.
3. Distinct verification meanings.
4. Domain-specific workflows for commerce, bookings, learning, events and employment.
5. One account across customer and provider roles.
6. Accessible and localized discovery.

This is a strategy hypothesis, not a claim about current market acceptance.

## 4. Primary audience

### 4.1 Consumer segments

The master context identifies broad, overlapping segments:

- Students and university applicants.
- Working women.
- Entrepreneurs and business owners.
- Freelancers.
- Job seekers and women changing careers.
- Mothers and single parents.
- Professionals seeking growth.
- Women seeking health and wellbeing services.
- Women seeking financial or legal support.
- Women interested in hobbies, lifestyle and community activities.
- Retired women.

Age ranges are used for experience design and safeguarding, not to exclude users from general access:

| Age range | Needs represented |
|---|---|
| 15-17 | Safe education, career exploration and hobbies |
| 18-24 | Education, shopping, employment and personal development |
| 25-34 | Career, entrepreneurship, family, healthcare and lifestyle |
| 35-44 | Professional growth, business, family and wellbeing |
| 45-59 | Health, professional development, income and lifestyle |
| 60+ | Health, education, social activity and everyday services |

Users under 18 require age-sensitive safeguards. Exact thresholds, consent rules and prohibited interactions require legal review.

### 4.2 Provider and organization segments

- Independent professionals.
- Retail sellers and brands.
- Service businesses.
- Clinics and licensed healthcare providers.
- Education organizations and course creators.
- Event organizers.
- Employers and recruiters.
- Financial and legal consultants.
- NGOs and development organizations.
- Women's business associations.
- Community leaders and mentors.

The MVP must not require all provider types to exist simultaneously.

## 5. Product goals

### 5.1 Consumer outcomes

- Reduce the effort needed to find a relevant, understandable listing.
- Improve comparison through structured prices and terms.
- Help users complete a category-appropriate outcome.
- Reduce fraud and misinformation through verification and moderation.
- Protect vulnerable users, especially minors and people seeking sensitive services.
- Preserve user progress and history in one account.

### 5.2 Provider outcomes

- Give eligible providers digital visibility.
- Enable structured profiles and accurate catalog or opportunity publishing.
- Support organization-scoped operations and permissions.
- Provide transparent listing and transaction information.
- Reduce operational fragmentation through the Business Studio, when approved.

### 5.3 Ecosystem outcomes

- Create a coherent infrastructure for future category expansion.
- Improve discovery across products, services, learning and opportunities.
- Maintain separate domain workflows instead of a universal transaction model.
- Establish reusable trust, identity and moderation infrastructure.

## 6. Product goals versus technical goals

| Product goal | Technical supporting goal |
|---|---|
| Users find relevant supply | Search, taxonomy, localization and location filtering |
| Users trust providers | Verification, listing standards, audit history and moderation |
| Users complete meaningful outcomes | Domain-specific state machines and server-side validation |
| Providers operate digitally | Organization, team, permissions and business management |
| The ecosystem expands | Modular monolith boundaries and database-driven configuration |
| Users are protected | Authentication, privacy controls, sensitive-data storage and safeguarding |

Technical goals support product outcomes but do not replace market validation or user value.

## 7. Value proposition by need

| User need | Platform response | Required evidence for validation |
|---|---|---|
| Find products or services | Structured search and provider listings | Supply quality, search success and conversion |
| Understand trust and cost | Prices, terms and explicit verification status | Complaint, transaction and verification evidence |
| Learn or retrain | Course discovery and learning services | Demand, completion and provider quality |
| Find work or income | Job, freelance and opportunity discovery | Application quality and completed connections |
| Grow a business | Mentorship and business support resources | Provider participation and useful outcomes |
| Connect safely | Communities and moderated support | Engagement quality and safety reports |

## 8. Strategic constraints

- No universal product/booking/course/job transaction workflow.
- No fabricated provider, review, qualification, license or price.
- No hardcoded category or provider-specific business rules where database management is needed.
- No paid ranking presented as organic.
- No AI recommendation based on sensitive health or personal data without lawful controls.
- No regulated medical, legal or financial guidance without appropriate professional and legal boundaries.
- No implementation of all twelve categories before validated MVP demand.
- No application coding before later-stage approvals.

## 9. Category strategy

The twelve categories remain the long-term architecture. Stage 1 does not select a launch category.

Category selection must be based on:

1. User problem clarity.
2. Provider supply.
3. Operational feasibility.
4. Legal and safety complexity.
5. Transaction value.
6. Ability to measure a meaningful outcome.
7. Geographic launch evidence.

The initial category or category pair must be selected only after market and provider research in later Stage 2/3 work.

## 10. User and provider principles

- One person should have one account.
- One user may hold multiple roles and organization memberships.
- Professional and business profiles must remain distinct when relationships differ.
- Permissions must be scoped by user, organization, branch, team and resource ownership.
- User journeys must reflect which party performs, controls and pays for each outcome.
- Provider information must disclose whether the platform handles a transaction or only facilitates direct contact.

## 11. Strategic success indicators

Stage 1 strategy should establish measurable hypotheses, not invented targets.

Potential consumer indicators:

- Monthly successful outcomes.
- Search-to-listing conversion.
- Listing-to-qualified inquiry conversion.
- Category-specific completion rate.
- Return usage.
- Verified-review completion.
- User-reported trust and satisfaction.
- Support resolution quality.

Potential provider indicators:

- Verified provider activation.
- Listing completeness.
- Listing update freshness.
- Provider retention.
- Provider-contributed successful outcomes.
- Response and completion reliability.
- Operational dispute rate.

Potential ecosystem indicators:

- Geographic coverage.
- Cross-category reuse of one account.
- Community safety incidents.
- Provider and consumer complaints.
- Legal or verification cases resolved.

Exact baselines and targets remain open until evidence is available.

## 12. North Star direction

The master context proposes **Monthly Successful Outcomes** as the North Star.

This is only a strategic direction. The final calculation must define:

- Which outcomes qualify.
- Which domains are included.
- Whether repeated outcomes are counted.
- How cancellations and refunds affect completion.
- How same-user and provider outcomes are deduplicated.
- How direct-contact outcomes are verified, if included.

No KPI target or forecast is approved at this stage.

## 13. Stage 1 deliverables

Required deliverables for Stage 1:

- Approved product vision and mission.
- Audience segments and user needs.
- Consumer and provider personas.
- Core and anti-value propositions.
- Product positioning principles.
- Product-level goals and success hypotheses.
- Consumer and provider journey frameworks.
- Category role and exclusion principles.
- Unresolved strategy decisions.
- Stage 1 acceptance criteria.

Existing related documents must be referenced rather than duplicated.

## 14. Stage 1 acceptance criteria

Stage 1 is complete only when:

- The product vision and mission are reviewed.
- Target audiences and provider groups are documented.
- Consumer and provider needs are distinguishable.
- Value propositions are evidence-free hypotheses or approved statements.
- Product goals and technical goals are separated.
- The North Star direction and KPI gap are documented.
- Category and MVP-selection assumptions remain open and visible.
- Unapproved decisions are listed in `docs/OPEN_DECISIONS.md`.
- The document is reviewed and approved as `IN_REVIEW` or a later explicit status by the project owner.
- The repository and document links are verified.

## 15. Open strategy decisions

The following decisions remain open:

- Final MVP category or category pair.
- Launch city or region.
- Initial transaction scope.
- Brand and visual identity.
- Initial Uzbek language release scope.
- Provider verification policy.
- Minor safeguarding and consent policy.
- Revenue model and transaction fees.
- Final North Star calculation.

These items must not be inferred from this document.

## 16. Next Stage

After Stage 1 owner review and approval, proceed to Stage 2 - Market and Competitor Research.

Stage 2 must gather verifiable user and provider evidence and must not select an MVP category until that evidence is documented.
