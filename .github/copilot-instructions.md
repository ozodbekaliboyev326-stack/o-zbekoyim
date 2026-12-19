# Global GitHub Copilot Instructions

This repository contains a long-term, multi-domain digital ecosystem for women and girls in Uzbekistan.

Before performing substantial development tasks, read:

`docs/PROJECT_MASTER_CONTEXT.md`

Treat that document as the canonical product vision, business requirements, audience definition, functional scope and architectural context.

Always:
- Understand the overall ecosystem before implementing individual features.
- Follow modular architecture and existing repository conventions.
- Inspect existing code before making changes.
- Preserve working functionality.
- Keep business logic, database access and UI responsibilities separated.
- Enforce secure server-side authorization.
- Use migrations for database changes.
- Follow the documented multi-role user and organization model.
- Keep the system multilingual and extensible.
- Document significant technical and product decisions.
- Implement only approved scope and clearly identify assumptions.

Never reduce the project to a beauty salon marketplace or a single-category application.

The platform must remain extensible across products, services, education, healthcare, employment, entrepreneurship, events, communities and other relevant domains.

When implementing a feature, consider its impact on the entire ecosystem.

The project must prioritize trust, transparent information, security, accessibility, maintainability and real user value.

## Mandatory project governance

The project is currently in **Phase I - Pre-development**, not in application implementation.

Before every task:

1. Read `docs/PROJECT_MASTER_CONTEXT.md`.
2. Read `docs/PROJECT_EXECUTION_ROADMAP.md`.
3. Read `docs/PROJECT_STATUS.md`.
4. Read `docs/OPEN_DECISIONS.md`.
5. Inspect the Git working tree and recent changes.
6. Read only the relevant product or technical specifications.
7. Identify the current stage and next authorized task.

Persistent state is maintained in:

- `docs/PROJECT_EXECUTION_ROADMAP.md`
- `docs/PROJECT_STATUS.md`
- `docs/OPEN_DECISIONS.md`
- `docs/WORK_LOG.md`

## Current stage restrictions

- Django is the required backend direction.
- PostgreSQL is the planned database subject to approval.
- Modular monolith architecture is required.
- A custom Django user model must be designed before the first migration.
- Do not create Django applications, models, migrations, API endpoints or frontend code until application development is explicitly authorized.
- Do not install dependencies or initialize infrastructure during pre-development.
- Do not choose an MVP category or transaction scope without approved market evidence.
- Do not invent business decisions, market findings, legal conclusions or verification statuses.
- Keep proposed and approved decisions separate.

## Cross-model handover

Before finishing a meaningful task, update `docs/PROJECT_STATUS.md`, `docs/OPEN_DECISIONS.md` and `docs/WORK_LOG.md` when relevant. Include the current stage, completed work, unfinished work, decisions, blockers, changed files and next authorized task.

## Universal instruction source

Read root [AGENTS.md](../AGENTS.md) for cross-tool project governance and [ASSISENT.md](../ASSISENT.md) for the permanent advisor role. Use [PROJECT_EXECUTION_ROADMAP.md](../docs/PROJECT_EXECUTION_ROADMAP.md), [PROJECT_STATUS.md](../docs/PROJECT_STATUS.md), [OPEN_DECISIONS.md](../docs/OPEN_DECISIONS.md) and [WORK_LOG.md](../docs/WORK_LOG.md) to restore current project state.