---
module: CS107
week: 8
lecture: 22-23
title: High Level Programming Languages; Limits of Hardware (Representation Errors)
source: Panopto recording "Lecture 22 & 23" (94 min, Troy), auto-captions
tags: [CS107, CS107/week8, panopto, high-level-languages, oop, compilers, interpreters, paradigms, floating-point, overflow, software-errors, revision]
---

# L22–23 · High Level Languages; Limits of Hardware (Panopto notes)

> [!summary] In one minute
> **L22:** **High-level languages (HLLs)** use **abstraction** to hide registers and addresses, so more people can write programs faster with fewer errors. **OOP:** break a problem into **objects** (nouns) → group them into **classes** (blueprints) → **instances** have their own field values → **responsibilities** become **methods**. **Encapsulation** controls who can access what. **Translation:** a **compiler** translates the whole program up front (fast, machine-specific). An **interpreter** translates and runs **statement by statement** (portable, slower). **Java** compiles to **bytecode** run by the **JVM** (both). **Paradigms:** **imperative** (procedural, OO) vs **declarative** (functional, logic/**Prolog**).
> **L23:** Machines are **finite and discrete**, so numbers are approximated. There's a trade-off between **range and precision**. Floating point = **sign, mantissa, exponent**. The error types are **overflow, underflow (underflow gap), round-off/representation, and cancellation**. IEEE uses **round ties to even** (average error ≈ 0). **All real software has bugs**: "testing shows the presence, not the absence, of bugs" (**Dijkstra**). Fixes include **formal verification** and **open source** peer review. Famous failures: Mariner 1, **Ariane 5**, USS Yorktown, Pac-Man level 256, Steam `rm -rf /*`, KyberSwap.

**Prev:** [[L21 Shell Scripting (Panopto)]] · **Next:** [[L24 Errors, Complexity & Computability (Panopto)]] · **Transcript:** [[transcripts/Lecture 22 23|Lecture 22+23 transcript]]

---

# Lecture 22: High Level Programming Languages

## 1. Why high-level languages? `[00:03]`
- **Machine code:** processor-specific and super-optimised. It's rarely written by hand now (only for very efficient code on specific devices). **Assembly:** mnemonics, slightly easier.
- **Shell (bash) is interpreted**: it responds to each line as you type it.
- **HLLs** apply **abstraction**: they hide registers, memory locations and instruction names. They keep variables, conditionals, loops and functions, and add **classes, methods, concurrency management**…
- Result: experts write more programs **faster with fewer errors**, and **far more people can program** than 50 years ago (alongside cheaper hardware and wider education).
- *Aside:* **APL** ("A Programming Language", Ken Iverson) used special symbols for everything.

## 2. Object-oriented design `[04:04]`
- Decompose the problem into **self-contained entities = objects**. An object holds **just enough** information for its role in the problem, and no more.
- Objects ≈ **nouns**, which needn't be physical: student, car, **time**, **date**.
- **Process:**
  1. **Isolate the real-world objects** in the problem.
  2. **Abstract** objects with similar properties into **classes**.
  3. **Determine responsibilities** (what each class knows and does) and how the classes **collaborate**.

### Class vs object vs method `[08:17]`
| Term | Meaning | Example ("you and a friend fix dinner") |
|---|---|---|
| **Class** | the description/**blueprint** of a group of similar objects (**fields** + **methods**), written once | `Person` with fields `name`, `eyeColour` and methods `shop()`, `cook()` |
| **Object / instance** | a concrete example created from the class, with **its own field values** | `you` (name = Alex, eyes = brown), `friend` |
| **Method** | a named algorithm/behaviour (≈ a **function** in non-OO languages) | `cook()` |
- **Analytic** view of a class: use it to tell whether something *is* one. **Synthetic** view: use it as a recipe to *create* one. OOP mostly thinks synthetically.
- **Date example:** my birthday, a friend's wedding date and the cat's birthday are **three instances of one `Date` class**.
- **Class-level responsibilities:** creating objects, utilities that need no instance (e.g. converting a date format). **Object-level:** work on its own fields, compare, behave.
- **Encapsulation** `[14:23]` = deciding **who** can access an object's state and behaviour. (Much more in Java next semester.)

### More examples
- **Library:** classes `Book`, `Member`, `Loan` (links an item + borrower + date). Actions: borrow, return, renew, reserve.
- **Student record:** one `Student` class with many instances, each with its own values. Creating one = **instantiation**. Data comes from the **user** (name), is **generated** (unique student number), or comes from the **environment** (enrolment date).
- **ATM responsibilities → methods** (terse active verbs): `verifyPIN`, `getBalance`, `withdraw`, `printReceipt`. Things the ATM can't do belong to **another class** (e.g. a remote bank database checks a **hashed and salted** PIN. Never store passwords in plain text).

## 3. Compilers & interpreters `[20:39]`
| | **Compiler** | **Interpreter** |
|---|---|---|
| When | translates the **whole program once** (compile time), then runs it | translates + executes **one statement at a time** at **runtime** |
| Speed | **faster** | slower |
| Portability | **low**: output is machine-specific | **high**: anyone with the source + interpreter can run it |
| Ship | a **binary** (no source needed) | the **source**, and the user needs the interpreter |
- Modern languages often compile to an **intermediate language** first.
- **The classic trade-off: portability/flexibility vs speed.** 1950s expert programmers scorned HLLs because hand-written machine code was faster. Compilers are much better now.
- **FORTRAN** (1954) = **FOR**mula **TRAN**slator.

### Why "compiler"? `[26:56]`
- **Grace Hopper** (UNIVAC) and colleagues kept reusable **routines** (e.g. floating-point division) in notebooks and shared them, then stored them in the computer to call by name (the origin of **functions**).
- Programs were mostly **assembled from pre-written routines**, i.e. **compiled**. So "compiler" predates "programming language" (a term from the late 1950s and early 1960s).

### Java: compiled *and* interpreted `[29:00]`
- Java source → **bytecode** (a standard, machine-independent code) → the **JVM (Java Virtual Machine)** interprets it on each machine. **Write once, run anywhere**: you need a JVM for each architecture.
- *(The lecture said Java was "introduced in 1966". It was actually **1995**.)*
- Python also uses bytecode internally, but behaves like an interpreted language.

### Demo: C vs Python `[31:06]`
```sh
which gcc            # is it installed, and where?  (gcc -v → version)
gcc hello.c -o hello # compile → binary 'hello' (unreadable machine code)
./hello              # Hello, World
python3 hello.py     # no build step: interpreted line by line
```
- The compiled `hello` runs **only on the same architecture** (you can't hand it to a Windows user).
- The standard Python interpreter (**CPython**) is written in **C**. C compilers are written in **C** (**bootstrapping**: a small core in machine code builds the rest). C was created by **Dennis Ritchie**; Unix by **Ken Thompson** and Ritchie.
- `alias python=python3` is a bash convenience.

## 4. Programming paradigms `[39:12]`
| Paradigm | Idea | Examples |
|---|---|---|
| **Imperative** | describes **actions/processes** ("do this") | |
| ↳ Procedural | a sequence of instructions grouped into subprograms | FORTRAN, C, (Python) |
| ↳ Object-oriented | objects interacting | **Simula 67** (the first), **Smalltalk**, Java, (Python, C++) |
| **Declarative** | describes **results/what you want**, not how | |
| ↳ Functional | based on **mathematical functions** (inputs → outputs) | Lisp, Scheme, **ML** (→ OCaml, F#) |
| ↳ Logic | **facts + rules + queries** in symbolic logic | **Prolog** |
- Modern languages **mix paradigms** (Python can be procedural or OO).
- **ML** ("MetaLanguage") was made for a theorem prover by **Robin Milner** at Edinburgh. Milner previously worked **at Swansea**.
- Declarative languages are rarer, but there's a **Year 2 module** on them.

**Prolog example `[43:23]`**
```prolog
owns(mary, bo).   owns(mary, kitty).
owns(bob, riley). owns(susie, charlie).
?- owns(mary, bo).   % true
?- owns(bo, mary).   % false (owns isn't symmetric unless you say so)
?- owns(susie, bo).  % false
```
Useful for knowledge representation, robotics rules and legal reasoning.

---

# Lecture 23: Limits of Hardware (Representation Errors) `[45:29]`

## 5. Finite machines, continuous world
- The real world is **continuous**. Machines are **discrete** (separable values) and **finite**. *(**Discrete** = separate. **Discreet** = subtle.)*
- Every number is stored in a **fixed number of bits**, chosen **before** the program runs. n bits → **2ⁿ values** (8 bits → 0–255, 9 bits → 0–511): bigger, but **always finite**.
- **1/3 can't be stored exactly** (a recurring digit). We store something **close** to the number, and **errors compound** over repeated calculations.

## 6. Range vs precision `[51:41]`
- **Range:** how large or small a number can be. **Precision:** how many significant digits you keep.
- With a fixed number of slots, **gaining range costs precision** (and vice versa).
- **Scientific notation:** 6200 = **6.2 × 10³** → stored as **sign** (+), **mantissa** (6.2), **exponent** (3). The **base** (10, or 2) usually isn't stored.

### Significant digits `[55:53]`
- Non-zero digits are significant (within the reporting resolution).
- **Leading zeros are not** (05 = 0005 = 5).
- **Zeros between non-zero digits are** (123.004).
- Trailing zeros are significant only **within the resolution**.

### Worked example: 6 decimal slots storing 123,456 `[57:58]`
| Add… | Sacrifice | Stored | Error |
|---|---|---|---|
| (unsigned) | – | 123456 | 0 |
| **sign** | the least significant digit (not the most!) | 12345_ → 123,450 | 6 |
| **exponent** | another LSD | 1234 × 10² = 123,400 | 56 |
| **exponent sign** | another LSD | 123 × 10³ = 123,000 | 456 |
- Each step **increases range** (big numbers, then tiny numbers like 0.00123) but **reduces precision**.
- The real standard is **IEEE 754 floating point** (single and double precision).

## 7. Types of error `[62:12]`
| Error | Cause | Example |
|---|---|---|
| **Overflow** | the result is **too large** for the range | 8-bit `11111111 + 1` → **0** (should be 256) |
| **Round-off / representational** | the result needs **more precision** than the scheme has | π stored in 6 digits |
| **Underflow** | the result is **too close to zero** (smaller than the smallest representable magnitude) | anything between 0 and ±1×10⁻⁹ in the example scheme is the **underflow gap** |
| **Cancellation** | lost significance from adding numbers of **very different magnitude** or subtracting **nearly equal** numbers | 1234567 + 0.1234567 = 1234567, so **A + B = A while B ≠ 0** (it breaks arithmetic!) |

### Rounding `[64:16]`
| Method | Rule | Average error (example) |
|---|---|---|
| **Truncation / chop** (toward zero) | drop the extra digits | −0.5 |
| **Round to nearest, ties away from zero** | the "school" rule: 15 → 20 | +0.5 |
| **Round to nearest, ties to even** (**IEEE default**) | ties go to the **even** last digit: 0.15 → 0.2, 0.25 → 0.2 | **≈ 0** (errors cancel out) |

### Fixes `[72:28]`
- **More bits:** **double** vs single precision means more memory and slower processing.
- **Software arbitrary precision:** store a big number as a **list of smaller numbers** (one per digit or word). It needs more complex arithmetic, more memory and more time.
- **Choose per use:** high precision where it matters (e.g. ballistics tables), cheap types elsewhere.

## 8. Limits of development: software always has bugs `[74:35]`
- **Maurice Wilkes** (EDSAC, Cambridge, 1949) realised on a staircase that much of his life would be spent **finding and fixing errors in his own programs**.
- **Dijkstra:** *"Testing can demonstrate the **presence** of bugs, but not their **absence**."*
- Rough error rates: **~25 bugs per 1000 lines** on average, **~2 per 1000** for very good software, and **< 1 per 10,000** for critical systems (e.g. the space shuttle).

### Two approaches to fewer bugs
| **Formal verification** `[78:40]` | **Open source** `[82:46]` |
|---|---|
| Treat the program as a **mathematical object** and **prove** it meets a **formal (unambiguous) specification**, or **model-check** an abstract model (finite state machines, labelled transition systems, algebraic specification, Petri nets) | "Many eyes": the source is shared, contributions are **peer-reviewed**, often with a **benevolent dictator for life** |
| ✔ high confidence, **required for safety, security and military-critical systems** | ✔ studies show **lower defect rates** and faster patches |
| ✘ needs lots of maths, slow, costly, and the specification itself might be wrong | ✘ harder to monetise, mostly volunteers, sometimes less polished |
- History: before about 1970, **source code shipped with computers**. In the late 1970s software became a product, and companies withheld source to protect the brand and prevent copying. Collaborative open source grew from the 1990s (e.g. **GCC**).

## 9. Famous software failures `[86:54]`
| Case | Year | What went wrong |
|---|---|---|
| **Mariner 1** (Venus probe) | 1962 | a **transcription error** in the guidance code. Veered off course and was destroyed (≈ $18.5M) |
| **Ariane 5** | 1996 | reused Ariane 4 code: converting sideways velocity from a **64-bit float to a 16-bit signed int** caused an **overflow**. The rocket turned 90° and self-destructed |
| **USS Yorktown** "smart ship" | 1997 | a crew member entered **0**, giving an **unhandled divide-by-zero**. All systems were down for about 3 hours |
| **Pac-Man** level 256 | – | **8-bit level counter overflow** garbled the screen and made it unplayable |
| **Steam for Linux** uninstaller | – | `rm -rf "$STEAMROOT/"*`. If the variable was **empty**, this became **`rm -rf /*`** and deleted everything (the "handling" was a comment: "scary!") |
| **KyberSwap Elastic** | 2023 | a tiny **rounding difference at a price boundary** was exploited to count liquidity twice. About $48M was drained |

> [!important] Good practice
> - **Never test floating-point values for equality.** Compare within a **tolerance**: `abs(a − b) < ε`.
> - **Money:** use **integer** (pennies) or **decimal** types, **never float**.
> - **Test boundaries** thoroughly.
> - Representation errors produce **wrong answers that look exactly like right ones**.

## Quick self-test
1. Class vs object? → **Blueprint (fields + methods, written once) vs a concrete instance with its own values**
2. Three steps of OO design? → **Find the objects → abstract into classes → assign responsibilities/collaboration.**
3. What is encapsulation? → **Controlling who can access an object's state and behaviour.**
4. Compiler vs interpreter? → **Whole program up front (fast, machine-specific) vs statement by statement at runtime (portable, slower)**
5. How is Java both? → **Compiled to bytecode, then interpreted by the JVM.**
6. Why "compiler"? → **Hopper-era programs were compiled from pre-written routines.**
7. Imperative vs declarative? → **How (actions) vs what (results)**. Prolog = **logic**, Lisp/ML = **functional**.
8. Range vs precision? → **How big/small vs how many significant digits.** They trade off.
9. Name the 4 error types. → **Overflow, underflow, round-off, cancellation**
10. Why does IEEE round ties to even? → **The average rounding error ≈ 0.**
11. What caused Ariane 5's failure? → **A 64-bit float → 16-bit int conversion overflow.**
12. Dijkstra on testing? → **It shows the presence of bugs, not their absence.**
13. How should you compare floats, and how should you store money? → **Within a tolerance; integers/decimals**
