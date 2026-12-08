---
module: CS117
week: 6
type: practice
sources: [Problem Sheet 10 – Inductively Defined Sets, Problem Sheet 11 – Inductive Functions (+ solutions)]
tags: [CS117, CS117/week6, practice]
---

# W06 Practice · Inductive Sets & Functions

From **Problem Sheets 10 and 11**. For "describe the set" questions: generate, spot the pattern, then justify.
Notes: [[L10 Inductively Defined Sets]] · [[L11 Inductive Data and Functions]]

## Part A · Give an inductive definition
> [!question]- 1. {1, 2, 4, 8, 16, …}
> Smallest X ⊆ ℕ with 1 ∈ X and x ∈ X ⇒ 2x ∈ X.

> [!question]- 2. {1, 3, 9, 27, …}
> 1 ∈ X; x ∈ X ⇒ 3x ∈ X.

> [!question]- 3. {0, 1, 4, 13, 40, …}
> 0 ∈ X; x ∈ X ⇒ 3x + 1 ∈ X.

> [!question]- 4. {2, 3, 4, 6, 9, 13, 19, …}
> 2 ∈ X; x ∈ X ⇒ ⌊3x/2⌋ ∈ X.

> [!question]- 5. {3, 5, 13, 45, 173, …}
> Guess x ↦ ax + b: 3a + b = 5 and 5a + b = 13 give a = 4, b = −7. So 3 ∈ X; x ∈ X ⇒ 4x − 7 ∈ X. (Check: 4·13 − 7 = 45 ✓.)

## Part B · Describe the set
> [!question]- 6. Smallest X with 0 ∈ X and x ∈ X ⇒ x + 4, x + 5 ∈ X.
> {4m + 5n : m, n ∈ ℕ} = **{0, 4, 5, 8, 9, 10} ∪ {n ≥ 12}**. 12–15 are four consecutive members, and +4 fills in the rest. 11 is impossible.

> [!question]- 7. Smallest X with 0 ∈ X and x ∈ X ⇒ x + 3, x + 7 ∈ X.
> {3m + 7n} = **{0, 3, 6, 7, 9} ∪ {n ≥ 12}** (12, 13, 14 consecutive, then +3).

> [!question]- 8. Smallest X with 1 ∈ X and x ∈ X ⇒ x + 3, 2x ∈ X.
> **All n not divisible by 3.** ⊆: 1 isn't a multiple of 3, and neither n + 3 nor 2n is when n isn't. ⊇: 1, 2 ∈ X and +3 reaches every 3k + 1 and 3k + 2.

> [!question]- 9. Smallest X with 4, 7 ∈ X and x, y ∈ X ⇒ x + y ∈ X.
> X is every non‑empty sum of 4s and 7s. Generated: 4, 7, 8, 11, 12, 14, 15, 16, 18, 19, 20, 21, … So X = **{4, 7, 8, 11, 12, 14, 15, 16} ∪ {n ≥ 18}**.

> [!question]- 10. Smallest X with 0 ∈ X, and: if n ∈ X is even then n + 1 ∈ X; if n ∈ X is odd then 2n ∈ X.
> 0 → 1 → 2 → 3 → 6 → 7 → 14 → 15 → 30 → 31 → 62 → 63 …
> X = **{2ᵏ⁺¹ − 2, 2ᵏ⁺¹ − 1 : k ∈ ℕ}**: pairs just below each power of two.

> [!question]- 11. Smallest S ⊆ {0,1}* with 0 ∈ S and w ∈ S ⇒ 1w11 ∈ S.
> 0 → 1011 → 1101111 → … So S = **{1ⁿ 0 1²ⁿ : n ∈ ℕ}**.

> [!question]- 12. Smallest P ⊆ {0,1}* with ε, 0, 1 ∈ P and w ∈ P ⇒ 0w0, 1w1 ∈ P.
> **The palindromes** over {0,1}.

## Part C · Define and evaluate recursive functions
> [!question]- 13. Define sumupto(n) = 0 + 1 + … + n recursively and compute sumupto(4).
> sumupto(0) = 0; sumupto(n+1) = (n+1) + sumupto(n). sumupto(4) = 4 + 3 + 2 + 1 + 0 = **10**.

> [!question]- 14. Define add(m, n) by recursion on the **first** argument. Compute add(4, 3).
> add(0, n) = n; add(m+1, n) = add(m, n) + 1. add(4, 3) = **7**.

> [!question]- 15. Define exp(m, n) = mⁿ. Compute exp(4, 3).
> exp(m, 0) = 1; exp(m, n+1) = m · exp(m, n). **64**.

> [!question]- 16. Define length on words and compute length(babc).
> length(ε) = 0; length(aw) = length(w) + 1. **4**.

> [!question]- 17. Define downfrom(n) = [n, n−1, …, 0] and compute downfrom(4).
> downfrom(0) = [0]; downfrom(n+1) = (n+1) : downfrom(n). **[4, 3, 2, 1, 0]**.

> [!question]- 18. Define ++ and compute [1, 2] ++ [3, 5, 7].
> [] ++ ys = ys; (x : xs) ++ ys = x : (xs ++ ys). **[1, 2, 3, 5, 7]**.

> [!question]- 19. Define upto(n) = [0, …, n] and listmax.
> upto(0) = [0]; upto(n+1) = upto(n) ++ [n+1].
> listmax([x]) = x; listmax(x : xs) = max(x, listmax(xs)) for non‑empty xs.

> [!question]- 20. Polynomials as coefficient lists (lowest first). Define eval and compute eval([4, 0, −1, 2], 3).
> eval([], x) = 0; eval(a : as, x) = a + x · eval(as, x).
> [4, 0, −1, 2] is 2x³ − x² + 4. At x = 3: 54 − 9 + 4 = **49**.

> [!question]- 21. Define fv (free variables) on predicate formulas and compute fv(∀z (P(x, z) ∨ ∃x Q(w, x, z))).
> fv(P(x₁..xₙ)) = {x₁..xₙ}; fv(¬p) = fv(p); fv(p □ q) = fv(p) ∪ fv(q); fv(Qx p) = fv(p) \ {x}.
> Result: **{x, w}**.

> [!question]- 22. Define nf (negation normal form) on propositional formulas and compute nf(¬(P ⇒ (Q ∨ ¬R))).
> nf(¬¬p) = nf(p); nf(¬(p ∧ q)) = nf(¬p) ∨ nf(¬q); nf(¬(p ∨ q)) = nf(¬p) ∧ nf(¬q); nf(¬(p ⇒ q)) = nf(p) ∧ nf(¬q); atoms and their negations stay put; other connectives go inside.
> nf(¬(P ⇒ (Q ∨ ¬R))) = P ∧ nf(¬(Q ∨ ¬R)) = **P ∧ (¬Q ∧ R)**.

> [!question]- 23. Extend nf to quantifiers and compute nf(¬∀x (P(x) ⇒ Q(x))).
> nf(¬∀x p) = ∃x nf(¬p); nf(¬∃x p) = ∀x nf(¬p). Result: **∃x (P(x) ∧ ¬Q(x))**.

> [!question]- 24. Define height and leafcount for trees; compute both for N(N(★, N(★, ★)), N(★, ★)).
> height(★) = 0, height(N(t₁,t₂)) = 1 + max(…); leafcount(★) = 1, leafcount(N(t₁,t₂)) = sum. Height **3**, leaves **5**.

> [!question]- 25. A dictionary is a labelled tree `t ::= ★ | N(x, t, t)` with smaller labels on the left. Define listout so it returns the labels in order, and apply it to N(Felix, N(Amanda, ★, ★), N(Oskar, N(Joel, ★, ★), ★)).
> listout(★) = []; listout(N(x, t₁, t₂)) = listout(t₁) ++ (x : listout(t₂)).
> Result: **[Amanda, Felix, Joel, Oskar]**. (This is in‑order traversal of a binary search tree.)
