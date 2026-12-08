# Tilaok

Tilaok helps small layer-hen farms catch heat stress and egg-output drops early and order feed on time. These are the words the app, the docs and the tickets use.

## Daily record

**Daily log**:
The one record a caretaker saves each day: eggs collected, mortality, feed used, feed delivered, and the house temperature and humidity.
_Avoid_: Entry form, report

**Draft**:
A daily log that has been typed but not yet saved.
_Avoid_: Unsaved entry, autosave

**Waiting to send**:
A saved daily log, kept on the phone, that has not yet reached the farm's shared record because there was no signal.
_Avoid_: Pending, queued, offline entry

**No signal**:
The phone can't reach the internet, so saved daily logs wait to send. Not the same as **Sample weather**.
_Avoid_: Offline (on its own)

**Missing log**:
A day on which no daily log has been saved by 4 PM.
_Avoid_: Late log, overdue entry

## Eggs

**Egg output**:
Eggs collected today divided by live hens, as a percentage (2,646 of 3,000 = 88.2%).
_Avoid_: Laying rate, hen-day production (in the UI)

**Usual**:
The average egg output of the 7 days before the day being looked at.
_Avoid_: Baseline, normal, average (in the UI)

**Egg drop**:
How far today's egg output is below usual, said as "about N fewer eggs per 100 hens". It is flagged when it is more than 3. It never names a cause.
_Avoid_: "pts", "% drop", heat drop

**Egg goal**:
The day's target number of eggs, shown in the bar at the bottom of Home.
_Avoid_: Quota

## Tagged hens

**Tagged hen**:
A hen with a QR leg band, kept where her own eggs can be told apart from the flock's (a single cage or trap nest). Her eggs are already counted in the daily log; her records never change egg output.
_Avoid_: Sentinel (unless she is one), marked hen

**Laid / Didn't lay / Not checked**:
What a caretaker records for one tagged hen on one day. **Not checked** means nobody looked; it never counts as **Didn't lay**.
_Avoid_: Missed, no egg (for an unchecked day)

**Laying days**:
How many of a tagged hen's checked days in the last 28 she laid, said as "22 of 28 checked days". Never a percentage, so it isn't confused with egg output.
_Avoid_: Laying rate, lay %, hen-day rate

**Laying run**:
Days in a row on which a tagged hen laid. A single Didn't lay day between runs is a **pause day**.
_Avoid_: Clutch, sequence, streak

**Egg outlook**:
When a tagged hen's next egg is expected and about how many eggs she'll lay in the next 7 days, worked out by a plain rule from her own records. Not machine learning.
_Avoid_: Forecast, prediction, AI

**Not enough data**:
A tagged hen has fewer than 14 checked days in the last 28, so she has no egg outlook yet.
_Avoid_: No data, insufficient history

**Track record**:
How often the egg outlook's "egg tomorrow?" turned out right on her past days, said as "Right 11 of last 14 days · 79%".
_Avoid_: Accuracy, confidence

**Stopped laying**:
A tagged hen has 4 or more checked Didn't lay days in a row. It names no cause.
_Avoid_: Out of lay, molting, sick

## Heat

**House temperature / house humidity**:
The reading inside the poultry house that the caretaker confirms in the daily log. It starts as the outdoor reading.
_Avoid_: Manual override

**Outdoor reading**:
Temperature and humidity from the weather service for the farm's town. It is a starting suggestion, not the house reading.
_Avoid_: Auto weather

**Sample weather**:
Built-in weather shown when the live weather can't load.
_Avoid_: Offline weather, "saved on phone"

**THI**:
The temperature-humidity index, worked out from house temperature and humidity (28 °C / 80% = 79.7).

**Heat zone**:
The band a THI falls in: Comfort, Alert, Danger or Extreme.
_Avoid_: Heat level, heat status

## Feed

**Stock item**:
A feed or supply the farm tracks on Stocks, in kg: what's on hand, how much is used a day, and its own lead time. Layer Mash is always one; the Owner can add others. Layer Mash's daily use is its average over the last 7 days of use; every other item's is the Owner's fixed estimate, and Stocks labels it "about N kg/day (your estimate)".
_Avoid_: Product, inventory item, SKU, supply (on its own)

**Lead time**:
The number of days between ordering a stock item and it arriving at the farm. Each stock item has its own; Farm Setup's lead time is Layer Mash's and the default for new items.
_Avoid_: Delivery time

**Order-by date**:
The last day feed can be ordered so it arrives before stock runs out (Nov 11 in the worked example). Always shown as a date, never as "in N days".
_Avoid_: Reorder in N days, reorder date

## Packages & care

**Package**:
A one-time farm license in the Starter, Standard or Commercial tier, with limits for hens, houses and users. It includes setup, QR leg bands and the first year of service.
_Avoid_: Subscription, "your plan"

**Installment payment**:
A way to pay for a **Package** with a down payment followed by 10 monthly payments. Making the down payment unlocks the package.
_Avoid_: Monthly subscription

**Annual Care Plan**:
The yearly renewal from year 2 onward for cloud hosting, live weather and SMS alerts; the first year is included with a **Package**.
_Avoid_: Subscription

**Hard paywall**:
An access gate that keeps an unpaid farm from using Tilaok's farm features until the Owner pays for the **Package** in full or makes its down payment through an **Installment payment**.
_Avoid_: Free tier, free trial

## People

**Owner**:
The person who runs the farm and decides on purchases. Sees Farm Setup and plans and pricing, and is told about missing logs.

**Caretaker**:
The person who does the daily work in the poultry house and saves the daily log.
_Avoid_: Worker, staff, user
