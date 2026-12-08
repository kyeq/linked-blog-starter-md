---
module: CS107
week: 3
lecture: 9
title: Building Circuits
sources: [Lecture 9 slides (Canvas)]
tags: [CS107, CS107/week3, circuits, adders, multiplexer, latch, revision]
---

# L09 · Building Circuits

> [!summary] In one minute
> Two circuits are **equivalent** if their truth tables match, and **Boolean algebra** proves it (e.g. A·(B+C) = A·B + A·C). AND is written **·** and OR **+** because their tables look like binary multiplication and addition. A **half adder** adds 2 bits: **Sum = A⊕B, Carry = A·B**. A **full adder** also takes a carry‑in: **Sum = A⊕B⊕C, Carry = A·B + C·(A⊕B)**. Chain 8 full adders to get an **8‑bit adder**. A **multiplexer** uses **n control lines to pick 1 of 2ⁿ inputs**. An **S‑R latch** (a sequential circuit with feedback) **stores one bit**.

**Module:** [[CS107 Overview]] · **Prev:** [[L07-08 Encoding & Storage; Logic Gates & Tables]] · **Next:** [[L10-11 Von Neumann Architecture; Memory & Processing]] · **Practice:** [[CS107 W03 Practice - Encoding, Gates & Circuits]]

---

## 1. Circuit equivalence
- Circuits are **equivalent** if they give the **same output for every input**, which you can check by comparing truth tables.
- **Example:** A·(B+C) ≡ A·B + A·C (distributive law). The second needs more gates, so the first is cheaper to build.
- **Boolean algebra** lets you prove equivalences and simplify circuits.

### Useful Boolean laws
| Law | AND form | OR form |
|---|---|---|
| Commutative | A·B = B·A | A+B = B+A |
| Associative | (A·B)·C = A·(B·C) | (A+B)+C = A+(B+C) |
| Distributive | A·(B+C) = A·B + A·C | A+(B·C) = (A+B)·(A+C) |
| Identity | A·1 = A | A+0 = A |
| Complement | A·A′ = 0 | A+A′ = 1 |
| **De Morgan** | (A·B)′ = A′+B′ | (A+B)′ = A′·B′ |

## 2. Why · and +?
- The **AND** truth table matches the **binary multiplication** table exactly (only 1·1 = 1).
- The **OR** table matches **binary addition** except for 1+1. In Boolean logic 1+1 = 1, with no carry.

## 3. Adders
### Half adder (2 inputs)
| A | B | Sum | Carry |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

**Sum = A ⊕ B** (XOR gate) and **Carry = A · B** (AND gate).

**Limitation:** adding multi‑bit numbers needs **three** inputs per column: the two digits **plus the carry from the column to the right**.

### Full adder (3 inputs: A, B, carry‑in C)
| A | B | C | Sum | Carry out |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 |

- **Sum = A ⊕ B ⊕ C**
- **Carry = (A · B) + (C · (A ⊕ B))**
- It's built from **two half adders plus an OR gate**: half adder 1 adds A and B, half adder 2 adds that sum to C, and the OR combines the two carries.

### 8‑bit adder (ripple‑carry)
Chain **8 full adders**, each one's carry‑out feeding the next one's carry‑in. Two 8‑bit numbers are added entirely in hardware.

## 4. Multiplexers (MUX)
- A MUX routes one of several data inputs to a **single output line**, which saves wiring when moving values between memory, CPU and I/O.
- **n control (select) lines choose one of 2ⁿ inputs.** 8 inputs (D0–D7) need **3** select lines (S0–S2), because 2³ = 8.
- A **demultiplexer (DEMUX)** does the reverse: one input is sent to one of several outputs.

## 5. Gates as memory: the S‑R latch
- A **sequential circuit**: outputs are **fed back** as inputs, so the circuit remembers its state.
- It's built from **two cross‑coupled NAND gates**. It stores **one bit**.
- Outputs **X** and **Y** are always complements. **X is the stored value** (X=1, Y=0 stores 1).

| S | R | Effect |
|---|---|---|
| 1 | 1 | **Hold**: X doesn't change |
| 0 | 1 | **Set**: X becomes 1 (then return S to 1) |
| 1 | 0 | **Reset**: X becomes 0 (then return R to 1) |
| 0 | 0 | **Invalid**, never allowed |

- **Timing matters.** A change on S or R ripples through the gates until the circuit settles.
- **Worked example (from the slides):** start with S=1, R=1, X=1, so Y = (R·X)′ = 0 and it's stable, storing 1. Set R=0: Y = (0·X)′ = 1, then X = (S·Y)′ = (1·1)′ = 0. It's stable, storing 0. Put R back to 1 and it stays at 0.

---

## ⚠️ Common mistakes
- Thinking 1 + 1 = 10 in Boolean OR. **It's 1.** The carry only exists in arithmetic adders.
- Writing the half‑adder sum as OR. **It's XOR.**
- Forgetting the **carry‑in** (that's what makes it a *full* adder).
- Working out MUX select lines as inputs ÷ 2. It's **log₂(inputs)**.
- Setting S = R = 0 on an S‑R latch.

## 🔗 Related
- [[L07-08 Encoding & Storage; Logic Gates & Tables]]
- [[L04-05 Binary Arithmetic & Two's Complement]]: the arithmetic adders carry out
- [[L10-11 Von Neumann Architecture; Memory & Processing]]: the ALU and memory are built from these circuits

---

## 🃏 Flashcards
#flashcards/CS107/circuits

When are two circuits equivalent?::When they produce the same output for every possible input (identical truth tables)
Half adder Sum and Carry?::Sum = A ⊕ B, Carry = A · B
Full adder Sum?::A ⊕ B ⊕ C
Full adder Carry?::(A · B) + (C · (A ⊕ B))
Why do we need a full adder?::Each column of a multi‑bit addition has 3 inputs: two digits plus the carry‑in
How is an 8‑bit adder built?::8 full adders chained, each carry‑out feeding the next carry‑in
What does a multiplexer do?::Uses control signals to pick which of several inputs goes to one output
How many select lines does a 16‑input MUX need?::4 (2⁴ = 16)
What's a sequential circuit?::A circuit whose output feeds back into its input, so it has memory/state
What does an S‑R latch store?::One bit (the value on X)
Which S‑R input combination is invalid?::S = 0 and R = 0 together
De Morgan's laws?::(A·B)′ = A′ + B′ and (A+B)′ = A′·B′

---

## ✍️ Self‑test
> [!question]- Q1. Show A·(B+C) ≡ A·B + A·C with a truth table.
> Both are 1 exactly for ABC = 101, 110, 111 and 0 otherwise. The tables match, so the circuits are equivalent.

> [!question]- Q2. Full adder: A=1, B=1, C=1. Sum and carry?
> Sum = 1⊕1⊕1 = **1**. Carry = (1·1) + (1·0) = **1**. 1+1+1 = 11₂ ✓

> [!question]- Q3. Full adder: A=1, B=0, C=1?
> Sum = **0**, Carry = (0) + (1·1) = **1**. 1+0+1 = 10₂ ✓

> [!question]- Q4. How many select lines does a 32‑to‑1 multiplexer need?
> log₂32 = **5**

> [!question]- Q5. Simplify (A + B)′ using De Morgan.
> **A′ · B′**

> [!question]- Q6. Why can't a half adder alone add two 4‑bit numbers?
> Every column except the rightmost also needs the carry from the previous column. A half adder has only two inputs, so it can't take a carry‑in.

> [!question]- Q7. An S‑R latch holds X=0 with S=R=1. What sequence stores 1?
> Set **S=0** (X becomes 1, Y becomes 0), then put **S back to 1**. The latch holds 1.

> [!question]- Q8. What makes a latch different from a combinational circuit?
> Its output **feeds back** into its inputs, so its output depends on its previous state as well as the current inputs. That's memory.
