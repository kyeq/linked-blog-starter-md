---
module: CS117
week: 4
lecture: V08
title: "Properties of relations: reflexive, irreflexive, symmetric, antisymmetric, transitive; partial & total orders; equivalence relations, partitions, refinement"
source: Pre-recorded video "Video - 08 - Properties of Relations" (~2.5 min). Transcribed locally with Whisper
tags: [CS117, CS117/week4, panopto, relations, partial-order, equivalence-relation, partition, revision]
---

# V08 · Properties of Relations (video notes)

> [!summary] In one minute
> For a binary relation R **on a set A**:
> - **Reflexive**: every x has x R x.
> - **Irreflexive**: no x has x R x.
> - **Symmetric**: x R y implies y R x.
> - **Antisymmetric**: x R y and y R x imply x = y.
> - **Transitive**: x R y and y R z imply x R z.
>
> A **partial order** is **reflexive + antisymmetric + transitive** (e.g. ≤, ⊆). A **total order** is a partial order in which **any two elements are comparable** (≤ on ℕ is; ⊆ isn't). An **equivalence relation** is **reflexive + symmetric + transitive**, e.g. "born in the same month". **Equivalence relations correspond exactly to partitions:** the **blocks / equivalence classes** are disjoint and together cover the set. One partition is a **refinement** of another if every block of the first lies inside some block of the second. For example, "same month *and* same gender" refines "same month".

**Lecture notes:** [[L08 Properties of Relations]] · **Prev video:** [[V07 Relations (Panopto)]] · **Next video:** [[V09 Predicate Logic (Panopto)]] · **Transcript:** [[transcripts/Video - 08 - Properties of Relations|Video 08 transcript]]

> [!warning] Two slips in the audio
> - The video says a partial order is "reflexive, **symmetric** and transitive". It should be **antisymmetric**.
> - It also says "a **partial** order is a **total** order in which…", which has them the wrong way round. **A total order is a partial order in which any two elements are related.**
>
> Both are corrected in the notes below.

---

## 1. Properties `[00:00]`
| Property | Definition | ✅ Example | ❌ Non-example |
|---|---|---|---|
| **Reflexive** | ∀x. x R x | `≤`, `=`, ⊆ | `<` |
| **Irreflexive** | ∀x. ¬(x R x) | `<`, "is parent of" | `≤` |
| **Symmetric** | x R y → y R x | `=`, "is sibling of", "same month as" | `≤` |
| **Antisymmetric** | x R y ∧ y R x → x = y | `≤`, ⊆ | "same month as" |
| **Transitive** | x R y ∧ y R z → x R z | `≤`, `<`, ⊆, `=` | "is parent of" |

- **Irreflexive** is **not** the same as "not reflexive". A relation can be neither: relating only some elements to themselves.
- A relation can be **both** symmetric and antisymmetric, e.g. `=`, or the empty relation.

## 2. Orders `[01:00]`
| | Definition | Examples |
|---|---|---|
| **Partial order** | **reflexive + antisymmetric + transitive** | `≤` on ℕ, `⊆` on 𝒫(A), "divides" on ℕ |
| **Total (linear) order** | a partial order where **every pair is comparable**: x R y or y R x | `≤` on ℕ/ℤ/ℝ. **⊆ is not total**: `{1}` and `{2}` are incomparable |

## 3. Equivalence relations and partitions `[01:20]`
- **Equivalence relation** = **reflexive + symmetric + transitive**.
- **Example:** "same month of birth". It partitions people into **12 groups**.
- **Partition** of A: a collection of **non-empty, pairwise disjoint subsets** (**blocks**) whose **union is A**.
- **The correspondence works both ways:**
  - **partition → equivalence relation:** x ~ y ⇔ x and y are in the same block.
  - **equivalence relation → partition:** the blocks are the **equivalence classes** `[x] = {y | x ~ y}`.

## 4. Refinement `[02:05]`
- Partition P₁ **refines** P₂ if **every block of P₁ is a subset of some block of P₂**. It's a finer split.
- **Example:** "same month *and* same gender" refines "same month", because each month block is split further by gender.

## Quick self-test
1. Is `<` on ℕ reflexive? Irreflexive? Transitive? → **No. Yes. Yes.**
2. What are the three properties of a partial order? → **Reflexive, antisymmetric, transitive.**
3. Is ⊆ on 𝒫({1, 2}) a total order? → **No. {1} and {2} are incomparable.**
4. What are the three properties of an equivalence relation? → **Reflexive, symmetric, transitive.**
5. What are the equivalence classes of "same parity" on ℤ? → **The evens and the odds.**
6. What defines a partition? → **Non-empty, pairwise disjoint blocks whose union is the whole set.**
7. Does {{1}, {2}, {3, 4}} refine {{1, 2}, {3, 4}}? → **Yes.**
