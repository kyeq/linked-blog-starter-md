---
module: CS117
week: 8
lecture: 14
title: Labelled Transition Systems – states, actions, transitions, modelling puzzles and systems
sources: [14 Labelled Transition Systems (annotated slides), Problem Sheet 13]
tags: [CS117, CS117/week8, LTS, modelling, revision]
---

# L14 · Labelled Transition Systems

> [!summary] In one minute
> A **labelled transition system (LTS)** is a triple **T = (States, Actions, →)** where **→ ⊆ States × Actions × States**. We write **s —a→ t** for (s, a, t) ∈ →: "in state s we can do action a and move to state t". Draw states as circles and transitions as labelled arrows; run it by moving a token along arrows. LTSs model programs (states = variable values), machines (vending machine, lamp, car alarm), games (positions and moves) and puzzles (river crossings, water jugs): a **solution is a path** from the start state to the goal state that avoids bad states.

**Module:** [[CS117 Overview]] · **Prev:** [[L13 Games]] · **Next:** [[L15 Bisimulation]] · **Practice:** [[CS117 W08 Practice - Games & LTS]]

---

## 1. What is a computation?
Euclid's GCD algorithm:
```
forever do:
  x := x mod y; if x = 0 then return y;
  y := y mod x; if y = 0 then return x
```
Hand‑turning it with x = 246, y = 174 gives a sequence of **states** (the variable values), joined by **events** (the assignments):
(246, 174) —x:=x mod y→ (72, 174) —y:=y mod x→ (72, 30) → (12, 30) → (12, 6) → (0, 6), return **6**.

## 2. Formal definition
An LTS is **T = (States, Actions, →)** with
- a set **States**,
- a set **Actions** (events, labels),
- a **transition relation → ⊆ States × Actions × States** (a ternary relation, [[L07 Relations]]).

**s —a→ t** means (s, a, t) ∈ →.

> [!example] Lamp
> States {Off, On, Broken}. Off —pull→ On, On —pull→ Off, On —break→ Broken, Broken —reset→ Off (and pulling a broken lamp does nothing useful).

> [!example] Vending machine
> States {V, W, X, Y}, Actions {10p, coffee, tea, collect}.
> → = {(V, 10p, W), (W, 10p, X), (X, coffee, Y), (X, tea, Y), (Y, collect, V)}.
> Insert two 10p, choose a drink, collect, back to the start.

> [!example] Car seat‑belt alarm
> States combine **ignition (on/off) × belt (buckled/unbuckled) × door (open/closed)**: 8 states. Actions: on, off, buckle, unbuckle, open, close, ring. The alarm **rings** whenever the ignition is on and (the door is open or the belt is unbuckled).

## 3. Games as LTSs
States = positions, transitions = moves. Label states W/L using the rules from [[L13 Games]] and highlight the optimal moves.
Slide example: 10 coins, take 2 or 3, last coin wins, a single leftover coin is a draw.

## 4. Puzzles as LTSs: find a path
> [!example] Man, wolf, goat, cabbage
> State = who is on the left bank : who is on the right, e.g. **MWGC :** (start) to **: MWGC** (goal). Actions: m (man alone), w, g, c (man with that item).
> **Dangerous states:** wolf and goat alone together, or goat and cabbage alone together.
> Solution path: **g, m, w, g, c, m, g** (7 crossings). Take the goat first, return, take the wolf, bring the goat back, take the cabbage, return, take the goat.

> [!example] Cops and robbers
> 3 cops, 3 robbers, a 2‑person boat; robbers may never outnumber cops on either bank (where cops are present). Actions: c, cc, r, rr, cr.
> A shortest solution (11 crossings): **cr, c, rr, r, cc, cr, cc, r, rr, r, rr**.

> [!example] Water jugs (Die Hard 3)
> State (i, j): litres in the 5‑jug A and the 3‑jug B. Start (0, 0), goal (4, 0).
> Moves: fillA, fillB, emptyA, emptyB, AtoB (pour A into B until B is full or A is empty), BtoA.
> AtoB: (i, j) → (max(0, i + j − 3), min(3, i + j)).
> Solution: (0,0) —fillA→ (5,0) —AtoB→ (2,3) —emptyB→ (2,0) —AtoB→ (0,2) —fillA→ (5,2) —AtoB→ (4,3) —emptyB→ (4,0). **7 steps.**

## 5. Modelling real systems: the elevator
- Simple model: floors 1, 2, 3 with up/down. Refined model adds open/close for the door. Pictures explode quickly, so define states and transitions precisely instead.
- State = **(floor, door, stops)**:
  - floor ∈ {1, 1⁺, 2↑, 2⁺, 3, 3⁻, 2↓, 2⁻} (at a floor with a direction, or moving between floors),
  - door ∈ {open, closed},
  - stops = set of floors (and directions) requested.
- **Safety property** (nothing bad happens): the door never opens between floors.
- **Liveness property** (something good eventually happens): every request is eventually served.

---

## ⚠️ Common mistakes
- Forgetting that → is a set of **triples** (state, action, state), not pairs.
- Leaving out states, e.g. the "bad" states in a puzzle. Draw them, then avoid them.
- Water jugs: pouring stops when the target is **full** or the source is **empty**, not after a fixed amount.
- Mixing up **safety** (never something bad) and **liveness** (eventually something good).

## 🔗 Related
- [[L07 Relations]]: → is a ternary relation.
- [[L13 Games]]: game positions as LTS states.
- [[L15 Bisimulation]]: when do two LTS states behave the same?
- [[L16 Modal Logic]]: a logic for describing what an LTS state can do.

## 🃏 Flashcards
#flashcards/CS117/lts

What is an LTS?::A triple (States, Actions, →) with → ⊆ States × Actions × States.
What does s —a→ t mean?::(s, a, t) ∈ →: from state s, doing action a leads to state t.
Transitions of the simple vending machine?::V—10p→W, W—10p→X, X—coffee→Y, X—tea→Y, Y—collect→V.
How does an LTS solve a puzzle?::A solution is a path from the start state to the goal state that avoids forbidden states.
Wolf–goat–cabbage solution?::g, m, w, g, c, m, g.
Water jugs (5 and 3) to get 4: steps?::fillA, AtoB, emptyB, AtoB, fillA, AtoB, emptyB.
AtoB pouring rule for jugs (5, 3)?::(i, j) → (max(0, i+j−3), min(3, i+j)).
Safety property?::Something bad never happens (e.g. the lift door never opens between floors).
Liveness property?::Something good eventually happens (e.g. every request is served).
GCD(246, 174) by the hand‑turned algorithm?::6.

## ✍️ Self‑test
> [!question]- 1. Write the transition relation of the lamp LTS.
> {(Off, pull, On), (On, pull, Off), (On, break, Broken), (Broken, reset, Off)} (plus (Broken, pull, Broken) if pulling a broken lamp is modelled).

> [!question]- 2. Use the jug LTS to get exactly 1 litre.
> fillB (0,3), BtoA (3,0), fillB (3,3), BtoA (5,1). **4 steps**, leaving 1 litre in B.

> [!question]- 3. How many states does the seat‑belt alarm have (ignition × belt × door)?
> 2 × 2 × 2 = **8**.

> [!question]- 4. Name the dangerous states in the wolf/goat/cabbage puzzle.
> Any state where W and G, or G and C, are on a bank without M: e.g. WGC : M, WG : MC, GC : MW, and their mirror images M : WGC, MC : WG, MW : GC.

> [!question]- 5. Is "the program never divides by zero" safety or liveness? "The program eventually terminates"?
> Safety; liveness.

> [!question]- 6. Model Take‑3 with 5 coins as an LTS. Which states are W?
> States 0..5, transitions n —k→ n−k for k ∈ {1,2,3}, k ≤ n. W = {1, 2, 3, 5}; L = {0, 4}.
