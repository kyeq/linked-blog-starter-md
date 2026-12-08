---
module: CS128
week: 11
type: practice
sources: [Canvas "Sample Exam Information" pages (Checksums, Time, Rewriting)]
tags: [CS128, CS128/week11, practice, exam]
---

# W11 Practice · Exam Problem Groups

Warm-ups for the programming test. The actual algorithms are given in the sample exams on Canvas; the checksum algorithms below are **made-up practice versions** in the same style. Do the real Programming Example Exams 1–3 and MCQ Sample Exams 1–2 as well.
Notes: [[L12 Exam Format & Problem-Solving Topics]] · [[CS128 Exam Prep]]

## Checksums
> [!question]- 1. "Simple" practice checksum: start `long sum = 0`; for each character at position i (from 0), add `(i + 1) * (int) c`. What is it for `"AB"`?
> 1 × 65 + 2 × 66 = **197**.
> ```java
> long sum = 0;
> for (int i = 0; i < text.length(); i++) {
>     sum += (long) (i + 1) * text.charAt(i);
> }
> ```

> [!question]- 2. Why `long` and not `int` for the sum over a 100,000-character string?
> The sum can exceed about 2.1 billion and overflow an int silently.

> [!question]- 3. "Bitwise" practice checksum: start `byte check = 0`; for each char, `check = (byte) ((check << 1) ^ c)`. Why is the `(byte)` cast needed?
> `check << 1` and `^ c` are computed as `int`; assigning an int to a byte needs an explicit cast (which keeps the low 8 bits).

> [!question]- 4. Predict: `byte b = (byte) 200; System.out.println(b);`
> `-56`: byte is signed (−128 to 127), so 200 wraps around (200 − 256).

> [!question]- 5. Evaluate `(0b1111_0000 & 0b1010_1010) >>> 4`.
> AND = `1010_0000` (160); `>>> 4` = `1010` = **10**.

## Time
> [!question]- 6. Write the code that turns `"2027/01/15 09:30:00"` into milliseconds.
> ```java
> DateTimeFormatter df = DateTimeFormatter.ofPattern("yyyy/MM/dd HH:mm:ss");
> long ms = LocalDateTime.parse("2027/01/15 09:30:00", df)
>         .atZone(ZoneId.systemDefault()).toInstant().toEpochMilli();
> ```

> [!question]- 7. How many milliseconds between `2027/01/15 09:30:00` and `2027/01/15 11:45:30`?
> 2 h 15 min 30 s = 8130 s = **8,130,000 ms**.

> [!question]- 8. Given a list of date strings, find the latest one.
> Convert each to ms (a `long`), keep the largest and remember its string. Compare longs, not strings.

> [!question]- 9. What's wrong with `DateTimeFormatter.ofPattern("yyyy/mm/dd HH:MM:ss")`?
> `mm` and `MM` are swapped: `mm` is minutes, `MM` is month.

## Rewriting
> [!question]- 10. Rules `AB -> x`, `xA -> x`, `xCx -> z`. Trace `ABAAACABA`.
> `AB → x` gives `xAAACxA`. `xA → x` (one `replaceAll` pass) gives `xAACx`. Keep going: `xACx`, then `xCx`, then `xCx → z`. Ends at **z**, so it's legal.

> [!question]- 11. Write the loop that applies the rules until nothing changes and reports whether the string is legal.
> ```java
> String s = input;
> String before;
> do {
>     before = s;
>     s = s.replaceAll("AB", "x");
>     s = s.replaceAll("xA", "x");
>     s = s.replaceAll("xCx", "z");
> } while (!s.equals(before));
> System.out.println(s.equals("z") ? "legal" : "not legal");
> ```

> [!question]- 12. A rule is `A.B -> y`. Why might `replaceAll("A.B", "y")` give wrong answers, and what's the fix?
> `.` is a regex wildcard, so it also matches `AXB` etc. Use `s.replace("A.B", "y")` (literal text).

## MCQ-style detail spotting
> [!question]- 13. What's printed? `int[] a = {1, 2, 3}; int s = 0; for (int i = 1; i <= a.length - 1; i++) s += a[i]; System.out.println(s);`
> 2 + 3 = **5** (starts at index 1).

> [!question]- 14. What's printed? `String a = "hi"; String b = a; b = b + "!"; System.out.println(a);`
> `hi`: Strings are immutable; `b` now refers to a new String.

> [!question]- 15. What's printed? `int x = 7; double y = x / 2; System.out.println(y);`
> `3.0`
