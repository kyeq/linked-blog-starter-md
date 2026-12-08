---
module: CS117
week: 1
type: practice
sources: [Problem Sheet 1 – Propositions and Deductions (+ solutions), Problem Sheet 2 – Propositional Logic (+ solutions)]
tags: [CS117, CS117/week1, practice]
---

# W01 Practice · Propositions, Deductions & Formalisation

From **Problem Sheets 1 and 2**. The lecturer's advice: try each one properly **before** opening the answer, and don't use AI or Google for the problems themselves.
Notes: [[L01 Propositional Logic I]] · [[L02 Propositional Logic II]]

## Problem Sheet 1 · Propositions and deductions
> [!question]- 1. Which are statements? (a) 2+3=5 (b) 2+3=6 (c) Do your homework, Joel! (d) Joel didn't do his homework (e) Is there life on Mars? (f) False (g) What Felix says is false (h) What this sentence says is false
> All except **(c)** command, **(e)** question and **(h)** paradox.

> [!question]- 2. Which are statements? (a) 17 is odd (b) 18 is odd (c) Melekeok is the capital of Palau (d) Unload the dishwasher… (e) You should unload the dishwasher… (f) Are all roses red? (g) Yes, all roses are red (h) Stop!
> All except **(d)** command, **(f)** question and **(h)** command. Note (e) "You should…" **is** a statement.

> [!question]- 3. Which are statements? (a) The iPad is a 16‑bit computer (b) There is a largest even number (c) x + y = 15 (d) 8 + 7 = 13 (e) Pass me the salt (f) Say what??!?
> All except **(c)** depends on x and y, **(e)** command and **(f)** exclamation.

> [!question]- 4. "If the fire alarm sounds, everyone must leave the building." Which are valid? (a) …The alarm has sounded, so everyone must leave. (b) …The alarm has not sounded, so no one must leave. (c) …Everyone must leave, so the alarm has sounded.
> (a) **Valid**: modus ponens.
> (b) **Invalid**: like denying the antecedent, and worse, "no one must leave" isn't even the negation of "everyone must leave".
> (c) **Invalid**: affirming the consequent.

> [!question]- 5. "Castling with a rook is lost if the king or that rook has moved." (a) One rook has moved ∴ castling with the rook in question is lost. (b) Both rooks have moved ∴ lost. (c) [rule: lost if the king has moved] Both rooks moved ∴ lost.
> (a) and (b) **valid**. (c) **invalid**: the rule only mentions the king.

> [!question]- 6. "It is unlawful to keep more than three dogs and three cats." Charles has five dogs and no cats. Is he breaking the law?
> **Ambiguous**. If "and" is a logical **and**, he isn't (he has no cats), so the deduction is invalid. If it means "or", he is. The wording needs fixing.

> [!question]- 7. Which are true? (a) 4+3=8 or 5 is prime (b) 4+3=8 if 5 is prime (c) 3 is positive and 3<1 (d) If the Sun is a planet, pigs can fly (e) If the Sun is a planet, birds can fly (f) If Poppy is a bird, Poppy can fly
> (a) T (b) F (c) F (d) T (false premise) (e) T (false premise) (f) **Can't tell**: true if Poppy isn't a bird, otherwise depends on whether Poppy flies.

> [!question]- 8. A = "I like football but I hate maths". What's true if A is not?
> ¬(Football ∧ ¬Maths) ≡ ¬Football ∨ Maths ≡ **Football ⇒ Maths**: "if I like football, I like maths".

> [!question]- 9. Lewis Carroll's Amos Judd puzzle: show "Amos Judd loves cold mutton".
> Formalise: Policeman ⇒ Sup; LongHair ⇒ Poet; ¬Prison; Cousin ⇒ Mutton; Poet ⇒ Policeman; Sup ⇒ Cousin; ShortHair ⇒ Prison (≡ ¬Prison ⇒ ¬ShortHair).
> Add the assumption ¬ShortHair ⇒ LongHair. Then chain:
> ¬Prison ⇒ ¬ShortHair ⇒ LongHair ⇒ Poet ⇒ Policeman ⇒ Sup ⇒ Cousin ⇒ **Mutton**.

> [!question]- 10. P = "I bought a lottery ticket", Q = "I won the jackpot". Express (a) ¬P (b) P ∨ Q (c) P ∧ Q (d) P ⇒ Q (e) ¬P ⇒ ¬Q (f) ¬P ∨ (P ∧ Q)
> (a) I didn't buy a ticket. (b) I bought a ticket or won the jackpot. (c) I bought a ticket and won. (d) If I bought a ticket, I won. (e) If I didn't buy a ticket, I didn't win. (f) Either I didn't buy a ticket, or I bought one and won: the **same as (d)**.

> [!question]- 11. T = taxes go up, D = deficit goes up. What do these say? (a) T ∨ D (b) ¬(T ∧ D) ∧ ¬(¬T ∧ ¬D) (c) (T ∧ ¬D) ∨ (D ∧ ¬T)
> (a) Taxes or the deficit will go up (or both).
> (b) and (c) both mean "**taxes or the deficit will go up, but not both**" (exclusive or).

> [!question]- 12. Alice (A) and Bob (B) telling the truth: (a) not both (b) both not (c) either is not (d) neither
> (a) ¬(A ∧ B) (b) ¬A ∧ ¬B (c) ¬A ∨ ¬B (d) ¬A ∧ ¬B

> [!question]- 13. "You must be smart or hard‑working, but not overconfident."
> (S ∨ H) ∧ ¬O

## Problem Sheet 2 · Syntax and "if…then"
> [!question]- 14. Which are not wffs? (a) ¬P ∧ Q (b) ¬(P, Q ∧ R) (c) Q¬(P ∧ Q) (d) (P ∧ Q) ⇒ P ∨ Q
> **(b)** has a comma. **(c)** has ¬ between two subformulas.

> [!question]- 15. Which are wffs? Minimise brackets and draw trees. (a) ¬(¬(P ∧ ¬¬Q)) (b) P ∧ (Q ∧ )P (c) (¬P ∧ Q) ∨ ¬(¬(R) (d) P ∨ (Q ∧ P)
> (b) and (c) are not wffs.
> (a) = ¬¬(P ∧ ¬¬Q). Tree: ¬ → ¬ → ∧ with children P and ¬ → ¬ → Q.
> (d) = P ∨ Q ∧ P. Tree: ∨ with P and (∧ with Q, P).

> [!question]- 16. Which are wffs? (a) ((P ⇒ Q) ⇒ (Q ⇒ P)) (b) P ∨ Q(∧ P) (c) (P ∨ Q) ∧ P (d) (P ∨ Q) ⇔ (R ¬S))
> (b) and (d) are not wffs.
> (a) = (P ⇒ Q) ⇒ Q ⇒ P. Writing P ⇒ Q ⇒ Q ⇒ P would mean P ⇒ (Q ⇒ (Q ⇒ P)), a different formula.
> (c) needs its brackets syntactically (P ∨ Q ∧ P means P ∨ (Q ∧ P)), though both happen to be logically equivalent to P.

> [!question]- 17. Write as "if…then": (a) A rectangle is a square if all four sides are equal. (b) …only if all four sides are equal.
> (a) If all four sides are equal, then it is a square. (b) If it is a square, then all four sides are equal.

> [!question]- 18. (a) Joel is happy whenever Amanda is happy (b) Joel is happy only if Amanda is happy (c) Joel is happy unless Amanda is not happy
> (a) If Amanda is happy, then Joel is happy. (b) If Joel is happy, then Amanda is happy. (c) If Amanda is happy, then Joel is happy.

> [!question]- 19. (a) I will play golf tomorrow unless it rains (b) I'll do it if you ask me nicely (c) Ann cries every time she watches Titanic (d) I never leave the house without locking the door
> (a) If it doesn't rain, I'll play golf. (b) If you ask nicely, I'll do it. (c) If Ann watches Titanic, she cries. (d) If I leave the house, I lock the door.

> [!question]- 20. (a) It snows whenever the wind blows from the NE (b) The apple trees will bloom if it stays warm for a week (c) Arsenal winning the league implies they beat Chelsea (d) It is necessary to walk 8 miles to reach the top of Snowdon (e) To get a professorship it is sufficient to be world‑famous (f) When you drive over 400 miles you'll need petrol (g) Your guarantee is good only if you bought the laptop under 90 days ago (h) John will go swimming unless the water is too cold
> (a) If the wind blows from the NE, it snows. (b) If it stays warm for a week, the trees bloom. (c) If Arsenal win the league, they beat Chelsea. (d) If you're at the top of Snowdon, you walked 8 miles. (e) If you're world‑famous, you get a professorship. (f) If you drive over 400 miles, you need petrol. (g) If your guarantee is good, you bought it under 90 days ago. (h) If the water isn't too cold, John swims.

> [!question]- 21. (a) The Gower is busy whenever the weather is warm (b) I can go to a better beach if I take the bus (c) To kite‑surf, you need to go to a beach (d) To swim, it's enough to go to a pool (e) You need to work hard if you want to be rich (f) You can't enjoy the beach unless you take time off
> (a) If it's warm, the Gower is busy. (b) If I take the bus, I can go to a better beach. (c) If you kite‑surf, you go to a beach. (d) If you go to a pool, you can swim. (e) If you want to be rich, you need to work hard. (f) If you don't take time off, you can't enjoy the beach.

> [!question]- 22. "Barking dogs don't bite. My dog doesn't bark." Should a thief necessarily be concerned?
> **Not necessarily**. Bark ⇒ ¬Bite with ¬Bark tells us nothing about biting.

> [!question]- 23. Express p ⊕ q, p NAND q and p NOR q with ¬, ∧, ∨.
> p ⊕ q ≡ (p ∨ q) ∧ ¬(p ∧ q) ≡ (p ∧ ¬q) ∨ (¬p ∧ q). NAND ≡ ¬(p ∧ q). NOR ≡ ¬(p ∨ q).

> [!question]- 24. Formalise Sherlock's "If I'm not mistaken, Watson, that was the Dore and Totley tunnel, and if so we shall be in Sheffield in a few minutes."
> (¬Mistaken ⇒ Tunnel) ∧ (Tunnel ⇒ Sheffield)

> [!question]- 25. I = interrupt mode, M = multiuser, K = kernel working, N = normal. (a) Formalise P1: M iff N. P2: if N then K. P3: ¬K or I. P4: if ¬M then I. P5: ¬I. (b) Can all five be true together?
> (a) P1: M ⇔ N · P2: N ⇒ K · P3: ¬K ∨ I · P4: ¬M ⇒ I · P5: ¬I
> (b) **No.** P5 forces I = F. Then P3 forces K = F and P4 forces M = T. P1 then needs N = T but P2 needs N = F. Contradiction.
> (Shortcut: ¬I ⇒ M ⇒ N ⇒ K ⇒ I, so ¬I gives I.)
