---
module: CS128
week: 9
lecture: 17
title: "Immutable objects (no setters → final fields), equals & hashCode, ArrayList.contains, factory methods"
source: Panopto recording "CS-128 Lecture 17" (42 min, Neil Harman), auto-captions
tags: [CS128, CS128/week9, panopto, java, oop, immutability, final, equals, hashcode, factory-methods, coursework, revision]
---

# L17 · Immutability, equals/hashCode & Factory Methods (Panopto notes)

> [!summary] In one minute
> **Decide** whether an object's data will ever change. If it **won't**, **remove the setters and make the fields `final`** (set once in the constructor). If it might, keep the setters and non-final fields. **Never leave out setters just because *this* program doesn't call them while leaving the fields non-final** (a coursework hint!). **`book1 == book1a`** is false (**different objects in memory**). The inherited **`Object.equals`** does exactly the same, so you must **override `equals(Object o)`** (the parameter must be **`Object`**, not `Book`, or it's an *overload*, not an override). Let IntelliJ **Code → Generate → equals() and hashCode()**: it checks for null and the class (or uses `instanceof` pattern matching), **casts**, and compares the chosen fields. **Add the missing braces.** **`hashCode` must use the same fields as `equals`** (it's a Java contract, used by hash tables. Like postcodes for finding people). With `equals` in place, **`bookList.contains(book)`** replaces your manual search loop. A simple custom equality method is fine for the coursework. **Factory methods:** a **`static`** method that **validates first** and returns **`null` instead of building a bad object** (no more `-1000000` error values), with a **descriptive name** (`makePrintBook` vs `makeAudioBook`, where constructors would be ambiguous). Then make the **constructor `private`** so nobody bypasses the checks. Factory methods are everywhere in frameworks like **Spring Boot**.

**Prev:** [[L16 Library Class - final, Overloading & Searching (Panopto)]] · **Next:** [[L18 Unit Testing with JUnit & Maven (Panopto)]] · **Transcript:** [[transcripts/CS-128 Lecture 17|Lecture 17 transcript]]

---

## 1. Immutable objects: no setters means final fields `[00:02]`
If a Book's title, author, year and pages **never change after creation**:
- **Delete** `setYear`, `setPages`, `setTitle`… *(keep the **static** `setReadingSpeed`: that's about all books)*.
- Do the validation **directly in the constructor**:
```java
this.year = (year == 0) ? Library.ERROR_VAL : year;
this.pages = (pages <= 0) ? Library.ERROR_VAL : pages;
```
  (If the logic is complex, call a private helper that **returns** the value. Don't use a setter.)
- **Make the fields `final`.** Then the **no-argument constructor must go** (it would leave final fields unset → "variable might not have been initialised").
- Objects can now only be created **through the constructor**. This is a **common, reasonable design**.

> [!tip] Hint (given to those who turned up) for the coursework
> **Make a deliberate decision:**
> - "This may change in future" → **provide setters**, fields **not final**.
> - "This will never change" → **no setters**, fields **final**.
> - ✗ **Don't** omit setters just because your current program doesn't call them, while leaving the fields non-final.

## 2. Equality of objects `[06:03]`
**Test:**
```java
Book book1  = new Book("Nikos Kazantzakis", "Zorba the Greek", 1946, 317);
Book book1a = new Book("Nikos Kazantzakis", "Zorba the Greek", 1946, 317);
book1 == book1a        // false: different objects in different memory locations
book1.equals(book1a)   // ALSO false, until you write your own!
```
- `==` asks "**the same object** in memory?". The String class has its own `equals`, but **your classes don't** until you write one.
- Every class inherits from **`Object`**, whose `equals` **just does `==`**: its designers couldn't know what "equal" should mean for your class. *Here*, equal = **same title and author** (not year or pages). Another design might use an **ISBN**.

### Attempt 1: works, but isn't an override `[14:20]`
```java
public boolean equals(final Book book) {   // ✗ parameter type Book: an OVERLOAD
    return title.equals(book.title) && author.equals(book.author);   // ✓ return the boolean directly
}
```
- **Style point:** don't write `if (cond) { return true; } else { return false; }`. Write **`return cond;`**.
- Adding `@Override` gives an **error**: "method does not override a method from its superclass". `Object.equals` takes an **`Object`**.
- `book1.equals(book1a)` works, but **`ArrayList.contains` won't use it** (it calls `equals(Object)`).
- IntelliJ's build may not notice the new method. Use **Build → Rebuild** if results look stale.

### Attempt 2: generate it properly `[20:31]`
**Code → Generate → equals() and hashCode()** → choose the template → tick **only title and author** for equals → **the hashCode fields must be the same, so don't change them.**
```java
@Override
public boolean equals(final Object o) {
    if (o == null || getClass() != o.getClass()) {   // null check FIRST (avoids NullPointerException)
        return false;                                // different class → can't be equal
    }
    Book book = (Book) o;                            // cast: safe because of the check above
    return Objects.equals(title, book.title) && Objects.equals(author, book.author);
}

@Override
public int hashCode() {
    return Objects.hash(title, author);              // SAME fields as equals
}
```
- **Add the braces** IntelliJ leaves out (it's a style issue in the coursework).
- `getClass()` returns the runtime class (`class Book`). Inspecting running code like this is called **reflection** (not covered).
- **Casting** `(Book) o` forces the Object to be treated as a Book.
- **Shorter template** using **`instanceof` pattern matching**:
```java
if (!(o instanceof Book book)) { return false; }   // null check + type check + cast, in one
return Objects.equals(title, book.title) && Objects.equals(author, book.author);
```
- **`hashCode` contract:** objects that are **equal must have equal hash codes**, so hash on the **same fields** as `equals`. It's used by **hash tables/maps** for fast lookup (like finding someone by **postcode** instead of scanning everyone). You won't call it yourself, but **leaving it out or mismatching it is a big style error**.

### The payoff `[28:51]`
```java
public boolean isBookInLibrary(final Book book) {
    return bookList.contains(book);     // uses your equals(Object)
}
```
(It's still a linear search underneath. Faster **O(log n)** algorithms come later in the degree.)
- **For-each and `contains` work with types written after Java was written** because your class provides what the language feature **expects** (interfaces, iterators: after Christmas).
- **Coursework:** a simple custom method like `isSamePlanet(Planet other)` is **acceptable** for level 2. Overriding `equals`/`hashCode` is "slightly better", not essential.

## 3. Factory methods `[29:00]`
**Problem 1: ambiguous constructors.** Adding audiobooks:
```java
public Book(String author, String title, int year, int pages)            // print book
public Book(String author, String title, int year, double playingTime)   // audiobook
new Book(a, t, y, p);   // which one? You can't tell from the call
```
**Problem 2: constructors can't refuse.** A constructor **must** produce an object, so bad data leads to objects full of `ERROR_VAL`s that have to be checked afterwards.

**Solution:**
```java
public static Book makePrintBook(final String author, final String title,
                                 final int year, final int pages) {
    if (year == 0 || pages <= 0) {
        return null;                       // refuse: no dodgy object is created
    }
    return new Book(author, title, year, pages);   // safe: already validated
}

private Book(...) { ... }    // constructor made PRIVATE so nobody can bypass the checks

Book book2 = Book.makePrintBook("Joshua Bloch", "Effective Java", 2001, -15);  // → null
```
- It **must be `static`**: it's what creates the object, so it can't need an object to be called on (**chicken and egg**, like `main`).
- **Advantages:** **descriptive names** (`makePrintBook`, `makeAudioBook`), **validate before creating**, return **`null`** on failure (modern Java has nicer alternatives, e.g. `Optional`, covered in the 2nd year), and a **private constructor** enforces its use.
- It's rare in the core Java library but **standard in third-party frameworks** (e.g. **Spring Boot**: "you'd never see the constructor directly").
- *(An `isAudiobook` boolean flag is a stopgap. **Inheritance** handles this properly after Christmas.)*

*(Next lecture: **testing** moves ahead of Javadoc because of the labs.)*

## Quick self-test
1. If no setters are provided, what should the fields be? → **`final`**
2. What's the coursework hint about setters? → **Decide: changeable (setters, non-final) or not (no setters, final). Don't omit setters just because they're unused.**
3. Two identical-content Book objects: `==`? → **false (different objects).**
4. What does `Object.equals` do by default? → **The same as `==` (identity).**
5. Why must the parameter of `equals` be `Object`? → **To override `Object.equals`. With `Book`, it's only an overload.**
6. Why check for null first in `equals`? → **To avoid a NullPointerException.**
7. What's the `hashCode` rule? → **Use the same fields as `equals`. Equal objects must have equal hash codes.**
8. What does writing `equals` enable for ArrayLists? → **`contains`, `indexOf`, `remove(Object)` all work.**
9. Why make factory methods static? → **They create the object, so they can't need an existing object.**
10. Two advantages of factory methods over constructors? → **Descriptive names, and they can refuse (return null) when data is invalid.**
11. Why make the constructor private when there's a factory? → **So nobody can bypass the validation.**
