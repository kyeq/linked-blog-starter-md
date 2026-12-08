---
module: CS128
week: 4
type: practice
sources: [Lab Session 4 task (Planet Relative Orbits), Java Guide Ch 5-7 topics]
tags: [CS128, CS128/week4, practice]
---

# W04 Practice · Loops & Safe Input

Based on **Lab Session 4**. Trace by hand first, then run.
Notes: [[L05 Scope, Loops & Safe Input]]

## Trace these
> [!question]- 1. `int n = 1; while (n < 50) n *= 3; System.out.println(n);`
> 1 → 3 → 9 → 27 → 81. Prints **81**.

> [!question]- 2. `for (int i = 5; i > 0; i--) if (i % 2 == 0) System.out.print(i);`
> `42`

> [!question]- 3. `int total = 0; for (int i = 1; i <= 4; i++) for (int j = 1; j <= i; j++) total++;`
> 1 + 2 + 3 + 4 = **10**

> [!question]- 4. `int k = 10; do { k -= 4; } while (k > 0); System.out.println(k);`
> 10 → 6 → 2 → −2. Prints **−2**.

## Lab stages
> [!question]- 5. Stage 1: count to 100 with `for`.
> `for (int count = 1; count <= 100; count++) { System.out.println(count); }`

> [!question]- 6. Stage 2 mini challenge: why does changing `int count = 0;` to `int count;` give a compiler error?
> Java requires local variables to be definitely assigned before they're read; `count++` or `count < 50` reads it.

> [!question]- 7. Stage 4/5: print a hollow 5 × 3 box of stars.
> ```java
> for (int row = 0; row < height; row++) {
>     for (int col = 0; col < length; col++) {
>         boolean edge = row == 0 || row == height - 1 || col == 0 || col == length - 1;
>         System.out.print(edge ? "*" : " ");
>     }
>     System.out.println();
> }
> ```
> ```
> *****
> *   *
> *****
> ```

> [!question]- 8. Stage 6: with outer = 180 and inner = 50, what is printed for day 0? (Update angles at the start of each loop, then print.)
> inner = 360/50 = 7.20, outer = 360/180 = 2.00, delta = 5.20 → `Delta 5.20: day 0: inner angle: 7.20 outer angle 2.00: outer planet - day sky; inner planet - crescent`

> [!question]- 9. Same planets: what is delta on day 30 (the 31st update)?
> inner = 31 × 7.2 = 223.2; outer = 31 × 2 = 62; delta = 161.2 → **night sky, gibbous**.

> [!question]- 10. Assessed stage 7: read two periods safely (positive ints only), decide which is the inner planet, keep scope small. Sketch the input part.
> ```java
> int period1 = readPositiveInt(in, "Enter the period of planet 1: ");
> int period2 = readPositiveInt(in, "Enter the period of planet 2: ");
> int periodInner = Math.min(period1, period2);
> int periodOuter = Math.max(period1, period2);
> ```
> Where `readPositiveInt` loops: print prompt; if `hasNextInt()` read it and accept if > 0; else `next()` to discard. (Before methods are taught, write the loop inline twice.)

## Debug
> [!question]- 11. This never ends when the user types `lemon`. Why? `while (!in.hasNextInt()) { System.out.print("Again: "); }`
> The bad token is never removed. Add `in.next();` inside the loop.

> [!question]- 12. `int age = in.nextInt(); String name = in.nextLine();` and `name` is empty. Fix.
> Add `in.nextLine();` after `nextInt()` to consume the leftover newline, then read the name.

## Challenge
> [!question]- 13. Print a right-angled triangle of height 4 using nested loops.
> `for (int r = 1; r <= 4; r++) { for (int c = 0; c < r; c++) System.out.print("*"); System.out.println(); }`
