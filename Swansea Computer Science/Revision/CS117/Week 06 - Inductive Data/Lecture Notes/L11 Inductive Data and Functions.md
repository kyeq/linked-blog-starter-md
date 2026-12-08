---
module: CS117
week: 6
lecture: 11
title: Inductive Data and Functions – programs, lists, trees, sequences, recursive functions
sources: [11 Inductive Data and Functions (slides), Problem Sheet 11 (+ solutions)]
tags: [CS117, CS117/week6, induction, recursion, lists, trees, revision]
---

# L11 · Inductive Data and Functions

> [!summary] In one minute
> Data types are defined inductively: a **list** is `L ::= [] | n : L`, a **binary tree** is `t ::= ★ | N(t₁, t₂)`, and a small **programming language** has programs, Boolean and number expressions each defined by BNF. To define a **function** on inductive data, give its value on the **base case(s)**, then define it on bigger data **in terms of its value on the smaller parts**. Examples: length, height, append (++), listmax, factorial, Fibonacci, insertion sort. Evaluate by **unfolding** the definition step by step.

**Module:** [[CS117 Overview]] · **Prev:** [[L10 Inductively Defined Sets]] · **Next:** [[L12 Inductive Proofs]] · **Practice:** [[CS117 W06 Practice - Inductive Data]]

---

## 1. A programming language defined by BNF
```
p ::= x := e | p1 ; p2 | if b then p1 else p2 | while b do p
b ::= true | false | b1 or b2 | e1 = e2 | ...
e ::= n | e1 + e2 | e1 - e2 | ...
```
Three syntax classes, each defined inductively: **programs p**, **Boolean expressions b**, **numerical expressions e**.
- `x := e` evaluates e and stores it in x.
- `p1 ; p2` runs p1, then p2 (if p1 terminates).
- `if b then p1 else p2` evaluates b and runs one branch.
- `while b do p` checks b; if false, stop; if true, run p and repeat.

> [!example] Sum of 1..n
> ```
> i := 0; s := 0;
> while i < n do { i := i + 1; s := s + i }
> ```
> This can be **parsed** two ways: `i:=0 ; (s:=0 ; while…)` or `(i:=0 ; s:=0) ; while…`. Both mean the same thing because `;` is associative. Braces help show the structure.

## 2. Lists
- **`L ::= [] | n : L`**. A list is empty, or a number **consed** (`:`) onto the front of a smaller list.
- [1, 2, 3] = 1 : (2 : (3 : [])).
- **Head** = first element (1). **Tail** = the rest ([2, 3]).

## 3. Binary trees
- **`t ::= ★ | N(t₁, t₂)`**. A tree is a **leaf** ★ or an internal **node** with two subtrees.
- Example: N(N(★, ★), N(N(★, N(★, ★)), ★)).

## 4. Sequences defined inductively
A sequence a₀, a₁, a₂, … is a function on ℕ, so it can be defined by recursion on n.
| Sequence | Definition | Values |
|---|---|---|
| Factorial | 0! = 1; n! = n · (n−1)! | 1, 1, 2, 6, 24, 120 |
| Fibonacci | f₀ = 0, f₁ = 1, fₙ = fₙ₋₁ + fₙ₋₂ | 0, 1, 1, 2, 3, 5, 8, 13, 21, 34 |
| Harmonic | H₀ = 0; Hₙ = Hₙ₋₁ + 1/n | 0, 1, 3/2, 11/6, … |

3! = 3 · 2! = 3 · 2 · 1! = 3 · 2 · 1 · 0! = 6.

> [!example] Bee family tree
> A male bee has only a mother; a female bee has a mother and a father. Counting ancestors generation by generation gives the **Fibonacci numbers**: a male bee has 1, 2, 3, 5, 8, … ancestors in generations 1, 2, 3, 4, 5, … (generation n has fₙ₊₁). In the 10th generation back that's **f₁₁ = 89** ancestors, of whom **f₉ = 34** are male. (Males in generation n = females in generation n−1 = all bees in generation n−2.)

## 5. Recursive (inductive) functions
**Recipe:** (1) say what the function does on the basic data; (2) say what it does on bigger data using its value on the smaller parts.

| Function | Base | Step |
|---|---|---|
| length (words) | length(ε) = 0 | length(aw) = 1 + length(w) |
| length (lists) | length([]) = 0 | length(a : L) = 1 + length(L) |
| height (trees) | height(★) = 0 | height(N(t₁,t₂)) = 1 + max(height t₁, height t₂) |
| leafcount | leafcount(★) = 1 | leafcount(N(t₁,t₂)) = leafcount t₁ + leafcount t₂ |
| add | add(m, 0) = m | add(m, n+1) = add(m, n) + 1 |
| exp | exp(m, 0) = 1 | exp(m, n+1) = m · exp(m, n) |
| listmax | listmax([n]) = n | listmax(k : (n : L)) = max(k, listmax(n : L)) |
| append ++ | [] ++ L = L | (a : L₁) ++ L = a : (L₁ ++ L) |

> [!example] Unfolding
> - add(3, 2) = add(3, 1) + 1 = add(3, 0) + 1 + 1 = 3 + 1 + 1 = **5**
> - listmax([2,6,5]) = max(2, listmax([6,5])) = max(2, max(6, listmax([5]))) = max(2, max(6, 5)) = **6**
> - [1,2] ++ [3,4,5] = 1 : ([2] ++ [3,4,5]) = 1 : (2 : ([] ++ [3,4,5])) = 1 : (2 : [3,4,5]) = **[1,2,3,4,5]**

### Insertion sort (recursive procedure)
```
isort []      = []
isort (a : L) = insert a (isort L)

insert a []      = [a]
insert a (b : L) = if a < b then a : (b : L) else b : (insert a L)
```
Sort the tail, then insert the head in the right place.

> [!example] isort [3, 1, 2]
> isort [1,2] = insert 1 (isort [2]) = insert 1 [2] = [1,2]. Then insert 3 [1,2] = 1 : insert 3 [2] = 1 : 2 : insert 3 [] = **[1,2,3]**.

### Functions on syntax (from Problem Sheet 11)
- **Free variables** of a predicate formula: fv(P(x₁,…,xₙ)) = {x₁,…,xₙ}, fv(¬p) = fv(p), fv(p □ q) = fv(p) ∪ fv(q), **fv(∀x p) = fv(∃x p) = fv(p) \ {x}**.
- **Negation normal form** nf pushes ¬ inwards: nf(¬¬p) = nf(p), nf(¬(p ∧ q)) = nf(¬p) ∨ nf(¬q), nf(¬(p ⇒ q)) = nf(p) ∧ nf(¬q), nf(¬∀x p) = ∃x nf(¬p), ….
- **Polynomial evaluation (Horner):** eval([], x) = 0, eval(a : as, x) = a + x · eval(as, x). [4, 0, −1, 2] represents 2x³ − x² + 4, and eval at 3 gives **49**.

---

## ⚠️ Common mistakes
- Missing a **base case**, so the recursion never stops (listmax has no case for [], on purpose: it's only for non‑empty lists).
- Recursing on something that isn't **smaller**.
- Treating `:` like `++`. `:` puts **one element** on the front; `++` joins **two lists**.
- height(★) is **0**, but leafcount(★) is **1**.
- Mis‑bracketing when unfolding. Keep the brackets until the very end.

## 🔗 Related
- [[L10 Inductively Defined Sets]]: BNF and inductive sets.
- [[L12 Inductive Proofs]]: proving properties of these functions (e.g. leaves = nodes + 1).
- [[L05 Functions]]: these are ordinary functions, just defined recursively.

## 🃏 Flashcards
#flashcards/CS117/inductive-data

BNF for lists of integers?::L ::= [] | n : L.
BNF for binary trees?::t ::= ★ | N(t₁, t₂).
Head and tail of [1,2,3]?::Head 1, tail [2,3].
[1,2,3] in cons notation?::1 : (2 : (3 : [])).
Recipe for defining a function on inductive data?::Define it on the base case(s), then on bigger data in terms of its value on smaller parts.
height of a tree?::height(★) = 0; height(N(t₁,t₂)) = 1 + max(height t₁, height t₂).
Definition of append ++?::[] ++ L = L; (a : L₁) ++ L = a : (L₁ ++ L).
Definition of listmax?::listmax([n]) = n; listmax(k : (n : L)) = max(k, listmax(n : L)).
Fibonacci definition?::f₀ = 0, f₁ = 1, fₙ = fₙ₋₁ + fₙ₋₂.
Factorial definition?::0! = 1; n! = n · (n−1)!.
How does insertion sort work recursively?::isort [] = []; isort (a : L) = insert a (isort L).
fv(∀x p) = ?::fv(p) \ {x}.
Four kinds of program in the simple language?::Assignment x := e, sequence p1; p2, if b then p1 else p2, while b do p.
Ancestors of a male bee n generations back?::The Fibonacci number fₙ₊₁ (1, 2, 3, 5, 8, … for n = 1, 2, 3, …).

## ✍️ Self‑test
> [!question]- 1. Define sum([]) and sum(n : L), then compute sum([4, 1, 3]).
> sum([]) = 0; sum(n : L) = n + sum(L). sum([4,1,3]) = 4 + (1 + (3 + 0)) = **8**.

> [!question]- 2. height and leafcount of N(N(★, N(★, ★)), N(★, ★))?
> height = **3**, leafcount = **5**.

> [!question]- 3. Define reverse on lists using ++.
> rev([]) = []; rev(a : L) = rev(L) ++ [a].

> [!question]- 4. F(f, []) = [f(42)], F(f, x : xs) = f(x) : F(f, xs). With f(n) = n + 1, what is F(f, [1,2,3])?
> f(1) : f(2) : f(3) : [f(42)] = **[2, 3, 4, 43]**. (This was a weekly quiz question.)

> [!question]- 5. Compute fv(∀z (P(x, z) ∨ ∃x Q(w, x, z))).
> ({x, z} ∪ ({w, x, z} \ {x})) \ {z} = **{x, w}**.

> [!question]- 6. Define upto(n) = [0, 1, …, n] recursively.
> upto(0) = [0]; upto(n+1) = upto(n) ++ [n+1].

> [!question]- 7. Compute 5! by unfolding and f₈ from the Fibonacci definition.
> 5! = 120. f₈ = **21**.
