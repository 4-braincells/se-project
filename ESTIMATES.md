# Estimates

Reference item: #14 Student can search reported items by keyword and category = 2 points

No backlog item ended at 13 points or higher, so no item needed to be split. Every final estimate uses the Fibonacci scale (`1, 2, 3, 5, 8, 13, 21`) and matches the GitHub Project Board (`Estimate` column) and `SPRINT1.md`.

| Item | First votes | Final | What the discussion uncovered |
|------|-------------|-------|-------------------------------|
| #11 Student can report a found item with structured details | 2, 3, 3, 5 | 3 | Validation error messages, database persistence, redirect to the detail page, and automated tests make this larger than `#14`, but straightforward CRUD keeps it at 3. |
| #12 Student can report a lost item | 1, 2, 2, 3 | 2 | Reuses the reporting form from `#11`, but adding report-type storage, a Lost badge on the public feed, and tests for both types puts it on par with `#14`. |
| #13 Student can browse the list of active lost and found items | 2, 2, 2, 2 | 2 | Unanimous match with `#14`: paginated newest-first feed, empty state, mobile/desktop layout, and stripping reporter contact info. |
| #14 Student can search reported items by keyword and category | 2, 2, 2, 2 | 2 | Agreed team reference item (`2 points`): case-insensitive keyword search, category filter, and reset control. |
| #15 Student can filter items by campus location and date range | 2, 2, 3, 5 | 3 | Date parsing, end-before-start validation, and preserving filter state across reloads add more edge cases than `#14`'s simple dropdown. |
| #16 Student can view full public details of a single item | 1, 2, 2, 2 | 2 | Rendering public fields and a 404 page is simple, but verifying that HTML and API responses strip all reporter PII and hidden clues adds testing effort. |
| #17 Photo upload: Reporter can attach a compressed photo to a report | 3, 5, 5, 8 | 5 | None of us have implemented client-side image compression with MIME validation and free-tier storage limits before, so we agreed on 5 and noted it as our least-certain estimate in `README.md`. |
| #18 Submit claim: Owner can submit a claim with a hidden distinguishing detail | 2, 3, 3, 5 | 3 | Introduces a separate claim table linked to items, required hidden-detail validation, and privacy checks to keep the clue off public pages. |
| #19 RA 10173 notice: User sees a clear RA 10173 privacy notice before submitting personal data | 1, 1, 1, 2 | 1 | Smallest story: concise RA 10173 summary copy and a required acknowledgment checkbox before submission. |
| #20 Staff login: Staff member can sign in to the moderation and claim review dashboard | 3, 5, 5, 8 | 5 | Role-based session auth, secure password hashing, and protecting every staff moderation and claim route carry real security risk for our team. |
| #21 Approve/reject claims: Staff member can review and approve or reject an ownership claim | 2, 3, 5, 5 | 3 | Claim storage (`#18`) and staff auth (`#20`) are already estimated separately, leaving a review queue view, decision note, and status update on the claim and item. |
| #22 Private verification clue: Reporter can add a private verification question or clue when posting a found item | 1, 2, 2, 2 | 2 | Adds one private field to the found-item form and enforces server-side exclusion from all public listings and item detail endpoints. |
| #23 Moderation: Staff member can hide or remove prank, duplicate, or sensitive-photo posts | 2, 3, 3, 5 | 3 | Needs both a staff hide/remove action with a saved reason and a consistent filter across public browse, search, and detail views so hidden posts never leak. |
| #24 Claim status check: Claimant can check the status of their submitted claim | 1, 2, 2, 3 | 2 | Read-only status lookup using a reference code showing `Pending`, `Approved`, or `Rejected` and handoff instructions without exposing personal data. |

## AI comparison

We gave an AI assistant the titles and descriptions of 11 backlog items (including `#14` as the 2-point reference) without sharing our team's estimates, using the exact Part 7 prompt.

| Item | Team | AI | Who is closer, and why? |
|------|------|----|-------------------------|
| #11 Student can report a found item with structured details | 3 | 3 | Both agree: multi-field validation, persistence, redirect, and automated tests make it one step above `#14`. |
| #12 Student can report a lost item | 2 | 1 | Team is closer: AI treated it as a tiny toggle on `#11`, missing separate "last seen" labels, Lost feed badges, and dual-type automated tests. |
| #14 Student can search reported items by keyword and category | 2 | 2 | Reference item (`2 points`). |
| #15 Student can filter items by campus location and date range | 3 | 2 | Team is closer: AI equated date-range filtering with category filtering and missed invalid-range validation and reload state persistence. |
| #16 Student can view full public details of a single item | 2 | 2 | Both agree: straightforward detail view plus strict PII-stripping checks and 404 handling. |
| #17 Photo upload: Reporter can attach a compressed photo to a report | 5 | 5 | Both agree: client-side compression, file upload handling, and free-tier storage limits add clear technical risk. |
| #18 Submit claim: Owner can submit a claim with a hidden distinguishing detail | 3 | 3 | Both agree: new claim entity, linked item relation, and hidden-detail persistence match a 3-point story. |
| #19 RA 10173 notice: User sees a clear RA 10173 privacy notice before submitting personal data | 1 | 1 | Both agree: static RA 10173 notice copy and an acknowledgment checkbox require minimal code. |
| #20 Staff login: Staff member can sign in to the moderation and claim review dashboard | 5 | 3 | Team is closer: AI assumed built-in auth middleware, while our four-student team needs extra time for secure hashing, session cookies, and route-guard testing. |
| #21 Approve/reject claims: Staff member can review and approve or reject an ownership claim | 3 | 5 | Team is closer on scope since `#18` and `#20` already cover claim creation and auth, though AI caught a real detail about updating claim and item statuses atomically. |
| #23 Moderation: Staff member can hide or remove prank, duplicate, or sensitive-photo posts | 3 | 3 | Both agree: moderation action plus filtering hidden posts out of every public query fits 3 points. |

### Three Biggest Gaps

1. **#20 Staff login (Team: 5 vs AI: 3):** AI assumed a ready-made authentication package makes staff login routine. It missed that our four-student team has not wired role-based session guards in production before and must test every admin route thoroughly so private clues cannot leak.
2. **#21 Approve/reject claims (Team: 3 vs AI: 5):** AI priced `#21` as a full end-to-end review subsystem, overlooking that our team split claim submission (`#18`) and staff login (`#20`) into separate stories. Still, AI caught a useful technical edge case: updating both the claim status and the item status in one atomic database write so two claims cannot approve the same item.
3. **#12 Report a lost item (Team: 2 vs AI: 1):** AI assumed a lost-item form is a trivial radio button on `#11`. It overlooked the separate field wording ("last seen location"), the Lost badge styling on the public feed, and automated tests covering both Lost and Found flows.

### Did We Change Any Estimates?
We kept all Sprint 1 estimates unchanged (`15` total points in `SPRINT1.md` and on the Project Board) because the AI comparison confirmed our relative sizing on `#11`, `#16`, `#17`, `#18`, `#19`, and `#23`, and our higher estimates on `#12`, `#15`, and `#20` reflect our actual team experience. Based on AI's note for `#21`, we will include an atomic status-update test in its acceptance check when `#21` moves into Sprint 2, and we will still run a small upload spike for `#17` before committing it to a sprint.
