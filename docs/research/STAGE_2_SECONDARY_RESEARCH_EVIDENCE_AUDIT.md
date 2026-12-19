# Stage 2 — Secondary Research Evidence Audit

**Document status:** IN_REVIEW
**Audit date:** 2026-12-19
**Research type:** Independent public-source desk audit
**Evidence snapshot:** Public pages retrieved on 2026-12-19; app-store update dates are reported separately
**Decision boundary:** This audit does not select an MVP category, launch city, transaction model, monetization model or KPI target.

## 1. Executive Summary

The cited secondary-research sources were independently reopened and compared with the material claims in the [Stage 2 market and competitor baseline](STAGE_2_MARKET_AND_COMPETITOR_RESEARCH.md) and [competitor workflow audit](COMPETITOR_WORKFLOW_AUDIT.md). This review covered **56 distinct external URLs**: 11 in the market baseline and 45 in the competitor evidence register. The 29 competitor evidence IDs are grouped source records, not 29 individual URLs.

The most reliable evidence supports narrow statements about what an official statistics page, public product page, published policy or app-store listing displayed on the audit date. It does **not** establish that advertised workflows work end-to-end, that a provider or reviewer is genuinely verified, or that a reported organization metric is independently accurate.

Key findings:

- The World Bank API returned an internet-use value of **89.5055% for 2024**, a null value for 2025 and a data refresh timestamp of 2026-12-16. DataReportal’s **33.9 million / 89.5%** estimate refers to a different period and methodology; it is not same-period independent corroboration. DataReportal itself warns about source changes and comparability.
- Uzbekistan’s National Statistics Committee page dated 2026-12-18 reports UZS 13 trillion of rental services for January–October 2026. This is an official, narrow sector statistic, not an addressable-market estimate for O‘zbekoyim.
- SERCAT’s current homepage displays **140 professions / 26 categories** near the top and **127 / 18** farther down the same page. Both counts are observable; the source does not explain the difference.
- Several platform scale and outcome figures remain publisher-reported: examples include Beautix’s homepage metrics, IBWA’s stated network size, HAMROH’s program totals, EMPOWER’s completion totals, and Mohirdev’s learner/course claims. No independent audit or comparable definitions were identified.
- App-store descriptions are useful evidence of what a publisher currently claims, not evidence that the underlying feature, verification, privacy control or payment flow was independently tested. Hovlee’s cited Android/iOS descriptions show 2025 updates; they are weak evidence for current app behavior.
- No real bookings, orders, payments, provider onboarding, refunds, complaints, account creation or support requests were performed. Consumer and provider journeys therefore remain largely unverified beyond public-page observation and publisher descriptions.
- No source provides a defensible estimate of competitor active users, retention, market share, revenue, category-level demand, conversion, provider density or willingness to pay. No download count is used as a proxy for these measures.
- Desk research alone does not establish a market opportunity from a competitor’s missing or unverified feature. User need and provider constraints still require approved primary research.

**Overall assessment:** useful for generating and prioritizing questions, but insufficient to choose an MVP, launch city or commercial model. Stage 2 remains `IN_PROGRESS`; Stage 3 remains `NOT_STARTED`; coding remains unauthorized.

## 2. Research Scope

This audit covers:

- All 11 external source URLs in the initial market baseline.
- All 45 distinct external source URLs grouped under evidence IDs S01–S29 in the competitor workflow audit.
- Claims about public categories, workflows, pricing, languages, geography, organization outcomes, user/provider numbers, privacy and verification.
- Source availability and freshness as observable on 2026-12-19.
- Questions that adult consumer and provider interviews could investigate, subject to owner approval of the existing research pack.

This audit does not:

- Create accounts, submit forms, contact a platform or provider, place a booking/order, make a payment or test a live transaction.
- Inspect authenticated application flows, source code, network traffic, security controls or provider identity documents.
- Determine legal compliance, data-protection compliance, clinical quality or the truth of a platform’s self-reported metrics.
- Measure market size, active usage, market share, revenue, retention, conversion, demand or willingness to pay.
- Treat the reviewed set as a complete competitor census or as representative of O‘zbekoyim’s full 12-domain ecosystem.

**Source-count note:** 56 is the count of distinct external URL targets in the two cited research documents. Multiple URLs sometimes support one grouped evidence ID. A successful page retrieval confirms that readable content was returned during this audit; it is not a permanent uptime guarantee or a substitute for checking every internal link on every source page.

## 3. Source Quality Criteria

| Evidence class | Meaning in this audit | What it can support | What it cannot establish by itself |
|---|---|---|---|
| Official statistical source | Government statistics or an official multilateral database, such as stat.uz or the World Bank API | The named indicator, period and value as published, subject to the source methodology | O‘zbekoyim demand, category-specific market size, current behavior or commercial viability |
| Secondary analytical source | DataReportal/Kepios synthesis drawing on multiple third-party, platform and public sources | A dated contextual estimate and the publisher’s stated caveats | A primary measurement, exact unique-user count, market share or same-period validation by another source |
| First-party public page / policy | A company or organization page, pricing page, terms or privacy notice | That the organization publicly states or displays the item on the audit date | Independent accuracy, actual product operation, legal compliance or real-world outcomes |
| App-store-declared | App listing, publisher description, “What’s new” text or Data Safety / privacy label supplied to Google Play or Apple | The publisher’s current public description/declaration and the update date shown | Independent verification of feature behavior, security, privacy practices, downloads as users, or the age/quality of all underlying data |
| Observed public interface | A category, filter, listing field, price or navigation item visibly returned by a public page | That the page rendered that item during the audit | That the listing is unique, active, available, accurate, transaction-complete or representative |
| Unknown / not found | The reviewed public sources did not establish the fact | A documented evidence gap | That the capability or policy does not exist |

### Confidence scale

- **High:** a current official statistical response or clearly displayed policy/public-interface statement supports the narrow observation. It does not imply the underlying claim has been independently audited.
- **Medium:** a current first-party or app-store statement is clear but self-reported, publisher-declared or not independently corroborated.
- **Low:** evidence is stale, ambiguous, conflicting, promotional, incomplete or based on a single weak source.

Confidence describes support for the narrow wording, not overall platform quality. “Verified public statement” below means verified as displayed, not independently verified as true.

## 4. Competitor-by-Competitor Evidence Review

Classification follows the bounded overlap recorded in the [competitor audit](COMPETITOR_WORKFLOW_AUDIT.md); it is not a ranking and does not imply competition across O‘zbekoyim’s whole ecosystem.

| Organization / classification | Public evidence reopened and supported narrow observations | Evidence limits, conflicts or unverified claims |
|---|---|---|
| **SERCAT — Direct competitor in local-service discovery/booking** ([homepage](https://sercat.uz/), [catalog](https://sercat.uz/catalog), [business page](https://sercat.uz/for-business), [plans](https://sercat.uz/plans)) | Homepage and catalog expose service categories, search/filter controls, provider cards, ratings, price displays and online-booking language. Business pages state Free, Standard (UZS 25,000/month) and Pro (UZS 55,000/month) features. **High** for visible page text; **Medium** for vendor-described services and prices. | Homepage displays 140/26 and 127/18 counts on the same page with no explanation. Business verification, rating authenticity, booking completion, current provider counts and plan uptake are unknown. Dashboard/CRM/payment/AI functions are advertised, not tested. |
| **Hovlee — Direct competitor for multi-category discovery and seller workflows** ([home](https://hovlee.uz/ru), [buy/sell](https://hovlee.uz/ru/buy-sell), [business](https://hovlee.uz/ru/business), [privacy](https://hovlee.uz/ru/privacy-policy), [terms](https://hovlee.uz/ru/terms-of-service), [Google Play](https://play.google.com/store/apps/details?id=uz.alexgroup.hovlee), [App Store](https://apps.apple.com/uz/app/hovlee/id6504757855)) | Public pages show Uzbek/Russian/English controls, product categories, requests, seller routes, paid listing/subscription pages and published privacy/terms text. The Android listing says “Updated on Jan 26, 2025”; the Apple listing shows version 1.0.2 dated 2025-01-23. **High** for policy text and page content; **Medium** for publisher claims. | Store descriptions and privacy declarations are dated 2025. Google Play declares no data collected, while the website policy describes personal-data processing; this may reflect differing app/site scopes or outdated declarations and is unresolved. No live checkout, refund, complaint or seller onboarding was tested; seller checks and current subscription prices remain unknown. |
| **Xizmat (Alitech) — Direct competitor for local service booking/queue workflows** ([customer app](https://play.google.com/store/apps/details?id=uz.xizmat.customer), [business app](https://play.google.com/store/apps/details?id=uz.xizmat.business)) | Both listings showed update date 2026-07-24. The customer description advertises nearby providers, booking, ratings/reviews, queue tracking, reminders and three languages. The business description advertises staff/schedule, analytics and a one-month free period followed by a “small fee” on successful bookings. **Medium**; app-store-declared, not tested. | No numeric fee, fee formula, payout/settlement, refund rules or live service coverage by city was established. Customer/business Data Safety declarations are not independent technical evidence; reviews, provider verification and complaint processes remain unknown. |
| **Beautly — Direct competitor in beauty discovery, booking and salon operations** ([site](https://beautly.uz/), [Android app](https://play.google.com/store/apps/details?id=uz.beautly.app), [iPhone app](https://apps.apple.com/uz/app/beautly-salonlarga-navbat/id6817466578), [privacy policy](https://beautly.uz/maxfiylik)) | Site describes online booking, schedules, client management, POS/inventory/reporting and pricing plans. Store listings describe prices, duration, available times, booking history and cancellation; Android listing update is 2026-12-05, Apple listing version 1.0.10 also dated 2026-12-05. Privacy policy states “Oxirgi yangilanish: 31-oktabr 2026” and describes data categories, sharing and deletion. **High** for current published wording; **Medium** for described capabilities. | Coverage differs: Android description says “hozircha Toshkentda”; Apple “What’s new” says salons across Uzbekistan. No live coverage audit, actual booking or deposit/payment was performed. Policy disclosures about processors, deletion and salon-visible data are not an independent privacy/security assessment. |
| **Beautix — Direct competitor in beauty discovery and booking** ([site](https://beautix.uz/), [client app](https://play.google.com/store/apps/details?id=com.beautix.app)) | Site presents client and professional apps and publishes scale/satisfaction figures. Client app listing shows services, prices, profiles, booking and three language options, updated 2026-10-29. **Medium** for app-store descriptions; **Low** for site metrics. | Site metrics such as 10,000+ clients, 500+ specialists, 4.9/2.5K reviews and 98% satisfaction are publisher claims without independent validation. No real booking was attempted; live coverage and transaction outcomes remain unknown. |
| **Beautix Master — Provider-side companion app in the Beautix product family** ([Master app](https://play.google.com/store/apps/details?id=com.beautixmaster)) | App description advertises bookings, calendars, clients, income, PIN/biometric login and MyID. Its “What’s new” says **“MyID verification is now optional.”** **Medium** for the store description and update note. | The description still describes MyID as part of getting started while the latest update says optional. What MyID verifies, whether data is retained, and what any verification badge means are unknown. The provider app is part of the Beautix family, not evidence of an independent competitor. No real identity check or provider workflow was attempted. |
| **Masters UZ — Direct competitor in beauty-provider tools and booking requests** ([site](https://masters-app.uz/), [provider app](https://play.google.com/store/apps/details?id=uz.mastersuz.app)) | Site shows provider profiles, portfolios, services/prices, reviews and a request flow. Google Play listing shows update date 2026-10-09 and “What’s new” describes completing/cancelling bookings and requesting a review through a one-time link after a completed booking. **Medium**; public and app-store descriptions. | App Data Safety declares no data collected, while the description advertises a client database with contact details and visit history; the scope (e.g. local versus server data) is unclear. Review authenticity, provider credential checks, post-trial price, complaints and completed booking behavior are unverified. |
| **Tadbirkor Ayol / IBWA — Potential partner; limited substitute for business networking** ([Uzbek page](https://ibwa.uz/uz), [Russian page](https://ibwa.uz/ru)) | Pages describe a women’s business association, member networking/directory and activities; the Uzbek/Russian content reports a 20,000-member digital platform and 35 years of support. **Medium** for what the association states. | Scale, active membership, directory completeness and member outcomes are self-reported. Membership is not provider verification. The reviewed public join page’s policy links were placeholder anchors; substantive policy, deletion and contact-handling details were not verified. |
| **HAMROH — Potential partner for women’s entrepreneurship support** ([about](https://www.hamrohingiz.uz/en/biz-haqimizda), [program application](https://www.hamrohingiz.uz/en/oquv-dasturida-ishtirok-etish), [privacy policy](https://www.hamrohingiz.uz/en/privacy-policy)) | Public pages describe entrepreneurship support and publish program totals. The application page visibly requests identity/contact/residence and other program information; the privacy policy identifies the operating company and processing-policy text. **High** for visible fields/policy; **Medium** for program statements. | Published application, funding and participant figures were not independently audited. No form was submitted. Collection of JSHSHIR, birth date, business identifiers and financial/business details merits qualified privacy/legal review before any claim about suitability or compliance; this audit makes no legal conclusion. |
| **EMPOWER Women — Substitute in entrepreneurship education** ([home](https://womenempower.uz/uz), [about](https://womenempower.uz/uz/about), [results](https://womenempower.uz/uz/results)) | Pages describe free learning and publish 246 registrations, 204 completions and approximately 130 masterclass participants; the about page states the project period ended 2026-11-30. **Medium**, program-reported. | Outcomes and completion definitions were not independently validated. The homepage retains course-registration language after the stated project end; whether new enrollment is open, course access continues or the page is archival is unknown. |
| **Ustabor — Direct competitor in home-repair/construction discovery** ([catalog](https://www.ustabor.uz/ru/catalog), [prices](https://www.ustabor.uz/ru/price), [request](https://www.ustabor.uz/ru/request), [FAQ](https://www.ustabor.uz/ru/faq), [privacy](https://www.ustabor.uz/ru/privacy), [rules](https://www.ustabor.uz/ru/rules)) | Public pages show specialist profiles, listed prices, category counts, a request form, FAQ/support guidance, privacy terms and a public offer. **High** for page/policy display. | Displayed specialist counts and reviews are not verified active supply or transaction evidence. Request submission, lead routing, payments, platform fees, review eligibility, cancellation and complaint resolution were not tested or fully established. |
| **Tezkor Xizmat — Direct competitor in home-service dispatch** ([site](https://tezkor-xizmat.uz/), [customer app](https://play.google.com/store/apps/details?id=uz.tezkorxizmat.clientapp), [partner app](https://play.google.com/store/apps/details?id=uz.tezkorxizmat.masterapp)) | Website states current availability in Qo‘qon, displays three current service directions and describes assignment, live tracking and itemized payment. Android client listing was updated 2026-12-17 and describes a broader list of service categories, verification, chat and invoicing; the provider app describes fixed per-order fees. **Medium** for published claims. | Current site categories and store-description categories differ; actual supply and coverage were not tested. Store descriptions and site claims about verification, billing, provider fees and ratings are not independent evidence. The amount, settlement and dispute/cancellation process remain unknown. |
| **Profi24 — Direct competitor in provider discovery, based on publisher description** ([Google Play](https://play.google.com/store/apps/details?id=hc.elite.profireborn)) | Listing describes specialist search and asserts due diligence, review screening and blocking for sufficient complaints. **Low** for trust/performance claims; app-store-declared. | No corroborating first-party public workflow, policy, fee schedule, provider evidence standard, appeal process or transaction was found in the cited source set. Treat “guarantee” and screening language as promotional claims, not verified outcomes. |
| **OLX Uzbekistan — Substitute for broad listings and direct contact** ([homepage](https://www.olx.uz/)) | Homepage visibly exposes categories including goods, property, transport, business/services and jobs. **High** for the public category menu. | The cited homepage does not establish identity checks, category-level liquidity, transaction protection, service-quality outcomes or whether users want an integrated multi-domain platform. Detailed provider and payment workflows were outside this source set. |

## 5. Verified Facts

“Verified” in this section means the linked source returned the stated content on the audit date, or that a dated API response contained the value. It is not independent validation of a platform’s underlying operations.

| Narrow fact observed | Evidence and confidence | Interpretation boundary |
|---|---|---|
| The World Bank API response was last updated 2026-12-16, returned 89.50550079 for 2024, and returned `null` for 2025. | [World Bank indicator API](https://api.worldbank.org/v2/country/UZB/indicator/IT.NET.USER.ZS?format=json); **High** for the API response. | It does not validate DataReportal’s October 2026 estimate for that same period. |
| DataReportal’s Digital 2027 Uzbekistan page reports 33.9 million internet users and 89.5% penetration, and includes warnings about revisions, source changes and comparability. | [Digital 2027: Uzbekistan](https://datareportal.com/reports/digital-2027-uzbekistan), [notes on data](https://datareportal.com/notes-on-data); **High** for page content, **Medium** for the underlying estimate. | A secondary estimate; not unique users for an O‘zbekoyim audience, demand or willingness to pay. |
| The National Statistics Committee page dated 2026-12-18 reports rental services of UZS 13 trillion for January–October 2026, up 9.2% year-over-year. | [Committee release](https://stat.uz/en/press-center/news-of-committee/71449-volume-rental-services); **High** for the official release. | A narrow national services statistic; not O‘zbekoyim TAM or a basis for launch-city selection. |
| SERCAT’s homepage shows both 140/26 and 127/18 counts, and its catalog page exposes category and listing filters. | [Homepage](https://sercat.uz/), [catalog](https://sercat.uz/catalog); **High** for page content. | Counts conflict; neither is selected as correct, and neither implies unique active providers. |
| SERCAT publicly displays Standard and Pro prices of UZS 25,000 and UZS 55,000/month. | [Plans](https://sercat.uz/plans); **High** for displayed prices. | No adoption, contract, tax, fee deduction or provider-value evidence. |
| The HAMROH program application page displays fields including date of birth and JSHSHIR. | [Application page](https://www.hamrohingiz.uz/en/oquv-dasturida-ishtirok-etish); **High** for fields visible without submitting the form. | No submission was made; this is not a legal or security assessment. |
| Hovlee, Beautly, Beautix, Masters UZ and Tezkor Xizmat app-store entries expose publisher text and stated update/version dates, which differ substantially in recency. | See [competitor source register](COMPETITOR_WORKFLOW_AUDIT.md#12-evidence-register); **High** for displayed dates. | Recency alone does not prove accuracy, adoption or implementation. |

## 6. Unverified Claims

The following items should be reported only as publisher-, organization- or app-store-declared unless independently corroborated:

- **User/provider scale, audience and outcomes:** Beautix’s “10,000+ Happy Clients,” “500+ specialists,” “98% satisfaction” and “2.5K reviews”; IBWA’s stated 20,000 businesswomen; HAMROH’s applications/funding/program totals; EMPOWER’s enrollment/completion totals; Mohirdev’s “50,000+” learners and course count; SERCAT’s provider/review counts; and Ustabor’s displayed specialist counts. These metrics have different definitions and periods, and none was independently audited here.
- **Market share, active users, revenue, retention and demand:** No reliable source was found for these measures for the cited competitors. No store-download figure is interpreted as active users, retention or market share.
- **Quality and verification:** “Verified” or “checked” badges, MyID checks, administrator review, legal due diligence, member status, ratings and published reviews have no common standard across the reviewed platforms. The evidence required, scope, renewal, appeal and relationship to quality are unknown.
- **Operational capability:** Published booking, live queue, dispatch, payment, invoice, CRM, analytics, staff management, deletion and complaint features have not been exercised end-to-end. Treat app-store and website descriptions as claims.
- **Fees and monetization:** Xizmat describes a small fee on successful bookings but gives no amount/formula in the cited listing; Tezkor Xizmat describes a fixed amount per accepted order but provides no rate card; other advertised tiers are not evidence of adoption or provider willingness to pay.
- **Primary research hypotheses:** The market baseline’s possible fragmentation, trust gaps, provider burden and value of a shared account remain hypotheses. Competitor coverage does not demonstrate that users experience these as problems.

## 7. Outdated or Weak Sources

| Source or claim | Audit finding | Recommended treatment |
|---|---|---|
| Hovlee Android and Apple listings | Both cited listings show 2025 update/version dates, while the website pages are current as retrieved. | Use the current website for current public statements; treat store-based feature, privacy and language claims as stale/version-specific until rechecked with a current listing or user research. |
| SERCAT profession/category counts | Both 140/26 and 127/18 appear on the same current homepage. | Preserve both values and the conflict; do not choose a value or calculate market supply from either. |
| Beautly geographic coverage | Android app says currently Tashkent; Apple “What’s new” says salons countrywide. | Record the conflict and ask about actual live coverage; do not claim national availability. |
| Beautix / Beautix Master MyID wording | Master description says verify via MyID in onboarding; its latest “What’s new” says MyID is optional. | The latter is the latest publisher note, but the actual policy, evidence level and current onboarding behavior remain unknown. |
| Tezkor Xizmat current scope | Website says Qo‘qon and three current service directions; current Android description lists a broader range. | Treat category/coverage difference as unresolved product-scope evidence, not proof that all categories are live. |
| Hovlee privacy declarations | Website policy describes personal-data processing; 2025 store declarations say no data collected. | Scope and freshness may differ between app and website; do not call either a security failure or resolved privacy truth without clarification. |
| Masters UZ privacy declarations | Store Data Safety says no data collected, while app text advertises client contact/history management. | The distinction between locally stored, account-linked or server-collected data is unclear; publisher clarification and technical evidence would be required. |
| DataReportal population/digital figures | 2027-series page reports estimates using multiple sources and warns that revisions/method changes can affect comparability. | Keep publication/measurement period and caveats beside each figure; do not mix years or call the estimate primary data. |
| World Bank internet-use series | API’s latest non-null value returned here is for 2024; 2025 is null. | Do not describe 89.5% as a World Bank 2026 estimate. |
| Company/organization metric claims | Beautix, IBWA, HAMROH, EMPOWER, Mohirdev and others publish numbers without independent verification in the audited source set. | Attribute each number to its publisher and date; omit from market sizing and avoid cross-platform comparison. |

All 56 URL targets returned readable page content during retrieval; no retrieval failure was reported for the cited set. Some content is dynamic, requires client-side rendering, or may change without notice. This finding is a point-in-time check, not a guarantee of continued availability or a formal HTTP uptime audit.

## 8. Competitor Workflow Evidence Gaps

The reviewed public sources establish that many platforms **describe** consumer discovery and provider-management workflows. They do not establish that the real user journey is successful. No authenticated flow or transaction was tested.

| Journey area | What public sources can show | What remains untested |
|---|---|---|
| Consumer search and comparison | Public categories, some filters, profile/listing fields, published prices and language controls | Search result relevance, completeness, availability, accessibility, localization quality and whether displayed information is current |
| Contact, booking, application or order | Public CTA/forms and publisher descriptions of steps | Actual confirmation, provider response time, abandonment, whether the provider receives/accepts a lead, and completion rates |
| Payment, cancellation and refunds | Published price/fee/policy statements where available | Real checkout, settlement, deposits, chargebacks, cancellation handling, refund timeliness and disputes |
| Provider onboarding | Registration routes, app descriptions and application-page fields | Identity/business/credential checks, reviewer standards, rejection/appeal, time/cost, operational support and successful activation |
| Provider operations | Advertised calendars, queues, staff, CRM, reports, dashboards and promotion tools | Feature completeness, reliability, data export, workload saved, usability, service boundaries and actual provider adoption |
| Trust and moderation | Labels, ratings, review policies or publisher assertions | Review eligibility/authenticity, manipulation handling, verification evidence and expiry, complaint response, escalation and enforcement |
| Privacy and security | Public policies and app-store declarations | Technical data flows, actual retention/deletion, access controls, breach handling, processor contracts, encryption implementation and app/web scope |
| Mobile and language | Store listings and visible language choices | Current version parity, feature parity, translations, low-bandwidth behavior, accessibility and regional device constraints |

Public pages can establish that a workflow is *advertised* or a control is *visible*. They cannot be treated as evidence that the underlying journey works or that a consumer/provider has achieved the described outcome.

## 9. Market Evidence Gaps

No evidence in the audited source set supports:

- A comparable count of active consumers, providers or organizations by service domain and region.
- Competitor market shares, revenue, retention, repeat use, conversion or cost of acquisition.
- A robust market-size estimate for O‘zbekoyim’s full multi-domain scope or any proposed MVP category.
- City-by-city availability and provider liquidity for the same domain, date and deduplicated provider definition.
- Consumers’ actual recent search, comparison, safety, trust, price or service-failure behavior across the ecosystem.
- Provider willingness to maintain another listing or dashboard, respond to leads, pay a subscription/fee, or share operational data.
- Consumer willingness to transact through one integrated service versus specialist platforms, social channels, referrals or offline alternatives.
- Whether missing competitor capabilities correspond to a real, frequent, consequential user/provider problem.
- A valid comparison of self-reported scale figures, which use different definitions, dates and denominators.

The DataReportal and World Bank figures are context only. Rental-service turnover is not an online-services TAM. Government vacancy portals, classifieds, education, healthcare, events and commerce sites show public alternatives; their existence does not prove that the target audience needs a new integrated platform.

## 10. Consumer Interview Questions to Validate

Use the approved **draft** guide in [STAGE_2_PRIMARY_RESEARCH_PROTOCOL.md](STAGE_2_PRIMARY_RESEARCH_PROTOCOL.md) as the governing source. The prompts below are evidence gaps, not a new recruitment authorization. Only adult interviews may be considered under the current draft; owner review of protocol, invitation, consent and data handling is required first.

1. Thinking about the most recent time you needed a product, service, course, job/opportunity, event or other support, what did you do first and what happened next?
2. Which channels or platforms did you actually use, and what made you switch between them?
3. What information did you need to compare options (for example price, terms, location, availability, credentials, reviews or language)? What was missing or hard to trust?
4. Did you contact, book, apply, order or pay? What was confirmed, and what outcome did you receive?
5. What caused delay, extra effort, uncertainty, cancellation or abandonment? What workaround did you use?
6. Which public trust signals (such as a badge, rating, review or identity check) influenced your decision, and what did you understand that signal to mean?
7. Were any prices, deposits, fees, eligibility rules or cancellation terms unclear? Ask only about the participant’s experience; do not solicit financial or sensitive records.
8. Did language, device access, location, connectivity or accessibility affect the journey?
9. How often does a similar need arise, as best the participant can recall, and what do they currently prefer about the method they use?
10. What would make the next experience measurably easier or safer, and what would make a new service untrustworthy or not worth using?

Do not pitch a unified platform or treat hypothetical interest as demand. Ask for recent behavior and outcomes, retain counter-evidence, and avoid identifying provider names or sensitive personal histories.

## 11. Provider Interview Questions to Validate

Use the provider guide in the [primary research protocol](STAGE_2_PRIMARY_RESEARCH_PROTOCOL.md). These questions are for future owner-approved adult exploratory interviews only; do not contact providers as part of this audit.

1. Tell me about the most recent time you sought a customer, student, attendee, applicant or participant. What did you do, and what was the result?
2. Which channels bring useful inquiries today? How much work is required to maintain each one?
3. Where do inquiries stop, become unsuitable, or fail to convert into a completed service/product/course/event/opportunity?
4. How do you currently publish and update prices, terms, schedules, availability or eligibility? What questions are repeated?
5. How do you handle the operational steps after discovery: response, qualification, booking/order, attendance/delivery, payment and follow-up?
6. What tools, records, staff roles or locations are involved? Which tasks create the most avoidable effort?
7. What evidence do consumers expect before engaging, and what identity, business or qualification checks are appropriate for the provider’s domain?
8. What would make a new listing or management tool worth maintaining? What would make you reject it?
9. What information about your business or customers would you not want to share, and what permission or access controls would you require?
10. How do you judge whether a channel has brought a useful outcome? Which figures are currently available, and what would be misleading?

Do not propose a fee or commission. Record providers’ own stated criteria, distinguish actual use from opinion, and do not request customer, patient, student or employee identities.

## 12. Research Limitations

- This is a point-in-time desk audit of public content, not field research, product testing, financial analysis or a legal/security review.
- Several platforms supplied only app-store text or marketing pages; first-party and store text can be inaccurate, stale, incomplete or scoped differently.
- Public content changed during the audit and may be personalized, dynamic, localized or inaccessible to other users.
- Some source pages were retrieved as text rather than rendered on a mobile device; visual, accessibility and interaction behavior were not comprehensively tested.
- A visible listing, review, price or count may be stale, duplicated, promotional or unavailable by the time a user acts.
- “Unknown” means not established by reviewed sources. It does not mean a platform lacks a feature or policy.
- Competitor inclusion is not a complete census and does not narrow O‘zbekoyim’s vision beyond the 12-category ecosystem.
- No participants were contacted, no interviews/surveys/fieldwork were conducted, and no participant data or findings were created.
- The secondary research does not authorize outreach, fieldwork, Stage 3, MVP selection or coding.

## 13. Recommended Next Actions

1. Obtain owner review of the existing draft [research protocol](STAGE_2_PRIMARY_RESEARCH_PROTOCOL.md), [participant information sheet](PARTICIPANT_INFORMATION_SHEET.md), [recruitment invitations](RECRUITMENT_INVITATION.md) and [data-handling plan](RESEARCH_DATA_HANDLING_PLAN.md). Resolve consent, contact, storage/access, retention/deletion and interviewer-responsibility decisions before any recruitment.
2. After explicit owner approval, conduct consent-based adult consumer/provider interviews using the existing protocol. Seek recent episodes, current alternatives, actual outcomes, trust criteria, provider operations and disconfirming evidence; do not turn comments into market prevalence estimates.
3. Keep the SERCAT, Beautly, Beautix/MyID, Hovlee privacy, Masters UZ data-safety, EMPOWER post-term access and Tezkor Xizmat scope conflicts as explicit questions. Follow up only through public, non-transactional sources or approved interviews; do not create accounts or leads without authorization.
4. For any future market-sizing work, define each metric, date, geography and unique/active denominator first; use comparable independent sources and avoid combining platform counts with government or app-store figures.
5. Preserve the full ecosystem vision while comparing evidence by user outcome and domain. A feature absent from a competitor is not a product opportunity until a repeated user need and a provider-side constraint are evidenced.
6. Keep Stage 2 open until its acceptance evidence and owner review are complete. Do not select an MVP category, launch city, transaction model, monetization model or KPI target from this desk audit.

## 14. Sources and Cross-References

The audit’s source inventory is the combination of:

- [STAGE_2_MARKET_AND_COMPETITOR_RESEARCH.md — Sources](STAGE_2_MARKET_AND_COMPETITOR_RESEARCH.md#12-sources): 11 external source URLs for the market baseline.
- [COMPETITOR_WORKFLOW_AUDIT.md — Evidence register](COMPETITOR_WORKFLOW_AUDIT.md#12-evidence-register): 29 grouped evidence IDs containing 45 distinct external source URLs.
- [STAGE_2_PRIMARY_RESEARCH_PROTOCOL.md](STAGE_2_PRIMARY_RESEARCH_PROTOCOL.md): draft adult-only consumer/provider interview procedures and safeguards.
- [PROJECT_STATUS.md](../PROJECT_STATUS.md), [PROJECT_EXECUTION_ROADMAP.md](../PROJECT_EXECUTION_ROADMAP.md) and [OPEN_DECISIONS.md](../OPEN_DECISIONS.md): persistent project gates and decision status.

The following decisions remain `PROPOSED` and unchanged: **DEC-001, DEC-002, DEC-003, DEC-015, DEC-016 and DEC-026**. Stage 1 remains `COMPLETED` (approved strategic foundation only), Stage 2 remains `IN_PROGRESS`, Stage 3 remains `NOT_STARTED`, and coding remains unauthorized.
