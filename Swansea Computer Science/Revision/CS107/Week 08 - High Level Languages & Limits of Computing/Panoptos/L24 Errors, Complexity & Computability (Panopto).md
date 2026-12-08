---
module: CS107
week: 8
lecture: 24
title: Errors, Complexity & Computability
source: Panopto recording "Lecture 24" (52 min, Troy), auto-captions
tags: [CS107, CS107/week8, panopto, parity, check-digit, error-correction, big-o, p-vs-np, halting-problem, revision]
---

# L24 · Errors, Complexity & Computability (Panopto notes)

> [!summary] In one minute
> **Transmission errors** come from **noise** and failing hardware. **Detection:** a **parity bit** (odd or even number of 1s) catches **single-bit** errors but **misses two flips**. A **check digit** is the units digit of the sum of the digits. Detection alone means you **ask for a resend**. **Correction:** **2D parity**: arrange the data in a grid with row and column check digits, and the **wrong row × wrong column locates the error**. The cost is a longer message and more time, which is the same **reliability vs speed** trade-off as **TCP vs UDP**. **Complexity:** **Big-O** describes how time or space **grows with n**, usually the **worst case**: O(1) < O(log n) < O(n) < O(n log n) < O(n²) < O(nᶜ) < O(2ⁿ) < O(n!). **P** = solvable and verifiable in polynomial time. **NP** = verifiable in polynomial time. **NP-complete** = the hardest in NP. **NP-hard** = at least as hard. **P = NP?** is a $1M Millennium Prize problem. **Computability:** the **Turing machine** defines what's computable. The **halting problem** is **unsolvable** (proof by self-contradiction).

**Prev:** [[L22-23 High Level Languages; Limits of Hardware (Panopto)]] · **Next:** [[L25-26 Searching & Sorting (Panopto)]] · **Transcript:** [[transcripts/Lecture 24|Lecture 24 transcript]]

---

## 1. Why errors happen `[00:00]`
- Communication = moving data around. Most errors come from **software**, but **hardware** fails too:
  - **Noise**: anything unwanted bundled with the **signal** (it happens even on fibre optics).
  - **Moving parts wear out** and components degrade.
  - Even **vanishingly unlikely** bugs happen at scale, e.g. the **Intel Pentium floating-point division bug (FDIV)**.
  - Random **bit flips**, possibly caused by **cosmic rays**.
- Step 1 is to **detect** an error (error-detecting codes). Step 2 is to **correct** it (error-correcting codes).

## 2. Parity bits (detection) `[02:06]`
- One **extra bit per byte** so that the total number of **1s** (including the parity bit) is:
  - **Odd parity** → odd. **Even parity** → even.
| Data | # of 1s | Odd-parity bit | Even-parity bit |
|---|---|---|---|
| 11001100 | 4 (even) | **1** | 0 |
| 11001101 | 5 (odd) | **0** | 1 |
- **When it fails:**
  - **Two bits flipped** in the same byte → parity looks fine (not *that* unlikely).
  - It **can't fix** anything. It only says "error!", so you **request the data again**.
  - Both ends must **agree on the scheme** (odd vs even), or every byte looks wrong.

## 3. Check digits (detection) `[08:13]`
- **Sum the digits** and append the **units digit** of the sum (i.e. the sum mod 10).
- 34376 → 3+4+3+7+6 = 23 → check digit **3** → send **343763**.
- It catches more than simple parity, but some errors still produce the same check digit (roughly a 1-in-10 chance of a miss).
- On detection, ask for a resend. **Network protocols do exactly this** (resend that packet).

## 4. Error-correcting codes: 2D parity `[10:14]`
1. Arrange the digits in a **fixed-width grid**.
2. Add a **check digit for every row and every column**, plus one for the check row/column.
3. Send it as one long string.

**Encode 1234:**
```
1 2 | 3
3 4 | 7
----+--
4 6 | 0      → sent as 123 347 460 (over twice as long!)
```
**Decode a received `923 347 460`:**
```
9 2 | 3   ← 9+2 = 11 → 1 ≠ 3   ✗ row 1
3 4 | 7   ✓
4 6 | 0
↑
9+3 = 12 → 2 ≠ 4   ✗ column 1
```
- **Wrong row ∩ wrong column = the error position** (top-left), like Sudoku.
- **Correct it:** which digit makes both checks work? 3 − 2 = **1** and 4 − 3 = **1** → the digit should be **1**.
- All the arithmetic is **mod 10** (with bits it's 2D even/odd parity).
- **The grid width must be agreed:** pad short messages, or use fixed-length bytes. It's agreed in the **handshake** (communication) or in **metadata** (e.g. on an SD card).
- **Limits:** 2D parity corrects **1 error**. **Two errors can't be located.** More errors need higher-dimensional schemes, which mean even larger messages.

### The trade-off: reliability vs speed `[18:21]`
| **TCP** | **UDP** |
|---|---|
| lots of overhead: handshakes, error correction, sequence numbers, retransmission | low overhead, little checking |
| slower but **reliable** | **fast**, and small errors are tolerated |
| email, file transfer | **video streaming, online gaming** (a glitch beats buffering) |

---

## 5. Complexity & Big-O `[20:22]`
- **Algorithm** = a sequence of steps that solves a problem. Complexity analysis arose in the **1960s** from businesses **searching and sorting** their data.
- Two measures: **time complexity** and **space complexity** (memory, historically very expensive).
- **Big-O** describes the **class of function** that the cost grows by as the **input size n** grows. Constants and lower-order terms are dropped (**2n is still O(n)**; 3n³ − 2n² + 5n − 3 is **O(n³)**).
- Usually the **worst case** (a guaranteed upper bound), but best and average cases matter too.
- Problems are framed as **arrays of n elements**, since many structures (graphs, …) can be represented as arrays.

| Big-O | Name | Example |
|---|---|---|
| **O(1)** | constant | **array access** by index |
| **O(log n)** | logarithmic | **binary search** (halves the search space each step; needs sorted data) |
| **O(n)** | linear | **print every element** |
| **O(n log n)** | linearithmic | good sorts, e.g. **quicksort** (average) |
| **O(n²)** | quadratic | simple sorts: compare each element with every other |
| **O(nᶜ)** | **polynomial** (cubic, quartic…) | many complex problems |
| **O(cⁿ)** e.g. 2ⁿ | **exponential** | bad news |
| **O(n!)** | factorial | brute-force **travelling salesperson** |

| n | log₂n | n log₂n | n² | 2ⁿ | n! |
|---|---|---|---|---|---|
| 10 | 3.3 | 33 | 100 | 1,024 | 3.6 million |
| 25 | 4.6 | 116 | 625 | 33.5 million | 1.6 × 10²⁵ |

> [!note] Correction: the lecture said "log₂n is the opposite of n²". In fact **log₂n is the inverse of 2ⁿ** (log₂8 = 3 because 2³ = 8).

## 6. Complexity families: P, NP & co. `[36:51]`
A **problem's** complexity = that of its **best known algorithm**.
| Class | Meaning |
|---|---|
| **P** | **solved *and* verified** in **polynomial time** on a deterministic machine (the "nice" class) |
| **NP** | a proposed solution can be **verified** in polynomial time (solving may need a **non-deterministic** machine) |
| **NP-complete** | the **hardest problems in NP**. If **any one** is solvable in polynomial time, **all of NP** is (mathematicians **reduce** problems to known ones) |
| **NP-hard** | **at least as hard** as NP problems. The solution **may not even be verifiable** in polynomial time |
- **P = NP?** is one of the **7 Clay Millennium Prize Problems** (May 2000, **$1M each**). **One has been solved** (the Poincaré conjecture). Solve P = NP and you're guaranteed a place in history.
- *(Current events: OpenAI has claimed an AI solution to another Millennium problem. It's disputed, and the prize only pays out 2 years after publication and verification.)*

## 7. Computability: unsolvable problems `[43:00]`
- **Hilbert (1900)** posed a set of problems (**23**) aiming to put mathematics on sound formal foundations: prove every true statement and no false ones.
- **Gödel** (born in Brno): **incompleteness**. Any sufficiently rich system has **true statements that can't be proved**.
- **Church** (**lambda calculus**) and **Turing** independently showed that **some problems can't be solved by any algorithm**.
- **Turing machine:** an **infinite tape** of symbols + a **read/write head** that moves left and right + a **control unit** (rules). Anything **computable** can be computed by a Turing machine.
- **Turing complete** = can simulate a Turing machine: most programming languages, and also games, office software, even physical objects.
- A problem is **unsolvable** if no Turing machine solution can exist. **One counterexample is enough** to show that unsolvable problems exist.

### The halting problem `[47:01]`
**Question:** can a program **A** decide, **without just running it**, whether *any* program P (with input) will **halt** or **loop forever**?

**Proof by contradiction:**
1. Suppose A exists and is always right.
2. Build **B**: given program P, use A. **If P halts → loop forever. If P loops → halt.**
3. Feed **B to itself**:
   - If B halts → B loops forever. ✗
   - If B loops forever → B halts. ✗
4. It's a **paradox**, so A **can't exist**. The halting problem is **unsolvable** for programs in *any* language, because nothing language-specific was assumed.

## Quick self-test
1. Even parity bit for 1011001? → 4 ones → **0**
2. Can a parity bit detect two flipped bits? → **No.**
3. Check digit for 52814? → 5+2+8+1+4 = 20 → **0**
4. How does 2D parity find an error? → **The intersection of the failing row and failing column.**
5. How many errors can 2D parity correct? → **One**
6. When should you choose UDP over TCP? → **When speed matters more than perfection: streaming, gaming.**
7. Order these: n², log n, n!, 1, n log n, 2ⁿ, n → **1 < log n < n < n log n < n² < 2ⁿ < n!**
8. What is binary search's complexity, and why? → **O(log n): it halves the search space each step.**
9. P vs NP in a sentence? → **P: easy to solve. NP: easy to *check*. Are they the same?**
10. What makes a problem NP-complete? → **It's in NP and every NP problem reduces to it.**
11. Three parts of a Turing machine? → **Infinite tape, read/write head, control unit (rules)**
12. Why is the halting problem unsolvable? → **A decider could be turned against itself to give a contradiction.**
