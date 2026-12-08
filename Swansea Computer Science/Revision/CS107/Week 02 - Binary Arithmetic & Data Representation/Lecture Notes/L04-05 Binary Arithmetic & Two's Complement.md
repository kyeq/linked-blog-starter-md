---
module: CS107
week: 2
lecture: 4-5
title: Binary Arithmetic & Two's Complement
sources: [Lecture 4 & 5 slides (Canvas)]
tags: [CS107, CS107/week2, binary, twos-complement, overflow, revision]
---

# L04–05 · Binary Arithmetic & Two's Complement

> [!summary] In one minute
> Binary arithmetic works like decimal, just with smaller tables: **1 + 1 = 10** (write 0, carry 1). **Subtraction** borrows from the left, and a borrow can travel through a run of zeros. **Multiplication** is **shift and add**. With **n bits you get 2ⁿ patterns**. **Two's complement** stores negatives by letting values **wrap around**. To negate, **invert all bits and add 1**. Range is **−2ⁿ⁻¹ … 2ⁿ⁻¹−1**. Subtraction is **a + (−b)**. Results outside the range **overflow**.

**Module:** [[CS107 Overview]] · **Prev:** [[L03 Number Systems]] · **Next:** [[L06 Data Representation]] · **Practice:** [[CS107 W02 Practice - Representation & Arithmetic]]

---

## Part 1 · Binary arithmetic (L04)

### Tables
| + | 0 | 1 |
|---|---|---|
| **0** | 0 | 1 |
| **1** | 1 | **10** (0 carry 1) |

| · | 0 | 1 |
|---|---|---|
| **0** | 0 | 0 |
| **1** | 0 | 1 |

Also remember **1 + 1 + 1 = 11** (write 1, carry 1). This happens when there's a carry‑in.

### Addition
Work **right to left**, carrying into the next column.
```
  carry 1 1 1 1
    1 0 1 1 0 1 1 0   (182)
  + 0 1 1 0 1 1 0 1   (109)
  -----------------
  1 0 0 1 0 0 0 1 1   (291)  ← a carry off the top adds a 9th bit
```

### Subtraction (borrowing)
- 0 − 1 isn't possible, so **borrow** from the next column. The column you borrow into becomes **10₂ (= 2)**.
- If the next column is 0, the borrow **cascades** left until it reaches a 1. Each 0 it passes becomes 1.
- Example: **1000000 − 0000001 = 0111111** (64 − 1 = 63). Leading zeros can be dropped.

### Multiplication (shift and add)
Multiply by each digit of the second number, shifting one place left each time, then add.
```
      1 0 1 1   (11)
    ×   1 0 1   (5)
    ---------
      1 0 1 1      ← ×1
    0 0 0 0        ← ×0 (shifted)
  1 0 1 1          ← ×1 (shifted twice)
  -----------
  1 1 0 1 1 1   (55)
```
- A **1** contributes a shifted copy and a **0** contributes nothing.
- **Shifting left one place doubles a number.** That's why hardware multiplies by shift‑and‑add.

### Why binary?
- It's much easier for hardware to tell apart **two voltage levels** (low = 0, high = 1) reliably.
- **Bit** = one binary digit. **Byte** = 8 bits. A **word** is the number of bits the processor works on at once (the **word size**, usually a multiple of 8).

---

## Part 2 · Two's complement (L05)

### Finite machine, infinite world
- A computer holds a **finite** amount of data. Representing too little gives poor results, and too much is too expensive.
- **Analogue → digital** conversion can mean approximation.
- **n bits give 2ⁿ patterns:** 1→2, 2→4, 3→8, 4→16, 8→256, 16→65,536, 32→4,294,967,296, 64→about 1.8×10¹⁹.

### Unsigned (natural numbers)
Read the bit pattern as a plain binary number. 4 bits cover **0–15**.

### Idea 1: sign‑magnitude ❌
- The first bit is the **sign** (0 = +, 1 = −) and the rest is the **magnitude**.
- 4 bits: 0111 = +7 and 1111 = −7.
- **Problems:** there are **two zeros** (0000 = +0, 1000 = −0), and arithmetic needs special rules.

### Idea 2: two's complement ✅
The first bit still marks negatives, but the values **wrap around**, so the negatives fill the **upper half** of the patterns.

| Pattern | Value | Pattern | Value |
|---|---|---|---|
| 0000 | 0 | 1000 | **−8** |
| 0001 | 1 | 1001 | −7 |
| 0010 | 2 | 1010 | −6 |
| 0011 | 3 | 1011 | −5 |
| 0100 | 4 | 1100 | −4 |
| 0101 | 5 | 1101 | −3 |
| 0110 | 6 | 1110 | −2 |
| 0111 | 7 | 1111 | −1 |

- There's **one zero**, and **the same adder** works for positive and negative numbers.
- Formally, −x is represented as **2ᵏ − x** (k bits).

### How to negate: invert and add 1
| Negate 5 (4‑bit) | Negate −2 (4‑bit) |
|---|---|
| 5 = 0101 | −2 = 1110 |
| invert → 1010 | invert → 0001 |
| +1 → **1011 = −5** | +1 → **0010 = 2** |

### Ranges
| Bits | Unsigned | Signed (two's complement) |
|---|---|---|
| 8 | 0 – 255 | **−128 – 127** |
| 16 | 0 – 65,535 | −32,768 – 32,767 |
| 32 | 0 – 4,294,967,295 | −2,147,483,648 – 2,147,483,647 |
| 64 | 0 – 18,446,744,073,709,551,615 | −9.22×10¹⁸ – 9.22×10¹⁸−1 |

General: **signed range = −2ⁿ⁻¹ … 2ⁿ⁻¹ − 1**.

### Arithmetic
- **Addition:** add the patterns normally and **throw away any carry beyond the top bit**.
  - −3 + −2: 1101 + 1110 = 1 1011 → drop the carry → **1011 = −5** ✓
- **Subtraction:** use **a − b = a + (−b)**.
  - 2 − 3 = 0010 + (−0011) = 0010 + 1101 = **1111 = −1** ✓

### Integer overflow
The result falls **outside the representable range**, whether too high or too low.
- 4‑bit: **5 + 5** = 0101 + 0101 = 1010 = **−6** (not 10).
- 4‑bit: **−5 − 5** = 1011 + 1011 = 1 0110 → **0110 = 6** (not −10).
- **Detecting overflow:** if you add two numbers with the **same sign** and the result has a **different sign**, it has overflowed.
- Programmers must keep results in range or handle overflow.

### Overflow in the real world
| Case | What happened |
|---|---|
| **Ariane 5** (1996) | 64‑bit float velocity → 16‑bit signed int (max 32,767). Overflowed 37 s after launch, losing $370M. The code was reused from Ariane 4, which was slower. |
| **Microsoft Exchange** (1 Jan 2022) | Dates stored as YYMMDDhhmm in a signed 32‑bit int. 2201010001 > 2,147,483,647, so mail stopped worldwide. |
| **Boeing 787** (2015) | A generator counter overflowed after **248 days** of continuous power. The interim fix was rebooting the aircraft. |
| **Year 2038** | 32‑bit Unix time runs out on 19 Jan 2038 and wraps to the past. |

---

## ⚠️ Common mistakes
- Forgetting the carry when **1 + 1 + 1** occurs (it's 11, so write 1 and carry 1).
- Negating by **only** flipping the sign bit. That's sign‑magnitude, not two's complement.
- Forgetting the **+1** after inverting (that gives *ones'* complement).
- Keeping the carry‑out bit in a fixed‑width answer. **Discard it.**
- Forgetting to **pad to the full width** before negating (e.g. 50 = 110010 must become **00110010** in 8 bits first).
- Thinking 8‑bit signed goes up to 128. It's **127**, and −128 has no positive counterpart.

## 🔗 Related
- [[L03 Number Systems]]
- [[L06 Data Representation]]: real numbers and floating point
- [[L07-08 Encoding & Storage; Logic Gates & Tables]]: adders are built from gates
- [[L22-23 High Level Languages; Limits of Hardware]]: overflow, underflow and rounding errors

---

## 🃏 Flashcards
#flashcards/CS107/binary-arithmetic

1 + 1 in binary?::10 (write 0, carry 1)
1 + 1 + 1 in binary?::11 (write 1, carry 1)
How does hardware multiply in binary?::Shift and add. Each 1 in the multiplier adds a shifted copy, and each 0 adds nothing
What does shifting a binary number left by one place do?::Doubles it
How many different patterns can n bits represent?::2ⁿ
What's a word size?::The maximum number of bits the processor can operate on at once
Two problems with sign‑magnitude?::Two zeros (+0 and −0) and awkward arithmetic
How do you negate a two's complement number?::Invert all the bits, then add 1
Range of 8‑bit two's complement?::−128 to 127
Range of n‑bit two's complement?::−2ⁿ⁻¹ to 2ⁿ⁻¹ − 1
How is subtraction done in two's complement?::a − b = a + (−b). Negate b and add
What do you do with the carry‑out in fixed‑width two's complement addition?::Discard it
What's 1111 in 4‑bit two's complement?::−1
What's 1000 in 4‑bit two's complement?::−8
How do you detect overflow when adding signed numbers?::Both operands have the same sign but the result's sign is different
What overflowed on the Boeing 787 in 2015?::A generator counter, after 248 days of continuous power
When does 32‑bit Unix time overflow?::19 January 2038

---

## ✍️ Self‑test
> [!question]- Q1. 1011₂ + 0110₂ = ? (unsigned, no width limit)
> 11 + 6 = 17 = **10001₂**

> [!question]- Q2. 110010₂ − 1011₂ = ?
> 50 − 11 = 39 = **100111₂**

> [!question]- Q3. 1101₂ × 11₂ = ?
> 1101 + 11010 = **100111₂** (13 × 3 = 39)

> [!question]- Q4. Write −20 in 8‑bit two's complement.
> 20 = 00010100. Invert to get 11101011, add 1 to get **11101100**

> [!question]- Q5. What decimal value is 11010110 (8‑bit two's complement)?
> It's negative, so invert (00101001) and add 1 to get 00101010 = 42. The answer is **−42**

> [!question]- Q6. Compute 7 − 9 using 8‑bit two's complement.
> 9 = 00001001, so −9 = 11110111. 00000111 + 11110111 = **11111110 = −2** ✓

> [!question]- Q7. In 8‑bit two's complement, what is 100 + 50? Explain.
> 01100100 + 00110010 = 10010110 = **−106**. This is **overflow**: two positives gave a negative, because 150 > 127.

> [!question]- Q8. Why is two's complement preferred over sign‑magnitude?
> It has a single zero, and the same addition circuit works for both signs (subtraction is just addition of the negation). That makes the hardware simpler.

> [!question]- Q9. How many values can a 12‑bit unsigned integer hold, and what is its maximum?
> 2¹² = **4096** values, from 0 to **4095**.

> [!question]- Q10. Why did the Ariane 5 overflow not happen on Ariane 4?
> Ariane 4 never flew fast enough for the horizontal velocity to exceed the 16‑bit signed maximum (32,767). Ariane 5 was faster, so the reused conversion overflowed.
