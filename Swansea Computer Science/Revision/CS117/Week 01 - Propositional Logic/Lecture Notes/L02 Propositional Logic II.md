---
module: CS117
week: 1
lecture: 2
title: Propositional Logic II – Syntax, Precedence and Modelling
sources: [02 Propositional Logic II (annotated slides), Problem Sheet 2 (+ solutions)]
tags: [CS117, CS117/week1, propositional-logic, syntax, revision]
---

# L02 · Propositional Logic II

> [!summary] In one minute
> A **propositional formula** is either **atomic** (true, false, or a variable P, Q, …) or built from smaller formulas with **¬, ∧, ∨, ⇒, ⇔**. Lower‑case p, q are **metavariables** standing for any formula. **Precedence** (tightest first): **¬, ∧, ∨, ⇒, ⇔**, and otherwise operators group **right‑to‑left** (so P ⇒ Q ⇒ R means P ⇒ (Q ⇒ R)). A **syntax tree** shows the structure with no brackets needed. A **well‑formed formula (wff)** is one you can build with the rules. Other operators can be defined from the basic ones: **XOR** p ⊕ q ≡ (p ∧ ¬q) ∨ (¬p ∧ q), **NAND** ≡ ¬(p ∧ q), **NOR** ≡ ¬(p ∨ q). Logic catches real bugs: (Pressure ⇒ Land) ∧ (Height ⇒ Land) is **not** (Pressure ∧ Height) ⇒ Land but **(Pressure ∨ Height) ⇒ Land**.

**Module:** [[CS117 Overview]] · **Prev:** [[L01 Propositional Logic I]] · **Next:** [[L03 Propositional Logic III]] · **Practice:** [[CS117 W01 Practice - Propositions & Formalisation]]

---

## 1. Syntax: what a formula is
If p and q are formulas, so are:

| Formula | Name |
|---|---|
| `true`, `false` | constants |
| P, Q, … | propositional variables |
| ¬p | negation |
| p ∧ q | conjunction |
| p ∨ q | disjunction |
| p ⇒ q | implication |
| p ⇔ q | equivalence |

> [!note] p and q (lower case) are **metavariables**: placeholders for any formula. P and Q (upper case) are actual propositional variables.

## 2. Brackets and precedence
`P ∨ Q ⇒ R` could mean `(P ∨ Q) ⇒ R` or `P ∨ (Q ⇒ R)`. Precedence rules fix this.

| Binds    | Operator |
| -------- | -------- |
| tightest | ¬        |
|          | ∧        |
|          | ∨        |
|          | ⇒        |
| loosest  | ⇔        |

Otherwise operators group **right‑to‑left**.

> [!example] Reading P ⇒ ¬Q ∨ R ⇒ Q
> ¬ first: ¬Q. Then ∨: (¬Q ∨ R). Then the ⇒s group right‑to‑left:
> **P ⇒ ((¬Q ∨ R) ⇒ Q)**

## 3. Syntax trees
The main (outermost) connective is the root, and variables are the leaves.

```
(P ∨ Q) ⇒ ¬(P ∧ Q)            P ⇒ ¬Q ∨ R ⇒ Q

        ⇒                          ⇒
      /   \                      /   \
     ∨     ¬                    P     ⇒
    / \    |                        /   \
   P   Q   ∧                       ∨     Q
          / \                     / \
         P   Q                   ¬   R
                                 |
                                 Q
```
Trees need no brackets and show the order of evaluation (evaluate from the leaves up).

## 4. Well‑formed formulas
A **wff** is a string you can build with the formation rules (and so draw a tree for).

`¬(P ∨ ( ∧ (Q, R) ⊕ P)))` is **not** a wff:
- ∧ doesn't sit between two subformulas.
- `,` is not a symbol of the language (and ⊕ isn't one of the five basic connectives).
- The brackets don't match.

## 5. Defining more operators
| Operator | Meaning | Definition |
|---|---|---|
| **XOR** p ⊕ q | exactly one is true | (p ∧ ¬q) ∨ (¬p ∧ q) ≡ (p ∨ q) ∧ ¬(p ∧ q) ≡ p ⇔ ¬q |
| **NAND** p \| q | not both true | ¬(p ∧ q) |
| **NOR** p ↓ q | neither is true | ¬(p ∨ q) |

## 6. Modelling with logic
```
if CabinPressure < MinPressure then PrepareForLanding;
if FlightHeight < MinHeight then PrepareForLanding;
```
With Pressure, Height, Land, the program is **(Pressure ⇒ Land) ∧ (Height ⇒ Land)**.

An engineer "optimises" it to `if (pressure low AND height low) then land`, i.e. **(Pressure ∧ Height) ⇒ Land**. That is **not equivalent**: with low pressure alone the plane no longer lands.

The correct optimisation is **(Pressure ∨ Height) ⇒ Land**, i.e. use **or**.

---

## ⚠️ Common mistakes
- ⇒ groups **right‑to‑left**: P ⇒ Q ⇒ R is P ⇒ (Q ⇒ R), not (P ⇒ Q) ⇒ R. They are not equivalent.
- ∧ binds tighter than ∨, so P ∨ Q ∧ R is P ∨ (Q ∧ R).
- Removing brackets can change meaning **syntactically** even if the result happens to be logically equivalent.
- (A ⇒ C) ∧ (B ⇒ C) is equivalent to (A ∨ B) ⇒ C, **not** (A ∧ B) ⇒ C.

## 🔗 Related
- [[L01 Propositional Logic I]]
- [[L03 Propositional Logic III]] to check equivalences with truth tables.
- [[L07-08 Encoding & Storage; Logic Gates & Tables]] (CS107) for the same operators as logic gates.
- [[CS117 W01 Practice - Propositions & Formalisation]]

---

## 🃏 Flashcards
#flashcards/CS117/propositional-logic

Atomic formulas?::true, false, and propositional variables (P, Q, …)
What are p and q (lower case) in rules?::Metavariables standing for any formula
Precedence of connectives (tightest first)?::¬, ∧, ∨, ⇒, ⇔
How do equal‑precedence operators like ⇒ group?::Right‑to‑left: P ⇒ Q ⇒ R = P ⇒ (Q ⇒ R)
Read P ⇒ ¬Q ∨ R ⇒ Q with brackets?::P ⇒ ((¬Q ∨ R) ⇒ Q)
What is a well‑formed formula?::A string that can be built by the formation rules (has a syntax tree)
What is at the root of a syntax tree?::The main (outermost) connective
p ⊕ q using ¬, ∧, ∨?::(p ∧ ¬q) ∨ (¬p ∧ q)
NAND using basic connectives?::¬(p ∧ q)
NOR using basic connectives?::¬(p ∨ q)
(A ⇒ C) ∧ (B ⇒ C) is equivalent to?::(A ∨ B) ⇒ C

---

## ✍️ Self‑test
> [!question]- Q1. Which are not wffs? (a) ¬P ∧ Q (b) ¬(P, Q ∧ R) (c) Q¬(P ∧ Q) (d) (P ∧ Q) ⇒ P ∨ Q
> (b) contains a comma, which isn't in the language. (c) has ¬ between two subformulas. (a) and (d) are fine.

> [!question]- Q2. Remove as many brackets as possible from ((P ⇒ Q) ⇒ (Q ⇒ P)).
> **(P ⇒ Q) ⇒ Q ⇒ P**. The outer brackets go, and the right‑hand brackets go because ⇒ groups right‑to‑left. The left brackets must stay.

> [!question]- Q3. Draw the syntax tree of P ∨ (Q ∧ P).
> Root ∨, left child P, right child ∧ with children Q and P. Brackets can be dropped: P ∨ Q ∧ P.

> [!question]- Q4. Express p ⊕ q in two different ways using ¬, ∧, ∨.
> (p ∧ ¬q) ∨ (¬p ∧ q) and (p ∨ q) ∧ ¬(p ∧ q).

> [!question]- Q5. Add brackets to show how A ∧ B ∨ ¬C ⇒ D is read.
> **((A ∧ B) ∨ (¬C)) ⇒ D**

> [!question]- Q6. Formalise Sherlock: "If I'm not mistaken, that was the Dore and Totley tunnel, and if so we shall be in Sheffield in a few minutes."
> **(¬Mistaken ⇒ Tunnel) ∧ (Tunnel ⇒ Sheffield)**

> [!question]- Q7. Code says `if A then X; if B then X;`. Which single `if` is equivalent?
> `if (A or B) then X`, i.e. (A ∨ B) ⇒ X.
