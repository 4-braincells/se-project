# Sprint 1 Plan

Dates: Dec 14, 2026 to Dec 27, 2026
Sprint Goal: Students and faculty can report lost or found campus items with an RA 10173 privacy notice, browse and search active listings by keyword and category, inspect privacy-masked item details, and submit an ownership claim using a hidden distinguishing detail.

## Capacity notes
- Christian Ezekiel L. Carvajal: Roughly 6–7 hours/week; reduced availability during mid-week lab submissions (Dec 16–18) and Christmas Eve/Day family commitments (Dec 24–25). Balancing Product Owner backlog refinement and acceptance checks with 3 story points of implementation.
- Matthew R. Lopez: Roughly 6–7 hours/week; busy with other BSCS coursework deadlines early in Week 2 and unavailable Dec 24–25 for Christmas holidays. Balancing Scrum Master facilitation, daily check-ins, and board tracking with 3 story points of implementation.
- Floyd B. Chavez: Roughly 7–8 hours/week; available most evenings except Dec 17–18 lab deadlines and Dec 24–26 holiday break. Focused on core reporting intake stories totaling 5 story points.
- Jairus John U. Mosomos: Roughly 6–8 hours/week; lighter availability during overlapping class requirements (Dec 16–18) and Dec 24–25 family holidays. Focused on feed browsing and search stories totaling 4 story points.

## Items
| Item | Points | Owner |
|------|--------|-------|
| #11 Student can report a found item with structured details | 3 | Floyd B. Chavez |
| #12 Student can report a lost item | 2 | Floyd B. Chavez |
| #13 Student can browse the list of active lost and found items | 2 | Jairus John U. Mosomos |
| #14 Student can search reported items by keyword and category | 2 | Jairus John U. Mosomos |
| #16 Student can view full public details of a single item | 2 | Christian Ezekiel L. Carvajal |
| #18 Submit claim: Owner can submit a claim with a hidden distinguishing detail | 3 | Matthew R. Lopez |
| #19 RA 10173 notice: User sees a clear RA 10173 privacy notice before submitting personal data | 1 | Christian Ezekiel L. Carvajal |

Total points: 15

## Risks to watch this sprint
- Risk #1 from RISKS.md: Exposure of personal data under RA 10173 matters immediately because Sprint 1 builds the first public item listing/detail views (`#13`, `#16`), reporting forms (`#11`, `#12`), claim submission (`#18`), and privacy notice (`#19`); masking student IDs, emails, and phone numbers must be verified in every PR and automated test before merge.
- Risk #5 from RISKS.md: Uneven teammate availability during exam weeks and overlapping lab deadlines matters now because Sprint 1 runs through Christmas week (Dec 24–26) alongside end-of-term coursework; keeping stories small (1–3 points), opening PRs early, and flagging blockers at least 2 days before the sprint ends will prevent a last-minute crunch.
