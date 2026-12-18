---
layout: essay
type: essay
title: "Hundreds of Red Squiggly Lines"
# All dates must be YYYY-MM-DD format!
date: 2026-09-24
published: true
labels:
  - ESLint
  - Coding Standards
  - JavaScript
---

## My first time running ESLint

The first time I ran ESLint, all I saw on my screen was hundreds of red squiggly lines. It was like everything I did was wrong. I thought my code wouldn't work, but ESLint was only screaming at me to follow the JavaScript coding standards. I had to go line by line through my program and learn that not every programming language has the same rules. Now that I know those standards, I can say they are definitely worth having, even though they can be a bit tedious.

## What are coding standards?

Coding standards are a set of rules that help developers write clean, readable code with fewer bugs. ESLint is a tool that reads your JavaScript and marks every place where you break one. Many people think these rules are only about spacing and indentation, but there is more to them:

* Use camel case, like `totalScore`, for variables and functions.
* Use `const` or `let` instead of the older `var`, to prevent bugs where a variable is visible in places you didn't intend.
* Use strict equality, `===`, instead of `==`.

That last rule taught me more than I expected about JavaScript.

## What ESLint taught me about JavaScript

The ESLint rule is called `eqeqeq`. [Its documentation](https://eslint.org/docs/latest/rules/eqeqeq) explains that `==` performs *type coercion*, which means that JavaScript may convert the two values to the same type before comparing them. All of these comparisons are true with `==` and false with `===`:

```typescript
// All of these are true.
[] == false
[] == ![]
3 == "03"

// All of these are false.
[] === false
[] === ![]
3 === "03"
```

Look at the second line again. With `==`, an empty array is equal to the opposite of itself. If a comparison like that ends up inside an `if` statement, it can be very difficult to spot. With `===`, you check both the value and the type, and nothing gets converted behind your back. Being forced to fix this operator every time I ran ESLint taught me how I should be writing comparisons.

## The annoying parts

JavaScript is a great language, but it is different from the languages I learned first, like Java and C. My ESLint setup uses 2 spaces for indentation instead of the 4 spaces or tab I was used to, and I had to go back and fix my indentation almost every time.

Another rule I found annoying, and honestly useless, is the one that requires a new line at the end of every file. I later found out there is a reason: some command-line tools expect every line to end that way, and Git marks files that don't. It still annoys me.

## It gets easier

After a couple of weeks, I knew what to expect every time I ran a file through ESLint. I learned that you can set your editor's tab size to 2, and that running `eslint --fix` corrects many errors automatically. The hundreds of red lines became a handful, and the ones that were left were usually worth reading.

Coding standards give developers a shared guideline, which makes it easier to read each other's code. They also help new programmers learn a language faster. To follow a strict rule, you have to understand what it is protecting you from. I would not have looked up why an empty array equals false on my own. ESLint made me.

## AI usage

I used Claude Code to outline this essay and later used Claude (Anthropic) to edit it for grammar and clarity. The experiences and opinions are my own.
