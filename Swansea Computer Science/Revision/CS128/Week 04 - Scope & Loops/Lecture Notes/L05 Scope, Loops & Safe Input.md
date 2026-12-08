---
module: CS128
week: 4
lecture: 5
title: Variable scope, while / do-while / for loops, sentinels, structured programming, loop coverage, reading data safely
sources: [Lab Session 4 task, Canvas Ch 5 files (ScopeDemo, TaxScope), Java Guide Ch 5-7 (topics only)]
tags: [CS128, CS128/week4, scope, loops, input-validation, revision]
---

# L05 · Scope, Loops & Safe Input

> [!summary] In one minute
> A variable's **scope** is the block `{ }` it's declared in; keep scope **as small as possible**. Loops: **`while`** (test first, may run 0 times), **`do-while`** (test after, runs at least once), **`for`** (count-controlled: init; test; update). Use `for` when you know how many times, `while` when you don't (e.g. until a **sentinel** like `-99` or `done`). Avoid `break`/`continue` tricks (structured programming: one way in, one way out). Read input **safely** with `hasNextInt()` / `hasNextDouble()` and loop until it's valid, discarding bad tokens with `next()`.

**Module:** [[CS128 Overview]] · **Prev:** [[L04 Types & Conditionals]] · **Next:** [[L06 Arrays & ArrayLists]] · **Practice:** [[CS128 W04 Practice - Loops & Safe Input]]

---

## 1. Scope
```java
public static void main(String[] args) {
    int total = 0;                 // visible to the end of main
    for (int i = 0; i < 5; i++) {  // i only exists inside the loop
        int square = i * i;        // only inside this block
        total += square;
    }
    // System.out.println(i);      // ERROR: i is out of scope
    System.out.println(total);
}
```
- Declared inside `{ }` → exists only from the declaration to the closing `}`.
- You can't declare the same name twice in overlapping scopes.
- **Keep scope small**: declare variables where first needed. Fewer places can change them, so fewer bugs.
- A variable must be **definitely assigned** before use: `int count;` then `count++` → *variable might not have been initialized*.

## 2. while
```java
int count = 1;
while (count <= 100) {
    System.out.println(count);
    count++;
}
```
Three parts every loop needs: **initialise**, **test**, **update** (forget the update → infinite loop).

### Sentinel loop
```java
int sum = 0;
System.out.print("Number (-99 to stop): ");
int n = in.nextInt();
while (n != -99) {
    sum += n;
    System.out.print("Number (-99 to stop): ");
    n = in.nextInt();
}
```
Read once before the loop and again at the end of the body, so the sentinel is never processed.

## 3. do-while
```java
int choice;
do {
    System.out.print("Choose 1-3: ");
    choice = in.nextInt();
} while (choice < 1 || choice > 3);
```
Body runs **at least once**. Good for menus and "ask until valid". Note the `;` after `while (...)`.

## 4. for
```java
for (int i = 1; i <= 19; i += 2) {   // 1, 3, 5, ..., 19
    sum += i;
}
```
- `for (init; test; update)`. The counter is scoped to the loop.
- Don't change the counter inside the body.
- **Off-by-one**: `i < n` runs n times from 0; `i <= n` runs n+1 times.

### Which loop?
| Situation | Loop |
|---|---|
| Known number of repetitions | `for` |
| Unknown, may be zero times | `while` |
| Unknown, at least once (menus, validation) | `do-while` |

## 5. Nested loops
```java
for (int row = 0; row < height; row++) {
    for (int col = 0; col < length; col++) {
        System.out.print("*");
    }
    System.out.println();
}
```
Hollow box: print `*` when `row == 0 || row == height - 1 || col == 0 || col == length - 1`, otherwise a space.

## 6. Structured programming
- Each block has **one entry and one exit**. Avoid `break`/`continue` to jump out of loops and avoid `System.exit` mid-program.
- Put the exit condition in the loop test where a reader expects it.

## 7. Loop test coverage
Test each loop with **0 iterations**, **1 iteration**, and **many** (plus the maximum if there is one). Sentinel loop: sentinel first, one value then sentinel, several values.

## 8. Reading data safely
```java
Scanner in = new Scanner(System.in);
System.out.print("Enter the period of planet 1: ");
while (!in.hasNextInt()) {
    String bad = in.next();               // throw away the bad token
    System.out.print("Not a whole number. Enter the period of planet 1: ");
}
int period = in.nextInt();
```
- `hasNextInt()`, `hasNextDouble()`, `hasNextBoolean()` **check** without consuming.
- If it fails, `next()` removes the bad token, or you'll loop forever.
- Add a range check (e.g. positive) in an outer loop.

### The "odd" Scanner behaviour
`nextInt()` leaves the **newline** in the buffer, so a following `nextLine()` returns `""`. Fix: call `in.nextLine()` once to clear it, or read everything with `nextLine()` and convert with `Integer.parseInt`.

## 9. Lab 4: relative orbits
```java
thetaInner = (thetaInner + 360.0 / periodInner) % 360;
thetaOuter = (thetaOuter + 360.0 / periodOuter) % 360;
delta = Math.abs(thetaInner - thetaOuter);
```
- Loop once per day for one outer year; print every 30 days (`day % 30 == 0`).
- `delta <= 90` → outer planet in the day sky, inner planet crescent; else night sky and gibbous.
- Outer = 180, inner = 50 → day 0: inner 7.20, outer 2.00, delta 5.20.
- Autograder: file `LabTask4.java`; prompts must match **exactly**, including the trailing space.

---

## ⚠️ Common mistakes
- Using a loop variable after the loop (out of scope).
- `int count;` then `count++` (not initialised).
- Forgetting the update → infinite loop.
- `while (n != -99);` with a semicolon → infinite empty loop.
- Off-by-one (`<=` vs `<`).
- `hasNextInt()` loop without `next()` → infinite loop on bad input.
- `nextInt()` then `nextLine()` returning an empty string.

## 🔗 Related
[[L04 Types & Conditionals]] · [[L06 Arrays & ArrayLists]] · [[L07 Methods]] · [[CS128 Cheat Sheet]]

## 🃏 Flashcards
#flashcards/CS128/loops-scope

What is a variable's scope?::The block `{ }` it is declared in, from the declaration to the closing brace
Why keep scope small?::Fewer places can use or change the variable, so fewer bugs and easier reading
Which loop always runs its body at least once?::`do-while`
Which loop suits a known number of repetitions?::`for`
What three parts does every loop need?::Initialise, test, update
What is a sentinel?::A special input value (e.g. -99 or "done") that signals the end of the data
How do you check input is an int without consuming it?::`in.hasNextInt()`
Why call `in.next()` inside a safe-input loop?::To discard the bad token; otherwise `hasNextInt()` keeps failing forever
Why might `nextLine()` return "" after `nextInt()`?::`nextInt()` leaves the newline in the buffer
How many times does `for (int i = 0; i <= 5; i++)` run?::6
What are the three loop test cases for coverage?::Zero iterations, one iteration, many iterations
What does structured programming say about loops?::One entry, one exit; avoid break/continue jumps

## ✍️ Self-test
> [!question]- 1. Convert to a `for` loop: `int i = 10; while (i > 0) { System.out.println(i); i -= 2; }`
> `for (int i = 10; i > 0; i -= 2) { System.out.println(i); }` → prints 10 8 6 4 2.

> [!question]- 2. Sum the odd numbers 1 to 19 two ways.
> `for (int n = 1; n <= 19; n++) if (n % 2 == 1) sum += n;` or `for (int n = 1; n <= 19; n += 2) sum += n;` → 100.

> [!question]- 3. Why does this not compile? `for (int i = 0; i < 3; i++) { } System.out.println(i);`
> `i` is scoped to the loop.

> [!question]- 4. Write a loop that reads a positive double safely, re-prompting on non-numbers and on values ≤ 0.
> ```java
> double value = -1;
> while (value <= 0) {
>     System.out.print(prompt);
>     if (in.hasNextDouble()) {
>         value = in.nextDouble();
>     } else {
>         in.next();   // discard
>     }
> }
> ```

> [!question]- 5. What's printed? `int x = 0; do { x += 3; } while (x < 10); System.out.println(x);`
> 12

> [!question]- 6. How many stars? `for (int r = 0; r < 3; r++) for (int c = 0; c <= r; c++) System.out.print("*");`
> 1 + 2 + 3 = 6 (a triangle if you add newlines).

> [!question]- 7. Two planets with periods 50 and 180: which is the inner one, and why?
> The one with the shorter period (50); planets closer to the star orbit faster.

> [!question]- 8. Name three test inputs for a sentinel loop that sums numbers until -99.
> `-99` straight away (0 iterations, sum 0); `5, -99` (one); `1, 2, 3, -99` (many → 6).
