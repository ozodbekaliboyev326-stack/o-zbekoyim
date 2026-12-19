# User Roles, Permission Matrix and Major Journeys

## Identity model

The platform uses one account for a person and supports many roles through assignments. A user may have independent professional profiles and organization memberships. Authorization is evaluated against:

1. Account identity.
2. Global role assignments.
3. Organization membership.
4. Membership role and permissions.
5. Resource ownership or scope.
6. Verification state where relevant.

The master context explicitly rejects a single `users.role` field as the complete authorization design.

## Role summary

| Role type | Example users | Primary scope |
|---|---|---|
| Individual/customer | Consumer, student, applicant | Personal account and eligible public actions |
| Independent professional | Doctor, tutor, consultant, freelancer | Own profile, services and assigned clients |
| Business owner/manager | Retailer, salon, clinic, school | Organization resources and team permissions |
| Education provider/course creator | Training center or instructor | Courses, students and certificates |
| Event organizer | Conference or seminar organizer | Events, tickets and attendance |
| Employer/recruiter | Company or agency | Vacancies and applications |
| Platform staff | Administrator, moderator, support, compliance | Administrative and case-management scope |

## Permission matrix

`C` create; `R` read; `U` update; `D` deactivate/archive; `Own` own resource; `Org` organization scope; `Admin` platform scope.

| Capability | Individual | Independent professional | Organization manager | Education provider | Event organizer | Employer | Platform staff |
|---|---|---|---|---|---|---|---|
| Public search/listing view | R | R | R | R | R | R | R |
| Personal profile | C/R/U | C/R/U | C/R/U | C/R/U | C/R/U | C/R/U | C/R/U |
| Independent profile | None | C/R/U/Own | Optional | Optional | Optional | Optional | R/Admin |
| Organization | R public | R public | C/R/U/Org | C/R/U/Org | C/R/U/Org | C/R/U/Org | R/Admin |
| Team members | None | None | C/R/U/D/Org | C/R/U/D/Org | C/R/U/D/Org | C/R/U/D/Org | R/Admin |
| Product catalog | R | Optional | C/R/U/D/Org | None | None | None | R/Moderate |
| Service catalog | R | C/R/U/D/Own | C/R/U/D/Org | Optional | Optional | Optional | R/Moderate |
| Booking | C/R/U/Own | R/U/Own | R/U/Org | R/U/Org where applicable | R/U/Org where applicable | None | R/Admin |
| Orders/payments | C/R/Own | R/Own | C/R/U/Org | C/R/U/Org | C/R/U/Org | None | R/Investigate |
| Courses | C/R/Enroll | Optional | Optional | C/R/U/D/Org | Optional | Optional | R/Moderate |
| Lessons/results | R/Enroll | R assigned | R/Org | C/R/U/Org | Optional | None | R/Support |
| Events/tickets | C/R/Own | R/Own | R/Org | R/Org | C/R/U/D/Org | R/Org | R/Admin |
| Vacancies/applications | C/R/Own application | R/Own | R/Org | R/Org | R/Org | C/R/U/Org | R/Moderate |
| Community | C/R/U/Own | C/R/U/Own | C/R/U/Org | C/R/U/Own | C/R/U/Own | C/R/U/Own | Moderate/Admin |
| Verification submission | C/R/Own | C/R/Own | C/R/Org | C/R/Org | C/R/Org | C/R/Org | R/Decide |
| Moderation/support | Report | Report | Report/respond | Report/respond | Report/respond | Report/respond | C/R/U/D |

## Major user journeys

### Individual: discover and purchase

1. Search or browse a category.
2. Compare listing, seller, price and terms.
3. Add valid variant/quantity to cart.
4. Confirm delivery address and method.
5. Select approved payment or direct-payment model.
6. Place order.
7. Track status.
8. Receive goods.
9. Return/refund if applicable.
10. Submit transaction-linked review.

### Individual: book a service

1. Discover a provider.
2. Review qualifications, prices and policies.
3. Choose service and available slot.
4. Submit or confirm booking.
5. Pay deposit/full amount when required.
6. Receive confirmation or cancellation.
7. Attend service.
8. Confirm completion.
9. Submit eligible review.

### Independent professional

1. Activate or complete an independent professional profile.
2. Submit relevant qualification or identity verification.
3. Create service/consultation listings.
4. Set availability and pricing.
5. Receive and manage requests.
6. Communicate within permitted channels.
7. Complete and record the service.
8. Respond to verified reviews.
9. Review earnings and profile analytics.

### Organization manager

1. Create an organization and primary profile.
2. Verify organization data.
3. Add branches and team members.
4. Assign organization-scoped roles.
5. Publish domain-appropriate catalog items.
6. Configure inventory, availability or courses.
7. Operate customer/booking/order workflows.
8. Use analytics and promotions.
9. Monitor compliance and audit issues.

### Education provider

1. Create education organization profile.
2. Submit relevant accreditation or verification evidence.
3. Publish a course and curriculum.
4. Assign instructors and schedules.
5. Accept enrollments and payments.
6. Publish lessons and assessments.
7. Track progress and attendance.
8. Issue authorized certificates.
9. Record certificate verification and completion metrics.

### Event organizer

1. Create organizer profile.
2. Publish event, sessions and ticket types.
3. Set capacity and refund policy.
4. Accept registrations and payments.
5. Notify participants.
6. Validate tickets or attendance.
7. Complete event and process refunds/cancellations.
8. Collect feedback and publish verified outcomes.

### Employer/recruiter

1. Verify employer identity.
2. Publish vacancy with transparent requirements and salary.
3. Receive applications.
4. Track application statuses.
5. Schedule interviews.
6. Record employment decision.
7. Protect candidate documents and reporting.

### Minor or safeguarded user

1. Register with age-appropriate controls.
2. Restrict age-sensitive transactions.
3. Obtain or reflect required consent where applicable.
4. Limit direct commercial solicitation and private contact.
5. Route sensitive interactions through moderation and safeguarding controls.

The exact age thresholds, consent mechanism and parental verification process are open legal/product decisions.
