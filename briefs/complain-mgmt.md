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
## Mission — Complaint Management app (Android), round 2

Round 1 mapped the app and found 14 defects. **This round goes deep on the workflow.** Carry two
tickets all the way from creation to Closed, check the dashboard after every single step, and
cover the modules round 1 could not reach.

Budget: about 150 actions. Phases 1 and 2 are the core — finish them before anything else.

---

## Accounts and tenant

The Tenant ID is a field **on the login screen itself** (not a separate screen), and it is asked
again at every login:

```
wAYINFOTECH
```

| Role | Username | Password |
|---|---|---|
| Admin | `vms` | `vms@123` |
| Service Engineer | `vvk` | `Vi@123` |
| Customer | `sagar` | `Sagar@123` |

**Do not change any account's password.** The Profile screen has a Reset Password option — open
it, inspect its fields and validation, then cancel. These are the only three accounts; changing
one locks everybody out.

---

## What the app actually looks like

Round 1 found these screens. Use the real names:

- **Login** — Username, Password, Tenant fields, Sign in button.
- **Dashboard** — cards for All Tickets, Active, In Progress, Closed, Unassigned, each with a
  percentage. A bell icon with a red dot. An avatar. A floating **New Ticket** button.
- **Ticket lists** — tabs for All / Active / In Progress / Closed / Unassigned, with a search box.
- **Add New Ticket** — Name/Company (customer), Complaint Type (Software / Hardware / Others),
  Machine, Complaint Reason, Item, Description, and **Upload Images / Documents** with camera and
  voice recording.
- **Ticket Details** — the editing form with Assign To, Priority, Status, Description, Remark and
  an **Update Ticket** button. Two buttons at the bottom: **Ticket Details** (opens a read-only
  popup) and **Attachments**.
- **My Profile** — Reset Password, Logout.
- Engineers also get an **Assign to me** button on unassigned tickets.

There is no Reports, Master, Item Master or Admin Panel in the mobile app. Do not look for them.

---

## Phase 1 — Two complete ticket lifecycles (the main job)

Create **two** tickets and carry each one all the way to Closed by a different route.
Record the ticket number of each.

### Before you start

Write down all five dashboard cards: All Tickets, Active, In Progress, Closed, Unassigned, with
their percentages. **After every single step below, come back and read them again.** A count that
does not move, or moves by the wrong amount, is the defect you are hunting.

### Ticket A — the admin route

As **Admin (`vms`)**:

1. **New Ticket.** Customer "Sagar jatav", Complaint Type **Software**, fill Machine, Complaint
   Reason, Item and a Description containing "QA test A". Submit.
   - Check: does it get a ticket number? Is the status **Unassigned**?
   - Dashboard: All Tickets +1 and Unassigned +1. Report the before and after numbers.
2. **Assign it.** Open the ticket, set Assign To = Vishal **and** Status = Active, Update Ticket.
   - Dashboard: Unassigned −1, Active +1.
   - Reopen the ticket: did Assign To actually stick?
3. **Set a Priority** — choose High. Update. Reopen and confirm it held. Then open the
   **Ticket Details** popup and check it shows High there too.
4. **Move to In Progress.** Update.
   - Dashboard: Active −1, In Progress +1.
5. **Close it.** Closing needs a **closing remark and at least one attachment** — see Phase 2 for
   how to attach. Add both and close.
   - Dashboard: In Progress −1, Closed +1.
   - Can the closed ticket still be edited or reopened? Try.
6. Open the ticket one last time and read every field. Does everything you entered survive?

### Ticket B — the engineer route

As **Admin**, create a second ticket, "QA test B", Complaint Type **Hardware** this time, and
leave it unassigned. Then log out, enter the tenant again, and log in as **Engineer (`vvk`)**.

1. Find the ticket under Unassigned.
2. Use **Assign to me**. What happens — does it become Active, or stay Unassigned? Does it appear
   under the engineer's own tickets? Check the engineer's dashboard counts before and after.
3. Move it to **In Progress**, then **Closed**, with a remark and attachment.
   - Read the engineer's dashboard counts at every step.
4. Log back in as Admin. Does the Admin dashboard show the same ticket in the same state? Do the
   Admin's counts agree with what the engineer did?

### Workflow edge cases

With either ticket, or a third if you need one:

- **Skip a step**: go straight from Unassigned to In Progress, and from Active to Closed. Allowed?
- **Go backwards**: In Progress back to Active, and Closed back to Active. Allowed? Should it be?
- **Reassign**: change Assign To from Vishal to someone else on a ticket already in progress. Does
  the first engineer lose it? Does any count change?
- **Double tap Update Ticket** — one change or two history entries?
- **Press Back** after Update without saving again — is the change still there?
- Close a ticket with a remark but **no attachment** — what message appears?
- Close with an attachment but **no remark** — what message appears?

---

## Phase 2 — Attachments and media (untested module)

Round 1 never opened this. Closing a ticket depends on it, so test it properly.

On **Add New Ticket** and on the **Attachments** button of an existing ticket:

- **Upload Images / Documents** — attach an image. Does it upload? Does it appear afterwards?
- Attach a **document** (PDF or text) if the picker allows it.
- **Camera** — open it. On an emulator it may not work; if so, say "Not testable here" and move on.
- **Voice recording** — start one, stop it, and see whether it attaches and plays back.
- Attach **two or more** files to one ticket. Is there a limit? Is it stated?
- Can an attachment be **removed** after adding it?
- Open the Attachments view on a ticket that has none — proper empty state, or a blank screen?
- After closing Ticket A, open its attachments again — is the closing attachment still there?
- Does the customer (`sagar`) see the attachments on their own ticket?

If the file picker cannot be driven by your tooling, say so plainly and note which steps that
blocked — but try the gallery and the document picker before giving up, since closing a ticket
cannot be tested at all without one.

---

## Phase 3 — Ticket list and search (barely tested)

- Open each tab: **All, Active, In Progress, Closed, Unassigned**. Count the rows in each and check
  the five add up to All, and match the dashboard cards.
- **Search** by ticket number, by customer name, by item, and by a word from a description.
  Round 1 only tried customer name and `%`.
- Search for something that does not exist — proper empty state?
- Search with one character, with spaces only, with `'`.
- Does search work inside each tab, or only on All?
- After searching, switch tabs — does the search text persist or clear?
- **CM-07 retest**: does the ticket card show the customer's name, or the creator's? Round 1 found
  it showed `vms` instead of "Sagar jatav".
- Status colour on each card — does it match the status word?
- Scroll to the very bottom of the All tab. Do more tickets load? Does the count change?

---

## Phase 4 — Profile and notifications

**My Profile**
- What does it show? Does the name, role, phone and email match the account?
- Open **Reset Password**: what fields does it have? Submit it empty. Enter two passwords that do
  not match. Enter a 1-character password — is there any strength rule? **Then cancel without
  saving.**
- **Logout**: does it confirm first? After logout, does the previous user's data flash on screen?
- Is the Tenant field pre-filled after a logout, or blank again?

**Notifications (CM-02 retest)**
- Tap the bell. Round 1 found nothing opened. Does it open now?
- If it opens: are there All / Chat / Tickets tabs? Does the badge match the unread count? Does
  tapping a notification open the right ticket and clear itself?
- Did creating and assigning your two tickets generate any notification at all?

---

## Phase 5 — Role permissions (retest and extend)

Check each of the three roles against this table and report what is actually true:

| Action | Admin | Engineer | Customer |
|---|---|---|---|
| See all tickets | expected yes | expected own + unassigned | expected own only |
| Create a ticket | yes | ? | a button is shown — **does it work?** |
| Assign to another person | yes | should be no | should be no |
| Set Status = Unassigned | yes | **should be no — CM-05** | no |
| Set Priority | yes | ? | no |
| Close a ticket | yes | ? | should be no |
| See the creator's phone and email | — | ? | **CM-13 — should they?** |

- **CM-05 retest**: as the engineer, try setting Status = Unassigned on an assigned ticket.
- **Customer**: tap the New Ticket button as `sagar`. Does it work, or error?
- **CM-04 retest**: read the customer's dashboard. Round 1 showed "1 Total" with every status at 0
  and no Unassigned row. With two more tickets in the system, what does it show now? Do the
  statuses add up to the total?
- Can the customer see Ticket A and Ticket B, which are not theirs?

---

## Known defects — confirm, do not re-describe

These were found in round 1. For each, write one line: **code — Fixed / Still present / Not tested**.
Do not spend budget writing them up again.

CM-01 assignment lost when Status stays Unassigned · CM-02 bell does nothing · CM-03 login with the
registered mobile number fails · CM-04 customer dashboard does not add up · CM-05 engineer can
unassign · CM-06 Reports/Masters/Users missing · CM-07 card shows creator not customer ·
CM-08 Priority "Medium" in the popup but blank in the form · CM-09 Update accepted with Assign To
empty · CM-10 required-field errors stay after the field is filled · CM-11 dark theme ignored ·
CM-12 ticket time does not match device time · CM-13 customer sees the admin's phone and email ·
CM-14 wording oddities · L-01 "Ticket De..." and "Attachme..." truncated · L-02 "Upload Images /
..." truncated · L-03 keyboard hides the Tenant field · L-04 long description cut at 4 lines with
no cue

**New defects start at CM-15.**

---

## Rules

- Work only on the tickets you create this session. Do not assign, close or reopen anyone else's.
- Do not delete any ticket, user or record.
- **Do not change any account's password** — open Reset Password, inspect it, cancel.
- Do not send any message, email or credentials to a real user.
- Name everything you create "QA test ...".
- Note: the customer record carries a real email and phone, so closing or assigning may send real
  notifications. Keep to the two tickets and do not repeat status changes needlessly.

## Final report

Write the report in **English** regardless of the device language.

1. **Workflow results** — a step-by-step table for Ticket A and Ticket B: each step, the five
   dashboard counts before and after, and whether the change was correct. This is the headline.
2. **Records created** — both ticket numbers and the state each was left in.
3. **Known defects** — one line per code above: Fixed / Still present / Not tested.
4. **New defects** — from `CM-15`, with screen, steps, expected, actual, severity.
5. **Role table** — the table from Phase 5, filled in with what actually happened.
6. **Coverage** — per phase, what you covered and what you could not, and why.

Take a screenshot for every new defect and for each dashboard reading in the workflow tables.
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
