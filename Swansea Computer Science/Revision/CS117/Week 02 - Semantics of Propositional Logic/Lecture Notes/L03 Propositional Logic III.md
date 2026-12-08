---
module: CS117
week: 2
lecture: 3
title: Propositional Logic III – Truth Tables, Tautologies and Valid Arguments
sources: [03 Propositional Logic III (annotated slides), Problem Sheet 3 (+ solutions)]
tags: [CS117, CS117/week2, propositional-logic, truth-tables, revision]
---

# L03 · Propositional Logic III: Truth Tables

> [!summary] In one minute
> **Truth tables** give the **semantics** (meaning) of the connectives by listing the output for every combination of inputs. With **n variables there are 2ⁿ rows**. Fill a table column by column: variables first, then the **most tightly binding** operator, working outwards to the **main connective**. A formula is a **tautology (valid)** if it's true in every row, a **contradiction (unsatisfiable)** if false in every row, and **satisfiable** if true in at least one row. Two formulas are **logically equivalent** if their columns match (p ⇔ q is a tautology). An **argument is valid** exactly when **(premise₁ ∧ premise₂ ∧ …) ⇒ conclusion** is a tautology. A single row where the premises are true and the conclusion false is a **counterexample**.

**Module:** [[CS117 Overview]] · **Prev:** [[L02 Propositional Logic II]] · **Next:** [[L04 Sets]] · **Practice:** [[CS117 W02 Practice - Truth Tables]]

---

## 1. Warm‑up puzzles from the lecture
> [!example] Married people
> Ann looks at Bob, Bob looks at Carol. Ann is married, Carol isn't. Is a married person looking at an unmarried person?
> **Yes.** Bob is either married or not (**excluded middle**). If married, Bob → Carol works. If not, Ann → Bob works.

> [!example] The card test (Wason)
> Claim: "every ace comes from the blue deck", i.e. **Ace ⇒ Blue**. Which cards must you turn?
> - An **ace** face: must check its back is blue (T ⇒ ? could be false).
> - A **non‑blue back**: must check it's not an ace (? ⇒ F could be false).
> - A non‑ace or a blue back can't break the rule (F ⇒ anything, anything ⇒ T are true).

## 2. Truth tables for the connectives
| p | q | ¬p | p ∧ q | p ∨ q | p ⇒ q | p ⇔ q |
|---|---|---|---|---|---|---|
| F | F | T | F | F | **T** | T |
| F | T | T | F | T | **T** | F |
| T | F | F | F | T | **F** | F |
| T | T | F | T | T | T | T |

Connectives are **functions** from truth values to truth values, just as x² + y² + 1 is a function from numbers to a number.

> [!example] Ice cream
> "Everyone who sits quietly for the next hour gets an ice cream": Quiet ⇒ Ice. It's only broken if you're quiet and **don't** get one. A noisy child getting an ice cream doesn't break it.

## 3. Building a bigger table
**Cat ⇒ ¬(Jim ∧ Jules)**: Catherine goes only if Jim and Jules don't both go.

| Cat | Jim | Jules | Jim ∧ Jules | ¬(Jim ∧ Jules) | Cat ⇒ ¬(…) |
|---|---|---|---|---|---|
| F | F | F | F | T | T |
| F | F | T | F | T | T |
| F | T | F | F | T | T |
| F | T | T | T | F | T |
| T | F | F | F | T | T |
| T | F | T | F | T | T |
| T | T | F | F | T | T |
| T | T | T | T | F | **F** |

False only when all three go.

**Order of filling:** (1) variable values, (2) the tightest operator (∧), (3) the next (¬), (4) the **main connective** (⇒) last.

**Shortcut ("don't care" rows):** if Cat = F the implication is true whatever Jim and Jules are, so one row `F _ _` covers four rows.

**Row count:** 2 variables → 4 rows, 3 → 8, 4 → **16**, 5 → **32**, n → **2ⁿ**.

## 4. Tautology, contradiction, satisfiable, equivalent
| Term | Meaning | Example |
|---|---|---|
| **Tautology** (valid) | true in **every** row | p ∨ ¬p, p ⇒ (q ⇒ p) |
| **Contradiction** (unsatisfiable) | false in **every** row | p ∧ ¬p, (p ∧ q) ∧ ¬(p ∨ q) |
| **Satisfiable** | true in **at least one** row (not a contradiction) | p ∨ (¬p ∧ q) |
| **Logically equivalent** | p ⇔ q is a tautology: same column | ¬¬p and p |

Lecture exercises:
- p ∨ (¬p ∧ q): satisfiable, not a tautology (false when p = q = F).
- (p ∧ q) ∧ ¬(p ∨ q): contradiction.
- p ⇒ (q ⇒ p): tautology.
- (p ⇒ ¬p) ⇔ ¬p: tautology.

## 5. Checking arguments
An argument **premises ∴ conclusion** is valid iff **(premises joined with ∧) ⇒ conclusion** is a **tautology**.

> [!example] Valid: the dead man
> (Dead ∨ Stopped) ∧ ¬Stopped ⇒ Dead
>
> | Dead | Stopped | Dead ∨ Stopped | ¬Stopped | premises | ⇒ Dead |
> |---|---|---|---|---|---|
> | F | F | F | T | F | T |
> | F | T | T | F | F | T |
> | T | F | T | T | T | T |
> | T | T | T | F | F | T |
> All T → **valid**.

> [!example] Invalid: the dog sign
> (Barks ⇒ ¬Bites) ∧ ¬Barks ⇒ Bites
> Row Barks = F, Bites = F: premises T ∧ T = T, conclusion F → the whole thing is **F**.
> **Counterexample:** a dog that neither barks nor bites. The argument is **invalid**.

**Fast method:** look only for rows where the **conclusion is false**, and check whether all the premises can be true there.

---

## ⚠️ Common mistakes
- Forgetting that F ⇒ anything is **T**.
- Filling the table in the wrong order. Work from the inside out, main connective last.
- Not listing rows systematically. Use a fixed pattern (e.g. the last variable alternates F,T, the one before goes FF,TT…).
- A formula that's true in some rows is **satisfiable**, not a tautology.
- An argument with a false premise in the real world can still be **valid**. Validity is about the form.

## 🔗 Related
- [[L01 Propositional Logic I]] for the meaning of ⇒ in English.
- [[L09 Predicate Logic]] where truth tables are no longer enough.
- [[CS117 W02 Practice - Truth Tables]]

---

## 🃏 Flashcards
#flashcards/CS117/truth-tables

How many rows does a truth table with n variables have?::2ⁿ
Truth table of p ⇒ q (FF, FT, TF, TT)?::T, T, F, T
Truth table of p ⇔ q (FF, FT, TF, TT)?::T, F, F, T
Order for filling a truth table?::Variables, then the tightest operator, outwards to the main connective
Tautology?::A formula true under every interpretation (valid)
Contradiction?::A formula false under every interpretation (unsatisfiable)
Satisfiable?::True under at least one interpretation
Logically equivalent?::p ⇔ q is a tautology; their truth‑table columns match
When is an argument valid?::When (premises joined by ∧) ⇒ conclusion is a tautology
What is a counterexample to an argument?::A row where all premises are true and the conclusion is false
Is p ⇒ (q ⇒ p) a tautology?::Yes
Is (p ∨ q) ⇒ (p ∧ q) a tautology?::No (false when exactly one is true)
Is (p ∧ q) ⇒ (p ∨ q) a tautology?::Yes
Ace ⇒ Blue: which cards must you check?::Aces, and cards whose back is not blue

---

## ✍️ Self‑test
> [!question]- Q1. If (¬P ⇔ Q) ∧ ¬Q is true, what are P and Q?
> ¬Q true → Q = F. Then ¬P ⇔ F → ¬P = F → **P = T, Q = F**.

> [!question]- Q2. When is "The match will be played only if it is not raining" false?
> Played ⇒ ¬Raining is false when the match **is played and it is raining**.

> [!question]- Q3. Show (p ⇒ q) and (¬p ∨ q) are equivalent.
> Both columns are T, T, F, T for (p,q) = FF, FT, TF, TT.

> [!question]- Q4. Is this valid? "Either John is lazy or stupid. John is stupid. Therefore John isn't lazy."
> **Invalid.** Counterexample: John is lazy **and** stupid (Lazy = T, Stupid = T): premises true, conclusion false.

> [!question]- Q5. Which of p, ¬p, p ⇒ ¬p, ¬p ⇒ p, p ⇒ F, p ⇒ T, F ⇒ p, T ⇒ p are equivalent?
> {p, ¬p ⇒ p, T ⇒ p} · {¬p, p ⇒ ¬p, p ⇒ F} · {p ⇒ T, F ⇒ p} (both always true)

> [!question]- Q6. How many rows for a formula with variables P, Q, R, S, T?
> 2⁵ = **32**

> [!question]- Q7. Classify: (a) (p ⇒ q) ∨ (¬p ⇒ r) (b) (p ⇒ q) ∧ (¬p ⇒ r)
> (a) **Tautology**: if p is T the second disjunct is T, if p is F the first is. (b) **Satisfiable** but not a tautology (false e.g. when p = T, q = F).
