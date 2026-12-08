---
module: CS128
week: 8
lecture: 16
title: "Refined Book & Library classes: string constants, final fields, multiple constructors, static reading speed, overloading, searching, streams, private helpers, toString reuse"
source: Panopto recording "CS-128 Lecture 16" (23 min, shortened, Neil Harman), auto-captions
tags: [CS128, CS128/week8, panopto, java, oop, final, overloading, constructors, static, arraylist, streams, toString, revision]
---

# L16 · Library Class: final, Overloading & Searching (Panopto notes)

> [!summary] In one minute
> A tidied-up **Book** and a new **Library** (*an object holding a list of other objects*, the module's standard pattern, as in the bank account and coursework). Good practice: **output strings as constants** (easy translation), **`final` fields** for things you'd rarely change (to rename, **make a new object** with a "copy" constructor), **`final` on an ArrayList** = you can't *replace* the list, but you can still add and remove, and **`final` on almost every parameter**. A **`static` `readingSpeed`** shared by all books, with a **static setter**. **Several constructors** (full, author+title for equality checks, none). A **ternary** in setters. **Overloading:** two `addBook` methods with **different parameter lists (signatures)**. **Methods that can fail should return a result (e.g. `boolean`) and let the caller decide what to print. Never print or return error strings from them.** `getBookByTitle` → loop, **return the book or `null`**. Don't return the internal list or indexes (that exposes internals). Use **streams** for all books by an author (`stream().filter(b -> …).toList()`). **Early `return` in a short search loop** is the acceptable `break`-like case. A **private helper** (`booksMatch`). **`Library.toString` reuses `Book.toString`**. Coming next: **`equals`/`hashCode`**, **factory methods**, getting rid of the `-1000000` error value.

**Prev:** [[L15 Coursework Briefing & the static Keyword (Panopto)]] · **Next:** [[L17 Immutability, equals-hashCode & Factory Methods (Panopto)]] · **Transcript:** [[transcripts/CS-128 Lecture 16|Lecture 16 transcript]]

*(A shortened lecture. Coursework submission to Auto-grader is fine now. The issue mentioned last time was a false alarm.)*

---

## 1. Book class improvements `[00:00]`
```java
public class Book {
    private static final String TO_STRING_FORMAT = "%s by %s (%d), %d pages";  // output strings → constants
    private static final int DEFAULT_READING_SPEED = 60;
    private static int readingSpeed = DEFAULT_READING_SPEED;   // static: shared by ALL books

    private final String author;     // "will we ever change these?" → final
    private final String title;
    private int year;
    private int pages;

    public Book(final String author, final String title, final int year, final int pages) { ... }
    public Book(final String author, final String title) { ... }  // enough to test equality
    public Book() { ... }   // only needed explicitly because others exist

    public int getReadingTime() { return pages / readingSpeed; }   // back to computing on demand
    public static void setReadingSpeed(final int speed) { readingSpeed = speed; }  // static field → static setter

    public void setPages(final int pages) {
        this.pages = (pages <= 0) ? Library.ERROR_VAL : pages;    // ternary (Chapter 4)
    }
}
```
- **String constants:** easy to change the output, e.g. to **another language**.
- **`final` fields:** if a value rarely changes, **recreating the object** when it does is often cheaper than allowing changes. It gives **compiler checks + optimisation**.
- **Static `readingSpeed`:** reading speed is a property of the reader, not of each book. One copy, changed for every book with `Book.setReadingSpeed(...)`.
- **Equality design:** *here*, two books are "the same" if they have the **same author and title** (real books have **ISBNs**).
- Getters/setters still need **sorting into a consistent order** (some were auto-generated).

## 2. The Library class `[06:08]`
```java
public class Library {
    public static final int ERROR_VAL = -1000000;   // temporary: to be replaced by a better mechanism
    private final String libName;
    private final ArrayList<Book> bookList;         // final: can't REPLACE the list, CAN add/remove

    public Library(final String libName) {
        this.libName = libName;
        this.bookList = new ArrayList<>();
    }

    // "Rename" = make a new Library with the new name and the old library's books
    public Library(final String newName, final Library old) {
        this.libName = newName;
        this.bookList = old.bookList;    // allowed: same class, so private access is OK
    }

    public String getName() { return libName; }
    // No getBooks(): returning the ArrayList would expose HOW books are stored
    // (the proper way uses Collections interfaces, beyond this module)
```
- **`final` on an object field** (like `ArrayList`) stops you **reassigning the reference**, not changing the contents (see the references in L12).
- **`final` on nearly every parameter:** almost nobody treats parameters as variables, so let the compiler check.

### Overloading `[10:14]`
```java
public void addBook(final Book book) { bookList.add(book); }
public void addBook(final String author, final String title,
                    final int year, final int pages) {
    bookList.add(new Book(author, title, year, pages));
}
```
- **Same name, different parameter lists** (signatures) = **overloading**. The compiler picks by the argument types. An identical signature is a compile error.
- Should `addBook` be `void`? You might **reject duplicates** → **return `boolean`** (true = added).

> [!important] Let the caller decide `[14:15]`
> A method that might fail should **return a status** (`boolean`, or `null`…). **Don't `println` an error message and don't return strings** like `"book not found"` inside it. That's doing **two things**, and it forces a decision on the caller.

```java
public int getNumBooks() { return bookList.size(); }   // no static counter needed now
```
*Exercise:* write `deleteBook` (and decide how to report "not found").

### Searching `[14:15]`
```java
public Book getBookByTitle(final String title) {
    for (Book book : bookList) {
        if (book.getTitle().equals(title)) {
            return book;          // early return = the acceptable "break" (short search loop)
        }
    }
    return null;                  // not found (modern Java prefers Optional: 2nd year)
}
```
- Why not return the **index**? It **exposes the internal organisation**, and the caller still doesn't get the book itself.

**All books by an author: the functional (stream) style** *(in the notes, good to learn, not required)*:
```java
public ArrayList<Book> getBooksByAuthor(final String author) {
    return new ArrayList<>(bookList.stream()
            .filter(b -> b.getAuthor().equals(author))   // lambda: keep the books where this is true
            .toList());
}
```
- **`stream()`** sends elements one at a time through a **pipeline**. **`filter(b -> …)`** keeps the matches (a **lambda** / anonymous function, from the lambda calculus). Then collect them into a **list** (possibly empty).
- It's **flexible, efficient and parallelisable**. This is the style good employers expect.

```java
public boolean isBookInLibrary(final Book target) {
    for (Book book : bookList) {
        if (booksMatch(book, target)) { return true; }
    }
    return false;
}
private boolean booksMatch(final Book a, final Book b) {     // PRIVATE helper
    return a.getAuthor().equals(b.getAuthor()) && a.getTitle().equals(b.getTitle());
}
```
- **Private methods** are internal helpers that make the code readable. They're **not part of the public interface**.
- "Is this the best we can do?" → **no**. Write a proper **`equals`** in Book, and then `bookList.contains(book)` just works (next lecture).

### `toString` reuses Book's `[21:00]`
```java
@Override
public String toString() {
    String result = libName + "\n";
    for (Book book : bookList) {
        result += book + "\n";      // = book.toString(): let Book decide how it looks
    }
    return result;
}
```
- A common mistake is rebuilding each book's text by hand in Library (`book.getTitle() + …`).
- `+=` on Strings creates a **new String each time** (inefficient for huge lists). **`StringBuilder`** is the efficient alternative (left commented out).

## Quick self-test
1. Why make output strings constants? → **Easy to change in one place, e.g. for translation.**
2. What does `final ArrayList<Book> bookList` prevent? → **Reassigning the list, but not adding or removing books.**
3. How do you "rename" a library with a `final` name? → **Construct a new Library from the new name plus the old library.**
4. Why make `readingSpeed` static? → **One value shared by all books.**
5. What is overloading? → **Several methods with the same name but different parameter lists.**
6. Should `addBook` print "duplicate!"? → **No. Return a boolean and let the caller decide.**
7. What does `getBookByTitle` return if the book isn't found? → **`null`**
8. Why not provide `getBooks()` returning the ArrayList? → **It exposes how the books are stored internally.**
9. What does `.stream().filter(b -> cond)` do? → **Passes elements through a pipeline, keeping the ones where cond is true.**
10. In `Library.toString`, how should each book be shown? → **Using Book's own `toString` (just `+ book`).**
11. Why make `booksMatch` private? → **It's an internal helper, not part of the public interface.**
