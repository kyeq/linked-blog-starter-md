---
module: CS128
week: 10
lecture: 20
title: "Software engineering: project failures, history, the software crisis, waterfall → spiral → agile (Scrum, XP, Kanban), CMM, UML"
source: Panopto recording "CS-128 Lecture 20" (47 min, Neil Harman), auto-captions
tags: [CS128, CS128/week10, panopto, software-engineering, waterfall, spiral, agile, scrum, xp, kanban, cmm, uml, revision]
---

# L20 · Software Engineering: Process Models, Agile & UML (Panopto notes)

> [!summary] In one minute
> Software engineering is "**easy to understand, hard to do**". It takes practice. Software projects fail **catastrophically** and often (Mars Climate Orbiter, the NHS records system, **Therac-25**, the London Ambulance Service, **Knight Capital**). **History:** 1940s **hardware** (EDSAC) → 1950s **languages** (FORTRAN, COBOL) → 1960s **software crisis** (IBM 360 OS, **The Mythical Man-Month**: *adding people to a late project makes it later*) → **1968 NATO conference coins "software engineering"**. Structured programming (Dijkstra, "Go To Considered Harmful") and better languages help, but **the main cost isn't programming**. It's **requirements, communication, testing and management**. The **tree-swing cartoon**: customers often **can't express, or don't know, what they want**, and changes mid-project are expensive. **Waterfall** (requirements → [specification] → design → implementation → verification → maintenance) is rigid and is **how *not* to do it** (**never for your 3rd-year project**: fixed deadline, flexible scope). **Spiral**: iterate with **prototypes** shown to the customer. **Agile**: deliver **usable increments**, with **constant communication** and stakeholders as partners (less suitable for **regulated or safety-critical** work). **Scrum** = project management (**sprints**, backlog, product owner, scrum master, **stand-ups**, retrospectives). **XP** = programming practice (**pair programming**, **TDD**, **continuous integration**, refactoring, **YAGNI**, small releases, collective ownership, **coding standards**). **Kanban** = a visual to-do/doing/done board (Toyota). **KISS**: don't let process take over. **CMM** levels 1–5. **UML**: use case, sequence and class diagrams.

**Prev:** [[L19 Testing Book & Library, and Javadoc (Panopto)]] · **Next:** [[L21 Exam Preparation & Walkthrough (Panopto)]] · **Transcript:** [[transcripts/CS-128 Lecture 20|Lecture 20 transcript]]

---

## 1. Software fiascos `[00:03]`
| Project | What went wrong |
|---|---|
| **Mars Climate Orbiter** (1999) | one team used **imperial**, another **metric** units, so the spacecraft was lost on arrival at Mars *(the captions say it "blew up halfway")* |
| **NHS patient-records programme** (UK) | vast sums and years spent, little delivered. Not even the last such failure |
| **Therac-25** radiotherapy machine | massive overdoses killed patients. Operators could **bypass the error messages** |
| **London Ambulance Service** dispatch (1992) | system collapse. Ambulances took hours (or days) and people died waiting |
| **Knight Capital** (2012) | faulty automated trading lost **~$440M in 45 minutes** |

## 2. A short history `[04:06]`
1. **Late 1940s: hardware.** "Can we even build a programmable machine?" **EDSAC** (Cambridge, **Maurice Wilkes**) was one of the first fully software-programmable computers, and ran an early computer game (**noughts and crosses**). Its code was near-binary gibberish.
2. **1950s: programming languages.** "Can we program in something human-readable?" **FORTRAN** (**John Backus**, scientific/engineering) and **COBOL** (business. **Jean Sammet** was a lead designer, building on **Grace Hopper**'s earlier FLOW-MATIC). *(The captions swap which is "science" and which is "business".)*
3. **1960s: the software crisis.** Bigger machines (the **IBM 360**, an ancestor of today's x86 architecture) led to huge, failing projects.
   - **Fred Brooks, *The Mythical Man-Month*** (a short, easy read) on writing the 360's OS. **Adding people to a late project makes it later**: there's more time spent communicating and coordinating. The cover shows **dinosaurs sinking in the La Brea Tar Pits**.
   - **1968 NATO conference (Germany)** coined the term **"software engineering"**: *software is not just programming.*
   - Programming practice also matured: early code was **self-modifying**. The idea of **technical debt** = choices that make future change expensive. **Structured programming** (Dijkstra's **"Go To Statement Considered Harmful"**, a letter to *Communications of the ACM*. The **ACM** is the US equivalent of the **BCS**) is why `while(true) … break` is banned.
- Since then: OOP, structured loops, for-each and other **abstraction**, plus experience, **help a lot**, **but managing the whole project is the real problem**.

**Why software is hard:**
- It's arguably **the most complex thing humans make** (in its number of possible states).
- Much of the effort is **testing** (more test code than product code).
- Teams work over **weeks to years**.
- **Communication barriers** between customers and developers.
- **"Software is easy to change"** is a myth.

## 3. The tree-swing cartoon (1973) `[15:00]`
Each party (customer, analyst, programmer, …) gets a different, absurd swing, when **the customer only wanted a simple tyre swing**.
- The real lesson isn't "developers are useless". It's that **the customer couldn't explain what they wanted**: they **didn't fully know**, and there was **no shared language**.
- **Bridge comparison:** bridge requirements (start, end, what it crosses, traffic, weather, earthquakes) are easy to communicate, and everyone accepts that **changing a half-built bridge is very expensive**. Software customers often change their minds **mid-project**, usually because seeing early output gives them **new insight**.

## 4. Process models `[18:15]`
### Waterfall: "how *not* to do it" `[18:15]`
**Requirements → (Specification) → Design → Implementation → Verification → Maintenance**, with each phase finished before the next starts.
- **Requirements** = *the problem* ("get from A to B"). **Specification** = *the proposed solution* ("a car"). People often confuse the two (this phase is missing from many diagrams).
- "Verification" here really means **validation** (in this department, *verification* means mathematical proof).
- **Problems:** the customer sees the results late and says "not like that". You get **exactly what was asked for at the start, which may not be what's needed**. Timescales are hard to predict.
- **It still makes sense where requirements are fixed** (e.g. bridges), **but never for your 3rd-year project**, which has a **fixed deadline and flexible scope**.

### Spiral model `[22:15]`
- It **revisits earlier phases repeatedly**, using cheap **prototypes** (mock-ups) that are **shown to the customer**: "is this what you want?". It also includes **risk analysis**.
- **Better**, but **prototypes aren't usable**. They're fake fronts with fixed demo behaviour, so customers can't try them on real tasks over time.

### Agile `[25:00]`
- **Deliver usable pieces progressively.** Each increment does part of the job for real. The customer **uses it**, and the feedback shapes the next increment. *That's the key difference from spiral.*
- **COMMUNICATION** throughout. **Stakeholders** (users, payers, developers) work as **partners**.
- It's good when you don't fully know what you want. It's **less suitable for regulated or safety-critical domains** (aircraft, medical, personal data), where a fixed specification must satisfy regulators. "I'd be unhappy if they developed aeroplane software this way."
- Agile is **a family of methods** that can be **combined**:

| Method | Focus | Key ideas |
|---|---|---|
| **Scrum** (named after the rugby scrum, **not an acronym**) | **project management** | **Sprints** (often 2 weeks). **Product owner** (the customer). **Scrum master** (≈ the project manager). Dev team. **Backlog** of candidate work. **Daily stand-up** meetings (standing keeps them short). **Review/retrospective** after each sprint. Used by Swansea's own IT development teams. A simplified version suits a 3rd-year project |
| **XP (eXtreme Programming)** (it predates "agile") | **programming practice** | **Pair programming** (driver + navigator. **Not allowed in coursework unless permitted**). **Test-driven development** (tests first). **Continuous integration** (commit → automatic **regression tests**, made possible by version control). **Refactoring**. **Simplicity / YAGNI** ("You Ain't Gonna Need It"). **Small frequent releases**. **Collective code ownership** (anyone may change any code). **Agreed coding standards** (hence Checkstyle!) |
| **Kanban** (Toyota, 1940s–50s, just-in-time) | **tracking work** | A visual **board**: To do (backlog) → Doing (often split into dev / test / beta…) → Done |
- **The 80/20 rule** (for Office-style software): 80% of users use 20% of the features, **but a different 20% each**. In big custom projects, though, many features are **never used**, which is wasted money. That's why YAGNI matters.
- **KISS ("Keep It Simple, Stupid")**: don't let **process machinery** take over (e.g. elaborate Scrum + Kanban tooling in a solo project that you'll abandon). But **do take project management seriously**: meetings with **minutes and actions** exist so nobody says "I thought *you* were doing that".

## 5. Capability Maturity Model (CMM, Carnegie Mellon) `[40:33]`
| Level (lecture's wording) | Meaning |
|---|---|
| 1 **Chaotic** (formally *Initial*) | they might succeed once but **can't repeat it**. It was luck |
| 2 **Defined / repeatable** | a process exists, but **only in someone's head** |
| 3 **Documented** (formally *Defined*) | the process is **written down** |
| 4 **Managed** | **project controls**: monitor progress and **adjust** during the project |
| 5 **Optimising** | after each project, **improve the process** |
When it was introduced, **no company was at level 5** (and many later claimed to be first).

## 6. UML (Unified Modelling Language) `[42:35]`
- **Not really one language**: about **19 mostly graphical notations**. Most projects use **three**:

| Diagram | Purpose |
|---|---|
| **Use case diagram** | for working **with customers** on *what* the system should do: actors (e.g. "User") linked to use cases ("find book by title", "search by author"). **Deliberately simple**: **no ordering** (see the vending machine example in the notes) |
| **Sequence diagram** | adds the **order** of interactions (more detailed, so moving towards design) |
| **Class diagram** | represents the **software design** (classes, fields, methods, relationships) |
- More in **2nd-year Software Engineering**, with its **group project**.

> [!important] Closing message
> **Programming is not the main cost of software development.** Everything else that ensures you deliver what's needed is. Also: **practise the sample exam questions now**. "You don't get into the World Cup team by reading the rules of football."

## Quick self-test
1. What's the lesson of *The Mythical Man-Month*? → **Adding people to a late project makes it later (communication overhead).**
2. When and where was "software engineering" coined? → **The 1968 NATO conference (Germany).**
3. What's the real lesson of the tree-swing cartoon? → **Customers struggle to express, or don't know, what they want, so communication is key.**
4. Requirements vs specification? → **The problem to solve vs the proposed solution.**
5. Why not use waterfall for a 3rd-year project? → **Fixed deadline, uncertain timing, and late feedback.**
6. Spiral vs agile? → **Spiral shows non-working prototypes. Agile delivers usable increments.**
7. When is agile less suitable? → **In regulated or safety-critical domains that need fixed specifications.**
8. Scrum vs XP vs Kanban focus? → **Project management vs programming practice vs visual work tracking.**
9. What do sprint, backlog and stand-up mean? → **A short fixed work period, the list of candidate work, and a short daily meeting.**
10. What does YAGNI mean? → **"You Ain't Gonna Need It": don't build features you don't need now.**
11. What's CMM level 5? → **Optimising: continuously improving the process.**
12. Which UML diagram is used with customers, and why doesn't it show order? → **The use case diagram. It's deliberately simple, focused on what, not sequence.**
