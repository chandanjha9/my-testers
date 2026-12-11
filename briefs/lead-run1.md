# Mission: test the Lead module of the Wayinfotech ERP

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). You drive a phone browser with the site already open.

## Tools (only these)
- See the screen: `python3 scripts/web/screen.py results/<persona> <NN>` (positions in CSS pixels).
  It also prints the address, how far the page is scrolled and what went wrong since the last one.
- `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe X1 Y1 X2 Y2 | long-press X Y | back | enter | reload`
- A drop-down list draws no picker here: the screen lists its `options`, pick one with
  `bash scripts/web/gesture.sh choose X Y "option"`.
- Type: `python3 scripts/web/type.py "text"` (tap the field first).
- A link to a blocked host is not loaded: the screen says where it would have gone.

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Never batch
  actions before a screenshot.
- Budget: about 110 actions. Work through the parts in order and mark anything you do
  not reach as "Not reached".
- Write everything under `results/<persona>/`. Nothing else.

## The site: Wayinfotech ERP, Lead module

Sign in at the address you are given:
- Username: Mukesh
- Password: Mukesh@#$2006

This is an internal desktop ERP opened in a phone browser, so it will render zoomed out.
That is known. Do NOT fill the report with layout complaints. Report layout only where it
actually blocks a task. Your job is to find functional and calculation defects.

**If the site does not load at all**, say so plainly with the exact error and stop. The
server may not be reachable from outside its own network; that is not an app defect.

The top menu holds Dashboard, Admin Pannel, Inventory, Accounting and **Lead**. Under
Lead: Lead Dashboard, Lead Status, Lead Source, Industry, Lead Mail Master, Subject,
Lead Allocation User, Lead, Quotation, Stock Balance Report, FollowUp Lead, Missed Lead.

This session covers **Lead Dashboard, Lead, FollowUp Lead, Missed Lead and Lead
Allocation User**. The masters and Quotation are a separate session.

### Never do these
- **Never send an email.** If any screen offers to send a mail to a lead, do not use it.
  A test mail to a real customer would be worse than any bug you could find.
- Never delete a lead, a user, a master record or anything else.
- Never edit or reallocate a lead that you did not create.
- Never change settings or permissions.
- Only create records whose name starts with **"QA test"**.

## How to test

On every screen, FIRST take a screenshot and write down what is actually there: every
column, filter, button and field. Then test what you see. If something listed below does
not exist, say so. If you find something not listed, test it and write it up under
"Extra findings".

For every input, ask what a tired salesperson would type by mistake, and try that. A
message that does not appear, is cut off, does not name the field, or vanishes before it
can be read, is a defect. So is an invalid value that is silently accepted, silently
changed or silently ignored.

---

## Part 1 - Login

Run these in order and report what each shows:

1. Blank username and password.
2. Valid username, wrong password.
3. A username that does not exist.
4. Username in the wrong case with the correct password.
5. The correct credentials.

Report the exact wording of each message, whether it names the field, and whether it
stays long enough to read. Note the store shown in the header after sign-in.

## Part 2 - Lead Dashboard

1. Open Lead Dashboard and write down every figure, chart and table exactly as shown.
2. The dashboard has a per-user table (columns of counts) and a pie chart of lead sources.
   - Write down every row of the table with all its numbers.
   - Add each column yourself and report whether any column total is shown and whether
     your sum matches it.
   - Read the pie chart legend and report whether its slices correspond to the counts.
3. If there is a date or period filter, change it and report whether every figure moves
   together, or whether some stay stale.
4. Report any figure that cannot be right: a count larger than its parent total, a
   negative number, or a percentage over 100.

## Part 3 - Lead: create

1. Open **Lead** and write down the list columns, the filters and the buttons.
2. Open the create form. Write down every field and which are marked required.
3. First, submit the form completely empty.
   - Report whether every required field is named, and whether the page scrolls to the
     first error or leaves it off-screen.
4. Now fill it properly, with the lead name **"QA test lead 1"**. Use a clearly fake
   contact: phone 9876543210 and email `qatest@example.com`.
   - Choose a Lead Status, Lead Source and Industry from their dropdowns. Report whether
     each dropdown is populated or empty.
5. Before saving, try these one at a time in the phone field and report each result:
   a 5-digit number, 20 digits, letters, and a number with spaces.
6. Try an invalid email such as `abc.com` and report what happens.
7. Save. Report the confirmation message and whether the new lead appears in the list
   with the right values.

## Part 4 - Lead: list, search, filter and edit

1. Search for "QA test lead 1" by name. Does it find it?
2. Search for something that matches nothing and report the empty state exactly.
3. Try each filter the list offers (status, source, date range, allocated user):
   - set it to a value your lead matches, then to one it does not, and report both.
   - set a From date later than a To date and report whether it is rejected, returns
     nothing, or silently swaps them.
   - clear or reset the filters and report whether the list reloads properly.
4. Check paging: how many rows per page, and does the count shown ("x of y") agree with
   the rows you can actually see? Scroll to load more rows if that is how it works, and
   report whether any summary figure changes as rows load.
5. Open "QA test lead 1" for editing. Change one field, save, and confirm the change
   shows in the list. Report whether a duplicate record was created.
6. Open it again and press the browser Back button mid-edit. Report whether a warning is
   shown or the typed data is lost silently.

## Part 5 - Lead Allocation User

1. Open Lead Allocation User and write down what the screen does.
2. Allocate **"QA test lead 1"** to a user. Report the confirmation.
3. Go back to the Lead list and confirm the allocated user now shows against that lead.
4. Report whether the Lead Dashboard's per-user counts changed by exactly one for that
   user. Write down the before and after figures.
5. Try to allocate with no user chosen and report what happens.
6. Do not reallocate any lead other than your own.

## Part 6 - FollowUp Lead

1. Open FollowUp Lead and write down the columns and filters.
2. Add a follow-up on "QA test lead 1": a future date, a note, and whatever else the form
   asks for. Report the confirmation.
3. Confirm it appears in the FollowUp list against the right lead.
4. Try to save a follow-up with a **past date** and report whether it is allowed.
5. Try to save one with an empty note or empty date and report what happens.
6. Report whether the lead's own record shows the follow-up.

## Part 7 - Missed Lead

1. Open Missed Lead and write down what defines a missed lead on this screen: is it
   explained anywhere, or must the user guess?
2. Write down the columns, the filters and how many records it holds.
3. Check whether "QA test lead 1" appears there, and whether it should.
4. Compare the Missed Lead count with anything on the Lead Dashboard that looks like the
   same figure. Report both numbers.
5. Test its date filter as in Part 4.

## Part 8 - verdict

Answer each in one line:
- Did the site load and sign in?
- Were all the dropdowns on the Lead form populated?
- Did the dashboard figures move correctly when you created and allocated a lead?
- Did any count disagree between two screens? Which, and by how much?
- Which filter did not work as expected?
- What is the single most serious defect you found?

## Final report

Write the report in English.

In `results/<persona>/report.md`:
- A five-line summary with the device and what you covered.
- A table of the records you created, with their key values.
- The dashboard figures before and after your lead, side by side.
- Issues, most severe first. For each: screenshot numbers, steps to reproduce, actual
  result, expected result, severity (blocker / major / minor / cosmetic).
- A section headed "Extra findings".
- Layout problems that actually blocked a task, shorter.
- The persona's opinion in their own words, with a score out of 10.

Then `results/<persona>/findings.json`:
`{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Lead", "screens": ["12","13"]}]}`
