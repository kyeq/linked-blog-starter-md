---
module: CS117
week: 4
lecture: 6
title: Properties of Functions – injective, surjective, bijective, inverses, cardinality
sources: [06 Properties of Functions (annotated slides), Problem Sheet on properties of functions]
tags: [CS117, CS117/week4, functions, injective, surjective, bijective, revision]
---

# L06 · Properties of Functions

> [!summary] In one minute
> **Injective (one‑to‑one)** = no repeats: different inputs give different outputs. **Surjective (onto)** = no gaps: every element of the codomain is hit (range = codomain). **Bijective** = both, so every output is hit **exactly once**, and the arrows can be reversed to give the **inverse** f⁻¹. Composition preserves all three properties. For finite sets: injective A → B needs |A| ≤ |B|, surjective needs |A| ≥ |B|, bijective needs |A| = |B|. "Same size" for infinite sets *means* "there's a bijection": ℕ, ℤ and ℚ are the same size, ℝ is strictly bigger.

**Module:** [[CS117 Overview]] · **Prev:** [[L05 Functions]] · **Next:** [[L07 Relations]] · **Practice:** [[CS117 W04 Practice - Functions & Relations]]

---

## 1. Injective (one‑to‑one): "no repeats"
- **Definition:** ∀a, a′ ∈ A (a ≠ a′ ⇒ f(a) ≠ f(a′)).
- Equivalent, and usually easier to *prove*: ∀a, a′ (f(a) = f(a′) ⇒ a = a′).
- To **disprove**, find two different inputs with the same output.
- In an arrow diagram: no element of B has two arrows coming in.

> [!example] Lecture exercise: which are injective?
> | Function | Injective? | Reason |
> |---|---|---|
> | score : Class → Marks | ❌ | Cole and Parks both got 64 (Evans and Wells both 78) |
> | x² on ℕ → ℕ | ✅ | n < m ⇒ n² < m² for naturals |
> | x² on ℝ → ℝ | ❌ | f(−1) = f(1) = 1 |
> | x³ on ℝ → ℝ | ✅ | x < y ⇒ x³ < y³ (cubes keep the sign) |
> | x³ − x on ℝ → ℝ | ❌ | f(−1) = f(0) = f(1) = 0 |

## 2. Surjective (onto): "no gaps"
- **Definition:** ∀b ∈ B ∃a ∈ A f(a) = b. Equivalently **range(f) = codomain(f)**.
- To **prove**: take an arbitrary b and *construct* an a with f(a) = b.
- To **disprove**: find one b that is never hit.

> [!example] Lecture exercise: which are surjective?
> | Function | Surjective? | Reason |
> |---|---|---|
> | score : Class → {0..100} | ❌ | 12 students can't hit 101 marks (e.g. nobody got 0) |
> | x² on ℕ → ℕ | ❌ | 2 isn't a square of a natural |
> | x² on ℝ → ℝ | ❌ | negatives are never hit (x² ≥ 0) |
> | x³ on ℝ → ℝ | ✅ | b is hit by ∛b (e.g. 2 by ≈1.26) |

> [!tip] The domain and codomain matter
> x² is not injective on ℝ but is on ℕ. x² isn't surjective onto ℝ but *is* surjective onto ℝ≥0. Always read the declared types.

## 3. Bijective and inverses
- **Bijective** = injective **and** surjective. Every b ∈ B has **exactly one** a with f(a) = b.
- Only bijections have an **inverse** f⁻¹ : B → A, defined by f⁻¹(b) = a ⇔ f(a) = b.
- f⁻¹ is also a bijection, (f⁻¹)⁻¹ = f, f⁻¹ ∘ f = id_A and f ∘ f⁻¹ = id_B.
- Finding an inverse in practice: write y = f(x) and solve for x. E.g. f(x) = 2x + 1 on ℝ: x = (y − 1)/2, so f⁻¹(y) = (y − 1)/2.

## 4. Composition preserves the properties
For f : A → B and g : B → C:
- f, g both injective ⇒ g ∘ f injective.
- f, g both surjective ⇒ g ∘ f surjective.
- f, g both bijective ⇒ g ∘ f bijective, and (g ∘ f)⁻¹ = f⁻¹ ∘ g⁻¹ (undo in reverse order, like socks and shoes).

> [!example] Proof sketch (injective)
> Suppose g(f(a)) = g(f(a′)). g injective ⇒ f(a) = f(a′). f injective ⇒ a = a′. ∎

## 5. Counting and cardinality
For **finite** A, B:
| If f : A → B is… | then |
|---|---|
| surjective | \|A\| ≥ \|B\| |
| injective | \|A\| ≤ \|B\| |
| bijective | \|A\| = \|B\| |

And conversely: if |A| ≥ |B| (B non‑empty) some surjection A → B exists; if |A| ≤ |B| some injection exists; if equal, a bijection exists.

> [!note] Pigeonhole principle
> If |A| > |B| then **no** f : A → B is injective: two pigeons share a hole. E.g. among 13 people, two share a birth month.

### Infinite sets (cultural remark from the slides)
- **Definition:** two sets have the same cardinality iff there's a bijection between them.
- ℕ, ℤ and ℚ all have the **same** cardinality ("countable"). E.g. ℕ → ℤ: 0 ↦ 0, 1 ↦ 1, 2 ↦ −1, 3 ↦ 2, 4 ↦ −2, …
- ℝ is **strictly bigger** (Cantor's diagonal argument), and P(A) is always strictly bigger than A.
- Weird but true: an infinite set can be in bijection with a proper subset of itself (n ↦ 2n is a bijection ℕ → evens).

---

## ⚠️ Common mistakes
- Mixing the two up. **Injective = no repeats** (look at outputs being hit twice). **Surjective = no gaps** (look at outputs never hit).
- Forgetting the property depends on the stated domain/codomain.
- Proving injectivity with an example. One example doesn't prove a "for all"; one counterexample *does* disprove it.
- Proving surjectivity without checking the constructed a is actually in A (e.g. ∛b is fine in ℝ; b/2 is not always in ℕ).
- Writing f⁻¹ for a function that isn't a bijection.
- Order of inverse of a composite: (g ∘ f)⁻¹ = f⁻¹ ∘ g⁻¹, **not** g⁻¹ ∘ f⁻¹.

## 🔗 Related
- [[L05 Functions]]: definitions, composition.
- [[L07 Relations]]: the inverse relation always exists, even when the inverse function doesn't.
- [[L04 Sets]]: cardinality and powersets.

## 🃏 Flashcards
#flashcards/CS117/functions

Injective (one‑to‑one) definition?::∀a, a′ (f(a) = f(a′) ⇒ a = a′). No two inputs share an output.
Surjective (onto) definition?::∀b ∈ B ∃a ∈ A f(a) = b. Range = codomain.
Bijective?::Both injective and surjective; each output hit exactly once.
Slogan for injective vs surjective?::Injective = no repeats; surjective = no gaps.
Is x² : ℝ → ℝ injective?::No, f(−1) = f(1).
Is x³ : ℝ → ℝ surjective?::Yes, b = (∛b)³.
Which functions have an inverse function?::Exactly the bijections.
(g ∘ f)⁻¹ = ?::f⁻¹ ∘ g⁻¹.
If f : A → B is injective and finite, how do |A| and |B| compare?::|A| ≤ |B|.
If f : A → B is surjective and finite?::|A| ≥ |B|.
Pigeonhole principle?::If |A| > |B|, no function A → B is injective.
When do two infinite sets have the same cardinality?::When there is a bijection between them.
Do ℕ and ℤ have the same cardinality?::Yes (0,1,−1,2,−2,…), and so does ℚ. ℝ is bigger.
Composition of two surjections is…?::Surjective.

## ✍️ Self‑test
> [!question]- 1. f : ℤ → ℤ, f(x) = 2x + 1. Injective? Surjective?
> Injective: 2x + 1 = 2y + 1 ⇒ x = y ✅. Surjective: ❌, even numbers are never hit.

> [!question]- 2. Same rule, but f : ℝ → ℝ. Bijective? Inverse?
> Yes. f⁻¹(y) = (y − 1)/2.

> [!question]- 3. f : ℕ → ℕ, f(x) = ⌊x/2⌋. Injective? Surjective?
> Not injective (f(0) = f(1) = 0). Surjective (n = f(2n)).

> [!question]- 4. How many bijections are there from {1,2,3} to {a,b,c}? Injections from {1,2} to {a,b,c}?
> 3! = **6** bijections. Injections: 3 · 2 = **6**.

> [!question]- 5. Can there be a surjection from {1,2,3} onto {a,b,c,d}?
> **No**: a surjection needs |A| ≥ |B|, and 3 < 4.

> [!question]- 6. If g ∘ f is injective, must f be injective? Must g?
> **f must be**: if f(a) = f(a′) then g(f(a)) = g(f(a′)) so a = a′. g need not be (it only has to be injective on the range of f).

> [!question]- 7. Give a bijection from ℕ to the even naturals.
> n ↦ 2n. Inverse m ↦ m/2.
