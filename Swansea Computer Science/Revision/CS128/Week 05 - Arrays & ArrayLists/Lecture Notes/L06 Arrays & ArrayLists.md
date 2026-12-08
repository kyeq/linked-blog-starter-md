---
module: CS128
week: 5
lecture: 6
title: Arrays, 2D arrays, ArrayLists, for-each, references and memory, bad practice
sources: [Lab Session 5 task, Canvas Ch 8 example pages (titles), Java Guide Ch 8 (topics only)]
tags: [CS128, CS128/week5, arrays, arraylist, revision]
---

# L06 · Arrays & ArrayLists

> [!summary] In one minute
> An **array** stores a **fixed number** of values of one type, indexed from **0 to length − 1**: `int[] a = new int[10];`, `a.length`. Going outside that range throws `ArrayIndexOutOfBoundsException`. An **`ArrayList<Type>`** grows and shrinks: `add`, `get`, `set`, `remove`, `size`, `contains`, `indexOf`. It holds **objects** only, so use wrapper types (`Integer`, `Double`). The **for-each** loop reads every element without an index. Arrays and lists are **references**: copying the variable doesn't copy the data.

**Module:** [[CS128 Overview]] · **Prev:** [[L05 Scope, Loops & Safe Input]] · **Next:** [[L07 Methods]] · **Practice:** [[CS128 W05 Practice - Arrays & ArrayLists]]

---

## 1. Why arrays?
Storing 8 planets in `name1 … name8` means repeating code 8 times. An array lets one loop handle any number.

## 2. Arrays
```java
int[] squares = new int[10];                 // 10 zeros
String[] names = {"Mercury", "Venus", "Earth"};

for (int i = 0; i < squares.length; i++) {   // fill
    squares[i] = i * i;
}
for (int i = 0; i < squares.length; i++) {   // print
    System.out.println(i + " squared is " + squares[i]);
}
```
- Default values: `0`, `0.0`, `false`, `null` (objects).
- `length` is a field (no brackets) for arrays; `length()` is a method for Strings; `size()` for ArrayLists.
- **Fixed size**: you can't add a 4th element to a 3-element array. You'd have to make a bigger one and copy.

### Standard algorithms
```java
int largest = numbers[0];                   // start with the first element, not 0
for (int i = 1; i < numbers.length; i++) {
    if (numbers[i] > largest) {
        largest = numbers[i];
    }
}
```
Also: sum/average, count matches, linear search (find index or −1).

### Parallel arrays
`names[i]`, `masses[i]`, `radii[i]` all describe planet *i*. Find a planet's index by searching `names`, then use it in the others. (A class is better, see week 7.)

## 3. Multi-dimensional arrays
```java
String[][] board = new String[8][8];   // [row][col]
board[0][4] = "white king";
for (int r = 0; r < board.length; r++) {
    for (int c = 0; c < board[r].length; c++) { ... }
}
```

## 4. ArrayLists
```java
import java.util.ArrayList;

ArrayList<String> planets = new ArrayList<>();
planets.add("Mercury");          // append
planets.add(0, "Vulcan");        // insert at index 0
String first = planets.get(0);
planets.set(1, "Venus");         // replace
planets.remove("Vulcan");        // by value (or remove(index))
int n = planets.size();
boolean has = planets.contains("Earth");
int where = planets.indexOf("Earth");   // -1 if missing
```
- Type in `< >` must be a class: `ArrayList<Integer>`, not `ArrayList<int>`. Java **auto-boxes** `int` ↔ `Integer`.
- Array to list: `new ArrayList<>(Arrays.asList(planetNames))` (`import java.util.Arrays;`).
- Printing a list directly gives `[a, b, c]`; `Arrays.toString(arr)` does the same for arrays.

| | Array | ArrayList |
|---|---|---|
| Size | fixed | grows/shrinks |
| Element types | primitives or objects | objects only (wrappers) |
| Access | `a[i]` | `list.get(i)` |
| Length | `a.length` | `list.size()` |

## 5. for-each
```java
for (String p : planets) {
    System.out.println(p);
}
```
- Read-only view: no index, can't replace elements in an array of primitives through the loop variable.
- **Don't add or remove** from an ArrayList inside a for-each → `ConcurrentModificationException`. Use an index loop (going backwards when removing) or an iterator.

## 6. References and memory
```java
int[] a = {1, 2, 3};
int[] b = a;        // b refers to the SAME array
b[0] = 99;          // a[0] is now 99 too
```
- Variables for arrays/objects hold a **reference** (address), not the data.
- `==` compares references. Use `Arrays.equals(a, b)` for contents.
- To copy: `Arrays.copyOf(a, a.length)` or `new ArrayList<>(list)`.
- Unreferenced data is cleaned up by the **garbage collector**.

## 7. Don't do this
- Removing items while iterating forwards by index (skips elements). Iterate backwards.
- Using `==` on list elements that are Strings.
- Starting max/min at `0` (fails for all-negative data).
- Hard-coding the length (`i < 11`) instead of `a.length`.

## 8. Optional extra: lambdas and streams
`planets.forEach(p -> System.out.println(p));` and `list.stream().filter(x -> x > 0).count()`: not needed for the exam.

---

## ⚠️ Common mistakes
- `a[a.length]` → out of bounds (last is `a.length - 1`).
- `ArrayList<int>` → compile error.
- `list.length` / `arr.size()` mix-ups.
- `remove(3)` on an `ArrayList<Integer>` removes **index 3**, not the value 3. Use `remove(Integer.valueOf(3))`.
- Copying a reference and thinking you copied the array.

## 🔗 Related
[[L05 Scope, Loops & Safe Input]] · [[L07 Methods]] · [[L08 Classes & Objects]] · [[CS128 Cheat Sheet]]

## 🃏 Flashcards
#flashcards/CS128/arrays

What are the valid indexes of an array of length n?::0 to n − 1
How do you get an array's length? A String's? An ArrayList's?::`arr.length`, `str.length()`, `list.size()`
What exception do you get for `a[a.length]`?::`ArrayIndexOutOfBoundsException`
How do you make an ArrayList of ints?::`ArrayList<Integer> list = new ArrayList<>();`
How do you insert at a position in an ArrayList?::`list.add(index, value)`
What does `indexOf` return if the item is missing?::-1
After `int[] b = a; b[0] = 5;` what is `a[0]`?::5: both names refer to the same array
How do you turn an array into an ArrayList?::`new ArrayList<>(Arrays.asList(arr))`
What is wrong with removing from a list inside a for-each loop?::It throws `ConcurrentModificationException`
What should you initialise `largest` to?::The first element, not 0
What are the default values in a new `int[]` and `String[]`?::0 and null
What does `list.remove(3)` do on `ArrayList<Integer>`?::Removes the element at index 3

## ✍️ Self-test
> [!question]- 1. Find the smallest value in any `int[] numbers`.
> ```java
> int smallest = numbers[0];
> for (int i = 1; i < numbers.length; i++) {
>     if (numbers[i] < smallest) smallest = numbers[i];
> }
> ```

> [!question]- 2. What's printed? `int[] a = new int[4]; a[1] = 5; System.out.println(a[0] + a[1] + a.length);`
> 0 + 5 + 4 = **9**

> [!question]- 3. Write a linear search returning the index of `target` in `String[] names`, or −1.
> ```java
> int index = -1;
> for (int i = 0; i < names.length && index == -1; i++) {
>     if (names[i].equals(target)) index = i;
> }
> ```

> [!question]- 4. List is `[1, 2, 4, 5, 8]`. Insert the missing 3, 6, 7 so it's sorted.
> `list.add(2, 3)` → [1,2,3,4,5,8]; `list.add(5, 6)`; `list.add(6, 7)` → [1,2,3,4,5,6,7,8]. Generally: for i from 0, while `list.get(i+1) - list.get(i) > 1` insert `list.get(i) + 1` at i+1.

> [!question]- 5. Why is an ArrayList better than an array for "add planets until the user types done"?
> You don't know how many there'll be; an ArrayList grows as you add.

> [!question]- 6. How do you check two arrays hold the same values?
> `Arrays.equals(a, b)` (`==` only checks if they're the same object).

> [!question]- 7. Remove every negative number from an `ArrayList<Integer> list` safely.
> `for (int i = list.size() - 1; i >= 0; i--) if (list.get(i) < 0) list.remove(i);` (or `list.removeIf(x -> x < 0)`).

> [!question]- 8. Declare an 8×8 board and put "rook" on column 'a', row 1.
> `String[][] board = new String[8][8]; board[1 - 1]['a' - 'a'] = "rook";` → `board[0][0]`
