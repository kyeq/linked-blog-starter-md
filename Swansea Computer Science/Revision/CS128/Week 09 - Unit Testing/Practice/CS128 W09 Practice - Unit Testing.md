---
module: CS128
week: 9
type: practice
sources: [Lab Session 8 task (Unit Testing with JUnit)]
tags: [CS128, CS128/week9, practice]
---

# W09 Practice · Unit Testing

Based on the **Week 9 JUnit task** (Lab Session 8, due Fri 11 Dec). Use a Maven project in IntelliJ.
Notes: [[L10 Unit Testing with JUnit]]

## TemperatureConverter
°F = °C × 9/5 + 32 and °C = (°F − 32) × 5/9.

> [!question]- 1. Write the class.
> ```java
> public class TemperatureConverter {
>     public static double celsiusToFahrenheit(double c) {
>         return c * 9.0 / 5.0 + 32;
>     }
>     public static double fahrenheitToCelsius(double f) {
>         return (f - 32) * 5.0 / 9.0;
>     }
> }
> ```
> Watch out: `c * 9 / 5` is fine with a double `c`, but `(f - 32) * (5 / 9)` gives 0 because `5/9` is integer division.

> [!question]- 2. Write the four required tests in one go (0→32, 100→212, 32→0, 212→100).
> ```java
> @Test void freezingCtoF() { Assertions.assertEquals(32.0, TemperatureConverter.celsiusToFahrenheit(0), 0.001); }
> @Test void boilingCtoF()  { Assertions.assertEquals(212.0, TemperatureConverter.celsiusToFahrenheit(100), 0.001); }
> @Test void freezingFtoC() { Assertions.assertEquals(0.0, TemperatureConverter.fahrenheitToCelsius(32), 0.001); }
> @Test void boilingFtoC()  { Assertions.assertEquals(100.0, TemperatureConverter.fahrenheitToCelsius(212), 0.001); }
> ```

## StudentMark
> [!question]- 3. Write `StudentMark` with `hasPassed()` (≥ 40) and reject marks outside 0–100 by throwing.
> ```java
> public class StudentMark {
>     private final String name;
>     private int mark;
>
>     public StudentMark(String name, int mark) {
>         this.name = name;
>         setMark(mark);
>     }
>
>     public void setMark(int mark) {
>         if (mark < 0 || mark > 100) {
>             throw new IllegalArgumentException("Mark must be 0-100");
>         }
>         this.mark = mark;
>     }
>
>     public int getMark() { return mark; }
>     public boolean hasPassed() { return mark >= 40; }
> }
> ```

> [!question]- 4. Write `getGrade()` and list every boundary test.
> ```java
> public String getGrade() {
>     if (mark >= 70) return "Distinction";
>     if (mark >= 60) return "Merit";
>     if (mark >= 40) return "Pass";
>     return "Fail";
> }
> ```
> Tests: 0 Fail, 39 Fail, 40 Pass, 59 Pass, 60 Merit, 69 Merit, 70 Distinction, 100 Distinction.

> [!question]- 5. Test that −1, −20, 101 and 500 are rejected.
> `@Test void markMinusOneRejected() { Assertions.assertThrows(IllegalArgumentException.class, () -> new StudentMark("A", -1)); }` and the same pattern for the others (one test each, or a loop over the values).

## Book
> [!question]- 6. What tests for `isLongBook()` (≥ 500)? Why exactly 500?
> 300 → false, 499 → false, 500 → true, 1000 → true. 500 is the boundary: `>` vs `>=` is the classic off-by-one.

## Chessboard
> [!question]- 7. Write the "row above 8 is rejected" test, assuming invalid squares return null from `getPiece` and are ignored by `setPiece`.
> ```java
> @Test
> public void rowAboveEightRejected() {
>     board.setPiece("rook", 'a', 9);
>     Assertions.assertNull(board.getPiece('a', 9));
> }
> ```

## Planets (sign-off)
> [!question]- 8. Write a calculation test and an invalid-data test for Planet.
> ```java
> @Test
> public void earthOrbitalPeriodIsOneYear() {
>     Planet earth = new Planet("Earth", 1.0, 1.0, 1.0, sun);
>     Assertions.assertEquals(1.0, earth.getOrbitalPeriod(), 0.001);
> }
>
> @Test
> public void negativeDistanceRejected() {
>     Planet earth = new Planet("Earth", 1.0, 1.0, 1.0, sun);
>     earth.setDistance(-5);
>     Assertions.assertEquals(1.0, earth.getDistance(), 0.001);   // unchanged
> }
> ```

> [!question]- 9. For each of your tests, which kind is it: normal, boundary or invalid? (You must be able to explain this at sign-off.)
> Normal: object creation, getters/setters, Earth's period and gravity. Boundary: mass exactly 0.6 or 7.0, distance exactly 0.75·lf or 2.0·lf for habitability. Invalid: negative mass or distance, empty name.

> [!question]- 10. A test passes but coverage shows `couldHaveLife()` never ran. What does that tell you?
> Your tests never call it, so it's untested. Passing tests ≠ tested code.
