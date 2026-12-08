---
module: CS117
week: 3
lecture: V04
title: "Sets: notation, standard sets, membership, equality, subsets, Venn diagrams, operations, power sets, tuples & Cartesian products"
source: Pre-recorded video "Video - 04 - Sets" (~11 min). Transcribed locally with Whisper
tags: [CS117, CS117/week3, panopto, sets, venn-diagrams, power-set, cartesian-product, revision]
---

# V04 · Sets (video notes)

> [!summary] In one minute
> A **set** is a collection of objects (its **elements/members**). Its **cardinality** `|A|` is the number of elements. You can write a set as a **list in braces**, with **ellipses** (which are ambiguous), or in **set-builder notation** `{x | P(x)}`. The standard sets are **∅, 𝔹, ℕ, ℤ, ℚ, ℝ**, and **∅ ≠ {∅}**. **Equality:** two sets are equal if they have the same elements (order and repetition don't matter). **⊆** (subset), **⊇** (superset), **⊂** (proper subset). ⊆ is **reflexive, antisymmetric and transitive**. **Venn diagrams** show these relations and can **test arguments** for validity. **Operations:**
> - ∪ (union) and ∩ (intersection): `|A ∪ B| = |A| + |B| − |A ∩ B|`
> - − (difference) and complement (relative to the universe)
> - **power set** 𝒫(A), with `|𝒫(A)| = 2ⁿ`
> - **ordered pairs and n-tuples**: order matters
> - **Cartesian product** `A × B`, with `|A × B| = |A|·|B|` and `A × ∅ = ∅`
>
> A **database is a subset of a product**, e.g. Students × Courses × Grades.

**Lecture notes:** [[L04 Sets]] · **Prev video:** [[V03 Semantics of Propositional Logic (Panopto)]] · **Next video:** [[V05 Functions (Panopto)]] · **Live lectures:** [[R05 Sets (Panopto)]] · [[R06 Functions, Graphs (Panopto)]] · **Transcript:** [[transcripts/Video - 04 - Sets|Video 04 transcript]]

---

## 1. Sets and notation `[00:00]`
- Logic is for reasoning, and we also need to **model data**. The most basic data structure is the **set**, a collection of objects that usually share a property. Examples: the students on a module, the named beaches on the Gower peninsula, the programs in a library.
- **Elements / members.** **Cardinality** = the size of the set.
- **There are three ways to write a set:**
  - **Listing:** `{1, 2, 3}`
  - **Ellipses:** `{1, 3, 5, …, 99}`, `{a, b, …, z}`, `{2, 3, 5, 7, …}`. The reader has to guess the pattern, which is **ambiguous**.
  - **Set-builder:** `{x | x has property P}`, e.g. `{n | n is prime}`, or `{a | a is a set of people sharing a grandmother}` (a set of sets).
- **Standard sets:** `∅`, `𝔹 = {0,1}`, `ℕ`, `ℤ`, `ℚ`, `ℝ`.
- **`∅` has 0 elements. `{∅}` has 1 element.**

## 2. Membership, equality, subsets `[02:07]`
- `x ∈ A` means x is an element of A. `x ∉ A` means it isn't.
- **`A = B`** ⇔ A and B have the same elements. The order and number of repetitions in a listing don't matter.
- **`A ⊆ B`** ⇔ every element of A is in B. We also say **B ⊇ A** (B is a superset of A).
- **`A ⊂ B`** (proper subset) ⇔ A ⊆ B and A ≠ B.

## 3. Venn diagrams `[03:00]`
- Draw a **box for the universe of discourse**, then **a loop around each set's elements**.
- They make these facts easy to see:
  - **∅ ⊆ A ⊆ U**
  - ⊆ is **reflexive**: A ⊆ A
  - ⊆ is **antisymmetric**: A ⊆ B and B ⊆ A ⇒ A = B
  - ⊆ is **transitive**: A ⊆ B and B ⊆ C ⇒ A ⊆ C
- **Testing arguments:**
  - ✅ *Some animals are mammals. **All** mammals lay eggs. ∴ Some animals lay eggs.* There's a dot in Animals ∩ Mammals, and Mammals ⊆ EggLayers, so that dot is an egg-laying animal. **Valid.**
  - ❌ *Some animals are mammals. **Some** mammals lay eggs. ∴ Some animals lay eggs.* Put one dot in Animals ∩ Mammals and a *different* dot in Mammals ∩ EggLayers, with Animals ∩ EggLayers = ∅. The premises hold but the conclusion fails, so it's **invalid**.

## 4. Operations `[05:00]`
| Operation | Meaning |
|---|---|
| `A ∪ B` | everything in A **together with** everything in B |
| `A ∩ B` | things in **both** A and B |
| `A − B` | elements of A **not** in B |
| `Ā` | things in the **universe** that are not in A |
| **`𝒫(A)`** | **all subsets** of A. Always contains ∅ and A. **`|𝒫(A)| = 2ⁿ`** if \|A\| = n |
- **Counting the union:** `|A ∪ B| = |A| + |B| − |A ∩ B|`. Adding |A| and |B| counts the intersection twice, so subtract it once.
- **Restricted set-builder notation:** `{x ∈ A | P(x)}` picks out a **subset** of an existing set A. This is the usual way to define a new set.

## 5. Tuples and Cartesian products `[08:27]`
- An **ordered pair** `(a, b)` has **coordinates**, e.g. points in the xy-plane. **`(a, b) = (c, d)` ⇔ a = c and b = d.** Pairs generalise to **triples, 4-tuples, …, n-tuples**.
- **`A × B`** = the set of all pairs (a, b) with a ∈ A and b ∈ B.
  - E.g. an **m × n LCD screen** = `{1..m} × {1..n}`.
  - **`|A × B| = |A| · |B|`**, so **`A × ∅ = ∅`**.
  - In general `A₁ × A₂ × … × Aₙ` is the set of n-tuples. **`Aⁿ`** means A × … × A (n times).
- **Modelling:**
  - A **student grade database** is a subset of **S × C × G** (students, courses, grades).
  - An **address book** is a subset of **Names × Addresses × Phones**.

## Quick self-test
1. How many elements does `{∅}` have? → **1**
2. Is `{3, 1, 3} = {1, 3}`? → **Yes.**
3. What are the three properties of ⊆? → **Reflexive, antisymmetric, transitive.**
4. If |A| = 4, |B| = 3 and |A ∩ B| = 1, what is |A ∪ B|? → **6**
5. What is `|𝒫(A)|` if |A| = 3? → **8**
6. What is `{a, b} × {1, 2}`? → **{(a,1), (a,2), (b,1), (b,2)}**
7. What is `A × ∅`? → **∅**
8. How would you model a student records database as a set? → **As a subset of Students × Courses × Grades.**
