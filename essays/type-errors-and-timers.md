---
layout: essay
type: essay
title: "Type Errors and Timers"
# All dates must be YYYY-MM-DD format!
date: 2026-09-10
published: true
labels:
  - TypeScript
  - Learning to Code
  - Java
---

## Coming from Java

Before this fall, I had never touched JavaScript or TypeScript. In my previous classes we used Java to learn basic data types and structures, C for low-level programming, and Python for quick projects that pull in outside libraries. For the first week, moving to JavaScript and then TypeScript felt a little odd. By the end of it, TypeScript was flagging errors before I ran anything, which is the same kind of error checking I relied on in Java.

## What the type checker caught

TypeScript is JavaScript with types added. You can declare that a variable holds a string or that a function returns a number. At first I thought this was overly verbose. Then I realized how many careless errors it catches before the program runs. If you accidentally assign a number to something that should be a string, TypeScript makes sure you know:

```typescript
let city: string = 5;
// Error: Type 'number' is not assignable to type 'string'.
```

<img style="max-width: 600px" class="img-fluid rounded border" src="../img/type-errors/error.png" alt="A code editor showing the TypeScript error: Type number is not assignable to type string">

Another great feature is *type inference*. For simple variables, you don't need to write the type at all, because TypeScript works it out from the value:

```typescript
let count = 0;    // TypeScript infers number
count = "ten";    // Error: Type 'string' is not assignable to type 'number'.
```

I also like that `let` and `const` have replaced the older `var`, because `const` stops you from accidentally reassigning a variable.

## Coding against a timer

I learned all of this in a software engineering course at the University of Hawaiʻi at Mānoa that borrows an idea from the gym. Each week we did a WOD, or "workout of the day": a short programming exercise you have to finish before a timer runs out.

My first one in class asked for a wind chill calculator. I felt completely lost. I ran out of time, and the code I did have was wrong because I used the incorrect formula. I had no idea what I was doing, and the code still felt abstract.

A week later, the exercise was a scoring system for the game of cornhole. I finished fully functional code with five minutes left on the timer.

I didn't get smarter in seven days. I had practiced. One set of practice problems, about a Jamba Juice order, helped me understand the overall structure that a TypeScript program should have. I only did those once, and I could tell that if I repeated them I would be much faster.

## Why I like it

TypeScript sits in a comfortable place between the languages I already knew. It gives you the type checking of Java without the ceremony. In Java, you need a class and a main method before you can print a single word. In TypeScript, one line is a complete program.

At first, the timed exercises made me feel stressed. Now I see them as a good way to practice writing clean code. If you are learning a new language, I recommend trying it: pick a small problem, set a timer, and write it from a blank file. Then do the same problem again the next day. The second time is when you find out what you learned.

## AI usage

I used Claude (Anthropic) to edit this essay for grammar and for a general audience.
