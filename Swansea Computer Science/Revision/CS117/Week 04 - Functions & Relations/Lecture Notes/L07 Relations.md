---
module: CS117
week: 4
lecture: 7
title: Relations – n‑ary and binary relations, operations, inverse, composition
sources: [07 Relations (slides), Problem Sheet on relations]
tags: [CS117, CS117/week4, relations, revision]
---

# L07 · Relations

> [!summary] In one minute
> An **n‑ary relation** is a **subset of a Cartesian product** A₁ × … × Aₙ (a table of tuples, like a database). A **binary relation** R ⊆ A × B relates elements of A (the **source**) to B (the **sink**); write **a R b** for (a, b) ∈ R. If A = B it's a relation **on** A. Since relations are sets, you can take **∪, ∩, \\**. The **inverse** R⁻¹ = {(b, a) : (a, b) ∈ R} always exists. **Composition** S ∘ R relates a to c when there's a b with a R b and b S c. A **function** is a relation where every a is related to **exactly one** b.

**Module:** [[CS117 Overview]] · **Prev:** [[L06 Properties of Functions]] · **Next:** [[L08 Properties of Relations]] · **Practice:** [[CS117 W04 Practice - Functions & Relations]]

---

## 1. From predicates to relations
- Functions are one‑to‑one or many‑to‑one mappings. Relations are more general: "x is a parent of y", "x divides y", "student s takes course c", "student s got grade g in course c".
- A predicate's **truth set** is a relation. Mark(x, y, z) = "student x, in course y, scored grade z" gives
  **Grades = {(s, c, g) : Mark(s, c, g)} ⊆ S × C × G**, a **ternary (3‑ary)** relation.
- **n‑ary relation:** any R ⊆ A₁ × A₂ × … × Aₙ.

> [!example] A database is a relation
> The James Bond IMDb table (title, year, Bond actor, screenwriters, director) is a **5‑ary relation**:
> IMDb007 ⊆ Titles × ℕ × Names × P_fin(Names) × Names.
> Row r10 = (The Man with the Golden Gun, 1974, Roger Moore, {Richard Maibaum, Tom Mankiewicz}, Guy Hamilton).
> Note the 4th column is a **set** of names (a film can have several writers).

## 2. Binary relations
- Usually written **infix**: a R b instead of (a, b) ∈ R. E.g. x ≤ y, x = y.
- R ⊆ A × B is a relation **from A to B**: A is the **source**, B the **sink**.
- R ⊆ A × A is a relation **on A** (homogeneous).
- Used for **orders** ("a comes before b"), **equivalences** ("a is the same as b") and **functions** ("a maps to b").

> [!example] Examples
> - ≤ on ℕ = {(0,0), (0,1), (1,1), (0,2), (1,2), (2,2), …}
> - R ⊆ British people × ℕ, (b, n) ∈ R iff n is a bank account number of b (one person, many numbers; many people, none).
> - **Likes ⊆ Children × Flavours:** Joel likes mint, chocolate, coffee; Felix vanilla, cherry; Oskar vanilla, chocolate; Amanda mint, chocolate.
>   Likes = {(Joel,Mint), (Joel,Choc), (Joel,Coffee), (Felix,Vanilla), (Felix,Cherry), (Oskar,Vanilla), (Oskar,Choc), (Amanda,Mint), (Amanda,Choc)}.

### Visualising
- From A to B: draw both sets, arrows from a to b.
- On one set A: draw A once with arrows between its elements (a directed graph). E.g. ⊆ on P({a,b}) = {∅, {a}, {b}, {a,b}}: arrows ∅ → {a} → {a,b}, ∅ → {b} → {a,b}, ∅ → {a,b}, plus a loop on each.

## 3. Set operations on relations
Relations are sets of pairs, so ∪, ∩ and \\ work directly:
- **Parent = Father ∪ Mother**; **Father = Parent \\ Mother**.
- **≤ = (<) ∪ (=)**; **< = (≤) \\ (=)**; **= = (≤) ∩ (≥)**.
- (Problem sheet) LT ∪ EQ = LE, LE ∩ EQ = EQ, LE \\ LT = EQ.

## 4. Inverse relation
- **R⁻¹ = {(b, a) : (a, b) ∈ R}** ⊆ B × A. Just flip every arrow. **Always exists** (unlike inverse functions).
- (≤)⁻¹ = (≥), since x ≤ y ⇔ y ≥ x.
- Parent⁻¹ = Child.
- Likes⁻¹ ⊆ Flavours × Children: (Mint, Joel) ∈ Likes⁻¹ means "mint is liked by Joel".
- (R⁻¹)⁻¹ = R.

## 5. Functions as relations; domain and range of a relation
- The graph of f : A → B is a relation R_f where every a ∈ A is related to **exactly one** b. Conversely such a relation defines a function.
- For R ⊆ A × B:
  - **domain(R)** = {a ∈ A : ∃b (a R b)}, the elements that have at least one arrow out.
  - **range(R)** = {b ∈ B : ∃a (a R b)}, the elements that receive an arrow.
- domain(Parent) = all parents (not all humans); range(Parent) = everyone (everyone is a child of someone).

## 6. Composing relations
- For R ⊆ A × B and S ⊆ B × C:
  **S ∘ R = {(a, c) : ∃b ∈ B (a R b ∧ b S c)}** ⊆ A × C.
- Read like function composition: **R first, then S**. Follow an R‑arrow then an S‑arrow.
- Examples: Parent ∘ Parent = Grandparent. Sibling ∘ Parent… careful: (a, c) with a parent of b and b sibling of c, i.e. a is parent of c's sibling (usually a parent of c too).
- (S ∘ R)⁻¹ = R⁻¹ ∘ S⁻¹.

> [!example] Worked composition
> A = {1,2,3}. R = {(1,2), (2,3)}, S = {(2,1), (3,3)}.
> S ∘ R: 1 R 2, 2 S 1 ⇒ (1,1). 2 R 3, 3 S 3 ⇒ (2,3). So **S ∘ R = {(1,1), (2,3)}**.
> R ∘ S: 2 S 1, 1 R 2 ⇒ (2,2). 3 S 3, 3 R ? none. So **R ∘ S = {(2,2)}**. Not equal: composition isn't commutative.

---

## ⚠️ Common mistakes
- Order in **S ∘ R**: R happens **first**.
- Thinking every relation is a function. Relations can be one‑to‑many and can leave elements unrelated.
- Confusing **inverse relation** (flip arrows, always exists) with **inverse function** (needs a bijection).
- Forgetting the domain of a relation only contains elements with an outgoing arrow.
- Mixing up tuples and sets in database relations: a column can itself hold a set.

## 🔗 Related
- [[L04 Sets]]: Cartesian products.
- [[L05 Functions]]: functions are special relations.
- [[L08 Properties of Relations]]: reflexive, symmetric, transitive, orders and equivalences.
- [[L09 Predicate Logic]]: predicates and their truth sets.

## 🃏 Flashcards
#flashcards/CS117/relations

What is an n‑ary relation?::A subset of a Cartesian product A₁ × … × Aₙ.
What does a R b mean?::(a, b) ∈ R.
Source and sink of R ⊆ A × B?::Source A, sink B.
Define R⁻¹.::{(b, a) : (a, b) ∈ R}; flip every pair.
Inverse of ≤?::≥.
Inverse of Parent?::Child.
Define S ∘ R.::{(a, c) : ∃b (a R b ∧ b S c)}; R first, then S.
Parent ∘ Parent = ?::Grandparent.
domain(R) for a relation?::{a : ∃b (a R b)}, elements with at least one outgoing arrow.
When is a relation R ⊆ A × B (the graph of) a function?::When every a ∈ A is related to exactly one b ∈ B.
Express < using ≤ and =.::< = (≤) \ (=).
Express Father using Parent and Mother.::Father = Parent \ Mother.
(S ∘ R)⁻¹ = ?::R⁻¹ ∘ S⁻¹.

## ✍️ Self‑test
> [!question]- 1. On {a, b}: R = {(a,a), (a,b)}, S = {(b,a)}. Find R⁻¹, R ∪ S, R ∩ S, R \ S, S ∘ R and R ∘ S.
> R⁻¹ = {(a,a), (b,a)}. R ∪ S = {(a,a), (a,b), (b,a)}. R ∩ S = ∅. R \ S = R.
> S ∘ R: a R b, b S a ⇒ (a,a). So {(a,a)}.
> R ∘ S: b S a, a R a ⇒ (b,a); a R b ⇒ (b,b). So {(b,a), (b,b)}.

> [!question]- 2. Using Likes, what is domain(Likes⁻¹)?
> All flavours that someone likes: {Mint, Vanilla, Chocolate, Cherry, Coffee}, i.e. range(Likes).

> [!question]- 3. Is Likes the graph of a function Children → Flavours?
> No. Joel likes three flavours.

> [!question]- 4. Write LE \ LT and LE ∩ EQ in simpler terms.
> Both are **EQ** (=).

> [!question]- 5. What is Child ∘ Parent? (Parent first, then Child.)
> a Parent b and b Child c, i.e. c is a parent of b too: a and c are both parents of the same person. That includes (a, a) and "co‑parents".

> [!question]- 6. How many binary relations are there on a 3‑element set?
> A × A has 9 pairs, each in or out: 2⁹ = **512**.
