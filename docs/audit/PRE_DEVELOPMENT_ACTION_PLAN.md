# Pre-Development Action Plan

**Status:** Sequenced plan
**Restriction:** No application code, database migration or dependency installation is included

## Phase 1: Product discovery

1. Select a small MVP market and interview individuals.
2. Interview providers and confirm realistic supply.
3. Select one or two limited categories for an evidence-based pilot.
4. Define the primary user problem and measurable outcome.
5. Select the launch city or define a geography-agnostic MVP.
6. Record all decisions in architecture or product decision records.
7. Confirm the MVP out-of-scope list.

**Exit criterion:** product owner approves a written MVP scope and pilot category.

## Phase 2: Legal and safety review

1. Commission qualified Uzbek legal review.
2. Classify personal, health, minor and payment data.
3. Define age, consent and parental/safeguarding rules.
4. Identify professional licensing and certificate obligations.
5. Define consumer, refund and advertising requirements.
6. Define verification document retention and access.
7. Record legal-review conclusions and owners.

**Exit criterion:** no sensitive MVP workflow begins without an approved privacy and safeguarding policy.

## Phase 3: Architecture decisions

1. Confirm Django modular-monolith implementation details and hosting.
2. Approve PostgreSQL as the database or document a replacement decision.
3. Select ORM/data-access approach.
4. Approve modular-monolith module package boundaries.
5. Approve authorization scope model.
6. Approve API conventions and idempotency strategy.
7. Approve object storage, search and background-job candidates.
8. Write ADRs for every approved decision.

**Exit criterion:** a written architecture baseline is approved and does not invent final provider selections.

## Phase 4: Detailed specifications

1. Create formal MVP user personas and journeys.
2. Specify one chosen listing domain.
3. Define category attributes and listing lifecycle.
4. Create detailed role and permission matrices.
5. Define organization/branch/team scope.
6. Create domain state machines for the selected workflow.
7. Define database constraints and indexes conceptually.
8. Define API resource contracts and error behavior.
9. Define notification, moderation and support workflows.
10. Define test cases and acceptance criteria.

**Exit criterion:** implementation can proceed one module at a time without unresolved category or authorization assumptions.

## Phase 5: Foundation spike

Before broad feature implementation, create only:

1. Application and test foundation.
2. Database migration mechanism.
3. Identity and authentication foundation.
4. User roles and organization memberships.
5. Server-side authorization policies.
6. Category taxonomy and localization.
7. One validated listing domain.
8. Public search and listing detail.
9. Provider verification submission and review.
10. Basic moderation/reporting.
11. Audit logs and privacy consent.

**Exit criterion:** one real end-to-end listing journey is secure, tested and usable.

## Then expand sequentially

Only after validating the first domain:

1. Add a category-specific booking or commerce workflow.
2. Add required payment/refund or direct-contact behavior.
3. Add Business Studio operations.
4. Add education or event functionality when it has validated supply.
5. Add careers and opportunities.
6. Add community after safety and moderation operations are established.
7. Add mobile applications and advanced AI capabilities last.

## Release gates

- Product owner approves MVP scope.
- Legal review is complete for the chosen workflows.
- Architecture decisions are documented.
- Security threat model is approved.
- Sensitive-data and retention classifications are approved.
- Identity and organization authorization tests pass.
- A provider verification process has owners.
- Moderation and support processes are staffed.
- Backup and incident-response procedures exist.
- Accessibility and multilingual acceptance criteria are defined.
