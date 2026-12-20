# O‘zbekoyim Product Strategy

**Document status:** APPROVED
**Owner approval date:** 2026-12-19
**Approval scope:** Strategic foundation only; this does not approve any open MVP, market, transaction, monetization or KPI decision.
**Current stage:** Phase I - Stage 1 - Product Strategy
**Canonical source:** [PROJECT_MASTER_CONTEXT.md](../PROJECT_MASTER_CONTEXT.md)
**Roadmap:** [PROJECT_EXECUTION_ROADMAP.md](../PROJECT_EXECUTION_ROADMAP.md)
**Active decisions:** [OPEN_DECISIONS.md](../OPEN_DECISIONS.md)

## 1. Purpose

O‘zbekoyim is a women-centered digital ecosystem for Uzbekistan that connects users with products, services, education, employment, entrepreneurship, events and communities through one account and a unified discovery experience.

This document defines Stage 1 strategy only. It does not approve an MVP category, launch city, transaction model, monetization model or final technology provider.

The project owner approved this strategic foundation on 2026-12-19. Approval covers the Vision and Mission, consumer and provider segments, persona and JTBD hypotheses, value propositions, positioning boundaries, candidate metrics and strategic risks. It does not close any item in [OPEN_DECISIONS.md](../OPEN_DECISIONS.md).

## 1A. Vision

> To become one of Uzbekistan's most useful and trusted digital destinations for women's daily life, education, career development, entrepreneurship, commerce and professional communities.

This is the canonical long-term vision from [PROJECT_MASTER_CONTEXT.md](../PROJECT_MASTER_CONTEXT.md). This strategy does not expand or replace it.

## 1B. Mission

> To make reliable products, services, knowledge, professional expertise and development opportunities accessible through one integrated digital ecosystem centered on the needs of women and girls.

This is the canonical mission from [PROJECT_MASTER_CONTEXT.md](../PROJECT_MASTER_CONTEXT.md). The mission applies across every future domain and should guide prioritization without turning the whole ecosystem into the MVP.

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
- PostgreSQL remains under analysis (DEC-006: IN_ANALYSIS).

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

## 4A. Consumer personas — research hypotheses

These personas describe likely needs and must be validated through research. They are not confirmed market statistics or interview findings.

### Persona C1: Student or university applicant

- **General profile:** 15-24; may be studying, preparing for university or entering employment.
- **Goals:** Find affordable learning, compare courses and discover scholarships or career paths.
- **Needs:** Clear information, accessible prices, credible instructors and simple account journeys.
- **Problems:** Fragmented Telegram, social-media and institution information; difficulty comparing quality and legitimacy.
- **Current alternatives:** Personal contacts, social networks, direct school or course searches.
- **Platform value:** One searchable learning and opportunity environment with transparent terms.
- **Adoption barriers:** Price sensitivity, trust in certificates, limited digital confidence and privacy concerns.
- **Successful outcome:** Select and complete a suitable course, application or career exploration activity.

### Persona C2: Working professional seeking growth

- **General profile:** 25-44; employed or changing roles; values efficiency and trust.
- **Goals:** Improve skills, find suitable employment and access professional support.
- **Needs:** Searchable vacancies, credible providers, schedule visibility and clear outcomes.
- **Problems:** Repeated applications across channels, unclear job terms and unreliable professional profiles.
- **Current alternatives:** Job boards, professional groups, employer websites and personal networks.
- **Platform value:** Integrated career discovery, applications and professional learning.
- **Adoption barriers:** Duplicate profiles, weak employer verification and unclear salary or work conditions.
- **Successful outcome:** Submit a relevant application or complete a verified learning or professional connection.

### Persona C3: Entrepreneur or business owner

- **General profile:** Independent founder or manager seeking customers, talent, partners or advice.
- **Goals:** Acquire customers, improve operations and grow income.
- **Needs:** Qualified providers, trusted business tools, networking and transparent opportunities.
- **Problems:** Fragmented suppliers, difficult customer trust, limited digital management and uncertain advice quality.
- **Current alternatives:** Social-media commerce, WhatsApp/Telegram groups, offline associations and existing partners.
- **Platform value:** A managed provider profile, business discovery and scalable operational tools.
- **Adoption barriers:** Fees, account complexity, low buyer demand and migration effort.
- **Successful outcome:** Gain a qualified inquiry, customer or useful business connection through the platform.

### Persona C4: Parent or caregiver

- **General profile:** Mother or primary caregiver seeking family, health, education or home support.
- **Goals:** Find reliable and safe services while managing time and family constraints.
- **Needs:** Clear eligibility, location, price, provider credentials and safeguarding information.
- **Problems:** Finding reliable providers, comparing terms and protecting personal or child information.
- **Current alternatives:** Family recommendations, local groups and direct provider contacts.
- **Platform value:** Trustworthy discovery with transparent prices and age-sensitive controls.
- **Adoption barriers:** Concern for minors, healthcare misinformation and inability to verify provider credentials.
- **Successful outcome:** Safely identify or complete an appropriate family, education or home-service outcome.

### Persona C5: Sensitive-service user

- **General profile:** Adult or younger user seeking health, wellbeing, legal or financial support.
- **Goals:** Find qualified help while avoiding misinformation and unauthorized disclosure.
- **Needs:** Credentials, scope, price, privacy and clear separation from unqualified advice.
- **Problems:** Difficult verification, sensitive information exposure and ambiguous professional responsibility.
- **Current alternatives:** Clinics, lawyers, accountants, hospitals and personal referrals.
- **Platform value:** A verified specialist directory with restricted information handling and clear service boundaries.
- **Adoption barriers:** Legal uncertainty, consent complexity, privacy concerns and service sensitivity.
- **Successful outcome:** Make an informed, appropriate contact or complete a verified consultation.

## 4B. Provider personas — research hypotheses

### Persona P1: Independent professional

- **Business goal:** Attract suitable clients and manage independent services.
- **Needs:** Professional profile, portfolio, availability, pricing, inquiries and verified reviews.
- **Problems:** Fragmented marketing, unqualified inquiries and difficult schedule management.
- **Why join:** Centralized demand, trust claims and repeat customer management.
- **Obstacles:** Verification burden, fee sensitivity and privacy of client communication.
- **Hypothesis outcome:** Converts profile views into qualified, completed services.

### Persona P2: Small business owner

- **Business goal:** Increase discovery and sales with limited staff.
- **Needs:** Catalog, branches, orders or appointments, customer history and simple reporting.
- **Problems:** Social channels do not provide structured inventory, CRM or reconciliation.
- **Why join:** Lower technical barrier and organized customer acquisition.
- **Obstacles:** Subscription cost, setup effort and channel migration.
- **Hypothesis outcome:** Publishes reliable inventory and receives measurable customer outcomes.

### Persona P3: Multi-branch organization

- **Business goal:** Standardize operations across branches and teams.
- **Needs:** Organization hierarchy, branch scope, delegated permissions and consolidated reporting.
- **Problems:** Staff access leakage, duplicate records and inconsistent catalog data.
- **Why join:** Central governance with local operational flexibility.
- **Obstacles:** Migration complexity and enterprise-grade permission needs.
- **Hypothesis outcome:** Runs consistent catalog and customer operations across branches.

### Persona P4: Education provider or instructor

- **Business goal:** Publish courses and reach committed students.
- **Needs:** Course catalog, schedules, instructors, enrollment, progress and authorized certificates.
- **Problems:** Enrollment, payment and learning records remain fragmented.
- **Why join:** One learning lifecycle and verifiable course information.
- **Obstacles:** Accreditation, certificate trust, content ownership and LMS requirements.
- **Hypothesis outcome:** Achieves enrollment and course-completion outcomes.

### Persona P5: Employer or recruiter

- **Business goal:** Find qualified candidates and manage applications.
- **Needs:** Vacancy publishing, candidate documents, application status and interview scheduling.
- **Problems:** High-volume unstructured inquiries and privacy of candidate data.
- **Why join:** Transparent job matching and controlled applicant management.
- **Obstacles:** Low candidate supply, salary transparency and employer verification.
- **Hypothesis outcome:** Progress qualified applicants to interview or final employment status.

### Persona P6: Event organizer

- **Business goal:** Sell or register participants and manage event operations.
- **Needs:** Event schedules, capacity, tickets, attendance, participant communication and refunds.
- **Problems:** Ticket inventory, attendance records and cancellations are disconnected.
- **Why join:** A controlled end-to-end event lifecycle.
- **Obstacles:** Ticket fees, low event volume and organizer technical confidence.
- **Hypothesis outcome:** Completes registrations and validates attendance reliably.

### Persona P7: Institutional or regulated provider

- **Business goal:** Participate while maintaining legal, licensing and professional responsibilities.
- **Needs:** Evidence review, restricted records, category compliance and clear public claims.
- **Problems:** Platform verification does not align with regulatory obligations.
- **Why join:** Compliant visibility and protected handling of sensitive information.
- **Obstacles:** Legal review, document access, audit and retention requirements.
- **Hypothesis outcome:** Publishes approved profiles without misleading qualification claims.

## 4C. Jobs To Be Done

### Consumer JTBD

| Situation | Goal | Current alternatives | Main inconvenience | O‘zbekoyim response | Candidate outcome |
|---|---|---|---|---|---|
| I need a local service | Find and compare a suitable provider | Social posts and personal referrals | Hard to compare price, terms and trust | Structured listing and verification | A qualified appointment or safe direct contact |
| I need to learn a skill | Select and complete a useful course | Telegram, school pages and contacts | Unclear curriculum and completion criteria | Course discovery and learning progress | Enrollment or course completion |
| I seek employment | Find a suitable vacancy | Job boards and private groups | Repeated applications and unclear requirements | Vacancy and application workflow | Interview or application decision |
| I need family or health support | Identify an appropriate qualified provider | Offline and personal referrals | Sensitive information and credential uncertainty | Restricted profiles and safeguarding | Informed professional contact |
| I want to grow my business | Find mentorship or support | Associations and informal networks | Fragmented opportunities | Opportunity and mentor discovery | A useful mentor or partner connection |
| I want community | Join people with shared interests | Social networks and groups | Noise, spam and weak governance | Moderated communities | Meaningful participation |

### Provider JTBD

| Situation | Goal | Current alternatives | Main inconvenience | O‘zbekoyim response | Candidate outcome |
|---|---|---|---|---|---|
| I offer an independent service | Gain qualified customers | Social media and personal referrals | Marketing and scheduling are separate | Profile, availability and inquiries | Completed service |
| I manage a business | Publish and operate my catalog | Social pages and spreadsheets | No inventory or customer history | Organization tools and Business Studio | Managed sales or bookings |
| I run courses | Manage enrollment and learning | Messaging and offline forms | Fragmented student records | Course and LMS workflows | Enrollment and completion |
| I organize events | Register participants | Messaging and manual tickets | Capacity and attendance errors | Ticketing and validation | Verified attendance |
| I hire staff | Receive relevant applicants | Boards and recruiters | Candidate data and status are fragmented | Vacancy and application pipeline | Interview or employment decision |
| I operate a regulated practice | Communicate approved qualifications | Direct clinic or firm profile | Verification and privacy are unclear | Scoped verification and restricted evidence | Legally safe qualified visibility |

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

## 7A. Consumer value proposition

**Core promise:** Find relevant, understandable and trustworthy opportunities through one women-centered ecosystem.

- **Relevant:** Search and category navigation are designed around real life, career, education and service needs.
- **Understandable:** Prices, terms, schedules and provider information are structured and visible.
- **Trustworthy:** Verification is explicit, reviews are associated with qualifying activity where possible and moderation is available.
- **Manageable:** One account can preserve orders, bookings, learning, applications, events and preferences.
- **Safe:** Sensitive communication and minor-facing interactions receive stronger safeguards.

Consumer research must test whether users interpret this promise as useful discovery or as a guarantee of provider quality. It does not promise guaranteed outcomes.

## 7B. Provider value proposition

**Core promise:** Give providers a structured digital presence and operational tools without forcing unrelated domains into the wrong workflow.

- Independents receive profile, discovery and appointment or inquiry capability.
- Businesses receive organization, team, catalog and operational management capability.
- Education providers receive course, enrollment and progress tools.
- Event organizers receive registration, capacity and attendance tools.
- Employers receive application and interview workflow tools.
- Verified providers receive appropriate trust indicators while retaining clear disclaimers.

Provider value depends on sufficient demand, listing quality and operational responsiveness. A profile alone is not enough to promise sales or recruitment.

## 7C. Organization value proposition

**Core promise:** Manage multi-user, multi-profile and possibly multi-branch operations with scoped permissions and auditable activity.

Organizations receive:

- Controlled membership and role assignment.
- Branch and team boundaries.
- Domain-specific operational data.
- Shared customer, listing or opportunity records.
- Restricted sensitive-document access.
- Consistent public identity and verification claims.

Organization value is not validated until real branches and team workflows are tested.

## 7D. Ecosystem value proposition

**Core promise:** Reduce fragmentation across women's products, services, education, work and community needs.

The ecosystem differentiates itself through integration and shared trust infrastructure, not by claiming that every module is equally mature.

Long-term value requires:

- Shared identity and organization management.
- Reusable review, verification and moderation foundations.
- Database-driven taxonomy and localization.
- Separate domain workflows.
- Progressive category expansion.
- A consistent trust standard across independent providers and institutions.

## 7E. Anti-value proposition

O‘zbekoyim must not be presented as:

- A guarantee of provider quality or regulatory compliance.
- A medical, legal or financial decision-maker.
- A social network whose primary value is content volume.
- An automatic employment or course-placement service.
- A beauty-only or commerce-only application.
- A platform that guarantees funding, investment or government grants.
- A substitute for qualified healthcare or emergency services.
- A system that monetizes or exploits data about minors or sensitive users.

The platform's visible language must separate information, verification and completed outcomes.

## 7F. Product positioning

| Alternative | O‘zbekoyim's distinction | Qualification |
|---|---|---|
| Ordinary marketplace | Integrates commerce with services, education, jobs and communities | Only categories and workflows actually provided should be emphasized |
| Beauty booking platform | Beauty is one service category, not the platform identity | Must not dominate navigation or positioning |
| Online shop | Discovery and trust extend beyond products to opportunities and services | Commerce is one possible MVP transaction |
| Social network | Community is built around useful, moderated and professional interests | No claim that social features are the core of launch |
| Business directory | Supports structured profiles and meaningful transactions or contacts | Directory-only value may be lower until supply and outcomes are proven |
| Education platform | Learning is part of a broader life and career ecosystem | LMS depth must not be implied before implementation |

Without market research, these distinctions are positioning hypotheses, not proven competitive advantages.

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

### 11A. Candidate metric methodology

#### North Star — Monthly Successful Outcomes

- **What is measured:** Count of distinct, qualifying outcomes completed in a calendar month.
- **Candidate formula:** Count unique outcome IDs grouped by outcome type and month.
- **Required events:** `outcome_created`, `outcome_completed`, `outcome_cancelled`, `outcome_refunded`.
- **Included only by type after approval:** Purchase, completed service, completed consultation, course completion, event attendance, application-to-interview or employment evidence, verified professional connection.
- **Excluded currently:** Registrations, listing views, messages, account creation and unverified community participation.
- **Deduplication:** One outcome ID per verified completed transaction or participation. Repeated items within one order or course must use explicit outcome rules.
- **Misinterpretation risk:** A high outcome count may reflect low-value or automated activity; outcome definitions and fraud controls are mandatory.
- **Status:** Proposed candidate, DEC-026 remains open.

**Domain-specific qualifying outcomes:**

| Domain | Candidate successful outcome | Minimum confirmation |
|---|---|---|
| Commerce | Paid and fulfilled order or equivalent approved direct-sale outcome | Seller fulfillment and buyer confirmation or allowed no-confirmation completion rule |
| Services | Completed booked or confirmed direct-contact service | Provider/customer confirmation or verified participation rule |
| Consultation | Completed qualified consultation | Appointment completion and permitted privacy-safe evidence |
| Education | Completion of an approved course completion rule | Learning-system progress and authorized certificate or completion state |
| Events | Verified attendance or approved digital participation | Ticket validation or organizer-confirmed participation |
| Careers | Verified interview, offer or employment connection | Employer/application status evidence with candidate privacy controls |
| Professional connection | Verifiable mentor or qualified professional relationship outcome | Mutual confirmation or a defined approved milestone |

Domain outcomes must not be folded into one generic event definition. Each domain owns its completion state and evidence.

**Cancellation and refund rules:**

- A cancelled or refunded outcome is not successful.
- A partial refund or partial fulfillment requires a domain-approved partial-outcome rule.
- A reversal after count must decrement or supersede the prior completed-outcome record.
- The same underlying transaction or participation must use one outcome ID.

**Privacy and deduplication:**

- Counts use stable, non-public outcome identifiers.
- Provider and consumer views must not expose a person's private history.
- A report may be aggregated only when approval, retention and re-identification risks permit it.

#### Search-to-qualified-inquiry

- **What is measured:** Proportion of search sessions that produce a category-appropriate inquiry.
- **Candidate formula:** Qualified inquiries divided by search sessions for the same period.
- **Required events:** Anonymous/search identity, search result view, listing detail view and inquiry submission.
- **Excluded:** Accidental clicks, duplicate submissions and bot traffic.
- **Misinterpretation risk:** A qualified inquiry can be low quality if provider requirements are undefined.
- **Status:** Proposed candidate.

#### Verified-provider activation

- **What is measured:** Providers who complete the approved verification level and publish one compliant listing.
- **Candidate formula:** Verified activated providers divided by providers who enter onboarding.
- **Required events:** Onboarding started, verification resolved and listing published.
- **Excluded:** Providers with incomplete or expired evidence.
- **Misinterpretation risk:** Verification proves only the stated status, not service quality.
- **Status:** Proposed candidate.

#### Listing freshness

- **What is measured:** Active listings with prices or terms updated within a category-defined period.
- **Candidate formula:** Fresh listings divided by active listings.
- **Required events:** Listing status, price confirmation and terms confirmation timestamps.
- **Excluded:** Archived or inactive listings.
- **Misinterpretation risk:** A recent update does not prove accuracy.
- **Status:** Proposed candidate.

#### 30-day return usage

- **What is measured:** Users with a qualifying successful outcome who return within 30 days.
- **Candidate formula:** Repeated eligible users divided by eligible users in the cohort month.
- **Required events:** Stable user identity and qualifying outcome completion.
- **Excluded:** Bots, staff and unverified activity.
- **Misinterpretation risk:** Returning due to disputes or dissatisfaction can look positive if outcome quality is not segmented.
- **Status:** Proposed candidate.

No numerical target is approved. Candidate metrics require instrumentation and privacy review before reporting.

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

## 12A. Strategic risks

| Risk | Cause | Likelihood | Severity | Impact | Mitigation | Stage to resolve |
|---|---|---|---|---|---|---|
| MVP scope expands across all twelve categories | Broad vision without category evidence | Medium-High | Critical | Weak launch, operational fragmentation and supply gaps | Enforce one or two validated categories and one dominant domain workflow | Stage 3 |
| Marketplace supply exceeds or lags real demand | Launching without interviews or provider onboarding | Medium-High | High | Empty discovery or poor provider experience | Validate supply and demand before category selection | Stage 2 |
| Platform overstates provider verification or quality | Generic verification badge or unclear evidence | Medium | Critical | Fraud, reputational harm and unsafe decisions | Separate account, business, qualification, license and transaction statuses | Stages 4 and 8 |
| Direct private communication exposes minors | Insufficient age checks or unrestricted messaging | Medium | Critical | Safeguarding and legal harm | Restrict contact, commercial solicitation and communication until Uzbek legal review | Stage 8 |
| Health, legal or financial advice becomes unqualified | Listing or AI content exceeds professional scope | Medium | Critical | Physical, financial or legal harm | Qualified-provider verification, disclaimers and no AI professional replacement | Stage 8 |
| Personal or verification documents are exposed | Public storage or overly broad staff access | Low-Medium | Critical | Privacy breach and identity theft | Private storage, scoped access, signed access and audit logging | Stage 8 |
| One universal listing or transaction model is introduced | Shared schemas are optimized for convenience | Medium | High | Domain business rules become distorted | Separate commerce, booking, LMS, event, career and community workflows | Stage 7 |
| Monetization is introduced before demand | Revenue pressure or unsupported provider fees | Medium | High | Provider resistance and distorted rankings | Defer commission/subscription decisions and disclose paid services transparently | Stage 4 |
| Sponsored placement mimics organic recommendations | Unclear ranking or labeling | Medium | High | Loss of trust | Clear labels, ranking separation and moderation | Stage 4 |
| Localization is incomplete or inconsistent | Translation treated as an implementation afterthought | Medium | Medium-High | Low usability and misleading terminology | Centralized translation ownership and Uzbek Latin/Cyrillic/Russian review | Stage 6 |
| KPI dashboard rewards registrations instead of outcomes | Activity metrics are easier to instrument | Medium | High | Misleading strategy and investment decisions | Use Monthly Successful Outcomes with published exclusions and deduplication | Stage 1/10 |
| Provider and organization permissions leak data | Membership or branch scope is not enforced | Low-Medium | Critical | Cross-business privacy and fraud | Organization/branch/team scoped server-side authorization and tests | Stage 9 |
| Scope or product positioning becomes beauty-focused | One category receives disproportionate delivery priority | Medium | Medium-High | Ecosystem vision is weakened | Preserve category balance and platform-wide positioning | Stage 1/3 |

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
- The document remains `IN_REVIEW` until explicit owner review; owner approval may change the status to `APPROVED`.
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
