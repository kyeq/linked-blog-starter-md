---
module: CS128
week: 2
lecture: 3
title: Input (Scanner), Arithmetic & Data Types; starting the Forest Carbon example
source: Panopto recording "CS-128 Lecture 3" (48 min, Neil Harman), auto-captions
tags: [CS128, CS128/week2, panopto, java, scanner, arithmetic, int, double, boolean, testing, intellij, revision]
---

# L03 · Input, Arithmetic & Data Types (Panopto notes)

> [!summary] In one minute
> Read input with a **`Scanner`** (`import java.util.Scanner;`, then `in.nextInt()`, `nextDouble()`, `nextLine()`). Typing the wrong kind of input causes a **runtime exception**: read the **last line of the stack trace that mentions your file** to find the line. **Indentation and brace style are for humans** (Java only cares about `{ }`). Pick one brace style and don't mix. **Operators:** `+ - * / %`, with normal **precedence** (brackets → × ÷ → + −). **`int / int` truncates** (5/4 = **1**), so write `5.0/4` for 1.25. **Types:** `int`, `double` (use this, **not `float`**), `boolean`, `char` (`'a'`), `String` (`"abc"`). Avoid `Integer`/`Double` for now. **Shorthands** `++ -- += *=` are fine, but **don't combine them in clever ways**. New example: **Forest Carbon**. Plan it in stages, get **test cases with expected answers and boundary values** (a legitimate use of AI), **don't read input first**, comment **each logical block**, and use the IDE's **Refactor → Rename**.

**Prev:** [[L02 Software Engineering, Java & Hello World (Panopto)]] · **Next:** [[L04 Debugging, Constants & Refactoring (Panopto)]] · **Transcript:** [[transcripts/CS-128 Lecture 3|Lecture 3 transcript]]

---

## 1. Reading input with Scanner `[00:01]`
```java
import java.util.Scanner;          // must go at the top. IDEs add imports for you

public class VolumeConverter {
    public static void main(String[] args) {
        Scanner in = new Scanner(System.in);   // connect to the keyboard
        System.out.print("Volume in gallons: "); // print (no newline) = a prompt
        int volumeInGallons = in.nextInt();    // waits for the user to type
        System.out.println(volumeInGallons + " gallons in litres is "
                + volumeInGallons * 4.546);
    }
}
```
| Method | Reads |
|---|---|
| `in.nextInt()` | an **integer** |
| `in.nextDouble()` | a **decimal** number |
| `in.nextLine()` | a **whole line of text** |
- **`import` statements:** tell Java which library classes you're using. For now, nearly all start with **`java.util`**.
- `print` vs `println`: **`println` adds a new line**. Use `print` for prompts.

### Runtime errors (exceptions) `[04:06]`
- Typing `lemon` (or `1.5`) when `nextInt()` expects an integer → **`InputMismatchException`**, because **strong typing + runtime checking**.
- The **stack trace (backtrace)** lists the calls. Most lines are library code you can't change. **Look for the line naming *your* file**, e.g. `VolumeConverter.java:9`.
- **Compile error** = the text isn't legal Java. **Runtime error** = legal code that goes wrong while running. (Handling bad input comes later.)

## 2. Layout is for humans `[06:11]`
- Java only cares about **braces**. You *could* put the whole program on one line, but it would be unreadable.
- **Indent** inside braces, and indent **continuation lines** of a split statement.
- **Brace styles:** `{` at the end of the line, **or** `{` on its own next line. Both are fine. **Never mix them.**

## 3. Arithmetic `[08:11]`
| Operator | Meaning |
|---|---|
| `+` `-` | add, subtract (`+` also **concatenates strings**) |
| `*` | multiply (**not** `x`) |
| `/` | divide (watch out with ints!) |
| `%` | **remainder** (`5 % 4` = 1) |
- **Precedence** is the same as school maths: **brackets → `* / %` → `+ -`**, not left to right. Use **brackets** to force an order: `(a + b) * 5`.

### `int` vs `double` `[10:13]`
- `nextInt()` rejects `1.5`. For non-whole numbers, declare a **`double`** and use **`nextDouble()`**.
- An `int` can be used where a `double` is expected (1 → 1.0), **but not the other way round** without explicit conversion (casting, covered in the notes).
- **Why "double"?** Early machines used **fixed-point** (the programmer decided where the decimal point went). Then **floating point** let it "float" automatically → **`float` (32 bits)**, which has a limited range and precision → **`double` (64 bits)**, "double size". **Always use `double` in this module. Don't bother with `float`.**
- **Don't use `Double` / `Integer`** (capitalised) for now. They're more complex "wrapper" types for specific situations (explained near the end of the module).

> [!warning] Integer division truncates
> ```java
> double a = 5 / 4;     // = 1.0 !! (int ÷ int → int 1, then stored as 1.0)
> double b = 5.0 / 4;   // = 1.25 ✔ (make at least one operand a double)
> int    c = 5 / 4;     // = 1
> int    r = 5 % 4;     // = 1 (remainder)
> ```

- **Doubles are approximations:** a fixed number of bits means values like 0.333… are rounded, hence output like `22.729999…` (formatting is fixed next lecture).

### Updating variables & shorthands `[16:18]`
```java
int counter = 4;
counter = counter + 1;   // "counter BECOMES counter + 1" → 5
counter++;               // add 1      counter--; // subtract 1
counter += 3;            // also -=  *=  /=
counter *= 5;
```
- History: these shorthands come from early compilers, when **parsing tokens was expensive** (`counter++` has fewer tokens than `counter = counter + 1`).
- **Use them, but never combine them** in one expression (e.g. `counter *= counter++ + ++counter`). It's well-defined, but unreadable. (`++counter` vs `counter++` differ subtly.)

## 4. Basic data types `[20:24]`
| Type | Holds | Literal |
|---|---|---|
| `int` | whole numbers | `5` |
| `double` | decimal ("real") numbers | `1.25` |
| `boolean` | **true / false** | `true`, `false` (reserved words) |
| `char` | **one** character | `'a'` (single quotes). Rarely used |
| `String` | a sequence of characters | `"Hello"` (double quotes) |
*(Lists and structured data come later.)*

---

## 5. Worked example: Forest Carbon (part 1) `[22:25]`
**Task:** estimate the **CO₂ stored** in a commercial **Sitka spruce** forest. **Collect only what you must, and calculate the rest.**

**Domain facts (ballpark estimates):**
| Fact | Value |
|---|---|
| Tree height | 25–50 m |
| Tree (canopy) diameter | ≈ **20% of height** |
| Trunk diameter | ≈ **1% of height** (a 50 m tree has a ~0.5 m trunk). Most carbon is in the trunk |
| Shapes | trees ≈ **cylinders**, forest ≈ a **square** |
| Wood density | ≈ **350 kg/m³**, **47% carbon** |
| C → CO₂ | 1 kg C ≈ **3.667 kg CO₂** (each C traps two O atoms) |
*(3.667 is rounded from 3.666…. Doubles also round, like a calculator.)*

**Stages (always break the problem down):**
1. One tree: from its **height** work out its **trunk volume** (→ carbon) and **canopy width** (→ spacing).
2. The forest: from its **area** (as a square), work out how many trees fit.
3. Total CO₂.

### Testing first, and a legitimate use of AI `[28:35]`
- Don't get AI to write the code. **Do** ask it for **test cases**, with a **precise prompt**: about 6–8 cases, only Java we've learnt so far (no loops), **output as a table** with inputs, **expected output** and **reasons**.
- **You must know the expected answer.** Otherwise a test proves nothing.
- **Boundary values** = where the behaviour changes (e.g. zero → divide by zero). Here, the **number of trees that fit** jumps at certain areas. With 25 m trees (5 m canopy):
| Area (m²) | Side (m) | Trees per side | Trees |
|---|---|---|---|
| 576 | 24 | 4 | 16 |
| **625** | 25 | **5** | 25 |
| **676** | 26 | **5** | 25 ← same as 625 |
  So **625 and 676 must give the same answer**. If they don't, the calculation is wrong.

### Using an IDE (IntelliJ) `[32:41]`
- **New Project** (store it in **OneDrive**), build system **IntelliJ**, JDK = your installed Java. **Delete the auto-generated `Main`**.
- A project is a **folder**. **Your code lives in `src`** (submit from there). **Right-click `src` → New → Java Class.**
- Shortcut: type **`psvm`** or **`main`** + Tab → `public static void main(...)`.
- Inline AI completion is fine to use, but it's often "a bit idiotic".
- **Grey variables** = declared but **not used yet**.

### Building it in stages `[35:00]`
- **Don't write the input-reading first!** You'll run the program many times while developing it. Typing input every time is tedious and **inconsistent**. **Hard-code a typical test value** and add input **last**.
- **Comments:** **one per logical block** (a few lines doing one job), preceded by a blank line. **Don't comment every line.**
```java
// Calculate information about a single tree
double treeHeight = 30;                    // first (typical) test case
double treeDiameter = treeHeight * 0.2;    // canopy width, for spacing
double trunkRadius = treeHeight * 0.01 * 0.5;   // trunk diameter × 0.5
double trunkVolume = trunkRadius * trunkRadius * 3.1415 * treeHeight; // πr²h
```
- Java has **no squaring operator**, so write `r * r` (using the **radius** is simpler than diameter / 2).
- **Keep units consistent** (metres). Java doesn't know about units.
- Why not hard-code `0.005` instead of `0.01 * 0.5`? → explained next lecture (it's about **constants** and **magic numbers**).
- **Renaming:** don't hunt through the code by hand. Use **Refactor → Rename** (right-click, or Shift+F6). It updates **every use**, matching comments, and other files.

## Quick self-test
1. Three Scanner read methods? → **`nextInt()`, `nextDouble()`, `nextLine()`**
2. What import do you need? → **`import java.util.Scanner;`**
3. The user types "lemon" for `nextInt()`. What happens? → **A runtime `InputMismatchException`.**
4. How do you find the error line in a stack trace? → **The line mentioning your own `.java` file.**
5. `7 / 2` and `7 % 2`? → **3 and 1**
6. How do you get 3.5 from 7 and 2? → **`7.0 / 2`**
7. float or double? → **double (64-bit). Ignore float.**
8. `char` vs `String` literal? → **`'a'` vs `"a"`**
9. Why not read input first when developing? → **You'd retype it on every test run, inconsistently.**
10. What's a boundary value? → **An input where behaviour changes, e.g. the area where one more row of trees fits.**
11. How do you rename a variable everywhere? → **IDE Refactor → Rename.**
