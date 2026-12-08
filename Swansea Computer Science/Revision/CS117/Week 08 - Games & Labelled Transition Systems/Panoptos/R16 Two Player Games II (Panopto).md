---
module: CS117
week: 8
lecture: R16
title: "Live lecture: recap of the three techniques; Hex (no draws via path argument, first player wins by strategy stealing); Bridg-it (no draws, explicit pairing strategy for the first player)"
source: Panopto recording "Recording - 16 - Two Player Games II - 480p" (~52 min, Eike Neumann). Transcribed locally with Whisper
tags: [CS117, CS117/week8, panopto, games, hex, bridgit, strategy-stealing, revision]
---

# R16 · Two-Player Games II (live lecture notes)

> [!summary] In one minute
> **Recap of the three techniques:**
> 1. **Direct exploration:** ∃ a move to a losing position = winning, ∀ moves lead to winning positions = losing.
> 2. **An inductive invariant** (Raisins, Nim).
> 3. **Strategy stealing** (Chomp): it proves who wins, but **not how**.
>
> **Hex** (on a hexagonal board, X joins left–right and O joins top–bottom):
> - **No draws.** On a full board, trace a path along cell edges **keeping X on the left and O on the right**. It can't loop or cross itself, so it must exit at the top or bottom, which gives a winning chain.
> - **The first player wins by strategy stealing.** An extra stone never hurts in Hex.
> - **The winning strategy is unknown.**
>
> **Bridg-it** (red joins top–bottom and blue joins left–right by drawing links that can't cross):
> - **No draws** (a similar path argument).
> - The **first player has an explicit pairing strategy**:
>   - Play a fixed first link.
>   - Then **answer each blue link at one end of a dashed pair by taking the other end**. This blocks every way for blue to cross the diagonal.
>   - Since there are **no draws, blocking the opponent = winning**.

**Lecture notes:** [[L13 Games]] · **Video:** [[V13 Two-Player Games of No Chance (Panopto)]] · **Prev live lecture:** [[R15 Two Player Games (Panopto)]] · **Next live lecture:** [[R17 Labelled Transition Systems and Bisimulation (Panopto)]] · **Transcript:** [[transcripts/Recording - 16 - Two Player Games II - 480p|Recording 16 transcript]]

---

## 1. Recap `[00:00]`
| Technique | Example | What you learn |
|---|---|---|
| **Exhaustive search**, working back from terminal positions | Clock 1-4, Take-Three (noughts and crosses: a draw) | Who wins **and how**, but it's only feasible for small games |
| **Inductive invariant** | Raisins (an even pile ⇒ winning), Nim (unbalanced ⇒ winning) | Who wins **and how**, but needs insight |
| **Strategy stealing** | Chomp | **Who** wins only (non-constructive). Chomp's general winning strategy is unknown |

## 2. Hex `[06:06]`
- **Rules:**
  - A board of hexagons. The **left and right** edges belong to **X** (the first player). The **top and bottom** edges belong to **O** (the second player).
  - Players alternately mark an empty hexagon.
  - **X wins by joining left and right** with a chain of adjacent X cells. **O wins by joining top and bottom.**
- The game **could** a priori end in a **draw**: the board fills up with no connecting chain. Unlike in the earlier games, winning isn't tied to running out of moves.

### There are no draws `[10:30]`
Suppose the board is full. Trace a path along the **edges between hexagons**:
- Start at the **left corner**, with an **X on the left and an O on the right**.
- At each new cell: if it's an **X, turn right**; if it's an **O, turn left**. This keeps **X always on the left and O always on the right**.
- **The path can't go on forever:** there are finitely many edges, and **it can't cross itself or loop** (the X/O sides would contradict each other).
- **So it exits the board.** Where can it exit?
  - **Not on the left**, where it started.
  - **Not on the right**: there the X would be on the right side of the path, which is a contradiction.
  - **So it exits at the top or bottom:**
    - **Bottom** → the X cells along its left side form a chain **from the left edge to the right edge** → **X has won.**
    - **Top** → the O cells along its right side join **top to bottom** → **O has won.**
- **So a full board always has a winner. No draws.** ∎

> [!note] Student question: why trace all the way to the corner?
> You could stop as soon as a chain is complete. Going all the way to a corner just makes the "it must exit somewhere" argument clean: only four exits are possible.

### The first player wins (strategy stealing) `[24:44]`
1. Suppose the second player (O) has a winning strategy S.
2. X places a stone **anywhere**, **pretends it isn't there**, and plays S as if X were the second player.
3. If S ever says to play on the "phantom" stone, X plays **any other empty cell** instead, and that cell becomes the new phantom.
4. **Why this is safe:**
   - It only **removes options from the opponent**, and S wins against every opponent move anyway.
   - **An extra X stone can never hurt X.** It only helps build a chain, so at worst X wins earlier.
5. So X has a winning strategy, which contradicts the assumption that O does. **No draws + O can't win ⇒ X (the first player) wins.** The actual strategy is unknown.

## 3. Bridg-it `[31:03]`
- **Rules:**
  - Interleaved grids of **red** and **blue** spots. **Red goes first** and wants to join **top to bottom**. **Blue** wants to join **left to right**.
  - A move **draws one link between two adjacent spots of your colour**. **You can't cross an opponent's link.**

### No draws `[35:07]`
- This uses a similar path argument, maintained **during** the game. Start at the bottom-left, keeping **red spots on the right and blue spots on the left**.
- Each time the path would be crossed by a link, **reroute it** out the other side. The path alternates between "exits top-left" (red is winning) and "exits bottom-right" (blue is winning).
- When the board is full, the path is uncrossed. **Exit top-left** ⇒ the red spots on its right form a top–bottom chain. **Exit bottom-right** ⇒ the blue spots form a left–right chain. ∎
- Hex-style strategy stealing would show that **red (the first player) wins**. But we can do better.

### An explicit winning strategy for the first player `[41:14]`
1. **Play the fixed first link** at the bottom, as on the slide.
2. The rest of the board is marked with **dashed pairs**. **Whenever blue plays a link at one end of a pair, red plays the other end.**

**Why it works.** **No draws ⇒ it's enough to stop blue from winning.** Every left–right blue path must cross the **main diagonal** of spots. The pairing rules out each way across:

| Region | Pattern blue is denied |
|---|---|
| **On the diagonal** | a straight horizontal pass through a diagonal spot |
| **Above the diagonal** | the upside-down L shape (needed after entering the diagonal vertically) |
| **Below the diagonal** | the L shape (needed after leaving the diagonal vertically) |

With every crossing blocked, **blue can't connect**, so **red wins**. ∎

> [!tip] A key idea worth remembering
> In a game with **no draws**, **"I win" ⇔ "you don't win"**. Building a *blocking* strategy is often much easier than building a *winning* one.

## Quick self-test
1. Why can't Hex end in a draw? → **On a full board, the edge-path keeping X left and O right must exit top or bottom, which gives a winning chain.**
2. Why can't the Hex path exit on the right? → **The X would then be on its right, contradicting the invariant.**
3. Why does strategy stealing work in Hex but needs care? → **An extra stone never hurts. If the strategy says to play the phantom cell, play elsewhere.**
4. Who wins Bridg-it, and do we know how? → **The first player (red). Yes, by the pairing strategy.**
5. What fact makes the blocking strategy enough? → **No draws are possible.**
6. What must every blue left–right path do? → **Cross the main diagonal.**
