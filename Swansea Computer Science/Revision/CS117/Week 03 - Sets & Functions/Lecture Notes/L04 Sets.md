---
module: CS117
week: 3
lecture: 4
title: Sets – notation, subsets, Venn diagrams, operations, powerset
sources: [04 Sets (annotated slides), Problem Sheet 4, Problem Sheet 5]
tags: [CS117, CS117/week3, sets, revision]
---

# L04 · Sets

> [!summary] In one minute
> A **set** is a collection of objects (its **elements**), with **no order and no repeats**: {3,7,14} = {7,14,3,7,3}. Write sets by **listing** ({1,3,5}) or with **set‑builder notation** {x : x has property P}. **x ∈ A** means x is a member; **A ⊆ B** means every element of A is in B; **A ⊂ B** is a *proper* subset (A ⊆ B and A ≠ B). Operations: **union** A ∪ B (or), **intersection** A ∩ B (and), **difference** A \ B (in A, not B), **complement** Ā = U \ A (not, relative to the universe U). The **powerset** P(A) is the set of *all* subsets of A, and |P(A)| = 2^|A|. **Inclusion–exclusion:** |A ∪ B| = |A| + |B| − |A ∩ B|. Venn diagrams let you check arguments about "all/some/no".

**Module:** [[CS117 Overview]] · **Prev:** [[L03 Propositional Logic III]] · **Next:** [[L05 Functions]] · **Practice:** [[CS117 W03 Practice - Sets & Functions]]

---

## 1. What a set is
- A **set** is a collection of objects which usually share a property (students on a module, beaches on Gower, programs in a library).
- The objects are its **elements** or **members**.
- The **cardinality** |A| is the number of elements. |{3,7,13}| = 3.

### Two ways to write a set
| Style | Example | When to use |
|---|---|---|
| Listing (roster) | {red, blue, yellow}, {1, 3, 5, …, 99} | Small or obviously patterned sets |
| Set‑builder | {x : x is a prime number} | Anything where "…" would be ambiguous |

Read `{x : P(x)}` as "the set of all x such that P(x)".

### Standard sets (learn these symbols)
| Symbol | Set | Notes |
|---|---|---|
| ∅ = {} | empty set | 0 elements |
| 𝔹 = {0, 1} | bits | |
| ℕ = {0, 1, 2, …} | natural numbers | **In this module ℕ starts at 0** |
| ℤ = {…, −2, −1, 0, 1, 2, …} | integers | |
| ℚ = {m/n : m, n ∈ ℤ, n ≠ 0} | rationals | |
| ℝ | reals | 3.14159…, √2 |

> [!warning] ∅ is not {∅}
> ∅ has **zero** elements. {∅} has **one** element (which happens to be the empty set). A box with an empty box inside isn't empty.

> [!example] Write explicitly (lecture exercise)
> - {x : x is an odd integer with 0 < x < 8} = **{1, 3, 5, 7}**
> - {p : p is an even prime} = **{2}**
> - {x : x is a day of the week not containing the letter n} = **{Tuesday, Thursday, Friday, Saturday}**
> - {d : d is a nephew of Donald Duck} = **{Huey, Dewey, Louie}** (slides use the German names Tick, Trick, Track)

## 2. Membership and equality
- **x ∈ A**: x is an element of A. **x ∉ A** is the same as ¬(x ∈ A).
- 7 ∈ {3, 7, 14}; Felix ∈ {Joel, Felix, Oskar}; 8 ∉ {3, 7, 14}.
- **Equality:** A = B iff they have exactly the same elements, i.e. for every x, x ∈ A ⇔ x ∈ B.
- Order and repetition **don't matter**: {3, 7, 14} = {7, 14, 3, 7, 3}.

> [!example] Membership vs subset (lecture exercise)
> | Statement | True? | Why |
> |---|---|---|
> | 2 ∈ {1,2,3} | ✅ | 2 is listed |
> | {2} ∈ {1,2,3} | ❌ | the *set* {2} is not one of the elements 1, 2, 3 |
> | {2} ∈ {{1},{2},{3}} | ✅ | {2} is literally an element |
> | ∅ ∈ {} | ❌ | {} has no elements at all |
> | ∅ ∈ {∅} | ✅ | its only element is ∅ |

> [!example] Which sets are equal?
> A = {1, {1,2}}, B = {1, {2}}, C = {1, {1}}, D = {{1,1}, 1}, E = {{2,1}, 1}
> - {1,1} = {1}, so **D = {{1}, 1} = C**.
> - {2,1} = {1,2}, so **E = A**.

## 3. Subsets
- **A ⊆ B** ("A is a subset of B", "B contains A", B ⊇ A) iff every element of A is in B: ∀x (x ∈ A ⇒ x ∈ B).
- **A ⊄ B**: some element of A is not in B.
- **A ⊂ B** (proper subset): A ⊆ B and A ≠ B.
- Chain: ∅ ⊂ 𝔹 ⊂ ℕ ⊂ ℤ ⊂ ℚ ⊂ ℝ.
- Examples: {2} ⊆ {1,2,3}; {1,2,3} ⊄ {{1},{2},{3}} (1 is not an element on the right); {1,2} ⊂ {1,2,3}.

**Properties of ⊆** (for any sets in universe U):
- ∅ ⊆ A ⊆ U (∅ is the smallest set, U the largest).
- **Reflexive:** A ⊆ A.
- **Antisymmetric:** A ⊆ B and B ⊆ A ⇒ A = B. *This is how you prove two sets equal.*
- **Transitive:** A ⊆ B and B ⊆ C ⇒ A ⊆ C.

## 4. Venn diagrams
- Draw a rectangle for the **universe of discourse U**, circles for sets.
- Lecture example: U = {1..10}, X = {1,2,3,4,5}, Y = {2,3,4}, Z = {3,4,5,6}.
  - Y ⊆ X, and in fact Y ⊂ X (1 ∈ X but 1 ∉ Y).
  - X ⊄ Z and Z ⊄ X; Y ⊄ Z and Z ⊄ Y.

### Checking arguments with Venn diagrams
- **Valid:** "Some animals are mammals. All mammals lay eggs. ∴ Some animals lay eggs." Draw Mammals *inside* Egg‑layers. The animal that's a mammal is forced into Egg‑layers.
- **Invalid:** "Some animals are mammals. Some mammals lay eggs. ∴ Some animals lay eggs." You can draw the animal–mammal dot *outside* the egg‑layer part. One drawing where premises hold and conclusion fails = invalid.
- **Lewis Carroll crocodile puzzle:** Babies ⊆ Illogical ⊆ Despised, and Crocodile‑managers ∩ Despised = ∅. So Babies ∩ Crocodile‑managers = ∅: **no baby can manage a crocodile**.
- **Oceans/ponds:** "All oceans are full of water. No ponds are oceans. ∴ No ponds are full of water." **Invalid.** Ponds can sit in the "water" circle outside "oceans".

## 5. Set operations
Using A = {1,2,3,4,5}, B = {2,4,6,8}, C = {3,6,9}, U = {1..9}:

| Operation | Definition | Logic link | Example |
|---|---|---|---|
| Union A ∪ B | {x : x ∈ A or x ∈ B} | ∨ | A ∪ B = {1,2,3,4,5,6,8} |
| Intersection A ∩ B | {x : x ∈ A and x ∈ B} | ∧ | A ∩ B = {2,4}; A ∩ B ∩ C = ∅ |
| Difference A \ B | {x : x ∈ A and x ∉ B} | A ∧ ¬B | A \ B = {1,3,5}; B \ A = {6,8} |
| Complement Ā | {x ∈ U : x ∉ A} = U \ A | ¬ | Ā = {6,7,8,9}; C̄ = {1,2,4,5,7,8} |

- Sets with A ∩ B = ∅ are **disjoint**.
- **Inclusion–exclusion** (finite sets): |A ∪ B| = |A| + |B| − |A ∩ B|. For three sets:
  |A ∪ B ∪ C| = |A| + |B| + |C| − |A∩B| − |A∩C| − |B∩C| + |A∩B∩C|.

> [!tip] Sets ↔ propositional logic
> Every set law is a logic law in disguise: ∪ is ∨, ∩ is ∧, complement is ¬, ⊆ is ⇒, = is ⇔. So **De Morgan**: (A ∪ B)‾ = Ā ∩ B̄ and (A ∩ B)‾ = Ā ∪ B̄. Distributivity: A ∩ (B ∪ C) = (A ∩ B) ∪ (A ∩ C).

> [!example] Lecture exercise: A = {1,3,5,7,9}, B = {3,4,5}, C = {5,6,7,8,9}, U = {1..10}
> 1. A ∩ B = **{3,5}**
> 2. (A ∩ B) ∪ C = **{3,5,6,7,8,9}**
> 3. A ∩ (B ∪ C) = A ∩ {3,4,5,6,7,8,9} = **{3,5,7,9}**
> 4. (A ∪ B) \ C = {1,3,4,5,7,9} \ C = **{1,3,4}**
> 5. (A ∪ B) ∩ C = **{5,7,9}**
> (2) and (3) differ, so brackets matter.

## 6. Powerset
- **P(A)** = {X : X ⊆ A}, the set of all subsets of A. So X ∈ P(A) ⇔ X ⊆ A.
- P({0,1}) = {∅, {0}, {1}, {0,1}}.
- Always ∅ ∈ P(A) and A ∈ P(A).
- **|P(A)| = 2^|A|**: each element is either in or out of a subset, 2 choices each.
- P(∅) = {∅} (one element!), P(P(∅)) = {∅, {∅}}.

## 7. Cartesian products and tuples
- **A × B** = {(a, b) : a ∈ A, b ∈ B}, the set of **ordered pairs**.
- Order matters in a pair: (1,2) ≠ (2,1), unlike {1,2} = {2,1}.
- |A × B| = |A| · |B|. Generalises to n‑tuples A₁ × … × Aₙ, and Aⁿ = A × … × A.
- Example: {a,b} × {1,2,3} = {(a,1),(a,2),(a,3),(b,1),(b,2),(b,3)}, 6 pairs.
- (Problem sheet) Pairs can be *encoded* as sets with the **Kuratowski** definition (a, b) = {{a}, {a, b}}.

## 8. Russell's paradox (why "any collection is a set" breaks)
Let R = {x : x ∉ x}. Is R ∈ R? If yes, then by its definition R ∉ R. If no, then R satisfies the property so R ∈ R. Contradiction both ways, so not every property defines a set. (The barber who shaves everyone who doesn't shave themselves is the same puzzle.)

---

## ⚠️ Common mistakes
- Mixing up **∈** and **⊆**. 2 ∈ {1,2,3} but {2} ⊆ {1,2,3}. "Is it an element, or a set of elements?"
- Thinking ∅ = {∅}, or saying |P(∅)| = 0. It's 1.
- Forgetting complement is **relative to U**. Always check what U is.
- Treating A \ B as symmetric: A \ B ≠ B \ A in general.
- Counting repeated elements: |{1,1,2}| = 2.
- Writing (a, b) when you mean {a, b}, or vice versa.
- In Venn‑diagram arguments, "some" means *at least one exists*. Mark it with a dot, and check whether you are *forced* to put it in a region.

## 🔗 Related
- [[L01 Propositional Logic I]] and [[L03 Propositional Logic III]]: set laws mirror logic laws.
- [[L05 Functions]]: functions are built from sets of pairs.
- [[L07 Relations]]: a relation is a subset of A × B.
- [[L09 Predicate Logic]]: ∀ and ∃ make the set definitions precise.

## 🃏 Flashcards
#flashcards/CS117/sets

What does |A| mean?::The cardinality (number of elements) of set A.
What is set‑builder notation {x : P(x)}?::The set of all x that satisfy property P.
Is {3,7,14} = {7,14,3,7,3}?::Yes. Order and repetition don't matter in sets.
What is ℕ in CS117?::{0, 1, 2, 3, …}, the natural numbers starting from 0.
Difference between ∅ and {∅}?::∅ has 0 elements; {∅} has 1 element (the empty set).
Define A ⊆ B.::Every element of A is an element of B: ∀x (x ∈ A ⇒ x ∈ B).
Define proper subset A ⊂ B.::A ⊆ B and A ≠ B.
How do you prove A = B using subsets?::Show A ⊆ B and B ⊆ A (antisymmetry).
Define A ∪ B.::{x : x ∈ A or x ∈ B}.
Define A ∩ B.::{x : x ∈ A and x ∈ B}.
Define A \ B.::{x : x ∈ A and x ∉ B}.
Define the complement Ā.::U \ A, everything in the universe not in A.
Inclusion–exclusion for two sets?::|A ∪ B| = |A| + |B| − |A ∩ B|.
What is P(A)?::The powerset: the set of all subsets of A.
|P(A)| if |A| = n?::2ⁿ.
What is P(∅)?::{∅}, which has one element.
Define A × B.::{(a, b) : a ∈ A, b ∈ B}, ordered pairs; |A × B| = |A|·|B|.
De Morgan's law for sets?::(A ∪ B)‾ = Ā ∩ B̄ and (A ∩ B)‾ = Ā ∪ B̄.
State Russell's paradox.::R = {x : x ∉ x}. R ∈ R ⇔ R ∉ R, a contradiction, so not every property defines a set.
What are disjoint sets?::Sets with empty intersection, A ∩ B = ∅.

## ✍️ Self‑test
> [!question]- 1. Is {1} ∈ {1, {1}}? Is {1} ⊆ {1, {1}}?
> **Both true.** {1} is listed as an element, and the element 1 of {1} is also in the set.

> [!question]- 2. List P({a, b, c}). How many elements?
> ∅, {a}, {b}, {c}, {a,b}, {a,c}, {b,c}, {a,b,c}. **8 = 2³**.

> [!question]- 3. U = {1..10}, A = {2,4,6,8,10}, B = {1,2,3,4}. Find Ā ∩ B and (A ∪ B)‾.
> Ā = {1,3,5,7,9}, so Ā ∩ B = **{1,3}**. A ∪ B = {1,2,3,4,6,8,10}, complement **{5,7,9}**.

> [!question]- 4. 30 students: 18 take Java, 15 take Python, 7 take both. How many take neither?
> |J ∪ P| = 18 + 15 − 7 = 26, so **4** take neither.

> [!question]- 5. Is the argument valid? "All cats are mammals. Some pets are cats. ∴ Some pets are mammals."
> **Valid.** The pet that is a cat lies inside Cats ⊆ Mammals.

> [!question]- 6. Find {1,2} × {x, y}. Is it equal to {x, y} × {1,2}?
> {(1,x),(1,y),(2,x),(2,y)}. **No**: the pairs are in the other order, e.g. (x,1) ≠ (1,x).

> [!question]- 7. True or false: A \ (B ∪ C) = (A \ B) ∩ (A \ C).
> **True** (De Morgan): x ∈ A and not (x ∈ B or x ∈ C) ⇔ (x ∈ A and x ∉ B) and (x ∈ A and x ∉ C).

> [!question]- 8. What is |P(P({a}))|?
> P({a}) has 2 elements, so P(P({a})) has **2² = 4**: ∅, {∅}, {{a}}, {∅, {a}}.
