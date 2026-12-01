---
name: tilaok-ui
description: Design guidelines for the Tilaok app UI. Tilaok is styled in a clean grocery-delivery-app visual language: white screens, green pill buttons, a cream home header with a search pill, yellow highlight tags, promo banners, carousels, a floating progress bar and bottom sheets. Use this skill whenever you add, change, restyle or review any Tilaok screen, component, sheet or copy, build a new screen for the prototype, or are asked to make something "match the app", "match the references" or "match the screenshots", even if the user doesn't name the skill.
---

# Tilaok UI guidelines

The current UI lives in `index.html`. Its look comes from studying the Instacart iOS app's screens (sign-up, store picker, storefront, promo banner, notification sheet). We copy the **patterns**, never the brand: Tilaok keeps its own name, hen logo and farm content.

Before designing, look at the reference screenshots of the finished UI in `references/screens/`:

| File | Shows |
|---|---|
| `01-login.png` | Dark-green hero, yellow highlight headline, white sheet with underline tabs |
| `02-home.png` / `03-home-full.png` | Cream header, search pill, emoji shortcuts, chips, day picker, stat tiles, promo banner, weather, flock carousel, chart, floating bar |
| `04-log.png` | Form fields, card with inline inputs and a live zone pill, primary button |
| `05-chickens.png` | Search, button pair, detail card, timeline, list rows |
| `06-stocks.png` | Cream summary banner, stock cards with progress bars |
| `07-alerts.png` | Underline tabs, alert cards, grey "Mark done" buttons |
| `08`, `09`, `11` | Bottom sheets (form, chip picker, QR tag) |
| `10-drawer.png` | Side drawer |

- `references/components.md` has the copy-paste recipes and class names.
- `references/source-patterns.md` maps each source screen we studied to where it shows up in Tilaok.

## Core principles

1. **White and airy.** Screens are white. Don't use heavy outlines; separate things with 1px `--ln` borders, 16px radius and whitespace. The only tinted area is the cream (`--cr`) home header, banners and the drawer top.
2. **One green action.** Each screen or sheet has one primary action: a full-width green pill (`.btn`). Secondary actions are grey pills (`.btn.alt`), outlined pills (`.btn.out`) or a small black pill inside banners (`.btn.blk`).
3. **Yellow highlights for what matters now.** Use `.hl` (a yellow marker behind text) for the key phrase in a headline ("on or before Nov 11", "2 items") and yellow pills for warnings and dates. Use it sparingly, once or twice per screen.
4. **Big, bold, friendly type.** Figtree. Use 800 weight for numbers and headings and 600 for labels. Write copy in sentence case ("Record delivery", not "RECORD DELIVERY"). The status pill text from `alerts()` is the only all-caps text.
5. **Emoji as illustration.** Category shortcuts, list icons, banner art and empty states use emoji in soft grey (`#F6F5F2`) rounded squares. UI chrome (back, bell, search, nav) uses the stroke SVGs in `IC`.
6. **Thumb-friendly.** Buttons are ≥38px (primary 50px), inputs 52px and nav 58px. Primary actions sit at the bottom: sheets end with the green button and then "Not now".

## Tokens (`:root` in v2)

| Token | Value | Use |
|---|---|---|
| `--bg` | `#fff` | Screen background |
| `--cr` | `#FAF1E5` | Home header, summary banners, drawer top |
| `--g` / `--gd` | `#2F8A2B` / `#1F6E1C` | Primary buttons, active nav, toggles, OK state; `--gd` for pressed/active text |
| `--gt` | `#E8F3E4` | Green tint for OK pills and success icons |
| `--dg` | `#003D29` | Dark-green login hero only |
| `--ink` | `#343538` | Text, black pills, selected chips |
| `--mu` | `#72767E` | Secondary text, inactive nav |
| `--ln` | `#E3E4E6` | Card borders, dividers |
| `--ch` | `#F1F1F2` | Chips, grey buttons, segmented track |
| `--hl` | `#FFE34D` | Highlight marker, warning pills |
| `--or` | `#F07C13` | Danger heat / low-stock bars |
| `--rd` | `#D6262E` | Emergency, badges, sign out |

- **Status pills** (`pill(text, key)`): `ok` green tint, `low` yellow, `drop` pale yellow, `dan` orange tint, `em` solid red.
- **Heat zone colors** (`ZC`): COMFORT green, ALERT `#E0B400`, DANGER orange, EXTREME red.
- **Radii:** cards and tiles 16, promo 18, sheet top 24, inputs 12, pills 6, chips and buttons fully round.
- **Type scale:** `.big` 32/800, `.mid` 20/800, section `h2` 21/800, body 14–16, `.mu` 13, `.lb` 13/600.

## Screen anatomy

- **Home:** cream header (farm name ▾, bell with red count badge, profile) → search pill → row of 4–5 emoji shortcuts. Below on white: a horizontal chip row → the 7-day segmented day picker → two stat tiles side by side → a promo banner → sections, each with a bold title and a "Show all" link on the right. The floating green progress bar sits above the nav.
- **Inner screens:** a white header with a round grey back button and a 22px bold title. Offline status is a small chip on the right. There's no cream area.
- **Forms:** the bold label sits above the field. Warnings are pale-yellow boxes with ⚠️ under the field. Booleans are toggle switches (`.sw`), not checkboxes.
- **Lists:** `.lr` rows with an icon square, bold title, muted subtitle and a chevron on the right (or a green check for the selected row).
- **Sheets:** grab handle → centered 22px title → optional muted subtitle → content → green primary → grey "Not now"/"Close".
- **Empty states:** a big emoji, a bold title and one muted line, centered (`empty()`).
- **Toasts:** a dark rounded box above the floating bar, with short past-tense text ("Delivery recorded · Stock updated").

## Do / Don't

- ✅ Reuse existing classes before writing new CSS. Add any new token to `:root`.
- ✅ Show numbers big with the unit or context in muted text underneath.
- ✅ Put progress bars (`.bar`) under quantities that run out (feed, egg goal).
- ❌ No dark borders around cards, no all-caps button labels, no gradients, no drop shadows on cards. Only the floating bar, toasts, the day-picker selection and the phone frame get shadows.
- ❌ Don't add a second green button to a screen. Demote the extra one to `.btn.alt`.
- ❌ Don't use another app's name, logo, store logos or illustrations.

## Verify

After a UI change, render the screens with headless Chrome and look at them. The window must be ≥500px wide so the phone frame isn't cropped:

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --hide-scrollbars --window-size=520,900 --virtual-time-budget=3000 --screenshot=out.png "file://$PWD/index.html"
```

To capture a screen other than login, write a temporary copy of the file and append `S.scr='home';render();` (or call `addHen()`, `issue()`, etc.) right after the final `render();`. For a full-length scroll capture, change the `.app` height from `844px` to `1900px` and use `--window-size=520,1960`. If the UI changed on purpose, update the PNGs in `references/screens/` to match.
