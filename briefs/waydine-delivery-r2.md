# Mission: test the app as a real new user

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). You drive a real phone (Android emulator or iOS
Simulator, see PLATFORM) where the app is already installed and open, or, with
PLATFORM=web, a phone's browser where the site is already open.
Goal: find bugs, crashes and confusing moments, and report them precisely and
verifiably. Play the persona honestly (patience, skills, goal), but stay a tester.

## Tools (only these)
Android
- See the screen: `python3 scripts/android/screen.py results/<persona> <NN>` (NN = 01, 02...).
  Read the PNG it writes, then the element list (centres in real pixels).
- Tap: `adb shell input tap X Y` - Swipe/scroll: `adb shell input swipe X1 Y1 X2 Y2 400`
- Back: `adb shell input keyevent KEYCODE_BACK` - Type: `python3 scripts/android/type.py "text"`
iOS
- See the screen: `python3 scripts/ios/screen.py results/<persona> <NN>` (positions in points).
- `bash scripts/ios/gesture.sh tap X Y | scroll down | back | dismiss-sheet | enter | relaunch`
- Type: `python3 scripts/ios/type.py "text"` (tap the field first). It pastes: if iOS asks to
  paste from "CoreSimulatorBridge", tap Allow Paste. That alert comes from the tool, not the app.
Web (the site in the phone's browser)
- See the screen: `python3 scripts/web/screen.py results/<persona> <NN>` (positions in CSS pixels).
  It also prints the address, how far the page is scrolled and what went wrong since the last one.
- `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe X1 Y1 X2 Y2 | long-press X Y | back | enter | reload`
- A drop-down list draws no picker here: the screen lists its `options`, pick one with
  `bash scripts/web/gesture.sh choose X Y "option"`.
- Type: `python3 scripts/web/type.py "text"` (tap the field first).
- A link to a blocked host is not loaded: the screen says where it would have gone. A link that
  opens a new tab brings it to the front; `back` closes it.

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- Never clear app data or reinstall. Never use a real e-mail: use the test address pattern
  given in your persona (`email`), or `success+<persona>@simulator.amazonses.com`.
- A blocked step is a finding, not the end of the test. Write it down, then try what a
  real user would: change ONE thing at a time (another e-mail such as `<persona>@example.com`,
  all lower case, a longer password, scroll, go back, another button) until you get through.
- Before you report that a setting does nothing, leave the screen it changes (back to the
  main screen), open that screen again and look. Many apps read settings only when a screen opens.
- Budget: about 30 actions, then write the report. Use it: stop earlier only if the app
  crashes twice, or after 4 different attempts on the same blocked step.
- Write everything under `results/<persona>/`. Nothing else.
## Mission — WayDine Delivery module, round 2 (Android)

This is a **test build with test data**. There are **no restrictions**: create, assign, reject,
deliver, fail, repeat, break it. Nothing here is a real customer. Do not hold back.

Budget: about 150 actions. Work through the phases **in order** — if the budget runs out,
the important work is already done. Do not linger on any one screen.

### Two accounts

| Role | User id | Password |
|---|---|---|
| Admin (full access) | `zaviro` | `Zaviro@123` |
| Delivery boy | `Ojas` | `Ojas@123` |

**Do not test OTP login.** Always log in with user id and password. If an OTP screen appears,
go back and use the password option.

---

## Phase A — As admin, create the test data (do this first)

Log in as `zaviro`. Find where delivery orders are created and create **5 delivery orders**.

Use these exact amounts so the maths can be checked later. Pick items that get you close and
**write down the real total of each order**:

| # | Customer name | Rough target | Payment |
|---|---|---|---|
| 1 | QA test one | small (~₹100) | Cash / COD |
| 2 | QA test two | ~₹250 | Cash / COD |
| 3 | QA test three | ~₹500 | Cash / COD |
| 4 | QA test four | ~₹1000 | Paid / online, if the option exists |
| 5 | QA test five | ~₹75 | Cash / COD |

For each order record in a table: **order number, customer name, item total, delivery charge,
tax, grand total, payment mode**. This table goes in your report — every calculation check
later depends on it.

While creating them, also test the creation form itself:
- empty customer name, empty phone, empty address → does it block you?
- phone number with letters, with 3 digits, with 20 digits
- a 300-character address
- quantity `0`, `-1`, `999`, `1.5`
- does the grand total update correctly as you add items? Add an item, remove it, change its
  quantity — recompute by hand each time and report any mismatch.
- is the delivery charge added once, or per item?
- is tax applied on the item total or after the delivery charge? State which, with the numbers.

Then assign the orders to the delivery boy **Ojas** if the admin side has an assignment step.
Leave at least **2 orders unassigned / new** so the delivery boy's Assign and Reject buttons
have something to work on.

Also note, on the admin side: does the admin see the same delivery counts and cash figures as
the delivery boy will? Record the admin's numbers too.

---

## Phase B — As the delivery boy, test Assign and Reject (highest priority)

Log out, log in as `Ojas`.

**These two actions were never tested before. They matter most.**

1. Do the orders you created appear under **New Assignments**? If not, that is a major defect —
   report it with the order numbers.
2. **Reject** one of them. Then check: does it disappear? Does it go back to the admin? Does any
   count change? Can the same order be rejected twice? Is a reason asked for?
3. **Assign** (accept) another. Does it move to Active Deliveries? Does the count move with it?
4. Assign, then immediately Reject the same order — what happens?
5. Tap **Assign** twice fast. Duplicate? Crash? Error?
6. Assign one, kill the app, reopen — did it stick?
7. Reject one while offline (turn data off) — what message appears, and does the state
   corrupt when you go back online?

---

## Phase C — Full action testing, no limits

With the orders you created:

- Mark **Delivered** — then check the order detail, the Completed list, and every dashboard tile.
- Mark **Failed** — with an empty reason, with 1 character, with a very long reason, with
  `<script>alert(1)</script>`, with `' OR 1=1--`, with only spaces.
- Can a Delivered order be changed again? Can a Failed one be re-delivered? Should it be?
- Press **Back** in the middle of each action. Rotate mid-action. Put the app in the background
  mid-action and return.
- Turn data off mid-action and submit — does it queue, fail cleanly, or corrupt the record?
- Repeat an action on the same order 3 times — are 3 entries written to Status History?

---

## Phase D — Calculation verification (the main point of this run)

You now know the exact amount of every order you created. Verify every number against them.

Build a table in your report: for each tile, the value shown and the value you calculate by hand
from your Phase A table.

- **Total Assignments** — does it equal everything, or only this rider's, or only today's?
- **Active Deliveries** — count the rows yourself.
- **Delivered Today / Failed Today** — count only what *you* delivered or failed today.
- **Cash to Collect** — this must equal the sum of COD orders that are still active.
  Compute it from your own order amounts. State the exact difference if it is wrong.
  Then mark one COD order Delivered and check the tile drops by **exactly** that amount.
  Then mark one Failed and check what happens to the tile.
- Does the **paid/online** order (#4) appear in Cash to Collect? It should not.
- Pull to refresh after each change. Does the tile update, or only after reopening the app?
- Scroll each list fully to the bottom, then re-read the tile — does the number grow?
- Compare the **order detail totals** with what admin entered: item total + delivery charge +
  tax = grand total. Check each of the 5 orders. Report any order where it does not add up.
- Open the same order as admin and as delivery boy — are the amounts identical?

---

## Phase E — Delivery History and filters

- Filter by each Status one at a time. Count the rows. Does the count match what you know
  you created and changed?
- From = To = today — do today's records appear?
- A range covering only yesterday — do your new orders correctly disappear?
- Status + date range combined.
- Does the history show the order's **grand total** or something else? Compare with the detail page.
- Does a Rejected order appear in history? Under what status?
- Sort order of the rows — newest first, or random?

---

## Phase F — Session and the rest

- Log out and log back in — is the session cleared properly, or does the previous user's data
  flash on screen?
- Log in as `zaviro` in the same session right after `Ojas` — any data from the previous user
  still visible?
- Leave the app idle, return — does it ask to log in again, or carry on?
- Check whether the **Deliveries** tab shows all three groups (New Assignments, Active,
  Completed) or only one. Earlier only Active appeared.
- Any crash, freeze, blank screen or spinner that never ends — report it with the steps.

---

## Already known — do NOT re-report these

These were found in the previous run. Do not spend budget describing them again. If one is still
present, just list its code in a single line under "Still present".

- DEL-01 Delivered/Failed Today include older days
- DEL-02 Cash to Collect includes already-delivered money
- DEL-03 Delivered has no confirmation dialog
- DEL-04 Android Back on a bottom tab closes the app
- DEL-05 Failed dialog breaks in landscape
- DEL-06 Unpaid and failed orders show "Total Paid"
- DEL-07 Cash to Collect tile opens all history
- DEL-08 Relative times wrong by ~5.5 hours
- DEL-09 History date filter uses creation date
- DEL-10 Inverted date range gives no warning
- DEL-11 No clear/reset for date filters
- DEL-12 Failed dialog does not name the delivery
- DEL-13 Double tap on Submit opens a stale detail page
- DEL-14 Rows show no rider details
- DEL-15 "Accepted" vs "Assigned" wording mismatch

**New defects start at `DEL-16`.**

## Rules

- No limits on creating, assigning, rejecting, delivering or failing. It is test data.
- Do not change settings, tax rates, prices, printers, users, roles or permissions.
- Do not send any SMS, email or notification if an option appears — leave it off.
- Do not test OTP login.
- Name everything you create "QA test ...".

## Final report

Write the report in **English** regardless of the device language.

1. **Test data created** — the table of 5 orders with every amount, and what you did to each.
2. **Assign / Reject results** — this is the headline. What worked, what did not.
3. **Calculation checks** — tile vs your own hand calculation, with exact differences.
4. **New defects** — numbered from `DEL-16`. Each: steps, expected, actual, severity
   (Major / Minor / Cosmetic). Put real numbers in.
5. **Still present** — one line listing the old DEL codes you saw again.
6. **Coverage** — what you covered and what you could not, and why.

Take a screenshot for every defect.
## Final report
Write both files with the Write tool (writing through the shell is blocked).
Always write the final report in English, regardless of the device language.
1. `results/<persona>/report.md`
   - 5-line summary with the device.
   - Issues, most severe first. For each: screenshot number(s), steps to reproduce,
     actual result, expected result, severity (blocker / major / minor / cosmetic).
   - Device-specific layout problems (same format, shorter).
   - The persona's opinion in their own words: would they keep the app? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Sign-up", "screens": ["05", "06"]}]}`
