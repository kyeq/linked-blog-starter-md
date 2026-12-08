---
module: CS128
week: 3
lecture: 6
title: Ternary operator, why == fails for Strings, decomposing problems (truck weights), Checkstyle
source: Panopto recording "CS-128 Lecture 6" (42 min, Neil Harman), auto-captions
tags: [CS128, CS128/week3, panopto, java, ternary, string-equality, problem-decomposition, mocking, checkstyle, revision]
---

# L06 · Ternary, String Equality & Decomposing Problems (Panopto notes)

> [!summary] In one minute
> **Ternary operator** `cond ? a : b` = a compact **either/or value** (for simple two-way choices only. Don't nest them). Prefer it over `yield` blocks inside switch expressions. **Why `==` fails for Strings:** Strings are **objects**. A variable stores a **reference (memory address)**, and `==` asks "**the same object?**", not "the same characters?". Java sometimes **shares** identical literal strings, so `==` *seems* to work, until it doesn't (e.g. with `substring`). **Always use `.equals()`.** Strings are **immutable**. **Decomposition (truck-weight example):** **don't get sucked into the next sub-problem.** Park it with a **placeholder variable** (like **mocking**), solve the current part, then come back. Split by **ignoring complications first** (air suspension, rigid vs articulated) and **correcting afterwards**. Name booleans `isRigid`, `hasAirSuspension`. **Checkstyle** = **static analysis** of style. **Its error count affects coursework marks.**

**Prev:** [[L05 Conditionals - if, switch & Boolean Logic (Panopto)]] · **Next:** [[L07 Loops, Scope & Input Validation (Panopto)]] · **Transcript:** [[transcripts/CS-128 Lecture 6|Lecture 6 transcript]]

---

## 1. Recap: four ways to code the tree densities `[00:01]`
1. `if / else if` with **`&&` / `||`** in the conditions.
2. **Nested `if`s** (oak → red or white).
3. A **switch statement** with an `if` inside a case. *(The lecturer dislikes this: keep switch cases to 1–2 simple lines.)*
4. A **switch expression**. This looks ideal because **every branch assigns `woodDensity`**, except that oak has two sub-cases. That needs a `{ … yield 700; }` block, which you **shouldn't write** (it's in the notes).

## 2. The ternary operator `[04:09]`
```java
double woodDensity = switch (treeType) {
    case "Sitka" -> SITKA_DENSITY;
    case "Oak"   -> treeSubtype.equals("Red") ? 750 : 700;   // ← ternary
    case "Beech" -> 750;
    default      -> 500;
};
```
- **`condition ? valueIfTrue : valueIfFalse`**. It's called **ternary** because it has **three operands**.
- Like a two-outcome switch expression: it **produces a value**.
- **Only for simple either/or choices.** Don't chain or nest them.
- Here it's the **shortest and clearest** solution. But it's not always the best: **use judgement**, and once it works, **ask "can I do this better?"** (embarrassing code gets seen by others).

## 3. Why `==` is wrong for Strings `[08:15]`
| Primitive types (lowercase) | Object types (Uppercase, e.g. `String`) |
|---|---|
| `int` (4 bytes), `double` (8 bytes), `boolean`, `char` | `String`, and more to come |
| **fixed size**, so the value is stored **directly** | **variable size** ("abc" vs "abcde"), so the variable stores a **reference: where in memory the object is** |
- A **memory address** = the numbered location of data in memory (from 0 up to billions).
- **`==` on objects compares references**: "is this *the very same object*?". **`.equals()` compares contents**: "same characters?".
- **Strings are immutable**: once created, they never change. `a + b` makes a **new** string.
- For efficiency, Java **shares identical string literals** (interning), so `"Sitka" == "Sitka"` is often true **by luck**.

**Demo:**
```java
String tree = "Sitka";
tree == "Sitka"                          // true  (shared literal, luck)
tree.equals("Sitka")                     // true  ✔
tree == "Sitka spruce".substring(0, 5)   // FALSE: a different object with the same characters!
tree.equals("Sitka spruce".substring(0, 5)) // true ✔
```
- `substring(start, length…)`: `"Sitka spruce".substring(0, 5)` = `"Sitka"` (counting from **0**. The second argument is the end index, exclusive).

> [!warning] `==` on Strings "works most of the time", which is exactly why it's dangerous. **Always use `.equals()`.**

## 4. Problem decomposition: legal truck weights `[16:33]`
**Task:** is a truck's weight legal on UK roads? (Simplified rules. The limit depends on the **number of axles**, **rigid vs articulated**, and **air suspension**.)

| Axles | Base limit (kg) | Notes |
|---|---|---|
| 2 | 17,000 | |
| 3 | 25,000 | |
| 4 | 30,000 (rigid) / 33,000 (articulated) | +3000 if articulated |
| 5 | 38,000 | |
| 6 | 44,000 | |
| + air suspension | **+2000** (only **+1000** for 4 axles) | |

### ✗ The trap: diving into everything at once
```java
if (truckWeight > 0 && ...) {          // less than WHAT?
    if (numAxles == 2) {
        if (truckWeight <= 17000) { ... }   // and then rigid? air? → 5–6 levels of nesting
```
"**Do not get sucked into solving the next problem before you've solved the first.**" Deeply nested if-if-if-if code means you didn't split the problem.

### ✓ Step 1: park the hard part behind a placeholder `[20:35]`
```java
int truckWeight = 26000;          // sensible test value (input comes LAST)
int maxTruckWeight = 25000;       // PLACEHOLDER: work it out later

if (truckWeight > 0 && truckWeight <= maxTruckWeight) {
    System.out.println("Legal");
} else {
    System.out.println("Not legal");
}
```
- The placeholder lets you **finish and test** this part now. Professionally, faking a missing or complex component is called **mocking**.
- Validity checks (`> 0`) are now possible because we have `if`.

### ✓ Step 2: base limit, ignoring complications `[24:47]`
Notice the patterns: **air suspension always adds a fixed amount**, and **only 4 axles depends on rigid vs articulated**. So ignore both for now:
```java
int maxTruckWeight = switch (numAxles) {
    case 2 -> 17000;
    case 3 -> 25000;
    case 4 -> isRigid ? 30000 : 33000;   // or fix it up afterwards with an if
    case 5 -> 38000;
    case 6 -> 44000;
    default -> 0;                        // proper error handling comes after Christmas
};
```
### ✓ Step 3: correct for the remaining factor `[31:00]`
```java
if (hasAirSuspension) {
    maxTruckWeight += (numAxles == 4) ? 1000 : 2000;
}
```
- **Boolean naming:** start with **`is`/`has`** so the name reads like a statement (`isRigid`, `hasAirSuspension`).
- Separating the rigid fix (`if (!isRigid && numAxles == 4) max += 3000;`) splits it further, but the inline ternary is arguably cleaner. **Either way, each part is solved separately.**
- Fine to stick with plain `if` and basic `switch` while learning. **The key is not solving everything in one tangled lump.**
- Compare the **leap-year / valid-date example in Chapter 4**: introduce a `daysInMonth` variable and solve it separately.

## 5. Checkstyle (static analysis) `[35:05]`
- **Static analysis** = examines your code **without running it**. Checkstyle flags **style** problems. **The number of Checkstyle errors is a factor in your coursework mark.**
- **Install (IntelliJ):** Settings → Plugins → Marketplace → **CheckStyle-IDEA** → Settings → Tools → Checkstyle → add **one of the module's two style files** (from **Chapter 0**: pick the one matching your **brace style**, end-of-line or own-line) → make it **active** (and use it as the global fallback).
- **Run:** the Checkstyle tool window → choose **your** rules file (*not* "Sun checks", which are ancient, or "Google checks", which are Android-flavoured) → scan.
- **Typical complaints:**
  - **"'26000' is a magic number"** → make it a constant.
  - **"'switch' is not followed by whitespace"** → write `switch (`.
  - **"File does not end with a newline"** → add a blank line at the end of the file.
  - Spaces around `=`, brace placement, etc. ("lots of rules and no mercy").
- **Tip:** the red underlines look like compile errors. Set **Configure inspections → Checkstyle → "No highlighting, fix available"** and view the results via the scan instead.

## Quick self-test
1. What is `x > 0 ? "pos" : "non-pos"` when x = 0? → **"non-pos"**
2. Why "ternary"? → **Three operands: condition, true value, false value.**
3. What does `==` compare for Strings? → **References (whether it's the same object), not contents.**
4. Why does `s == "Sitka"` sometimes work? → **Java shares identical string literals.**
5. What does "Strings are immutable" mean? → **They can't change. Operations create new Strings.**
6. When stuck on a sub-problem mid-way, what should you do? → **Park it with a placeholder variable, finish and test the current part, then return.**
7. What is mocking? → **Faking a complex or missing component so the rest can be tested.**
8. Good boolean names? → **`isRigid`, `hasAirSuspension`**
9. What is static analysis? → **Checking code without running it (e.g. Checkstyle).**
10. "File does not end with a newline" fix? → **Add a final newline.**
