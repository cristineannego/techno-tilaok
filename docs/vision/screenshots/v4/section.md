## 4. Revise your prototype based on the feedback

We built v4 of the Tilaok prototype from the five priorities in Section 3. Each change below names the problem it fixes and the respondent who raised it. Problems 8, 9, 11, 12, 13 and 14 stay in the product backlog.

### Priority 1 · Offline saving and draft protection (problems 1 and 2)
**Before (v3):** a log could not be saved without signal (R5 walked outside to save), and pressing Back threw away what was typed (R2).
**After (v4):** with no signal, the daily log is saved on the phone and marked **"Waiting to send"**; it is sent when signal returns. Leaving the log with unsaved changes opens a **"Save first?"** sheet with Save, Leave (keep draft) and Discard.
[Figure 1: 01-offline-waiting-to-send.png] Daily log with no signal: saved on the phone, waiting to send.
[Figure 2: 02-save-first-sheet.png] "Save first?" sheet when leaving an unsaved log.

### Priority 2 · Plain-language egg drop and order-by wording (problems 3 and 10)
**Before (v3):** "Down 3.4%" / "pts below average" (R4 did not understand it), and "Reorder feed in 3 days" (R1 read it as the delivery date).
**After (v4):** the egg tile says **"3 fewer per 100 hens"** than usual (the last 7 days), and the feed banner says **"Order feed on or before Nov 11 · Delivery takes 2 days"**. Relative "in N days" wording is gone.
[Figure 3: 03-home-plain-wording.png] Home with the plain egg-drop result and the order-by date.

### Priority 3 · Filipino / English switch (problem 4)
**Before (v3):** English only, while 3 of 5 respondents prefer Filipino (R2's top request).
**After (v4):** a Filipino | English switch in the menu. Home, the daily log, alerts and the bottom navigation are translated into everyday farm Filipino.
[Figure 4: 04-filipino-home.png] Home in Filipino.

### Priority 4 · Simpler chart and direct temperature fields (problems 5 and 6)
**Before (v3):** three lines on one small chart (dashboard rated 3.0 of 5; R4, R5), and the house temperature was hidden behind a "Manual override" switch (R2 missed it).
**After (v4):** the chart shows one line at a time with **Eggs / Feed / Heat** tabs, larger labels, hot days shaded and a one-line plain caption that does not claim a cause. The daily log always shows **House temp °C** and **Humidity %**, filled in from the outdoor reading, and the heat zone updates as you type.
[Figure 5: 05-chart-eggs.png] The Eggs tab of the 30-day chart with its caption.
[Figure 6: 06-log-house-temp.png] House temperature and humidity fields shown directly in the daily log.

### Priority 5 · Missing-log reminder (problem 7)
**Before (v3):** nothing reminded the caretaker to log (R2 asked for it; R1 worried the caretaker would forget).
**After (v4):** after 4 PM with no log saved, the caretaker sees a **"Today's log isn't saved yet"** banner with a **Log now** button, and the owner gets a **"Caretaker hasn't logged today"** alert.
[Figure 7: 07-missing-log-caretaker.png] Caretaker's Home at 4 PM with no log yet.
[Figure 8: 08-missing-log-owner-alert.png] Owner's Alerts screen with the missing-log alert.

### What is still mock in v4
The prototype has no server: "sent" after signal returns is simulated, and the 4 PM reminder is shown in the app only (SMS alerts are problem 8, in the backlog). The worked example is unchanged: 3,000 hens, 2,646 eggs = 88.2%; 28 °C / 80% = THI 79.7, Danger; 2,000 kg Layer Mash, 2-day lead time = order by Nov 11.
