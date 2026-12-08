---
module: CS117
week: 8
lecture: 13
title: Two-Player Games of No Chance – strategies, winning/losing positions, Nim, strategy stealing
sources: [13 Two Player Games of No Chance (slides), Problem Sheet 13 (+ solutions)]
tags: [CS117, CS117/week8, games, strategy, nim, revision]
---

# L13 · Two‑Player Games of No Chance

> [!summary] In one minute
> Games of pure strategy (no dice or cards). A **strategy** tells a player what to do on every turn. A **winning strategy** wins whatever the opponent does. A position is **winning** (for the player to move) if **there exists** a move to a **losing** position; it's **losing** if **every** move leads to a **winning** position. Work backwards from the end of the game to label positions W/L. Classic results: **Take‑3** (lose iff pile is a multiple of 4), **Raisins** (lose iff both piles odd), **Nim** (lose iff the XOR of the pile sizes is 0, "balanced"). **Strategy stealing** proves the first player wins Chomp, Hex and Bridg‑it without saying how.

**Module:** [[CS117 Overview]] · **Prev:** [[L12 Inductive Proofs]] · **Next:** [[L14 Labelled Transition Systems]] · **Practice:** [[CS117 W08 Practice - Games & LTS]]

---

## 1. Vocabulary
- **Strategy:** a rule telling a player which move to make every time it's their turn.
- **Winning strategy:** guarantees a win whatever the opponent does.
- **Drawing strategy:** guarantees not losing (when draws are possible).
- **Winning position:** the player to move has a winning strategy. **Losing position:** the *other* player does.
- In any (finite) game, either one player has a winning strategy or both have drawing strategies.

> [!note] Why CS cares
> Running a program is like a game against the user: the user tries to break it, the program (a strategy) tries to compute correctly. Testing is this game. A controller playing against its environment is another example.

## 2. Winning vs losing positions = alternating quantifiers
- **Winning:** ∃ a move for me such that ∀ your replies ∃ a move for me … I win.
- **Losing:** ∀ my moves ∃ a reply for you such that … you win.
- Each is the **negation** of the other ([[L09 Predicate Logic]]).

> [!tip] The two rules for labelling positions
> - **W** if **some** move leads to an **L** position.
> - **L** if **every** move leads to a **W** position (including "no moves at all" when getting stuck loses).
> Fill a table from the smallest positions upwards. This is induction ([[L12 Inductive Proofs]]).

## 3. Take‑3 (take 1, 2 or 3 coins; taking the last coin wins)
| n | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| | W (take 1) | W (2) | W (3) | **L** | W (1) | W (2) | W (3) | **L** | W (1) |

**Rule:** first player wins iff n is **not a multiple of 4**; move to leave a multiple of 4.
**General Take‑k (take 1..k):** losing positions are the multiples of **k + 1** (PS13 Q1c).

## 4. Raisins
Two non‑empty piles. On your turn eat one pile and split the other into two non‑empty piles. If you can't move (both piles are 1), you lose.
- **Losing positions:** both piles **odd**. **Winning:** at least one pile **even**.
- From a winning position: eat the odd (or other) pile, split the even pile into **two odd** piles.
- From a losing position: you must split an odd pile, which always produces an even pile.

## 5. Nim
Several piles; remove any number (≥ 1) from **one** pile; taking the last coin wins.
- Easy cases: 1 pile (take it all, W). 2 piles: **equal piles = L**, unequal = W (copy your opponent). 1‑2‑3 = L.
- **General rule:** write the pile sizes in binary and add each column **mod 2** (this is XOR, the "nim‑sum").
  - **Balanced** (all column sums even, nim‑sum 0) = **losing**.
  - **Unbalanced** = **winning**: some move makes it balanced.

> [!example] Piles 3, 4, 5, 7
> ```
> 3 = 011
> 4 = 100
> 5 = 101
> 7 = 111
> XOR = 101  (unbalanced, so first player wins)
> ```
> Winning move: take 3 from the 4‑pile (4 → 1 = 001). Now 011 ⊕ 001 ⊕ 101 ⊕ 111 = 000 ✓.
> Other winning moves: empty the 5‑pile, or take 5 from the 7‑pile (7 → 2).
> **Recipe:** XOR everything = s. Find a pile p with p ⊕ s < p, and reduce it to p ⊕ s.

## 6. Strategy stealing (first player wins, but how?)
> [!example] Chomp
> m × n chocolate bar, top‑left square poisoned. A bite takes a square plus everything below and right. Whoever eats the poison loses.
> Suppose the second player had a winning strategy. First player bites just the bottom‑right square. Whatever the second player replies, the first player could have opened with that move instead, so the first player can "steal" the strategy. Contradiction. **The first player wins**, but the proof doesn't say how.

- **Hex:** players link their opposite sides of a hex board. **No draws** are possible (a path traced between the colours must exit on one side). Strategy stealing again: the first player places a random extra piece and pretends to be second; an extra piece never hurts. **First player wins.**
- **Bridg‑it:** similar, no draws, first player wins, and here there's an explicit strategy (open with a specific link, then always answer the opponent's link by touching the other end of the same "broken line").

## 7. Other games from Problem Sheet 13
- **Take 1, 3 or 8 coins:** losing positions are n ≡ **0, 2, 4, 6 (mod 11)**.
- **Take 1 coin, or half the pile (rounded up):** n is winning iff its **binary expansion ends in an even number of zeros**.
- **Euclid's game:** two piles, remove a positive multiple of the smaller pile from the larger; emptying a pile wins. Run the Euclidean algorithm; work bottom‑up. If ⌊larger/smaller⌋ ≥ 2 the player to move wins. With quotient 1 the move is forced. E.g. (55, 34) (consecutive Fibonacci numbers) is a **loss** for the first player.

---

## ⚠️ Common mistakes
- Thinking "winning position" means "the first player of the whole game wins". It's about the **player about to move** from that position.
- Mixing up the quantifiers: W needs **one** good move; L needs **all** moves to be bad.
- Forgetting the terminal position: in "last coin wins", 0 coins is **L** for the player to move.
- Nim: adding columns normally instead of **mod 2**.
- Strategy stealing shows **existence** of a winning strategy; it doesn't construct one.

## 🔗 Related
- [[L14 Labelled Transition Systems]]: a game is an LTS of positions and moves.
- [[L15 Bisimulation]]: the copy‑cat (bisimulation) game.
- [[L09 Predicate Logic]]: ∃∀∃∀ alternation. [[L12 Inductive Proofs]]: proving W/L patterns.

## 🃏 Flashcards
#flashcards/CS117/games

What is a winning strategy?::A rule for choosing moves that guarantees a win whatever the opponent does.
When is a position winning?::When some move leads to a losing position (for the opponent).
When is a position losing?::When every move leads to a winning position (for the opponent).
Take‑3 losing positions?::Multiples of 4.
Take‑k (1..k coins) losing positions?::Multiples of k + 1.
Raisins losing positions?::Both piles odd.
Nim: balanced position?::All binary column sums are even (XOR of pile sizes = 0). It is losing.
Nim with two piles: who wins?::The player to move wins iff the piles are unequal.
Winning move in Nim 3,4,5,7?::Take 3 from the 4‑pile (or empty the 5‑pile, or take 5 from the 7).
What does strategy stealing prove?::That the first player has a winning strategy (Chomp, Hex), without describing it.
Why can't Hex end in a draw?::A path traced between the two colours must exit on one side, giving one player a connected chain.
Nim recipe for a winning move?::s = XOR of all piles; pick pile p with p ⊕ s < p; reduce it to p ⊕ s.

## ✍️ Self‑test
> [!question]- 1. Take‑3 with 23 coins. Who wins, and what's the first move?
> 23 = 4·5 + 3, so the **first player** wins by taking 3 (leaving 20).

> [!question]- 2. Raisins with piles (5, 8). Winning move?
> Eat the 5, split 8 into two odd piles, e.g. (1, 7) or (3, 5).

> [!question]- 3. Nim with piles 1, 2, 3. Who wins?
> 01 ⊕ 10 ⊕ 11 = 00: balanced, so the **second player** wins.

> [!question]- 4. Nim with piles 2, 5, 6. Find a winning move.
> 010 ⊕ 101 ⊕ 110 = 001. The 5‑pile: 101 ⊕ 001 = 100 = 4 < 5. **Take 1 from the 5‑pile** (→ 2, 4, 6: 010 ⊕ 100 ⊕ 110 = 000 ✓).

> [!question]- 5. In "take 1 or 2, last coin loses", which n are losing?
> n ≡ 1 (mod 3): 1, 4, 7, …. (With 1 coin you must take the last one.)

> [!question]- 6. Why does the Chomp argument fail if the bar is 1 × 1?
> There's only the poisoned square, so the first player must eat it and loses. The stealing move (bite one non‑poisoned square) needs at least two squares.
