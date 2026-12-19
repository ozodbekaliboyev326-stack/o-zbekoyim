# Detailed Category and Subcategory Architecture

## Taxonomy model

The 12 top-level categories are proposed discovery and navigation domains. They must be stored and managed as localized, hierarchical taxonomy records.

Recommended category levels:

```text
Category
  -> Subcategory
      -> Optional leaf category
          -> Domain listing type
              -> Category-specific attributes
```

The database should also store category-specific:

- Listing types.
- Attributes and allowed values.
- Transaction methods.
- Verification requirements.
- Required fields.
- Applicable fees or policies.
- Active, inactive and migration status.
- Supported languages.
- Sort order.

## Top-level categories

| ID concept | Category | Key subcategories |
|---|---|---|
| 01 | Shopping and products | Apparel, shoes, bags, jewelry, cosmetics, skincare, haircare, perfume, hygiene, wellness, home, kitchen, electronics, books, stationery, handmade goods, gifts, baby/maternity, fitness |
| 02 | Beauty and personal care | Salons, hair, nail, makeup, brow, lashes, skincare, beauty treatments, SPA, massage, styling, wedding preparation |
| 03 | Health and wellbeing | General medicine, gynecology, dentistry, dermatology, clinics, laboratory, diagnostics, psychology, nutrition, fitness coaching, physiotherapy |
| 04 | Education and learning | Languages, IT, design, marketing, business, finance, vocational skills, sewing, cooking, art, university/school support, retraining |
| 05 | Career and employment | Full-time, part-time, remote, freelance, internships, graduate roles, recruitment, counseling, CV support, interview preparation |
| 06 | Entrepreneurship and business | Startups, mentors, accounting, tax, legal, marketing, branding, sales, e-commerce, grants, accelerators, networking |
| 07 | Events and experiences | Seminars, workshops, conferences, masterclasses, forums, exhibitions, networking, training, culture, social, professional |
| 08 | Home and family services | Cleaning, maintenance, repair, interior, sewing, catering, laundry, childcare, babysitting, elderly care, logistics |
| 09 | Finance and legal | Financial literacy, budgeting, accounting, tax, insurance, planning, legal, family/labor/business law, documentation |
| 10 | Motherhood and family life | Parenting education, maternity resources, pregnancy education, mother/baby products, child development, family support |
| 11 | Lifestyle and hobbies | Travel, reading, book clubs, art, music, dance, photography, cooking, crafts, sports, yoga, hobby classes |
| 12 | Community and support | Women's communities, professional/student/business groups, mentorship, volunteering, leadership, discussion and support |

## Listing type crosswalk

| Category group | Primary listing/transaction type |
|---|---|
| Products | Product/SKU, cart, order, shipment |
| Beauty, health, home | Independent provider or organization service, booking |
| Consultation categories | Consultation record, request or appointment |
| Education | Course, enrollment and LMS progress |
| Events | Event/session, registration and ticket |
| Career | Job posting and application |
| Entrepreneurship | Opportunity, mentor and consultation/program |
| Community | Group and social content |

The category architecture must not force all rows into a common transaction table. Domain types may share discovery metadata such as title, description, media and location while preserving domain-specific records.

## Dynamic configuration

Category records should support future:

- Category renaming and translation.
- Subcategory activation.
- Leaf category introduction.
- Attribute changes.
- Required verification changes.
- Transaction method enablement.
- Category migration and deprecation.

Category changes must preserve existing listing references and require explicit migration or mapping where identifiers change.
