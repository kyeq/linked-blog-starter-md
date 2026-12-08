---
module: CS117
week: 1
lecture: V02
title: "Syntax of propositional logic: atomic & compound formulas, precedence, syntax trees, well-formed formulas"
source: Pre-recorded video "Video - 02 - The Syntax of Propositional Logic" (~7 min). Transcribed locally with Whisper
tags: [CS117, CS117/week1, panopto, logic, propositional-logic, syntax, precedence, syntax-trees, wff, revision]
---

# V02 · The Syntax of Propositional Logic (video notes)

> [!summary] In one minute
> A **propositional formula** is either **atomic** (a variable such as `P`, or the constants **`true`** / **`false`**) or **compound** (built with ¬, ∧, ∨, →, ↔). Lowercase `p, q` stand for **arbitrary formulas**. Use **parentheses** to remove ambiguity: `P ∨ Q → R` could mean `(P ∨ Q) → R` or `P ∨ (Q → R)`. **Precedence (tightest first): ¬ > ∧ > ∨ > → > ↔.** Otherwise, operators group **right to left** (so `P → Q → R` = `P → (Q → R)`). **Syntax trees**: put the **main (top-most) connective** at the root, with its sub-formulas as subtrees, and recurse. They help with **evaluation** and **bracketing**. A syntactically correct formula is a **well-formed formula (WFF)**. Stray symbols (`,`, a single arrow), connectives missing an operand, or **unbalanced brackets** make it ill-formed.

**Lecture notes:** [[L01 Propositional Logic I]] · [[L02 Propositional Logic II]] · **Prev video:** [[V01 Propositional Logic (Panopto)]] · **Next video:** [[V03 Semantics of Propositional Logic (Panopto)]] · **Transcript:** [[transcripts/Video - 02 - The Syntax of Propositional Logic|Video 02 transcript]]

---

## 1. What is a formula? `[00:00]`
- **Atomic formula:** a propositional variable (an **uppercase** letter, e.g. `P`), or one of the special constants:
  - **`true`**: always true
  - **`false`**: always false
- **Compound formula:** built from smaller formulas using the connectives **¬, ∧, ∨, →, ↔**.
- **Convention:** **lowercase** letters `p, q, r` stand for **arbitrary formulas** (metavariables), not atoms.

## 2. Parentheses and precedence `[00:40]`
**Ambiguity:** `P ∨ Q → R` could be read as
- `(P ∨ Q) → R`: "if P or Q is true, then R is true", or
- `P ∨ (Q → R)`: "either P is true, or Q implies R".

These say completely different things, so use **brackets**, or rely on precedence:

| Binds | Connective |
|---|---|
| tightest | **¬** |
| ↓ | **∧** |
| ↓ | **∨** |
| ↓ | **→** |
| loosest | **↔** |

- Otherwise (the same connective repeated), apply **right to left**: `P → Q → R` = `P → (Q → R)`.
- **Example:** `P → ¬Q ∨ R → Q`
  1. ¬ first: `¬Q`
  2. then ∨: `(¬Q ∨ R)`
  3. then the two →, **right one first**: `P → ((¬Q ∨ R) → Q)`

> [!tip] By precedence, `P ∨ Q → R` means `(P ∨ Q) → R`. Write the brackets anyway if it helps the reader.

## 3. Syntax trees `[02:00]`
**Method:** find the **main (top-most) connective**, put it at the root, then build the subtrees for its sub-formulas recursively.

**`(P ∨ Q) → ¬(P ∧ Q)`**
```
        →
      /   \
     ∨     ¬
    / \    |
   P   Q   ∧
          / \
         P   Q
```

**`P → (¬Q ∨ R → Q)`**, i.e. `P → ((¬Q ∨ R) → Q)`
```
      →
     / \
    P   →
       / \
      ∨   Q
     / \
    ¬   R
    |
    Q
```
- Trees make **evaluation** easy (work from the leaves up to the root) and show where **brackets** are needed when writing a formula out.

## 4. Well-formed formulas (WFFs) `[04:02]`
A string of symbols that can be built by the formation rules is a **well-formed formula**. Otherwise it's not a formula at all: it can't be parsed and **has no syntax tree**.

**Not a WFF:** `¬(P ∨ (∧(Q, R)) ⇒ P))`
- **∧ doesn't sit between two sub-formulas** (it needs a left *and* a right operand).
- A **comma** isn't part of the syntax.
- The **single arrow** isn't one of our connectives.
- **Brackets don't balance**: 3 opening vs 4 closing.

## Quick self-test
1. What are the two kinds of formula? → **Atomic (variables, `true`, `false`) and compound (built with connectives).**
2. What do lowercase `p`, `q` denote? → **Arbitrary formulas.**
3. Order of precedence, tightest first? → **¬, ∧, ∨, →, ↔**
4. How is `P → Q → R` bracketed? → **`P → (Q → R)` (right to left).**
5. Bracket `¬P ∧ Q ∨ R` fully. → **`((¬P) ∧ Q) ∨ R`**
6. What's at the root of the syntax tree for `(P ∨ Q) → ¬(P ∧ Q)`? → **→ (the main connective).**
7. Give three reasons a string might not be a WFF. → **Unbalanced brackets, a connective missing an operand, symbols outside the language.**
