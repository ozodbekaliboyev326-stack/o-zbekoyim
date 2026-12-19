# Security, Privacy, Safety and Verification Requirements

## Security requirements

The platform must implement:

- Secure authentication and server-managed session/device controls.
- Granular authorization at API and business-rule layers.
- Organization, branch and independent-profile scoped access.
- Input and output validation.
- CSRF, XSS, injection and upload protections.
- Rate limiting for login, OTP, public submissions and sensitive actions.
- Private object storage and signed access for verification documents.
- Audit logs for permissions, verification, moderation and financial actions.
- Secret management outside source code.
- Dependency and infrastructure vulnerability management.
- Monitoring, alerting, backups and disaster recovery.
- Incident response and responsible disclosure procedures.

Database authorization is not a substitute for server-side authorization, but sensitive operations should use database constraints and least-privilege service accounts.

## Privacy requirements

- Minimize collection and retain only necessary personal data.
- Present clear language and purpose at consent points.
- Store separate consent records and withdrawal status.
- Restrict private contacts and identity documents.
- Provide public-profile and communication privacy controls.
- Never expose health, family, minor or identity records through public APIs.
- Define retention, deletion and de-identification policies.
- Log access to highly sensitive records.
- Ensure organization staff receive only data required for their role.

## Minors

Additional controls are required for users under 18:

- Age-appropriate registration flows.
- Restrictions on age-sensitive commercial transactions.
- Parental or guardian consent where legally required.
- Safeguarding against inappropriate commercial solicitation.
- Restricted private communication.
- Stronger content, profile and moderation protections.

The exact age threshold, consent authority and legal mechanism must be confirmed by qualified Uzbek legal professionals.

## Verification model

Verification states must be explicit and non-ambiguous:

| Status | Meaning |
|---|---|
| Account verified | Identity or phone verification only |
| Business verified | Business identity documents checked |
| Professional qualification verified | Submitted qualification evidence reviewed |
| License verified | Applicable professional license checked |
| Transaction verified | Platform observed a qualifying completed transaction |

A verified phone number must not imply professional qualification. A verified organization must not imply guaranteed quality or legal compliance.

Verification records should include:

- Request and status history.
- Reviewer and decision timestamp.
- Evidence category.
- Expiration or review date.
- Rejection reason.
- Restricted document references.
- Category-specific compliance requirements.

## Review integrity

- Prefer reviews linked to eligible and completed transactions or participation.
- Prevent anonymous bribery or marketplace-purchased positive ratings.
- Clearly distinguish sponsored listings.
- Permit reporting, moderation and provider responses.
- Detect duplicate, coordinated and fraudulent review patterns.
- Preserve review history and moderation decisions.

## Regulated domains

Healthcare, legal and financial services require:

- Applicable license and qualification verification.
- Clear general-information disclaimers.
- No unqualified diagnosis or automated professional advice.
- Restricted health data handling.
- Clear distinction between education, consultation and emergency care.
- Legal review before launch.

Education certificate claims must be authorized and certificates must be verifiable.

## Community safety

Policies and enforcement must cover:

- Harassment and hate.
- Fraud and spam.
- Inappropriate health claims.
- Exploitation.
- Unwanted solicitation.
- Unsafe contact with minors.
- Private or restricted content access.
- Reporting, temporary restriction and appeal workflows.
