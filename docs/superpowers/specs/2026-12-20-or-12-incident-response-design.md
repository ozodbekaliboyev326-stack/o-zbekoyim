# OR-12 Incident Response Documentation Design

**Status:** DRAFT — pending project-owner review

## Intent

Document a proposed, research-only incident response approach for Stage 2 without approving an incident policy, assigning people or channels, or authorizing recruitment or fieldwork.

## Goals

- Analyze the seven requested incident types with response, containment, escalation, evidence, participant-notification, recovery and restart considerations.
- Separate researcher/interviewer, incident lead, data custodian, storage administrator and project-owner responsibilities.
- Compare the four incident-lead arrangements and leave selection, alternates, contact route and qualified reviewers to the project owner.
- Align the owner review sheet, data-handling plan, protocol and participant-facing drafts.
- Preserve all Stage 2, Stage 3, coding, OR and DEC gates; distinguish research response from production incident response.

## Non-goals and constraints

- Do not assign a person, role-holder, account, provider or contact channel.
- Do not establish legal notification duties, deadlines or a complete-deletion guarantee.
- Do not create real incident or participant data, begin recruitment, contact participants or conduct fieldwork.
- Do not change OR-05–OR-11 or DEC-024/025 decision statuses, or edit `OPEN_DECISIONS.md`.

## Approaches considered

1. **Expand only the owner review sheet:** smallest diff, but leaves the operational plan and protocol too generic for the proposed response.
2. **Align the decision sheet, data-handling plan and protocol, with minimal participant-facing clarifications:** selected because it keeps the analysis, proposed workflow, interviewer duties and disclosures consistent while preserving owner authority.
3. **Create a standalone incident policy:** rejected for this pre-development review because it risks presenting an unapproved operational policy and adds a separate governance artifact beyond the existing research-document set.

## Proposed documentation changes

- Add a scenario matrix for data/device loss, unauthorized access/disclosure, wrong-recipient delivery, accidental sensitive-data collection, backup/restore error, failed withdrawal/deletion, and provider incident.
- Define proposed containment, pause/stop criteria, confidential escalation, evidence recording, qualified review, participant-notification decision and restart gates; mark accountable people, route and authority `OWNER DECISION REQUIRED`.
- Clarify role boundaries and compare project-owner lead, trained privacy/security lead, organizational response channel and qualified external support without appointing any.
- Align the Data Handling Plan and Protocol to make clear that suspected incidents may require pausing collection/sharing, preserving evidence without unnecessary copies, and no restart before documented review and owner authorization.
- Make only necessary PIS/Invitation changes; do not imply a notification promise, legal timeline, approved contact route or fieldwork authorization.
- Update status, roadmap and work log to record OR-12 analysis and the current verified HEAD while retaining Stage 2 `IN_PROGRESS`, Stage 3 `NOT_STARTED` and coding unauthorized.

## Verification

Review the changed documents against OR-05–OR-11 and DEC-024/025, check that no role or contact is assigned and no legal deadline is stated, run `git diff --check`, and inspect the final diff and stage gates. Commit only the reviewed task files to the designated PR branch. Do not merge the PR without separate project-owner authorization.
