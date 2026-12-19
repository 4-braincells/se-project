# se-project — Team 4-braincells

BSCS 3213L · Software Engineering Laboratory  
**Organization:** `4-braincells` (`https://github.com/4-braincells`)  
**Project Board:** [4-braincells Public Project Board](https://github.com/orgs/4-braincells/projects/2/views/1)

---

## Working Agreement

### Sprint 1 Roles

| Member | GitHub Username | Sprint 1 Role |
|---|---|---|
| **Christian Ezekiel L. Carvajal** | `@Christian-Carvajal` | Product Owner |
| **Matthew R. Lopez** | `@Matthewlopez13` | Scrum Master |
| **Floyd B. Chavez** | `@pu1zly` | Developer |
| **Jairus John U. Mosomos** | `@Jai446875` | Developer |

*Product Owner and Scrum Master roles rotate every sprint.*

### Team Rules

| Question | Our Agreement |
|---|---|
| **Where do we talk?** | Group chat (Messenger) for quick updates; GitHub issues and Pull Requests for tasks and decisions. |
| **When do we meet?** | Daily Scrum check-in on group chat every weekday by 9 PM, plus sprint planning/review on lab day. |
| **How fast do we reply?** | Within 24 hours on school days. |
| **How do we decide?** | Discuss first, then majority vote. The Product Owner breaks ties on backlog priorities. |
| **What if someone can't finish a task?** | Tell the Scrum Master at least 2 days before the deadline so the team can help or reassign it. |
| **What if someone stops contributing?** | The team talks to the member privately first, documents the issue, and informs the instructor if nothing changes. |

---

## Definition of Done

A task or increment moves to **Done** only when all of these checkable items are met:
- [ ] Meets the acceptance criteria written in the issue
- [ ] Reviewed by at least one other team member
- [ ] All tests pass without errors
- [ ] No passwords, tokens, or personal data in the code
- [ ] `README.md` or related docs updated if anything changed
- [ ] AI tool usage recorded in `AI_LOG.md`

---

## Project Ideas (Backlog)

1. **Foundit** — Campus Lost & Found Item Recovery ([Issue #1](https://github.com/4-braincells/se-project/issues/1))
2. **LineUp** — School Office Service Queue Organizer ([Issue #2](https://github.com/4-braincells/se-project/issues/2))

---

## Team Reflection

1. **Which Agile value from the Manifesto will be hardest for your team, and why?**
   Customer collaboration over contract negotiation will probably be hardest for us. Getting busy students and office staff to reply quickly for interviews and testing takes real effort during class weeks. We plan to schedule short, clear check-ins early so feedback arrives before each sprint ends.

2. **Which risk did the AI get wrong or exaggerate, and how did you know?**
   Early AI drafts warned about generic enterprise-level issues and filled in placeholder team details that did not match our four-person student project. We caught that right away when we compared the output against our actual scope, real schedule, and the Week 2 rubric.

3. **What will your Scrum Master do if a task is stuck in In Progress for too long?**
   Matthew will check in with the assigned member directly to find out what is blocking the work. If the blocker is technical, he will pair that member with another developer or split the issue into smaller steps. If it still puts the sprint goal at risk, the team will adjust priorities during our next check-in.

---

## Planning Reflection

1. **Which estimate is your team least sure about, and why?**
   We are least sure about `#17` (Photo upload: Reporter can attach a compressed photo to a report) because none of us have built client-side image compression with free-tier storage limits in production before. Extra work like MIME validation, resize performance, and storage quotas could easily push the effort higher once coding starts. We plan to run a small upload spike first before committing photo uploads to a sprint deadline.

2. **Which risk in your register worries you most, and what will its owner do this sprint?**
   Risk #1 (exposure of personal data such as student IDs, contact details, or unblurred ID photos under RA 10173) worries us most because even one public leak harms real students during a campus pilot. As the risk owner, Christian will build the RA 10173 privacy notice (`#19`) in Sprint 1 and review every pull request that renders item or claim data. He will also enforce automated tests to confirm that public pages and API responses strip all private contact fields.

3. **If Sprint 1 falls behind, what will your team cut or change first?**
   If Sprint 1 falls behind mid-sprint, we will move `#16` (standalone item detail polish) or secondary search refinements back to the Product Backlog first while protecting the core reporting, browsing, claim submission, and RA 10173 notice flow. We will keep our Definition of Done intact (peer review, passing tests, and zero PII leaks) instead of shipping rushed or untested code on the final night.
