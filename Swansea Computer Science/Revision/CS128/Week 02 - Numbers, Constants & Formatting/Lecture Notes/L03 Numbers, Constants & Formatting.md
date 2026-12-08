---
module: CS128
week: 2
lecture: 3
title: Integers and arithmetic, precedence, constants (static final), integer input, String.format, code smells
sources: [Lecture 3, Lab Session 2 task, Java Guide Ch 2 (topics only)]
tags: [CS128, CS128/week2, arithmetic, constants, formatting, revision]
---

# L03 · Numbers, Constants & Formatting

> [!summary] In one minute
> `int` holds whole numbers; `int / int` is **integer division** (`5/4` is `1`) and `%` gives the **remainder**. Java follows normal **precedence** (brackets, then `* / %`, then `+ -`, left to right). Avoid **magic numbers**: name them as **`static final` constants** in `UPPER_SNAKE_CASE` (DRY, and the compiler stops you changing them). Read numbers with `in.nextInt()` / `in.nextDouble()`. Control output with **`String.format` / `printf`**, e.g. `%.3f` for 3 decimal places. Build programs **in stages** and know the expected answer **before** you test.

**Module:** [[CS128 Overview]] · **Prev:** [[L01-02 Introduction, Software Engineering & Hello World]] · **Next:** [[L04 Types & Conditionals]] · **Practice:** [[CS128 W02 Practice - Numbers & Formatting]]

---

## 1. Integers and arithmetic
| Operator | Meaning | Example | Result |
|---|---|---|---|
| `+ - *` | add, subtract, multiply | `7 * 3` | `21` |
| `/` | divide (**integer** if both ints) | `7 / 2` | `3` |
| `%` | remainder (modulus) | `7 % 2` | `1` |
| `-x` | unary minus | `-(3+2)` | `-5` |

- `double d = 5/4;` gives **1.0**, not 1.25: the division happens in `int` *before* it's stored. Write `5/4.0` or `5.0/4`.
- `int` range is about ±2.1 billion (max `2147483647`). Beyond that it **overflows** silently. `long` holds much bigger numbers.

## 2. Precedence
1. Brackets `( )`
2. Unary `-`, `++`, `--`
3. `*  /  %` (left to right)
4. `+  -` (left to right)
5. Assignment `=  +=  -=  *=  /=`

- `2 + 3 * 4` = 14. `(2 + 3) * 4` = 20. `10 - 4 - 3` = 3 (left to right).
- If unsure, **add brackets**. It also makes the intent clear.

### Shortcut operators
`count++` (add 1), `count--`, `total += x`, `total -= x`, `total *= 5`.
> [!warning] `++` inside a bigger expression
> `x++` uses the old value then increments; `++x` increments first. Use them only as standalone statements to avoid confusion.

### The `+` trap
`"Total: " + 3 + 4` → `Total: 34` (left to right, string first). `"Total: " + (3 + 4)` → `Total: 7`. `3 + 4 + " total"` → `7 total`.

## 3. Case study: swimming pool estimator
Built in **stages**, each compiled and tested:
1. Volume = length × width × depth.
2. Excavation cost = volume × cost per m³.
3. Lining cost from the surface area (floor + 4 walls).

Lessons:
- **Know the answer before you test** (work an example by hand).
- **Values have no units in Java**: you must keep track (metres vs cm, AU vs km).
- Order inside a program: **declare constants → read inputs → calculate → output**.

## 4. Constants: `static final`
```java
public class PoolCost {
    private static final double COST_PER_CUBIC_METRE = 22.5;
    private static final int KM_IN_AU = 149597871;
    ...
}
```
- A **magic number** is an unexplained literal like `22.5` in the middle of a calculation.
- Constants follow **DRY** (Don't Repeat Yourself): change the value in one place.
- `final` means it can't be reassigned, so the compiler catches mistakes.
- Naming: `UPPER_CASE_WITH_UNDERSCORES`, and the name must say **what it is** (`VAT_RATE`, not `TWENTY`).
- A **non-static `final`** local variable is "set once": `final double area = length * width;`. Useful for values you compute once and shouldn't change.

## 5. Reading numbers
```java
Scanner in = new Scanner(System.in);
System.out.print("Depth (m): ");
int depth = in.nextInt();          // whole number
double mass = in.nextDouble();     // decimal number
```
- Type `lemon` for `nextInt()` and the program crashes with `InputMismatchException`. Safe input comes in week 4.

## 6. String formatting
```java
System.out.printf("Gravity: %.3f Earths%n", gravity);
String line = String.format("%s is %.3f AU away", name, distance);
```
| Specifier | Meaning |
|---|---|
| `%d` | integer |
| `%f` / `%.2f` | decimal (default 6 dp) / 2 decimal places |
| `%s` | string |
| `%n` | newline (platform-safe; `\n` also works) |
| `%8.2f` | width 8, 2 dp (right-aligned) |
| `%,d` | thousands separators |

Formatting **rounds** for display only; the variable keeps full precision.

## 7. Code smells, technical debt, refactoring
- **Code smell**: a sign of a deeper design problem (magic numbers, duplicated code, very long methods, bad names).
- **Technical debt**: shortcuts now that cost extra effort later.
- **Refactoring**: improving the structure **without changing behaviour** (e.g. extract constant, rename variable, extract method).

## 8. Testing intro
- **Black-box** (from the spec, inputs/outputs) vs **white-box** (from the code's structure).
- Pick test data with a known answer; include typical, boundary and odd values.

---

## ⚠️ Common mistakes
- `double avg = total / count;` with ints → truncated. Cast: `(double) total / count`.
- `687/365` = 1, not 1.88.
- Magic numbers in formulas instead of named constants.
- Constants with meaningless names (`NUMBER1`, `VALUE`).
- `%d` with a `double` → `IllegalFormatConversionException`.
- Forgetting the trailing space in a prompt (autograder output must match **exactly**).

## 🔗 Related
[[L01-02 Introduction, Software Engineering & Hello World]] · [[L04 Types & Conditionals]] · [[CS128 Cheat Sheet]]

## 🃏 Flashcards
#flashcards/CS128/numbers

What is `7 / 2` in Java?::`3` (integer division)
What is `7 % 2`?::`1` (remainder)
What does `double d = 5/4;` store?::`1.0`: the int division happens first
How do you print a double to 3 decimal places?::`System.out.printf("%.3f", x);` or `String.format("%.3f", x)`
What keyword pair makes a class-level constant?::`static final`
How should constants be named?::UPPER_SNAKE_CASE with a meaningful name, e.g. `KM_IN_AU`
What is a magic number?::An unexplained literal value written directly in code
What does DRY stand for?::Don't Repeat Yourself
What does `"A" + 1 + 2` give?::`A12`
What does `1 + 2 + "A"` give?::`3A`
What is refactoring?::Restructuring code without changing what it does
Which Scanner method reads a decimal number?::`nextDouble()`
What is the format specifier for a newline?::`%n`

## ✍️ Self-test
> [!question]- 1. Evaluate: `10 + 6 / 4 * 2 - 1`
> `6/4` = 1, `1*2` = 2, so 10 + 2 − 1 = **11**.

> [!question]- 2. Evaluate: `(10 + 6) / 4 % 3`
> 16/4 = 4, 4 % 3 = **1**.

> [!question]- 3. Rewrite with a constant: `double cost = area * 34.99;`
> `private static final double TILE_COST_PER_M2 = 34.99;` then `double cost = area * TILE_COST_PER_M2;`

> [!question]- 4. What does `System.out.printf("%.2f%n", 2.0/3);` print?
> `0.67`

> [!question]- 5. `int total = 7, count = 2;` Write the average as a double.
> `double avg = (double) total / count;` → 3.5

> [!question]- 6. Give two code smells and the refactoring that fixes each.
> Magic number → extract a named constant. Duplicated code → extract a method. (Also: bad name → rename.)

> [!question]- 7. Why can't you rely on Java to track units?
> Values are just numbers; mixing AU and km (or m and cm) gives wrong answers with no error. You track units in names and comments.

> [!question]- 8. What does `"Sum: " + 2 + 3` print, and how do you fix it to show 5?
> `Sum: 23`. Use `"Sum: " + (2 + 3)`.
