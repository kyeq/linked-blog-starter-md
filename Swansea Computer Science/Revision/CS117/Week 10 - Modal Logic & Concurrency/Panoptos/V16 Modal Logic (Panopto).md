---
module: CS117
week: 10
lecture: V16
title: "Modal logic (HML): may/must, ⟨a⟩ and [a] modalities, syntax & semantics, De Morgan for modalities, distinguishing formulas for debugging non-equivalent processes"
source: Pre-recorded video "Video - 16 - Modal Logic" (~13 min). Transcribed locally with Whisper
tags: [CS117, CS117/week10, panopto, modal-logic, hml, bisimulation, verification, revision]
---

# V16 · Modal Logic (video notes)

> [!summary] In one minute
> The difference between processes is naturally described with the **modal verbs "may" and "must"**. **Hennessy–Milner Logic (HML)** is propositional logic plus two modalities:
> - **⟨a⟩P**: "**may** do a and reach a state where P holds", i.e. **some** a-successor satisfies P.
> - **[a]P**: "**must** reach a state satisfying P after any a", i.e. **all** a-successors satisfy P (vacuously true if there are none).
>
> **Negation pushes through** them like quantifiers: **¬⟨a⟩P ≡ [a]¬P** and **¬[a]P ≡ ⟨a⟩¬P**.
>
> **Use for debugging.** If a spec E and an implementation F aren't equivalent, a tool can either **play the copycat game** against you (as the winning player), or give a **distinguishing formula** that's true of E and false of F, e.g. **[10p][10p]⟨tea⟩true** separates V1 from V2.

**Lecture notes:** [[L16 Modal Logic]] · **Prev video:** [[V15 Bisimulation (Panopto)]] · **Next video:** [[V17 Concurrency (Panopto)]] · **Related live lecture:** [[R17 Labelled Transition Systems and Bisimulation (Panopto)]] · **Transcript:** [[transcripts/Video - 16 - Modal Logic|Video 16 transcript]]

---

## 1. "May" and "must" `[00:00]`
The vending machines ([[V15 Bisimulation (Panopto)]]):
- **V2 and V3:** "we **may** do 10p, then **may** do 10p, and end up where we **cannot** do coffee". The choice was made inside the machine.
- **V1:** "**however** we do 10p, then **however** we do 10p, we **must** end up where we **may** do coffee".

This is exactly the language used to explain **why the spoiler wins** the copycat game. HML gives a shorthand for it:
```
⟨10p⟩⟨10p⟩¬⟨coffee⟩true      — true of V2, V3; false of V1
[10p][10p]⟨coffee⟩true        — true of V1; false of V2, V3
```
- **Why `true` after ⟨coffee⟩?** The syntax needs a property after the modality, and "can do coffee and reach *some* state" is ⟨coffee⟩true.

## 2. Syntax (BNF) `[03:00]`
```
P, Q ::= true | false | P ∨ Q | P ∧ Q | ¬P | ⟨a⟩P | [a]P
```
⟨a⟩ is the **diamond** and [a] is the **box**.

## 3. Semantics: E ⊨ P ("state E satisfies P") `[04:09]`
| Formula | E ⊨ … iff |
|---|---|
| `true` | always |
| `false` | never |
| `P ∨ Q` | E ⊨ P **or** E ⊨ Q |
| `P ∧ Q` | E ⊨ P **and** E ⊨ Q |
| `¬P` | E ⊭ P |
| **`⟨a⟩P`** | **∃E′. E —a→ E′ and E′ ⊨ P** (at least one a-move to a P-state; others may fail) |
| **`[a]P`** | **∀E′. if E —a→ E′ then E′ ⊨ P** (every a-move lands in P) |

> [!warning] [a]P is **vacuously true** if E has no a-transitions. For example, `0 ⊨ [a]false`.

### Small example `[07:00]`
`E ≝ a.a.0` and `F ≝ a.a.0 + a.0` (F does either two a's or one).
- **F ⊨ ⟨a⟩¬⟨a⟩true**: F can do an a and reach a state that can't do another a (the a.0 branch). E can't, so **E ⊭** it.
- **E ⊨ [a]⟨a⟩true**: every a from E leads somewhere that can do another a. **F ⊭** it.

## 4. Negation is definable (modal De Morgan) `[08:13]`
```
¬true      ≡ false               ¬false     ≡ true
¬(P ∧ Q)   ≡ ¬P ∨ ¬Q              ¬(P ∨ Q)   ≡ ¬P ∧ ¬Q
¬⟨a⟩P      ≡ [a]¬P                ¬[a]P      ≡ ⟨a⟩¬P
```
- "It's not possible to do a and reach P" = "**every** a leads to ¬P".
- ⟨a⟩ behaves like **∃** and [a] behaves like **∀** (compare [[V09 Predicate Logic (Panopto)]]).

## 5. Explaining non-equivalence: debugging a spec and an implementation `[09:00]`
You check an **implementation F** against a **specification E**, and the tool says **E ≁ F**. How can you find the bug?
1. **Play the game.** The spoiler has a winning strategy, so the tool plays as the spoiler and lets you try as the duplicator, **with backtracking**. Getting stuck shows you *where* the behaviours diverge. (If you wrongly think two equivalent states differ, the tool can play as the duplicator to convince you.)
2. **Distinguishing formula.** If E ≁ F, there's an HML formula **true of E and false of F**. For example, for V1 vs V2 the tool outputs **`[10p][10p]⟨tea⟩true`**: "after any two coins V1 can always serve tea". V2 fails this, which points to the bug.

> [!tip] The deep fact behind this is the Hennessy–Milner theorem: for image-finite LTSs, **E ~ F ⇔ E and F satisfy exactly the same HML formulas**. See [[L16 Modal Logic]].

## Quick self-test
1. Read `⟨a⟩P` and `[a]P` aloud. → **"May do a and reach P" / "must reach P after any a".**
2. When does E ⊨ [a]P hold vacuously? → **When E has no a-transitions.**
3. Push negation through `¬[a]⟨b⟩true`. → **⟨a⟩[b]false**
4. Give a formula true of V1 but not of V3. → **[10p][10p]⟨coffee⟩true (or ⟨tea⟩true)**
5. Does `a.a.0 + a.0` satisfy `[a]⟨a⟩true`? → **No. The a.0 branch reaches 0.**
6. Give two ways a tool can explain non-equivalence. → **Play the copycat game as the spoiler, or give a distinguishing HML formula.**
