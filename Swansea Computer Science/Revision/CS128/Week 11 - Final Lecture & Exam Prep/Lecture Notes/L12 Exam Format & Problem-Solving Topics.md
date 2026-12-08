---
module: CS128
week: 11
lecture: 12
title: Exam format, rules, and the sample problem groups (checksums with long and bitwise ops, time with LocalDateTime, string rewriting)
sources: [Canvas pages "Exam - Important Information", "Sample Exam Information - Checksums / Time / Rewriting"]
tags: [CS128, CS128/week11, exam, bitwise, time, rewriting, revision]
---

# L12 · Exam Format & Problem-Solving Topics

> [!summary] In one minute
> The CS128 exam (65% of the module, January, on **lab machines**, invigilated) has two parts in **2 hours**, and you must do the **MCQ first**: **20 closed-book MCQs** (1 mark each, 40 minutes, 10 easy, 6 medium, 4 hard, no negative marking) and an **open-book programming test** (5 questions × 6 marks, 1 h 20 min). For the programming test you write Java to work out the answer, pick it on Canvas, **and** submit working code to the **autograder**, or you get no marks. Background on the problem groups is released **08:00 the day before**. The sample problem groups are **checksums** (`long`, `byte`, `&`, `<<`, `>>>`), **time** (`LocalDateTime`, `DateTimeFormatter`, milliseconds as `long`) and **rewriting** (`replaceAll` until nothing changes).

**Module:** [[CS128 Overview]] · **Prev:** [[L11 Javadoc, UML & Software Engineering]] · **Next:** [[CS128 Exam Prep]] · **Practice:** [[CS128 W11 Practice - Exam Problem Groups]]

---

## 1. Exam structure
| Part | Format | Marks | Time | Book? |
|---|---|---|---|---|
| 1. MCQ (do first) | 20 questions from banks: 10 easy, 6 medium, 4 hard | 20 × 1 | 40 min | **Closed** |
| 2. Programming | 5 MCQ-style problems; answers need code | 5 × 6 = 30 | 1 h 20 | **Open** (internet and notes OK) |

- Total 2 hours (extra time arranged if you're entitled).
- **No negative marking**: answer everything; do the ones you're sure of first.
- MCQs aren't trick questions but test **attention to detail** (typical programmer errors).
- Practice: MCQ Sample Exams 1–2 and Programming Example Exams 1–3 on Canvas. The real ones are very similar.

## 2. Rules and practicalities
- **Lab machines only**. Know how to write and run Java there, and have a **fallback** (command line, Notepad++, an online compiler) in case your usual tool fails.
- **Open your tools before the exam starts**: IntelliJ can take minutes to start on a fresh machine.
- Canvas quiz **Submit button submits the whole quiz**. Answers save automatically; don't click it until you're finished.
- Programming test: you may look things up, but you **cannot communicate with anyone or anything**: no messaging, no posting questions, **no AI** (beyond what's built into IntelliJ). Misconduct in an exam goes to a University committee; the usual penalty is 0% for the whole module.
- You must submit **working code to the autograder** as well as the Canvas answer.
- No style marks in the programming test: just solve the problem. No multi-file programs.

## 3. Problem group: checksums
A checksum is computed from data and sent with it; the receiver recomputes it and compares. Longer checksums catch more errors but cost more to send.

### `long`
- 64-bit integer for big values: `long sum = 0;`.
- Literals beyond the int range need `L`: `long t = 1998614713000L;`.
- Mixing: assigning a `long` result to an `int` needs a cast (Java won't assume it fits).

### Bitwise operators (on `byte`, 8 bits)
| Op | Meaning | Example |
|---|---|---|
| `&` | bitwise AND (each bit) | `11001100 & 10101010 = 10001000` |
| `\|` | bitwise OR | |
| `<<` | shift left, fill with 0s | `10110011 << 2 = 11001100` (in 8 bits) |
| `>>>` | zero-fill shift right | `10110011 >>> 3 = 00010110` |
| `>>` | sign-filling shift right | (keeps the sign bit) |

```java
byte x = 4;
System.out.println(x << 2);    // 16  (100 → 10000)
byte y = 127;
System.out.println(y >>> 3);   // 15  (01111111 → 00001111)
```
- In Java, `byte` values are **promoted to `int`** before shifting, so results print as ints; cast back with `(byte)` if the algorithm needs 8 bits.
- `&&` is logical AND on booleans; `&` is bitwise on numbers.

## 4. Problem group: time
- Computer time = **milliseconds since 1 Jan 1970** (the epoch); stored as a **`long`** (an `int` overflows in 2038).
- ms → s: `/ 1000`; → minutes: `/ 60`; → hours: `/ 60`; → days: `/ 24`.

```java
import java.time.Instant;
import java.time.LocalDateTime;
import java.time.ZoneId;
import java.time.format.DateTimeFormatter;

DateTimeFormatter df = DateTimeFormatter.ofPattern("yyyy/MM/dd HH:mm:ss");

// String → milliseconds
long ms = LocalDateTime.parse(date, df)
        .atZone(ZoneId.systemDefault()).toInstant().toEpochMilli();

// milliseconds → String
LocalDateTime dt = LocalDateTime.ofInstant(Instant.ofEpochMilli(ms), ZoneId.systemDefault());
String text = dt.format(df);
```
- Pattern letters: `yyyy` year, `MM` month, `dd` day, `HH` 24-hour, `mm` **minutes** (lower-case), `ss` seconds. `MM` vs `mm` is a classic slip.
- The guide warns that LocalDateTime's hour/minute methods don't help with converting milliseconds and just waste time. Do the arithmetic on the `long`.

## 5. Problem group: rewriting (grammars)
- Rules like `AB -> x`, `xA -> x`, `xCx -> z`. Keep replacing patterns until nothing changes. If you end at the success symbol (`z`), the string is "legal".
- Example: `ABAACAB` → `xAACx` → `xACx` → `xCx` → `z` ✔. `ABAAC` → `xC`, stuck ✘.

```java
String s = "ABAACAB";
String previous = "";
while (!s.equals(previous)) {
    previous = s;
    s = s.replaceAll("AB", "x");
    s = s.replaceAll("xA", "x");
    s = s.replaceAll("xCx", "z");
}
boolean legal = s.equals("z");
```
> [!warning] Strings are immutable
> `s.replaceAll("AB", "x");` on its own does **nothing** to `s`. You must assign the result: `s = s.replaceAll(...)`.

- `replaceAll` takes a **regex**, so symbols like `.`, `*`, `+`, `(` have special meanings. Use `replace` (plain text) for those.
- In the real test the case convention flips (lower-case language, upper-case rule symbols).
- Rewriting doesn't always terminate (`AB -> BA`, `BA -> AB` loops forever), but the test's rules will.

## 6. Exam technique
- MCQ: read every line of code carefully: off-by-one, `=` vs `==`, integer division, `String ==`, missing `break`, scope.
- Programming: read the day-before background; practise writing the standard skeleton fast; test your code on the small worked example in the question before the long input.
- Copy-paste long input strings carefully (watch for curly quotes and missing characters).

---

## ⚠️ Common mistakes
- Clicking Submit after the first question.
- Not submitting to the autograder → no marks even with the right answer.
- `int` instead of `long` for milliseconds or checksums → overflow.
- `1998614713000` without `L` → *integer number too large*.
- `s.replaceAll(...)` without assigning back.
- `mm` (minutes) vs `MM` (month).
- Confusing `>>` and `>>>`, or `&` and `&&`.

## 🔗 Related
[[CS128 Exam Prep]] · [[CS128 Cheat Sheet]] · [[L03 Numbers, Constants & Formatting]] · [[L06 Arrays & ArrayLists]]

## 🃏 Flashcards
#flashcards/CS128/exam

How many MCQs are in the CS128 exam, and is it open-book?::20, closed-book, 40 minutes, 1 mark each
What's the programming test format?::5 questions × 6 marks, open-book, 1 h 20, answers need working code submitted to autograder
Which part must you do first?::The MCQ test
Is there negative marking in the MCQ?::No, so always answer
When is the background for programming problems released?::08:00 the day before
What does the Canvas quiz Submit button do?::Submits the WHOLE quiz; answers save automatically
What is `4 << 2`?::16
What is `127 >>> 3`?::15
What does `>>>` do?::Shifts right, filling with zeros
Why use `long` for time in milliseconds?::Milliseconds since 1970 overflow an int (in 2038)
How do you write a long literal too big for int?::Add `L`, e.g. `1998614713000L`
What is the DateTimeFormatter pattern for 2026/12/08 14:05:00?::`"yyyy/MM/dd HH:mm:ss"`
Why does `s.replaceAll("AB","x");` leave s unchanged?::Strings are immutable; assign the result: `s = s.replaceAll(...)`
How many ms in an hour?::3,600,000

## ✍️ Self-test
> [!question]- 1. Compute `11001100 & 10101010`.
> `10001000`

> [!question]- 2. What is `0b00010110 << 1`? And `0b10110011 >>> 3` (as an 8-bit pattern)?
> `00101100` (44). `00010110` (22).

> [!question]- 3. Two dates are 90,000,000 ms apart. How many hours and minutes?
> 90,000,000 / 1000 = 90,000 s → 1500 min → **25 hours 0 minutes**.

> [!question]- 4. Write code to find the number of whole days between two date strings in `yyyy/MM/dd HH:mm:ss` format.
> Parse both to ms with `LocalDateTime.parse(d, df).atZone(ZoneId.systemDefault()).toInstant().toEpochMilli()`, subtract, and divide by `1000L * 60 * 60 * 24`.

> [!question]- 5. Rules `AB -> x`, `xA -> x`, `xCx -> z`. Is `ABCAB` legal?
> `ABCAB` → `xCx` → `z`. **Legal**.

> [!question]- 6. Same rules: `ABAB`?
> `xx`. No rule applies → **not legal**.

> [!question]- 7. Why does `int total = 0; total += someLong;` compile, but `int total = someLong;` doesn't?
> Compound assignment includes a hidden cast; plain assignment from long to int needs an explicit `(int)`. (Both risk overflow.)

> [!question]- 8. Give three things to do in the first five minutes of the exam.
> Open IntelliJ (or a fallback) and make sure Java runs; skim all MCQs and answer the sure ones; don't touch Submit.
