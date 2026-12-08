---
module: CS117
week: 1
lecture: R01
title: "Live lecture 1: module overview & assessment; propositions, deductions; ¬ ∧ ∨ → with in-class exercises"
source: Panopto recording "Recording - 01 - Overview, Propositional Logic I - 480p" (~85 min, Eike Neumann). Transcribed locally with Whisper
tags: [CS117, CS117/week1, panopto, logic, propositional-logic, module-info, implication, contrapositive, revision]
---

# R01 · Overview & Propositional Logic I (live lecture notes)

> [!summary] In one minute
> **The module:** modelling and analysing computing systems with maths: logic → sets, functions and relations → predicate logic → induction → **games and transition systems** (the "fun half"). It's **a problem-solving subject: solving problems *is* the module.** **Weekly rhythm:** watch the **lecture videos before Wednesday's lecture** (they're by Faron Moller), attend the lectures (recap + in-class quizzes), **do the suggested problem-sheet questions** (not submitted. Solutions come out Wed/Thu. **Don't use AI or Google before you've tried**: "like using a forklift at the gym"), go to the **Thursday labs** to discuss, then **do the weekly Canvas quiz by Friday**. **Assessment:** weekly quizzes **15%** (~10 × 1.5%, 30 min, **wrong ticks cancel right ones**), coursework **20%** (written problems, optionally in groups, mid → end of November), **exam 65%**. **Content:** propositions vs non-propositions; valid vs invalid deductions (**validity ≠ truth of the premises**. A flawed argument can go from true premises to a true conclusion, and the *same form* can then give a false one). **¬:** double negation `¬¬P ≡ P`. The negation of "all my children are boys" is "**not all**…", *not* "none…". **∧/∨:** `P ∧ ¬P` is always false. `P ∨ ¬P` is always true (**excluded middle**). ∨ is **inclusive**. **→:** false only for T → F. **"P only if Q" = P → Q. "Q whenever P" = P → Q. "X unless Y" = ¬Y → X.** **Contrapositive:** `¬Q → ¬P ≡ P → Q`. Barking dogs don't bite + "my dog doesn't bark" ⇒ **nothing** about biting.

**Lecture notes:** [[L01 Propositional Logic I]] · **Videos for this week:** [[V01 Propositional Logic (Panopto)]] · [[V02 The Syntax of Propositional Logic (Panopto)]] · **Next live lecture:** [[R05 Sets (Panopto)]] · **Transcript:** [[transcripts/Recording - 01 - Overview, Propositional Logic I - 480p|Recording 01 transcript]]

---

## Part A: Module overview `[00:00]`

### Who and what
- **Lecturer:** Eike Neumann (a mathematician by training. Works on computability and verification). **Office: CoFo 310.** **Office hours: after the Thursday 13:10 lecture.**
- The module **follows a textbook closely** (34 physical copies in the library, unlimited e-copies, linked on Canvas).
- **Aim:** basic but fundamental **mathematical methods for specifying, analysing, verifying and validating computing systems**. These skills grow in importance with AI: "AI can write your code, but can it convince a stakeholder your system does what it should?"
- It's **the first run** of this 20-credit version, so the schedule is tentative:

| Weeks | Topic |
|---|---|
| 1–2 | **Propositional logic** |
| ~3–4 | Sets, functions, relations |
| ~5 | **Predicate logic** |
| 6–7 | **Induction** and inductive data types |
| 8–10 | **Games, labelled transition systems**, analysing processes |

### Weekly workflow `[05:00]`
1. **Before Wednesday:** watch the **lecture videos** (recorded by **Faron Moller** for the previous version) and glance at the problem sheet. Prepare questions.
2. **Lectures:** a review of the last quiz, a recap of the video material, **solving exercises together**, and **in-class quizzes** (scan a QR code → Microsoft Form).
3. **Problem sheets:** lots of problems. Canvas → Modules lists **which ones to do** ("one of these three": do one, see one in a lecture, keep one for revision). **Not submitted, not assessed.**
   > [!important] "Solving problems is the main content of this module." Try *first*. **Don't use AI or Google to solve them**: "that's like going to the gym and using a forklift to lift the weights". Use AI or solutions **afterwards** to discuss.
4. **Thursday labs** (2 hours, **Computational Foundry 203 = Linux, 104 = Windows**, with TAs in both): work on problems, discuss solutions, or do the quiz. A computer isn't needed (pen and paper is fine).
5. **Weekly quiz by Friday.**

### Assessment `[10:20]`
| Component | Weight | Details |
|---|---|---|
| **Weekly Canvas quizzes** | **15%** | ~10 quizzes (~1.5% each). Released **Monday**, **close Friday end of day** (start by ~16:30). **30 minutes** (50 with reasonable adjustments). Question types: single-choice, **multiple-answer (each wrong tick cancels a right one: 1 right + 1 wrong = 0)**, numeric free text. There's a dummy quiz to practise the interface |
| **Coursework** | **20%** | written solutions to a short problem list (like the problem sheets), as a PDF on Canvas. **Optionally in groups of 2–4**. Released **mid-November**, due **end of November**, feedback before the end of term |
| **Final exam** | **65%** | |

> [!warning] Safety notice
> A Year 1 student has a **severe nut allergy** (including peanuts). **Don't eat anything containing nuts in teaching spaces.**

---

## Part B: Propositional logic `[25:00]`

### 1. Arguments, premises, conclusions
"Either this man is dead or my watch has stopped. My watch is still ticking. Therefore this man is dead."
- **Premises** (the first two statements) → **conclusion** (the last). The whole thing is a **deduction / inference**.
- It's **valid**: if you believe the premises you *must* believe the conclusion.
- The goal: **formalise** arguments so we can mechanically separate valid from invalid ones. The pipeline is **natural language (ambiguous) → propositional logic (formal) → truth table method (an algorithm) → valid / invalid**.

### 2. Statements (propositions) `[27:30]`
A **statement** = something we can assign a **truth value** (true or false) to. *There's no "unknown"*: Joel either did his homework or he didn't.
- ✅ `2 + 3 = 5` (T), `2 + 3 = 6` (F), "Joel didn't do his homework", "What Felix says is false".
- ❌ **`2 + x = 6`**: **predicated on x**. It's really a *function* from values to statements (→ predicate logic later).
- ❌ "Do your homework, Joel" (a **command**). ❌ "Is there life on Mars?" (a **question**: the *answer* has a truth value, the question doesn't).
- ❌ "What this sentence says is false": **impredicative/paradoxical**. No consistent truth value.

### 3. Valid vs invalid deductions `[33:03]`
- ✅ All men have green blood. Socrates is a man ⇒ Socrates has green blood.
- ✅ Some animals are mammals. All mammals lay eggs ⇒ some animals lay eggs.
- ❌ All men have green blood. Socrates has green blood ⇒ Socrates is a man (he could be a **green-blooded snail**).
- ❌ Some animals are mammals. Some mammals lay eggs ⇒ some animals lay eggs.
  - Here **all three statements are true** (the platypus!), but the conclusion **doesn't follow**: nothing in the premises says every mammal is an animal.
  - **The same form gives a false conclusion:** "Some even numbers are > 5. Some numbers > 5 are odd. ⇒ Some even numbers are odd." ✗

> [!tip] Key idea
> **Validity is about form, not truth.** A valid argument can have false premises. An invalid one can have a true conclusion. An argument is invalid if **its form can lead from true premises to a false conclusion**.

### 4. The language of propositional logic `[39:16]`
- It's like school **algebra**: `x² + 2y − 15` is built from variables, constants and +, −, ×, ÷, and evaluates to a **number**. Propositional formulas are built from **variables** (`P`, `Q`, `Dead`…), **constants** (truth values) and **connectives**, and evaluate to a **truth value**.
- The connectives are **¬, ∧, ∨, →, ↔**. Others (like XOR) can be **defined** from these. In fact a small subset (e.g. just ¬ and ∧) is enough to define everything.

### 5. Negation ¬ `[43:22]`
**Unary.** `¬P` reads "not P", "it is not the case that P", "P is false".

**In-class exercise: negate these:**
| Statement | ✅ Negation | ❌ Common mistake |
|---|---|---|
| The earth revolves around the sun | The earth does **not** revolve around the sun / it's not the case that… | |
| **All of my children are boys** | **Not all** of my children are boys | "**None** of my children are boys" or "All my children are not boys" (too strong: you could still have some boys) |
| `2 + 2 ≤ 4` | `2 + 2 ≰ 4` (purely syntactic), or "it's not the case that 2+2 ≤ 4" | `2 + 2 > 4` is fine for integers but **uses a mathematical fact** (a total order). "False" is correct but uses the semantics |

- **Law of double negation:** `¬¬P ≡ P` (because there are only two truth values: "the earth does not not revolve around the sun" = "it revolves"). For "not (the earth does not revolve…)", the most non-committal translation is "it is not the case that the earth does not revolve…".

### 6. Conjunction ∧ and disjunction ∨ `[53:39]`
- **`P ∧ Q`**: "P and Q", "P but Q", "not only P but also Q". True **iff both** are true.
- **`P ∨ Q`**: "P or Q", "either P or Q", "P and/or Q", "P unless Q". True **iff at least one** is true. **Always inclusive.**

**In-class exercise:**
| Formula | Values | ∧ | ∨ |
|---|---|---|---|
| `3 < 2` ? `3 < 5` | F, T | **F** | **T** |
| `5 < 4` ? `7 < 5` | F, F | **F** | **F** |
| `5 < 6` ? `6 < 8` | T, T | **T** | **T** (inclusive!) |

- Consequences of having only two truth values:
  - `P ∧ ¬P` is **always false**.
  - `P ∨ ¬P` is **always true**: the **law of the excluded middle** (there's nothing in between true and false. Philosophically contested, but assumed here).
- **Exclusive or** (often written ⊕ or +) isn't in our language. When formalising real English, **decide (or ask) which "or" is meant**. *Formalising exposes hidden ambiguities.* Defining XOR from the other connectives is a **problem-sheet exercise**.

### 7. Implication → `[63:49]`
"The trickiest connective, and one of the most important." **`P → Q` is false only when P is true and Q is false.**

| P | Q | P → Q |
|---|---|---|
| T | T | T |
| T | F | **F** |
| F | T | T |
| F | F | T |

- **Why:** → models "therefore". **You must never derive something false from something true.** From a false assumption anything goes, so F → anything is true.
- **Ways to say `P → Q`:**
  - if P then Q
  - P implies Q
  - Q if P
  - **P only if Q**
  - **Q whenever P**
  - **P is sufficient for Q**
  - **Q is necessary for P**
- E.g. `SignalRed → TrainStops`: the train may also stop for other reasons (to let passengers on) without the signal being red.

**In-class exercise: Joel and Amanda** (`JoelHappy`, `AmandaHappy`)
| Sentence | Formula | Why |
|---|---|---|
| Joel is happy **whenever** Amanda is happy | **`AmandaHappy → JoelHappy`** | "Q whenever P" = P → Q (about 25% got this wrong) |
| Joel is happy **only if** Amanda is happy | **`JoelHappy → AmandaHappy`** | if you see Joel happy, Amanda *must* be happy. Amanda's happiness is **necessary**, not sufficient (Joel may also need **ice cream**) (a 50/50 split in class) |
| Joel is happy **unless** Amanda is **not** happy | **`AmandaHappy → JoelHappy`** | "X unless Y" = **¬Y → X**, so `¬¬AmandaHappy → JoelHappy` = `AmandaHappy → JoelHappy` |

- Another reading of "X unless Y" is **¬X → Y**. Here that gives `¬JoelHappy → ¬AmandaHappy`, which is equivalent: the **law of the contrapositive**.
  > **`¬Q → ¬P ≡ P → Q`**. This is a common proof strategy: to prove P → Q, assume ¬Q and derive ¬P.
- *(The transcript loops at ~76:00 because of a Whisper glitch. The content is as above.)*

**In-class exercise: the barking dog** `[78:13]`
A sign says: "Barking dogs don't bite, but my dog doesn't bark." Should a thief **necessarily** be concerned?
- Formalise: **`Bark → ¬Bite`**, and **`¬Bark`**.
- Since `Bark` is false, the implication tells us **nothing** about `Bite`. → **No, not necessarily concerned.** The thief can't derive `Bite` (most of the class said "yes").
- (This is the fallacy of **denying the antecedent**: from P → Q and ¬P you **cannot** conclude ¬Q.)

## Quick self-test
1. What are the assessment weights? → **Quizzes 15%, coursework 20%, exam 65%.**
2. How are multiple-answer quiz questions marked? → **Correct ticks score, incorrect ticks subtract (1 right + 1 wrong = 0).**
3. Why is "some animals are mammals, some mammals lay eggs ⇒ some animals lay eggs" invalid, even though everything in it is true? → **The form allows true premises with a false conclusion (the even/odd example).**
4. Negate "all my children are boys". → **Not all my children are boys (NOT "none are boys").**
5. Name the law `P ∨ ¬P`. → **The law of the excluded middle.**
6. Formalise "P only if Q". → **P → Q**
7. Formalise "X unless Y". → **¬Y → X (equivalently ¬X → Y)**
8. What's the contrapositive of P → Q? → **¬Q → ¬P (equivalent).**
9. Given P → Q and ¬P, what follows about Q? → **Nothing.**
10. Why does F → F evaluate to true? → **Implication only forbids true → false. A false assumption constrains nothing.**
