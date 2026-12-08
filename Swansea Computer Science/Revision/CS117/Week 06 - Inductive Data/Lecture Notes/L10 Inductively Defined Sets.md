---
module: CS117
week: 6
lecture: 10
title: Inductively Defined Sets – basis, inductive and extremal clauses, words, BNF
sources: [10 Inductively Defined Sets (slides), Problem Sheet 10 (+ solutions)]
tags: [CS117, CS117/week6, induction, inductive-sets, BNF, revision]
---

# L10 · Inductively Defined Sets

> [!summary] In one minute
> An **inductive definition** builds a set from three clauses. **Basis:** some starting elements are in. **Inductive:** rules that make new elements from old ones. **Extremal:** nothing else is in, i.e. the set is the **smallest** set closed under the first two clauses. ℕ is the classic example: 0 ∈ ℕ, and n ∈ ℕ ⇒ n + 1 ∈ ℕ. Words over an alphabet A (written **A\***) are built the same way: the empty word ε, then aw for a ∈ A. **BNF** is shorthand for inductive definitions, e.g. `w ::= ε | aw`. The syntax of logic formulas and programming languages is defined this way.

**Module:** [[CS117 Overview]] · **Prev:** [[L09 Predicate Logic]] · **Next:** [[L11 Inductive Data and Functions]] · **Practice:** [[CS117 W06 Practice - Inductive Data]]

---

## 1. The three clauses
1. **Basis clause:** certain objects are in the set (the building blocks). *0 is a natural number.*
2. **Inductive clause:** how to build more elements from existing ones. *If n is a natural number, so is n + 1.*
3. **Extremal clause:** nothing is in the set unless the first two clauses put it there.

Often the extremal clause is folded into the wording: "X is **the smallest set** such that…".

## 2. ℕ as an inductive set
1. 0 ∈ ℕ. 2. n ∈ ℕ ⇒ n + 1 ∈ ℕ. 3. Nothing else.
- 0 ∈ ℕ (basis) ⇒ 1 ∈ ℕ ⇒ 2 ∈ ℕ ⇒ 3 ∈ ℕ …
- **Why the extremal clause matters:** ℤ also contains 0 and is closed under +1, and so does ℕ ∪ {2.5, 3.5, …}. Without "smallest" those would qualify too. 2.5 ∉ ℕ because it can't be reached from 0 by adding 1.

## 3. Inductive subsets of ℕ
> [!example] ODD = {1, 3, 5, 7, …}
> ODD is the smallest set with 1 ∈ ODD and n ∈ ODD ⇒ n + 2 ∈ ODD. (ℕ also satisfies both clauses, but it isn't the smallest.)

> [!example] Slide exercises
> - **POWERSOF2** = {1, 2, 4, 8, …}: 1 ∈ X; n ∈ X ⇒ 2n ∈ X.
> - **X = {1, 2, 5, 10, 21, 42, 85, …}**: 1 ∈ X; if n ∈ X is odd then 2n ∈ X; if n ∈ X is even then 2n + 1 ∈ X. (Each step doubles, adding 1 every other time.)
> - **Smallest X with 2 ∈ X and n ∈ X ⇒ n + 3, n + 5 ∈ X:** generate 2, 5, 7, 8, 10, 11, 12, 13, …. Once you have 3 consecutive numbers (10, 11, 12) and +3, you get everything above. So X = {2, 5, 7, 8} ∪ {n : n ≥ 10}.

> [!example] Pairs: W = {(x, y) ∈ ℕ × ℕ : x ≥ y}
> Three different inductive definitions give the same set:
> - **A:** (0,0) ∈ W; (i, j) ∈ W ⇒ (i+1, j) ∈ W and (i+1, j+1) ∈ W.
> - **B:** (i, 0) ∈ W for each i; (i, j) ∈ W ⇒ (i+1, j+1) ∈ W.
> - **C:** (i, i) ∈ W for each i; (i, j) ∈ W ⇒ (i+1, j) ∈ W.

> [!example] Finite powerset
> P(S) is the smallest set with ∅ ∈ P(S), and X ∈ P(S), a ∈ S ⇒ X ∪ {a} ∈ P(S).
> For S = {1,2}: ∅ → {1}, {2} → {1,2}. A further round adds nothing, so P({1,2}) = {∅, {1}, {2}, {1,2}}.

### Strategy for "what is this set?"
1. **Generate** elements by applying the rules a few times (draw a tree).
2. **Spot the pattern** and guess an explicit description.
3. **Prove** the guess: show your description contains the basis and is closed under the rules (so X ⊆ guess), and that every element of your guess can be generated (guess ⊆ X).

> [!tip] "Closed under +k" trick
> If X is closed under +k and contains k consecutive numbers m, m+1, …, m+k−1, then X contains **every** n ≥ m.

## 4. Words over an alphabet
- An **alphabet** A is a set of letters. **A\*** is the set of all finite **words** (sequences) over A, including the **empty word ε**.
- For A = {a, b}: ε, a, b, aa, ab, ba, bb, aaa, ….
- **Inductive definition:** ε ∈ A\*; if w ∈ A\* and a ∈ A then aw ∈ A\*.
- **A⁺ = A\* \ {ε}** (non‑empty words): a ∈ A⁺ for each a ∈ A; w ∈ A⁺, a ∈ A ⇒ aw ∈ A⁺.
- With D = {0,…,9}, D⁺ is the set of decimal numerals (leading zeros allowed).

> [!example] Slide exercises on words
> - Smallest X ⊆ {a,b}\* with ε ∈ X and w ∈ X ⇒ awb ∈ X: **{aⁿbⁿ : n ≥ 0}** = {ε, ab, aabb, aaabbb, …}.
> - Smallest Y with ε, a, b ∈ Y and s ∈ Y ⇒ asa, bsb ∈ Y: **all palindromes** over {a, b}.

## 5. BNF (Backus–Naur Form)
BNF writes an inductive definition as one equation. `|` separates the alternatives; the defined symbol can appear on the right (that's the inductive part).

| Set | BNF |
|---|---|
| A\* | `w ::= ε | aw`   (a ∈ A) |
| A⁺ | `w ::= a | aw`   (a ∈ A) |
| ℕ | `n ::= 0 | n + 1` |
| Propositional formulas | `p, q ::= true | false | P | ¬p | p ∨ q | p ∧ q | p ⇒ q | p ⇔ q` |
| Predicate formulas | add `P(x₁,…,xₙ) | ∀x p | ∃x p` |

So "formula" in [[L01 Propositional Logic I]] and [[L09 Predicate Logic]] was an inductive definition all along.

---

## ⚠️ Common mistakes
- Forgetting the **extremal clause**: without "smallest", the definition doesn't pin down a set.
- Listing a few elements and stopping. You need the full pattern **and** a reason nothing else gets in.
- Confusing ε (the empty word, a word of length 0) with ∅ (the empty set).
- In "+3, +5" style questions, missing small gaps (e.g. 9 is **not** reachable from 2 with +3/+5).
- Writing BNF that can't terminate (no base alternative).

## 🔗 Related
- [[L11 Inductive Data and Functions]]: lists, trees, recursive functions.
- [[L12 Inductive Proofs]]: proving facts about inductive sets.
- [[L04 Sets]]: set‑builder notation and powersets.

## 🃏 Flashcards
#flashcards/CS117/inductive-sets

Three clauses of an inductive definition?::Basis (starting elements), inductive (rules to build more), extremal (nothing else; smallest such set).
Why is the extremal clause needed?::Otherwise bigger sets like ℤ also satisfy the basis and inductive clauses.
Inductive definition of ℕ?::0 ∈ ℕ; n ∈ ℕ ⇒ n + 1 ∈ ℕ; nothing else.
Inductive definition of the odd numbers?::1 ∈ ODD; n ∈ ODD ⇒ n + 2 ∈ ODD; smallest such set.
What is A*?::All finite words over alphabet A, including the empty word ε.
Inductive definition of A*?::ε ∈ A*; w ∈ A*, a ∈ A ⇒ aw ∈ A*.
What is A⁺?::Non‑empty words, A* \ {ε}.
BNF for A*?::w ::= ε | aw (a ∈ A).
Smallest X with ε ∈ X and w ∈ X ⇒ awb ∈ X?::{aⁿbⁿ : n ≥ 0}.
Smallest Y with ε, a, b ∈ Y and s ∈ Y ⇒ asa, bsb ∈ Y?::The palindromes over {a, b}.
Closed under +k and contains k consecutive numbers from m: what follows?::It contains every n ≥ m.
BNF for propositional formulas?::p, q ::= true | false | P | ¬p | p ∨ q | p ∧ q | p ⇒ q | p ⇔ q.

## ✍️ Self‑test
> [!question]- 1. Give an inductive definition of the multiples of 3 in ℕ.
> 0 ∈ X; n ∈ X ⇒ n + 3 ∈ X; X is the smallest such set.

> [!question]- 2. What is the smallest X ⊆ ℕ with 0 ∈ X and n ∈ X ⇒ 3n + 1 ∈ X?
> {0, 1, 4, 13, 40, 121, …}.

> [!question]- 3. Describe the smallest X with 0 ∈ X and n ∈ X ⇒ n + 4, n + 5 ∈ X.
> {4m + 5n : m, n ∈ ℕ} = {0, 4, 5, 8, 9, 10} ∪ {n ≥ 12}. (12, 13, 14, 15 are four consecutive, then +4 fills the rest.)

> [!question]- 4. Give BNF for non‑empty binary strings that start with 1.
> `s ::= 1 | s0 | s1`.

> [!question]- 5. Is ℤ the smallest set containing 0 and closed under n ↦ n + 1?
> No, ℕ is. ℤ satisfies the clauses but contains extra elements.

> [!question]- 6. Using P(S)'s inductive definition, list what's added at each round for S = {a, b, c}.
> Round 0: ∅. Round 1: {a}, {b}, {c}. Round 2: {a,b}, {a,c}, {b,c}. Round 3: {a,b,c}. Then nothing new: 8 subsets.
