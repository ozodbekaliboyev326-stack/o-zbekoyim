# PROJECT MASTER CONTEXT
# Women's Life & Opportunity Ecosystem — Uzbekistan

**Document type:** Product Vision, Business Requirements, Functional Scope, System Architecture Context and Database Blueprint  
**Project status:** Concept / Product Discovery / Architecture Planning  
**Primary market:** Uzbekistan  
**Initial platform:** Responsive Web Application + PWA  
**Future platforms:** Android and iOS  
**Primary languages:** Uzbek (Latin and Cyrillic), Russian  
**Future language:** English  
**Product category:** Women's Life Ecosystem, Multi-Category Marketplace, Education Platform, Professional Services Platform, Opportunity Platform and Community Platform.

---

# 1. IMPORTANT INSTRUCTIONS FOR AI CODING AGENTS

You are working on a long-term, multi-module digital ecosystem project.

Before performing any development task, understand the project's overall vision, target audience, business model, functional requirements, architectural principles and long-term expansion strategy described in this document.

This document is the primary product context and strategic source of truth for the project.

## Mandatory development principles

1. Do not interpret this project as a beauty salon website, cosmetics store, booking application or single-category marketplace.

2. The project is a broad, women-centered digital ecosystem that brings together products, services, professionals, businesses, education, employment, entrepreneurship, events and communities.

3. Beauty is only one category among many. Never design the entire platform around beauty services.

4. Build the system using modular, scalable and maintainable architecture. Each major business domain should be independently organized while sharing common infrastructure.

5. Do not implement features randomly. Every feature must have a clear relationship with the product vision and the relevant business domain.

6. Do not assume that every category requires the same transaction workflow. Products, services, courses, events, employment and consultations have different business rules.

7. Use role-based and permission-based access control. A single user may have multiple roles simultaneously.

8. Do not hardcode categories, service providers, permissions, locations or business types where database-driven management is appropriate.

9. Do not create duplicate user accounts for users who perform multiple activities. Support multiple profiles, organizations and roles under one account.

10. Security, privacy, data integrity, accessibility, localization and user trust are fundamental requirements, not optional future improvements.

11. Before introducing a new technology, package, library, database structure or infrastructure service, inspect the existing repository and architecture.

12. Never replace, delete or restructure existing working functionality without understanding its dependencies and documenting the reason.

13. Do not invent real business information, reviews, certifications, licenses, prices or provider verification statuses.

14. Treat any proposed functionality not explicitly approved as a design proposal, not an established business decision.

15. When implementing a feature, consider its impact on customers, service providers, businesses, administrators and other connected platform modules.

16. Maintain documentation as the platform evolves. Update architecture documentation, database documentation, feature specifications and API documentation whenever relevant changes occur.

17. Prefer a modular monolith initially over unnecessary microservices. Keep module boundaries sufficiently clear so that future extraction into independent services remains possible.

18. Do not build the complete future vision in the first release. Implement prioritized, testable and production-ready increments.

Before coding:
- Inspect the current repository.
- Identify existing frameworks, dependencies and coding conventions.
- Read the existing project documentation.
- Identify implemented and missing modules.
- Check the current database schema and migrations.
- Present an implementation plan when the task involves substantial architectural changes.

The goal is to build a coherent ecosystem, not a collection of unrelated pages.

---

# 2. PROJECT VISION

## 2.1. What is this project?

We are building a comprehensive digital ecosystem for women and girls in Uzbekistan.

The platform is designed to become a centralized digital environment where users can discover, compare, access, purchase and manage a wide range of products, services, educational opportunities, professional support, employment opportunities, business resources and communities.

The platform is not restricted to beauty, shopping or any single industry.

It aims to digitize and connect fragmented services and opportunities that women and girls currently discover through separate websites, Instagram pages, Telegram channels, personal contacts, offline businesses and individual service providers.

The platform should make these opportunities more accessible, transparent, searchable, comparable, trustworthy and manageable.

## 2.2. Core idea

A woman should not need to visit ten different platforms to find ten different things.

Through one account and one digital ecosystem, she should be able to:

- Find services relevant to her daily life.
- Discover trusted professionals.
- Compare products and prices.
- Purchase products.
- Book appointments.
- Find educational courses.
- Attend seminars and workshops.
- Learn new professions.
- Find employment.
- Discover freelance opportunities.
- Start and grow a business.
- Find mentors and consultants.
- Access relevant legal, financial and professional support.
- Discover events and communities.
- Build professional and personal connections.
- Manage her activities in one personal account.

The platform should also provide a digital business environment for companies, independent professionals, institutions, educators, retailers and other service providers.

## 2.3. Mission

To make reliable products, services, knowledge, professional expertise and development opportunities accessible through one integrated digital ecosystem centered on the needs of women and girls.

## 2.4. Long-term vision

To become one of Uzbekistan's most useful and trusted digital destinations for women's daily life, education, career development, entrepreneurship, commerce and professional communities.

## 2.5. Core value proposition

The platform is built around five fundamental values:

**FIND:** Discover relevant products, services, professionals and opportunities.

**TRUST:** Make informed decisions using transparent prices, verified providers, authentic reviews and clear terms.

**LEARN:** Access education, courses, training, workshops and professional development.

**GROW:** Develop a career, start a business, increase income and find professional opportunities.

**CONNECT:** Join communities, develop relationships, exchange knowledge and collaborate.

---

# 3. PRODUCT POSITIONING

The platform combines several business models into one ecosystem.

It includes:

1. Multi-category marketplace.
2. Professional services directory.
3. Product commerce marketplace.
4. Appointment and booking platform.
5. Online education and learning management system.
6. Events and ticketing platform.
7. Jobs and career marketplace.
8. Entrepreneurship and business support platform.
9. Professional consultation marketplace.
10. Community and networking platform.
11. Business management software.
12. Personalized discovery and recommendation system.

These modules must share common infrastructure where appropriate, but retain their own domain-specific workflows.

The product must not be treated as a simple collection of links to third-party businesses.

The long-term goal is to enable meaningful user journeys and transactions directly through the ecosystem whenever appropriate.

---

# 4. TARGET MARKET AND AUDIENCE

## 4.1. Geographic scope

Initial target market: Uzbekistan.

The first implementation must consider:
- Tashkent.
- Samarkand.
- Bukhara.
- Fergana Valley.
- Andijan.
- Namangan.
- Qarshi.
- Termez.
- Nukus.
- Other cities and regions of Uzbekistan.

The system must support nationwide expansion without requiring a fundamental architectural redesign.

International expansion may be considered in the future.

## 4.2. Primary audience

The platform is women-centered, but it is not necessarily women-exclusive.

The primary users are women and girls with different needs, ages, interests, professions, financial situations and life circumstances.

However, men and organizations may also register as service providers, employers, educators, sellers, professionals or business partners when their activities comply with platform policies.

The platform must not assume that every provider or business owner is female.

## 4.3. Age segmentation

Age segments are used to personalize experiences, not to restrict general access.

| Age | Typical needs |
|---|---|
| 15–17 | Education, safe development, career exploration, hobbies |
| 18–24 | Education, shopping, employment, personal development |
| 25–34 | Career, entrepreneurship, family, healthcare and lifestyle |
| 35–44 | Professional development, business, family and wellbeing |
| 45–59 | Health, professional development, income and lifestyle |
| 60+ | Health, education, social activity and everyday services |

Special safeguarding is required for users under 18.

The platform must support appropriate parental consent, privacy, age restrictions, communication safeguards and restrictions on age-sensitive transactions where legally required.

## 4.4. Lifestyle and needs-based segmentation

The platform should also understand users according to their life circumstances.

Possible user segments:

- Students.
- University applicants.
- Working women.
- Entrepreneurs.
- Business owners.
- Freelancers.
- Job seekers.
- Mothers.
- Single parents.
- Professionals seeking career growth.
- Women changing careers.
- Women learning new skills.
- Women seeking health and wellbeing services.
- Women interested in lifestyle and hobbies.
- Women seeking financial or legal consultations.
- Retired women.

A user may belong to several segments simultaneously.

## 4.5. Secondary audience: providers and organizations

The ecosystem must support the following supplier and partner groups:

1. Independent professionals.
2. Retail businesses.
3. Service companies.
4. Educational institutions.
5. Course creators.
6. Event organizers.
7. Employers and recruitment agencies.
8. Healthcare providers.
9. Financial and legal consultants.
10. Manufacturers and brands.
11. Distributors and wholesalers.
12. Women's business associations.
13. NGOs and development organizations.
14. Community leaders and mentors.
15. Other organizations providing relevant products, services or opportunities.

---

# 5. COMPLETE CATEGORY ARCHITECTURE

The following 12 top-level categories define the planned scope of the ecosystem.

These categories should be configurable through a centralized category management system.

Do not permanently hardcode the taxonomy in frontend components.

Each category may have multiple subcategories, services, products, providers and specialized attributes.

## CATEGORY 01 — SHOPPING & PRODUCTS

Products relevant to women's daily life and personal needs.

Subcategories:

- Clothing and apparel.
- Shoes.
- Bags and accessories.
- Jewelry and fashion accessories.
- Cosmetics.
- Skincare.
- Haircare products.
- Perfumes and fragrances.
- Hygiene products.
- Women's wellness products where legally permitted.
- Home goods.
- Kitchen products.
- Electronics and accessories.
- Books.
- Stationery.
- Handmade products.
- Gifts.
- Baby products.
- Maternity products.
- Sports and fitness products.
- Other relevant retail products.

Required features:

- Product catalog.
- Product categories and attributes.
- Seller profiles.
- Brand profiles.
- SKU and product variants.
- Product images and media.
- Inventory and availability.
- Price comparison.
- Discounts and promotional campaigns.
- Shopping cart.
- Orders.
- Payment.
- Shipping and delivery.
- Returns and refunds.
- Product reviews.
- Seller verification.
- Product authenticity information.
- Search and filters.

## CATEGORY 02 — BEAUTY & PERSONAL CARE

Beauty is an important category, but it is only one component of the ecosystem.

Subcategories:

- Beauty salons.
- Hairdressers.
- Hair coloring.
- Manicure and pedicure.
- Makeup artists.
- Brow artists.
- Eyelash specialists.
- Skincare specialists.
- Non-medical beauty treatments.
- SPA.
- Massage.
- Personal styling.
- Fashion consulting.
- Haircare.
- Nail care.
- Depilation.
- Personal care.
- Makeup services.
- Wedding preparation.
- Personal shopping.

Required features:

- Service listings.
- Service prices.
- Provider profiles.
- Portfolios.
- Booking.
- Duration and availability.
- Service packages.
- Reviews.
- Locations.
- Transparent additional charges.

Medical procedures must be separated from ordinary beauty services and handled through appropriate licensed healthcare providers and regulatory requirements.

## CATEGORY 03 — HEALTH & WELLBEING

Subcategories:

- General medical consultations.
- Gynecology.
- Dentistry.
- Dermatology.
- Clinical services.
- Laboratory testing.
- Diagnostics.
- Mental health and psychology.
- Licensed nutrition professionals.
- Fitness and health coaching.
- Physiotherapy.
- Preventive health education.
- Other legally permitted healthcare services.

Required features:

- Verified healthcare profiles.
- Professional qualifications.
- License verification where required.
- Clinic profiles.
- Appointment requests.
- Medical consultation booking.
- Secure communication where supported.
- Educational information.
- Transparent service prices.

Healthcare data must be protected under applicable privacy and medical confidentiality requirements.

The platform must not provide unqualified medical diagnoses or replace professional healthcare services.

## CATEGORY 04 — EDUCATION & LEARNING

Subcategories:

- Language learning.
- English language courses.
- Russian language courses.
- Other language courses.
- IT education.
- Programming.
- Design.
- Digital marketing.
- Business education.
- Financial literacy.
- Professional skills.
- Vocational training.
- Sewing and tailoring.
- Cooking.
- Art and creative education.
- University preparation.
- School support and tutoring.
- Career development.
- Online courses.
- Offline training centers.
- Professional retraining.

Required features:

- Course catalog.
- Instructor profiles.
- Education organization profiles.
- Course descriptions.
- Pricing.
- Curriculum and syllabus.
- Course schedules.
- Enrollment.
- Payments.
- Learning management.
- Lessons and learning materials.
- Assignments.
- Assessments.
- Progress tracking.
- Completion status.
- Certificates where authorized.
- Student reviews.

## CATEGORY 05 — CAREER & EMPLOYMENT

Subcategories:

- Full-time employment.
- Part-time employment.
- Remote work.
- Freelance opportunities.
- Internships.
- Graduate opportunities.
- Professional recruitment.
- Career counseling.
- CV and resume assistance.
- Interview preparation.
- Career mentoring.
- Professional networking.

Required features:

- Job listings.
- Employer profiles.
- Applicant profiles.
- CV management.
- Applications.
- Application status tracking.
- Interview scheduling.
- Job alerts.
- Salary transparency.
- Employment verification where appropriate.
- Employer reviews and reporting.

## CATEGORY 06 — ENTREPRENEURSHIP & BUSINESS

Subcategories:

- Starting a business.
- Business consultations.
- Business mentors.
- Accounting.
- Tax consultations.
- Legal business services.
- Marketing.
- Branding.
- Social media management.
- Sales consulting.
- E-commerce support.
- Business financing information.
- Grants.
- Business accelerators.
- Business networking.
- Female entrepreneurship initiatives.
- Business partnerships.
- Supplier discovery.

Required features:

- Business profiles.
- Business consultant marketplace.
- Mentorship requests.
- Business opportunities.
- Business education.
- Professional service booking.
- Business networking.
- Grant and support program directory.
- Business resources.
- Partner discovery.

The platform must distinguish informational opportunities from guaranteed funding or investment offers.

## CATEGORY 07 — EVENTS & EXPERIENCES

Subcategories:

- Seminars.
- Workshops.
- Conferences.
- Masterclasses.
- Forums.
- Exhibitions.
- Networking events.
- Training sessions.
- Cultural activities.
- Creative workshops.
- Fitness events.
- Social events.
- Professional gatherings.
- Educational events.

Required features:

- Events catalog.
- Event organizer profiles.
- Event descriptions.
- Location and format.
- Date and schedule.
- Ticket pricing.
- Registration.
- Ticket purchases where supported.
- QR-based ticket validation.
- Participant lists with privacy controls.
- Notifications.
- Cancellation and refund policies.

## CATEGORY 08 — HOME & FAMILY SERVICES

Subcategories:

- Home cleaning.
- Home maintenance.
- Repair services.
- Interior services.
- Sewing and tailoring.
- Catering.
- Food preparation.
- Laundry services.
- Childcare.
- Babysitting.
- Elderly care.
- Family assistance.
- Household services.
- Moving and logistics.
- Other verified household services.

Required features:

- Provider profiles.
- Service descriptions.
- Geographic coverage.
- Service pricing.
- Availability.
- Appointment requests.
- Reviews.
- Identity and relevant qualification verification.
- Safety controls.

## CATEGORY 09 — FINANCE & LEGAL SERVICES

Subcategories:

- Financial literacy.
- Budget consulting.
- Accounting services.
- Tax consultation.
- Banking information.
- Insurance information.
- Financial planning.
- Legal consultations.
- Family law resources.
- Labor law resources.
- Business law consultations.
- Documentation assistance.
- Rights awareness.
- Grant and official assistance information.

Required features:

- Expert profiles.
- Professional qualification verification.
- Consultation booking.
- Price transparency.
- Educational resources.
- Verified official opportunity listings.
- Clear distinction between general information and professional advice.

The platform must not imply that unlicensed users can provide regulated financial or legal services.

## CATEGORY 10 — MOTHERHOOD & FAMILY LIFE

Subcategories:

- Parenting education.
- Maternity resources.
- Pregnancy-related education.
- Mother and baby products.
- Child development education.
- Parenting consultations.
- Childcare services.
- Family education.
- Parent communities.
- Family support programs.

Required features:

- Educational content.
- Course discovery.
- Specialist directory.
- Product discovery.
- Parent communities.
- Appropriate privacy and safety controls.

This category must not turn into a substitute for medical care.

## CATEGORY 11 — LIFESTYLE, HOBBIES & PERSONAL INTERESTS

Subcategories:

- Travel.
- Tourism.
- Reading.
- Book clubs.
- Arts.
- Painting.
- Music.
- Dance.
- Photography.
- Cooking.
- Crafts.
- Handicrafts.
- Sports.
- Yoga.
- Leisure activities.
- Hobby classes.
- Creative workshops.

Required features:

- Activity discovery.
- Teacher and trainer profiles.
- Clubs and communities.
- Event schedules.
- Registration.
- Booking.
- Reviews.
- Location discovery.

## CATEGORY 12 — COMMUNITY & SUPPORT

Subcategories:

- Women's communities.
- Professional groups.
- Student communities.
- Business communities.
- Mentorship communities.
- Educational groups.
- Social support.
- Volunteering.
- Women's leadership initiatives.
- Networking.
- Discussion groups.
- Community events.
- Verified support organizations.

Required features:

- Community groups.
- Group membership.
- Discussions.
- Posts.
- Comments.
- Reactions.
- Community moderation.
- Reporting.
- Mentor discovery.
- Community events.
- Privacy settings.
- Verified support resources.

Community features must be designed to prevent harassment, fraud, exploitation and inappropriate contact.

---

# 6. USER ACCOUNT AND ROLE ARCHITECTURE

The system must support one account with multiple roles.

A user must not need separate accounts to act as a customer, seller, professional, teacher or business owner.

## Main user types

### 1. Individual User / Customer

Can:

- Discover services and products.
- Purchase products.
- Book services.
- Enroll in courses.
- Register for events.
- Search for employment.
- Join communities.
- Follow providers.
- Save favorites.
- Submit reviews.
- Manage orders and bookings.
- Manage personal settings.

### 2. Independent Professional

Examples:

- Teachers.
- Doctors.
- Consultants.
- Freelancers.
- Makeup artists.
- Designers.
- Tutors.
- Trainers.
- Mentors.
- Accountants.
- Lawyers.
- Other professionals.

Can:

- Create a professional profile.
- Publish services.
- Set prices.
- Manage availability.
- Receive requests and bookings.
- Manage customers.
- Upload portfolio materials.
- Communicate with clients.
- Collect verified reviews.
- Track income and performance.

### 3. Business Owner / Business Manager

Examples:

- Retail shops.
- Salons.
- Clinics.
- Educational centers.
- Service companies.
- Event companies.
- Other organizations.

Can:

- Create an organization.
- Manage business profiles.
- Add branches.
- Add employees.
- Publish products.
- Publish services.
- Manage pricing.
- Manage bookings and orders.
- Manage inventory.
- Manage customers.
- Run promotions.
- Access analytics.
- Manage team permissions.

### 4. Education Provider / Course Creator

Can:

- Create education organization profiles.
- Publish courses.
- Create learning programs.
- Manage instructors.
- Manage students.
- Publish class schedules.
- Manage lessons and assignments.
- Track student progress.
- Issue valid certificates where authorized.

### 5. Event Organizer

Can:

- Create event profiles.
- Publish events.
- Set ticket prices.
- Manage registrations.
- Validate tickets.
- Communicate with participants.
- Track attendance.

### 6. Employer / Recruiter

Can:

- Create employer profiles.
- Publish vacancies.
- Manage applications.
- Review candidates.
- Schedule interviews.
- Communicate with applicants.

### 7. Platform Staff

Internal roles:

- Super administrator.
- Category administrator.
- Verification specialist.
- Content moderator.
- Customer support agent.
- Financial operations specialist.
- Community moderator.
- Compliance administrator.
- Technical administrator.

## Account architecture principles

Use a combination of:

- User identity.
- User roles.
- Organizations.
- Organization memberships.
- Role permissions.
- Professional profiles.
- Business profiles.
- Provider profiles.

A person may have more than one professional or business relationship.

Permissions must be attached to identities and organizational memberships rather than relying on a single role field.

Do not use a simple `users.role = 'customer'` design as the entire authorization system.

---

# 7. PLATFORM NAVIGATION AND MAIN USER EXPERIENCE

The consumer-facing platform should have six primary navigation destinations.

## 1. EXPLORE

Discovery of:

- Products.
- Services.
- Professionals.
- Businesses.
- Courses.
- Events.
- Jobs.
- Opportunities.
- Locations.
- Communities.

Includes category navigation, search, sorting and filters.

## 2. LEARN

- Online courses.
- Offline courses.
- Educational institutions.
- Teachers.
- Workshops.
- Training.
- Learning programs.
- Certificates.
- Learning progress.

## 3. GROW

- Career opportunities.
- Jobs.
- Freelance opportunities.
- Business development.
- Entrepreneurship.
- Mentorship.
- Grants.
- Professional consultations.

## 4. EVENTS

- Seminars.
- Conferences.
- Workshops.
- Masterclasses.
- Networking events.
- Educational activities.
- Cultural experiences.

## 5. COMMUNITY

- Groups.
- Discussions.
- Professional networking.
- Mentorship communities.
- Recommendations.
- Knowledge sharing.
- Social support.

## 6. MY SPACE

The individual user's personal dashboard:

- Personal information.
- Orders.
- Bookings.
- Payments.
- Courses.
- Certificates.
- Events.
- Applications.
- Favorites.
- Followed providers.
- Notifications.
- Reviews.
- Privacy and security.
- Account settings.

## Business Studio

Business and professional users must have a dedicated management environment.

Its interface should adapt to the user's business model.

Do not expose all administrative functionality to every provider.

---

# 8. TRANSACTION AND SERVICE DELIVERY MODEL

Not every category must use the same transaction system.

The system must support multiple transaction methods.

## A. Product transactions

Recommended workflow:

1. Discover product.
2. View seller and product information.
3. Select variant.
4. Add to cart.
5. Confirm shipping information.
6. Select payment method.
7. Place order.
8. Track order.
9. Complete delivery.
10. Request return or refund where applicable.
11. Submit verified review.

## B. Appointment-based services

Recommended workflow:

1. Discover service.
2. Select provider.
3. View pricing and terms.
4. Select date and available time.
5. Send booking request or confirm booking.
6. Make payment when required.
7. Receive confirmation.
8. Receive service.
9. Complete booking.
10. Submit verified review.

## C. Consultation services

Recommended workflow:

1. Find a specialist.
2. Review qualifications.
3. Select consultation format.
4. Request or book an appointment.
5. Confirm pricing.
6. Complete payment if applicable.
7. Receive consultation.
8. Submit review.

## D. Educational courses

Recommended workflow:

1. Discover course.
2. Review curriculum.
3. Review educator and organization.
4. Compare price and duration.
5. Enroll.
6. Make payment.
7. Access learning materials.
8. Complete lessons.
9. Complete assessments.
10. Receive certificate when applicable.

## E. Events

Recommended workflow:

1. Discover event.
2. View organizer and venue.
3. Review date and pricing.
4. Register.
5. Purchase ticket when required.
6. Receive confirmation.
7. Attend.
8. Validate attendance.
9. Submit feedback.

## F. Employment

Recommended workflow:

1. Discover vacancy.
2. View employer.
3. Review salary and requirements.
4. Submit application.
5. Manage application status.
6. Schedule interviews.
7. Receive employment decision.

Employment applications must not be treated as financial marketplace orders.

## G. Direct-contact model

Some services may be discovered on the platform while transactions happen directly between the user and provider.

Support:

- Contact forms.
- Phone contact when permitted.
- Secure messaging.
- WhatsApp or Telegram links where appropriate.
- Quote requests.
- Service inquiries.

The platform must clearly communicate whether a booking or payment is handled by the platform or directly by the provider.

---

# 9. TRANSPARENCY AND TRUST SYSTEM

Transparency is one of the platform's primary differentiators.

A user should understand what she is buying, who provides it, how much it costs and what conditions apply.

## Required listing standards

Every product or service must contain relevant structured information.

Common fields:

- Name.
- Description.
- Category.
- Provider.
- Location.
- Price or price range.
- Availability.
- Media.
- Terms and conditions.
- Additional costs.
- Contact or booking method.
- Status.
- Last updated timestamp.

Additional fields depend on the category.

Examples:

**Product:**
- Manufacturer.
- Brand.
- SKU.
- Variant.
- Dimensions or volume.
- Ingredients where relevant.
- Country of origin.
- Expiry information where applicable.
- Warranty.
- Seller.
- Inventory.
- Delivery.
- Return terms.

**Service:**
- Duration.
- Price structure.
- Included items.
- Excluded items.
- Additional costs.
- Provider qualification where relevant.
- Available schedule.
- Cancellation policy.

**Course:**
- Instructor.
- Curriculum.
- Duration.
- Learning format.
- Enrollment capacity.
- Price.
- Certificate information.
- Requirements.
- Completion criteria.

**Job:**
- Employer.
- Responsibilities.
- Requirements.
- Salary or salary range.
- Employment format.
- Work schedule.
- Location.
- Benefits.

## Price transparency requirements

Support:

- Fixed prices.
- Starting prices.
- Price ranges.
- Hourly rates.
- Package prices.
- Consultation prices.
- Custom quotation requests.
- Promotional prices.

A price range must not be misrepresented as a fixed final price.

Additional fees must be disclosed before confirmation.

Maintain price history where appropriate.

Show the date on which price information was last confirmed.

Do not invent or automatically guarantee the accuracy of provider-submitted prices without an appropriate verification process.

## Provider verification

Build a verification system with distinct statuses.

Potential verification levels:

1. Account verified.
2. Business verified.
3. Professional qualifications verified.
4. License verified where required.
5. Transaction verified.

These statuses must have clear meanings.

A verified phone number must not imply professional qualification.

A verified business identity must not automatically imply a guarantee of service quality.

## Reviews and ratings

Prefer reviews associated with verified transactions.

Support:

- Written reviews.
- Ratings.
- Optional review photos.
- Provider responses.
- Report review.
- Moderation.
- Fraud detection.

Do not allow businesses to purchase positive ratings.

Paid promotions must be clearly labeled and must not impersonate organic recommendations.

---

# 10. BUSINESS STUDIO

The provider management system is a major component of the ecosystem.

Potential modules:

## Business Profile

- Organization details.
- Business verification.
- Branch management.
- Staff management.
- Business media.
- Working hours.
- Service areas.
- Public profile.

## Catalog Manager

- Product creation.
- Service creation.
- Course creation.
- Event creation.
- Category management.
- Prices.
- Discounts.
- Availability.

## Booking and CRM

- Booking calendar.
- Appointment management.
- Customer profiles.
- Customer history.
- Notifications.
- Cancellation management.

## Sales Management

- Orders.
- Payments.
- Refunds.
- Sales reports.
- Revenue summaries.

## Inventory

- Products.
- SKUs.
- Stock quantities.
- Stock changes.
- Supplier records.
- Low-stock alerts.

## Marketing

- Promotions.
- Discount codes.
- Sponsored listings.
- Referral programs.
- Campaign performance.

## Analytics

- Profile views.
- Search appearances.
- Listing performance.
- Booking conversion.
- Order conversion.
- Repeat customers.
- Revenue.
- Reviews.

## Team Management

- Employees.
- Organization memberships.
- Permission management.
- Work schedules.
- Staff assignments.

## Academy Management

For education providers:

- Courses.
- Classes.
- Instructors.
- Students.
- Attendance.
- Lessons.
- Assignments.
- Exams.
- Certificates.

Each organization should only access modules relevant to its business model and subscription.

---

# 11. COMMUNITY PLATFORM

Community is not merely a social media feed.

Its purpose is to connect people around shared professional, educational, personal and business interests.

Potential functionality:

- Public groups.
- Private groups.
- Professional communities.
- Educational groups.
- Business communities.
- Discussion threads.
- Posts.
- Comments.
- Reactions.
- Polls.
- Events.
- Mentorship.
- Member discovery.
- Moderation.
- Reporting.
- Private or restricted content.

The platform must support strong community governance.

Policies must cover:

- Harassment.
- Fraud.
- Hate and abusive content.
- Spam.
- Misleading health information.
- Exploitation.
- Unwanted solicitation.
- Inappropriate contact.
- Protection of minors.

---

# 12. DATABASE ARCHITECTURE — CONCEPTUAL DATA MODEL

The database must support the entire ecosystem.

Do not attempt to put every product, service, event, course and job into one giant table with hundreds of nullable columns.

Use a normalized relational model with shared infrastructure and domain-specific entities.

PostgreSQL is a recommended relational database, subject to evaluation against the current repository and infrastructure.

The following is a conceptual entity map, not a final SQL schema. Each entity requires detailed field definitions, constraints, indexes, relationship rules and migration planning before implementation.

## DOMAIN A — IDENTITY AND ACCESS MANAGEMENT

Potential tables:

- users
- user_profiles
- user_contacts
- user_addresses
- user_preferences
- user_roles
- roles
- permissions
- role_permissions
- user_role_assignments
- organizations
- organization_members
- organization_invitations
- professional_profiles
- business_profiles
- provider_profiles
- branches
- user_consents
- user_sessions
- user_devices

Important requirements:

- A user may have multiple roles.
- A user may belong to multiple organizations.
- An organization may have multiple members.
- An organization may have multiple branches.
- An individual may offer services independently.
- A professional may also operate a business.
- Permission checks must be granular.
- Users must not gain access to unrelated organization data.

## DOMAIN B — CATEGORIES AND TAXONOMY

Potential tables:

- categories
- subcategories
- category_translations
- category_attributes
- category_attribute_options
- listing_category_assignments
- category_business_rules

Requirements:

- Hierarchical categories.
- Multiple language labels.
- Configurable categories.
- Active/inactive status.
- Sort order.
- Category-specific attributes.
- Category-specific verification requirements.
- Category-specific transaction methods.

Avoid designing category fields as hardcoded frontend enums if administrators need to manage categories dynamically.

## DOMAIN C — MARKETPLACE LISTINGS

Shared listing-related entities:

- listings
- listing_media
- listing_translations
- listing_locations
- listing_tags
- listing_attributes
- listing_status_history

The public listing concept may unify discovery while domain-specific records remain separate.

Potential domain tables:

- products
- product_variants
- product_skus
- product_brands
- product_inventory
- product_inventory_movements
- product_sellers
- product_warranties
- product_shipping_options
- services
- service_packages
- service_pricing
- service_durations
- service_availability
- service_areas
- consultations
- consultation_types

Do not force products and services into identical business rules.

## DOMAIN D — BOOKINGS AND SCHEDULING

Potential tables:

- provider_schedules
- provider_availability
- booking_slots
- bookings
- booking_items
- booking_status_history
- booking_cancellations
- booking_rescheduling
- staff_assignments
- booking_notes

Requirements:

- Time zone awareness.
- Provider availability.
- Booking capacity.
- Double-booking prevention.
- Booking status history.
- Cancellation rules.
- Rescheduling.
- Staff assignment.
- Optional deposits and payment.
- Category-specific booking policies.

## DOMAIN E — COMMERCE AND PAYMENTS

Potential tables:

- carts
- cart_items
- orders
- order_items
- order_status_history
- payment_transactions
- payment_methods
- payment_provider_references
- refunds
- refund_items
- invoices
- shipping_addresses
- shipments
- shipment_events
- discount_codes
- promotions
- commissions
- platform_fees
- provider_payouts

Requirements:

- Payment provider integration abstraction.
- Idempotent payment processing.
- Transaction status management.
- Refund handling.
- Audit history.
- Reconciliation.
- Secure payment data handling.
- Separation of platform commission and provider earnings.

Never store raw bank card details or security codes.

## DOMAIN F — EDUCATION AND LMS

Potential tables:

- education_organizations
- instructors
- courses
- course_categories
- course_modules
- lessons
- lesson_materials
- enrollments
- student_progress
- assignments
- assignment_submissions
- assessments
- assessment_questions
- assessment_attempts
- attendance
- certificates
- certificate_verifications
- learning_paths

Requirements:

- Online and offline learning.
- Individual and group courses.
- Paid and free courses.
- Student progress.
- Course enrollment.
- Instructor assignment.
- Certificate verification.
- Course availability.
- Learning access control.

## DOMAIN G — EVENTS AND TICKETING

Potential tables:

- events
- event_organizers
- event_locations
- event_sessions
- event_tickets
- ticket_types
- event_registrations
- event_attendance
- ticket_validations

Requirements:

- Physical and online events.
- Event schedules.
- Ticket inventory.
- Registration capacity.
- Cancellation policy.
- QR-based validation where appropriate.

## DOMAIN H — CAREERS AND EMPLOYMENT

Potential tables:

- employers
- job_postings
- job_categories
- job_requirements
- job_applications
- candidate_profiles
- candidate_documents
- application_status_history
- interview_schedules
- saved_jobs
- career_preferences

Employment must be modeled independently from commerce orders.

## DOMAIN I — ENTREPRENEURSHIP AND OPPORTUNITIES

Potential tables:

- business_opportunities
- grants
- grant_programs
- mentorship_programs
- mentors
- mentorship_requests
- accelerators
- funding_opportunities
- business_resources
- partnerships

Each opportunity must have a source, eligibility requirements, publication dates and expiration status.

## DOMAIN J — COMMUNITY AND SOCIAL INTERACTION

Potential tables:

- communities
- community_members
- community_roles
- community_posts
- post_media
- comments
- reactions
- polls
- poll_options
- poll_votes
- discussion_threads
- discussion_replies
- follows
- saved_items
- user_reports
- moderation_cases

Requirements:

- Privacy settings.
- Content ownership.
- Community permissions.
- Moderation status.
- Spam protection.
- Abuse reporting.

## DOMAIN K — REVIEWS AND REPUTATION

Potential tables:

- reviews
- review_ratings
- review_media
- review_responses
- review_reports
- provider_reputation_summaries

Reviews must be linked to qualifying transactions or verified participation where possible.

## DOMAIN L — SEARCH AND DISCOVERY

Potential tables or indexes:

- search_documents
- search_synonyms
- search_categories
- saved_searches
- search_history
- trending_searches
- recommendation_events

The search engine should eventually support:

- Uzbek Latin.
- Uzbek Cyrillic.
- Russian.
- Synonyms.
- Misspellings.
- Transliteration.
- Category filters.
- Location filters.
- Price filters.
- Provider ratings.
- Availability.
- Personalized recommendations.

Search results must distinguish sponsored placements from organic results.

## DOMAIN M — NOTIFICATIONS AND COMMUNICATION

Potential tables:

- notifications
- notification_preferences
- notification_templates
- messages
- conversations
- conversation_participants
- message_attachments
- email_delivery_logs
- sms_delivery_logs
- push_delivery_logs

Support suitable channels:

- In-app notifications.
- SMS.
- Email.
- Push notifications.
- External messaging integrations where appropriate.

Private communication must respect permissions, privacy and moderation requirements.

## DOMAIN N — VERIFICATION AND COMPLIANCE

Potential tables:

- verification_requests
- verification_documents
- verification_checks
- verification_status_history
- professional_credentials
- professional_licenses
- business_documents
- category_compliance_requirements
- consent_records
- data_access_logs
- moderation_cases
- security_audit_logs

Access to sensitive documents must be restricted.

The platform should never expose identity documents, health documents or private contact information through public profiles.

## DOMAIN O — PLATFORM ADMINISTRATION

Potential tables:

- admin_users
- admin_roles
- admin_permissions
- category_admin_assignments
- support_tickets
- support_ticket_messages
- platform_announcements
- system_settings
- feature_flags
- audit_logs
- scheduled_tasks
- integration_logs

---

# 13. COMMON DATABASE DESIGN PRINCIPLES

All modules must follow consistent data management conventions.

Recommended principles:

1. Use stable primary keys, preferably UUIDs where appropriate.
2. Use foreign keys for relational integrity.
3. Define indexes for common search and filtering queries.
4. Use unique constraints where business rules require uniqueness.
5. Add created_at and updated_at timestamps.
6. Use appropriate status fields and controlled transitions.
7. Use soft deletion only where it is justified.
8. Preserve important transaction and audit history.
9. Store sensitive information separately with restricted access.
10. Avoid duplicate data between organization, user and provider profiles.
11. Use database transactions for critical operations.
12. Maintain migrations in version control.
13. Document every important relationship.
14. Use appropriate numeric types and currency representation for financial records.
15. Support localization and time zones.
16. Prevent concurrent booking conflicts.
17. Define retention and deletion policies for personal data.
18. Never use client-side authorization as the only security mechanism.

For financial transactions, store monetary values safely using appropriate decimal or integer minor-unit representations and explicit currency codes.

Use ISO-style currency codes, for example UZS.

For date and time values, persist timezone-aware timestamps and preserve relevant location/time-zone information.

---

# 14. TECHNICAL ARCHITECTURE

> **Current governance supersession:** Django is the mandatory backend direction by the project-owner master instructions. The legacy “TypeScript-compatible backend” wording below is historical and is retained only as original context. PostgreSQL, frontend, API style and provider choices remain subject to approved decisions.

Recommended initial architecture:

**Frontend:**
- TypeScript.
- React-based web application.
- Next.js or a comparable framework, depending on the existing project.
- Responsive and accessible interface.
- Mobile-first design.
- PWA capabilities.

**Backend:**
- TypeScript-compatible backend.
- Modular monolith architecture.
- REST API or another consistently documented API approach.
- Centralized business rules.
- Server-side authorization.

**Database:**
- PostgreSQL.
- Version-controlled migrations.
- Relational integrity.
- Appropriate indexing.

**Storage:**
- Secure object storage for images, videos and documents.
- Separate access permissions for public and private assets.
- Media processing and optimization.

**Search:**
- Begin with suitable PostgreSQL search capabilities.
- Introduce a dedicated search engine when scale and functionality justify it.

**Authentication:**
- Phone-based authentication.
- OTP verification.
- Secure sessions.
- Password or additional authentication options as required.
- Role-based and organization-based permissions.

**Integrations:**
- Local payment providers.
- SMS services.
- Email services.
- Maps and geolocation.
- Push notifications.
- Analytics.
- Shipping and logistics services where applicable.

Technology choices are recommendations, not final commitments. Inspect the actual repository before selecting or replacing infrastructure.

## Architecture principle

Start with a modular monolith.

Keep these domains logically separated:

- Identity.
- Organizations.
- Marketplace.
- Commerce.
- Bookings.
- Education.
- Events.
- Employment.
- Opportunities.
- Community.
- Reviews.
- Notifications.
- Verification.
- Administration.

Modules must communicate through well-defined interfaces and services.

Avoid unnecessary distributed infrastructure at the beginning.

---

# 15. UI/UX DESIGN PRINCIPLES

The interface must communicate trust, simplicity, inclusivity and accessibility.

The platform is intended for users with different levels of digital literacy.

Design requirements:

- Mobile-first.
- Responsive.
- Fast loading.
- Clear information hierarchy.
- Accessible navigation.
- Clear category navigation.
- Consistent design system.
- Multilingual interface.
- Readable typography.
- Accessible forms.
- Clear pricing.
- Transparent service conditions.
- Simple booking and purchasing flows.
- Clear privacy controls.
- Easy account management.

Avoid a visually cluttered interface.

Do not put all 12 categories directly into one overloaded navigation menu.

Use discovery, category landing pages, search and personalized recommendations.

The interface should be suitable for both younger digital-native users and older users who may prefer simpler navigation.

---

# 16. PERSONALIZATION AND AI ROADMAP

Personalization should be introduced progressively.

Potential future capabilities:

- Personalized category recommendations.
- Product recommendations.
- Relevant service suggestions.
- Course recommendations.
- Job recommendations.
- Event recommendations.
- Smart search.
- Multilingual search.
- Search synonym handling.
- Similar product comparison.
- Personalized dashboards.
- Provider discovery recommendations.
- Business analytics.
- Demand forecasting.

Recommendations must be transparent and respect user preferences.

Do not use sensitive health, personal or biometric data to generate recommendations without a valid legal basis and appropriate user controls.

AI must not replace qualified medical, legal or financial professionals.

---

# 17. MONETIZATION STRATEGY

The platform is expected to use multiple monetization models.

Potential revenue streams:

1. Marketplace transaction commissions.
2. Business subscription plans.
3. Premium provider accounts.
4. Booking commissions.
5. Product sales commissions.
6. Education and course commissions.
7. Event ticket commissions.
8. Sponsored advertisements.
9. Sponsored listings.
10. Recruitment and job posting fees.
11. Premium analytics.
12. Business management SaaS subscriptions.
13. Institutional partnerships.
14. Enterprise integrations.

The exact commission rates, subscription prices and commercial conditions have not yet been decided.

Do not hardcode financial business rules into the application.

Design flexible subscription, commission, billing and promotion configuration where justified.

Free access for consumers to core discovery features is the preferred initial model.

---

# 18. TRUST, SECURITY, LEGAL AND SAFETY REQUIREMENTS

This project operates across multiple sensitive domains.

The platform must consider relevant Uzbek legislation and applicable regulations.

Important areas:

- Personal data protection.
- Electronic commerce.
- Consumer protection.
- Advertising.
- Healthcare licensing.
- Professional licensing.
- Educational accreditation and certification claims.
- Financial and legal service regulation.
- Child protection.
- Payment security.
- Intellectual property.
- E-commerce seller obligations.

Specific regulatory requirements must be reviewed by qualified local legal professionals before launch.

Security requirements:

- Secure authentication.
- Authorization at API and database levels.
- Input validation.
- Protection against common web vulnerabilities.
- Rate limiting.
- Secure file uploads.
- Private document storage.
- Audit logging.
- Abuse reporting.
- Administrative access controls.
- Backup and disaster recovery.
- Monitoring and incident handling.

Never expose sensitive personal data to other users without a lawful basis and appropriate permissions.

Healthcare records and sensitive personal information require stricter treatment than ordinary marketplace profile data.

Users under 18 must receive additional protection.

Do not allow inappropriate commercial solicitation or unsafe contact with minors.

---

# 19. COMPETITIVE LANDSCAPE AND BENCHMARKS

The project should study existing platforms rather than assume that all of its components are entirely new.

Uzbekistan references:

- Bronjoy — broad service discovery and booking.
- Bellus — beauty and professional service marketplace.
- Beautix — salon discovery and management.
- Hamroh — women's entrepreneurship support.
- EMPOWER Women — women's business education.
- Girls' Academy — girls' development and education.
- Tadbirkor Ayol — women's entrepreneurship network.
- Darslinker — education discovery.
- Doctor On Call — healthcare consultation.

International references:

- Fresha — booking and service marketplace.
- Booksy — service discovery and scheduling.
- Treatwell — beauty booking.
- SheHubs — women-focused marketplace and community.
- Yuukke Global — women-led business marketplace.

These are benchmarking references, not necessarily direct competitors in every category.

Their current product features, operational status and commercial models should be independently checked before making strategic decisions.

## Differentiation strategy

The proposed differentiator is the integration of:

- Broad women's needs.
- Transparent pricing.
- Verified providers.
- Products and services.
- Education and learning.
- Employment and entrepreneurship.
- Events and community.
- Business management.
- Localized Uzbek market experience.
- Consistent trust and quality standards.

The platform must earn this differentiation through execution, not just through category count.

---

# 20. PRODUCT DEVELOPMENT ROADMAP

The complete ecosystem is a long-term vision. It must be developed through phased delivery.

## PHASE 0 — DISCOVERY AND PRODUCT STRATEGY

Estimated planning window: Months 1–2.

Deliverables:

- Market research.
- User interviews.
- Provider interviews.
- Competitive analysis.
- Category validation.
- User personas.
- User journeys.
- Product requirements.
- Business model.
- Technical feasibility.
- Legal assessment.
- UX prototype.

## PHASE 1 — MARKETPLACE MVP

Estimated planning window: Months 3–5.

Core functionality:

- User registration.
- User profiles.
- Multiple roles.
- Organization profiles.
- Category management.
- Search.
- Provider discovery.
- Product and service listings.
- Transparent prices.
- Provider verification.
- Booking requests.
- Course listings.
- Event listings.
- Reviews.
- Favorites.
- Notifications.
- Administration panel.

The first release should be launched with a limited set of categories validated through real user demand and available provider supply.

## PHASE 2 — TRANSACTIONS AND BUSINESS MANAGEMENT

Estimated planning window: Months 6–8.

Features:

- Orders.
- Payments.
- Refunds.
- Booking management.
- Business Studio.
- CRM.
- Product inventory.
- Provider analytics.
- Customer management.
- Promotions.
- Verified transaction reviews.

## PHASE 3 — EDUCATION AND OPPORTUNITIES

Estimated planning window: Months 9–12.

Features:

- Learning management.
- Online courses.
- Student dashboards.
- Course progress.
- Assignments.
- Certificates.
- Event ticketing.
- Job listings.
- Employment applications.
- Mentorship.
- Business opportunity directory.

## PHASE 4 — COMMUNITY AND ECOSYSTEM EXPANSION

Estimated planning window: Months 13–15.

Features:

- Communities.
- Discussion groups.
- Professional networking.
- Content sharing.
- Mentorship communities.
- Expanded geographic coverage.
- Institutional partnerships.

## PHASE 5 — INTELLIGENCE AND SCALE

Estimated planning window: Months 16–18.

Features:

- AI-assisted discovery.
- Personalized recommendations.
- Advanced search.
- Business intelligence.
- Advanced analytics.
- Mobile applications.
- Additional integrations.
- Operational automation.
- Nationwide expansion.

These timelines are planning assumptions, not commitments. Delivery must depend on capacity, validated demand, funding, provider onboarding and system readiness.

---

# 21. KEY PERFORMANCE INDICATORS

The ecosystem must measure actual value created.

Consumer metrics:

- Monthly active users.
- Returning users.
- Search-to-listing conversion.
- Listing-to-booking conversion.
- Purchase conversion.
- Booking completion rate.
- Repeat purchase rate.
- Customer satisfaction.
- Customer support resolution.

Provider metrics:

- Verified providers.
- Active businesses.
- Published products.
- Published services.
- Updated price information.
- Provider retention.
- Provider subscription conversion.
- Provider revenue generated through the platform.

Education metrics:

- Course enrollment.
- Course completion.
- Assessment completion.
- Verified certificates.
- Student satisfaction.

Community metrics:

- Active communities.
- Active members.
- Meaningful contributions.
- Mentorship participation.
- Community safety reports.

Business metrics:

- Gross merchandise value.
- Platform revenue.
- Transaction volume.
- Average order value.
- Commission revenue.
- Subscription revenue.
- Customer acquisition cost.
- Lifetime value.
- Provider acquisition cost.

## North Star Metric

**Monthly Successful Outcomes**

This should measure meaningful completed outcomes facilitated by the platform, rather than merely registrations or page views.

Examples:

- Completed product purchases.
- Successfully completed services.
- Completed consultations.
- Course completions.
- Event attendance.
- Verified professional connections.
- Successful employment connections where measurable.

Define the exact KPI calculation and deduplication rules before reporting it.

---

# 22. WHAT MUST NOT BE BUILT AS A SINGLE MONOLITHIC FEATURE

The following areas have different business logic and must remain distinct domains:

- Product sales.
- Appointments.
- Courses.
- Events.
- Employment.
- Professional consultations.
- Community interactions.
- Business subscriptions.
- Payments.
- Provider verification.

They may use shared components such as identity, search, notifications, billing infrastructure and reviews, but must not be forced into one universal workflow.

Likewise:

- Do not treat a job application as a product order.
- Do not treat a course enrollment as an ordinary service booking.
- Do not treat every professional as a business organization.
- Do not treat every verified account as a licensed professional.
- Do not treat community posts as commercial listings.
- Do not treat all reviews as verified transactions.

---

# 23. CURRENT PRODUCT DECISIONS AND OPEN QUESTIONS

The following decisions have been established:

| Area | Current decision |
|---|---|
| Product vision | Comprehensive women's life and opportunity ecosystem |
| Initial market | Uzbekistan |
| Positioning | Women-centered and inclusive |
| Audience | Women and girls are primary users; compatible providers and organizations may participate |
| Age strategy | Broad age coverage, with additional safeguards for minors |
| Industry scope | Multiple categories, not limited to beauty |
| Transaction model | Hybrid, depending on category |
| First interface | Mobile-first responsive web/PWA |
| Future interface | Android and iOS |
| Language strategy | Uzbek Latin, Uzbek Cyrillic and Russian initially |
| Architecture direction | Modular, scalable platform |
| Database direction | Relational model, PostgreSQL is a candidate |
| Initial product approach | Validated MVP followed by progressive expansion |

The following decisions are NOT FINAL:

- Final brand name.
- Logo and visual identity.
- Final technology stack.
- Exact frontend framework.
- Exact backend framework — superseded: Django is mandatory by the project-owner permanent instructions.
- Hosting provider.
- Final database schema.
- Payment providers.
- Shipping partners.
- Commission percentages.
- Subscription prices.
- Final MVP categories.
- Launch city.
- Marketing budget.
- Staffing and development budget.
- Exact product launch date.

Do not invent values for these decisions.

When a new decision is made, document it in a dedicated product decision record.

---

# 24. RECOMMENDED PROJECT DOCUMENTATION STRUCTURE

Maintain project documentation as the repository grows.

Recommended structure:

```text
project-root/
│
├── README.md
│
├── docs/
│   ├── PROJECT_MASTER_CONTEXT.md
│   ├── PRODUCT_VISION.md
│   ├── BUSINESS_MODEL.md
│   ├── MARKET_RESEARCH.md
│   │
│   ├── product/
│   │   ├── USER_PERSONAS.md
│   │   ├── USER_JOURNEYS.md
│   │   ├── CATEGORY_ARCHITECTURE.md
│   │   ├── FEATURE_MAP.md
│   │   ├── MVP_SCOPE.md
│   │   └── PRODUCT_REQUIREMENTS.md
│   │
│   ├── architecture/
│   │   ├── SYSTEM_ARCHITECTURE.md
│   │   ├── MODULE_BOUNDARIES.md
│   │   ├── DATABASE_DESIGN.md
│   │   ├── API_DESIGN.md
│   │   ├── AUTHORIZATION_MODEL.md
│   │   └── INTEGRATIONS.md
│   │
│   ├── design/
│   │   ├── DESIGN_SYSTEM.md
│   │   ├── SITEMAP.md
│   │   └── UX_GUIDELINES.md
│   │
│   ├── security/
│   │   ├── SECURITY_REQUIREMENTS.md
│   │   ├── PRIVACY_REQUIREMENTS.md
│   │   └── SAFETY_POLICIES.md
│   │
│   ├── operations/
│   │   ├── VERIFICATION_POLICY.md
│   │   ├── MODERATION_POLICY.md
│   │   └── SUPPORT_WORKFLOWS.md
│   │
│   ├── roadmap/
│   │   ├── DEVELOPMENT_ROADMAP.md
│   │   └── PRODUCT_BACKLOG.md
│   │
│   └── decisions/
│       └── ARCHITECTURE_DECISIONS.md
│
├── .github/
│   ├── copilot-instructions.md
│   └── instructions/
│
└── src/
```

This is a recommended structure. Adapt it to the existing repository rather than creating unnecessary duplicate directories.

---

# 25. EXPECTED BEHAVIOR OF GITHUB COPILOT AGENT

When operating inside this repository:

1. Read PROJECT_MASTER_CONTEXT.md before making major architectural decisions.
2. Read the relevant feature specifications before implementing a module.
3. Inspect the existing codebase before editing files.
4. Identify reusable components and existing architecture.
5. Preserve existing functionality.
6. Follow the project's established code conventions.
7. Separate UI components, application logic, business rules and data access.
8. Enforce authorization on the server side.
9. Validate all external input.
10. Handle errors consistently.
11. Add database migrations for schema changes.
12. Add appropriate tests.
13. Avoid unnecessary duplicate code.
14. Document important architectural decisions.
15. Keep the system modular and extensible.
16. Use realistic test data only in development and test environments.
17. Do not put sensitive credentials in source code.
18. Never claim that an unimplemented feature is working.
19. Identify incomplete functionality clearly.
20. Provide a summary of files changed, database changes, assumptions and test results after substantial tasks.

When a requested implementation conflicts with this document, identify the conflict and explain the implications before making a fundamental architectural change.

For ordinary implementation tasks, do not repeatedly ask the user to restate already documented requirements.

---

# 26. FINAL PRODUCT PRINCIPLE

The most important thing to understand about this project:

We are NOT building a beauty salon website.

We are NOT building only an online store.

We are NOT building only an education platform.

We are NOT building only a social network.

We are NOT building only a booking application.

We are building a connected, scalable digital ecosystem for women and girls in Uzbekistan.

The ecosystem should bring products, services, professionals, education, employment, entrepreneurship, events, communities and opportunities into one coherent user experience.

The platform must create value for both sides:

**For individuals:** easier access to reliable services, products, knowledge and opportunities.

**For providers and organizations:** digital visibility, customers, transactions, business management and growth opportunities.

The long-term goal is to digitize and connect fragmented parts of women's everyday economic, educational, professional and social lives.

Every architectural and product decision must support this vision while remaining practical, secure, scalable and commercially sustainable.

**Build the infrastructure for the ecosystem first. Expand categories and functionality progressively. Prioritize real user value, trust, transparency and operational quality over the number of features.**

END OF PROJECT MASTER CONTEXT.
