# Mission: run a written test suite against the app

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). You drive a real phone (Android emulator or iOS
Simulator, see PLATFORM) where the app is already installed and open, or, with
PLATFORM=web, a phone's browser where the site is already open.
This session is NOT free exploration. You are given numbered test cases and you
execute them in order.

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
- Never clear app data or reinstall.
- A blocked step is a finding, not the end of the test. Write it down, mark that case Fail or
  Blocked, and move on to the next case. Do not spend more than 4 attempts on one case.
- Budget: about 120 actions. Work through the cases in order and stop when the budget runs out.
  Mark every case you did not reach as "Not reached".
- Write everything under `results/<persona>/`. Nothing else.

## The site under test: WayDine (restaurant billing, web)

Open the site and sign in:
- Username: Super
- Password: Saloni@123

The site was built for desktop and is not mobile-responsive, so it renders zoomed out in a
phone browser. That is known. Do not fill the report with layout complaints. Report layout
only where it actually blocks a test case.

Menu map, to find your way: Dashboard; Admin Panel (Master, User Management); Transaction
(Master, Report); Accounting; Inventory; Running Tables; Delivery; Take Away.

### Never do these
- Never settle, pay, close or print a bill on a booking that is not yours.
- Never delete a table, item, order, customer, user or any saved record.
- Never change settings, tax rates, prices, roles or permissions.
- Only create orders and customers under the name "QA test".
- Skip any case that needs a real OTP, a real printer, a card machine, a real phone camera,
  or a live Swiggy / Zomato order. Mark it "Not testable here" and say why.

## How to report

Write the report in English.

In `results/<persona>/report.md`, start with a results table, one row per case you attempted:

| TC ID | Result | What actually happened | Screens |
|---|---|---|---|
| TC-LOG-01 | Pass | Dashboard opened | 03, 04 |
| TC-LOG-04 | Fail | No validation message; the page reloaded | 07 |

Result is one of: Pass, Fail, Blocked, Not testable here, Not reached.
Only "Pass" means the expected result happened exactly.

Under the table, write up every Fail and Blocked case in full: TC ID, steps you took,
actual result, expected result, severity (blocker / major / minor / cosmetic), screen numbers.
Add any bug you notice that no case covers, under a heading "Extra findings".

Then write `results/<persona>/findings.json`:
`{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Login", "screens": ["05","06"]}]}`

---

# TEST CASES

## Login & Session

TC-LOG-01 | Sign in with valid username and password
  Steps: enter Super / Saloni@123, click Log In
  Expect: signed in, Dashboard opens

TC-LOG-02 | Sign in with a wrong password
  Steps: valid username, wrong password, Log In
  Expect: rejected with a clear message that stays visible long enough to read

TC-LOG-03 | Sign in with a username that does not exist
  Steps: nosuchuser / Test@123, Log In
  Expect: rejected with a generic message that does not reveal whether the username exists

TC-LOG-04 | Sign in with both fields blank
  Steps: leave both empty, Log In
  Expect: validation messages naming both fields; no server call

TC-LOG-05 | Sign in with only the password blank
  Steps: Super / (blank), Log In
  Expect: validation message for Password only

TC-LOG-06 | Password is case-sensitive
  Steps: Super / saloni@123, Log In
  Expect: rejected

TC-LOG-07 | Show / hide password eye icon
  Steps: type a password, click the eye, click it again
  Expect: text revealed then masked; the icon has an accessible name

TC-LOG-08 | Remember Me keeps the username
  Steps: tick Remember Me, sign in, sign out, reopen the login page
  Expect: username pre-filled, password never pre-filled

TC-LOG-09 | Login with OTP - valid OTP
  Expect: NOT TESTABLE HERE (needs a real OTP). Mark and skip.

TC-LOG-10 | Login with a wrong OTP
  Steps: request an OTP, enter 000000, submit
  Expect: rejected with an invalid-OTP message. If no OTP can be requested, mark Not testable.

TC-LOG-11 | Resend OTP
  Expect: NOT TESTABLE HERE. Mark and skip.

TC-LOG-12 | Expired OTP is rejected
  Expect: NOT TESTABLE HERE. Mark and skip.

TC-LOG-13 | Store selection appears for a multi-outlet user
  Steps: sign in as Super and watch for the Select Your Store window
  Expect: if the user has several stores the window appears and lists only those stores

TC-LOG-14 | Single-store user skips store selection
  Steps: sign in and see whether a store window appears
  Expect: no window for a single-store user; the store shows in the top bar

TC-LOG-15 | Selected store shows in the top bar
  Steps: after sign-in read the top bar
  Expect: the chosen store name is shown

TC-LOG-16 | Session expiry after long inactivity
  Expect: NOT TESTABLE HERE within the budget. Mark and skip.

TC-LOG-17 | Same user signs in on a second device
  Expect: NOT TESTABLE HERE (one browser only). Mark and skip.

TC-LOG-18 | Blocked user cannot sign in
  Expect: NOT TESTABLE HERE (you may not change users). Mark and skip.

TC-LOG-19 | Script or SQL text in the username field
  Steps: enter ' OR 1=1 -- as the username, any password, submit
  Expect: rejected or safely escaped; no script runs, no database error text is shown

TC-LOG-20 | Username and password field length limits
  Steps: 1 character in each and submit; then 256 characters in each and submit
  Expect: handled without a crash; a documented maximum is enforced

TC-LOG-21 | Sign out from the user menu
  Steps: open the user menu, sign out, press browser Back
  Expect: signed out and Back does not restore the session

TC-LOG-22 | A role sees only its permitted menus
  Steps: read the menu bar as Super
  Expect: record the full menu list for later comparison with a limited role

## Dashboard

TC-DSH-01 | Dashboard opens with stat cards and charts
  Steps: open Dashboard, read every section
  Expect: all sections load without an error

TC-DSH-02 | Stat card period selector changes the figures
  Steps: set the period to 1 Day, note the figures, change to 1 Month
  Expect: figures change; Past value shows the previous period of the same length

TC-DSH-03 | Only settled bills count towards revenue and orders
  Steps: note Total Revenue and Total Orders; check against an unpaid bill
  Expect: unpaid bills are excluded; this is intended behaviour, not a defect

TC-DSH-04 | Chart period is independent of the stat card period
  Steps: set the stat card period to 1 Day and the chart period to 1 Year
  Expect: each control affects only its own section

TC-DSH-05 | Payment Methods split matches the day's collections
  Steps: compare the pie with Daily Sales Report for the same period
  Expect: percentages and amounts match

TC-DSH-06 | Order Types split matches the orders taken
  Steps: read Order Types for today
  Expect: counts match the bills taken today

TC-DSH-07 | Cancellation Analysis counts agree with the cancelled records
  Steps: compare Cancellation Analysis with the cancelled rows in Bill Order Report
  Expect: cancelled total equals cancelled KOTs plus cancelled bills; report every figure that disagrees

TC-DSH-08 | Table Map matches the Running Table screen
  Steps: compare the Table Map with Running Tables
  Expect: the same tables show as free or running on both

TC-DSH-09 | Top Selling Items reflects the items sold
  Steps: read Top Selling Items for today
  Expect: items and quantities are plausible, highest first

TC-DSH-10 | Dashboard for a period with no data
  Steps: choose a period with no business
  Expect: zeros and an empty state, no error, no stale figures

TC-DSH-11 | Figures are scoped to the signed-in store
  Steps: read the store in the top bar and the figures
  Expect: figures belong to that store only

TC-DSH-12 | Currency and number formatting is consistent
  Steps: read every amount on the Dashboard and compare with Daily Sales Report
  Expect: the same symbol, separators and decimals throughout

## Dine-in: taking the order

TC-DIN-01 | Running Table screen shows tables by location with a status legend
  Expect: grouped by location; blue free, green running, red payment pending

TC-DIN-02 | Opening a free table opens the order screen
  Expect: Dine In selected and Table No filled in automatically

TC-DIN-03 | Add an item from a menu group tile
  Expect: added with code, name, size, qty 1, price and line total

TC-DIN-04 | Add an item using Search Menu
  Expect: matching items listed and the chosen one is added

TC-DIN-05 | Search Menu with no matching item
  Steps: type zzzzz
  Expect: a clear "no items found" state; the grid is unchanged

TC-DIN-06 | Add an item by scanning a barcode
  Steps: type a valid barcode in the Barcode box, Enter
  Expect: the matching item is added. If barcode is off, mark Not applicable.

TC-DIN-07 | Invalid barcode is rejected
  Steps: type 123456 in the Barcode box, Enter
  Expect: a clear message, and no blank row left behind that blocks adding items

TC-DIN-08 | Barcode box hidden when the setting is off
  Expect: the box is absent or disabled when BarCode Exist is unticked

TC-DIN-09 | Size selection for an item with sizes
  Steps: click a sized item, read each size card, choose Large
  Expect: a price per size is shown and the chosen size and price are used

TC-DIN-10 | Price differs by service type
  Steps: note the item price on dine-in, then add the same item on Take Away
  Expect: each order uses its own service price

TC-DIN-11 | Combo item asks for its variable items
  Expect: components recorded and the combo price used, not the sum of parts

TC-DIN-12 | Add-ons add to Add-On Amount
  Steps: add an item with add-ons, select two
  Expect: Add-On Amount equals the add-on prices and the total rises by exactly that

TC-DIN-13 | Changing quantity recalculates the line and the order total
  Steps: change Qty from 1 to 3
  Expect: line total = price x 3 and the order total updates at once

TC-DIN-14 | Quantity of zero is rejected with a correct message
  Steps: set Qty to 0
  Expect: rejected; the message is fully visible and accurate; totals do not go stale

TC-DIN-15 | Negative quantity is rejected with a message
  Steps: set Qty to -5
  Expect: rejected with a visible message, not silently

TC-DIN-16 | Letters in the quantity field
  Steps: type abc in Qty
  Expect: ignored or rejected; the previous valid quantity and totals stay correct

TC-DIN-17 | Very large quantity
  Steps: set Qty to 9999
  Expect: totals calculated correctly, or a documented maximum is enforced

TC-DIN-18 | Decimal quantity
  Steps: set Qty to 0.5
  Expect: accepted where the unit allows it, rejected where it does not; line total matches

TC-DIN-19 | Remove a line before the KOT is sent
  Expect: the line disappears and the total drops by exactly that line total

TC-DIN-20 | Add customer details with F2
  Steps: F2, enter QA test / 9876543210, save
  Expect: details saved against the order

TC-DIN-21 | Find a regular customer by mobile number
  Steps: F2, type a registered mobile number
  Expect: the saved customer fills in automatically

TC-DIN-22 | Invalid contact number is rejected
  Steps: enter 12345, then 20 digits, then letters
  Expect: each rejected with a visible message; a 10-digit limit is enforced

TC-DIN-23 | Add a customer note with F3
  Steps: F3, type "No onions", Save Note
  Expect: the note is saved and appears on the KOT and the bill

## Dine-in: KOT

TC-DIN-24 | Save KoT creates a KOT without printing
  Expect: a KOT number is created, a success message shows immediately on the same screen,
  and the table card turns Running with a timer

TC-DIN-25 | Running table card shows the order amount
  Expect: the card shows name, running timer and the current order amount

TC-DIN-26 | KoT & Print sends the KOT to the kitchen printer
  Expect: NOT TESTABLE HERE (no printer). Check that the click is accepted and no error appears.

TC-DIN-27 | Bar items print on the other KOT printer
  Expect: NOT TESTABLE HERE. Mark and skip.

TC-DIN-28 | Print KoT reprints the last KOT
  Expect: no new KOT number is created

TC-DIN-29 | Second KOT on the same table
  Steps: reopen the table, add two items, Save KoT
  Expect: a new KOT number with only the new items; the table total covers both

TC-DIN-30 | All KOTs of a table come onto one bill
  Expect: one bill lists the items of both KOTs with one running total

TC-DIN-31 | Reduce a quantity already sent to the kitchen
  Expect: a revised KOT shows the new quantity and the bill total follows

## Dine-in: discounts, tax and the bill

TC-DIN-32 | Food discount applies only to food items
  Steps: order one food and one bar item, enter 10 in Food Disc.
  Expect: only the food line is discounted; tax recalculates on the discounted food value

TC-DIN-33 | Bar discount applies only to bar items
  Steps: enter 10 in Bar Disc.
  Expect: only the bar line is discounted; VAT recalculates

TC-DIN-34 | Other discount applies to the whole bill
  Steps: enter 5 in Other Disc.
  Expect: the whole bill is discounted and all taxes recalculate

TC-DIN-35 | Discount above 100 per cent is rejected
  Steps: enter 150, then -10, in Other Disc.
  Expect: both rejected; the total never goes negative or above the gross

TC-DIN-36 | Discount fields clear between orders
  Steps: enter a discount on one table, save the bill, then open a different free table
  Expect: the new order starts with discount, service charge, packing and delivery all at zero

TC-DIN-37 | Service charge percentage is applied
  Steps: enter 5 in Ser. Chrg
  Expect: calculated on the correct base and shown as its own line

TC-DIN-38 | GST exclusive calculation and rounding
  Steps: add an item priced 165 at 5 per cent GST and read the totals
  Expect: 165 x 1.05 = 173.25, and the rounding of a .x5 value is the same on every bill.
  Then try 189 x 1.05 = 198.45 and compare how it rounds. Report any inconsistency with exact numbers.

TC-DIN-39 | GST inclusive calculation
  Steps: with inclusive pricing, add an item priced 105 at 5 per cent
  Expect: taxable value 100, GST 5, total stays 105

TC-DIN-40 | GST splits into CGST and SGST on the bill
  Expect: one GST total on screen, split into equal halves on the bill, halves add back

TC-DIN-41 | Save Bill generates a bill number
  Expect: a bill number appears and the table moves to payment pending

TC-DIN-42 | Printed bill carries all required details
  Expect: Bill No, date and time, token, table, customer, items with size, qty, price and total,
  Total Qty, Sub Total, SGST, CGST, Payable Amount and the Scan To Pay QR

TC-DIN-43 | Print Bill reprints a saved bill
  Expect: the same bill number, no new number

TC-DIN-44 | Save Bill with an empty order
  Expect: refused with a clear message; no bill number is consumed

TC-DIN-45 | Double click on Save Bill does not create two bills
  Steps: click Save Bill twice quickly
  Expect: only one bill; the button is disabled while saving

TC-DIN-46 | Round-off on the printed bill
  Steps: compare a 173.25 screen total with the printed total
  Expect: printed total rounded to the rupee with the round-off listed; the stored total keeps paise

TC-DIN-47 | Non-taxable item is excluded from tax
  Expect: the non-taxable value shows separately with no tax on it

TC-DIN-48 | A cancelled bill keeps its number and it is never reused
  Expect: the cancelled bill keeps its number; the next bill takes the following one

TC-DIN-49 | The table stays running until the payment is saved
  Expect: payment pending with the bill amount, not free

TC-DIN-50 | Browser Back in the middle of an order
  Steps: add items, press Back, reopen the table
  Expect: a warning or the draft preserved; items must not vanish silently

## Takeaway

TC-TKA-01 | Create a takeaway order and bill it
  Expect: billed in one step without a table

TC-TKA-02 | Takeaway uses the Take Away service price
  Expect: the Take Away price, not the Dine In price

TC-TKA-03 | Customer name and number are optional
  Expect: the bill is created without them

TC-TKA-04 | Packing amount is added to the bill
  Steps: enter 20 in Packing Amt
  Expect: payable rises by exactly 20, shown as its own line

TC-TKA-05 | Invalid packing amount is rejected
  Steps: enter -50, then letters
  Expect: both rejected with a visible message

TC-TKA-06 | Packing amount is taxed as configured
  Steps: read GST Amount before and after entering packing
  Expect: the configured rule is applied consistently

TC-TKA-07 | Token number prints when tokens are enabled
  Expect: NOT TESTABLE HERE (no printer). Check the on-screen token if one is shown.

TC-TKA-08 | No token when tokens are disabled
  Expect: Not testable here unless shown on screen

TC-TKA-09 | Pending amount counts down as payment is entered
  Steps: on a 500 bill enter 200 against Cash
  Expect: pending shows 300 at once

TC-TKA-10 | Split payment across two modes
  Steps: 200 Cash and 300 UPI on a 500 bill
  Expect: pending reaches zero and both modes are recorded

TC-TKA-11 | Entering more than the bill amount
  Steps: enter 600 against a 500 bill
  Expect: warned and refused

TC-TKA-12 | Submitting with a pending amount still showing
  Steps: enter 400 against a 500 bill and submit
  Expect: record exactly what happens; the shortfall must be visible, not hidden

TC-TKA-13 | Cancel Order on a takeaway
  Expect: the order is cleared, or marked cancelled if already billed

TC-TKA-14 | Takeaway does not occupy a table
  Expect: no table changes status

## Delivery

TC-DLV-01 | Create a delivery order
  Steps: F2, fill QA test / 9876543210 / an address, add items, bill
  Expect: the order carries the address

TC-DLV-02 | Name, contact and address are mandatory for delivery
  Steps: try to bill with no address
  Expect: blocked, with the missing fields named

TC-DLV-03 | Pick a saved address with Search address
  Expect: address, locality and email fill in automatically

TC-DLV-04 | Delivery amount is added to the bill
  Steps: enter 40 in Delivery Amount
  Expect: payable rises by exactly 40, shown as its own line

TC-DLV-05 | Delivery and packing amounts together
  Steps: 40 delivery and 20 packing
  Expect: each added once; total = items + tax + 60

TC-DLV-06 | Delivery and packing are added without GST
  Steps: read GST Amount before and after adding delivery
  Expect: GST does not change

TC-DLV-07 | Invalid email in the address window
  Steps: enter abcxyz.com
  Expect: rejected with a visible message

TC-DLV-08 | Record a cash-on-delivery payment
  Expect: saved, bill marked paid, appears in the day's collections

TC-DLV-09 | Record a prepaid delivery payment
  Expect: paid at billing time and shown under that pay mode

TC-DLV-10 | Delivery order uses the Delivery service price
  Expect: the Delivery price is used

TC-DLV-11 | Cancel a delivery order
  Expect: marked cancelled and listed in Cancellation Analysis

TC-DLV-12 | Delivery order does not occupy a table
  Expect: no table changes status

## Payments and wallet

TC-PAY-01 | Settle a bill fully in one pay mode
  Expect: pending zero, table free, bill in the day's reports

TC-PAY-02 | Split a bill across three pay modes
  Steps: 500 Cash, 300 UPI, 200 Card on a 1000 bill
  Expect: pending zero and each mode recorded separately

TC-PAY-03 | Card payment captures bank name and reference
  Expect: stored and shown in Daily Sales Report

TC-PAY-04 | Payment larger than the bill is refused
  Steps: enter 600 against a 500 bill
  Expect: refused; no negative balance is created

TC-PAY-05 | Short payment behaviour
  Steps: enter 400 against a 500 bill and submit
  Expect: record what happens; the bill must not be marked fully paid and the shortfall must show

TC-PAY-06 | Zero, negative and non-numeric payment amounts
  Steps: 0, then -100, then letters
  Expect: each rejected with a visible message; no payment record created

TC-PAY-07 | Payment amount with paise
  Steps: enter 173.25 on a 173.25 bill
  Expect: accepted and stored exactly; the round-off difference is explained, not lost

TC-PAY-08 | Correcting a wrongly entered payment
  Steps: reopen the payment, correct the amounts, submit
  Expect: the new entry replaces the old one; totals are not doubled

TC-PAY-09 | Table becomes free after full payment
  Expect: the table shows as vacant

TC-PAY-10 | Pay modes come from Paymode Master
  Expect: the payment window lists the active modes only

TC-PAY-11 | Recharge a customer wallet
  Steps: Customer Wallet Transaction, Recharge 1000 by UPI
  Expect: balance rises by exactly 1000 with a transaction number

TC-PAY-12 | Pay a bill from the wallet
  Steps: wallet 1000, bill 400, pay by Wallet
  Expect: 400 deducted, balance 600, deduction listed in Customer Wallet Register

TC-PAY-13 | Wallet balance shorter than the bill
  Steps: wallet 200, bill 500, pay 200 Wallet and 300 Cash
  Expect: pending zero and the wallet balance becomes zero

TC-PAY-14 | Wallet deduction larger than the balance is refused
  Steps: enter 500 against a 200 balance
  Expect: refused; the balance never goes negative

TC-PAY-15 | Refund money from the wallet
  Expect: balance falls by exactly that amount and the refund is listed

TC-PAY-16 | Refund larger than the wallet balance
  Expect: refused with a visible message

TC-PAY-17 | Find a wallet customer by each supported key
  Steps: search by name, customer ID, mobile and Membership Card No
  Expect: the same customer and the correct Available Amount each time

TC-PAY-18 | Zero and negative recharge amounts
  Expect: both rejected; no transaction created

TC-PAY-19 | Customer Wallet Register lists every movement
  Expect: recharge, refund and deduction all listed, running balance matches the wallet

TC-PAY-20 | WhatsApp confirmation on recharge
  Expect: NOT TESTABLE HERE. Mark and skip.

## Order and bill changes

TC-CHG-01 | Add items to a running table
  Expect: added, a new KOT created, the table total rises

TC-CHG-02 | Remove an item that was already sent to the kitchen
  Expect: a revised KOT and the bill total drops by that line

TC-CHG-03 | Move selected items to another table
  Steps: move 1 of 3 items to a free table
  Expect: only that quantity moves; both totals correct; nothing duplicated or lost

TC-CHG-04 | Transfer the whole party to another table
  Steps: Table Transfer, pick a running and a vacant table, enter remarks, transfer
  Expect: the order and all KOTs move; the source becomes free; the target shows the same total

TC-CHG-05 | Transfer remarks length limit
  Steps: 200 characters, then 201
  Expect: 200 accepted, 201 blocked or truncated with a visible message

TC-CHG-06 | Transfer to an occupied table
  Expect: only vacant tables are offered, or the transfer is refused clearly

TC-CHG-07 | Merge two tables onto one bill
  Steps: select both, enter the Reason for Merge, save
  Expect: one bill with all items and the sum of both totals

TC-CHG-08 | Merge without a reason
  Expect: blocked, with the reason field flagged

TC-CHG-09 | Un-merge separates the tables again
  Expect: each table returns to its own items and total

TC-CHG-10 | Merge history is retained
  Expect: both merge and un-merge listed with tables, reason, user and time

TC-CHG-11 | Edit a paid bill inside the bill edit time
  Expect: updated, totals and payment recalculated, change recorded in the activity log

TC-CHG-12 | Edit a paid bill after the edit time has passed
  Expect: "this bill can no longer be edited" and nothing changes

TC-CHG-13 | Bill edit time boundary
  Expect: allowed just inside the configured minutes, refused just outside.
  If you cannot wait that long within the budget, mark Not reached.

TC-CHG-14 | Cancel a whole bill
  Expect: status Cancelled, number kept, excluded from sales, counted in Cancellation Analysis

TC-CHG-15 | Cashier role cannot cancel or edit a paid bill
  Expect: NOT TESTABLE HERE (you may not change roles or sign in as another user). Mark and skip.

TC-CHG-16 | Find, filter and export bills in Bill Order Report
  Steps: set From and To dates, search, filter a column, click Export to Excel
  Expect: only bills in the range and store are listed and the filter narrows correctly

TC-CHG-17 | Reprint a bill from the bill list
  Expect: the same bill and number

TC-CHG-18 | Activity log records cancels, edits, transfers and merges
  Steps: Admin Panel, Activity log, filter by date and entity
  Expect: each action listed with date, time, activity, entity, user and IP address
