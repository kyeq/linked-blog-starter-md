---
module: CS117
week: 7
lecture: V12
title: "Induction proofs: mathematical induction (dominoes), sum formula, Fibonacci sums, strong induction, structural induction on words and trees"
source: Pre-recorded video "Video - 12 - Induction Proofs" (~19 min). Transcribed locally with Whisper
tags: [CS117, CS117/week7, panopto, induction, strong-induction, structural-induction, proofs, revision]
---

# V12 · Induction Proofs (video notes)

> [!summary] In one minute
> **Mathematical induction:** to prove P(n) for all n ∈ ℕ, prove two things:
> - the **base case** P(0)
> - the **induction step** P(k) ⇒ P(k+1) for every k
>
> It works like **dominoes**: the first one falls, and each one knocks over the next. **Strong induction:** prove P(n) assuming P(m) for **all m < n**. **Structural induction:** for inductive data (words, trees…), prove the claim for each **constructor**, assuming it holds for the **smaller parts**.
>
> **Worked examples:**
> - `1 + … + n = n(n+1)/2`
> - `F₁ + … + Fₙ = Fₙ₊₂ − 1`
> - the odd-looking recursive f (0 if n = 0, 2·f(n/2) if n is even, f(n−1)+1 if n is odd) is the **identity**
> - for every word w over {a, b}, **aw ≠ wb**
> - every binary tree has **one more leaf than internal nodes**

**Lecture notes:** [[L12 Inductive Proofs]] · **Prev video:** [[V11 Inductive Datatypes and Functions (Panopto)]] · **Next video:** [[V13 Two-Player Games of No Chance (Panopto)]] · **Live lectures:** [[R13 Induction Proofs (Panopto)]] · [[R14 More Induction Proofs (Panopto)]] · **Transcript:** [[transcripts/Video - 12 - Induction Proofs|Video 12 transcript]]

---

## 1. The principle of induction `[00:00]`
To prove **∀n ∈ ℕ. P(n)**, it's enough to prove:
1. **Base case:** P(0).
2. **Induction step:** for any k, **assuming P(k)** (the **induction hypothesis, IH**), prove P(k + 1).

**Why it works (dominoes):** P(0) holds, so P(1) holds, so P(2) holds, … Every domino falls as long as **the first one falls** and **each one knocks over the next**.

## 2. Example: summing 1 to n `[02:02]`
**Claim:** `1 + 2 + … + n = n(n + 1)/2`. (So 1 + … + 96 = 96·97/2.)
- **Base, n = 0:** the empty sum is 0 = 0·1/2. ✓
- **Step:** assume `1 + … + k = k(k+1)/2`. Then:
```
1 + … + k + (k+1) = k(k+1)/2 + (k+1)          (by IH)
                  = (k+1)(k/2 + 1)
                  = (k+1)(k+2)/2               ✓ (the formula with n = k+1)
```

## 3. Example: summing Fibonacci numbers `[04:07]`
**Claim:** `F₁ + F₂ + … + Fₙ = Fₙ₊₂ − 1`.
- **Base, n = 0:** the empty sum is 0 = F₂ − 1 = 1 − 1. ✓
- **Step:** `F₁ + … + Fₖ + Fₖ₊₁ = (Fₖ₊₂ − 1) + Fₖ₊₁ = Fₖ₊₃ − 1` ✓. This uses the IH, then `Fₖ₊₃ = Fₖ₊₂ + Fₖ₊₁`.

## 4. Strong induction `[06:07]`
**To prove ∀n. P(n):** prove P(n) for an arbitrary n, **assuming P(m) for all m < n**. There's no separate base case; the smallest cases are handled within the case analysis.

**Example:** define
```
f(0) = 0
f(n) = 2 · f(n/2)       if n > 0 is even
f(n) = f(n − 1) + 1     if n is odd
```
**Claim: f(n) = n for all n** (it's the identity). The proof goes by cases on n, with the IH applying to every m < n:
- **n = 0:** f(0) = 0. ✓
- **n even, n > 0:** n/2 < n, so `f(n) = 2·f(n/2) = 2·(n/2) = n`. ✓
- **n odd:** n − 1 < n, so `f(n) = f(n−1) + 1 = (n−1) + 1 = n`. ✓

> [!tip] Use **strong** induction when the recursion jumps to values other than n − 1 (here, n/2).

## 5. Structural induction on words `[10:13]`
Words over {a, b}: `w ::= ε | a w | b w`. Length: `|ε| = 0`, `|a s| = |b s| = 1 + |s|`.

**Claim: for every word w, `a w ≠ w b`.** The proof is by induction on the structure (or length) of w, with one case per form of w:
- **w = ε:** aw = `a` and wb = `b`. These differ. ✓
- **w = a s:** by the IH, `a s ≠ s b`. Prefixing both with a gives `a a s ≠ a s b`. Now aw = `a a s` and wb = `a s b`, so **aw ≠ wb**. ✓
- **w = b s:** aw = `a b s` starts with **a**, while wb = `b s b` starts with **b**. So they differ (no IH needed). ✓

## 6. Structural induction on trees `[14:31]`
Binary trees: `T ::= leaf | N(T₁, T₂)`.

**Claim: every tree has exactly one more leaf than internal nodes**, i.e. `leaves(T) = nodes(T) + 1`.
- **T = leaf:** it has 1 leaf and 0 internal nodes. ✓
- **T = N(T₁, T₂):** by the IH, Tᵢ has nᵢ internal nodes and nᵢ + 1 leaves.
  - Internal nodes of T = n₁ + n₂ + 1 (counting the root).
  - Leaves of T = (n₁ + 1) + (n₂ + 1) = **(n₁ + n₂ + 1) + 1**. ✓

## Quick self-test
1. What are the two parts of an induction proof? → **The base case and the induction step.**
2. What is the induction hypothesis? → **The assumption P(k) used to prove P(k+1).**
3. Prove `1 + … + n = n(n+1)/2` for n = 0. → **The empty sum is 0 = 0·1/2.**
4. When would you use strong induction? → **When P(n) depends on smaller values other than n − 1 (e.g. n/2).**
5. What are the cases for structural induction on `w ::= ε | aw | bw`? → **ε, as, bs (with the IH for s).**
6. Why does `a b s ≠ b s b` need no IH? → **The first letters differ.**
7. What is the leaf/node relationship for binary trees? → **leaves = internal nodes + 1.**
