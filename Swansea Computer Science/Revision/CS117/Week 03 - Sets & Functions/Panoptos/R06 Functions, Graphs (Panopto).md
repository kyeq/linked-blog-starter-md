---
module: CS117
week: 3
lecture: R06
title: "Live lecture: power sets, restricted comprehension & Russell's paradox, tuples & Cartesian products, data types, functions (domain, codomain, range, graph)"
source: Panopto recording "Recording - 06 - Functions, Graphs - 480p" (~47 min, Eike Neumann). Transcribed locally with Whisper
tags: [CS117, CS117/week3, panopto, sets, power-set, russell-paradox, cartesian-product, functions, revision]
---

# R06 · Power Sets, Products & Functions (live lecture notes)

> [!summary] In one minute
> **Complement notation varies:** `Ā` or `Aᶜ` (in maths a bar can mean *closure*). **Power set** `𝒫(A) = {X | X ⊆ A}` always contains **∅ and A**. **|𝒫(A)| = 2ⁿ** when |A| = n (each element is **in or out** of a subset). **`𝒫(∅) = {∅}`** (one element!). **Unrestricted comprehension** `{x | P(x)}` is **unsafe**: **Russell's paradox** `R = {x | x ∉ x}` gives `R ∈ R ⇔ R ∉ R`, a contradiction. From false *anything* follows, so the theory collapses. So use **restricted comprehension `{x ∈ A | P(x)}`**. **Ordered pairs/tuples** `(a, b)`: **order matters** (`(5,3) ≠ (3,5)`). **Cartesian product** `A × B = {(a, b) | a ∈ A, b ∈ B}`, with **|A × B| = |A|·|B|**, `A × ∅ = ∅`, and `Aⁿ` (e.g. ℝ², ℝ³). **Data types = products (records/structs) + disjoint unions** (`A + B`). **Function** `f : A → B` assigns **every** a ∈ A **exactly one** f(a) ∈ B (deterministic). **Domain** A and **codomain** B are part of the definition. The **range** is the set of values actually hit (⊆ codomain). Formally, a function **is its graph** `{(a, f(a)) | a ∈ A} ⊆ A × B`. Two functions are equal iff they have the same domain, codomain and graph.

**Lecture notes:** [[L04 Sets]] · [[L05 Functions]] · **Videos:** [[V04 Sets (Panopto)]] · [[V05 Functions (Panopto)]] · **Prev live lecture:** [[R05 Sets (Panopto)]] · **Next live lecture:** [[R10 Modelling in Predicate Logic, Rules for Quantifiers (Panopto)]] · **Transcript:** [[transcripts/Recording - 06 - Functions, Graphs - 480p|Recording 06 transcript]]

---

## 0. Recap and a notation note `[00:00]`
- Sets, set-builder notation (comprehension), equality, ⊆, Venn diagrams, ∪ ∩ − and the complement.
- **Complement notation:** `Ā` is common in CS and logic. In maths you'll often see **`Aᶜ`**, because `Ā` can mean the **closure** of A. *Always check what an author's symbols mean.*

## 1. Power sets `[03:00]`
**`𝒫(A) = {X | X ⊆ A}`**: the set of **all subsets** of A.
- Always contains **∅** (∅ ⊆ every set) and **A itself** (⊆ is reflexive).

| A | 𝒫(A) | Size |
|---|---|---|
| `∅` | `{∅}` | 1 (here ∅ and A are the same thing) |
| `{a}` | `{∅, {a}}` | 2 |
| `{0, 1}` | `{∅, {0}, {1}, {0, 1}}` | 4 |
| `{Joel, Felix, Oscar, Amanda}` | ∅, 4 singletons, **6 pairs**, 4 triples, the whole set | **16** |

- **`|𝒫(A)| = 2ⁿ`** where n = |A|. **Why:** to build a subset, decide **in or out** for each element: 2 × 2 × … × 2 = 2ⁿ choices (a binary decision tree).
- *Cultural remark:* mathematicians build numbers from sets: **0 = ∅, 1 = {∅}, 2 = {∅, {∅}}, …**

## 2. Restricted comprehension and Russell's paradox `[09:30]`
- Normally we **carve subsets out of an existing set**: **`B = {x ∈ A | P(x)}`** (e.g. the odd numbers out of ℕ). This is **restricted comprehension**.
- **Unrestricted** `{x | P(x)}` (any property, any objects) leads to a contradiction:

> [!example] Russell's paradox (Bertrand Russell, around 1901)
> Let **`R = {x | x ∉ x}`**, the set of all sets that don't contain themselves. Is `R ∈ R`?
> - If **R ∈ R**, then R satisfies the defining property, so **R ∉ R**. Contradiction.
> - If **R ∉ R**, then R satisfies `x ∉ x`, so **R ∈ R**. Contradiction.
>
> By the excluded middle, one of the two must hold, and both are contradictory. So **assuming R exists proves `false`**.

- **Why that's fatal:** `false → anything` is always true, so once you can prove a falsehood you can prove **every statement and its negation**. "Everything is true, everything is false, nothing matters."
- **The fix:** forbid unrestricted comprehension. Build sets up **in layers** (sets of level 0, then sets of those…), and only use `{x ∈ A | P(x)}`. *(Problem sheet: why does restricting to a subset of A avoid the paradox?)* Whether all of maths is contradiction-free is a deep question: look up **Gödel's incompleteness theorems**.

## 3. Ordered tuples and Cartesian products `[23:30]`
- **Ordered pair** `(a, b)`: **`(a, b) = (c, d) ⇔ a = c ∧ b = d`**. Unlike a set, **order matters** (`(5, 3) ≠ (3, 5)` but `{5, 3} = {3, 5}`), and it always has exactly two components. Generalise to **triples** `(x, y, z)` and **n-tuples**.
- *(Problem sheet: how to define pairs from sets, and how not to.)*
- **Cartesian product:** **`A × B = {(a, b) | a ∈ A ∧ b ∈ B}`**.
  - E.g. `{1..m} × {1..n}` is a **grid** (like screen pixels).
  - **`|A × B| = |A| · |B|`**, so **`A × ∅ = ∅`** (like × 0).
  - **n-ary:** `A₁ × … × Aₙ` = n-tuples, with size = the product of the sizes. **`Aⁿ`** = A × … × A, e.g. **ℝ²** (the plane), **ℝ³** (space), **ℤⁿ**.

### Sets as data types `[29:00]`
| Set construction | Programming |
|---|---|
| **Product** `Name × Address × Phone` | a **record / struct** (e.g. an address-book entry) |
| **Disjoint union** `A + B = (A × {0}) ∪ (B × {1})` (tagged, so the two parts can't overlap) | **union / variant / sum types** (C `union`, inductive types) |
| **Restricted comprehension** `{x ∈ T | P(x)}` | constrained data (invariants) |
→ **Primitive types + products + disjoint unions + comprehension** can model essentially any data structure in computing.

## 4. Functions `[32:42]`
**`f : A → B`** associates to **every** `a ∈ A` a **unique** value `f(a) ∈ B` (written `a ↦ f(a)`).
- Think of it as a **deterministic machine**: each input gives **one** output, and the **same input always gives the same output**.
- **Examples:**
  - `square : ℝ → ℝ, x ↦ x²`
  - `√ : ℝ≥0 → ℝ≥0`
  - `floor : ℝ → ℤ` (the largest integer ≤ x): `⌊3.8⌋ = 3`, `⌊−3.8⌋ = −4`
- The rule needn't be computable.

| Term | Meaning | `x ↦ x²` on ℝ → ℝ |
|---|---|---|
| **Domain** | the set of inputs, **A** (part of the definition) | ℝ |
| **Codomain** | the target set, **B** (part of the definition) | ℝ |
| **Range** | `{f(a) | a ∈ A}`: the values **actually attained** (⊆ codomain) | `[0, ∞)` |

- **Finite example:** `f : {1, 2, 3} → {a, b, c}` with `1 ↦ c, 2 ↦ a, 3 ↦ c`. The domain is {1, 2, 3}, the codomain {a, b, c}, and the **range {a, c}** (b is never hit).
- Marks: `students → {0, …, 100}`. The range is strictly smaller than the codomain (there are fewer than 101 students!).

### The graph of a function `[39:00]`
**`graph(f) = {(a, b) ∈ A × B | b = f(a)}`**: officially, **a function *is* its graph**. It's a **set of pairs**, not a drawing!
- It can be infinite: `{(x, x³ − x) | x ∈ ℝ}`.
- **A set G ⊆ A × B is a function's graph iff every a ∈ A appears in exactly one pair.**
- **Equality:** `f = g` ⇔ the same **domain**, the same **codomain** and the same **graph**.

### Exercise `[41:00]`
- **The graph of the `f` above:** `{(1, c), (2, a), (3, c)}`.
- **Which are functions X → X, for X = {1, 2}?**

| Rule | Function? | Why |
|---|---|---|
| f₁: 1 ↦ 2, 2 ↦ 1 | ✅ graph `{(1,2), (2,1)}` | each input has exactly one output |
| f₂: 1 ↦ 1 only | ❌ | **2 has no value** |
| f₃: 1 ↦ 1, 2 ↦ 1 | ✅ graph `{(1,1), (2,1)}` | not everything needs to be *hit*: that's fine |
| f₄: 1 ↦ 1, 1 ↦ 2, 2 ↦ 1 | ❌ | **1 has two values** |

## Quick self-test
1. What is `𝒫({a, b})`? → **{∅, {a}, {b}, {a, b}}**
2. What is `|𝒫(A)|` for |A| = 5? → **2⁵ = 32**
3. What is `𝒫(∅)`, and how many elements does it have? → **{∅}, 1 element.**
4. State Russell's paradox. → **R = {x | x ∉ x}: R ∈ R ⇔ R ∉ R.**
5. Why is proving a contradiction fatal? → **False implies anything, so every statement (and its negation) becomes provable.**
6. How do we avoid the paradox? → **Restricted comprehension {x ∈ A | P(x)} (build sets in layers).**
7. What is `|{1,2,3} × {a,b}|`? → **6**
8. Is `(1, 2) = (2, 1)`? → **No. Order matters.**
9. Codomain vs range? → **The declared target set vs the values actually attained.**
10. When is G ⊆ A × B the graph of a function A → B? → **When each a ∈ A appears in exactly one pair.**
11. What do products and disjoint unions correspond to in programming? → **Records/structs and union/variant types.**
