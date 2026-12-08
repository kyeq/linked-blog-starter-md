---
module: CS117
title: CS117 Exam Prep
tags: [CS117, exam-prep, revision]
---

# CS117 Exam Prep

**Module:** [[CS117 Overview]] · **Cheat sheet:** [[CS117 Cheat Sheet]]

The exam is worth **65%** of the module. Questions follow the style of the problem sheets: compute something (truth table, set, composition, W/L table, partition refinement), formalise English, or write a short proof. Below is a mixed paper built from every week, then a revision plan.

## 🧭 Revision plan (2–3 weeks)
| Day | Focus | Do |
|---|---|---|
| 1 | Logic | [[L01 Propositional Logic I]]–[[L03 Propositional Logic III]], W01–W02 practice |
| 2 | Sets & functions | [[L04 Sets]], [[L05 Functions]], [[L06 Properties of Functions]], W03 practice |
| 3 | Relations | [[L07 Relations]], [[L08 Properties of Relations]], W04 practice |
| 4 | Predicate logic | [[L09 Predicate Logic]], W05 practice (formalising is exam gold) |
| 5 | Inductive data | [[L10 Inductively Defined Sets]], [[L11 Inductive Data and Functions]], W06 practice |
| 6 | Induction proofs | [[L12 Inductive Proofs]], W07 practice: write 5 proofs out in full |
| 7 | Games & LTS | [[L13 Games]], [[L14 Labelled Transition Systems]], W08 practice |
| 8 | Bisimulation | [[L15 Bisimulation]], W09 practice: partition refinement by hand |
| 9 | Modal logic & concurrency | [[L16 Modal Logic]], [[L17 Concurrency]], W10 practice |
| 10 | Mock | The mixed paper below, timed, closed book |
Then repeat, spending more time on whatever went worst. Do flashcards (`#flashcards/CS117`) every day.

## 📝 Mixed practice paper
### Section A · Logic
> [!question]- A1. Truth table for (p ⇒ q) ∧ (q ⇒ p) ⇔ (p ⇔ q). Is it a tautology?
> Yes. Both sides are T exactly when p and q have the same value.

> [!question]- A2. Is this valid? "If it rains, the match is off. The match is off. ∴ It rained."
> **Invalid** (affirming the consequent). Row p = F, q = T makes both premises true and the conclusion false.

> [!question]- A3. Formalise: "Every student who attends every lecture passes some module." (S, A(x,l), L, P(x,m), M)
> ∀x (S(x) ∧ ∀l (L(l) ⇒ A(x, l)) ⇒ ∃m (M(m) ∧ P(x, m))).

> [!question]- A4. Negate ∀x ∃y (P(x, y) ⇒ Q(y)) and push ¬ inside.
> ∃x ∀y (P(x, y) ∧ ¬Q(y)).

### Section B · Sets, functions, relations
> [!question]- B1. U = {1..8}, A = {1,2,3,4}, B = {3,4,5,6}. Find A ∩ B̄, (A ∪ B)‾, |P(A ∩ B)|.
> {1,2}; {7,8}; A ∩ B = {3,4}, so 2² = **4**.

> [!question]- B2. f : ℤ → ℤ, f(x) = 3x − 1. Injective? Surjective?
> Injective (3x − 1 = 3y − 1 ⇒ x = y). Not surjective (0 isn't hit: x = 1/3).

> [!question]- B3. R on {1,2,3,4}: (1,1),(2,2),(3,3),(4,4),(1,2),(2,1),(3,4),(4,3). Which properties? What are the classes?
> Reflexive, symmetric, transitive: **equivalence**. Classes {1,2}, {3,4}.

> [!question]- B4. R = {(1,2),(2,3)}, S = {(2,2),(3,1)} on {1,2,3}. Find S ∘ R and R⁻¹.
> S ∘ R: 1→2→2 (1,2); 2→3→1 (2,1). **{(1,2),(2,1)}**. R⁻¹ = {(2,1),(3,2)}.

### Section C · Induction
> [!question]- C1. Smallest X ⊆ ℕ with 0 ∈ X and n ∈ X ⇒ n + 3, n + 5 ∈ X. Describe X.
> {3m + 5n} = {0, 3, 5, 6, 8, 9, 10, 11, …} = {0, 3, 5, 6} ∪ {n ≥ 8}.

> [!question]- C2. Define count(a, w), the number of a's in a word w over {a, b}, recursively.
> count(ε) = 0; count(aw) = 1 + count(w); count(bw) = count(w).

> [!question]- C3. Prove 3ⁿ − 1 is even for all n ≥ 0.
> Base: 3⁰ − 1 = 0. Step: 3ⁿ⁺¹ − 1 = 3(3ⁿ − 1) + 2 = 3·2k + 2 = 2(3k + 1).

> [!question]- C4. Prove by structural induction that leafcount(t) = nodes(t) + 1.
> ★: 1 = 0 + 1. N(t₁,t₂): ℓ₁ + ℓ₂ = (n₁ + 1) + (n₂ + 1) = (n₁ + n₂ + 1) + 1.

### Section D · Games, LTS, bisimulation, modal logic, concurrency
> [!question]- D1. Nim with piles 5, 9, 12. Who wins? First move?
> 0101 ⊕ 1001 ⊕ 1100 = 0000: balanced, so the **second player** wins. There's no winning first move.

> [!question]- D2. Take 1, 2 or 4 coins; last coin wins. Which n are losing?
> L at 0, 3, 6, 9, …: **multiples of 3** (moves of 1, 2, 4 are never ≡ 0 mod 3).

> [!question]- D3. Are X ≝ a.(b.X + c.0) and Y ≝ a.b.Y + a.c.0 bisimilar? Give a distinguishing formula.
> **No.** [a]⟨c⟩true holds for X, not Y (Y's a to b.Y can't do c). Or ⟨a⟩[c]false holds for Y only.

> [!question]- D4. Run partition refinement on: 1 —a→ 2, 1 —a→ 3, 2 —b→ 4, 3 —b→ 4, 3 —c→ 4.
> Start {1,2,3,4}. Split by actions available: {1} (a), {2} (b only), {3} (b, c), {4} (none). All different: **no two states are bisimilar**.

> [!question]- D5. Does a.b.0 + a.0 satisfy [a]⟨b⟩true? ⟨a⟩[b]false?
> No (the a to 0 can't do b). Yes (that same a).

> [!question]- D6. P ≝ a.c.P (Sort {c}), Q ≝ b.c.Q (Sort {c}). How many states does P ∥ Q have, and which action needs both?
> **4** states. **c** needs both (it's in both sorts); a and b interleave.

## ✅ Before the exam
- [ ] I can do a 3‑variable truth table in under 3 minutes.
- [ ] I can formalise "all/some/only/no" sentences in predicate logic without swapping ⇒ and ∧.
- [ ] I can prove injective/surjective and check reflexive/symmetric/transitive.
- [ ] I can write a full induction proof with base case, IH and step.
- [ ] I can fill in a W/L table and use the Nim XOR rule.
- [ ] I can do partition refinement and give a distinguishing HML formula.
- [ ] I can compose processes in parallel with sorts.
