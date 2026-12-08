---
module: CS128
week: 4
lecture: 7
title: Loops (for / while / do-while), Scope & Input Validation
source: Panopto recording "CS-128 Lecture 7" (51 min, Neil Harman), auto-captions
tags: [CS128, CS128/week4, panopto, java, loops, for, while, do-while, scope, validation, break, continue, revision]
---

# L07 · Loops, Scope & Input Validation (Panopto notes)

> [!summary] In one minute
> **Sequence + selection + iteration** are all you need to write any program. Java has three equivalent loops, and the choice **signals intent**: **`for`** when you **know how many times** it'll run *by the time you reach the loop* (even if that number came from input), **`while`** when you **don't know**, and **`do…while`** when it must run **at least once** (ideal for **input validation**). Something in the body must **eventually make the condition false**, or you get an **infinite loop**. **Scope:** a variable exists only **inside the braces where it's declared**. Declare variables **where they're needed** (not all at the top), **one per line**. **Robust input:** an inner `while (!in.hasNextInt()) { in.next(); }` gets *an* integer, then an outer `do…while` checks the range. Use `in.nextLine()` after `nextInt()`. **Banned:** `while (true)`, `for (;;)`, **`continue`**, **`break`** (except a short search loop and switch), and **try/catch for input**. Loops should be **controlled by their condition** (structured programming, "Go To Considered Harmful", 1968).

**Prev:** [[L06 Ternary, String Equality & Decomposing Problems (Panopto)]] · **Next:** [[L08 Building Loops, Testing & Coverage (Panopto)]] · **Transcript:** [[transcripts/CS-128 Lecture 7|Lecture 7 transcript]]

---

## 0. Admin & style `[00:02]`
- **Lab 4** has an optional **Auto-grader** submission. **Do it**: the coursework and exam both use Auto-grader (drag and drop your code → submit → test feedback).
- **Declare one variable per line.** `int a = 1, b, c = 3;` is legal but bad practice.

## 1. The three loops `[02:06]`
```java
// for: init; condition; end-of-body action
for (int i = 0; i < 4; i++) {
    System.out.println(i);          // 0 1 2 3
}

// while: the same thing rewritten
int i = 0;                          // init just before the loop
while (i < 4) {                     // checked BEFORE each pass
    System.out.println(i);
    i++;                            // end-of-body action
}

// do-while: body first, condition after → ALWAYS runs at least once
int j = 0;
do {
    System.out.println(j);
    j++;
} while (j < 4);
```
- The **loop body** repeats **while the condition is true**. If it's false to start with, `for` and `while` run **zero times**. **`do…while` still runs once.**
- They're **interchangeable** (a lab task converts between them). We have three for **convenience and to signal intent** to readers.
- **Counter names `i`, `j`, `k`** are an accepted exception to "meaningful names" (a convention dating back to ~1955).
- **Idiom:** to do something **n** times, write `for (int i = 0; i < n; i++)`.
- **Off-by-one errors** (one iteration too many or too few) are a classic bug. Watch `<` vs `<=` and starting at 0 vs 1.
- **Debugger tip:** step through and watch `i` change and the condition flip to false.
- **Testing tip:** if the task says loop 100 times, **test with 3 first**, then scale up.

### Which loop? `[14:24]`
| Situation | Loop |
|---|---|
| Number of iterations **known when execution reaches the loop** (even if it was read from input or calculated) | **`for`** |
| **Unknown** (stop when something happens) | **`while`** |
| Must happen **at least once** (e.g. ask for input, then validate) | **`do…while`** |

## 2. Worked examples `[16:26]`
**`while`: how many years until £1000 reaches £1300 at 10%?** (the count is unknown)
```java
static final double TARGET_AMOUNT = 1300;
static final double STARTING_AMOUNT = 1000;
static final double INTEREST_PERCENT = 10;
static final double INTEREST_RATE = INTEREST_PERCENT / 100;   // 0.1

double amountSoFar = STARTING_AMOUNT;    // running total
int year = 0;                            // counter
while (amountSoFar < TARGET_AMOUNT) {
    double interestThisYear = amountSoFar * INTEREST_RATE;
    amountSoFar += interestThisYear;
    year++;
}
System.out.println(year + " years");     // 1000 → 1100 → 1210 → 1331: 3 years
```
**`for`: how much after 4 years?** (the count is known)
```java
double amountSoFar = STARTING_AMOUNT;
for (int year = 0; year < years; year++) {   // years may come from input: still a for loop
    amountSoFar += amountSoFar * INTEREST_RATE;
}
```
> [!warning] Common misunderstanding
> "I read the count from the user, so I don't know it, so I'll use a while loop." **Wrong.** By the time the code **reaches** the loop, the count is known, so it's a **`for`** loop.

## 3. Scope `[19:30]`
- **A variable exists only within the braces `{ }` it's declared in** (and nested blocks).
- `interestThisYear` is declared inside the loop body, so it's **unknown outside it** (red "cannot resolve symbol"). In the debugger it **disappears at the end of each pass** and a new one is created on the next.
- **Limit scope where you can.** **Declare variables where you need them, not all at the top** (constants are the only exception).
- If a value is needed **after** the loop, declare it **just before** the loop.

## 4. Robust input validation `[27:00]`
> [!important] **Don't use exception handling (try/catch) to validate input in this module.** It's considered bad practice here.

**Step 1: range check with `do…while`** (it needs one input before it can check):
```java
int value;                               // declared before the loop: needed after it
do {
    System.out.print("Enter a number 0-4: ");
    value = in.nextInt();                // still crashes on "lemon"
    if (value < 0 || value > 4) {
        System.out.println("Out of range, try again");
    }
} while (value < 0 || value > 4);
```
**Step 2: also reject non-integers** (a nested loop):
```java
int value;
do {
    System.out.print("Enter a number 0-4: ");
    while (!in.hasNextInt()) {           // is what they typed an int?
        System.out.println("Please enter an integer");
        in.next();                       // discard the bad token (no need to store it)
    }
    value = in.nextInt();                // now safe
    in.nextLine();                       // consume the leftover newline (see Chapter 7)
    if (value < 0 || value > 4) {
        System.out.println("Out of range, try again");
    }
} while (value < 0 || value > 4);
```
- `hasNextInt()` doesn't "read the future". The user has already typed something, and it **checks whether that token is an int**.
- **Separation of tasks:** the inner loop = "get me *an* integer". The outer loop = "is it the *right* integer?". A version with `if (hasNextInt()) … else …` inside a single loop is shorter but **mixes the two tasks**, so it's less good.
- **After `nextInt()`, call `nextLine()`** to eat the newline, especially if you'll read lines later. Otherwise you get weird "phantom input" behaviour.

## 5. Things you must NOT do `[38:43]`
| Don't | Why / instead |
|---|---|
| **`while (true)`** / **`for (;;)`** | infinite by design. A loop should end via its **condition** |
| **`continue`** | jumps back to the loop header. It's provably harder to read and more error-prone (research since 1968). **Invert the condition or use `else`** |
| **`break`** in loops | jumps out of the middle. Usually goes with `while (true)` plus several breaks, so you have to hunt for the exits. **Put the exit logic in the condition** |
| Clever `for` headers | only `for (counter = 0; counter < n; counter++)`. Never put input or printing in the header |
| `== target` as a stop test on doubles | the value may never be *exactly* equal, giving an infinite loop. Use `<` / `>=` |
**Both `break` and `continue` are penalised in the coursework marking scheme.**

**`continue` → rewrite:**
```java
// ✗
for (int i = 1; i < 20; i++) { if (i % 2 == 0) { continue; } System.out.println(i); }
// ✓
for (int i = 1; i < 20; i++) { if (i % 2 == 1) { System.out.println(i); } }
```
**`while (true)` + `break` → rewrite:**
```java
// ✓ read numbers until zero or a negative; complain about negatives
int number = in.nextInt();
while (number > 0) {
    System.out.println("You entered " + number);
    number = in.nextInt();
}
if (number < 0) {
    System.out.println("Negative numbers are not allowed");
}
```
It's shorter, **splits the two tasks**, and the **exit condition is visible in one place**.

- **Infinite-loop checklist:** does something in the body **change the condition**? Does it change it in a way that **eventually makes it false**?
- **History:** Dijkstra's **"Go To Statement Considered Harmful" (1968)**. `goto` was the ancestor of `break`. It led to **structured programming**: readability, fewer bugs, maintainability.

### The one allowed exception `[47:00]`
A **short search loop** over a list (arrays come next week) that stops when it finds the item:
```java
for (int i = 0; i < list.size(); i++) {
    if (list.get(i).equals(target)) {
        // do whatever is needed
        break;                       // acceptable here: a short 5–6 line loop
    }
}
```
The alternative (a `while` loop with a `found` flag and `!found && i < size`) is clunkier. **Anywhere else, if you think you need `break`, alarm bells should ring.**

## Quick self-test
1. What three constructs are enough for any program? → **Sequence, selection, iteration**
2. The user enters how many times to repeat. Which loop? → **`for` (the count is known when the loop is reached).**
3. Which loop always runs at least once? → **`do…while`**
4. How many times does `for (int i = 0; i < n; i++)` run? → **n**
5. What's the scope of a variable declared inside a loop body? → **Only that body. It's recreated on each pass.**
6. Where should you declare variables? → **Where they're first needed, one per line (constants at the top).**
7. How do you skip non-integer input? → **`while (!in.hasNextInt()) { in.next(); }`**
8. Why call `in.nextLine()` after `nextInt()`? → **To consume the leftover newline.**
9. What's wrong with `while (true) { … break; }`? → **The exit isn't in the condition, so it's hard to follow. Banned.**
10. When is `break` acceptable in this module? → **In switch statements, and in a short search loop.**
11. Why not `while (amount != target)` with doubles? → **It may never be exactly equal, giving an infinite loop.**
