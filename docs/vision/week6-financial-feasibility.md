## **5. Initial Financial Feasibility Assessment**

This section turns the Week 4 pricing and cost estimates into a first-year projection for 2027, using the same launch phases: a free pilot in January and February, a paid launch in Laguna from March to June, and expansion into CALABARZON in the second half of the year. All prices and costs are estimates, labeled with their basis, and will be replaced with real figures from the pilot.

**Summary.** Tilaok needs about **₱18,500 to start** and about **₱45,000 in founder capital** to get through the first months without income. In the base case it has its first profitable month in **June 2027**, reaches **30 paying farms by December 2027**, and ends the first year with **₱189,325 in revenue** and a small surplus of **₱11,999** after recovering all startup costs. Monthly costs are covered at **16 paying farms**.

### **5.1 Startup costs (one-time, December 2026 to February 2027)**

| Item | Amount | Basis |
| :-- | --: | :-- |
| DTI business name registration (regional scope, covers Laguna and Batangas) | ₱530 | DTI fee of ₱500 plus ₱30 documentary stamp |
| Barangay clearance and mayor's permit | ₱3,000 | Estimate; varies by municipality |
| BIR books of accounts and printed invoices | ₱2,000 | Estimate; BIR's ₱500 annual registration fee was removed in 2024 (RA 11976) |
| Pilot farm visits (5 farms × 3 visits × ₱400 travel) | ₱6,000 | Estimate; setup, caretaker training and follow-up |
| QR leg-band tag materials (sticker paper, lamination, ties) | ₱1,500 | About 100 tags at ₱5 to ₱15 each |
| 2 thermo-hygrometers to compare house and town readings | ₱1,000 | Estimate; the pilot compares in-house readings with live weather |
| Flyers and a tarpaulin for association and dealer demos | ₱2,800 | Estimate; about 500 flyers and 1 tarpaulin |
| Contingency (10%) | ₱1,683 | Buffer for price differences |
| **Total startup cost** | **₱18,513** | |

Development is student labor, so it is not a cash cost in Year 1. The prototype runs on free hosting (GitHub Pages, Supabase Free plan) during the pilot.

### **5.2 Monthly operating costs (from the paid launch in March 2027)**

| Cost item | Per month | Basis |
| :-- | --: | :-- |
| Hosting and database (Supabase Pro) | ₱1,600 | USD 25 × ₱63.5 |
| Domain | ₱100 | Estimate |
| SMS alerts | ₱500 | Estimate; depends on volume |
| Part-time customer support (Messenger or Viber, Filipino and English) | ₱5,000 | Part-time allowance, estimate |
| Marketing and farm visits | ₱5,000 | Travel, flyers and association demos, estimate |
| Commercial weather-data licence (Open-Meteo API Standard) | ₱2,000 | Allowance; Open-Meteo sells it at a fixed monthly price quoted through its customer portal; to confirm before launch |
| **Total fixed cost** | **₱14,200** | Week 4's ₱12,200 plus the weather licence |
| Payment-gateway fee | 2.5% of each payment | PayMongo GCash rate of 2.23% plus 12% VAT on the fee |
| Percentage tax | 3% of gross receipts | NIRC Section 116, non-VAT, gross sales up to ₱3,000,000 |
| Onboarding visit (travel and first tags) | ₱400 per visit | Estimate |

Week 4 left the weather licence "to confirm". Adding a ₱2,000 allowance raises the fixed cost from ₱12,200 to ₱14,200 a month.

### **5.3 Pricing and revenue assumptions**

| Assumption | Value | Source |
| :-- | :-- | :-- |
| Plans | Starter ₱499, Standard ₱999, Commercial ₱2,499 a month | Week 4, Table 12 |
| Plan mix | 40% Starter, 50% Standard, 10% Commercial | Week 4 |
| Average revenue per paying farm | ₱949 a month | Week 4 plan mix |
| Contribution per farm after fees and tax | ₱896.83 a month | ₱949 − ₱23.70 fee − ₱28.47 tax |
| Pilot farms | 5 farms, free in January and February; 3 of 5 convert in March | Week 4 Phase 1 |
| New paying farms | 1 in March, 3 to 4 a month after that | Phase 2 and 3 targets |
| Farms lost | 1 farm about every two months from June (about 3% a month) | Estimate |
| Onboarding fee | ₱1,500, booked by half of new farms (₱750 expected per new farm); waived for pilot farms | Week 4 |
| Annual plans | Not included; they would lower revenue per farm but bring cash in earlier | Conservative choice |

Every farm gets 30 days free before it pays. "New paying farms" counts farms that finished their free month and started paying. For simplicity, each farm's onboarding fee and visit cost are booked in the month it starts paying.

### **5.4 First-year projection (base case, 2027)**

| Month | Paying farms | Subscriptions | Onboarding fees | Total revenue | Fees and tax | Onboarding visits | Fixed costs | Net result | Cumulative cash |
| :-- | --: | --: | --: | --: | --: | --: | --: | --: | --: |
| Jan (pilot) | 0 | ₱0 | ₱0 | ₱0 | ₱0 | ₱0 | ₱100 | −₱100 | −₱18,613 |
| Feb (pilot) | 0 | ₱0 | ₱0 | ₱0 | ₱0 | ₱0 | ₱100 | −₱100 | −₱18,713 |
| Mar | 4 | ₱3,796 | ₱750 | ₱4,546 | ₱250 | ₱200 | ₱14,200 | −₱10,104 | −₱28,817 |
| Apr | 7 | ₱6,643 | ₱2,250 | ₱8,893 | ₱489 | ₱600 | ₱14,200 | −₱6,396 | −₱35,213 |
| May | 11 | ₱10,439 | ₱3,000 | ₱13,439 | ₱739 | ₱800 | ₱14,200 | −₱2,300 | **−₱37,513** |
| Jun | 14 | ₱13,286 | ₱3,000 | ₱16,286 | ₱896 | ₱800 | ₱14,200 | ₱390 | −₱37,123 |
| Jul | 17 | ₱16,133 | ₱2,250 | ₱18,383 | ₱1,011 | ₱600 | ₱14,200 | ₱2,572 | −₱34,551 |
| Aug | 19 | ₱18,031 | ₱2,250 | ₱20,281 | ₱1,115 | ₱600 | ₱14,200 | ₱4,366 | −₱30,186 |
| Sep | 22 | ₱20,878 | ₱2,250 | ₱23,128 | ₱1,272 | ₱600 | ₱14,200 | ₱7,056 | −₱23,130 |
| Oct | 24 | ₱22,776 | ₱2,250 | ₱25,026 | ₱1,376 | ₱600 | ₱14,200 | ₱8,850 | −₱14,280 |
| Nov | 27 | ₱25,623 | ₱2,250 | ₱27,873 | ₱1,533 | ₱600 | ₱14,200 | ₱11,540 | −₱2,740 |
| Dec | 30 | ₱28,470 | ₱3,000 | ₱31,470 | ₱1,731 | ₱800 | ₱14,200 | ₱14,739 | **₱11,999** |
| **Year 1** | | **₱166,075** | **₱23,250** | **₱189,325** | **₱10,413** | **₱6,200** | **₱142,200** | | |

Cumulative cash starts at −₱18,513, the startup costs spent before the pilot. Year 1 operating costs total ₱158,813, so after the ₱18,513 startup cost the year ends **₱11,999 ahead**.

### **5.5 Break-even**

- **Monthly break-even:** ₱14,200 fixed cost ÷ ₱896.83 per farm = 15.8, so about **16 paying farms** cover the monthly costs from subscriptions alone. This is 2 more than Week 4's 14 farms because the weather licence is now included.
- **First profitable month:** **June 2027** (14 farms plus onboarding fees). From July, subscriptions alone cover the costs (17 farms).
- **Lowest cash point:** **−₱37,513 in May 2027.**
- **Startup costs recovered:** **December 2027**, when cumulative cash turns positive.

### **5.6 Funding requirement**

The six founders contribute **₱7,500 each, ₱45,000 in total**. This covers the lowest cash point of ₱37,513, plus a buffer of about half a month of fixed costs. University incubator programs and government startup grants are an upside; they are not counted in this plan. No loan is needed in the base case.

### **5.7 Unit economics (per paying farm)**

| Measure | Value | How it is worked out |
| :-- | --: | :-- |
| Average revenue | ₱949 a month | Plan mix |
| Contribution after fees and tax | ₱896.83 a month (94.5%) | ₱949 × (1 − 2.5% − 3%) |
| Cost to acquire a farm | about ₱1,613 | ₱5,000 marketing ÷ about 3.1 new farms a month |
| Months to earn back that cost | about 1.8 months | ₱1,613 ÷ ₱896.83 |
| Expected lifetime at 3% lost a month | about 33 months | 1 ÷ 3% |
| Lifetime contribution per farm | about ₱29,900 | ₱896.83 × 33 |

Most costs are fixed, and each new farm adds only about ₱52 a month in fees and tax, so margins grow as farms are added. These figures leave out unpaid founder time, and the 3% monthly loss rate is an estimate the pilot must confirm.

### **5.8 Scenarios (Year 1, 2027)**

| Scenario | Assumptions | Paying farms by Dec | Year 1 revenue | Year 1 result after startup costs | Lowest cash | First profitable month |
| :-- | :-- | --: | --: | --: | --: | :-- |
| Conservative | 2 of 5 pilots convert; 2 new farms a month; more small farms (60% Starter, 35% Standard, 5% Commercial = ₱774 average) | 18 | ₱97,842 | −₱72,052 | −₱72,052 | Not in Year 1 (December is about even) |
| **Base** | As in 5.3 | **30** | **₱189,325** | **₱11,999** | **−₱37,513** | **June** |
| Optimistic | 4 of 5 pilots convert; 4 to 5 new farms a month | 41 | ₱258,510 | ₱75,379 | −₱29,712 | May |

**If the conservative case happens:** the team reviews the numbers at the end of June 2027. If there are fewer than 10 paying farms, marketing drops to ₱2,500 a month and support returns to team time. That cuts the fixed cost to about ₱6,700 a month and the break-even to about 8 to 10 farms. This limits how much more cash the founders must add while pricing is re-tested.

### **5.9 Years 2 and 3 (indicative)**

| | Year 1 (2027) | Year 2 (2028) | Year 3 (2029) |
| :-- | --: | --: | --: |
| Paying farms at year end | 30 | 60 | 100 |
| Average paying farms during the year | 17.5 (Mar to Dec) | 45 | 80 |
| Revenue (subscriptions and onboarding) | ₱189,325 | ₱542,460 | ₱952,290 |
| Operating costs | ₱158,813 | ₱394,235 | ₱654,976 |
| Startup costs | ₱18,513 | none | none |
| **Result before income tax** | **₱11,999** | **₱148,225** | **₱297,314** |

From Year 2 the team is no longer unpaid: a ₱10,000 monthly stipend covers app maintenance, with support raised to ₱8,000, marketing to ₱7,000 and SMS to ₱1,000 (fixed cost ₱29,700 a month). In Year 3, two stipends (₱20,000), support at ₱12,000, marketing at ₱10,000, doubled hosting (₱3,200) and SMS at ₱2,000 bring fixed costs to ₱49,300 a month. Gross receipts stay under ₱3,000,000, so Tilaok stays non-VAT and pays the 3% percentage tax. Growth comes from Batangas and Quezon through associations and feed dealers, as planned in Week 4.

### **5.10 Feasibility assessment**

Tilaok is financially feasible on a small scale. The evidence so far supports it, and the pilot must still confirm willingness to pay.

- **Low cash needs.** ₱18,513 to start and ₱45,000 in founder capital in total; no loan or investor is needed to reach break-even.
- **A reachable break-even.** 16 paying farms is about half of the 25 to 50 farms targeted for 2027, within one region.
- **Early price evidence.** In the Week 6 form test, 2 of 3 decision-makers named an "expensive but still worth it" price at or above their plan's price. The 6-house manager (R3) already spends ₱2,500 a month, the price of the Commercial plan.
- **A small price next to the value.** At ₱6.30 per egg, one percentage point of laying rate on a 5,000-hen flock is worth about ₱9,450 a month. The Starter plan costs about as much as 0.05 percentage point. This shows the price is small relative to production value; it does not prove Tilaok will cause that gain.
- **Margins that grow with scale.** About 94.5% of each subscription peso is left after fees and tax, and fixed costs rise slowly.

**Main financial risks and responses**

| Risk | Effect | Response |
| :-- | :-- | :-- |
| Small farms find ₱499 too expensive (R4, 800 hens, said ₱399 is already "expensive") | Fewer Starter farms | Test a ₱249 plan for farms under 1,000 hens in the next price interviews. It is not in this projection; each such farm would contribute about ₱235 a month. |
| More Starter farms than planned | Lower average revenue (₱774 instead of ₱949) | Conservative scenario above; break-even rises to about 20 farms |
| Caretakers stop logging daily | Farms see less value and leave | Offline saving, the missing-log reminder and the monthly farm summary (v4) |
| The weather licence costs more than ₱2,000 | Higher fixed cost | Confirm the price before the paid launch; each extra ₱1,000 a month adds about 1 farm to break-even |
| Founders cannot keep working unpaid | Development slows | Stipends start in Year 2 and are included in the projection |

All figures are estimates. They will be replaced with real costs and conversion rates after the January to February 2027 pilot.
