---
module: CS117
week: 4
type: practice
sources: [Problem Sheets 6–8 (properties of functions, relations) + lecture exercises; official solutions on Canvas]
tags: [CS117, CS117/week4, practice]
---

# W04 Practice · Properties of Functions & Relations

Based on Problem Sheets 6–8 and the slide exercises. Where a sheet question used a diagram, it's rewritten here as a list of pairs.
Notes: [[L06 Properties of Functions]] · [[L07 Relations]] · [[L08 Properties of Relations]]

## Part A · Injective, surjective, bijective

> [!question]- 1. For each f : {0,1,2} → {1,3,5}, say injective / surjective / bijective: (a) 2x + 1 (b) 3x² − 5x + 3 (c) 2x² − 4x + 3
> (a) 0↦1, 1↦3, 2↦5: **bijective**.
> (b) 0↦3, 1↦1, 2↦5: **bijective** (all different, all hit).
> (c) 0↦3, 1↦1, 2↦3: **neither** (0 and 2 collide; 5 never hit).

> [!question]- 2. Which of these define functions {0,2,4,6} → {1,3,5,7}, and which are bijections? (a) {(0,1),(2,3),(4,5),(6,7)} (b) {(0,1),(2,1),(4,3),(6,5)} (c) {(0,3),(2,5),(4,7)} (d) {(0,1),(0,3),(2,5),(4,7),(6,7)}
> (a) function, **bijection**. (b) function, neither injective (0,2) nor surjective (7). (c) **not a function** (6 has no value). (d) **not a function** (0 has two values).

> [!question]- 3. On ℕ → ℕ: is x³ injective? surjective? And ⌊x/2⌋?
> x³: **injective**, not surjective (2 isn't a cube). ⌊x/2⌋: not injective (0,1 ↦ 0), **surjective** (n = ⌊2n/2⌋).

> [!question]- 4. Which of these ℕ × ℕ → ℤ maps are surjective? (a) m + n (b) m − n (c) m² + n² (d) m² − n²
> (a) ❌ never negative. (b) ✅ k ≥ 0 is (k, 0), k < 0 is (0, −k). (c) ❌ never negative (and 3 isn't a sum of two squares). (d) ❌ m² − n² = (m − n)(m + n), and the two factors have the same parity, so the result is odd or a multiple of 4. **2 is never hit.**

> [!question]- 5. Find a bijection from [0, 1] to (0, 1).
> "Hilbert hotel" trick: pick the sequence ½, ⅓, ¼, …. Map 0 ↦ ½, 1 ↦ ⅓, and 1/n ↦ 1/(n + 2) for n ≥ 2. Every other x maps to itself. The two endpoints are absorbed by shifting the sequence along by two places.

> [!question]- 6. Prove: if f : A → B and g : B → C are surjective, so is g ∘ f.
> Take c ∈ C. g surjective ⇒ ∃b with g(b) = c. f surjective ⇒ ∃a with f(a) = b. Then (g ∘ f)(a) = c. ∎

> [!question]- 7. Show f : ℝ → ℝ, f(x) = 5x − 7 is a bijection and find f⁻¹.
> Injective: 5x − 7 = 5y − 7 ⇒ x = y. Surjective: for y, take x = (y + 7)/5. So f⁻¹(y) = **(y + 7)/5**.

> [!question]- 8. 400 students. Show at least two share a birthday.
> There are at most 366 birthdays. A function Students → Birthdays with 400 > 366 can't be injective (pigeonhole).

## Part B · Relations

> [!question]- 9. On {a, b}: R = {(a,b), (b,b)}, S = {(a,a), (b,a)}. Compute R⁻¹, R ∪ S, R ∩ S, R \ S, S ∘ R, R ∘ S.
> R⁻¹ = {(b,a), (b,b)}. R ∪ S = all four pairs. R ∩ S = ∅. R \ S = R.
> S ∘ R (R then S): a→b→a gives (a,a); b→b→a gives (b,a). **{(a,a), (b,a)}**.
> R ∘ S (S then R): a→a→b gives (a,b); b→a→b gives (b,b). **{(a,b), (b,b)}**.

> [!question]- 10. On {1,2,3}: R = {(1,2), (2,3), (3,3)}, S = {(2,1), (3,2)}. Find R⁻¹, R ∩ S⁻¹, S ∘ R.
> R⁻¹ = {(2,1), (3,2), (3,3)}. S⁻¹ = {(1,2), (2,3)}, so R ∩ S⁻¹ = **{(1,2), (2,3)}**.
> S ∘ R: 1→2→1 (1,1); 2→3→2 (2,2); 3→3→2 (3,2). **{(1,1), (2,2), (3,2)}**.

> [!question]- 11. With LT, EQ, LE the usual <, =, ≤ on ℕ, simplify LT ∪ EQ, LE ∩ EQ, LE \ LT, LT ∩ LT⁻¹, LE ∩ LE⁻¹.
> LE; EQ; EQ; **∅** (never x < y and y < x); **EQ** (x ≤ y ≤ x ⇒ x = y).

> [!question]- 12. Takes ⊆ Students × Courses and HeldIn ⊆ Courses × Rooms. What is HeldIn ∘ Takes? Its inverse?
> HeldIn ∘ Takes ⊆ Students × Rooms: (s, r) when s takes **some** course held in room r, i.e. "s has a class in r". The inverse relates a room to the students who have a class there.

> [!question]- 13. Family relations: express Grandparent, Grandchild and Aunt/Uncle using Parent, Child and Sibling.
> Grandparent = Parent ∘ Parent. Grandchild = Grandparent⁻¹ = Child ∘ Child. AuntOrUncle = Parent ∘ Sibling (x sibling of y, y parent of z ⇒ x is aunt/uncle of z).

## Part C · Properties, orders, equivalences

> [!question]- 14. For each relation on ℤ, mark R, Irr, Sym, Anti, Trans: (a) x ≤ y (b) x ≠ y (c) |x| = |y| (d) x = y + 1
> (a) R, Anti, Trans. (b) Irr, Sym (not transitive: 1≠2, 2≠1, but 1=1). (c) R, Sym, Trans: an **equivalence**, classes {n, −n}. (d) Irr, Anti (vacuously), not symmetric, not transitive.

> [!question]- 15. Partial order? Total? (a) I = {(n,n)} on ℕ (b) U = ℕ × ℕ (c) parity on ℕ (d) ⊆ on P({1,2})
> (a) partial, not total. (b) not partial (not antisymmetric). (c) not partial (0 and 2). (d) partial, not total ({1}, {2} incomparable).

> [!question]- 16. Equivalence? (a) I (b) U (c) parity (d) "same number of digits" on ℕ
> All four **yes**. Classes: (a) singletons, (b) one class ℕ, (c) evens/odds, (d) {0..9}, {10..99}, {100..999}, …

> [!question]- 17. Which are partitions of {a,b,c,d}? (1) {a},{b,c},{d} (2) {a,c},{b,d} (3) {a,c},{b} (4) {a,b,c,d} (5) {a,c},{b},{c,d} (6) {a},{b},{c},{d}
> 1, 2, 4, 6. Not 3 (misses d) or 5 (c in two blocks).

> [!question]- 18. List all partitions of {1,2,3}.
> {123}, {12}{3}, {13}{2}, {23}{1}, {1}{2}{3}: **5**.

> [!question]- 19. Is is‑an‑ancestor‑of reflexive, symmetric, irreflexive, antisymmetric, transitive?
> Irreflexive, antisymmetric (vacuously), transitive. Not reflexive, not symmetric.

> [!question]- 20. Prove "m ≡ n (mod 3)" is an equivalence on ℤ.
> Reflexive: 3 | 0. Symmetric: 3 | m − n ⇒ 3 | n − m. Transitive: 3 | m − n and 3 | n − k ⇒ 3 | m − k (add them).
