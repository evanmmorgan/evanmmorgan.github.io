---
layout: essay
type: essay
title: "This Isn't Working"
# All dates must be YYYY-MM-DD format!
date: 2026-09-10
published: true
labels:
  - Questions
  - Answers
  - Stack Overflow
---

When I was first learning to program, I got stuck on some Java syntax during a class recitation. I called over the TA and said something along the lines of "This isn't working, what do I do?" The TA had no idea what I was talking about, besides the fact that there was code on my screen. It took some back and forth before I actually got the answer I was looking for.

In person, you get that back and forth. On an online forum, a question like mine just gets ignored. The way you ask can determine both the answer you get and how much effort a stranger is willing to put into it.

Eric Raymond and Rick Moen wrote a well-known guide to this called [How To Ask Questions The Smart Way](http://www.catb.org/~esr/faqs/smart-questions.html). Their main point is that people are happy to help when you show that you did some work first. I went looking on Stack Overflow, a question-and-answer site for programmers, to see whether that holds up.

## A question that worked

One user was storing very large numbers in a database called Apache IoTDB and [found that one of them had silently changed](https://stackoverflow.com/questions/80002830/casting-an-out-of-range-counter-through-double-clamps-it-to-int64-max). The post included the smallest example that shows the problem:

```sql
SELECT raw_value,
       CAST(CAST(raw_value AS DOUBLE) AS INT64) AS parsed_value
FROM imported_counters;
```

The number stored was 9223372036854775808, one more than the largest value an `INT64` can hold. The author expected an error. What came back was 9223372036854775807, a different number that looks perfectly valid.

Here is what makes the question smart:

* **The title names the problem.** You know what went wrong before you open it.
* **It can be reproduced.** The post includes the table, the data, and the exact output.
* **It compares two cases.** The author shows that a direct conversion gives an error and the two-step conversion does not.
* **It ends with a specific question.** You know exactly what kind of answer the author wants.

It had a useful answer by the next day:

<img style="max-width: 600px" class="img-fluid rounded border" src="../img/smart-questions/goodanswer.png" alt="A Stack Overflow answer explaining that Java caps the converted value at Long.MAX_VALUE and offering two solutions">

*The answer, by Stack Overflow user ayman belqadi, explains the cause, responds to both parts of the question, and offers two fixes.*

## A question that didn't

The second question was about [an example server program that quits unexpectedly on Windows](https://stackoverflow.com/questions/80002798/unexpected-exit-of-echoserver-exe-from-wolfssl-running-on-windows). It wasn't the worst post I saw. The author had turned on debugging, pasted the log, and tracked the crash to a single line.

But the post never gave the versions of the two libraries involved, wolfSSL and wolfSSH, so nobody could tell whether the bug was already fixed. It also never said what the author wanted to know. It described a crash and stopped there. Within hours, the question was closed as off-topic, without a single answer.

The first author asked a question. The second author wrote a report and hoped someone would find the question inside it.

## What I do now

I can see why my own question in recitation went nowhere. "This isn't working" left out what I expected, what happened, and what I had already tried.

Now, before I ask, I write a basic test case and do a quick search. Then I try to fill in these four lines:

1. I expected this to happen.
2. This happened instead, with this exact error.
3. I already tried these things.
4. My question is this.

It's much more efficient than sending a question I don't fully understand to people with busy schedules. It also shows that I'm not simply asking for an answer, and that I want to understand the problem well enough to handle the next one.

## AI usage

I used Claude (Anthropic) to help outline this essay, review drafts, and later revise it for a general audience. The question selection and analysis are my own.
