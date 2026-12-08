---
module: CS117
week: 1
lecture: V01
title: "Propositional logic: propositions, valid vs invalid deductions, the five connectives"
source: Pre-recorded video "Video - 01 - Propositional Logic" (~12 min). Transcribed locally with Whisper
tags: [CS117, CS117/week1, panopto, logic, propositional-logic, connectives, deduction, revision]
---

# V01 · Propositional Logic (video notes)

> [!summary] In one minute
> A **proposition** is a statement that is either **true or false**. Commands, questions, statements with free variables (`2 + x = 6`) and paradoxes ("what this sentence says is false") are **not** propositions. A **deduction (inference)** derives a **conclusion** from **premises**. It is **valid** if the conclusion *must* be true **whenever the premises are**, even if the premises are nonsense ("all men have green blood"). Propositional logic **formalises** reasoning so that only valid arguments can be made. Formulas are like algebra, but evaluate to **true/false**. Propositional variables are **capitalised** (e.g. `Dead`). There are **five connectives**: **¬ (not), ∧ (and), ∨ (or, *inclusive*), → (implies), ↔ (if and only if)**. `P → Q` is false **only** when P is true and Q is false. Useful rewrites: `P ↔ Q ≡ (P → Q) ∧ (Q → P)` and `P → Q ≡ ¬P ∨ Q`.

**Lecture notes:** [[L01 Propositional Logic I]] · **Next video:** [[V02 The Syntax of Propositional Logic (Panopto)]] · **Live lecture:** [[R01 Overview & Propositional Logic I (Panopto)]] · **Transcript:** [[transcripts/Video - 01 - Propositional Logic|Video 01 transcript]]

---

## 1. Why logic? `[00:00]`
> "Either this man is dead or my watch has stopped. My watch is still ticking. Therefore this man is dead."

- This argument infers a **conclusion** ("this man is dead") from two **premises**. It's **logically valid**, even though a premise is silly.
- **Failures of reasoning like this underlie most software system failures.** Propositional logic formalises reasoning so that **only valid arguments** can be made.

## 2. Propositions `[01:00]`
A **proposition** = a declarative statement that is **either true or false** (we may not *know* which yet).

| Proposition? | Example | Why |
|---|---|---|
| ✅ | `2 + 3 = 5` | true |
| ✅ | `2 + 3 = 6` | false |
| ✅ | "Joel didn't do his homework" | true or false. We'd have to check his workbook |
| ✅ | "What Felix says is false" | true or false, depending on what Felix said |
| ❌ | `2 + x = 6` | depends on `x` (it's a **predicate**, not a proposition) |
| ❌ | "Do your homework!" | a **command** |
| ❌ | "Is there life on Mars?" | a **question** |
| ❌ | "What this sentence says is false" | a **paradox** (liar paradox): if it's true it's false, and if it's false it's true |

## 3. Deductions: valid vs invalid `[02:07]`
A **deduction/inference** derives a **conclusion** from one or more **premises**. It is **valid** if the conclusion is **guaranteed true whenever all the premises are true**. *Validity is about the form of the argument, not whether the premises are actually true.*

| # | Premises | Conclusion | Valid? |
|---|---|---|---|
| 1 | All men have green blood. Socrates is a man | Socrates has green blood | ✅ valid (the premise is false, but that's irrelevant) |
| 2 | Some animals are mammals. All mammals lay eggs | Some animals lay eggs | ✅ valid |
| 3 | All men have green blood. Socrates has green blood | Socrates is a man | ❌ **invalid**: Socrates could be a green-blooded lizard (*affirming the consequent*) |
| 4 | Some animals are mammals. **Some** mammals lay eggs | Some animals lay eggs | ❌ **invalid**: the egg-laying mammals might not be among the ones that are animals |

## 4. A language of propositional formulas `[05:00]`
- Like **algebraic formulas** (`x² + 2y − 15` evaluates to a **number** given values for x and y), **propositional formulas** evaluate to a **truth value** given truth values for their variables.
- **Propositional variables:** **uppercase letters** or **meaningful capitalised words**, e.g. `Dead` = "this man is dead", `Stopped` = "my watch has stopped".
- Algebra has 4 basic operations. Propositional logic has **5 connectives**:

| Connective | Symbol | Read as | True when… | Example |
|---|---|---|---|---|
| **Negation** | `¬P` | not P / it is not the case that P | P is false | `¬Dead`: "this man is not dead" |
| **Conjunction** | `P ∧ Q` | P and Q / P but Q / not only P but also Q | **both** are true | |
| **Disjunction** | `P ∨ Q` | P or Q / either P or Q | **at least one** is true (**inclusive**) | `Dead ∨ Stopped` |
| **Implication** | `P → Q` | if P then Q / P implies Q | **false only when P is true and Q is false** | `SignalRed → TrainStops` |
| **Equivalence** | `P ↔ Q` | P if and only if Q | P and Q have the **same** truth value | `TrainEnters ↔ TunnelClear` |

### Inclusive vs exclusive "or" `[07:30]`
- **∨ is always inclusive**: "Joel came last, so either Felix or Oscar beat him". Both may have.
- English "or" is sometimes **exclusive (XOR)**: "the light is on or off", "coffee or tea with your meal" (asking for both would confuse the waiter). Be careful when formalising.

### Implication `[09:00]`
"If the signal shows red then the train stops" is **only false if the signal is red and the train doesn't stop**. If the signal isn't red, the statement says nothing, so the train may still stop for another reason (and the statement stays true).

### Equivalence `[10:36]`
"The train enters the tunnel **iff** the tunnel is clear" is false if the train enters when it's *not* clear, **or** doesn't enter even though it *is* clear.

## 5. Rewriting formulas `[11:00]`
Formulas can be rewritten without changing their meaning:
- `P ↔ Q` ≡ `(P → Q) ∧ (Q → P)`
- `P → Q` ≡ `¬P ∨ Q` (either P is false, or Q is true)

## Quick self-test
1. Is `2 + x = 6` a proposition? → **No. Its truth depends on x.**
2. Why isn't "what this sentence says is false" a proposition? → **It's a paradox: no consistent truth value.**
3. What makes a deduction valid? → **The conclusion must be true whenever all the premises are true (regardless of whether they actually are).**
4. "All men have green blood. Socrates has green blood. So Socrates is a man." Valid? → **No. Socrates could be a green-blooded lizard.**
5. Is ∨ inclusive or exclusive? → **Inclusive: true if at least one disjunct is true.**
6. When is `P → Q` false? → **Only when P is true and Q is false.**
7. Rewrite `P → Q` using ¬ and ∨. → **`¬P ∨ Q`**
8. Rewrite `P ↔ Q` using → and ∧. → **`(P → Q) ∧ (Q → P)`**
