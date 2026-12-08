---
module: CS117
week: 9
lecture: V15
title: "Bisimulation: the copycat game, bisimulation colourings, partition refinement & minimisation, vending machines, clocks"
source: Pre-recorded video "Video - 15 - Bisimulation" (~27 min). Transcribed locally with Whisper
tags: [CS117, CS117/week9, panopto, lts, bisimulation, games, revision]
---

# V15 · Bisimulation (video notes)

> [!summary] In one minute
> **The copycat game** on an LTS:
> - Put tokens on two states.
> - **Player 1 (the spoiler)** moves **either** token along some arrow.
> - **Player 2 (the copycat)** must move the **other** token along an arrow with the **same label**.
> - **Whoever gets stuck loses.** If player 1 can't move at all, player 2 wins. If the game goes on forever, player 2 wins.
>
> **A bisimulation colouring:** whenever one state of colour C has `—a→` to colour C′, **every** state of colour C has `—a→` to colour C′. States with the same colour are **bisimilar (~)**, and **player 2 wins exactly from pairs of bisimilar states**.
>
> **Finding the coarsest colouring by partition refinement:**
> 1. Start with everything one colour.
> 2. Split any colour class whose states differ in "can do a to colour X".
> 3. Repeat until stable.
>
> The result **minimises** the LTS.
>
> **Examples:**
> - `a.(b+c)` ≁ `a.b + a.c`
> - The 3 vending machines differ (the spoiler wins in 3 moves).
> - In the **clocks** example, the spoiler wins, but with **no fixed bound** on the number of moves.

**Lecture notes:** [[L15 Bisimulation]] · **Prev video:** [[V14 Modelling Processes (Panopto)]] · **Next video:** [[V16 Modal Logic (Panopto)]] · **Live lecture:** [[R17 Labelled Transition Systems and Bisimulation (Panopto)]] · **Transcript:** [[transcripts/Video - 15 - Bisimulation|Video 15 transcript]]

---

## 1. The copycat (bisimulation) game `[00:00]`
1. Place **one token on each of two states**.
2. **Player 1** picks **either** token and moves it along an arrow `—a→`. If neither token can move, **player 2 wins**.
3. **Player 2** must move the **other** token along an arrow with the **same label a**. If it can't, **player 1 wins**.
4. Repeat. **If the game goes on forever, player 2 wins.**

**Example:** U —a→ V, U —a→ W, X —a→ Y, with V able to do b, W able to do c, and Y able to do both b and c. This is `a.b + a.c` vs `a.(b + c)`.
- Player 1 plays **U —a→ V**. Player 2 is forced to play **X —a→ Y**.
- Player 1 then plays **Y —c→**, from the *other* token. V can't do c, so **player 2 is stuck**.
- **Player 1 has a winning strategy.** Player 2 made no mistakes; they never had a choice.

> [!tip] The spoiler may **switch sides** between turns. That's what makes the game strong.

## 2. Bisimulation colourings `[04:00]`
- Colour the states so that: **if some state of colour C has an a-transition to colour C′, then *every* state of colour C has an a-transition to colour C′.**
- **Then player 2 wins from any two states of the same colour.** Whatever player 1 does (a to colour C′), player 2 copies it (a to colour C′), and the tokens stay on matching colours **forever**.
- **Two states are bisimilar (s ~ t) iff some bisimulation colouring gives them the same colour.**

**Why `a.b + a.c` ≁ `a.(b + c)`:** the middle states b.0 and c.0 can't share a colour with (b+c). One lacks c and the other lacks b. So the top states' a-successors can't match, and the top states can't share a colour either. This agrees with player 1 winning the game.

## 3. Partition refinement `[12:15]`
For the 6-state example:
1. **Start with all states white.** Is this a bisimulation colouring? **No**: state 4 can do **b to white** and the others can't. So **4 becomes red**.
2. **Now there are two colours.** Is it a bisimulation colouring? **No**: states 3 and 6 can do **a to red**, but 1, 2 and 5 can't. So **3 and 6 become blue**.
3. **Three colours: white {1,2,5}, blue {3,6}, red {4}.** Check:
   - every white state has `a→white` and `a→blue`
   - every blue state has `a→blue` and `a→red`
   - every red state has `b→white`
   
   **✓ Stable.**

- This is the colouring with the **fewest colours**. States differ **only when necessary**, so it's the **largest bisimulation**.
- **Minimisation:** collapse each colour class to one state. The 6-state system behaves exactly like the **3-state system**: White —a→ White, White —a→ Blue, Blue —a→ Blue, Blue —a→ Red, Red —b→ White.

## 4. Why it matters: vending machines `[17:00]`
```
V1 = 10p.10p.(coffee.collect.V1 + tea.collect.V1)        choice offered at the end
V2 = 10p.(10p.coffee.collect.V2 + 10p.tea.collect.V2)     choice made after the 1st coin
V3 = 10p.10p.coffee.collect.V3 + 10p.10p.tea.collect.V3   choice made at the start
```
- All three have the **same traces**, but if you want coffee, **you want V1**. V2 and V3 might have **internally committed to tea**.
- **The copycat game separates them.** On V1 vs V2: the spoiler plays 10p and 10p on V1. V2's token is now in a coffee-only or tea-only state, so the spoiler plays whichever drink V2 can't. **The spoiler wins within 3 rounds.**

## 5. The clocks: a win with no bound `[22:33]`
- **Clock —tick→ CLₙ for every n ∈ ℕ**, where CLₙ ticks exactly n times and then deadlocks (CL₀ = 0).
- **Clock′** has all of the same transitions, **plus Clock′ —tick→ CL**, where **CL —tick→ CL** ticks forever.
- **The spoiler wins:**
  1. Play Clock′ —tick→ CL.
  2. The copycat must go to some CLₙ.
  3. The spoiler keeps ticking on CL. After n more ticks, the copycat is stuck at CL₀.
- **But there's no bound in advance.** The copycat can survive 100 rounds by choosing CL₁₀₀, or a million by choosing CL₁₀₀₀₀₀₀. The win is guaranteed and finite, but **unbounded**.
- *(This matters later: no single modal formula of fixed depth distinguishes them in the obvious way.)*

## Quick self-test
1. Who wins if player 1 can't move at all? → **Player 2.**
2. Who wins an infinite play? → **Player 2.**
3. Define a bisimulation colouring. → **If any C-state has a→C′, every C-state has a→C′.**
4. Are `a.(b+c)` and `a.b + a.c` bisimilar? → **No. The spoiler takes the a-branch on the right, then plays the letter that branch lacks from the left.**
5. What is the first step of partition refinement? → **Colour everything the same, then split by differing capabilities.**
6. How many rounds does the spoiler need to separate V1 and V2? → **3**
7. Why are the clocks interesting? → **The spoiler wins, but there's no fixed bound on the number of rounds.**
