# Mission: the Reports section in depth

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). You drive an Android emulator where the app is
already installed and open.

## Tools (only these)
- See the screen: `python3 scripts/android/screen.py results/<persona> <NN>` (NN = 01, 02...).
  Read the PNG it writes, then the element list (centres in real pixels).
- Tap: `adb shell input tap X Y` - Swipe/scroll: `adb shell input swipe X1 Y1 X2 Y2 400`
- Back: `adb shell input keyevent KEYCODE_BACK` - Type: `python3 scripts/android/type.py "text"`

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Never batch
  actions before a screenshot.
- Never clear app data or reinstall.
- Budget: about 120 actions. **Do not create any order in this session.** Existing bills
  are your data. Every action goes to the Reports section.
- Write everything under `results/<persona>/`. Nothing else.

## The app: WayDine restaurant billing (com.restrohub.pos)

Login:
- Username: jha
- Password: Jha@123

Then go straight to **Report**. The reports seen on an earlier build were
**Sales Report**, **Item Report** and **Bill Wise Report**. Check the list yourself and
report any report that has been added, removed or renamed.

## What this session is about

An earlier session found three things it could not pin down. Your job is to settle them
with exact numbers.

1. **Totals changed as rows loaded.** Sales Report for today showed "20 of 21 records"
   with 44 items and Rs 7.6K; after scrolling to "21 of 21" the same cards read 45 items
   and Rs 7.7K. Confirm whether the summary is computed only from the rows loaded so far.
2. **Two reports disagreed on the same range.** Over 09/11-09/12, Item Report and Sales
   Report gave different quantities for every item (Special Veg Pizza 211 vs 208,
   Paneer Makhani 65 vs 64, Mixed Veg 63 vs 62, Regular Pizza 39 vs 35, Buttermilk Chaas
   21 vs 18) and different counts (96 items vs 91 records).
3. **Rows were never added up.** Nobody has checked whether a report's rows sum to the
   total it displays.

Write down every figure exactly as shown, with its currency symbol, separators and
decimals. A screenshot number must back every figure. Where a card rounds to K or L,
say so, and get the precise figure from the rows if you can.

## How to test

On each report, FIRST take a screenshot and write down what is actually there: every
column heading, every filter, every button. Then test what you see. If a filter listed
below does not exist, say so. If you find one that is not listed, test it and write it
up under "Extra findings".

---

## Part 1 - Does the total depend on how much is loaded?

Do this first, on Sales Report, because it decides how much the other figures can be
trusted.

1. Open Sales Report and set the range to today.
2. Without scrolling, write down: the record counter (for example "20 of 21"), the item
   count on the summary card, and every amount on the summary cards.
3. Scroll to the bottom so every row is loaded. Write down the counter and the same
   summary figures again.
4. Report both sets side by side and state plainly whether they changed.
5. If they changed, scroll back to the top and report whether the figures stay at the
   higher value or fall back.
6. Repeat the same check on Item Report and Bill Wise Report. Report each.

## Part 2 - Do the rows add up to the total?

This has never been checked. Pick a range small enough to count by hand.

1. On Sales Report, set the range to a single day with a small number of records - today
   if it is small, otherwise any day with roughly 5 to 15 rows.
2. Scroll to the bottom so every row is loaded.
3. Write down every row: item name, quantity and amount.
4. Add the quantities yourself and compare with the item count on the summary card.
5. Add the amounts yourself and compare with the sales total on the summary card.
6. Report your sum, the app's total, and the difference, as exact numbers.
7. Do the same on Item Report for the same day.
8. Do the same on Bill Wise Report: add the bill amounts and compare with its total.

If a report has no summary total, say so.

## Part 3 - Why do two reports disagree?

1. Choose a range of 2 or 3 days and use exactly the same range on Sales Report and
   Item Report.
2. For five items, write down the quantity each report gives, side by side.
3. Report the differences as exact numbers.
4. Then try to find the reason. Look for anything that could explain it:
   - Does one report include cancelled bills and the other not? Look for a status column
     or a cancelled bill in Bill Wise Report.
   - Does one include unsettled bills and the other not?
   - Does one count add-ons, combos or free items separately?
   - Do the date boundaries differ: does one include the whole last day and the other
     stop at midnight?
   Test the boundary one directly: run both reports for a single day, then for that day
   plus the next, and see which report's figures move.
5. Report what you found, and say plainly if you could not establish the cause.

## Part 4 - Every filter on every report

For each report, work through every filter it offers. Report each result.

**Date filters**
- A range that includes today.
- A single day, today.
- A past range with no business: report the empty state exactly as worded.
- **From date LATER than To date**: report whether it is rejected with a message,
  returns nothing, silently swaps the dates, or crashes.
- The same date in both From and To.
- A future range.
- A very wide range, such as a whole year: does it load, time out, or hang?

**Other filters** (Sales Report had Category, Item and Service; Bill Wise had a Show
panel that was never opened)
- Set each filter to a value that matches existing data, and report the result.
- Set it to a value that matches nothing, and report the empty state.
- Combine two filters at once and check the result is the intersection, not the union.
- Open the Bill Wise "Show" panel and report everything in it, then test each option.

**Clear and Reset**
- Set several filters, then use Clear or Reset.
- Report whether every filter returns to its default and whether the data reloads.
- Leave the report and come back: are the filters remembered or reset? Either is
  acceptable, but report which, because it surprises users.

## Part 5 - Reading and exporting

1. For each report, report every column that is cut off at the right edge. An earlier
   session found Sales "Price" off-screen, Item "Sales Amount" truncated and Bill Wise
   "Bill Amount" showing only "B...". Scroll horizontally and confirm whether the amounts
   are reachable at all, and whether any hint tells the user to scroll.
2. Compare number formats across the three reports and the landing screen. An earlier
   session found five date formats and several money formats. List every distinct format
   you see, with where it appears.
3. Check the summary cards for anything impossible. An earlier session saw Net Amount
   Rs 1.2L above Total Sales Rs 1.1L. Report any figure that cannot be right, with the
   numbers.
4. Look for an export, download or share option on each report. If one exists, use it and
   report what happens. Do not print.
5. On each report, press the system Back button and report where it goes.

## Final report

Write the report in English.

In `results/<persona>/report.md`:
- A five-line summary with the device and what you covered.
- **A table answering Part 1**: for each report, the summary figures before and after
  loading all rows.
- **A table answering Part 2**: for each report, your own sum, the app's total, and the
  difference.
- **A table answering Part 3**: the five items, both reports' quantities, and the
  difference, plus what you concluded about the cause.
- **A table for Part 4**: each filter, what you set, and what happened.
- Issues, most severe first. For each: screenshot numbers, steps to reproduce, actual
  result, expected result, severity (blocker / major / minor / cosmetic).
- A section headed "Extra findings".
- The persona's opinion in their own words, with a score out of 10.

Then `results/<persona>/findings.json`:
`{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Sales Report", "screens": ["12","13"]}]}`
