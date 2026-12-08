---
module: CS107
week: 1
lecture: 3
title: Number Systems
sources: [Lecture 3 slides (Canvas)]
tags: [CS107, CS107/week1, number-systems, revision]
---

# L03 · Number Systems

> [!summary] In one minute
> Every number system is **positional**: each digit is multiplied by **base^position** (positions count from 0 on the right) and the results are added. Computer science mostly uses **binary (2)**, **octal (8)** and **hexadecimal (16)**. To convert **to decimal**, expand and sum. To convert **from decimal**, divide repeatedly by the new base and read the remainders **bottom‑up**. Between binary and octal/hex, take a shortcut: group bits in **3s (octal)** or **4s (hex)** from the right.

**Module:** [[CS107 Overview]] · **Prev:** [[L01-02 The Big Picture]] · **Next:** [[L04-05 Binary Arithmetic & Two's Complement]] · **Practice:** [[CS107 W01 Practice - Number Conversions]]

---

## 1. Why data representation matters
- **Data representation** means organising information so that a computer (or a person) can interpret and process it reliably.
- **Ariane 5 (4 June 1996):** the rocket exploded 37 s after launch, destroying about $370M. A **64‑bit floating‑point** velocity was written into a **16‑bit signed integer**, which overflowed. The hardware was fine and one representation conversion caused the failure. The same code had worked on Ariane 4, which never flew fast enough to overflow.
- There are four broad types of representation: **textual, numerical, visual and multimedia**. This lecture covers numerical.

## 2. Categories of numbers
| Set | Symbol | Contents |
|---|---|---|
| Natural | ℕ | 1, 2, 3, … (the counting numbers) |
| Whole | 𝕎 | 0, 1, 2, 3, … (naturals **plus 0**, also called non‑negative integers) |
| Integers | ℤ | …, −2, −1, 0, 1, 2, … |
| Rational | ℚ | p/q with p, q integers and q ≠ 0 (e.g. 3/8, −5.28) |
| Real | ℝ | all "non‑imaginary" numbers |

Each set contains the one above it (ℕ ⊂ 𝕎 ⊂ ℤ ⊂ ℚ ⊂ ℝ). Whether 0 counts as natural is disputed. **In this module, naturals start at 1.**

## 3. Bases and notation
- The **base** is the number of unique digit symbols available.
  - Base 2 uses {0,1}, base 8 uses {0–7}, base 10 uses {0–9}, and base 16 uses {0–9, A–F} where **A=10, B=11, C=12, D=13, E=14, F=15**.
- Write the base as a subscript to avoid ambiguity, e.g. (101100101)₂ = (357)₈ = (239)₁₀ = (EF)₁₆.
  - "100" could be one hundred, or 4 in binary. Always state the base.

## 4. Positional notation
Each position (counted from 0 on the **right**) is worth base^position.

**General form (base b):**

dₙ₋₁…d₂d₁d₀ = dₙ₋₁·bⁿ⁻¹ + … + d₂·b² + d₁·b¹ + d₀·b⁰

Example: 357₁₀ = 3·10² + 5·10¹ + 7·10⁰ = 300 + 50 + 7

## 5. The bases used in CS
| | Decimal | Binary | Octal | Hex |
|---|---|---|---|---|
| Symbols | 0–9 | 0–1 | 0–7 | 0–9, A–F |
| Place values | 1, 10, 100, 1000 | 1, 2, 4, 8, 16… | 1, 8, 64, 512 | 1, 16, 256, 4096 |
| **156** written as | 156 | 10011100 | 234 | 9C |
| Bits per digit | – | 1 | **3** (2³=8) | **4** (2⁴=16) |
| Where you meet it | everyday counting | circuits and logic | Unix permissions (755 = rwxr‑xr‑x) | memory addresses, colours (#FF0000), byte dumps |

- **Binary:** 1 binary digit is a **bit**, and 8 bits make a **byte**. Hardware uses it because a circuit can reliably hold two states (off/on, low/high voltage).
- **Hex:** a byte is always exactly **two hex digits** (1111 1111 = FF = 255).

## 6. Conversions

### 6a. Base b → decimal: expand and sum
(357)₈ = 3·8² + 5·8¹ + 7·8⁰ = 3·64 + 5·8 + 7 = 192 + 40 + 7 = **(239)₁₀**

(AE4)₁₆ = 10·256 + 14·16 + 4·1 = 2560 + 224 + 4 = **(2788)₁₀**

### 6b. Decimal → base b: repeated division
1. Divide the number by b.
2. Write down the **remainder**.
3. Replace the number with the **quotient**.
4. Repeat until the quotient is 0, then **read the remainders from the bottom up**.

**239₁₀ → octal**
| ÷8 | quotient | remainder |
|---|---|---|
| 239 | 29 | 7 |
| 29 | 3 | 5 |
| 3 | 0 | 3 |
Read upwards to get **(357)₈**.

**239₁₀ → hex:** 239 ÷ 16 = 14 r **15 (F)**, then 14 ÷ 16 = 0 r **14 (E)**, giving **(EF)₁₆**.

> [!tip] Calculator trick for the remainder
> 239 / 8 = 29.875. The quotient is 29, and the remainder is 0.875 × 8 = **7**.

### 6c. Base x → base y
You *can* divide directly in base x, but that means doing long division in an unfamiliar base. **It's easier to go via decimal:**

(A6C)₁₄ → decimal: 10·196 + 6·14 + 12 = **2056**. Then 2056 → base 12: 2056÷12 = 171 r4, 171÷12 = 14 r3, 14÷12 = 1 r2, 1÷12 = 0 r1, giving **(1234)₁₂**.
Check: 1·1728 + 2·144 + 3·12 + 4 = 2056 ✓

### 6d. Shortcut: binary ↔ octal/hex
Group the bits **from the right**, padding the leftmost group with 0s.
- Octal (groups of 3): 1 001 001 101 111 → **(11157)₈**
- Hex (groups of 4): 1 0010 0110 1111 → **(126F)₁₆**
- Going back, expand each octal digit to 3 bits or each hex digit to 4 bits.

---

## ⚠️ Common mistakes
- Reading division remainders in the wrong order (they go **bottom‑up**).
- Counting positions from the left, or starting at 1. Positions start at **0 on the right**.
- Writing 10–15 as two digits in hex. Use **A–F**.
- Grouping bits from the **left** for the octal/hex shortcut. Always group from the **right**.
- Forgetting to state the base, which makes "100" ambiguous.

## 🔗 Related
- [[L04-05 Binary Arithmetic & Two's Complement]]: binary addition, negative numbers
- [[L06 Data Representation]]: how text, images and sound are stored as bits
- [[L19-20 Introduction to Shell; Working with Files]]: octal file permissions in practice

---

## 🃏 Flashcards
#flashcards/CS107/number-systems

What does the **base** of a number system tell you?::The number of unique digit symbols available (e.g. base 8 uses 0–7).
How many bits make one octal digit?::3 (because 2³ = 8)
How many bits make one hex digit?::4 (because 2⁴ = 16)
What is the value of position *i* in base *b*?::bⁱ (positions count from 0 on the right)
Hex digits A, B, C, D, E, F equal…::10, 11, 12, 13, 14, 15
Natural vs whole numbers (as defined in CS107)?::Natural = 1, 2, 3, …; whole = natural plus 0
Algorithm: decimal → base b?::Divide by b repeatedly, write down each remainder, and read the remainders bottom‑up
Easiest way to convert base x → base y?::Go via decimal: expand x to decimal, then divide repeatedly by y
What caused the Ariane 5 explosion (1996)?::A 64‑bit float velocity was converted to a 16‑bit signed integer and overflowed
156₁₀ in binary, octal and hex?::10011100₂ = 234₈ = 9C₁₆
How many hex digits are in a byte?::Exactly 2
Octal file permission 755 means…?::rwxr‑xr‑x
(357)₈ in decimal?::239
(EF)₁₆ in decimal?::239

---

## ✍️ Self‑test
Try each one on paper before opening the answer.

> [!question]- Q1. Convert (1011 0110)₂ to decimal.
> 128 + 32 + 16 + 4 + 2 = **182**

> [!question]- Q2. Convert 2A5₁₆ to decimal.
> 2·256 + 10·16 + 5 = **677**

> [!question]- Q3. Convert 100₁₀ to binary using repeated division.
> 100→50 r0, 50→25 r0, 25→12 r1, 12→6 r0, 6→3 r0, 3→1 r1, 1→0 r1. Read bottom‑up: **1100100₂**

> [!question]- Q4. Convert 500₁₀ to hex.
> 500÷16 = 31 r4, 31÷16 = 1 r15 (F), 1÷16 = 0 r1, giving **1F4₁₆** (check: 256 + 240 + 4 = 500)

> [!question]- Q5. Convert (110101111)₂ to octal and to hex without going through decimal.
> Octal: 110 101 111 → **657₈**. Hex: 1 1010 1111 → **1AF₁₆**

> [!question]- Q6. Convert (7B)₁₆ to octal.
> 7B → 0111 1011 → regroup in 3s: 001 111 011 → **173₈** (= 123₁₀)

> [!question]- Q7. Convert (212)₃ to base 5.
> To decimal: 2·9 + 1·3 + 2 = 23. Then 23÷5 = 4 r3, 4÷5 = 0 r4, giving **43₅**

> [!question]- Q8. Why do computer scientists use hex rather than binary for memory addresses?
> It's far more compact and readable. Each hex digit maps exactly to 4 bits, so converting back and forth is trivial with no arithmetic.

> [!question]- Q9. Is ½ a whole number, an integer, or a rational number? What about −3?
> ½ is **rational** only. −3 is an **integer** (and therefore rational and real), but not whole or natural.

> [!question]- Q10. A student converts 239₁₀ to octal and gets 753. What went wrong?
> They read the remainders **top‑down**. The correct answer is **357₈**.
