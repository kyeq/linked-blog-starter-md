---
module: CS107
week: 3
lecture: 9
title: Building Circuits
source: Panopto recording "Lecture 9 Building Circuits" (36 min, Troy), auto-captions
tags: [CS107, CS107/week3, panopto, boolean-algebra, adders, multiplexer, sr-latch, revision]
---

# L09 · Building Circuits (Panopto notes)

> [!summary] In one minute
> **Circuits = gates combined.** Two circuits are **equivalent** if they give the **same output for identical inputs** (check with a truth table or **Boolean algebra**). We write AND as **·** and OR as **+** because their truth tables mirror binary **multiplication and addition**, which is how computers do arithmetic with logic. Three key circuits: the **half adder** (sum = A⊕B, carry = A·B), the **full adder** (two half adders + OR, handling **carry-in**; eight of them chained make an **8-bit adder**), the **multiplexer** (n control bits select one of 2ⁿ inputs; a demux does the reverse), and the **SR latch** (two cross-coupled **NAND** gates that **store 1 bit**).

**Lecture notes:** [[L09 Building Circuits]] · **Prev:** [[L07-08 Encoding & Storage; Logic Gates & Tables (Panopto)]] · **Next:** [[L10-11 Von Neumann Architecture; Memory & Processing (Panopto)]] · **Transcript:** [[transcripts/Lecture 9 Building Circuits|Lecture 9 transcript]]

---

## 1. Notation `[00:00]`
- **+** = OR, **·** = AND, **A'** (prime) = NOT. These match **∨, ∧, ¬** in propositional logic (CS117).

## 2. Circuit equivalence & Boolean algebra `[02:02]`
- **Equivalent** = *equal value*: the **same output for identical inputs**. Not necessarily identical operations. Analogy: 6 × 3 ≡ 6 + 6 + 6.
- Example: **A·(B + C) ≡ A·B + A·C**. Prove it by writing out both truth tables and checking every row matches.
- **Boolean algebra** = rules for transforming expressions while preserving equivalence:

| Property | AND | OR |
|---|---|---|
| Commutative | A·B = B·A | A+B = B+A |
| Associative | (A·B)·C = A·(B·C) | (A+B)+C = A+(B+C) |
| Distributive | A·(B+C) = A·B + A·C | A+(B·C) = (A+B)·(A+C) |
| Identity | **A·1 = A** | **A+0 = A** |
| Complement | **A·A' = 0** | **A+A' = 1** |
| De Morgan | (A·B)' = A' + B' | (A+B)' = A'·B' |

- The complement rule reflects the idea that everything is **either true or false**, with no third value (the **law of the excluded middle**). *(The lecturer ran this together with De Morgan's law; they're separate laws, as listed above.)*
- **1 is the identity for AND** (like ×1) and **0 is the identity for OR** (like +0).

### Why · and +? `[06:09]`
- Binary **multiplication table = AND table**. Binary **addition table ≈ OR table**, except **1 + 1 = 10**, which needs a **carry**.
- So **arithmetic can be implemented with logic gates**, plus a bit of extra handling for the carry. That's how electronic computers do arithmetic: originally with valves or electromechanical relays, now with integrated circuits.

## 3. Adders `[09:00]`
### Half adder `[10:15]`
Adds **two bits** and produces **sum** and **carry-out**.
| A | B | Sum | Carry |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |
- **Sum = A ⊕ B** (XOR: 1 when the inputs differ).
- **Carry = A · B** (AND).
- **Why "half"?** It has **no carry-in**, so it can't take the carry from the previous column.
- Lecturer's method: **look at the truth table and spot which gate's behaviour each output column matches.**

### Full adder `[12:20]`
Adds **A + B + Carry-in (C)**.
- Built from **two half adders + an OR gate**: half adder 1 adds A and B; half adder 2 adds that sum and C; **carry-out = OR of the two carries**.
- **Sum = A ⊕ B ⊕ C**
- **Carry-out = A·B + (A ⊕ B)·C**
- Check: all 0 → sum 0, carry 0. All 1 → 3 = 11₂ → sum 1, carry 1. A=B=1, C=0 → 10₂ → sum 0, carry 1.

### 8-bit adder `[16:27]`
- **Chain 8 full adders**, each carry-out feeding the next carry-in. *(You don't need to memorise the full diagram.)*
- The final carry-out either gets **ignored** (at the precision limit) or raises an **overflow flag**.
- **Composition:** switches → gates → circuits → bigger circuits. With addition you can also do **multiplication** (repeated addition), **subtraction** and **division** (reversing and repeating).

## 4. Multiplexer (MUX) `[18:29]`
- **Problem:** we move values constantly (storage ↔ processor, between processor parts, I/O). Wiring everything to everything wastes wires, most of which would sit idle.
- **Solution:** share a few lines and **select** which signal goes where. The same idea scales up to **buses**.
- A **multiplexer** uses **control signals S** to choose which **data input D** is routed to the **output F**.
- **n control bits select one of 2ⁿ inputs**, e.g. **3 control bits for 8 data lines** (2³ = 8).
- Each combination of S₂S₁S₀ maps to one Dᵢ. Example: S₂S₁S₀ = 101 → **D5**. Trace it through the AND gates (NOTs on the 0 bits).
- In diagrams, **dots mean wires are joined**. Wires that just cross are **not** connected.
- A **demultiplexer (DEMUX)** at the other end does the reverse: the control signal says which of several output lines the incoming signal goes to.

## 5. Storing information: the SR latch `[23:00]`
**Why memory matters:** **Colossus** (Bletchley Park, for the **Lorenz** cipher, not Enigma) had **no storage**. The input was paper tape fed in again and again for each attempt, and it wore out and broke.

**Early memory:** **mercury delay lines**. Pulses travel slowly through mercury and are recirculated, keeping the data "alive". Also **cathode ray tubes**.

**Sequential circuits:** the **output feeds back in as an input**, which keeps the state stable. This is the same principle as the delay line.

### SR (Set–Reset) latch `[26:41]`
- Two **NAND gates**, each output feeding the other's input. **Stores 1 bit.** (NAND and XOR are among the most useful gates in circuit design.)
- Outputs **X and Y are always complements** (complement with an *e*: a counterpart, not praise). **The stored value = X.**

| S | R | Effect |
|---|---|---|
| 1 | 1 | **Hold**: stable, value unchanged |
| 0 | 1 | **Set** X = 1 (then put S back to 1) |
| 1 | 0 | **Reset** X = 0 (then put R back to 1) |
| 0 | 0 | **Invalid**: not allowed |

- It's a **temporal** system: the *change* in voltage propagates through the gates, so a plain truth table doesn't fully describe it.

**Worked example `[30:53]`**
1. Start: S = 1, R = 1, X = 1 → bottom NAND(1,1) = 0 = Y → top NAND(1,0) = 1 = X. **Stable, storing 1.**
2. Set R = 0 → bottom NAND(0,1) = 1 = Y → top NAND(1,1) = 0 = X → bottom NAND(0,0) = 1. **Stable, storing 0.**
3. Put R back to 1 → no change, but now S or R can be safely updated.

> [!question] Try it yourself (from the slides)
> - What happens if S and R are **both 0**?
> - How do you **initialise** the starting values?

## Extra
- Public talk: **Prof. John Tucker, "The Digital Revolution and Us"**, on South Wales' role in computing and the Swansea History of Computing Collection.

## Quick self-test
1. What does it mean for two circuits to be equivalent? → **Same outputs for all identical inputs.**
2. Half adder sum and carry? → **A⊕B, A·B**
3. What does a full adder add that a half adder lacks? → **Carry-in**
4. How is a full adder built? → **2 half adders + OR**
5. How many control lines for 16 inputs? → **4** (2⁴ = 16)
6. What gates make an SR latch? → **Two cross-coupled NANDs**
7. SR latch S = 1, R = 1? → **Hold**. S = R = 0? → **Invalid**
8. Why was Colossus awkward to use? → **No storage: it re-read paper tape every time.**
