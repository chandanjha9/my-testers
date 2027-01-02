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
## Mission — Complaint Management app (Android)

Test the Complaint Management mobile app against its functional documentation.

Budget: about 150 actions. Work the phases in order. Phase 0 to 4 matter most — if the budget
runs low, finish those and skip the masters and cosmetics.

---

## Phase 0 — Tenant ID and login

When the app opens it asks for a **Tenant ID**. Enter:

```
wAYINFOTECH
```

If that is rejected, try `Wayinfotech` and then `WAYINFOTECH`, and **report which one the app
accepted** — a tenant ID that is case-sensitive without saying so is a finding.

**The Tenant ID must be entered again every time a different user logs in.** Remember this for
Phase 8, when you switch roles.

### Accounts

| Role | Username | Password |
|---|---|---|
| Admin | `vms` | `vms@123` |
| Service Engineer | `vvk` | `Vi@123` |
| Customer | `sagar` | `Sagar@123` |

Use **Admin** for Phases 1 to 7. The other two are for Phase 8.

The documentation says a user name, a registered mobile number or an email all work. The Admin's
registered email is `vmssfg76678@gmail.com` and phone `7667813097` — try logging in with each of
the three and report any that fail.

**Do not attempt OTP login or complete a password reset** — you cannot receive a code. You may
open those screens and test their validation, then go back.

### Tenant screen — negative tests

Before logging in, test the tenant screen itself:
- submit it empty
- a tenant that does not exist, for example `notarealtenant`
- `' OR 1=1--`
- 500 characters
- leading and trailing spaces around the correct tenant
- Is the error message clear, or does it just fail silently?
- Is the tenant remembered after you log out, or asked again?

### Login screen — negative tests

- submit with both fields empty
- a correct username with a wrong password
- a username that does not exist
- does the message reveal **which** part was wrong? It should not
- `' OR 1=1--` in the username
- does the password field mask the text, and does the eye icon work?
- is there a **Remember me**, and does it survive closing the app?

---

## What this app is

A complaint is called a **ticket**. Each ticket has a number beginning with `T`, a customer, an
item, a type, a status and an assigned engineer. Documented statuses: **Unassigned, Active,
In Progress, Closed**. Priorities: **High, Medium, Low**. Complaint types: **Software, Hardware**.

The documentation describes a **web** version with six menus: Dashboard, Admin Panel, Master,
Item Master, Tickets and Reports. **This is the mobile app, so some may be missing.** Phase 1 is
to record what the app actually has. A documented module that is absent is a finding — report it
and move on.

---

## Phase 1 — Map the app

- List every menu entry, tab and screen you can reach. Write them down.
- Compare against the six documented menus: which are present, which are missing, and what extra
  screens exist that the documentation does not mention.
- Note the logged-in user's name and role as shown on screen.
- Note how long the first screen takes to load. Over about 5 seconds, say so.

---

## Phase 2 — Dashboard figures (high priority)

**Write down every number before you touch anything**, then verify the arithmetic by hand:

- **The four status counts must add up to All Tickets.** In the documentation: Active 2 +
  In Progress 23 + Unassigned 4 + Closed 1126 = All Tickets 1155. Check the same sum with
  today's numbers and report both the sum and the All Tickets figure.
- **All Tickets must equal the number of tickets in the ticket list.** The documentation records
  All Tickets as 1155 while the ticket list showed 1156 — a one-ticket gap. **Check this
  specifically** and report both figures.
- **Percentages**: do they add up to about 100? Each is rounded to a whole number, so 99 to 101
  is acceptable; anything else is a defect.
- **Tickets by Age** (≤ 3 Days, 3 – 6 Days, ≥ 6 Days): the three should add up to the number of
  tickets that are *not* Closed — Active + In Progress + Unassigned. Report both totals.
- **Report Of Ticket Priority**: do High + Medium + Low equal the total? Are tickets with no
  priority counted anywhere? Total minus the sum tells you.
- **All Types User**: do Admin + Customer + Salesman + Engineer add up to the user total?
- **Status Overview** chart: does it include Unassigned, or only three statuses?
- **Tickets Status Trend**: change the From and To dates. Do the figures respond? Set From later
  than To — a warning, or a silent empty chart?
- Open each **View Details** and count the rows against the panel it came from.
- Pull to refresh, leave the screen and come back. Do any numbers change on their own?

Any mismatch between a figure and your own hand count is **Major**. Report both numbers.

---

## Phase 3 — Ticket list

- How many tickets does the list say it holds? Count against the dashboard's All Tickets.
- **Paging**: page 2, the last page, back to page 1. Does the count change? Does the sort survive
  paging? Change items per page if offered.
- **Search**: by ticket number, by customer, by item. Search for something that does not exist.
  Search with one character, with spaces only, with `%` and with `'`.
- **Column filters**: apply each and count the rows against it. Combine two. Clear them — does the
  full list return?
- **Date range**: a normal range, the same day for both, an inverted range, a future range.
- **Sort** each sortable column both ways. Dates and numbers must sort as dates and numbers, not
  as text.
- **Status colours**: documented as red for Unassigned, green for Active. Does the colour match
  the label on every status?
- Look for blanks, `null`, `undefined`, `0` or raw HTML such as `<br>`. The documentation notes
  Breakdown Reason and Department showed no values — check whether they are populated now.
- **Ticket number format**: documented as `T` + year, month, day, time, then four digits, for
  example `T2612291734196931` for 29/12/2026 at 17:34. Open several tickets and check the number
  matches the created date and time. Report any that do not.
- If there is an **Export to Excel**, use it: does the file download, and does its row count match
  the list?

---

## Phase 4 — Create, assign and close a ticket

### 4a. Create

Raise a ticket with "QA test" in the customer or description so it is obviously test data.

- Does it save? Does it get a ticket number in the documented format?
- Is its status **Unassigned** straight after creation, as documented?
- Do the dashboard's All Tickets and Unassigned counts each rise by exactly one?
- Does a notification appear saying it is unassigned and open for pickup?

**Negative, one at a time:**
- submit with every field empty
- each mandatory field left blank in turn
- a 500-character description, and `<script>alert(1)</script>`
- `' OR 1=1--` in a text field
- emoji in a text field
- a date in the past and one far in the future, if the form has one
- press Save twice quickly — two tickets?
- press Back after saving — can the same ticket be submitted again?
- after a validation error, fill the field in — does the error clear?
- does the form keep your data when validation fails, or wipe it?

### 4b. Ticket Details and assignment

Documented fields: Ticket No, Create Date & Time, Type, Reason, **Assign To (mandatory)**,
Priority, **Status (mandatory)**, Description.

- Confirm which fields are editable and which are read-only.
- **Save with Assign To empty, then again with Status empty.** Both are marked mandatory — is
  that enforced?
- **Known conflict to check:** the documentation reports a ticket whose status showed **Active
  while it was still Unassigned**. Open several unassigned tickets and report what Status shows
  for each.
- Assign your QA test ticket to engineer **Vishal (`vvk`)**. Does the status change? Does the
  dashboard move it out of Unassigned?
- Can a ticket be **reassigned** to a different engineer?
- Can Status be cleared with the X and saved empty?
- Does Save persist? Reopen the ticket and check.
- Press Save twice quickly.

### 4c. Status flow

Documented flow: Unassigned → Active → In Progress → Closed.

- Move your QA test ticket through each status in order. Does each step save?
- **Skip a step**: Unassigned straight to In Progress, and Active straight to Closed. Allowed?
  The documentation notes tickets marked "Started without Active", so this may already happen.
- Can a **Closed** ticket be reopened or edited?
- Can a ticket move **backwards**, In Progress to Active?
- Does each change record a time? Compare assigned, started and closed times with the clock.

---

## Phase 5 — Reports

Three documented reports: **Customer Wise**, **Service Engineer Wise**, **Aging (Time and Path)**.
Each has Search, Reset and Export.

- Run each for the same date range and record every total.
- **Cross-check the two reports.** The engineer report excludes unassigned tickets, so:
  *customer total − unassigned = engineer total.* The documentation shows 389 − 5 = 384. Check the
  same relationship with today's figures and report all three numbers.
- Within each report, do the status sub-totals add up to the report total? The documentation shows
  0 + 5 + 19 + 365 = 389.
- Count the rows against the total the report claims.
- Apply each filter (customer, engineer, complaint type, status) and check the totals move with it.
- **Reset** — are all filters cleared, and does the full result return?
- **Inverted date range** — a warning, or a silent empty result?
- A range with no tickets — a proper empty state?
- **Export** each report. Does it download? Does its row count match the on-screen total?
- **Aging report**: pick a ticket, read its timestamps, calculate the durations yourself and
  compare with what the report shows. The documentation's example: created 28-12-2026 at 10:06,
  assigned and started 10:09, closed 10:59 — assigned in 3 minutes, closed 50 minutes later.
- Do Min Time and Max Time match the fastest and slowest rows actually listed?

---

## Phase 6 — Users master (high priority — security)

The Users master holds four types: **Admin, Customer, Service Engineer, Salesman**.

Observed fields:
- **Admin / Customer**: Name (Name / Company for a customer), Email, Phone No., Username,
  Password, Confirm Password, Is Active — the first six marked mandatory.
- **Service Engineer**: the same, plus Designation, Department (multi-select, for example
  "Barcode & Hardware Solutions", "Software Development & Design", "Printing") and Type
  (Software / Hardware).
- The user list rows offer **Edit, Delete, Send Credentials** and **Resend**.

### 6a. Check this first — passwords in plain text

Open **Edit** on an existing user. In the web version the Password and Confirm Password fields
come back **pre-filled with that user's real password**, readable with the eye icon.

- Does the mobile app do the same? Report exactly what the Password field contains when you open
  Edit on a user you did not create.
- If it is pre-filled, that means passwords are stored in a recoverable form rather than hashed,
  and any admin can read every user's password. Report it as **Major** with a screenshot.
- Do **not** record the actual password values in your report — say that the field was pre-filled
  and which user, not what it said.

### 6b. Create, edit, delete

Create `QA test engineer` as a Service Engineer.

- Does it save? Can it then be selected in a ticket's **Assign To**?
- **Negative, one at a time**: every field empty; each mandatory field blank in turn; an email of
  `abc`, `abc@`, `abc@def`; a phone with letters, with 5 digits, with 20 digits; a **username that
  already exists**; Password and Confirm Password that do not match; a 1-character password;
  a 500-character name; `<script>alert(1)</script>`; emoji.
- Is there any **password strength rule** at all? Try `1`.
- **Is Active**: uncheck it. Can that user still be selected in Assign To? Can they still log in?
  An inactive user who can log in is **Major**.
- **Edit** the user and change the username. Does the change apply everywhere?
- **Delete** the QA test user. Is there a confirmation? Then try to delete a user who **owns
  tickets** — is it blocked, or do those tickets lose their engineer? Check one of those tickets
  afterwards. **Do not delete a real user — only attempt it and report what the app says.**
- **Send Credentials / Resend**: open them and report what they claim to do, then **cancel**.
  Do not send credentials to a real user.

### 6c. Other masters (only if budget allows)

Master is documented with nine entries: Company, Branch, Designation, Department, Users,
Priority, Complaint Type, Complaint Reason, Status. Item Master with nine: Category, Sub Category,
Brand, Size, Color, Quality, Unit, Tax, Item.

If present, test **Complaint Type** and **Priority** properly rather than all eighteen shallowly:

- Create `QA test type one`. Does it appear in the ticket form's dropdown?
- Negative: empty; spaces only; a duplicate; 500 characters; script text; emoji; padded spaces.
- Edit it and confirm the change shows on a ticket already using it.
- Delete it. Then try to delete a value **in use by a real ticket** — blocked, or does the ticket
  end up blank? Check that ticket.
- Does the app match the documented values? Priority: High, Medium, Low. Complaint Type: Software,
  Hardware. Status: Unassigned, Active, In Progress, Closed.

If these screens are not in the mobile app, say so and skip.

---

## Phase 7 — Notifications

- Open the notification panel. Are there All, Chat and Tickets tabs?
- Does the badge count match the number of unread notifications?
- Does each notification show a status, a name, a message, the ticket number and a date and time?
- Select a ticket notification — does it open that ticket? Is the notification then cleared?
- Select a chat notification — does it open the chat?
- Dismiss one with X. Does the badge drop by one? Does it return after a reload?
- Did raising your QA test ticket produce a notification with the correct ticket number?

---

## Phase 8 — The other two roles

Log out, re-enter the Tenant ID, and log in as each of the other two accounts in turn.

**Service Engineer (`vvk` / `Vi@123`)**
- Which menus, buttons and tickets does this role see?
- Can they see **other engineers'** tickets? They probably should not.
- Can they assign or reassign a ticket? Close one? Delete one? Reach the Users master or the
  Masters? Any admin-only action that works here is **Major**.
- Can they see the QA test ticket you assigned to Vishal?

**Customer (`sagar` / `Sagar@123`)**
- Can they see only their own tickets, or everyone's? Everyone's is **Major**.
- Can they raise a ticket? Can they change a status or assign an engineer?
- Can they reach the dashboard totals, the reports or the Users master?

**Also check:**
- After logging out, does the previous user's data flash on screen before the login page?
- Is the Tenant ID remembered, or asked again each time?
- Back button from every screen — sensible, or does it exit the app?
- Rotate on the dashboard, the ticket list and the Ticket Details window.
- Turn data off and open a screen — a readable offline message, or a frozen page?
- Any crash, freeze, blank screen or endless spinner — report it with steps.
- Any text overflow, overlap, cut-off label, misaligned icon or spelling mistake.

---

## Rules

- **Only change tickets you created yourself** (the "QA test" ones). This system holds real
  customer complaints — over 700 customers. Do not assign, close or reopen a real customer's
  ticket. If you must test an action on an existing ticket, do it on **at most one**, record its
  number under "Records changed" and do not repeat it.
- **Never delete a real ticket, customer, user or master record.** Delete only what you created.
  For the in-use delete checks, attempt it and report the app's response — do not confirm.
- **Never send a message, email, SMS or credentials to a real user or customer.** Open such a
  dialog, inspect it and cancel.
- **Never write a real password value into your report.**
- Do not change settings, roles or permissions, and do not change any real user's password.
- Do not complete an OTP login or a password reset.
- Name everything you create "QA test ...".
- Skip anything needing a real OTP, payment or external service and report it as
  "Not testable here".

## Final report

Write the report in **English** regardless of the device language.

1. **What the app contains** — the menus and screens you found, against the six documented ones.
2. **Records created or changed** — every ticket and user record you added, changed or deleted,
   with its number or name, so the team can clean up. Put this near the top.
3. **Calculation checks** — a table of every dashboard figure and report total against your own
   hand count, with the exact gap. Include All Tickets versus the ticket-list count specifically.
4. **Defects** — numbered `CM-01`, `CM-02`, … Each: screen, steps, expected, actual, severity
   (Major / Minor / Cosmetic). Put the real numbers and the exact on-screen message in.
5. **Role comparison** — a table of what Admin, Service Engineer and Customer could each do, and
   anything a role could do that it should not.
6. **Documentation mismatches** — anything the app does differently from what is described above,
   listed separately from defects.
7. **Coverage** — per phase, what you covered and what you could not, and why.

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
