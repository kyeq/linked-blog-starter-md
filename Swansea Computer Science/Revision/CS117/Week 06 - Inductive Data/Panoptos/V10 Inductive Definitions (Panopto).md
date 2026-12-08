---
module: CS117
week: 6
lecture: V10
title: "Inductive definitions: basis, inductive and extremal clauses; ℕ, odd numbers, words A* and A⁺, BNF, propositional & predicate formulas"
source: Pre-recorded video "Video - 10 - Inductive Definitions" (~13 min). Transcribed locally with Whisper
tags: [CS117, CS117/week6, panopto, induction, inductive-definitions, bnf, revision]
---

# V10 · Inductive Definitions (video notes)

> [!summary] In one minute
> An **inductive definition** of a set has three clauses:
> 1. A **basis** clause, giving the starting elements.
> 2. An **inductive** clause, saying how existing elements produce new ones.
> 3. An **extremal** clause: *nothing else* is in the set. Equivalently, the set is the **smallest set satisfying clauses 1 and 2**.
>
> Examples:
> - **ℕ**: 0 ∈ ℕ, and n ∈ ℕ ⇒ n + 1 ∈ ℕ. (ℤ also satisfies clauses 1–2, but isn't the smallest such set. 2.5 is never generated.)
> - **Odd**: 1 ∈ Odd, and n ∈ Odd ⇒ n + 2 ∈ Odd.
> - **Words A\***: ε ∈ A\*, and w ∈ A\*, a ∈ A ⇒ aw ∈ A\*. **A⁺** = the non-empty words.
>
> **BNF (Backus–Naur form)** writes these compactly: `w ::= ε | aw`. **Propositional and predicate formulas** are inductively defined in exactly the same way.

**Lecture notes:** [[L10 Inductively Defined Sets]] · **Prev video:** [[V09 Predicate Logic (Panopto)]] · **Next video:** [[V11 Inductive Datatypes and Functions (Panopto)]] · **Live lecture:** [[R11 Inductively Defined Subsets of the Natural Numbers (Panopto)]] · **Transcript:** [[transcripts/Video - 10 - Inductive Definitions|Video 10 transcript]]

---

## 1. The three clauses `[00:00]`
| Clause | Role | ℕ example |
|---|---|---|
| **Basis** | certain objects are in the set (the building blocks) | `0 ∈ ℕ` |
| **Inductive** | ways existing elements produce further elements | `n ∈ ℕ ⇒ n + 1 ∈ ℕ` |
| **Extremal** | **nothing else** is in the set unless the first two clauses put it there | ℕ is the **smallest** set satisfying the two clauses above |
- So 0, 1, 2, 3, … are all in ℕ (0 by the basis, then 1, 2, … by repeated use of the inductive clause).
- **2.5 ∉ ℕ**, because it can never be generated from 0 by adding 1.
- **Why the extremal clause matters:** **ℤ also satisfies clauses 1–2** (it contains 0 and is closed under +1). But ℤ isn't the *smallest* such set, so it isn't what's being defined.
- Writing "the **smallest** set such that…" in the preamble builds in the extremal clause.

## 2. Odd numbers `[04:01]`
**Odd** = the smallest set such that **1 ∈ Odd** and **n ∈ Odd ⇒ n + 2 ∈ Odd**, giving {1, 3, 5, 7, …}. (ℕ satisfies both clauses too, but isn't the smallest.)

## 3. Words over an alphabet `[06:10]`
- An **alphabet A** is a set of letters. A **word** is any finite sequence of letters. **A\*** is the set of all words, *including* the **empty word ε**. (ε is a script epsilon, not the membership symbol ∈.)
- For A = {a, b}: `ε, a, b, aa, ab, ba, bb, aaa, …`
- **Inductive definition:** A\* is the smallest set with **ε ∈ A\***, and **w ∈ A\*, a ∈ A ⇒ aw ∈ A\*** (add a letter **at the front**).
- **Non-empty words A⁺** = A\* − {ε}, or directly: **a ∈ A⁺** for each letter a, and **w ∈ A⁺ ⇒ aw ∈ A⁺**.
  - e.g. D = {0, …, 9} gives **D⁺** = the decimal numerals (leading zeros allowed).

## 4. BNF notation `[08:23]`
**Backus–Naur form** is a compact way to write inductive definitions, used for the **syntax** of logics and programming languages. `::=` means "is defined as" and `|` means "or":
```
w ::= ε | a w              (A*,  with a ∈ A)
w ::= a | a w              (A⁺)
```

## 5. Formulas are inductively defined `[10:24]`
**Propositional formulas** (capital P ranges over propositional variables. Lowercase p, q range over formulas):
```
p, q ::= true | false | P | ¬p | p ∧ q | p ∨ q | p → q | p ↔ q
```
**Predicate formulas** use the same idea, with atoms that are predicates applied to variables:
```
p, q ::= true | false | P(x₁, …, xₙ) | ¬p | p ∧ q | … | ∀x p | ∃x p
```
*(This is what [[V02 The Syntax of Propositional Logic (Panopto)]] was doing all along.)*

## Quick self-test
1. What are the three clauses of an inductive definition? → **Basis, inductive, extremal.**
2. What does the extremal clause say? → **Nothing else is in the set. It's the smallest set satisfying the other two clauses.**
3. Does ℤ satisfy "0 ∈ S, n ∈ S ⇒ n + 1 ∈ S"? Is it ℕ? → **Yes. No, because it isn't the smallest such set.**
4. Define the even naturals inductively. → **0 ∈ E, and n ∈ E ⇒ n + 2 ∈ E (the smallest such set).**
5. Give the BNF for A\*. → **w ::= ε | aw**
6. What does ε denote? → **The empty word.**
7. How do A⁺ and A\* differ? → **A⁺ excludes ε.**
