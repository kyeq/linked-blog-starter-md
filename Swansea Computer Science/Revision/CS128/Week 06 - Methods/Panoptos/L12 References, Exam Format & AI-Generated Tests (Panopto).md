---
module: CS128
week: 6
lecture: 12
title: Passing arrays (references), how the programming exam works, refactoring with methods, AI-generated test code
source: Panopto recordings "CS-128 Lecture 12" (11 min) + "CS-128 Lecture 12 Part 2" (34 min) (Neil Harman), auto-captions. The recording was split after a wasp invasion.
tags: [CS128, CS128/week6, panopto, java, methods, references, call-by-value, exam, autograder, testing, ai, revision]
---

# L12 · References, Exam Format & AI-Generated Tests (Panopto notes)

> [!summary] In one minute
> **Call-by-value, revisited:** for arrays, ArrayLists, Strings and other objects, the variable holds a **reference (memory address)**, so the **reference is what gets copied**. A method **can change the contents** (`data[i] = 0` is visible to the caller) but **can't replace the caller's object** (`data = null` only changes the local copy). **The programming exam (January):** 5 progressively harder Canvas questions in **1h20**. Write an **`answer()` method that *returns* the result**, **use the provided variables** (the Auto-grader **swaps in hidden data**), find your answer among the options with Ctrl+F, then **drag your `.java` into Auto-grader**. Internet and notes are allowed. **Communicating with anyone, or using AI, is misconduct.** **Don't press Submit until the end.** **Refactoring the date program:** `getAnInt` + `isLegalDate` + a ternary make `main` fit on one screen. Methods are **never nested**. **`main` is itself a method.** **A legitimate use of AI: generating test code**, with a precise prompt (signature, no JUnit, **C1 coverage**, **boundary cases**, **equivalence classes**, comments). Then **Run with Coverage**.

**Prev:** [[L11 Methods - Signatures, Parameters & Return (Panopto)]] · **Next:** [[L13 Introduction to Classes & Objects (Panopto)]] · **Transcripts:** [[transcripts/CS-128 Lecture 12|Part 1]] · [[transcripts/CS-128 Lecture 12 Part 2|Part 2]]

---

## 1. Recap of the method examples `[P1 00:02]`
| Signature | Notes |
|---|---|
| `static int div3(final int value)` | `final` = won't change the parameter |
| `static int averageOfArray(final int[] data)` | an array parameter |
| `static int sumToN(final int n)` | |
| `static void printNTimes(final int num, final String message)` | `void`, two parameters. A bare `return;` is like `break` in a loop: be cautious |
| `static int getAnInt(final String message, final String errorMessage)` | reusable safe input |
| `static boolean isLegalDate(final int year, final int month, final int day)` | returns a **boolean**. Name it with **`is…`** |

## 2. Passing arrays: copying a reference `[P1 02:03]`
```java
static int averageOfArray(final int[] data) {
    int sum = 0;
    for (int i = 0; i < data.length; i++) {
        sum += data[i];
        data[i] = 0;          // ← this DOES change the caller's array!
    }
    return sum / data.length;
}
// before: 5 3 7 11 9   average: 7   after: 0 0 0 0 0
```
**Why, if parameters are copies?** Because of **what** gets copied:
- **Memory** is a long sequence of numbered cells (bytes), each with an **address**.
- A primitive variable (`int`, `boolean`…) stores the **value itself**.
- An array/object variable stores a **reference** (an **address**: where the data actually lives). Older terms: **pointer**, memory address.
- When it's passed to a method, **the reference is copied**. Both copies **point at the same data**.

| Inside the method | Effect on the caller |
|---|---|
| `data[i] = 0;` (follow the reference, change the contents) | **visible** ✔ |
| `data = null;` / `data = new int[3];` (change the local reference) | **not visible**. The caller still points at the original |

This applies to arrays, **ArrayLists**, **Strings** and other objects (next week). It's done this way for compiler and practical efficiency reasons.

**The same reason `==` fails for Strings** `[P2 21:09]`: two Strings "lemon" at addresses 18 and 22 → `==` compares **18 vs 22** → false. `.equals()` follows the references and compares **character by character**. (Java's literal sharing sometimes makes `==` work, but it's still **wrong**.)
```
int num = 53, another = 53   →  cells hold 53 and 53 → == compares values ✔
String a, b = "lemon"        →  cells hold 18 and 22 → == compares addresses ✗
```

## 3. How the programming exam works `[P2 02:04]`
**Format:** **5 questions**, getting progressively harder, in **1 hour 20 minutes** (plus any extra time you're entitled to). A Canvas quiz plus **Auto-grader**. It covers everything **up to and including methods** (classes and OOP are tested in the coursework instead).

**Workflow for each question:**
1. **Open IntelliJ *before* you press Start.** A fresh lab machine can take around 10 minutes to start it up.
2. Read the task and **copy the template code** into a new class **with exactly the given name** (e.g. `Average`).
3. Write your code in the provided **`answer()`** method, which must **`return`** the result. (Printing is optional. **Returning is what's tested.**)
4. **Use the provided variables** (e.g. `public static int[] numbers = {...}`). **Never hard-code values or hand-calculate.** Auto-grader **replaces the data with hidden test data** (different values *and* lengths).
5. Run it, **copy your output**, and **Ctrl+F it on the question page** among the multiple-choice options. If it's there, you're almost certainly right. Select it.
6. **Drag your `.java` from `src`** into Auto-grader → Submit (you type your name for the integrity declaration). **Move on to the next question while it runs.**
7. **Blue ticks = passed.** "**Error in setup**" = it **didn't compile** (your code, or you deleted a provided variable). Details are hidden so the tests can't be gamed.

```java
public static double answer() {
    int runningTotal = 0;
    for (int n : numbers) { runningTotal += n; }
    return (double) runningTotal / numbers.length;   // cast, or you get integer division
}
```

> [!warning] Exam rules and traps
> - **The Canvas "Submit" button submits the *whole quiz***, not just one question. Only press it at the very end (it auto-submits when time runs out).
> - **Allowed:** the internet, the notes, docs, StackOverflow *reading*. **Not allowed:** **communicating with anyone or anything**: phones, messaging, **posting questions**, **any AI**. Exam misconduct is treated **far more seriously** than coursework misconduct.
> - Ignore Checkstyle in the exam (only correctness matters).
> - Unlimited Auto-grader submissions, but time is tight. If you're stuck, **move to the next question**.
> - **Do the practice quizzes and read the pre-release information (published the day before).** Canvas shows that shockingly few students do. Different sittings may get different (balanced) papers.

## 4. Refactoring the valid-date program `[P2 14:32]`
```java
public static void main(String[] args) {
    // Get date information
    int day = getAnInt("Enter a day between 1 and 31: ", "Must be an integer");
    int month = getAnInt("Enter a month between 1 and 12: ", "Must be an integer");
    int year = getAnInt("Enter a year: ", "Must be an integer");

    // Check and output whether the date is valid
    System.out.println(isLegalDate(year, month, day) ? "Valid date" : "Invalid date");
}
```
- **Methods can't be nested.** Each is separate, inside the class.
- **`main` is just a method:** `void`, with one parameter `String[] args` (command-line arguments, see the notes). Java starts there. The lecturer puts `main` **at the top**. Others don't. Be consistent.
- **Still repetitive?** Exercise: write **`getIntInRange(message, errorMessage, min, max)`** using the Chapter 7 range loop.
- The **year** has no range check: the Gregorian calendar was adopted in different years in different countries, and there's arguably no year 0.
- The result is **three separately commented, understandable pieces**: get input, validate, output.

## 5. Using AI to generate test code `[P2 23:15]`
- Using AI to write code is fine professionally **if you understand it**. But **in the exam it's taken away**, so you must be able to code without it.
- **The best learning use is generating tests.** Most students "pick a couple of values and say that looks all right". Systematic testing is rarely done, and AI makes it easy.
- **Ask for tests *without* showing your code** (just as a test engineer would design them). **Decide the expected results first.**

**The prompt has to be specific:**
- the **signature**: `boolean isLegalDate(int year, int month, int day)`. A good name means the AI can **infer its purpose**.
- what it does (checks the month and day ranges, not the year).
- "**Do not use JUnit** / don't assume unit testing" (otherwise you get `@Test` annotations you haven't learnt). "Create a `main` method and any helper test methods. Assume it's in the **same class**."
- "Coverage at least **C1**", "cover **boundary cases**" (28 Feb ✓, **29 Feb only in leap years**), "**don't repeat tests within equivalence classes**" (13 May and 14 May are the same class, so one test is enough), "**comment** each test group".
- **The result:** a `test(year, month, day, expected)` helper that prints pass/fail, plus calls grouped by category. You can rename `test` with Refactor → Rename.
- **Run with Coverage:** `isLegalDate` is green or yellow. Yellow = a compound condition like `month == 4 || month == 6 || month == 9 || month == 11` wasn't tested for each month separately (that would be **C2**). ~96% of lines and 88% of branches were covered (the misses were in the test code's failure branch).
- **Caution:** AI-generated *coursework* code makes **horrendous style mistakes**, which are penalised.

## Quick self-test
1. A method sets `arr[0] = 99`. Does the caller see it? → **Yes. The reference is copied, so it's the same array.**
2. A method sets `arr = null`. Does the caller see it? → **No, only the local copy of the reference changes.**
3. What does an array variable actually store? → **A reference (memory address) to the data.**
4. In the exam, why must you use the provided variables? → **Auto-grader replaces them with hidden test data.**
5. What does "Error in setup" mean? → **The code didn't compile (or you deleted a provided variable).**
6. What does the Canvas Submit button do? → **Submits the whole quiz. Only press it at the end.**
7. Can you use AI or ask online in the exam? → **No, that's misconduct. Reading resources is OK.**
8. Can you define a method inside `main`? → **No. Methods are separate, and `main` is itself a method.**
9. What should a test-generation prompt include? → **Signature, purpose, no JUnit, C1 coverage, boundary cases, equivalence classes, comments.**
10. What's an equivalence class in testing? → **A set of inputs that behave the same, so one test represents them all.**
