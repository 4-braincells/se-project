# AI Usage Log — Team 4-braincells

**Course:** BSCS 3213L · Software Engineering Laboratory
**Repository:** [4-braincells/se-project](https://github.com/4-braincells/se-project)
**Policy:** Every member follows **"Ask, Check, Own"** — ask AI for help when useful, check and test every output manually, and own every commit pushed to the repository.

---

## Entry 1 — Week 2 / Sprint 0 Setup (Dec 10 – Dec 12, 2026)

- **Tool:** Antigravity (along with AI chat/coding assistants used by team members during setup)
- **What we asked:** Draft project documentation templates (`README.md`, `TEAM.md`, `PROCESS.md`), brainstorm 2 project ideas, and structure Sprint 0 issues.
- **What it gave us:** Initial Markdown outlines, Week 2 checklists, draft risk tables, and suggested wording for our Working Agreement and Definition of Done.
- **What was wrong or missing:** Generic placeholder organization names, leftover template team names, rough dates, and generic team details had to be replaced with `4-braincells`'s actual roster, real Sprint dates (Sprint 0: Dec 10 – Dec 12, 2026; Sprint 1: Dec 14 – Dec 27, 2026; Sprint 2: Dec 28, 2026 – Jan 10, 2027), and specific project risks.
- **How we checked it:** Every member reviewed the generated files against the Week 2 lab checklist, verified all GitHub repository links, collaborator permissions, and Project Board settings, and confirmed `README.md`, `PROCESS.md`, and `TEAM.md` match our actual decisions.
- **What we changed:** Customized all team names (`4-braincells`), Sprint 1 roles (Christian Ezekiel L. Carvajal as Product Owner, Matthew R. Lopez as Scrum Master, Floyd B. Chavez and Jairus John U. Mosomos as Developers), backlog project ideas (**Foundit** and **LineUp**), risk mitigations, and repository/board links to match our real setup.

---

## Entry 2 — Week 2 / Part 7 AI Risk Review (Dec 12, 2026)

- **Tool:** Antigravity
- **What we asked:** Used the exact Part 7 Step A prompt from `Week02_Lab_Activity.pdf` for both **Idea 1 (Foundit)** and **Idea 2 (LineUp)** by pasting each issue's Problem, Users, and Main features and asking for the 8 biggest risks (technical, people, schedule, and legal/privacy) for a 4–5 student team building it in one semester.
- **What it gave us:** 8 categorized risks per idea covering claim fraud, RA 10173 data privacy exposure, image storage limits, concurrent ticket race conditions, staff adoption, exam-week bottlenecks, plus some enterprise-level risks.
- **What was wrong or missing:**
  - The AI exaggerated enterprise/scale risks that do not fit a 4-student, one-semester campus MVP—such as needing multi-region failover for 100,000+ concurrent users, hiring a dedicated Data Protection Officer/legal counsel, 24/7 SLA on-call teams, and PCI-DSS payment gateway audits (LineUp only manages the queue, not cash payments).
  - It also missed concrete campus realities: prank/spam lost-and-found reports or unmoderated photo uploads on **Foundit**, and campus Wi-Fi dead zones/lack of mobile data in registrar/cashier hallways on **LineUp**.
  - It did not initially include our 5-question two-idea process table or Sprint 2 dates in `PROCESS.md`.
- **How we checked it:** We compared every AI-generated risk line by line against Issues `#1` and `#2`, our RA 10173 (Data Privacy Act) lecture checklist, and the `Week02_Lab_Activity.pdf` Parts 4, 5, and 7 rubric, marking each risk `Agree`, `Disagree`, or `Unsure` with a team reason.
- **What we changed:** Updated `PROCESS.md` with the exact 5-question comparison table for Foundit and LineUp, connected our process decision to privacy/safety checks, added explicit Sprint 0/1/2 dates, added both Risk Review tables with team-missed risks, marked our Top 3 risks with concrete mitigations, and documented our RA 10173 privacy safeguards.

---

## Entry 3 — Week 3 / Part 7 AI Estimate Comparison (Dec 19, 2026)

- **Tool:** Antigravity (Gemini)
- **What we asked:** Used the exact Lab 3 Part 7 Step A prompt by pasting the titles and descriptions of 11 Foundit backlog items (`#11`, `#12`, `#14` as the 2-point reference, `#15`, `#16`, `#17`, `#18`, `#19`, `#20`, `#21`, and `#23`) without sharing our team's Planning Poker votes, asking for Fibonacci story-point estimates (`1, 2, 3, 5, 8, 13, 21`) and one reason for each.
- **What it gave us:** Independent story-point estimates for all 10 non-reference items (`#11=3`, `#12=1`, `#15=2`, `#16=2`, `#17=5`, `#18=3`, `#19=1`, `#20=3`, `#21=5`, `#23=3`) with one-sentence technical rationales.
- **What was wrong or missing:** AI underestimated `#20` Staff login (`3` vs our `5`) because it assumed familiar auth scaffolding rather than a four-student team building role-based route guards for the first time, and it underestimated `#12` (`1` vs `2`) and `#15` (`2` vs `3`) by overlooking feed badge/test work and date-range validation edge cases. It also overestimated `#21` (`5` vs `3`) by counting workflow pieces we had already separated into `#18` and `#20`.
- **How we checked it:** Compared every AI estimate side by side against our live Planning Poker results, `SPRINT1.md` capacity (`15` points), `README.md` Planning Reflection, and the GitHub Project Board `Estimate` column, then analyzed the three largest gaps.
- **What we changed:** Documented the full Planning Poker log, the 11-item AI comparison table, and the three biggest gaps in `ESTIMATES.md`. Kept our Sprint 1 estimates unchanged (`15` points) and noted AI's valid atomic-update check for `#21` when it enters Sprint 2.

---

## Team Reflection

Using AI tools during Sprint 0 helped our team draft initial Markdown templates for `README.md`, `PROCESS.md`, and `AI_LOG.md` faster and organize our first two backlog ideas (**Foundit** and **LineUp**) without starting from a blank page. However, the generated drafts included generic placeholder names, leftover template references, and exaggerated enterprise assumptions (like 100,000-user scaling or PCI-DSS payment audits) that did not match our actual four-student scope or course schedule. We still had to manually review every file against the Week 2 checklist, confirm collaborator invitations, check every risk against RA 10173 and campus constraints, and verify our GitHub issue labels and 5-column Project Board (`Backlog`, `To Do`, `In Progress`, `Review`, `Done`) ourselves. Going into Sprint 1, **4-braincells** will keep applying the **"Ask, Check, Own"** rule by treating AI output as a starting draft, verifying every change with peer reviews and automated tests, and taking full responsibility for what we merge into `main`.
