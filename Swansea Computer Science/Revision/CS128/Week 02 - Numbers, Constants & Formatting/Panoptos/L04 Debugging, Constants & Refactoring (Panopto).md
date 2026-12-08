---
module: CS128
week: 2
lecture: 4
title: Debugger, Math library, Named Constants & Refactoring (Forest Carbon part 2)
source: Panopto recording "CS-128 Lecture 4" (49 min, Neil Harman), auto-captions
tags: [CS128, CS128/week2, panopto, java, debugger, constants, magic-numbers, final, refactoring, naming, comments, revision]
---

# L04 · Debugging, Constants & Refactoring (Panopto notes)

> [!summary] In one minute
> Finish the **Forest Carbon** program in **tested stages**. Check each stage against a **known expected value**: either print it, or use the **debugger** (**breakpoint** → **Step Over**) to watch the variables. Use the **`Math`** library: `Math.sqrt`, `Math.floor`, `Math.ceil`, `Math.pow`, `Math.PI`. Once it works, **refactor**: move code to where it logically belongs, and replace **magic numbers** with **named constants** (`static final double WOOD_DENSITY = 350;`, **UPPER_SNAKE_CASE**, declared **inside the class, outside `main`**), following **DRY**. **Never "global variables"**: only constants go up there for now. Use `final` on local variables you set once and never change, so the compiler catches accidental changes. **Comment each logical block, not each line**, plus a header comment at the top.

**Prev:** [[L03 Input, Arithmetic & Data Types (Panopto)]] · **Next:** [[L05 Conditionals - if, switch & Boolean Logic (Panopto)]] · **Transcript:** [[transcripts/CS-128 Lecture 4|Lecture 4 transcript]]

> [!note] Margaret Hamilton, who led the software development for the **Apollo** moon-landing programme, had died a few days before this lecture.

---

## 1. Build in stages, test each stage `[00:03]`
- **Get the logic right first.** Park the input (use **placeholder test values**).
- Stages: **one tree → number of trees → total carbon → output**.
- **Know the expected answer** for your test values *before* running (e.g. a 30 m tree → trunk volume ≈ **2.12 m³**).
- Write a few lines → check them → continue. Don't write hundreds of lines and then wonder where they went wrong.

## 2. IntelliJ: auto-import `[04:08]`
- **Settings → Editor → General → Auto Import → ✔ "Add unambiguous imports on the fly"**.
- (Optional: "Optimize imports on the fly" removes unused ones.)
- **Avoid wildcard imports** like `import java.util.*;`. The **style checker flags them** as bad practice.

## 3. Using the debugger `[06:10]`
1. Click a **line number** to set a **breakpoint** (a red dot).
2. Click the **bug icon** (Debug) instead of the green ▶ Run.
3. Use **Step Over** to run **one line of *your* code at a time**.
   - **Don't** use Step Into for now: it dives into library code like `System.out.println`.
4. Watch the **Variables** pane (and the inline values): `treeHeight = 30`, `treeDiameter = 6`, `trunkRadius = 0.15`, `trunkVolume ≈ 2.12` ✔
5. **Resume** runs to the next breakpoint. **Stop** ends the session. The **Console** tab shows normal output.
- It's great for **understanding** code (seeing which lines actually run) and **finding bugs**, but you need a rough idea **where** to put the breakpoint.
- IntelliJ also **compiles as you type**: red underlines and a red marker mean it won't compile.

## 4. Finishing the calculation `[10:15]`
```java
// Calculate the carbon dioxide stored in one tree
double solidMaterial = trunkVolume * 350;    // kg (wood ≈ 350 kg/m³)
double carbon = solidMaterial * 0.47;        // ~47% of wood is carbon
double carbonDioxide = carbon * 3.667;       // C (12) + 2×O (16) → ×44/12

// Calculate the number of trees in the forest
double forestArea = 1000000;                 // placeholder test value (m²)
double forestWidth = Math.sqrt(forestArea);  // assume the forest is a square
double numberOfTrees = Math.pow(Math.floor(forestWidth / treeDiameter), 2);
```
- **Circle packing in a square:** trees per side = **floor(side ÷ tree diameter)**, then square it.
- **`Math` library:**
| Method | Does |
|---|---|
| `Math.sqrt(x)` | square root |
| `Math.floor(x)` | **round down** (4.3 → 4) |
| `Math.ceil(x)` | **round up** (ceiling) |
| `Math.pow(a, b)` | aᵇ |
| `Math.PI` | π (don't type 3.1415) |

## 5. Comments strategy `[18:42]`
- A **header comment** at the top of the file. *(Leaving it out is a common coursework mistake.)*
- **One comment per logical block** (a few lines doing one task): "Get user input", "Calculate information about a single tree", "Calculate the number of trees", "Output the amount of carbon".
- **Rarely comment single lines**, only for something non-obvious (e.g. "assume the forest is a square"). Otherwise you're just **repeating the code in words**.
- Keep comments short. **There's no single correct solution.** Your judgement improves with practice.

## 6. Refactoring `[22:45]`
**Refactoring** = once it **works**, improve it **without changing its behaviour**: make it more readable, maintainable and robust.

### a) Put code where it belongs `[24:45]`
- `treeDiameter` is only needed for **spacing**, so **move it** to the "number of trees" block.
- When you move or delete something that's used, IntelliJ **immediately marks the error in red**.

### b) Magic numbers → named constants `[25:30]`
**Magic numbers** = unexplained literals scattered through the code (350, 0.47, 3.667, 0.2, 0.01…).
Why commenting them isn't enough:
- **DRY (Don't Repeat Yourself):** a value used in many places must be changed in many places, and the comments drift out of sync. *(The university's own module database stored numbers twice, and they ended up different!)*
- **Same value, different meaning:** bonus % = 0 and dividend % = 0. When one changes, which 0 is which?
- **Translation:** user-facing strings should also be constants, so they can be swapped in one place (that's how OSs get localised).

```java
public class ForestCarbon {
    static final double WOOD_DENSITY = 350;          // kg per m³
    static final double CARBON_FRACTION = 0.47;
    static final double CARBON_CO2_FACTOR = 3.667;
    static final double TREE_WIDTH_FACTOR = 0.2;
    static final double TRUNK_DIAMETER_FACTOR = 0.01;
    static final String HEIGHT_PROMPT = "Enter average tree height (m): ";

    public static void main(String[] args) { ... }
}
```
- **`static final` = "constant".** Read it as `const`. *(`const` has been a reserved word "for later use" since 1996, and it's never coming.)* Trying to change a constant is a compile error.
- **Where:** inside the class braces, **outside `main`**. (Putting `static final` inside `main` doesn't work.)
- **IntelliJ:** select the number → right-click → **Refactor → Introduce Constant** → name it. It may add `public` (that's fine).
- **`Math.PI`** for π.
- **The style checker reports "magic number" errors.** Many students ignore them in the coursework. Don't!
- Every realistic program has constants. "My program has no constants" usually means numbers or strings got missed.

> [!warning] No "global variables"
> You *can* put `static int x = 5;` up there and it compiles, but that's a **global variable** (bad practice from "when dinosaurs walked the Earth"). **For now, only constants go outside `main`.** (Other things go there in the last few weeks, and they're still not "global variables".)

### c) Layout tools `[31:00]`
- The **vertical line in the editor** = the maximum line length. **Break lines before it.**
- **Code → Reformat Code** tidies the indentation (it's not perfect, so you still need to know the right style).

## 7. Naming conventions (enforced by the style checker) `[35:00]`
| Thing | Style | Example |
|---|---|---|
| Class / program | **UpperCamelCase** | `ForestCarbon` |
| Variable | **lowerCamelCase** | `treeHeight` |
| Constant | **UPPER_SNAKE_CASE** | `WOOD_DENSITY` |
- No spaces. **No underscores except in constants.**
- The checker can't tell that `treeheight` should be `treeHeight`, so pay attention yourself.
- Avoid `var1`, `var2`… unless the problem really has numbered things. Long names are fine, because the IDE autocompletes them.

## 8. Single-assignment style & `final` `[41:07]`
- Each variable here is **set once and never changed**, with a new, well-named variable for each step (`trunkVolume → solidMaterial → carbon → carbonDioxide`). This is **easier to read and reason about**.
- "Wasting memory" isn't a concern: a `double` is **8 bytes**, and the compiler optimises anyway.
- Add **`final`** to say "I won't change this":
```java
final double trunkRadius = treeHeight * TRUNK_DIAMETER_FACTOR * 0.5;
trunkRadius += 1;   // ✗ compile error: you said it wouldn't change
```
  It lets the compiler **catch mistakes** (and optimise). It's optional, but good attention to detail.

> [!important] Lecture examples sometimes skip constants or comments to focus on one point. **You are still expected to do it properly.**

## Quick self-test
1. How do you single-step only through your own code? → **Breakpoint + Debug + Step Over**
2. `Math.floor(4.7)` vs `Math.ceil(4.2)`? → **4.0 and 5.0**
3. What's a magic number? → **An unexplained literal value in the code.**
4. Two reasons constants beat comments? → **DRY (change it in one place) + it distinguishes equal values with different meanings.**
5. How do you declare a constant, and where? → **`static final TYPE NAME = value;` inside the class, outside `main`.**
6. What's the constant naming style? → **UPPER_SNAKE_CASE**
7. What does `final` on a local variable do? → **Prevents reassignment, so the compiler catches accidental changes.**
8. What is refactoring? → **Improving working code's structure without changing what it does.**
9. Where should comments go? → **At the top of the file and before each logical block, not on every line.**
10. Why are wildcard imports discouraged? → **The style checker flags them as bad practice.**
