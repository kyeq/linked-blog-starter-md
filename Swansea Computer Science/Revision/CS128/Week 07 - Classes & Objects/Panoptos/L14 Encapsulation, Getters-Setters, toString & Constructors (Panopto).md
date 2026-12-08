---
module: CS128
week: 7
lecture: 14
title: "Encapsulation: private fields, getters & setters, derived methods, toString/@Override, constructors, changing internals safely"
source: Panopto recording "CS-128 Lecture 14" (41 min, Neil Harman), auto-captions
tags: [CS128, CS128/week7, panopto, java, oop, encapsulation, private, getters, setters, constructors, toString, override, revision]
---

# L14 · Encapsulation, Getters/Setters, toString & Constructors (Panopto notes)

> [!summary] In one minute
> Validating setters are useless if code can still write `book.year = 0` ("a fancy lock on the door with all the windows open"). **Make fields `private`.** Then *no* outside code can read or write them directly, and **all access goes through `public` methods**. Use **getters/setters** (`getYear()`, `setYear(…)`, and **`isX()`** for booleans), formally **accessors/mutators**. **Always encapsulate every field, even without rules** (IntelliJ: **Refactor → Encapsulate Fields**). Classes add **behaviour**, e.g. `getReadingTime()`. **`toString()`** replaces the default `Book@1b6d…`. Every class implicitly **inherits from `Object`**, and **`@Override`** asks the compiler to check you really are replacing something. A **constructor** = same name as the class, **no return type**. It initialises a new object in one line: `new Book("Bloch", "Effective Java", 2001, 412)`. **Writing any constructor removes the free no-argument one.** **The big payoff:** you can change the **internals** (e.g. store `readingTime` instead of computing it) **without breaking any code that uses the class**, as long as the **public signatures** stay the same. To change them, **`@Deprecated`** first, years in advance. Seeing the code ≠ being able to mess with it (an open-kitchen restaurant).

**Prev:** [[L13 Introduction to Classes & Objects (Panopto)]] · **Next:** [[L15 Coursework Briefing & the static Keyword (Panopto)]] · **Transcript:** [[transcripts/CS-128 Lecture 14|Lecture 14 transcript]]

---

## 1. You've been using objects all along `[00:02]`
```java
Scanner in = new Scanner(System.in);   // Scanner = class, in = object, System.in = a constructor parameter
Book newBook = new Book();
```
**This module's model:** each class in **its own file**, declared **`public class X`**. *(No non-public multi-class files, no nested classes.)*

## 2. The loophole and `private` `[02:09]`
```java
newBook.setYear(0);   // → -1000000 (validated)
newBook.year = 0;     // ...but this bypasses the check entirely!
```
- Before OOP, libraries said "here's the data layout. Please use our functions". **Nothing stopped people poking the data directly**, and their code broke when the library changed. This is one reason reusable software didn't take off.
- **Fix: deny outside access to the fields.**
```java
public class Book {
    private String author;
    private String title;
    private int year;
    private int pages;
    ...
}
```
→ `newBook.year = 0` gives **"year has private access in Book"**.

| Modifier | Visible to |
|---|---|
| **`public`** | **everyone** (all other code/files) |
| **`private`** | **only code inside this class** |
| *(none)* / others | something else (packages etc.). **Not allowed in this module: always write `public` or `private`** |

- `private` **cuts both ways**: there's **no direct read *or* write** from outside. So `printf(..., newBook.year)` breaks too → add **getters**.

## 3. Getters & setters `[08:17]`
```java
public int getYear() { return year; }        // public method may return a private field
public void setYear(final int myYear) { ... } // validates
public boolean isAvailable() { return available; }  // boolean getter → "is"
```
- Formally **accessors** (get) and **mutators** (set). Everyone says **getters and setters**.
- **Rule:** *never* allow direct access to fields. **Always control it through methods**, even when there are no rules (anything goes for title and author). It seems pointless, but it keeps the internals changeable (§7).
- **IntelliJ: Refactor → Encapsulate Fields** → tick the fields → Getter/Setter → field visibility *private*, accessor visibility *public*. It **also updates every use** in other files (`newBook.title` → `newBook.getTitle()`).
- You don't *always* want both getter and setter (e.g. read-only values). More on that later.
- **Order consistently:** either pair each getter with its setter, or group all getters then all setters. **Don't scatter them.**

## 4. Behaviour, not just data `[14:28]`
```java
private static final int PAGES_PER_HOUR = 60;   // (constant, rather than the magic 60)
public int getReadingTime() {
    return pages / PAGES_PER_HOUR;
}
```
**Derived functionality** based on the data is the real value of a class, not just controlled storage.

## 5. `toString()` and `@Override` `[16:36]`
- `println(newBook)` → `Book@1b6d3586` (**class name @ hashCode**).
- **Inheritance preview:** every class automatically **inherits from `Object`** *(the keyword for explicit inheritance is `extends`)*. `Object` has a default `toString()` that can't know your fields, so **override it**:
```java
@Override
public String toString() {
    return String.format("%s by %s (%d), %d pages",
            title, author, getYear(), getPages());   // no object name needed inside the class
}
System.out.println(newBook);   // calls toString() automatically
```
- **`@Override`** is an **annotation**: "I think I'm replacing an existing method". The compiler **errors** if you're not (e.g. a typo like `toStrin`, or putting it on `getReadingTime`). Like `final`, it lets the compiler **check your assumptions**.
- Inside the class you call your own methods **without** an object prefix.
- Usually put `toString` **near the end** of the class.

## 6. Constructors `[25:00]`
- `new Book()` calls a **constructor**, which **manufactures** an object. Until an object exists, the class is just a plan: you **can't call** `getReadingTime()` without an object.
- If you write none, Java gives you a free **no-argument constructor** (an empty object).
```java
public Book(final String author, final String title, final int year, final int pages) {
    this.author = author;
    this.title = title;
    setYear(year);          // reuse the validation
    setPages(pages);
}
Book newBook = new Book("Nikos Kazantzakis", "Zorba the Greek", 1946, 317);
```
| Constructor vs method |
|---|
| **Same name as the class** |
| **No return type** (not even `void`) |
| Has parameters and a body like a method |
- **Writing any constructor removes the free no-argument one.** If you still want it, write `public Book() { }` yourself.
- **Multiple constructors** are common (supplying different information. See the Java library docs).
- Put **constructors at the top**, then the important methods, then getters/setters, then `toString` etc.
- Five lines of `new` + setters → **one line**.

## 7. The payoff: change the internals without breaking users `[33:00]`
Change "compute the reading time on demand" to "**compute it once and store it**" (useful if the computation were expensive):
```java
private int readingTime;

public void setPages(final int pages) {
    if (pages <= 0) {
        this.pages = -1000000;
    } else {
        this.pages = pages;
        this.readingTime = pages / PAGES_PER_HOUR;   // keep it consistent
    }
}
public int getReadingTime() { return readingTime; }   // same signature!
```
- **`BookTest` needs no changes** and still prints 5.
- As long as the **public interface** (constructor and public method **signatures**) stays the same, you can **fix bugs, optimise, restructure, or add new methods** without breaking existing code.
- **Changing a public signature** is hard: announce it years ahead, mark the old one **`@Deprecated`** ("don't use this; it'll be removed eventually").
- **Encapsulation ≠ secrecy:** library source is viewable (IntelliJ will show you `Scanner`'s), but you **can't tamper with it**, like an **open-kitchen restaurant** where you can watch but can't walk in and cook.

*(Coming: `static`, a Library class using Book, **factory methods**, and the coursework.)*

## Quick self-test
1. What does `private` on a field prevent? → **Any direct read or write from outside the class.**
2. Why have a setter that doesn't validate? → **To always control access, so the internals can change later without breaking callers.**
3. Getter naming for a boolean? → **`isX()`**
4. Which IntelliJ refactoring generates getters/setters and updates uses? → **Refactor → Encapsulate Fields**
5. What is the default `toString` output? → **ClassName@hashCode**
6. What does `@Override` do? → **The compiler checks that you really are replacing an inherited method.**
7. Two syntactic differences between a constructor and a method? → **The same name as the class, and no return type.**
8. When does the free no-argument constructor disappear? → **As soon as you write any constructor.**
9. What can you change in a class without breaking users? → **Anything except the public signatures (constructors and public methods).**
10. What does `@Deprecated` mean? → **Still works, but it'll be removed. Migrate away.**
11. What class does every Java class implicitly inherit from? → **`Object`**
