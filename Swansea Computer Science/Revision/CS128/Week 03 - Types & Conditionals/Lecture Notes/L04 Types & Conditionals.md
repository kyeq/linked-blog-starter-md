---
module: CS128
week: 3
lecture: 4
title: double, boolean, char, identifier names, if / if-else / else-if, String equals, switch, ternary, test coverage
sources: [Lab Session 3 task, Java Guide Ch 3-4 (topics only)]
tags: [CS128, CS128/week3, types, conditionals, testing, revision]
---

# L04 · Types & Conditionals

> [!summary] In one minute
> Primitive types: `int`, `double`, `boolean`, `char` (plus `long`, `byte`...). An `int` can go into a `double` automatically, but a `double` into an `int` needs a **cast** `(int)` and **truncates**. `=` assigns, `==` compares. **Never compare Strings with `==`**: use `.equals()`. Don't compare doubles with `==` either; use a tolerance. Decisions use `if`, `if-else`, `else if` chains and `switch`. Combine conditions with `&&`, `||`, `!`. Test so that every branch runs at least once (**C1 / branch coverage**).

**Module:** [[CS128 Overview]] · **Prev:** [[L03 Numbers, Constants & Formatting]] · **Next:** [[L05 Scope, Loops & Safe Input]] · **Practice:** [[CS128 W03 Practice - Types & Conditionals]]

---

## 1. Simple data types
| Type | Holds | Literal |
|---|---|---|
| `int` | whole numbers (32-bit) | `42` |
| `long` | big whole numbers (64-bit) | `42L` |
| `double` | decimals (64-bit floating point) | `3.14`, `2.0` |
| `boolean` | `true` / `false` | `true` |
| `char` | one character | `'a'` (single quotes) |
| `String` | text (an object, capital S) | `"text"` (double quotes) |

### Mixing ints and doubles
- `int` → `double` is automatic (widening): `double d = 5;` → 5.0.
- `double` → `int` needs a cast and **chops** the fraction: `(int) 3.99` → 3. Use `Math.round` to round.
- Any `double` in an expression makes the result `double`: `5 / 2.0` → 2.5.
- Doubles are approximations: `0.1 + 0.2` is `0.30000000000000004`.

### The Math library
`Math.sqrt(x)`, `Math.pow(x, y)`, `Math.abs(x)`, `Math.round(x)`, `Math.max(a, b)`, `Math.min(a, b)`, `Math.PI`.

### char
- `char` is really a number (its Unicode code): `'a'` is 97, `'b' - 'a'` is 1.
- `(int) 'c' - (int) 'a'` → 2: handy for turning a chess column into an index.

## 2. Identifier names (very important)
- Language rules: letters, digits, `_`, `$`; can't start with a digit; can't be a reserved word; **case-sensitive**.
- Conventions:
  - variables and methods: `camelCase` (`volumeInGallons`)
  - classes: `PascalCase` (`PlanetCalculator`)
  - constants: `UPPER_SNAKE_CASE` (`KM_IN_AU`)
- Names must be **meaningful**. Avoid `x`, `temp`, `number1`, `number2`.

## 3. Booleans and comparisons
- Comparison: `==  !=  <  <=  >  >=`
- Logic: `&&` (and), `||` (or), `!` (not). `&&` and `||` **short-circuit**: the right side isn't evaluated if the left decides it.
- Store a decision in a `boolean`: `boolean habitable = mass >= 0.6 && mass <= 7.0;`
- Maths-style `0.6 <= mass <= 7.0` does **not** compile; write `0.6 <= mass && mass <= 7.0`.
- Compare doubles with a tolerance: `Math.abs(a - b) < 0.0001`.

## 4. if, if-else, else-if
```java
if (hour < 12) {
    System.out.println("Morning");
} else if (hour < 18) {
    System.out.println("Afternoon");
} else {
    System.out.println("Night");
}
```
- Only the **first** true branch runs, so order the conditions carefully.
- Always use braces, even for one statement. Without them, only the next line is controlled.
- Nested ifs are fine, but deep nesting is a smell. Combine conditions or use else-if.

### Things to avoid
- `if (x = 5)` (assignment, compile error for ints). Use `==`.
- `if (done == true)`: just write `if (done)`.
- `if (cond) { return true; } else { return false; }`: just `return cond;`.
- A `;` straight after `if (...)` ends the if: `if (x > 0); { ... }` always runs the block.

## 5. Strings and equals danger
```java
if (answer.equals("yes")) { ... }            // compares contents
if (answer.equalsIgnoreCase("YES")) { ... }   // ignores case
```
`==` on Strings compares whether they are the **same object**, not the same text. It can appear to work for literals and then fail for input.

## 6. switch
```java
switch (bird) {
    case "eagle":
    case "hawk":
        type = "raptor";
        break;
    case "crow":
        type = "passerine";
        break;
    default:
        type = "unknown";
}
```
- Works on `int`, `char`, `String`, enums. Not on `double` or `boolean`.
- Without `break`, execution **falls through** to the next case (useful for grouping, dangerous if forgotten).
- Newer arrow form: `case "crow" -> type = "passerine";` (no fall-through).

## 7. Ternary operator
`String label = (age >= 18) ? "adult" : "child";`, a compact if-else that produces a value. Use it only for simple cases.

## 8. Testing and coverage
- **Statement coverage (C0)**: every statement runs at least once.
- **Branch coverage (C1)**: every branch outcome runs, so each `if` is tried both true and false.
- Pick test data for each branch plus the **boundaries** (e.g. hour 11, 12, 17, 18).
- Testing shows the presence of bugs, never their absence.

---

## ⚠️ Common mistakes
- `str == "yes"` instead of `str.equals("yes")`.
- `(int) 2.9` expecting 3.
- `0.75 * lf <= d <= 2.0 * lf` written like maths.
- Missing `break` in `switch`.
- Ordering an else-if chain so an earlier, wider test swallows later ones (`if (x > 0) ... else if (x > 10)`).
- Using `'a'` vs `"a"` wrongly: char vs String.

## 🔗 Related
[[L03 Numbers, Constants & Formatting]] · [[L05 Scope, Loops & Safe Input]] · [[L10 Unit Testing with JUnit]] · [[CS128 Cheat Sheet]]

## 🃏 Flashcards
#flashcards/CS128/types-conditionals

How do you compare two Strings' contents?::`s1.equals(s2)` (or `equalsIgnoreCase`), never `==`
What does `(int) 7.8` give?::`7`: casting truncates
What is `'c' - 'a'`?::`2` (chars are numbers)
What naming style do Java classes use?::PascalCase, e.g. `PlanetCalculator`
What naming style do variables and methods use?::camelCase
What does short-circuit evaluation mean?::`&&`/`||` stop as soon as the result is known, so the right side may not run
What happens if you forget `break` in a switch?::Execution falls through into the next case
What is C1 coverage?::Branch coverage: every branch of every decision is executed at least once in testing
How should you compare two doubles for equality?::Check the difference is below a small tolerance: `Math.abs(a - b) < 1e-9`
Why is `if (x > 0);` dangerous?::The `;` is an empty statement, so the block after it always runs
Can a `switch` use a `double`?::No: int, char, String or enum only
Rewrite `if (ok == true)` properly.::`if (ok)`

## ✍️ Self-test
> [!question]- 1. What does this print for `hour = 12`? `if (hour < 12) A; else if (hour <= 12) B; else C;`
> B

> [!question]- 2. Write the habitability test: habitable if `0.75*lf <= distance <= 2.0*lf` and `0.6 <= mass <= 7.0`, with `lf = Math.sqrt(luminosity)`.
> ```java
> double lf = Math.sqrt(luminosity);
> boolean habitable = distance >= 0.75 * lf && distance <= 2.0 * lf
>         && mass >= 0.6 && mass <= 7.0;
> boolean couldHaveLife = habitable && lifeSigns;
> ```

> [!question]- 3. Why might `name == "Earth"` be false even when the user typed Earth?
> The input String is a different object from the literal; `==` compares references. Use `name.equals("Earth")`.

> [!question]- 4. What's printed? `int x = 3; switch (x) { case 3: System.out.print("a"); case 4: System.out.print("b"); break; default: System.out.print("c"); }`
> `ab` (falls through from 3 into 4).

> [!question]- 5. What is the minimum number of tests for C1 coverage of an if / else-if / else with three branches?
> 3: one for each branch.

> [!question]- 6. Which names are legal? `2ndPlanet`, `planet_2`, `class`, `$total`, `myPlanet`
> Legal: `planet_2`, `$total`, `myPlanet`. Illegal: `2ndPlanet` (starts with a digit) and `class` (reserved word). Style-wise prefer `myPlanet`.

> [!question]- 7. Rewrite with a ternary: `if (n % 2 == 0) s = "even"; else s = "odd";`
> `String s = (n % 2 == 0) ? "even" : "odd";`

> [!question]- 8. Why does `System.out.println(0.1 + 0.2 == 0.3);` print false?
> Doubles are binary approximations; 0.1 + 0.2 is 0.30000000000000004.
