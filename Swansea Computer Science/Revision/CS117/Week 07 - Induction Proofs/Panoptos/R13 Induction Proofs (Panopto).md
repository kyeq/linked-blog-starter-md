---
module: CS117
week: 7
lecture: R13
title: "Live lecture: coursework logistics, evaluating inductively defined functions on lists, induction proofs: Σi, Σi², 6ⁿ+4 divisible by 10, Fibonacci sums, harmonic sums"
source: Panopto recording "Recording - 13 - Induction Proofs - 480p" (~91 min, Eike Neumann). Transcribed locally with Whisper
tags: [CS117, CS117/week7, panopto, induction, proofs, fibonacci, harmonic-numbers, revision]
---

# R13 · Induction Proofs (live lecture notes)

> [!summary] In one minute
> **Evaluating an inductive function** is just **pattern matching and substitution**. Unfold `[1,2,3] = 1 : (2 : (3 : []))` and apply whichever clause matches at each step.
>
> **The induction template:**
> - **Base case** (usually n = 0, but it can be n = 1). An **empty sum = 0**.
> - **Induction step**: **assume P(n)** (the IH, the premise of the implication), **write down the goal P(n+1)**, then **find the IH's expression inside the n+1 case** (e.g. split off the last term of the sum), substitute, and do the algebra.
> - If the algebra gets messy, **work from both ends** (expand the target and compare).
>
> **Proved in this lecture:**
> - `Σᵢ₌₁ⁿ i = n(n+1)/2`
> - `Σ i² = n(n+1)(2n+1)/6`
> - `10 | 6ⁿ + 4` for n ≥ 1 (base case n = 1)
> - `Σᵢ₌₀ⁿ Fᵢ = Fₙ₊₂ − 1`
> - `Σᵢ₌₁ⁿ Hᵢ = (n+1)Hₙ − n`

**Lecture notes:** [[L12 Inductive Proofs]] · **Video:** [[V12 Induction Proofs (Panopto)]] · **Prev live lecture:** [[R12 Inductive Data and Functions (Panopto)]] · **Next live lecture:** [[R14 More Induction Proofs (Panopto)]] · **Transcript:** [[transcripts/Recording - 13 - Induction Proofs - 480p|Recording 13 transcript]]

---

## 0. Coursework logistics `[00:00]`
- Released on **Friday**, with a **2-week deadline**. It's **group work**; look for a group via the Canvas discussion, or email the lecturer.
- **No AI.** Submit a **single PDF**, with **one member submitting for the whole group**, and include **everyone's names and student numbers**.
- The content is like the weekly problem sheets (all topics up to this week). The focus is on **writing answers up rigorously**.

## 1. Quiz recap: evaluating an inductively defined function `[02:04]`
```
F(f, [])     = [f(42)]
F(f, x : xs) = f(x) : F(f, xs)
```
Evaluate `F(f, [1,2,3])` where `f(n) = n + 1`:
```
F(f, 1 : (2 : (3 : [])))
= f(1) : F(f, 2 : (3 : []))
= f(1) : f(2) : F(f, 3 : [])
= f(1) : f(2) : f(3) : F(f, [])
= f(1) : f(2) : f(3) : [f(42)]
= [2, 3, 4, 43]
```
> [!tip] Understand how the object is built from simpler ones, then **pattern match and substitute**. It's so mechanical that a computer does it.

## 2. The principle of induction `[11:00]`
- ℕ is just a special **inductive type** (one base case, one inductive case). The same idea works for **any** inductive type.
- To prove ∀n. P(n): **(a)** P(0), and **(b)** ∀k. P(k) → P(k+1). Then P(0) gives P(1), which gives P(2), and so on. (This is *mathematical* induction, not philosophical induction.)

## 3. Proof 1: `1 + 2 + … + n = n(n+1)/2` `[16:37]`
- **Base n = 0:** the LHS is `1 + … + 0`, the **empty sum, which is 0 by convention** (0 is the identity for +). The RHS is 0·1/2 = 0. ✓
- **Step:** assume `1 + … + n = n(n+1)/2` for some n ≥ 0. The goal is `1 + … + (n+1) = (n+1)(n+2)/2`.
```
1 + … + n + (n+1) = n(n+1)/2 + (n+1)             IH
                  = n(n+1)/2 + 2(n+1)/2           common denominator
                  = (n(n+1) + 2(n+1))/2
                  = (n+1)(n+2)/2                  factor out (n+1)   ∎
```
> [!note] Why do we get to "assume" P(n)? (a student question)
> The step proves **∀n. P(n) → P(n+1)**. To prove an implication you **assume the premise** P(n) and derive the conclusion P(n+1). The assumption is the premise of that implication; it isn't assuming what you're trying to prove.

## 4. Proof 2: `1² + 2² + … + n² = n(n+1)(2n+1)/6` `[35:03]`
- **Base n = 0:** the empty sum is 0, and the RHS is 0 (it has a factor of 0). ✓
- **Step goal:** `Σᵢ₌₁ⁿ⁺¹ i² = (n+1)(n+2)(2n+3)/6`. (Careful: 2(n+1)+1 = **2n+3**, not 2n+2.)
```
Σ₁ⁿ⁺¹ i² = n(n+1)(2n+1)/6 + (n+1)²                   IH
         = (n(n+1)(2n+1) + 6(n+1)²)/6
         = (n+1)(n(2n+1) + 6(n+1))/6                  factor out (n+1)
         = (n+1)(2n² + 7n + 6)/6
```
- **Work from the target backwards:** `(n+2)(2n+3) = 2n² + 3n + 4n + 6 = 2n² + 7n + 6` ✓ ∎

> [!tip] Take-away: write out **both sides** of the goal. Sometimes it's easier to expand the right-hand side and meet in the middle.

## 5. Proof 3: `6ⁿ + 4` is divisible by 10 for all n ≥ 1 `[51:19]`
- It's false for n = 0 (6⁰ + 4 = 5), so **the base case is n = 1**: 6 + 4 = 10 ✓.
- **Step:** assume `10 | 6ⁿ + 4` for some n ≥ 1. Then:
```
6ⁿ⁺¹ + 4 = 6·6ⁿ + 4 = 5·6ⁿ + (6ⁿ + 4)
```
- The bracket is divisible by 10 (**IH**). So the whole expression is divisible by 10 **iff** `5·6ⁿ` is.
- `5·6ⁿ = 5·6·6ⁿ⁻¹ = 10·3·6ⁿ⁻¹` ✓. This needs **n ≥ 1**, so that 6ⁿ⁻¹ is an integer. ∎

> [!tip] The key move in any induction: **rewrite the n+1 object so the IH's object appears inside it.**

## 6. Proof 4: Fibonacci sums `[63:40]`
- Definitions: `F₀ = 0`, `F₁ = 1`, `Fₙ₊₂ = Fₙ₊₁ + Fₙ`. **Claim:** `F₀ + F₁ + … + Fₙ = Fₙ₊₂ − 1`.
- **Base n = 0:** F₀ = 0 and F₂ − 1 = 1 − 1 = 0 ✓
- **Step:** `Σ₀ⁿ⁺¹ Fᵢ = (Fₙ₊₂ − 1) + Fₙ₊₁ = (Fₙ₊₂ + Fₙ₊₁) − 1 = Fₙ₊₃ − 1` ✓ (IH, then the defining equation). ∎

## 7. Proof 5: harmonic sums `[74:00]`
- Definitions: `H₀ = 0`, `Hₙ₊₁ = Hₙ + 1/(n+1)` (so Hₙ = 1 + ½ + … + 1/n). **Claim:** `H₁ + … + Hₙ = (n+1)Hₙ − n`.
- *Cultural aside:* this is the discrete analogue of ∫ ln x dx = x ln x − x, with Hₙ playing the role of ln.
- **Base n = 0:** the empty sum is 0, and 1·H₀ − 0 = 0 ✓
- **Step goal:** `Σ₁ⁿ⁺¹ Hᵢ = (n+2)Hₙ₊₁ − (n+1)`. Mind the brackets on −(n+1).
```
Σ₁ⁿ⁺¹ Hᵢ = (n+1)Hₙ − n + Hₙ₊₁                    IH
         = (n+1)(Hₙ₊₁ − 1/(n+1)) − n + Hₙ₊₁        Hₙ = Hₙ₊₁ − 1/(n+1)
         = (n+1)Hₙ₊₁ − 1 − n + Hₙ₊₁
         = (n+2)Hₙ₊₁ − (n+1)                        ∎
```
- **Strategy:** the goal only mentions Hₙ₊₁, so **eliminate Hₙ** using the defining equation.

## Coming next ([[R14 More Induction Proofs (Panopto)]])
Strong induction, induction over data other than numbers, and more exercises.

## Quick self-test
1. Evaluate `F(f, [5])` with the F above and f(n) = 2n. → **[10, 84]**
2. What is the value of an empty sum, and why? → **0, because it's the identity for +.**
3. In the step, why are we allowed to assume P(n)? → **We're proving P(n) → P(n+1), so we assume the premise.**
4. What is the general first move in the step for a sum? → **Split off the last term and apply the IH to the rest.**
5. Why does the 6ⁿ+4 proof start at n = 1? → **It's false at n = 0, and the step needs 6ⁿ⁻¹ ∈ ℤ.**
6. Prove `Σ₀ⁿ Fᵢ = Fₙ₊₂ − 1`'s step in one line. → **(Fₙ₊₂ − 1) + Fₙ₊₁ = Fₙ₊₃ − 1**
7. Substitute n+1 into `n(n+1)(2n+1)/6`. → **(n+1)(n+2)(2n+3)/6**
