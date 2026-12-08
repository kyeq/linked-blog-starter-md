---
module: CS117
week: 7
lecture: R14
title: "Live lecture: |𝒫(A)| = 2ⁿ by induction, strong induction (identity function, existence of prime factorisation), structural induction on words (aw ≠ wb) and trees"
source: Panopto recording "Recording - 14 - More Induction Proofs - 480p" (~49 min, Eike Neumann). Transcribed locally with Whisper
tags: [CS117, CS117/week7, panopto, induction, strong-induction, structural-induction, power-set, primes, revision]
---

# R14 · More Induction Proofs (live lecture notes)

> [!summary] In one minute
> - **|𝒫(A)| = 2ⁿ for an n-element set A:**
>   - **Remove one element x** (possible because n + 1 ≥ 1), leaving B with n elements.
>   - Then **𝒫(A) = 𝒫(B) ⊎ {S ∪ {x} | S ∈ 𝒫(B)}**, two **disjoint** halves of size 2ⁿ each, so 2ⁿ⁺¹ in total.
> - **Strong induction:** assume P(k) for **all k < n** and prove P(n). It's equally obvious, and **equivalent** to ordinary induction. Use it when the recursion jumps further than n − 1:
>   - the identity function f(n) uses f(n/2)
>   - **every n > 1 is a prime or a product of primes** (if n = m·k is composite, then 1 < m, k < n)
> - **Structural induction:** induction on any inductive type.
>   - Prove P for **every base case**.
>   - For **every constructor**, show that P of the parts implies P of the new object.
>   - Constructors may take **several** parts (e.g. tree nodes take two).
>   - Example: **aw ≠ wb**. The bw case needs **no IH**, because the first letters differ. Don't get tunnel vision about using the IH.

**Lecture notes:** [[L12 Inductive Proofs]] · **Video:** [[V12 Induction Proofs (Panopto)]] · **Prev live lecture:** [[R13 Induction Proofs (Panopto)]] · **Next live lecture:** [[R15 Two Player Games (Panopto)]] · **Transcript:** [[transcripts/Recording - 14 - More Induction Proofs - 480p|Recording 14 transcript]]

---

## 1. Theorem: an n-element set has 2ⁿ subsets `[02:04]`
- *Non-inductive proof (seen earlier):* subsets correspond one-to-one with functions A → {true, false}. Each element is in or out, giving 2ⁿ choices.
- **Inductive proof, by induction on n:**

**Base n = 0:** then A = ∅, so 𝒫(A) = {∅} and |𝒫(A)| = 1 = 2⁰ ✓

**Step:** assume **every** n-element set has 2ⁿ subsets. Let |A| = n + 1.
1. A is non-empty (n + 1 ≥ 1), so **pick some x ∈ A** and let **B = A − {x}**. Then |B| = n, so **|𝒫(B)| = 2ⁿ** by the IH.
2. Every subset of A either **doesn't contain x** (so it's in 𝒫(B)) or **does** (so it's S ∪ {x} for some S ∈ 𝒫(B)):
   **`𝒫(A) = 𝒫(B) ∪ {S ∪ {x} | S ∈ 𝒫(B)}`**
3. The two parts are **disjoint**: one side lacks x and the other contains it.
4. So `|𝒫(A)| = 2ⁿ + 2ⁿ − 0 = 2ⁿ⁺¹` ∎ (by inclusion–exclusion, with an empty intersection).

> [!note] Notation
> `{S ∪ {x} | S ∈ 𝒫(B)}` is **set comprehension**. Spelled out in set-builder notation, it's `{L ∈ 𝒫(A) | ∃S ∈ 𝒫(B). L = S ∪ {x}}`.

> [!tip] Note the subtle point: you must justify that an element **can** be removed (A ≠ ∅).

## 2. Strong induction `[18:41]`
- **Ordinary:** P(0), and P(n) ⇒ P(n+1).
- **Strong:** P(0), and **(∀k < n. P(k)) ⇒ P(n)**.
- **It's equally obvious.** P(0), then P(1) from P(0), then P(2) from P(0) and P(1), and so on. It's **equivalent** to ordinary induction: you get the stronger hypothesis "for free".
- It's fine to just call it "induction", but saying "strong" makes it clearer.

### Example 1: f is the identity `[21:00]`
`f(0) = 0`; `f(n) = f(n−1) + 1` for odd n; `f(n) = 2·f(n/2)` for even n > 0. (It "generates a lot of heat" just to return n.)
- **Odd:** f(n) = f(n−1) + 1 = (n−1) + 1 = n. Ordinary induction is enough here.
- **Even:** n/2 isn't n − 1, so **strong** induction is needed: f(n) = 2·f(n/2) = 2·(n/2) = n.

### Example 2: every integer n > 1 is a prime or a product of primes `[25:09]`
*(This is the existence half of the fundamental theorem of arithmetic. Uniqueness isn't proved here.)*
- **By strong induction on n ≥ 2.**
- **Base n = 2:** 2 is prime ✓
- **Step:** assume the claim for every k with **1 < k < n**.
  - If **n is prime**, we're done.
  - Otherwise **n = m·k with 1 < m, k < n** (non-trivial divisors). By the IH, m and k are each a prime or a product of primes, so their product n is a product of primes ∎
- Strong induction is needed because m and k are typically around n/2 or less, **not n − 1**.

## 3. Structural induction `[33:20]`
- ℕ is the inductive type `n ::= 0 | n + 1`, and induction on ℕ is the special case. **For any inductive type:**
  1. Prove P for **every base case** (there may be several).
  2. For **every inductive rule**: if P holds for the parts it's built from, then P holds for the result (there may be several rules, and a rule may use **more than one** part).
- **Why it works:** every object is a base object plus finitely many rule applications. You start with P true, and each rule preserves P, so you can never build an object without P.
- "**Structural induction**" just means induction over something other than ℕ. It has no extra meaning.

### Example: for all w ∈ {a,b}\*, `aw ≠ wb` `[37:31]`
`w ::= ε | a w | b w`. **By induction on w.**
- **Base, w = ε:** `aε = a` and `εb = b`, and a ≠ b ✓
- **Step:** assume `aw ≠ wb` (IH). There are **two** new words to check:
  - **aw:** we need `a(aw) ≠ (aw)b`. From the IH aw ≠ wb, prefixing with a gives **a·aw ≠ a·wb** ✓
  - **bw:** we need `a(bw) ≠ (bw)b`. These start with **a** and **b** respectively, so they differ, and **no IH is needed** ✓ ∎

> [!warning] Don't get tunnel vision
> Trying to force the IH into the bw case gets you stuck. Sometimes a case is simply obvious.

### Trees
`T ::= leaf | N(T₁, T₂)`. The inductive rule builds a tree from **two** subtrees, so the IH applies to **both** (e.g. leaves = internal nodes + 1, in [[V12 Induction Proofs (Panopto)]]). The structure of the proof is otherwise identical. This is also on the problem sheet.

## Quick self-test
1. In the 2ⁿ proof, why can we pick x ∈ A? → **|A| = n+1 ≥ 1, so A ≠ ∅.**
2. Why are 𝒫(B) and {S ∪ {x}} disjoint? → **The sets in one contain x, and the sets in the other don't.**
3. State strong induction. → **P(0) and ∀n. (∀k < n. P(k)) → P(n), so ∀n. P(n).**
4. Why does the prime-factorisation proof need strong induction? → **The factors m and k are < n, but not n − 1.**
5. What is the base case for the prime-factorisation proof? → **n = 2.**
6. How many cases does the induction step for `w ::= ε | aw | bw` have? → **Two: aw and bw.**
7. Which case of aw ≠ wb needs no IH? → **w = bw', since the words start with different letters.**
