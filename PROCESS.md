# Software Process & Governance — Team 4-braincells

**Course:** BSCS 3213L · Software Engineering Laboratory  
**Repository:** [4-braincells/se-project](https://github.com/4-braincells/se-project)  
**Project Board:** [4-braincells Public Project Board](https://github.com/orgs/4-braincells/projects)  

---

## 1. Process Choice

**Chosen Model:** **Scrum with DevOps habits** (2-week sprints, 5-column GitHub Projects board, Pull Request reviews, and automated tests).

**Why It Fits:**
- Our requirements are still evolving as we narrow down our project scope (between **Foundit** and **LineUp**) and prepare to interview real users.
- Short, time-boxed 2-week sprints let us deliver usable increments early, gather continuous feedback from users and instructors, and adjust priorities without wasting effort on the wrong features.
- Combining Scrum with lightweight DevOps practices (branching, PR peer reviews, automated test runs, and clear documentation updates) keeps `main` stable and makes collaboration across all four team members predictable.

---

## 2. Sprint Dates & Cadence

| Phase / Sprint | Dates | Focus & Goals |
|---|---|---|
| **Sprint 0 (Setup & Planning)** | Dec 10 – Dec 12, 2026 | Form team (`4-braincells`), assign Sprint 1 roles, set up GitHub org/repo & 5-column Project Board, add 2 backlog project ideas, and publish `README.md`, `PROCESS.md`, `TEAM.md`, and `AI_LOG.md`. |
| **Sprint 1 (2-Week Sprint)** | Dec 14 – Dec 27, 2026 | Select final project idea, interview 2–3 real users, refine top Product Backlog items, and build + verify the first usable MVP increment. |

### Sprint 1 Scrum Events
- **Sprint Planning:** Dec 14, 2026 — Pick the winning project idea, refine Sprint Backlog items from `Backlog` into `To Do`, and assign owners.
- **Daily Check-in:** Daily (async or short group chat sync) — Share progress, surface blockers early, and keep the GitHub Project Board current.
- **Sprint Review:** Dec 27, 2026 — Demonstrate the completed Sprint 1 increment against the Definition of Done and gather feedback.
- **Sprint Retrospective:** Dec 27, 2026 — Reflect on team workflow, AI usage (`AI_LOG.md`), and process improvements before rotating roles for Sprint 2.

---

## 3. Definition of Done (DoD)

Consistent with our [README.md](./README.md), a task or product increment may move to **Done** on the GitHub Project Board only when all of the following are met:

- [ ] **Peer Review:** Code is reviewed and approved by at least one teammate via Pull Request (or peer check for docs/setup).
- [ ] **Automated Tests:** Automated tests (`pytest` or the project test suite) run and pass without errors.
- [ ] **Clean Integration:** Changes are merged cleanly into `main` with no broken builds or unresolved merge conflicts.
- [ ] **Documentation Updated:** Relevant project documentation (`README.md`, `TEAM.md`, `PROCESS.md`, and `AI_LOG.md`) is updated to reflect the changes.
- [ ] **Code Ownership:** All AI-assisted code or content follows the **"Ask, Check, Own"** rule and is verified by the author before merging.

---

## 4. Initial Risk Review

| # | Risk | Likelihood | Impact | Mitigation Plan |
|---|---|---|---|---|
| 1 | **Unclear or changing user requirements** | Medium | High | Interview 2–3 real target users before starting Sprint 1 implementation, validate backlog stories early with the Product Owner, and keep sprints short (2 weeks) so priorities can adapt. |
| 2 | **Merge conflicts or broken `main` branch** | Medium | High | Work on feature branches, always run `git pull origin main` before starting or pushing, require Pull Request reviews, and run tests before merging. |
| 3 | **Unverified AI-generated code or hallucinations** | Medium | Medium | Strictly follow **"Ask, Check, Own"**: inspect every generated line, write unit tests before trusting AI output, and log AI tool usage honestly in `AI_LOG.md`. |
| 4 | **Schedule slips or uneven workload across members** | Medium | Medium | Break work into small, clear issues tracked across the 5-column GitHub Project Board (`Backlog`, `To Do`, `In Progress`, `Review`, `Done`) with explicit Sprint 0/1 owners and daily check-ins. |
| 5 | **Scope creep on the MVP** | High | Medium | Focus Sprint 1 strictly on core MVP features defined in the selected project issue and defer nice-to-have enhancements to future sprints. |
