# Tilaok: Project Overview and Pitch Defense Brief

**Group 4 · 4ISC · Technopreneurship Final Group Project**
**Classroom defense:** Thursday, December 3, 2026
**Techno Festival (if endorsed):** Wednesday, December 9, 2026

Sources: `sources/week4-spec.pdf` (our Week 4 submission, **updated version dated Dec 1, 2026**), `sources/project-brief-rubric.pdf` (project brief), `sources/elevator-pitch-guide.pdf` (defense guide). The earlier Week 4 version is kept as `Documents/OLD_Copy of week 4 techno.pdf`.

> **Updated Dec 1, 2026 to match the new Week 4 chapter.** The new chapter now includes per-hen QR tagging, live weather, eight MVP features (F1 to F8) and the working prototype as the MVP. The old Part 2B (group-chat additions) is now folded into Part 2. For the full list of changes, see **Part 2C**.

---

## Part 1: The task (what the professor wants)

### The project in one line
Find a real problem, prove customers have it, build a tech solution and a working prototype, wrap it in a business model, then pitch and defend it.

### Thursday's defense format (classroom, 15 minutes total)

| Segment | Time | Notes |
|---|---|---|
| Pitch | 7 min | Slides, 7 to 9 of them |
| Prototype / MVP demo | 5 min | **Separate** from the pitch, not counted inside the 7 minutes |
| Q&A | 3 min | The instructor asks; anyone can answer, but **every member must understand the project** |

> Note: the Techno Festival on Dec 9 uses a different format (8-minute pitch with the demo *inside* it, plus 3 minutes of Q&A). Only one group per class gets endorsed for it. Thursday uses the 7 + 5 + 3 format above.

### Required pitch flow (7 minutes)

| Time | Section | What to cover |
|---|---|---|
| 0:00 to 0:40 | Startup Introduction | Name, tagline, opening hook |
| 0:40 to 1:30 | Problem & Opportunity | The problem, who has it, why it matters |
| 1:30 to 2:15 | Customer Validation | Target users and interview, survey or observation evidence |
| 2:15 to 3:00 | Solution & Value Proposition | The tech solution, key benefit, what makes it different |
| 3:00 to 4:00 | Business Model | Who pays, how value is delivered, revenue sources |
| 4:00 to 4:45 | Market & Competitors | Target market, alternatives, competitive advantage |
| 4:45 to 5:45 | Feasibility & Roadmap | Feasibility, resources, next steps, major risks |
| 5:45 to 7:00 | Closing | Summary and a memorable closing line or call to action |

### Demo flow (5 minutes)

| Time | Action |
|---|---|
| 0:00 to 0:30 | Introduce the prototype and what the audience will see |
| 0:30 to 3:30 | Show the core workflow as a target user would use it |
| 3:30 to 4:30 | Show the main result and how it solves the problem |
| 4:30 to 5:00 | State current limitations and what comes next |

**Have a backup video or screenshots** in case the internet or device fails. (Screenshots are ready in `screenshots/v2/`; the 5-minute demo script is in `Tilaok_Prototype_Tech_Brief.md`, Part 2.)

### Suggested slide deck (7 to 9 slides)
1. Name, tagline, intro
2. Problem and opportunity
3. Customer validation and evidence
4. Tech solution and value proposition
5. Prototype/MVP overview (leads into the demo)
6. Business model
7. Market and competition
8. Feasibility, risks, roadmap
9. Closing

### Grading rubric for Thursday (100 points)

| Criterion | Points |
|---|---|
| **Prototype / MVP Demonstration** | **20** |
| Problem Identification & Validation | 15 |
| Solution & Value Proposition | 15 |
| Pitch Organization & Delivery | 15 |
| Business Model | 10 |
| Market & Competitive Analysis | 10 |
| Feasibility & Roadmap | 10 |
| Team Preparedness & Professionalism | 5 |

The demo carries the most points. The brief also warns that a technically impressive app alone is not enough: the panel wants a **validated problem** and a **credible value proposition**.

### The 7 weekly submissions (for context)

| Week | Date | Focus |
|---|---|---|
| 1 | Oct 4 | Problem discovery and team formation |
| 2 | Oct 18 | Customer discovery and validation (min. 10 interviewees) |
| 3 | Oct 25 | Solution ideation and value proposition |
| 4 | Nov 8 | Business model and MVP planning ← *our current source; the updated version is dated Dec 1* |
| 5 | Nov 15 | Prototype / MVP development |
| 6 | Nov 22 | Testing, feasibility, revision, financial projection |
| 7 | Nov 29 | Final prototype, pitch deck, report, script, demo plan |

---

## Part 2: What our group is building (updated Week 4, Dec 1)

### Tilaok in one sentence
**Tilaok is a mobile farm app that turns a short daily farm log and live local weather into three early warnings (a heat-stress level, an egg-drop flag and a feed order-by date) and lets farmers follow up on individual hens with QR leg bands.**

*(Tilaok is Filipino for a rooster's crow, as in an early wake-up call.)*

**Positioning line:** "Catch heat stress and egg drops before they cost you." Tilaok is presented as an **early-warning tool, not another logbook app.**

### The problem
Owners and caretakers of **small-to-medium layer (egg-laying hen) farms in the Philippines** notice egg drops, heat stress and low feed **too late**. Records are scattered (paper logbooks), so nobody connects "it was very hot and humid" + "hens ate less" → "egg output fell." Sick hens are tracked from memory.

Problems it addresses:
- Unmonitored heat stress
- Late detection of declining egg production
- Poorly timed feed purchases (running low before reordering)
- Scattered records, so heat, feed and egg output are never viewed together
- Sick hens tracked from memory
- Warnings missed

### Who it's for

| Role | Who |
|---|---|
| **Paying customer** | The **farm owner**, who decides on the subscription and manages Farm Setup |
| **Daily user** | The **caretaker**, who logs the day's data, tags hens and records issues |
| **Sign-in** | A separate sign-in for each role (Owner, Caretaker) |
| **Target farms** | Semi-commercial (251 to 5,000 layers, PSA classification) and smaller commercial (5,001 to 50,000 layers) |
| **Launch area** | **Nagcarlan and nearby Laguna towns first**, then Batangas (and Quezon in the second half of 2027) |
| **Later** | Multi-farm operators and cooperatives |

**Riverfarm** is our first pilot farm; a team member has direct experience there. It raised two needs:
- unaccounted inventory losses → answered by **S4 Entry audit trail** (and our weekly stock count, see Tech Brief 11.15);
- a buyer supply report → **E5**, not yet validated.

### Value proposition (memorize this one)
> For owners and caretakers of small-to-medium layer farms in the Philippines who notice egg drops, heat stress and low feed too late, Tilaok is a mobile farm app that turns a short daily log and live local weather into early warnings: a heat-stress level, an egg-drop flag and a feed order-by date. It also gives hens that need attention a QR leg band, so each one is followed up. **Unlike paper logbooks or record-only poultry apps, Tilaok reads eggs, heat and feed together and tells the farmer what to do today.**

**What makes us different:**
- Competitors (FarmKeep, Farmbrite) are **record-keeping only**, with no weather-based heat-stress alerts and no feed order-by dates.
- **No sensors needed.** Live local weather fills in the house temperature and humidity automatically; caretakers change them to a thermometer reading when they have one.
- **One Home screen for the whole farm**: eggs, heat and feed read together.
- **Transparent formulas, not a black-box AI.** Farmers and panelists can follow the math.
- **Runs in any phone browser**, with no app-store step.
- Hands-on local support in Filipino and English (Messenger or Viber).

### The MVP: Tilaok – Prototype v2
Our MVP is the **working mobile web prototype** (https://cristineannego.github.io/techno-tilaok/). A caretaker logs eggs, mortality and feed once a day, and Tilaok adds live weather for the farm's town. Home then shows a heat-stress level, an egg-drop flag and feed order-by dates, and the farm can tag hens that need attention with printable QR leg bands. It demonstrates the full user journey with **sample data for a 3,000-hen farm in Nagcarlan, Laguna**. It does not yet save data to a server; the next build connects it to the planned backend before pilot farms use it.

Features were prioritized by the problem they address, importance to the value proposition, technical feasibility, development time and team capacity.

**Must-Have (all built in the prototype)**

| # | Feature | What it does | Status |
|---|---|---|---|
| F1 | Sign-in, roles and farm setup | Owner and Caretaker sign-in; Owner sets farm name, town, flock, live hens and feed lead time | Built |
| F2 | Daily log with live weather | Eggs, mortality, feed used, feed delivered; house temperature and humidity are always shown, filled in from the outdoor reading and editable; warns if eggs exceed live hens | Built |
| F3 | Heat-stress level and 4-day outlook | THI zones **Comfort, Alert, Danger, Extreme**, with a tip; heat level for each of the next 4 days | Built |
| F4 | Egg-drop flag | Flags a day when the laying rate is more than 3 points below the 7-day average | Built |
| F5 | Stocks and order-by dates | Several feed and supply items, each with days left, an order-by date and an OK / Low stock / Order now status; record deliveries | Built |
| F6 | Home dashboard | Egg output, heat stress and reorder tiles; 7-day strip; weather; 30-day chart of eggs, feed eaten and heat; daily egg-goal bar. **The main differentiator.** | Built |
| F7 | Hen tagging and follow-up | Add hen with an auto code and printable QR tag; scan or search; band-colour status; timeline; sudden issues; next check date | Built (camera scan simulated) |
| F8 | Alerts | Active and History tabs for heat, egg-drop, stock and hen emergencies; Mark done | Built |

**Should-Have (next build, before pilot farms)**

| # | Feature | Why |
|---|---|---|
| S1 | Accounts and saved data | Real logins and a database; needed before real farms use the app |
| S2 | Camera QR scanning | Scanning is simulated in the prototype |
| S3 | Feed-intake drop flag | Hens eat less before they lay less; the data is already collected in F2 |
| S4 | Entry audit trail | Who logged each entry and when; Riverfarm raised unaccounted inventory losses |
| S5 | Off-app alerts | Danger and emergency alerts by SMS or messaging; owners are often away from the farm |
| S6 | Farm reports and export | Weekly or monthly summary as PDF or spreadsheet; supports the monthly value summary |
| S7 | Offline entry and Filipino language | Poultry houses often have weak signal |

**Future enhancements (after testing and validation)**

| # | Feature | Why later |
|---|---|---|
| E1 | Egg production forecasting (machine learning) | Needs months of clean per-flock data first |
| E2 | Feed requirement forecasting | Needs locally validated consumption curves |
| E3 | Sensor integration | Hardware cost; live weather is enough to test the value first |
| E4 | Multi-farm management | Only if multi-site operators show demand |
| E5 | Buyer supply report | Raised at Riverfarm; not yet validated |
| E6 | Android and iOS apps | The web app already runs on phones; native apps once demand is proven |

### The three formulas (Q&A material)

1. **Heat stress (THI):** `THI = (1.8T + 32) − (0.55 − 0.0055 × RH) × (1.8T − 26)`
   - T = temperature in °C, RH = relative humidity in %. It's the NRC (1971) formula used by Kim et al. (2024).
   - Zones for laying hens (Zulovich and DeShazer, 1990): **Comfort < 70 · Alert 70 to < 76 · Danger 76 to 81 · Extreme > 81**.
   - The research calls the top zone **"Emergency"**; the app labels it **"Extreme"**. If a panelist asks, they are the same zone.
2. **Egg drop:** Laying rate = eggs ÷ live hens. Flag when it's more than 3 percentage points below the flock's 7-day average. The threshold gets tuned with pilot data.
3. **Feed days left and stock status:** Days left = kg on hand ÷ 7-day average daily use. **Order by = today + days left − delivery time − 1 buffer day.** Status is **Order now** within the delivery time plus 1 day, **Low stock** at 7 days or fewer, and **OK** otherwise.

**Worked example (the sample data in our prototype):**
- 3,000 hens laid 2,646 eggs, so the laying rate is **88.2%** (3.4 points below average, so flagged)
- 28 °C at 80% humidity gives **THI 79.7, Danger**
- 2,000 kg of Layer Mash lasts **about 6 days**. With a 2-day delivery time and 1 buffer day, the order is due **by Nov 11**

### App screens (8) and the screen flow
1. **Sign in** (F1): Owner and Caretaker tabs; email and password, or phone number
2. **Home** (F3, F4, F5, F6): tiles, 7-day strip, weather and 4-day outlook, tagged hens, 30-day chart, egg-goal bar
3. **Today's Log** (F2): eggs, mortality, feed used and delivered; house temperature and humidity filled in from the outdoor reading, editable
4. **Side menu and Farm Setup** (F1): reach every module; Owner edits farm details
5. **Chickens** (F7): scan band QR, search, add a hen and print its tag; timeline and next check date
6. **Log sudden issue** (F7): pick an issue and add a note; serious issues raise an Emergency alert
7. **Stocks** (F5): kg on hand, daily use, delivery time, days left, status, order-by date; record a delivery
8. **Alerts** (F8): Active and History tabs; Mark done

**Flow:** a new farm goes through Farm Setup once; returning users go straight from sign-in to Home. From Home the user can log the day's data, open Chickens to scan or add a hen and log an issue, check Stocks, or open Alerts. Each action updates the system:
- saving a log recalculates the THI, laying rate and feed days;
- a serious hen issue raises an Emergency alert;
- recording a delivery updates days left and order-by dates;
- marking an alert done moves it to History.

> Week 4 calls this "the two-minute demo path". Thursday's demo slot is **5 minutes**; the stretched version is in the Tech Brief, Part 2.

### Tech stack

| Layer | Prototype (now) | Planned build |
|---|---|---|
| Frontend | One HTML file with JavaScript, phone-sized layout | **React with Vite as an installable web app (PWA)**; native apps later (E6) |
| Backend and database | None; sample data held in the page | **Supabase**: PostgreSQL, login, row-level security |
| Weather | Open-Meteo free API for Nagcarlan, Laguna | Open-Meteo **commercial plan**, per farm location |
| QR tags | qrcodejs library generates printable tags | Same, plus camera scanning |
| Charts | SVG drawn in the page | Recharts or Chart.js |
| Analytics | JavaScript functions | SQL views or TypeScript functions (plain formulas, **no machine learning yet**) |
| Hosting | GitHub Pages (free) | Vercel and the Supabase Free plan; Supabase Pro at USD 25 a month when needed |
| Cost during MVP | **₱0** | **₱0** (free tiers) |

**Why no AI or machine learning yet?** A new farm has no history to train a model on. Published forecasting models were trained on years of commercial farm records (Adejola et al., 2025). Machine learning is on the roadmap (E1) once farms build up data. The prototype's **Egg outlook** for tagged hens is not machine learning: it is a plain rule from each hen's own Laid / Didn't lay records, it says "Not enough data" until she has 14 checked days in the last 28, and it shows a track record of how often it was right.

**Why no sensors yet?** Live weather for the farm's town fills in the house temperature and humidity automatically, and caretakers change them to a thermometer reading when they have one. Town weather can differ from conditions inside the poultry house, so pilot farms will compare both. Sensors (E3) become worth their cost once pilot farms show they act on the alerts.

**Privacy:** The prototype has no real login and stores no farm data. The planned build uses Supabase Auth, and row-level security makes each farm's records visible only to its own users, with HTTPS throughout. Pilot farms give written consent under the **Data Privacy Act of 2012 (RA 10173)**, own their data, and can export or delete it. No data is shared with feed suppliers or others without consent.

### Business model

**The canvas at a glance (Week 4, Table 3):**

| Block | Tilaok |
|---|---|
| Customer segments | Semi-commercial and smaller commercial layer-farm owners, starting in Nagcarlan and nearby Laguna towns, then Batangas; caretakers as daily users; later multi-farm operators and cooperatives |
| Value propositions | Heat-stress level from live weather with a tip and 4-day outlook; egg-drop flag; feed and supply order-by dates; QR leg bands and sudden-issue alerts; no sensors; one Home screen |
| Channels | Farm visits and referrals (Riverfarm, pilot farms), egg-producer associations, feed dealers, municipal agriculture offices, Facebook poultry groups; delivered as a mobile web app |
| Customer relationships | Free 30-day pilot; assisted setup including printing the first QR tags; Messenger or Viber support in Filipino and English; a monthly farm summary |
| Revenue streams | Monthly per-farm subscription (3 tiers), annual plans, optional onboarding fee, later sensor kits |
| Key resources | The app, its warning rules and QR tag generator; weather data; farm data; team skills; pilot farms and an animal-science or veterinary adviser |
| Key activities | Building the app, onboarding farms and printing tags, calibrating alert thresholds, customer support, discovery and marketing |
| Key partners | Pilot farms (Riverfarm), egg-producer associations and cooperatives, feed dealers, DA/BAI and local agriculture offices, university animal-science faculty, weather-data and cloud-hosting providers |
| Cost structure | Hosting, commercial weather licence, domain and SMS, part-time support, farm visits and marketing, payment fees and tax; development is student labour for now |

**Pricing: monthly subscription per farm, priced by farm size (all prices are estimates)**

| Plan | Monthly | Annual | For | Includes |
|---|---|---|---|---|
| Starter | ₱499 | ₱4,990 | 251 to 5,000 layers, 1 house or flock | **All 8 MVP features (F1 to F8)**; **2 users (Owner and Caretaker)**; basic chat support |
| **Standard** (recommended) | ₱999 | ₱9,990 | 5,001 to 20,000 layers, up to 4 houses or flocks | Everything in Starter; up to 5 users; up to 4 separately monitored houses; house comparison and monthly PDF reports *(when released)* |
| Commercial | ₱2,499 | ₱24,990 | 20,001 to 50,000 layers or several sites, up to 10 houses | Everything in Standard; up to 15 users; priority support; activity logs and multi-farm monitoring *(when released)* |

- **Every plan includes all eight MVP features, including hen tagging.** Early warnings are the main value, so they aren't locked behind a higher tier.
- **Free 30-day pilot** for all plans. Annual plans cost 10 months' price for 12 months (about 17% off).
- Farms above 50,000 layers get a custom quote.
- Features marked *"when released"* are on the roadmap and are **not sold as available today**.

**Revenue streams**
- **Monthly subscriptions:** the main recurring income, paid by GCash, Maya, QR Ph or bank transfer.
- **Annual subscriptions:** about 17% cheaper; better cash flow and retention.
- **Onboarding and setup assistance:** optional one-time fee of about **₱1,500**, waived for pilot farms.
- **Sensor kits with installation:** future add-on, priced once a supplier is chosen.

**Costs (estimates)**

| Cost item | During the MVP | After launch |
|---|---|---|
| Hosting (Supabase Pro, USD 25 × ₱63.5) | ₱0 (free tiers) | ₱1,600 |
| Domain | none | ₱100 |
| SMS alerts | none | ₱500 |
| Customer support (part-time) | team time | ₱5,000 |
| Marketing and farm visits | pilot travel | ₱5,000 |
| **Total fixed cost** | | **₱12,200 a month** |
| Weather-data licence (Open-Meteo commercial) | ₱0 (free, non-commercial API) | **to confirm; not yet in the total** |
| App-store accounts | none | later, only with native apps (E6) |
| Payment-gateway fee (PayMongo GCash 2.23% + 12% VAT) | none | about 2.5% of each payment |
| Percentage tax (NIRC Sec. 116, non-VAT) | none | 3% of gross receipts |

**Break-even**
- Assumed plan mix (40% Starter, 50% Standard, 10% Commercial) gives an average of **₱949 per farm per month**.
- After the payment fee (₱23.70) and percentage tax (₱28.47), each farm contributes **₱896.83**.
- **Break-even: about 14 paying farms** (₱12,200 ÷ ₱896.83 = 13.6). The weather licence will raise this slightly once its price is confirmed.

| Paying farms | Monthly revenue | Result after ₱12,200 fixed cost |
|---|---|---|
| 10 | ₱9,490 | −₱3,232 |
| **14 (break-even)** | ₱13,286 | ₱356 |
| 25 | ₱23,725 | ₱10,221 |
| 50 | ₱47,450 | ₱32,642 |

The full first-year financial projection is part of Week 6.

**Why the price makes sense:**
- **Value (illustration):** at ₱6.30 per egg (Q2 2026 farmgate price), 1 percentage point of laying rate on a 5,000-hen flock is worth about **₱9,450 a month**. The Starter plan costs about as much as **0.05 percentage point** on that flock. *(Be careful: this shows the price is small relative to value. It does not prove Tilaok causes that gain.)*
- **Price sensitivity:** farmgate egg prices fell 7.9% year on year in Q2 2026, so farmers are cost-sensitive. The price must stay well below the value of a small production gain.
- **Market reference:** FarmKeep is free (Basic) to USD 9.99 a month (Premium, about ₱635); Farmbrite Livestock Essentials is USD 29 a month (about ₱1,840). Both are record-keeping tools without heat-stress alerts or feed order-by dates. Tilaok's ₱499 to ₱999 plans sit within that range.

**How the prices will be tested:** in customer interviews with farm owners. Each interview asks what the farm spends today on records or software, who decides on purchases, and four price questions: at what monthly price Tilaok would seem **too cheap to trust**, **a bargain**, **expensive but still worth considering**, and **too expensive**. Plans get revised if most owners in a size band name a price outside our range, or prefer to pay per house instead of per farm.

### Go-to-market

Launch locally and hands-on: prove the alerts on a few farms near Nagcarlan, turn those pilots into paying customers and references, then expand through associations and feed dealers.

- **Beachhead:** semi-commercial and smaller commercial layer farms in Nagcarlan and nearby Laguna towns, starting with Riverfarm. A small area keeps farm visits affordable and lets one demo farm convince its neighbours.
- **Offer:** a free 30-day pilot with assisted setup. The team sets up the farm, trains the caretaker on the daily log, and prints the first QR tags for hens under observation or medication.

| Channel | How it is used | Purpose |
|---|---|---|
| Farm visits and referrals | On-site demo on the farmer's phone; pilot farms refer neighbours | First customers and trust |
| Egg-producer associations and cooperatives | Short demos at member meetings | Reach many farms at once |
| Feed dealers and agri-supply stores | Flyers with a QR code to the app; dealers refer customers | Meet owners where they already buy |
| Municipal agriculture offices | Introductions and farmer meetings | Credibility and local contacts |
| Facebook poultry groups | Short demo videos and posts in Filipino | Low-cost awareness |
| Messenger and Viber | Support and monthly farm summaries | Retention |

**Launch phases (targets):**

| Phase | Timing | Activities | Success measure |
|---|---|---|---|
| 1. Pilot | Jan to Feb 2027 | 3 to 5 farms near Nagcarlan use Tilaok free for 30 days; calibrate thresholds and fix usability issues | Logs on most days; alerts marked done; farmers report acting on them |
| 2. Paid launch in Laguna | Mar to Jun 2027 | Convert pilots to paid plans; referrals; association and dealer demos | **About 14 paying farms (break-even)** |
| 3. CALABARZON expansion | H2 2027 | Batangas and Quezon through associations and feed dealers; add Should-Have features | 25 to 50 paying farms |

### Business viability (Week 4, Part H)
Tilaok is viable if a small number of farms pay for it. The remaining question is **willingness to pay**, which the pilot will test.
- **A real, recurring problem:** heat stress lowers feed intake and egg output, and the Philippines has a long hot season. Riverfarm showed how manual records leave declines, heat and stock gaps unnoticed.
- **A growing sector under price pressure:** Philippine egg production rose 13.2% to 235,152 tonnes in Q2 2026, while the farmgate price fell 7.9% to ₱6.30. More farms with thinner margins make early warning more valuable.
- **Low cost to serve:** mostly fixed costs (free during the MVP, about ₱12,200 a month after launch). Each new farm adds little cost.
- **A reachable break-even:** about 14 paying farms, realistic for one province.
- **A small price against the value:** Starter ≈ 0.05 percentage point of laying rate on a 5,000-hen flock.
- **Room to grow:** larger plans, multi-farm accounts, sensor kits and native apps.

**Risks to viability:** farmers may not pay for warnings or may stop logging daily; the commercial weather licence adds cost; record-keeping competitors could add similar alerts. **Responses:** the pilot, the monthly value summary, and local, hands-on support.

### Known risks and our answers (Week 4, Table 11)

| Risk | Mitigation |
|---|---|
| Town weather differs from inside the poultry house | Caretaker types the house thermometer reading into the daily log; compare with in-house thermometer readings during pilots; sensors later |
| THI zones from controlled studies may mark most summer days as "Danger", so farmers ignore warnings | Show the level on Home; **alert only on rising risk or Extreme**; calibrate with an adviser |
| Caretakers skip or mistype entries | Short form, input limits (eggs above live hens is flagged), "missing log" reminder |
| Leg-band tags lost or unreadable | Search or type the code; reprint the tag |
| The free weather API is for non-commercial use only | Subscribe to a commercial plan **before the paid launch** |
| The free database pauses after a week of inactivity | Use it daily during the pilot; check it before each demo |

### The team

| Member | Role | Week 4 responsibility |
|---|---|---|
| Sofia Andrea Panganiban | Project Manager | Coordinates the submission and final review |
| Arjel Aaran de Ocampo | Marketing Lead | BMC blocks on customers, channels and partners; Go-to-Market strategy |
| Alyssa Mae Hilario | Documentation Lead | Formatting, references and final PDF |
| Joaquin Perez | Technology Lead | MVP feature list and technology / implementation plan |
| Cristine Anne Go | Customer Research Lead | Prototype screens and screen flow review for farmer usability (also built the prototype) |
| Raymond Vinoh Marcelo | Finance Lead | Initial pricing / revenue model, cost structure and business viability |

---

## Part 2B: How Sofia's Dec 1 group-chat message landed in Week 4

Source: `screenshots/pm-message-per-hen.png`, a message from **Sofia Andrea (Project Manager)** describing per-chicken tracking. The updated Week 4 now covers it:

| Sofia's item | Where it is now |
|---|---|
| Each chicken has a barcode; can it be scanned? | **F7:** printable **QR** leg-band tags, generated for real. Camera scanning is simulated now; real scanning is **S2**. |
| Owner logs the chicken's last activity | **F7:** the hen's timeline. (The caretaker logs it; the owner manages setup.) |
| App predicts the next activities | **F7:** a **next check date**. It is scheduled, not predicted. Forecasting is **E1** (machine learning, later). |
| Log sudden activities | **Log sudden issue** screen; serious issues raise an Emergency alert (F7, F8). |
| Sign in first | **F1** |
| Side menu for stocks and chickens (POS-admin style) | **Side menu** (screen 4) plus a bottom tab bar, phone-style rather than a desktop admin sidebar |
| Stock can "generate the feeds" | Not in the MVP. The closest item is **E2 Feed requirement forecasting** (future). |
| Alert levels | Heat zones (Comfort, Alert, Danger, Extreme) and the **F8** alert types |

**Earlier open questions, now settled:**
- [x] **Final direction or add-on?** Add-on: per-hen tracking sits alongside the flock-level warnings.
- [x] **Which story leads the pitch?** Heat stress and egg drops. The Week 4 positioning line is "Catch heat stress and egg drops before they cost you." Per-hen tracking is how you follow up on the hens that need attention.
- [x] **Tagging hens at scale?** We don't tag every hen. Week 4 tags **hens that need attention** (the pilot prints the first tags for hens under observation or medication). Our Q&A adds 20 to 50 "sentinel" hens per house (Tech Brief 11.2); that part is **not in Week 4**.
- [x] **What does "predict" mean?** A scheduled next check date, not AI.
- [x] **What does Thursday's demo show?** Prototype v2's eight screens.

---

## Part 2C: What changed in the updated Week 4 (Nov 8 version → Dec 1 version)

Know these so nobody quotes an old number on Thursday.

| Topic | Old Week 4 (Nov 8) | Updated Week 4 (Dec 1) |
|---|---|---|
| Group number on the document | 5 | **4** |
| Product description | Web and mobile app; one daily log → three warnings | **Mobile farm app**; daily log **+ live local weather** → three warnings, **+ QR leg bands** for hens |
| Users | Caretakers log; farm managers read the dashboard | Owner (pays, manages Farm Setup) and Caretaker (logs, tags hens, records issues), each with their own sign-in |
| MVP | 6 planned features (F1 to F6), wireframes | **8 features (F1 to F8), all built** in Prototype v2 |
| Weather | Manual thermo-hygrometer readings | **Live weather (Open-Meteo)** filling in editable house temperature and humidity, plus a **4-day outlook** |
| Top heat zone label | Emergency | **Extreme** in the app (the research term is still Emergency) |
| Feed | One feed with a reorder date | **Several supply items**, each with OK / Low stock / Order now |
| Platform plan | React web + React Native mobile app | Mobile web app now → **React + Vite installable web app (PWA)** → native apps later (**E6**) |
| Hosting plan | Vercel or Netlify | Vercel + Supabase Free; Supabase Pro (USD 25/month) when needed |
| Roadmap codes | S1 next-day heat outlook … S6 offline/Filipino | **S1 accounts and saved data, S2 camera scanning, S3 feed-intake flag, S4 audit trail, S5 off-app alerts, S6 reports, S7 offline/Filipino**; **E6 native apps** added |
| Starter plan users | 1 | **2 (Owner and Caretaker)** |
| What every plan includes | All 6 MVP features | **All 8 MVP features, including hen tagging** |
| Fixed costs after launch | ~₱12,724/month (included app stores ₱524) | **₱12,200/month** (app stores moved to later; weather licence to confirm) |
| Break-even | ~15 paying farms | **~14 paying farms** |
| Pricing justification | Egg-value example only | Adds price sensitivity, market reference (FarmKeep, Farmbrite) and a **four-question price test** |
| Go-to-market | Channel list only | **Beachhead, positioning, offer, channel table and 3 dated launch phases** |
| Business viability | Brief | Full Part H with sector data (production +13.2%, farmgate −7.9%) |
| Risks | Included "short dev time → Figma fallback" | Fallback dropped (prototype is built); adds **town vs. in-house weather**, **lost tags** and **non-commercial weather API** |

---

## Part 3: Gaps to ask the group about before Thursday

- [ ] **Customer validation evidence (Weeks 1 to 2):** How many farms were interviewed (minimum 10)? Key quotes, numbers, pain points? *This is 15 points and the panel will ask.* Week 4 still says every BMC block is "a draft to be confirmed in customer interviews."
- [ ] **Competitor analysis (Weeks 3 and 6):** Week 4 now prices FarmKeep and Farmbrite. Anything local? Feed-company technicians are a likely question (Tech Brief B9).
- [x] ~~**Prototype status:**~~ Prototype v2 is built and is the MVP. See `Tilaok_Prototype_Tech_Brief.md`.
- [ ] **Backup demo video:** screenshots exist in `screenshots/v2/`; is anyone recording a video?
- [ ] **User testing results (Week 6):** Week 4 lists "usability test with pilot farmers" as the next step. Has any farmer tried it yet?
- [x] ~~**Changes since Week 4:**~~ Documented in Part 2C.
- [ ] **Financial projection (Week 6):** still not seen; Week 4 says the full first-year projection is in Week 6.
- [ ] **Pitch deck and script (Week 7):** Who presents which section? What's your part? Make sure the deck uses the **updated numbers** (₱12,200, 14 farms, 2 users on Starter, "Extreme").
- [ ] **Timing:** Week 4 describes a "two-minute demo path"; Thursday's slot is **5 minutes**. The Tech Brief, Part 2, has a 5-minute version.

**Fix in the Week 4 PDF before it's printed or resubmitted (send to Alyssa, Documentation Lead):**
- [ ] **Figures 1 to 4 are blank** in the PDF (pages 8, 10 and 11 show a broken-image icon): the prototype screenshots, the screen-flow diagram and the system architecture. Re-insert the images and export again.
- [ ] **Every page footer says "Week 2 Submission"**; it should say Week 4.
- [ ] The **Group Self-Check boxes** in Part I are still unticked.
