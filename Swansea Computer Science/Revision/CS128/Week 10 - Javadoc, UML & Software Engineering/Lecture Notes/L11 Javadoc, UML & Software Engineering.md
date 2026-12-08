---
module: CS128
week: 10
lecture: 11
title: Kinds of documentation, Javadoc tags and generation, UML use-case / sequence / class diagrams, Agile and Scrum
sources: [Week 10 update (2-3 Dec lectures), Java Guide Ch 13 and 15 (topics only)]
tags: [CS128, CS128/week10, javadoc, uml, agile, software-engineering, revision]
---

# L11 · Javadoc, UML & Software Engineering

> [!summary] In one minute
> Documentation comes in layers: **self-documenting code** (good names, small methods), **version history** (version control), and **documentary comments**. **Javadoc** comments `/** ... */` go just before classes, methods and fields and use tags like **`@param`**, **`@return`**, **`@throws`**, **`@author`**, **`{@link}`**, **`@see`**, **`{@code}`**; the `javadoc` tool turns them into HTML API pages. **UML** is a set of 14 diagram types; the three most used are **use-case** (what users do), **sequence** (messages between objects over time) and **class diagrams** (classes, fields, methods, relationships). **Agile** values working software, collaboration and responding to change; **Scrum** organises work into fixed-length **sprints**.

**Module:** [[CS128 Overview]] · **Prev:** [[L10 Unit Testing with JUnit]] · **Next:** [[L12 Exam Format & Problem-Solving Topics]] · **Practice:** [[CS128 W10 Practice - Javadoc, UML & Agile]]

---

## 1. Kinds of documentation
| Kind | What | Example |
|---|---|---|
| Self-documenting code | Names and structure explain the code | `calculateOrbitalPeriod(distanceAU)` |
| Version history | Who changed what and why | Git commit messages |
| Documentary comments | Explain **what** a class/method does and how to use it | Javadoc |
| Implementation comments | Explain tricky **why** inside a method | `// skip header row` |

Good code + standard (Javadoc) commenting beats lots of line-by-line comments.

## 2. Javadoc
```java
/**
 * Represents a planet orbiting a single star.
 *
 * @author Kye
 */
public class Planet {

    /**
     * Calculates the planet's orbital period using Kepler's third law.
     *
     * @param distanceAU distance from the star in astronomical units; must be positive
     * @return the orbital period in Earth years
     * @throws IllegalArgumentException if distanceAU is not positive
     */
    public static double orbitalPeriod(double distanceAU) { ... }
}
```
- Starts with `/**` (two stars). First sentence = the summary shown in the method list.
- Goes **immediately before** the class, method, field or constructor.
- Describe **what** and the contract (inputs, outputs, errors), not *how*.
- Javadoc is **refactorable**: IDEs update `@param` names and `{@link}` targets when you rename.

| Tag | Use |
|---|---|
| `@param name desc` | one per parameter |
| `@return desc` | non-void methods |
| `@throws Type desc` | exceptions that may be thrown |
| `@author`, `@version` | class level |
| `{@link Class#method}` | inline clickable link in the text |
| `@see Class#method` | "See also" entry at the end |
| `{@code x < 0}` | inline code formatting |
| `<pre>{@code ...}</pre>` / `@snippet` | multi-line code examples |
| `{@inheritDoc}` | copy the parent's documentation |

Generate: `javadoc -d docs Planet.java` (or IntelliJ: Tools → Generate JavaDoc) → HTML pages like the official Java API docs.

## 3. UML
UML (Unified Modelling Language) is **not** a programming language; it's a set of **14 diagram types** in two groups: **behaviour/interaction** (what's needed, how things interact) and **structure** (how parts relate). It helps **stakeholders** understand each other, because natural language is ambiguous ("I saw someone on a hill with a telescope").

### Use-case diagram
- **Actors** (stick figures: users or other systems) outside a **system boundary** box.
- **Use cases** (ovals) inside: things the actor does, e.g. *Buy drink*, *Restock machine* for a vending machine.
- Lines link actors to use cases. Deliberately simple so non-technical users can help build them.

### Sequence diagram
- Objects across the top, each with a dashed **lifeline** going down.
- Horizontal arrows = **messages/method calls**, in time order from top to bottom; dashed arrows = returns.
- Shows *how* objects collaborate for one scenario (e.g. Menu → Bank → BankAccount for a withdrawal).

### Class diagram
```
+---------------------------+
|          Planet           |
+---------------------------+
| - name : String           |
| - mass : double           |
+---------------------------+
| + Planet(name, mass)      |
| + getMass() : double      |
| + couldBeHabitable() : boolean |
+---------------------------+
```
- Three boxes: **name**, **attributes**, **operations**.
- Visibility: `+` public, `-` private, `#` protected, `~` package.
- `name : Type`, `method(params) : ReturnType`; static members underlined.
- Relationships: **association** (line, with multiplicity like `1` and `*`), **aggregation/composition** (diamond: "has-a"), **inheritance** (hollow triangle arrow: "is-a").
- Example: `Star 1 ──── * Planet` (one star, many planets).
- IntelliJ can draw class diagrams from code.

## 4. Agile software development
**Why**: Waterfall assumes requirements are known and stable up front; they rarely are.

**Agile Manifesto** values:
1. **Individuals and interactions** over processes and tools
2. **Working software** over comprehensive documentation
3. **Customer collaboration** over contract negotiation
4. **Responding to change** over following a plan

(The items on the right still matter; the left matters more.)

Common characteristics: short iterations, frequent delivery, small self-organising teams, customer involvement, continuous testing (often **test-driven**), refactoring.

### Scrum
- Work in fixed-length **sprints** (usually 1–4 weeks).
- **Product backlog** (prioritised features, often as user stories) → **sprint backlog** for this sprint.
- Roles: **Product Owner** (priorities), **Scrum Master** (process, removes blockers), **Development Team**.
- Events: sprint planning, **daily stand-up** (what I did, what I'll do, blockers), sprint review (demo), retrospective (improve the process).
- It's "Scrum", not "SCRUM": not an acronym (from a 1986 paper using the rugby term).

---

## ⚠️ Common mistakes
- `/* ... */` instead of `/** ... */` → not picked up by Javadoc.
- Javadoc that describes *how* the code works line by line.
- Missing `@param` for a parameter or `@return` for a non-void method.
- Treating UML as a language you "run".
- Mixing up sequence diagrams (time-ordered messages) and class diagrams (static structure).
- Thinking Agile means "no documentation" or "no planning".

## 🔗 Related
[[L01-02 Introduction, Software Engineering & Hello World]] (Waterfall, Spiral) · [[L07 Methods]] (method comments) · [[L10 Unit Testing with JUnit]] · [[CS128 Cheat Sheet]]

## 🃏 Flashcards
#flashcards/CS128/javadoc-uml-agile

How does a Javadoc comment start?::`/**`
Which Javadoc tag documents a parameter?::`@param name description`
Which tag documents the returned value?::`@return`
Which tag documents an exception?::`@throws`
What is the difference between `{@link}` and `@see`?::`{@link}` is an inline link in the text; `@see` adds a "See also" entry at the end
What does the `javadoc` tool produce?::HTML API documentation pages
What does UML stand for?::Unified Modelling Language
Name the three most-used UML diagrams.::Use-case, sequence and class diagrams
What does a use-case diagram show?::Actors (users/systems) and the things they do with the system, inside a system boundary
What does a sequence diagram show?::Messages between objects in time order, using lifelines
What do `+` and `-` mean in a class diagram?::Public and private
What are the four Agile Manifesto values?::Individuals and interactions; working software; customer collaboration; responding to change
What is a sprint in Scrum?::A fixed-length iteration, usually 1–4 weeks
Name the three Scrum roles.::Product Owner, Scrum Master, Development Team
What are the three daily stand-up questions?::What did I do, what will I do, what is blocking me

## ✍️ Self-test
> [!question]- 1. Write the Javadoc for `public boolean withdraw(long amount)` in BankAccount.
> ```java
> /**
>  * Withdraws money from this account if there are enough funds.
>  *
>  * @param amount the amount in pence; must be positive
>  * @return true if the withdrawal succeeded, false if the amount was invalid or too large
>  */
> ```

> [!question]- 2. What is wrong with `/** Loops through the array and adds each element to total then divides by length */` on `average(int[] a)`?
> It describes *how*, not *what*, and lacks tags. Better: "Returns the mean of the values. @param a non-empty array @return the average".

> [!question]- 3. Draw (in words) a class diagram for Star and Planet.
> Star: `- name : String`, `- luminosity : double`, `+ getLuminosityFactor() : double`. Planet: `- name`, `- mass`, `- distance : double`, `+ getOrbitalPeriod() : double`, `+ couldBeHabitable() : boolean`. Association: Star `1` to Planet `*`.

> [!question]- 4. Give two actors and three use cases for a cash machine.
> Actors: Customer, Bank system (or Technician). Use cases: Withdraw cash, Check balance, Deposit, Refill machine.

> [!question]- 5. Which UML diagram would you use to show the order of calls when a customer withdraws money via the menu?
> A sequence diagram.

> [!question]- 6. Agile values working software over comprehensive documentation. Does that mean no documentation?
> No. Documentation still has value; working software is just valued more.

> [!question]- 7. Compare Waterfall and Scrum in one sentence each.
> Waterfall: one pass through fixed phases, with working software only at the end. Scrum: repeated short sprints that deliver working increments and adapt the backlog each time.

> [!question]- 8. Why is `{@link}` better than typing a method name in plain text?
> It becomes a clickable link and IDE refactoring keeps it in sync when the method is renamed.
