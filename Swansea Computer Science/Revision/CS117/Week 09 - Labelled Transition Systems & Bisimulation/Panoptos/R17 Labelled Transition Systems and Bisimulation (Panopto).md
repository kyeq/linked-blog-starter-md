---
module: CS117
week: 9
lecture: R17
title: "Live lecture: LTS definition & modelling (lamp, vending machine, car alarm, riddles, lift), process language, the bisimulation (copycat) game, n-game equivalence, bisimulation colourings, theorem ~ ⇔ ∞-game equivalence, partition refinement"
source: Panopto recording "Recording - 17- Labelled Transition Systems and Bisimulation" (~101 min, Eike Neumann). Transcribed locally with Whisper
tags: [CS117, CS117/week9, panopto, lts, bisimulation, games, verification, revision]
---

# R17 · Labelled Transition Systems and Bisimulation (live lecture notes)

> [!summary] In one minute
> **LTS = (S, A, →)** with **→ ⊆ S × A × S**.
> - **Non-determinism is allowed** (s —a→ several states).
> - **Not every action has to be possible in every state.**
> - **Infinite sums are allowed.**
>
> LTSs are used to model systems, riddles (wolf/goat/cabbage, cops and robbers, the Die Hard jugs) and game trees.
>
> **Behavioural equivalence** ignores internal state; only the **actions** are observable.
>
> **The bisimulation (copycat) game:**
> - The **spoiler** moves either token.
> - The **duplicator** must match the same label with the *other* token.
> - If the spoiler can't move, the duplicator wins. If the duplicator can't match, the spoiler wins. An **infinite play is a duplicator win**.
> - **n-game equivalence (~ₙ):** the duplicator survives n rounds. **∞-game equivalence:** the duplicator wins the unbounded game.
>
> **Bisimulation colouring:** if one C-state has `—a→ C′`, then every C-state does. **e ~ f** iff they share a colour in **some** bisimulation colouring.
>
> **Theorem: e ~ f ⇔ e and f are ∞-game equivalent.** For ⇐, colour by game-equivalence class and show that this is a bisimulation colouring.
>
> **Partition refinement** (for finite LTSs) builds the colouring in which *equivalent ⇔ same colour*. It also **minimises** the LTS.

**Lecture notes:** [[L14 Labelled Transition Systems]] · [[L15 Bisimulation]] · **Videos:** [[V14 Modelling Processes (Panopto)]] · [[V15 Bisimulation (Panopto)]] · **Prev live lecture:** [[R16 Two Player Games II (Panopto)]] · **Next topic:** [[V16 Modal Logic (Panopto)]] · **Transcript:** [[transcripts/Recording - 17- Labelled Transition Systems and Bisimulation|Recording 17 transcript]]

---

## 0. Logistics `[00:00]`
- **The coursework is due Friday.** One PDF (scanned/handwritten is fine) per group, submitted by **one member only**, with everyone's names and student numbers. The others submit nothing; showing as "missing" on Canvas is fine.
- Because of 5-day extensions, there's **no coursework discussion next week**. Solutions come the week after.
- **Remaining plan:**
  - this week: LTSs and bisimulation
  - next week: **modal logic** and **concurrency**
  - **week 11: revision**, the coursework and the exam
- This is the start of **formal verification**, a Swansea research strength.

## 1. Labelled transition systems `[04:09]`
- **Motivation:** a computation (e.g. Euclid's gcd) is a **state** (variable values, plus the line of code) changed by **actions**.
- **Definition:** an LTS is a triple **(S, A, →)**:
  - **S**, a non-empty set of states (finite or countable for us)
  - **A**, a non-empty set of actions or events (we don't distinguish an action *by* the system from an event *to* it)
  - **→ ⊆ S × A × S**. We write `s —a→ t` and draw it as an arrow labelled a.
- **It's very general:**
  - **No totality** (e.g. you can't `break` while Off).
  - **No determinism**: s —a→ may lead to **several** states, and you don't know which.
  - Infinitely many transitions out of a state are allowed.

**Lamp:** S = {off, on, broken}, A = {pull, break, reset}, and → = {(off,pull,on), (on,pull,off), (on,break,broken), (broken,pull,broken), (broken,reset,off)}.

### Modelling examples `[14:28]`
| Example | State | Notes |
|---|---|---|
| **Vending machine** | v, w, x, y | 10p, 10p, then coffee/tea, then collect |
| **Car alarm** | (ignition on/off, belt buckled/unbuckled, door open/closed): **2³ = 8 states** | The alarm **rings** when the ignition is on and the door is open or the belt is unbuckled. User inputs *and* system responses are both actions. A ring transition means the alarm is *allowed* to ring there |
| **Games** | positions | moves = labelled transitions, so a game tree is an LTS |
| **Man/wolf/goat/cabbage** | who is on which bank | Either keep danger states and **avoid** them, or **omit** them entirely. Both are fine. The forced line is G, M, C, G, W, M, G (the slide had a typo, "W" for "M") |
| **Cops and robbers** (3 + 3, a boat for 2, robbers never outnumber cops) | counts on each side **plus where the boat is** | Remember the boat's position is part of the state! |
| **Die Hard jugs** (5 gal + 3 gal → exactly 4) | (amount in the 5-gal jug, amount in the 3-gal jug) | Arithmetic shortcut: 5 − 3 = 2, then 3 − 2 = 1 "of room", then 5 − 1 = 4 |
| **Lift** | floor × direction × moving/stopped × doors × call buttons | Properties like "**the doors are never open while moving**" and "**every call is eventually served**" need the state to record that information |

### A process language `[35:01]`
```
Off    ≝ pull.On
On     ≝ pull.Off + break.Broken
Broken ≝ pull.Broken + reset.Off
```
- **The expressions:**
  - `0` (nil, deadlock)
  - `a.E` (action prefix)
  - `E + F` / `ΣEᵢ` (choice, which may be infinite if the terms are generated systematically)
  - variables with defining equations `X ≝ E`
- **Every LTS can be written this way.** Extra states appear as needed (e.g. `b.0 + c.0`, `0`).
- `X ≝ a.(b.0 + c.0)` vs `U ≝ a.b.0 + a.c.0`. **U is non-deterministic**: an a-step may lead to b.0 **or** c.0.

## 2. When do two processes behave the same? `[45:22]`
- **Verification:** model the **implementation** and the **specification** as processes, then prove that they behave the same.
- **Internal states don't matter. Only the actions (inputs/outputs) are observable.** Because of non-determinism, "the same set of traces" isn't strong enough, so we use a **game**.

### The bisimulation / copycat game `[49:24]`
- **Position:** two tokens on two states (of one LTS, or of the disjoint union of two LTSs).
- **Player 1 (spoiler)** tries to show the states differ: it moves **either** token along some `—a→`. If neither token can move, **player 1 loses**.
- **Player 2 (duplicator)** tries to show they're the same: it moves the **other** token along an **a**-transition. If it can't, **player 1 wins immediately**.
- **An infinite play is a win for player 2.** This is a new kind of winning condition. For finite LTSs, states eventually repeat, so it reduces to last week's kind of game.

**Example (X vs U above):**
1. The spoiler plays **U —a→ b.0**. The duplicator is **forced** to play X —a→ (b.0 + c.0).
2. The spoiler switches tokens and plays **(b.0 + c.0) —c→ 0**.
3. b.0 has no c-transition, so **the duplicator is stuck**.

### Bounded games `[56:30]`
- **The n-game:** play only n rounds. If the duplicator survives, it wins. **s ~ₙ t** iff the duplicator wins the n-game. **∞-game equivalence** = the duplicator wins the unbounded game.
- For X and U: **X ~₁ U** (both can do a), but **X ≁₂ U**. So they aren't ∞-equivalent.
- **Vending machines** (V1: choice at the end, V2: choice after the 2nd coin, V3: choice at the start): **V1 ~₂ V2 but V1 ≁₃ V2**, and likewise V2 ~₂ V3 but V2 ≁₃ V3. **All three are pairwise non-bisimilar**, which shows how strong bisimulation is.

## 3. Bisimulation colourings `[65:40]`
- Playing the game directly is infeasible for real systems (1000 Boolean variables gives 2¹⁰⁰⁰ states), so we look for an **inductive invariant**, as with Nim.
- **A colouring** is a map S → ℕ. Equivalently, it's an **equivalence relation (a partition)** on S.
- **Bisimulation colouring:** **if any state of colour C has `—a→` to a state of colour C′, then every state of colour C has an a-transition to some state of colour C′.**
- **Duplicator's strategy:** keep both tokens on the same colour. Whatever the spoiler does (a to colour C′), the other C-state can do a to C′ as well.
- **e ~ f (bisimilar)** iff e and f get the same colour in **some** bisimulation colouring.

> [!warning] "Some" matters
> The colouring that gives **every state a different colour** is always a bisimulation colouring (the condition holds trivially). So bisimilar states **needn't share a colour in every bisimulation colouring**. You need a good one.

### Theorem: e ~ f ⇔ e and f are ∞-game equivalent `[75:55]`
- **(⇒)** The colouring strategy above gives the duplicator a winning strategy.
- **(⇐)** Assume e and f are game equivalent.
  - **Define the colouring: one colour per game-equivalence class.** (Game equivalence is an equivalence relation.) Then e and f share a colour **by definition**.
  - **Show it's a bisimulation colouring:**
    - Take s of colour C with s —a→ t, where t has colour C′. Take any s′ of colour C.
    - s ≈ s′, so the duplicator has a winning strategy from (s, s′).
    - If the spoiler plays s —a→ t, the winning duplicator must answer with s′ —a→ t′ such that it **still wins from (t, t′)**. So t′ ≈ t, i.e. t′ has colour C′. ✓ ∎
- **So a bisimulation colouring is "a winning strategy for player 2 in disguise".** From now on, **bisimilar** and **∞-game equivalent** are used interchangeably.

## 4. Partition refinement (for finite LTSs) `[90:18]`
**Goal:** the colouring in which **two states are equivalent ⇔ they have the same colour**.
- **Invariant:** equivalent states always have the same colour.
- **The algorithm:**
  1. **Start with all states one colour.** The invariant holds trivially.
  2. **If it isn't a bisimulation colouring,** find a colour C and a pair (a, C′) such that some C-states have `—a→ C′` and others don't. **Give *all* the C-states that do have it a new colour.** Moving only one of them would break the invariant.
  3. **Repeat until stable.** This terminates because the number of colours is bounded by |S|.

**This preserves the invariant:** a state with `—a→ C′` and one without can't be equivalent, because the spoiler would play that a-move.

**Worked example (6 states):**
1. Everything is white. **State 4** has `b→white` and the others don't, so **4 becomes red**.
2. **States 3 and 6** have `a→red` and 1, 2, 5 don't, so **3 and 6 become blue**.
3. Check:
   - **White {1, 2, 5}:** each has `a→white` and `a→blue` only ✓
   - **Blue {3, 6}:** each has `a→blue` and `a→red` ✓
   - **Red {4}:** a single state, so nothing to check ✓

   **Stable.**

- The **number of transitions doesn't matter, only which (label, colour) pairs exist.**
- **Minimisation:** one state per colour, with C —a→ C′ whenever the C-states do a into C′.

## Quick self-test
1. Is an LTS required to be deterministic or total? → **Neither.**
2. In cops and robbers, what easily-forgotten component belongs in the state? → **Which bank the boat is on.**
3. Who wins the copycat game on an infinite play? → **Player 2 (the duplicator).**
4. What are the largest n with V1 ~ₙ V2? → **n = 2 (the spoiler wins in round 3).**
5. Why isn't "some bisimulation colouring gives them different colours" evidence of non-bisimilarity? → **The all-distinct colouring is always a bisimulation colouring.**
6. In the ⇐ proof, how is the colouring defined? → **Colour by ∞-game-equivalence class.**
7. In refinement, why recolour *all* the C-states with `a→C′`, not just one? → **To keep equivalent states the same colour (the invariant).**
8. What do you get from the final colouring for free? → **A minimal equivalent LTS (one state per colour).**
