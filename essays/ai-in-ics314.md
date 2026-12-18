---
layout: essay
type: essay
title: "What I Handed Off and What I Kept"
# All dates must be YYYY-MM-DD format!
date: 2026-12-15
published: true
# draft: true keeps this page online at its address but leaves it out of the essay list.
draft: true
labels:
  - Software Engineering
  - AI
  - Reflection
---

## I. Introduction

AI tools changed what a student can produce in an afternoon. You can paste an assignment prompt into a chat window and get back a working function, a full essay, or a list of every ESLint error in your file. In most classes that raises questions about cheating. In software engineering it raises a harder question, because professional developers now use these same tools on the job. The skill a course has to teach shifts from "can you write this code" toward "can you tell whether this code is right, and fix it when it isn't."

The AI tools I used in ICS 314 were:

* **Claude** (Anthropic), in the chat interface, for explaining concepts, outlining essays, and drafting text.
* **Claude Code**, which runs in the terminal and can read and edit files in a project directly.

A few concepts matter for how I used them. These tools are large language models: they predict likely text based on what you give them. That means the quality of the answer depends on the context in the prompt. It also means they can produce confident, wrong answers, often called hallucinations. Agentic tools like Claude Code add another layer. They can run commands and change files, so a mistake lands in your code instead of in a chat window.

My portfolio turned out to be a useful record for this essay. Every essay I wrote this semester ends with a note on AI use. Reading those notes in order shows a clear trend, and I come back to it below.

## II. Personal Experience with AI

### 1. Experience WODs (e.g. E18)

Experience WODs are where I worked through new material the first time, and I mostly did them myself. The value of a WOD is the timer: you repeat it until you can finish in Rx time. Early in the semester, the WindChill quiz went badly. I couldn't finish and used the wrong formula. A week later I finished the cornhole scoring quiz with five minutes to spare. That improvement came from repetition, and it's the clearest evidence I have of TypeScript sinking in.

### 2. Practice WODs

When I got stuck on a practice WOD, I usually watched the screencast solution. The screencast shows the steps in the order a person actually takes them. I also used practice WODs to figure out how to prompt for the in-class version, since I knew I'd be using AI there.

### 3. In-class WODs

I used AI on almost every in-class WOD. My usual prompt pasted the instructions in directly, in the form "Write a function using TypeScript and Underscore that implements the following instructions: <WOD instructions here>". Then I read the output, ran it, and fixed what didn't match.

The benefit was clear: I finished in time and usually got a working answer. The cost was that the result told the instructor less about what I could write on my own. When the AI misread an instruction or used a different approach than the course taught, I had to understand the code fast enough to fix it under the timer. That part was real skill, and I got better at it as the semester went on. Writing code from a blank file is the part I practiced less.

### 4. Essays

This is where I used AI the most, and my essay notes show the use growing over the semester:

| Essay | Date | AI use noted in the essay |
|---|---|---|
| Reflecting on Smart Questions | Sept 10 | Claude helped outline and review drafts. Question selection, analysis, and writing were mine. |
| ESLint and learning JavaScript | Sept 24 | Claude Code outlined it. All content and ideas were mine. |
| UI Frameworks | Oct 10 | Claude wrote it from the assignment prompt. I reviewed and edited it. |
| Design Patterns | Dec 9 | Claude generated the first draft, code explanations, and diagram. |
| Effort Estimation | Dec 13 | No AI for estimating or tracking effort. |

In September I used AI for structure. A typical prompt was "Give me an outline for an essay about my first experience with ESLint and what coding standards taught me about JavaScript." The outline saved me maybe 20 minutes of staring at a blank page, and everything inside it was mine. By October I was giving Claude the whole assignment prompt and editing what came back.

The benefit was speed. The cost showed up when I compare the essays. The ESLint essay has my own example of `[] == false` returning true and my honest complaint about the newline-at-end-of-file rule. I still remember both. I remember far less of the UI Frameworks essay, because I edited it instead of thinking through it. The effort estimation essay, where I worked from my own spreadsheet and commit history, is the one I'm most confident I could defend in person.

### 5. Final project (Class Detective)

Class Detective is our team's Next.js app for helping UH students find courses they're eligible for. My work was on the backend: account creation, the transcript JSON format and CSV converter, the move to PostgreSQL with Prisma, and the friends and plan-sharing features.

The hardest task was issue #38, connecting login and registration to PostgreSQL. I estimated 8 hours and it took 18, because it turned into a Neon database setup, a switch to Prisma, GitHub Actions secrets for a test database, and fixing Playwright tests that broke. When the Playwright tests started failing in GitHub Actions, I pasted the error into Claude and asked "My Playwright tests pass locally but fail in GitHub Actions after switching to Prisma. What could cause this?" It gave me a list of likely causes, and a missing database environment variable in CI was near the top. That pointed me in the right direction. Its suggestions for setting up the Prisma client were less useful, because they didn't match the Next.js template our project started from, and I spent time undoing changes that didn't fit.

### 6. Learning a concept or tutorial

I used Claude to explain concepts when the course reading didn't click. Before the design patterns essay I asked "Explain the Observer pattern using React's useSession hook as the example." Tying the concept to code I already had in front of me worked better than a generic textbook example. The risk is that a clear explanation feels like understanding. I only knew I understood the Observer pattern when I found it in our own navbar code.

### 7. Answering a question in class or in Discord

I did not use AI to answer questions in class or on Discord. When someone asks a question in Discord, they want an answer from a person who has hit the same problem in our setup. A pasted AI answer might be generic or wrong for our course's versions of Next.js and ESLint, and if it was wrong I would have put my name on it.

### 8. Asking or answering a smart question

I did not use AI to write smart questions. Writing one is the debugging. Raymond's guidelines make you state the expected behavior, the actual behavior, the exact error, and what you already tried. More than once, that process answered my question before I posted it. An AI could format the question, but it would skip the part that helps.

### 9. Coding examples

When we covered Underscore, I asked "Give an example of using Underscore .pluck on an array of student objects." This was one of the most useful cases. A short example shows the syntax faster than reading API docs, and the example is easy to check: you run it and see whether the output matches.

### 10. Explaining code

When I read code a teammate wrote, I sometimes pasted it into Claude and asked "Explain what this function does step by step and what it expects as input." Explanations were helpful for code someone else wrote. They were less reliable when the code depended on files the AI couldn't see, because it filled in the gaps with guesses.

### 11. Writing code

For code that mattered to my grade or my team, I wrote it myself and used AI for small pieces. The cost of AI-written code is that you have to read it as carefully as a teammate's pull request, and you understand it less than code you wrote. In a team project, that matters: if my Prisma code broke, I was the one who had to fix it at night.

### 12. Documenting code

I used AI the least here. Our comments and README needed to describe our specific decisions, like why the transcript JSON had the shape it did. Jenna's prerequisite checker and Leevi's PDF converter both had to read that format, and the reasons came from team discussions an AI never saw.

### 13. Quality assurance

I tried prompts like "Fix the ESLint errors in this file: <code>" early on, but for ESLint I mostly didn't need AI. Running `eslint --fix` handles most formatting errors automatically, and the rest, like replacing `==` with `===`, taught me something when I fixed them by hand. AI was more useful for errors without a clear message, like a test that passes locally and fails in CI.

### 14. Other uses

I used Claude Code for work on this portfolio site, which is a Jekyll site hosted on GitHub Pages. It helped with Markdown formatting and Jekyll front matter, which are easy to get slightly wrong and easy to check by looking at the built page.

## III. Impact on Learning and Understanding

AI helped me most when I already knew enough to check its answer. Asking for an Underscore example or an explanation of a pattern was fast and low risk, because I could test the result right away.

It hurt my learning when it replaced the thinking step. The clearest evidence is my own essays. I can explain the ESLint `eqeqeq` rule and my effort estimation numbers without notes, because I worked them out myself. My memory of the essays Claude drafted is thinner, even though those essays read more smoothly.

The skill AI pushed me to develop was review. Reading AI output critically is real work: checking that code matches our project's versions, that an explanation matches what our code actually does, and that a draft says what I actually think. That is close to the code review skill professional developers need.

## IV. Practical Applications

Before ICS 314, I worked on an AI project at the 2025 Google AI Hackathon. My team built a chatbot in Unity that teaches people about Hawaiian green sea turtles, and we won first place in the Unity section. Building it showed me the other side of these tools. A chatbot answers confidently whether it's right or wrong, so we had to think about what information it should rely on and how to keep its answers about turtles accurate.

In real software work, AI is effective for boilerplate, for explaining unfamiliar code, and for finding the cause of an error message. It is weaker on problems that depend on a project's specific setup. Our 18-hour database task was mostly configuration across Neon, Prisma, GitHub Actions, and Playwright. Each tool's docs were fine on their own. The hard part was how they fit together in our repository, and that context is exactly what a chat window doesn't have.

## V. Challenges and Opportunities

**Challenges I ran into:**

* **Confident wrong answers.** AI suggestions sometimes targeted a different version of a library than the one our project used.
* **Missing context.** In a multi-file Next.js project, the AI only knows the code you paste. Its fixes can break things it never saw.
* **Editing is not writing.** Reviewing an AI draft is faster than writing, and I learned less from it.
* **Unclear limits.** It wasn't always obvious where "using AI to learn" ended and "using AI to skip learning" began.

**Opportunities:**

* Teach AI review as a skill. A WOD could hand students AI-generated code with a subtle bug and time how long it takes them to find and fix it.
* Ask students to submit their prompts with assignments. Writing a good prompt requires the same precision as a smart question.
* Use agentic tools like Claude Code in the final project, with the expectation that every AI-written change goes through the same pull request review as human code.

## VI. Comparative Analysis

| | Traditional (WODs, screencasts, Discord, office hours) | AI-enhanced |
|---|---|---|
| **Engagement** | Timed WODs kept me focused and showed real progress. | Instant answers kept me moving, but made it easy to stop thinking too early. |
| **Knowledge retention** | Strong. I still remember what I struggled through. | Weaker when AI did the main work, fine when it only explained or gave examples. |
| **Practical skill** | Builds the ability to write code from scratch under pressure. | Builds the ability to direct and review AI output, which the job market now expects. |
| **Feedback speed** | Slow. Waiting for a TA or a Discord reply. | Immediate, available at 2 AM. |
| **Accuracy** | High. Course material matches our setup. | Variable. Depends on context and version. |

The WOD system is the strongest traditional piece of this course. With AI allowed in class, it now measures two things: whether you can get working code fast, and whether you understand the code well enough to fix it. The practice WODs I did myself built the second skill. The in-class WODs where I used AI tested it.

## VII. Future Considerations

AI tools will keep getting better at writing code, and agentic tools that edit whole projects are already here. The future version of this course probably spends less time on syntax and more on design, review, testing, and knowing when an answer is wrong.

Three things need work. Courses need clear rules about which assignments allow AI, so students don't have to guess. Assessments need to measure understanding even when AI is available, for example by asking students to explain or modify the code they submit. And students need to learn the basics without AI first, because you can't review code you couldn't have written.

## VIII. Conclusion

Looking back at my own essay notes, my AI use grew from outlines in September to full drafts by October. I also used AI on almost every in-class WOD. The work I learned the most from was the work I did myself: the practice WODs, the ESLint fixes, and the effort estimation analysis built on my own data. AI helped most as a fast tutor for examples and explanations, and least as a replacement for thinking.

My recommendations for future versions of ICS 314:

1. Keep some WODs AI-free. When AI is allowed on every WOD, it's hard to tell how much a student can write on their own.
2. Add exercises where students review and fix AI-generated code.
3. Require a short AI usage note with every assignment, like the ones I wrote this semester. Writing them made me notice how much I was handing off.
4. Encourage students to do the first version of a new skill without AI, then use AI to go faster once they can check its work.

## AI Usage

I used Claude (Anthropic) to draft this essay from the assignment prompt and the content of my existing portfolio essays. I reviewed it against my own experience before posting.
