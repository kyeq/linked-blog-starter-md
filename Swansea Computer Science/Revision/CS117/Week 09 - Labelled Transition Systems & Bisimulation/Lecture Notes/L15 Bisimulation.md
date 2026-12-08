---
module: CS117
week: 9
lecture: 15
title: Bisimulation – process notation, copy-cat game, bisimulation colouring, partition refinement, n-game equivalence
sources: [15 Bisimulation (annotated slides), Problem Sheets 14–15 (+ solutions)]
tags: [CS117, CS117/week9, bisimulation, LTS, revision]
---

# L15 · Bisimulation

> [!summary] In one minute
> When do two states of an LTS **behave the same**? Not just "same traces": **a.(b.0 + c.0)** and **a.b.0 + a.c.0** have the same traces but differ, because in the second one the choice is made early. Two states are **bisimilar (E ∼ F)** if the second player (Bob, the "bisimulator") can always copy the first player (Alice, the "attacker") in the **copy‑cat game**. Equivalently, E and F get the same colour in a **bisimulation colouring**: same‑coloured states have the same labelled moves into the same colours. Find the coarsest such colouring by **partition refinement**. **E ∼ₙ F** means Bob survives n rounds; ∼₀ ⊇ ∼₁ ⊇ ∼₂ ⊇ … and for image‑finite systems ∼ = ⋂ ∼ₙ.

**Module:** [[CS117 Overview]] · **Prev:** [[L14 Labelled Transition Systems]] · **Next:** [[L16 Modal Logic]] · **Practice:** [[CS117 W09 Practice - LTS & Bisimulation]]

---

## 1. Process notation
A compact way to write LTSs:
- **0**: the process that does nothing (deadlock).
- **a.P**: do action a, then behave like P (prefix).
- **P + Q**: choice; behave like P or like Q.
- **X ≝ …**: recursive definitions (loops).

> [!example] Vending machines
> - V₁ ≝ 10p.10p.(coffee.collect.V₁ + tea.collect.V₁)
> - V₂ ≝ 10p.(10p.coffee.collect.V₂ + 10p.tea.collect.V₂)
> - V₃ ≝ 10p.10p.coffee.collect.V₃ + 10p.10p.tea.collect.V₃
> All three have the **same traces**, but:
> - After two 10p, V₁ **always** offers coffee; V₂ and V₃ might not.
> - After **one** 10p, V₃ has already lost either coffee or tea; V₂ hasn't.
> So all three are different, and we need a finer equivalence than traces.

## 2. The copy‑cat (bisimulation) game
Put tokens on two states E, F. Each round:
1. **Alice** picks either token and moves it along some arrow labelled a. If neither token can move, **Bob** wins.
2. **Bob** must move the **other** token along an arrow with the **same label a**. If he can't, **Alice** wins.
If the game goes on forever, **Bob** wins.
- **E ∼ F (bisimilar)** iff Bob has a winning strategy.
- Alice may **switch sides** each round. That's what makes it stronger than trace equivalence.

> [!example] a.(b.0 + c.0) vs a.b.0 + a.c.0
> Alice plays a on the right, choosing the branch that only allows b. Bob must play a on the left, reaching b.0 + c.0. Now Alice plays **c on the left**. Bob's token can only do b. **Bob is stuck, Alice wins.** Not bisimilar.

## 3. Bisimulation colourings
> [!tip] Definition
> A colouring of the states is a **bisimulation colouring** if: whenever a state of colour C has an a‑transition to colour C′, **every** state of colour C has an a‑transition to some state of colour C′.
> **E ∼ F** iff E and F have the same colour in some bisimulation colouring.

Why it works: Bob just keeps both tokens on the same colour. Whatever Alice does, the definition gives Bob a matching move into the same colour.

## 4. Partition refinement (the algorithm)
1. Start with **all states one colour**.
2. Find a colour class where some states have an a‑move into colour C′ and others don't. **Split** it.
3. Repeat until nothing splits. The result is the coarsest bisimulation colouring: states are bisimilar **iff** they end up the same colour.
4. Merge each colour into one state to get the **minimised** equivalent LTS.

> [!example] From the slides
> Start all white. Only state 4 has a b‑move to white, so 4 → red. Now 3 and 6 have a‑moves to red and 1, 2, 5 don't, so 3, 6 → blue. Nothing else splits: classes {1, 2, 5}, {3, 6}, {4}.

> [!example] PS15 Q3 (pattern)
> Three states X, Y, Z each can do a or c, and each a leads to a state b.X, b.Y or b.Z that can only do b back. Split 1: states with a b‑move (b.X, b.Y, b.Z) vs the rest. Then it's stable. Minimised LTS: two states, {X, Y, Z} —a→ {b.X, b.Y, b.Z} —b→ back, plus the c‑loop. Six states collapse to two.

## 5. Bounded games: n‑game equivalence
**Gₙ(E, F)**: the copy‑cat game stopped after n rounds; Bob wins if he survives.
- **E ∼ₙ F** iff Bob wins Gₙ(E, F).
- **Inductive definition:**
  - E ∼₀ F always (∼₀ = S × S).
  - E ∼ₙ₊₁ F iff every a‑move E → E′ is matched by some F → F′ with E′ ∼ₙ F′, **and vice versa**.
- Each ∼ₙ and ∼ is an **equivalence relation**.
- **∼₀ ⊇ ∼₁ ⊇ ∼₂ ⊇ … ⊇ ∼**: if Alice wins in n rounds she wins in more; if Bob survives n rounds he survives fewer.
- The inclusions can be **strict** at every level.

> [!example] Vending machines again
> - Vᵢ ∼₂ Vⱼ for all i, j: everyone starts 10p.10p.
> - V₁ ≁₃ V₂, V₃: Alice plays two 10p anywhere, then the drink V₁ offers but Bob's branch doesn't.
> - V₂ ≁₃ V₃: Alice takes V₃'s 10p towards coffee; Bob replies in V₂. Alice takes V₂'s second 10p towards **tea**; Bob must follow in V₃, which only leads to coffee. Alice plays tea. Bob stuck.

> [!example] Clocks
> Cl ≝ tick.Cl (ticks forever). Clₙ ticks exactly n times. Clock = Σᵢ Clᵢ (choose any finite number of ticks), Clock^ω = Clock + Cl.
> Clock ∼ₙ Clock^ω for every n (Bob picks a long enough Clᵢ), but **Clock ≁ Clock^ω**: Alice picks Cl, and every Clᵢ Bob picks runs out.
> So in general **∼ ≠ ⋂ₙ ∼ₙ**.

## 6. The big theorems
- A **winning strategy for Bob in the infinite game** is a relation R such that if E R F then every a‑move from one side is matched by an a‑move from the other into R‑related states. Such R is called a **bisimulation**.
- **∼ is the largest bisimulation** (the union of all of them).
- **For image‑finite processes** (each state has finitely many a‑successors for each a): **∼ = ⋂ₙ ∼ₙ**. In a finite LTS, "n‑game equivalent for every n" = bisimilar.

---

## ⚠️ Common mistakes
- Using **trace equivalence** instead of bisimulation. Same traces is not enough.
- Forgetting Alice can **switch tokens** each round.
- Only checking moves in one direction. Bisimulation is **two‑way**.
- In partition refinement, splitting on "can do a" when you should split on "can do a **into colour C′**".
- Saying ∼ = ⋂ ∼ₙ in general. It needs **image‑finiteness**.

## 🔗 Related
- [[L14 Labelled Transition Systems]]: the systems being compared.
- [[L13 Games]]: the copy‑cat game is a two‑player game.
- [[L08 Properties of Relations]]: ∼ and ∼ₙ are equivalence relations; colourings are partitions.
- [[L16 Modal Logic]]: bisimilar states satisfy the same modal formulas (Hennessy–Milner).

## 🃏 Flashcards
#flashcards/CS117/bisimulation

What does a.P mean in process notation?::Do action a, then behave like P.
What does P + Q mean?::A choice between behaving like P and behaving like Q.
What is 0?::The process that can do nothing.
Rules of the copy‑cat game?::Alice moves either token along an a‑arrow; Bob must move the other token along an a‑arrow. Bob loses if stuck; Bob wins if Alice is stuck or the game is infinite.
When are E and F bisimilar?::When Bob has a winning strategy in the copy‑cat game from (E, F).
Bisimulation colouring?::If a C‑coloured state has an a‑move to colour C′, every C‑coloured state has an a‑move to colour C′.
Partition refinement?::Start with one colour; repeatedly split classes whose members differ in which colours they can reach by which actions; stop when stable.
Are a.(b.0 + c.0) and a.b.0 + a.c.0 bisimilar?::No. Same traces, but in the second the b/c choice is made at the a step.
Inductive definition of ∼ₙ₊₁?::E ∼ₙ₊₁ F iff each a‑move of E is matched by an a‑move of F to ∼ₙ‑related states, and vice versa.
Order of the relations ∼ₙ?::∼₀ ⊇ ∼₁ ⊇ ∼₂ ⊇ … ⊇ ∼.
When does ∼ = ⋂ ∼ₙ?::For image‑finite processes (e.g. any finite LTS).
Why are Clock and Clock^ω not bisimilar?::Alice picks the infinite Cl branch; every finite Clᵢ Bob picks eventually can't tick.
Which vending machines are 2‑game equivalent?::All three (they all start 10p.10p).
What is a bisimulation relation?::A relation R where related states can match each other's a‑moves into R‑related states.

## ✍️ Self‑test
> [!question]- 1. Are a.0 + a.0 and a.0 bisimilar?
> **Yes.** Colour the two a‑successors (both 0) the same; every a‑move is matched.

> [!question]- 2. Are a.b.0 + a.0 and a.b.0 bisimilar?
> **No.** Alice takes the a to 0 on the left. Bob reaches b.0. Alice plays b on Bob's side; the left token (0) can't move. Bob stuck.

> [!question]- 3. X ≝ a.X and Y ≝ a.a.Y. Bisimilar?
> **Yes.** One colour for all states works: every state does a into that colour.

> [!question]- 4. P = a.(b.0 + c.0), Q = a.b.0 + a.c.0. Are they 1‑game equivalent? 2‑game?
> ∼₁ yes (both do a). ∼₂ no (Alice's strategy needs 2 rounds).

> [!question]- 5. Explain why V₂ and V₃ are different in words.
> After inserting one coin into V₃, it has already committed to coffee or to tea. V₂ still offers both until the second coin.

> [!question]- 6. What's the minimised LTS for X ≝ a.Y, Y ≝ a.Z, Z ≝ a.X?
> One state with an a‑loop: all three are bisimilar.
