---
module: CS117
week: 7
type: practice
sources: [Problem Sheet 12 – Induction (+ solutions)]
tags: [CS117, CS117/week7, practice]
---

# W07 Practice · Induction Proofs

From **Problem Sheet 12**. Write each proof out in full: base case, IH stated, step, and where the IH is used.
Notes: [[L12 Inductive Proofs]]

## Sums
> [!question]- 1. Prove 1 + 2 + … + n = n(n+1)/2.
> Base n = 0: 0 = 0. Step: n(n+1)/2 + (n+1) = (n(n+1) + 2(n+1))/2 = (n+1)(n+2)/2.

> [!question]- 2. Prove 1² + … + n² = n(n+1)(2n+1)/6.
> Base 0 = 0. Step: n(n+1)(2n+1)/6 + (n+1)² = (n+1)(2n² + 7n + 6)/6 = (n+1)(n+2)(2n+3)/6.

> [!question]- 3. Prove 1 + 3 + … + (2n − 1) = n².
> Base: empty sum = 0 = 0². Step: n² + (2n + 1) = (n + 1)².

> [!question]- 4. Prove 1·2 + 2·3 + … + n(n+1) = n(n+1)(n+2)/3.
> Base 0 = 0. Step: n(n+1)(n+2)/3 + (n+1)(n+2) = (n+1)(n+2)(n+3)/3.

> [!question]- 5. Prove 1³ + … + n³ = (1 + … + n)².
> Base 0 = 0. Step: write S = 1 + … + n = n(n+1)/2, so (n+1)²·n = 2S(n+1). Then
> (sum of cubes) + (n+1)³ = S² + (n+1)²n + (n+1)² = S² + 2S(n+1) + (n+1)² = (S + n + 1)². ✓

## Divisibility
> [!question]- 6. 4ⁿ − 1 is divisible by 3.
> Base 0. Step: 4ⁿ⁺¹ − 1 = 3·4ⁿ + (4ⁿ − 1) = 3·4ⁿ + 3k = 3(4ⁿ + k).

> [!question]- 7. 6ⁿ − 1 is divisible by 5.
> Base 0. Step: 6ⁿ⁺¹ − 1 = 5·6ⁿ + (6ⁿ − 1) = 5(6ⁿ + k).

> [!question]- 8. 5²ⁿ − 1 is divisible by 6.
> Base 0. Step: 5²ⁿ⁺² − 1 = 25·5²ⁿ − 1 = 24·5²ⁿ + (5²ⁿ − 1) = 6(4·5²ⁿ + k).

> [!question]- 9. Geometric series: 1 + r + … + rⁿ = (1 − rⁿ⁺¹)/(1 − r), r ≠ 1.
> Base: 1 = (1 − r)/(1 − r). Step: add rⁿ⁺¹ = (1 − r)rⁿ⁺¹/(1 − r), giving (1 − rⁿ⁺²)/(1 − r).

## Strong induction
> [!question]- 10. A function T on ℕ is defined so that T(0) = 6 and, for n ≥ 1, T(n) refers to T applied to T of an earlier value (n − 7, or a non‑positive value for small n). Why does proving T(n) = 6 need strong induction?
> T(n) depends on T(n − 7), not T(n − 1). So you need the claim for **all** smaller values. You first prove the small cases 0..6 as base cases, then for n ≥ 7: T(n − 7) = 6 by IH, and T(6) = 6, so T(n) = T(T(n − 7)) = T(6) = 6. (Check the exact definition of T on the sheet.)

> [!question]- 11. Towers of Hanoi: show n discs need at least 2ⁿ − 1 moves.
> Base: 1 disc, 1 move. Step: to move the largest disc, the other n discs must all be stacked on one other peg. Getting them there needs ≥ 2ⁿ − 1 moves (IH), then 1 move for the big disc, then ≥ 2ⁿ − 1 to move the n discs back on top. Total ≥ 2ⁿ⁺¹ − 1.

## Structural induction
> [!question]- 12. Words w ::= ε | aw | bw. Prove aw ≠ wb for every w.
> ε: a ≠ b. aw′: IH aw′ ≠ w′b, so a(aw′) ≠ a(w′b). bw′: a(bw′) starts with a, (bw′)b starts with b.

> [!question]- 13. Trees t ::= ★ | N(t, t). Prove every tree has one more leaf than internal nodes.
> ★: 1 leaf, 0 nodes. N(t₁, t₂): leaves ℓ₁ + ℓ₂ = (n₁ + 1) + (n₂ + 1) = (1 + n₁ + n₂) + 1 = nodes + 1.

> [!question]- 14. Prove length(L₀ ++ L₁) = length(L₀) + length(L₁).
> Induction on L₀. [] case: both sides are length(L₁). x : L′ case: length(x : (L′ ++ L₁)) = 1 + length(L′ ++ L₁) = 1 + length(L′) + length(L₁) (IH) = length(x : L′) + length(L₁).

## Puzzles (induction on the number of things)
> [!question]- 15. Round‑robin tournament, no draws. Prove some player x has, for every other y, either beaten y or beaten someone who beat y.
> Strong induction on the number of players. If someone beat everybody, done. Otherwise pick any x and let Q = players who beat x (non‑empty, smaller). By IH there's a "king" w of Q. w beats x (w ∈ Q). Anyone y outside Q (other than x) lost to x, so w → x → y. So w works for everyone.

> [!question]- 16. Every pair of cities has a one‑way road in exactly one direction. Prove there's a route visiting every city exactly once.
> Induction on cities. Remove x; by IH order the rest x₁ → … → xₙ. If x → x₁, put x first. If xₙ → x, put x last. Otherwise x₁ → x and x → xₙ: take the last m with xₘ → x; then x → xₘ₊₁, so insert x between xₘ and xₘ₊₁.

> [!question]- 17. Cars on a circular track have, in total, exactly enough fuel for one lap. Prove some car can complete a lap by collecting fuel from the cars it passes.
> Induction on the number of cars. Since total fuel = track length, some car i can reach the next car (else total fuel < total distance). Merge car i+1's fuel into car i and remove car i+1: an (n−1)‑car instance. By IH some car succeeds there; the same car succeeds in the original, because car i can always reach car i+1 on its own fuel.

## Spot the flaw
> [!question]- 18. "Proof" that 1 + … + n = (n − 1)(n + 2)/2: step (k−1)(k+2)/2 + (k+1) = k(k+3)/2. What's wrong?
> No base case, and the claim is false at n = 0 or 1. The step alone proves nothing.

> [!question]- 19. "Proof" that all people are the same age, by splitting a group of n into two overlapping groups of n − 1. What's wrong?
> For n = 2 the two groups of 1 don't overlap. The step P(1) ⇒ P(2) fails, so the chain breaks.
