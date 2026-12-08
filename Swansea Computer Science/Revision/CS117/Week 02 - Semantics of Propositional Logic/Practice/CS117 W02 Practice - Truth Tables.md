---
module: CS117
week: 2
type: practice
sources: [Problem Sheet 3 – Truth Tables (+ solutions)]
tags: [CS117, CS117/week2, practice]
---

# W02 Practice · Truth Tables

From **Problem Sheet 3**. Build every table on paper first.
Notes: [[L03 Propositional Logic III]]

## Basics
> [!question]- 1. Define tautology, contradiction and satisfiable.
> Tautology: true under **all** assignments. Contradiction: false under all. Satisfiable: true under **some** assignment.

> [!question]- 2. If (¬P ⇔ Q) ∧ ¬Q is true, what are P and Q?
> **P = T, Q = F**.

> [!question]- 3. When is "The match will be played only if it is not raining" false?
> Played ⇒ ¬Raining is false when the match is played **and** it's raining.

> [!question]- 4. Truth tables for (p ∨ q) ⇒ (p ∧ q) and (p ∧ q) ⇒ (p ∨ q). Tautologies?
> First: T, F, F, T for (FF, FT, TF, TT): **not** a tautology. Second: all T: **tautology**.

> [!question]- 5. Truth tables for (a) p ⇒ (¬q ∨ r) (b) ¬p ⇒ (q ⇒ r)
> (a) False only when **p = T, q = T, r = F**. (b) False only when **p = F, q = T, r = F**. Both are chains of implications: false only when every antecedent is true and the final consequent false.

> [!question]- 6. Truth tables for (a) (p ⇒ q) ∧ (¬p ⇒ r) (b) (p ⇒ q) ∨ (¬p ⇒ r)
> (a) True when p = T and q = T, or p = F and r = T ("if p then q else r"). (b) A **tautology**.

> [!question]- 7. Show ((A ⇒ B) ⇒ (((B ⇒ C) ∧ ¬C) ⇒ ¬A)) is a tautology.
> It can only be false if (A ⇒ B) is T, (B ⇒ C) ∧ ¬C is T, and ¬A is F. Then C = F, so B = F, and A = T makes A ⇒ B false. Contradiction, so it's **always true**. (This is a valid chain: A ⇒ B, B ⇒ C, ¬C ∴ ¬A.)

> [!question]- 8. Which are equivalent? (a) p (b) ¬p (c) p ⇒ ¬p (d) ¬p ⇒ p (e) p ⇒ F (f) p ⇒ T (g) F ⇒ p (h) T ⇒ p
> **{a, d, h}** · **{b, c, e}** · **{f, g}** (always true)

> [!question]- 9. Which are equivalent? ¬p ∨ q · ¬(p ∨ q) · (q ∧ p) ∨ ¬p
> **¬p ∨ q** and **(q ∧ p) ∨ ¬p** are equivalent (both are p ⇒ q). ¬(p ∨ q) is different.

> [!question]- 10. Are (p ∧ q) ∨ (¬p ∧ ¬q) and (p ∨ ¬q) ∧ (q ∨ ¬p) equivalent?
> **Yes**. Both are T, F, F, T: both say p ⇔ q.

## Arguments
> [!question]- 11. "Either John is lazy or stupid. John is stupid. ∴ John isn't lazy."
> (Lazy ∨ Stupid) ∧ Stupid ⇒ ¬Lazy. **Invalid**: Lazy = T, Stupid = T is a counterexample.

> [!question]- 12. "Either Alice or Bob is lying. Either Alice or Bob is telling the truth. ∴ Either Alice is lying or Bob is telling the truth." (A, B = telling the truth)
> (¬A ∨ ¬B) ∧ (A ∨ B) ⇒ ¬A ∨ B. **Invalid**: A = T, B = F makes the premises true and the conclusion false.

> [!question]- 13. "The butler and the cook are not both innocent. Either the butler is lying or the cook is innocent. ∴ The butler is lying or guilty."
> (¬BI ∨ ¬CI) ∧ (BL ∨ CI) ⇒ (BL ∨ ¬BI). **Valid** (tautology). For the conclusion to fail, BL = F and BI = T. Then premise 2 needs CI = T, and premise 1 needs ¬CI. Contradiction.

> [!question]- 14. "Alice and Bob won't both inherit the cottage. Alice inherits the cottage or the houseboat. Bob inherits the cottage. ∴ Alice inherits the houseboat."
> ¬(AC ∧ BC) ∧ (AC ∨ AH) ∧ BC ⇒ AH. **Valid**: BC = T forces AC = F, so AH = T.

> [!question]- 15. "Either sales go up and the boss is happy, or expenses go up and the boss isn't. ∴ Sales and expenses won't both go up."
> (S ∧ H) ∨ (E ∧ ¬H) ⇒ ¬S ∨ ¬E. **Invalid**: S = T, E = T, H = T is a counterexample.

## Puzzles
> [!question]- 16. Exactly one is true: (a) my number is 13 (b) it's 6 (c) it's > 7 (d) it's > 5 (e) it's 10. What is it?
> If n > 7 then (c) and (d) are both true. If n ≤ 5 none are true. So n is 6 or 7, and 6 makes (b) and (d) true. **n = 7**.

> [!question]- 17. Which is true? (a) All of the below (b) None of the below (c) All of the above (d) One of the above (e) None of the above (f) None of the above
> (a) would make (b) true, which contradicts (c), so (a) is false, and so (c) is false. (d) would need (b), but (b) would make (d) false, so (d) and (b) are false. So **(e) is true** and (f) is false.

> [!question]- 18. Boxes: A "no gold in this box", B "no gold in this box", C "no gold in box B". Exactly one claim is true. Where's the gold?
> B and C say the same thing, so both are false. So A's claim is true: **B has gold**, A doesn't, C unknown.

> [!question]- 19. Boxes: A "gold in this box", B "no gold in this box", C "no gold in box B". At least one true and one false.
> B and C agree. Either A true (gold in A and B) or A false (no gold in A or B). **Can't determine** any box for certain.

> [!question]- 20. "At least one of A, B has gold" and "A has no gold", said by someone who always lies or always tells the truth.
> If both were false, then neither box has gold **and** A has gold: impossible. So both are true: **B has gold**.

> [!question]- 21. Who ate the candy? Joel: "I saw Felix eat it." Felix: "If Joel had some, so did Oskar." Oskar: "I didn't." Innocent tell the truth, guilty lie. (J, F, O = innocent)
> J ⇔ ¬F and F ⇔ (O ⇒ J) (Oskar's gives O ⇔ O). Substituting gives ¬J ⇔ (O ⇒ J), true only for J = F, O = F. So **Joel and Oskar ate it**, and Felix is innocent.

> [!question]- 22. Name swap: (a) formalise that each boy holds another boy's name and no two hold the same name. (b) Joel's paper says "Oskar". Who has what?
> (a) (OJ ∨ FJ) ∧ (OF ∨ JF) ∧ (FO ∨ JO) ∧ (¬OJ ∨ ¬OF) ∧ (¬FJ ∨ ¬FO) ∧ (¬JO ∨ ¬JF)
> (b) OJ = T → ¬OF → JF → ¬JO → FO. **Joel has "Oskar", Felix has "Joel", Oskar has "Felix".**
