---
module: CS117
week: 9
type: practice
sources: [Problem Sheet 14 – LTS modelling, Problem Sheet 15 – Bisimulation (+ solutions)]
tags: [CS117, CS117/week9, practice]
---

# W09 Practice · LTS Modelling & Bisimulation

From **Problem Sheets 14 and 15**. Diagrams in the sheets are described in words here; redraw them as you go.
Notes: [[L14 Labelled Transition Systems]] · [[L15 Bisimulation]]

## Part A · Modelling with LTSs (PS14)
> [!question]- 1. Frogs: three green frogs on the left, three brown on the right, one empty pad between (g g g _ b b b). Frogs move forward into the empty pad, possibly jumping over one frog of the other colour. Swap them.
> States ∈ {g, b, _}⁷; actions g (move a green frog) and b. One solution (15 moves):
> **g b b g g g b b b g g g b b g**.
> Strategy: never create a block like g g b b with no gap, which locks up.

> [!question]- 2. Königsberg bridges: four land masses A–D, seven bridges. Is there a walk crossing every bridge exactly once?
> **No.** Any land mass that isn't the start or end must have an **even** number of bridges (each visit uses one in, one out). All four have an odd number, but at most two can be odd. (Euler.)

> [!question]- 3. Alice, Bob, Carol, Dave cross a river by boat. Only Alice can share the boat (Alice + Bob, Alice + Carol), Dave must go alone, and Bob can't row. Find a crossing.
> Actions {a, c, d, ab, ac}. Solution: **ac, a, d, c, ab, a, ac**.
> Left bank after each step: {B,D} → {A,B,D} → {A,B} → {A,B,C} → {C} → {A,C} → ∅.

> [!question]- 4. Queen (heavy), daughter, son, rock in a tower; a pulley with two buckets lets a heavier load go down while a lighter one comes up (with limits on the weight difference). Get the three people down.
> State: who is up / who is down. Actions like (s | r) = son goes down, rock comes up. One solution:
> **(s|r), (d|s), (r|·), (s|r), (r|·), (q|d,r), (r|·), (d|s), (s|r)**.
> Modelling choices (e.g. you may throw the rock out of the window) are part of the answer. State them.

> [!question]- 5. Four beer mats on a spinning tray, blindfolded; you flip some, then the tray spins. Win when all face the same way. Reduce the state space and give a guaranteed strategy.
> Up to flipping all mats and rotations there are 4 states: **W**, **3‑1**, **2‑2‑D** (diagonal), **2‑2‑H** (adjacent), and 3 actions: flip **1**, flip **2‑d** (diagonal pair), flip **2‑h** (adjacent pair).
> Guaranteed sequence: **2‑d, 2‑h, 2‑d, 1, 2‑d, 2‑h, 2‑d** (you learn when you win; stop early).

> [!question]- 6. Extend the lamp LTS so the bulb can blow and be replaced, remembering whether the switch is on or off.
> Add states BlownOn and BlownOff: On —blow→ BlownOn, BlownOn —pull→ BlownOff, BlownOff —pull→ BlownOn, BlownOn —replace→ On, BlownOff —replace→ Off.

> [!question]- 7. GCD by subtraction: `while x ≥ y: x := x − y; return x` (this computes x mod y). Trace (72, 30) and describe the LTS.
> (72,30) —x:=x−y→ (42,30) → (12,30) —return x→ done (returns 12).
> States: pairs (x, y) with y ≥ 1, plus a final state. Transitions (x, y) —x:=x−y→ (x−y, y) if x ≥ y, and (x, y) —return x→ final if x < y.

> [!question]- 8. Write process definitions for: a clock that ticks forever; Clₙ that ticks n times; Cl⋆ that can tick forever or stop.
> Cl ≝ tick.Cl; Cl₀ ≝ 0, Clₙ ≝ tick.Clₙ₋₁; Cl⋆ ≝ tick.Cl⋆ + Cl₀.

> [!question]- 9. Two models of tossing a coin: F₁ ≝ toss.heads.F₁ + toss.tails.F₁ and F₂ ≝ toss.(heads.F₂ + tails.F₂). Difference? Which is more realistic?
> In F₁ the outcome is decided **at the toss**; in F₂ it's decided **after** (a choice of heads/tails is still open). They're not bisimilar. F₁ matches physics better: after the toss, the coin is already heads or tails.

> [!question]- 10. Design an LTS over {a, c, g, t} that beeps after reading ACACG.
> States S₀…S₅ = longest matched prefix (ε, A, AC, ACA, ACAC, beep). Key transitions: S₀ —a→ S₁; S₁ —a→ S₁, —c→ S₂; S₂ —a→ S₃; S₃ —a→ S₁, —c→ S₄; **S₄ —a→ S₃** (ACACA ends in ACA, don't reset to S₀!), S₄ —g→ S₅; S₅ —beep→ 0. Everything else goes to S₀.

## Part B · Bisimulation (PS15)
> [!question]- 11. X ≝ a.X + a.0 and Y ≝ a.Y. Bisimilar? Describe the difference.
> **No.** From X Alice can take the a to 0; Bob's a from Y leads back to Y. Alice then plays a on Bob's side; the 0 token is stuck. In words: after an a, X might not be able to do any more a's, but Y always can.

> [!question]- 12. PS15 Q2: from X you can do an a into a state where every b leads to deadlock (b.0); from Y every a leads to a state with a b that can be followed by more b's. Why aren't they bisimilar, and what's Alice's strategy?
> Alice plays X's a into the "dead‑end" branch. Bob matches with Y's a. Alice now plays b on **Y's side**, into the state that can keep doing b. Bob must play b on X's side, landing in 0. Alice plays b again on Y's side; Bob is stuck.

> [!question]- 13. Run partition refinement on an LTS where X, Y, Z can do a (to b.X, b.Y, b.Z) or c, and b.X, b.Y, b.Z do b back. Minimise it.
> Round 1: split off {b.X, b.Y, b.Z} (only they have b). Stable. Minimised: 2 states.

> [!question]- 14. In an LTS with states X, Y, Z, W and a.Z + b.W, the refinement goes: split off the states with a b‑move to white; then split off white states with an a‑move to green. What do the final classes tell you?
> States in the same final class are bisimilar; you get the minimal equivalent LTS by merging each class (here: {X, a.Z+b.W}, {Y, W}, {Z}).

> [!question]- 15. In PS15 Q6 (states X₀…X₈ with Xᵢ ∼ Xᵢ₊₄): which states are 2‑game equivalent to X₆? 3‑game? n‑game for all n?
> 2‑game: X₂ (bisimilar), and X₁, X₅. Not X₃/X₇ (Alice plays b, b) or X₄/X₈ (not even 1‑game: no b‑move).
> 3‑game: only X₂ (Alice beats X₁/X₅ with b, b, b).
> All n: only **X₂**, because in a finite LTS "∼ₙ for all n" = bisimilar.

> [!question]- 16. Show V₂ ≁₃ V₃ by giving Alice's strategy.
> Round 1: Alice plays V₃'s 10p into the coffee branch; Bob plays V₂'s 10p. Round 2: Alice plays V₂'s 10p into the **tea** branch; Bob must play 10p in V₃'s coffee branch. Round 3: Alice plays tea in V₂. Bob can't. Alice wins.

> [!question]- 17. Prove that a bisimulation colouring gives Bob a winning strategy.
> Bob keeps both tokens on the same colour. When Alice moves one token along a to colour C′, the definition says the other token's state (same colour) also has an a‑move to C′. So Bob is never stuck, and the game either goes on forever or Alice gets stuck: Bob wins.
