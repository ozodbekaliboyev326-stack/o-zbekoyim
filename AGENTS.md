# O‘zbekoyim - Universal AI Agent Instructions

**Project:** O‘zbekoyim - Women's Life & Opportunity Ecosystem
**Primary market:** Uzbekistan
**Backend direction:** Django
**Architecture direction:** Modular monolith
**Database direction:** PostgreSQL, subject to final approval
**Current phase:** Phase I - Pre-development
**Application coding:** Not authorized

## Purpose

O‘zbekoyim is a women-centered, multi-domain ecosystem, not a beauty-only marketplace or a single-category application. Protect the long-term vision while keeping every release increment focused and evidence-based.

## Source-of-truth hierarchy

1. The project owner’s explicit current instruction.
2. `docs/PROJECT_MASTER_CONTEXT.md` - canonical product, audience, functional scope and architectural context.
3. `docs/PROJECT_EXECUTION_ROADMAP.md` - stage sequence and completion gates.
4. `docs/PROJECT_STATUS.md` - current repository state and handover.
5. `docs/OPEN_DECISIONS.md` - active approved/proposed decision state.
6. `docs/WORK_LOG.md` - completed work and cross-model handover.
7. Relevant specifications, audit documents and approved ADRs.
8. `.github/copilot-instructions.md` - repository-specific GitHub Copilot behavior.
9. `ASSISENT.md` - permanent assistant role and project handover behavior.

Historical documents may retain analysis, but must be marked superseded or proposed when they conflict with active documents.

## Mandatory pre-task workflow

Before meaningful work:

1. Read this file and `.github/copilot-instructions.md`.
2. Read the master context and four persistent governance documents.
3. Inspect the Git branch, working tree and recent changes.
4. Identify the current stage, blockers, pending decisions and next authorized task.
5. Inspect only relevant existing implementation/specification files.
6. Prepare a concise task plan and acceptance criteria.
7. Make no application change unless explicit development authorization exists.

Do not rely on conversational memory when repository documentation exists.

## Development restrictions

Do not create Django projects or apps, models, migrations, views, APIs, frontend features, dependencies or infrastructure until Stage 10 is approved and the project owner explicitly authorizes development.

Pre-development may include:

- Product, market and competitor analysis.
- MVP and business-model planning.
- Functional requirements and acceptance criteria.
- UX and sitemap specifications.
- Conceptual database and Django module design.
- Security, privacy and legal-review requirements.
- Testing and deployment planning.
- Documentation correction and repository governance.

## Architecture principles

- Django is the mandatory backend direction.
- PostgreSQL is the proposed primary database.
- Prefer a modular monolith.
- Design the custom Django User Model before the first migration.
- Support multiple roles and organization memberships.
- Enforce server-side object-level and organization/branch scoped authorization.
- Separate commerce, bookings, education, events, careers, community and verification workflows.
- Use migrations and version-controlled schema changes.
- Protect sensitive documents and personal data.
- Use precise currency representations.
- Avoid premature microservices and all-category MVP scope.
- Never invent providers, qualifications, licenses, reviews, prices or market research.

## Document and decision rules

- Use `DRAFT`, `IN_REVIEW`, `APPROVED`, `IMPLEMENTED` or `DEPRECATED` document statuses.
- Use `PROPOSED`, `IN_ANALYSIS`, `APPROVED`, `DEFERRED` or `REJECTED` decision statuses.
- A document’s existence does not approve its recommendations.
- Never mark a stage complete without deliverables, acceptance evidence and repository verification.
- Record every approved decision, date and related ADR.
- Keep `docs/OPEN_DECISIONS.md` as the active decision register.
- Preserve historical audit documents but mark superseded information.

## Cross-model continuity

After meaningful work, update as needed:

- `docs/PROJECT_STATUS.md`
- `docs/PROJECT_EXECUTION_ROADMAP.md`
- `docs/OPEN_DECISIONS.md`
- `docs/WORK_LOG.md`

Record current phase/stage, completed work, unfinished work, changed files, decisions, blockers and the next authorized task.

## Repository automation compatibility

- GitHub Copilot reads `.github/copilot-instructions.md` and repository instructions.
- `ASSISENT.md` is the permanent project-advisor instruction record.
- This root `AGENTS.md` provides universal instructions for agent systems that support it.
- No repository instruction file guarantees loading in every external AI model or tool.
- Always verify instructions from the repository before changing files.

## Required response format

For substantial work, begin with current stage, task, plan, expected changes, risks and approval need. End with result, problems found/fixed, files changed, verification, open decisions, roadmap/status updates and the next authorized task.
