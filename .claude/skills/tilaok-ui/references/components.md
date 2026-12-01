# Component recipes (v2)

Every class below already exists in `Tilaok – Prototype v2.html`. Copy these patterns instead of writing new CSS.

## Buttons

```html
<button class="btn full">Save log</button>                 <!-- primary green pill, 50px -->
<button class="btn alt full">Not now</button>              <!-- grey secondary -->
<button class="btn out full">Continue with phone number</button> <!-- outlined -->
<button class="btn blk">+ Record delivery</button>         <!-- small black pill, inside banners -->
<button class="btn sm">+ Add hen</button>                  <!-- 38px green, in button pairs -->
<button class="btn alt sm">Record delivery</button>        <!-- 38px grey, inside cards -->
<button class="lnk">Skip</button>                          <!-- green text link -->
<button class="ib s">${IC.back}</button>                   <!-- round grey icon button -->
```

Button pair: `<div class="row"><button class="btn alt sm">…</button><button class="btn sm">…</button></div>`. Put the secondary one on the left and the primary on the right.

## Chips and pills

```html
<div class="hs"><span class="chip">${IC.pin} Nagcarlan</span><span class="chip">🐔 3,000 hens</span></div>  <!-- scrolling chip row -->
<div class="chips"><button class="chip on">Green</button><button class="chip">Yellow</button></div>     <!-- single-select (use addSel(this)) -->
${pill('Low stock','low')}   <!-- status: ok | low | drop | dan | em -->
<span class="hl">in 3 days</span>   <!-- yellow marker inside a headline -->
```

## Cards and tiles

```html
<div class="row"><div class="tile"><div class="lb">🥚 Egg output</div><div class="big">88.2%</div><div class="mu">2,646 eggs</div>${pill('On track','ok')}</div> … </div>
<div class="card"> … <div class="dv"></div> … </div>    <!-- .dv = 1px divider -->
```

## Promo banner

```html
<div class="promo">
  <div style="flex:1;min-width:0">
    <div class="mu" style="font-weight:600">🌾 Layer Mash · 2,000 kg left</div>
    <h3>Reorder feed <span class="hl">in 3 days</span></h3>
    <div class="mu">Order by Nov 11 to beat the 2-day delivery</div>
    <button class="btn blk">+ Record delivery</button>
  </div>
  <div style="width:84px;font-size:64px;align-self:flex-end">🚚</div>
</div>
```

For the cream summary variant (Stocks), add `style="background:var(--cr);border:0"`.

## Section header

```html
<div class="sec"><h2>Your flock</h2><button onclick="go('hens')">Show all</button></div>
```

## Carousel product card

`.pc` > `.im` (grey square, 120px) holding the visual + `.ad` (the round green "+" in the top-right corner) → bold title → pill → muted meta. Wrap the cards in `.hs`. End the row with a dashed "+ Add" card.

## List row

```html
<button class="lr"><span class="ic">🌾</span><div style="flex:1"><div style="font-weight:800">Title</div><div class="mu">Subtitle</div></div>${IC.chev}</button>
```

## Day picker (segmented)

`.days` track > `.dy` buttons (month / **day** / `.dot`). `.dy.on` is the white raised segment. Dot colors: `.l` green = normal, `.f` orange = flagged, `.p` dashed = future.

## Forms

```html
<label>Eggs collected</label><input inputmode="numeric" value="…">
<div class="wr">⚠️ <span>Above your 3,000 live hens — double-check?</span></div>
<div class="sb"><span style="font-weight:700">Manual override</span><button class="sw on"></button></div>
<div class="utabs"><button class="on">Active (4)</button><button>History</button></div>
<div class="srch">${IC.search}<input placeholder="Search ID"></div>
```

## Floating progress bar (home only)

`.fab` sits above the nav. It holds text with a `.pb` progress track on the left and a `.go` action chip on the right. Keep it to one line of text plus the bar.

## Sheets, toasts and empty states

```js
S.modal = ov(`<h3>Record delivery</h3><p class="mu" style="text-align:center">Subtitle</p> … <button class="btn full">Save delivery</button>${cancel}`); render();
toast('Delivery recorded · Stock updated');
empty('✅', 'All clear', 'No active alerts right now');
```
