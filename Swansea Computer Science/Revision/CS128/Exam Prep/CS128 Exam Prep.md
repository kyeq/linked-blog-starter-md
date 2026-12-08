---
module: CS128
type: exam-prep
tags: [CS128, exam-prep, revision]
---

# CS128 Exam Prep

**Module:** [[CS128 Overview]] · [[CS128 Cheat Sheet]] · [[L12 Exam Format & Problem-Solving Topics]]

> [!info] The exam
> 2 hours on a lab machine, invigilated. **MCQ first**: 20 closed-book questions (40 min, no negative marking). Then the **programming test**: 5 × 6 marks, open book, 1 h 20, and you must submit working code to the **autograder** as well as answering on Canvas. Background for the problem groups appears at **08:00 the day before**.

## 10-day plan
| Day | Do |
|---|---|
| 1 | W1–W2 notes and flashcards. Get Java running on a lab machine **and** a fallback (command line / online compiler). |
| 2 | W3–W4. Write the hour-of-day, Richter and safe-input programs from memory. |
| 3 | W5. Largest/smallest, search, sorted insert, without looking. |
| 4 | W6. Rewrite your planet program with methods. Recursive and loop `gcd`. |
| 5 | W7–W8. Write Planet + Star classes from scratch; BankAccount with deposit/withdraw. |
| 6 | W9–W10. Write 8 JUnit tests for Planet; Javadoc one class; draw its class diagram. |
| 7 | **MCQ Sample Exam 1** (timed, closed book). Mark it, then review weak weeks. |
| 8 | **Programming Example Exams 1–2** (timed, with autograder). Practise checksums, time, rewriting from W11. |
| 9 | **MCQ Sample Exam 2** + **Programming Example Exam 3**. Do the mixed paper below. |
| 10 | Read the day-before background, cheat sheet, the top-12 traps. Light flashcards only. |

## Mixed practice paper
Answer without notes first (that's MCQ practice), then check.

### A. Predict the output (MCQ style)
> [!question]- A1. `System.out.println(10 / 4 * 2.0);`
> `10/4` = 2, × 2.0 = **4.0**

> [!question]- A2. `String s = "Java"; System.out.println(s.length() + s.charAt(0));`
> 4 + 'J' (74) = **78**: char + int is arithmetic.

> [!question]- A3. `int i = 0; while (i < 10) { i += 3; } System.out.println(i);`
> **12**

> [!question]- A4. `int[] a = {5, 3, 8}; int[] b = a; b[1] = 0; System.out.println(a[1] + a.length);`
> 0 + 3 = **3**

> [!question]- A5. `ArrayList<Integer> l = new ArrayList<>(Arrays.asList(4, 5, 6)); l.remove(1); System.out.println(l);`
> `[4, 6]`: removes index 1.

> [!question]- A6. `for (int i = 0; i < 3; i++); System.out.println("x");` How many x?
> **One**. The `;` is the (empty) loop body, so the `println` runs once after the loop. It still compiles because the `println` doesn't use `i`.

> [!question]- A7. `int x = 5; switch (x) { case 5: x++; case 6: x++; break; case 7: x++; } System.out.println(x);`
> **7** (falls through from 5 into 6).

> [!question]- A8. `static int f(int n) { return n <= 0 ? 0 : n + f(n - 2); }` What is `f(7)`?
> 7 + 5 + 3 + 1 + 0 = **16**

### B. Find the bug
> [!question]- B1. `if (name == "done") break;`
> Use `name.equals("done")` (and avoid `break` by putting the test in the loop condition).

> [!question]- B2. `public void Planet(String n) { name = n; }` meant as a constructor.
> `void` makes it a method. Remove `void`.

> [!question]- B3. `double avg = sum / count;` (both ints) gives 2.0 instead of 2.5.
> `(double) sum / count`.

> [!question]- B4. `public static double getMass() { return mass; }` in Planet won't compile.
> Static method can't use instance field. Remove `static`.

### C. Write code
> [!question]- C1. Method returning how many elements of an `int[]` are even.
> `int count = 0; for (int x : a) if (x % 2 == 0) count++; return count;`

> [!question]- C2. Method `reverse(String s)` using a loop.
> `String r = ""; for (int i = s.length() - 1; i >= 0; i--) r += s.charAt(i); return r;`

> [!question]- C3. Count how many times the letter 'e' appears in a long string, ignoring case.
> `int c = 0; for (char ch : s.toLowerCase().toCharArray()) if (ch == 'e') c++;`

> [!question]- C4. A `Star` class with name and luminosity, a constructor, getters and `getLuminosityFactor()`.
> Private fields `name`, `luminosity`; `public Star(String name, double luminosity)`; getters; `public double getLuminosityFactor() { return Math.sqrt(luminosity); }`.

> [!question]- C5. Two JUnit tests for `hasPassed()` at the pass boundary.
> `@Test void mark40Passes() { assertTrue(new StudentMark("A", 40).hasPassed()); }` and `@Test void mark39Fails() { assertFalse(new StudentMark("A", 39).hasPassed()); }`

### D. Theory
> [!question]- D1. Give the four Agile Manifesto values.
> Individuals and interactions over processes and tools; working software over comprehensive documentation; customer collaboration over contract negotiation; responding to change over following a plan.

> [!question]- D2. What is the difference between C0 and C1 coverage?
> C0: every statement executed. C1: every branch outcome executed.

> [!question]- D3. Why make fields private?
> Encapsulation: the class controls and validates access and can change its internals without breaking other code.

> [!question]- D4. What is refactoring?
> Improving code structure without changing its behaviour.

## Exam-day checklist
- [ ] Know my lab-machine setup and a fallback way to run Java
- [ ] Open IntelliJ (or fallback) **before** starting
- [ ] Do the MCQ first; answer every question (no negative marking)
- [ ] Don't press Submit until the end
- [ ] Read the day-before background for the programming problems
- [ ] Test code on the question's small example before the long input
- [ ] Submit code to the **autograder** for every programming answer
- [ ] No messaging, no AI, no asking anyone anything
