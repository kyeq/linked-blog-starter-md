---
module: CS117
week: 3
lecture: R05
title: "Live lecture: sets: definition, notation, membership, equality, subsets, Venn diagrams for deductions, ∪ ∩ − complement, inclusion–exclusion"
source: Panopto recording "Recording - 05 - Sets (definition, membership, equality, containment, operations) - 480p" (~72 min, Eike Neumann). Transcribed locally with Whisper
tags: [CS117, CS117/week3, panopto, sets, venn-diagrams, subsets, set-operations, revision]
---

# R05 · Sets (live lecture notes)

> [!summary] In one minute
> A **set** is any collection of objects (this is **naive set theory**). Its **elements/members** are written `x ∈ A`, and its size is the **cardinality `|A|`** (finite or infinite). You can specify a set by **listing** (`{1, 3, 5}`), by **ellipses** (`{1, 3, …, 99}`, which is ambiguous), or with **set-builder notation** `{x | P(x)}`. Standard sets: **∅ ⊆ 𝔹 ⊆ ℕ ⊆ ℤ ⊆ ℚ ⊆ ℝ** (here ℕ includes 0). **Equality:** the same elements. **Order and repetition don't matter.** Watch out: **`{2} ∉ {1,2,3}`**, **`∅ ∉ ∅`**, **`∅ ∈ {∅}`**. **Subset** `A ⊆ B` ⇔ every element of A is in B. **`A = B ⇔ A ⊆ B ∧ B ⊆ A`**. **Proper subset** `A ⊂ B` = a subset and not equal (notation varies between authors!). ⊆ is **reflexive, antisymmetric and transitive**, and **∅ ⊆ every set**. **Venn diagrams** test deductions: a deduction is invalid if you can **draw a world where the premises hold and the conclusion fails**. **Operations:** `A ∪ B` (or, *inclusive*), `A ∩ B` (and), `A − B` (in A and not in B), **complement** `Ā = U − A` (only relative to a universe U). **Inclusion–exclusion:** `|A ∪ B| = |A| + |B| − |A ∩ B|`.

**Lecture notes:** [[L04 Sets]] · **Video:** [[V04 Sets (Panopto)]] · **Prev live lecture:** [[R01 Overview & Propositional Logic I (Panopto)]] · **Next live lecture:** [[R06 Functions, Graphs (Panopto)]] · **Transcript:** [[transcripts/Recording - 05 - Sets (definition, membership, equality, containment, operations) - 480p|Recording 05 transcript]]

---

## 1. What is a set? `[00:00]`
- **Any collection of objects** we can think about: the students on CS117, the beaches on Gower, the programs in a library, the prime numbers… We reason **informally**, and this is called **naive set theory**.
- **Elements / members** (Eike sometimes says "**points**").
- **Cardinality `|A|`** = the number of elements. It can be **infinite**: infinite models are often *easier* to handle than huge finite ones. *(Historically, sets were introduced to compare sizes of infinity. We won't.)*

## 2. Specifying sets `[04:04]`
| Method | Example | Note |
|---|---|---|
| **Listing** | `{3, 7, 14}` | for small finite sets |
| **Ellipses** | `{1, 3, 5, …, 99}`, `{a, b, …, z}`, `{2, 3, 5, 7, 11, …}` | **ambiguous**: the reader has to guess the pattern |
| **Set-builder** | `{x | x is a prime number}`, `{b | b is a beach on Gower}` | "the set of all x with property P". *Not always safe* (paradoxes. Later it's restricted) |
- Sets can contain sets: `{A | A is a set of people who share a grandmother}` is a **set of sets** (every singleton `{you}` is in it, as are sets of siblings…).

### Standard sets `[07:30]`
| Symbol | Set |
|---|---|
| `∅` = `{}` | the **empty set** |
| `𝔹` = `{0, 1}` | **bits** (≈ truth values) |
| `ℕ` = `{0, 1, 2, …}` | **natural numbers**. *Here they include 0. Some authors don't* |
| `ℤ` | **integers** (ℕ plus the negatives) |
| `ℚ` = `{p/q | p, q ∈ ℤ, q ≠ 0}` | **rationals** (fractions) |
| `ℝ` | **reals** (any infinite decimal expansion). Includes √2 and π, which aren't in ℚ |
- **`∅ ≠ {∅}`**: the second has **one element** (the empty set).

**Exercise: write these out:**
| Description | Set |
|---|---|
| odd integers strictly between 0 and 8 | **`{1, 3, 5, 7}`** (use curly braces and commas. The `x` in `{x | …}` is a bound variable, **not the set's name**) |
| even primes | **`{2}`**, a singleton |
| days of the week without the letter "n" | **`{Tuesday, Thursday, Friday, Saturday}`** (Monday, Wednesday and Sunday all contain an "n") |
| Donald Duck's nephews | **`{Huey, Dewey, Louie}`** |

## 3. Membership and equality `[15:00]`
- `x ∈ A`: x is one of A's objects. `x ∉ A` ≡ `¬(x ∈ A)`.
- **Equality:** `A = B ⇔ ∀x (x ∈ A ↔ x ∈ B)`. Sets are determined **only by their elements**, so **order and repetition are irrelevant**: `{3, 7, 14} = {7, 14, 3, 7, 3}`.

**Exercise: true or false?**
| Proposition | Answer | Why |
|---|---|---|
| `2 ∈ {1, 2, 3}` | ✅ T | 2 is listed |
| `{2} ∈ {1, 2, 3}` | ❌ **F** | the elements are the numbers 1, 2, 3. None of them **is the set** `{2}` |
| `{2} ∈ {{1}, {2}, {3}}` | ✅ T | `{2}` is listed |
| `∅ ∈ ∅` | ❌ **F** | ∅ contains nothing, not even ∅ (a 50/50 split in class) |
| `∅ ∈ {∅}` | ✅ T | ∅ is listed |
- **Which sets are equal?** The method: compare elements in both directions. Key tricks: `{2, 1} = {1, 2}` (order) and `{1, 1} = {1}` (repetition). So a set containing `{1, 2}` equals one containing `{2, 1}`, and a set containing `{1}` equals one containing `{1, 1}`.

## 4. Subsets `[26:46]`
- **`A ⊆ B`** ⇔ every element of A is in B ⇔ `∀x (x ∈ A → x ∈ B)`. B is a **superset**: `B ⊇ A`.
- **`A = B ⇔ A ⊆ B ∧ B ⊆ A`**, so equal sets are subsets of each other.
- **Proper subset `A ⊂ B`** ⇔ `A ⊆ B` and `A ≠ B`.
> [!warning] Notation varies
> Some authors write `⊂` to mean ⊆, and `⊊` for a proper subset. Don't confuse `⊊` (proper subset) with `⊈` (not a subset).

- **The chain: `∅ ⊆ 𝔹 ⊆ ℕ ⊆ ℤ ⊆ ℚ ⊆ ℝ`.**
- `{2} ⊆ {1, 2, 3}` ✅. `{1, 2, 3} ⊈ {{1}, {2}, {3}}` (the number 1 isn't one of those sets). `{1, 2} ⊂ {1, 2, 3}` ✅. `{{1, 2}} ⊈ {{1, 2, 3}}` (`{1, 2} ≠ {1, 2, 3}`).

### Properties of ⊆ `[35:00]`
- **`∅ ⊆ A`** for every A (it has no elements to fail the test). **`A ⊆ U`** for the universe of discourse.
- **Reflexive:** `A ⊆ A`.
- **Antisymmetric:** `A ⊆ B ∧ B ⊆ A → A = B`.
- **Transitive:** `A ⊆ B ∧ B ⊆ C → A ⊆ C` (nested circles).

## 5. Venn diagrams `[33:00]`
Draw the **universe of discourse**, with a **labelled loop around each set's elements**. E.g. U = {1…7}, X = {1,…,5}, Y = {2, 3, 4}, Z = {3, 4, 5, 6}: you can see `Y ⊂ X` at a glance.

### Using Venn diagrams to check deductions `[38:00]`
*(An informal but powerful heuristic. Formalised later with predicate logic. Quiz 1 showed people struggle with these.)*
- **Valid:** "Some animals are mammals. **All** mammals lay eggs ⇒ some animals lay eggs." The Mammals circle sits *inside* EggLayers, and the shared Animal/Mammal point must be an egg layer. ✅
- **Invalid:** "Some animals are mammals. **Some** mammals lay eggs ⇒ some animals lay eggs." **Counter-model:** the mammal that's an animal and the mammal that lays eggs are **different points**, so Animals ∩ EggLayers = ∅. The premises hold and the conclusion fails. ❌

**Exercise 1 (Lewis Carroll):** "All babies are illogical. Nobody is despised who can manage a crocodile. Illogical persons are despised. ⇒ No baby can manage a crocodile."
- B ⊆ I, I ⊆ D, and D and M are **disjoint** (D ∩ M = ∅). So B ⊆ I ⊆ D, and M can't touch D, so it can't touch B. **✅ Valid.**

**Exercise 2:** "All oceans are full of water. No ponds are oceans. ⇒ No ponds are full of water."
- O ⊆ W, and P ∩ O = ∅. But **nothing stops P overlapping W**: draw a pond inside W but outside O. The premises hold and the conclusion fails. **❌ Invalid.**

> [!tip] Recipe
> One set per predicate. **"All A are B" → A ⊆ B. "No A are B" → A ∩ B = ∅. "Some A are B" → A ∩ B has a point.** Try to draw a counter-model. If you can't, the deduction is valid.

## 6. Set operations `[51:23]`
| Operation | Definition | Logic analogue |
|---|---|---|
| **Union** `A ∪ B` | `{x | x ∈ A ∨ x ∈ B}` | ∨ (**inclusive**: elements in both are included) |
| **Intersection** `A ∩ B` | `{x | x ∈ A ∧ x ∈ B}` | ∧ |
| **Difference** `A − B` (also `A \ B`) | `{x | x ∈ A ∧ x ∉ B}` | ∧ ¬ |
| **Complement** `Ā` | `{x ∈ U | x ∉ A}` = `U − A` | ¬ |
- With A = {1,2,3,4,5} and B = {2,4,6,8}: `A ∪ B = {1,2,3,4,5,6,8}`, `A ∩ B = {2,4}`, `A − B = {1,3,5}`.
- **The complement only makes sense relative to a universe U** (with A ⊆ U). "Everything not prime" naively would include zebras, Donald Duck's nephews and crocodile managers.
- **Mnemonic:** ∩ looks like the "**n**" in i**n**tersection. ∪ looks like the "**U**" in **U**nion.

### Inclusion–exclusion `[55:27]`
**`|A ∪ B| = |A| + |B| − |A ∩ B|`**: the elements in both sets were counted twice, so subtract them once. (There are similar formulas for 3 or more sets.)

### Exercise `[61:33]`
U = {1,…,10}, **A = {1, 3, 5, 7, 9}** (odd), **B = {3, 4, 5}**, **C = {5, 6, 7, 8, 9}**. *(Spot the defining predicates first, or draw the Venn diagram.)*
| Expression | Result |
|---|---|
| `A ∩ B` | **{3, 5}** |
| `(A ∩ B) ∪ C` | **{3, 5, 6, 7, 8, 9}** |
| `A ∩ (B ∪ C)` | B ∪ C = {3,…,9} → **{3, 5, 7, 9}** |
| `(A ∪ B) − C` | A ∪ B = {1,3,4,5,7,9} → **{1, 3, 4}** |
| `(A ∪ B)‾ ∩ C` | complement = {2, 6, 8, 10} → **{6, 8}** |

## Quick self-test
1. Is `{2} ∈ {1, 2, 3}`? → **No (but `{2} ⊆ {1, 2, 3}`).**
2. Is `∅ ∈ ∅`? And `∅ ⊆ ∅`? → **No. Yes.**
3. Is `{1, 1, 2} = {2, 1}`? → **Yes. Order and repetition don't matter.**
4. How do you prove A = B with subsets? → **Show A ⊆ B and B ⊆ A.**
5. What is a proper subset? → **A ⊆ B and A ≠ B.**
6. Three properties of ⊆? → **Reflexive, antisymmetric, transitive.**
7. "No A are B" as sets? → **A ∩ B = ∅**
8. How does a Venn diagram show a deduction is invalid? → **Draw a world where all the premises hold but the conclusion fails.**
9. What's `|A ∪ B|` if |A| = 5, |B| = 4, |A ∩ B| = 2? → **7**
10. Why does the complement need a universe? → **Otherwise "everything not in A" is an unbounded, meaningless collection.**
