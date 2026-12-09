# Mission: Take Away, Delivery, bill settlement and Printer Setting

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). You drive an Android emulator where the app is
already installed and open.

## Tools (only these)
- See the screen: `python3 scripts/android/screen.py results/<persona> <NN>` (NN = 01, 02...).
  Read the PNG it writes, then the element list (centres in real pixels).
- Tap: `adb shell input tap X Y` - Swipe/scroll: `adb shell input swipe X1 Y1 X2 Y2 400`
- Back: `adb shell input keyevent KEYCODE_BACK` - Type: `python3 scripts/android/type.py "text"`

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them
  in order. Never batch several actions before a screenshot: an earlier session typed
  into the wrong field twice by doing that.
- Never clear app data or reinstall.
- Budget: about 120 actions. Work through the parts in order and mark anything you do
  not reach as "Not reached".
- Write everything under `results/<persona>/`. Nothing else.

## The app: WayDine restaurant billing (com.restrohub.pos)

Login:
- Username: jha
- Password: Jha@123

A previous session covered login, the landing screen and one Dine In order. This session
covers what was left: **Take Away**, **Delivery**, **bill settlement and printing**, and
**Printer Setting**.

## How to test

Do not follow this list blindly. On every screen, FIRST take a screenshot and write down
what is actually there: every field, button, toggle and label. Then test what you see.

- If a field listed below does not exist on this build, say so and move on.
- If you find a field or option that is not listed below, test it anyway and write it up
  under "Extra findings". Your own judgement about what looks wrong is wanted.
- For every input, ask yourself what a tired cashier would type by mistake, and try that.

Write down every figure exactly as shown, with its currency symbol, separators and
decimals, even when it looks correct. A screenshot number must back every figure.

A message that does not appear, is cut off, does not name the field, or disappears
before it can be read, is a defect. So is an invalid value that is silently accepted,
silently changed, or silently ignored.

### Never do these
- Never delete a bill, table, item or customer.
- Never change tax rates or prices.
- Only create orders under the customer name "QA test".

---

## Part 1 - Take Away

1. Open Take Away. Write down every element on the screen before touching anything.
2. Add two items. Write down each item's name, unit price and the running total after
   each addition. Check that the total equals the sum of the lines.
3. Set the quantity of one item to 4 using the stepper, and of the other by typing.
   - Report whether the stepper and the typed value agree with what the cart shows.
     A previous session found the cart holding 3 while the stepper showed 1.
4. Negative checks, one at a time, each with its own screenshot:
   - quantity 0, then a negative quantity, then letters, then 9999
   - a decimal quantity such as 1.5
   Report exactly what each one does. Silent acceptance is a defect.
5. If there is a customer name or phone field, enter "QA test" and a 10-digit number.
   Then try a 5-digit number and 20 digits, and report what each does.
6. If there is a packing or container charge, enter a value and check the total rises by
   exactly that amount. Then try a negative value and letters.
7. If there is a discount field, enter a normal value and check the maths. Then enter 150
   and a negative value and report what happens. A previous session saw 150 become 100
   silently, taking the payable to zero.
8. Save or generate the bill. Write down the bill number and every line of the bill:
   subtotal, tax, discount, charges, round-off and payable.
   - Check the tax against the subtotal and report the percentage you derive.
   - Report any amount on the bill that has no label explaining it. A previous session
     found 180 become 189 with no tax line anywhere.
9. Press the system Back button from the Take Away screen mid-order and report what
   happens to the order.

## Part 2 - Delivery

1. Open Delivery and write down every element before touching anything.
2. Try to proceed with NO customer details at all. Report whether it is blocked and
   whether the missing fields are named.
3. Enter a name and address. Try these phone numbers one at a time and report each:
   a 10-digit number, a 5-digit number, 20 digits, and letters.
4. If there is an address search or saved-address option, use it and report what happens.
5. Add two items and check the running total as in Part 1.
6. If there is a delivery charge field, enter a value and check that the payable rises by
   exactly that amount. Report whether tax is applied to the delivery charge.
7. Save or generate the bill and write down the bill number and every line.
8. Report whether a delivery order blocks a table, which it should not.

## Part 3 - Bill settlement and printing

This is the part a previous session could not finish, because the only button on the
settlement screen was "Submit & Print Bill".

1. Open one of the bills you created and reach the settlement or payment screen.
2. Write down every payment mode offered. A previous session saw modes named
   "no money" and "TEST" in the list - report whether they are still there.
3. Select a payment mode and enter the full amount. Report whether the pending amount
   counts down as you type.
4. Try entering MORE than the bill amount. Report whether it is refused.
5. Try entering LESS than the bill amount and submitting. Report exactly what happens:
   is it refused, or is a short payment accepted?
6. Now tap **Submit & Print Bill**.
   - There is no printer attached to this emulator, so the print will fail. That is
     expected and is not itself the defect.
   - What matters is what the app does: report the exact error message, how long it
     takes, whether the app freezes or crashes, and whether a way to cancel is offered.
7. **The key question:** after the failed print, go back and check the bill.
   - Was the bill settled anyway, or is it still unpaid?
   - Does it appear in the bill history with the right status?
   - Can you settle it again, or is it now stuck?
   Report this clearly. In a real restaurant the printer is often offline, so a bill that
   cannot be settled without a working printer is a serious problem.
8. If a "Save without print", "Submit only" or similar option exists anywhere, use it and
   report that it works.

## Part 4 - Printer Setting

1. Open Printer Setting and write down every setting and its current value, exactly.
2. Report whether the screen explains what each setting does.
3. Find the field for a network or LAN printer address. Enter this IP:

   **192.168.29.208**

   Then look for a connect, save, test or scan option and use it.
4. Report, precisely:
   - Does the app accept the IP in that format, and does it validate it?
   - What happens when it tries to connect: a spinner, an error, a timeout, nothing?
   - How long does it wait before giving up?
   - Is the error message clear about what failed, or is it generic?
   - Does the app stay usable while it tries, or does it freeze?
5. Now test the validation with bad input, one at a time:
   - `999.999.999.999`
   - `192.168.29` (incomplete)
   - `abcd`
   - an empty field, then save
   Report whether each is rejected with a message, or silently accepted.
6. If there is a port field, check its default and try a non-numeric value.
7. If there is a "test print" or "scan for printers" option, use it and report what it
   does with no printer present.
8. Leave the setting as you found it where you can. Note anything you had to change.

Note for the report: this emulator is on a cloud network and cannot reach a printer on a
local network, so a successful print is not possible here. Say so plainly rather than
reporting the absence of a print as a bug. What you ARE testing is how the app behaves
when the printer cannot be reached, which is a real situation in a restaurant.

## Final report

Write the report in English.

In `results/<persona>/report.md`:
- A five-line summary with the device and what you covered.
- A table of the bills you created, with their amounts and their final status.
- A clear answer to the settlement question in Part 3 step 7.
- A clear account of the Printer Setting behaviour from Part 4.
- Issues, most severe first. For each: screenshot numbers, steps to reproduce, actual
  result, expected result, severity (blocker / major / minor / cosmetic).
- A section headed "Extra findings" for anything you tested that this brief did not list.
- Device-specific layout problems, shorter.
- The persona's opinion in their own words, with a score out of 10.

Then `results/<persona>/findings.json`:
`{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Take Away", "screens": ["12","13"]}]}`
