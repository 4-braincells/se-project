# Software Process & Governance — Team 4-braincells

**Course:** BSCS 3213L · Software Engineering Laboratory
**Repository:** [4-braincells/se-project](https://github.com/4-braincells/se-project)
**Project Board:** [4-braincells Public Project Board](https://github.com/orgs/4-braincells/projects/2/views/1)

---

## Choosing a process

| Question | Idea 1 (Foundit) | Idea 2 (LineUp) |
|---|---|---|
| Are requirements fixed and well understood? | No — claim verification rules, item categories, and privacy controls still need user interviews. | No — office queue rules, ticket priorities, and counter workflows vary across campus offices. |
| Could a failure harm people or break the law? | Yes (privacy & misappropriation risk) — handles student IDs, names, contact info, and photos (RA 10173 Data Privacy Act), and weak verification could release an item to the wrong person. | Yes (privacy & service disruption risk) — collects student names/IDs/contact info for turn alerts (RA 10173), and queue bugs during enrollment could delay payments or cause missed slots. |
| Will requirements change as users try it? | Yes — students, faculty, and security personnel will request adjustments to search filters, alerts, and claim handoff steps. | Yes — students, cashiers, and registrar staff will refine counter routing, notifications, and wait-time estimates after testing. |
| Can users give us feedback often? | Yes — campus students, teachers, and guards are available every week for short demos and usability feedback. | Yes — students and office staff on campus can test prototypes and give rapid feedback during each sprint. |
| Will it run as a live online service? | Yes — live web service where users report, search, and claim lost/found items anytime. | Yes — live online queue board with real-time ticket updates and turn alerts during office hours. |

---

## Our decision

We will use: Scrum with DevOps habits, with 2-week sprints.

Why it fits our project:
Because both **Foundit** and **LineUp** are live online campus services whose requirements will evolve through frequent feedback from students, faculty, and staff, **Scrum with DevOps habits and 2-week sprints** lets us ship working increments early and adapt priorities quickly. However, because both ideas involve student personal data under **RA 10173 (Data Privacy Act)** and operational accuracy (item claim verification or live queue fairness), we cannot skip rigor. We will add plan-driven safety checks to every sprint: mandatory Pull Request privacy/security reviews, automated tests for verification and queue edge cases, and zero real student PII committed to the repository.

---

## Sprint dates

- **Sprint 0 (Setup & Planning):** Dec 10, 2026 – Dec 12, 2026 — Team formation, role assignment, repo/board setup, backlog creation, process & risk review (`README.md`, `TEAM.md`, `PROCESS.md`, `AI_LOG.md`).
- **Sprint 1 (2-Week Sprint):** Dec 14, 2026 – Dec 27, 2026 — Finalize project selection, conduct 2–3 user interviews (`INTERVIEW.md`), refine top backlog stories, and build + verify the core MVP increment.
- **Sprint 2 (2-Week Sprint):** Dec 28, 2026 – Jan 10, 2027 — Rotate Scrum roles, address Sprint 1 feedback, harden privacy/verification & edge-case tests, and complete next feature increment.

### Sprint Cadence & Events
- **Sprint Planning:** Start of each sprint (Dec 14, 2026 for Sprint 1; Dec 28, 2026 for Sprint 2) — Pull prioritized items from `Backlog` into `To Do` and assign owners.
- **Daily Check-in:** Daily by 9:00 PM on Messenger group chat — Report progress, surface blockers, and update the Project Board.
- **Sprint Review & Retrospective:** End of each sprint (Dec 27, 2026 for Sprint 1; Jan 10, 2027 for Sprint 2) — Demo against the Definition of Done, update `AI_LOG.md`, and rotate roles.

---

## Definition of Done (DoD)

Consistent with our [README.md](./README.md), a task or product increment moves to **Done** only when:
- [ ] Meets the acceptance criteria in the issue
- [ ] Reviewed by at least one other team member via Pull Request
- [ ] All automated tests pass without errors
- [ ] No passwords, tokens, or personal data in the code
- [ ] `README.md` or related docs updated if anything changed
- [ ] AI tool usage recorded in `AI_LOG.md`

---

## Risk review

### Prompt Used (Part 7 Step A)
> ```text
> Here is a student software project idea:
> <paste the Problem, Users and Main features>
>
> List the 8 biggest risks for a team of 4-5 students
> building this in one semester. Include technical,
> people, schedule and legal/privacy risks.
> ```

---

### Idea 1: Foundit — Campus Lost & Found Item Recovery

#### Risk Review Table (AI Output vs. Team Check)

| Risk (from AI) | Agree / Disagree / Unsure | Our reason |
|---|---|---|
| 1. **Weak claim verification / false ownership claims (Technical/Security):** Without strong verification, a bad actor could claim someone else's lost wallet or gadget. | Agree | Core problem for Foundit; we need ownership proof questions or security-desk handoff verification before marking items claimed. |
| 2. **Privacy exposure of sensitive personal data under RA 10173 (Legal/Privacy):** Uploaded item photos (e.g., student IDs, wallets) and claimant contact details could leak PII if publicly visible. | Agree | Directly applies to our campus app; photos of IDs or phone numbers must be masked or restricted to authorized reviewers. |
| 3. **Image upload storage & bandwidth limits on free student hosting (Technical):** Storing full-resolution photos from students could quickly exhaust free-tier limits or slow down search pages. | Agree | Realistic constraint for a student-hosted MVP; we should compress/resize uploads and limit file sizes. |
| 4. **Multi-region cloud failover & 100,000+ concurrent user load (Technical):** System may fail without enterprise multi-region disaster recovery and high-scale load balancing. | Disagree | Over-engineered/exaggerated for a 4-student, one-semester campus MVP serving one school community. |
| 5. **Scope creep delaying MVP (Schedule):** Trying to build real-time chat, AI image matching, and mobile native apps in two-week sprints could leave the core flow unfinished. | Agree | Very likely in a one-semester course; we must lock Sprint 1 strictly to report, search, and basic claim verification. |
| 6. **Uneven teammate availability during exam weeks (People):** Midterms and overlapping lab deadlines may stall Pull Requests and leave work bunched at sprint end. | Agree | Four students sharing coursework means exam weeks can bottleneck reviews unless tasks are small and started early. |
| 7. **Low adoption / fragmented reporting (People/Product):** Students and guards may continue posting in random Messenger group chats instead of using Foundit. | Agree | If guards and students don't adopt it, the database stays empty; onboarding security desks early is critical. |
| 8. **Requirement to hire a dedicated Data Protection Officer and legal counsel (Legal/Privacy):** Team risks legal penalties without hiring formal legal compliance staff. | Disagree | Exaggerated for a student academic prototype; as a student team we still follow RA 10173 principles (consent, minimization, access control), but we do not hire outside counsel. |

#### Risk the AI Missed (Team-Identified)
- **9. Prank/spam reports or inappropriate photo uploads:** Anyone on campus submitting fake lost/found entries or unmoderated images could clutter search results or cause campus policy violations.

#### Top 3 Risks & Mitigations (Foundit)
1. **Top Risk 1 — Exposure of personal data under RA 10173 (IDs, contact info, photos):**
   - **How to reduce it:** Mask sensitive fields (full student ID, phone/email) from public listings, require user consent before collecting claim details, and restrict full claim details to verified security/admin reviewers.
2. **Top Risk 2 — False or fraudulent item claims:**
   - **How to reduce it:** Add a structured ownership verification prompt (e.g., hidden distinguishing detail) and require physical ID verification at the campus security desk before releasing high-value items.
3. **Top Risk 3 — Scope creep and exam-week schedule slips:**
   - **How to reduce it:** Keep Sprint 1 scoped strictly to MVP CRUD + search + claim status, break issues into 1–2 day tasks on the Project Board, and enforce our 2-day early warning rule with the Scrum Master.

---

### Idea 2: LineUp — School Office Service Queue Organizer

#### Risk Review Table (AI Output vs. Team Check)

| Risk (from AI) | Agree / Disagree / Unsure | Our reason |
|---|---|---|
| 1. **Race conditions / duplicate queue numbers under concurrent requests (Technical):** Two students tapping "Get Ticket" at the exact same moment could receive the same queue number. | Agree | High-impact correctness bug during enrollment rush; requires atomic database transactions or server-side sequence locking. |
| 2. **Stale real-time queue status / missed turn notifications (Technical):** Delayed polling or dropped WebSocket connections could cause students to miss their turn. | Agree | If wait estimates or live updates lag, students lose trust and crowd the hallway again. |
| 3. **Privacy exposure of student transaction & contact records under RA 10173 (Legal/Privacy):** Storing names, student IDs, phone numbers, and transaction reasons without consent or cleanup violates data privacy principles. | Agree | Queue apps collect PII for alerts; we need minimal data collection, consent notices, and automatic pruning of old queue logs. |
| 4. **Enterprise PCI-DSS payment gateway compliance risk (Legal/Privacy):** Handling queue payments exposes the team to banking compliance audits. | Disagree | Exaggerated/wrong assumption — LineUp only organizes the queue for campus offices; actual cash/payment processing still happens at the school cashier window. |
| 5. **Office staff resistance or workflow mismatch (People):** Registrar/cashier staff may find the admin dashboard slower than calling names manually during busy hours. | Agree | Staff buy-in is essential; we must interview office personnel first and keep the "Call Next" action to one click. |
| 6. **Over-engineering accurate ML wait-time prediction (Schedule):** Building complex predictive wait-time models could consume the whole semester. | Agree | A simple rolling average of recent service times is enough for a semester MVP. |
| 7. **Merge conflicts & broken `main` during sprint crunch (People/Schedule):** Four developers editing shared queue state and UI components simultaneously could break builds right before demo day. | Agree | Mitigated by feature branches, PR reviews, and `pytest`/automated tests before merging. |
| 8. **No dedicated 24/7 DevOps on-call team for SLA guarantees (People/Technical):** Service lacks enterprise 99.99% uptime SLA support. | Disagree | Unnecessary for a student prototype running during school office hours; basic error handling and a manual fallback ticket list are sufficient. |

#### Risk the AI Missed (Team-Identified)
- **9. Campus Wi-Fi dead zones & students without mobile data in office hallways:** If students cannot load the live web queue while waiting outside the registrar or cashier, they cannot see turn alerts even if the server is working.

#### Top 3 Risks & Mitigations (LineUp)
1. **Top Risk 1 — Duplicate or out-of-order queue tickets (race conditions):**
   - **How to reduce it:** Generate queue numbers atomically inside a database transaction on the backend and cover concurrent ticket requests with automated unit tests.
2. **Top Risk 2 — Personal data exposure under RA 10173 (student IDs, contact info, transaction logs):**
   - **How to reduce it:** Display only anonymized ticket numbers (e.g., `REG-014`) on public queue screens, collect only essential contact info with clear consent, and auto-purge expired daily queue records.
3. **Top Risk 3 — Staff workflow friction & campus connectivity gaps:**
   - **How to reduce it:** Interview registrar/cashier staff before Sprint 1 implementation, design a single-click "Call Next / Skip / Complete" admin view, and support a printable/lobby display fallback.

---

### RA 10173 (Data Privacy Act) Compliance Check

Both project ideas process personal data of students and campus personnel:
- **Foundit** would collect reporter/claimant names, student/school emails or IDs, and item photos (which may accidentally capture faces, ID numbers, or personal documents).
- **LineUp** would collect student names, student numbers, transaction type, and email/SMS contact details for turn alerts.

**How Team 4-braincells will protect personal data under RA 10173:**
1. **Data Minimization & Purpose Limitation:** Collect only the minimum fields required (e.g., ticket number + optional notification contact for LineUp; item description + masked verification detail for Foundit).
2. **Consent & Transparency:** Show a clear privacy notice before submission explaining what data is collected, who can view it, and when it is deleted.
3. **Public Masking & Access Control:** Never expose student IDs, phone numbers, emails, or unredacted ID photos on public pages or lobby screens; enforce role-based access for admins/security staff.
4. **Repository Hygiene:** Never store real student records, database dumps, or API secrets in GitHub—use synthetic mock data for all tests and demos.
