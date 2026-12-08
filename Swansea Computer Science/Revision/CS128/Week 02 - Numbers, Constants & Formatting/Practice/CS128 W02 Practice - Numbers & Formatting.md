---
module: CS128
week: 2
type: practice
sources: [Lab Session 2 task (Planet Calculator), Lecture 3]
tags: [CS128, CS128/week2, practice]
---

# W02 Practice · Numbers & Formatting

Based on **Lab Session 2 (Planet Calculator)**. The planet program grows through the labs and into the coursework, so keep every version.
Notes: [[L03 Numbers, Constants & Formatting]]

## Warm-up
> [!question]- 1. Evaluate `20 - 3 * 4 + 10 / 3`.
> 3*4 = 12, 10/3 = 3, so 20 − 12 + 3 = **11**.

> [!question]- 2. What is stored? `int a = 17 % 5;` `double b = 17 / 5;` `double c = 17 / 5.0;`
> a = 2, b = 3.0, c = 3.4

> [!question]- 3. `int x = 5; x += 3; x *= 2; x--;` What is x?
> 5 → 8 → 16 → **15**

> [!question]- 4. Format `Math.PI` as `3.142` and `1234567` as `1,234,567`.
> `String.format("%.3f", Math.PI)` and `String.format("%,d", 1234567)`

## The planet calculator
Formulas in Earth units: `period = Math.sqrt(distance * distance * distance)` (years, distance in AU) and `gravity = mass / (radius * radius)` (Earths). Earth gives 1.0 for both.

> [!question]- 5. Check by hand: Mars has distance 1.524 AU, mass 0.107, radius 0.532. Period and gravity?
> period = √(1.524³) = √3.540 ≈ **1.881 years**. gravity = 0.107 / 0.283 ≈ **0.378 Earths**.

> [!question]- 6. Stages 3–4: read name, distance, mass, radius and print the sentence with every number to 3 dp.
> ```java
> import java.util.Scanner;
>
> /* Reads a planet's details and prints its orbital period and surface gravity. */
> public class PlanetCalculator {
>     public static void main(String[] args) {
>         Scanner in = new Scanner(System.in);
>
>         // Read the planet's details
>         System.out.print("Planet name: ");
>         String name = in.nextLine();
>         System.out.print("Distance (AU): ");
>         double distance = in.nextDouble();
>         System.out.print("Mass (Earths): ");
>         double mass = in.nextDouble();
>         System.out.print("Radius (Earths): ");
>         double radius = in.nextDouble();
>
>         // Calculate
>         double period = Math.sqrt(distance * distance * distance);
>         double gravity = mass / (radius * radius);
>
>         // Output
>         System.out.printf("Planet %s is %.3f AU from its star, orbits in %.3f years, "
>                 + "has a mass of %.3f Earths, a radius of %.3f Earths, and a gravity of %.3f Earths.%n",
>                 name, distance, period, mass, radius, gravity);
>     }
> }
> ```

> [!question]- 7. Assessed Stage 5: convert to km and Yg using `static final` constants (km in 1 AU = 149597871, Earth radius 6371 km, Earth mass 5972 Yg). Show the constants and the converted values.
> ```java
> private static final double KM_IN_AU = 149597871;
> private static final double EARTH_RADIUS_KM = 6371;
> private static final double EARTH_MASS_YG = 5972;
> ...
> double distanceKm = distance * KM_IN_AU;
> double massYg = mass * EARTH_MASS_YG;
> double radiusKm = radius * EARTH_RADIUS_KM;
> ```
> Period and gravity are still worked out from the Earth-unit values; only the printed distance, mass and radius change units.

> [!question]- 8. Why must the conversion factors be constants rather than typed straight into the formulas?
> They're magic numbers otherwise. Named constants explain themselves, are written once (DRY), and `final` stops accidental changes.

## Swimming-pool style
> [!question]- 9. A pool is 10 m × 4 m × 2 m. Excavation costs £30 per m³. Lining costs £12 per m² of floor and walls. Total cost?
> Volume 80 m³ → £2400. Area = floor 40 + walls 2(10×2) + 2(4×2) = 40 + 40 + 16 = 96 m² → £1152. Total **£3552**.

> [!question]- 10. A program prints `Cost: 3552.0000000000005`. Fix the output to show `Cost: £3552.00`.
> `System.out.printf("Cost: £%.2f%n", cost);`
