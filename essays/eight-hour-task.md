---
layout: essay
type: essay
title: "The Eight-Hour Task That Took Eighteen"
# All dates must be YYYY-MM-DD format!
date: 2026-12-18
published: true
labels:
  - Software Engineering
  - Agile Project Management
  - Configuration Management
  - Ethics
---

On November 30, I set out to connect a login page to a database. I had estimated eight hours for the whole task. It took eighteen.

The login code was never the problem. I changed database providers partway through. The automated tests needed a database of their own, with its own passwords. Then tests for pages I thought I had left alone began to fail. By that night I had made a string of commits with names like "Fix" and "Fix playwright test."

The project was Class Detective, a web app that tells University of Hawaiʻi students which courses they are eligible to take. Four of us built it. Looking back, very little of what got us to the end was specific to the web. Three ideas did most of the work: splitting a project into small tracked tasks, keeping a history of every change, and thinking about who gets hurt if you are careless. You could use all three on a project with no web page in it.

## Small tasks with names on them

**Agile project management** is a family of methods for building something in short cycles. You plan a little, build a little, show it to someone, and adjust, instead of writing one large plan at the start and hoping it holds.

Our team used a style called **issue-driven project management**. An *issue* is a written description of one task. Ours followed a few rules:

* Every piece of work gets an issue.
* Every issue has one owner.
* An issue should be small enough to finish in a few days.
* Issues live on a board where the whole team can see what is waiting, in progress, and done.
* Issues are grouped into *milestones*, which are deadlines with something working to show. We had three.

The third rule is the one I broke. "Connect login and registration to PostgreSQL" looked like one issue. It was really three: set up the database, give the automated tests their own copy, and connect the login page. Had I written three issues, my teammates would have seen the first one run long on day one. They saw a single card that sat in progress.

Nothing in those rules mentions code. Suppose you are organizing a fundraiser concert. "Book the venue" is an issue with one owner and a clear finish line. "Handle the venue" is not, because it hides the deposit, the insurance form, and the sound check. The board would show you on Monday that nobody owns the insurance form, while there is still time to fix it.

The style has limits. It suits a small team whose work divides into pieces that can be finished separately. It suits a job like pouring a foundation less well, where the order is fixed and you cannot adjust after the concrete sets.

## A history you can trust

**Configuration management** means controlling the changes to everything a project is made of, so you always know which version you have, who changed it, and how to get an earlier one back. For software, the usual tool is **Git**, which records each set of changes as a *commit*. People work on separate *branches*, which are parallel copies of the project, and *merge* them into the shared version when the work is ready.

Our repository has more than 90 merges from four people in under two months. Without branches, we would have been overwriting each other's files every day.

What surprised me during the eighteen-hour task was how much of a project is not code. The login page worked on my laptop because my laptop had the right database address in a settings file. The test server did not have that file, and it shouldn't have, because the file contains passwords. So configuration management also has to answer questions like these:

* Which settings does this project need, and where is each one kept?
* Which secrets must stay out of the shared history?
* If the database layout changes, how does everyone else's copy change the same way?

For the last one we used *migrations*, which are small numbered scripts that each make one change to the database. Run them in order and any empty database ends up identical to ours.

The same thinking applies well outside of web apps. A robotics team needs to know which version of the control software is running on which robot, and with which sensor calibration. A research lab needs to know which version of a data set produced the graph in its paper. Anyone who has received a file called `final_v2_REAL.docx` has seen what happens without it.

## Who gets hurt if this goes wrong

**Ethics in software engineering** asks what you owe the people affected by your software, including the ones who never read your privacy policy.

Our app asks students to upload a transcript. A transcript lists every class you failed. Nobody would have noticed if we had stored the entire file, but our team decided to keep only the course records needed to check eligibility. The app reads the file on the student's own device, and the student's name and ID number are not saved.

My part was accounts and friends, and each one came with a similar choice. I could have stored passwords as plain text and login would have worked exactly the same. I stored a *salted hash*, which is a scrambled version that cannot practically be reversed, so a stolen database would not hand over anyone's password. When I built friend connections, I kept "we are friends" separate from "you may see my schedule." A schedule says where a person will be at 10:30 every Tuesday. You should have to choose to share it, one semester at a time.

None of these choices shows up in a demo. That is why they are ethical questions as well as technical ones: you can skip them and nobody will complain until the day something goes wrong. The [ACM Code of Ethics](https://www.acm.org/code-of-ethics), a widely used standard for computing professionals, tells its members to collect only the personal information they need. A hospital scheduling system, a fitness tracker, and a video game with a chat window all face the same question we did.

## What I am taking with me

Next semester's project may not be a website. It might be firmware, a game, or a script that only I will run. I expect to forget some Next.js. I plan to keep these habits:

1. If a task has the word "and" in it, split it into two issues.
2. Before writing a feature, list the settings and secrets it needs and decide where each one lives.
3. Before storing a piece of information about a person, say out loud why you need it.

I still estimate badly the first time I use a new tool. The difference now is that I would find out at hour three, and so would my team.

## AI usage

I used Claude (Anthropic) to draft this essay from my project's commit history, my effort tracking data, and the assignment topics. I reviewed and edited it before publishing.
