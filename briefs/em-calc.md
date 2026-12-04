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
- Budget: about 80 actions, then write the report. Use it: stop earlier only if the app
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

## This app: Event Management admin - calculations and money integrity

Login is required; there is no sign-up. On the first screen enter:
- Username: era
- Password: era@1234
Then tap Login.

This session is about arithmetic. Every number you see is evidence: write it down
exactly as shown, including the currency symbol, separators and decimals, even
when it looks correct. A screenshot number must back every figure you report.

### Step 0 - dashboard baseline

Before touching anything, write down the dashboard figures exactly:
total bookings, estimated revenue, received, pending.
Check: does received + pending equal the estimate? Report the arithmetic.
If received is larger than the estimate, say so plainly - that is a defect.

### Step 1 - create a booking with a known total

Create a booking named exactly "QA calc test".
At the Events Total field: the field is pre-filled with "0" and typed digits are
appended to it. Enter the value, then READ THE FIELD BACK and correct it until
it reads exactly 20000. Report how many attempts it took.

Before saving, write down the Total Estimate on the Review step.
Save, and write down the booking ID.

### Step 2 - do the services affect the total?

Open the booking in edit mode. Add one or more services from the services list.
Write down each service's price if prices are shown.
Save, then report: did Total Estimate change, and does it equal
20000 plus the service prices, or did it stay at 20000?
State plainly whether services feed the total at all.

### Step 3 - dashboard delta after a payment

Write down the dashboard received figure. Then record a payment of 5000 on
"QA calc test". Return to the dashboard and write it down again.
Report the difference. It must be exactly 5000. If it is not, report both
figures and the difference.

Then check these three agree with each other:
a) the booking card: percent paid, paid, due
b) the Receive Payment header
c) the Payment Transactions / history screen
Expected: 25% paid, 5,000 paid, 15,000 due. Report any screen that disagrees.

### Step 4 - the key test: lower the total after a payment

5000 has been paid. Now open "QA calc test" in edit mode and change the
Events Total to 3000, which is LESS than the amount already paid. Save.

Report exactly:
- Was the edit allowed, or was it rejected? Quote any message.
- If saved: what do the card, the payment header and the history now show for
  total, paid, due and percent?
- Is the due amount negative?
- Does the card still say a percentage, and what percentage?
- What does the dashboard received and pending show now?

This is the most important step of the session. Spend actions here.

### Step 5 - raise the total back

Change the Events Total to 20000 again and save. Report whether paid and due
recover correctly, or stay wrong.

### Step 6 - rounding and decimals

On "QA calc test", open Receive Payment and try an amount with decimals, for
example 1500.50. Report whether decimals are accepted, rejected, or silently
rounded, and what the history then shows.
Also try an amount with a leading zero, such as 0500.

### Step 7 - existing bad data

Open the booking named "balance check" (BK-0061) in READ-ONLY. Do not edit it,
do not pay on it. Write down its total, paid, due and the percentage on its card.
Report whether the card label matches the numbers.

### Step 8 - verdict

Answer each in one line:
- Does received + pending equal the estimate on the dashboard?
- Did a 5000 payment move the dashboard received by exactly 5000?
- Do services feed the booking total?
- Can the total be lowered below the amount already paid? What happens?
- Does any screen disagree with any other on the same booking?

Rules:
- Work only on the booking named "QA calc test", except Step 7 which is read-only.
- Never tap the delete icon.
- Never change settings, roles, permissions or tax rates.

This emulator has no printer. If a flow needs printing, write
"not testable here" instead of reporting a bug.

