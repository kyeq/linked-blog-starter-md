---
module: CS117
week: 1
lecture: 1
title: Propositional Logic I – Propositions, Deductions and Connectives
sources: [01 Propositional Logic I (annotated slides), Problem Sheet 1 (+ solutions)]
tags: [CS117, CS117/week1, propositional-logic, revision]
---

# L01 · Propositional Logic I

> [!summary] In one minute
> A **proposition (statement)** is a declaration that is either **true or false**. Commands, questions, paradoxes and things depending on an unknown (like 2 + x = 6) are **not** propositions. A **deduction (inference)** derives a **conclusion** from **premises**. It is **valid** if the conclusion must be true whenever the premises are, even if the premises are nonsense. Propositional formulas use variables (Dead, Stopped, P, Q) and five connectives: **¬ not, ∧ and, ∨ (inclusive) or, ⇒ implies, ⇔ if and only if**. The tricky one is **⇒**: P ⇒ Q is **only false when P is true and Q is false**. Learn the English forms: "**P only if Q**" = P ⇒ Q, "**Q if P**" = P ⇒ Q, "**X unless Y**" = ¬Y ⇒ X. Useful equivalences: **P ⇒ Q ≡ ¬P ∨ Q** and **P ⇔ Q ≡ (P ⇒ Q) ∧ (Q ⇒ P)**.

**Module:** [[CS117 Overview]] · **Next:** [[L02 Propositional Logic II]] · **Practice:** [[CS117 W01 Practice - Propositions & Formalisation]]

---

## 1. Why logic?
> Either this man is dead or my watch has stopped. My watch is still ticking. **Therefore** this man is dead.

This argument is **logically valid**: if both premises are true, the conclusion must be. Propositional logic formalises reasoning like this so that only valid arguments get through. Faulty reasoning of this kind sits behind many software failures.

## 2. Propositions
| Statement? | Example | Why |
|---|---|---|
| ✅ | 2 + 3 = 5 | true |
| ✅ | 2 + 3 = 6 | false, but still a statement |
| ✅ | Joel didn't do his homework | true or false |
| ✅ | What Felix says is false | true or false (depends on Felix) |
| ❌ | 2 + x = 6 | **predicated** on the unknown x |
| ❌ | Do your homework, Joel! | **command** |
| ❌ | Is there life on Mars? | **question** |
| ❌ | What this sentence says is false | **paradox**: no consistent truth value |

## 3. Deductions
- A **deduction / inference** derives a **conclusion** from **premises**.
- **Valid** means the conclusion **must** be true **if** the premises are. It says nothing about whether the premises are actually true.

| Valid | Invalid |
|---|---|
| All men have green blood. Socrates is a man. ∴ Socrates has green blood. | All men have green blood. Socrates has green blood. ∴ Socrates is a man. |
| Some animals are mammals. All mammals lay eggs. ∴ Some animals lay eggs. | Some animals are mammals. Some mammals lay eggs. ∴ Some animals lay eggs. |

### Named patterns (Problem Sheet 1)
| Pattern | Form | Valid? |
|---|---|---|
| **Modus ponens** | A ⇒ B, A ∴ B | ✅ |
| **Denying the antecedent** | A ⇒ B, ¬A ∴ ¬B | ❌ fallacy |
| **Affirming the consequent** | A ⇒ B, B ∴ A | ❌ fallacy |

## 4. The language
- **Propositional variables:** upper‑case letters or meaningful words, e.g. `Dead` = "This man is dead".
- Like algebra, but formulas evaluate to **truth values** instead of numbers.

| Connective | Symbol | Read as | English forms |
|---|---|---|---|
| negation | ¬p | not p | p is false, it is not the case that p |
| conjunction | p ∧ q | p and q | p **but** q, not only p but also q |
| disjunction | p ∨ q | p or q | p or q **or both**, p and/or q |
| implication | p ⇒ q | p implies q | see below |
| equivalence | p ⇔ q | p if and only if q | p is necessary and sufficient for q |

### Negation
- ¬"All of my children are boys" = "At least one of my children is not a boy" (not "all are girls").
- ¬(2 + 2 ≤ 4) = 2 + 2 > 4.
- **Law of double negation:** ¬¬p is equivalent to p.

### Conjunction and disjunction
- p ∧ ¬p is **always false**.
- p ∨ ¬p is **always true**: the **Law of Excluded Middle**.
- ∨ is **inclusive**: true if one **or both** are true.
- **Exclusive or** (p ⊕ q) means exactly one is true ("the light is on or off", "coffee or tea").

### Implication p ⇒ q
| p | q | p ⇒ q |
|---|---|---|
| F | F | **T** |
| F | T | **T** |
| T | F | **F** |
| T | T | T |

"If the signal shows red then the train stops" is only broken if the signal is red and the train **doesn't** stop. A train stopping at a green signal doesn't contradict it.

**All of these mean p ⇒ q:**
- p implies q · if p then q · **q if p** · **p only if q** · q whenever p
- p is a **sufficient** condition for q · q is a **necessary** condition for p

**"X unless Y"** means **¬Y ⇒ X** (equivalently ¬X ⇒ Y).

> [!example] Translating (lecture exercise)
> JoelHappy, AmandaHappy:
> 1. "Joel is happy **whenever** Amanda is happy" → **AmandaHappy ⇒ JoelHappy**
> 2. "Joel is happy **only if** Amanda is happy" → **JoelHappy ⇒ AmandaHappy**
> 3. "Joel is happy **unless** Amanda is not happy" → ¬¬AmandaHappy ⇒ JoelHappy → **AmandaHappy ⇒ JoelHappy**

> [!example] The dog sign
> "Barking dogs don't bite… but my dog doesn't bark!" → Bark ⇒ ¬Bite and ¬Bark.
> Should a thief worry? **Not necessarily.** From Bark ⇒ ¬Bite and ¬Bark we can't conclude anything about Bite (that would be denying the antecedent).

### Equivalence p ⇔ q
- True when p and q have the **same** truth value.
- "The train enters the tunnel **if and only if** the tunnel is clear" is false if the train enters a blocked tunnel, **or** the tunnel is clear and the train doesn't enter.

## 5. Rewriting propositions
- **p ⇔ q ≡ (p ⇒ q) ∧ (q ⇒ p)**
- **p ⇒ q ≡ ¬p ∨ q** ("either p is false or q is true")
- **¬(x ∧ y) ≡ ¬x ∨ ¬y** (De Morgan, used in Problem Sheet 1)

---

## ⚠️ Common mistakes
- "p **only if** q" is **p ⇒ q**, not q ⇒ p.
- "q **if** p" puts p first: **p ⇒ q**.
- An implication with a **false premise is true** ("If the Sun is a planet, pigs can fly" is true).
- "Neither A nor B" is ¬A ∧ ¬B. "Not both A and B" is ¬(A ∧ B) ≡ ¬A ∨ ¬B. They're different.
- A false statement is still a statement. Questions and commands are not.
- "Unless" means **if not**.

## 🔗 Related
- [[L02 Propositional Logic II]] for syntax, precedence and modelling.
- [[L03 Propositional Logic III]] for truth tables and validity.
- [[CS117 W01 Practice - Propositions & Formalisation]]

---

## 🃏 Flashcards
#flashcards/CS117/propositional-logic

Proposition (statement)?::A declaration that is either true or false
Why is "2 + x = 6" not a proposition?::Its truth depends on the unknown x (it is predicated)
Why is "What this sentence says is false" not a proposition?::It is a paradox; it can't consistently be true or false
Valid deduction?::Whenever the premises are true, the conclusion must be true
Modus ponens?::From A ⇒ B and A, conclude B (valid)
Affirming the consequent?::From A ⇒ B and B, concluding A (invalid)
Denying the antecedent?::From A ⇒ B and ¬A, concluding ¬B (invalid)
The five connectives?::¬ not, ∧ and, ∨ or, ⇒ implies, ⇔ if and only if
Is ∨ inclusive or exclusive?::Inclusive: true if one or both are true
When is p ⇒ q false?::Only when p is true and q is false
"p only if q" in symbols?::p ⇒ q
"q if p" in symbols?::p ⇒ q
"p is a necessary condition for q"?::q ⇒ p
"p is a sufficient condition for q"?::p ⇒ q
"X unless Y"?::¬Y ⇒ X
p ⇒ q written with ¬ and ∨?::¬p ∨ q
p ⇔ q written with ⇒?::(p ⇒ q) ∧ (q ⇒ p)
Law of double negation?::¬¬p is equivalent to p
Law of excluded middle?::p ∨ ¬p is always true
Negation of "All my children are boys"?::At least one of my children is not a boy

---

## ✍️ Self‑test
> [!question]- Q1. Which are statements? (a) 17 is odd (b) Unload the dishwasher (c) Are all roses red? (d) There is a largest even number (e) x + y = 15
> (a) ✅ (b) ❌ command (c) ❌ question (d) ✅ (false, but a statement) (e) ❌ depends on x and y

> [!question]- Q2. Is this valid? "If the fire alarm sounds, everyone must leave. Everyone must leave. Therefore the fire alarm sounded."
> **Invalid**: affirming the consequent. Everyone might have to leave for another reason (e.g. a fire with a broken alarm).

> [!question]- Q3. Which are true? (a) 4 + 3 = 8 or 5 is prime (b) 4 + 3 = 8 if 5 is prime (c) If the Sun is a planet, then pigs can fly
> (a) **True** (5 is prime). (b) **False**: 5 prime ⇒ 4+3=8 has a true premise and false conclusion. (c) **True**: the premise is false.

> [!question]- Q4. Write "I will play golf tomorrow unless it rains" as an implication.
> ¬Rain ⇒ Golf: "If it does not rain, I will play golf tomorrow."

> [!question]- Q5. A stands for "I like football but I hate maths". What is true if A is false?
> A = Football ∧ ¬Maths, so ¬A = ¬Football ∨ Maths ≡ **Football ⇒ Maths**: "if I like football then I like maths".

> [!question]- Q6. With A = "Alice is telling the truth" and B = "Bob is telling the truth", formalise (a) not both telling the truth (b) both not telling the truth (c) neither is telling the truth.
> (a) ¬(A ∧ B) (b) ¬A ∧ ¬B (c) ¬A ∧ ¬B, the same as (b)

> [!question]- Q7. Formalise "You must be smart or hard‑working, but not overconfident" (S, H, O).
> **(S ∨ H) ∧ ¬O**

> [!question]- Q8. Rewrite "A rectangle is a square only if all four sides are equal" as "if …, then …".
> If a rectangle is a square, then all four of its sides are the same length.
