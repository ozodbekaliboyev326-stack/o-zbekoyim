# Stage 2 Research Readiness Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make Stage 2 research decision-ready by sequencing the 12 owner decisions, consolidating the pre-fieldwork gate, and defining the evidence thresholds for Stage 3 entry — without selecting an MVP, authorizing fieldwork, or writing code.

**Architecture:** Documentation-only changes to the existing research pack and governance handover files. Decision sequencing and the pre-fieldwork gate live in the owner-review decision sheet; Stage 3 entry thresholds live in the MVP/readiness doc; governance refresh happens last, after verification. All accountable roles, channels, providers and legal duties remain `OWNER DECISION REQUIRED`.

**Tech Stack:** Markdown documentation; Git diff and `git diff --check`.

**Spec:** [Stage 2 Research Readiness Design](../specs/2026-12-20-stage-2-research-readiness-design.md)

## Global Constraints

- Preserve Stage 2 `IN_PROGRESS`, Stage 3 `NOT_STARTED`, coding unauthorized.
- Do not change OR-01…OR-12 or DEC-001…DEC-027 statuses; record only owner decisions once made.
- Do not assign a person, role-holder, account, provider or contact channel.
- Do not establish legal notification duties, deadlines or a complete-deletion guarantee.
- Do not authorize recruitment, participant contact, interviews, fieldwork or data collection.
- Do not create Django projects/apps, models, migrations, APIs, frontend code, dependencies or infrastructure.
- Do not edit `OPEN_DECISIONS.md` except to record an approved decision with date and ADR.
- Keep research incident response separate from production incident response.

## Review Focus

- Decision ordering: consent/contact/storage/access/retention must be reviewable before recruitment; OR-12 incident readiness must be reviewable before fieldwork.
- Pre-fieldwork gate: no participant may be contacted until every gate item is `APPROVED` or explicitly deferred with a documented risk.
- Evidence thresholds: Stage 3 may not start on desk research alone; minimum consumer/provider interview counts and diversity must be stated.
- Governance integrity: stage gates, decision statuses and coding authorization must remain unchanged through all edits.
- Cross-document consistency: terminology for pause/stop, escalation, restart and notification must match across the decision sheet, data-handling plan and protocol.

---

### Task 1: Add owner-decision sequencing and dependency map

**Files:**
- Modify: `docs/research/STAGE_2_OWNER_REVIEW_DECISION_SHEET.md`

**Interfaces:**
- Consumes: Existing OR-01…OR-12 sections and DEC-024/025 references.
- Produces: A single "Decision sequencing and dependencies" section inserted after "How to use this sheet", listing each OR in review order with its gating dependencies and the minimum approval needed to proceed.

- [ ] **Step 1: Insert a "Decision sequencing and dependencies" section** after `## How to use this sheet`, with a table: OR ID | Review order | Gates (which OR/DEC it depends on) | Minimum to proceed (APPROVED or explicitly DEFERRED with risk) | Blocks.
- [ ] **Step 2: Populate the table** in this order: OR-01 (protocol), OR-02 (PIS), OR-03 (consent), OR-04 (invitations), OR-05 (interviewer/researcher), OR-06 (contact channel), OR-07 (storage platform), OR-08 (access), OR-09 (retention), OR-10 (withdrawal/deletion), OR-11 (backup/security), OR-12 (incident response). Mark OR-07→OR-08→OR-09→OR-10→OR-11→OR-12 as a dependent chain; mark OR-01→OR-02→OR-03→OR-04 as the participant-facing chain.
- [ ] **Step 3: Add a one-line rule:** "No recruitment or participant contact may begin until OR-01…OR-04 are APPROVED and OR-05…OR-12 are either APPROVED or explicitly DEFERRED with a documented risk and owner sign-off."
- [ ] **Step 4: Verify** the inserted section does not change any OR/DEC status or approval record.

### Task 2: Consolidate the pre-fieldwork gate checklist

**Files:**
- Modify: `docs/research/STAGE_2_PRIMARY_RESEARCH_PROTOCOL.md` (§13 checklist area)
- Modify: `docs/research/RESEARCH_DATA_HANDLING_PLAN.md`

**Interfaces:**
- Consumes: Protocol §13 checklist, data-handling plan controls, OR-12 incident readiness.
- Produces: A single consolidated gate checklist referenced by both documents, with each item marked `APPROVED / DEFERRED-with-risk / NOT_STARTED` and an `OWNER DECISION REQUIRED` field where applicable.

- [ ] **Step 1: Add a "Consolidated pre-fieldwork gate" subsection** to the Protocol's §13 area listing: protocol approved (OR-01), PIS approved (OR-02), consent process approved (OR-03), invitations approved (OR-04), interviewer appointed (OR-05), contact channel approved (OR-06), storage platform selected (OR-07), access boundaries set (OR-08), retention periods set (OR-09), withdrawal/deletion defined (OR-10), backup/security approved (OR-11), incident response assigned (OR-12), qualified review completed where required.
- [ ] **Step 2: Add a cross-reference** in `RESEARCH_DATA_HANDLING_PLAN.md` pointing to the consolidated gate and stating that no data may be collected until every item is `APPROVED` or explicitly deferred with documented risk.
- [ ] **Step 3: Ensure no new role/channel/provider/legal deadline is assigned**; all accountable fields remain `OWNER DECISION REQUIRED`.
- [ ] **Step 4: Verify** both documents still agree on pause/stop, escalation, restart and notification terminology.

### Task 3: Define Stage 3 entry evidence thresholds

**Files:**
- Modify: `docs/roadmap/MVP_AND_READINESS.md`

**Interfaces:**
- Consumes: Master context §20 (phased roadmap) and §21 (KPIs); roadmap Stage 3 gate.
- Produces: A "Stage 3 entry evidence thresholds" section stating the minimum evidence required before MVP definition, without selecting an MVP.

- [ ] **Step 1: Add a "Stage 3 entry evidence thresholds" section** stating minimums: at least a defined number of consumer interviews and provider interviews (counts left as `OWNER DECISION REQUIRED`), validated competitor workflow findings, documented persona/JTBD evidence, and approved decision criteria for MVP category/market/transaction scope.
- [ ] **Step 2: State explicitly** that desk research alone does not satisfy the threshold and that DEC-001/002/003 remain `PROPOSED` until owner approval after evidence.
- [ ] **Step 3: Cross-reference** `OPEN_DECISIONS.md` (DEC-001/002/003) without editing it.
- [ ] **Step 4: Verify** no MVP category, market or transaction scope is selected.

### Task 4: Governance handover refresh

**Files:**
- Modify: `docs/PROJECT_STATUS.md`
- Modify: `docs/PROJECT_EXECUTION_ROADMAP.md`
- Modify: `docs/WORK_LOG.md`

**Interfaces:**
- Consumes: Verified outcomes of Tasks 1–3 and the current verified HEAD.
- Produces: Accurate handover recording the Stage 2 readiness work, unchanged stage and decision gates.

- [ ] **Step 1: Update `PROJECT_STATUS.md`** in-progress/completed sections to record the Stage 2 readiness work (decision sequencing, pre-fieldwork gate, Stage 3 thresholds) and current verified HEAD; preserve Stage 2 `IN_PROGRESS`, Stage 3 `NOT_STARTED`, coding unauthorized.
- [ ] **Step 2: Update `PROJECT_EXECUTION_ROADMAP.md`** "Next authorized task" to reflect the sequenced owner-decision review and pre-fieldwork gate; keep stage statuses unchanged.
- [ ] **Step 3: Append a `WORK_LOG.md` entry** for this Stage 2 readiness work, preserving all historical entries, recording changed files, decisions, blockers and next task.
- [ ] **Step 4: Verify** no stage status, decision status or coding authorization changed.

### Task 5: Verification

**Files:**
- No file changes (verification only).

- [ ] **Step 1: Run `git diff --check`** on the working tree; expect exit 0 (line-ending warnings acceptable).
- [ ] **Step 2: Inspect the complete diff and changed-file list**; confirm only the intended files changed.
- [ ] **Step 3: Cross-document consistency review:** decision sequencing, pre-fieldwork gate and Stage 3 thresholds agree across the decision sheet, protocol, data-handling plan, MVP/readiness doc and governance files.
- [ ] **Step 4: Confirm** no person/channel/provider/legal deadline assigned, no recruitment/fieldwork authorized, no coding authorized, Stage 2 `IN_PROGRESS`, Stage 3 `NOT_STARTED`.
- [ ] **Step 5: Commit** only the reviewed files to the task branch; do not push or merge without owner authorization.