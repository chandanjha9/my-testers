# Mission: test the WayDine billing app, with the Reports section as the priority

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
- Budget: about 120 actions. The Reports section is the point of this session, so do NOT
  spend more than about 45 actions on steps 1 to 5. Leave at least 60 for Reports.
- A blocked step is a finding, not the end. Write it down and move on.
- Write everything under `results/<persona>/`. Nothing else.

## The app: WayDine restaurant billing

Login:
- Username: jha
- Password: Jha@123

There is no sign-up; do not report its absence as a bug.
If login fails, report it as a blocker with the exact error text, then stop.

After login the app shows **recent bill history**, and offers **Dine In**, **Take Away**,
**Delivery**, **Report** and **Printer Setting**.

Write down every figure exactly as shown, with its currency symbol, separators and
decimals, even when it looks correct. A screenshot number must back every figure.

Test both the happy path and the wrong path. When you enter something invalid, the app
must say what is wrong, in a message that is fully visible and that names the field.
Silence, a cut-off message, or a message that disappears before it can be read are all
defects worth reporting.

### Never do these
- Never delete a bill, table, item, customer or any saved record.
- Never change Printer Setting values, tax rates or prices. Read that screen only.
- Only create orders under the customer name "QA test".
- Do not print. The emulator has no printer, so write "not testable here" instead.

---

## Step 1 - Login, positive and negative

Run these in order, reporting what each one shows:

1. Blank username and blank password, tap Login.
2. Valid username, wrong password.
3. A username that does not exist.
4. Correct username in the wrong case, correct password.
5. Correct password in the wrong case (`jha@123`).
6. The correct credentials.

For each: is the message visible, does it name the problem, and does it stay long enough
to read? Report the exact wording. Also check the show/hide password icon if there is one.

## Step 2 - The landing screen and recent bill history

1. Read the landing screen. List every button, tab and section you can see.
2. Read the recent bill history: how many bills, and what columns does each row show?
3. Write down the three most recent bills exactly: bill number, date, amount, status.
   You will check these against the reports later.
4. Tap one bill row. Does it open the bill? Report what opens and whether the amounts
   there match the row.
5. Press the system Back button from the landing screen. Report what happens.

## Step 3 - Dine In, with arithmetic

Keep this tight. One order, enough to check the maths.

1. Open Dine In. Report how tables are shown (free, occupied, by area).
2. Open a free table and note the table name.
3. Add two items. Write down each item's name and unit price BEFORE changing anything.
4. Set the quantity of the first item to 3.
   - Check: line total must equal unit price x 3. Report both numbers.
   - Check: the order total must equal the sum of the line totals. Report it.
5. Negative checks on quantity, one at a time, reporting each result:
   - set quantity to 0
   - set quantity to a negative number
   - type letters into the quantity field
   - set a very large quantity such as 9999
6. Remove one line. Does the total drop by exactly that line total?
7. Save the KOT. Does a confirmation appear immediately on the same screen?
   Does the table now show as occupied, with the right amount?
8. Open the bill. Write down every line: items, sub total, discount, GST or tax,
   service charge, round-off and the grand total.
   - Check the tax yourself against the sub total and report the percentage you derive.
   - Check that sub total + tax - discount equals the grand total. Report any mismatch
     with exact numbers.
9. Try a discount larger than 100 per cent, and a negative discount. Report both results.
10. Save the bill under the customer name "QA test" and write down the bill number.

## Step 4 - Take Away

1. Create a takeaway order with the customer name "QA test" and two items.
2. Check the running total after each change.
3. If there is a packing charge field, enter a value and check the total rises by exactly
   that amount. Then try a negative value and letters, and report both.
4. Bill it and write down the bill number and the grand total.
5. Check whether a token number is shown on screen.

## Step 5 - Delivery

1. Start a delivery order with the customer name "QA test".
2. Try to bill it WITHOUT entering an address. Report whether it is blocked and whether
   the missing field is named.
3. Enter a name, a 10-digit number and an address. Also try a 5-digit number and
   20 digits, and report what each does.
4. Add one item, enter a delivery charge if the field exists, and check the total.
5. Bill it and write down the bill number and the grand total.

By now you should have three bills with known amounts. Write them down together in one
list: bill number, type (dine-in, takeaway, delivery), date and grand total. This list is
what every report must agree with.

## Step 6 - REPORTS: this is the main task

Open the Report section. First, write down the complete list of reports it offers, with
their exact names, and the filters each one provides.

Then, for EVERY report in the list, do all of the following and report the results:

**a. Does it open at all?**
Report any report that shows an error, a blank page, or a permission message.

**b. Does it contain the bills you just created?**
Run it for today and look for the three bills from steps 3, 4 and 5. Report each one as
found or missing, with its amount as the report shows it. A bill shown with a different
amount from the one you recorded is a defect: report both figures.

**c. Does the arithmetic hold?**
If the report shows a total, grand total, or any summary row:
- Add the rows yourself and compare with the total shown.
- Report the exact figures and the difference if they disagree.
If it splits amounts (cash and card, tax and net, item-wise), check that the parts add
back to the whole, and report any gap.

**d. Do the filters work?**
For each filter the report offers:
- A date range that includes today: your bills must appear.
- A date range in the past with no business: report the empty state exactly as worded.
- A From date LATER than the To date: report whether it is rejected, returns nothing, or
  silently swaps the dates. A crash or a wrong result is a defect.
- A single day, today: does it match the day's bills?
- Any other filter (payment mode, bill type, table, item, user): set it to a value your
  bills match, then to one they do not, and report both results.
- Clear the filters and run again. Does the report reset properly?

**e. Does it agree with the other reports?**
The same day's sales appear in more than one report. Compare the day's total across
every report that shows it, and across the recent bill history on the landing screen.
Write all the figures side by side in your report. Any difference is a defect, and the
exact numbers matter more than the description.

**f. Can it be read?**
Is any column cut off? Does the table need horizontal scrolling? Are amounts formatted
the same way in every report and on the landing screen? Report every different format
you see, such as a missing symbol, missing separators or a different number of decimals.

**g. Export**
If a report offers an export or download, tap it and report what happens. Do not print.

## Step 7 - Printer Setting

Read-only. Open it, list every setting and its current value, and leave without changing
anything. Report whether the screen explains what each setting does, and whether a test
print option exists.

## Step 8 - verdict

Answer each in one line:
- Which reports exist, by exact name?
- Did every report contain the three bills you created?
- Did any report's rows fail to add up to its total? Which, and by how much?
- Did any two reports disagree on the same day's total? Which, and by how much?
- Which filter did not work as expected?
- What is the single most serious defect you found?

## Final report

Write the report in English.

In `results/<persona>/report.md`:
- A five-line summary with the device and what you covered.
- A table of the bills you created, with their amounts.
- Issues, most severe first. For each: screenshot numbers, steps to reproduce, actual
  result, expected result, severity (blocker / major / minor / cosmetic).
- A separate section headed "Reports" holding the figure-by-figure comparison from
  step 6e, as a table.
- Device-specific layout problems, shorter.
- The persona's opinion in their own words, with a score out of 10.

Then `results/<persona>/findings.json`:
`{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Report", "screens": ["12","13"]}]}`
