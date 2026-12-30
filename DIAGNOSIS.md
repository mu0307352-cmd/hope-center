# DIAGNOSIS: problems found and how to fix them

Tracking notes for `public/index.html`. Update the **Status** column as each point is done.

**Rule: every point carries the date it was added** (the "Added" column, or an "Added:" line).
The first sections below were written on 27 and 28 Dec 2026 and first saved (committed) on 29 Dec 2026.

## What it is
*Added: 28 Dec 2026*

`DIAG` (line 54) is the list of diagnoses shown in the **Diagnosis** dropdown on the Clients form.
It is used in exactly **2 places**:

| Line | Use |
|---|---|
| 54 | `const DIAG=[...]` creates the list |
| 57 | `["diagnosis","Diagnosis","select",0,DIAG]` uses it in the Clients blueprint |

It is created **once** when the page loads and only **read** after that (each time the Add form opens).

## Problems found and how to fix them

| # | Problem | Why it matters | Fix | Status | Added |
|---|---|---|---|---|---|
| 1 | Name `DIAG` is unclear | Hard to understand without an explanation | Rename to `DIAGNOSES` (lines 54 and 57) | To do | 28 Dec 2026 |
| 2 | All 21 items are on one long line | Hard to read, easy to break with a missing comma | One item per line, comma after each except the last (`"Other"`) | To do | 28 Dec 2026 |
| 3 | List is hard-coded in the code | Only a developer can change it, and a deploy is needed | **DECIDED: move to the database**, managed by admin (see "Decision: diagnoses live in the database") | Planned | 28 Dec 2026 |
| 4 | `const` does not freeze the contents | Code could still change the list while the app runs (this app never does) | Optional: `Object.freeze(DIAGNOSES)`. Not needed now | Skip | 28 Dec 2026 |
| 5 | Old client records store the diagnosis as text | Renaming an item later leaves old records with the old name | Never rename or delete items. Add new ones, or hide old ones | Remember | 28 Dec 2026 |

## Performance (time complexity)
*Added: 28 Dec 2026*

- The list has 21 items and is read once per form open. Cost is negligible.
- Changing the formatting or the name does **not** change speed.
- Real slow spots in the app are elsewhere (see below), and only matter with thousands of records.

| Where | Issue |
|---|---|
| Line 88 `nextR` | Downloads **all fees** to find the next receipt number |
| Line 171 search | Converts every row to text on each keypress |
| Line 87 refresh | Compares whole collections as text every 60 seconds |
| First load | Downloads every collection at login (measured 4 to 7 seconds) |

## Decision: diagnoses live in the database
*Added: 28 Dec 2026*

**Decided by the project owner:** the diagnosis options must not be hard-coded. They belong in the database and are managed by the **admin** from the app.
The same approach can later cover other option lists (fee types, categories).

Plan (build this **after** the readable rewrite, as its own step):

1. New collection `settings` with one document per list.
2. A **Settings** screen, admin only.
3. Load the lists **once at login** and cache them (same as clients and fees).
4. Keep the lists in code as **default values** if the database is empty.
5. New rule in `firestore.rules`: all signed-in roles can read `settings`, only admin can write. This must be deployed to the live project, so test carefully.
6. Let admins **hide** items instead of renaming or deleting them, so old records stay valid.

Keep it a **separate step after** the readable rewrite, so a problem can be traced to one change.
Until it is built, the list in code (renamed `DIAGNOSES`, one item per line) stays as the default values.

## How to check each fix
*Updated: 29 Dec 2026*
1. Run the local copy: `firebase emulators:start --only hosting`, open http://localhost:5000
2. Open **Clients, then Add**. The Diagnosis dropdown must still list all 21 items.
3. If the page goes blank, undo the last edit (`Ctrl+Z`) to find which change broke it.
4. Do not run `firebase deploy`. Work on your own branch made from `main` (for example `diagnosis/print-issue`).
5. **Careful:** on a branch made from `main` the page talks to the **live database**, even on localhost. Only look and print-preview. Do not save or delete anything until the emulator setup (a fake database) is added to that branch.

## Open questions (need answers from the clinic)

### Q1. Appointments and attendance: one screen or two?
*Added: 28 Dec 2026*

**Status:** Open. No documentation exists, and the owner does not know how the clinic works day to day.

**How it works now:** one record is one session of a client (date, client, therapist) with a status:
`Scheduled`, `Attended`, `Absent`, `Cancelled`. So the booking and the attendance are the same row.
The dashboard attendance percentage is calculated from these rows (line 139).

**Facts found (backup of 2026-12-27):**
- `appointments` has **0 records**: the screen is not used yet.
- Only **staff** attendance is used (329 records). Client attendance is not recorded anywhere.
- Nothing to migrate, so changing the design now is cheap.

**Ask the reception staff:**
1. When a child comes, do you write down that they came? Where, and on what?
2. Do clients get a fixed time (for example Monday 4 pm), or do they just walk in?
3. Do you ever need to look back and see how often a child missed sessions?

**How to read the answers:**
| Answer | Decision |
|---|---|
| "We fix times in advance" | Keep the current design (one row is the plan and the result) |
| "They just walk in" | Build a simple daily attendance list instead |
| "We do not record it at all" | Leave the screen alone, or hide it until it is needed |

**Until answered:** do not change this screen. Keep it as it is during the readable rewrite.

**Tip:** sitting with a staff member for 15 minutes to watch a normal day will answer more than any document.

### Q2. Phone number rule (decide before adding the regex check)
*Added: 28 Dec 2026*

**Status:** Open.
- Which formats are allowed: mobile only (`03XXXXXXXXX`), also landlines, also `+92`?
- Should spaces and dashes be accepted and cleaned automatically?
- Facts: all 16 staff phones are 11 digits with no spaces. Clients have **no** phone numbers saved (0 of 128).
- Where the check goes: in the Save loop of `crud()` (about lines 188 to 194), once per field type `tel`.
- Later, also enforce the format in `firestore.rules`, because a browser check can be bypassed.

### Q3. Date and time: one field or two?
*Added: 28 Dec 2026*

**Status:** DECIDED by the owner: keep `date` and `time` **separate** for now. Revisit only if Q1 shows appointments need a combined field.

**How it works now:** Appointments has two separate fields: `date` (type `date`) and `time` (type `time`), saved as `"2026-12-28"` and `"16:00"`. Time is optional.

**Option:** one combined field of type `datetime-local`, saved as `"2026-12-28T16:00"`.

**Why separate is simpler for the current code:**
- "Appointments today" compares `a.date === today()` (line 139).
- Tables sort by `date`, and fees and the ledger group by month from `date` (`mk(r.date)`).
- With a combined value, each of these would need to cut the date out first (`when.slice(0,10)`).

| | Separate (now) | Combined |
|---|---|---|
| Easy "today" and monthly checks | Yes | Needs a small cut each time |
| One box for staff | No, two boxes | Yes |
| Time can be optional | Yes | No, needs both |
| Effort to change | None | Medium |

**Facts:** `appointments` has 0 records, so changing it costs nothing in old data. Staff attendance and fees use the same date pattern and would not change.

**Recommendation:** keep separate for now. Revisit after Q1.

## Incident INC-001: Reports print was not usable (month choice, serial numbers, order)
*Added: 29 Dec 2026*

| Field | Detail |
|---|---|
| ID | INC-001 |
| Detected | 29 Dec 2026, reported by the owner while testing Reports locally |
| Where | Reports screen, Print button (`reports()` and `printDoc()` in `public/index.html`) |
| Impact | The clinic could not print one month with its full details. The printout had only month totals, and the screen's "Details" eye buttons were printed too. Urdu client names could print broken |
| Root cause | Print copied the HTML table from the screen (`$(".wrap").innerHTML`), so it had no per-month details and no choice. The print page had no `<meta charset="utf-8">` |
| Fix | A pop-up asks **which month** (or all) and **which order** (oldest first or newest first). The printout is a numbered table (`#`, date, type, source, client, details, amount) with the month totals (income, expenses, net). Numbers restart at 1 for each month. Charset added |
| Code | `monthName`, `monthReportHtml`, `askPrintOptions`, the `#pr` button in `reports()`, and `printDoc` |
| Branch | `diagnosis/print-issue` (made from `main`) |
| Tested | 29 Dec 2026 on a test copy with a fake database: one month, all months, both orders, cancel, no buttons in the print. Owner tested it in Chrome on 29 Dec 2026: all fine |
| Status | Fixed and tested by the owner (29 Dec 2026). Resolved when deployed to live |
| Prevention | Print from the data, never from the screen's HTML. Test print-preview for every new printout |

Still weak in printing (not fixed): print starts after a fixed 700 ms so the logo may not be loaded yet;
the print window can be blocked as a popup; no A4 page size or margins; the contact numbers in the header are written in the code.
The charset fix also applies to receipts, fee history and progress reports. Serial numbers and ordering are only on this report.

## Incident INC-002: Print does not say how fees were counted
*Added: 29 Dec 2026*

| Field | Detail |
|---|---|
| ID | INC-002 |
| Detected | 29 Dec 2026, found while analysing the Reports print (INC-001) |
| Where | Reports print, `reports()` in `public/index.html` |
| Impact | The same December total changes when the "Fees counted by" setting changes (fee month, fee date, received date). A paper copy cannot show which setting was used, so two printouts can disagree and nobody knows why |
| Root cause | The setting (`BASIS`) is stored in the browser and used for the month grouping, but the printout never mentions it |
| Fix | A line at the top of the print: "Fees counted by: fee month" (or fee date, or received date) |
| Code | `topNotesHtml`, the `#pr` button in `reports()` |
| Branch | `diagnosis/print-issue` |
| Tested | 29 Dec 2026 on a test copy with a fake database (one fee entered twice, one pending fee, two months): works. Owner tested it in Chrome on 29 Dec 2026: all fine |
| Status | Fixed and tested by the owner (29 Dec 2026). Resolved when deployed to live |
| Prevention | Each print states what it counts and when it was printed |

## Incident INC-003: Print has no printed date
*Added: 29 Dec 2026*

| Field | Detail |
|---|---|
| ID | INC-003 |
| Detected | 29 Dec 2026, found while analysing the Reports print (INC-001) |
| Where | Reports print, `reports()` in `public/index.html` |
| Impact | An old and a new printout look the same, so nobody can tell which one is current |
| Root cause | The print page only has the report title and the clinic header |
| Fix | "Printed on <date and time>" at the top of the print |
| Code | `topNotesHtml` |
| Branch | `diagnosis/print-issue` |
| Tested | 29 Dec 2026 on a test copy with a fake database (one fee entered twice, one pending fee, two months): works. Owner tested it in Chrome on 29 Dec 2026: all fine |
| Status | Fixed and tested by the owner (29 Dec 2026). Resolved when deployed to live |
| Prevention | Each print states what it counts and when it was printed |

## Incident INC-004: The Date column is confusing for fees
*Added: 29 Dec 2026*

| Field | Detail |
|---|---|
| ID | INC-004 |
| Detected | 29 Dec 2026, found while analysing the Reports print (INC-001) |
| Where | Reports print, `monthReportHtml()` and `money()` |
| Impact | A fee for December that was received in January is listed under December but shows a January date. It looks like a mistake to an accountant |
| Root cause | The month comes from the setting, but the date shown is always the day the money was received (or the expense date) |
| Fix | Column renamed "Received / paid on", and a one-line explanation at the top of the print |
| Code | `monthReportHtml`, `topNotesHtml` |
| Branch | `diagnosis/print-issue` |
| Tested | 29 Dec 2026 on a test copy with a fake database (one fee entered twice, one pending fee, two months): works. Owner tested it in Chrome on 29 Dec 2026: all fine |
| Status | Fixed and tested by the owner (29 Dec 2026). Resolved when deployed to live |
| Prevention | Each print states what it counts and when it was printed |

## Incident INC-005: No grand total when all months are printed
*Added: 29 Dec 2026*

| Field | Detail |
|---|---|
| ID | INC-005 |
| Detected | 29 Dec 2026, found while analysing the Reports print (INC-001) |
| Where | Reports print, "All months" option |
| Impact | The reader has to add up the months by hand |
| Root cause | Totals are worked out per month only |
| Fix | A "Grand total" (income, expenses, net) at the end when more than one month is printed |
| Code | `grandTotalHtml`, the `#pr` button |
| Branch | `diagnosis/print-issue` |
| Tested | 29 Dec 2026 on a test copy with a fake database (one fee entered twice, one pending fee, two months): works. Owner tested it in Chrome on 29 Dec 2026: all fine |
| Status | Fixed and tested by the owner (29 Dec 2026). Resolved when deployed to live |
| Prevention | Each print states what it counts and when it was printed |

## Incident INC-006: Months run on without a page break
*Added: 29 Dec 2026*

| Field | Detail |
|---|---|
| ID | INC-006 |
| Detected | 29 Dec 2026, found while analysing the Reports print (INC-001) |
| Where | Reports print, "All months" option |
| Impact | One month can end in the middle of a page and the next one starts right below it, which is hard to read and to file |
| Root cause | No page-break rule between months |
| Fix | Each month is wrapped in its own block, and every month after the first starts on a new page |
| Code | `monthReportHtml`, `topNotesHtml` |
| Branch | `diagnosis/print-issue` |
| Tested | 29 Dec 2026 on a test copy with a fake database (one fee entered twice, one pending fee, two months): works. Owner tested it in Chrome on 29 Dec 2026: all fine |
| Status | Fixed and tested by the owner (29 Dec 2026). Resolved when deployed to live |
| Prevention | Each print states what it counts and when it was printed |

## Incident INC-007: Pending fees are not mentioned in the print
*Added: 29 Dec 2026*

| Field | Detail |
|---|---|
| ID | INC-007 |
| Detected | 29 Dec 2026, found while analysing the Reports print (INC-001) |
| Where | Reports print, `reports()` |
| Impact | Total income counts only fees that were received (correct), but the paper does not say money is still pending, so income looks low |
| Root cause | The pending amount is shown on the screen only |
| Fix | A line at the end: how many fees are pending and the amount, marked as not counted as income |
| Code | `pendingHtml`, the `#pr` button |
| Branch | `diagnosis/print-issue` |
| Tested | 29 Dec 2026 on a test copy with a fake database (one fee entered twice, one pending fee, two months): works. Owner tested it in Chrome on 29 Dec 2026: all fine |
| Status | Fixed and tested by the owner (29 Dec 2026). Resolved when deployed to live |
| Prevention | Each print states what it counts and when it was printed |

## Incident INC-008: Duplicate fees can inflate the totals without a warning in print
*Added: 29 Dec 2026*

| Field | Detail |
|---|---|
| ID | INC-008 |
| Detected | 29 Dec 2026, found while analysing the Reports print (INC-001) |
| Where | Reports print, `reports()`; related to the receipt number bug (`nextR`) |
| Impact | If the same fee was entered twice, income is counted twice. The Fees screen warns about this, the report does not |
| Root cause | The duplicate check exists only inside the Fees screen |
| Fix | A red warning at the top of the print when possible duplicate fees exist (same rule as the Fees screen) |
| Code | `duplicateFees`, `duplicateWarningHtml`, the `#pr` button |
| Branch | `diagnosis/print-issue` |
| Tested | 29 Dec 2026 on a test copy with a fake database (one fee entered twice, one pending fee, two months): works. Owner tested it in Chrome on 29 Dec 2026: all fine |
| Status | Fixed and tested by the owner (29 Dec 2026). Resolved when deployed to live |
| Prevention | Each print states what it counts and when it was printed |

## Incident INC-009: Pending line in the print showed all months
*Added: 29 Dec 2026*

| Field | Detail |
|---|---|
| ID | INC-009 |
| Detected | 29 Dec 2026, found while checking INC-007 with the owner (a colleague had earlier fixed the same kind of problem: two months mixed in one total) |
| Where | Reports print, pending line (`pendingHtml`, the `#pr` button) |
| Impact | Printing only December still showed the pending fees of every month, so one month's paper mixed in other months |
| Root cause | The pending line used the list of all pending fees (`pend`) without looking at which months were printed |
| Fix | Pending fees are filtered by their **fee month** to the months being printed. Fee month is used, whatever the "Fees counted by" setting is, because a pending fee has no received date |
| Code | `pendingMonth`, `pendingHtml`, the `#pr` button |
| Branch | `diagnosis/print-issue` |
| Tested | 29 Dec 2026 on a test copy with a fake database: 2 pending in Nov and 1 in Dec. Nov print shows 2 fees (Rs 3,000), Dec print shows 1 fee (Rs 3,000), all months shows 3 fees (Rs 6,000). Owner tested it in Chrome on 29 Dec 2026: all fine |
| Status | Fixed and tested by the owner (29 Dec 2026). Resolved when deployed to live |
| Prevention | Every number on a printout must follow the months chosen in the pop-up |

## Incident INC-010: Live site and GitHub `main` were different
*Added: 29 Dec 2026*

| Field | Detail |
|---|---|
| ID | INC-010 |
| Detected | 29 Dec 2026, when the owner said a colleague had deployed his own work, and the live page was compared with `main` |
| Where | The deploy process (`firebase deploy`), and `public/index.html` |
| Impact | Live had changes that `main` did not have: a **Payment status** field (Paid / Unpaid), overdue rows in red and an "Overdue · N days" label, a changed `recd()` (the Payment status is checked first), and a logo path fix in `printDoc`. Deploying from `main` would have silently removed them |
| Root cause | The colleague was new to branches and made many changes in a separate copy of the project, then deployed that copy straight to live. Nothing went to GitHub |
| Fix | The live `index.html` was saved as its own commit (`54fea91`) on top of `main`, then merged into the print branch (`918cf02`). One clash in `printDoc` was fixed by keeping both the logo path change and the charset change |
| Code | `public/index.html` (`printDoc` line) |
| Branch | `diagnosis/print-issue` (pull request #2) |
| Tested | 29 Dec 2026 on a fake database: Payment status shows on the Fees screen. A fee marked Unpaid is not counted as income and shows in the print's pending line. A Paid fee with no submission date counts as income. Old-style fees still work |
| Status | Fixed on the branch. Resolved when merged and deployed |
| Prevention | 1. Deploy only from `main`, after a pull request. 2. Nobody deploys from a separate copy of the project. 3. Work on a branch, even for big changes. 4. Before any deploy, compare live with `main` |

## Incident INC-011: Add / Edit form needed a scroll bar
*Added: 29 Dec 2026*

| Field | Detail |
|---|---|
| ID | INC-011 |
| Detected | 29 Dec 2026. The owner opened Edit on the Fees screen and saw a scroll bar |
| Where | The Add / Edit pop-up (`edit` in `crud`) |
| Impact | Staff had to scroll inside the pop-up to reach the Save button |
| Root cause | The form stacked every field in one long column |
| Fix | Fields now sit in a 3-column grid (2 columns on phones). Long text boxes use the full width. The pop-up is 780px wide |
| Code | `crud` edit form, CSS `.fields`, `.fld.wide`; commit `7a985c8` |
| Branch | `feature/ui-improvements` (pull request #3) |
| Tested | 29 Dec 2026 on a fake database: no scroll bar for Fees, Clients, Staff, Appointments and Attendance at 1366x720 and 1280x600, and none on a phone. Save works |
| Status | Fixed on the branch. Resolved when merged and deployed |
| Prevention | Check every new form at a small laptop size before saving it |

## Incident INC-012: No way to hide or show table columns
*Added: 29 Dec 2026*

| Field | Detail |
|---|---|
| ID | INC-012 |
| Detected | 29 Dec 2026. The owner asked for a way to hide a column such as Receipt # |
| Where | Every table page (lists, Reports, Users) |
| Impact | Tables were crowded. Staff could not remove columns they never use |
| Root cause | Columns were fixed in the code |
| Fix | A **Show / hide** button (with a columns icon) on every table page. The choice is remembered per list in the browser. The last column cannot be hidden. The box closes on an outside click. Built as shared functions (`columnPickerHtml`, `wireColumnPicker`, `simpleTableHtml`) so nothing is repeated |
| Code | `public/index.html`; commits `8122b43`, `bd990b2`, `749888b` |
| Branch | `feature/ui-improvements` (pull request #3) |
| Tested | 29 Dec 2026 on a fake database: hide and show work, the choice stays after a reload, it is separate for each list, Show all works, all 9 table pages have the button, month bars and pages are fine |
| Status | Fixed on the branch. Resolved when merged and deployed |
| Prevention | New pages must use `simpleTableHtml` so they get Show / hide for free |

## Incident INC-013: The same pop-up code was copied in four places
*Added: 29 Dec 2026*

| Field | Detail |
|---|---|
| ID | INC-013 |
| Detected | 29 Dec 2026. The owner asked for no repeated code |
| Where | The Edit / Add, Fee history, Download report and Add user pop-ups |
| Impact | Any change to pop-up behaviour had to be made four times, and one could be missed |
| Root cause | Each pop-up created and opened its own dialog by hand |
| Fix | Two shared functions, `newDialog(width)` and `showDialog(dialog)`, used by all four pop-ups. A shared `fieldBox` builds each form field |
| Code | `newDialog`, `showDialog`, `fieldBox`; commit `bf19f22` |
| Branch | `feature/ui-improvements` (pull request #3) |
| Tested | 29 Dec 2026 on a fake database: all four pop-ups open and Cancel closes them |
| Status | Fixed on the branch. Resolved when merged and deployed |
| Prevention | Use `newDialog` for every new pop-up |

## Incident INC-014: Top of each list page was crowded
*Added: 29 Dec 2026*

| Field | Detail |
|---|---|
| ID | INC-014 |
| Detected | 29 Dec 2026. The owner pointed at the Fees page: the heading sat in the middle of the buttons and filters |
| Where | The top of every list, Reports and Users page |
| Impact | The heading wrapped, buttons and filters were mixed, and the page was hard to read |
| Root cause | Heading, search, filters and buttons were all in one row |
| Fix | Row one: the heading with the main buttons (Add, Print / Download, Backup / Add user). Row two: search and filters, with Show / hide at the right. Shared functions `pageHeaderHtml`, `toolsHtml`, `listHeaderHtml` |
| Code | `public/index.html`; commit `670fabb` |
| Branch | `feature/ui-improvements` (pull request #3) |
| Tested | 29 Dec 2026 on a fake database: the heading stays on one line on all 8 pages at 1366, 1280 and 390 pixels. Search, Add, Download and Add user work |
| Status | Fixed on the branch. Resolved when merged and deployed |
| Prevention | Build new pages with `pageHeaderHtml` and `toolsHtml` |

## Incident INC-015: Accounts page layout was unclear
*Added: 29 Dec 2026*

| Field | Detail |
|---|---|
| ID | INC-015 |
| Detected | 29 Dec 2026. The owner said Add should be on top and Income / Expense below |
| Where | The Accounts page (`acct`) |
| Impact | Two headings and the Add button were in a confusing place |
| Root cause | The Accounts page repeated the heading inside the list |
| Fix | One heading, Add at the right, the Income / Expense switch below it |
| Code | `acct`, `listHeaderHtml`; commit `f77379b` |
| Branch | `feature/ui-improvements` (pull request #3) |
| Tested | 29 Dec 2026 on a fake database: one heading, Add opens in both Income and Expense, the switch works |
| Status | Fixed on the branch. Resolved when merged and deployed |
| Prevention | Use `listHeaderHtml` so an embedded list never repeats the heading |

## Incident INC-016: Accounts had no month filter
*Added: 29 Dec 2026*

| Field | Detail |
|---|---|
| ID | INC-016 |
| Detected | 29 Dec 2026. The owner said Accounts should be filtered by month like Fees |
| Where | Accounts (Income and Expense) |
| Impact | Staff could not look at one month of income or expenses |
| Root cause | Only Fees had a month filter |
| Fix | The month filter works for Fees and for any list that uses the ledger (`usesMonthFilter`) |
| Code | `usesMonthFilter`, `monthKeyFor`; commit `0ef584c` |
| Branch | `feature/ui-improvements` (pull request #3) |
| Tested | 29 Dec 2026 on a fake database: Income shows Dec / Nov, Expense shows Dec / Oct, Fees is unchanged |
| Status | Fixed on the branch. Resolved when merged and deployed |
| Prevention | Ask `usesMonthFilter` instead of checking page names |

## Incident INC-017: Signing out left the old page in the address
*Added: 29 Dec 2026*

| Field | Detail |
|---|---|
| ID | INC-017 |
| Detected | 29 Dec 2026. The owner signed out and the address still said `#appointments` |
| Where | `signOutNow()` |
| Impact | The next person to sign in could land on the previous person's page, and the old address stayed visible |
| Root cause | Sign out did not clear the address |
| Fix | `signOutNow()` clears the part after the `#`, then signs out |
| Code | `signOutNow`; commit `c0cabd7` |
| Branch | `feature/ui-improvements` (pull request #3) |
| Tested | 29 Dec 2026 on a fake database: the address goes from `/#appointments` to `/` after sign out |
| Status | Fixed on the branch. Resolved when merged and deployed |
| Prevention | Clear the address whenever the session ends |

## Incident INC-018: Sign in had no password eye and no Remember me
*Added: 29 Dec 2026*

| Field | Detail |
|---|---|
| ID | INC-018 |
| Detected | 29 Dec 2026. The owner asked for an eye button and a Remember me tick box |
| Where | The sign-in screen |
| Impact | Staff could not see what they typed. Shared computers stayed signed in, with no choice |
| Root cause | The first sign-in screen only had the basics |
| Fix | An eye button shows or hides the password. Remember me is ticked by default. Ticked keeps the sign-in after the browser closes, unticked ends it when the tab closes |
| Code | `passwordFieldHtml`, `wirePasswordEye`, `persistenceFor`; commit `06171b7` |
| Branch | `feature/ui-improvements` (pull request #3) |
| Tested | 29 Dec 2026 on a fake database: the eye works. Ticked stays signed in in a new tab. Unticked is signed out in a new tab. A wrong password shows a clear message |
| Status | Fixed on the branch. Resolved when merged and deployed |
| Prevention | Remember me stays visible on the sign-in page |

## Incident INC-019: No loading feedback, and a blank page while data loaded
*Added: 29 Dec 2026*

| Field | Detail |
|---|---|
| ID | INC-019 |
| Detected | 29 Dec 2026. The owner saw lag with nothing on screen, and asked for a loading bar and a skeleton |
| Where | The whole app (every Firebase call) |
| Impact | Staff could not tell if the app was working or frozen |
| Root cause | The app waited for the data with no sign of progress |
| Fix | A thin progress bar at the top for every Firebase call (`withBusy`), a loading screen, "Signing in…" on the button, and a grey skeleton page while data arrives. The wait itself is the whole list being fetched, so real paging is only needed if data grows very big |
| Code | `withBusy`, `loadingScreenHtml`, `skeletonHtml`, `READY`; commits `83a42d1`, `6000085` |
| Branch | `feature/ui-improvements` (pull request #3) |
| Tested | 29 Dec 2026 on a fake database with the network slowed on purpose: the bar and the skeleton appeared and went away when data arrived. No errors |
| Status | Fixed on the branch. Resolved when merged and deployed |
| Prevention | Every new Firebase call must go through the busy wrappers |

## Incident INC-020: Sign in page looked plain
*Added: 29 Dec 2026*

| Field | Detail |
|---|---|
| ID | INC-020 |
| Detected | 29 Dec 2026. The owner said the page was boring and asked for something more creative, then on 30 Dec said the moving waves looked odd and the logo should not move |
| Where | The sign-in screen |
| Impact | The first impression of the app was dull |
| Root cause | The page was only a form |
| Fix | A split page: a coloured side with the logo, a tagline and a short list of what the ERP has (appearing one after another), and a form side with a time-of-day greeting. The sound waves and the moving logo were removed on 30 Dec 2026 at the owner's request |
| Code | `loginBrandHtml`, `featureListHtml`, `loginFormHtml`, `greetingText`; commits `b42003a`, `402c80c`, `8c56cc3` |
| Branch | `feature/ui-improvements` (pull request #3) |
| Tested | 29 and 30 Dec 2026 on a fake database: desktop and phone looked fine, the logo does not move, the three points appear one by one, no errors |
| Status | Fixed on the branch. Resolved when merged and deployed |
| Prevention | Keep sign-in motion small and calm |

## Incident INC-021: Dashboard had no staff attendance chart
*Added: 29 Dec 2026*

| Field | Detail |
|---|---|
| ID | INC-021 |
| Detected | 29 Dec 2026. The owner wanted to see staff attendance over time |
| Where | The Dashboard (`dash`) |
| Impact | Nobody could see how often staff were present or late |
| Root cause | Only today's attendance was shown |
| Fix | A monthly chart for the last 6 months (present and late as a percent). Months with no data show a dash |
| Code | `staffChartHtml`; commit `15223df` |
| Branch | `feature/ui-improvements` (pull request #3) |
| Tested | 29 Dec 2026 on a fake database: Oct 75%, Nov 50%, Dec 90%, other months a dash |
| Status | Fixed on the branch. Resolved when merged and deployed |
| Prevention | Check the chart after changing how attendance is saved |

## Incident INC-022: The UI branch clashed with the live changes on `main`
*Added: 30 Dec 2026*

| Field | Detail |
|---|---|
| ID | INC-022 |
| Detected | 30 Dec 2026. 30 Dec 2026, when `main` (with the colleague's live changes) was merged into this branch |
| Where | The fees list, the Edit form and the Reports print button in `public/index.html` |
| Impact | Without a fix, the new design would have removed Payment status, S.No and overdue highlighting, or the print box |
| Root cause | Both branches changed the same long lines. See INC-010 |
| Fix | `main` was merged into this branch and the clash was fixed by hand. The new design keeps Payment status (Paid / Unpaid), S.No, the overdue highlight and the new print box |
| Code | `crud` (list and edit form), the Reports print button; commit `b3392e8` |
| Branch | `feature/ui-improvements` (pull request #3) |
| Tested | 30 Dec 2026 on a fake database: S.No, Payment status, Overdue, Edit form Paid / Unpaid fields, Pending only, print box and Show / hide all work, no errors |
| Status | Fixed on the branch. Resolved when merged and deployed |
| Prevention | Merge `main` into a long branch often, so clashes stay small |

## Later: a reusable "Are you sure?" pop-up for delete
*Added: 29 Dec 2026* | Status: To do (after the print work)

Delete today uses the browser's plain `confirm()` in two places (delete a record, remove a user's access).
Plan: one reusable function `askConfirm(title, message, buttonText)` that answers true or false, used by every delete,
instead of repeating pop-up code in each function.

## Coding rules (added 29 Dec 2026)

1. **Keep the code simple.** Easy to read beats short or fast. Do not write complex code.
2. **No ternary operator** (`a ? b : c`). If an `if / else` can do the job, use `if / else` (or a small helper function).
3. No `?.` or `??` shortcuts when a plain `if` is clearer.
4. About **60 lines per file or function** where possible. Split bigger ones.
5. Full-word names and English comments.
6. One job per function, and reuse it (components) instead of copy-pasting.
7. **Every point in this file gets the date it was added.**

Note: older code in `index.html` still uses ternaries and shortcuts. Only new code follows these rules for now; old code gets cleaned in the readable rewrite.

## Incident template (copy this for every new problem)

Keep one block per problem. Fill it in as you go, so the incident report is just these blocks put together.

```
## Incident INC-00X: <short title>
*Added: <date>*

| Field | Detail |
|---|---|
| ID | INC-00X |
| Detected | <date>, <who found it and how> |
| Where | <screen and function or file> |
| Impact | <who or what was affected, in plain words> |
| Root cause | <why it happened> |
| Fix | <what was changed> |
| Code | <functions or files touched> |
| Branch | <branch name> |
| Tested | <date and how> |
| Status | <Open / Fixed on branch / Deployed> and the date resolved |
| Prevention | <what stops it happening again> |
```

Numbering: INC-001 is the print problem. The next one is INC-002.
