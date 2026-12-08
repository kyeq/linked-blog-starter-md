---
module: CS117
week: 3
lecture: 5
title: Functions – domain, codomain, range, graphs, composition
sources: [05 Functions (slides), Problem Sheet 6]
tags: [CS117, CS117/week3, functions, revision]
---

# L05 · Functions

> [!summary] In one minute
> A **function f : A → B** assigns to **every** a ∈ A **exactly one** value f(a) ∈ B (written f : a ↦ b). A is the **domain**, B the **codomain**, and the **range** {f(a) : a ∈ A} is the set of outputs actually produced (range ⊆ codomain). The **graph** of f is the set of pairs {(a, b) ∈ A × B : b = f(a)}. Two functions are **equal** iff they have the same domain, codomain and graph. **Composition** g ∘ f : A → C means "do f first, then g": (g ∘ f)(x) = g(f(x)). fⁿ means apply f n times, with f⁰ = id. There are **|B|^|A|** functions from A to B.

**Module:** [[CS117 Overview]] · **Prev:** [[L04 Sets]] · **Next:** [[L06 Properties of Functions]] · **Practice:** [[CS117 W03 Practice - Sets & Functions]]

---

## 1. Definition
- **f : A → B** associates a **unique** value f(a) ∈ B to **each** a ∈ A.
- Think of a machine: input x, output f(x).
- Two rules for "is this a function?":
  1. **Total:** every input in A has an output.
  2. **Single‑valued:** no input has two outputs.
- It's fine for two inputs to share an output, and fine for some of B never to be hit.

Familiar examples from the slides:
| Function | Type | Rule |
|---|---|---|
| sq | ℝ → ℝ | sq(x) = x² |
| sqrt | ℝ≥0 → ℝ≥0 | sqrt(x) = √x (domain must exclude negatives) |
| floor | ℝ → ℤ | ⌊x⌋ = largest integer ≤ x. ⌊3.8⌋ = 3, **⌊−3.8⌋ = −4** |

## 2. Domain, codomain, range
For f : A → B:
- **Domain** = A (allowed inputs).
- **Codomain** = B (where outputs are *allowed* to land).
- **Range** (image) = {f(a) : a ∈ A} ⊆ B (outputs *actually* produced).

> [!example] Class marks
> score : Class → Marks, Class = {Archer, Byron, …, Wells} (12 students), Marks = {0, …, 100}.
> - score(Greene) = 68, i.e. score : Greene ↦ 68.
> - domain = Class, codomain = {0..100}, range = {46, 54, 59, 64, 68, 75, 78, 88, 92, 100} (only the marks somebody got).

> [!example] Arrow diagram
> f : {1,2,3} → {a,b,c} with 1 ↦ a, 2 ↦ c, 3 ↦ c.
> domain {1,2,3}, codomain {a,b,c}, **range {a,c}**.

## 3. Graph of a function
- **graph(f) = {(a, b) ∈ A × B : b = f(a)}**, a set of pairs.
- For f(x) = x³ − x on ℝ the graph is the curve {(x, x³ − x) : x ∈ ℝ}, including (3/2, 15/8).
- graph(score) = {(Archer,75), (Byron,92), (Cole,64), (Davies,88), (Evans,78), (Farmer,46), (Greene,68), (Lewis,54), (Parks,64), (Smith,59), (Taylor,100), (Wells,78)}.
- **Equality:** f = g iff same domain, same codomain and graph(f) = graph(g). So x ↦ x² on ℕ → ℕ and on ℝ → ℝ are *different* functions.

> [!example] All functions X → X for X = {1,2}
> There are 2² = 4:
> | name | 1 ↦ | 2 ↦ | graph |
> |---|---|---|---|
> | identity | 1 | 2 | {(1,1),(2,2)} |
> | swap | 2 | 1 | {(1,2),(2,1)} |
> | const 1 | 1 | 1 | {(1,1),(2,1)} |
> | const 2 | 2 | 2 | {(1,2),(2,2)} |
> An arrow diagram where 1 has two arrows, or 2 has none, is **not** a function.

### Counting functions
Each of the |A| inputs independently picks one of |B| outputs, so there are **|B|^|A|** functions A → B.
- {1,2} → {a,b,c}: 3² = **9**.
- {a,b,c} → {1,2}: 2³ = **8**.

## 4. Composition
- Given f : A → B and g : B → C, **g ∘ f : A → C** is (g ∘ f)(x) = g(f(x)).
- Read right to left: **f first, then g**. The codomain of f must match the domain of g.
- **Powers:** for f : A → A, f⁰ = id_A, f¹ = f, f² = f ∘ f, fⁿ = f ∘ … ∘ f (n times).
- Composition is **associative**, h ∘ (g ∘ f) = (h ∘ g) ∘ f, but usually **not commutative**, g ∘ f ≠ f ∘ g.
- **Identity:** id_B ∘ f = f = f ∘ id_A.

> [!example] Not commutative
> f(n) = 2n + 4, g(n) = 3n + 1 on ℕ:
> - (f ∘ g)(n) = f(3n + 1) = 2(3n + 1) + 4 = **6n + 6**
> - (g ∘ f)(n) = g(2n + 4) = 3(2n + 4) + 1 = **6n + 13**
>
> f(x) = x² + 1, g(x) = x − 2:
> - (f ∘ g)(x) = (x − 2)² + 1 = **x² − 4x + 5**
> - (g ∘ f)(x) = x² + 1 − 2 = **x² − 1**

> [!example] Getting the identity back
> f(x) = ax + b, g(x) = cx + d. (g ∘ f)(x) = c(ax + b) + d = acx + (cb + d).
> This is the identity iff **ac = 1 and cb + d = 0**, e.g. f(x) = 2x + 3, g(x) = x/2 − 3/2.

---

## ⚠️ Common mistakes
- **Range vs codomain.** The codomain is declared; the range is what you actually hit.
- Calling something a function when some input has **no** output or **two** outputs.
- Getting composition backwards: in **g ∘ f** you apply **f first**.
- Composing when types don't match (codomain of f ≠ domain of g).
- ⌊−3.8⌋ is −4, not −3. Floor goes **down**.
- Counting functions as |A|^|B|. It's **|B|^|A|** (outputs to the power of inputs).

## 🔗 Related
- [[L04 Sets]]: Cartesian products and set‑builder notation.
- [[L06 Properties of Functions]]: injective, surjective, bijective, inverses.
- [[L07 Relations]]: a function is a special kind of relation.

## 🃏 Flashcards
#flashcards/CS117/functions

What is a function f : A → B?::A rule assigning to every a ∈ A exactly one f(a) ∈ B.
Domain of f : A → B?::A, the set of inputs.
Codomain of f : A → B?::B, where outputs are allowed to land.
Range of f?::{f(a) : a ∈ A}, the outputs actually produced; a subset of the codomain.
Graph of f?::{(a, b) ∈ A × B : b = f(a)}.
When are two functions equal?::Same domain, same codomain and same graph.
Definition of (g ∘ f)(x)?::g(f(x)); apply f first then g.
Is composition commutative?::No, g ∘ f ≠ f ∘ g in general. It is associative.
What is f⁰?::The identity function id_A.
How many functions from A to B?::|B|^|A|.
⌊−3.8⌋ = ?::−4.
For f(n) = 2n+4 and g(n) = 3n+1, what is f ∘ g?::6n + 6.

## ✍️ Self‑test
> [!question]- 1. Does "x ↦ the y with y² = x" define a function ℝ → ℝ?
> **No.** Negative x have no output, and positive x have two (±√x). It fails both rules.

> [!question]- 2. f : {1,2,3,4} → {a,b,c,d}, f = {(1,b),(2,b),(3,d),(4,a)}. Domain, codomain, range?
> Domain {1,2,3,4}, codomain {a,b,c,d}, range **{a,b,d}**.

> [!question]- 3. How many functions are there from {0,1}³ to {0,1}?
> |{0,1}³| = 8 inputs, so 2⁸ = **256**. (That's the number of 3‑input Boolean functions.)

> [!question]- 4. f(x) = x + 3 and g(x) = 4x on ℕ. Find f ∘ g, g ∘ f and f².
> f ∘ g = 4x + 3; g ∘ f = 4x + 12; f² = x + 6.

> [!question]- 5. Mother : People → People is a function; is Child : People → People?
> **No.** Some people have no children (no output) and some have several (many outputs). Mother works because everyone has exactly one mother.

> [!question]- 6. Find g so that g ∘ f = id for f(x) = 5x − 2 on ℝ.
> g(y) = (y + 2)/5. Check: g(f(x)) = (5x − 2 + 2)/5 = x.
