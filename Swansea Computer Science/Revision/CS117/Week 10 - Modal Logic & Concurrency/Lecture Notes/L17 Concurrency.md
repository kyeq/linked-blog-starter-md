---
module: CS117
week: 10
lecture: 17
title: Concurrency – parallel composition, synchronisation sorts, level crossing, dining philosophers
sources: [Concurrency slides (Canvas), Problem Sheet 17 – Concurrency]
tags: [CS117, CS117/week10, concurrency, processes, revision]
---

# L17 · Concurrency

> [!summary] In one minute
> **E ∥ F** runs E and F **in parallel**. Each process has a **synchronisation sort** Sort(E): the actions it must agree on with others. An action **in both sorts** happens **together** (both move); an action in only one process's sort is done **alone** (the other stays put). Sort(E ∥ F) = Sort(E) ∪ Sort(F). This builds big systems from small parts: the assembly line, the railway level crossing (Road ∥ Controller ∥ Rail) and the dining philosophers, which can **deadlock** unless one philosopher picks up forks in the other order. We check **safety** ("no crash") and **liveness** ("eventual service") on the combined LTS.

**Module:** [[CS117 Overview]] · **Prev:** [[L16 Modal Logic]] · **Practice:** [[CS117 W10 Practice - Modal Logic & Concurrency]]

---

## 1. Working in parallel: the assembly line
P takes jobs in and passes them to Q; Q takes them from P and outputs them.
- P ≝ in.pass.P, Q ≝ pass.out.Q. They **synchronise on pass**.
- P ∥ Q has 4 states: (P, Q) —in→ (pass.P, Q) —pass→ (P, out.Q), then in and out can happen in **either order** (interleaving), and so on.

## 2. Synchronisation sorts and the merge rules
- Every state of a process has the same sort.
- Sort(E ∥ F) = Sort(E) ∪ Sort(F).

> [!tip] The three rules for E ∥ F
> 1. E —a→ E′ and **a ∉ Sort(F)** ⇒ E ∥ F —a→ E′ ∥ F (E moves alone)
> 2. F —a→ F′ and **a ∉ Sort(E)** ⇒ E ∥ F —a→ E ∥ F′ (F moves alone)
> 3. E —a→ E′ and F —a→ F′ and **a ∈ Sort(E) ∩ Sort(F)** ⇒ E ∥ F —a→ E′ ∥ F′ (move together)
> If a is in both sorts but only one side can do it now, **nobody** does it: the action is blocked until both are ready.

Picture: with Sort(P) = {a, b}, Sort(Q) = {a, b, c}, Sort(R) = {b, c}, P∥Q∥R is wired so that a connects P–Q, c connects Q–R and b connects all three.

## 3. Railway level crossing
- Road ≝ car.up.ccross.down.Road, Sort(Road) = {up, down}
- Rail ≝ train.green.tcross.red.Rail, Sort(Rail) = {green, red}
- Controller ≝ green.red.Controller + up.down.Controller, Sort = {green, red, up, down}
- **Crossing ≝ Road ∥ Controller ∥ Rail**

The Controller makes sure the barrier is never up while the signal is green: once it does up it must do down before it can do green, and vice versa.
- **Safety:** a car never crosses at the same time as a train.
- **Liveness:** if a car arrives, eventually the barrier may go up; if a train arrives, eventually the signal may go green.
- car, ccross, train, tcross are in only one sort, so they happen independently.

## 4. Dining philosophers
Five philosophers round a table, a fork between each pair; you need both adjacent forks to eat.
- Actions: eatᵢ, liftᵢⱼ (philosopher i lifts fork j), dropᵢⱼ.
- Fork Fⱼ can be lifted and dropped by either neighbour: e.g. F₁ ≝ lift₅₁.drop₅₁.F₁ + lift₁₁.drop₁₁.F₁.
- Philosopher Pᵢ ≝ liftᵢᵢ.liftᵢ,ᵢ₊₁.eatᵢ.dropᵢᵢ.dropᵢ,ᵢ₊₁.Pᵢ (left fork first, then right).
- **Deadlock:** every philosopher lifts their left fork; no right fork is free; nobody can move.
- This is the **mutual exclusion problem**: a resource (fork, printer) can be used by only one client at a time.
- **Fix:** make one philosopher pick up forks in the other order, e.g. P₁ ≝ lift₁₂.lift₁₁.eat₁.drop₁₂.drop₁₁.P₁. The circular wait is broken.

---

## ⚠️ Common mistakes
- Letting a shared action happen on one side alone. Shared actions need **both** processes ready.
- Forgetting **unshared** actions **interleave** in any order, which multiplies states.
- Getting sorts wrong. A process's sort is the actions it **synchronises** on, which may not be all the actions it does (e.g. car, ccross aren't in Sort(Road)).
- Saying deadlock is fixed by "adding a fork". The slide fix is changing **one philosopher's order**.

## 🔗 Related
- [[L14 Labelled Transition Systems]]: the composite system is an LTS.
- [[L15 Bisimulation]]: compare an implementation (a parallel composition) with a specification.
- [[L16 Modal Logic]]: write safety/liveness style properties.

## 🃏 Flashcards
#flashcards/CS117/concurrency

What does E ∥ F mean?::E and F running concurrently (in parallel).
What is a synchronisation sort?::The set of actions on which a process must synchronise with others in parallel.
Sort(E ∥ F) = ?::Sort(E) ∪ Sort(F).
When does E ∥ F do a with only E moving?::When E —a→ E′ and a ∉ Sort(F).
When do E and F move together on a?::When both can do a and a ∈ Sort(E) ∩ Sort(F).
Assembly line processes?::P ≝ in.pass.P, Q ≝ pass.out.Q, synchronising on pass.
Level crossing components?::Road, Rail and Controller running in parallel; the Controller alternates green/red or up/down.
Safety property of the level crossing?::A car never crosses at the same time as a train.
How can the dining philosophers deadlock?::Each picks up their left fork; all wait forever for the right one.
How do the slides fix the deadlock?::One philosopher picks up the forks in the opposite order.
What is the mutual exclusion problem?::A resource that only one client may use at a time must be shared without conflict or deadlock.

## ✍️ Self‑test
> [!question]- 1. A ≝ a.c.A with Sort {c}, B ≝ b.c.B with Sort {c}. Draw A ∥ B.
> States (A,B), (c.A,B), (A,c.B), (c.A,c.B). a and b interleave freely; **c only from (c.A, c.B)**, which goes back to (A, B).

> [!question]- 2. In the level crossing, why can't green happen while the barrier is up?
> green is in the Controller's sort. After up, the Controller is in state down.Controller, which can't do green until down happens.

> [!question]- 3. How many states does the assembly line P ∥ Q have?
> **4**: (P,Q), (pass.P,Q), (P,out.Q), (pass.P,out.Q).

> [!question]- 4. Is "every request is eventually served" safety or liveness?
> **Liveness.**

> [!question]- 5. Why does reversing one philosopher's fork order prevent deadlock?
> A deadlock needs a cycle where each philosopher holds one fork and waits for the next. With one philosopher reaching for the shared fork first, all five can't each hold exactly their first fork in a cycle, so someone can always eat.
