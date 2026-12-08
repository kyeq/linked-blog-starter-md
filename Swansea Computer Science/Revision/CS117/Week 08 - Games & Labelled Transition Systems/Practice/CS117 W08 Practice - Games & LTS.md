---
module: CS117
week: 8
type: practice
sources: [Problem Sheet 13 – Games (+ solutions), LTS slide examples]
tags: [CS117, CS117/week8, practice]
---

# W08 Practice · Games & LTS

Mostly from **Problem Sheet 13**. For every game: build a W/L table from small positions up, guess the pattern, then prove it by induction.
Notes: [[L13 Games]] · [[L14 Labelled Transition Systems]]
More LTS modelling practice is in [[CS117 W09 Practice - LTS & Bisimulation]].

## Subtraction games
> [!question]- 1. Take‑3 (remove 1–3, last coin wins). (a) Classify piles 1–12. (b) State and prove the pattern. (c) Generalise to "remove 1..k".
> (a) L at 4, 8, 12; all others W.
> (b) Claim: 4k is L and 4k+1, 4k+2, 4k+3 are W. Induction on k. k = 0: 0 is L, 1–3 are W (take all). Step: from 4(k+1) every move reaches 4k+1..4k+3, all W, so L. From 4(k+1)+i take i to reach 4(k+1), which is L, so W.
> (c) L iff n is a multiple of **k + 1**; from d(k+1)+i take i.

> [!question]- 2. You may take 1, 3 or 8 coins; last coin wins. (a) Classify 1–12. (b) Find the pattern.
> (a) W: 1, 3, 5, 7, 8, 9, 10, 12. L: 2, 4, 6, 11.
> (b) L iff n mod 11 ∈ {0, 2, 4, 6}. Proved by induction on blocks of 11.

> [!question]- 3. You may take 1 coin, or half the pile (rounded up); last coin wins. Classify 1–12 and find the pattern.
> W: 1, 3, 4, 5, 7, 9, 11, 12. L: 2, 6, 8, 10.
> **n is W iff its binary expansion ends in an even number of 0s** (strong induction: halving an even n removes one trailing 0; subtracting 1 from an even n gives an odd number with zero trailing 0s).

> [!question]- 4. Euclid's game: two piles (n, k), n ≥ k. A move removes a positive multiple of the smaller pile from the larger; whoever empties a pile wins. Who wins (55, 34)? (57, 34)?
> Run the Euclidean algorithm and label rows bottom‑up: the remainder‑0 row is W; a row with quotient ≥ 2 is W; a row with quotient 1 is the opposite of the row below.
> (55, 34): all quotients 1 (Fibonacci) down to (2, 1) → **player two** wins.
> (57, 34): (57,34) q1 → (34,23) q1 → (23,11) q2 → (11,1). (23,11) is W, so (34,23) is L, so (57,34) is **W for player one**.
> Shortcut: if ⌊n/k⌋ ≥ 2, the player to move wins.

> [!question]- 5. In general, how do you find all losing positions of a finite game?
> Label terminal positions first. Then repeatedly: a position with **some** move to an L position is W; a position whose moves **all** go to W positions is L. Keep going until everything is labelled. (PS13 Q6 does this for a two‑pile game; its losing positions turn out to be (1,1), (2,3), (3,2), (4,6), (6,4), (5,8), (8,5).)

## Nim and friends
> [!question]- 6. Nim 3, 4, 5, 7: is it W or L? Give all winning first moves.
> XOR = 011⊕100⊕101⊕111 = 101 ≠ 0, so **W**. Moves: 4 → 1, 5 → 0, or 7 → 2.

> [!question]- 7. Nim 1, 2, 3 and Nim 4, 4. Who wins?
> Both balanced (XOR 0): the **second** player wins. In 4,4 just copy your opponent on the other pile.

> [!question]- 8. Nim 1, 5, 6. Winning move?
> 001⊕101⊕110 = 010. Pile 6: 110⊕010 = 100 = 4. **Take 2 from the 6‑pile** (→ 1, 5, 4: XOR 000).

> [!question]- 9. Raisins: is (7, 9) W or L? (6, 9)?
> (7, 9) both odd: **L**. (6, 9): **W**, eat 9 and split 6 into (1, 5) or (3, 3).

> [!question]- 10. Explain why the first player wins Chomp on any bar bigger than 1 × 1.
> Strategy stealing: if player two had a winning reply to "bite the bottom‑right square", player one could have played that reply as an opening move. Contradiction.

## Games as LTSs
> [!question]- 11. Draw the LTS for Take‑3 starting from 6 coins and mark W/L states and optimal moves.
> States 6, 5, …, 0; n —k→ n−k for k ∈ {1,2,3}. L = {0, 4}, W = {1, 2, 3, 5, 6}. Optimal moves: 6 —2→ 4, 5 —1→ 4, 3 —3→ 0, 2 —2→ 0, 1 —1→ 0.

> [!question]- 12. Start with 10 coins, take 2 or 3, last coin wins, and a single leftover coin is a draw. Classify positions 0–10 (W, L or D for the player to move).
> | n | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
> |---|---|---|---|---|---|---|---|---|---|---|---|
> | | L | D | W | W | D | L | D | W | W | D | **L** |
> Rule with draws: W if some move reaches L; otherwise D if some move reaches D; otherwise L. So with 10 coins the **second** player wins.

> [!question]- 13. Wolf, goat, cabbage: give a solution and say why the goat goes first.
> **g, m, w, g, c, m, g.** Any other first crossing leaves the goat with the wolf or the cabbage.

> [!question]- 14. Water jugs 5 and 3: reach (4, 0). List the states.
> (0,0) → (5,0) → (2,3) → (2,0) → (0,2) → (5,2) → (4,3) → (4,0).
