---
module: CS117
week: 6
lecture: R12
title: "Live lecture: proof that {1,3; 2n, n+5} = non-multiples of 5; power sets, words & BNF derivations; lists, trees; inductively defined functions and sequences"
source: Panopto recording "Recording - 12 - Inductive Data and Functions" (~43 min, Eike Neumann). Transcribed locally with Whisper
tags: [CS117, CS117/week6, panopto, induction, inductive-definitions, bnf, recursion, revision]
---

# R12 · Inductive Data and Functions (live lecture notes)

> [!summary] In one minute
> **Set equality proof.** To show `X = {n ∈ ℕ | 5 ∤ n}` (where X is the smallest set with 1, 3 ∈ X and n ∈ X ⇒ 2n, n+5 ∈ X), prove **both inclusions**:
> - **⊇**: write `n = 5m + k` with k ∈ {1, 2, 3, 4}. Each k is in X, so adding 5 m times gives n ∈ X.
> - **⊆**: **the base elements aren't divisible by 5, and both rules preserve "not divisible by 5"**. Every element is built from these by finitely many rule applications, so none is divisible by 5. *This is induction in disguise.*
>
> **More inductive data:**
> - the **power set of a finite set** (∅; add an element). Note that an inductive definition can define a **finite** set.
> - **words** A\* (`w ::= ε | aw`)
> - **lists** and **binary trees**
>
> **BNF:** a **non-terminal** on the left of `::=` and **substitution rules** on the right, separated by `|`. A word is in the set if you can **derive it from w with no non-terminals left**. E.g. `w ::= ε | a w b` defines **{aⁿbⁿ | n ∈ ℕ}**.
>
> **Inductive functions:** give the value on the **base** cases, then define the value on built-up data in terms of the value on the **simpler** parts. This always terminates, because data is built in finitely many steps. Examples: length, `(n+1)! = (n+1)·n!`, Fibonacci (two base cases, uses the two previous values).

**Lecture notes:** [[L11 Inductive Data and Functions]] · **Video:** [[V11 Inductive Datatypes and Functions (Panopto)]] · **Prev live lecture:** [[R11 Inductively Defined Subsets of the Natural Numbers (Panopto)]] · **Next live lecture:** [[R13 Induction Proofs (Panopto)]] · **Transcript:** [[transcripts/Recording - 12 - Inductive Data and Functions|Recording 12 transcript]]

---

## 1. Proof: X is the set of non-multiples of 5 `[00:00]`
X is the smallest set with **1, 3 ∈ X** and **n ∈ X ⇒ 2n ∈ X and n + 5 ∈ X**. The claim is **`X = {n ∈ ℕ | 5 ∤ n}`**.

To show two sets are equal, show each is a subset of the other.

**(⊇) Every non-multiple of 5 is in X.**
- Let `5 ∤ n`. Then `n = 5m + k` for some m ∈ ℕ and k ∈ {1, 2, 3, 4} (division with remainder).
- The earlier calculation showed **1, 2, 3, 4 ∈ X**, and X is closed under +5.
- So start at k and add 5, m times: `5m + k = n ∈ X`. ∎
- Intuitively: the block {1,2,3,4} shifts by 5 to {6,…,9}, then {11,…,14}, and so on, skipping exactly the multiples of 5.

**(⊆) No element of X is divisible by 5.**
- Every element of X comes from 1 or 3 by **finitely many** doublings and +5s.
- **Base:** 1 and 3 aren't divisible by 5.
- **The rules preserve the property:**
  - Adding 5 keeps the remainder mod 5 the same.
  - Doubling sends remainders {1,2,3,4} to {2,4,6,8}, and none of those is ≡ 0 (mod 5).
- So **no element of X is divisible by 5**. ∎

> [!tip] This is the pattern for structural induction
> To show every element of an inductively defined set has a property P: show **the base elements satisfy P**, and **each rule preserves P**. Formalised next week.

## 2. More inductively defined data `[12:26]`
### The power set of a finite set S
- **∅ ∈ 𝒫(S)**. If **T ∈ 𝒫(S) and s ∈ S**, then **T ∪ {s} ∈ 𝒫(S)**.
- This generates all of 𝒫(S) when S is **finite**: every finite set comes from ∅ by adding finitely many elements. It does **not** work for infinite S, because only finite subsets are ever generated.
- **An inductive definition can define a finite set.** Eventually the rules produce nothing new.

### Words over an alphabet `[15:00]`
- An **alphabet** is just a set (usually finite and non-empty) whose elements we call **letters**. **A\*** is the set of all finite sequences of letters. It's a generalisation of **strings**. **ε** is the **empty word** (like `""`).
- For example, with A = {a, b}: `bbb, aaa, abb, abba, baba, …`
- **Definition:** ε ∈ A\*, and if w ∈ A\* and a ∈ A then aw ∈ A\*. For example, `bba` = b·(b·(a·ε)).

## 3. BNF (Backus–Naur form) `[19:00]`
```
w ::= ε | a w          (a ∈ A)
```
- On the **left** is a **non-terminal** symbol (there can be several). On the **right** are **substitution rules** separated by `|`.
- "a w with a ∈ A" is **one rule per letter**, which is an infinite family of rules if A is infinite. For A = {a, b} it means `w ::= ε | a w | b w`.
- **Membership:** a word is in the set iff you can start from `w`, **apply substitutions finitely many times**, and end with **no non-terminals left**. For example: `w → b w → b a w → b a b w → b a b a w → b a b a ε = baba` ✓
- **Non-empty words:** `w ::= a | a w`.

### Exercise: `w ::= ε | a w b` `[25:00]`
- Derivation: `w → a w b → a a w b b → a a a w b b b → aaabbb` (the last step uses **w → ε**, which is how the w disappears).
- Systematically: ε, ab, aabb, aaabbb, …
- So **the set is `{aⁿbⁿ | n ∈ ℕ}`**: n a's followed by the **same number** of b's. It includes ε, since n = 0.

## 4. Lists and trees `[33:00]`
```
L ::= [] | n : L              list: empty, or head n followed by tail L
T ::= leaf | N(T₁, T₂)        binary tree: a leaf, or an internal node with two subtrees
```
For example, `[1, 2, 3] = 1 : (2 : (3 : []))`.

## 5. Inductively defined functions `[36:56]`
**The recipe:**
1. Give the value on each **basic** case (this is why you want finitely many base cases).
2. For data built by a rule, define the value **in terms of the value on the simpler data** it was built from.

**It's well-defined** because data is built in finitely many steps, so the recursion reaches a base case after finitely many steps.

```
length(ε)    = 0              len([])     = 0
length(a w)  = 1 + length(w)   len(n : L)  = 1 + len(L)
```
**Sequences** are functions on ℕ, where `n ::= 0 | n + 1`:
- `0! = 1`, `(n + 1)! = (n + 1) · n!`
- **Fibonacci:** `F₀ = 0`, `F₁ = 1`, `Fₙ = Fₙ₋₁ + Fₙ₋₂`. This needs **two base cases** and depends on **two** smaller values: 0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, …

## Quick self-test
1. How do you prove two sets are equal? → **Show each is a subset of the other.**
2. Why is every element of X not divisible by 5? → **The base elements aren't, and doubling and +5 preserve that property.**
3. Why is every non-multiple of 5 in X? → **n = 5m + k with k ∈ {1,…,4} ⊆ X. Add 5, m times.**
4. Can an inductive definition define a finite set? → **Yes, e.g. the power set of a finite set.**
5. Derive `abab` from `w ::= ε | a w | b w`. → **w → aw → abw → abaw → ababw → abab**
6. What does `w ::= ε | a w b` define? → **{aⁿbⁿ | n ≥ 0}**
7. Why does a recursive definition on inductive data terminate? → **Each call is on strictly simpler data, and there are finitely many construction steps.**
8. Define `sum` on lists inductively. → **sum([]) = 0, sum(n : L) = n + sum(L)**
