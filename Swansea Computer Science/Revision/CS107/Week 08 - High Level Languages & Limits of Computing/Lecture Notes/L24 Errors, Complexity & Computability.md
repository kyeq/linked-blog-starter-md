---
module: CS107
week: 8
lecture: 24
title: Errors, Complexity and Computability
sources: [Lecture 24 slides (Canvas), Worksheet 8 solutions (Canvas)]
tags: [CS107, CS107/week8, parity, big-o, complexity, halting-problem, revision]
---

# L24 · Errors, Complexity and Computability

> [!summary] In one minute
> Hardware fails, so data needs checks. **Error‑detecting codes** spot an error. **Error‑correcting codes** also work out the right value. A **parity bit** makes the count of 1s **odd** or **even** (detects one flipped bit). A **check digit** stores the **units digit of the sum** of the digits. **2D parity** puts the message in a grid with a check digit per row and column, so a single error sits where a bad row meets a bad column and **can be corrected**. **Big‑O** gives the **worst‑case upper bound** of an algorithm's growth: O(1) < O(log N) < O(N) < O(N log N) < O(N²) < O(2ᴺ) < O(N!). **P** = solvable and verifiable in polynomial time. **NP** = verifiable in polynomial time. **NP‑complete** = the hardest in NP. A **Turing machine** defines what is computable, and the **Halting Problem** is **unsolvable** (proof by contradiction).

**Module:** [[CS107 Overview]] · **Prev:** [[L22-23 High Level Languages; Limits of Hardware]] · **Next:** [[L25-26 Searching & Sorting]] · **Practice:** [[CS107 W08 Practice - Limits of Computing]]

---

## 1. Detection vs correction
- Hardware fails: electrical signals vary and degrade, and moving parts wear out.
- **Error‑detecting code:** tells you an error happened, so you can ask for the data again.
- **Error‑correcting code:** detects the error **and** deduces the correct value.

## 2. Parity bits
- One extra bit per byte so the number of 1s in the 9 bits is **odd** (odd parity) or **even** (even parity).

| Byte | 1s | Odd parity | Even parity |
|---|---|---|---|
| 11001100 | 4 | 11001100‑**1** | 11001100‑**0** |
| 11001101 | 5 | 11001101‑**0** | 11001101‑**1** |
| 01011110 | 5 | 01011110‑**0** | 01011110‑**1** |

- **When does it fail?** If **two** bits flip, the count's odd/even status is unchanged, so the error goes undetected. It also only **detects** and can't say which bit is wrong.

## 3. Check digits
- Sum the digits and append the **units digit** of the sum.
- 34376 → 3+4+3+7+6 = 23 → send **34376‑3**.
- 145678 → 31 → send **145678‑1**.

## 4. 2D parity (error correction)
1. Choose a grid **width** and fill the message row by row (pad the last row if needed).
2. Add a check digit (units digit of the sum) to the end of every **row** and the bottom of every **column**, plus a corner check.
3. Send it row by row.

> [!example] Sending "1234" (width 2)
> ```
> 1 2 | 3      1+2 = 3
> 3 4 | 7      3+4 = 7
> ----+--
> 4 6 | 0      1+3 = 4, 2+4 = 6, 3+7 = 10 → 0
> ```
> Transmitted: **123347460**.
> Received **923347460**: row 1 gives 9+2 = 11 → 1 ≠ 3 and column 1 gives 9+3 = 12 → 2 ≠ 4. The error is at their **intersection** (top left). Solve 1+2 = 3 → the digit should be **1**.

- In binary, each byte is a row with a parity bit, plus a final parity row.
- An **n‑dimensional** parity check can correct up to **n/2** errors. Two errors need a 4D scheme, which costs more computation and a bigger message.

## 5. Comparing algorithms
- **Time complexity:** how long the algorithm takes for a given input size.
- **Space complexity:** how much memory it needs.
- **Big‑O notation:** expresses complexity as the **fastest‑growing term**, relative to the problem size N. It is the **upper bound**, so we use the **worst case**, which guarantees the algorithm finishes within that time and shows how it **scales**.

## 6. Orders of complexity
| Big‑O | Name | Example |
|---|---|---|
| O(1) | **bounded / constant** | assign the iᵗʰ element of an array |
| O(log₂ N) | **logarithmic** | **binary search** (halves the data each step) |
| O(N) | **linear** | print every element of a list |
| O(N log₂ N) | **linearithmic** | **quicksort, heapsort, mergesort** |
| O(N²) | **quadratic** | simple sorts (bubble, selection, insertion) |
| O(Nᶜ) | **polynomial** | |
| O(Cᴺ) e.g. O(2ᴺ) | **exponential** | |
| O(N!) | **factorial** | **travelling salesperson** (brute force) |

At N = 10: log N ≈ 3.3, N log N ≈ 33, N² = 100, 2ᴺ = 1,024, N! = 3,628,800. At N = 20, N! ≈ 2.4 × 10¹⁸.

## 7. Complexity classes
- A problem is classified by its **least complex** known algorithm.
- **Polynomial‑time:** order can be written as a polynomial in N (N is not in an exponent).
- **Class P:** **solved and verified** by a **deterministic** processor in polynomial time.
- **Class NP:** solved in polynomial time by a **nondeterministic** processor, and **verified** by a deterministic one in polynomial time.
- **NP‑complete:** the **hardest** problems in NP. If any one can be solved in polynomial time, all NP problems can: the **P = NP** question.
- **NP‑hard:** at least as hard as NP problems, but solutions may **not** be verifiable in polynomial time.

## 8. Computability
- **Turing machine (Alan Turing):** a control unit, a read‑write head and an **infinite tape** of symbols. Anything intuitively computable can be computed by one.
- **Turing complete:** a system that can simulate a Turing machine. Java and Python are, and so (famously) are PowerPoint, Excel, Minecraft, Magic: The Gathering and Minesweeper.
- A problem is **unsolvable** if no Turing machine solution can exist.

### The Halting Problem (proof by contradiction)
1. **Assume** a program H can always say whether any program halts on given data.
2. Build program **A** that uses H, then does the **opposite**: if H says "halts", A loops forever; if H says "loops", A halts.
3. Run **A on itself**.
4. If H says A halts, A loops. If H says A loops, A halts. Either way H is **wrong**.
5. So H **cannot exist**, and the Halting Problem is **unsolvable**.

---

## ⚠️ Common mistakes
- A single parity bit **detects** but cannot **correct**, and misses **two** flipped bits.
- Check digits use the **units digit** of the sum (mod 10), not the whole sum.
- In 2D parity, the error is where the **failing row and failing column cross**. Recompute the digit from either check.
- Big‑O describes the **worst case** and growth rate. Drop constants and smaller terms: 3N² + 5N is O(N²).
- NP does **not** mean "non‑polynomial". It means **nondeterministic polynomial** time.
- The Halting Problem isn't "hard", it is **impossible** for any algorithm.

## 🔗 Related
- [[L22-23 High Level Languages; Limits of Hardware]]
- [[L25-26 Searching & Sorting]] for binary search and the sorting algorithms' Big‑O.
- [[CS107 W08 Practice - Limits of Computing]]

---

## 🃏 Flashcards
#flashcards/CS107/complexity

Error‑detecting vs error‑correcting code?::Detecting only says an error happened; correcting also works out the right value
Odd parity?::Parity bit set so the total number of 1s (byte + parity) is odd
Even parity bit for 10110110?::1 (five 1s → make it six)
When does a single parity bit fail?::When an even number of bits (e.g. two) flip
Check digit for 34376?::3 (sum 23, units digit)
How does 2D parity locate an error?::The error sits where a failing row check meets a failing column check
An n‑dimensional parity check can correct how many errors?::Up to n/2
Big‑O describes which case?::The worst case (upper bound)
Time vs space complexity?::Time = how long; space = how much memory
O(log N) example?::Binary search
O(N log N) example?::Mergesort, quicksort, heapsort
O(N²) example?::Simple sorts such as bubble or selection sort
O(N!) example?::Travelling salesperson (brute force)
Class P?::Solvable and verifiable by a deterministic processor in polynomial time
Class NP?::Solvable by a nondeterministic processor in polynomial time; verifiable deterministically in polynomial time
NP‑complete?::Hardest problems in NP; solving one in polynomial time would solve all NP
NP‑hard?::At least as hard as NP; solutions may not be verifiable in polynomial time
Turing machine parts?::Control unit, read‑write head, infinite tape of symbols
Turing complete?::Able to simulate a Turing machine
Halting Problem?::Deciding whether any program halts on any input; proved unsolvable by contradiction

---

## ✍️ Self‑test
> [!question]- Q1. Give the odd and even parity transmissions for 01100001.
> Three 1s. Odd: **01100001‑0**. Even: **01100001‑1**.

> [!question]- Q2. Find the check digit for 987654.
> 9+8+7+6+5+4 = 39 → **987654‑9**.

> [!question]- Q3. Encode "5823" with 2D check digits (width 2).
> Rows 5 8 | 3 and 2 3 | 5. Columns 7, 1, and corner 3+5 = 8 → 8. Message: **583235718**.

> [!question]- Q4. Put in order of growth: O(N²), O(1), O(N!), O(N log N), O(log N), O(2ᴺ), O(N).
> O(1) < O(log N) < O(N) < O(N log N) < O(N²) < O(2ᴺ) < O(N!)

> [!question]- Q5. An algorithm takes 4N² + 10N + 7 steps. What is its Big‑O and why?
> **O(N²)**. Big‑O keeps only the fastest‑growing term and drops constants.

> [!question]- Q6. Why do we usually quote worst‑case complexity?
> It is a guarantee: the algorithm will always finish within that bound, even on the worst input.

> [!question]- Q7. Explain the difference between P and NP.
> P problems can be **solved** and checked quickly (polynomial time). NP problems can be **checked** quickly, but no known polynomial algorithm **solves** all of them.

> [!question]- Q8. Outline the proof that the Halting Problem is unsolvable.
> Assume a halting decider H exists. Build A that does the opposite of what H predicts. Run A on itself: if H says it halts it loops, and vice versa. That contradiction means H can't exist.
