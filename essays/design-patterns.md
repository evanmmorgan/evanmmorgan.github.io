---
layout: essay
type: essay
title: "Somebody Already Solved This"
# All dates must be YYYY-MM-DD format!
date: 2026-12-09
published: true
labels:
  - Software Engineering
  - Design Patterns
  - Next.js
---

<img width="100%" class="img-fluid" src="../img/design-patterns/observer.svg" alt="Diagram of the Observer pattern in our Next.js app: one session provider notifying the navbar, list page, and admin page">

## The question behind the question

Picture a technical interview. The interviewer leans back and asks, "What are design patterns?" Most computer science students can recite a few names: Singleton, Factory, Observer. Then comes the follow-up: "Which ones have you used in your own code?"

That second question is where many answers fall apart. Naming a pattern proves you read a list. Pointing to a file in your own project and explaining why the pattern is there proves you understand it. I spent this semester learning that the second answer is much easier to give than I expected, because I had been using design patterns for weeks before I knew what to call them.

## Patterns started with buildings

Design patterns did not begin in software. In 1977, the architect Christopher Alexander published *A Pattern Language*, a book of 253 patterns for towns, buildings, and rooms. One pattern says every room should get light from at least two sides. Another describes how high a window sill should be. Each pattern names a recurring problem and describes a solution you can apply again and again,

> "without ever doing it the same way twice."
>
> Christopher Alexander, *A Pattern Language* (1977)

In 1994, four software engineers (Erich Gamma, Richard Helm, Ralph Johnson, and John Vlissides, now known as the "Gang of Four") borrowed Alexander's idea for object-oriented code. Their book, *Design Patterns: Elements of Reusable Object-Oriented Software*, cataloged 23 patterns in three groups:

* **Creational** patterns control how objects get made (Singleton, Factory Method, Builder).
* **Structural** patterns control how objects fit together (Adapter, Decorator, Composite).
* **Behavioral** patterns control how objects talk to each other (Observer, Strategy, Chain of Responsibility).

So here is my short answer to the first interview question: **a design pattern is a named, reusable solution to a problem that keeps showing up in software design.** It is not a library you install or code you copy. It is a description of a solution that you adapt to your own situation.

The name matters as much as the solution. If I tell a teammate "the Prisma client is a Singleton," I have said in four words what would otherwise take a paragraph: there is one instance, everyone shares it, and nobody should create a second one.

## The patterns hiding in our final project

Our team's final project, **[PROJECT NAME]**, is a Next.js web application built with React, Prisma, and NextAuth. **[One sentence on what your app does, for example: "It lets UH students post and find study groups."]** When I went back through our code looking for patterns, I found them in places I never would have labeled.

### Singleton: one database connection, shared by everyone

Every page that reads or writes data needs a Prisma client. If each request created its own client, the app would open a new pool of database connections every time. During development, Next.js hot reloading makes this worse, because each reload can create another client until the database runs out of connections.

The fix in `src/lib/prisma.ts` is a textbook Singleton:

```typescript
import { PrismaClient } from '@prisma/client';

const globalForPrisma = global as unknown as { prisma: PrismaClient };

// Reuse the existing client if one exists; otherwise create it once.
export const prisma = globalForPrisma.prisma || new PrismaClient();

if (process.env.NODE_ENV !== 'production') globalForPrisma.prisma = prisma;
```

The second line checks whether a client already exists. If it does, every file that imports `prisma` gets that same instance. One object, one point of access.

### Observer: when the login state changes, the page reacts

The diagram at the top of this essay shows the pattern I used most without realizing it. In the Observer pattern, a "subject" holds some state, and "observers" subscribe to it. When the state changes, every observer updates automatically.

In our app, NextAuth's `SessionProvider` is the subject. Our navbar, our list pages, and our admin page all call `useSession()` to subscribe:

```tsx
const { data: session } = useSession();
const currentUser = session?.user?.email;
```

When a user signs in, the navbar swaps "Login" for the user's email and the admin link appears for admins. No component has to ask whether the login state changed. React re-renders every subscriber for us. React's `useState` works the same way on a smaller scale: change the state, and every component that depends on it updates.

### Strategy: swappable ways to log in

The Strategy pattern defines a family of interchangeable algorithms behind one interface. NextAuth's `providers` array is exactly that. Our project uses `CredentialsProvider` to check an email and password against the database. If we wanted Google login next semester, we would add `GoogleProvider` to the same array. The rest of the app would not change, because every page only cares that a session exists, not how the user got it.

### Chain of Responsibility: middleware guards the door

Our `middleware.ts` file runs before a protected page loads. It checks whether a session exists and either passes the request along or redirects to the sign-in page. Inside the page, a second check (`loggedInProtectedPage` or `adminProtectedPage`) confirms the user's role. Each handler gets a chance to deal with the request or pass it to the next one. That is the Chain of Responsibility pattern.

### MVC, loosely

The overall structure also follows Model-View-Controller. The Prisma schema defines the **model**. React components render the **view**. Server actions in `src/lib/dbActions.ts` act as the **controller**, taking form input and updating the database. Next.js does not enforce this split, but our team kept it because it made it obvious where to put new code.

## A pattern is not a goal

Patterns can be overused. The best example I know is [FizzBuzz Enterprise Edition](https://github.com/EnterpriseQualityCoding/FizzBuzzEnterpriseEdition), a joke GitHub repository that solves the classic FizzBuzz problem with factories, strategies, visitors, and dozens of interfaces. It works. It is also unreadable, and that is the point of the joke.

Singleton has a similar risk. A Singleton is a global variable with good manners. Our Prisma client earns that status because a second database client causes real bugs. Most objects do not need it, and treating them as Singletons makes testing harder.

The lesson I took from this: reach for a pattern when you recognize the problem it solves, not because you want to use a pattern.

## My answer, if you ask me

So if an interviewer asks me these questions, here is what I would say:

*"Design patterns are named, reusable solutions to problems that keep coming up in software design. The idea came from Christopher Alexander's architecture work and was brought to software by the Gang of Four in 1994. In my final project, a Next.js app, our Prisma client is a Singleton so the app shares one database connection. Our components follow the Observer pattern by subscribing to the login session with `useSession()`. NextAuth's providers are a Strategy for authentication, and our middleware is a Chain of Responsibility that guards protected pages."*

Four patterns, each tied to a specific file and a specific problem. That answer beats a memorized list every time.

## AI usage

I used Claude (Anthropic) to generate the first draft of this essay, including its structure, the code explanations, and the diagram, based on the assignment prompt and the standard structure of our Next.js project. **[Describe what you changed: for example, "I then rewrote the introduction and project sections in my own words, checked every code snippet against our repository, and added details specific to our app."]**
