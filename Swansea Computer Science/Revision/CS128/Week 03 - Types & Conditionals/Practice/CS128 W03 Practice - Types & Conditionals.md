---
module: CS128
week: 3
type: practice
sources: [Lab Session 3 task (Planet Habitability), Java Guide Ch 3-4 topics]
tags: [CS128, CS128/week3, practice]
---

# W03 Practice · Types & Conditionals

Based on **Lab Session 3**. Write each one in IntelliJ, test with fixed values first, then add the Scanner.
Notes: [[L04 Types & Conditionals]]

## Types
> [!question]- 1. What's stored? `double a = 7 / 2;` `double b = (double) 7 / 2;` `int c = (int) 9.99;` `long d = Math.round(9.5);`
> a = 3.0, b = 3.5, c = 9, d = 10

> [!question]- 2. `char col = 'e';` Convert it to a 0-based column index.
> `int index = col - 'a';` → 4

> [!question]- 3. Evaluate `!(3 > 2) || (5 == 5 && 'a' < 'b')`.
> `false || (true && true)` = **true**

## Conditionals
> [!question]- 4. Stage 1: read an hour 1–24 and print morning, afternoon or night (night from 19).
> ```java
> if (hour >= 1 && hour < 12) {
>     System.out.println("Morning");
> } else if (hour < 19) {
>     System.out.println("Afternoon");
> } else {
>     System.out.println("Night");
> }
> ```
> Test 1, 11, 12, 18, 19, 24 (the boundaries). Add a check for values outside 1–24.

> [!question]- 5. Stage 2: Richter scale. < 4 "minor", < 6 "moderate", < 7 "strong", otherwise "major". Write the chain.
> ```java
> if (magnitude < 4.0) {
>     description = "minor";
> } else if (magnitude < 6.0) {
>     description = "moderate";
> } else if (magnitude < 7.0) {
>     description = "strong";
> } else {
>     description = "major";
> }
> ```

> [!question]- 6. Stage 4: a `switch` on bird name → raptor (eagle, hawk), wader (heron, curlew), seabird (gull, puffin), passerine (crow, robin).
> ```java
> switch (bird.toLowerCase()) {
>     case "eagle": case "hawk": type = "raptor"; break;
>     case "heron": case "curlew": type = "wader"; break;
>     case "gull": case "puffin": type = "seabird"; break;
>     case "crow": case "robin": type = "passerine"; break;
>     default: type = "unknown";
> }
> ```

## Assessed stage: habitability
Rules: `lf = √luminosity`; habitable if `0.75·lf ≤ distance ≤ 2.0·lf` and `0.6 ≤ mass ≤ 7.0`; could have life = habitable AND life signs.

> [!question]- 7. Work out habitable / life for Earth (1, 1, 1, lum 1, true), Pluto (40, 0.002, 0.19, 1, false) and K2-18 (0.159, 1.35, 2.6, 0.023, true).
> - **Earth**: lf = 1, 0.75 ≤ 1 ≤ 2 ✔, mass 1 ✔ → habitable **true**, life **true**.
> - **Pluto**: 40 > 2 ✘ → **false**, **false**.
> - **K2-18**: lf = √0.023 ≈ 0.152; range 0.114 to 0.303, 0.159 ✔; mass 1.35 ✔ → **true**, life **true**.

> [!question]- 8. Read the life-signs boolean safely from the user.
> `boolean lifeSigns = in.nextBoolean();` accepts `true`/`false` (any case); anything else throws `InputMismatchException` (safe input in week 4).

> [!question]- 9. Challenge: design test data for **C1 coverage** of the habitability check.
> Each condition must be tried both ways: distance too close, too far, in range; mass too small, too big, in range; life signs true/false with a habitable planet. E.g. Earth (all true), Pluto (too far), Mercury-like 0.39 AU (too close), mass 0.002 at 1 AU (too light), mass 10 at 1 AU (too heavy), Earth with false life signs.

## Spot the bug
> [!question]- 10. `if (answer == "y") { ... }` never runs when the user types y. Why and fix.
> `==` compares references. `if (answer.equals("y"))`.

> [!question]- 11. `if (temp > 0); { System.out.println("Above freezing"); }` always prints. Why?
> The stray `;` ends the if statement, so the block is unconditional.

> [!question]- 12. `if (score > 40) grade = "Pass"; else if (score > 70) grade = "Distinction";`. What's wrong?
> 75 hits the first branch. Test the highest band first (`> 70`), then `> 40`. (Also check whether 40 itself should pass: use `>=`.)
