---
module: CS107
week: 1
lecture: 3
title: Number Systems
source: Panopto recording "Lecture 3" (57 min), auto-captions
tags: [CS107, CS107/week1, panopto, number-systems, revision]
---

# L03 · Number Systems (Panopto notes)

> [!summary] In one minute
> **Data representation** means organising information so it can be understood and processed **efficiently, reliably and safely**. The **Ariane 5** explosion shows what goes wrong when it fails. Number categories are **ℕ ⊂ 𝕎 ⊂ ℤ ⊂ ℚ ⊂ ℝ**. All bases use **positional notation**: digit × base^position, with positions counted **from 0 on the right**. **To decimal:** expand and sum. **From decimal:** repeatedly divide and read the remainders **bottom-up**. **Binary ↔ octal:** groups of **3** bits. **Binary ↔ hex:** groups of **4** bits.

**Lecture notes:** [[L03 Number Systems]] · **Prev Panopto:** [[L01-02 The Big Picture (Panopto)]] · **Next Panopto:** [[L04-05 Binary Arithmetic & Two's Complement (Panopto)]] · **Transcript:** [[transcripts/Lecture 3|Lecture 3 transcript]]

---

## 1. What is data representation? `[04:29]`
- Representing information **in a meaningful way** so that people *and computers* can understand it and act on it.
- It's about **organising and structuring** information so there's **no miscommunication**: taking real-world processes and getting them into a computer.
- Choosing the right representation and following best practice makes systems **efficient, reliable and safe**.
- Four broad types: **textual, numerical, visual, multimedia**. Garbled symbols when you open a document in the wrong program are a representation/conversion mismatch.

> [!example] Ariane 5 `[06:33]`
> The rocket exploded **37 s after launch**, costing about **$370 million**. A **floating-point velocity** was written into a **16-bit signed integer**. The rocket went too fast, the number **overflowed**, and everything broke. It was **nothing to do with the hardware**: just *one* number conversion. *(The lecturer said "June 1986". The real date is **4 June 1996**, as in the slides and lecture notes.)*

## 2. Categories of numbers `[08:34]`
| Set | Contains | Notes |
|---|---|---|
| **Natural** ℕ | 1, 2, 3, … | Start at **1** in this module |
| **Whole** 𝕎 | 0, 1, 2, … | The **only** difference from naturals is **0** |
| **Integers** ℤ | …, −2, −1, 0, 1, 2, … | Used constantly in programming |
| **Rational** ℚ | any quotient of integers (fractions) | |
| **Real** ℝ | all non-imaginary numbers | "Don't worry too much" (for completeness) |

Maths doesn't worry about memory overflow, but **computers do** (see Ariane 5).

## 3. Bases `[11:00]`
- The **base** is the number of unique digit symbols. Binary (2) is simple but becomes **unwieldy** for big numbers and errors are hard to spot. Any base is possible (base 3 = {0,1,2}).
- **Why 60 seconds in a minute?** The **Sumerians/Babylonians used base 60**, which divides easily into chunks (their clay-tablet columns went 1s, 60s, …). The **Maya used base 20**.
- **Always write the base as a subscript** to avoid ambiguity: "100" could be one hundred or 4 in binary ("there are 10 types of people…"). 100₂ + 100₂ is **not** 200.

## 4. Positional notation `[15:00]`
- Count positions **right to left, starting at 0**. Each digit is multiplied by **base^position**.
- 357₁₀ = 3·10² + 5·10¹ + 7·10⁰ = 300 + 50 + 7
- General form: dₙ…d₁d₀ (base b) = Σ dᵢ · bⁱ. *"Looks way more complicated than it is. Don't panic."*

## 5. The CS bases (all showing 156₁₀) `[21:05]`
| Base | Symbols | Place values | 156₁₀ = | Bits per digit |
|---|---|---|---|---|
| Binary (2) | 0, 1 | 1, 2, 4, 8, 16, 32, 64, 128 | **10011100** (128+16+8+4) | 1 |
| Octal (8) | 0–7 | 1, 8, 64 | **234** (2·64 + 3·8 + 4) | **3** |
| Hex (16) | 0–9, A–F | 1, 16, 256 | **9C** (9·16 + 12) | **4** |

- **Binary:** every computer, old or new, is ultimately **switches** (on/off) — except quantum computers.
- **Octal** is used in **Unix** (e.g. **file permissions** rwx). **Hex** is more common in Windows error codes and memory addresses, as shorthand for locations.
- **Hex:** remember **A = 10** and count on from there (B=11, C=12, D=13, E=14, F=15). Also used in **CSS colour codes**.
- Octal ↔ binary trick: 234₈ → 010 011 100 (each octal digit is 3 bits).

## 6. Why convert at all? `[29:20]`
- **Human readability.** Debugging a stream of raw binary is very hard, and **hex/octal are compact shorthand**.
- Example: a **micro:bit** program compiles to a **.hex** file, which is chopped into instructions for the board.
- **Embedded systems** (traffic lights, door sensors) have little space and may need to talk to systems with different architectures.
- Specialised uses such as **Unix file permissions** (read/write/execute), covered later with Troy.

## 7. Conversion methods

### 7a. Any base → decimal: expand and sum `[33:27]`
357₈ = 3·8² + 5·8¹ + 7·8⁰ = 3·64 + 5·8 + 7 = 192 + 40 + 7 = **239₁₀**

> [!question] In-lecture exercise: 2A5₁₆ → decimal `[35:28]`
> 2·16² + A(10)·16¹ + 5·16⁰ = 512 + 160 + 5 = **677₁₀**
> *The trap is forgetting that A means 10.*

Another example: an 'E' in hex means **14** (F = 15). The same formula works for **any base B**.

### 7b. Decimal → any base: repeated division `[45:45]`
**Algorithm:** *while the number ≠ 0:* divide by the target base → **write down the remainder** → the **quotient becomes the new number**. Then **read the remainders bottom-up**.

**239₁₀ → octal**
| Number | ÷ 8 | Quotient | Remainder |
|---|---|---|---|
| 239 | 29.875 | 29 | 0.875 × 8 = **7** |
| 29 | | 3 | **5** |
| 3 | | 0 | **3** |
Read bottom-up: **357₈** ✔ (matches 7a)

**239₁₀ → hex**
| Number | Quotient | Remainder |
|---|---|---|
| 239 | 14 | **15 → F** |
| 14 | 0 | **14 → E** |
Read bottom-up: **EF₁₆**

> [!warning] Common mistakes (lecturer's emphasis)
> 1. Reading remainders **top-down** instead of **bottom-up**.
> 2. Forgetting to turn remainders ≥ 10 into **letters** in hex.
> 3. Stop when the **quotient is 0**, otherwise you go round in circles.

**Calculator tip:** if division gives a decimal, e.g. 239/8 = 29.875, then remainder = 0.875 × base = 7.

### 7c. Base X → base Y (e.g. base 14 → base 12) `[50:02]`
If you don't know your 14 times table, **go via decimal**: convert to decimal by expand-and-sum (the lecture example gave 2056₁₀), then convert decimal to the target base by repeated division.

### 7d. Shortcuts between powers of two `[52:03]`
- **Binary → octal:** group bits in **3s** from the right.
- **Binary → hex:** group bits in **4s** from the right.
- You can also use binary as a stepping stone, e.g. decimal → binary → octal.

## Exam notes
- A student asked about **calculators in the exam**. The lecturer said **they won't expect heavy arithmetic**, so practise the basic conversions by hand.
- You can use your phone calculator **in labs** for powers of 16.

## Quick self-test
1. 2A5₁₆ → decimal? → **677**
2. 239₁₀ → hex? → **EF**
3. 357₈ → decimal? → **239**
4. Why does octal group bits in 3s? → **2³ = 8**, so each octal digit is exactly 3 bits.
5. What is the only difference between natural and whole numbers? → **0**
6. What caused the Ariane 5 failure? → **A 64-bit float overflowed a 16-bit signed integer** during conversion.
