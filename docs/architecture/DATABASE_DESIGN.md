# Proposed PostgreSQL Database Architecture

**Status:** Proposed conceptual architecture
**Final SQL schema:** Not approved or implemented
**Primary database:** PostgreSQL is the recommended candidate

## Design strategy

Use PostgreSQL as a normalized relational system. Separate shared infrastructure from domain-specific entities. Do not create one universal listing table or universal transaction table for unrelated business rules.

Use:

- Stable UUID primary keys for public and distributed-safe identity.
- Foreign keys for integrity.
- Database transactions for critical state changes.
- Partial and composite indexes for active listings and query patterns.
- Controlled status transitions and immutable status history.
- UTC/offset-aware timestamps for events and location-aware scheduling.
- Decimal or integer minor-unit values with explicit currency codes.
- Soft delete or archival only where required for audit, legal or referential needs.
- Migrations as the only schema evolution mechanism.

## Conceptual entity relationship design

```text
users 1--* user_role_assignments *--1 roles
users 1--* organization_members *--1 organizations
organizations 1--* branches
organizations 1--* organization_members
users 1--* professional_profiles
organizations 1--* business_profiles

categories 1--* subcategories
subcategories 1--* category_attributes
category_attributes 1--* category_attribute_options
listings 1--* listing_category_assignments
listings 1--* listing_media
listings 1--* listing_locations
listings 1--* listing_attributes

organizations/users 1--* listings

listings 1--* products
products 1--* product_variants
product_variants 1--* product_skus
product_skus 1--* product_inventory

listings 1--* services
services 1--* service_packages
services 1--* provider_availability

provider_schedules 1--* booking_slots
booking_slots 1--* bookings
bookings 1--* booking_status_history

carts 1--* cart_items
cart_items *--1 product_skus
carts/orders 1--* order_items
orders 1--* payment_transactions
orders 1--* shipments
payment_transactions 1--* refunds

education_organizations 1--* courses
courses 1--* course_modules
course_modules 1--* lessons
courses 1--* enrollments
enrollments 1--* student_progress
courses 1--* assessments
certificates 1--1 certificate_verifications

event_organizers 1--* events
events 1--* event_sessions
event_sessions 1--* ticket_types
ticket_types 1--* event_registrations
event_registrations 1--* event_attendance

employers 1--* job_postings
candidate_profiles 1--* job_applications
job_postings 1--* job_applications
job_applications 1--* application_status_history

communities 1--* community_members
communities 1--* community_posts
community_posts 1--* comments
communities 1--* moderation_cases

qualifying_transactions 1--* reviews
reviews 1--* review_media
reviews 1--* review_responses
```

The relationship diagram is conceptual; all many-to-many entities require explicit keys and constraints.

## Proposed core table groups

### Identity and access

`users`, `user_profiles`, `user_contacts`, `user_addresses`, `user_preferences`, `roles`, `permissions`, `role_permissions`, `user_role_assignments`, `organizations`, `organization_members`, `organization_invitations`, `professional_profiles`, `business_profiles`, `provider_profiles`, `branches`, `user_consents`, `user_sessions`, `user_devices`.

Authorization must use permission assignments to users or organization memberships. Store role assignments with scope fields such as organization or independent profile.

### Taxonomy

`categories`, `subcategories`, `category_translations`, `category_attributes`, `category_attribute_options`, `listing_category_assignments`, `category_business_rules`.

### Listings and profiles

`listings`, `listing_media`, `listing_translations`, `listing_locations`, `listing_tags`, `listing_attributes`, `listing_status_history`, `products`, `product_variants`, `product_skus`, `product_brands`, `services`, `service_packages`, `service_pricing`, `service_durations`, `consultations`, `consultation_types`.

### Scheduling and bookings

`provider_schedules`, `provider_availability`, `booking_slots`, `bookings`, `booking_items`, `booking_status_history`, `booking_cancellations`, `booking_rescheduling`, `staff_assignments`, `booking_notes`.

### Commerce

`carts`, `cart_items`, `orders`, `order_items`, `order_status_history`, `payment_transactions`, `payment_methods`, `payment_provider_references`, `refunds`, `refund_items`, `invoices`, `shipping_addresses`, `shipments`, `shipment_events`, `discount_codes`, `promotions`, `commissions`, `platform_fees`, `provider_payouts`.

Never store card numbers or security codes.

### Education

`education_organizations`, `instructors`, `courses`, `course_categories`, `course_modules`, `lessons`, `lesson_materials`, `enrollments`, `student_progress`, `assignments`, `assignment_submissions`, `assessments`, `assessment_questions`, `assessment_attempts`, `attendance`, `certificates`, `certificate_verifications`, `learning_paths`.

### Events

`events`, `event_organizers`, `event_locations`, `event_sessions`, `event_tickets`, `ticket_types`, `event_registrations`, `event_attendance`, `ticket_validations`.

### Employment

`employers`, `job_postings`, `job_categories`, `job_requirements`, `candidate_profiles`, `candidate_documents`, `job_applications`, `application_status_history`, `interview_schedules`, `saved_jobs`, `career_preferences`.

### Opportunities

`business_opportunities`, `grants`, `grant_programs`, `mentorship_programs`, `mentors`, `mentorship_requests`, `accelerators`, `funding_opportunities`, `business_resources`, `partnerships`.

### Community and reputation

`communities`, `community_members`, `community_roles`, `community_posts`, `post_media`, `comments`, `reactions`, `polls`, `poll_options`, `poll_votes`, `discussion_threads`, `discussion_replies`, `follows`, `saved_items`, `user_reports`, `moderation_cases`, `reviews`, `review_ratings`, `review_media`, `review_responses`, `review_reports`, `provider_reputation_summaries`.

### Search and notifications

`search_documents`, `search_synonyms`, `search_categories`, `saved_searches`, `search_history`, `trending_searches`, `recommendation_events`, `notifications`, `notification_preferences`, `notification_templates`, `messages`, `conversations`, `conversation_participants`, `message_attachments`, `email_delivery_logs`, `sms_delivery_logs`, `push_delivery_logs`.

### Verification and administration

`verification_requests`, `verification_documents`, `verification_checks`, `verification_status_history`, `professional_credentials`, `professional_licenses`, `business_documents`, `category_compliance_requirements`, `consent_records`, `data_access_logs`, `moderation_cases`, `security_audit_logs`, `support_tickets`, `support_ticket_messages`, `platform_announcements`, `system_settings`, `feature_flags`, `audit_logs`, `scheduled_tasks`, `integration_logs`.

## Migration and data rules

- Add migrations for every schema change.
- Add constraints for inventory quantities, status transitions, currency and uniqueness.
- Define indexes only from known access patterns initially.
- Keep provider documents out of public object paths.
- Encrypt sensitive fields or use a dedicated secrets/key mechanism where required.
- Define retention and deletion policies before collecting sensitive data.
- Record every financial and verification state transition.
- Prevent concurrent double booking and overselling with transactional locking or atomic inventory updates.
