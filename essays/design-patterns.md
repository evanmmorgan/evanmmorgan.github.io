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

The name matters as much as the solution. If I tell a teammate "the Prisma client is a Singleton," I have said in six words what would otherwise take a paragraph: there is one instance, everyone shares it, and nobody should create a second one.

## The patterns hiding in our final project

My team's final project, **Class Detective**, is a Next.js web application that helps University of Hawaiʻi students find courses they're eligible for, plan semesters, and compare schedules with friends. When I went back through our code looking for patterns, I found them in places I never would have labeled.

### Singleton: one database client, shared by everyone

Every part of the app that reads or writes data needs a database client, which in our case comes from a library called Prisma. If each request created its own client, the app would open a new set of database connections every time. During development, Next.js reloads code whenever you save a file, and each reload could create yet another client until the database refused new connections.

The fix in our `lib/prisma.ts` file is a Singleton. This is a shortened version:

```typescript
const globalForPrisma = globalThis as typeof globalThis & {
  prisma?: PrismaClient;
};

export function getPrismaClient(): PrismaClient {
  if (!globalForPrisma.prisma) {
    globalForPrisma.prisma = new PrismaClient({
      adapter: new PrismaPg({ connectionString }),
    });
  }
  return globalForPrisma.prisma;
}
```

The `if` statement checks whether a client already exists. The first caller creates it, and everyone after that gets the same one.

### Adapter: a plug that fits

Look at the `adapter` line in that same code. Prisma has its own way of asking for data, and the PostgreSQL driver has a different one. `PrismaPg` sits between them and translates. That is the Adapter pattern, and here the library was kind enough to put the name in the code. If we switched to another kind of database, we would change the adapter, and many of our queries could stay as they are.

### Observer: when you log in, the page reacts

In the Observer pattern, a "subject" announces that something happened, and any number of "observers" listen for it. The subject does not know who is listening.

<img width="100%" class="img-fluid" src="../img/design-patterns/observer.svg" alt="Diagram of the Observer pattern in Class Detective: the login and sign-up pages announce a session change, and the account menu and friend request badge respond">

When you log in to Class Detective, the navigation bar has to change from "Login" to your account menu. The login page and the navigation bar are separate components, so the login page makes an announcement:

```typescript
export const AUTH_SESSION_CHANGED = "class-detective:auth-session-changed";

export function notifyAuthSessionChanged() {
  window.dispatchEvent(new Event(AUTH_SESSION_CHANGED));
}
```

The navigation bar subscribes to it:

```typescript
window.addEventListener(AUTH_SESSION_CHANGED, handleAuthChange);
```

The badge that counts your friend requests listens for the same event. The sign-up page sends it too. My teammate Charles could add a listener without touching the login page, which is the whole benefit.

### Strategy: swapping the fake for the real thing

The Strategy pattern puts interchangeable implementations behind one interface. Our friends page is the example I know best, because I did the swapping.

Charles built the page before we had a database for it. He wrote an interface called `FriendService`, with methods like `getFriends()` and `sendFriendRequest()`, and a mock version that returned made-up students. The page only knew about the interface. A week later I wrote the version that talks to our server and PostgreSQL:

| Implementation | Where friends come from | Used for |
|---|---|---|
| `createMockFriendService()` | A list in memory | Building the page before the database existed, then testing |
| `createFriendService()` | Our API and PostgreSQL | The real app |
{:.table .table-sm}

Because both follow the same interface, the page needed only small changes when I replaced one with the other.

### MVC, loosely

The overall structure also resembles Model-View-Controller. The Prisma schema defines the **model**. React components render the **view**. The route handlers under `app/api` act as the **controller**, checking each request and updating the database. Next.js does not enforce this split, but it made it easier to decide where new code belonged.

## A pattern is not a goal

Patterns can be overused. The best example I know is [FizzBuzz Enterprise Edition](https://github.com/EnterpriseQualityCoding/FizzBuzzEnterpriseEdition), a joke GitHub repository that solves the classic FizzBuzz problem with factories, strategies, visitors, and dozens of interfaces. It works. It is also unreadable, and that is the point of the joke.

Singleton has a similar risk. A Singleton is a global variable with good manners. Our Prisma client earns that status because a second database client causes real bugs. Most objects do not need it, and treating them as Singletons makes testing harder.

The lesson I took from this: reach for a pattern when you recognize the problem it solves, not because you want to use a pattern.

## My answer, if you ask me

So if an interviewer asks me these questions, here is what I would say:

*"Design patterns are named, reusable solutions to problems that keep coming up in software design. The idea came from Christopher Alexander's architecture work, and the Gang of Four brought it to a wide software audience in 1994. In my final project, a Next.js app, our database client is a Singleton so the app shares one set of connections, and it reaches PostgreSQL through an Adapter. Our navigation bar is an Observer that reacts when you log in. And our friends page used a Strategy: we built it against a mock service, then I swapped in the real one."*

Four patterns, each tied to a specific file and a specific problem. That answer beats a memorized list every time.

## AI usage

I used Claude (Anthropic) to draft this essay, including its structure, code explanations, and diagram. My first version described code from a standard Next.js template. I later used Claude to check the essay against the Class Detective repository and rewrite the examples to match our actual code.
