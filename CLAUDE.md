# Tilaok

Tilaok is a mobile app prototype for small layer-hen farms in the Philippines. It helps owners and caretakers catch heat stress and egg-output drops early, track feed stock, and tag individual hens with QR leg bands.

## Files

| File | What it is |
|---|---|
| `README.md` | Short human-facing intro: live link, how to run, folder map |
| `index.html` | **Current prototype (v4)**, served on GitHub Pages from the repo root, so it must stay there. It uses the grocery-app visual language described in the `tilaok-ui` skill. Make UI changes here. |
| `assets/img/` | Photos used by `index.html` (hens, egg, feeds) |
| `.claude/skills/tilaok-ui/` | The design guidelines, component recipes and reference screenshots (some screenshots still show v3). |
| `docs/vision/` | **What the app is meant to be:** the Week 4 spec, pitch-defense briefs and decisions. Start with `docs/vision/PROTOTYPE_ALIGNMENT.md`, the gap list between `index.html` and the envisioned app. |

The prototype is a **single self-contained HTML file** with no build step, framework or package.json. Open it in a browser to run it. The only external dependencies are Google Fonts (Figtree), plus `qrcodejs` from cdnjs and `jsQR` from jsDelivr (jsQR isn't on cdnjs). Camera scanning needs HTTPS or localhost.

## Product vision

Before changing behaviour (not just looks), check `docs/vision/`:

- The submitted spec is `docs/vision/sources/week4-spec.pdf`: features F1 to F8, the 8 screens, data and formulas. When sources disagree, it wins. Next come the Dec 1 decisions in `Tilaok_Prototype_Tech_Brief.md`, Part 11.
- Keep the worked example intact: 3,000 hens, 2,646 eggs = 88.2%; 28 °C / 80% = THI 79.7, Danger; 2,000 kg Layer Mash, 2-day lead time = order by Nov 11. The pitch and demo depend on it.
- Mock data is fine; the professor accepts it. Don't add a backend, accounts or other S1 to S7 / E1 to E6 roadmap items unless asked. Do make sure labels don't claim things the prototype doesn't do (e.g. "saved", "predicted").

## How the code is laid out (v4)

- `S` is the global state object (screen, selected day, hens, stock, weather, alerts). Mutate `S`, then call `render()`.
- `render()` rebuilds the whole `#app` from template-string functions: `login()`, `home()`, `log()`, `hens()`, `stock()`, `alr()`, `setup()`.
- `go(screen)` switches screens. Each screen gets the bottom nav. Only `home` has the cream header and the floating egg-goal bar (`fab()`).
- Bottom sheets: set `S.modal = ov(html)` and then call `render()`. Close one with `S.modal = null`.
- The domain logic is shared with v1 and must keep working. It includes `THI()` (temperature-humidity index), `Z()` (heat zones COMFORT/ALERT/DANGER/EXTREME), `items()` (days of feed left and order-by dates), `alerts()`, and `loadW()` (live weather from Open-Meteo for Nagcarlan, Laguna, falling back to offline mode). v5 adds `outlook(rec, today)`, a pure function that works out a tagged hen's Egg outlook from her own lay records (see `GLOSSARY.md` › Tagged hens). It's a plain rule, so never call it a forecast or prediction.
- `plans()` opens the read-only **Plans & pricing** sheet (Week 4 Table 12, data in `PLANS`; `fitPlan()` picks the plan that fits Farm Setup's Live hens). A **Free pilot** card (`PILOT`: ₱0 for 30 days, the first 30 days of any plan, never a feature-limited free tier) comes first and never gets the "Fits your N hens" marker. It opens from the drawer, Login and Farm Setup, all **Owner-only** (the drawer row shows only when `S.role=='Owner'`, Login's "See plans" only on the Owner tab), and its strings always go through `L()`, even when opened from those English-only screens. There's no buy, subscribe or start-pilot step; never say "your plan" or "subscribed".
- **Language:** every string on Home, Daily log, Alerts, the nav, the drawer and their sheets and toasts goes through `L(english, filipino)`. `setLang()` switches (login screen and drawer) and saves the choice. Chickens, Stocks, Farm Setup and Login stay English for now. Keep "THI" and the heat-zone names (Comfort, Alert, Danger, Extreme) in English in both languages.
- **Saved on the phone:** `store` wraps `localStorage` (key `tilaok.v4`): today's daily log and its effects, the draft, the waiting-to-send list, the No signal demo switch, the language, the lay records tapped on Chickens (`S.lay`, per hen by leg-band ID and date), the stock-item map (`S.stock`: added, edited and removed items and every kg change from Record delivery on Stocks) and Layer Mash deliveries recorded outside the daily log (`mdel`). `restore()` reads it at start; **Reset demo data** (`resetDemo()`) clears everything except the language and restores the seeded lay histories and the three seeded stock items.
- **Daily log check** (#16): `S.f` and its draft hold what the caretaker typed (text, never `+value`). `lnum(v, whole)` reads a field as a number ≥ 0 or `NaN`; `logErr(f, liveBefore)` returns the first wrong field's toast in form order (Feed delivered may be blank = 0; Mortality ≤ live hens before today; Humidity ≤ 100). `saveLog()` runs it before the eggs-above-live-hens "Save anyway" check and converts to numbers only after both pass. The live warning and `zpill()` use `lnum()` too, and the pill shows "—" while temp or humidity isn't valid.
- **Stock items** (`GLOSSARY.md` › Feed): `S.stock` holds every stock item except Layer Mash, which `items()` builds from the daily log and Farm Setup. The Owner-only **+ Add item** button on Stocks opens `itemSheet()`; `saveItem()` checks the name (required, unique ignoring case and spaces, including "Layer Mash"), kg on hand ≥ 0, daily use > 0 and a whole-number lead time ≥ 0, toasts the first problem and saves nothing until all pass. Added items get a generated id and the 📦 icon. An Owner-only **Edit** link on every card except Layer Mash opens the same sheet as `itemSheet(id)`: prefilled, **Save changes**, editing name, daily use and lead time only (kg on hand changes only through Record delivery; a name may match itself). **Remove item** at its bottom takes two taps: `rmArm()` swaps it for a red "Remove [name] for good", `rmItem()` removes the item (and with it its alert). No browser `confirm()`. Typed names go through `esc()` wherever they're put into HTML. Record delivery stays available to both roles.
- Icons are inline SVG in the `IC` map. Category and illustration icons are emoji.

## Rules

- **Before any UI work, load the `tilaok-ui` skill** and follow its tokens and components. Don't invent new colors, radii or button styles.
- Keep the prototype a single file. Don't split out CSS or JS, and don't add a framework.
- Keep the Tilaok name and logo (`logo()` SVG). Never use another company's name, logo or brand assets. We borrow the layout patterns, not the brand.
- After changing UI, render the screens and look at them (see "Verify" in the skill).

## Agent skills

### Issue tracker

Issues live in GitHub Issues on `cristineannego/techno-tilaok` (via the `gh` CLI). See `docs/agents/issue-tracker.md`.

### Triage labels

Default vocabulary: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root (both created lazily). See `docs/agents/domain.md`.
