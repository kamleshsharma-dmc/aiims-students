# aiims-students

PG students academic portal: clickable prototype of **Module 1, Student Thesis Management**.

Open `Student thesis portal.html` in a browser. Everything runs in the page with sample data saved in the browser (localStorage). There is no server.

## Demo login

Student: `student@hospital.example` / `thesis123` (Dr. Ananya Rao, at committee review).

- New student registration: enrolment number `PG2026-0201` or `PG2026-0207` (on the sample Dean's list), email code `135790`.
- Password reset code: `112233`.
- Public certificate check: `#verify/K7Q2-M9XD`.

This version shows the student side only. Steps done by the guide, committee or Academic section are moved forward with "Demo only" buttons on each step.

## Workflow (10 steps)

1. Registration (enrolment number checked against the Dean's list, email verification)
2. Thesis submission (title, description, department, guide, co-guide, protocol and presentation)
3. Committee review (Committee A/B/C, conflict-of-interest declaration, checklist, comments linked to versions, reviewers anonymous to students)
4. Presentation (date, outcome, final comments)
5. Revised protocol (configurable countdown, default 15 days)
6. RRB approval
7. IEC approval
8. Progress reports (six-monthly, reviewed by the guide)
9. Final submission (online, then hard-copy receipt and date)
10. Completion certificate (IEC approval recorded, PDF with QR code, public verification page)


`vercel.json` adds security headers to the deployed site.
