---
module: CS117
week: 6
lecture: R11
title: "Live lecture: prenex normal form, excluded middle & the drinker paradox; inductive definitions of subsets of ℕ with worked exercises"
source: Panopto recording "Recording - 11 - Inductively Defined Subsets of the Natural Numbers - 480" (~61 min, Eike Neumann). Transcribed locally with Whisper
tags: [CS117, CS117/week6, panopto, predicate-logic, prenex-normal-form, induction, inductive-definitions, revision]
---

# R11 · Inductively Defined Subsets of ℕ (live lecture notes)

> [!summary] In one minute
> **Wrapping up predicate logic:**
> - **Prenex normal form:** first **rename clashing bound variables**, then pull quantifiers out using the rules from [[R10 Modelling in Predicate Logic, Rules for Quantifiers (Panopto)]]. A quantifier pulled **out of a premise flips**.
> - A formula can have **several different prenex forms** that are still equivalent.
> - These rules depend on the **law of excluded middle**, which allows **non-constructive** proofs (proving something exists without finding it). One counterintuitive but *true* result is the **drinker paradox**: "there's someone in Swansea such that if you've had a beer with them, you've had a beer with everyone".
>
> **Inductive definitions:** a **basis** clause, an **inductive** clause, and an **extremal** clause ("the smallest set such that…"). **All three are needed:**
> - no basis → the **empty set**
> - no inductive clause → just the basis
> - no extremal clause → **not well-defined** (ℤ, ℚ, … also qualify)
>
> **Exercises:**
> - powers of 2: `1 ∈ P; n ∈ P ⇒ 2n ∈ P` (not `n²`!)
> - {1, 2, 5, 10, 21, …}: double, and add 1 when n is even
> - `2 ∈ X; n ∈ X ⇒ n+3, n+5 ∈ X` gives **ℕ − {0, 1, 3, 4, 6, 9}**
> - `1, 3 ∈ X; n ∈ X ⇒ 2n, n+5 ∈ X` gives the **numbers not divisible by 5** (proved next lecture)

**Lecture notes:** [[L10 Inductively Defined Sets]] · **Video:** [[V10 Inductive Definitions (Panopto)]] · **Prev live lecture:** [[R10 Modelling in Predicate Logic, Rules for Quantifiers (Panopto)]] · **Next live lecture:** [[R12 Inductive Data and Functions (Panopto)]] · **Transcript:** [[transcripts/Recording - 11 - Inductively Defined Subsets of the Natural Numbers - 480|Recording 11 transcript]]

---

## 1. Prenex normal form `[00:00]`
- **Recap:**
  - A quantifier in the **conclusion** of → can be pulled out **unchanged**.
  - A quantifier in the **premise** can be pulled out, but it **flips** (∃ ↔ ∀).
  - Why: `P → Q ≡ ¬P ∨ Q`. The ¬ flips the quantifier, and the quantifier then distributes over ∨.
- **Prenex normal form** = a **block of quantifiers at the front**, followed by a **quantifier-free** (propositional) body.

**Example: "all horses' heads are animals' heads"**
1. `∀x (∃y (H(y) ∧ Hd(x,y)) → ∃y (A(y) ∧ Hd(x,y)))`
2. **First rename** one bound `y` to `z`, so the two quantifiers don't clash once pulled out: `∀x (∃y (H(y) ∧ Hd(x,y)) → ∃z (A(z) ∧ Hd(x,z)))`
3. Pulling ∃z out first and then ∃y (which **flips to ∀** because it's in the premise) gives: **`∀x ∃z ∀y ((H(y) ∧ Hd(x,y)) → (A(z) ∧ Hd(x,z)))`**
4. Pulling them out in the other order gives: **`∀x ∀y ∃z (…same body…)`**

- (3) looks stronger, because z must work for **every** y. But both forms are equivalent to (1), so a formula can have **more than one prenex normal form**.
- Prenex forms are a standard shape that is easy to reason about, and easy to negate: flip every quantifier and negate the body.

## 2. Excluded middle and the drinker paradox `[08:35]`
- The rules for moving quantifiers ("prenexation") rely heavily on the **law of excluded middle** (`P ∨ ¬P`). Some mathematicians reject that law.
- **Excluded middle allows non-constructive proofs.** For example, you can prove `∃x …` **without producing a witness**.

> [!example] The drinker paradox (popularised by Raymond Smullyan)
> "**There is a person in Swansea such that, if you've had a beer with them, you've had a beer with everyone in Swansea.**"
> `∃x (Beer(x) → ∀y Beer(y))`. Pulling ∃x into the premise **flips it to ∀**:
> `(∀x Beer(x)) → ∀y Beer(y)`, which is **obviously true**.
> It's not a real paradox like Russell's, just a **counterintuitive truth**. Whether it holds depends on being able to move quantifiers this way, i.e. on excluded middle. *(Lecture date note: Eike said ~1972. Smullyan's book that popularised it is usually dated 1978.)*

## 3. Inductive definitions `[17:05]`
- **Inductive objects are everywhere in CS**, so reasoning about them is a key skill. This week covers inductive sets, data types and functions. **Next week: proof by induction.**
- **The three clauses:**
  - **Basis:** some objects are in the set (usually finitely many).
  - **Inductive:** rules that build new elements from existing ones (usually finitely many rules).
  - **Extremal** (often implicit): nothing else is in the set.
- **ℕ:** `0 ∈ ℕ`, and `n ∈ ℕ ⇒ n + 1 ∈ ℕ`. Every natural number is reached from 0 by adding 1 finitely many times.

### Every clause is necessary `[21:11]`
| Drop… | Result |
|---|---|
| **Basis** | **∅**: the empty set is trivially closed under +1, and it's the smallest such set |
| **Inductive** | just **{0}** |
| **Extremal** | **not well-defined**: ℕ, ℤ, ℚ, ℝ all contain 0 and are closed under +1 |
- **Odd numbers:** the smallest set with `1 ∈ Odd`, and `n ∈ Odd ⇒ n + 2 ∈ Odd`. (ℕ satisfies both clauses too, but isn't the smallest such set.)

## 4. Exercise A: give inductive definitions `[25:13]`
**Powers of two** {1, 2, 4, 8, …}: the **smallest set with `1 ∈ P`**, and `n ∈ P ⇒ 2n ∈ P`.
- ❌ `n ∈ P ⇒ n² ∈ P` with base 1 only gives **{1}**, since 1² = 1.
- ❌ Forgetting the basis clause gives **∅**.
- ⚠️ "if n ∈ ℕ then 2ⁿ ∈ P" isn't really *inductive*: the premise doesn't use P. It's effectively an (infinite) basis clause, and gives you nothing to reason about by induction.

**{1, 2, 5, 10, 21, 42, …}** (double, and also add 1 when the number is even): the smallest set with `1 ∈ X`, `n ∈ X ∧ n even ⇒ 2n + 1 ∈ X`, and `n ∈ X ∧ n odd ⇒ 2n ∈ X`.

## 5. Exercise B: what does a definition define? `[37:40]`
**The method:**
1. Compute the elements in a range, e.g. `X ∩ {0..20}`, by applying the rules **systematically from the smallest element up**.
2. If every rule **increases** the number, then once all elements up to k are processed, any number below k that hasn't appeared **never will**.
3. Guess a pattern, describe the set in **set-builder notation**, then **prove** it (by induction, next time).

### B1: `2 ∈ X`; `n ∈ X ⇒ n + 3 ∈ X` and `n + 5 ∈ X`
- From 2 → 5, 7 → 8, 10, 12 → 11, … The elements up to 20 are **{2, 5, 7, 8, 10, 11, 12, …, 20}**.
- **Missing:** 0, 1, 3, 4, 6, 9.
- Once **three consecutive numbers** (10, 11, 12) are in the set, closure under +3 gives **every larger number**.
- **`X = ℕ − {0, 1, 3, 4, 6, 9}` = `{n ∈ ℕ | n ∉ {0, 1, 3, 4, 6, 9}}`**

### B2: `1 ∈ X`, `3 ∈ X`; `n ∈ X ⇒ 2n ∈ X` and `n + 5 ∈ X`
- The elements up to 20 are **{1, 2, 3, 4, 6, 7, 8, 9, 11, 12, 13, 14, 16, 17, 18, 19}**.
- **Missing:** 0, 5, 10, 15, 20. (After processing 1, 2 and 3, every rule gives a number above 5, so 5 can never appear.)
- **Conjecture: `X = {n ∈ ℕ | 5 ∤ n}`**, the numbers **not divisible by 5**. Proved in the next lecture.

**Ways to write it, and mistakes to avoid:**
| ✅ Fine | ❌ Problem |
|---|---|
| `{n ∈ ℕ | n is not divisible by 5}` | `{n ∈ ℕ | n ≠ {5m | m ∈ ℕ}}`: "≠ a set" is true for every n, so this is all of ℕ |
| `ℕ − {5m | m ∈ ℕ}` | `ℕ − {5, 10, 15, …}`: forgets **0** |
| `{n ∈ ℕ | ¬∃m ∈ ℕ. n = 5m}` | `{n | 5n}`: **5n isn't a predicate** (it's a number, not a truth value), so this is malformed |
| `{n ∈ ℕ | n ∉ {5m | m ∈ ℕ}}` (use a **different variable**, m) | |

## Quick self-test
1. What must you do before pulling out two quantifiers that use the same variable? → **Rename one of them.**
2. Can a formula have more than one prenex normal form? → **Yes, and they're equivalent.**
3. State the drinker paradox formally, and say why it's true. → **∃x (B(x) → ∀y B(y)) ≡ (∀x B(x)) → ∀y B(y), which is trivially true.**
4. What does excluded middle allow that some reject? → **Non-constructive proofs (existence without a witness).**
5. What set do you get without the basis clause? → **∅**
6. Define the powers of 3 inductively. → **1 ∈ P, and n ∈ P ⇒ 3n ∈ P (the smallest such set).**
7. With `2 ∈ X; n ⇒ n+3, n+5`, is 9 in X? Is 100? → **No. Yes.**
8. Why can you stop checking a number once smaller numbers are processed? → **The rules only increase numbers.**
9. What does `1, 3 ∈ X; n ⇒ 2n, n+5` define? → **The naturals not divisible by 5.**
