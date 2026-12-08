---
module: CS128
week: 10
lecture: 19
title: Unit tests for the Book & Library classes (closing coverage gaps); kinds of documentation; Javadoc comments, tags and generation
source: Panopto recording "CS-128 Lecture 19" (40 min, Neil Harman. Recorded after the live lecture was cancelled), auto-captions
tags: [CS128, CS128/week10, panopto, java, testing, junit, coverage, javadoc, documentation, revision]
---

# L19 · Testing Book & Library, and Javadoc (Panopto notes)

> [!summary] In one minute
> **Testing Book:** list the requirements first (valid data → book created, invalid year 0 / pages ≤ 0 → **`null`** from the factory, same title+author → equal, different → not equal, reading time = pages ÷ speed, the speed can change but **not go negative**). Then write tests with **several assertions per test** (Neil's preference), **boundary values** (pages = 0), and **set state explicitly** before checking it (don't rely on defaults). **Run with Coverage** → 81% lines / 83% branches: `toString`, `hashCode`, and `equals` with null or another class weren't tested → add tests (`assertNotEquals(null, book)`, `book.equals("Dune")`, equal books ⇒ equal hash codes, the `toString` format) → **100%/100%**. **Library tests caught the planted bug** (`addBook` returned false). **But coverage can't reveal code you never wrote.** **Documentation types:** code comments (*what*, not *how*), **version history** (like the dev log), and **API docs for users** (like the Java `Scanner` docs). **Javadoc** generates API docs **from comments in the code**, so the docs and code **can't drift apart**. Use **`/** … */`** on every **public** item, with tags **`@param`, `@return`, `@author`**, **`{@link Class#method}`** (inline, essential) and **`@see`** (also for external URLs). **Tools → Generate Javadoc** produces HTML. Keep HTML in comments minimal (a blank line = a new paragraph).

**Prev:** [[L18 Unit Testing with JUnit & Maven (Panopto)]] · **Next:** [[L20 Software Engineering - Process Models, Agile & UML (Panopto)]] · **Transcript:** [[transcripts/CS-128 Lecture 19|Lecture 19 transcript]]

---

## 1. The final Book & Library classes `[00:03]`
- **Book:** author, title, year, pages. **Static** `readingSpeed` (the same for all books). A private format string. **Factory methods:** `makeBook(...)` returns **`null`** if year == 0 or pages ≤ 0. `makeSimpleBook(author, title)` (year = 1, pages = 1, **only** for equality demos). Getters, `setReadingSpeed`, `equals`/`hashCode` on **title+author**, `toString`.
- **Library:** a name + `ArrayList<Book>`. Copy constructor, `getName`, `addBook` (**refuses duplicates**, returns a **boolean**), `getBookByTitle`, `getBooksByAuthor`, `isInLibrary`, `toString`.
- **Planted bug:** `addBook` returns **false** on success.

## 2. BookTest `[04:11]`
**Requirements written first** (as comments): valid books are created correctly. Invalid ones are rejected. Same title+author → equal. Different → not equal. Reading time = pages / speed. The speed can be changed. The speed can't be negative. Target coverage **C2** (what IntelliJ measures).
```java
@Test
public void testMakeBookValid() {
    Book book = Book.makeBook("Frank Herbert", "Dune", 1965, 412);
    assertNotNull(book);                       // several assertions in one test: fine (Neil's view)
    assertEquals("Frank Herbert", book.getAuthor());
    assertEquals("Dune", book.getTitle());
    assertEquals(1965, book.getYear());
    assertEquals(412, book.getPages());
}

@Test
public void testInvalidPages() {
    assertNull(Book.makeBook("A", "T", 2000, 0));   // 0 = the BOUNDARY (smallest illegal value)
}

@Test
public void testEqualBooks() {   // same author+title, different year/pages
    assertEquals(Book.makeBook("A", "T", 1965, 412), Book.makeBook("A", "T", 2005, 600));
}                                // assertEquals calls YOUR equals(), not ==

@Test
public void testNegativeReadingSpeed() {
    Book.setReadingSpeed(60);        // set a known state explicitly, don't assume the default
    Book.setReadingSpeed(-1);        // should be rejected
    assertEquals(60, Book.getReadingSpeed());
}
```
(Other tests: different books are `assertNotEquals`. 600 pages at 60/hour → **10**. Set the speed to 120 → `getReadingSpeed()` == 120.)

### Closing the coverage gaps `[08:22]`
**Run with Coverage** → all pass, but only **81% lines / 83% branches**. Not covered: `toString`, `hashCode`, and the `equals` branches for **null** and **a different class**. That's standard generated code, so testing it is arguably excessive, but if you're being thorough:
```java
@Test public void testEqualsNull()      { assertNotEquals(null, book); }      // o == null → false
@Test public void testEqualsOtherType() { assertNotEquals(book, "Dune"); }    // String ≠ Book
@Test public void testHashCodeEqual()   { assertEquals(b1.hashCode(), b2.hashCode()); } // equal ⇒ same hash
@Test public void testToString() {
    assertEquals(String.format(BOOK_FORMAT, ..., book.getReadingTime()), book.toString());
}
```
→ **100% lines, 100% branches**. *(Remember: if a rule was never coded, e.g. a name format, no amount of coverage will show it.)*

### LibraryTest `[14:30]`
- It tests properties like "a new library is empty" and "adding a book increases the size by 1".
- **`testAddBookObject` and `testAddBookUsingData` fail**, which **catches the planted bug**. After fixing it (in the demo he first "fixed" `false` → `false`!), everything passes.
- Coverage still shows gaps: `getName`, `toString`, **adding a `null` book**… Exercise: finish these.

## 3. Kinds of documentation `[17:00]`
| Type | Audience | Example |
|---|---|---|
| **Comments** | programmers **reading** the code | *what* a block or method does, not a restatement of the code. Comment variables only if their names aren't clear |
| **Version history** | maintainers | dated list of changes, like the coursework **dev log**. Used with **version control** |
| **API ("what it does") docs** | programmers **using** the code | the Java **`Scanner`** API docs: constructors, methods, `hasNextInt()`, "Returns true if…", parameters |
- **OOP = reusable APIs**, so users need to know **how to use them**.
- **Problem:** separate docs **repeat** the code's details (names, parameters, return types) and **drift out of sync** when the code changes.
- **Solution: Javadoc.** It generates as much as possible **from the code**, with the descriptions living **next to the code**. There's one thing to maintain.

## 4. Writing Javadoc `[24:45]`
- **Only for `public` things** (classes, constructors, methods, constants): the parts users can call.
- Start with **`/**`** (two stars). IntelliJ fills in the template when you type `/**` + Enter above a method.
```java
/**
 * Class to represent a book. Books have authors, titles, years and pages.
 * The year cannot be zero and pages must be positive.
 *
 * <p>Books are usually part of a {@link Library}, added by calling
 * {@link Library#addBook(Book)}. See also {@link #toString()}.
 *
 * @author Neil Harman
 * @see Library
 * @see <a href="https://...">Factory method tutorial</a>
 */
public class Book {

    /** Arbitrary initial value for the default reading speed, in pages per hour. */
    public static final int DEFAULT_READING_SPEED = 60;

    /**
     * Creates a book if and only if the pages are positive and the year is non-zero.
     *
     * @param author the author of the book
     * @param title  the title of the book
     * @param year   the year of publication
     * @param pages  the number of pages
     * @return a Book created from the above if the data is legal, null otherwise
     */
    public static Book makeBook(final String author, final String title,
                                final int year, final int pages) { ... }
}
```
| Tag | Purpose |
|---|---|
| `@param name desc` | each parameter |
| `@return desc` | the return value |
| `@author` | the author |
| **`{@link Library}`**, **`{@link Library#addBook(Book)}`**, **`{@link #toString()}`** | **inline** link to a class or method (`#method` = in this class). For things the reader **needs** in order to understand |
| **`@see Library`** / **`@see <a href="…">…</a>`** | "see also" at the end: optional reading. **External URLs need `@see`** (not `@link`) |
- The descriptions may feel obvious ("the title of the book"), but **write them anyway**.
- **HTML is allowed**, but **keep it minimal**: Javadoc formats well on its own (**a blank line → a new paragraph**), and heavy HTML makes the **source harder to read**. The comment serves **both** readers.

## 5. Generating the docs `[28:54]`
- **Tools → Generate Javadoc** → choose the scope (one file or the **whole project**) → **untick "include test sources"** → choose an **output folder** (e.g. `javadoc/`) → Generate.
- **Errors in the code or Javadoc stop generation** (e.g. a syntax error at line 84 → fix it and regenerate).
- The output is **HTML in the same style as the official Java docs**: the class description, field summary, method list, detail pages, clickable `@link`/`@see` links (to the as yet empty Library docs and the external tutorial).

## Quick self-test
1. Why set the reading speed to 60 before testing that −1 is rejected? → **To create a known state instead of assuming the default.**
2. Which boundary value tests pages? → **0, the smallest illegal value.**
3. What does `assertEquals(book1, book2)` use? → **Your `equals` method.**
4. Two `equals` branches often left untested? → **`o == null` and a different class.**
5. Why test `hashCode` for equal books? → **Equal objects must have equal hash codes.**
6. Three kinds of documentation? → **Code comments, version history, API/usage docs.**
7. What problem does Javadoc solve? → **Separate docs drift out of sync with the code. Javadoc generates them from the code.**
8. How does a Javadoc comment start? → **`/**`**
9. `{@link}` vs `@see`? → **Inline essential link vs "see also" at the end (also used for external URLs).**
10. Which items need Javadoc? → **Public classes, constructors, methods and constants.**
