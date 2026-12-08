---
module: CS117
week: 8
lecture: R15
title: "Live lecture: quiz recap (Fₙ < 2ⁿ, lines in general position), games of no chance, winning/losing positions, Take-Three, Clock 1-4, Raisins, Nim (nim-sum), Chomp & strategy stealing"
source: Panopto recording "Recording - 15 - Two Player Games - 480p" (~86 min, Eike Neumann). Transcribed locally with Whisper
tags: [CS117, CS117/week8, panopto, games, nim, strategy-stealing, induction, revision]
---

# R15 · Two-Player Games (live lecture notes)

> [!summary] In one minute
> **Quiz recap:**
> - **Fₙ < 2ⁿ**. The induction step uses n−1 and n−2, so you need **two base cases** (n = 0 and n = 1).
> - **n lines in general position** cut the plane into **n(n+1)/2 + 1** regions.
>
> **Games:**
> - **Winning position = ∃ a move to a losing position. Losing position = ∀ moves lead to winning positions.**
> - **Technique 1: exhaustive (combinatorial) analysis**, working backwards from the terminal positions:
>   - **Take-Three:** multiples of 4 lose.
>   - **Clock 1-4:** 2, 4, 7, 9 and 12 lose.
> - **Technique 2: find an inductive invariant.** Show the losing class contains the terminal position, every move from it lands outside the class, and some move from outside the class lands back inside:
>   - **Raisins:** you lose iff **both piles are odd**.
>   - **Nim:** you lose iff the **nim-sum (XOR of the binary pile sizes) = 0** ("balanced").
> - **Technique 3: strategy stealing** (Chomp). If the second player could win, the first player could steal that strategy, which is a contradiction. So **the first player wins, but we don't know how** (it's non-constructive).

**Lecture notes:** [[L13 Games]] · **Video:** [[V13 Two-Player Games of No Chance (Panopto)]] · **Prev live lecture:** [[R14 More Induction Proofs (Panopto)]] · **Next live lecture:** [[R16 Two Player Games II (Panopto)]] · **Transcript:** [[transcripts/Recording - 15 - Two Player Games - 480p|Recording 15 transcript]]

---

## 0. Quiz recap: induction with two base cases `[00:00]`
**Claim:** `Fₙ < 2ⁿ` for all n ≥ 0.
- **Step** (for n ≥ 2):
  ```
  Fₙ = Fₙ₋₁ + Fₙ₋₂ < 2ⁿ⁻¹ + 2ⁿ⁻² = 3·2ⁿ⁻² < 4·2ⁿ⁻² = 2ⁿ
  ```
  The step uses the IH for **both n−1 and n−2** (strong induction), and only makes sense when **n ≥ 2**.
- **So the base cases must cover n = 0 and n = 1:** `F₀ = 0 < 1` and `F₁ = 1 < 2` ✓

> [!tip] Rule of thumb: if the step reaches back k places, you need k base cases.

- With 1.5 instead of 2 the inequality flips: 1.5 + 1 = 2.5 > 1.5² = 2.25.
- *Cultural remark:* Fₙ grows like xⁿ where **x² = x + 1**, i.e. **x = (1+√5)/2**, the **golden ratio**.

**Lines in general position** (no two parallel, no three through one point):
- 1, 2, 3 lines give 2, 4, 7 regions.
- The n-th line crosses the old n−1 lines at n−1 points, which splits **n** existing regions in two. So the count goes **R(n) = R(n−1) + n**.
- That gives **R(n) = n(n+1)/2 + 1**. For n = 1000, that's 500 500 + 1 = **500 501**.

## 1. Games of no chance `[15:00]`
- **Perfect information, no luck, two players alternate.** In scope: chess, draughts, noughts and crosses, Connect 4, Reversi, Go. Out of scope: backgammon (dice), and poker or bridge (hidden information and luck).
- **Position** = the game state. A **strategy** maps positions to moves. **Winning** and **drawing** strategies are defined as in [[V13 Two-Player Games of No Chance (Panopto)]].
- **Winning position:** the player to move has a winning strategy. **Losing position:** the opponent has one.
- **Either one player has a winning strategy, or both have drawing strategies.**

### Why games matter in CS `[20:00]`
- A system interacting with a user or environment is a **game against an adversary**. The system is correct **iff it has a winning strategy**.
- This shows up in security (real attackers), in **bisimulation games** (next week: are two processes behaviourally the same?), and even in memory-allocation bounds.

## 2. Technique 1: direct analysis `[23:11]`
### Take-Three
One pile; take 1, 2 or 3 coins; **taking the last coin wins**.
- 1, 2, 3: **win** (take everything).
- 4: **lose**, because every move leaves 3, 2 or 1 for the opponent.
- 5, 6, 7: **win** (move to 4).
- 8: **lose**, and so on.
- **Losing ⇔ n is a multiple of 4.** The strategy: always move to the next lower multiple of 4.
- (Colours: Eike switched to **blue = winning and orange = losing** for colour-blind students.)

```
win(p)  ⇔ ∃ move p → q. lose(q)
lose(p) ⇔ ∀ moves p → q. win(q)
```
Unrolling this definition, with a depth cutoff and a heuristic score, is essentially how **chess engines** work.

### Exercise: Clock 1-4 `[33:30]`
- A token sits on a 12-hour clock. A move takes it **+1 or +4** hours forward (wrapping round, e.g. 11 + 4 → 3).
- **Whoever moves onto 12 wins**, so **12 is losing** for the player to move.
- Work backwards from 12:

| Position | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **W/L** | W | **L** | W | **L** | W | W | **L** | W | **L** | W | W | **L** |
| **Winning move(s)** | +1 | – | +1, +4 | – | +4 | +1 | – | +1, +4 | – | +4 | +1 | – |

- **Losing positions: 2, 4, 7, 9 and 12.** From the start at 1 o'clock, play **+1**.
- A winning position can have **some losing moves** (e.g. +1 from 10 hands the opponent 11, which is winning for them). In a losing position, **every** move is losing.

## 3. Technique 2: an inductive characterisation `[47:55]`
Use this when brute force explodes (Go, or big real-world systems). Find an **easily computable property** of positions such that:
1. the **terminal losing position** has the property,
2. **from a position with the property, every move leads to one without it**, and
3. **from a position without the property, some move leads to one with it**.

Then, **by induction**, positions with the property are exactly the losing positions. Take-Three is the simplest example (multiples of 4).

### Raisins `[49:56]`
- **Two non-empty piles.** A move: **eat one pile, and split the other into two non-empty piles**. **If you can't move, you lose.**
- **There are no draws**: the piles shrink, so the game ends at (1, 1), the only immediately losing position (1 can't be split).
- **Claim: the first player wins ⇔ at least one pile is even.** So (odd, odd) is losing.
  - **Base:** (1, 1) is (odd, odd), which is losing ✓
  - **At least one pile even:** eat the other pile, then split the even one into **odd + odd** (e.g. 1 + (n−1)). The opponent faces (odd, odd).
  - **(odd, odd), not (1, 1):** you must split an odd pile, and **odd = odd + even always**, so the opponent gets an even pile.

### Nim `[60:27]`
- **Any number of piles.** A move: take **≥ 1 coins from one pile** (possibly the whole pile). **Taking the last coin wins.** (In the *misère* version, taking the last coin loses.)
- **There are no draws**: coins strictly decrease.
- **Easy cases:**
  - **One pile:** win by taking the whole pile. So **never leave your opponent a single pile**.
  - **Two piles:** **equal piles lose** and unequal piles win. From unequal, equalise. From equal, any move unequalises (or leaves one pile).
  - **Three piles with two equal:** win by removing the odd one out.
  - **(1, 2, 3)** is losing.
  - (7 piles of 15 is on the problem sheet.)

**The general solution: the nim-sum.** Write each pile size in binary and **add the columns mod 2 with no carry** (equivalently, XOR them):
```
3 = 011
4 = 100
5 = 101
7 = 111
    ---
    101   ≠ 0  → UNBALANCED (winning)
```
- **Balanced** (nim-sum 0) ⇔ **losing**. **Unbalanced** ⇔ **winning.**
- **Base:** all piles empty is balanced, and it's losing (the opponent just took the last coin).
- **From balanced:** any move changes one pile, which flips at least one column's parity → **unbalanced**.
- **From unbalanced:** some move rebalances. In the example, take **3 from the 4-pile**: 100 → 001, and the nim-sum becomes 0. Not every pile works; you can't fix the top column using the 3-pile.

## 4. Technique 3: strategy stealing (Chomp) `[79:08]`
- An **n × m chocolate bar** with a **poisoned square in the top-left**.
- A move: pick any remaining square and eat it **plus everything to its right and below**.
- **Whoever eats the poison loses.** There are no draws, because chocolate always decreases.

**Claim: the first player has a winning strategy** (for any bar bigger than 1 × 1).

**Proof by contradiction:**
1. Suppose the **second** player has a winning strategy.
2. Let the first player eat just the **bottom-right square**. The second player's strategy answers with some move M that reaches a losing position L.
3. M necessarily removes that bottom-right square too, so **the first player could have played M as their opening move** and reached L directly.
4. Then the first player wins, which is a contradiction.
5. Since there are no draws, **the first player wins**.

> [!warning] Non-constructive
> Strategy stealing proves a winning strategy **exists** but tells you **nothing about what it is**. This is the same proof-by-contradiction or excluded-middle flavour as the drinker paradox in [[R11 Inductively Defined Subsets of the Natural Numbers (Panopto)]].

## Quick self-test
1. Why does `Fₙ < 2ⁿ` need two base cases? → **The step uses n−1 and n−2, so it only works for n ≥ 2.**
2. How many regions do 4 lines in general position make? → **4·5/2 + 1 = 11**
3. In Take-Three with 22 coins, what should you do? → **Take 2, leaving 20 (a multiple of 4).**
4. In Clock 1-4, list the losing positions. → **2, 4, 7, 9, 12**
5. Raisins (5, 7): who wins? → **The second player (both piles odd).**
6. Nim (1, 2, 3): balanced? → **01 ⊕ 10 ⊕ 11 = 00, so yes, it's losing for the player to move.**
7. Nim (3, 4, 5, 7): what's a winning move? → **Take 3 from the 4-pile.**
8. What does strategy stealing tell you about Chomp? → **The first player wins, but not how.**
