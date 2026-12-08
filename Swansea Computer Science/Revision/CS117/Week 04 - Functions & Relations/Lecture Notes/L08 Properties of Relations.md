---
module: CS117
week: 4
lecture: 8
title: Properties of Relations – reflexive, symmetric, transitive, orders, equivalences, partitions
sources: [08 Properties of Relations (annotated slides)]
tags: [CS117, CS117/week4, relations, orders, equivalence, revision]
---

# L08 · Properties of Relations

> [!summary] In one minute
> For a relation R on a set A: **reflexive** (everything relates to itself), **irreflexive** (nothing does), **symmetric** (x R y ⇒ y R x), **antisymmetric** (x R y and y R x ⇒ x = y), **transitive** (x R y and y R z ⇒ x R z). A **partial order** is reflexive + antisymmetric + transitive (e.g. ≤, ⊆). A **total order** is a partial order where any two elements are comparable (≤ on ℤ). An **equivalence relation** is reflexive + symmetric + transitive (e.g. =, same birth month, same parity). Equivalence relations and **partitions** are the same thing: the blocks are the **equivalence classes** [x] = {y : x R y}.

**Module:** [[CS117 Overview]] · **Prev:** [[L07 Relations]] · **Next:** [[L09 Predicate Logic]] · **Practice:** [[CS117 W04 Practice - Functions & Relations]]

---

## 1. The five properties
| Property | Formula | In the arrow diagram |
|---|---|---|
| **Reflexive** | ∀x ∈ A (x R x) | a loop on **every** node |
| **Irreflexive** | ∀x ∈ A ¬(x R x) | **no** loops at all |
| **Symmetric** | ∀x, y ((x R y) ⇒ (y R x)) | every arrow has a return arrow |
| **Antisymmetric** | ∀x, y ((x R y ∧ y R x) ⇒ x = y) | no two‑way arrows between **different** nodes |
| **Transitive** | ∀x, y, z ((x R y ∧ y R z) ⇒ x R z) | every two‑step path has a shortcut |

> [!warning] These are not opposites
> - Not reflexive ≠ irreflexive. A relation with *some* loops is neither.
> - Symmetric and antisymmetric can both hold (e.g. = or ∅), or neither.
> - Symmetric/antisymmetric/transitive are "if…then" rules. If the "if" never happens they hold **vacuously** (∅ is symmetric, antisymmetric and transitive).

### Lecture table
| | = | < | ≤ | sibling |
|---|---|---|---|---|
| reflexive | YES | NO | YES | NO |
| irreflexive | NO | YES | NO | YES |
| symmetric | YES | NO | NO | YES |
| antisymmetric | YES | YES | YES | NO |
| transitive | YES | YES | YES | NO* |

\*Sibling isn't transitive: x sib y and y sib x, but x is not their own sibling.

> [!example] Lecture exercise: A = {cat, dog, bird, rat}, x R y iff x and y share a letter
> - Reflexive **yes** (every word shares letters with itself).
> - Symmetric **yes** (sharing is mutual).
> - Irreflexive **no**. Antisymmetric **no** (cat R rat and rat R cat, but cat ≠ rat).
> - Transitive **no**: dog R bird (d) and bird R rat (r), but dog and rat share nothing.

> [!example] is‑an‑ancestor‑of
> Not reflexive, **irreflexive** (no one is their own ancestor), not symmetric, **antisymmetric** (vacuously: never both ways), **transitive**.

## 2. Orders
- **Partial order:** reflexive, antisymmetric, transitive.
- **Total (linear) order:** a partial order where every pair is comparable: ∀x, y (x R y ∨ y R x).

| Relation | Partial order? | Total? |
|---|---|---|
| = on ℤ | ✅ | ❌ (1 and 2 aren't related) |
| ≤ on ℤ | ✅ | ✅ |
| < on ℤ | ❌ (not reflexive) | ❌ |
| ⊆ on sets | ✅ | ❌ ({1} and {2} are incomparable) |
| divides on ℕ | ✅ | ❌ (2 and 3) |

> [!example] Lecture exercise on ℕ
> - Identity I = {(n, n)}: partial order ✅, total ❌.
> - Universal U = ℕ × ℕ: not antisymmetric (1 U 2, 2 U 1), so **not** a partial order.
> - Parity P = {(m, n) : m ≡ n (mod 2)}: not antisymmetric (0 P 2, 2 P 0), so **not** a partial order.

## 3. Equivalence relations
- **Equivalence relation:** reflexive, symmetric, transitive. "Is the same as, in some respect."
- Examples: = on ℤ; same‑month‑of‑birth on people; parity (m ≡ n mod 2); I; U.
- Non‑examples: ≤ (not symmetric); < (not symmetric or reflexive); ⊆ (not symmetric).

> [!example] Parity is an equivalence (from the annotated slides)
> - Reflexive: n − n = 0 is divisible by 2.
> - Symmetric: if 2 | m − n then 2 | n − m = −(m − n).
> - Transitive: if 2 | m − n and 2 | n − k then 2 | (m − n) + (n − k) = m − k.

## 4. Partitions and equivalence classes
- A **partition** of A is a collection {Aᵢ : i ∈ I} of **non‑empty**, **pairwise disjoint** subsets that **cover** A:
  - Aᵢ ∩ Aⱼ = ∅ for i ≠ j, and
  - ∀x (x ∈ A ⇔ ∃i x ∈ Aᵢ).
  Each Aᵢ is a **block**.
- Over A = {1,2,3,4}: {{1,2},{3,4}} and {{1,3,4},{2}} **are** partitions; {{1},{3,4}} (misses 2) and {{1,2},{2,3,4}} (overlap) are **not**.
- **Equivalence class** of x: **[x]_R = {y ∈ A : x R y}**.
- **Key theorem:** the equivalence classes of an equivalence relation form a partition, and every partition defines an equivalence relation ("same block").
- Same‑month‑of‑birth partitions people into ≤ 12 blocks (fewer if some month is empty).
- Parity has two classes: [0] = evens, [1] = odds.
- **Refinement:** partition P refines Q if every block of P is inside some block of Q. "Same month **and** same gender" refines "same month".

> [!example] Lecture exercise: partitions of {a,b,c,d}?
> 1. {{a},{b,c},{d}} ✅ 2. {{a,c},{b,d}} ✅ 3. {{a,c},{b}} ❌ (d missing) 4. {{a,b,c,d}} ✅ 5. {{a,c},{b},{c,d}} ❌ (c twice) 6. {{a},{b},{c},{d}} ✅

> [!example] How many partitions of {1,2,3}?
> **5**: {1,2,3}; {1,2}{3}; {1,3}{2}; {2,3}{1}; {1}{2}{3}. (So there are 5 equivalence relations on a 3‑element set.)

---

## ⚠️ Common mistakes
- Treating "not symmetric" as "antisymmetric". Check each definition separately.
- Forgetting reflexive needs **every** element to have a loop; one missing loop breaks it.
- For transitivity, also check paths that go x → y → x: then x R x must hold.
- Forgetting vacuous truth: a relation with no pairs is symmetric, antisymmetric and transitive.
- Partitions: blocks must be **non‑empty**, **disjoint** and **cover everything**.
- Partial vs total: ⊆ is a partial order but **not** total.

## 🔗 Related
- [[L07 Relations]]: definitions, inverse, composition.
- [[L04 Sets]]: ⊆ is the standard example of a partial order.
- [[L09 Predicate Logic]]: the properties are ∀‑formulas.

## 🃏 Flashcards
#flashcards/CS117/relations

Reflexive?::∀x (x R x). A loop on every element.
Irreflexive?::∀x ¬(x R x). No loops at all.
Symmetric?::∀x, y (x R y ⇒ y R x).
Antisymmetric?::∀x, y (x R y ∧ y R x ⇒ x = y).
Transitive?::∀x, y, z (x R y ∧ y R z ⇒ x R z).
Partial order?::Reflexive + antisymmetric + transitive.
Total order?::A partial order where every two elements are comparable.
Equivalence relation?::Reflexive + symmetric + transitive.
Is ⊆ a total order?::No, it's a partial order; {1} and {2} are incomparable.
Is < on ℤ a partial order?::No, it isn't reflexive.
Why is sibling not transitive?::x sib y and y sib x but x is not x's own sibling.
Equivalence class [x]_R?::{y : x R y}.
Partition of A?::Non‑empty, pairwise disjoint subsets whose union is A.
Link between equivalence relations and partitions?::They correspond one‑to‑one: the equivalence classes form a partition, and "same block" is an equivalence.
How many partitions of a 3‑element set?::5.
What does it mean for partition P to refine Q?::Every block of P is a subset of some block of Q.

## ✍️ Self‑test
> [!question]- 1. On {1,2,3}, R = {(1,1),(2,2),(3,3),(1,2),(2,1)}. Which properties hold?
> Reflexive ✅, symmetric ✅, transitive ✅ (check 1→2→1 gives (1,1) ✓). So an **equivalence**, classes {1,2} and {3}. Not antisymmetric.

> [!question]- 2. Is "divides" on ℕ a partial order? A total order?
> Partial ✅: a | a; a | b ∧ b | a ⇒ a = b (in ℕ); a | b ∧ b | c ⇒ a | c. Not total: neither 2 | 3 nor 3 | 2.

> [!question]- 3. Is "x − y is divisible by 3" on ℤ an equivalence? What are the classes?
> Yes (same proof as parity). Classes [0], [1], [2]: remainders 0, 1, 2 mod 3.

> [!question]- 4. Give a relation on {1,2} that is neither reflexive nor irreflexive.
> {(1,1)}: 1 has a loop, 2 doesn't.

> [!question]- 5. Can a relation be both symmetric and antisymmetric? Example?
> Yes: = (only loops), or ∅.

> [!question]- 6. Which partition does "same first letter" give on {apple, avocado, banana, blueberry, cherry}?
> {{apple, avocado}, {banana, blueberry}, {cherry}}.

> [!question]- 7. Is "x and y share a letter" on {cat, dog, bird, rat} transitive?
> **No**: dog–bird share d, bird–rat share r, but dog and rat share nothing.
