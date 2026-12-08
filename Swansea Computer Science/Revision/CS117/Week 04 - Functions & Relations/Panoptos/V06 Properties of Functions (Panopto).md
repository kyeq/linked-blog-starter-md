---
module: CS117
week: 4
lecture: V06
title: "Properties of functions: injective, surjective, bijective, inverses, composition"
source: Pre-recorded video "Video - 06 - Properties of Functions" (~1 min). Transcribed locally with Whisper
tags: [CS117, CS117/week4, panopto, functions, injective, surjective, bijective, inverse, revision]
---

# V06 · Properties of Functions (video notes)

> [!summary] In one minute
> - **Injective** (one-to-one): different inputs give **different outputs**.
> - **Surjective** (onto): **every** value in the codomain is hit, i.e. range = codomain.
> - **Bijective**: both injective and surjective.
>
> A bijection `f : A → B` has an **inverse** `f⁻¹ : B → A`, and **`(f⁻¹)⁻¹ = f`**. **Composition preserves all three properties**: injective ∘ injective is injective, surjective ∘ surjective is surjective, and bijective ∘ bijective is bijective.

**Lecture notes:** [[L06 Properties of Functions]] · **Prev video:** [[V05 Functions (Panopto)]] · **Next video:** [[V07 Relations (Panopto)]] · **Transcript:** [[transcripts/Video - 06 - Properties of Functions|Video 06 transcript]]

---

## 1. Definitions `[00:00]`
Every function maps each input to exactly one output. **Several inputs may share the same output**, and that's what the first property rules out.

| Property | Definition | Formally |
|---|---|---|
| **Injective / one-to-one** | no two different inputs give the same output | `f(a₁) = f(a₂) → a₁ = a₂` |
| **Surjective / onto** | every codomain value is produced, **range = codomain** | `∀b ∈ B ∃a ∈ A. f(a) = b` |
| **Bijective / a bijection** | **both** injective and surjective | each b has **exactly one** a with f(a) = b |

**Examples** *(added for practice)*:
| Function | Injective? | Surjective? |
|---|---|---|
| `x ↦ x²`, ℝ → ℝ | ❌ (−2 and 2 both map to 4) | ❌ (negatives aren't hit) |
| `x ↦ x²`, ℝ≥0 → ℝ≥0 | ✅ | ✅ → **bijective** |
| `x ↦ 2x`, ℕ → ℕ | ✅ | ❌ (odd numbers aren't hit) |
| `⌊·⌋`, ℝ → ℤ | ❌ | ✅ |
| `x ↦ x + 1`, ℤ → ℤ | ✅ | ✅ → **bijective** |

> [!tip] Finite sets
> For finite A and B: injective ⇒ |A| ≤ |B|. Surjective ⇒ |A| ≥ |B|. Bijective ⇒ **|A| = |B|**.

## 2. Inverses `[00:30]`
- A **bijection** `f : A → B` can be **inverted**: `f⁻¹ : B → A` maps each b back to the unique a with f(a) = b.
- **`(f⁻¹)⁻¹ = f`**
- Equivalently, `f⁻¹ ∘ f` is the identity on A and `f ∘ f⁻¹` is the identity on B.

## 3. Composition `[00:45]`
- injective ∘ injective → **injective**
- surjective ∘ surjective → **surjective**
- ∴ bijective ∘ bijective → **bijective**

## Quick self-test
1. What does injective mean? → **Different inputs give different outputs.**
2. What does surjective mean? → **Range = codomain: every codomain value is hit.**
3. Is `x ↦ x²` on ℤ → ℤ injective? Surjective? → **Neither.**
4. Which functions have inverses? → **Bijections.**
5. What is `(f⁻¹)⁻¹`? → **f**
6. If f and g are bijections, what is g ∘ f? → **A bijection.**
7. If there's a bijection between finite sets A and B, what follows? → **|A| = |B|**
