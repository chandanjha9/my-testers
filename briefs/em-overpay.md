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
- Budget: about 70 actions, then write the report. Use it: stop earlier only if the app
  crashes twice, or after 4 different attempts on the same blocked step.
- Write everything under `results/<persona>/`. Nothing else.

## What to check (adapt to your app)
1. First launch and onboarding until the main screen.
2. The persona's goal (personas.json, `goal`).
3. Layout on THIS device: cut text, buttons hidden by the keyboard, notch or home bar,
   large text sizes, dark mode contrast.
4. Error and empty states: no network answer, empty lists, wrong input.
5. Accessibility: when `screen.py` ends with an `accessibility check` line (controls with no
   name, touch targets under 48 dp / 44 pt), look at those controls on the screenshot. Report
   each kind once, with the screens where you saw it: minor, unless it stops a task.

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

## This app: Event Management admin - reproduce the over-payment bug

Login is required; there is no sign-up. On the first screen enter:
- Username: era
- Password: era@1234
Then tap Login.

Your only job this session is to reproduce one suspected defect: the app accepts
a payment larger than the amount due and leaves a negative balance. A previous
session saw it, but a manual tester could not. Work slowly and write down the
EXACT numbers shown on every screen at every step, even when they look right.

### Step 1 - create a fresh booking with a known total

Create a new booking named exactly "QA overpay test".
Fill every required field. Use the smallest valid values you can.

When you reach the Events Total field:
- The field is pre-filled with "0". Clear it completely first.
- Then enter 10000.
- Before saving, read the field back and write down exactly what it shows.
  If it shows 100000 instead of 10000, clear it and try again until it reads
  10000. Report how many attempts this took.
- Also write down the "Total Estimate" shown on the Review step.

Save the booking. Write down the booking ID.

### Step 2 - verify what was actually stored

Before paying anything, check the SAME total on three screens and write down
each one separately:
a) the booking card in the Bookings list
b) the booking opened in edit mode
c) the Receive Payment screen header

If these three disagree, that is the finding - report it with all three numbers.

### Step 3 - record a part payment

On "QA overpay test", open Receive Payment and record 4000. Save.
Write down the success message exactly.

Then read and write down, each separately:
a) the booking card: percent paid, amount paid, amount due
b) the Receive Payment header: paid and due
c) the Payment Transactions / history screen: paid and due

Then close the app completely and reopen it, log in again, and read the same
three numbers again. Report whether they changed after the restart. This tells
us whether the stale figure is only on screen or is stored wrongly.

### Step 4 - attempt the over-payment

The real amount due should now be 6000.

4a. Enter 7000 (more than the real due, less than the original total) and save.
    Report exactly what happens: accepted, or rejected with which message?
4b. If 4a was accepted, open the history and write down the new Paid and
    Balance Due. Report whether Balance Due is negative.
4c. If 4a was rejected, enter 11000 (more than the total) and report what happens.
4d. Finally, enter 6000 (exactly the real due) and report whether it is accepted
    and what the balance becomes.

After each attempt, write down the full paid and due figures from the history.

### Step 5 - state the verdict plainly

In the report, answer these in one line each:
- Was the booking total stored as 10000? If not, what was it?
- Did the card and payment header update after the 4000 payment?
- Did a restart fix the figures?
- Was an over-payment accepted? With which amount, and what was the final balance?
- Which screen, if any, showed a figure that did not match the others?

If the over-payment is NOT reproducible, say so clearly and list what differed
from the earlier session. A failure to reproduce is a valid and useful result.

Rules:
- Work only on bookings named "QA overpay test".
- Never tap the delete icon.
- Never change settings, roles or permissions.

This emulator has no printer. If a flow needs printing, write
"not testable here" instead of reporting a bug.

