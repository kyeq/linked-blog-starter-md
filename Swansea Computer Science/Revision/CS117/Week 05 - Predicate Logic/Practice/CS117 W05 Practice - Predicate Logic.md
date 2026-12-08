---
module: CS117
week: 5
type: practice
sources: [Problem Sheet 9 – Predicate Logic (+ solutions)]
tags: [CS117, CS117/week5, practice]
---

# W05 Practice · Predicate Logic

From **Problem Sheet 9**. Modelling questions often have several correct answers. If yours differs, check it's *equivalent*, not identical.
Notes: [[L09 Predicate Logic]]

## Truth sets
> [!question]- 1. Give the truth sets: (a) x is an even integer (b) x is an even prime (c) x is one of the seven deadly sins (d) x + y = z over ℤ (e) u + 5 = v over ℤ
> (a) {…, −4, −2, 0, 2, 4, …} (b) {2} (c) {gluttony, lust, avarice, sloth, wrath, envy, pride} (d) {(x, y, z) ∈ ℤ³ : x + y = z} (e) {(u, v) ∈ ℤ² : u + 5 = v}

## English ⇄ logic
> [!question]- 2. V(x) = "x visits their parents every weekend", over students in the class. Translate: (a) ∃x V(x) (b) ∀x V(x) (c) ∃!x ¬V(x) (d) ∀x ¬V(x)
> (a) Some students visit their parents every weekend. (b) All do. (c) Exactly one student doesn't. (d) No student does.

> [!question]- 3. "Nobody likes a sore loser" (S, L).
> ∀x ∀y (S(y) ⇒ ¬L(x, y)).

> [!question]- 4. Bees (B), flowers (F), likes (L). Formalise: (i) every bee likes some flower (ii) no bee likes only flowers (iii) no bee dislikes all flowers
> (i) ∀x ∃y (B(x) ⇒ F(y) ∧ L(x, y))
> (ii) ¬∃x ∀y (B(x) ∧ (L(x, y) ⇒ F(y)))
> (iii) ¬∃x ∀y (B(x) ∧ (F(y) ⇒ ¬L(x, y)))

> [!question]- 5. Translate back: (i) ∃x ∀y (B(x) ∧ (F(y) ⇒ ¬L(x, y))) (ii) ∃x ∀y (B(x) ∧ (L(x, y) ⇒ F(y)))
> (i) Some bee doesn't like any flower. (ii) Some bee likes only flowers.

> [!question]- 6. T(p, c) = p takes course c. (a) Alice and Bob take exactly the same courses. (b) Alice and Bob have no course in common.
> (a) ∀c (T(Alice, c) ⇔ T(Bob, c)) (b) ∀c ¬(T(Alice, c) ∧ T(Bob, c))

> [!question]- 7. Formalise: (i) no smart person likes Donald (ii) some Welsh people are smart (iii) every smart person likes every Welsh person (iv) there's a smart Welsh person other than Delyth
> (i) ∀x (Smart(x) ⇒ ¬Likes(x, Donald)) (ii) ∃x (Welsh(x) ∧ Smart(x)) (iii) ∀x ∀y (Smart(x) ∧ Welsh(y) ⇒ Likes(x, y)) (iv) ∃x (Smart(x) ∧ Welsh(x) ∧ x ≠ Delyth)

> [!question]- 8. L(x, y) = x loves y, over animals. (i) Everybody loves the cat. (ii) Nobody loves anybody. (iii) Some animal loves the cat and is loved by it. Then translate ¬∃x ∀y L(x, y) and ∀x ∃y (L(x, y) ∧ L(y, x)).
> (i) ∀x L(x, cat) (ii) ∀x ∀y ¬L(x, y) (iii) ∃x (L(x, cat) ∧ L(cat, x)).
> "No animal loves all animals." "Every animal loves, and is loved by, some animal."

> [!question]- 9. (a) Jane and Roger each saw a bear. (b) Jane and Roger saw the same bear.
> (a) ∃x (Bear(x) ∧ Saw(Jane, x)) ∧ ∃y (Bear(y) ∧ Saw(Roger, y))
> (b) ∃x (Bear(x) ∧ Saw(Jane, x) ∧ Saw(Roger, x))
> The difference is the **scope** of one ∃ versus two.

> [!question]- 10. (c) If anyone can do it, Jones can. (d) If Jones can do it, anyone can.
> (c) (∃x CanDo(x, It)) ⇒ CanDo(Jones, It) (equivalently ∀x (CanDo(x, It) ⇒ CanDo(Jones, It))).
> (d) CanDo(Jones, It) ⇒ ∀x CanDo(x, It).
> Note how "anyone" means ∃ in (c) and ∀ in (d).

> [!question]- 11. F(x, y) = x can fool y. (i) Everybody can fool Fred. (ii) Everybody can fool somebody. (iii) Somebody can fool everybody. (iv) For every person, there's somebody who can't fool them.
> (i) ∀x F(x, Fred) (ii) ∀x ∃y F(x, y) (iii) ∃x ∀y F(x, y) (iv) ∀x ∃y ¬F(y, x).

> [!question]- 12. (a) Only saints have forgiven anyone. (b) No CS student is smarter than every maths student. (c) Anyone who bought a Rolls with cash has a rich uncle. (d) Everyone except Mary likes Mary.
> (a) ∀x ∀y (Forgiven(x, y) ⇒ Saint(x))
> (b) ¬∃x ∀y (CS(x) ∧ (Maths(y) ⇒ Smarter(x, y)))
> (c) ∀x ∃y (Bought(x) ⇒ (Uncle(y, x) ∧ Rich(y)))
> (d) ∀x (Likes(x, Mary) ⇔ x ≠ Mary)

> [!question]- 13. "We all live in a yellow submarine." Give both readings.
> One shared sub: ∃s ∀x (Yellow(s) ∧ Sub(s) ∧ (x ∈ We ⇒ LivesIn(x, s))).
> One each: ∀x ∃s (Yellow(s) ∧ Sub(s) ∧ (x ∈ We ⇒ LivesIn(x, s))).

> [!question]- 14. "There are infinitely many twin primes" over ℕ.
> "Infinitely many" = "arbitrarily large": ∀n ∃p ∃q (n ≤ p ∧ Prime(p) ∧ Prime(q) ∧ q = p + 2).

> [!question]- 15. Translate: (a) ∀x (Man(x) ∧ ¬Married(x) ⇒ ¬Happy(x)) (b) ∃z (Sibling(z, x) ∧ Parent(z, y)) ∧ Female(x)
> (a) All unmarried men are unhappy. (b) x is y's aunt.

## Counting
> [!question]- 16. Write: (a) at least three P's (b) at most three (c) exactly three
> (a) ∃x ∃y ∃z (P(x) ∧ P(y) ∧ P(z) ∧ x ≠ y ∧ y ≠ z ∧ x ≠ z)
> (b) ∃x ∃y ∃z ∀w (P(w) ⇒ w = x ∨ w = y ∨ w = z)
> (c) the conjunction of (a) and (b).

## Negation
> [!question]- 17. Negate in English, checking with logic: (a) Someone in the class has a bad attitude. (b) No man with long hair can fail to be a poet. (c) Everyone who wasn't vaccinated got sick.
> (a) ∃x ¬P(x) → **∀x P(x)**: everyone has a good attitude.
> (b) ¬∃x (L(x) ∧ F(x)) → **∃x (L(x) ∧ F(x))**: some long‑haired man can fail to be a poet.
> (c) ∀x (¬V(x) ⇒ S(x)) → **∃x (¬V(x) ∧ ¬S(x))**: someone unvaccinated didn't get sick.

## Puzzles and arguments
> [!question]- 18. "Everybody loves my baby, but my baby loves nobody but me." What follows?
> ∀x Loves(x, Baby) ∧ ∀x (Loves(Baby, x) ⇒ x = Me). The first gives Loves(Baby, Baby). The second then gives **Baby = Me**.

> [!question]- 19. "All Toms, Dicks and Harrys are called Sam" (and nobody has two first names). What follows?
> If someone were called Tom, they'd also be called Sam, so Tom = Sam, contradiction. So **there are no Toms, Dicks or Harrys**.

> [!question]- 20. Valid? Sane people can do logic. Insane people can't serve on a jury. None of your sons can do logic. ∴ None of your sons can serve on a jury.
> **Valid.** Contrapositive of premise 1: ¬Logic ⇒ ¬Sane. Chain: Son ⇒ ¬Logic ⇒ ¬Sane ⇒ ¬Jury.

> [!question]- 21. Claims: (5) no professors are ignorant (6) all ignorant people are vain (7) no professors are vain. Which follows from the other two?
> **(5) follows from (6) + (7):** Professor ⇒ ¬Vain ⇒ ¬Ignorant (contrapositive of 6).
> (6) doesn't follow from (5) + (7): one object, ignorant, not vain, not a professor.
> (7) doesn't follow from (5) + (6): one object, professor, not ignorant, vain.

> [!question]- 22. "A ham sandwich is better than nothing. Nothing is better than eternal happiness. ∴ A ham sandwich is better than eternal happiness." What's wrong?
> "Nothing" is used two ways. Premise 2 really means **∀x ¬Better(x, EternalHappiness)**, not Better(Nothing, EternalHappiness). With that reading, transitivity no longer gives the conclusion; in fact it contradicts it.

> [!question]- 23. Divides(k, n) on ℤ⁺: evaluate ∀k ∀n, ∃n ∀k, ∃k ∀n, ∀n ∃k.
> F, F, **T** (k = 1), T.
