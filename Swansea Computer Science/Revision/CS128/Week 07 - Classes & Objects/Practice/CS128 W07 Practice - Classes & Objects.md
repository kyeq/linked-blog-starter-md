---
module: CS128
week: 7
type: practice
sources: [Lab Session 7 task (Fruit, Money, Chessboard, Planets), Java Guide Ch 10-11 topics]
tags: [CS128, CS128/week7, practice]
---

# W07 Practice · Classes & Objects

Based on **Lab Session 7**. Put test code in a **separate** class and file.
Notes: [[L08 Classes & Objects]] · [[L09 Constructors, Static & the Bank Example]]

## Money
> [!question]- 1. Write `Money` with a currency name and an amount in the smallest unit (`long`), plus getters, setters and `toString`.
> ```java
> public class Money {
>     private String currency;
>     private long amountInMinorUnits;
>
>     public Money(String currency, long amountInMinorUnits) {
>         this.currency = currency;
>         this.amountInMinorUnits = amountInMinorUnits;
>     }
>
>     public String getCurrency() { return currency; }
>     public long getAmount() { return amountInMinorUnits; }
>     public void setCurrency(String currency) { this.currency = currency; }
>     public void setAmount(long amount) { this.amountInMinorUnits = amount; }
>
>     @Override
>     public String toString() {
>         return String.format("%d.%02d %ss", amountInMinorUnits / 100,
>                 amountInMinorUnits % 100, currency);
>     }
> }
> ```
> `new Money("Euro", 1000)` → `10.00 Euros`.

> [!question]- 2. Why not store money as a `double`?
> `0.1` can't be stored exactly in binary, so repeated sums drift and money is gained or lost. Use whole minor units or `BigDecimal`.

## Chessboard
> [!question]- 3. Write `setPiece(String piece, char col, int row)` and `getPiece(char col, int row)` with validation.
> ```java
> public class Chessboard {
>     private static final int SIZE = 8;
>     private final String[][] squares = new String[SIZE][SIZE];
>
>     private boolean isValid(char col, int row) {
>         return row >= 1 && row <= SIZE && col >= 'a' && col <= 'h';
>     }
>
>     public void setPiece(String piece, char col, int row) {
>         if (isValid(col, row)) {
>             squares[row - 1][col - 'a'] = piece;
>         }
>     }
>
>     public String getPiece(char col, int row) {
>         if (!isValid(col, row)) {
>             return null;
>         }
>         return squares[row - 1][col - 'a'];
>     }
> }
> ```

> [!question]- 4. What does `getPiece('d', 4)` return on a new board?
> `null`: String array elements default to null.

## Planets and stars (sign-off)
> [!question]- 5. Design: which classes, fields and methods?
> - **Star**: name, luminosity; `getLuminosity()`, `getLuminosityFactor()` (√luminosity).
> - **Planet**: name, distance (AU), mass, radius, lifeSigns, and a reference to its **Star**; getters/setters (validated), `getOrbitalPeriod()`, `getGravity()`, `couldBeHabitable()` (uses `star.getLuminosityFactor()`), `couldHaveLife()`, `toString()`.
> - **Test class**: creates a Star and some Planets and prints the results.

> [!question]- 6. Write `couldBeHabitable()` as an instance method of `Planet`.
> ```java
> public boolean couldBeHabitable() {
>     double lf = star.getLuminosityFactor();
>     return distance >= 0.75 * lf && distance <= 2.0 * lf
>             && mass >= 0.6 && mass <= 7.0;
> }
> ```

> [!question]- 7. Why is `public static double getGravity()` wrong inside `Planet`?
> A static method has no object, so it can't read `mass` or `radius`. Remove `static`.

## Spot the bug
> [!question]- 8. `Planet p; p.setMass(1.0);`
> `p` was never created: compile error (*might not have been initialized*), or `NullPointerException` if it was set to null. Use `Planet p = new Planet(...);`.

> [!question]- 9. In `Fruit`: `public Fruit(String name) { name = name; }` and `getName()` returns null.
> The parameter shadows the field, so it assigns the parameter to itself. Use `this.name = name;`.

> [!question]- 10. A test file compiles only while it's in the same class as `Chessboard`. Why might that be a warning sign?
> It's probably using private fields directly. Tests in a separate class can only use the public interface, which is the point.
