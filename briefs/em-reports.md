# Mission: test the Reports module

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
- Budget: about 100 actions. Work through the steps in order; mark anything you do not
  reach as "Not reached".
- Write everything under `results/<persona>/`. Nothing else.

## The app: Event Management admin

Login is required; there is no sign-up. On the first screen enter:
- Username: era
- Password: era@1234
Then tap Login. If login fails, report it as a blocker with the exact error, then stop.

Reports are in the navigation drawer, not the bottom tab bar. The reports to test are:
**Daily Function Sheet**, **Hall Availability**, **Booking Register**, **Outstanding**
and **Report Guests**. Open the drawer and write down the full list of reports you
actually find, and say whether any of those five is missing or named differently.

A report is only correct if its numbers agree with the records they come from. So you
first create data you know the answer for, then check that every report tells you the
same answer.

Write down every figure exactly as shown, with its currency symbol, separators and
decimals, even when it looks right. A screenshot number must back every figure.

### Step 1 - baseline, before creating anything

Write down, exactly:
- Dashboard: confirmed bookings, contracted, collected, outstanding
- Payments tab: Total Received, Total Pending

Report whether collected + outstanding equals contracted. If not, say by how much.

### Step 2 - create data with a known answer

Create a booking named exactly "QA report test":
- Hall: pick any free hall and note its name
- Date: pick a date 3 or 4 days from today and note it exactly
- Time: note the start and end time
- Guests: enter a round number such as 50, and note it
- Events Total: 15000

The Events Total field is pre-filled with 0 and digits are appended to it, so READ THE
FIELD BACK and correct it until it reads exactly 15000. Report how many attempts it took.

Save, and write down the booking ID, the hall, the date, the time, the guest count and
the total.

Then record a payment of 5000 on it. Confirm the card shows 33% paid, 5,000 of 15,000,
10,000 due, and write those down.

This booking is now your reference: total 15000, paid 5000, due 10000.

### Step 3 - Daily Function Sheet

1. Open it and read what filters it offers (date, hall, anything else).
2. Set the date to the date of "QA report test" and run it.
   - Does your booking appear? With the right hall, time, guest count and amount?
   - Report every column it shows and whether any value is cut off.
3. Set the date to a day with no functions.
   - Report the empty state exactly as worded.
4. Set the hall filter to a hall your booking is NOT in, with the same date.
   - Your booking must not appear. Report what happens.
5. If there is an export or print button, note it but do not print.

### Step 4 - Hall Availability

1. Open it and read its filters.
2. Set the date and time of your booking.
   - Is your hall shown as booked or occupied for that slot?
   - Are the other halls shown as free?
3. Set a date with no bookings.
   - Are all halls free? Report the state.
4. Check the time handling: set a slot that only partly overlaps your booking.
   - Report whether the hall still shows as unavailable. An overlap of any length
     should make it unavailable.

### Step 5 - Booking Register

1. Open it and read its filters and columns.
2. Set a date range that includes your booking and run it.
   - Does "QA report test" appear with the right total, paid and due?
   - Does the register show a grand total row? If so, do the rows add up to it?
     Check the arithmetic yourself and report any mismatch with the exact numbers.
3. Set a date range with no bookings and report the empty state.
4. Set the From date LATER than the To date and run it.
   - Report whether it is rejected with a message, returns nothing, or silently swaps
     the dates. Any of the three is acceptable except a crash or a wrong result.
5. Compare the register's booking count with the dashboard's confirmed count for the
   same period. Report both numbers.

### Step 6 - Outstanding

This is the most important report in this session, because three screens show the same
quantity and they must agree.

1. Open Outstanding and read its filters and columns.
2. Find "QA report test". It must show 10,000 outstanding.
3. Write down the report's total outstanding.
4. Now write down, at the same moment:
   - the dashboard Outstanding
   - the Payments tab Total Pending
5. Report all three figures together. They are the same quantity, so any difference
   is a defect. State the difference in rupees.
6. Check whether a fully paid booking appears in the Outstanding report. It should not.
7. If any booking shows a NEGATIVE outstanding amount, report it with the booking ID -
   that is a known defect (a total was edited below the amount paid) and the report
   should not be including it as a positive or negative balance silently.

### Step 7 - Report Guests

1. Open it and read its filters and columns.
2. Run it for the date of your booking.
   - Does it show your guest count of 50 against the right booking and hall?
   - If it totals guests across bookings, check that total adds up.
3. Run it for a date with no bookings and report the empty state.

### Step 8 - common checks across all five reports

For each report, note:
- Does it remember or reset its filters when you leave and come back?
- Is any column cut off, or does the table need horizontal scrolling to be read?
- Are amounts formatted the same way as on the dashboard and the booking card?
  Report every different format you see.
- Is there a loading state, or does the screen look empty while it loads?
- Does the back arrow return to the previous screen, and does the system Back button
  behave the same way?

### Step 9 - verdict

Answer each in one line:
- Which of the five reports exist, and under what exact names?
- Did every report show "QA report test" correctly?
- Do the three outstanding figures agree?
- Did any report's rows fail to add up to its total?
- Which report was the hardest to read on this screen, and why?

## Rules for this app
- Work only on the booking named "QA report test".
- Never tap the delete icon.
- Never change settings, roles, permissions or tax rates.
- Do not print.

Write the report in English.
