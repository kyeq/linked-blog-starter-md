---
module: CS117
week: 5
lecture: 9
title: Predicate Logic – predicates, quantifiers, negation, modelling English
sources: [09 Predicate Logic (annotated slides), Problem Sheet 9 (+ solutions)]
tags: [CS117, CS117/week5, predicate-logic, quantifiers, revision]
---

# L09 · Predicate Logic

> [!summary] In one minute
> Propositional logic can't say "**all** horses are animals". Predicate logic adds **predicates** P(x) (properties that are true or false of objects in a **universe of discourse**) and two **quantifiers**: **∀x P(x)** ("for all x") and **∃x P(x)** ("there exists x"). The pattern to remember: **"All A are B" = ∀x (A(x) ⇒ B(x))** and **"Some A are B" = ∃x (A(x) ∧ B(x))**. Negation flips the quantifier: **¬∀x P ≡ ∃x ¬P** and **¬∃x P ≡ ∀x ¬P**. The **order** of mixed quantifiers matters: ∀x ∃y is not ∃y ∀x.

**Module:** [[CS117 Overview]] · **Prev:** [[L08 Properties of Relations]] · **Next:** [[L10 Inductively Defined Sets]] · **Practice:** [[CS117 W05 Practice - Predicate Logic]]

---

## 1. Predicates, free variables, truth sets
- A **predicate** is an *indeterminate proposition*: Prime(x) = "x is a prime number".
- x is a **free variable**. Plug in a value (**instantiate**) to get a proposition: Prime(5) true, Prime(6) false.
- The **universe of discourse** is the set x ranges over (here probably ℕ).
- **Truth set** of P = {x : P(x)}. This is the set‑builder notation from [[L04 Sets]].

> [!example] Duck family
> Ducks = {Quackmore, Hortense, Scrooge, Donald, Della, Huey, Louie, Dewey}.
> Female(x) is true for Hortense and Della only. Truth set = **{Hortense, Della}**.

- Predicates can take **several** variables. Divides(x, y) ("x divides y", written x | y): Divides(3, 15) true, Divides(4, 15) false. The truth set is a set of **tuples**, i.e. a **relation** ([[L07 Relations]]).
- = and ⊆ are binary predicates written infix: 5 = 5 true, ∅ ⊆ {5} true, {∅} = ∅ false.

## 2. Quantifiers
"Every prime > 2 is odd" would be Odd(3) ∧ Odd(5) ∧ Odd(7) ∧ …, an infinite ∧. "Some primes are square" would be an infinite ∨. Quantifiers say these finitely.

| | Read as | True iff | Like a big… |
|---|---|---|---|
| **∀x P(x)** | for all x, P(x) | P holds for **every** x | ∧ |
| **∃x P(x)** | there exists x with P(x) | P holds for **at least one** x | ∨ |

- In ∀x P(x), x is **bound** by the quantifier, and the whole statement has a definite truth value.
- **Precedence:** quantifiers bind **more tightly** than ∧, ∨, ⇒, so use brackets: ∀x (Prime(x) ∧ x > 2 ⇒ Odd(x)).

### The two golden patterns
> [!tip] ∀ goes with ⇒, ∃ goes with ∧
> - "**All** dogs in the kennel need quarantine": **∀x (K(x) ⇒ Q(x))**
> - "**Some** primes are square": **∃x (Prime(x) ∧ Square(x))** (false)
>
> Swapping them is the #1 error:
> - ∀x (K(x) ∧ Q(x)) says *everything* is a kennel dog in quarantine.
> - ∃x (Prime(x) ⇒ Square(x)) is true as soon as one non‑prime exists.

### Slide examples
- "Everyone did the homework": ∀x H(x). "Someone didn't": ∃x ¬H(x).
- "Nobody likes a sore loser": **∀x (S(x) ⇒ ∀y ¬L(y, x))**.
- Kennel/rabies: **(∃x (K(x) ∧ ∃y (C(x, y) ∧ R(y)))) ⇒ ∀x (K(x) ⇒ Q(x))**.

> [!example] Bees and flowers (B = bee, F = flower, L(x, y) = x likes y)
> 1. Bees like all flowers: **∀x (B(x) ⇒ ∀y (F(y) ⇒ L(x, y)))**
> 2. Bees only like flowers: **∀x (B(x) ⇒ ∀y (L(x, y) ⇒ F(y)))**
> 3. Only bees like flowers: **∀x ∀y ((F(y) ∧ L(x, y)) ⇒ B(x))**
> "Only" reverses the direction of the arrow.

> [!example] Mothers (M(x, y) = x is the mother of y)
> - Everyone has a mother: **∀x ∃y M(y, x)**
> - Everyone has exactly one mother: **∀x ∃y (M(y, x) ∧ ∀z (M(z, x) ⇒ z = y))**

## 3. Bounded and unique quantifiers
| Shorthand | Means |
|---|---|
| ∀x ∈ A P(x) | ∀x (x ∈ A ⇒ P(x)) |
| ∃x ∈ A P(x) | ∃x (x ∈ A ∧ P(x)) |
| ∃!x P(x) ("exactly one") | ∃x (P(x) ∧ ¬∃y (P(y) ∧ x ≠ y)) |

Same golden pattern: bounded ∀ uses ⇒, bounded ∃ uses ∧.

## 4. Negating quantifiers (De Morgan for quantifiers)
- **¬∀x P(x) ≡ ∃x ¬P(x)**. "Not everyone…" = "someone doesn't…".
- **¬∃x P(x) ≡ ∀x ¬P(x)**. "Nobody…" = "everyone doesn't…".
- Push ¬ inwards step by step, flipping each quantifier: ¬∀x ∃y P(x, y) ≡ ∃x ∀y ¬P(x, y).
- Inside, ¬(A ⇒ B) ≡ A ∧ ¬B, so **¬∀x (A(x) ⇒ B(x)) ≡ ∃x (A(x) ∧ ¬B(x))**.

> [!example] From the slides and PS9
> - ¬(Some people like maths) ≡ Everybody dislikes maths.
> - ¬(All cats have fur and a tail) ≡ Some cat is bald **or** tailless (De Morgan turns ∧ into ∨).
> - "Everyone unvaccinated got sick" is ∀x (¬V(x) ⇒ S(x)). Its negation is **∃x (¬V(x) ∧ ¬S(x))**: someone unvaccinated didn't get sick.

## 5. Order of quantifiers
Same quantifiers commute (∀x ∀y = ∀y ∀x). **Mixed ones don't.**

> [!example] Divides(k, n) on positive integers (slide exercise)
> | Statement | Value | Why |
> |---|---|---|
> | Divides(4, 6) | F | |
> | Divides(2, 6) | T | |
> | ∀k ∀n Divides(k, n) | F | 2 doesn't divide 3 |
> | ∃n ∀k Divides(k, n) | F | no n is divisible by n + 1 |
> | ∃k ∀n Divides(k, n) | **T** | k = 1 divides everything |
> | ∀n ∃k Divides(k, n) | T | take k = n (or 1) |

- ∀x ∃y Loves(x, y): everyone loves *someone* (could be different people).
- ∃y ∀x Loves(x, y): there is *one person* everybody loves.
- ∃y ∀x implies ∀x ∃y, but not the other way round.

## 6. Modelling arguments
> [!example] Lewis Carroll crocodiles, in predicate logic
> 1. ∀x (B(x) ⇒ I(x)) 2. ∀x (M(x) ⇒ ¬D(x)) 3. ∀x (I(x) ⇒ D(x)). Conclusion ∀x (B(x) ⇒ ¬M(x)).
> For any baby x: I(x) by 1, D(x) by 3, so ¬M(x) by the contrapositive of 2. ✓

> [!example] Horses' heads (why we need predicate logic)
> 1. ∀x (Horse(x) ⇒ Animal(x))
> 2. ∴ ∀x (∃y (Horse(y) ∧ Head(x, y)) ⇒ ∃y (Animal(y) ∧ Head(x, y)))
> If x is the head of a horse y, then y is an animal by 1, so x is the head of an animal.

> [!example] Showing an argument is **invalid**
> Build a tiny universe where the premises are true and the conclusion is false. PS9 Q18: from "professors aren't ignorant" and "professors aren't vain" you can't get "ignorant people are vain". Take one object that's ignorant, not vain, not a professor.

## 7. Counting with quantifiers
- At least 3 P's: ∃x ∃y ∃z (P(x) ∧ P(y) ∧ P(z) ∧ x ≠ y ∧ y ≠ z ∧ x ≠ z)
- At most 3: ∃x ∃y ∃z ∀w (P(w) ⇒ w = x ∨ w = y ∨ w = z)
- Exactly 3: both together.

---

## ⚠️ Common mistakes
- **∀ with ∧** or **∃ with ⇒**. Remember: ∀…⇒, ∃…∧.
- Getting "only" backwards. "Only bees like flowers" puts B(x) on the **right** of ⇒.
- Swapping ∀∃ and ∃∀. Read them out loud: "for every x there is a y" vs "there is one y for every x".
- Negating without flipping the quantifier, or flipping it but not negating the inside.
- Forgetting brackets: in ∀x P(x) ⇒ Q(x) the second x is **free**.
- Reusing one variable name under two quantifiers without realising they're different.
- English is ambiguous ("we all live in a yellow submarine": one submarine, or one each?). State your reading.

## 🔗 Related
- [[L01 Propositional Logic I]], [[L03 Propositional Logic III]]: the connectives underneath.
- [[L04 Sets]]: truth sets are set‑builder notation.
- [[L07 Relations]], [[L08 Properties of Relations]]: binary predicates are relations; properties are ∀‑formulas.
- [[L10 Inductively Defined Sets]]: next topic.

## 🃏 Flashcards
#flashcards/CS117/predicate-logic

What is a predicate?::A statement with free variables that becomes true or false once the variables are given values, e.g. Prime(x).
What is the truth set of P(x)?::{x : P(x)}, the objects that satisfy P.
What does ∀x P(x) mean?::P(x) is true for every x in the universe of discourse.
What does ∃x P(x) mean?::P(x) is true for at least one x.
"All A are B" in predicate logic?::∀x (A(x) ⇒ B(x)).
"Some A are B" in predicate logic?::∃x (A(x) ∧ B(x)).
¬∀x P(x) ≡ ?::∃x ¬P(x).
¬∃x P(x) ≡ ?::∀x ¬P(x).
¬∀x (A(x) ⇒ B(x)) ≡ ?::∃x (A(x) ∧ ¬B(x)).
∀x ∈ A P(x) unfolds to?::∀x (x ∈ A ⇒ P(x)).
∃x ∈ A P(x) unfolds to?::∃x (x ∈ A ∧ P(x)).
∃!x P(x) unfolds to?::∃x (P(x) ∧ ¬∃y (P(y) ∧ x ≠ y)).
Free vs bound variable?::Bound: inside the scope of a quantifier for it. Free: not bound; the formula's value depends on it.
Do quantifiers bind tighter than ⇒?::Yes, so you need brackets: ∀x (P(x) ⇒ Q(x)).
Is ∀x ∃y the same as ∃y ∀x?::No. ∃y ∀x implies ∀x ∃y but not conversely.
"Only bees like flowers"?::∀x ∀y ((F(y) ∧ L(x, y)) ⇒ B(x)).
"Everyone has exactly one mother"?::∀x ∃y (M(y, x) ∧ ∀z (M(z, x) ⇒ z = y)).
Is ∃k ∀n Divides(k, n) true on ℤ⁺?::Yes, k = 1.

## ✍️ Self‑test
> [!question]- 1. Formalise "Every student who passed the exam submitted the coursework" (P, C).
> ∀x (P(x) ⇒ C(x)).

> [!question]- 2. Formalise "Some student failed but submitted the coursework".
> ∃x (¬P(x) ∧ C(x)).

> [!question]- 3. Negate ∀x ∃y (x < y) and simplify. True on ℕ?
> ∃x ∀y (x ≥ y). The original is true on ℕ (no largest natural), so the negation is false.

> [!question]- 4. Translate ∃x ∀y L(x, y) and ∀y ∃x L(x, y) (L = loves) into English.
> "Someone loves everybody" vs "Everybody is loved by someone".

> [!question]- 5. What's wrong with ∃x (Prime(x) ⇒ Square(x)) for "some prime is square"?
> It's true whenever some x is not prime (F ⇒ anything is T), e.g. x = 4. Use ∃x (Prime(x) ∧ Square(x)).

> [!question]- 6. Write "there are at least two P's".
> ∃x ∃y (P(x) ∧ P(y) ∧ x ≠ y).

> [!question]- 7. Is ∀x (P(x) ∨ Q(x)) equivalent to ∀x P(x) ∨ ∀x Q(x)?
> **No.** Over ℕ with P = even, Q = odd, the first is true, the second false. (∀ distributes over ∧, not ∨. ∃ distributes over ∨, not ∧.)

> [!question]- 8. Which variables are free in ∀x (R(x, y) ⇒ ∃y S(y, z))?
> **y** (its first occurrence, in R(x, y)) and **z**.
