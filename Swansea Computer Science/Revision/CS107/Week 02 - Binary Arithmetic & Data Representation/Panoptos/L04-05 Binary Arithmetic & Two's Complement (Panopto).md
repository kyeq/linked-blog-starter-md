---
module: CS107
week: 2
lecture: 4-5
title: Binary Arithmetic & Two's Complement
source: Panopto recording "Lecture 4+5" (96 min), auto-captions
tags: [CS107, CS107/week2, panopto, binary-arithmetic, twos-complement, overflow, revision]
---

# L04–05 · Binary Arithmetic & Two's Complement (Panopto notes)

> [!summary] In one minute
> Binary arithmetic uses the **same column methods as decimal**, working right to left. **Addition:** 1+1 = 0 carry 1, and 1+1+1 = 1 carry 1. **Subtraction:** *borrow* from the next column, where a borrowed "10" means **2**. **Multiplication:** shift-and-add, writing a copy of the top number for each 1 in the bottom number, **shifted** to that 1's position, then add. To store **negative numbers**, **sign-magnitude** wastes a code on −0 and breaks normal arithmetic. **Two's complement** (invert the bits and add 1) puts 0 in the middle, lets you use ordinary addition, and turns **subtraction into adding a negative**. Fixed widths mean **overflow** (Ariane 5, Y2K, the **2038 problem**).

**Lecture notes:** [[L04-05 Binary Arithmetic & Two's Complement]] · **Prev:** [[L03 Number Systems (Panopto)]] · **Next:** [[L06 Data Representation (Panopto)]] · **Transcript:** [[transcripts/Lecture 4 5|Lecture 4+5 transcript]]

---

## 0. Recap of conversions `[00:08]`
- To convert between two unusual bases (e.g. 8 → 16), **go via decimal**: expand-and-sum into decimal, then repeated division out of it.
- **Why hex uses letters:** "10" would be *two* characters, so each value above 9 needs a single symbol.
- **Most common exam mistake:** reading the division remainders **top-down**. Read **bottom-up**.

## 1. Binary addition `[06:15]`
Work right to left and carry, as in decimal (7+5 = 12 → write 2, carry 1).
| Column sum | Write | Carry |
|---|---|---|
| 0+0 | 0 | 0 |
| 0+1 | 1 | 0 |
| 1+1 (=2) | **0** | **1** |
| 1+1+1 (=3) | **1** | **1** |

> [!tip] Check yourself
> Convert both numbers to decimal, add, and convert back. The lecturer recommends this as a sanity check.

*(The slide answer for the in-class addition exercise was wrong and was corrected live. Don't trust the inherited slide's working.)*

## 2. Binary subtraction: borrowing `[16:46]`
- Decimal: 87 − 59 → you can't take 9 from 7, so **borrow** 1 from the 8: 17 − 9 = 8, then 7 − 5 = 2 → **28**.
- Binary works the same way: **borrowing from the next column gives you "10", which is 2** (never "ten").
- If the next column is 0, **keep borrowing further left** until you find a 1. Each 0 you pass through becomes 1 (it receives 2 and passes 1 on).
- Example: 1010111 − 111011 (87 − 59) = **11100 = 28** ✔
- Exercise: 1101 − 0011 (13 − 3) = **1010 = 10**.
- The "mean" example 10000000 − 1 (128 − 1) borrows all the way along and gives **01111111 = 127**.

## 3. Binary multiplication: shift and add `[31:30]`
*"I'd argue it's the easiest of the lot."*
1. For each digit of the bottom number (from the right): if it's 1, write a **copy of the top number** starting in **that digit's column**. If it's 0, write zeros (optional, but it helps you keep track).
2. **Add** all the rows.

**Example: 101 × 1011 (5 × 11 = 55)**
```
        101
×      1011
-----------
        101      ← ×1 (position 0)
       101       ← ×1 (position 1, shifted 1)
      000        ← ×0 (position 2)
     101         ← ×1 (position 3, shifted 3)
-----------
     110111   = 55
```
**Exercise:** 111 × 1011 (7 × 11) = **1001101 = 77**

> [!warning] The biggest multiplication mistake is **forgetting the shift**. Line each row up under the digit you're multiplying by.

## 4. Why binary at all? `[58:38]`
- Hardware is **switches**. Signals wobble, but anything **above a threshold is high (1)** and anything **below is low (0)**, which makes binary robust.
- We work in **bits and bytes**. The **word size** (16/32/64-bit) is how much the computer handles per instruction. The **Sega Mega Drive** (1988) was "16-bit".
- **Analogue vs digital:** analogue gives a continuous range of values, but it **degrades** and can be misread. Digitising may **approximate** and lose data (compare a poor microphone with a modern voice note).

### How much can n bits represent? `[66:00]`
**n bits → 2ⁿ states**: 1 bit = 2, 2 bits = 4, 4 bits = 16, 8 bits = 256, … **64 bits ≈ 18 quintillion**.
- **IPv4** = **32-bit** addresses (about **4.3 billion**). They **ran out**, so **IPv6** uses **128-bit** addresses.

> [!example] Y2K and the 2038 problem `[68:00]`
> - **Y2K:** years were stored as 2 digits, so 99 → 00 would be read as **1900**. Massive engineering effort meant very little broke.
> - **2038 problem:** **Unix time** (seconds since **1 Jan 1970**) stored in a **signed 32-bit integer** overflows in **January 2038**. Banking, stock exchanges and healthcare systems are at risk. *"If you want a job, get into that."*

## 5. Representing negative numbers `[71:09]`
### 5a. Sign-magnitude (signed numbers)
- **First bit = sign** (0 = positive, 1 = negative). The remaining bits are the magnitude.
- **Problems:** there are **two zeros (+0 = 0000, −0 = 1000)**, and **normal addition breaks** when you mix positive and negative numbers.

### 5b. Two's complement `[75:13]`
- Think of an **odometer** (the *Matilda* car scene): 9999 rolls over to 0000. Two's complement uses that wrap-around, which is why it's also called **modular arithmetic**.
- **0 is in the middle.** Counting **up** from 0 gives the positives (0001, 0010, …). Counting **down** from 0 gives the negatives: **−1 = 1111**, −2 = 1110, …
- **The leading 1 means negative.** There's only one zero.
- 4-bit range: **−8 to +7**. 8-bit range: **−128 to +127**. In general an n-bit signed integer reaches only **about half** the maximum of an unsigned one.

**To negate a number: invert all the bits, then add 1**
```
 5  = 0101
flip→ 1010
 +1 → 1011  = −5
```
```
−2  = 1110
flip→ 0001
 +1 → 0010  = 2
```

### 5c. Arithmetic in two's complement `[80:00]`
- **Just add normally.** No special rules.
- 0101 + 1010 (5 + −6) = **1111 = −1** ✔
- 1101 + 1110 (−3 + −2) = 1**1011** → **discard the carry out** of the top bit → **1011 = −5** ✔

> [!important] Subtraction = add the negative `[88:01]`
> 0010 − 0011 (2 − 3) gets stuck because there's nothing left to borrow from. Instead **negate the second number and add**: 0010 + 1101 = **1111 = −1** ✔
> **Clock analogy:** going back 3 hours is the same as going forward 9.

## 6. Overflow `[92:04]`
- 5 + 5 in 4-bit two's complement: 0101 + 0101 = **1010**, which is **−6**, not 10. The result is **out of range**. (In *unsigned* 4-bit, 1010 = 10 is fine.)
- −5 + −5: 1011 + 1011 = 1 **0110** → **+6**, not −10.
- **Rule of thumb:** overflow has happened if two numbers of the **same sign** give a result of the **opposite sign**.

**Real overflow failures `[94:06]`**
- **Ariane 5 (1996):** a 64-bit float converted to a 16-bit signed integer and exploded.
- A **2011** banking/email-system failure caused by overflow.
- **Boeing 787:** a counter overflowed if the plane was left powered on too long, so it needed periodic reboots.
- **2038:** Unix time wraps around and dates jump back decades.

## Quick self-test
1. 1 + 1 + 1 in binary? → **1, carry 1**
2. 101 × 1011? → **110111 (55)**
3. −5 in 4-bit two's complement? → **1011**
4. Range of 8-bit two's complement? → **−128 to +127**
5. Why is sign-magnitude bad? → **Two zeros, and ordinary addition doesn't work.**
6. How do you do 2 − 3 in two's complement? → **2 + (−3) = 0010 + 1101 = 1111 = −1**
7. What is the 2038 problem? → **A signed 32-bit Unix timestamp overflows.**
8. What's the overflow rule? → **Same-sign inputs give an opposite-sign result.**
