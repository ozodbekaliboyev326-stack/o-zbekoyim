# OR-07 Step A — Research Data Storage Requirements and Platform-Type Analysis

**Document status:** DRAFT
**Decision status:** OR-07 remains `OWNER DECISION REQUIRED`
**Scope:** Stage 2 adult-only exploratory research data only
**Fieldwork status:** Not started; no participant data exists or has been collected
**Base commit:** `d439ebda597dbac441a802b83a77831b77fbeda7`
**Related documents:** [Owner Review Decision Sheet](STAGE_2_OWNER_REVIEW_DECISION_SHEET.md), [Data Handling Plan](RESEARCH_DATA_HANDLING_PLAN.md), [Primary Research Protocol](STAGE_2_PRIMARY_RESEARCH_PROTOCOL.md)

## 0. How to read this document

This is **Step A preparation only**. It defines requirements, compares platform types and prepares a conditional shortlist. It does **not** approve a platform, vendor, account, configuration or data collection.

Every statement carries one of these labels:

| Label | Meaning |
|---|---|
| `VERIFIED` | Checked against an existing approved repository document. A source is named. |
| `PROPOSED` | A draft requirement for owner review; not approved. |
| `RECOMMENDED` | This analysis's advice; not a decision. |
| `UNVERIFIED` | No evidence obtained; many platform capabilities are in this state. |
| `OWNER DECISION REQUIRED` | Only the project owner can decide. |

No vendor is named as a selection anywhere in this document. No provider capability is claimed without evidence.

## 1. Data classes

Five classes are analysed separately. They must not be merged into one store merely because a platform allows it. `VERIFIED` source: Data Handling Plan §2 and §3, Owner Review Decision Sheet OR-07–OR-11.

### 1.1 Coded research notes

- **May be stored:** participant code (`C-##`/`P-##`), cohort, date, broad role/domain, recently experienced situation, need, current alternatives, difficulty, general outcome, analysis code.
- **Must not be stored:** full name, date of birth, personal identification number, identity document, home address, password, authentication code, exact geolocation, third-party information, medical/legal/financial records, audio/video, automatic transcripts, screenshots, participant-uploaded files. `VERIFIED` (Data Handling Plan §2).
- **Who may need access:** approved interviewer/researcher; an analyst only if the owner approves a task-specific need. `PROPOSED` (OR-08 draft).
- **Separation:** separate permissioned area with its own retention/deletion rule. `PROPOSED`.
- **Retention, export, deletion, backup:** `OWNER DECISION REQUIRED` (OR-09/OR-10/OR-11). Export must be possible before collection; deletion must reach versions, exports, devices and backups where the platform supports it. `PROPOSED`.

### 1.2 OR-03 consent checklist

- **Approved fields (do not change, do not add identifiers):** participant code, 18+ eligibility (`yes`/`no`), Participant Information Sheet version, positive consent result, consent date. `VERIFIED` (OR-03, approved 2026-12-20).
- **Must not be stored:** name, signature, date of birth, phone, passport detail or any other direct identifier. `VERIFIED` (OR-03).
- **Creation rule:** only after affirmative oral consent; never when consent is declined. `VERIFIED` (OR-03).
- **Who may need access:** `OWNER DECISION REQUIRED` (OR-08). Analyst, contact monitor, general team and platform administrator are excluded by default. `PROPOSED`.
- **Separation:** a separate data class from notes and contact data. `VERIFIED` (OR-03 states it is separate and subject to OR-07–OR-11).
- **Retention, export, deletion, backup:** `OWNER DECISION REQUIRED`. Do not create a checklist until these controls are approved. `VERIFIED` (Protocol §5).

### 1.3 OR-06 recruitment and scheduling contact data

- **May be stored (only if necessary):** the minimum contact detail needed to arrange a time; collect nothing when scheduling does not require it. `PROPOSED` (Data Handling Plan §5).
- **Must not be stored:** notes content, consent checklist content, or any extra personal detail; never in the same store as notes by default. `PROPOSED`.
- **Who may need access:** an approved contact monitor; the interviewer only for scheduling or approved follow-up. `OWNER DECISION REQUIRED` (OR-05/OR-06).
- **Separation:** the contact channel is a separate platform from research storage unless the owner decides otherwise. `VERIFIED` as a requirement (OR-07 minimum requirements: "do not assume the contact channel and research storage are the same platform").
- **Retention, export, deletion, backup:** `OWNER DECISION REQUIRED`; short retention is proposed but no period is approved.

### 1.4 Aggregated research findings

- **May be stored:** themes linked to participant codes, contradictory evidence and limitations, with no person- or organization-identifying detail. `PROPOSED` (Data Handling Plan §2).
- **Must not be stored:** small-group or rare-role detail that could re-identify; anything not passing a disclosure-risk review. `PROPOSED`.
- **Who may need access:** approved analyst, project owner and a named reviewer for a specific task, only after disclosure-risk review. `PROPOSED`.
- **Separation:** keep coded extracts separate from disclosure-reviewed aggregates. `PROPOSED`.
- **Retention, export, deletion, backup:** `OWNER DECISION REQUIRED` (OR-09/OR-10/OR-11). Sharing outside the repository requires owner consent. `PROPOSED`.

### 1.5 Backup copies

- **May be stored:** only copies of the classes an approved backup scope includes. Avoid copying unnecessary contact or consent data. `PROPOSED` (OR-11 control review).
- **Must not be stored:** copies broader in access than the source class. `PROPOSED`.
- **Who may need access:** system administrator for technical operations without content access; restore authority `OWNER DECISION REQUIRED`.
- **Separation:** backup access must not exceed the source data class's access. `PROPOSED`.
- **Retention, export, deletion, backup:** `OWNER DECISION REQUIRED`. Backup expiry must fit the OR-09 schedule; deletion of the primary file does not prove deletion from backups. `PROPOSED`.

## 2. Minimum storage and security requirements

Each requirement states why it is needed, the minimum acceptance criterion and the evidence that would verify it. All are `PROPOSED` requirements; none is an approved configuration and none has been verified against a real platform.

| # | Requirement | Why needed | Minimum acceptance criterion | How it can be verified |
|---|---|---|---|---|
| R1 | Encryption in transit | Prevent interception | TLS for every transfer path; no plaintext transfer | Inspect settings and transfer documentation; controlled synthetic transfer test |
| R2 | Encryption at rest | Limit exposure of stolen copies | Encryption on all storage and backup media, with key custody identified | Tenant/device settings; provider documentation; key administrator identified |
| R3 | Strong authentication and MFA | Prevent account takeover | Named accounts only, no shared accounts, MFA enforced where available | Account list, MFA policy screenshot, login log |
| R4 | Least-privilege access and revocation | Limit who sees what | Per-data-class permissions; access removed promptly when a role ends | Permission matrix, revocation procedure, access log |
| R5 | Administrator/provider access limits | Admins should not read content by default | Content access for admins only by approved, time-limited, logged exception | Role definitions, break-glass procedure, logs |
| R6 | Audit logging | Detect and investigate access | Logs for sign-in, access, export, delete, restore and admin actions; named reviewer; retention set; no research content in logs | Log configuration, sample log, review record |
| R7 | Export capability | Portability and analysis | Usable export before any note is created | Synthetic export test |
| R8 | Deletion capability | Honour withdrawal and retention | Deletion reaches primary files, versions, exports, trash, devices and backups where the platform supports it; limits recorded honestly | Synthetic deletion test across every copy |
| R9 | Backup and restore | Recover from loss if backup is chosen | Documented restore runbook, isolated restore, authorization, post-restore re-check against deletion register | Synthetic restore test; or documented `not applicable` if no backup |
| R10 | Data location disclosure | Legal and transfer review | Primary, processing, support and backup locations documented, not inferred from product name or billing region | Provider documentation, contract, configuration evidence |
| R11 | Subprocessor inventory | Third-party risk | Subprocessors listed and their access described | Provider subprocessor list, terms, verification date |
| R12 | Data-class separation | Minimize exposure | Separate permissioned areas for notes, consent checklist and contact data | Configuration evidence, permission matrix |

`UNVERIFIED`: none of R1–R12 has been checked against an actual candidate platform.

## 3. Platform-type comparison

This compares **types**, not vendors. `UNVERIFIED` marks claims that would need provider evidence.

| Criterion | Organization-managed cloud | Encrypted local / organization-managed | Other managed platform | Defer selection |
|---|---|---|---|---|
| Primary/processing/support/backup locations | `UNVERIFIED` until tenant and region are documented | Physically knowable; all backups must be included | `UNVERIFIED` until terms are reviewed | No location claimed |
| Encryption at rest / in transit | `UNVERIFIED`; not assumed from "managed" | `PROPOSED`: verifiable on devices; key handling is the main risk | `UNVERIFIED` | No capability claimed |
| MFA / least privilege | `UNVERIFIED` configuration | MFA depends on the device/account model | `UNVERIFIED` | Not applicable now |
| Audit logs | `UNVERIFIED` | Limited; access/export logs may be weak | `UNVERIFIED` | None |
| Backup / restore | `UNVERIFIED`; deletion propagation must be checked | Manual, testable, but human error is the main risk | `UNVERIFIED` | No backup active |
| Export / deletion | `UNVERIFIED` | Direct but must include removable media | `UNVERIFIED` | Nothing to delete |
| Providers / subprocessors | `UNVERIFIED`; provider support access is a real risk | Fewer third parties; physical risk replaces them | `UNVERIFIED` | None |
| Cost / operational complexity | Subscription + admin work | Device procurement, patching, revocation, backups | Depends on the platform | Lowest now, delays preparation |
| Uzbek privacy/legal questions | Same for all types: data location, transfers, terms, retention, incident duties | Same, plus physical location | Same | Review still needed later |

`RECOMMENDED`: no type can be preferred until provider evidence and local review exist. Organization-managed cloud is only preferable if its controls and locations can be verified (matches OR-07's existing conditional recommendation).

## 4. Conditional shortlist and limits

1. **Organization-managed cloud storage** — keep on the shortlist only if tenant, region, encryption, MFA, logs, deletion reach and subprocessor list can be evidenced. `UNVERIFIED`.
2. **Encrypted local or organization-managed storage** — keep if accountable local administration, backup and access revocation can be sustained. `UNVERIFIED`.
3. **Other managed platform** — keep if a full configuration and terms review is completed. `UNVERIFIED`.
4. **Defer platform selection** (meanings A/B/C as defined in the Owner Review Decision Sheet) — always valid; does not authorize data collection. `VERIFIED` (decision sheet OR-07).

**Shortlist limits:** no candidate has been evaluated; no provider was investigated in this task; all capability claims are `UNVERIFIED`; the shortlist is type-level only.

## 5. Evidence needed from providers/subprocessors

For any candidate: data-location statement (primary, processing, support, backup); subprocessor list with purposes; encryption and key-custody description; MFA and admin-access model; audit-log scope and retention; export and deletion behaviour including versions, trash and backups; restore behaviour; incident-notification terms; retention defaults; support-access policy; contract terms on data use and transfer. Record source link, verification date and uncertainty for each. `UNVERIFIED` until collected.

## 6. Questions for qualified local privacy/legal review

1. Which Uzbek personal-data rules apply to coded research notes and the minimal consent checklist?
2. What conditions apply to storing or transferring data outside Uzbekistan, and do they differ for each data class?
3. Is the approved oral-consent process and the five-field checklist sufficient for this storage, or is a written record required?
4. What obligations fall on the cloud provider and its subprocessors, and what must the project contractually require?
5. Are there notification duties on a storage incident, and to whom?
6. What retention limits or legal holds may override the owner's chosen schedule?

No legal conclusion is offered here; these questions need a qualified local specialist. `OWNER DECISION REQUIRED` as to when that review happens.

## 7. Conditions for OR-07 Step B

- Step A complete and reviewed (this document is a draft input). `PROPOSED`
- OR-08–OR-11 policy-level requirements approved, or applicability/exceptions documented by the owner. `OWNER DECISION REQUIRED`
- A candidate platform with verifiable evidence against R1–R12. `UNVERIFIED`
- Administration and data-custody responsibilities named. `OWNER DECISION REQUIRED`
- Qualified local privacy/legal review findings available. `OWNER DECISION REQUIRED`
- Explicit owner approval of the specific platform and configuration before any use. `OWNER DECISION REQUIRED`
- Research storage kept separate from production hosting (DEC-008) and research backups from production backup targets (DEC-025). `VERIFIED` as a boundary requirement.

## 8. What this document does not do

It does not approve a platform, vendor or account; does not authorize configuration or data collection; does not create or store participant data; does not begin recruitment, contact, interviews or fieldwork; does not approve OR-08–OR-11; does not change DEC-008, DEC-024 or DEC-025; and does not merge research incident response with production incident response.