# Mission: retest known defects on a new build

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). You drive an Android emulator where the app is
already installed and open.

## Tools (only these)
- See the screen: `python3 scripts/android/screen.py results/<persona> <NN>` (NN = 01, 02...).
  Read the PNG it writes, then the element list (centres in real pixels).
- Tap: `adb shell input tap X Y` - Swipe/scroll: `adb shell input swipe X1 Y1 X2 Y2 400`
- Back: `adb shell input keyevent KEYCODE_BACK` - Type: `python3 scripts/android/type.py "text"`

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- Never clear app data or reinstall.
- Budget: about 110 actions. Work through the defects in the order below. If the budget
  runs out, mark every remaining one "Not reached" rather than guessing.
- Spend at most 5 actions on a defect that is clearly fixed. Spend more only where the
  result is unclear or the defect is still present.
- Write everything under `results/<persona>/`. Nothing else.

## The app: Event Management admin

Login is required; there is no sign-up. On the first screen enter:
- Username: era
- Password: era@1234
Then tap Login. If login fails, report it as a blocker with the exact error, then stop.

This is a RETEST, not exploration. Each defect below was found on an earlier build.
Your job is to say, for each one, whether it still happens on this build.

## How to report

Write the report in English. Start `results/<persona>/report.md` with this table,
one row per defect, in the same order as below:

| Bug | Verdict | What you saw | Screens |
|---|---|---|---|
| BUG-45 | Still present | Total set to 3000 under 5000 paid; card said Fully paid | 12, 13 |

Verdict is exactly one of: **Fixed**, **Still present**, **Partly fixed**,
**Could not test**, **Not reached**.

- "Fixed" means you ran the steps and the expected behaviour happened.
- "Partly fixed" means the worst part is gone but something is still wrong - say what.
- "Could not test" means the screen, option or data was not available - say why.

Under the table, write a short paragraph for every defect that is **Still present** or
**Partly fixed**: the steps you took, exactly what happened, the exact figures, and the
screen numbers. For defects that are Fixed, the table row is enough.

Add an "Extra findings" heading at the end for anything new you notice on the way,
especially a new defect introduced by a fix.

Then write `results/<persona>/findings.json`:
`{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "...", "screens": ["05"]}]}`

---

# DEFECTS TO RETEST

## P1 - money data

**BUG-45 - A booking total can be lowered below the amount already paid**
1. Create a booking named "QA retest A" with an Events Total of 20000.
2. Record a payment of 5000 on it. Confirm it shows 25% paid, 5000 paid, 15000 due.
3. Open the booking in edit mode and change Events Total to 3000. Save.
Fixed means: the edit is rejected with a clear message, or the booking moves into an
explicit over-payment or refund state.
Still present means: it saves silently, the card says "Fully paid" or "100%", the history
shows a negative Balance Due, and the payment icon is greyed out.
Report the exact figures on the card, the history and the dashboard either way.

**BUG-01 - Events Total multiplies the typed amount by 10**
1. On the Review step of a new booking, tap the Events Total field (pre-filled with 0).
2. Type 5000. Read the field back without correcting it.
Fixed means: the field reads 5000 because the 0 was cleared or selected on focus.
Still present means: it reads 50000. Report how many attempts it took to get 5000.

**BUG-50 - Events Total field loses the first tap and the cursor sits before the value**
While doing BUG-01, note whether the first tap on the field takes focus when the field is
under the keyboard, whether typed text is lost, and whether Backspace clears the value.

## P2 - figures that disagree

**BUG-47 and BUG-32 - Dashboard and Payments tab disagree**
1. Read the dashboard: total bookings, estimated revenue, received, pending.
2. Open the Payments tab and read Total Received and Total Pending.
Fixed means: the two screens show the same received and the same pending, received is
not larger than the estimate, and received + pending equals the estimate.
Report all five figures exactly, whatever the verdict.

**BUG-49 - Payments tab shows a stale value until its refresh icon is tapped**
1. Record a payment of 1000 on "QA retest A".
2. Open the Payments tab and read Total Received before tapping refresh, then after.
Fixed means: the figure is already correct on first open.

**BUG-46 - Screens disagree while a booking is over-paid**
Only if BUG-45 is still present. Compare the card, the history and the dashboard for that
booking and report all three.

**BUG-31 - Reports are unreachable for an Admin user**
1. Tap the Reports tab.
2. Open the navigation drawer and look for a Reports entry.
Fixed means: a report list opens, or a clear message with a way back is shown.
Still present means: a blank page reading "You do not have permission to view Daily
Function Sheet." with no header and no back path.

## P3 - flow and validation

**BUG-48 - Booking search does not match booking numbers**
1. Note the booking ID of "QA retest A", for example BK-0071.
2. Search the booking list for that full ID, then for just the digits.
Fixed means: the booking is found by its number as well as by guest name.

**BUG-02 - Next does nothing because the validation error is below the fold**
1. Open Booking create. Fill Guest Name and Contact No. Leave Address empty.
2. Close the keyboard and tap Next.
Fixed means: the form scrolls to the first invalid field, or a toast names it.
Still present means: nothing moves and no message is visible without scrolling.

**BUG-03 - Events Total is required but unmarked, and the keyboard hides it**
1. Reach Review Booking with Events Total left at 0 and tap Save Booking.
2. Then tap the Events Total field and watch what the keyboard covers.
Fixed means: a required marker on the label, the error inline under the field, and the
field scrolled above the keyboard.

**BUG-33 - No invoice or receipt screen**
1. On a booking card, tap the first icon in the row of action icons.
Fixed means: an invoice or receipt opens. Still present means: it opens "Booking Expenses".
If an invoice does open, read every number on it and check the arithmetic.

## P4 - smaller items, only if budget remains

**BUG-04** - On Review Booking, type a value into Events Total, close the keyboard and
press the system Back once. Fixed means: a discard prompt, or the value is preserved.

**BUG-18** - Save a booking and read the success toast. Fixed means: it reads
"Booking created successfully." with no stray 0.

**BUG-17** - Read a booking card and the dashboard recent list. Fixed means: the hall name
appears once, not "ORCHID HALL · ORCHID HALL".

**BUG-11** - In Contact No., type 20 digits. Fixed means: the field stops at 10.

**BUG-54** - Open the Bookings list from the bottom tab and press the system Back button.
Fixed means: it returns to the dashboard instead of exiting the app.

**BUG-52** - Open Receive Payment and read the booking ID in the header. Fixed means: it
shows the full ID such as BK-0071, matching the list and the history.

**BUG-53** - On Receive Payment, tap Save with no remarks. Fixed means: the requirement is
shown before saving and the error has its own line, not shared with the character counter.

**BUG-15** - The device theme is dark. Fixed means: the app follows it instead of rendering
every screen in a light cream theme.

**BUG-14** - Open the Calendar, select a date in December, then move to January.
Fixed means: the Selected Date label clears or follows the view.

**BUG-12** - On a booking card, look at the row of action icons. Fixed means: the delete
icon is separated from the payment icon, and tapping delete asks for confirmation.
Do not confirm the delete. Cancel it.

## Rules for this app
- Work only on bookings named "QA retest A".
- Never confirm a delete.
- Never change settings, roles, permissions or tax rates.

This emulator has no printer. If a step needs printing, write "not testable here".
