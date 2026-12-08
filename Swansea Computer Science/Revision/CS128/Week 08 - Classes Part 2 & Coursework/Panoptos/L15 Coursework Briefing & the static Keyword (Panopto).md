---
module: CS128
week: 8
lecture: 15
title: Coursework briefing (Solar System, levels, dev log, marking), constants in classes, what static really means, starting a Library class
source: Panopto recording "CS-128 Lecture 15" (47 min, Neil Harman), auto-captions
tags: [CS128, CS128/week8, panopto, java, coursework, autograder, static, constants, oop, revision]
---

# L15 · Coursework Briefing & the `static` Keyword (Panopto notes)

> [!summary] In one minute
> **Coursework (Solar System):** the deadline is **4 December**. The "available until 11 Dec" date is **only for extensions**. You submit **OO classes (multiple files), not a `main`**. The test `main` is on **Auto-grader** and also provided to you. There are **three levels**: L1 = solar system + planets (name, distance, orbit). L2 = **equality** (not `==`), **closest/furthest** planet. L3 = habitability, gravity. **Do them in order and keep a copy of each working level.** Unfinished higher-level code **lowers** your mark. A **development log** (a dated diary in a comment at the top of the SolarSystem class) is **mandatory (missing = 0)** and must line up with your **Auto-grader submission history** (≤ 20/day, resets at 08:00). Auto-grader and Canvas submissions **must be identical**. Auto-grader is **definitive**. **No AI-written code**, no sharing, and **only Java features taught in the module**. Marks: compile (5), tests (25), Checkstyle (10), OO design, attention to detail (20), dev log… **`static` explained:** non-static members exist **per object, only after `new`**. **`static` members exist from program start** and there's **only one copy, shared by the class**. That's why `main` is static (the **bootstrap** problem), why constants are `static final`, and how a `numBooks` counter works. Call static members via the **class name** (`Book.getNumBooks()`, `Math.max`, `Math.PI`). **Use `static` sparingly.**

**Prev:** [[L14 Encapsulation, Getters-Setters, toString & Constructors (Panopto)]] · **Next:** [[L16 Library Class - final, Overloading & Searching (Panopto)]] · **Transcript:** [[transcripts/CS-128 Lecture 15|Lecture 15 transcript]]

---

## 1. Coursework briefing `[00:02]`
### Key facts
| Item | Detail |
|---|---|
| **Deadline** | **4 December**. (11 Dec is only for students with **5-day extensions**.) **Both** Auto-grader **and** Canvas by then |
| Topic | **Solar system** (star: name, luminosity. Planets: name, distance…), as in the labs |
| What you submit | **Object-oriented classes, multiple files. No `main`** (the tester is provided and also on Auto-grader) |
| Material needed | Chapters up to **11**. Chapters 12–14 are useful, so read ahead |
| Java version | Auto-grader runs **Java 17** (17/21/25 LTS are fine locally) |
| Allowed features | **Only language features taught in the module** (library methods like `Math.*` are fine). Untaught features are a misconduct red flag |
| Practice | the **triangle** and **edible plants** examples, the **bank account** in the notes, the **book/library** lecture example, and labs up to Lab 7 |

### The three levels
1. **Level 1:** a basic solar system + planets (name, distance → **orbital period**).
2. **Level 2:** **planet equality** (*not* `==`, as with Strings), **closest** and **furthest** planet (the test adds them **out of order**).
3. **Level 3:** **habitability**, **gravity** etc. (as in the labs).
- **Go L1 → L2 → L3, even if you're experienced.** **Keep a copy of each working level.** If your L3 doesn't work, **submit the clean L2 version**: code beyond the level that passes **reduces** your mark.

### Development log (NEW, mandatory) `[09:00]`
- A **dated diary**: date/time + what you did, problems you hit, what you fixed. It doesn't have to be long or chatty. E.g. **an entry every hour of work**.
- Put it in a **comment at the top of your SolarSystem class**.
- **Missing = 0** for the dev-log category, and it also affects the other rows. Even a poor log beats none.
- It must **broadly match your Auto-grader history**. **Submit to Auto-grader regularly while developing** (≤ **20 submissions/day**, reset at **08:00**). One perfect submission out of nowhere looks suspicious. **Write it as you go.** Reconstructing it afterwards is never accurate.
- It's realistic practice: version control systems require a message with each commit.

### Integrity and submission rules
- **Work alone.** No AI-written submitted code, no copying, no ghost-writing. **Sharing your code with someone is misconduct for you too.** You'll type an honour pledge on Auto-grader.
- **AI is fine for:** IntelliJ's inline suggestions, **generating test code**, **explanations**.
- Auto-grader and Canvas files **must be identical** (checked by software). Tip: ~30 minutes before the deadline, make one final submission to both.
- **Auto-grader is definitive.** If it disagrees with the text, the text is wrong ("operational semantics").
- **Compiler warnings** count. IntelliJ doesn't show them well, so compile from the **command line** or look at Auto-grader's output.
- Auto-grader is **shared** across the department, so it's **slow under load**. Don't leave it to the last minute.
- **Ask questions** (lecturer or TAs). It doesn't cost marks. Neil does all the non-automatic marking.

### Marking grid (summary)
| Row | Marks | Notes |
|---|---|---|
| Compiles | 5 | with or without warnings, or not at all |
| Runs correctly (tests) | 25 | automated |
| Style (Checkstyle) | 10 | automated. Set Checkstyle up in IntelliJ (Chapter 0) |
| Object-oriented design | … | includes a "**surprise me**" band for going beyond the rubric |
| Design choices & attention to detail | 20 | style rules, banned features (`break`, `continue`, etc.) |
| Development log | … | missing / unrealistic → 0 |
| Any row | **0** | if the Auto-grader ≠ Canvas files, or the dev log is missing |
The "marks" Auto-grader shows for compiling or parsing are only bookkeeping. **The grid defines your mark.**

## 2. Book class recap & constants `[22:26]`
- Recap: constructor, `toString`, getters/setters with rules (`year ≠ 0`, `pages > 0`), and the reading time changed from computed to stored **without changing `BookTest`**.
- `-1000000` and `60` are **magic numbers** → **Refactor → Introduce Constant**:
```java
private static final int ERROR_VAL = -1000000;
private static final int PAGES_PER_HOUR = 60;
```

## 3. What `static` means `[26:31]`
**Non-static (instance) members:** fields like `title` and methods like `getReadingTime()` **don't exist in a usable form until an object is made** with `new`. **Each object gets its own copy** (`newBook.title` = "Zorba the Greek", `anotherBook.title` = "Effective Java").

**`static` (class) members:**
1. **Exist from the start of the program.** No `new` is needed.
2. **There's exactly one copy**, shared by the whole class.

| Use | Why static |
|---|---|
| **`public static void main`** | the **bootstrap problem**: if nothing runs until `new`, something must exist at the start to do the first `new` |
| **Constants** (`static final`) | one shared copy, available immediately |
| **Class-wide data**, e.g. a count of objects | one counter, not one per object |
| **Utility methods** with no natural object: `Math.max`, `Math.sqrt`, **`Math.PI`** | there's no point making a "Math object" |
- This is why every method had `static` before OOP (there were no objects), and it's been dropped since.

**Counting books:**
```java
private static int numBooks = 0;              // ONE counter for the whole class

public Book(...) { ...; numBooks++; }         // increment in EVERY constructor
public Book() { numBooks++; }

public static int getNumBooks() { return numBooks; }   // static: callable before any Book exists
```
```java
System.out.println(Book.getNumBooks());     // 0 (called via the CLASS name)
Book newBook = new Book(...);
System.out.println(Book.getNumBooks());     // 1
```
- If `getNumBooks()` weren't static, you'd need an object to call it on, so you could never see 0.
- **Naming tells you which is which:** `Book.getNumBooks()` → **Uppercase = class** = static. `newBook.getTitle()` → **lowercase = object**. (Static members *can* also be called via an object, but use the class name.)
- (A per-library count would really belong elsewhere. The example will be reworked.)

> [!warning] Don't overuse `static`
> Programmers coming from non-OO languages sprinkle `static` everywhere. **Use it for constants, `main`, and the occasional class-wide field or method.** "Using static as a cunning trick in the coursework **won't work**."
> *(Java 25 can omit `static` on `main`, but other versions can't.)*

## 4. Starting a Library class `[40:54]`
```java
public class Library {
    private final String libName;            // set once (see below)
    private ArrayList<Book> books;

    public Library(final String libName) {
        this.libName = libName;
        this.books = new ArrayList<>();      // start with an empty list
    }
}
```
- The classic OO pattern: **a thing containing a list of other things** (common, but far from the only pattern. See the bank example later).
- **Modelling ≠ reality:** a real library *can* be renamed, but in software you may decide the name **rarely changes**. Make it **`final`** and **create a new Library** if it ever does. That simplifies the code and avoids bugs, which can outweigh the flexibility. (Next lecture: adding `final` throughout, **removing** unnecessary Book setters, and **factory methods**.)

## Quick self-test
1. What's the coursework deadline vs the "available until" date? → **4 Dec. 11 Dec is only for extensions.**
2. Do you submit a `main`? → **No. Submit classes in multiple files. The tester provides `main`.**
3. Your L3 code is half-working. What should you submit? → **Your clean, working L2 version.**
4. Where does the dev log go, and what happens if it's missing? → **A comment at the top of the SolarSystem class. Missing = 0.**
5. Why submit to Auto-grader regularly? → **To build a track record that matches your dev log.**
6. Two properties of static members? → **They exist from program start, and there's only one shared copy.**
7. Why must `main` be static? → **Bootstrap: nothing exists before the first `new`.**
8. How do you call a static method? → **`ClassName.method()`, e.g. `Book.getNumBooks()`, `Math.max(a, b)`.**
9. Why make `numBooks` static? → **To keep a single counter shared by all Book objects.**
10. Why might a library's name be `final` even though real libraries get renamed? → **Simpler and less bug-prone. Create a new object if it ever changes.**
