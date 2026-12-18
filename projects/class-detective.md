---
layout: project
type: project
image: img/class-detective/class-detective-square.png
title: "Class Detective"
date: 2026
published: true
labels:
  - Next.js
  - TypeScript
  - PostgreSQL
  - Prisma
summary: "A web app that shows UH students which courses they are eligible to take and lets them plan semesters with friends. I built much of the backend."
---

<img class="img-fluid rounded border" src="../img/class-detective/friend-page.png" alt="Class Detective page comparing two friends' weekly schedules, with shared classes and shared downtime marked">

*Two friends comparing their Spring 2027 schedules. Purple marks a class they share, and tan marks time they are both free.*

## The problem

Every semester, University of Hawaiʻi students find a course they want, then discover they are missing a prerequisite. Checking one course means reading the catalog text and comparing it against a transcript by hand. Class Detective does that comparison for you. You upload your transcript, browse courses, and see which ones you can take. You can also build a semester plan on a weekly calendar and compare it with a friend's.

Four of us built it over three milestones in ICS 314, the software engineering course at UH Mānoa: Jenna Harrison, John Leevi Domingo, Charles Thompson, and me. It runs on Next.js, React, TypeScript, Tailwind CSS, Prisma, and PostgreSQL.

## What I contributed

Most of my work was on the backend:

* **Accounts and login.** I wrote the first version of registration, login, and sessions. Passwords are stored as salted hashes, so the database never holds the password itself.
* **The database.** I moved accounts and course plans into a hosted PostgreSQL database through Prisma, and connected a separate test database to GitHub Actions.
* **The transcript format.** I defined the JSON structure the rest of the app reads and wrote the first CSV converter that produces it.
* **Friends and plan sharing.** I built friend codes, friend requests, and per-semester sharing. A friend sees a plan only if you choose to share it.
* **Instructor ratings.** I added Rate My Professors ratings to the course list and planner.

<img class="img-fluid rounded border" style="max-height: 700px" src="../img/class-detective/planner.png" alt="Class Detective course planner with three Spring 2027 courses on a weekly calendar">

*The course planner. Plans save to the PostgreSQL storage I set up.*

## What I learned

The hardest task was connecting login to PostgreSQL. I estimated 8 hours and spent 18, because the job also included a change of database provider, secrets for the test database, and browser tests that broke along the way. I now treat setup as its own task with its own estimate.

I also learned how much a shared data format matters. My teammates' prerequisite checker and PDF converter both depended on the transcript structure, so the three hours I spent planning and discussing field names were worth more than the two I spent typing them.

You can [try Class Detective](https://class-detective.vercel.app/) yourself. To read the user guide or find the source code, visit the [Class Detective organization page](https://class-detective.github.io/).
