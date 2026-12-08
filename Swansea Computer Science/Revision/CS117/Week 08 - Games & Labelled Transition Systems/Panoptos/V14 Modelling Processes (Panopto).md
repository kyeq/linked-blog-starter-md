---
module: CS117
week: 8
lecture: V14
title: "Modelling processes: computation as state change, labelled transition systems (lamp, drinks machine, wolf-goat-cabbage), a process language (prefix, choice, nil, definitions) and its transition rules"
source: Pre-recorded video "Video - 14 - Modelling Processes" (~25 min). Transcribed locally with Whisper
tags: [CS117, CS117/week8, panopto, lts, processes, ccs, revision]
---

# V14 · Modelling Processes (video notes)

> [!summary] In one minute
> A computation is a sequence of **state changes** caused by **events**.
>
> A **labelled transition system (LTS)** is a triple **(S, A, →)**:
> - **S** is a set of states.
> - **A** is a set of actions.
> - **→ ⊆ S × A × S** is the set of transitions. We write **s —a→ t**.
>
> Examples: Euclid's gcd, a lamp with a circuit breaker, a 20p drinks machine, and the man–wolf–goat–cabbage riddle (find a safe path).
>
> **The process language:**
> - **action prefix** `a.E`
> - **choice** `E + F` (or ΣEᵢ)
> - **nil** `0` (deadlock)
> - **definitions** `X ≝ E`
>
> **The transition rules** turn a program into an LTS:
> - `a.E —a→ E`
> - E + F can do whatever E or F can do
> - X can do whatever its definition E can do

**Lecture notes:** [[L14 Labelled Transition Systems]] · **Prev video:** [[V13 Two-Player Games of No Chance (Panopto)]] · **Next video:** [[V15 Bisimulation (Panopto)]] · **Live lecture:** [[R17 Labelled Transition Systems and Bisimulation (Panopto)]] · **Transcript:** [[transcripts/Video - 14 - Modelling Processes|Video 14 transcript]]

---

## 1. Computation as state change: Euclid's gcd `[00:00]`
- gcd(246, 174) = 6. Repeatedly replace the larger number with **larger mod smaller**:
```
(x, y) = (246, 174) —x:=x mod y→ (72, 174) —y:=y mod x→ (72, 30)
       —x:=x mod y→ (12, 30) —y:=y mod x→ (12, 6) —x:=x mod y→ (0, 6)   ⇒ gcd = 6
```
- The **state** is the values of the variables. Each **event** (an assignment) moves the system to a new state. This picture, with states and labelled arrows, is a **labelled transition system**.

## 2. Labelled transition systems `[03:30]`
**An LTS is a triple (S, A, →)**: a set of **states** S, a set of **actions/events** A, and a **transition relation** **→ ⊆ S × A × S**. We write **s —a→ t** for (s, a, t) ∈ →, meaning "in state s we can do a and evolve into t".

### Lamp `[03:30]`
```
off —pull→ on      on —pull→ off      on —break→ broken
broken —pull→ broken      broken —reset→ off
```
The circuit breaker can trip when the lamp is on. In the broken state, pulling does nothing (it loops back to broken) until you **reset**.

### Drinks machine (only takes 10p coins, and a drink costs 20p) `[06:06]`
```
V —10p→ W —10p→ X —coffee→ Y,   X —tea→ Y,   Y —collect→ V
```
This has **4 states**, **4 actions** (10p, coffee, tea, collect) and **5 transitions**.

### The man, wolf, goat and cabbage riddle `[08:07]`
- **State** = who is on the left bank and who is on the right bank (e.g. `WC : MG`).
- **Actions** = M (the man crosses alone), W/G/C (the man crosses with the wolf/goat/cabbage).
- **Danger states** (shown in red) leave wolf+goat or goat+cabbage together without the man.
- From the start only **G** is safe. A shortest safe path has **7 moves**, e.g. **G, M, C, G, W, M, G**. There are two shortest solutions (the other swaps C and W).

## 3. A language for processes `[13:00]`
Drawing LTSs gets tedious, and computers need a textual description, so we use a small language:
- **Process variables** are Capitalised (Off, On, Broken). **Actions** are lowercase (pull, break, reset).
- **Every variable has a defining equation** `X ≝ E`.
- **Every expression represents a state.**

```
Off    ≝ pull.On
On     ≝ pull.Off + break.Broken
Broken ≝ pull.Broken + reset.Off
```

### Constructs and their transition rules `[16:14]`
| Construct | Meaning | Rule |
|---|---|---|
| **Prefix** `a.E` | do a, then behave like E | `a.E —a→ E` |
| **Choice** `E + F` | behave like E **or** like F | if `E —a→ E'` then `E + F —a→ E'`; if `F —a→ F'` then `E + F —a→ F'` |
| **Sum** `ΣᵢEᵢ` | a choice among many (even infinitely many) | if `Eᵢ —a→ E'` then `ΣEᵢ —a→ E'` |
| **Nil** `0` | **deadlock**: no transitions | *(none)* |
| **Definition** `X ≝ E` | X behaves like E | if `E —a→ E'` then `X —a→ E'` |

## 4. Deriving an LTS from a program `[19:00]`
```
X ≝ a.(b.0 + c.0)
U ≝ a.b.0 + a.c.0
```
- `X —a→ b.0 + c.0` (prefix + definition). Then `b.0 + c.0 —b→ 0` and `—c→ 0` (choice).
- `U —a→ b.0` (choice, then prefix) **and** `U —a→ c.0`. Then `b.0 —b→ 0` and `c.0 —c→ 0`.
- **Both can do `ab` and `ac`**, but X postpones the choice while **U chooses at the first a**. This difference matters later, for **bisimulation** ([[V15 Bisimulation (Panopto)]]).

**The lamp, formally:** `Off —pull→ On` because `pull.On —pull→ On` (prefix + definition). On is a sum, so it has both `—pull→ Off` and `—break→ Broken`. Similarly, Broken has `—pull→ Broken` and `—reset→ Off`.

## Quick self-test
1. What are the three components of an LTS? → **States, actions, and a transition relation ⊆ S × A × S.**
2. What does `s —a→ t` mean? → **In state s, action a can happen, leading to state t.**
3. How many transitions does the drinks machine have? → **5**
4. What is the first safe move in the wolf/goat/cabbage riddle, and why? → **Take the goat (G). Every other move leaves a dangerous pair together.**
5. What transitions does `0` have? → **None (deadlock).**
6. Give the rule for choice. → **E + F can do any transition E or F can do.**
7. List all transitions from `a.b.0 + a.c.0`. → **—a→ b.0 and —a→ c.0**
