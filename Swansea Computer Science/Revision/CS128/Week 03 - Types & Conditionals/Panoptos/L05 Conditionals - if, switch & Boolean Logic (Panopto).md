---
module: CS128
week: 3
lecture: 5
title: "Conditionals: if/else, switch & Boolean logic"
source: Panopto recording "CS-128 Lecture 5" (48 min, Neil Harman), auto-captions
tags: [CS128, CS128/week3, panopto, java, if-else, switch, boolean, conditionals, revision]
---

# L05 · Conditionals: if, switch & Boolean Logic (Panopto notes)

> [!summary] In one minute
> **`if (condition) { … } else if (…) { … } else { … }`** runs the **first** branch whose condition is true and **skips the rest**. **Compare strings with `.equals()`**, never `==`. Compare numbers with **`< <= > >= == !=`** (and **`==` is not `=`**). **Always use braces `{ }`**, even for one line: indentation means nothing to Java. **Never put `;` after `if (…)`**. With the brace-at-end-of-line style, write **`} else {`**. A **`switch`** handles equality-only multi-way choices, and **needs `break`** in each case. The modern **switch expression** (`case "x" -> value;`) is shorter and needs no `break`. **Boolean operators:** **`&&` `||` `!`**. These are **short-circuiting** (left to right, and they stop once the answer is known). **Don't use the single `&` `|` `^`.** Conditions can be **nested** or **combined**. Pick whichever reads most simply, and **check simple cases first**.

**Prev:** [[L04 Debugging, Constants & Refactoring (Panopto)]] · **Next:** [[L06 Ternary, String Equality & Decomposing Problems (Panopto)]] · **Transcript:** [[transcripts/CS-128 Lecture 5|Lecture 5 transcript]]

---

## 0. Admin `[00:01]`
- **Lab tasks are never signed off on Canvas.** Check them in **CS Lab Tracker**.
- **Auto-grader** accounts are being created (used for one lab task, the coursework and the exam). **Sample January exam questions** are on Canvas.

## 1. The `if` statement `[00:01]`
Different wood types have different densities, so we need a **decision**.
```java
String treeType = "Sitka";
double woodDensity;                       // declared, not yet assigned

if (treeType.equals("Sitka")) {
    woodDensity = SITKA_DENSITY;
} else if (treeType.equals("Balsa")) {
    woodDensity = 110;                    // (should really be a constant)
} else if (treeType.equals("Ironwood")) {
    woodDensity = 1200;
} else {
    woodDensity = 500;                    // none of the above
}
```
- **Syntax:** `if` + **a condition in brackets** (something true or false) + a block.
- **Strings:** use **`a.equals(b)`**, not `==`. Strings are **objects** (explained later in the module). Take it on trust for now.
- **Order:** conditions are checked **top to bottom**. The **first true branch runs** and **all the other `else` branches are skipped**. A final plain `else` catches everything else. With no final `else`, possibly nothing runs.
- **`else` is optional**. But then the compiler may complain "**variable might not have been initialised**". It's not clever enough to know which branch will run.
- **Separate `if`s (no `else`)** are **independent**: *every* condition is checked and several could run. An `if / else if` chain guarantees **at most one runs**, which often makes the later conditions simpler.
- **The debugger** greys out code it knows won't run, which makes it a great way to see which branch was taken.

> [!warning] The stray semicolon `[08:09]`
> ```java
> if (treeType.equals("Sitka"));      // ← ';' = an EMPTY statement
> {
>     woodDensity = SITKA_DENSITY;   // now ALWAYS runs!
> }
> ```
> This is **legal Java**, so no error, just wrong behaviour. Python converts who are learning semicolons often add them everywhere.

### Brace style with `else` `[12:18]`
```java
if (x) {          // end-of-line style → else goes on the SAME line as }
    ...
} else {
    ...
}
```
Writing `}` on one line and `else {` on the next is wrong in this style, and **the style checker will complain** (style is linked to coursework marks). The "brace on its own line" style is also fine. Just be consistent.

### Always use braces `[14:19]`
- Braces make a **compound statement**: `if` controls **the single statement after it**, and `{ … }` turns several into one.
- Braces *can* be omitted for one statement. **Never do that in this module.**
```java
if (woodDensity < 1000)
    System.out.println("will float");
    System.out.println("would make a good raft");   // ALWAYS runs. Indentation is ignored!
```
  With an `else` after it you'd at least get a compile error. Without one, it **silently does the wrong thing**.

## 2. Comparison operators `[16:19]`
| Operator | Meaning |
|---|---|
| `<` `<=` `>` `>=` | less than / or equal, greater than / or equal |
| `==` | **equal** (two `=`!) for **numbers** |
| `!=` | not equal |
- `=` is **assignment**. Using it in a condition is a classic mistake.
- **Metric trick:** 1 litre of water = a 10 cm cube = **1 kg**, so water's density is **1000 kg/m³**. **Density < 1000 floats.**

### Boolean variables `[20:28]`
```java
boolean willFloat = woodDensity < 1000;   // a condition is just a true/false value
if (willFloat) { ... }
```
Useful for giving a long, complicated condition a **readable name**.

## 3. `switch` statements `[24:59]`
For **equality-only** multi-way choices:
```java
switch (treeType) {
    case "Sitka":
        woodDensity = SITKA_DENSITY;
        break;                 // REQUIRED: otherwise it "falls through" to the next case
    case "Balsa":
        woodDensity = 110;
        break;
    default:                   // like the final else
        woodDensity = 500;
        break;                 // not strictly needed, but always include it
}
```
- It **can't do `<` or `>`**, only equals.
- **`break`** = jump past the closing brace. **Forgetting it = fall-through** into the next case, which is easy to miss.
- **`break` (and `continue`) are banned everywhere else in this module** (in the coursework marking scheme), **except in switch statements**.
- Showing off with deliberate fall-through: don't.

### Switch expressions (modern, preferred here) `[31:32]`
```java
double woodDensity = switch (treeType) {
    case "Sitka" -> SITKA_DENSITY;
    case "Balsa" -> 110;
    case "Ironwood" -> 1200;
    default -> 500;
};
```
- It **produces a value**, which is assigned once. It uses **`->`**, needs **no `break`**, and there's **no fall-through**. It's the **shortest and clearest** option for this kind of job (but plain `if`s and switch statements are also fine).

## 4. Nested & combined conditions `[33:36]`
**Nested:**
```java
} else if (treeType.equals("Oak")) {
    if (treeSubtype.equals("Red")) {
        woodDensity = 750;
    } else {                      // assumes White. Bad input like "lemon" isn't validated yet
        woodDensity = 750;
    }
}
```
**Combined with Boolean operators:**
```java
if (treeType.equals("Oak") && treeSubtype.equals("White")) { ... }
else if (treeType.equals("Oak") && treeSubtype.equals("Red")) { ... }
```
| Operator | Meaning |
|---|---|
| `&&` | **AND** (both true) |
| `\|\|` | **OR** (either or both true) |
| `!` | **NOT**, e.g. `!treeType.equals("Sitka")` |

- **Short-circuit evaluation** (unlike pure logic): evaluated **left to right**, and it **stops as soon as the result is known**. For `&&`, if the left side is false the right side **isn't evaluated**. This is handy for guards:
```java
if (divisor != 0 && total / divisor > 5) { ... }   // never divides by zero
```
- **Don't use single `&`, `|`, `^`.** They're **bitwise** operators (and on booleans they *don't* short-circuit). Code may appear to work, but it's considered wrong. `^` (exclusive OR) is sometimes misused as a "toggle". Don't.

### Leap years (Chapter 4 example) `[41:52]`
A year is a leap year if it's **divisible by 4 but not by 100, unless it's also divisible by 400**. *(2000 was a leap year; 1900 and 2100 aren't.)*
```java
boolean isLeap = (year % 4 == 0 && year % 100 != 0) || year % 400 == 0;
```
Nested or combined? **Try both and pick whichever reads most simply.** This is a matter of judgement, and it improves with practice and refactoring.

## 5. Ordering tips `[43:55]`
- **Check simple conditions first.** Once you've eliminated the easy cases, the complicated case is "whatever's left" and needs no complex test:
```java
// Instead of: if (h >= 25 && h <= 50) {OK} else if (h < 25) {short} else {tall}
if (treeHeight < 25) {
    System.out.println("Too short");
} else if (treeHeight <= 50) {
    System.out.println("OK");            // already know h >= 25
} else {
    System.out.println("Too tall");
}
```
- **Put the short branch first**, so a tiny `else` isn't lost after a huge block. (These two tips sometimes conflict, so use judgement.)

*(Next: why strings need `.equals`, the **ternary operator**, and a worked example of building a program with conditionals.)*

## Quick self-test
1. How do you test whether `String s` equals "yes"? → **`s.equals("yes")`**
2. What's wrong with `if (x = 5)`? → **`=` is assignment. Use `==`.**
3. What does `if (cond); { doIt(); }` do? → **Always runs `doIt()` (the `;` is an empty statement).**
4. Why always use braces? → **Java ignores indentation, so adding a second line later silently breaks the logic.**
5. In an `if / else if` chain, can two branches run? → **No: only the first true one.**
6. What happens if you forget `break` in a switch statement? → **Fall-through into the next case.**
7. Advantage of a switch expression? → **It returns a value, uses `->`, has no break and no fall-through.**
8. When is the right side of `a && b` skipped? → **When `a` is false (short-circuit).**
9. `&&` vs `&`? → **Logical short-circuit AND vs bitwise. Use `&&`.**
10. Is 1900 a leap year? → **No (divisible by 100 but not 400).**
