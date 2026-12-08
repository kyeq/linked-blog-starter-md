---
module: CS117
title: CS117 Cheat Sheet
tags: [CS117, cheat-sheet, revision]
---

# CS117 Cheat Sheet

**Module:** [[CS117 Overview]] · **Exam prep:** [[CS117 Exam Prep]]

## Propositional logic → [[L03 Propositional Logic III]]
| p | q | ¬p | p∧q | p∨q | p⇒q | p⇔q |
|---|---|---|---|---|---|---|
| T | T | F | T | T | T | T |
| T | F | F | F | T | **F** | F |
| F | T | T | F | T | T | F |
| F | F | T | F | F | T | T |
- Precedence: ¬, then ∧, then ∨, then ⇒, then ⇔. ⇒ is right‑associative.
- p ⇒ q ≡ ¬p ∨ q ≡ ¬q ⇒ ¬p (contrapositive). Not the converse q ⇒ p.
- De Morgan: ¬(p ∧ q) ≡ ¬p ∨ ¬q; ¬(p ∨ q) ≡ ¬p ∧ ¬q.
- Tautology: always T. Contradiction: always F. Satisfiable: T somewhere. n variables → 2ⁿ rows.
- Argument valid iff (premises) ⇒ conclusion is a tautology.

## Sets → [[L04 Sets]]
- A ⊆ B: ∀x (x ∈ A ⇒ x ∈ B). A = B iff A ⊆ B and B ⊆ A.
- ∪ (or), ∩ (and), A \ B (in A not B), Ā = U \ A.
- |A ∪ B| = |A| + |B| − |A ∩ B|. |P(A)| = 2^|A|. |A × B| = |A|·|B|.
- ∅ ≠ {∅}. ∈ vs ⊆!

## Functions → [[L05 Functions]], [[L06 Properties of Functions]]
- f : A → B: every input, exactly one output. Range ⊆ codomain.
- (g ∘ f)(x) = g(f(x)), **f first**. Number of functions A → B: |B|^|A|.
- Injective: f(a) = f(a′) ⇒ a = a′ (no repeats). Surjective: ∀b ∃a f(a) = b (no gaps). Bijective = both = has an inverse.
- Finite: injective ⇒ |A| ≤ |B|; surjective ⇒ |A| ≥ |B|.

## Relations → [[L07 Relations]], [[L08 Properties of Relations]]
- R ⊆ A × B. R⁻¹ = flip pairs. S ∘ R = {(a,c) : ∃b (a R b ∧ b S c)}.
- Reflexive ∀x xRx · Irreflexive ∀x ¬xRx · Symmetric xRy ⇒ yRx · Antisymmetric xRy ∧ yRx ⇒ x = y · Transitive xRy ∧ yRz ⇒ xRz
- **Partial order:** R + Anti + Trans. **Total:** also any two comparable. **Equivalence:** R + Sym + Trans ⇔ partition into classes [x].

## Predicate logic → [[L09 Predicate Logic]]
- "All A are B": ∀x (A(x) ⇒ B(x)). "Some A are B": ∃x (A(x) ∧ B(x)).
- ¬∀x P ≡ ∃x ¬P; ¬∃x P ≡ ∀x ¬P.
- ∀x ∃y ≠ ∃y ∀x. "Only A are B": ∀x (B(x) ⇒ A(x)).

## Induction → [[L10 Inductively Defined Sets]], [[L11 Inductive Data and Functions]], [[L12 Inductive Proofs]]
- Inductive definition: basis, inductive clause, extremal (smallest set).
- BNF: `w ::= ε | aw`, `L ::= [] | n : L`, `t ::= ★ | N(t₁,t₂)`.
- Recursive function: base case + case for bigger data using smaller parts.
- Proof: base P(0); step P(k) ⇒ P(k+1). Strong: assume all j < n. Structural: one case per constructor.
- Σi = n(n+1)/2 · Σi² = n(n+1)(2n+1)/6 · Σ(2i−1) = n² · Σi³ = (n(n+1)/2)² · leaves = nodes + 1

## Games → [[L13 Games]]
- W: **some** move to L. L: **every** move to W.
- Take‑k: L = multiples of k+1. Raisins: L = both odd. Nim: L = XOR of piles is 0; move to make XOR 0.
- Strategy stealing ⇒ first player wins Chomp, Hex.

## LTS & bisimulation → [[L14 Labelled Transition Systems]], [[L15 Bisimulation]]
- LTS = (States, Actions, →), → ⊆ S × A × S.
- Process notation: 0, a.P, P + Q, X ≝ ….
- Copy‑cat: Alice moves either token on a; Bob must match on the other with a. Bob wins ⇔ bisimilar.
- Bisimulation colouring: same colour ⇒ same labelled moves into same colours. Partition refinement: start one colour, split until stable.
- ∼₀ ⊇ ∼₁ ⊇ … ⊇ ∼; ∼ = ⋂∼ₙ for image‑finite.
- a.(b.0 + c.0) ≁ a.b.0 + a.c.0 (same traces!).

## Modal logic → [[L16 Modal Logic]]
- ⟨a⟩P: some a‑move to P. [a]P: all a‑moves to P (vacuous if none).
- ⟨a⟩true = can do a. [a]false = can't do a.
- ¬⟨a⟩P = [a]¬P; ¬[a]P = ⟨a⟩¬P. ⟨a⟩ distributes over ∨; [a] over ∧.
- Hennessy–Milner: (image‑finite) E ∼ F ⇔ same HML formulas; ∼ₙ ⇔ same formulas of depth ≤ n.

## Concurrency → [[L17 Concurrency]]
- E ∥ F: shared‑sort actions happen together; others interleave alone. Sort(E∥F) = Sort(E) ∪ Sort(F).
- Dining philosophers deadlock; fix by reversing one philosopher's fork order.
- Safety: nothing bad ever happens. Liveness: something good eventually happens.
