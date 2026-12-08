---
module: CS117
week: 8
lecture: V13
title: "Two-player games of no chance: strategies, winning/drawing strategies, winning and losing positions"
source: Pre-recorded video "Video - 13 - Two-Player Games of No Chance" (~3 min). Transcribed locally with Whisper
tags: [CS117, CS117/week8, panopto, games, strategies, revision]
---

# V13 · Two-Player Games of No Chance (video notes)

> [!summary] In one minute
> A **game of no chance** is pure strategy with **full information**: no dice, no cards (e.g. chess, draughts, noughts and crosses).
> - A **strategy** says which move to make in each position.
> - A **winning strategy** guarantees a win **whatever the opponent does**. A **drawing strategy** guarantees you **don't lose**.
> - **In any such game, either one player has a winning strategy, or both have drawing strategies.**
>
> The key definitions are mutually recursive and **dual (each is the negation of the other)**:
> - **winning position = there EXISTS a move to a losing position** (for the opponent)
> - **losing position = EVERY move leads to a winning position** (for the opponent)

**Lecture notes:** [[L13 Games]] · **Prev video:** [[V12 Induction Proofs (Panopto)]] · **Next video:** [[V14 Modelling Processes (Panopto)]] · **Live lectures:** [[R15 Two Player Games (Panopto)]] · [[R16 Two Player Games II (Panopto)]] · **Transcript:** [[transcripts/Video - 13 - Two-Player Games of No Chance|Video 13 transcript]]

---

## Definitions `[00:00]`
| Term | Meaning |
|---|---|
| **Game of no chance** | No luck. Both players see the whole position and know every available move |
| **Strategy** | A rule telling a player which move to make in each position, whenever it's their turn |
| **Winning strategy** | Guarantees a **win** regardless of the opponent's moves |
| **Drawing strategy** | Guarantees **not losing** (when draws are possible) |
| **Winning position** | The player to move **has** a winning strategy |
| **Losing position** | The **other** player has a winning strategy: however you play, a clever opponent beats you |

## Winning vs losing positions `[01:30]`
- **Winning position:** "**there is** a move I can make that leaves my opponent in a bad position". Some moves may be bad, but **one good move is enough**.
- **Losing position:** "**every** move I could make leaves my opponent in a position they're happy with".

```
win(p)  ⇔  ∃ move p → q. lose(q)
lose(p) ⇔  ∀ moves p → q. win(q)
```
- These are **logical negations** of each other (∃ ↔ ∀, win ↔ lose), just like the quantifier negation rules from predicate logic.
- **A position with no moves at all** is a losing position for the player to move: "every move leads to a winning position" holds vacuously. (This holds under the usual convention that the player who can't move loses.)

## Quick self-test
1. Give an example of a game of no chance, and one that isn't. → **Chess, and backgammon (which uses dice).**
2. What's the difference between a winning strategy and a drawing strategy? → **A winning strategy guarantees a win. A drawing strategy guarantees only not losing.**
3. Define a winning position using a quantifier. → **∃ a move to a losing position.**
4. Define a losing position. → **Every move leads to a winning position (for the opponent).**
5. What does every such game guarantee? → **Either one player can force a win, or both can force at least a draw.**
