---
module: CS128
week: 10
type: practice
sources: [Java Guide Ch 13 and 15 topics, Week 10 lectures]
tags: [CS128, CS128/week10, practice]
---

# W10 Practice · Javadoc, UML & Agile

There was no lab sheet for this content, so these are self-made exam-style questions.
Notes: [[L11 Javadoc, UML & Software Engineering]]

## Javadoc
> [!question]- 1. Add full Javadoc to `public static int readPositiveInt(Scanner in, String prompt)`.
> ```java
> /**
>  * Prompts the user until they type a whole number greater than zero.
>  *
>  * @param in the Scanner to read from
>  * @param prompt the text shown before each attempt
>  * @return the first valid positive integer entered
>  */
> ```

> [!question]- 2. Which tags would `public Planet(String name, double mass)` need if it throws on a negative mass?
> `@param name`, `@param mass`, `@throws IllegalArgumentException if mass is negative`. No `@return` (constructors return nothing).

> [!question]- 3. MCQ: which of these is ignored by the javadoc tool? (a) `/** x */` (b) `/* x */` (c) `/**x*/`
> (b): it needs two stars.

> [!question]- 4. Write an inline link to `Star#getLuminosityFactor()` inside a Planet method's description.
> `Uses the star's {@link Star#getLuminosityFactor()} to find the habitable zone.`

## UML
> [!question]- 5. Turn this into a class-diagram box: class `BankAccount` with private `accountNumber : int`, private `balance : long`, public `deposit(long) : void`, public `getBalance() : long`, and a private static `nextAccountNumber`.
> Name: BankAccount. Attributes: `- accountNumber : int`, `- balance : long`, `- nextAccountNumber : int` (underlined, static). Operations: `+ deposit(amount : long) : void`, `+ getBalance() : long`.

> [!question]- 6. What multiplicity goes between Bank and BankAccount?
> Bank `1` ── `*` BankAccount (one bank has many accounts; each account belongs to one bank). Often drawn as aggregation (hollow diamond at the Bank end).

> [!question]- 7. Sketch a sequence diagram for "user deposits £5": objects and messages.
> Objects: User, Menu, Bank, BankAccount. Messages: User → Menu: choose deposit; Menu → Bank: `findAccount(n)`; Bank ⇢ Menu: account; Menu → BankAccount: `deposit(500)`; Menu → User: show new balance.

> [!question]- 8. Vending machine: list actors and use cases.
> Actors: Customer, Operator. Use cases: Select drink, Insert money, Get change (Customer); Restock, Collect cash (Operator).

## Agile
> [!question]- 9. A client changes requirements halfway through. How do Waterfall and Agile cope?
> Waterfall: expensive, because design and code are already fixed and you go back through phases. Agile: the change goes into the backlog and is prioritised for an upcoming sprint.

> [!question]- 10. Match: (a) prioritises the backlog (b) removes blockers (c) builds the increment → Product Owner, Scrum Master, Development Team.
> (a) Product Owner, (b) Scrum Master, (c) Development Team.

> [!question]- 11. What happens at a sprint review vs a retrospective?
> Review: demo the working increment to stakeholders and get feedback on the *product*. Retrospective: the team reflects on and improves its *process*.

> [!question]- 12. Name four kinds of documentation from most to least "built into the code".
> Self-documenting code, Javadoc comments, implementation comments, version-control history (and external documents such as user guides).
