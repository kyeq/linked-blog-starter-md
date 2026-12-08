---
module: CS107
week: 1
lecture: 1-2
title: The Big Picture & Introducing the Module
source: Panopto recording "Lecture 1+2" (68 min), auto-captions
video: "[[videos/Lecture 1 2.mp4]]"
tags: [CS107, CS107/week1, panopto, history-of-computing, abstraction, revision]
---

# L01–02 · The Big Picture (Panopto notes)

> [!summary] In one minute
> The first hour covers **what a computer is**, **what computer science is**, **abstraction**, and a **history of computing told as "solving problems"**: tally tablets → Antikythera mechanism → Hollerith's census tabulator → ENIAC → vacuum tubes → transistors → integrated circuits. Software history runs alongside: **machine code → assembly → high-level languages + compilers/interpreters**. The second part is module admin. **Assessment is CW1 15%, CW2 20% (multiple choice) and a January exam 65%**, and *anything* in the module can come up in the exam.

**Lecture notes:** [[L01-02 The Big Picture]] · **Next Panopto:** [[L03 Number Systems (Panopto)]]

---

## 1. What is a computer? `[06:05]`
- **1613** is the first recorded use of the word *computer*. It meant a **person who did computations**, usually for astronomy or navigation tables, following a strict process so the results were reliable. *(The lecturer flagged this as a pub-quiz fact.)*
- **1800s:** Charles Babbage and Ada Lovelace move the idea towards *machines*.
- **1945 definition (still applies today):** *an electronic device or system of devices used to store, manipulate, communicate information, perform complex calculations, or control or regulate other devices or machines.*

## 2. What is computer science? `[08:06]`
- It is called a *science* partly for **political** reasons. In the 1940s computing sat inside electrical engineering, maths or physics departments, and "science" helped it become its own discipline.
- **1956 definition:** the study of the **construction, programming, operation and use of computers**.
- It covers **hardware**, **software** *and* **people** (how humans use computers).
- Computers are excellent at repetitive calculation (the FizzBuzz example) **as long as (a) the hardware doesn't fail and (b) we haven't programmed them incorrectly.**
- **Hardware** is the physical parts (peripherals, circuits). **Software** is how you tell the hardware what to do without physically manipulating it.
- Recommended reading: **Dale & Lewis, *Computer Science Illuminated*** (source of the "layers of a computing system" diagram).

## 3. Abstraction: the cheeseburger example `[12:18]`
- Ordering a cheeseburger in an app hides interface, network, servers, databases, payments, event bus, notification service and more. The user just sees *"burger, this price, on its way"*.
- **Abstraction** = not having to care about low-level detail *when the task doesn't need it*.
- But **someone has to deal with the concrete detail** when something breaks (for example the card system), and this module cares about that nitty-gritty detail.
- Users should be kept away from the internals, because they can't act on error messages about an event bus or SQL store.

## 4. History: computers exist to solve problems `[16:20]`
| Problem | Solution | Notes |
|---|---|---|
| **Trading surplus crops** (~12,000 years ago, first farmers) | **Sumerian clay tablets** with tally marks in columns | Manual calculation, no electronics, but still *computation that helps solve a problem* |
| **Navigation at sea** | **Antikythera mechanism** | Found in a Greek shipwreck around 1900, shoebox-sized, full of gears (seen on X-ray). Calculated star positions for navigation |
| **Counting a population** (tax and infrastructure) | **Herman Hollerith's tabulating machine** | The 1880 US census took **8 years**. Inspired by train-conductor ticket punches: holes punched for age, location etc. and counted by machine for the 1890 census |
| **Warfare: ballistics tables** | **ENIAC** (Electronic Numerical Integrator and Computer) | US military. **General purpose**, programmed by **rewiring a plug board**, about **5,000 additions per second**. "First computer" is disputed |

### Hardware generations `[24:30]`
1. **Vacuum tubes:** two states (on/off), the start of circuitry. Ran **hot and failed often**, so they're not used today.
2. **Magnetic drums / magnetic cores** for storage. Big, slow and expensive.
3. **Transistors** (late 1950s–60s) replaced vacuum tubes: **faster, more durable, cheaper**. Magnetic **cores** for memory and magnetic **disks** replaced tape, giving **direct access** to data. *(South Wales does a lot of semiconductor/memory work.)*
4. **Integrated circuits** replaced circuit boards: smaller, faster, more reliable. Transistors are now used for memory. **Terminals** replace punch cards.

### Software generations `[26:32]`
1. **Machine code:** raw binary instructions to the circuits. Very hard to debug ("count every single 1 and 0").
2. **Assembly language:** human-readable mnemonics (`push`, `mov`, `pop`), **translated** into machine code by an *assembler*.
3. **High-level languages:** read more like English (**Fortran, ALGOL, COBOL, Lisp**). **Compilers and interpreters** translate them down to machine code. They're easier to read, update and debug.
4. **Applications (1970s onwards):** with terminals you can interact with the machine instead of submitting punch cards and waiting days for one campus computer (a single compile error put you back in the queue).

> [!tip] Hardware and software advanced **in step**. Each level of abstraction made the next one possible.

## 5. Why care about old tech? `[34:42]`
- **COBOL (1959)** still handles about **95% of the world's financial transactions** (about $3 trillion a day). There's a looming shortage of COBOL programmers.
- Knowing how computers work lets you fix things yourself, challenge claims about how things "should" work, and decide what *you* are happy with your computer doing.
- Swansea has a **history of computing collection**: cabinets on the 1st floor of the Computational Foundry, and the faceplate of the **first Swansea computer** in the 4th floor boardroom.

## 6. Module overview & admin `[38:44]`
**Aims:** algorithmic thinking (the steps needed to solve a problem), **how data is represented** in a computer (memory, processing), and **designing programs** so a computer can solve a problem.

**Topic areas:** representing data numerically → how machines are built (circuits) → how computers are used day to day → where they're applied.

**Delivery**
- 2-hour lecture (same room all semester) with a short break.
- **Labs (practical sessions)** on **Fridays straight after the lecture**, purple lab, 1st floor. Activities link to the lectures and are on Canvas.
- Two lecturers who alternate: **Megan** (Head of Year 1) and **Troy**. Drop-in hours: Megan on Mondays (10–11 and 4–5), Troy on Tuesdays and Thursdays (10–11). Troy works 4 days a week, usually not Wednesdays.
- **CS Academic Support:** every teaching day **12–2**, run by PhD students in the Computational Foundry. Helps with understanding, **not** coursework.

### Assessment
| Component | Weight | Notes |
|---|---|---|
| **CW1:** numbers, data & building a machine | **15%** | e.g. 50% on it gives 7.5% of the module |
| **CW2:** latter half of the module (November) | **20%** | **multiple choice** |
| **Exam (January)** | **65%** | **Everything in the module can come up** |
- Pass mark is **40%**. **Year in industry needs 55%+** overall in first year (the slide said 65%; the Q&A clarified that 54% removes you from YINI).

> [!warning] Lecturer's advice
> - **Do every coursework.** Students who skipped coursework and relied on the 65% exam ended up failing modules.
> - **Revise a little every week** rather than cramming. All three exams fall at the same time in January.
> - Flag problems (illness, etc.) **early**, not months later.
> - Panopto recordings are a support and *not guaranteed*. This first recording had problems.

## Key terms
**Computer (1613)** · **Abstraction** · **Hardware / Software** · **Machine code** · **Assembly language / assembler** · **High-level language** · **Compiler / Interpreter** · **Vacuum tube** · **Transistor** · **Integrated circuit** · **ENIAC** · **Hollerith tabulator** · **Antikythera mechanism**

## Quick self-test
1. When was "computer" first used, and what did it mean? → *1613, a person who performed calculations.*
2. Give the 1945 definition of a computer. → *An electronic device for storing, manipulating and communicating information, performing calculations, or controlling other devices.*
3. Why did transistors replace vacuum tubes? → *Faster, more durable, cheaper (tubes ran hot and failed).*
4. Order these: assembly, machine code, high-level language. → *Machine code → assembly → high-level.*
5. What translates a high-level language to machine code? → *A compiler or interpreter.*
6. How was ENIAC programmed? → *By rewiring a plug board.*
