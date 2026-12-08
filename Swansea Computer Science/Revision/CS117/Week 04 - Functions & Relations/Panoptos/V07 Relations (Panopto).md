---
module: CS117
week: 4
lecture: V07
title: "Relations: n-ary relations, binary relations, source and sink, diagrams, set operations, inverse, functions as relations, composition"
source: Pre-recorded video "Video - 07 - Relations" (~5 min). Transcribed locally with Whisper
tags: [CS117, CS117/week4, panopto, relations, composition, inverse, revision]
---

# V07 · Relations (video notes)

> [!summary] In one minute
> A **relation** generalises a function: one element can be related to **many** others, or to **none**. An **n-ary relation** is a **subset of a Cartesian product** `A₁ × … × Aₙ`. For example, `Mark(x, y, z)` (student x scored z on course y) is a subset of `S × C × G`. A **binary relation** `R ⊆ A × B` goes **from A (the source) to B (the sink)**. It's usually written in infix, `x R y`. If A = B, it's a relation **on A**. You can draw one as **arrows** from source to sink. Relations are sets, so **set operations apply**: Parent = Father ∪ Mother, and Father = Parent − Mother. The **inverse** `R⁻¹ ⊆ B × A` reverses each pair: the inverse of `≤` is `≥`, and the inverse of Parent is Child. **A function's graph is a relation**, and a relation that maps each source element to **exactly one** sink element **is** a function. **Composition:** if `x R y` and `y S z`, then `x (S ∘ R) z`. For example, **Grandfather = Parent ∘ Father**. **Order matters**: a father of a parent is not the same as a parent of a father.

**Lecture notes:** [[L07 Relations]] · **Prev video:** [[V06 Properties of Functions (Panopto)]] · **Next video:** [[V08 Properties of Relations (Panopto)]] · **Transcript:** [[transcripts/Video - 07 - Relations|Video 07 transcript]]

---

## 1. From functions to relations `[00:00]`
- A function relates each input to **exactly one** output. A relation can relate an element to **several** others, or to **none**.
- **Relations are defined by predicates.** The 3-place predicate `Mark(x, y, z)` means "student x ∈ S, on course y ∈ C, scored grade z ∈ G". Its **truth set** (the triples that make it true) is a subset of **S × C × G**.
- **An n-ary relation is a subset of a Cartesian product of n sets.**

## 2. Binary relations `[01:00]`
- These are the most common kind, and are written **infix**: `x R y` means `(x, y) ∈ R`. They are used for **orderings, equivalences and functions**.
- `R ⊆ A × B` is a relation **from A to B**. **A is the source** and **B is the sink**. If `R ⊆ A × A`, it's a relation **on A**.
- **Diagram:** draw the source on the left and the sink on the right, with an **arrow x → y for each pair**. If the source and sink are the same set, draw it **once**.
- **Example: Likes ⊆ Children × Flavours**, where (x, y) ∈ Likes if child x likes flavour y. One child may like several flavours, or none.

## 3. Set operations on relations `[02:04]`
Relations are sets of pairs, so ∪, ∩ and − all work. For relations on People:
- **Parent = Father ∪ Mother**
- **Father = Parent − Mother**

## 4. The inverse (converse) `[02:50]`
**`R⁻¹ = {(y, x) | (x, y) ∈ R}`**, which goes from B to A.
| R | R⁻¹ |
|---|---|
| `≤` | `≥` |
| Parent | Child |

## 5. Functions as relations `[03:20]`
- **The graph of a function is a binary relation.**
- Conversely, a relation that maps **each source element to exactly one sink element** defines a function.
- For any relation:
  - its **domain** is the set of source elements related to *something*.
  - its **range** is the set of sink elements that *something* is related to.
- For a function's graph, these coincide with the function's own domain and range.

> [!note] Wording in the video
> The video calls the second set the relation's "co-domain", but its definition (and the next sentence) is the **range**: the sink elements that are actually hit.

## 6. Composition `[04:07]`
If `R` goes from A to B and `S` goes from B to C, then **`S ∘ R` goes from A to C**: `x (S ∘ R) z` ⇔ there is some y with `x R y` and `y S z`. **R is applied first**, the same convention as `g ∘ f` for functions.
- **Grandfather = Parent ∘ Father**: x is a *father* of y, and y is a *parent* of z.
- **Father ∘ Parent** means x is a parent of y, and y is the father of z. So x is a **paternal grandparent** of z, which is **a different relation**.
- **Composition is not commutative.**

## Quick self-test
1. What is a ternary relation on S, C, G? → **A subset of S × C × G.**
2. What are the source and sink of R ⊆ A × B? → **A and B.**
3. Express Mother using Parent and Father. → **Parent − Father**
4. What is the inverse of `<`? → **`>`**
5. When is a relation from A to B a function? → **When every element of A is related to exactly one element of B.**
6. What does `x (S ∘ R) z` mean? → **There is some y with x R y and y S z.**
7. Is Parent ∘ Father = Father ∘ Parent? → **No. Grandfather vs paternal grandparent.**
