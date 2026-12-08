---
module: CS117
week: 2
lecture: V03
title: "Semantics of propositional logic: truth tables, tautology / contradiction / satisfiable, logical equivalence, checking arguments"
source: Pre-recorded video "Video - 03 - Semantics of Propositional Logic" (~10 min). Transcribed locally with Whisper
tags: [CS117, CS117/week2, panopto, logic, propositional-logic, truth-tables, tautology, satisfiability, equivalence, revision]
---

# V03 · Semantics of Propositional Logic (video notes)

> [!summary] In one minute
> **Truth tables** give a formula's truth value in **every scenario** (each combination of variable values). n variables → **2ⁿ rows**. Learn the five basic tables: **¬** flips; **∧** is true only if **both** are; **∨** is false only if **both are false**; **→** is false **only** for T → F; **↔** is true when the values are **the same**. To build a table for a big formula, work **inside out** in order of application (the compact way: write values under each connective and number the columns 1, 2, 3, … with the **main connective last**). A formula is a **tautology (valid)** if it's always true, a **contradiction (unsatisfiable)** if it's always false, and **satisfiable** if it's true in at least one row. Two formulas are **logically equivalent** if their tables match (e.g. `¬¬P ≡ P`). **An argument is valid iff `(premises combined with ∧) → conclusion` is a tautology.**

**Lecture notes:** [[L03 Propositional Logic III]] · **Prev video:** [[V02 The Syntax of Propositional Logic (Panopto)]] · **Next video:** [[V04 Sets (Panopto)]] · **Transcript:** [[transcripts/Video - 03 - Semantics of Propositional Logic|Video 03 transcript]]

---

## 1. Truth tables for the connectives `[00:00]`
A **truth table** lists a formula's value in **every possible scenario**. (Rows are in the order F…F → T…T, as in the video.)

| P | ¬P |
|---|---|
| F | T |
| T | F |

| P | Q | P ∧ Q | P ∨ Q | P → Q | P ↔ Q |
|---|---|---|---|---|---|
| F | F | F | **F** | T | **T** |
| F | T | F | T | T | F |
| T | F | F | T | **F** | F |
| T | T | **T** | T | T | **T** |

- **∧:** true **only in the last row** (both true).
- **∨:** false **only in the first row** (neither true).
- **→:** false **only when P is true and Q is false**. In every other row, "if P then Q" holds.
- **↔:** true in the **first and last rows**: P and Q have the **same** value.

> [!warning] Caption glitch
> The auto-transcript garbles the → row ("false in every row as the last row…"). The correct rule is: **`P → Q` is false only when P = T and Q = F.**

## 2. Example: the ice cream promise `[02:05]`
"Everyone who sits quietly for the next hour will get an ice cream." Let `Quiet` = "you sit quietly" and `Ice` = "you get an ice cream". The formula is **`Quiet → Ice`**.
- It's false **only** if you sat quietly and *didn't* get an ice cream.
- **A noisy child getting an ice cream doesn't break the promise.** It says nothing about what happens if you're *not* quiet.

## 3. A three-variable example: Catherine's party `[03:20]`
Catherine is dating both Jim and Jules. She'll go only if they **don't both** go: **`Cat → ¬(Jim ∧ Jules)`**.

3 variables → **2³ = 8 rows**. Work inside out: `Jim ∧ Jules` → `¬(Jim ∧ Jules)` → `Cat → …`

| Cat | Jim | Jules | Jim ∧ Jules | ¬(Jim ∧ Jules) | Cat → ¬(Jim ∧ Jules) |
|---|---|---|---|---|---|
| F | F | F | F | T | T |
| F | F | T | F | T | T |
| F | T | F | F | T | T |
| F | T | T | T | F | T |
| T | F | F | F | T | T |
| T | F | T | F | T | T |
| T | T | F | F | T | T |
| T | T | T | T | F | **F** |

It's false **only when all three go**.

### The compact method `[06:14]`
Write the formula once across the top, with the values directly **under each variable and connective**:

| Cat | → | ¬ | (Jim | ∧ | Jules) |
|---|---|---|---|---|---|
| col **1** | col **4** | col **3** | col **1** | col **2** | col **1** |

1. Fill in the **variables** (columns 1).
2. **∧** of the Jim and Jules columns (column 2).
3. **¬** of column 2 (column 3).
4. **→** of Cat and column 3 (column 4). This is the **main connective**, so its column is the answer.

## 4. Classifying formulas `[07:00]`
| Term | Meaning | Example |
|---|---|---|
| **Tautology** (the formula is **valid**) | **true in every** row | `P ∨ ¬P` |
| **Contradiction** (the formula is **unsatisfiable**) | **false in every** row | `P ∧ ¬P` |
| **Satisfiable** | **true in at least one** row (i.e. *not* a contradiction) | `P → Q` |
- **Logically equivalent** (`p ≡ q`): the **same truth value in every scenario** (identical table columns). E.g. **`¬¬P ≡ P`**.

## 5. Checking an argument's validity `[08:20]`
**An argument is valid iff `(premise₁ ∧ premise₂ ∧ …) → conclusion` is a tautology.**

"Either this man is dead or my watch has stopped. My watch is still ticking. Therefore this man is dead."
**`(Dead ∨ Stopped) ∧ ¬Stopped → Dead`**

| Dead | Stopped | Dead ∨ Stopped (2) | ¬Stopped (2) | ∧ (3) | → Dead (4) |
|---|---|---|---|---|---|
| F | F | F | T | F | **T** |
| F | T | T | F | F | **T** |
| T | F | T | T | T | **T** |
| T | T | T | F | F | **T** |

All T → **a tautology → the argument is valid**: whenever both premises are true, the conclusion must be true.

## Quick self-test
1. How many rows does a table with 4 variables have? → **2⁴ = 16**
2. When is `P ∨ Q` false? → **Only when both are false.**
3. When is `P ↔ Q` true? → **When P and Q have the same value.**
4. Is `Quiet → Ice` broken if a noisy child gets an ice cream? → **No. P is false, so the implication is true.**
5. Tautology vs contradiction vs satisfiable? → **Always true vs always false vs true in at least one row.**
6. Is every tautology satisfiable? → **Yes.**
7. What does `p ≡ q` mean? → **The same truth value in every scenario.**
8. How do you show an argument is valid with a truth table? → **Show `(premises ∧ …) → conclusion` is a tautology.**
9. In the compact method, which column is the answer? → **The one under the main connective (applied last).**
