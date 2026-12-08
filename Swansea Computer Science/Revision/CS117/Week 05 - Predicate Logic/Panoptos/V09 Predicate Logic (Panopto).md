---
module: CS117
week: 5
lecture: V09
title: "Predicate logic: predicates, free vs bound variables, truth sets, ∀ and ∃, restricted and unique quantification, negating quantifiers"
source: Pre-recorded video "Video - 09 - Predicate Logic" (~5 min). Transcribed locally with Whisper
tags: [CS117, CS117/week5, panopto, logic, predicate-logic, quantifiers, revision]
---

# V09 · Predicate Logic (video notes)

> [!summary] In one minute
> Propositional logic **can't express** arguments like "all horses are animals, ∴ all horses' heads are animals' heads". That needs **predicates**: properties that are true or false **of objects**, e.g. `Prime(x)`.
> - In `Prime(x)`, **x is a free variable**. Instantiating it gives a proposition: `Prime(5)` is T, `Prime(6)` is F.
> - The **truth set** of a predicate is the set of objects that satisfy it. For an n-place predicate it's a **set of n-tuples** (e.g. `Divides(x, y)`).
> - **∀x P(x)** ("for all") means P holds for every x. **∃x P(x)** ("there exists") means P holds for some x. The quantified **x is bound**.
> - Quantifiers **bind tighter than every connective**, so use brackets: `∀x (Prime(x) ∧ x > 2 → Odd(x))`.
> - **Restricted forms:** `∀x ∈ A. P(x)` ≡ `∀x (x ∈ A → P(x))`, and `∃x ∈ A. P(x)` ≡ `∃x (x ∈ A ∧ P(x))`. **∃!x** means "exactly one".
> - **Negation:** `¬∀x P(x) ≡ ∃x ¬P(x)` and `¬∃x P(x) ≡ ∀x ¬P(x)`.

**Lecture notes:** [[L09 Predicate Logic]] · **Prev video:** [[V08 Properties of Relations (Panopto)]] · **Next video:** [[V10 Inductive Definitions (Panopto)]] · **Live lecture:** [[R10 Modelling in Predicate Logic, Rules for Quantifiers (Panopto)]] · **Transcript:** [[transcripts/Video - 09 - Predicate Logic|Video 09 transcript]]

---

## 1. Why predicates? `[00:00]`
- "All horses are animals, therefore all horses' heads are animals' heads" is a valid deduction. But to make it you need to say **"if x is a horse then x is an animal"**, which talks *about objects*. Propositional logic can't do that.
- **Predicate** = a property that's true or false of elements of the universe of discourse. We already used predicates in set-builder notation: in `{x | P(x)}`, **P(x) is a predicate**.

## 2. Free variables and truth sets `[00:40]`
- In `Prime(x)`, **x is free**: it stands for an unspecified value. Substitute a value and you get a **proposition**: `Prime(5)` = T, `Prime(6)` = F.
- E.g. `Female(x)` over the ducks is true for Hortense and Della, and false for every other duck.
- **Truth set** = `{x | P(x)}`, the objects that satisfy P.
- **n-place predicates:** `=` and `⊆` are **binary**, usually written infix. `Divides(x, y)` has a **set of pairs** as its truth set. (So an n-place predicate's truth set is an **n-ary relation**, see [[V07 Relations (Panopto)]].)

## 3. Quantifiers `[02:01]`
"Every prime > 2 is odd" would otherwise need an **infinite conjunction** (P(3) ∧ P(5) ∧ …). "Some primes are square" would need an **infinite disjunction**. Quantifiers express these finitely.

| Quantifier | Meaning | Example |
|---|---|---|
| **∀x P(x)** (universal) | P is true for **all** x | "Everyone did the homework": `∀x H(x)` |
| **∃x P(x)** (existential) | P is true for **some** (at least one) x | "Someone didn't do the homework": `∃x ¬H(x)` |

- The quantified variable is **bound** by its quantifier.
- **Precedence:** ∀ and ∃ **bind more tightly than all the connectives**, so put brackets around the body:
  - "Every prime > 2 is odd": **`∀x ((Prime(x) ∧ x > 2) → Odd(x))`**
  - "Some primes are square": **`∃x (Prime(x) ∧ Square(x))`**

> [!tip] Pattern to remember
> **∀ goes with →** ("all A are B" is `∀x (A(x) → B(x))`). **∃ goes with ∧** ("some A are B" is `∃x (A(x) ∧ B(x))`). Swapping them is a classic mistake. For instance, `∃x (A(x) → B(x))` is true as soon as anything fails to be A.
> *(The "some primes are square" example is a **false** proposition, since no prime is a perfect square. The point is the form.)*

## 4. Restricted and unique quantification `[04:10]`
| Shorthand | Meaning |
|---|---|
| `∀x ∈ A. P(x)` | `∀x (x ∈ A → P(x))` |
| `∃x ∈ A. P(x)` | `∃x (x ∈ A ∧ P(x))` |
| **`∃!x P(x)`** | there is **exactly one** x with P(x) ≡ `∃x (P(x) ∧ ∀y (P(y) → y = x))` |

## 5. Negating quantifiers `[04:50]`
- **`¬∀x P(x) ≡ ∃x ¬P(x)`**: if P isn't true for everything, there's some x where it fails.
- **`¬∃x P(x) ≡ ∀x ¬P(x)`**: if nothing satisfies P, then P is false for every x.
- E.g. "**not** everyone did the homework" ≡ "**someone didn't**". This matches the "all my children are boys" negation from [[R01 Overview & Propositional Logic I (Panopto)]].

## Quick self-test
1. Why do we need predicate logic? → **To talk about properties of objects and quantify over them (all/some).**
2. In `Prime(x)`, is x free or bound? In `∀x Prime(x)`? → **Free. Bound.**
3. What is the truth set of `Divides(x, y)` on ℕ? → **The set of pairs (x, y) where x divides y.**
4. Formalise "all students passed". → **∀x (Student(x) → Passed(x))**
5. Formalise "some student failed". → **∃x (Student(x) ∧ ¬Passed(x))**
6. What is `¬∀x P(x)` equivalent to? → **∃x ¬P(x)**
7. What is `¬∃x P(x)` equivalent to? → **∀x ¬P(x)**
8. What does `∃!x P(x)` mean? → **Exactly one x satisfies P.**
9. Expand `∀x ∈ ℕ. x ≥ 0`. → **∀x (x ∈ ℕ → x ≥ 0)**
