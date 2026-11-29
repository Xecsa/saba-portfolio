# Real estate industry design research: Wealth House

Discovery research for the website of Wealth House, a real estate brokerage in Dubai (Buy, Sell, Rent, Mortgage). The site's main job: help people **browse property listings** and **view property details**.

Method: the five discovery steps from CST3180 Week 1 (Introduction to User Experience), followed by triangulation.

Evidence tags: **[Verified]** cited source · **[Observed]** current Wealth House home page (Nov 2026) · **[Assumption]** to validate with users · **[Recommendation]** design response.

## 1. User experience: users, needs, values, abilities, limitations, business goals

**Users**
- Overseas investors buying for rental yield [Assumption]
- Families relocating to Dubai for work [Assumption]
- High-net-worth buyers of villas and branded residences [Observed: listing inventory]
- Tenants who need a home fast [Observed: reviews mention keys within 24 hours]
- Owners and landlords who want to sell or let [Observed: Sell nav item]
- Wealth House agents who share listing links with clients [Assumption]

**Needs:** see only homes that fit budget, area, type and bedrooms; real photos, size, price, ready or off-plan status; location context (map, community, commute, schools); a named agent quickly, often via WhatsApp; shortlist, compare and share; for off-plan, handover date and payment plan.

**Values:** trust that the listing is real and available; speed and responsiveness [Observed: recurring theme in reviews]; transparent price, fees and service charges; discretion at the luxury end.

**Abilities:** comfortable searching online (43% of US buyers' first step was looking at properties online [Verified: NAR 2024]); mobile use (69% of US buyers used mobile or tablet [Verified: NAR 2024]); familiar with big portal patterns [Assumption].

**Limitations:** unfamiliar with Dubai areas; think in other currencies and sq m; time zones; English as a second language; older buyers (US median buyer age 56 [Verified: NAR 2024]); slow networks vs a heavy video hero.

**Business goals:** qualified enquiries (call, WhatsApp, form); showcase premium inventory and brand; win seller and landlord listings; route leads to the right agent; comply with Dubai advertising rules (DLD Madmoun QR code on ads [Verified: Dubai Media Office 2023]).

US NAR figures are a stand-in until Dubai data is available.

## 2. Factors influencing UX

| Factor | For a listing site | Seen today [Observed] | Design response [Recommendation] |
|---|---|---|---|
| Useful | Every listing answers price, size, beds, location, status | Cards show name and a number with no currency or size | Card fact line: AED price, beds, baths, sq ft, area, Ready/Off-plan |
| Usable | Search, filter, sort, go back without losing place | Carousels, no search or filters; contact form opens email app | Hero search, persistent filters, in-place enquiry form |
| Desirable | Calm premium look; homes look their best | Strong brand: navy, serif, video | Keep brand; lead with quality photos (41% of US buyers rate photos "very useful" [Verified]) |
| Findable | On site (search, map) and off site (Google, shared links) | No individual listing pages | One URL per property with link preview; area pages |
| Accessible | Screen reader, keyboard, low vision, older users, slow networks | Autoplay video hero, image-only carousels | WCAG 2.2 AA baseline, alt text, pause control, captions, light pages |
| Credible | Home is real, price current, broker licensed | Strong 5-star reviews naming agents | DLD permit QR, updated date, agent licence and photo on each listing |
| Valuable | Visitor gets closer to a home; business gets a qualified lead | Not measured | Track listing view to enquiry, time to first reply |

## 3. Understanding use

- **Users and uses:** needs (a fitting shortlist, fast), abilities, capabilities (budget, mortgage eligibility, visa status), interests (lifestyle, views, schools, yield), activities (scroll, filter, open, compare, save, share, ask).
- **Environments:** phone in short bursts; overseas desk late at night; car between viewings in bright sun; sofa, deciding with a partner over WhatsApp.
- **Capture and communicate:** Miro affinity map, personas, empathy maps, journey map (browse to enquiry), task flows, usability video clips.
- Understanding feeds a loop: understand, prototype, test, repeat.

## 4. Sources of understanding

**Study real users:** contextual interviews (5 to 8 recent Dubai buyers and tenants); agent shadowing (2 to 3 agents); competitive usability test on two portals (5 people); enquiry log review (3 months); analytics baseline.

**General theories:** Hick's law (prioritise filters); recognition over recall (filter chips, recently viewed, saved searches); cognitive load (one consistent card); Fitts's law (large Call and WhatsApp targets); Gestalt proximity (one fact line); web credibility (real photos, named people, licensing); visibility of system status (result counts, reserved/rented states).

**Proto-personas [Assumption]:** the remote investor; the relocating family; the discreet luxury buyer; the urgent tenant.

**Desk research [Verified]:**
- 51% of US buyers found their home through online search; 29% through an agent (NAR 2024).
- 41% / 39% / 31% found photos / detailed property information / floor plans "very useful" (NAR 2024).
- 88% bought through an agent or broker (NAR 2024).
- From 24 April 2023, Dubai real estate ads must carry the DLD Madmoun QR code so customers can verify the ad is RERA-approved and whether the property is sold or rented (Dubai Media Office).
- A 2022 benchmark of five US listing sites found filter and sort problems on all five and common "inaccurate/untrustworthy information"; quality images and neighbourhood information were key drivers (MeasuringU 2022).

## 5. What to look for

- **Target users and abilities:** investors, families, luxury buyers, tenants, sellers, landlords; varied ages, languages and units.
- **Activities, sequences, tasks:** Buy/Rent → area → budget and beds → scan cards → open details → photos → map → save/share → contact agent → viewing. Spread over days and devices. Off-plan adds developer, handover, payment plan.
- **Information flows:** owner/developer → agent → DLD permit → CRM/feed → website and portals; visitor → enquiry → agent → viewing → offer. Risk: channels out of sync.
- **Objects:** listing card, gallery and video, floor plan, map, brochure, permit QR, WhatsApp [Assumption: main contact channel], mortgage calculator.
- **Physical environment:** sunlight glare, roaming data, shared screens, on-site comparison.
- **Organisation and roles:** leadership, listing agents, marketing/admin; external RERA/DLD, developers, portals, banks.
- **Problems → opportunities:** no currency/size → fact line; no search → hero search + results with map; no detail pages → shareable details page; mailto form → in-place enquiry + WhatsApp/Call; stale listings → permit QR + updated date + named agent; unfamiliar areas → area guides and map.

## Live site analytics (Framer, 30 Aug to 28 Nov 2026) [Verified]

The first draft of the site was built around April 2026, designed in Figma and taken live on Framer.

A "visit" is one visitor on one day. Small numbers: read as direction, not proof.

- 366 daily unique visitors, 740 page views (~2 per visit), 73% of visits see one page only.
- 56% of visitors on mobile. Mobile: 76% single-page visits, median 34s. Desktop: 68%, 54s.
- 91% of visits start on Home. Only 10% reach any property page, 9% the Buy/Rent listings, 12% the Contact page. Only 1 visit saw both a property and Contact.
- 0 form submissions, 5 Call/WhatsApp taps in 90 days.
- Sources: direct 169 visits (78% bounce), Google 84 (54%), Instagram 76 (71%), Facebook 33 (97%).
- Countries: UAE 53%, USA 18%, India 7%. 89% English browsers.
- 29 properties viewed 97 times; galleries open on a separate page (43 views).

Implications [Recommendation]: search and real listings on Home; contact on every property page with the listing attached; send enquiries in place plus WhatsApp; link social posts to the exact property; mobile first; gallery inside details page; add tracking IDs and a listing-to-enquiry funnel.

## Merged from the CST3180 discovery report

- Problem statement [Assumption]: buyers and renters need an efficient, trustworthy way to discover and evaluate properties; incomplete info, hard search and doubts about listings stop them contacting an agent.
- Three questions: Is it suitable for me? Do I have enough accurate info? What do I do next?
- Journey: Discover > Filter > Explore > Details > Enquire.
- User groups [Assumption]: renters, buyers, investors.
- Priorities: Useful, Usable, Credible essential; Findable, Accessible, Desirable high.
- Competitors: Bayut (TruCheck) and Property Finder (Verified): filters, map, photos, floor plans, save, alerts, agent contact.
- Methods: 6-9 interviews, 4-6 contextual observations, 30-50+ questionnaire, 5-6 competitor task evaluations, 2-3 staff interviews.
- Five hypotheses: hard to find relevant properties; missing info; doubts about accuracy; hard to compare; unclear next step.
- IA: Home > Results > Property details > (Save/share) > Contact agent.

## Triangulation plan

Observation (what people do) + interviews (why) + short bilingual questionnaire (how many), plus live analytics after launch. Example: test "WhatsApp is the preferred contact channel" against enquiry logs, interviews and the questionnaire.

## Implications (hypotheses to prototype)

**Listing card:** photo with save; AED price with currency toggle; beds, baths, sq ft; area linked to guide; status chips; WhatsApp and Call.

**Details page:** gallery, video, floor plan; price, facts, location, status above the fold; sticky contact bar with named agent; description and amenities; map and neighbourhood; costs (service charge, payment plan, mortgage estimate); trust (permit QR, reference, updated date); similar homes.

## Open questions for Wealth House

Which buyer group brings most revenue? Where does listing data live? Which languages, and is Arabic needed at launch? How do leads arrive and how fast do agents reply? How much off-plan vs ready stock?

## Sources

- NAR (2024). 2024 Profile of Home Buyers and Sellers, Highlights. https://nar.realtor/sites/default/files/2024-11/2024-profile-of-home-buyers-and-sellers-highlights-11-04-2024_2.pdf
- NAR (2024). The top 10 highlights from NAR's 2024 Profile. https://www.nar.realtor/blogs/economists-outlook/the-top-10-highlights-from-nars-2024-profile-of-home-buyers-and-sellers
- Government of Dubai Media Office (2023). DLD Madmoun barcode check. https://mediaoffice.ae/en/news/2023/april/18-04/dubai-land-department-barcode-check
- MeasuringU (2022). UX and NPS Benchmarks of Real Estate Websites. https://measuringu.com/real-estate-benchmark-2022/
- usability.gov. User Experience Basics. https://www.usability.gov/what-and-why/user-experience.html
- CST3180 User Experience Design, Week 1 lecture slides.
- Framer Analytics, Wealth House website, 30 Aug to 28 Nov 2026.
- NN/g, Triangulation: https://www.nngroup.com/articles/triangulation-better-research-results-using-multiple-ux-methods/
- NN/g, Filter categories vs. values: https://www.nngroup.com/articles/filter-categories-values/
- W3C, WCAG 2.2: https://www.w3.org/TR/WCAG22/
- Bayut TruCheck: https://www.bayut.com/mybayut/trucheck-bayut-uae
- Property Finder verified listings: https://www.propertyfinder.ae/blog/propertyfinder-ae-sets-industry-benchmarks-with-the-release-of-verified-listings

## Phase 3: User research & requirements gathering (Nov 2026)

Status: plan ready, fieldwork next. Requirements v0.1 are tagged with the evidence they rest on today.

**Goals and hypotheses**
1. Why do 73% leave after one page? Hypothesis: the home page doesn't show homes fast enough on a phone.
2. Why don't property viewers get in touch (1 property→contact visit, 0 form sends)? Hypothesis: contact is too far away and the form opens email.
3. What do visitors from abroad (47%) need to trust a listing? Hypothesis: proof it's real, their currency, an updated date.
4. How do people expect homes to be grouped? Hypothesis: area first, then buy or rent, then budget.

**Methods:** analytics (done; add event names and a funnel), survey (30 to 50+, 10 questions), semi-structured interviews (6 to 9), contextual inquiry (3 to 4 people plus 1 agent), staff group session, open card sort (~15 people), competitor tasks (5 people). A finding is Verified only when two methods agree.

**Requirements v0.1**
- Functional: F-01 search from the home page; F-02 filters with a live count; F-03 media on the property page; F-04 one-step contact (WhatsApp, call, enquiry without opening email); F-05 social posts open the exact property; F-06 save and share (Should).
- Data: D-01 price (AED), specs, community, status, reference number, DLD permit QR code, updated date; D-02 currency conversion (Should); D-03 international phone numbers, plus the listing ID on each enquiry; D-04 named button events and a funnel.
- User: U-01 novice to frequent users, using portal terms; U-02 English first, Arabic if needed; U-03 agents update listings in the Framer CMS.
- Usability: UX-01 4 of 5 find a home and contact the agent in under 3 minutes on mobile; UX-02 SEQ score of 5.5/7 or higher; UX-03 mobile single-page share at or below 68%; UX-04 4 of 5 trust the listing.
- Environmental: E-01 sunlight readability, WCAG 2.2 AA; E-02 WhatsApp share preview; E-03 Figma to Framer, LCP of 2.5 s or less; E-04 lead ownership and reply time.

Conflict: full media on the property page vs speed on mobile data. Proposed fix: key facts and contact above the fold, media loaded lazily.

## Phase 5: Personas from behavioural variables (Nov 2026)

These are proto-personas v0.2, built with Cooper's seven steps. Each persona's position on the scales is an assumption until the interviews run.

**Behavioural variables:**
- motivation (somewhere to live ↔ investment)
- search location (in Dubai ↔ abroad; 47% of visitors are abroad)
- urgency (months ↔ days)
- Dubai market knowledge (first time ↔ seasoned)
- what decides it (price and yield ↔ lifestyle and area)
- trust (one agent ↔ verifies everything)
- device and channel (phone and WhatsApp ↔ laptop and email; 56% of visits are on mobile)
- who decides (alone ↔ family)

**Personas:**
- **David, 44, the remote investor (primary).** Goals: be sure a listing is real; know the full cost and likely rent in dollars; work with one responsive agent across time zones; shortlist without travelling.
- **Priya and Arun, 36 and 38, the relocating family (secondary).** Goals: pick the right community; agree as a family; move in on time.
- **Khalid, 52, the discreet buyer (secondary).** Goals: see only homes worth his time; keep the process private; have one trusted agent.
- **Sara, 29, the urgent tenant (secondary).** Goals: find something available now within budget and number of cheques; book a viewing the same day; avoid listings that are already gone.

**Gaps:** no seller or landlord persona yet. Interviews (P1 to P9) will place real people on the scales.

## Phase 6: Themes, epics and user stories (backlog v0.1)

Method: UX Library chapters 12 to 15 (themes, epics and user stories; writing user stories; INVEST; the UXI matrix). Built on the phase 5 proto-personas, so every story is a hypothesis [Assumption] until interviews confirm it.

**Persona-driven epics**
- David (primary): As a remote investor, I want to check a Dubai property fully from abroad, so that I can shortlist and deal with one agent without flying in.
- Priya and Arun: As a relocating family, we want to compare communities by school and commute and decide together, so that we move in on time with no surprises.
- Khalid: As a discreet buyer, I want a short, high-quality selection and a private line to one agent, so that I only spend time on homes worth it.
- Sara: As an urgent tenant, I want to see only available homes and book a viewing the same day, so that I can move before my job starts.

**Themes and stories** (traces in brackets)
- T1 Find a home: US-01 search from the home page (HTA 1, F-01) [Verified]; US-02 filter and see the count (HTA 2.1, F-02); US-03 map with schools and commute (HTA 2.2, new); US-13 social post opens that property (F-05) [Verified]
- T2 Trust a listing: US-04 permit QR and updated date (HTA 3.3, D-01, UX-04); US-05 photos, plan and video on the page (HTA 3.1, F-03); US-06 price in my currency, with fees (HTA 3.2, D-02) [Verified]
- T3 Reach the agent: US-07 WhatsApp the named agent (HTA 4.1-4.2, F-04, D-03, D-04) [Verified]; US-08 book a viewing today (HTA 4.3, new); US-09 private call back (F-04)
- T4 Decide together: US-10 share with a rich preview (F-06, E-02); US-11 save a shortlist (F-06)
- T5 Keep listings current: US-12 agent marks let or sold (U-03). Agents are not a persona yet (gap).

Full acceptance criteria, assumptions and dependencies are written for US-04, US-07, US-08 and US-10 on the case study page.

**INVEST changes:** split "contact and book a viewing" into US-07 and US-08 (Small); US-06 needs an exchange-rate spike (Estimable); US-09 kept at the bottom (Valuable, one persona, no evidence); "listings feel trustworthy" rewritten as US-04 with testable criteria.

**Build order:** 1) US-01, 05, 07, 12; 2) US-02, 03, 04, 08, 09, 10, 11, 13; 3) US-06 after the spike.

**UXI matrix:** stories per persona: David 8, family 10, Khalid 4, Sara 9. David stays primary (count is not priority); the family's own stories are all unverified and must be tested first. No persona is verified and nobody has been tested yet.

**Sprint 1 proposal:** US-01, 04, 05, 07, 12, 13.

## Phase 7: Scenarios and user journeys (draft v0.1)

Method: UX Library chapters 16 (Scenarios) and 17 (User journeys). Steps come from the task analysis and analytics; thoughts and emotions are hypotheses [Assumption] until interviews and tests supply quotes.

**Scenarios (one per persona, each doubles as a usability test task)**
- David: 11 pm in Texas, an Instagram post about a Dubai Marina 1-bed. Wants proof it's real, the cost in dollars, and an agent who replies. Task: "Find out if this flat is still available and ask the agent for a video viewing." (US-13, 04, 05, 06, 07)
- Priya and Arun: share an Arabian Ranches villa and a JVC townhouse over WhatsApp; compare schools and commute. Task: "Share two homes with your partner and decide which is closer to a good school." (US-10, 03, 11, 08)
- Khalid: Palm Jumeirah villas between meetings; wants three, not thirty, and a private call back. Task: "Narrow the villas to three and request a call back this evening." (US-02, 05, 09)
- Sara: available 1-bed in Business Bay, up to four cheques, viewing today. Task: "Find an available one-bed in Business Bay under your budget and book a viewing for 6 pm." (US-01, 02, 12, 08). Number of cheques is a candidate new data field.

**Scenario map (David):** five steps with questions, evidence comments and ideas; every idea maps to an existing phase 6 story.

**Use case:** actors Visitor, Agent, Marketing. Use cases: search listings, view property (extended by verify permit, share listing), contact agent (extended by book viewing), update listing. Agents and marketing are users not yet interviewed.

**Current journey (David):** Discover → Search → Judge → Contact, 8 steps. Lows at landing on the home page instead of the flat (Instagram 71% single-page visits [Verified]), the separate gallery page [Observed], price only in AED, and the enquiry form opening an email app (0 sends in 90 days [Verified]); he leaves for Bayut.

**Future journey (David):** with US-13, 04, 05, 06, 07, 08 the line stays high until he waits overnight for a reply. New backlog item: a service target for agent reply times to overseas enquiries, owned by leadership, checked in the staff session.

**Next:** run the scenarios as test tasks; replace hypothesised emotions with real quotes; draw journeys for Sara and the family; take the journeys into information architecture and wireframes.

## Phases 8 to 16 (weeks 8 to 21): design rules, workflow and evaluation

Method: UX Library chapters 18 to 26. All based on desk research, analytics and earlier phases; nothing here has been tested with users yet.

- **Phase 8, Memory and attention:** eight design rules. Key facts in five chunks (price, layout, where, status, proof); price first and action last on cards; recently viewed and last search (recognition over recall); listing reference carried into WhatsApp; post-enquiry confirmation to avoid post-completion error; only the permit badge and WhatsApp button "pop out"; animated result count against change blindness; no pop-ups.
- **Phase 9, Design thinking and workflow:** case study mapped onto the five stages and the double diamond (empathise not finished: interviews not run). Navigation model: Home, Buy, Rent, Off-plan, Areas (new), Saved (new), About and agents. Storylines and wireframe outlines for the home and property pages. Wireflow for David's future journey; fidelity plan sketches → Figma wireframes → clickable mock-up.
- **Phase 10, Patterns:** search with autocomplete (US-01), filter with live count (US-02), details-view gallery (US-05), sticky contact bar (US-07, 09), breadcrumbs (US-13), steps left for viewing booking (US-08). Bottom navigation bar rejected for a mostly single-visit site.
- **Phase 11, Norman:** property page reviewed for consistency, affordances, feedback, visibility, constraints and mappings. Biggest break: the Enquire button's affordance and feedback (opens email; 0 sends in 90 days).
- **Phase 12, Emotion:** visceral, behavioural and reflective goals; Hartson's four affordances applied to the WhatsApp button; Plutchik scores for David's journeys, today -9 vs +9 with the backlog [Assumption]; Jordan's pleasures per persona.
- **Phase 13, Social:** visible named agent, licence and reply time (visibility, awareness, accountability); honest signals only, no fake activity counts; privacy for Khalid. Clark and Brennan's grounding constraints applied to WhatsApp, phone, email form, video viewing and in person; the listing reference as shared common ground.
- **Phase 14, Inclusion:** exclusion audit (perceptual, cognitive, motor, access): contrast and text size, status not by colour alone, alt text and list alternatives, plain-language explanations, 44 px targets, light pages for mobile data, call and in-page form beside WhatsApp.
- **Phase 15, Usability testing:** plan v1.0. Formative, remote moderated on participants' phones plus two in Dubai, 8 participants (2 per persona, at least 2 abroad, 1 assistive-technology user). Hypotheses from UX-01, UX-02, UX-04. Five tasks from the phase 7 scenarios; SEQ per task, SUS, trust rating; think aloud and cooperative probes. Results template left empty until run.
- **Phase 16, Inspection:** first heuristic evaluation by one evaluator (needs 2 to 4 more): Enquire button and social landing page severe; gallery and AED-only price repeated; missing permit/date minor. Cognitive walkthrough of "ask the agent about the flat in the post" on today's site fails at landing, Enquire and sending. Both inspections point at sprint 1 stories US-07 and US-13.

## Phase 17: pages to build

Page spec v0.1, drawn only from phases 1 to 16. Twelve pages and states in three waves:

- **Wave 1 (sprint 1, Must):** Home (search in 10 s, recently viewed chips, featured homes with permit badge), Results for buy and rent (cards with price first, live-count filters in wave 2, 30-day stale listings hidden), Property page (breadcrumbs, gallery in place, five key-fact chunks with permit QR and updated date, named agent with reply time, sticky WhatsApp/Call/Share bar, in-page enquiry with any country code, named events), Enquiry sent state, Listing no longer available state, Contact, and the agents' listing editor in the Framer CMS.
- **Wave 2:** Book a viewing (3 steps, Should), Off-plan projects and project page (Should; payment plan and handover date are assumptions), About and agents (Must; RERA licence, languages, reply time).
- **Wave 3 (Could, only if interviews confirm):** Area guides and community guides (US-03), Saved shortlist on the device with no account (US-11).
- **Every page:** simple header menu (no bottom bar), footer with licence and privacy notice, English with portal terms, WCAG 2.2 AA, 44 px targets, only permit badge and WhatsApp in strong colour, Core Web Vitals good, no pop-ups or fake activity counts, rich link previews, named tracking events.
- **Removed:** separate gallery pages, the email-app Enquire button, social links to the home page.
