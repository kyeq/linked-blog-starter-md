---
module: CS128
week: 4
lecture: 8
title: Building loop bodies (Monte Carlo π), why testing is hard, test coverage C0/C1, designing for testability
source: Panopto recording "CS-128 Lecture 8" (46 min, Neil Harman), auto-captions
tags: [CS128, CS128/week4, panopto, java, loops, monte-carlo, casting, testing, coverage, undecidability, revision]
---

# L08 · Building Loops, Testing & Coverage (Panopto notes)

> [!summary] In one minute
> **To build a loop body, write the code to do it once, then write it again for the second time, and change the second copy until the two are identical.** That shared code is the loop body (setup moves above the loop). Example: **Monte Carlo** estimate of π/4 ≈ 0.785 using random points in a square. **`(double) a / b`** = **casting**, to avoid integer division. `Math.abs`, `Math.random()`. **Testing is fundamentally hard:** "does this program work?" is **undecidable** (Turing), formal proof is very expensive (used only for e.g. Airbus avionics), and **exhaustive testing is impossible**, because every branch can **double the number of paths** (Windows ≈ 2^5,000,000 paths). So: **measure coverage**. **C0** = every statement run at least once. **C1** = every branch taken **both ways**. **C2** = each sub-condition separately. **C∞** = all paths (impossible). IntelliJ's **Run with Coverage** shows green/red/yellow lines. **Design for testability:** "don't get sucked in" gives **fewer branches, fewer paths, less testing** (Last Biscuit example).

**Prev:** [[L07 Loops, Scope & Input Validation (Panopto)]] · **Next:** [[L09 Arrays (Panopto)]] · **Transcript:** [[transcripts/CS-128 Lecture 8|Lecture 8 transcript]]

---

## 1. Technique: "do it once, do it twice, make them the same" `[00:02]`
**Problem (Monte Carlo simulation):** a circle of radius 1 inside a 2×2 square, both centred on (0, 0).
- Circle area = πr² = **π**. Square area = **4**. Ratio = **π/4 ≈ 0.785**.
- Check it empirically: generate random points (x, y) in [−1, 1]. The point is **inside** if **x² + y² ≤ 1**. With enough points, the fraction inside → π/4.
- It's called *Monte Carlo* after the casinos (randomness).

**Steps:**
1. Write the code for **one** trial.
2. Paste it again below for the **second** trial.
3. Edit until **both copies are identical**: move declarations above (setup), and replace `count = 1` / `count = 2` with `count++`.
4. The identical block **is the loop body**. Then choose the loop type and the condition.

```java
static final double DIFF = 0.0001;            // "epsilon": how close is close enough

int countAttempts = 0;                         // setup (moved out of the body)
int inCircle = 0;
double x;
double y;
do {                                           // must run at least once before testing the ratio
    x = Math.random() * 2 - 1;                 // Math.random() gives [0,1), so this gives [-1,1)
    y = Math.random() * 2 - 1;
    countAttempts++;
    if (x * x + y * y <= 1) {
        inCircle++;
    }
} while (Math.abs((double) inCircle / countAttempts - Math.PI / 4) > DIFF);
System.out.println((double) inCircle / countAttempts + " after " + countAttempts + " attempts");
```
- **Casting:** `inCircle / countAttempts` is **int ÷ int → 0**. Writing `(double) inCircle` forces floating-point division.
- **`Math.abs`**: the estimate can be above *or* below π/4, so compare the **absolute** difference.

> [!warning] The live demo bug
> In the lecture the loop never ran, and IntelliJ warned "condition is always false". The condition was written as "**while the difference is < DIFF**", which means "keep going while we're *already close*". It should be **while the difference is > DIFF** (keep going **until** it's close), and the check needs to happen after at least one attempt. A student pointed this out at the end. **Lesson:** the loop condition says when to **continue**, not when to stop.

## 2. Why testing is hard `[17:11]`
- **Undecidability:** it's **mathematically impossible** to write a program that decides whether any given program is correct (Turing and others, before computers existed).
- **Formal proof** of correctness is possible but **hugely expensive**. It's used only for critical parts (e.g. **Airbus avionics**, with an architecture that isolates them).
- **Exhaustive testing is impossible** (the **exponential** blow-up):
  - About **10–20% of statements are branches** (`if`s, loop tests). In the worst case, each branch **doubles** the number of paths.
  - Windows ≈ 50–100 million lines → about 5 million branches → **2^5,000,000 ≈ 10^1,500,000 paths**. That's far more than the number of atoms in the universe.
  - (Paths partly merge again, so it's not quite that bad, but it's still impossible.) **So you can never guarantee software is bug-free.**
- A **function (program) graph** shows the branching structure (the IntelliJ plugin "Function Graph Overview").

**What we do instead:**
- **Design programs that need less testing** (fewer branches).
- Make tests **count**, by measuring **coverage**.
- **Automate** tests, and **structure and classify** them.
- Testing typically takes **~50% of the budget** (up to **90%** for critical systems). Many careers start as **test engineers**.

## 3. Test coverage `[23:19]`
| Level | Meaning |
|---|---|
| **C0** (statement) | every **statement/line** executed **at least once** |
| **C1** (branch) | every **branch taken in each direction** (true *and* false) at least once |
| **C2** (condition) | like C1, but each **part of a compound condition** (`a \|\| b`) is exercised separately |
| **C∞** (path) | **every path**: impossible in practice |
In practice we aim for **C0, or C1 if possible**.

### Example: C0 isn't enough `[29:40]`
```java
double cost = 5;
if (isHeavy)         { cost += 5; }
if (isFragile)       { cost += 5; }
if (isInternational) { cost += 15; }
// all true → 30
```
- **C0:** one test with everything `true` runs every line → 30 ✔.
- **Bug version:** `if (isFragile)` was typed **twice** (instead of `isHeavy`). With everything true it **still gives 30**, so C0 misses the bug.
- **C1** also requires testing each `if` **false**. With `isHeavy = false` the correct answer is 25, but the bug gives **30**, so it's caught.

## 4. Kinds of testing `[25:24]`
- **Structural testing** (formerly **white-box**): tests are based on **how the code works**. Used during development. *(This module's focus.)*
- **Functional testing** (formerly **black-box**): tests are based only on **what it should do**. *(Covered in later modules.)*
- **Smoke / sanity test:** quick, lightweight checks first. If those fail, don't waste effort on deeper tests.
- **Unit testing:** code that tests **units** of code, traditionally written **before** the code (coming later in the module).
- **Regression testing:** run regularly (e.g. **overnight**) to answer "did today's change **break** something that worked yesterday?".
- Also **integration** and **acceptance** testing (later modules).

## 5. IntelliJ: Run with Coverage `[35:00]`
- **Run → Run with Coverage** shows the **% of lines** and **% of branches** executed.
- Gutter colours: **green** = executed, **red** = not executed, **yellow** = branch only partly covered (taken one way only).
- Change the test values to turn red/yellow into green. ("Add to active suites" is meant to accumulate results across runs, but is currently buggy.)
- **100% lines + 100% branches + correct answers ≈ C0 + C1**, which gives good confidence.
- It's also a quick **debugging aid**: see which lines *didn't* run, then put a breakpoint just before them.

## 6. Design for testability: Last Biscuit `[38:02]`
*Last Biscuit* (a variant of **Nim**): two barrels of biscuits, two players. On your turn, take any number from **one** barrel, or the **same number from both**. Whoever takes the last biscuit wins (or loses, in the other version).
- **Good solution (the "don't get sucked in" approach):** solve one problem at a time, in sequence: (1) whose turn? (2) choose a barrel (3) choose how many (4) update the barrels (5) is the game over, and who won?
- **Bad solution:** "if barrel 1 → ask how many… if barrel 2 → ask how many… if both → ask how many…", with the code **duplicated** in each branch, and player 1's and player 2's turns written out separately (they only differ in the name printed!). That leads to a `break` halfway through to stop when someone wins.
- Similar line counts (~96 vs ~99, and the bad one has **no constants**), but the bad one's **function graph has far more branches**, so **far more paths to test**.
- **Planning ahead → shorter, simpler programs that need less testing.**

> [!note] A real-world aside: the **PHP security bug** (in the news at the time, and it affected Lab Tracker). It involved poor **memory management** (behind a huge share of security problems) and **`longjmp`**, "break on steroids", which is unstructured control flow. The fix removed it.

## Quick self-test
1. What's the technique for deriving a loop body? → **Write it once, write it twice, make the two identical. That's the body.**
2. What is `(double) 3 / 4`? → **0.75 (without the cast, `3 / 4` = 0)**
3. How is a point tested for being inside the unit circle? → **x² + y² ≤ 1**
4. Why can't a program check whether any program is correct? → **It's undecidable (Turing).**
5. Why is exhaustive testing impossible? → **Each branch can double the number of paths, giving an exponential blow-up.**
6. C0 vs C1? → **Every statement run vs every branch taken both ways.**
7. Which bug did C1 catch that C0 missed? → **Testing `isFragile` twice instead of `isHeavy`. Only an `isHeavy = false` test reveals it.**
8. What does yellow mean in IntelliJ coverage? → **A branch that's only been taken one way.**
9. Regression testing? → **Re-running tests (e.g. nightly) to check nothing that used to work has broken.**
10. How does good design reduce testing? → **Fewer branches mean fewer paths, so less to test.**
