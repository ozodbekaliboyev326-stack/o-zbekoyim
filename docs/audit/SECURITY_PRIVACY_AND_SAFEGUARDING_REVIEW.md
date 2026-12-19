# Security, Privacy and Safeguarding Review

## Security gaps

1. **Authentication:** OTP delivery, account recovery and session revocation policies are undefined.
2. **Rate limiting:** no thresholds or lockout policy are approved.
3. **Sensitive storage:** verification and health evidence require private storage and signed access.
4. **Auditability:** sensitive action logs need retention and access controls.
5. **Incident response:** no on-call, evidence-preservation or breach-notification procedure exists.
6. **Supply-chain security:** dependency, secret and container policies are not defined.
7. **Payment security:** card data must remain with providers; provider event integrity needs signature verification.
8. **File security:** upload type, size, malware and media-processing policy is not defined.
9. **Backup:** restore testing and RPO/RTO targets are open.
10. **Observability:** security, abuse and integration metrics are not specified.

## Authentication recommendations

- Phone/OTP remains a candidate, not an approved implementation.
- OTP codes should be short-lived, single-purpose, throttled and monitored.
- Account recovery must prove continued control of the account.
- Sessions should support device display, expiration and remote revocation.
- Password support should be deferred unless product or recovery requirements justify it.
- Reauthentication should be required for role, payment and document changes.

## Privacy requirements

The system must classify data before collection:

| Class | Examples | Required controls |
|---|---|---|
| Public | Display name, public provider profile | Consent and moderation |
| Personal | Email, phone, address | Least access and encryption |
| Sensitive | Identity/verification documents | Private storage and purpose logging |
| Health | Medical or wellbeing records | Strongest restriction and legal basis |
| Minor | Age and safeguarding records | Restricted access and consent |
| Financial | Payment, payout and refund records | PCI/provider controls and reconciliation |

Privacy controls need:

- Data inventory and ownership.
- Purpose and legal basis.
- Retention period.
- Deletion/anonymization process.
- Cross-organization access rules.
- Consent withdrawal behavior.
- Data export and support workflow.

## Minor safeguarding

The following requirements are explicit product principles, but exact legal implementation is open:

- Age-appropriate registration.
- Restrictions on age-sensitive transactions.
- Parent or guardian consent where required.
- No unsafe direct commercial solicitation.
- Restricted private communication.
- Strong community and reporting controls.
- Retention minimization for minor records.
- Staff access restrictions and escalation.

Do not implement broad private messaging or transaction flows for minors until the legal review and safeguarding design are approved.

## Verification security

- Store evidence outside public object buckets.
- Restrict evidence access to named verification roles.
- Sign or restrict temporary URLs.
- Record document access in audit logs.
- Separate identity verification from professional qualification and licensing.
- Expire and re-review category-specific credentials.
- Provide appeal and document removal processes.

## Moderation and fraud

Moderation must cover:

- Harassment and hate.
- Fraud and spam.
- Misleading health claims.
- Exploitation.
- Unwanted solicitation.
- Unsafe contact with minors.
- Coordinated review manipulation.
- Misleading sponsored content.

## Legal questions for qualified Uzbek professionals

1. Is phone/OTP identity verification sufficient for each account type?
2. What age-based consent and parental rules apply?
3. Which professional and healthcare providers require licensing evidence?
4. What legal basis and retention apply to health, identity and child data?
5. What e-commerce, consumer, refund and electronic-signature duties apply?
6. What payment, tax and payout obligations apply to commissions?
7. What advertising and sponsored-content disclosures are required?
8. Which employment and candidate-data rules apply?
9. What certificate and educational-accreditation claims are regulated?
10. What breach notification and data-subject request duties apply?

No legal conclusion is made in this audit.
