---
module: CS117
week: 5
lecture: R10
title: "Live lecture: quiz review (composition of relations, equivalence relations); proving deductions in predicate logic; modelling with binary predicates; quantifier rules towards prenex normal form"
source: Panopto recording "Recording - 10 - Modelling in Predicate Logic, Rules for Quantifiers" (~47 min, Eike Neumann). Transcribed locally with Whisper
tags: [CS117, CS117/week5, panopto, predicate-logic, quantifiers, relations, prenex-normal-form, revision]
---

# R10 · Modelling in Predicate Logic & Rules for Quantifiers (live lecture notes)

> [!summary] In one minute
> **Quiz review.** On ℕ:
> - **`< ∘ <` ≠ `<`**. It's `{(x, z) | x + 1 < z}`, because there's nothing strictly between x and x + 1. (On ℚ or ℝ the two *would* be equal.)
> - **`≤ ∘ ≤ = ≤`**.
> - **`(≤)ᶜ ∘ ≤ = ℕ × ℕ`**: every pair is related.
> - "Share a common **mother**" is an equivalence relation. "Share a common **parent**" isn't transitive. "Share a common **child**" isn't even reflexive.
>
> **Proving deductions in predicate logic:** (1) choose atomic predicates for the things being quantified over, (2) translate the premises and conclusion, (3) prove. **To prove ∀x (A → B):** take an **arbitrary x**, **assume A**, then chain the instantiated premises to reach B. **An ∃ in a premise gives you a witness to use. An ∃ in the goal means you must supply a witness.** For "horse heads are animal heads", use a **binary predicate** `Head(x, y)`.
>
> **Quantifier laws:**
> - **∀ distributes over ∧. ∃ distributes over ∨.** The other two only go **one way**.
> - **A quantifier can move across → into the conclusion unchanged.** Moving it **out of the premise flips it**: `(∃x P(x)) → Q ≡ ∀x (P(x) → Q)`.
> - These laws let you pull every quantifier to the front, giving **prenex normal form**.

**Lecture notes:** [[L09 Predicate Logic]] · **Video:** [[V09 Predicate Logic (Panopto)]] · **Prev live lecture:** [[R06 Functions, Graphs (Panopto)]] · **Next live lecture:** [[R11 Inductively Defined Subsets of the Natural Numbers (Panopto)]] · **Transcript:** [[transcripts/Recording - 10 - Modelling in Predicate Logic, Rules for Quantifiers|Recording 10 transcript]]

---

## 1. Quiz review `[00:00]`
### Composing order relations on ℕ
Recall `x (S ∘ R) z ⇔ ∃y (x R y ∧ y S z)`.

| Composition | Result | Why |
|---|---|---|
| `≤ ∘ ≤` | **`≤`** | ⊆ holds by **transitivity**. ⊇ holds because x ≤ x ≤ z (take y = x, **reflexivity**) |
| `< ∘ <` | **`{(x, z) | x + 1 < z}`, which is strictly smaller than `<`** | ⊆ `<` by transitivity. But **x < x + 1 has no y with x < y < x + 1** in ℕ. (On ℚ/ℝ, which are *dense*, `< ∘ < = <`) |
| `(≤)ᶜ ∘ ≤`, i.e. x ≤ y and y > z | **ℕ × ℕ (everything)** | for any x, z take y = max(x, z + 1) |

> [!tip]
> **`R ∘ R ⊆ R` is exactly transitivity.** Equality needs more: for example, reflexivity, or density.

### Equivalence relations (reflexive + symmetric + transitive)
| Relation on people | R | S | T | Equivalence? |
|---|---|---|---|---|
| x and y share a common **mother** | ✅ | ✅ | ✅ (there's only one mother) | **✅** |
| x and y share a common **parent** | ✅ | ✅ | ❌ (x and y share a mother, y and z share a father) | ❌ |
| x and y share a common **child** | ❌ (childless people) | ✅ | ❌ | ❌ |

## 2. Semantics: an informal note `[16:29]`
Propositional logic got a full formal semantics (truth tables). **Predicate logic's semantics stay informal here**: "if you think deeply about it, it very quickly gets really wild".

## 3. Proving a deduction: Lewis Carroll's crocodiles `[17:30]`
**The method:** pick predicates → translate → prove. (Translating isn't algorithmic, and unlike propositional logic there's **no general decision algorithm**.)
- Predicates: `B(x)` x is a baby, `I(x)` illogical, `D(x)` despised, `M(x)` can manage a crocodile.

| English | Predicate logic |
|---|---|
| (1) All babies are illogical | `∀x (B(x) → I(x))` |
| (2) Nobody is despised who can manage a crocodile | `∀x (M(x) → ¬D(x))` ≡ (contrapositive) `∀x (D(x) → ¬M(x))` |
| (3) Illogical persons are despised | `∀x (I(x) → D(x))` |
| ∴ No baby can manage a crocodile | `¬∃x (B(x) ∧ M(x))` ≡ `∀x ¬(B(x) ∧ M(x))` ≡ `∀x (¬B(x) ∨ ¬M(x))` ≡ **`∀x (B(x) → ¬M(x))`** |

**Proof:**
1. Let x be **arbitrary** (because the goal starts with ∀).
2. **Assume B(x)** (because the goal is an implication).
3. By (1), instantiated at x: I(x).
4. By (3): D(x).
5. By (2): ¬M(x). ∎

*(The slide said "by 3" at the last step. It's a typo for "by 2".)*

## 4. Modelling with a binary predicate: horses' heads `[26:43]`
"All horses are animals ∴ all horses' heads are animals' heads." Propositional logic can't express this. It needs `Horse(x)`, `Animal(x)` and the **binary** predicate **`Head(x, y)`**, meaning "x is the head of y".
- Premise: `∀x (Horse(x) → Animal(x))`
- "x is a horse's head": `∃y (Horse(y) ∧ Head(x, y))`
- Conclusion: **`∀x (∃y (Horse(y) ∧ Head(x, y)) → ∃y (Animal(y) ∧ Head(x, y)))`**

**Proof:**
1. Let x be **arbitrary**, and assume `∃y (Horse(y) ∧ Head(x, y))`.
2. The ∃ in the assumption **gives us** some y with `Horse(y)` and `Head(x, y)`.
3. The premise, instantiated at y, gives `Animal(y)`.
4. For the ∃ in the goal, **choose the same y as the witness**: `Animal(y) ∧ Head(x, y)`. ∎

> [!important] Proof obligations
> | Quantifier | In the **goal** | In a **hypothesis** |
> |---|---|---|
> | **∀x** | take an **arbitrary** x | **instantiate** it at any value you like |
> | **∃x** | **supply a witness** | you're **given** a witness to use |

## 5. Quantifiers and connectives `[31:00]`
**The goal: prenex normal form.** Every formula can be rewritten as **a block of quantifiers at the front, followed by a quantifier-free (propositional) body**. Pushing negations inward with De Morgan's laws works in a similar way.
*(Notation: `P(x)` means x **may** occur free in P. P can have other free variables too.)*

| Connective | Law | Direction |
|---|---|---|
| **¬** | `¬∀x P(x) ≡ ∃x ¬P(x)`, `¬∃x P(x) ≡ ∀x ¬P(x)` | ⇔ |
| **∧ with ∀** | `∀x (P(x) ∧ Q(x)) ≡ ∀x P(x) ∧ ∀x Q(x)` | **⇔** |
| **∧ with ∃** | `∃x (P(x) ∧ Q(x)) → ∃x P(x) ∧ ∃x Q(x)` | **only ⇒**. *Some integer is even and some is odd, but none is both.* Rename the variables instead: `∃x P(x) ∧ ∃y Q(y) ≡ ∃x ∃y (P(x) ∧ Q(y))` |
| **∨ with ∀** | `∀x P(x) ∨ ∀x Q(x) → ∀x (P(x) ∨ Q(x))` | **only ⇐ into ∀(…∨…)**. *Every number is even or odd, but not "all are even or all are odd"* |
| **∨ with ∃** | `∃x (P(x) ∨ Q(x)) ≡ ∃x P(x) ∨ ∃x Q(x)` | **⇔** |
| **→, quantifier in the conclusion** (x not free in P) | `∀x (P → Q(x)) ≡ P → ∀x Q(x)`, `∃x (P → Q(x)) ≡ P → ∃x Q(x)` | ⇔, **the same quantifier** |
| **→, quantifier in the premise** (x not free in Q) | **`(∃x P(x)) → Q ≡ ∀x (P(x) → Q)`**, **`(∀x P(x)) → Q ≡ ∃x (P(x) → Q)`** | ⇔, **the quantifier flips** |

- **Why the premise case flips:** `P → Q ≡ ¬P ∨ Q`, and the ¬ flips the quantifier.
- `(∀x P(x)) → Q ≡ ∃x (P(x) → Q)` looks suspicious: where does the ∃ get its witness? Eike flagged this as subtle and saved it for next time.
- **Mnemonic:** ∀ goes **through ∧**, ∃ goes **through ∨**. Moving a quantifier **out of the antecedent flips it**.

## 6. Coming up `[47:14]`
Next: **induction**, **inductive data types** and **inductive functions** (more mathematical), then games and processes.

## Quick self-test
1. On ℕ, what is `< ∘ <`? → **{(x, z) | x + 1 < z}, i.e. z ≥ x + 2.**
2. What does `R ∘ R ⊆ R` say about R? → **R is transitive.**
3. Why isn't "share a parent" an equivalence relation? → **It's not transitive (half-siblings through different parents).**
4. How do you prove `∀x (A(x) → B(x))`? → **Take an arbitrary x, assume A(x), derive B(x).**
5. How do you use an ∃ in a premise? → **Name the witness it provides and reason about it.**
6. Formalise "x is a horse's head". → **∃y (Horse(y) ∧ Head(x, y))**
7. Is `∃x P(x) ∧ ∃x Q(x) → ∃x (P(x) ∧ Q(x))` valid? → **No. The witnesses can differ (even/odd).**
8. Which quantifier distributes over ∨ in both directions? → **∃**
9. What is `(∃x P(x)) → Q` equivalent to (x not free in Q)? → **∀x (P(x) → Q)**
10. What is prenex normal form? → **All quantifiers at the front, followed by a quantifier-free body.**
