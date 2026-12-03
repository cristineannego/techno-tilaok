# Tilaok: Prototype and Technology Brief

**Group 4 · 4ISC · Technopreneurship · Prepared by the Technology Lead**
**For:** classroom defense on Thursday, December 3, 2026 (demo slot: 5 minutes, worth 20 of 100 points)
**Prototype:** https://cristineannego.github.io/techno-tilaok/ (built by Cristine Anne Go)
**Source code:** https://github.com/cristineannego/techno-tilaok

**How this was made:**
- **Explored on:** December 1, 2026, in an automated browser (Playwright + Chromium).
- **Three runs:**
  - built-in sample weather;
  - live weather;
  - phone-size screen (390 × 844).
- **Source code:** read in full.
- **Calculations:** checked against our Week 4 sample numbers.
- **Screenshots:** in `screenshots/v2/`:
  - 21 key screens, numbered in demo order;
  - all 93 in `screenshots/v2/all/`.
- **Synced with the updated Week 4 chapter** (`sources/week4-spec.pdf`, dated Dec 1, 2026). Prototype v2 is now officially our MVP, with features **F1 to F8**, Should-Haves **S1 to S7** and future items **E1 to E6**. Feature and roadmap codes in this brief follow that numbering.

> **Ground rule for this document:** the professor accepts an MVP with **mock data**. Nothing here treats mock data as a flaw. It only separates three things so we never overclaim:
> - **Live:** the app really calculates it from what you type, or fetches it from the internet.
> - **Mock:** sample or hard-coded data, there for the demo only.
> - **Planned:** in our Week 4 design, but not in the prototype yet.

---

## Part 0: One-page summary (use for slide 5, "Prototype / MVP overview")

**What it is:** a clickable mobile-app prototype of Tilaok. It opens in any browser as a phone-sized app.

**It covers these parts of the product:**
- the daily farm log;
- heat-stress risk (THI);
- the egg-drop flag;
- the feed reorder date;
- the alerts inbox;
- feed and supply stocks;
- the newer per-hen tracking with QR leg-band tags.

**What works for real in the demo:**
- **All three core formulas run live.** Type today's numbers and the dashboard, alerts and stocks update instantly:
  - heat-stress index (THI) and zone;
  - laying rate with the 3-point drop flag;
  - feed days left with the "order by" date.
- **Live weather** for Nagcarlan, Laguna, from Open-Meteo: current temperature and humidity, plus a 4-day heat-risk outlook.
- **QR leg-band tags** are really generated for each new hen and can be downloaded as an image.
- **Logging a serious hen issue** (Weak / quiet, Injury, Mortality) raises an emergency alert right away.
- **Owner and Caretaker roles:** only the Owner sees Farm Setup.

**What is mock (fine for an MVP):**
- the 30-day history behind the chart;
- the sample hens and their "next check" dates;
- two of the three stock items;
- the login (any credentials work);
- the QR *scanning* (simulated with a button);
- data storage: only today's daily log is kept on the phone (browser storage); everything else resets on page reload.

**Screens:**
1. Login
2. Home dashboard
3. Today's Log
4. Chickens
5. Stocks
6. Alerts
7. Farm Setup

These are tied together by a bottom tab bar and a slide-in menu, plus 5 pop-up sheets: Scan QR, Add hen, QR tag, Log issue, Record delivery.

**Built with:**
- one lightweight web page (HTML, CSS, JavaScript);
- the qrcodejs library for QR codes;
- the free Open-Meteo weather service;
- hosted free on GitHub Pages.

The planned build (Week 4) moves this to **React with Vite as an installable web app (PWA)** and **Supabase** for login and saved data. Native Android and iOS apps come later (E6).

**How this maps to Week 4's "eight screens":** Sign in · Home · Today's Log · Side menu and Farm Setup · Chickens · Log sudden issue · Stocks · Alerts. (Week 4 counts the side menu with Farm Setup, and Log sudden issue as its own screen.)

**One-liner for the demo intro:**
> "This is a working mobile prototype. The heat-stress, egg-drop and feed-reorder calculations run live on what we type; the history and sample hens are demo data."

---

## Part 1: Glossary (terms we use consistently)

| Term | Meaning | Don't confuse with |
|---|---|---|
| **Flock** | All the laying hens on the farm, tracked together by the daily log (e.g., 3,000 hens). | Hen |
| **Hen** | One tagged bird with its own ID, e.g., `26A-0101`. The app says "hen"; Sofia's message said "chicken". Same thing, and we say **hen**. | Flock |
| **Daily log** | The once-a-day form for a house's flock: eggs collected (trays × 30 + loose), mortality, feed used (sacks × 50 kg), feed delivered, temperature and humidity. Filled in after the last egg collection. In production there is one per house, and the farm view adds them up; the prototype has one for the whole farm. | Issue |
| **Stock count** | A weekly physical count of each supply in the storeroom. The difference from the app's figure is **unaccounted stock** (e.g., "120 kg unaccounted this week"). | Days left |
| **Issue** | Something that happened to **one hen**, logged on the spot. The 7 types are: Low appetite, Panting / too hot, Soft-shell eggs, Weak / quiet, Injury, Isolated, Mortality. In Sofia's message this was "sudden activities". | Alert |
| **Timeline** | A hen's history of issues and events, newest first. In Sofia's message this was "last activity". | Daily log |
| **Alert** | A farm-level warning in the Alerts inbox: heat stress, egg drop, low stock, or a hen emergency. You mark it "done" once you've acted. | Issue |
| **THI** | Temperature-Humidity Index: one number that combines heat and humidity to show how stressed hens are. | Temperature alone |
| **Heat zone** | The band THI falls into: **Comfort < 70 · Alert 70 to < 76 · Danger 76 to 81 · Extreme > 81**. The research calls the top zone "Emergency"; the app and the updated Week 4 both label it **"Extreme"**. | Alert (the inbox item) |
| **Laying rate** | Eggs collected ÷ live hens × 100. | Egg count |
| **Egg drop** | The laying rate is more than **3 percentage points** below the average of the previous 7 days. | A "3% drop" |
| **Days left** | Feed on hand ÷ average daily use over the last 7 days. | — |
| **Order by** | The last safe day to order feed: today + days left − supplier lead time − 1 buffer day. | Delivery date |
| **Leg-band tag** | A band on a hen's leg with a QR code that encodes its ID. Used for floor-raised or free-range hens. | Barcode (the prototype uses QR codes, not 1-D barcodes); Cage tag |
| **Cage tag** | A QR code on the **cage front**, used for caged hens so the caretaker can scan without handling the bird. The app records which hen is in which cage. | Leg-band tag |
| **Band colour** | The colour of the physical leg band. It marks the hen's **batch** and never changes. | Status (the prototype still links the two; see 11.1) |
| **Condition** | How a hen is physically doing (healthy, sick, recovering), judged from a checklist of visible signs. | Status |
| **Status** | A hen's tracking category **in the app**: Active Layer, Observation, Medication or New Batch. It can change without touching the bird; a serious issue prompts a change. | Band colour; Condition |
| **Sentinel hen** | One of 20 to 50 healthy hens per house, tagged and checked weekly as an early-warning sample. | A hen tagged because of a problem |
| **Scheduled next check** | The date a hen should next be checked, set by a schedule based on its status (e.g., Medication: daily). The app still labels it "Next predicted check", but it is **not an AI prediction**. | ML prediction (that's on the roadmap) |

---

## Part 2: Screen map and demo path

### How the screens connect

```
Login ──► Home (dashboard) ◄──────────── back arrow on every screen goes to Home
           │
           ├─ Bottom tab bar:  Home · Log · Chickens · Stocks · Alerts (red badge = active alerts)
           ├─ Slide-in menu (profile icon or farm name):
           │    Home · Chickens · Stocks · Daily Log · Alerts · Farm Setup (Owner only) · Sign out
           ├─ Shortcut icons:  📝 Log · 🐔 Chickens · 🌾 Stocks · 🔔 Alerts · 🏡 Farm (Owner only)
           │
           ├─ Today's Log
           ├─ Chickens ──► sheets: Scan band QR · Add hen ──► Tag created · Leg-band tag · Log sudden issue
           ├─ Stocks ──► sheet: Record delivery
           ├─ Alerts (Active / History tabs)
           └─ Farm Setup (Owner only)
```

There are no web addresses for individual screens. Everything happens on one page, so the browser's Back button leaves the app. Use the in-app back arrow.

### Recommended 5-minute demo path

| Time | Do this | Screenshot |
|---|---|---|
| 0:00 to 0:30 | Open the app. "Tilaok, catch heat stress and egg drops before they cost you." Sign in as **Owner**. | `01-login.png` |
| 0:30 to 1:15 | **Home tour:** egg output 88.2% "3 fewer per 100 hens" (than usual, the last 7 days), heat **Danger**, "Order feed on or before Nov 11 · Delivery takes 2 days", weather and 4-day outlook, 30-day chart. | `02-home-dashboard.png` |
| 1:15 to 2:15 | **Today's Log:** show the fields, check **House temp °C** is 28 and **Humidity %** is 80 (the heat-zone pill reads Danger), then **Save log**. The toast says "Saved · Home, Stocks & Alerts updated". Return to Home to show it recalculated. | `04`, `06`, `07` |
| 2:15 to 2:45 | **Alerts:** heat, egg drop and low stock. Tap **Mark done** on one and show History. | `16`, `17` |
| 2:45 to 3:15 | **Stocks:** Calcium "Order now", Layer Mash "Low stock". **Record delivery** and the days left update. | `14`, `15` |
| 3:15 to 4:30 | **Chickens:** select a hen and show its timeline. **+ Add hen**, then **Save & generate QR** gives a real QR tag. **Log sudden issue → Injury** creates an emergency alert. | `08`, `10`, `11`, `12`, `13` |
| 4:30 to 5:00 | **Limitations and next steps** (Part 9): demo data, simulated scan, cloud database next. | — |

> **Demo tip:** if the room has internet, live weather replaces today's temperature and humidity when you sign in. Today's real weather may be in a calmer zone, so type **28 °C and 80 %** into **House temp °C** and **Humidity %** in Today's Log to show the Danger example from our pitch.
> - **If the internet fails,** the app falls back to built-in sample weather and still works.
> - **Backup:** the screenshots in `screenshots/v2/`.

---

## Part 3: Every part of the interface, screen by screen

### 3.0 On every screen

- **Phone frame:**
  - **On a laptop:** the app sits in a 390 × 844 phone mock-up with a black bezel, on a beige background.
  - **On a real phone:** it fills the screen.
- **Fake iOS status bar:** "9:41", signal and battery. Decorative only.
- **Font:** Figtree.
- **Icons:** simple line icons plus emoji.
- **Colours:**

  | Colour | Used for |
  |---|---|
  | Dark green | Main buttons and the active tab |
  | Cream | Headers |
  | Comfort green / Alert yellow / Danger orange / Extreme red | Heat zones and status pills |

- **Header on inner screens:**
  - round back arrow (always goes to Home);
  - screen title;
  - a grey "Offline" chip when live weather couldn't load.
- **Bottom tab bar** (all screens except Login):
  - Home (house), Log (pen), Chickens (hen), Stocks (box), Alerts (bell);
  - the active tab is green and bold;
  - Alerts shows a red badge with the number of active alerts.
- **Toasts:** a small dark message that appears for about 2 seconds after actions.

### 3.1 Login

Screenshot: `01-login.png`

| Part | What's there | What it does |
|---|---|---|
| Hero (dark green) | Tilaok logo, "TILAOK", tagline "Catch **heat stress & egg drops** before they cost you" | — |
| Role tabs | **Owner** / **Caretaker** (Owner selected) | Sets the role; Caretaker can't see Farm Setup |
| Email | Pre-filled `demo@tilaok.ph` | **Mock:** never checked |
| Password | Pre-filled `tilaok2026` | **Mock:** never checked |
| Fine print | "By continuing, you agree to our Terms of Service & Privacy Policy" | Underlined text, not links |
| **Sign in** button | Green | Goes to Home and loads live weather |
| **Continue with phone number** | Outlined button | **Mock:** shows the toast "Code sent to your phone" |
| "Demo credentials pre-filled · Skip" | Link | Same as Sign in |

### 3.2 Home (dashboard)

Screenshots: `02-home-dashboard.png`, `07-home-after-saving-log.png`, `20-home-live-weather.png`, `21-mobile-home.png`

From top to bottom:

1. **Header** (cream):
   - **"Sample Layer Farm ▾"**: opens the menu. It is not a farm switcher.
   - **Bell** with a red count: goes to Alerts.
   - **Profile icon**: opens the menu.
2. **Search pill:** "Search hens, stocks, and logs". It's a button that opens Chickens, not a real search box.
3. **Shortcut row:** 📝 Log · 🐔 Chickens · 🌾 Stocks · 🔔 Alerts · 🏡 Farm (Owner only).
4. **Chip row** (scrolls sideways; information only):
   - weather status: "Sample weather" when the live weather can't load, or "● Live weather";
   - "🐔 3,000 hens";
   - "📍 Nagcarlan";
   - "🚚 2-day feed delivery".
5. **7-day picker:** Nov 5 to Nov 11, with **Nov 8 = today**.
   - **Dots:** orange means a heat-Danger or egg-drop day, green means normal, dashed (Nov 11) marks the order-by date.
   - **Tapping a past day** switches the two tiles below to that day.
   - **Tapping a future day** shows a toast: "Nov 9 · Next check" or "Nov 11 · Last day to order feed".
6. **Two tiles:**
   - **🥚 Egg output:**
     - laying rate (**88.2%**) and egg count (**2,646 eggs**);
     - a pill: yellow **"3 fewer per 100 hens"** with "than usual (last 7 days)" under it if more than 3 points below the 7-day average, otherwise green "On track". N = the drop in points, rounded; it's never shown as "%" or "pts".
   - **🌡️ Heat stress:**
     - zone name in its colour (**Danger**);
     - "28°C · 80% humid";
     - an action tip:

     | Zone | Tip |
     |---|---|
     | Comfort | "Keep routine going" |
     | Alert | "Refresh water, watch panting" |
     | Danger | "Check waterers, run fans, shift feeding" |
     | Extreme | "Cool the house now, add water" |

7. **Feed banner** (🚚):
   - **"Order feed on or before Nov 11"** (or **"Order feed today"** once that date is today or has passed);
   - "Delivery takes 2 days · 2,000 kg Layer Mash left";
   - black **+ Record delivery** button, which opens the delivery sheet.
8. **Weather · Nagcarlan:**
   - a zone pill;
   - a card with the big temperature (28°), the condition ("Partly cloudy"), humidity and wind, and a weather emoji;
   - a **4-day outlook**: date, high temperature and heat-zone pill for each day.
     - **Sample:** Nov 9 32° Extreme · Nov 10 29° Danger · Nov 11 28° Danger · Nov 12 26° Alert.
9. **Your flock:**
   - heading with a "Show all" link;
   - a sideways-scrolling row of hen cards, each with:
     - a coloured circle with 🐔 (the band colour);
     - a green **+** to log an issue;
     - the ID;
     - a status pill: Active Layer, Observation, Medication or New Batch;
     - "Row A · 43 wks";
   - the last card is a dashed **+ Add hen**.
10. **30-day story (the chart, v4):**
    - **Tabs:** **Eggs | Feed | Heat**, Eggs first. One line at a time:

      | Tab | Line | Colour |
      |---|---|---|
      | Eggs | Egg output (%) | Green |
      | Feed | Feed eaten (kg a day) | Amber |
      | Heat | THI (temperature-humidity index) | Red |

    - **Labels (13px or larger):** today's value next to a dot ("88.2%"; on Heat, "THI 79.7"), the 30-day low and high on two light gridlines, the start date ("Oct 10") and "Today".
    - **Hot days** (Danger heat or worse) are shaded in the Danger tint on every tab, with a small "Hot days" key underneath.
    - **One plain caption per tab; it never names a cause:**
      - Eggs: "About 3 fewer eggs per 100 hens than usual (usual = last 7 days)", shown only when there is a drop;
      - Feed: "Hens ate about 327 kg a day this week, down from 335 kg before";
      - Heat: "5 days in Danger heat or worse this week".
    - **Chart type:** hand-drawn SVG line chart; no hover tooltips.
    - **Data:** **mock** for the first 29 days; **live** for today.
11. **Floating goal bar** (sticks to the bottom):
    - "2,646 of 2,761 egg goal today", with a progress bar and a **Log** button;
    - the goal is 92% of live hens, a fixed target.

### 3.3 Slide-in menu (drawer)

Screenshot: `03-drawer-menu.png`

- Covers 80% of the screen from the left, with the rest dimmed.
- **Top:** logo, "TILAOK", "Sample Layer Farm · Owner".
- **Items:** 🏠 Home · 🐔 Chickens · 🌾 Stocks · 📝 Daily Log · 🔔 Alerts · 🏡 Farm Setup (Owner only).
- **Bottom:** red **Sign out**.
- Tap outside the menu to close it.

### 3.4 Today's Log

Screenshots: `04-daily-log.png`, `05-daily-log-egg-warning.png`, `06-daily-log-manual-weather.png`

| Part | Details |
|---|---|
| Date header | **Nov 8** · "Today's log". The pill shows whether the log is saved, e.g. "Saved on this phone". Saving keeps the log and its effects (today's numbers, feed delivered) on the phone, so they survive a reload. |
| **Eggs collected** | Number field, default 2646. If eggs exceed live hens, it warns: "⚠️ Above your 3,000 live hens — double-check?" |
| **Mortality** | Default 1 |
| **Feed used (kg)** | Default 330 |
| **Feed delivered (kg)** | Default 0. Adds to Layer Mash stock. |
| **Inside the poultry house** card | **House temp °C** (28) and **Humidity %** (80) are always shown, filled in from the outdoor reading, with the hint "From outdoor weather. Change it if your house thermometer reads differently." The heat-zone pill (Danger) updates as you type. |
| **Save log** | Recalculates the laying rate, THI, feed stock and alerts, then returns Home with the toast "Saved · Home, Stocks & Alerts updated". If eggs exceed hens, the first tap changes it to **"Save anyway"** with the toast "Check eggs count first". |

Only today can be edited. There is no history list and no date picker.

### 3.5 Chickens (per-hen tracking)

Screenshots: `08-chickens.png`, `09` to `13`

| Part | Details |
|---|---|
| **Search box** | "Search ID, e.g. 26A-0104". Highlights the first matching hen. It doesn't filter the list. |
| **Scan band QR** button | Opens the scan sheet |
| **+ Add hen** button | Opens the Add hen sheet |
| **Selected-hen card** | Colour square, ID, "House 1 · Row A · 43 wks", **QR icon** to view the tag, pills (band colour · status, leg), **Last logged** (newest timeline entry), **Next predicted check** (date pill), green **+ Log sudden issue** |
| **Timeline** | Opens and closes. Shows the 3 newest entries, the newest with a green dot. |
| **All hens list** | "3 tagged". Each row has a colour square, ID, house and status, with ✓ on the selected hen. |

**Sample hens (mock):**

| ID | Band | Status | Leg | Location | Timeline | Next check |
|---|---|---|---|---|---|---|
| 26A-0101 | Green | Active Layer | Left | House 1 · Row A | "Normal eating, laying well" · "Routine health check" | Nov 12 |
| 26A-0102 | Yellow | Observation | Left | House 1 · Row A | "Low appetite noted" · "Moved to observation" | Nov 10 |
| 26A-0104 | Red | Medication | Right | House 1 · Row B | "Medication dose given" · "Panting reported" | Nov 9 |

**Pop-up sheets:**

- **Scan band QR** (`09-scan-band-qr.png`):
  - "Point your camera at the leg-band tag";
  - a black camera box saying "Looking for a tag…";
  - green **"Simulate scan: 26A-0104"** (**mock:** no real camera);
  - "Can't scan? Type the code": a text box plus **Find**, which replies "Found 26A-0101" or "ID not found".
- **Add hen** (`10-add-hen.png`):
  - **Auto-assigned code:** e.g., 26A-0105.
  - **House / Row:** House 1 · Row A, House 1 · Row B or House 2 · Row A.
  - **Age (weeks):** default 43.
  - **Band color:** Green, Yellow, Red or Blue.
  - **Leg:** Left or Right.
  - **Buttons:** **Save & generate QR** or **Not now**.
- **Tag created! / Leg-band tag** (`11-qr-tag-created.png`):
  - a **real QR code** that encodes `TILAOK:26A-0105`, with the ID under it;
  - **Download / print tag** saves a PNG image ("Tag downloaded");
  - **Close**.
- **Log sudden issue** (`12-log-sudden-issue.png`):
  - the hen's ID;
  - 7 issue chips;
  - **Note (optional)**;
  - **Save issue** or **Not now**.
  - **Weak / quiet, Injury and Mortality** raise an **EMERGENCY** alert: "Issue logged · Alert raised" (`13-issue-logged-alert-raised.png`).

### 3.6 Stocks

Screenshots: `14-stocks.png`, `15-record-delivery.png`

- **Banner** (📦):
  - "2 items need reordering soon" (or "All stocks look good");
  - "Layer Mash from your last 7 days of use · others from your estimates" (v5, #29). Every card except Layer Mash shows its daily use as "about N kg/day (your estimate)".
- **One card per supply, most urgent first.** Each card has:
  - name and status pill: **Order now** (red), **Low stock** (yellow) or **OK** (green);
  - kg used per day · delivery lead time;
  - big stock figure;
  - days left, with a coloured progress bar;
  - "Order on or before [date]", or "Order today" once that date is today or has passed;
  - **Record delivery** button.

| Item | Stock | Use per day | Lead time | Days left | Order by | Status | Live or mock |
|---|---|---|---|---|---|---|---|
| 🐚 Calcium / Shell Grit | 120 kg | 25 kg | 4 days | 4.8 | today | Order now | Mock figures, live formula |
| 🌾 Layer Mash | 2,000 kg | 327 kg (7-day average) | 2 days | 6.1 | Nov 11 | Low stock | **Live**, linked to the daily log |
| 🥣 Grower Crumble | 800 kg | 40 kg | 3 days | 20.0 | Nov 24 | OK | Mock figures, live formula |

- **Status rule:**
  - **Order now** if days left ≤ lead time + 1;
  - **Low stock** if days left ≤ 7;
  - otherwise **OK**.
- **Record delivery sheet:**
  - shows the item and its current stock;
  - "Delivered (kg)" field;
  - **Save delivery** shows the toast "Delivery recorded · Stock updated";
  - **Not now**.

### 3.7 Alerts

Screenshots: `16-alerts-active.png`, `17-alerts-history.png`

- **Tabs:** **Active (N)** | **History**.
- **Alert card:** icon, title, coloured pill, one-line detail, and **✓ Mark done**, which moves it to History.
- **Empty states:**
  - Active: "✅ All clear · No active alerts right now";
  - History: "🗂️ Nothing resolved yet".

| Alert | When it appears | Example text |
|---|---|---|
| Heat stress | Zone is Danger or Extreme | "Heat Stress: Danger" · **DANGER · HIGH HEAT** · "28°C · 80% humidity — Too hot & humid for hens" |
| Egg drop | Laying rate more than 3 points below the 7-day average | "Fewer eggs: about 3 fewer per 100 hens than usual" · **EGG DROP** · "Usual = your last 7 days" |
| Stock | Any item at Low stock or Order now | "Layer Mash · Low stock" · **LOW STOCK** · "2000 kg · 6.1 days left" |
| Hen emergency | Weak / quiet, Injury or Mortality logged | "26A-0104 · Injury" · **EMERGENCY** · "Hen needs attention today" |

### 3.8 Farm Setup (Owner only)

Screenshot: `18-farm-setup-owner-only.png`

| Field | Default | What it changes |
|---|---|---|
| Farm name | Sample Layer Farm | Header and menu, updated as you type |
| Town | Nagcarlan, Laguna | Location chip and the weather heading. The weather itself stays Nagcarlan. |
| Flock name | Flock A | Saved, but not shown anywhere yet |
| Live hens | 3000 | Egg goal and the "too many eggs" warning |
| Feed lead time (days) | 2 | Order-by dates and stock status |

**Save** shows the toast "Farm saved" and returns to Home. The Caretaker view has no Farm shortcut or menu item (`19-home-caretaker-view.png`).

---

## Part 4: The calculations, checked

Inputs are the Week 4 worked example: 3,000 live hens, 2,646 eggs, 28 °C, 80 % humidity, 330 kg feed used, 2,000 kg Layer Mash on hand, 2-day lead time.

| Feature | Formula in the app | Result shown | Matches our Week 4 spec? |
|---|---|---|---|
| **Heat stress (THI)** | (1.8T + 32) − (0.55 − 0.0055 × RH) × (1.8T − 26) | **79.7 → Danger** | ✅ Exact (NRC 1971 formula) |
| **Heat zones** | < 70 Comfort · 70 to < 76 Alert · 76 to 81 Danger · > 81 Extreme | Boundaries tested at 69.99 / 70 / 75.99 / 76 / 81 / 81.01 | ✅ The cut-offs match. ✅ "Extreme" is now the Week 4 label too. |
| **Laying rate** | eggs ÷ live hens × 100 | **88.2 %** | ✅ |
| **Egg-drop flag** | Today's rate more than 3 points below the average of the previous 7 days (91.6 %) | **"3 fewer per 100 hens"**, flagged | ✅ 3.4 percentage points, rounded and said in plain words |
| **Feed days left** | Stock ÷ 7-day average daily use (327 kg) | **6.1 days** | ✅ |
| **Order-by date** | Today + days left − lead time − 1 buffer, rounded down | **"Order feed on or before Nov 11"** | ✅ Same answer as Week 4 |
| **Stock status** | Order now if days ≤ lead + 1; Low if ≤ 7 | Layer Mash → Low stock | ✅ Now written into Week 4 (analytics method 3) |
| **Daily egg goal** | 92 % of live hens | **2,761** | 🟡 Week 4 lists the egg-goal bar (F6) but doesn't state the 92 % target |
| **4-day heat outlook** | THI from the forecast high temperature and average humidity | Zone pill per day | ✅ Same formula |

**Q&A angle:** "We use transparent formulas, not a black box. Every number on screen can be checked by hand." Part 4 is that proof.

---

## Part 5: Live vs. mock vs. planned (demo narration guide)

Use this to decide what to say during the demo. "Mock" is expected in an MVP; just don't present it as live.

| What's on screen | Status | What to say |
|---|---|---|
| THI, heat zone, action tips | **Live** | "Calculated the moment you save the log." |
| Laying rate and egg-drop flag | **Live** | "Compared with the flock's own 7-day average." |
| Feed days left and order-by date | **Live** (Layer Mash) | "Based on the last 7 days of actual use and the supplier's lead time." |
| Current weather and 4-day outlook | **Live** (Open-Meteo, Nagcarlan) | "Pulled automatically, so caretakers don't have to type it; they change it to a thermometer reading when they have one." |
| Alerts and Mark done | **Live** (rules on live numbers) | "Every alert comes from the same formulas." |
| QR tag generation and download | **Live** | "Each hen gets a printable leg-band QR." |
| Hen issue → emergency alert | **Live** | "Serious issues escalate immediately." |
| Owner vs Caretaker roles | **Live** (Farm Setup hidden for Caretaker) | "Caretakers log; owners configure." |
| 30-day chart history | **Mock** (sample data; today is real) | "The history here is sample data; in production it builds up from each day's log." |
| Sample hens and timelines | **Mock** | "Three sample hens to show the flow." |
| "Next predicted check" dates | **Mock** (set dates) | "A scheduled next check. Predicting it from history is on our roadmap." |
| Calcium and Grower Crumble stock | **Mock figures** (live formula) | "Sample supplies; same reorder logic." |
| Login | **Mock** | "Sign-in is simulated in the prototype; production uses Supabase Auth." |
| QR scanning | **Mock** (simulate button) | "Scanning is simulated here; the production app uses the phone camera." |
| Saving data | **Live on the phone only.** Today's daily log, and whether it is waiting to send, are kept in the browser's storage and survive a reload; hens, stocks and setup reset. Drawer → Demo controls → **Reset demo data** brings back the worked example. | "Your log stays on this phone even after you close the app; production also sends it to a cloud database." |
| Sending entries | **Mock (no server).** With no signal (Drawer → Demo controls → **No signal**, or the phone really offline), a saved log shows **"Waiting to send"** on the log and on Home. When signal returns it changes to **"Sent"** and a toast appears; nothing is actually uploaded. | "No signal at the farm? The log is saved on the phone and sends itself when signal comes back." |
| "Today" = Nov 8, 2026 | **Mock** (fixed demo date) | "We fixed the demo date to match our worked example." |
| Phone login, Terms/Privacy links, farm switcher ▾ | **Placeholder** | Don't tap these during the demo. |

---

## Part 6: Technology

### 6.1 Stack: observed, inferred, planned

| Layer | **Observed** (proven from code or the live site) | **Inferred** | **Planned for production** (Week 4) |
|---|---|---|---|
| App type | One web page shown as a phone-sized app; responsive at phone width | Designed mobile-first | **Installable web app (PWA)** that runs in any phone browser; native Android/iOS apps later (E6) |
| Front-end | Plain **HTML, CSS and JavaScript** in one `index.html` file; no framework, no build step | — | **React + Vite** |
| Mobile | Same web page; fills the screen on phones | — | Same React web app, installable to the home screen (PWA). Native apps only once demand is proven (E6). |
| Styling | Hand-written CSS with colour variables; **Figtree** font (Google Fonts) | Layout follows Instacart's app *patterns* (cards, chips, bottom sheets), per the repo's design notes | Not specified in Week 4 (the old plan said Tailwind CSS) |
| Charts | **Hand-drawn SVG** line chart; no chart library | — | **Recharts** or **Chart.js** |
| Icons | Inline SVG icons plus emoji | Lucide-style icons copied by hand | — |
| QR codes | **qrcodejs 1.0.0** (from cdnjs): generates the QR and the PNG download | — | Same, plus camera scanning (S2) with a library such as html5-qrcode or ZXing |
| Weather | **Open-Meteo API** (free, no key, **non-commercial use only**); Nagcarlan coordinates, Asia/Manila time zone | — | Open-Meteo **commercial plan**, per farm location, before charging farms (price to confirm) |
| Data storage | **Browser storage (`localStorage`)** for today's daily log and its effects, the waiting-to-send list, the No signal demo switch and the language (Filipino or English). Everything else is kept in page memory and resets on reload. | — | **Supabase** (PostgreSQL) |
| Login | **Simulated** (credentials not checked) | — | **Supabase Auth** with row-level security |
| Calculations | JavaScript functions in the page (THI, 7-day averages, order-by) | — | SQL views or TypeScript functions (same formulas) |
| AI / ML | **None** | — | ML forecasting (roadmap E1), once farms have data |
| Hosting | **GitHub Pages** (free), from the `main` branch | — | **Vercel** and the **Supabase Free plan**; Supabase Pro at USD 25 a month (about ₱1,600) when needed |
| Development | Git history: 5 commits, Nov 29 to Dec 1. v1 was built first; v2 is a visual restyle with the same features. | Built with **AI-assisted development (Claude Code)**; the repo contains `CLAUDE.md` and a design-skill folder | — |
| Cost | ₱0 | — | ₱0 during MVP (free tiers) |

### 6.2 Why the prototype uses a simpler stack than the plan (Q&A answer)

> "For the MVP we built a lightweight, single-page prototype so we could test the workflow and the formulas with farmers quickly and at zero cost. The calculations are the same ones the production app will use. The next build keeps the same screens and formulas and adds Supabase for the database and login, using React as an installable web app. Native phone apps come later, once farms show demand."

### 6.3 How data flows today vs. in production

```
PROTOTYPE (today)
  Caretaker types the daily log ─┐
  Open-Meteo weather (live) ─────┼─► formulas in the page ─► Home tiles, Alerts, Stocks, chart
  Sample history and hens (mock)─┘          (daily log kept on the phone; the rest resets on reload)

PLANNED BUILD (Week 4, Figure 4)
  Phone browser (React PWA) ─► HTTPS ─► Supabase (PostgreSQL + Auth + row-level security)
     │                                    ├─ checks the login, stores the record
     │                                    ├─ same formulas as SQL views or TypeScript functions
     │                                    └─ 30-day history built from real daily logs
     ├─ live weather per farm location (Open-Meteo, commercial plan)
     ├─ QR tags generated on the phone; camera scanning (S2)
     └─ Home and Alerts drawn from Supabase results; SMS/messaging alerts later (S5)
  After the MVP: sensors (E3), forecasting (E1, E2), native apps (E6) plug in without changing the core.
```

### 6.4 Privacy and security (what to say)

**Prototype:**
- It keeps today's daily log, the logs waiting to send and the chosen language in the phone's browser storage (`localStorage`). Nothing is sent to a server.
- The only outside requests are the font, the QR library and weather, and none of them carries farm data.

**Production:**
- Each farm sees only its own data, enforced by row-level security.
- HTTPS everywhere.
- Written consent under the **Data Privacy Act of 2012 (RA 10173)**.
- Farms own their data and can export or delete it.
- No data is shared with feed suppliers or others without consent.

---

## Part 7: Updated Week 4 feature list vs. the prototype

Week 4 marks all eight Must-Have features as "Built". This table shows what "built" means in detail, so nobody overclaims.

| Week 4 feature | In the prototype? | Notes |
|---|---|---|
| F1 Sign-in, roles and farm setup | ✅ Login simulated | Owner / Caretaker roles work; Farm Setup has 5 fields, Owner only. Flock name not displayed yet. Phone-number sign-in is a placeholder. |
| F2 Daily log with live weather | ✅ | Today only; house temperature and humidity fill in from the outdoor reading and can be changed; warns if eggs exceed live hens |
| F3 Heat-stress level and 4-day outlook | ✅ | Formula exact; zones Comfort / Alert / Danger / Extreme; tip per zone; 4-day outlook from the live forecast |
| F4 Egg-drop flag | ✅ | Exact rule |
| F5 Stocks and order-by dates | ✅ | Live for Layer Mash; Calcium and Grower Crumble are sample figures with the same formula; Record delivery works |
| F6 Home dashboard | ✅ (visual) | Tiles, 7-day strip, weather, 30-day chart with Eggs / Feed / Heat tabs (mock history; no tooltips), egg-goal bar |
| F7 Hen tagging and follow-up | ✅ Camera scan simulated | QR tags generated for real; search and type-the-code work; timeline; 7 issue types; next check date is a set date (label still says "predicted") |
| F8 Alerts | ✅ | Active / History tabs; heat, egg-drop, stock and hen emergencies; Mark done |
| S1 to S7 (accounts, camera scanning, feed-intake flag, audit trail, SMS alerts, reports, offline/Filipino) | ❌ (expected), offline and Filipino partly in v4 | Next build, before pilot farms. v4 already keeps logs waiting to send with no signal, and has a Filipino / English switch (login and side menu) for Home, Daily log and Alerts; Chickens, Stocks and Farm Setup are still English. |
| E1 to E6 (ML forecasting, feed forecasting, sensors, multi-farm, buyer report, native apps) | ❌ (expected) | After testing and validation |

**Sofia's Dec 1 items, now inside Week 4:**

| Sofia's item | Week 4 home | In the prototype? |
|---|---|---|
| Each hen has a barcode or ID | F7 QR leg bands; camera scanning is S2 | ✅ Partial: tags real, scanning simulated |
| Log a hen's last activity | F7 timeline | ✅ |
| App predicts next activities | F7 "next check date"; forecasting is E1 | ⚠️ A set date. Present it as scheduled. |
| Log sudden activities | Log sudden issue screen | ✅ Serious issues raise emergency alerts |
| Side menu (POS-admin style) | Side menu (screen 4) | ✅ Phone menu plus bottom tab bar |
| "Generate feeds" in Stock | Closest is E2 Feed requirement forecasting (future) | ❌ Not built |
| Alert levels | F3 zones and F8 alert types | ✅ |

---

## Part 8: Fix before Thursday (forward to Cristine)

> Hi Cristine! The prototype looks great and all the formulas check out. A few small fixes would stop a panelist from catching something live. Each one should take about 5 to 15 minutes.

**Must-fix (1 left: item 1):**
1. **Dates are frozen at Nov 8, 2026.**
   - **Problem:** with internet on, the live forecast for Dec 2–5 shows up labelled "Nov 9–12".
   - **Fix:** use the real date (`new Date()`) for "today", or at least label the forecast with the real dates from Open-Meteo.
2. ~~**Rename "Extreme" to "Emergency".**~~ **Dropped (Dec 1):** the updated Week 4 adopts "Extreme" as the app's label and notes that the research calls it Emergency. Keep the prototype as it is; make sure the **pitch deck** says "Extreme" too.
3. ~~**Validate the log form.**~~ **Done in v5 (#16).** Save log now checks every field and refuses letters, blanks, negatives, decimal eggs or mortality, mortality above the live hens and humidity above 100. A toast (English or Filipino) names the first wrong field, and nothing is saved.
4. ~~**Change the "Saved on phone" / "Offline · saved on phone" label.**~~ **Done in v4 (#3).** Saving the daily log now keeps it on the phone, so "Saved on this phone" is true. When live weather fails, the chip says "Sample weather".
   - **Problem (v3):** nothing was actually saved, so a panelist who reloaded the page would catch it.
5. ~~**The Alert zone (THI 70 to < 76) creates no alert.**~~ **Not a bug any more (Dec 1).** Week 4's risk table says to show the level on Home and **alert only on rising risk or Extreme**, so no alert in the Alert zone is the intended behaviour.
   - **Demo only:** live weather may land in a calm zone (the test run gave 24 °C / 95 % = THI 74.7, Alert). Type 28 °C / 80 % into the house temperature and humidity fields to show the Danger example.
   - **Small mismatch to know about:** the prototype raises a heat alert at **Danger** as well as Extreme, while the Week 4 mitigation says "Extreme". If asked: "In the pilot we start alerting at Danger and tighten it to rising risk or Extreme once farmers tell us the alerts are too frequent."

**Nice-to-have:**
- **"Next predicted check" label:** rename it "Next scheduled check" (decided Dec 1; see 11.4).
- **Scan sheet:** add a close or cancel button (right now you have to tap outside it).
- **Hens chip on Home:** make it update when Live hens changes in Farm Setup.
- **Hidden extra hen:** the code starts from 3,001 hens; with 0 mortality the app shows 3,001.
- ~~**Chart note:** show "Egg output dropped … after 4 straight days of high heat" only when there really is a drop.~~ Done in v4 (#7): the note is gone; the Eggs tab caption shows only when there is a drop and names no cause.
- ~~**Typo:** "1 item need reordering" should read "1 item needs".~~ Done in v5 (#29).
- **Favicon:** add one (the only console error is a missing favicon).
- **CLAUDE.md:** it still mentions the deleted v1 file.

---

## Part 9: Limitations to state in the demo (4:30 to 5:00 slot)

Say these confidently; the professor expects an MVP.

1. **Demo data:** the 30-day history and sample hens are demo data. Real history builds up from daily logs once we connect the database.
2. **Saving:** the prototype doesn't save between sessions yet. **Next: Supabase** for the cloud database, login and per-farm privacy.
3. **QR scanning:** it's simulated. **Next:** phone-camera scanning.
4. **Next-check dates:** they are scheduled, not predicted. **Next:** forecasting from farm history (ML) once pilots generate enough data.
5. **Weather licence:** the free weather service is for non-commercial use. **Next:** a commercial weather plan before we charge any farm.
6. **Next features (Should-Haves S1 to S7):** accounts and saved data, camera scanning, a feed-intake drop flag, an entry audit trail, SMS alerts, reports, offline entry and Filipino language. Then the pilot at Riverfarm and nearby Nagcarlan farms (January to February 2027).

---

## Part 10: Tech Q&A prep (likely panel questions)

| # | Question | Suggested answer |
|---|---|---|
| 1 | **Is this real data or mock?** | "Both, clearly separated. The heat, egg-drop and feed calculations run live on what we type, and the weather is live from Open-Meteo. The history and sample hens are demo data, because a new farm has no history yet." |
| 2 | **How does the app predict the next activity?** | "In the MVP it's a **scheduled** next check, a rule, not AI: hens on medication are checked daily, under observation every 2 days, after a serious issue the next day, and sentinel hens weekly, plus vaccination due dates. In Week 4 we argued that a new farm has no data to train a model on, so ML forecasting is on our roadmap once farms build up records." See 11.4. |
| 3 | **Why no AI or machine learning?** | "Published poultry forecasting models need years of farm records (Adejola et al., 2025). Transparent formulas let farmers and vets check every number. ML comes later (roadmap E1)." If asked about the **Egg outlook** on a tagged hen's card: "That's a plain rule from her own Laid / Didn't lay records, not ML. It says 'Not enough data' until she has 14 checked days in the last 28, and its track record shows how often it has been right." See `PROTOTYPE_ALIGNMENT.md`, section E, row E6. |
| 4 | **How is heat stress computed?** | "With the THI formula from NRC (1971), used by Kim et al. (2024). Example: 28 °C and 80 % humidity gives THI 79.7, which is the Danger zone. Above 81 is the top zone; the research calls it Emergency and our app calls it Extreme." Show Part 4. |
| 5 | **How do you tag thousands of hens?** | "We don't tag every hen. We tag any hen the moment a problem is spotted, plus 20 to 50 healthy 'sentinel' hens per house as an early-warning sample. The flock-level daily log covers everyone. For caged hens the QR goes on the cage front, so there's no handling; floor-raised hens get printable QR leg bands, generated in the app." See 11.2 and 11.3. |
| 6 | **Does the barcode scanning work?** | "The QR tags are generated for real and can be printed. Camera scanning is simulated in the prototype; the production app uses the phone camera with an open-source scanner library. You can also type the ID." |
| 7 | **What happens without internet?** | "The calculations don't need internet. The caretaker can always type a thermometer reading into the house temperature and humidity fields. With no signal, the daily log is saved on the phone and marked 'Waiting to send'; it sends when signal returns. In the prototype the sending is simulated, because there's no server yet." |
| 8 | **Where is the data stored? Is it secure?** | "The prototype keeps today's log only in the phone's browser storage and sends nothing to a server. Production uses Supabase with PostgreSQL and row-level security, so each farm only sees its own data, over HTTPS, with consent under RA 10173." |
| 9 | **What technology did you use?** | "The prototype is a lightweight web app (HTML, CSS, JavaScript) hosted free on GitHub Pages, with Open-Meteo for weather and a QR library. The next build uses React as an installable web app with Supabase for login and data, all on free tiers during the MVP. Native phone apps come later." |
| 10 | **Why does the prototype stack differ from your plan?** | See Part 6.2: "fast, zero-cost testing of the workflow; same formulas carry over." |
| 11 | **How was it built? Did you use AI?** | "Yes, we used AI-assisted development (Claude Code) to build the prototype quickly. The product decisions are ours: the formulas, thresholds, screens and workflow, all from our customer research and Week 4 design." Decide as a team whether to volunteer this. It's visible in the public repo. |
| 12 | **What if Philippine summers are always 'Danger'? Won't farmers ignore alerts?** | "Real risk. We show the level on the dashboard, notify only on rising risk or Extreme, and calibrate the thresholds with an animal-science adviser using pilot data." |
| 13 | **How much does it cost to run?** | "₱0 during the MVP on free tiers. After launch, hosting is about ₱1,600 a month, within about ₱12,200 a month of fixed costs. A commercial weather licence comes on top; we're confirming its price." |
| 14 | **Can it scale to multiple farms or houses?** | "The data model is per farm, with houses and rows already on each hen's tag. Multi-house comparison is in the Standard plan, and multi-farm management is on the roadmap (E4)." |
| 15 | **What does "3 fewer per 100 hens" mean exactly?** | "Today's laying rate is 3.4 percentage points below the flock's average for the previous 7 days. Per 100 hens that's about 3 fewer eggs, so we say it that way instead of a percentage. Our flag fires at more than 3 points." |
| 16 | **How does this help Riverfarm's unaccounted inventory losses?** | "Every week the caretaker counts what's in the storeroom. Tilaok compares that with what deliveries and daily use say should be there, and shows the gap, e.g., '120 kg unaccounted this week'. Losses become visible within a week instead of at the next delivery. And every entry shows who logged it and when (S4, entry audit trail)." The audit trail is Week 4's answer (S4); the weekly count is our addition. Both are planned, not in the prototype. See 11.15. |
| 17 | **Who actually uses the app every day?** | "The caretaker logs once a day, after the last egg collection, in under 2 minutes. It replaces the paper logbook they already keep. The owner gets the alerts, even when away from the farm, and makes the decisions that cost money: ordering feed, calling the vet." See B1 to B3. |
| 18 | **How will you get customers?** | "We start local and hands-on. In January and February 2027, 3 to 5 farms near Nagcarlan, starting with Riverfarm, use Tilaok free for 30 days. From March to June we convert them to paid plans and add farms through referrals, egg-producer associations and feed dealers, aiming for about 14 paying farms, our break-even. In the second half of 2027 we expand to Batangas and Quezon." See B4. |
| 19 | **What happens after the free pilot?** | "On day 30 we show the owner what Tilaok caught: heat days, feed shortages avoided, missing feed found. Then we offer the annual plan, which gives 2 months free." See B6. |
| 20 | **Aren't feed company technicians already advising farms for free?** | "Yes, and we see them as partners. Tilaok gives them the farm's records to work from during visits, and feed dealers are how we reach farms." See B9. |
| 21 | **What does a farm pay to get started?** | "A ₱1,500 onboarding visit, free for pilot farms. It covers setting up the app, training the caretaker on the daily log and printing the first QR tags for hens under observation or medication. Extra tags, and a thermometer if the farm wants in-house readings, are sold at cost. Then ₱499 a month for Starter, which includes both the owner and the caretaker." See B5. To show it, sign in as the **Owner** and open **Plans & pricing** from the drawer (or **See plans** on Login's Owner tab): the **Free pilot** card at the top shows the free 30 days and the waived onboarding fee, and the footer lists the payment methods. The Caretaker doesn't see pricing. |
| 22 | **Can you legally charge farms using a free weather service?** | "Not on the free plan: it's for non-commercial use. That's fine for the prototype and the free pilot. Before the paid launch we subscribe to Open-Meteo's commercial plan; it's listed in our costs as 'to confirm'." |
| 23 | **How did you arrive at ₱499?** | "Three checks: it's small next to the value of eggs (about 0.05 of a percentage point of laying rate on a 5,000-hen flock); it sits between FarmKeep and Farmbrite, which only keep records; and egg prices fell 7.9 % this year, so farmers are price-sensitive. We'll test it in owner interviews with four price questions: too cheap to trust, a bargain, expensive but worth considering, too expensive." To show all three plans, open **Plans & pricing** as the **Owner** from the drawer, Login or Farm Setup: it marks Starter as the fit for the demo's 3,000 hens and toggles monthly / annual prices. It's read-only; prices are estimates and nothing is charged. |
| 24 | **Why a web app instead of a Play Store app?** | "It runs in any phone browser with no app-store step, so a farmer can start during the first farm visit. The next build can be installed to the home screen. Native apps come once demand is proven (E6)." |

---

## Part 11: Open questions and weak areas

These are "how exactly?" questions a panelist could ask, where our documents or prototype don't yet give a firm answer. Each item lists what we have now and a **suggested answer** for the group to accept or change.

> **Priority:** our professor cares most about **how the business works and how the daily work actually happens**. Start with **11.0 (business and daily operations)**. Sections 11A to 11E cover how each feature works on the farm. Minor technical notes are at the end and are low priority.

**Status key:**
- ✅ **Answered:** we have a clear answer in our documents.
- 🟡 **Partly answered:** there's an answer, but it has a hole a panelist could find.
- ❌ **Open:** no agreed answer yet. The group needs to decide.
- 🟢 **Decided (Dec 1):** the Technology Lead accepted the suggested answer. It is now our position for Q&A.

### Top questions for Thursday

**Business and daily work (all decided Dec 1):**
1. **What does a normal day on the farm look like with Tilaok?** (B1). 🟢 Use the B1 table as the demo and Q&A story.
2. **Why would a caretaker bother logging every day?** (B2). 🟢 It replaces the paper logbook they already keep, so it's no extra work, and the owner sees who logged.
3. **How do we get to 14 paying farms, and how soon?** (B4). 🟢 Now in Week 4's launch phases: pilot Jan to Feb 2027 → about 14 paying farms by Mar to Jun 2027 → 25 to 50 in H2 2027.
4. **How does a free pilot turn into a paying customer?** (B6). 🟢 A one-page "what Tilaok caught" summary on day 30, then the annual-plan offer.
5. **Which customer asked for per-hen tracking?** (11.17). 🟢 Heat and egg drops are the validated headline; per-hen tracking gets validated in the pilot.

**Already decided (Dec 1):**
- **How we know a hen is sick** (11.1): a checklist of visible signs. The hen's status lives in the app, separate from its band colour.
- **How we tag thousands of hens** (11.2, 11.3): only problem hens plus 20 to 50 "sentinel" hens per house. Caged hens get a QR on the cage front; floor-raised hens get leg bands.
- **What "predicted next check" means** (11.4): a check schedule based on the hen's status, not a prediction.
- **Where temperature comes from** (11.8): **revised to match Week 4.** Live town weather fills it in automatically; a caretaker with a thermometer changes it to an in-house reading at about 2 pm; pilot farms compare the two.

### 11.0 Business and daily operations (start here)

**B1. What does a normal day on the farm look like with Tilaok?** 🟢 Decided (Dec 1): the table below. Note that the "Today's checks" list is planned, not in the prototype.
- **Suggested answer** (use this as the story for the demo and Q&A):

  | When | Who | What happens |
  |---|---|---|
  | Morning (about 6 am) | Caretaker | Feeds the hens and notes how many sacks were used. Walks the houses. If a hen looks sick: tags it and logs the issue. Serious issues alert the owner right away. |
  | Morning | Caretaker | Opens the **"Today's checks"** list (hens on medication or observation, and sentinel hens due) and checks them. |
  | Throughout the day | Caretaker | Collects eggs and tallies trays on the usual paper sheet or whiteboard. |
  | About 2 pm | Caretaker | If the farm has a thermometer, reads it inside each house (peak heat). Otherwise live weather fills it in. |
  | About 3 pm, after the last collection | Caretaker | Fills in the **daily log**: eggs, deaths, sacks used, deliveries, temperature. It takes under 2 minutes. |
  | Right after saving | Tilaok | Works out the heat level, checks for an egg drop and counts feed days left. It sends alerts to the owner's phone. |
  | Any time, even away from the farm | Owner | Checks the dashboard and acts on alerts: tells the caretaker to run fans or add water, orders feed before the "order by" date, calls the vet. Marks each alert done with what was done. |
  | Weekly | Caretaker, then owner | Caretaker counts the storeroom stock. Owner sees any unaccounted stock and reviews the week. |
  | Monthly | Owner | Pays the subscription. On Standard and above, receives a PDF report. |

**B2. Why would a caretaker bother logging every day?** 🟢 Decided (Dec 1): the suggested answer below
- **The gap:** the owner pays, but the caretaker does the work. If caretakers skip logs, every alert stops working.
- **Suggested answer:**
  - It **replaces the paper logbook** they already keep, so it adds no extra work.
  - The owner asks for it as part of the job, and the app shows the owner who logged and when.
  - It helps the caretaker too: if a problem shows up, the caretaker has a record of having reported it.
  - If the caretaker has no smartphone, the owner enters the log from the paper sheet.

**B3. Who acts on an alert, especially when the owner is away?** 🟢 Decided (Dec 1): the suggested answer below
- **The gap:** we haven't said who is responsible for each kind of alert.
- **Suggested answer:**

  | Alert | Caretaker does right away | Owner decides |
  |---|---|---|
  | Heat (Danger or Extreme) | Runs fans, refreshes water, checks sentinel hens | Longer-term fixes (more fans, shade) |
  | Egg drop | Checks hens for signs of illness | Whether to call the vet |
  | Low feed | — | Places the order before the "order by" date |
  | Hen emergency | Separates the hen | Whether to call the vet or cull |

  - Owners often don't live on the farm, so alerts go to **both** the owner and the caretaker.

**B4. How do we get to 14 paying farms, and how soon?** ✅ Answered in the updated Week 4 (Part G, Table 16).
- **What we have:**
  - Break-even is **about 14 paying farms** (₱12,200 fixed cost ÷ ₱896.83 per farm = 13.6). It was 15 in the old Week 4.
  - **Beachhead:** Nagcarlan and nearby Laguna towns, starting with Riverfarm.
  - **Launch phases:**

    | Phase | Timing | Target |
    |---|---|---|
    | 1. Pilot | Jan to Feb 2027 | 3 to 5 farms near Nagcarlan, free for 30 days |
    | 2. Paid launch in Laguna | Mar to Jun 2027 | About 14 paying farms (break-even) |
    | 3. CALABARZON expansion | H2 2027 | Batangas and Quezon; 25 to 50 paying farms |

- **Answer:**
  1. **Riverfarm and 2 to 4 neighbouring farms pilot first.** One demo farm convinces its neighbours, and a small area keeps visits affordable.
  2. **Convert pilots to paid**, then grow through referrals, association meetings and feed-dealer flyers.
  3. **Expand** through associations and feed dealers in Batangas and Quezon.
- ⚠️ **Not in Week 4:** our earlier idea of paying feed dealers a **referral fee**. Week 4 only says dealers "refer customers". Don't promise a fee unless Raymond adds it to the costs.
- Week 6's first-year projection should use the same phases.

**B5. Who sets up a new farm, and who pays for tags?** 🟢 Decided (Dec 1), **revised to match Week 4**. Get a real price for tags (and thermometers) before quoting a number.
- **The gap:** a farm needs setup, printed tags and caretaker training before Tilaok works. We haven't said who does each one, or who pays.
- **Answer (Week 4's offer):**
  - The **₱1,500 onboarding fee** covers one farm visit: we set up the farm in the app, **train the caretaker on the daily log** and **print the first QR tags** for hens under observation or medication.
  - **Thermometers are optional.** Live weather fills in temperature and humidity; a farm that wants in-house readings can buy a thermo-hygrometer, sold at cost. (Our earlier answer of "a thermometer in every house" is no longer the plan.)
  - Extra tags are sold at cost.
  - Pilot farms get the onboarding visit free.

**B6. How does a free pilot turn into a paying customer?** 🟢 Decided (Dec 1): the suggested answer below
- **What we have:** a free 30-day pilot for every plan.
- **The gap:** we haven't said what we measure in the pilot or how we ask the farm to pay at the end.
- **Suggested answer:**
  - During the pilot, track **logs completed**, **alerts acted on**, **feed stock-outs avoided** and **unaccounted feed found**.
  - On day 30, show the owner a one-page summary ("Tilaok caught 3 heat days and 1 feed shortage, and found 120 kg of missing feed").
  - Then offer the annual plan (2 months free).
  - Week 4 matches this: its pilot success measures are **logs on most days, alerts marked done, and farmers reporting they acted on them**, and a **monthly farm summary** keeps showing the value after the pilot.

**B7. How do we prove Tilaok is worth the price?** 🟢 Decided (Dec 1): the suggested answer below
- **What we have:** at ₱6.30 per egg, 1 percentage point more laying on a 5,000-hen flock is worth about ₱9,450 a month, against ₱499.
- **The gap:** we can't claim Tilaok **causes** that gain, and a panelist may push on it.
- **Suggested answer:**
  - Lead with savings that are **easy to see**: no feed stock-outs, missing feed found by the weekly count, sick hens caught earlier.
  - Use the egg example to show that the price is small next to the value, not as a promise. Week 4's version: **Starter costs about as much as 0.05 of a percentage point** of laying rate on a 5,000-hen flock.

**B8. Who answers farmers' questions?** 🟢 Decided (Dec 1): the suggested answer below
- **What we have:** ₱5,000 a month for support in our fixed costs.
- **The gap:** we haven't said who that is, when they're available, or in what language.
- **Suggested answer:** one part-time support person who answers through **Messenger or Viber**, in **Filipino and English**, during farm hours. (Week 4 BMC block 4 says Messenger or Viber, Filipino and English.)

**B9. What do farms use today, and who else gives them advice?** 🟢 Decided (Dec 1): the suggested answer below
- **What we have:** competitors FarmKeep and Farmbrite (record-keeping only), plus paper logbooks.
- **The gap:** **feed companies' technical representatives** visit layer farms for free and give advice on heat, feed and health. A panelist from the area may know this.
- **Suggested answer:** they're a **partner, not a competitor.** Tilaok gives them the farm's records to look at during visits, and feed dealers are our main sales channel (B4).

**B10. Is per-hen tracking part of every plan?** ✅ Confirmed in the updated Week 4: "Every plan includes all eight MVP features, including hen tagging."
- **Suggested answer:**
  - Yes, every plan includes it, the same way every plan includes the heat alerts.
  - Tags are sold at cost (B5), so a farm with more tagged hens isn't charged more for the app.

### 11A. Per-hen tracking (added Dec 1)

**11.1 How is a hen's condition actually decided?** 🟢 Decided (Dec 1): the suggested answer below
- **What we have:**
  - In the prototype, a hen's **status is just its band colour**: Green = Active Layer, Yellow = Observation, Red = Medication, Blue = New Batch.
  - You choose the colour once, at **Add hen**.
  - Status **can't be changed afterwards**.
  - Logging an issue (even Injury) **doesn't change the status**.
- **The gap:**
  - We have no criteria for what puts a hen under "Observation" or "Medication", or who decides that.
  - Three ideas are fused into one: the hen's **condition** (healthy, sick, recovering), its **status** in the app, and the physical **band colour**. If a hen gets sick, does the caretaker swap its leg band?
- **Suggested answer:**
  - The caretaker sets the status from **visible signs on a short checklist**: appetite, panting, comb colour, droppings, activity, egg shell quality. The 7 issue types already cover most of these.
  - A serious issue **prompts** a status change, e.g., "Move 26A-0104 to Observation?"
  - **Separate band colour from status:**
    - the band colour marks the **batch**;
    - the status lives **in the app** and can change without touching the bird.
  - A vet or animal-science adviser confirms the checklist during the pilot.
- **Prototype gap:** the prototype still ties status to band colour and can't change it. In the demo, call it "the status we set when tagging" and describe the planned behaviour above.

**11.2 Which hens get tagged?** 🟢 Decided (Dec 1): the suggested answer below
- **What we have:** Q&A #5 says tags are for "hens that need attention, plus sample birds". But the Add hen form defaults to **Green / Active Layer**, and there's a **New Batch** status, which suggests healthy hens get tagged too.
- **The gap:**
  - A sick hen is usually spotted **before** it has a tag. What does the caretaker do: tag it first, then log the issue?
  - How many tagged hens is "normal" for a 3,000-hen farm?
- **Suggested answer:**
  - Tag **two groups**:
    - **(a)** any hen the moment a problem is noticed. Tag it, then log the issue: about 30 seconds.
    - **(b)** a small **sentinel sample**, e.g., 20 to 50 hens per house, checked on a schedule as an early-warning panel.
  - The flock-level daily log still covers everyone.
- **Week 4 check:** Week 4 supports group **(a)**: tags go to "hens that need attention", and the pilot prints the first tags "for hens under observation or medication". **Sentinel hens (b) are not in Week 4.** Mention them only as "something we'll try in the pilot".

**11.3 Can you physically tag and scan a hen in a cage?** 🟢 Decided (Dec 1): cage QR for caged hens, leg bands otherwise. ⚠️ Still to confirm: how Riverfarm houses its hens.
- **What we have:** coloured leg bands with a printed QR code.
- **The gap:**
  - Most Philippine layer farms use **battery cages**. Reaching a hen's leg to scan it is slow and stresses the bird.
  - Paper QR codes on a leg band face droppings, dust, moisture and pecking.
  - We haven't stated the band material or the cost per band.
- **Suggested answer:**
  - **Option A:** put the QR on the **cage front** (cage ID), and record which hen is in which cage. Scanning is then fast and needs no handling.
  - **Option B:** keep leg bands for free-range or floor-raised birds, using **laminated or plastic printed bands** at about ₱5 to ₱15 each (to be confirmed).
  - The prototype already supports **typing the ID** as a fallback.
- **Week 4 check:** Week 4 mentions **leg bands only**; cage-front tags (Option A) are our addition. Week 4's risk table covers lost or unreadable bands: "search or type the code; reprint the tag."

**11.4 How is the "next check" date set? Is it a prediction?** 🟢 Decided (Dec 1): the schedule table below
- **What we have:**
  - The sample hens have **hard-coded** dates.
  - **Every new hen gets today + 3 days**, whatever its status.
  - The label says "Next **predicted** check". Our Q&A answer says it is **scheduled, not predicted**.
- **The gap:** there is no rule linking the date to the hen's status or latest issue. And Sofia's message said the app "predicts the next activities", which is broader than checks.
- **Suggested answer:** a **simple, transparent schedule table**, e.g.:

  | Status | Next check |
  |---|---|
  | Medication | Daily, until the course ends |
  | Observation | Every 2 days |
  | After a serious issue | Next day |
  | Active Layer (sentinel) | Weekly |

  - Add **vaccination and deworming due dates** from a standard layer schedule.
  - Rename the label to "**Next scheduled check**".
  - ML prediction stays on the roadmap (E1).
- **Prototype gap:** the label still says "Next predicted check", and new hens still get today + 3 days. Ask Cristine to rename the label (add it to Part 8). In the demo, say "scheduled check".
- **Week 4 check:** Week 4 F7 says "**next check date**" and never "predicted", so the rename matches the submitted document.

**11.5 What happens when a tagged hen dies?** 🟢 Decided (Dec 1): the suggested answer below
- **What we have:**
  - Logging **Mortality** on a hen raises an Emergency alert.
  - The hen **stays in the list as active**, and the **live hen count doesn't drop**.
  - Separately, the daily log has its own Mortality field.
- **The gap:** one death could be counted **twice** (hen issue + daily log) or **zero times** (hen issue only). The two records aren't linked.
- **Suggested answer:**
  - A hen Mortality issue **archives the hen** and adds 1 to today's daily-log mortality automatically.
  - The caretaker doesn't enter it again.

*(11.6 and 11.7 moved to "Minor technical notes" at the end of Part 11.)*

### 11B. Heat stress

**11.8 Where and when is temperature measured?** 🟢 **Revised Dec 1 to match the updated Week 4**
- **What we have:**
  - **Live weather** is Open-Meteo's **outdoor** reading for the farm's town. Week 4 makes it the **default**: temperature and humidity fill in automatically.
  - The **House temp °C** and **Humidity %** fields take a thermometer reading.
  - The daily log stores **one** reading per day.
- **The gap:**
  - Inside a poultry house is usually **hotter and more humid** than outside.
  - Heat peaks around **1 to 3 pm**, but caretakers may log in the morning.
- **Our earlier answer** (thermometer in every house as the main reading, Open-Meteo only as fallback) **contradicts Week 4**. Drop it.
- **Answer (Week 4's position):**
  - Live town weather fills in automatically, so **no equipment is needed** to start.
  - Where the farm has a thermo-hygrometer, the caretaker reads it **inside the house at hen height, at about 2 pm**, and types it into the house temperature and humidity fields.
  - **Pilot farms compare both**, to learn how far town weather is from in-house conditions (Week 4 risk table).
  - Sensors (E3) become worth their cost once pilot farms show they act on the alerts.

**11.9 Are the THI zones right for Philippine farms?** 🟡 Partly answered
- **What we have:**
  - The zones come from published studies (NRC 1971, Kim et al. 2024).
  - Our risk table admits most summer days may read "Danger".
- **The gap:** the zones haven't been checked against local breeds or open-sided houses, so farmers may start ignoring constant alerts.
- **Suggested answer:**
  - Calibrate with an animal-science adviser using pilot data.
  - Notify only on **rising** risk or **Extreme**.
  - This is already in our Week 4 risk table, so say it confidently. (The prototype currently also alerts at Danger; see Part 8, item 5.)

**11.10 Who wrote the heat action tips?** 🟡 Partly answered
- **What we have:** one generic tip per zone, e.g., "Check waterers, run fans, shift feeding".
- **The gap:** we haven't named a source or validated them.
- **Suggested answer:** "Based on standard heat-stress guidance for layers; to be reviewed with a vet during the pilot." Cite a source if the group has one.

**11.11 Does heat stress connect to the per-hen records?** ❌ Open
- **What we have:** "Panting / too hot" is a hen issue but isn't marked serious, and it isn't linked to the THI zone.
- **The gap:** this is our core story (heat → egg drop), but the hen side doesn't use it.
- **Suggested answer:** on Danger or Extreme days, the app prompts a **sentinel-hen check**. Several "Panting" issues on one day raise a heat alert even if the thermometer reading is low.

### 11C. Egg output and feed

**11.12 How are eggs counted?** 🟢 Decided (Dec 1): the suggested answer below
- **What we have:** a single "Eggs collected" number.
- **The gap:**
  - We haven't said how 2,646 eggs get counted.
  - Do cracked or soft-shell eggs count?
  - What if there are several collections a day?
- **Suggested answer:**
  - Count **trays × 30**, plus loose eggs, totalled across all collections.
  - Cracked eggs count toward the laying rate. A "cracked / soft-shell" field could come later, since it's another early heat sign.

**11.13 Why is the egg-drop threshold 3 points?** 🟡 Partly answered
- **What we have:** Week 4 says the threshold "gets tuned with pilot data".
- **The gap:**
  - We have no source for 3 specifically.
  - Laying rate also falls naturally as hens age, and with molting, disease or a feed change, not only heat.
  - ~~The chart note blames heat automatically.~~ Fixed in v4 (#7): chart captions never name a cause.
- **Suggested answer:**
  - "3 points is a starting threshold. We tune it in the pilot."
  - The flag says **"egg drop"**, not "caused by heat". The dashboard puts heat next to it so the farmer can judge the cause.

**11.14 How is "feed used" measured?** 🟢 Decided (Dec 1): the suggested answer below
- **What we have:** a "Feed used (kg)" number in the daily log.
- **The gap:**
  - Caretakers don't weigh feed. They pour sacks.
  - Is it feed **given** or feed **eaten** (minus leftover in the troughs)?
- **Suggested answer:**
  - **Sacks given × 50 kg**, entered as a sack count.
  - It is feed given, not eaten. Measuring leftovers comes later.

**11.15 How does the stock figure stay accurate?** 🟢 Decided (Dec 1): the suggested answer below. This is now our answer to Riverfarm's inventory losses (Q&A #16).
- **What we have:**
  - Stock = previous stock + deliveries − daily use.
  - There's **no "physical count"** to correct the number.
  - **Calcium and Grower Crumble have no usage input**: the daily log only records Layer Mash.
- **The gap:**
  - Spillage, rats and theft make the app's number drift from what's in the storeroom.
  - That's exactly **Riverfarm's "unaccounted inventory losses"**, and we don't address it yet.
- **Suggested answer:**
  - Add a **weekly stock count**. The app shows the difference ("120 kg unaccounted this week").
  - That turns Riverfarm's pain point into a feature.
  - Log usage for every supply, not just Layer Mash.
- **Week 4 check:** Week 4 answers Riverfarm's losses with **S4 Entry audit trail** (every entry shows who logged it and when). The weekly stock count is **our addition** and isn't in Week 4. Present them together: the count finds the gap, the audit trail shows whose entries to check.

*(11.16 moved to "Minor technical notes" at the end of Part 11.)*

### 11D. Business fit and validation

**11.17 Did any customer ask for per-hen tracking?** 🟢 Decided (Dec 1): option (b), unless a groupmate finds interview evidence
- **What we have:** per-hen tracking came from the PM's Dec 1 message, after our Week 2 interviews.
- **The gap:**
  - Problem validation is worth **15 points**.
  - A panelist can ask "which farmer said they need this?", and right now we have no interview evidence for it.
- **Suggested answer (pick one):**
  - **(a)** cite any interviewee or Riverfarm comment about tracking sick birds;
  - **(b)** present per-hen tracking as a **supporting feature to be validated in the pilot**, and keep heat and egg drops as the headline.

**11.18 Which story leads the pitch?** 🟢 Decided (Dec 1): the suggested answer below
- **Suggested answer:**
  - Heat stress and egg drops stay the headline: that's the validated problem.
  - Per-hen tracking is "when the flock numbers drop, this is how you find which hens."
- **Week 4 check:** ✅ Week 4's positioning line is "Catch heat stress and egg drops before they cost you."

**11.19 Does pricing match the roles?** ✅ Resolved in the updated Week 4: Starter (₱499) now includes **2 users (Owner and Caretaker)**. `Tilaok_Project_Overview.md` is updated; check that the **pitch deck** says 2 users too.
- **The old gap:** Starter included 1 user, but the app's workflow needs Owner + Caretaker.

**11.20 Can the daily log handle more than one house?** 🟢 Decided (Dec 1): the suggested answer below
- **What we have:**
  - Hens have a house and row.
  - The **daily log, THI and feed are per farm**, with no house selector.
  - The Standard plan sells **"house comparison"** for up to 4 houses.
- **The gap:** what we sell needs per-house logs, which the design doesn't have yet.
- **Suggested answer:** in production, one daily log **per house**. The farm view adds the houses up. The prototype shows one house.
- **Week 4 check:** Standard now says "up to 4 **separately monitored** houses or flocks", and house comparison is marked "when released". This fits the per-house answer.

### 11E. Daily workflow and alerts

**11.21 Who logs, when, and how long does it take?** 🟢 Decided (Dec 1): the suggested answer below. ⚠️ To do before Thursday: time a real test run of the daily log and write the number here.
- **What we have:** Week 4 says the form is "short" and mentions a "missing log" reminder (in the v4 prototype: after 4 PM with no saved log, a Home banner for the caretaker and an alert for the owner; demo it with Demo controls → "It's 4 PM, no log yet").
- **The gap:**
  - We have no measured time to complete the log.
  - We haven't set a time of day for it.
  - We haven't said whether caretakers have their own smartphones and mobile data.
- **Suggested answer:**
  - The caretaker logs once, **after the last egg collection** (about 3 pm), in **under 2 minutes**. Time a test run before Thursday so we can quote a real number.
  - If the caretaker has no phone, the owner logs from a paper sheet.

**11.22 What if a caretaker makes a mistake in a past day's log?** 🟢 Decided (Dec 1): the suggested answer below
- **What we have:** only today can be edited.
- **Suggested answer:**
  - The Owner can correct the past 7 days.
  - Each edit is recorded (who, when, old value). This is **S4 Entry audit trail** in Week 4.

**11.23 How do alerts reach people, and what does "Mark done" record?** 🟢 Decided (Dec 1): the suggested answer below
- **What we have:**
  - Alerts show only **inside the app**.
  - "Mark done" moves the alert to History. It doesn't record **who** acted or **what** they did.
  - It isn't clear whether a heat alert comes back the next day.
- **Suggested answer:**
  - **Push notification** now, **SMS or messaging** later (**S5 Off-app alerts**, for Danger and emergency alerts).
  - Mark done asks for a quick action chip ("Ran fans", "Ordered feed") and records the user.
  - A condition that's still true creates a new alert the next day.

**11.24 What does "generate feeds" in Stock mean?** 🟡 Partly answered
- **What we have:** Week 4 now lists **E2 Feed requirement forecasting** (future): "project feed needs for the coming weeks from flock size, age and season."
- **Suggested answer:** treat "generate feeds" as E2. If asked: "Today Tilaok tells you when to order; projecting how much you'll need over the coming weeks is on our roadmap (E2)." Still confirm with Sofia that this is what she meant.

### Minor technical notes (low priority)

The professor is unlikely to ask about these. They're here so nothing gets lost.
- **11.6 Hen ID format:** suggested meaning is year + batch letter + hen number (26A-0105 = 2026, batch A, hen 105).
- **11.7 Issue note isn't saved:** in the prototype, the optional note in **Log sudden issue** is thrown away. Don't type a note during the demo.
- **11.16 Lead time:** 🟢 each supply has its own supplier lead time. The Farm Setup value is just the default.

### Words tightened in the glossary (Part 1)

Decided Dec 1: **condition**, **status** and **band colour** are three separate things. The prototype still treats them as one (see 11.1). Part 1 now defines **Condition**, **Status**, **Band colour**, **Cage tag** and **Sentinel hen**.

---

## Appendix: Evidence and files

- **Live prototype:** https://cristineannego.github.io/techno-tilaok/
- **Source:** https://github.com/cristineannego/techno-tilaok
  - the deployed page is identical to `index.html` on the `main` branch;
  - 264 lines;
  - commit history: `af08775` (Nov 29, v1), `5de8473` (Dec 1, v2 restyle), `bf1f41a`, `e9285f0`, `4868fbb`.
- **Weather API call:** `api.open-meteo.com/v1/forecast`
  - latitude 14.1367, longitude 121.4167 (Nagcarlan);
  - current temperature, humidity, weather code and wind, plus a 5-day forecast;
  - Asia/Manila time zone;
  - times out after 4 seconds.
- **Libraries loaded:**
  - Google Fonts (Figtree);
  - `cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js`.
- **Browser check after a full session:**
  - localStorage, sessionStorage, cookies and IndexedDB: all empty;
  - no service worker;
  - no web app manifest.
- **Console:** no JavaScript errors. One 404, likely the missing favicon.
- **Screenshots:**
  - `screenshots/v2/01` to `21`: curated, in demo order;
  - `screenshots/v2/all/`: all 93 captures (desktop sample-weather run, live-weather run, phone-size run) plus a downloaded QR tag.
