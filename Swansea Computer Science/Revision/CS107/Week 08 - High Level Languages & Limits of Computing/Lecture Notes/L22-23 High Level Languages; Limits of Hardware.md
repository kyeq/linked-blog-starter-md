---
module: CS107
week: 8
lecture: 22-23
title: High Level Programming Languages; Limits of Hardware
sources: [Lecture 22-23 slides (Canvas), Worksheet 8 solutions (Canvas)]
tags: [CS107, CS107/week8, oo-design, compilers, paradigms, floating-point, revision]
---

# L22-23 · High Level Programming Languages; Limits of Hardware

> [!summary] In one minute
> **L22.** **Object‑oriented design** solves a problem with self‑contained **objects**. You isolate the real‑world objects, **abstract** similar ones into **classes**, and turn each class's **responsibilities** into **methods**. A **class** is the description, an **object** is an **instance** of it. High‑level code must be **translated**. A **compiler** translates the whole program to machine code first (fast, less portable). An **interpreter** translates and runs one statement at a time (slower, portable). **Java** compiles to **Bytecode**, which the **JVM** interprets. Paradigms: **imperative** (procedural: C, Fortran; object‑oriented: Java, Python) and **declarative** (functional: Lisp, ML; logic: **Prolog**).
> **L23.** Computers store numbers in a **fixed, finite** space, so most real numbers are **approximations**. **Range** and **precision** trade off against each other. Floating point stores **sign, mantissa, exponent** (standard: **IEEE 754**). Errors: **overflow** (too big), **underflow** (too close to zero), **round‑off / representational** (too many digits) and **cancellation** (loss of significance). Rounding: **truncation**, **round‑to‑nearest ties away from zero**, and **ties to even** (IEEE 754's choice, average error 0). Software always contains bugs (~25 per 1,000 lines for standard software).

**Module:** [[CS107 Overview]] · **Prev:** [[L21 Scripting, Permissions, Wildcards & Process Control]] · **Next:** [[L24 Errors, Complexity & Computability]] · **Practice:** [[CS107 W08 Practice - Limits of Computing]]

---

## Part A · High‑level programming languages (L22)

### 1. From bash to high‑level languages
- **Assembly** talks directly to the processor.
- **High‑level languages** hide registers, memory and instructions, so programs are easier for people to write.
- Variables, conditionals, loops and functions all carry over from bash.

### 2. Object‑oriented design
- **OOD** is a problem‑solving method that expresses a solution in terms of **objects**: things that make sense in the problem (a student, a car, a date).
- Solve a problem by:
  1. **Isolating** the objects.
  2. Working out their **properties** and **actions (responsibilities)**.
  3. Letting the objects **collaborate**.

| Term | Meaning | Dinner example |
|---|---|---|
| **Class** | A description of a group of similar objects: **fields** (properties) + **methods** (behaviours) | `People` with name, eye colour; shop(), cook() |
| **Object / instance** | A concrete example of a class with its own field values | you (Alex, brown eyes), friend (Buddy, green eyes) |
| **Method** | A named algorithm defining a behaviour | `shop()`, `cook()` |
| **Instantiation** | Creating an object from a class | enrolling a student creates a `Student` |

**Top‑down OO design steps**
1. Isolate the **real‑world objects** in the problem.
2. **Abstract** objects with similar properties into **classes** (my birthdate, marriage date, dog's birthdate → class `Date`).
3. Determine each class's **responsibilities**, which become its **methods**.

> [!example] Examples from the slides
> - **Library:** objects book copy, member, loan. Loan joins item, borrower and due date. Actions: borrow, return, renew, reserve.
> - **Coffee shop:** class `Order` (drink, size, milk, extras) with `price()`, `addExtra()`, `markReady()`. One class, Monday's 400 orders.
> - **ATM:** `verifyPin()`, `getBalance()`, `withdraw()`, `printReceipt()`. Anything it can't do belongs to another class.

### 3. Translation: compiling vs interpreting
| | Compiler | Interpreter |
|---|---|---|
| How | Translates the **whole program** into machine code in a **preliminary phase**, then it runs | Translates **one statement and immediately executes it**, at runtime |
| Speed | Faster at runtime | Slower |
| Errors | Reported **before** anything runs | Found when that line runs |
| Portability | Low: machine code is tied to the hardware | High: anyone with the interpreter can run the source |
| Example | `gcc hello.c -o hello`, then ship `hello` without the source | `python3 hello.py`, edit and rerun in seconds, but Python must be installed |

- **Assembler:** translates assembly language to machine code. **Execution:** the machine code actually runs.
- **Java (1996):** designed for **portability**. Compiled to **Bytecode**, a standard machine language, then interpreted by the **JVM (Java Virtual Machine)**.
- **Portability** is the ability to run on different machines:
  - **Compiler portability:** a standard language compiles on any machine with the right compiler.
  - **Bytecode portability:** Bytecode runs on any machine with a Bytecode interpreter.

### 4. Programming paradigms
| Paradigm | Describes | Sub‑paradigm | Languages |
|---|---|---|---|
| **Imperative** | **How** to process (the steps) | **Procedural:** sequential instructions grouped into subprograms | Fortran, C, C++ |
| | | **Object‑oriented:** objects and their interactions | Java, Python, Smalltalk, Simula |
| **Declarative** | **What** result you want | **Functional:** based on mathematical functions | Lisp, Scheme, ML (and Haskell) |
| | | **Logic:** facts, rules and questions | **Prolog** |

- The lines blur: **C++** is procedural with OO features, **Java** is OO with procedural features.

```prolog
owns(mary,bo).   owns(ann,kitty).   owns(bob,riley).   owns(susy,charlie).
?- owns(mary,bo).   % true
?- owns(bo,mary).   % false
?- owns(susy,bo).   % false
```

---

## Part B · Limits of hardware (L23)

### 5. Finite representation
- Every value is stored in **bits** in a **fixed‑size box** chosen before the program runs.
- n bits give 2ⁿ values: 8 bits unsigned = **0–255**, 9 bits = 0–511.
- Between any two reals there are infinitely many numbers. ⅓ = 0.333… never ends. The machine stores something **close to** the number.
- **Range:** how large/small a number can be. **Precision:** how many significant digits are kept. The slots are shared, so gaining one costs the other.

### 6. Significant digits
- Leading zeros are **not** significant: 05 = 5.
- Zeros **between** significant digits are significant: both zeros in 1.23004.
- Trailing zeros are significant if within the reporting resolution.
- With 5 digits of precision in signed decimal, the range is −99,999 to +99,999.

### 7. Building a floating‑point scheme (6 decimal digits)
| Layout | Represents | Notes |
|---|---|---|
| `1 2 3 4 5 6` | 123456 | Unsigned integer |
| `+ 1 2 3 4 5` | +12345(0) | Sign takes a slot. Drop the **least significant** digit (error 6, not 100000) |
| `+ 2 1 2 3 4` | +1234 × 10² = 123400 | Exponent takes a slot. Range now ±9,999 × 10⁹ but only **4 significant digits** |
| `+ − 5 1 2 3` | +123 × 10⁻⁵ = 0.00123 | Exponent sign takes a slot so we can get close to 0 |

- A machine stores **sign, mantissa (digits), exponent**: +1 × 6200 × 10⁰.
- **IEEE 754** is the agreed standard for binary floating point. (Single precision: 1 sign bit, 8 exponent bits, 23 mantissa bits.)

### 8. The four errors
| Error | Meaning | Example |
|---|---|---|
| **Overflow** | Result too **large** in magnitude for the range | 8‑bit `11111111 + 1 = 00000000` (256 becomes 0) |
| **Round‑off / representational** | Result has **more precision** than the scheme | π stored in 6 digits: 3.14159, error 0.0000026… |
| **Underflow** | Result too **small** in magnitude (too close to 0) | With 4‑digit mantissa and exponent −9…9, values between 0 and ±0.000000001 are the **underflow gap** |
| **Cancellation** | **Loss of significance** | Adding numbers of very different size, or subtracting nearly equal ones |

> [!example] Cancellation (7‑digit scheme)
> - **Big + tiny:** 1234567 + 0.1234567 = 1234567. The small number contributes nothing.
> - **Close − close:** 1234567 − 1234566 = 0000001. Only **1 significant figure** is left, and any earlier rounding error now dominates.

### 9. Rounding methods
- **Truncation (round to zero / chop):** discard everything after the (n−1)th digit.
- **Round to nearest, ties away from zero:** a tie (5) goes to the larger magnitude.
- **Round to nearest, ties to even:** a tie goes to the neighbour whose last digit is **even**. **IEEE 754 uses this.**

| Input | 9.5 | 10.5 | 11.5 | 12.5 | 13.5 | 14.5 | Avg error |
|---|---|---|---|---|---|---|---|
| Truncation | 9 | 10 | 11 | 12 | 13 | 14 | −0.5 |
| Ties away from zero | 10 | 11 | 12 | 13 | 14 | 15 | +0.5 |
| **Ties to even** | 10 | 10 | 12 | 12 | 14 | 14 | **0.0** |

**Why ties to even?** Half the ties go up and half go down, so errors **cancel out** over many calculations instead of building up.

### 10. Fixing hardware limits
- More bits = more storage and slower processing.
- **Software solutions:** e.g. store a huge number as a **list of smaller numbers** (its positional digits), as arbitrary‑precision libraries do.

### 11. Limits of development
- Testing shows the **presence** of bugs, never their **absence**.
- Typical error rates: **standard software 25 per 1,000 lines**, **good software 2 per 1,000**, **Space Shuttle < 1 per 10,000**.
- **Formal verification:** prove a program correct against a formal specification using a mathematical model (state machines, **labelled transition systems**, algebraic specs, Petri nets).
- **Open source:** source was bundled with machines before 1970, then withheld, now shared again with peer review (often a **BDFL**). Some studies find **lower defect rates** thanks to peer review.

| Famous failure | Cause |
|---|---|
| **Mariner 1** (1962) | Transcription error in a guidance formula. $18.5m probe destroyed |
| **Ariane 5** (1996) | Reused Ariane 4 code. 64‑bit float → 16‑bit signed int conversion **overflowed** |
| **USS Yorktown** (1997) | A 0 entered into a database caused **divide‑by‑zero**, crashing the network and propulsion for ~3 hours |
| **Pac‑Man level 256** | Level stored as an **8‑bit unsigned** int, so it **overflows** and half the screen breaks |
| **Steam for Linux** | `rm -rf "$STEAMROOT/"*` with an empty variable became `rm -rf /*` |
| **KyberSwap** (2023) | Tiny **rounding** disagreement at a price boundary exploited, ~$48m drained |

**What you can do:** never test floats for **equality** (compare within a tolerance), use **integer or decimal types for money**, and test boundary cases.

---

## ⚠️ Common mistakes
- A **class** is not an object. The class is the blueprint, objects are its instances.
- Java is **both** compiled (to Bytecode) **and** interpreted (by the JVM).
- **Declarative** = describes **what**, imperative = describes **how**.
- **Underflow** means too close to **zero**, not "very negative". A very negative number is overflow.
- Ties to even rounds 12.5 **down** to 12. It isn't always "round 5 up".
- When sacrificing a slot, always lose the **least significant** digit.

## 🔗 Related
- [[L06 Data Representation]] for integer ranges and floating point basics.
- [[L04-05 Binary Arithmetic & Two's Complement]] for overflow in binary addition.
- [[L12 Introduction to Low Level Languages]] for machine code and assemblers.
- [[L24 Errors, Complexity & Computability]]
- [[CS107 W08 Practice - Limits of Computing]]

---

## 🃏 Flashcards
#flashcards/CS107/high-level-languages

Object‑oriented design?::Solving a problem with self‑contained objects that have properties and responsibilities and collaborate
Class vs object?::Class = description of a group of similar objects (fields + methods). Object = a concrete instance with its own values
Method?::A named algorithm defining a class's behaviour
Three top‑down OO design steps?::Isolate real‑world objects; abstract them into classes; determine responsibilities (→ methods)
Compiler vs interpreter?::Compiler translates the whole program first, then runs it. Interpreter translates and runs one statement at a time
Which is more portable, compiled or interpreted code?::Interpreted (anyone with the interpreter can run it)
How does Java achieve portability?::Compiled to Bytecode, which the JVM interprets on any machine
Imperative vs declarative?::Imperative describes how to process; declarative describes the result wanted
Four paradigms with a language each?::Procedural (C), object‑oriented (Java), functional (Lisp/ML), logic (Prolog)
Range vs precision?::Range = how large/small; precision = how many significant digits
Three parts of a floating‑point number?::Sign, mantissa, exponent
Overflow error?::Result too large in magnitude to represent
Underflow error?::Result too small in magnitude (too close to zero) to represent
Round‑off (representational) error?::Result needs more precision than the scheme has
Cancellation error?::Loss of significance from adding very different magnitudes or subtracting near‑equal values
Underflow gap?::The unrepresentable range between 0 and the smallest‑magnitude value
Round to nearest, ties to even?::Ties go to the neighbour with an even last digit; IEEE 754's method; average error 0
Round 12.5 with truncation / ties away / ties to even?::12 / 13 / 12
Bugs per 1,000 lines in standard / good software?::25 / 2
What caused the Ariane 5 failure?::Overflow converting a 64‑bit float to a 16‑bit signed integer
Why does Pac‑Man break at level 256?::Level stored in 8 unsigned bits (0–255) overflows
How should you compare two floats?::Within a tolerance, never with exact equality

---

## ✍️ Self‑test
> [!question]- Q1. Design classes for a cinema booking system. Name two classes with fields and methods.
> E.g. `Screening` (film, time, screen, seatsFree; `book()`, `isFull()`) and `Booking` (customer, screening, seats; `cancel()`, `price()`). Answers vary, but each class needs properties and responsibilities.

> [!question]- Q2. Give one advantage and one disadvantage of compiling compared with interpreting.
> Advantage: faster execution, and errors are reported before running. Disadvantage: less portable, and you must recompile after every change.

> [!question]- Q3. Classify: C, Prolog, Java, Lisp.
> C procedural (imperative). Prolog logic (declarative). Java object‑oriented (imperative). Lisp functional (declarative).

> [!question]- Q4. In a 6‑digit decimal scheme, why lose the least significant digit to store the sign?
> It introduces the smallest error: dropping the last digit of 123456 is an error of 6, while dropping the first is an error of 100000.

> [!question]- Q5. Round 7.5, 8.5 and −2.5 to integers using ties to even.
> **8**, **8**, **−2**.

> [!question]- Q6. Which error: (a) 200 + 100 in 8‑bit unsigned; (b) 1,000,000 + 0.0001 in 7 digits; (c) 10⁻¹² in a scheme whose smallest positive value is 10⁻⁹?
> (a) **Overflow**. (b) **Cancellation** (the small number is lost). (c) **Underflow**.

> [!question]- Q7. Why should you never store money in floating point?
> Many decimal values (e.g. 0.1) can't be stored exactly in binary, so round‑off errors build up. Use integers (pence) or a decimal type.

> [!question]- Q8. What does testing prove about software?
> Only that bugs are **present**. It can never prove they are **absent**, which is why formal verification exists.
