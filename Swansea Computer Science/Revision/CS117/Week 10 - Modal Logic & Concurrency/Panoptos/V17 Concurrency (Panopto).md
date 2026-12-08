---
module: CS117
week: 10
lecture: V17
title: "Concurrency: parallel composition E‖F, synchronisation sorts and transition rules; assembly line, railway level crossing (safety vs liveness), dining philosophers (deadlock and the fix)"
source: Pre-recorded video "Video - 17 - Concurrency" (~24 min). Transcribed locally with Whisper
tags: [CS117, CS117/week10, panopto, concurrency, parallel-composition, deadlock, safety, liveness, revision]
---

# V17 · Concurrency (video notes)

> [!summary] In one minute
> **Parallel composition E ‖ F**: each process has a **synchronisation sort** (the set of actions it must synchronise on).
> - An action **outside the other process's sort** is done **independently** (interleaving).
> - An action **in the sorts** is done by **both together**.
> - sort(E ‖ F) = sort(E) ∪ sort(F).
>
> **Examples:**
> - **Assembly line** P ‖ Q, synchronising on `pass`. This gives a 4-state system.
> - **Railway level crossing** Road ‖ Controller ‖ Rail (12 states). Check **safety** (never `ccross` and `tcross` both enabled) **and liveness** (a car or train can eventually go). Safety alone is trivial: a controller that never does anything is "safe".
> - **Dining philosophers** (5 philosophers, 5 forks). It **can deadlock** if all pick up their right fork. **Fix: make one philosopher pick up their left fork first.**
>
> This illustrates **mutual exclusion**: a resource that only one client can use at a time.

**Lecture notes:** [[L17 Concurrency]] · **Prev video:** [[V16 Modal Logic (Panopto)]] · **Related:** [[V14 Modelling Processes (Panopto)]] (the process language) · **Transcript:** [[transcripts/Video - 17 - Concurrency|Video 17 transcript]]

---

## 1. Assembly line `[00:00]`
```
P ≝ in.pass.P          worker 1: take a job in, pass it on
Q ≝ pass.out.Q         worker 2: receive the job, send it out
System = P ‖ Q         (they synchronise on pass)
```
The reachable states (4) are:
```
P ‖ Q            —in→    pass.P ‖ Q
pass.P ‖ Q       —pass→  P ‖ out.Q          (synchronised: both move)
P ‖ out.Q        —out→   P ‖ Q
P ‖ out.Q        —in→    pass.P ‖ out.Q     (P takes a new job while Q works)
pass.P ‖ out.Q   —out→   pass.P ‖ Q         (P must WAIT: Q isn't ready for pass)
```
- `in` and `out` happen **independently**. **`pass` needs both.**

## 2. Synchronisation sorts and the parallel rules `[04:09]`
- **Each process has a sort**: the actions it synchronises on with others. **Every state of a process has the same sort.**
- For example, if sort(P) = {a, b}, sort(Q) = {a, b, c} and sort(R) = {b, c}, then P and Q are linked by a, Q and R by c, and all three by b (think of shared "ports" or wires). **sort(P ‖ Q ‖ R) = {a, b, c}.**

**The transition rules for E ‖ F:**
| Case | Rule |
|---|---|
| **E moves alone** | `E —a→ E'` and **a ∉ sort(F)** ⇒ `E ‖ F —a→ E' ‖ F` |
| **F moves alone** | `F —a→ F'` and **a ∉ sort(E)** ⇒ `E ‖ F —a→ E ‖ F'` |
| **Synchronise** | `E —a→ E'`, `F —a→ F'`, and a is in **at least one** sort ⇒ `E ‖ F —a→ E' ‖ F'` |

## 3. Railway level crossing `[07:00]`
Three simple processes:
```
Road  ≝ car.up.ccross.down.Road               a car arrives → barrier up → car crosses → barrier down
Rail  ≝ train.green.tcross.red.Rail           a train arrives → signal green → train crosses → signal red
Contr ≝ green.red.Contr + up.down.Contr        normally: red + down; can do one or the other
Crossing = Road ‖ Contr ‖ Rail
```
- **sort(Road) ∋ up, down**, shared with the Controller. **sort(Rail) ∋ green, red**, shared with the Controller.
- **The result is a 12-state LTS.** The car cycle (car, up, ccross, down) and the train cycle (train, green, tcross, red) interleave.
- **Example:** car, up, then train. Now Rail wants `green`, but the Controller has done `up` and can only do `down`. So the **only** possible move is `ccross`, then `down`, and only **then** can `green` happen.

### Safety vs liveness `[14:32]`
- **Safety ("nothing bad happens")**: **no state has both `ccross` and `tcross` enabled**, so there are no crashes.
- Safety alone is cheap: **a controller that never raises the barrier or turns the light green is perfectly safe** but useless.
- **Liveness / eventuality ("something good eventually happens")**: if a car arrives, the barrier **may eventually** go up; if a train arrives, the light **may eventually** go green. This holds here: once the train crosses, `red` happens and then `up` becomes possible.
- These can be written in HML (see [[V16 Modal Logic (Panopto)]]). E.g. safety in a state is `¬(⟨ccross⟩true ∧ ⟨tcross⟩true)`.

## 4. Dining philosophers `[16:35]`
- **5 philosophers around a table, with a fork between each pair.** Eating needs **both** adjacent forks.
- **Actions:** `eatᵢ`, `liftᵢⱼ` (philosopher i picks up fork j), `dropᵢⱼ`.
- **Fork j** can be lifted and dropped by either of its two neighbouring philosophers:
  ```
  Fⱼ ≝ lift_{i,j}.drop_{i,j}.Fⱼ + lift_{i',j}.drop_{i',j}.Fⱼ      (i, i' the neighbours)
  sort(Fⱼ) = { lift_{i,j}, drop_{i,j} for those i }
  ```
- **Philosopher:** lift right, lift left, eat, drop right, drop left, repeat. Its sort is its lift and drop actions. (`eat` doesn't concern the forks.)
- **The system is 10 processes in parallel.**

> [!warning] Deadlock
> If **every philosopher picks up their right fork** at the same time, then each waits for a left fork that its neighbour holds. **No transition is possible: the system is deadlocked.** It may run fine for a long time before this happens. This is the classic **mutual exclusion** problem: resources like forks or printers can only be used by one client at a time.

**The fix:** change **exactly one** philosopher (e.g. philosopher 1) to pick up their **left fork first**. This breaks the circular wait, and the system becomes **deadlock-free**.

## Quick self-test
1. When can E ‖ F do a with only E moving? → **When E —a→ E′ and a ∉ sort(F).**
2. What is sort(E ‖ F)? → **sort(E) ∪ sort(F).**
3. In P ‖ Q, why can't `pass.P ‖ out.Q` do `pass`? → **Q isn't ready. pass needs both, and Q must first do out.**
4. Why is safety alone not enough? → **A system that does nothing is trivially safe, so you also need liveness.**
5. State the level-crossing safety property. → **No reachable state has both ccross and tcross enabled.**
6. How do the dining philosophers deadlock? → **All hold their right fork and wait for their left one.**
7. How do you fix it? → **One philosopher picks up the left fork first.**
