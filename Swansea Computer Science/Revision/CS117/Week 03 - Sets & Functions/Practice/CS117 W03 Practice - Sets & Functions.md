---
module: CS117
week: 3
type: practice
sources: [Problem Sheet 4 – Sets, Problem Sheet 5 – Functions (+ solutions on Canvas)]
tags: [CS117, CS117/week3, practice]
---

# W03 Practice · Sets & Functions

Based on **Problem Sheets 4 and 5**. Work on paper, draw the Venn diagrams, then open the answer.
Notes: [[L04 Sets]] · [[L05 Functions]]

## Part A · Sets

> [!question]- 1. Write explicitly: (a) {x ∈ ℤ : x² < 10} (b) {n ∈ ℕ : n divides 12} (c) {x : x is a vowel in "set theory"}
> (a) {−3, −2, −1, 0, 1, 2, 3} (b) {1, 2, 3, 4, 6, 12} (c) {e, o} (y counts as a consonant here).

> [!question]- 2. True or false: (a) ∅ ⊆ {1} (b) ∅ ∈ {1} (c) {1} ∈ {{1}, 2} (d) {1} ⊆ {{1}, 2} (e) {∅} ⊆ {∅, {∅}}
> (a) **T**, ∅ is a subset of everything. (b) **F**. (c) **T**. (d) **F**, 1 is not an element of {{1}, 2}. (e) **T**, ∅ is an element of the right‑hand set.

> [!question]- 3. Explain Russell's paradox in your own words.
> Let R = {x : x ∉ x}. If R ∈ R then R must satisfy "x ∉ x", so R ∉ R. If R ∉ R then R satisfies the condition, so R ∈ R. Both cases contradict, so "the set of all sets that don't contain themselves" can't exist. Not every property defines a set.

> [!question]- 4. U = {1..10}, A = {1,3,5,7,9}, B = {3,4,5}, C = {5,6,7,8,9}. Compute A ∩ B, (A ∩ B) ∪ C, A ∩ (B ∪ C), (A ∪ B) \ C, (A ∪ B) ∩ C, Ā ∩ B̄.
> {3,5}; {3,5,6,7,8,9}; {3,5,7,9}; {1,3,4}; {5,7,9}; Ā ∩ B̄ = (A ∪ B)‾ = {2,6,8,10}.

> [!question]- 5. List P(Friends) for Friends = {Dan, Eve, Mia, Tom}. How many subsets have exactly 2 people?
> 2⁴ = **16** subsets: ∅; 4 singletons; 6 pairs (DE, DM, DT, EM, ET, MT); 4 triples; the whole set. **6** pairs.

> [!question]- 6. Write out P({a}), P(P({a})) and give |P(P(P({a})))|.
> P({a}) = {∅, {a}}. P(P({a})) = {∅, {∅}, {{a}}, {∅,{a}}}. Then |P(P(P({a})))| = 2⁴ = **16**.

> [!question]- 7. Why can't we just define ℚ as the set of pairs (m, n) with n ≠ 0?
> Different pairs name the same number: (1,2), (2,4), (−3,−6) are all ½. We need to identify pairs with m·n′ = m′·n, which is an **equivalence relation** ([[L08 Properties of Relations]]).

> [!question]- 8. Kuratowski: (a, b) is defined as {{a}, {a, b}}. Show (a, b) = (c, d) implies a = c and b = d.
> Case a = b: (a,a) = {{a}}, one element, so {{c},{c,d}} has one element, so c = d = a. Case a ≠ b: the only singleton in {{a},{a,b}} is {a}, so {a} = {c}, a = c. Then {a,b} = {c,d} = {a,d} with b ≠ a, so b = d. The point: this set encoding *remembers order*, unlike {a, b}.

> [!question]- 9. Venn: "All babies are illogical. Nobody is despised who can manage a crocodile. Illogical persons are despised." What follows?
> Babies ⊆ Illogical ⊆ Despised, and Despised ∩ CrocManagers = ∅. So **no baby can manage a crocodile**.

> [!question]- 10. Valid? "All oceans are full of water. No ponds are oceans. ∴ No ponds are full of water."
> **Invalid.** Draw Oceans inside Water, Ponds disjoint from Oceans but overlapping Water. Premises true, conclusion false.

> [!question]- 11. Pet survey: 60 people. 25 have cats, 26 dogs, 26 other pets. 9 cats & other, 11 cats & dogs, 8 dogs & other, 3 all three. How many have (a) no pets (b) only cats (c) exactly two kinds?
> |C ∪ D ∪ O| = 25 + 26 + 26 − 9 − 11 − 8 + 3 = **52**, so (a) **8** have no pets.
> (b) Only cats = 25 − 9 − 11 + 3 = **8**. (Only dogs 10, only other 12.)
> (c) Exactly two = (11−3) + (9−3) + (8−3) = **19**.
> Check: 8 + 10 + 12 + 19 + 3 = 52 ✓.

> [!question]- 12. Country game: Felix lists 29 countries; 23 are also on Oskar's list, and 12 of those are on Amanda's too. Amanda lists 22: 7 aren't on Felix's list and 9 aren't on Oskar's. Countries on more than one list are crossed out, leaving 13. How long was Oskar's list?
> Fill the Venn diagram from the middle out:
> - F∩O∩A = 12; F∩O only = 23 − 12 = **11**.
> - A∩F = 22 − 7 = 15, so F∩A only = **3**. A∩O = 22 − 9 = 13, so O∩A only = **1**.
> - A only = 22 − 12 − 3 − 1 = **6**; F only = 29 − 11 − 12 − 3 = **3**.
> - Uncrossed = F only + A only + O only = 3 + 6 + O only = 13, so O only = **4**.
> - Oskar's list = 11 + 12 + 1 + 4 = **28**.
> (Reworked from the sheet's data. Compare with the official solution on Canvas if the wording differs.)

> [!question]- 13. Prove A ∩ (B ∪ C) = (A ∩ B) ∪ (A ∩ C) by element‑chasing.
> x ∈ A ∩ (B ∪ C) ⇔ x ∈ A ∧ (x ∈ B ∨ x ∈ C) ⇔ (x ∈ A ∧ x ∈ B) ∨ (x ∈ A ∧ x ∈ C) ⇔ x ∈ (A ∩ B) ∪ (A ∩ C). The middle step is distributivity of ∧ over ∨.

## Part B · Functions

> [!question]- 14. Give domain, codomain and range: (a) p : ℕ → ℕ, p(n) = the n‑th prime (b) h : ℕ → ℕ, h(n) = ⌊n/2⌋ (c) d : ℕ → ℕ, d(n) = largest digit of n (d) s : ℤ² → ℕ, s(m, n) = |m|
> (a) dom = cod = ℕ, range = **the primes**. (b) dom = cod = ℕ, range = **ℕ** (2n ↦ n). (c) dom = cod = ℕ, range = **{0, …, 9}** (every number has a digit, max digit 9). (d) dom ℤ², cod ℕ, range **ℕ** ((n, 0) ↦ n).
> (Same ideas as PS5 Q1 to 2; exact functions may differ from the sheet.)

> [!question]- 15. g : ℕ → 𝒫(ℕ), g(n) = set of prime divisors of n. What is the range?
> All **finite sets of primes**: every number has finitely many prime divisors, and any finite set of primes is the prime‑divisor set of their product. (The empty set comes from n = 1.)

> [!question]- 16. On Humans, are these functions Humans → Humans: Mother, Parent, Child, FirstBornChild?
> **None of them** (strictly).
> - Parent: people have two parents, so it's not single‑valued.
> - Child: some have none, some have several.
> - FirstBornChild: not everyone has a child.
> - Mother: in a finite population where nobody is their own maternal ancestor, following mothers back forever would need infinitely many people. So someone has no human mother. (PS5's neat argument.)

> [!question]- 17. A = {1,2}, B = {a,b,c}. How many functions A → B? B → A?
> |B|^|A| = 3² = **9**. |A|^|B| = 2³ = **8**.

> [!question]- 18. f : A → B, f(x) = x + 3 and g : B → C, g(x) = 4x with A = {0,1}, B = {1,2,3,4}, C = ℕ, and h : C → A, h(n) = n mod 2. Which compositions are defined? Give their graphs.
> Defined: **g ∘ f : A → C** = {(0,12), (1,16)}; **h ∘ g : B → A** = {(1,0),(2,0),(3,0),(4,0)} (4x is always even); **f ∘ h : C → B** = {(2n, 3)} ∪ {(2n+1, 4)}.
> Others (e.g. f ∘ g) don't type‑check: the codomain of the first doesn't match the domain of the second.

> [!question]- 19. f(n) = 2n + 4, g(n) = 3n + 1. Find f ∘ g and g ∘ f.
> f ∘ g = **6n + 6**; g ∘ f = **6n + 13**. Different, so composition isn't commutative.

> [!question]- 20. f(x) = x² + 1, g(x) = x − 2. Find f ∘ g and g ∘ f.
> f ∘ g = (x − 2)² + 1 = **x² − 4x + 5**; g ∘ f = **x² − 1**.

> [!question]- 21. f(x) = ax + b, g(x) = cx + d on ℝ, with f ∘ g = id. Find c and d in terms of a and b.
> a(cx + d) + b = acx + ad + b = x for all x. a ≠ 0 (else f is constant). x = 0 gives ad + b = 0 so **d = −b/a**; x = 1 then gives ac = 1 so **c = 1/a**.

> [!question]- 22. Draw all 4 functions {1,2} → {1,2} and say which have an inverse.
> id and swap have inverses (themselves). The two constant functions don't: they're neither injective nor surjective.
