# Identity and Authorization Review

## Identity model

The approved direction is one human identity with multiple role assignments and organization memberships. It must not use `users.role` as the sole authorization mechanism.

## Recommended policy entities

- `users`
- `user_profiles`
- `user_contacts`
- `user_addresses`
- `user_consents`
- `user_sessions`
- `user_devices`
- `roles`
- `permissions`
- `role_permissions`
- `user_role_assignments`
- `organizations`
- `organization_memberships`
- `organization_invitations`
- `teams`
- `team_memberships`
- `branches`
- `branch_memberships`
- `professional_profiles`
- `business_profiles`
- `provider_profiles`
- `scope_permissions`
- `authorization_audit_logs`

## Scope model

Every permission should include an access scope:

```text
Global
Organization
Branch
Independent profile
Owned resource
Category
Verification case
```

The permission decision should evaluate:

1. Authenticated identity.
2. Session/device status.
3. Resource owner.
4. Organization membership.
5. Branch/team membership.
6. Assigned role and permissions.
7. Verification state.
8. Account status and suspension state.
9. Content or transaction policy.

## Permission matrix principles

| Permission action | Required scope |
|---|---|
| Browse public listings | Public |
| Submit personal account update | User-owned |
| Manage independent profile | Independent-profile owned |
| Manage organization profile | Organization scoped |
| Manage branch services | Branch scoped |
| Publish and moderate listings | Organization or category scope |
| Review verification evidence | Verification/admin scope |
| Moderate community | Community or platform scope |
| Reconcile payments | Financial operations scope |
| View personal candidate documents | Employer/application scope and retention rules |

## Authorization rules

- Every mutation must perform server-side authorization.
- UI visibility is not authorization.
- Authorization checks must include organization and branch identifiers.
- Cross-organization access must be denied even if the user has a valid role.
- Resource ownership must be verified rather than inferred from body fields.
- Organization membership alone must not grant financial, verification or community moderation rights.
- Staff permissions must be separate by function and category.
- Verification status must enable capabilities only when the exact status and scope support the action.
- Revoked role and membership permissions must take effect immediately.
- Sensitive document access must require a purpose and be auditable.

## Verification-dependent capabilities

Verification must not be a generic boolean. Each capability should check the exact status:

- Account verified: may support lower-risk account operations.
- Business verified: may publish a verified business identity claim.
- Qualification verified: may present a qualification claim in allowed categories.
- License verified: may offer regulated services in allowed jurisdictions.
- Transaction verified: may receive a review eligibility badge.

## Role lifecycle

Role assignments need:

- Assigned by.
- Approved at.
- Valid from.
- Expires at.
- Revoked at.
- Revocation reason.
- Last-used and review timestamps.

Organization memberships need equivalent status history, especially pending, active, suspended and removed states.

## Recommended authorization implementation

Use a centralized policy service or middleware that produces:

- Allowed.
- Denied.
- Reauthentication required.
- Verification required.
- Organization scope required.
- Audit reason.

Do not embed long permission lists in React components or API route files. The UI may read capabilities, but the server remains authoritative.
