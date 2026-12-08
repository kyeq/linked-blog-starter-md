---
module: CS128
week: 6
type: practice
sources: [Lab Session 6 task (Refactoring the Planet Program), Java Guide Ch 9 topics]
tags: [CS128, CS128/week6, practice]
---

# W06 Practice · Methods

Based on **Lab Session 6**. Every method gets a comment and a test in `main`.
Notes: [[L07 Methods]]

## Lab stages
> [!question]- 1. Stage 1: write `cube` and test it with 0, a positive and a negative number.
> ```java
> /* Returns num cubed. Overflows int for |num| > 1290. */
> public static int cube(int num) {
>     return num * num * num;
> }
> // main: cube(0) → 0, cube(3) → 27, cube(-2) → -8
> ```

> [!question]- 2. Mini challenge: make `cube` work for values whose cube is bigger than `int` can hold.
> Use `long`: `public static long cube(long num) { return num * num * num; }` (works up to about 2 million). Beyond that, `BigInteger`.

> [!question]- 3. Stage 4: a safe positive-int reader whose parameter is the prompt.
> ```java
> /* Prompts until the user types a whole number greater than 0, and returns it. */
> public static int readPositiveInt(Scanner in, String prompt) {
>     int value = 0;
>     while (value <= 0) {
>         System.out.print(prompt);
>         if (in.hasNextInt()) {
>             value = in.nextInt();
>         } else {
>             in.next();
>         }
>     }
>     return value;
> }
> ```

> [!question]- 4. Sign-off: write the four planet methods and say when each wouldn't work.
> ```java
> /* Orbital period in Earth years for a distance in AU. Negative distance gives NaN. */
> public static double orbitalPeriod(double distanceAU) {
>     return Math.sqrt(distanceAU * distanceAU * distanceAU);
> }
>
> /* Surface gravity in Earths. Radius 0 gives Infinity/NaN. */
> public static double gravity(double mass, double radius) {
>     return mass / (radius * radius);
> }
>
> /* True if the planet is in the habitable zone and has a suitable mass. Negative luminosity gives NaN (always false). */
> public static boolean couldBeHabitable(double distance, double mass, double luminosity) {
>     double lf = Math.sqrt(luminosity);
>     return distance >= 0.75 * lf && distance <= 2.0 * lf && mass >= 0.6 && mass <= 7.0;
> }
>
> /* True if habitable and life-sign gases were detected. */
> public static boolean couldHaveLife(boolean habitable, boolean lifeSigns) {
>     return habitable && lifeSigns;
> }
> ```

> [!question]- 5. Write a reusable safe boolean reader.
> ```java
> public static boolean readBoolean(Scanner in, String prompt) {
>     System.out.print(prompt);
>     while (!in.hasNextBoolean()) {
>         in.next();
>         System.out.print("Please type true or false. " + prompt);
>     }
>     return in.nextBoolean();
> }
> ```

## Trace
> [!question]- 6. `static int f(int n) { if (n <= 1) return 1; return n * f(n - 1); }` What is `f(5)`?
> 5 × 4 × 3 × 2 × 1 = **120** (factorial).

> [!question]- 7. How many calls does naive `fib(5)` make (counting `fib(5)` itself), with base cases `fib(0)` and `fib(1)`?
> 15. (calls(n) = calls(n−1) + calls(n−2) + 1: 1, 1, 3, 5, 9, 15.)

> [!question]- 8. `static void swap(int a, int b) { int t = a; a = b; b = t; }` Does `swap(x, y)` swap x and y?
> No. Only the copies swap.

## Challenges
> [!question]- 9. Write recursive and loop versions of `gcd` and predict which is faster.
> Recursive: `if (y == 0) return x; return gcd(y, x % y);` Loop: `while (y != 0) { int r = x % y; x = y; y = r; } return x;` About the same speed, because recursion makes only one call per step (unlike Fibonacci).

> [!question]- 10. Overload `readPositiveInt` with a maximum value.
> `public static int readPositiveInt(Scanner in, String prompt, int maxVal)`: same loop, but repeat while `value <= 0 || value > maxVal`.
