# O‘zbekoyim Open Decisions

**Document status:** IN_REVIEW
**Decision policy:** Recommendations and analysis are not approvals.

Status values: `PROPOSED`, `IN_ANALYSIS`, `APPROVED`, `DEFERRED`, `REJECTED`.

| ID | Topic | Status | Options | Recommendation | Dependencies | Consequences of delay | Approval owner | Decision date | ADR |
|---|---|---|---|---|---|---|---|---|---|
| DEC-001 | MVP category | PROPOSED | Product, beauty, service, education or validated hybrid | Select one or two evidence-backed categories; do not assume beauty or product | Market/provider research | Blocks MVP scope and domain implementation | Project owner | - | - |
| DEC-002 | Initial launch market | PROPOSED | Tashkent, Samarkand, another city or limited regional pilot | No recommendation without market evidence | User/provider research, logistics | Blocks launch and operational design | Project owner | - | - |
| DEC-003 | Initial MVP transaction scope | PROPOSED | Discovery, direct contact, booking, checkout or hybrid | Choose the smallest validated outcome workflow | MVP category and legal/commercial rules | Blocks functional and database design | Project owner | - | - |
| DEC-004 | Brand, name and visual identity | PROPOSED | Final naming/identity options | Defer until product positioning is approved | Stage 1 product strategy | Delays public UX, not core architecture | Project owner | - | - |
| DEC-005 | Backend framework | APPROVED | Django; no replacement | Django modular monolith | Architecture and team approval | Replacement would invalidate project governance | Project owner | 2026-12-19 | TBD |
| DEC-006 | Database engine | IN_ANALYSIS | Managed PostgreSQL or approved alternative | PostgreSQL for relational MVP | Django architecture, hosting and data-location analysis | Blocks migrations and deployment only after implementation approval | Project owner | - | TBD |
| DEC-007 | Frontend framework and PWA | IN_ANALYSIS | Next.js/React, Django templates, or approved alternative | Compare before Stage 9 approval | Django API/template strategy and UX | Blocks UI implementation, not pre-development | Project owner | - | TBD |
| DEC-008 | Hosting and data location | PROPOSED | Managed cloud, local hosting or approved provider | No provider selection until legal, budget and operational criteria exist | Legal review, backup and deployment design | Blocks production planning | Project owner | - | TBD |
| DEC-009 | Authentication and recovery | IN_ANALYSIS | OTP/session, password/OTP recovery or external identity | OTP candidate requires abuse, recovery and privacy controls | Legal review, SMS/provider, security threat model | Blocks account implementation | Project owner | - | TBD |
| DEC-010 | OTP/SMS provider | DEFERRED | Local/approved SMS providers | Defer until authentication is approved | DEC-009 | Delays Stage 16 only | Project owner | - | TBD |
| DEC-011 | Payment provider | DEFERRED | Approved local provider, multiple providers or no checkout | Defer until transaction MVP is approved | Legal, settlement, refund and MVP scope | Delays commerce implementation | Project owner | - | TBD |
| DEC-012 | Shipping and logistics provider | DEFERRED | Integrated carrier, provider-managed delivery or direct contact | Defer until product MVP, city and seller operations exist | MVP category, provider contracts | Delays product fulfillment | Project owner | - | TBD |
| DEC-013 | Map/provider geolocation | DEFERRED | Approved map API or no geolocation | Defer until location features are specified | UX, privacy and provider evaluation | Delays location search | Project owner | - | TBD |
| DEC-014 | Object storage provider | DEFERRED | S3-compatible managed storage or approved local provider | Private-by-default storage; public CDN for approved media | Hosting and security policy | Delays media implementation | Project owner | - | TBD |
| DEC-015 | Commission model | PROPOSED | Percentage, fixed fee, hybrid or free MVP | No final rate; defer until demand and operations are evidenced | Payment, provider contracts, refund policy | Prevents premature monetization assumptions | Project owner | - | TBD |
| DEC-016 | Subscription model | PROPOSED | None, tiers or feature-based plans | Defer beyond MVP | Business Studio scope and billing operations | Delays provider SaaS, not core MVP | Project owner | - | TBD |
| DEC-017 | Sponsored listings and advertising | DEFERRED | Organic only, clearly labeled static placements or auctions | Start with clear labels and no auction unless policy is approved | Trust policy, moderation, analytics | Delays monetization only | Project owner | - | TBD |
| DEC-018 | Uzbek language release scope | IN_ANALYSIS | Uzbek Latin only, Latin/Cyrillic or Latin/Cyrillic/Russian | MVP baseline should be demand-driven; no unsupported assumption | Stage 6 localization analysis | Blocks translated UX but not architecture | Project owner | - | TBD |
| DEC-019 | Minor safeguarding and consent | PROPOSED | Restricted/no direct commercial contact, consent by guardian or legal alternative | Conservative restrictions pending Uzbek legal review | Stage 8 legal review | Blocks minor-facing and sensitive flows | Project owner/legal reviewer | - | TBD |
| DEC-020 | Healthcare scope | PROPOSED | Information/directory, verified booking, consultation or medical records | Start conservatively with directory/verified booking unless evidence supports more | Licensing and privacy/legal review | Blocks regulated-health implementation | Project owner/legal reviewer | - | TBD |
| DEC-021 | Finance/legal scope | PROPOSED | Information, verified consultations or permitted professional advice | No automated advice; verify service providers | Licensing and legal review | Blocks regulated-services implementation | Project owner/legal reviewer | - | TBD |
| DEC-022 | Provider verification policy | IN_ANALYSIS | Account, business, qualification, license or transaction statuses | Separate status meanings and scoped evidence | Operations, legal review, private storage | Blocks trust claims and regulated listings | Project owner/operations | - | TBD |
| DEC-023 | Review eligibility and reputation policy | IN_ANALYSIS | Transaction, attendance, participation or open review | Prefer verified qualifying participation | Domain workflows and moderation | Blocks trust-quality and reputation features | Project owner/operations | - | TBD |
| DEC-024 | Data retention and deletion | PROPOSED | Short fixed periods or class-specific policy | Use class-specific policy after legal review | Data classification and backups | Blocks compliant sensitive-data storage | Project owner/legal reviewer | - | TBD |
| DEC-025 | Backup and recovery targets | PROPOSED | Managed backups, custom backups or approved alternative | Require tested restore and documented RPO/RTO | Hosting decision | Blocks production release | Project owner/operations | - | TBD |
| DEC-026 | North Star Metric and KPI formulas | PROPOSED | Event-based, outcome-based or hybrid | Outcome-based monthly successful outcomes with deduplication rules | Domain state models and analytics | Prevents consistent success reporting | Project owner | - | TBD |
| DEC-027 | Native mobile application timing | DEFERRED | PWA only now, native Android/iOS later or simultaneous | PWA first | MVP validation and budget | Delays only later-stage mobile work | Project owner | - | TBD |

## Supersession and approval rules

- DEC-005 records the mandatory Django backend direction from the project-owner master instruction.
- The previous audit register proposing Node/TypeScript is historical and does not supersede DEC-005.
- PostgreSQL remains under analysis until the project owner approves a database decision or ADR.
- A decision date and ADR reference must remain blank until explicit approval is recorded.
