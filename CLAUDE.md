# Tilaok

Tilaok is a mobile app prototype for small layer-hen farms in the Philippines. It helps owners and caretakers catch heat stress and egg-output drops early, track feed stock, and tag individual hens with QR leg bands.

## Files

| File | What it is |
|---|---|
| `Tilaok – Prototype v2.html` | **Current UI.** It uses the grocery-app visual language described in the `tilaok-ui` skill. Make UI changes here. |
| `Tilaok – Prototype.html` | The original prototype (brown/peach outlined style). It is kept for comparison, so don't restyle it. |
| `.claude/skills/tilaok-ui/` | The design guidelines, component recipes and reference screenshots for v2. |

Each prototype is a **single self-contained HTML file** with no build step, framework or package.json. Open it in a browser to run it. The only external dependencies are Google Fonts (Figtree) and `qrcodejs` from cdnjs.

## How the code is laid out (v2)

- `S` is the global state object (screen, selected day, hens, stock, weather, alerts). Mutate `S`, then call `render()`.
- `render()` rebuilds the whole `#app` from template-string functions: `login()`, `home()`, `log()`, `hens()`, `stock()`, `alr()`, `setup()`.
- `go(screen)` switches screens. Each screen gets the bottom nav. Only `home` has the cream header and the floating egg-goal bar (`fab()`).
- Bottom sheets: set `S.modal = ov(html)` and then call `render()`. Close one with `S.modal = null`.
- The domain logic is shared with v1 and must keep working. It includes `THI()` (temperature-humidity index), `Z()` (heat zones COMFORT/ALERT/DANGER/EXTREME), `items()` (days of feed left and order-by dates), `alerts()`, and `loadW()` (live weather from Open-Meteo for Nagcarlan, Laguna, falling back to offline mode).
- Icons are inline SVG in the `IC` map. Category and illustration icons are emoji.

## Rules

- **Before any UI work, load the `tilaok-ui` skill** and follow its tokens and components. Don't invent new colors, radii or button styles.
- Keep both prototypes as single files. Don't split out CSS or JS, and don't add a framework.
- Keep the Tilaok name and logo (`logo()` SVG). Never use another company's name, logo or brand assets. We borrow the layout patterns, not the brand.
- After changing UI, render the screens and look at them (see "Verify" in the skill).
