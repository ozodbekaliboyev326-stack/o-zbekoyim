# Stage 2 Research Readiness Design

**Status:** DRAFT — pending project-owner review

## Intent

Prepare a bounded, documentation-only plan for completing Stage 2 (Market and Competitor Research) readiness: finalizing the owner-decision review pack, confirming pre-fieldwork gates, and defining the evidence thresholds that must be met before any primary research or MVP-definition work begins. No recruitment, participant contact, data collection, coding or infrastructure is authorized by this design.

## Goals

- Turn the existing Stage 2 research pack (protocol, participant information sheet, recruitment invitations, data-handling plan, traceability matrix, evidence audit, owner-review decision sheet) into a reviewable, decision-ready set.
- Make explicit which of the 12 owner decisions (OR-01…OR-12) must be resolved, deferred or accepted-as-proposed before recruitment, and in what order.
- Define the pre-fieldwork gate checklist that must pass before any participant is contacted.
- Define the evidence thresholds that must be met before Stage 3 (MVP Definition) may start, without selecting an MVP category, market or transaction scope.
- Preserve all Stage 2/Stage 3, OR and DEC gates; keep research incident response separate from production incident response.

## Non-goals and constraints

- Do not select an MVP category, launch market, transaction scope, monetization model or KPI target.
- Do not authorize recruitment, participant contact, interviews, fieldwork or data collection.
- Do not create Django projects/apps, models, migrations, APIs, frontend code, dependencies or infrastructure.
- Do not change OR-01…OR-12 or DEC-001…DEC-027 statuses; record only owner decisions once made.
- Do not assign a person, role-holder, account, provider or contact channel; leave all as `OWNER DECISION REQUIRED`.
- Do not establish legal notification duties, deadlines or complete-deletion guarantees.
- Do not edit `OPEN_DECISIONS.md` except to record an approved decision with date and ADR.

## Approaches considered

1. **Narrow — plan only OR-11/OR-12 resolution:** smallest diff, but leaves consent, contact, storage, access, retention and withdrawal decisions unsequenced and risks ad-hoc review.
2. **Stage 2 readiness as one plan (selected):** sequences all 12 owner decisions, defines the pre-fieldwork gate and evidence thresholds, and keeps Stage 3 explicitly gated. Reviewable size, matches the roadmap's next authorized task.
3. **Full Phase I plan (Stages 2–10):** rejected as too large and speculative; would produce a transcript rather than a plan and would require evidence that does not yet exist.

## Proposed documentation changes

- Add a Stage 2 owner-decision sequencing and dependency map (which decisions gate which, and the minimum review order).
- Add a pre-fieldwork gate checklist consolidating protocol §13, data-handling plan controls and OR-12 incident readiness, with `OWNER DECISION REQUIRED` fields left blank.
- Add an evidence-threshold note for Stage 3 entry: minimum number and diversity of consumer/provider interviews, validated competitor findings, and approved MVP decision criteria — without choosing the MVP.
- Refresh governance handover files (`PROJECT_STATUS.md`, `PROJECT_EXECUTION_ROADMAP.md`, `WORK_LOG.md`) only after the plan is executed and verified, preserving Stage 2 `IN_PROGRESS`, Stage 3 `NOT_STARTED` and coding unauthorized.

## Verification

- Confirm no decision status, stage gate, coding authorization or legal claim changed.
- Confirm no person/channel/provider/legal deadline is assigned.
- Run `git diff --check`; inspect the complete diff and changed-file list.
- Keep research incident response separate from production response.

## Next step

If approved, invoke `superpowers:writing-plans` to produce `docs/superpowers/plans/2026-12-20-stage-2-research-readiness.md`.