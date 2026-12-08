---
module: CS128
week: 7
lecture: 13
title: "Why OOP (mass production of software), classes vs objects, records → classes, setter validation, this"
source: Panopto recording "CS-128 Lecture 13" (48 min, Neil Harman), auto-captions
tags: [CS128, CS128/week7, panopto, java, oop, classes, objects, encapsulation, this, revision]
---

# L13 · Introduction to Classes & Objects (Panopto notes)

> [!summary] In one minute
> **Why OOP?** Before it, software was **hand-made**, like a medieval **Nuremberg egg** watch: when something broke, the watchmaker had to make the part. **OOP brings mass production**: standardised, **interchangeable, reusable** components (e.g. you just use `ArrayList` instead of writing a linked list). A **class** = the **blueprint** (the 3D-print design file, the Lidl store template). An **object** = a **thing made from it**. Key concepts: **encapsulation** (this module: **hide *how*, expose *what***, like the Amazon warehouse can reorganise without shoppers noticing), plus **inheritance**, **interfaces**, **generics** and abstract classes (after Christmas). **Parallel arrays** (`titles[]`, `authors[]`, `years[]`) are fragile, so group them into **compound data**: `class Book { String title; String author; int year; }` → `Book b = new Book(); b.title = …`. That's just a **record/struct**. OOP adds **code with the data**: **setter methods that validate** (`setYear` rejects year 0). **`this.field`** = the current object's field (needed when a parameter has the same name). **One public class per file.** No nested or non-public classes in the coursework.

**Prev:** [[L12 References, Exam Format & AI-Generated Tests (Panopto)]] · **Next:** [[L14 Encapsulation, Getters-Setters, toString & Constructors (Panopto)]] · **Transcript:** [[transcripts/CS-128 Lecture 13|Lecture 13 transcript]]

---

## 1. Motivation: from craft to mass production `[00:05]`
| Era | You break it… | Repair |
|---|---|---|
| **Nuremberg egg** (an early portable watch, hand-made) | take it to a watchmaker | they **make the replacement part by hand**, so it's expensive |
| Modern quality watch | take it to a "watchmaker" | they **order a standard part** |
| Cheapest watch | | buy a new one |
| **Smartphone** | | nobody's phone is perfect, because a **custom-made phone is unaffordable**. We accept **standard products** at amazing value |
- **Mass production** = **standardised, interchangeable, precise parts**: cheap, accessible, repairable. The trade-off: **you buy what they make**, so products must be **flexible enough** for many people.
- **Software before OOP was hand-made**: e.g. writing your own **linked list** (a staple of old data-structures courses) because existing ones never quite fitted. Massively expensive.
- **OOP is the fix**: reusable, flexible components (`ArrayList` just works for any type).

### Timeline `[10:21]`
**Simula** (Oslo, ~60 years ago, for simulation) → **Smalltalk**, **Eiffel** (influential in research) → mainstream: **C++** (C + OO), **Java**, **C#** → newer: **Swift** *(Apple, not Microsoft as the captions say)*, Rust, Go… *(older: Objective-C)*.

## 2. Core concepts `[12:21]`
| Concept | Meaning | When |
|---|---|---|
| **Class** | **template / blueprint / plan** | now |
| **Object** | an actual thing **made from a class** | now |
| **Encapsulation** | **hide how things work**, expose what they do. Others can't mess with the internals | **focus of this module** |
| **Inheritance** | "like that class, but with extras or replacements" (BankAccount → SavingsAccount with interest. Triangle → special triangles with extra constraints) | after Christmas |
| **Interfaces** | descriptions of what something **must be able to do** (e.g. implement the *Collection*-style interface → your class works with for-each) | after Christmas |
| **Generics** | code that works with **many types**: `ArrayList<String>`, `ArrayList<Integer>`. Use them, but **don't write your own generic classes** in this module | use only |
| Abstract classes | | after Christmas |

**OO "purity" spectrum:** pure languages (Smalltalk, Eiffel), where **everything is an object**, even numbers ↔ pragmatic ones (C++, C#), which keep simple efficient primitives. Java started near the pure end and has become more pragmatic. This module mostly sticks to the **classic core** concepts.

### Analogies `[18:27]`
- **3D Benchy:** the **design file = class**. **Each printed boat = an object** (different colours and sizes, same pattern). ("Benchmark" literally comes from measuring against marks on a bench.)
- **Amazon warehouse:** it can **reorganise everything inside**, and online shoppers **don't notice**, because the website (the *interface*) is unchanged. **That's encapsulation.** A physical shop rearranging annoys you, because you see the inside.
- **Lidl stores** in Gorseinon or Greece: built **from a template**, so if you know one, you can find the bakery in any of them.

## 3. From parallel arrays to a class `[22:35]`
```java
String[] authors = {"Nikos Kazantzakis", "Joshua Bloch", ...};
String[] titles  = {"Zorba the Greek", "Effective Java", ...};
int[]    years   = {1946, 2001, ...};
```
**Problem:** data about one book is **split across separate lists** and relies on everything **staying in the same order**. The university doesn't store your name, course and date of birth in separate lists. It keeps **one record per student**.

**Compound data (record / struct)**, which has existed since the 1950s:
```java
// Book.java: ONE public class per file
public class Book {
    String author;
    String title;
    int year;
}
// BookTest.java
Book newBook = new Book();             // create an (empty) object
newBook.title = titles[0];             // set a field with object.field
newBook.author = authors[0];
newBook.year = years[0];
Book anotherBook = new Book();         // a separate object with its own data
System.out.printf("%s %s %d%n", newBook.title, newBook.author, newBook.year);
ArrayList<Book> books = new ArrayList<>();   // a list of whole books
```
- `Book newBook = new Book();`: the type is written twice because later (inheritance) they can differ.
- `println(newBook)` prints **gibberish** like `Book@1b6d3586` (fixed later with `toString`, the module's only brush with inheritance).
- **So far this is just a record.** *OOP inverts it: **put the code that works on the data *with* the data.***

> [!warning] File rules
> - Leaving off `public` lets you put **two classes in one file**. **Don't do this in the coursework** (it relates to packages, and access rules break).
> - Don't **nest** a class inside another (it comes in two subtle flavours that aren't taught here).
> - **One public class per file, named after the file.** Real applications have **many files**, so use the IDE to manage them.

## 4. Validation with setter methods `[33:20]`
Nothing stops `newBook.year = 0;` (there was no year 0: 1 BCE → 1 CE) or `pages = -15`.
```java
public class Book {
    String author;
    String title;
    int year;
    int pages;

    public void setYear(final int myYear) {
        if (myYear == 0) {
            year = -1000000;          // crude "error value" (to become a constant; better ways coming)
        } else {
            year = myYear;
        }
    }

    public void setPages(final int pages) {
        if (pages <= 0) {
            this.pages = -1000000;
        } else {
            this.pages = pages;       // this.pages = the FIELD; pages = the PARAMETER
        }
    }
}
newBook.setYear(0);          // → -1000000 (flagged as an error)
anotherBook.setPages(-15);   // → -1000000
```
- Setting data **through methods** lets the class **enforce its rules**.
- **The obvious remaining hole:** you can still write `newBook.year = 0` directly and **bypass** the setter. Fixing that **is encapsulation** (next lecture).

### `this` `[45:41]`
- **`this`** = **the current object** (the one the method was called on).
- `this.pages` = the **field**. Plain `pages` = the **parameter**, which **shadows** the field when they have the same name.
- Without `this.`, `pages = -1000000` would just change the local parameter, and the field would stay unchanged. With `final int pages`, that mistake becomes a **compile error**, which is a nice safety net.
- Some programmers always write `this.`, others avoid it. Either is fine.

## Quick self-test
1. Class vs object? → **The blueprint vs a thing made from it.**
2. What does OOP bring to software, in mass-production terms? → **Standardised, reusable, interchangeable components.**
3. Which OOP concept is this module's focus? → **Encapsulation: hide how, expose what.**
4. What's wrong with parallel arrays for books? → **The data is split up and relies on the lists staying in the same order.**
5. How do you create a Book and set its title? → **`Book b = new Book(); b.title = "...";`**
6. What does `println(book)` show by default? → **Gibberish like `Book@1b6d…` (until `toString` is written).**
7. Why use a `setYear` method instead of assigning directly? → **The class can validate the data (e.g. reject year 0).**
8. What does `this.pages = pages;` mean? → **Set the object's field to the parameter's value.**
9. How many public classes per file? → **One, with the same name as the file.**
10. Analogy for encapsulation? → **The Amazon warehouse can reorganise internally without affecting shoppers using the website.**
