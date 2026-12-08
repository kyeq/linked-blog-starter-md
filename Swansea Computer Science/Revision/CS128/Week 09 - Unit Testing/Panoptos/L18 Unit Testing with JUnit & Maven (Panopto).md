---
module: CS128
week: 9
lecture: 18
title: Unit testing with JUnit 5, Maven build system, given-when-then, assertions, @BeforeEach, coverage limits
source: Panopto recording "CS-128 Lecture 18" (46 min, Neil Harman), auto-captions
tags: [CS128, CS128/week9, panopto, java, testing, junit, maven, assertions, coverage, revision]
---

# L18 · Unit Testing with JUnit & Maven (Panopto notes)

> [!summary] In one minute
> **Unit testing** = systematically testing each **unit** of code separately, so later failures point to the **interactions**. Ideally, **write the tests before the code**. Expect **more test code than real code**. To pull in the **JUnit 5** library automatically, create the project with the **Maven** build system (configured by **`pom.xml`**, written in **XML**). If dependencies show red, **Maven → Sync/Reload**. Ignore or delete any `org.example` package. **Right-click the class → Show Context Actions → Create Test** → **Fix** (adds the JUnit dependency) → the test class goes in **`src/test`** (make it **`public`**). For this module, treat the **class** as the unit, since methods must be tested in combination. Plan tests as **Given / When / Then**. Write **`@Test` methods** using **`Assertions.assertEquals(expected, actual, "message")`** (better than the bare `assert` keyword). Also `assertTrue/False/Null/NotNull/NotEquals`. Use **`@BeforeEach`** for shared setup, which keeps tests **independent** (avoid `@BeforeAll`). **Run with Coverage** shows untested branches (yellow). **But 100% line and branch coverage doesn't mean correct**: it can't test code you **forgot to write** (depositing −50 was accepted). **AI is good at generating test code** if your prompt is specific. Check what it misses.

**Prev:** [[L17 Immutability, equals-hashCode & Factory Methods (Panopto)]] · **Next:** [[L19 Testing Book & Library, and Javadoc (Panopto)]] · **Transcript:** [[transcripts/CS-128 Lecture 18|Lecture 18 transcript]]

*(Testing was swapped ahead of Javadoc to fit the labs.)*

---

## 1. Recap: coverage `[00:03]`
**C0** = every line run. **C1** = every branch taken both ways. **C2** = each part of a compound condition tested. Simpler program graphs (less repetition, fewer branches) need less testing. **Now: how to *systematically* write tests for a class.**

## 2. Build systems & Maven `[00:03]`
- A **build system** controls how the application is built: the source layout (`src`), where compiled output goes, packaging for users, **third-party libraries**, config files, and **recompiling only what changed** (tracking **dependencies**).
- IntelliJ's default build system is simple. **Maven** (or **Gradle**) can **download libraries such as JUnit automatically**.
- **New Project → Build system: Maven.**
  - If IntelliJ creates an **`org.example`** package (`package …` at the top of files), **remove it** (there's a video on Canvas). Packages aren't used in this module.
- **`pom.xml`** = the **Project Object Model**, written in **XML** (the eXtensible Markup Language, which, like HTML, descends from IBM's **GML/SGML** markup languages). Maven defines its own tags (`<groupId>`, `<properties>`, `<dependencies>`…). **IntelliJ edits it for you.**
- **If things show red or "can't find…":** right-click the project → **Maven → Sync Project / Generate Sources and Update Folders**, or use the **M** tool window on the side.
- **Java version mismatch** (e.g. downloaded code that says `17`): **Open Module Settings** → make the language level and SDK match → sync.
- **Adding libraries:** search "maven <library>" (e.g. Jackson) → mvnrepository → click the XML snippet to copy it → paste it into `<dependencies>`.

## 3. Unit testing concepts `[09:00]`
- Test each **unit** thoroughly **on its own**. Once the units are trusted, later bugs are probably in **how they interact**.
- Originally a *methodology*. Libraries like **JUnit** (and language features like `assert`) came later to support it.
- **Ideally, write tests before the code** from the specification ("theoretically", which usually means "not really").
- **You'll write more test code than real code** (the example: 41 lines of class, 62 lines of tests). **It's not wasted time.**

### Example class
```java
public class BasicBankAccount {
    private double balance;
    public BasicBankAccount(final double initialBalance) { balance = initialBalance; }
    public void deposit(final double amount) { balance += amount; }          // bug: accepts negatives!
    public void withdraw(final double amount) {
        if (amount <= balance) { balance -= amount; }                        // no overdrafts
    }
    public double getBalance() { return balance; }
}
```

## 4. Creating a JUnit test class `[14:26]`
1. Right-click the class → **Show Context Actions → Create Test**.
2. Testing library **JUnit 5** (ignore JUnit 6). If it says "library not found", click **Fix**. This adds a `<dependency>` for **`junit-jupiter`** to `pom.xml` (you could paste that from mvnrepository yourself).
3. You can tick methods to generate **stub test methods**, but they're just empty headers, so there's little point.
4. The test class is created under **`src/test/java`**. **Change its declaration to `public class …`** (tidiness: no modifier means package access).

**What is the unit?** Here, the **class**. Methods can't be tested on their own: withdrawing needs an account (the **constructor**), and checking needs **`getBalance()`**.

### Plan with Given / When / Then `[18:29]`
| # | Given | When | Then |
|---|---|---|---|
| 1 | an account with 100 | deposit 50 | balance = 150 |
| 2 | an account with 100 | withdraw 30 | balance = 70 |
| 3 | an account with 100 | withdraw 150 (overdraft) | balance stays 100 |
| 4 | an account with 100 | deposit −50 | balance stays 100 |

## 5. Writing the tests `[21:00]`
```java
import org.junit.jupiter.api.*;

public class BasicBankAccountTest {
    private BasicBankAccount account;

    @BeforeEach                      // runs before EVERY test → fresh "Given" each time
    public void setUp() {
        account = new BasicBankAccount(100);
    }

    @Test
    public void testDeposit() {
        account.deposit(50);
        Assertions.assertEquals(150, account.getBalance(),
                "Balance should equal initial balance plus deposit");
    }

    @Test
    public void testWithdraw() {
        account.withdraw(30);
        Assertions.assertEquals(70, account.getBalance(),
                "Balance should equal initial balance minus withdrawal");
    }

    @Test
    public void testOverdraft() {
        account.withdraw(150);
        Assertions.assertEquals(100, account.getBalance(), "Overdraft should be refused");
    }

    @Test
    public void testNegativeDeposit() {
        account.deposit(-50);
        Assertions.assertEquals(100, account.getBalance(), "Negative deposits should be ignored");
    }
}
```
- **`@Test`** marks a test method (an annotation, like `@Override`).
- **The Java `assert` keyword:** `assert account.getBalance() == 150;` throws an **AssertionError** with only a line number. *(Note: plain `assert` is ignored unless the JVM runs with `-ea`. JUnit and IntelliJ test runs enable it.)* It's handy **temporarily** in your own code while developing. **Remove it before real use.**
- **Prefer JUnit's `Assertions`**: `assertEquals(expected, actual, message)` reports **what** went wrong. Others: **`assertNotEquals`, `assertTrue`, `assertFalse`, `assertNull`, `assertNotNull`**, array assertions…
- **Running:** use the green ▶ by the class (all tests) or by a method (one test). **Green tick = pass.** A failure shows the **assertion error, line and your message**. **"No news is good news"** (a Unix tradition).
- **`@BeforeEach` vs `@BeforeAll`:** unit tests should be **independent**, never relying on an earlier test having run. **`@BeforeEach`** rebuilds the setup every time. `@BeforeAll` (run once) undermines that, so it's discouraged. Contrast this with the earlier "BookTest" demos, where each step built on the previous one.

## 6. Coverage helps, but it isn't proof `[34:57]`
- **Run with Coverage** after tests 1–2: **100% lines, 50% branches**. `withdraw`'s `if` is **yellow** (only the "enough money" side was tested) → add the **overdraft test** → 100% / 100%.
- **Test 4 (deposit −50) still fails**, even with 100% coverage, because **the validation code doesn't exist**. Coverage only measures the code that's there.
- Fix: `if (amount > 0) { balance += amount; }` → all pass.
> [!warning] Green everywhere ≠ correct. Derive tests from the **specification** (what *should* happen), not just from the code you wrote.

## 7. AI and tests `[43:11]`
- **Generating test code is a good use of AI.** You don't submit it, so there's no misconduct risk, and it does work you'd probably skip. It's also useful **reading material** for learning.
- **Be specific:** which methods, **coverage level** (C1/C2), **explain each test** (so you can check its logic), how many assertions per test (some people insist on **one per test**. Neil doesn't).
- **Check its output:** even when it claims "C2 coverage", it often **skips methods or branches**.
- **Never** use AI for the code you submit. You remain **responsible** for correctness in any future job.

## Quick self-test
1. What is unit testing? → **Systematically testing each unit separately, so failures are localised.**
2. Why use Maven? → **It downloads and manages libraries (e.g. JUnit) and controls the build.**
3. What's the Maven config file, and what format is it? → **`pom.xml`, in XML**
4. Dependencies show red. What should you do? → **Maven → Sync / Reload project.**
5. What's the test planning pattern? → **Given / When / Then**
6. Why is the class, not the method, the unit here? → **Methods need each other (constructor, getters) to be tested.**
7. `assertEquals` argument order? → **(expected, actual, message)**
8. `@BeforeEach` vs `@BeforeAll`? → **Before every test (independent tests) vs once (discouraged).**
9. 100% line and branch coverage. Is it bug-free? → **No. Missing code (e.g. negative-deposit checks) can't be covered.**
10. Where do JUnit tests go in a Maven project? → **`src/test/java`**
