# Source patterns

The v2 look was derived from the Instacart iOS app as catalogued on pixlpin:
https://pixlpin.com/apps/instacart (474 screens; viewing them all needs a pixlpin login).

The original screenshots are **not** stored in this repo, because they are third-party copyrighted material and this repo is public. The table below records what each studied screen taught us and where that pattern lives in Tilaok. Open the pixlpin page to see the originals.

| Source screen | Pattern we took | Where it is in Tilaok |
|---|---|---|
| Splash: dark-green screen, brand mark, headline with a yellow highlighted phrase, white card with "Sign up" (green) and "Log in" (grey) | Dark hero + `.hl` headline + white sheet | `login()` hero |
| Sign up: back arrow + title, **Email / Phone number** underline tabs, outlined field, terms text with green underlined links, green "Continue", "Or" divider, outlined social buttons, green "Skip for now" link | `.utabs`, 52px inputs, `.or` divider, `.btn.out`, `.lnk` | Login sheet (Owner / Caretaker tabs), Alerts tabs |
| Verification code (6-digit) with error state | Inline error/warning under the field | `.wr` warning in Today's Log |
| Home / store picker: cream header with "address ▾", profile and cart icons, rounded search pill, 5 colorful category icons with labels, grey filter chips (Offers, Pickup, EBT…), store logo tiles with **yellow badges** ("$10 off", "No markups") | Cream header, search pill, emoji shortcut row, `.hs` chip row, yellow pills | `render()` home header, chip row on Home |
| Promo carousel card: "**$0 delivery fees** on your first 3 orders" with yellow highlight, black "Shop now" pill, illustration on the right | `.promo` + `.btn.blk` + emoji art | Feed reorder banner (Home), stock summary (Stocks) |
| "Stores to help you save" section with underlined "Show all" | `.sec` header | Weather, Your flock, 30-day story, All hens |
| Storefront: Delivery / Pickup segmented toggle, department icon row, "Best sellers" carousel with **round green +** on each product, price + yellow sale tag | Segmented track (`.days`), `.pc` cards with `.ad` plus | Day picker, flock carousel |
| Floating green "**$0 delivery fee, spend $10** · Basket" pill with a progress bar | `.fab` with `.pb` progress | Egg-goal bar on Home |
| Notification bottom sheet: grab handle, illustration, centered bold title, icon + text benefit rows, green "Allow notifications", grey "Not now" | `.sheet` structure + `cancel` button | Every sheet (Add hen, Log issue, Record delivery, Scan, QR tag) |
| Address search / country picker sheets | Search field inside a screen, list rows | Chickens search + `.lr` list |

## What we deliberately did *not* copy

- The Instacart name, carrot logo, wordmark, retailer logos and illustrations.
- The proprietary Instacart Sans font. We use **Figtree** from Google Fonts instead.
- Grocery-specific content. Every label and number is Tilaok farm data.
