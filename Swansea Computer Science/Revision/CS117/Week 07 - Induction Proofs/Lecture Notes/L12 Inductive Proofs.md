---
module: CS117
week: 7
lecture: 12
title: Inductive Proofs – mathematical induction, strong induction, structural induction
sources: [12 Inductive Proofs (annotated slides), Problem Sheet 12 (+ solutions)]
tags: [CS117, CS117/week7, induction, proofs, revision]
---

# L12 · Inductive Proofs

> [!summary] In one minute
> To prove **∀n ∈ ℕ P(n)**, prove the **base case P(0)** and the **induction step ∀k (P(k) ⇒ P(k+1))**. In the step you **assume P(k)** (the **induction hypothesis**, IH) and use it to show P(k+1). Like dominoes: P(0), so P(1), so P(2), …. **Strong induction** lets you assume P(j) for **all** j < n. **Structural induction** does the same over any inductive data type (words, lists, trees): prove the property for the base constructors, then for each inductive constructor assuming it for the smaller parts. Every proof needs **both** parts; dropping either can "prove" false things.

**Module:** [[CS117 Overview]] · **Prev:** [[L11 Inductive Data and Functions]] · **Next:** [[L13 Games]] · **Practice:** [[CS117 W07 Practice - Induction Proofs]]

---

## 1. The principle of induction
To prove ∀n ∈ ℕ P(n):
- **(a) Base case:** prove P(0).
- **(b) Induction step:** prove ∀k ∈ ℕ (P(k) ⇒ P(k+1)).

Why it works: P(0) by (a); P(0) ⇒ P(1) by (b); P(1) ⇒ P(2); … This mirrors the inductive definition of ℕ (`n ::= 0 | n + 1`) from [[L10 Inductively Defined Sets]].

> [!tip] Proof template (write it like this in the exam)
> **Claim.** For all n ≥ 0, P(n).
> **Proof.** By induction on n.
> - **Base case (n = 0):** … so P(0) holds.
> - **Induction step:** Assume P(k) for some k ≥ 0 (IH). We show P(k+1). … (by IH) … so P(k+1) holds.
>
> Hence P(n) for all n. ∎
> Always **mark where you use the IH**.

## 2. Worked proofs from the lecture
> [!example] 1 + 2 + … + n = n(n+1)/2
> - **Base:** n = 0: empty sum = 0 = 0·1/2 ✓
> - **Step:** assume 1 + … + k = k(k+1)/2. Then
>   1 + … + k + (k+1) = k(k+1)/2 + (k+1) (IH) = (k(k+1) + 2(k+1))/2 = **(k+1)(k+2)/2** ✓

> [!example] 1² + 2² + … + n² = n(n+1)(2n+1)/6
> - **Base:** n = 0: 0 = 0 ✓
> - **Step:** 1² + … + k² + (k+1)² = k(k+1)(2k+1)/6 + (k+1)² (IH)
>   = (k+1)[k(2k+1) + 6(k+1)]/6 = (k+1)(2k² + 7k + 6)/6 = **(k+1)(k+2)(2k+3)/6** ✓
>   (Factor 2k² + 7k + 6 = (k+2)(2k+3).)

> [!example] 6ⁿ + 4 is divisible by 10 for all n ≥ 1 (base case n = 1, not 0)
> - **Base:** 6¹ + 4 = 10 ✓
> - **Step:** assume 6ᵏ + 4 = 10m. Then 6ᵏ⁺¹ + 4 = 6·6ᵏ + 4 = 6(6ᵏ + 4) − 20 = 6·10m − 20 = **10(6m − 2)** ✓
> Trick for divisibility: rewrite the (k+1) expression so the k expression appears inside it.

> [!example] Fibonacci: f₀ + f₁ + … + fₙ = fₙ₊₂ − 1
> - **Base:** f₀ = 0 = 1 − 1 = f₂ − 1 ✓
> - **Step:** f₀ + … + fₖ₊₁ = (fₖ₊₂ − 1) + fₖ₊₁ (IH) = fₖ₊₃ − 1 ✓

> [!example] Harmonic: H₁ + … + Hₙ = (n+1)Hₙ − n
> - **Base:** n = 0: 0 = 1·0 − 0 ✓
> - **Step:** H₁ + … + Hₖ₊₁ = (k+1)Hₖ − k + Hₖ₊₁ (IH). Substitute Hₖ = Hₖ₊₁ − 1/(k+1):
>   = (k+1)Hₖ₊₁ − 1 − k + Hₖ₊₁ = **(k+2)Hₖ₊₁ − (k+1)** ✓

> [!example] |P(A)| = 2ⁿ when |A| = n
> - **Base:** A = ∅, P(∅) = {∅}, size 1 = 2⁰ ✓
> - **Step:** |A| = k + 1. Pick x ∈ A, B = A \ {x} (size k, so |P(B)| = 2ᵏ by IH). Every subset of A either **doesn't contain x** (a subset of B: 2ᵏ of them) or **does** (a subset of B plus x: another 2ᵏ). Total 2ᵏ⁺¹ ✓

## 3. Induction via contradiction (minimal counterexample)
Same proof, different wording: suppose P fails somewhere and let n be the **least** n where it fails. n ≠ 0 (base case checks out), so n = k + 1 with P(k) true… which gives P(n), a contradiction.

## 4. Strong induction
To prove ∀n P(n), prove P(n) **assuming P(j) for every j < n**. Useful when n depends on values further back than n − 1.

> [!example] f(0) = 0, f(n) = 2·f(n/2) for even n > 0, f(n) = f(n−1) + 1 for odd n. Claim: f(n) = n.
> - n = 0: f(0) = 0 ✓
> - n > 0 even: f(n) = 2·f(n/2) = 2·(n/2) = n (strong IH on n/2 < n)
> - n odd: f(n) = f(n−1) + 1 = (n−1) + 1 = n (IH on n−1)

> [!example] Fundamental Theorem of Arithmetic: every n > 1 is prime or a product of primes
> Assume it for all 1 < k < n. If n is prime, done. Otherwise n = ab with 1 < a, b < n; by IH a and b are primes or products of primes, so n = ab is a product of primes. ∎ (Ordinary induction can't do this: a isn't n − 1.)

## 5. Structural induction (over words, lists, trees)
For a type defined by BNF, prove the property for each **base** constructor, then for each **inductive** constructor, assuming it for the smaller parts.

> [!example] Words `w ::= ε | aw | bw`. Claim: aw ≠ wb for all words w.
> - w = ε: aε = a ≠ b = εb ✓
> - w = as: by IH as ≠ sb, so a(as) ≠ a(sb), i.e. aw ≠ wb ✓
> - w = bs: aw = abs starts with a, wb = bsb starts with b, so they differ ✓

> [!example] Trees `t ::= ★ | N(t₁, t₂)`. Claim: leaves = internal nodes + 1.
> - ★: 1 leaf, 0 nodes ✓
> - N(t₁, t₂): by IH tᵢ has nᵢ nodes and nᵢ + 1 leaves. N(t₁,t₂) has n₁ + n₂ + 1 nodes and (n₁+1) + (n₂+1) = (n₁ + n₂ + 1) + 1 leaves ✓

> [!example] Lists: length(L₀ ++ L₁) = length(L₀) + length(L₁)
> Induction on L₀. []: length([] ++ L₁) = length(L₁) = 0 + length(L₁) ✓.
> x : L′: length((x : L′) ++ L₁) = length(x : (L′ ++ L₁)) = 1 + length(L′ ++ L₁) = 1 + length(L′) + length(L₁) (IH) = length(x : L′) + length(L₁) ✓

## 6. More applications from the slides
- **Postage:** any amount ≥ 8p can be made from 3p and 5p stamps. Base 8 = 3 + 5. Step: if the collection has a 5p, swap it for two 3p (+1); otherwise it has at least three 3p, swap them for two 5p (+1).
- **Tiling a 2ⁿ × 2ⁿ board with one square removed using L‑trominoes:** base 1×1 needs 0 tiles. Step: put one L in the centre covering one square of each quadrant that **doesn't** hold the black square; now each quadrant is a 2ⁿ⁻¹ board with one square missing, so the IH tiles it.
- **Towers of Hanoi** (PS12): n discs need at least 2ⁿ − 1 moves.

## 7. Broken "proofs" (spot the flaw)
> [!warning] "1 + 2 + … + n = (n−1)(n+2)/2"
> The step works: (k−1)(k+2)/2 + (k+1) = k(k+3)/2. But **there's no base case**, and it's false at n = 0 (gives −1) and n = 1 (gives 0). Both parts are needed.

> [!warning] "All people are the same age"
> The step splits S into two overlapping smaller groups. That fails going from **1 to 2 people**: the two groups {p₁} and {p₂} don't overlap, so nothing links their ages. One case of the step is false, so the whole step is false.

---

## ⚠️ Common mistakes
- Skipping or fudging the **base case**, or starting at the wrong n (use n = 1 if the claim is for n ≥ 1).
- **Assuming what you want to prove** (assuming P(k+1) instead of P(k)).
- Never actually using the IH. If you didn't use it, you probably didn't need induction, or you've gone wrong.
- Algebra slips when factorising. Expand both sides to check.
- Using ordinary induction when the step needs values further back. Use **strong** induction.
- In structural induction, forgetting one of the constructors (e.g. the bs case for words).

## 🔗 Related
- [[L10 Inductively Defined Sets]] and [[L11 Inductive Data and Functions]]: the structures we induct over.
- [[L04 Sets]]: |P(A)| = 2ⁿ.
- [[L09 Predicate Logic]]: the claim is a ∀‑statement.

## 🃏 Flashcards
#flashcards/CS117/induction

Two parts of a proof by induction on n?::Base case P(0), and induction step ∀k (P(k) ⇒ P(k+1)).
What is the induction hypothesis?::The assumption P(k) used in the step to prove P(k+1).
Strong induction?::Prove P(n) assuming P(j) for all j < n.
Structural induction on trees t ::= ★ | N(t₁, t₂)?::Prove P(★); prove P(t₁) ∧ P(t₂) ⇒ P(N(t₁, t₂)).
1 + 2 + … + n = ?::n(n+1)/2.
1² + … + n² = ?::n(n+1)(2n+1)/6.
1 + 3 + … + (2n−1) = ?::n².
1³ + … + n³ = ?::(1 + … + n)² = (n(n+1)/2)².
f₀ + … + fₙ (Fibonacci) = ?::fₙ₊₂ − 1.
How many leaves does a binary tree with n internal nodes have?::n + 1.
Why does the 'all people same age' proof fail?::The step fails from 1 to 2 people: the two sub‑groups don't overlap.
Why is "1 + … + n = (n−1)(n+2)/2" not proved?::No base case; it's false at n = 0.
Which induction proves every n > 1 is a product of primes?::Strong induction (factors a, b are smaller but not n − 1).
Trick for proving 4ⁿ − 1 divisible by 3?::4ᵏ⁺¹ − 1 = 3·4ᵏ + (4ᵏ − 1); both terms divisible by 3.

## ✍️ Self‑test
> [!question]- 1. Prove 1 + 3 + … + (2n − 1) = n².
> Base n = 0: empty sum 0 = 0². Step: n² + (2n + 1) = (n + 1)² ✓.

> [!question]- 2. Prove 4ⁿ − 1 is divisible by 3 for all n ≥ 0.
> Base: 4⁰ − 1 = 0 ✓. Step: 4ⁿ − 1 = 3k ⇒ 4ⁿ⁺¹ − 1 = 3·4ⁿ + (4ⁿ − 1) = 3(4ⁿ + k) ✓.

> [!question]- 3. Prove 1 + r + … + rⁿ = (1 − rⁿ⁺¹)/(1 − r) for r ≠ 1.
> Base: 1 = (1 − r)/(1 − r). Step: (1 − rⁿ⁺¹)/(1 − r) + rⁿ⁺¹ = (1 − rⁿ⁺¹ + rⁿ⁺¹ − rⁿ⁺²)/(1 − r) = (1 − rⁿ⁺²)/(1 − r) ✓.

> [!question]- 4. Prove 2ⁿ > n for all n ≥ 0.
> Base: 1 > 0. Step: 2ⁿ⁺¹ = 2·2ⁿ > 2n ≥ n + 1 for n ≥ 1; for n = 0, 2 > 1 directly ✓.

> [!question]- 5. What's wrong with proving P(k+1) ⇒ P(k)?
> It goes the wrong direction: it doesn't let you climb from P(0) upwards.

> [!question]- 6. Prove every amount ≥ 12p can be paid with 4p and 5p stamps.
> Strong induction: 12 = 4+4+4, 13 = 4+4+5, 14 = 4+5+5, 15 = 5+5+5. For n ≥ 16, n − 4 ≥ 12 can be paid (IH); add a 4p.

> [!question]- 7. Prove height(t) ≤ leafcount(t) − 1 for every binary tree t.
> ★: 0 ≤ 0 ✓. N(t₁,t₂): height = 1 + max(h₁, h₂) ≤ 1 + max(ℓ₁, ℓ₂) − 1 ≤ ℓ₁ + ℓ₂ − 1 since both ℓᵢ ≥ 1 ✓.
