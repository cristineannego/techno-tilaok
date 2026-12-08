# Prototype alignment: v3 (`index.html`) vs. the envisioned Tilaok

**Checked:** Dec 1, 2026, against commit `da41a46` ("prototype v3").
**Compared with:**
- the updated Week 4 chapter (`sources/week4-spec.pdf`, dated Dec 1). This is the submitted spec.
- the decisions in `Tilaok_Prototype_Tech_Brief.md`, Part 11. They are marked 🟢 there and were agreed on Dec 1.

**Deadlines:** classroom defense on **Thu, Dec 3, 2026**. Techno Festival on Dec 9, if our group is endorsed.

> **Ground rule:** the professor accepts an MVP that runs on **mock data**. No backend, no real login and no saving between sessions are all expected. (v4 does keep today's daily log and the chosen language on the phone; everything else still resets.) Don't build S1 to S7 or E1 to E6 for the defense (see section D). This list is about making the prototype **match what we claim** and **not break in front of the panel**.

Line numbers refer to `index.html` as of `da41a46`.

---

## A. Fix before Thursday: a panelist could catch these live

| # | Problem | Where | Suggested fix |
|---|---|---|---|
| A1 | **Dates are frozen at Nov 8, 2026.** With live weather on, the real forecast for the next days is labelled "Nov 9 to 12". | `T0` at `index.html:148`; forecast labels at `:212` | Keep Nov 8 as the demo "today" so the worked example still holds (order by Nov 11). When `loadW()` succeeds, label the 4-day outlook with the real dates from `j.daily.time`. |
| A2 | ~~**The log form accepts anything.**~~ **Done in v5 (#16):** Save log refuses letters, blanks, negatives, decimal eggs or mortality, mortality above the live hens before today and humidity above 100 (Feed delivered may be blank, = 0 kg). A toast in English or Filipino names the first wrong field and nothing is saved; the eggs-above-live-hens "Save anyway" check runs after. The draft keeps what was typed, and the zone pill shows "—" while temp or humidity isn't valid. Week 4 lists "input limits" as a risk mitigation (Table 11). | `logErr()`, `lnum()`, `saveLog()`, `zpill()` | — |
| A3 | ~~**"Saved on phone" / "Offline · saved on phone" is untrue.**~~ **Done in v4 (#3):** saving the daily log keeps it and its effects (today's numbers, feed delivered) in `localStorage`, so a reload keeps them. When live weather fails, the chip says "Sample weather". Drawer → Demo controls → **Reset demo data** restores the worked example. **v4 (#4):** with **No signal** on (or the phone offline), a saved log shows "Waiting to send" on the log and Home, survives a reload, and turns "Sent" with a toast when signal returns (simulated, no server). | `saveLog()`, `restore()`, `resetDemo()`, `setSig()`, `sendQ()` | — |
| A4 | **"Next predicted check" says predicted.** Week 4 F7 says "next check date", and our Q&A answer is "scheduled, not AI". | `:245` | Rename it "Next scheduled check". |
| A5 | ~~**The chart note always blames heat.**~~ **Done in v4 (#7):** the "after 4 straight days of high heat" note is gone. The chart shows one line at a time (Eggs / Feed / Heat tabs) with one plain caption that never names a cause; the Eggs caption ("About 3 fewer eggs per 100 hens than usual") shows only when `dropAt(29) > 3`. | `chart()`, `hotDay()` | — |
| A6 | **Hidden extra hen.** `liveBefore` starts at 3,001. Saving a log with 0 mortality shows 3,001 hens. | `:154`, `:238` | Keep yesterday's live count and today's deaths separately: live = hens at start of day − today's mortality. |

## B. Small polish (do if there's time)

| # | Problem | Where | Suggested fix |
|---|---|---|---|
| B1 | The hens chip on Home doesn't change when Live hens changes in Farm Setup | `setup()` at `:327` | Also set `S.hens` on input. |
| B2 | ~~Typo: "1 item need reordering"~~ **Done in v5 (#29):** "1 item needs reordering soon", "N items need reordering soon". | `stock()` at `:317` | — |
| B3 | The note in Log sudden issue is thrown away. Week 4 Table 9 lists "Hen issue: type, note" as stored data. | `issue()` `:313`, `saveIssue()` `:315` | Add the note to the timeline entry. |
| B4 | ~~The page title still says "Prototype v2"~~ **Done in v4:** the title is "Tilaok". | `:4` | — |
| B5 | No favicon: the only console error is a 404 for it | `<head>` | Add an inline SVG favicon of the logo. |
| B6 | A new hen without a photo gets a stock photo of a different hen | `henImg()` `:163` | Use a placeholder (🐔 or the band-colour circle) when there's no photo. |
| B7 | ~~"Down 3.4%" is really **3.4 percentage points**~~ **Done in v4 (#6):** shown as "3 fewer per 100 hens" (never "%" or "pts"). | `home()`, `alerts()` | Change the pitch deck to match; it still says "Down 3.4%". |

## C. Decided behaviour the prototype doesn't do yet

These were agreed on Dec 1 (Tech Brief, Part 11). None is required for Thursday. In the demo, describe them as "how it works in the next build". If you build one, follow the rule as written so it matches the Q&A answers.

| # | Decided rule | Prototype today | Source |
|---|---|---|---|
| C1 | **Status is separate from band colour.** The band colour marks the hen's *batch* and never changes. The *status* (Active Layer, Observation, Medication, New Batch) lives in the app and can change. A serious issue *prompts* a change, e.g. "Move 26A-0104 to Observation?" | Status = band colour (`CC` map, `:162`), chosen once at Add hen, can't change | 11.1 |
| C2 | **Next check comes from a schedule:** Medication → daily · Observation → every 2 days · after a serious issue → next day · Active Layer (sentinel) → weekly. Vaccination and deworming dates can be added later. | New hens get today + 3 days (`saveHen()` `:311`); sample hens have fixed dates | 11.4 |
| C3 | **A hen "Mortality" issue archives the hen** and adds 1 to today's daily-log mortality, so the death isn't counted twice or not at all | The hen stays active and the hen count doesn't change | 11.5 |
| C4 | **Eggs are entered as trays × 30 + loose eggs**, totalled across collections. Cracked eggs count. | One "Eggs collected" number | 11.12 |
| C5 | **Feed used is entered as sacks × 50 kg** (feed given, not eaten) | "Feed used (kg)" | 11.14 |
| C6 | **Mark done asks what was done** with a quick chip ("Ran fans", "Ordered feed") and records who did it. A condition that's still true raises a new alert the next day. | Mark done only moves the title to History | 11.23 |
| C7 | **Heat alerts fire on rising risk or Extreme**, not on every Danger day (Week 4 Table 11) | Alerts on Danger *and* Extreme (`:172`) | Week 4 risk table; Tech Brief Part 8 item 5 |
| C8 | ~~**"Missing log" reminder** if today's log isn't saved~~ | **Done in v4 (#9):** after 4 PM with today's log not saved, the Caretaker sees a Home banner "Today's log isn't saved yet" with **Log now** plus an alert; the Owner sees the alert "Caretaker hasn't logged today" and the bell count goes up. Saving the log clears both. The app starts with today's log saved, so in the demo use Drawer → Demo controls → **It's 4 PM, no log yet** (the status bar then reads 4:00). In the app only, no SMS. `missLog()`, `toggle4pm()` | Week 4 Table 11 |
| C9 | **"Today's checks" list:** hens on medication or observation, and sentinel hens due today | Not present | Tech Brief B1 (the daily-workflow story) |
| C10 | **Weekly stock count:** the app compares the physical count with expected stock and shows "120 kg unaccounted this week". Usage is logged for every supply, not only Layer Mash. | No count. Calcium and Grower Crumble have fixed usage. | 11.15 (our answer to Riverfarm's losses; **not in Week 4**) |
| C11 | Danger and Extreme days prompt a sentinel-hen check. Several "Panting" issues on one day raise a heat alert. | No link between heat and hen issues | 11.11 (**still open**, not decided) |

C7 is a deliberate demo choice for now: alerting at Danger shows the example on screen. If asked: "In the pilot we alert at Danger, and tighten it to rising risk or Extreme once farmers say it's too frequent."

## D. Out of scope for the prototype (roadmap only)

Don't build these for the defense. They are how we answer "what's next".

- **Should-Have (next build, before pilot farms):** S1 accounts and saved data (Supabase) · S2 camera QR scanning (**partly done in v3**, see E1) · S3 feed-intake drop flag · S4 entry audit trail · S5 off-app alerts (SMS or messaging) · S6 reports and export · S7 offline entry and Filipino (**partly done in v4**: logs wait to send with no signal (#4), and a Filipino | English switch covers Home, Daily log and Alerts (#10)).
- **Future:** E1 egg forecasting (ML) · E2 feed requirement forecasting · E3 sensors · E4 multi-farm · E5 buyer supply report · E6 native Android and iOS apps.
- **Planned stack:** React + Vite as an installable web app (PWA), Supabase (Postgres, Auth, row-level security), Vercel, Open-Meteo commercial plan. The prototype stays a single HTML file until then (see `CLAUDE.md`).

## E. Where v3 is ahead of the documents (update the docs, not the app)

v3 added features after Week 4 and the Tech Brief were written. Tell the team so the deck, demo script and Q&A don't undersell or contradict the app.

| # | New in v3 | What's now out of date |
|---|---|---|
| E1 | **Real camera QR scanning** (BarcodeDetector, with jsQR as fallback; since v4 jsQR loads from jsDelivr, because the v3 cdnjs link was a 404 and iPhone Safari, which has no BarcodeDetector, couldn't decode). It needs HTTPS, which GitHub Pages provides, and camera permission. The **"Simulate scan: 26A-0104" button is gone.** | Week 4 F7 "Built (camera scan simulated)" and S2. Tech Brief demo path (Part 2), Part 3.5 scan sheet, Part 5 "QR scanning: Mock", Part 9 limitation 3, Q&A #6. **The demo script must change:** print a tag (e.g. 26A-0104) beforehand and scan it live, or use "Type the code". |
| E2 | **Hen photos** (take or choose a photo when adding a hen) | Not in Week 4 F7 or Table 9. Photos are kept in page memory only. |
| E3 | **The leg-band code can be edited** on Add hen. It is still pre-filled with the auto code. | Week 4 says "auto code". This is fine; it also covers re-tagging a hen that already has a band. |
| E4 | The scan sheet has a **Close** button | Tech Brief Part 8 nice-to-have: done |
| E5 | Product photos for feeds, eggs and hens | Cosmetic only |
| E6 | **Egg outlook for tagged hens (v5, Spec #11).** On Chickens, the caretaker taps **Laid today** / **Didn't lay** on a hen's card once a day (saved on the phone; days nobody checks stay Not checked). The card shows a 28-day strip, laying days ("23 of 27 checked days"), laying run, next egg expected, about N eggs in the next 7 days, a **Stopped laying** pill after 4 Didn't lay days in a row, and a **track record** of how often its "egg tomorrow?" came true for her ("Right 13 of last 14 days · 93%", from 7 scored days). Below 14 checked days in the last 28 it says **Not enough data yet**. **It's a plain rule anyone can check by hand (`outlook()` in `index.html`, terms in `GLOSSARY.md` › Tagged hens), not machine learning, and separate from roadmap E1 (ML egg forecasting, section D), which stays on the roadmap.** Lay records never change egg output or the daily log. | Not in Week 4 F7 or Table 9 (no per-hen egg records). Present it as a rule, never "forecast", "prediction", "AI", "accuracy" or "confidence". (This row's E6 is this table's numbering, not roadmap E6 native apps.) Tech Brief Q&A #3 and the Overview's "Why no AI" answer now say so. The demo can show the three sample hens: 26A-0101 steady, 26A-0102 slowing (Right 4 of last 10 days · 40%), 26A-0104 Not enough data + Stopped laying. |
| E7 | **Plans & pricing sheet (v5, #24, #25).** A read-only bottom sheet. First comes a **Free pilot** card (#25): ₱0 *for 30 days* on both toggles, for any farm before choosing a plan, with all MVP features (F1–F8), assisted setup and the first QR tags printed, and the ₱1,500 onboarding fee waived; it closes with "After 30 days, choose a plan to keep your alerts, logs and hen records." It's the first 30 days of any plan, not a free tier, and never gets the fit marker. Then Week 4 Table 12's three plans: Starter ₱499 / ₱4,990, Standard ₱999 / ₱9,990 (tagged **Recommended**), Commercial ₱2,499 / ₱24,990, with a **Monthly / Annual** toggle, each plan's target farm and features (the two not-yet-built features say *(when released)*), and the footer notes (annual = 10 months' price, optional ₱1,500 onboarding, GCash / Maya / QR Ph / bank transfer, custom quote above 50,000 layers, "Prices are estimates"). A green **Fits your 3,000 hens** marker goes on the plan that matches Farm Setup's Live hens. It opens from the drawer, a **See plans** link on Login and a **Plans & pricing** row on Farm Setup, all for the **Owner** only (#25: the Caretaker sees no pricing, since the Owner decides on purchases). The only button is **Close**: no subscribe or pay step, no accounts, nothing is collected. Bilingual through `L()`. | New: not one of Week 4 Part D's eight screens. Content is Table 12 (spec p. 16), matching `Tilaok_Project_Overview.md` and `week6-financial-feasibility.md` › 5.3; the ₱249 small-farm plan from the Week 6 risk table is deliberately left out. Tech Brief Q&A #21 and #23 now say the sheet can be opened in the demo. Never call it "your plan" or "subscribed". |
| E8 | **Add, edit and remove stock items (Spec #26, #27, #28).** On Stocks, the **Owner** taps **+ Add item** and enters a name, kg on hand, daily use (kg/day) and lead time (days, prefilled from Farm Setup). The item appears at once with a 📦 icon, days left, status and order-by date, sorted by urgency, and raises Low stock / Order now in Alerts like the others. A toast names the first problem (empty or duplicate name, including "Layer Mash"; negative kg; daily use 0 or less; lead time not a whole number ≥ 0) and nothing is saved. Added items and every delivery recorded on Stocks are **saved on the phone**; Reset demo data brings back the three seeded items. The Caretaker sees every item and can record deliveries but can't add, edit or remove. kg only; daily use is the Owner's estimate (same days-left and order-by formulas as F5). **Edit (#28):** an Owner-only Edit link on every card except Layer Mash opens the same sheet prefilled; it changes name, daily use and lead time, never kg on hand. **Remove item** takes two taps (the second on a red "Remove [name] for good") and takes the item's alert with it. Edits and removals are saved on the phone; Reset demo data undoes them. **Honest wording (#29):** every card except Layer Mash reads "about N kg/day (your estimate) · N-day delivery", and the banner caption says "Layer Mash from your last 7 days of use · others from your estimates". | Week 4 F5 / Table 9 list fixed feed items. Not a forecast: nothing projects future use. Partly answers C10 (more than Layer Mash can be tracked), but there's still no per-item usage logging or weekly count. |

---

## F. Package purchase demo

The sample farm in `index.html` starts without a **Package**. Before purchase, the dashboard remains visible as a gray, disabled preview; the Owner can open Package status and choose Starter, Standard or Commercial. Checkout is a local simulation: a full payment or card installment down payment activates the Package, and the state survives reloads. **Reset demo data** clears the Package status and restores the unpaid sample. No real account, backend, payment gateway or charge is involved. This update supersedes E7's earlier description of plans as a read-only sheet with no purchase flow; the Annual Care Plan remains separate from the one-time Package.

## Where to look

| Need | File |
|---|---|
| The submitted spec: features F1 to F8, screens, data, formulas, risks | `sources/week4-spec.pdf` (Parts C, D and E) |
| Business model, pricing, go-to-market, team | `Tilaok_Project_Overview.md` |
| Screen-by-screen description of v2, the formulas checked, live vs. mock, Q&A, all Dec 1 decisions | `Tilaok_Prototype_Tech_Brief.md` (Parts 3, 4, 5, 8 and 11) |
| What the PM first imagined (per-hen barcodes, side menu, alert levels) | `screenshots/pm-message-per-hen.png`; how each item landed is in the Overview, Part 2B |
| What the demo has to show, and how it's graded | `sources/project-brief-rubric.pdf`, `sources/elevator-pitch-guide.pdf` |
| What v2 looked like on Dec 1 (before v3) | `screenshots/v2/01` to `21` |
