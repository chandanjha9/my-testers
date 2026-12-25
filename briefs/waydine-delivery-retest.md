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
## Mission — WayDine Delivery module, retest of a fix build (Android)

A new build is claimed to fix defects found in two earlier sessions. **Verify each one.**
This is a test build with test data: create, assign, reject, deliver, fail and repeat freely.

Budget: about 150 actions. Work the phases in order. Phase 1 and Phase 2 matter most —
if the budget runs low, finish those and skip the cosmetics.

### Accounts

| Role | User id | Password |
|---|---|---|
| Admin (full access) | `zaviro` | `Zaviro@123` |
| Delivery boy | `Ojas` | `Ojas@123` |

**Do not test OTP login.** Always use user id and password.

### How to report each item

For every defect below give one line: **code — Fixed / Still present / Partly fixed / Not testable**,
followed by what you actually saw. "Fixed" requires that you reproduced the original steps and the
problem did not occur. If you did not try it, say "Not tested", never "Fixed".

---

## Phase 1 — The two blocking items

**R-16 — do unsettled (cash) delivery orders now reach the rider?**

As `zaviro`, create 3 delivery orders and **leave them unsettled** (do not pay them):
name them "QA test A" (~₹100), "QA test B" (~₹250), "QA test C" (~₹500). Note each bill number.
Then create one more, "QA test D" (~₹300), and **settle it as Cash** at creation.

Log in as `Ojas` and check Unassigned and New Assignments.

Report exactly which bill numbers arrived and which did not. This decides whether cash-on-delivery
works at all. If the unsettled ones still do not arrive but the Cash-settled one does, say so
plainly — that tells the team which is the intended route.

**R-17 — is there a Reject action now?**

Look at Unassigned, the New Assignments card, the order detail page and the Active card.
If a Reject control exists: reject an order, reject one twice, check whether a reason is asked,
whether it returns to the admin, and whether the counts change. If there is still no Reject
control anywhere, say so.

---

## Phase 2 — Major defects

Reproduce each with its original steps.

**R-01 — "Delivered Today" / "Failed Today" counted earlier days.**
Read the tiles, then open each completed delivery and check its Status History date. Report the
tile value and your own count of orders actually completed today. Previously 8 vs 4 and 7 vs 3.

**R-02 — "Cash to Collect" never cleared.**
With zero active deliveries the tile must read ₹0. Previously it sat at ₹1783. Read it at the
start of the session and report the number.

**R-03 — "Delivered" had no confirmation.**
Tap Delivered once on an active delivery. Is there a confirmation prompt with Cancel?

**R-04 — Android Back on a bottom tab closed the app.**
Open History, then Unassigned, then tap the Cash to Collect tile. Press the system Back button
each time. Does it return Home or exit to the launcher?

**R-05 — Failed dialog broke in landscape.**
Open the "Mark Delivery as Failed" dialog, rotate to landscape, with the keyboard open and then
closed. Are the reason field, message, Cancel and Submit all visible inside the card?

**R-06 — unpaid and failed orders showed "Total Paid".**
Open an unpaid cash order, then a failed one. Does either still show "Total Paid"?

**R-18 — orders already paid were added to Cash to Collect.**
Note the tile, then assign a delivery that was settled by UPI, Google Pay or Cash. Does the tile
rise by that amount? It should not.

**R-19 — double tap on Place order created two bills.**
As admin, fill the customer form and tap "Place order" twice quickly. How many bills are created?

---

## Phase 3 — Calculation verification

You know the exact value of every order you created in Phase 1. Check the arithmetic against them.

Build a table: tile shown vs your own hand count, before and after your actions.

- **Cash to Collect** — assign a cash order of known value. Does the tile rise by exactly that
  amount? Mark it Delivered. Does it fall by exactly that amount? Mark another Failed. What happens?
- **Delivered Today / Failed Today** — count only what you completed today.
- **Total Assignments** — is it today's or all-time? Say which.
- **Completed Today** — compare with your count of today's completed deliveries.
- Pull to refresh and scroll each list fully, then re-read every tile. Do any numbers move?
- **R-22** — open an order detail: does Grand Total now include the delivery charge, and does
  "Total Paid" match the actual payment? Previously Grand Total ₹105 with Total Paid ₹135.

---

## Phase 4 — Minor defects

| Code | What to check |
|---|---|
| R-07 | Tap the Cash to Collect tile. Does it open a COD list with a total, or all history? |
| R-08 | Compare a delivery's displayed "x hours ago" against its real timestamp. Previously off by ~5.5 hours. |
| R-09 | History: From = To = today, Status = Failed. Does an order failed today but created yesterday appear under today? Does the screen say which date is filtered? |
| R-10 | History: From later than To. Is there a warning, or still a silent empty list? |
| R-11 | History: is there a Clear or Reset for the date filters? |
| R-12 | Open the Failed dialog. Does it name the delivery ID or customer? |
| R-13 | Double tap Submit in the Failed dialog. Does a stale detail page open behind it? |
| R-14 | Do list rows show rider details, or only ID, status, customer and amount? |
| R-20 | Place an order, press Back twice from Bill Settlement. Is the cart empty and the form cleared? |
| R-21 | Assign, accept, then fail a delivery. Does Status History now include an "Accepted" entry? |
| R-23 | Mark Failed with both a reason and a remark. Is the remark shown on the detail page? |
| R-24 | Type a failure reason, turn data off, Submit. Does the dialog keep the text? |
| R-25 | Open the Deliveries tab. Does it show New Assignments, Active and Completed, or only one group? |
| R-28 | After logging in as Ojas, is the status bar clock and icons readable against the background? |
| R-29 | Measure the Accept, View, Delivered, Failed buttons and the cart − / + controls. Are they at least 48 dp? |

---

## Phase 5 — Cosmetic defects

| Code | What to check |
|---|---|
| R-15 | Does the badge still say "Accepted" while Status History says "Assigned"? Do the "Assigned" and "Accepted" history filters return records? |
| R-26 | Does the take-order button still say "Assigned" and the chip "NotAssigned"? Do delivery orders still show "Table", "Running Table", "Seats 0"? |
| R-27 | Submit the empty creation form, then fill the fields. Do the red errors clear as each field is completed? |
| R-30 | With the system in dark mode, does the app follow it? |
| R-31 | Is the cart icon aligned with the "Delivery Menu" title and back arrow? |
| R-32 | Put the phone field in its error state. Does it keep its box outline? |
| R-33 | Does the order detail address include the pin code that the list row shows? |
| R-34 | Is the launcher icon's logo sized properly inside its circle? |

---

## Phase 6 — One open question

While creating delivery orders, watch the **"Available Table"** counter on the admin side.
Note it before you start and after each delivery order you create. Previously it dropped from 8
to 7 with no table selected and no dine-in order placed. Report the before and after numbers.

---

## Rules

- No limits on creating, assigning, rejecting, delivering or failing. It is test data.
- Do not change settings, tax rates, prices, printers, users, roles or permissions.
- Do not send any SMS, email or notification if an option appears — leave it off.
- Do not test OTP login.
- Name everything you create "QA test ...".
- Any genuinely new problem gets a new code starting at **DEL-35**. Do not renumber the old ones.

## Final report

Write the report in **English** regardless of the device language.

1. **Verdict table** — one row per code R-01 to R-34, with columns: Code | Fixed / Still present /
   Partly fixed / Not tested | What you saw. Put this first; it is the main deliverable.
2. **Headline** — how many fixed, how many still present, how many untested.
3. **Phase 1 result** — the COD routing and Reject findings in full, with bill numbers.
4. **Calculation table** — tile vs hand count, with exact differences.
5. **New defects** — from DEL-35, with steps, expected, actual and severity.
6. **Available Table** — the before and after numbers.

Take a screenshot for every item you mark "Still present" and for every new defect.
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
