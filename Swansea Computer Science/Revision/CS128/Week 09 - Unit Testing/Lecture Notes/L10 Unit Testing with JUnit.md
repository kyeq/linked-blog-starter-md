---
module: CS128
week: 9
lecture: 10
title: Why automated tests, JUnit 5 basics, assertions, @BeforeEach, boundary values and equivalence classes, coverage in IntelliJ, Maven
sources: [Lab Session 8 task (Week 9), Week 10 update (Book and Library example), Java Guide Ch 14 (topics only)]
tags: [CS128, CS128/week9, testing, junit, revision]
---

# L10 · Unit Testing with JUnit

> [!summary] In one minute
> A **unit test** checks one small piece (a method or class) automatically, with **assertions** instead of eyeballing `println` output. In **JUnit 5** each test is a method marked **`@Test`**, and uses `Assertions.assertEquals(expected, actual)`, `assertTrue`, `assertFalse`, `assertNull`, `assertThrows`. For doubles, give a **tolerance**. Shared setup goes in **`@BeforeEach`**. Pick tests from **equivalence classes** (typical valid, invalid) and **boundary values** (39, 40, 41 for a pass mark of 40). IntelliJ's **coverage** tool shows which lines and branches your tests ran. JUnit is easiest via a **Maven** project.

**Module:** [[CS128 Overview]] · **Prev:** [[L09 Constructors, Static & the Bank Example]] · **Next:** [[L11 Javadoc, UML & Software Engineering]] · **Practice:** [[CS128 W09 Practice - Unit Testing]]

---

## 1. Why automate tests?
- Manual testing (run, type, look at output) is slow, error-prone and gets skipped.
- Automated tests run in seconds every time you change code → catch **regressions**.
- They document how the code is meant to behave.

## 2. Setting up
- IntelliJ: **New Project → Maven**. Add the JUnit Jupiter dependency to `pom.xml` (IntelliJ offers to do it).
- Code in `src/main/java`, tests in `src/test/java`.
- **Maven** is a build tool: it downloads libraries (dependencies), compiles, and runs tests (`mvn test`).

## 3. A test class
```java
import org.junit.jupiter.api.Assertions;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

public class StudentMarkTest {
    private StudentMark alice;

    @BeforeEach
    public void setUp() {                    // runs before EVERY test
        alice = new StudentMark("Alice", 57);
    }

    @Test
    public void markOf40Passes() {
        alice.setMark(40);
        Assertions.assertTrue(alice.hasPassed());
    }

    @Test
    public void markOf39Fails() {
        alice.setMark(39);
        Assertions.assertFalse(alice.hasPassed());
    }

    @Test
    public void celsiusZeroIs32Fahrenheit() {
        Assertions.assertEquals(32.0, TemperatureConverter.celsiusToFahrenheit(0),
                0.001, "Freezing point C to F failed");
    }
}
```

## 4. Assertions
| Assertion | Passes when |
|---|---|
| `assertEquals(expected, actual)` | equal (uses `equals` for objects) |
| `assertEquals(exp, act, delta)` | doubles within `delta` |
| `assertTrue(cond)` / `assertFalse(cond)` | condition true / false |
| `assertNull(x)` / `assertNotNull(x)` | x is / isn't null |
| `assertThrows(Ex.class, () -> code)` | the code throws that exception |

- Order is **expected first, then actual**. Swapping them makes failure messages misleading.
- An optional last String argument is the failure message.

## 5. What makes a good test
- **One purpose**, tests **one thing**, **meaningful name** (`markOf39Fails`, not `test2`).
- Uses **assertions**, not prints.
- Independent of other tests (fresh objects each time via `@BeforeEach`).
- Covers normal cases, **boundaries**, and **invalid input**.

## 6. Choosing test data
- **Equivalence classes**: group inputs that should behave the same; test one from each. Marks: invalid low (< 0), fail (0–39), pass (40–100), invalid high (> 100).
- **Boundary value analysis**: errors cluster at edges, so test each side: −1, 0, 39, 40, 41, 100, 101.
- Grades (70+ Distinction, 60–69 Merit, 40–59 Pass, 0–39 Fail): test 39/40, 59/60, 69/70, and 0/100.
- Book `isLongBook()` (≥ 500 pages): test 499, 500, 501.

## 7. Coverage
- IntelliJ: **Run with Coverage** shows % of classes, methods, lines (and branches) executed.
- **C0** = statements, **C1** = branches. 100% coverage doesn't prove correctness: it only shows every line ran.

## 8. Testing invalid input
Decide the behaviour (ignore, correct, or **throw**), then test it:
```java
@Test
public void negativeMarkRejected() {
    Assertions.assertThrows(IllegalArgumentException.class,
            () -> new StudentMark("Bob", -1));
}
```
Throwing: `if (mark < 0 || mark > 100) { throw new IllegalArgumentException("Mark must be 0-100"); }`

## 9. Book and Library example (week 10 recording)
A Maven project showing an `equals` method, **factory methods** (static methods that create objects, e.g. `Book.create(...)` that can validate before constructing), JUnit tests and Javadoc together. A good model for testing your own classes.

---

## ⚠️ Common mistakes
- `assertEquals(0.3, 0.1 + 0.2)` with no tolerance → fails.
- Expected and actual swapped.
- Tests that print instead of assert (they always "pass").
- Several unrelated checks in one test with a vague name.
- Tests that depend on each other's leftover state.
- Only testing the happy path, never boundaries or invalid data.
- Forgetting `@Test` → the method never runs.

## 🔗 Related
[[L04 Types & Conditionals]] (coverage) · [[L09 Constructors, Static & the Bank Example]] · [[L11 Javadoc, UML & Software Engineering]] · [[CS128 Cheat Sheet]]

## 🃏 Flashcards
#flashcards/CS128/testing

What annotation marks a JUnit test method?::`@Test`
What does `@BeforeEach` do?::Runs the annotated method before every test, e.g. to create fresh objects
What order do `assertEquals` arguments go in?::Expected first, then actual
How do you compare doubles in JUnit?::`assertEquals(expected, actual, delta)` with a tolerance such as 0.001
How do you test that code throws an exception?::`assertThrows(SomeException.class, () -> code)`
What is boundary value analysis?::Testing values at and either side of each boundary, e.g. 39, 40, 41
What is an equivalence class?::A group of inputs expected to behave the same way; test one representative of each
What does 100% line coverage prove?::Only that every line ran, not that the code is correct
What is Maven?::A build tool that manages dependencies (like JUnit), compiles and runs tests
Where do tests go in a Maven project?::`src/test/java`
Give three qualities of a good unit test.::One clear purpose, a meaningful name, real assertions (also independent of other tests)
What is a regression?::A bug where something that worked breaks after a change

## ✍️ Self-test
> [!question]- 1. Write a test that 100 °C converts to 212 °F.
> `Assertions.assertEquals(212.0, TemperatureConverter.celsiusToFahrenheit(100), 0.001);`

> [!question]- 2. List the boundary tests for `hasPassed()` (pass ≥ 40, valid 0–100).
> −1 (invalid), 0, 39 (fail), 40 (pass), 41, 100, 101 (invalid).

> [!question]- 3. Why is this a bad test? `@Test void test1() { System.out.println(book.isLongBook()); }`
> No assertion (it can't fail), and the name says nothing.

> [!question]- 4. What does −40 °C convert to in °F?
> (−40 × 9/5) + 32 = −72 + 32 = **−40 °F**. A nice check that the formulas are inverses.

> [!question]- 5. Write a test that an empty chessboard square returns null.
> `Assertions.assertNull(board.getPiece('d', 4));`

> [!question]- 6. Name the input categories for `getPiece(char col, int row)`.
> Valid square; row too small (< 1); row too large (> 8); column before 'a'; column after 'h'; plus empty vs occupied square, and corners/edges (a1, h8) as boundaries.

> [!question]- 7. Why use `@BeforeEach` instead of creating objects once in a field initialiser shared by all tests?
> Each test gets a fresh object, so one test's changes can't affect another.

> [!question]- 8. Sign-off needs at least 8 tests for Planet and Star. Give 8 sensible test names.
> `newPlanetStoresName`, `newPlanetStoresMass`, `setDistanceUpdatesDistance`, `earthPeriodIsOneYear`, `earthGravityIsOne`, `earthIsHabitable`, `plutoIsNotHabitable`, `negativeMassRejected` (also `emptyNameRejected`, `starStoresLuminosity`).
