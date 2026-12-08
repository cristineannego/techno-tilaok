# Tilaok Front-End Payment & Paywall Specification
**Model:** One-Time License Packages + Hard Paywall + Year 2 Care Plan  
**Payment Gateway:** PayMongo (GCash, Maya, QR Ph, Visa/Mastercard)  
**Target Rollout:** Pilot (Jan–Feb 2027) → Commercial Launch (March 2027)

---

## 1. Core UX Flow Change (Hard Paywall Architecture)
* **Deprecate:** Old monthly SaaS subscription cards (`₱499 / ₱999 / ₱2,499` recurring billing UI) and free-tier dashboard previews.
* **Implement:** **Free Download + Immediate Hard Paywall** flow.
  1. User installs/opens the Tilaok web/mobile app and creates an account (or logs in).
  2. **Gatekeeper Screen (Hard Paywall):** Before accessing any farm logs, QR scanners, or dashboards, unpaid accounts are locked on the **Package Selection / Paywall Screen**.
  3. **Unlock Trigger:** Once a farm completes either a **Full One-Time Payment** or **Installment Down Payment** via PayMongo, the app unlocks the features and limits tied to their chosen tier.
  4. **In-App Upgrades:** Existing unlocked farms can upgrade from **Starter → Standard** or **Standard → Commercial** inside *Account / Billing Settings* by paying the tier difference.

---

## 2. One-Time Package Tiers & Feature Limits
Update the pricing table, plan comparison cards, and account-limit validation logic to match these three tiers:

| Tier | One-Time Price | Promo / Notes | Max Hens | Max Houses | Max Users (Owner + Caretakers) | Included Onboarding & Year 1 Perks |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Starter** | **₱20,000** | Entry / lowest tier | 1,000 – 5,000 | 1 house | 2 users | On-site setup visit, ~100 QR leg bands, 1st year of hosting, weather & SMS alerts |
| **Standard** | **₱25,000** | *Early-Bird Promo:* **₱20,000** for the first 10 farms | 5,001 – 20,000 | Up to 4 houses | 5 users | On-site setup visit, ~100 QR leg bands, 1st year of hosting, weather & SMS alerts |
| **Commercial** | **₱45,000** | Enterprise multi-house tier | 20,001 – 50,000 | Up to 10 houses | 15 users | On-site setup visit, ~100 QR leg bands, 1st year of hosting, weather & SMS alerts |

### Front-End Limit Enforcement Rules
* **House Creation Check:** Disable the *"Add New Poultry House"* button (and show an *"Upgrade Plan"* prompt) once a farm reaches its tier cap (`1`, `4`, or `10` houses).
* **User Invite Check:** Disable *"Add Caretaker/Manager"* once active accounts hit the user cap (`2`, `5`, or `15` users).

---

## 3. Payment Options UI (Full Payment vs. 10-Month Installment)
On the checkout modal/screen, give farm owners a toggle between **Pay in Full** and **10-Month Installment Plan**:

| Package | Option A: Full One-Time Payment | Option B: 10-Month Installment Breakdown |
| :--- | :--- | :--- |
| **Starter** | **₱20,000** once | **₱4,000** down payment + **₱1,600 / mo** × 10 months |
| **Standard** | **₱25,000** once *(₱20,000 promo for first 10 farms)* | **₱5,000** down payment + **₱2,000 / mo** × 10 months |
| **Commercial** | **₱45,000** once | **₱9,000** down payment + **₱3,600 / mo** × 10 months |

### Supported PayMongo Checkout Methods
Display clear payment badges on the checkout screen:
* **QR Ph** *(1.5% gateway fee)*
* **Maya** *(~2.0% gateway fee)*
* **GCash** *(2.5% gateway fee)*
* **Credit/Debit Card — Visa / Mastercard** *(3.5% + ₱15 gateway fee)*

---

## 4. Year 2+ Annual Care Plan (Post-Year 1 Renewal UI)
* **Year 1 Status:** Included free with the initial one-time package purchase. Display a badge in *Settings → Subscription & Care Plan*: **`Year 1 Service Active (Included)`** with the renewal date (12 months from activation).
* **Year 2+ Renewal Rates:** Starting in Month 13, prompt owners to renew their **Annual Care Plan** (covers cloud hosting, live weather API, and SMS alerts):
  * **Starter Care Plan:** `₱2,500 / year`
  * **Standard Care Plan:** `₱3,500 / year`
  * **Commercial Care Plan:** `₱6,000 / year`

---

## 5. Front-End Screen Checklist for Prototype Update
- [ ] **Paywall Gate Screen:** Blocks unverified/unpaid users immediately after login/signup; displays Starter (`₱20k`), Standard (`₱25k`), and Commercial (`₱45k`) cards.
- [ ] **Early-Bird Banner (Standard Tier):** Add a dynamic badge/counter (`"₱20,000 Launch Promo — First 10 Farms Only"`) on the Standard package card.
- [ ] **Payment Mode Toggle:** Switch between `Pay Full Amount` and `Installment (Down Payment + 10 Mos)` dynamically updating the PayMongo checkout total.
- [ ] **In-App Upgrade Modal:** Triggered when a user attempts to add more houses/users than their current package allows.
- [ ] **QR Leg Band Reorder Button:** Quick-order link/button in *Inventory / Settings* so unlocked farms can purchase additional QR leg band packs when restocking flocks.
- [ ] **Billing & Care Plan Status Card:** Shows current package tier, installment balance (if applicable), and Year 2 Care Plan renewal date/rate.