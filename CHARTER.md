# Project Charter: Foundit

## Vision
For college students, faculty, and campus security personnel who struggle to recover or return misplaced belongings scattered across unrelated group chats and guard desks, Foundit is a web-based campus lost-and-found recovery app that centralizes item reporting, structured search, and privacy-safe claim verification. Unlike informal Messenger posts and handwritten guard logbooks, it keeps every lost and found record searchable in one place while masking personal details until ownership is verified.

## Users
- College students who lose or find personal belongings inside classrooms, computer labs, and common campus areas (to confirm details after Sprint 0 interviews)
- Faculty members and lab staff who collect unattended items left in rooms after class (to confirm after Sprint 0 interviews)
- Campus security personnel and lost-and-found desk staff who store found items and verify claimant identity before release (to confirm after Sprint 0 interviews)

## MVP scope
In scope:
- Submit a lost or found item report with title, category, campus location, date, description, and optional compressed photo
- Browse, search, and filter active lost and found listings by keyword, category, campus building/room, and date range
- Submit an ownership claim using a private distinguishing detail (hidden from public listings) with an RA 10173 privacy consent notice
- Staff/admin review queue to approve or reject claims, verify physical handoff, and update report status (`Open`, `Claim Pending`, `Claimed`)
- Basic report moderation so staff can hide duplicate, prank, or inappropriate posts and redact sensitive ID photos

Out of scope (for now):
- Real-time in-app chat or direct messaging between finder and claimant
- AI image similarity matching or automated OCR scanning of ID cards
- Native Android or iOS mobile applications (MVP is mobile-friendly responsive web only)
- Automated SMS gateway alerts or third-party courier/delivery handoff integration

## Success criteria
- At least 5 real campus users (students or faculty) can submit a lost or found report and locate a matching item through search filters in under 2 minutes without staff assistance.
- At least 3 simulated or real claim handoffs complete the full lifecycle (`Open` -> `Claim Pending` -> `Claimed`) while exposing zero unmasked student IDs, phone numbers, or email addresses on public pages.
- 100% of automated backend validation, privacy-masking, and claim-status transition tests pass before Sprint 2 demo.

## Constraints
- Deadline: January 10, 2027 (end of Sprint 2 per `PROCESS.md`)
- Team: 4 members (Christian Ezekiel L. Carvajal, Matthew R. Lopez, Floyd B. Chavez, Jairus John U. Mosomos), roughly 6 to 8 hours per week each around regular class and exam schedules
- Tools: Responsive web application (HTML/CSS/JavaScript frontend, Python/Flask or Node/Express backend with SQLite/PostgreSQL database; confirm final stack during Sprint 1 kickoff), GitHub + GitHub Projects, automated tests (`pytest` or `vitest`), free student hosting tier (Render/Vercel/Supabase)
