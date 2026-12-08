---
module: CS117
week: 3
lecture: V05
title: "Functions: domain, codomain, range, graphs, equality, composition, iteration"
source: Pre-recorded video "Video - 05 - Functions" (~3 min). Transcribed locally with Whisper
tags: [CS117, CS117/week3, panopto, functions, composition, revision]
---

# V05 · Functions (video notes)

> [!summary] In one minute
> A **function `f : A → B`** maps each element of A to an element of B. Think of it as a machine: you feed in a value and get one value back. A is the **domain**, B is the **codomain**, and the **range** is the subset of B that is actually produced. The **graph** of f is the set of all input–output pairs, `{(a, f(a)) | a ∈ A}`. **Two functions are equal** if they have the same domain, codomain and graph. **Composition:** if `f : A → B` and `g : B → C`, then **`g ∘ f : A → C`, `(g ∘ f)(x) = g(f(x))`** (**f is applied first**). For `f : A → A`, **`fⁿ`** means f applied n times.

**Lecture notes:** [[L05 Functions]] · **Prev video:** [[V04 Sets (Panopto)]] · **Next video:** [[V06 Properties of Functions (Panopto)]] · **Live lecture:** [[R06 Functions, Graphs (Panopto)]] · **Transcript:** [[transcripts/Video - 05 - Functions|Video 05 transcript]]

---

## 1. What a function is `[00:00]`
A function `f : A → B` takes an element of A and produces an element of B.

**Examples:**
- **Square:** `ℝ → ℝ`, `x ↦ x²`
- **Square root:** `ℝ≥0 → ℝ≥0`, `x ↦ √x`
- **Floor:** `ℝ → ℤ`, `x ↦ ⌊x⌋`, the largest integer not exceeding x
- **Score:** `Class → Marks`. Given any of the 12 students, it returns the mark they earned.

## 2. Domain, codomain, range `[01:00]`
| Term | Meaning |
|---|---|
| **Domain** | A, the set of inputs |
| **Codomain** | B, the declared set of outputs |
| **Range** | the subset of B made up of the values the function **actually produces** |

For example, `x ↦ x²` on ℝ → ℝ has codomain ℝ but range `[0, ∞)`.

## 3. Graphs `[01:40]`
- For functions ℝ → ℝ, you **plot** a point (x, f(x)) for every x, and the points form a curve.
- **In general, the graph is the set of input–output pairs:** `graph(f) = {(a, f(a)) | a ∈ A}`. For the score function, the graph is the set of (student, mark) pairs.
- **`f = g`** ⇔ they have the **same domain, the same codomain and the same graph**.

## 4. Composition and iteration `[02:30]`
- If `f : A → B` and `g : B → C`, then **`g ∘ f : A → C`** with **`(g ∘ f)(x) = g(f(x))`**.
> [!warning] Order
> In `g ∘ f`, **f is applied first, then g**. Read it right to left.
- **Example:** with `f(x) = x + 1` and `g(x) = x²`, `(g ∘ f)(2) = g(3) = 9` but `(f ∘ g)(2) = f(4) = 5`. **Composition isn't commutative.**
- **Iteration:** if `f : A → A`, write `f² = f ∘ f`, `f³ = f ∘ f ∘ f`, and so on. So `fⁿ` is f applied n times.

## Quick self-test
1. Domain, codomain and range of `⌊·⌋ : ℝ → ℤ`? → **ℝ, ℤ, and ℤ (every integer is hit).**
2. What is the graph of a function? → **The set of pairs (a, f(a)) for a in the domain.**
3. When are two functions equal? → **When they have the same domain, codomain and graph.**
4. What does `(g ∘ f)(x)` mean? → **g(f(x)): apply f first, then g.**
5. For `f(x) = 2x`, what is `f³(1)`? → **8**
