---
module: CS117
week: 10
lecture: 16
title: Modal Logic (HML) – ⟨a⟩ and [a], semantics, negation, modal depth, Hennessy–Milner theorem
sources: [Modal Logic slides (Canvas), Problem Sheet 16 – Modal Logic]
tags: [CS117, CS117/week10, modal-logic, HML, revision]
---

# L16 · Modal Logic (Hennessy–Milner Logic)

> [!summary] In one minute
> HML describes what a process **may** and **must** do. **⟨a⟩P** ("diamond a P"): **some** a‑move leads to a state satisfying P. **[a]P** ("box a P"): **every** a‑move leads to a state satisfying P (true vacuously if there are no a‑moves). Grammar: `P ::= true | false | P ∨ Q | P ∧ Q | ¬P | ⟨a⟩P | [a]P`. Useful idioms: **⟨a⟩true** = "can do a", **[a]false** = "can't do a". Negation swaps them: ¬⟨a⟩P = [a]¬P and ¬[a]P = ⟨a⟩¬P. **Modal depth** counts nested modalities. **Hennessy–Milner theorem:** for image‑finite processes, two states are **bisimilar iff they satisfy the same HML formulas** (and ∼ₙ iff they agree on formulas of depth ≤ n). So if two states aren't bisimilar there's a **distinguishing formula**.

**Module:** [[CS117 Overview]] · **Prev:** [[L15 Bisimulation]] · **Next:** [[L17 Concurrency]] · **Practice:** [[CS117 W10 Practice - Modal Logic & Concurrency]]

---

## 1. May and must
From the vending machines ([[L15 Bisimulation]]):
- V₂ and V₃ (not V₁): "we **may** do 10p and reach a state where we **may** do 10p and reach a state where we **cannot** do coffee": **⟨10p⟩⟨10p⟩¬⟨coffee⟩true**.
- V₁ (not V₂, V₃), the exact negation: "however we do 10p, we **must** reach a state where however we do 10p we **must** reach a state where we **may** do coffee": **[10p][10p]⟨coffee⟩true**.
- The trailing **true** just makes the formula grammatical.

## 2. Syntax and semantics
`P, Q ::= true | false | P ∨ Q | P ∧ Q | ¬P | ⟨a⟩P | [a]P`  (a ∈ Actions)

| Formula | E ⊨ … iff |
|---|---|
| true | always |
| false | never |
| P ∨ Q / P ∧ Q / ¬P | as in propositional logic |
| **⟨a⟩P** | **there exists** E —a→ E′ with E′ ⊨ P |
| **[a]P** | **for all** E —a→ E′, E′ ⊨ P |

> [!tip] ⟨a⟩ is ∃, [a] is ∀
> ⟨a⟩ is an existential over a‑successors, [a] is a universal over a‑successors ([[L09 Predicate Logic]]).
> - **⟨a⟩true**: E can do a.
> - **[a]false**: E **cannot** do a (no a‑successor can satisfy false, so there must be none).
> - **⟨a⟩false**: never true. **[a]true**: always true.

> [!example] Vending machines
> - V₁ ⊨ [10p][10p]⟨tea⟩true
> - V₂ ⊨ [10p](⟨10p⟩⟨tea⟩true ∧ ⟨10p⟩[tea]false)
> - V₃ ⊨ ⟨10p⟩[10p][tea]false

> [!example] E ≝ a.a.0 vs F ≝ a.a.0 + a.0
> - F ⊨ ⟨a⟩¬⟨a⟩true ("may do a and then be unable to do a"); E doesn't.
> - E ⊨ [a]⟨a⟩true ("whatever a we do, another a is possible"); F doesn't.

## 3. Negation is definable
Push ¬ inwards until it disappears:
| ¬true = false | ¬false = true |
|---|---|
| ¬(P ∧ Q) = ¬P ∨ ¬Q | ¬(P ∨ Q) = ¬P ∧ ¬Q |
| **¬⟨a⟩P = [a]¬P** | **¬[a]P = ⟨a⟩¬P** |

> [!example] Negate [a](⟨b⟩true ∧ ⟨c⟩true)
> = ⟨a⟩¬(⟨b⟩true ∧ ⟨c⟩true) = **⟨a⟩([b]false ∨ [c]false)**.
> English: "every a leads somewhere that can do both b and c" becomes "some a leads somewhere that can't do b or can't do c".

## 4. Modal depth and the Hennessy–Milner theorem
- **md(true) = md(false) = 0**; md(P ∧ Q) = md(P ∨ Q) = max(md P, md Q); **md(⟨a⟩P) = md([a]P) = 1 + md(P)**.
- HMLₙ = formulas of depth ≤ n.
- E ≃ₙ F iff E, F satisfy the same HMLₙ formulas; E ≃ F iff they satisfy the same HML formulas.
- **Theorem (image‑finite processes):** **E ∼ₙ F ⇔ E ≃ₙ F**, and **E ∼ F ⇔ E ≃ F**.

> [!tip] Game ↔ formula
> Each round of the copy‑cat game corresponds to one modality. If Alice wins in n rounds, there's a distinguishing formula of depth n, and vice versa. Alice moving on the **left** gives a ⟨a⟩; switching to the **right** shows up as a [a] (or a negation).

## 5. Verification tools
If E is a **specification** and F an **implementation**:
- E ∼ F: happy.
- E ≁ F: the tool should explain why. Either (1) **play the game** with the user, always winning as Alice, or (2) give a **distinguishing formula** P with E ⊨ P and F ⊭ P. E.g. V₁ ≁ V₂ because of **[10p][10p]⟨tea⟩true**.

## 6. Characteristic formulas
P_E is **characteristic** for E if F ⊨ P_E ⇔ F ∼ E.
- P₀ = [−]false (can't do anything; "−" means any action).
- P_{a.0} = ⟨a⟩true ∧ [a]P₀ ∧ [−a]false (can do a, every a leads to 0, can't do anything else).
- P_{b.0+c.0} = ⟨b⟩true ∧ ⟨c⟩true ∧ [−]P₀ ∧ [−b,c]false.
- P_{a.(b.0+c.0)} = ⟨a⟩true ∧ [a]P_{b.0+c.0} ∧ [−a]false.

---

## ⚠️ Common mistakes
- Thinking [a]P implies the process can do a. **[a]P is vacuously true** if there are no a‑moves.
- Confusing ⟨a⟩false (never true) with [a]false (can't do a).
- Negating ⟨a⟩ to ⟨a⟩¬. The modality **flips**: ¬⟨a⟩P = [a]¬P.
- Distributing wrongly: ⟨a⟩ distributes over ∨, [a] over ∧, **not** the other way round.
- Forgetting the theorem needs **image‑finiteness**.

## 🔗 Related
- [[L15 Bisimulation]]: Hennessy–Milner links formulas to the copy‑cat game.
- [[L09 Predicate Logic]]: ⟨a⟩ ~ ∃, [a] ~ ∀, and the negation rules mirror quantifier negation.
- [[L14 Labelled Transition Systems]]: the models HML talks about.
- [[L17 Concurrency]]: specifying properties of parallel systems.

## 🃏 Flashcards
#flashcards/CS117/modal-logic

E ⊨ ⟨a⟩P iff?::Some a‑transition from E leads to a state satisfying P.
E ⊨ [a]P iff?::Every a‑transition from E leads to a state satisfying P (vacuously true if none).
What does ⟨a⟩true say?::The process can do an a.
What does [a]false say?::The process cannot do an a.
Which states satisfy ⟨a⟩false?::None.
Which states satisfy [a]true?::All.
¬⟨a⟩P = ?::[a]¬P.
¬[a]P = ?::⟨a⟩¬P.
Modal depth of ⟨a⟩[b]⟨c⟩true?::3.
Hennessy–Milner theorem?::For image‑finite processes, E ∼ F iff E and F satisfy the same HML formulas (and ∼ₙ iff same formulas of depth ≤ n).
Distinguishing formula for V₁ vs V₂?::[10p][10p]⟨tea⟩true (true of V₁, false of V₂).
Does ⟨a⟩ distribute over ∧?::No. ⟨a⟩(P ∧ Q) ⇒ ⟨a⟩P ∧ ⟨a⟩Q only one way. It distributes over ∨.
Does [a] distribute over ∨?::No. It distributes over ∧.
Formula true of Clₙ (ticks exactly n times) only?::⟨tick⟩ⁿ[tick]false.
What is a characteristic formula?::A formula P_E such that F ⊨ P_E iff F ∼ E.

## ✍️ Self‑test
> [!question]- 1. Does 0 satisfy [a]false? ⟨a⟩true? [a]⟨b⟩true?
> Yes; no; **yes** (vacuously: no a‑moves).

> [!question]- 2. Give a formula true of a.(b.0 + c.0) but false of a.b.0 + a.c.0.
> **[a]⟨c⟩true** (or [a](⟨b⟩true ∧ ⟨c⟩true)). On the right, the a to b.0 can't do c.

> [!question]- 3. Give a formula true of a.b.0 + a.c.0 but not of a.(b.0 + c.0).
> **⟨a⟩[c]false** (some a leads to a state that can't do c).

> [!question]- 4. Negate ⟨a⟩[b](⟨c⟩true ∨ [a]false) without ¬.
> [a]⟨b⟩([c]false ∧ ⟨a⟩true).

> [!question]- 5. Is ⟨a⟩(P ∨ Q) the same as ⟨a⟩P ∨ ⟨a⟩Q?
> **Yes.** An a‑successor satisfying P or Q exists iff one satisfying P exists or one satisfying Q exists.

> [!question]- 6. Is [a](P ∨ Q) the same as [a]P ∨ [a]Q?
> **No.** a.p + a.q (one successor satisfying only P, one only Q) satisfies the left, not the right.

> [!question]- 7. If Alice wins the copy‑cat game from (E, F) in 2 rounds, what depth must a distinguishing formula have?
> Depth **2** suffices (and none of depth 1 exists if Bob survives 1 round).
