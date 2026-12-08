---
module: CS107
week: 8
type: practice
sources: [Worksheet 8 – Limitations of Computing (+ solutions)]
tags: [CS107, CS107/week8, practice]
---

# W08 Practice · Limitations of Computing

Based on **Worksheet 8**. Round each number to **5 significant figures**.
Notes: [[L22-23 High Level Languages; Limits of Hardware]] · [[L24 Errors, Complexity & Computability]]

Numbers: **i** 2345262 · **ii** 6784358 · **iii** 5262312234 · **iv** 112 · **v** 0012134535

## 8.1 Round by truncation
> [!question]- Round i–v by truncation.
> i **23452** · ii **67843** · iii **52623** · iv **112** (only 3 significant figures) · v **12134** (leading zeros aren't significant)
> Truncation just discards every digit after position n−1. No rounding happens.

## 8.2 Ties away from zero
> [!question]- Round i–v to nearest, ties away from zero.
> i **23453** (next digit 6, round up) · ii **67844** (tie 5, away from zero) · iii **52623** (next digit 1) · iv **112** · v **12135** (tie 5, round up)

## 8.3 Ties to even
> [!question]- Round i–v to nearest, ties to even.
> i **23453** (6, so round up anyway) · ii **67844** (tie: 3 is odd, go to even 4) · iii **52623** · iv **112** · v **12134** (tie: 4 is already even, stay)

> [!warning] How the worksheet treats ties
> The worksheet only looks at the **single digit after the cut** and calls a 5 a tie. Strictly, a tie needs everything after the cut to be exactly half (5, 50, 500…). For ii the remainder is "58" and for v it is "535", both **more** than half, so true round‑to‑nearest gives **67844** and **12135** whatever the tie rule. In the exam, follow the lecture's method but mention this if a question is ambiguous.

## 8.4 Pop quiz – match the terms
> [!question]- Match: cancellation error, overflow error, transmission error, linear time, underflow error, linearithmic time, odd parity, NP complexity.
> - Cancellation error → error resulting in **loss of significance**
> - Overflow error → error from going **too large** in magnitude
> - Transmission error → error during **message passing**
> - Linear time → **O(N)**
> - Underflow error → error from going **too small** in magnitude
> - Linearithmic time → **O(N log N)**
> - Odd parity → **no match**. "Count of 1s is even" describes **even** parity
> - NP → **no match**. NP is **nondeterministic polynomial** time, not "non‑polynomial"

## 8.5 2D error correction
> [!question]- You receive 6736917566801461, sent with 2D check digits. Find and correct any error.
> 16 digits → a 4 × 4 grid (3 data columns + check column, 3 data rows + check row):
> ```
> 6 7 3 | 6
> 9 1 7 | 5
> 6 6 8 | 0
> ------+--
> 1 4 6 | 1
> ```
> - Row 2: (9+1+7) mod 10 = 7 ≠ **5** ✗
> - Column 3: (3+7+8) mod 10 = 8 ≠ **6** ✗
> - So the error is at **row 2, column 3** (the 7).
> - Solve (9+1+x) mod 10 = 5 and (3+x+8) mod 10 = 6 → **x = 5**.
> - Original message: **673915668**.

## 8.6 Parity bits (even parity)
> [!question]- Give the transmitted message for 10110110, 10011000, 01000010, 10110100.
> **10110110‑1** · **10011000‑1** · **01000010‑0** · **10110100‑0**

## Extra practice
> [!question]- E1. Using odd parity, which received bytes contain an error? 101100111, 011011010, 111111110
> Count all 9 bits: 6 ones ✗ error · 5 ones ✓ · 8 ones ✗ error.

> [!question]- E2. Received 2D message (width 2) 435768189. Is there an error?
> Grid: 4 3 | 5 · 7 6 | 8 · 1 8 | 9. Row 1: 7 ≠ 5 ✗. Row 2: 13 → 3 ≠ 8 ✗. Two rows fail, so there are at least two errors (or the checks are wrong), which this scheme **can't correct**. Ask for a resend.

> [!question]- E3. Find the Big‑O: (a) a loop over N items containing a loop over N items; (b) halving a search range until one item is left; (c) trying every ordering of N cities.
> (a) **O(N²)** · (b) **O(log N)** · (c) **O(N!)**

## Challenge
> [!question]- Write a program that takes a string of decimal digits and a grid width and prints the 2D check‑digit message (and the grid).
> Outline (Python):
> ```python
> def encode(msg, w):
>     digits = [int(c) for c in msg]
>     while len(digits) % w: digits.append(0)        # pad
>     rows = [digits[i:i+w] for i in range(0, len(digits), w)]
>     out = []
>     for r in rows:
>         out += r + [sum(r) % 10]
>     cols = [sum(r[c] for r in rows) % 10 for c in range(w)]
>     corner = sum(sum(r) % 10 for r in rows) % 10
>     out += cols + [corner]
>     return "".join(map(str, out))
>
> print(encode("1234", 2))   # 123347460
> ```
