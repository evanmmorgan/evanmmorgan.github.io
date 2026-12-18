---
layout: essay
type: essay
title: "I Was Off by Eight Hours, and One Task Did It"
# All dates must be YYYY-MM-DD format!
date: 2026-12-13
published: true
labels:
  - Software Engineering
  - Effort Estimation
  - Project Management
---

Class Detective is a Next.js web app that helps University of Hawaiʻi students find courses they're eligible for, plan semesters, and compare schedules with friends. Our team of four built it over three milestones. My work centered on the backend: account creation, the transcript JSON format and CSV converter, moving accounts and course plans into PostgreSQL with Prisma, and the friends and plan-sharing features.

For every task, I wrote down how long I thought it would take, then tracked how long it did. An *issue* below is one tracked task, and M1 to M3 are our three milestones:

| Milestone | Issue | Task | Estimated (hrs) | Coding (hrs) | Non-coding (hrs) | Actual total (hrs) |
|---|---|---|---|---|---|---|
| M1 | #7 | Backend Account Creation | 8 | 8 | 1 | 9 |
| M1 | #8 | Define Transcript JSON Structure | 3 | 2 | 3 | 5 |
| M1 | #14 | Transcript CSV to JSON | 4 | 3 | 1 | 4 |
| M2 | #38 | Connect Login and Registration to PostgreSQL | 8 | 15 | 3 | 18 |
| M2 | #40 | Implement Course Plan Database Storage | 10 | 5 | 2 | 7 |
| M3 | #60 | Connect Friends List to PostgreSQL | 3 | 2 | 1 | 3 |
| M3 | #95 | Link Friend Code to PostgreSQL | 1 | 1 | 0.5 | 1.5 |
| M3 | #96 | Rate My Professors Integration | 5* | 1 | 1 | 2 |
| M3 | #62 | Add Persistent Plan Sharing | 2 | 2 | 0.5 | 2.5 |
| | | **Total** | **44** | **39** | **13** | **52** |
{:.table .table-sm}

*\*Jenna estimated #96 before it was reassigned to me.*

Overall I underestimated by 8 hours, or about 18%. By milestone, M1 came in at 18 hours against 15 estimated, M2 at 25 against 18, and M3 at 9 against 11.

## Guessing from coursework

I had about 24 months of software development experience going in, mostly in classes. I had never built a full-stack app with a hosted database, so for M1 I had no direct history to draw from. I estimated by picturing the steps and comparing each task to the closest thing I'd done in coursework. Account creation looked like the biggest unknown, so I gave it 8 hours. Defining a JSON structure and writing a CSV converter looked like small, familiar data-handling jobs, so they got 3 and 4.

From M2 on, I had my own numbers to compare against. Backend account creation in M1 took 9 hours against an 8-hour estimate, which told me that 8 was a reasonable size for a backend task touching authentication. I used it as the baseline for #38, connecting login and registration to PostgreSQL. Course plan storage (#40) involved a new data model plus saving and loading, so I sized it a little bigger at 10.

By M3 I relied on the fact that the database setup was already done. Connecting the friends list and friend codes reused the Prisma patterns I'd built in M2, so I kept those estimates small (3 and 1 hours).

## Bad estimates still helped

My individual estimates were off by an average of about 40% per task. Writing them down was still worth it.

**It made me break work into tasks I could finish.** In M1, writing an estimate for "transcripts" forced me to split it into defining the JSON structure (#8) and writing the CSV converter (#14). The structure had to exist before the converter could target it. I committed the JSON definition and the converter about 40 minutes apart on November 12 because the split made the order obvious.

**It showed where the uncertainty was.** The JSON structure was the only M1 task where non-coding time (3 hours) beat coding time (2 hours). Deciding on field names and the shape of a semester record took discussion with the team, since Jenna's prerequisite checker and Leevi's PDF converter both had to read it. Estimating it ahead made me notice it was a design task, not a typing task.

**It helped the team balance work.** Every team member estimated their own issues on a shared sheet, so we could see who was carrying what. In M3, the Rate My Professors integration (#96) was estimated at 5 hours by Jenna and then reassigned to me. Without the estimate, nobody would have known how much work was moving.

**It flagged the one task that went badly.** #38 was estimated at 8 hours and took 18. Without the number in front of me, I would have said the task felt slow. With it, I could see that the task had taken more than twice as long as I planned.

## One task caused nearly all of the error

The main thing tracking showed me was that my error was not spread evenly. One task caused nearly all of it.

If I remove #38, my estimates total 36 hours and my actuals total 34. I was close on everything else. #38 alone was 10 hours over. Looking at my commits for that issue on November 30 explains why. I first connected registration and login to a Neon-hosted PostgreSQL database, then had to wire test database secrets into GitHub Actions, then switched the project to Prisma, then fixed Playwright tests that broke against the new setup. My estimate assumed one database integration. The real work was an integration, a provider switch, and a CI change.

That changed how I estimated afterward in two ways:

- **I estimated reused work lower.** #40 came in at 7 hours against an estimate of 10, because #38 had already set up Prisma and the database connection. In M3 I estimated the friends tasks low for the same reason, and they landed within half an hour of the estimate.
- **I kept tasks small.** My M2 tasks were 8 and 10 hours. My M3 tasks were all 5 hours or less. Smaller tasks had smaller misses: my M3 estimates were off by 4 hours total across four tasks, and 3 of those hours came from a task someone else estimated, compared to 13 hours across two tasks in M2.

Tracking also split coding from non-coding time. Across the project, 13 of my 52 hours (25%) were non-coding: planning, team discussion, and documentation. I didn't plan for that in M1 and it showed up in the JSON structure task.

## How far to trust my numbers

For coding time, I checked my start and end times for each work session and rounded to the nearest half hour. For non-coding time, I made a best guess after finishing each task. I entered both into our team's shared Effort Estimation spreadsheet, which had separate columns for coding and non-coding hours per issue.

My coding numbers are reasonably accurate, probably within about half an hour per task. My non-coding numbers are rougher, and I'd trust them less. A few known weaknesses:

- **Rounding.** Every coding entry is rounded to 0.5 hours. Over nine tasks, that alone can shift the total by a couple of hours either way.
- **Non-coding time was guessed after the fact.** Time spent in team discussions, reading documentation, and thinking through a problem away from the computer is easy to forget. My 13 non-coding hours are likely low.
- **Overlapping tasks.** On November 30 I worked on #38 and #40 in the same day. I committed the course plan storage at 5:58 PM and was still fixing Prisma and Playwright issues for #38 that night. Some hours could have landed in the wrong issue.
- **Fixes after a task closed.** On December 7 I committed a fix to sharing permissions 33 minutes after finishing plan sharing. Small follow-up fixes like that may not have made it into the sheet.

Overall I think my totals are within about 10 to 15% of the real time, and probably on the low side.

## What I would change next time

1. **Use a timer for every session, including non-coding work.** A tool like Toggl would replace end-of-task guessing for meetings, docs, and reviews, which were my least accurate numbers.
2. **Separate setup from feature work.** #38 should have been two or three issues: database provider setup, CI test database configuration, and the login and registration connection. Each would have been easier to estimate, and the provider switch would have been visible as its own cost.
3. **Add a buffer for first-time tools.** My biggest miss was the first time I used Prisma and a hosted Postgres database. Next time, any task built on a tool I haven't used gets an extra 50% on its estimate.
4. **Re-estimate partway through.** When #38 passed 8 hours I kept going. I should have stopped, written a new estimate, and told the team so they could plan around it.
5. **Track one issue at a time.** Logging hours per issue as I switch, instead of splitting a day afterward, would fix the overlap problem from November 30.

## AI usage

I did not use AI tools for estimating or tracking effort. I used Claude (Anthropic) to revise the headings and wording of this essay.
