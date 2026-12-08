---
module: CS128
week: 6
lecture: 7
title: Writing methods, parameters and return values, pass-by-value, referential transparency, main, method guidelines, recursion
sources: [Lab Session 6 task, Canvas Ch 9 example pages (titles), Java Guide Ch 9 (topics only)]
tags: [CS128, CS128/week6, methods, recursion, revision]
---

# L07 · Methods

> [!summary] In one minute
> A **method** is a named block of code that does **one thing**: `public static int cube(int num) { return num * num * num; }`. The header gives the **return type** (`void` if nothing comes back), the **name** (a verb, camelCase) and the **parameters**. Java passes arguments **by value**: the method gets a copy, so changing a parameter doesn't change the caller's variable, *but* if the value is a **reference** (array, list, object) the method can change the thing it points to. Prefer methods that **return** a value and have no side effects (**referential transparency**). Recursion is elegant but often slow (Fibonacci); `gcd` is a good recursive example.

**Module:** [[CS128 Overview]] · **Prev:** [[L06 Arrays & ArrayLists]] · **Next:** [[L08 Classes & Objects]] · **Practice:** [[CS128 W06 Practice - Methods]]

---

## 1. Why methods?
- **Avoid repetition** (DRY): write it once, call it many times.
- **Abstraction**: `readPositiveInt("Age: ")` hides the details.
- **Readability and testing**: small named pieces you can test one by one.

## 2. Anatomy
```java
/* Returns the cube of num. Overflows for |num| > 1290. */
public static int cube(int num) {
    return num * num * num;
}
```
| Part | Here | Meaning |
|---|---|---|
| modifiers | `public static` | visible everywhere; belongs to the class (no object needed, for now) |
| return type | `int` | type of the value sent back (`void` = nothing) |
| name | `cube` | verb-like, camelCase |
| parameters | `(int num)` | inputs, each with a type |
| body | `{ return ...; }` | must `return` a value of the right type on every path |

Calling: `int c = cube(3);` the **argument** 3 is copied into the **parameter** `num`.

## 3. Returning values and void
```java
public static boolean isCube(int a, int b) {
    return a == cube(b);              // reuse cube
}

public static void printBox(int height, int width) {
    for (int r = 0; r < height; r++) {
        System.out.println("*".repeat(width));
    }
}
```
- A non-void method must return on **every** path, or it won't compile (*missing return statement*).
- `return` ends the method immediately.
- A `void` method's result can't be used in an expression.

## 4. Parameters are passed by value
```java
public static void addOne(int x) { x++; }
int n = 5; addOne(n);              // n is still 5

public static void zeroFirst(int[] arr) { arr[0] = 0; }
int[] a = {7, 8}; zeroFirst(a);    // a[0] is now 0
```
- Primitives: the method works on a **copy**.
- References: the **reference** is copied, so both point at the same array/object. Changing its contents is visible to the caller; reassigning the parameter (`arr = new int[3]`) is not.

### Referential transparency
A method is referentially transparent if the same inputs always give the same output and it has **no side effects** (no printing, no changing globals or arguments). These are easiest to test and reason about. Prefer `return` over printing inside calculation methods.

## 5. main is just a method
`public static void main(String[] args)`: Java calls it to start the program. `args` holds command-line arguments. Use `main` to **test** your other methods with fixed values.

## 6. Guidelines for good methods
- **Do one thing**. If the name needs "and", split it.
- Short (fits on a screen), with a clear verb name: `calculateGravity`, `readDouble`, `isHabitable`.
- Booleans read like questions: `isCube`, `couldHaveLife`.
- Pass what's needed as parameters; avoid relying on outside variables.
- Comment **what** it does, its parameters, what it returns, and when it **won't work** (e.g. radius 0 divides by zero). Not *how*.
- **Overloading**: same name, different parameter lists (`readNumber(String prompt)` and `readNumber(String prompt, int max)`).

## 7. Reusable safe-input methods
```java
public static double readPositiveDouble(Scanner in, String prompt) {
    double value = -1;
    while (value <= 0) {
        System.out.print(prompt);
        if (in.hasNextDouble()) {
            value = in.nextDouble();
        } else {
            in.next();
        }
    }
    return value;
}
```
Pass the Scanner in. Don't create a new Scanner in each call.

## 8. Recursion
A method that calls itself, with a **base case** that stops it.
```java
public static int gcd(int x, int y) {
    if (y == 0) {
        return x;                 // base case
    }
    return gcd(y, x % y);         // smaller problem
}
```
- `gcd(48, 18)` → `gcd(18, 12)` → `gcd(12, 6)` → `gcd(6, 0)` → **6**.
- **Fibonacci** with `fib(n-1) + fib(n-2)` makes **two** calls each time, so the work grows exponentially. A loop is far faster. That's why you "usually should not" use recursion.
- `gcd` makes only one call per step, so recursive and loop versions are about as fast.
- No base case → `StackOverflowError`.

---

## ⚠️ Common mistakes
- Missing `return` on some path (e.g. only inside an if).
- Calling a non-void method and ignoring its result (`cube(3);` does nothing useful).
- Expecting a method to change a primitive argument.
- Printing inside calculation methods instead of returning.
- Making a new `Scanner(System.in)` in every method.
- Methods that do several unrelated things.
- `int` overflow in `cube` for large inputs (use `long`).

## 🔗 Related
[[L05 Scope, Loops & Safe Input]] · [[L08 Classes & Objects]] · [[L11 Javadoc, UML & Software Engineering]] · [[CS128 Cheat Sheet]]

## 🃏 Flashcards
#flashcards/CS128/methods

What return type does a method that returns nothing have?::`void`
What's the difference between a parameter and an argument?::The parameter is the variable in the method header; the argument is the value passed in the call
How does Java pass arguments?::By value: the method gets a copy (for objects/arrays, a copy of the reference)
Can a method change the contents of an array passed to it?::Yes: the copied reference points at the same array
What is referential transparency?::Same inputs always give the same output with no side effects
What is method overloading?::Several methods with the same name but different parameter lists
What two things must a recursive method have?::A base case and a recursive call on a smaller problem
Why is naive recursive Fibonacci slow?::Each call makes two more calls, so the work grows exponentially and repeats sub-problems
What does `gcd(48, 18)` return?::6
What error comes from recursion with no base case?::`StackOverflowError`
What should a method comment say?::What it does, its parameters, what it returns, and when it won't work; not how
How should boolean methods be named?::Like questions: `isCube`, `couldHaveLife`

## ✍️ Self-test
> [!question]- 1. Write `public static double gravity(double mass, double radius)` and say when it fails.
> `return mass / (radius * radius);` It fails (gives Infinity or NaN) when radius is 0.

> [!question]- 2. What's printed? `static void change(int x, int[] a) { x = 9; a[0] = 9; }` then `int n = 1; int[] arr = {1}; change(n, arr); System.out.println(n + " " + arr[0]);`
> `1 9`

> [!question]- 3. Why won't this compile? `static int sign(int x) { if (x > 0) return 1; else if (x < 0) return -1; }`
> When x is 0 there's no return. Add a final `return 0;`.

> [!question]- 4. Write `isCube(a, b)` reusing `cube`.
> `public static boolean isCube(int a, int b) { return a == cube(b); }`

> [!question]- 5. Trace `gcd(105, 30)`.
> gcd(30, 15) → gcd(15, 0) → **15**

> [!question]- 6. Write an iterative gcd.
> `while (y != 0) { int r = x % y; x = y; y = r; } return x;`

> [!question]- 7. Split this into methods: main reads a height and width safely (> 0) and prints a box.
> `readPositiveInt(Scanner in, String prompt)` (returns int) and `printBox(int height, int width)` (void). `main` calls `readPositiveInt` twice with different prompts, then `printBox` once.

> [!question]- 8. Give two benefits of a method that returns a value instead of printing it.
> It's reusable (the caller decides what to do with the value) and easy to test automatically.
