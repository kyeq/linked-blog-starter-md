---
module: CS117
week: 10
type: practice
sources: [Problem Sheet 16 – Modal Logic, Problem Sheet 17 – Concurrency (no official solutions on Canvas yet; answers worked here)]
tags: [CS117, CS117/week10, practice]
---

# W10 Practice · Modal Logic & Concurrency

From **Problem Sheets 16 and 17**. There were no official solutions on Canvas when this was written, so these answers were worked out here. Check them against the solutions if they're released.
Notes: [[L16 Modal Logic]] · [[L17 Concurrency]]

## Part A · Modal logic (PS16)
> [!question]- 1. What does ⟨a⟩false say? Which process satisfies it?
> "Some a‑move leads to a state satisfying false." Nothing satisfies false, so **no process** satisfies it.

> [!question]- 2. What does [a]true say? Example?
> "Every a‑move leads to a state satisfying true." **Every process** satisfies it, e.g. 0.

> [!question]- 3. Negate without ¬, and say both in English: (a) [a](⟨b⟩true ∧ ⟨c⟩true) (b) [a]⟨b⟩(⟨a⟩true ∨ ⟨b⟩[a]false)
> (a) **⟨a⟩([b]false ∨ [c]false)**. Original: every a leads to a state that can do b and can do c. Negation: some a leads to a state that can't do b or can't do c.
> (b) **⟨a⟩[b]([a]false ∧ [b]⟨a⟩true)**. Original: after any a, some b leads to a state that can do a, or can do a b after which no a is possible. Negation: some a leads to a state where every b reaches a state that can't do a and whose every b leads to a state that can do a.

> [!question]- 4. Method: given a drawn LTS and a list like E ⊨ ⟨a⟩⟨b⟩true, E ⊨ [a][b]false, how do you check each?
> Work **inside‑out**. First mark which states satisfy the innermost formula, then the next modality: ⟨a⟩P holds where **some** a‑arrow hits a marked state; [a]P holds where **all** a‑arrows (possibly none) hit marked states. Redraw the sheet's LTS and apply this to (a)–(l).

> [!question]- 5. Method: find a distinguishing formula for W₁ and X₁ and argue minimal depth.
> Play the copy‑cat game. The number of rounds Alice needs is the minimal depth n. Turn her strategy into a formula: her move on W's side gives ⟨a⟩ on the formula for W; switching to X's side gives [a] (a "for every reply" step). To argue no smaller depth works, show Bob survives n − 1 rounds (W₁ ∼ₙ₋₁ X₁), then use Hennessy–Milner.

> [!question]- 6. Build an LTS with a state s satisfying ⟨a⟩(⟨a⟩true ∧ ⟨b⟩⟨a⟩true), ⟨a⟩⟨b⟩(⟨b⟩true ∧ [a]false) and ⟨a⟩⟨b⟩([a]false ∧ [b]false).
> One answer: s —a→ p; p —a→ 0; p —b→ q with q —a→ 0; p —b→ r with r —b→ 0; p —b→ 0.
> - First: from p you can do a, and do b to q which can do a.
> - Second: a to p, b to r, which can do b but not a.
> - Third: a to p, b to the deadlocked 0.

> [!question]- 7. Give Pₙ true of Clₙ (Cl₀ ≝ 0, Clₙ₊₁ ≝ tick.Clₙ) and false of every other Clₖ.
> **Pₙ = ⟨tick⟩ⁿ [tick]false** (n ticks are possible, then no more). Clₖ with k < n can't do n ticks; with k > n it can tick again.

> [!question]- 8. A k‑counter C_k^i (value i, 0 ≤ i ≤ k) can inc (if i < k), dec (if i > 0) and iszero (if i = 0). Give P_k^i true of C_k^i only.
> **P_k^i = ⟨dec⟩ⁱ[dec]false ∧ ⟨inc⟩^(k−i)[inc]false.** The first part pins down i (exactly i decrements to reach 0), the second pins down k − i (exactly k − i increments to reach the top), so together they fix both i and k.

> [!question]- 9. True or false? (a) ⟨a⟩(P ∧ Q) = ⟨a⟩P ∧ ⟨a⟩Q (b) ⟨a⟩(P ∨ Q) = ⟨a⟩P ∨ ⟨a⟩Q (c) [a](P ∧ Q) = [a]P ∧ [a]Q (d) [a](P ∨ Q) = [a]P ∨ [a]Q
> (a) **False.** a.p + a.q (one successor P‑only, one Q‑only) satisfies the right but not the left. (Left ⇒ right does hold.)
> (b) **True.** (c) **True.**
> (d) **False.** The same a.p + a.q satisfies [a](P ∨ Q) but neither [a]P nor [a]Q.

## Part B · Concurrency (PS17)
> [!question]- 10. Sender ≝ in.snd.S, S ≝ ack.Sender + err.snd.S (Sort {snd, ack, err}); Medium ≝ snd.(rcv.Medium + err.Medium) (Sort {snd, rcv, err}); Receiver ≝ rcv.out.ack.Receiver (Sort {rcv, ack}). Draw Sender ∥ Medium ∥ Receiver.
> (The sheet prints Receiver as snd.out.ack…, but its sort and picture show it starts with **rcv**.)
> Five states:
> 1. (Sender, Medium, Receiver) —in→ 2
> 2. (snd.S, Medium, Receiver) —snd→ 3 (Sender and Medium together)
> 3. (S, rcv.M + err.M, Receiver) —err→ 2 (Sender and Medium; retransmit) or —rcv→ 4 (Medium and Receiver)
> 4. (S, Medium, out.ack.Receiver) —out→ 5
> 5. (S, Medium, ack.Receiver) —ack→ 1 (Sender and Receiver)

> [!question]- 11. Pelican crossing: spec GDI —button→ GDW —ty→ YDW —tr→ RWB (beep loop) —tfy→ FFI (fy, fw loops) —tg→ GDI. Define TL, PL, SIG with sorts so that TL ∥ PL ∥ SIG matches.
> A first attempt:
> - TL ≝ ty.tr.tfy.FY, FY ≝ fy.FY + tg.TL; Sort(TL) = {ty, tr, tfy, fy, tg}
> - PL ≝ tr.tfy.FW, FW ≝ fw.FW + tg.PL; Sort(PL) = {tr, tfy, fw, tg}
> - SIG ≝ button.ty.tr.B, B ≝ beep.B + tfy.SIG; Sort(SIG) = {button, ty, tr, beep, tfy}
>
> **Check against the spec:** after tfy, SIG is back at its start and could do **button during the flashing phase**, which the spec forbids. So this version does **not** match.
> **Fix:** let SIG wait for tg too: B ≝ beep.B + tfy.tg.SIG, with tg added to Sort(SIG). Now button is only possible after tg, and the composition behaves like the spec (bisimilar to it).

> [!question]- 12. In Q10, which actions are done by one process alone?
> **in** (Sender only) and **out** (Receiver only). snd and err sync Sender with Medium; rcv syncs Medium with Receiver; ack syncs Sender with Receiver.

> [!question]- 13. Write an HML formula saying "after in, the system can't do another in until ack has happened" for state 1 in Q10, to depth 2.
> [in][in]false is true at state 1 (after in, the next in is impossible). A full "until" property needs recursion, which plain HML lacks. That's a known limitation.
