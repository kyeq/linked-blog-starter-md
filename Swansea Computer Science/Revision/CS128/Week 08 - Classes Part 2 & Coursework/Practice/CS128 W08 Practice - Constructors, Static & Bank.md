---
module: CS128
week: 8
type: practice
sources: [Java Guide Ch 11-12 topics (Card, Point/Line, Bank examples)]
tags: [CS128, CS128/week8, practice]
---

# W08 Practice · Constructors, Static & Bank

Week 8's lab time went on the Solar System coursework, so these questions are built from the Chapter 11–12 examples.
Notes: [[L09 Constructors, Static & the Bank Example]]

## Constructors
> [!question]- 1. Write `Point` (x, y as doubles) with a constructor, getters and `distanceTo(Point other)`.
> ```java
> public class Point {
>     private final double x;
>     private final double y;
>
>     public Point(double x, double y) {
>         this.x = x;
>         this.y = y;
>     }
>
>     public double getX() { return x; }
>     public double getY() { return y; }
>
>     public double distanceTo(Point other) {
>         double dx = x - other.x;
>         double dy = y - other.y;
>         return Math.sqrt(dx * dx + dy * dy);
>     }
> }
> ```

> [!question]- 2. Write `Line` made of two Points with a `length()` method.
> ```java
> public class Line {
>     private final Point start;
>     private final Point end;
>
>     public Line(Point start, Point end) {
>         this.start = start;
>         this.end = end;
>     }
>
>     public double length() {
>         return start.distanceTo(end);
>     }
> }
> ```
> `new Line(new Point(0, 0), new Point(3, 4)).length()` → 5.0

> [!question]- 3. Add a second `Point` constructor with no arguments that makes (0, 0), using chaining.
> `public Point() { this(0, 0); }`

## Static
> [!question]- 4. What's printed? 
> ```java
> class Counter { static int total = 0; int mine = 0; void inc() { total++; mine++; } }
> Counter a = new Counter(), b = new Counter();
> a.inc(); a.inc(); b.inc();
> System.out.println(Counter.total + " " + a.mine + " " + b.mine);
> ```
> `3 2 1`

> [!question]- 5. Which of these should be static in `Planet`? `KM_IN_AU`, `mass`, `getGravity()`, `convertAUtoKm(double au)`, `planetCount`
> Static: `KM_IN_AU`, `convertAUtoKm` (needs no planet), `planetCount`. Instance: `mass`, `getGravity()`.

## Bank
> [!question]- 6. Write `deposit` that ignores non-positive amounts.
> `public void deposit(long amount) { if (amount > 0) { balance += amount; } }`

> [!question]- 7. Write `Bank.findAccount(int number)`.
> ```java
> public BankAccount findAccount(int number) {
>     for (BankAccount account : accounts) {
>         if (account.getAccountNumber() == number) {
>             return account;
>         }
>     }
>     return null;
> }
> ```

> [!question]- 8. Write `Bank.totalDeposits()`.
> `long total = 0; for (BankAccount a : accounts) total += a.getBalance(); return total;`

> [!question]- 9. The menu does `bank.findAccount(n).deposit(500);` and crashes on a wrong number. Why, and fix.
> `findAccount` returned null → `NullPointerException`. Check first: `BankAccount acc = bank.findAccount(n); if (acc == null) { print "No such account" } else { acc.deposit(500); }`

> [!question]- 10. Why should `BankAccount.withdraw` not print "Insufficient funds" itself?
> Logic classes shouldn't do I/O: return false and let the Menu decide what to show. That keeps it reusable and testable with JUnit.

## Cards
> [!question]- 11. Write `equals` for an immutable `Card` (value, suit).
> ```java
> @Override
> public boolean equals(Object o) {
>     if (!(o instanceof Card)) {
>         return false;
>     }
>     Card other = (Card) o;
>     return value == other.value && suit.equals(other.suit);
> }
> ```
