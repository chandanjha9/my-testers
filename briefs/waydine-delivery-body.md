## Mission — WayDine Delivery Management module (Android)

Test the **Delivery Management module** of the WayDine POS app. This is a brand-new module,
so treat everything in it as unverified.

Budget: about 150 actions. Do not stop early; keep testing until the budget is used
or every area below is covered.

### Login

1. On the login screen enter user id `Ojas` and password `Ojas@123`.
2. If the app asks for an **OTP**, you cannot receive it. Try these in order:
   - look for a "Login with password" / "Use password" option and use that instead
   - try `000000`, `123456`, `1111` once each and record exactly what the app says
3. If none of that gets you in, **stop and report**: write that login is blocked by OTP,
   list every screen you saw with its exact message, and say which option was missing.
   Do not waste the rest of the budget retrying.

Before giving up, also record these as findings if true:
- OTP field accepts letters, or more/fewer digits than expected
- no resend option, or resend has no cooldown
- no countdown / expiry shown
- wrong OTP gives no message, or a message that leaks whether the number exists
- OTP field has no auto-focus, or keyboard is alphabetic instead of numeric

### If the app shows no data at all

If the dashboard loads but every count is 0, or lists stay empty, or you see a network /
timeout / connection error, the app is probably pointing at a server this emulator cannot
reach. Report that **once**, with the exact error text and a screenshot, then continue
testing whatever the UI still lets you do (validation, filters, navigation, empty states).
Do not keep retrying the same screen.

## What to test

### 1. Delivery Dashboard

Expected tiles: **Total Assignments, Active Deliveries, Delivered Today, Failed Today,
Cash to Collect (COD)**.

- Note every tile's exact number in your report.
- Then open each list and **count the rows yourself**. Compare against the tile.
  Any mismatch between a tile and its list is a defect — report both numbers.
- Check that `Total Assignments` equals New + Active + Completed (or say what it does equal).
- Check that `Delivered Today` + `Failed Today` matches the Completed list for today.
- **Cash to Collect**: open the COD deliveries, add up their amounts by hand, compare with
  the tile. Report both figures and the difference.
- Pull to refresh / leave the screen and come back. Do the numbers change without any
  action taken? Stale or jumping counts are a defect.
- Scroll any list to the very bottom, then re-read the tile. Does the number grow as rows
  load? (A count computed only from loaded rows is a defect.)
- Is there a date context on the dashboard (today / all time)? If a tile says "Today" but
  shows older records, report it.

### 2. Today's Deliveries

Three groups: **New Assignments, Active Deliveries, Completed Deliveries**.

For each group check:
- each row shows delivery ID, customer details and rider details — note any blank,
  `null`, `undefined`, `0`, raw HTML (`<br>`), or placeholder text
- the same delivery does not appear in two groups at once
- tapping a row opens the right delivery (ID on the detail screen matches the row)
- long customer names / addresses / phone numbers are not cut off mid-character
- amounts are formatted consistently (currency symbol, decimals, thousands separator)
- empty group shows a proper empty state, not a blank white area or a spinner forever

### 3. Delivery Actions

New assignments should offer **Assign, Reject, View**.
Active deliveries should offer **Delivered, Failed, View**.

- Confirm the right action set appears for the right state. Wrong buttons on wrong state
  is a defect.
- Tap **View** on several deliveries — does the detail screen match the list row?
- For the status-changing actions, follow the limits in the Rules section below.
- After any action you do perform: does the row move to the correct group? Does the
  dashboard tile update? Does the app show a success message? Re-enter the screen and
  check the change actually persisted.
- Try tapping an action twice quickly. Does it fire twice / create a duplicate / crash?
- Is there a confirmation dialog before a destructive action (Reject, Failed)? If not,
  report it.
- For **Failed**, is a reason required? Can you submit an empty reason? Can you submit
  1000 characters, emoji, `<script>alert(1)</script>`?
- Rotate the screen or press back mid-action. Does the app lose state or crash?

### 4. Delivery History

Filters: **From Date, To Date, Status**.

- Apply a normal range. Do the rows fall inside that range? Check the dates on the rows.
- **Inverted range** — From later than To. It should warn, not silently show nothing.
- Same day for From and To — does it include that day's records?
- A future range — what does it show?
- Very wide range (e.g. a year) — does it load, or hang?
- Each Status value one by one. Does the list actually filter? Does the row count change?
- Status = a value with no records — proper empty state?
- Combine Status + date range. Does the combination apply, or does one filter override
  the other?
- Clear / reset the filters. Does the full list come back?
- Leave History and come back. Are the filters remembered or silently reset while the
  screen still shows the old filter chips? (A filter shown but not applied is a defect.)
- Count rows against any total/count the screen displays.

### 5. States and general

- **Loading**: is there a spinner/skeleton, or does the screen sit blank?
- **Empty**: a real message, not a blank area.
- **Error**: a readable message, not a raw exception, stack trace or JSON.
- Turn off wifi/data if you can (or just note what happens on a failing call) — does the
  app show an offline message or just freeze?
- Back button from every screen in the module — does it go somewhere sensible, or exit
  the app?
- Does the module break the existing app? Check Dine In, Take Away and Reports still
  open and still show data after visiting Delivery.
- Any text overflow, overlap, cut-off label, misaligned icon, wrong colour for a status
  badge, or status badge whose colour does not match its text.
- Any English/spelling mistake in labels.

## Rules — read carefully

- **Never** mark a real customer's delivery as **Delivered** unless the customer name or
  address contains "QA test". If no such delivery exists, you may do it on **at most one**
  delivery — pick the oldest, record its delivery ID in bold in your report under a heading
  "Records changed — needs manual revert", and do not do it again.
- Same limit for **Failed**: at most one, ID recorded under the same heading.
- Same limit for **Reject**: at most one, ID recorded.
- **Assign** is reversible-ish — you may use it up to three times, but record every
  delivery ID you assigned.
- **Never delete** any record.
- **Never** settle, pay or print a real bill.
- **Never** change any setting, tax rate, price, printer, user, role or permission.
- **Never** send any SMS, email or notification to a real customer. If an action screen
  offers "notify customer", leave it off.
- If you create anything, name it so it is obviously fake: "QA test".
- Skip as "Not testable here" anything needing a real phone, SMS, printer, card machine
  or live GPS, and say so in the report rather than guessing.

## Final report

Write the report in **English** regardless of the device language.

Structure it as:
1. **Login result** — got in / blocked, with the exact screens and messages.
2. **Records changed — needs manual revert** — every delivery ID whose status you changed,
   and what you changed it to. Put this near the top so the team sees it first.
3. **Defects** — numbered `DEL-01`, `DEL-02`, … Each one: what you did, what you expected,
   what happened, and severity (Major / Minor / Cosmetic). Put the numbers in: if a count
   disagrees with a list, write both numbers.
4. **Calculation checks** — a small table of every tile vs your own hand count.
5. **Coverage** — which of the five areas above you covered and which you could not,
   and why.

Take a screenshot for every defect you report.
