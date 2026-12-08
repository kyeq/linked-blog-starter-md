---
module: CS128
week: 5
lecture: 10
title: "ArrayLists: growable lists, methods, wrapper types, arrays vs ArrayLists"
source: Panopto recording "CS-128 Lecture 10 - ArrayLists" (50 min, Jay Paul Morgan), auto-captions
tags: [CS128, CS128/week5, panopto, java, arraylist, wrapper-types, generics, revision]
---

# L10 · ArrayLists (Panopto notes)

> [!summary] In one minute
> Arrays have a **fixed size**. Growing one means **making a bigger array, copying everything over and discarding the old one**. **`ArrayList`** does this for you (internally it roughly **doubles** its capacity when it fills up). `import java.util.ArrayList;` then `ArrayList<String> names = new ArrayList<>();`. **The type parameter must be a class type**: `Integer`, `Double`, `Character`, `Boolean`, **not** `int`/`double`. **Everything is a method:** `add(x)`, `add(i, x)`, `get(i)`, `set(i, x)` (returns the old value), `remove(i)` / `remove(obj)`, `clear()`, `size()`, `contains(x)`, `indexOf(x)` (**−1 if not found**, a *sentinel value*), `isEmpty()`. Printing works directly with `println(list)`. **Traps:** `remove(83)` on an `ArrayList<Integer>` removes **index** 83, so use `remove(Integer.valueOf(83))`. **Compare elements with `.equals()`, not `==`.** Adding or removing during a for-each loop gives a **`ConcurrentModificationException`**. **Use an array** when the size is known and fixed (7 days, 12 months, a 3×3 board) or for performance. **Use an ArrayList** when the size is unknown or changes.

**Prev:** [[L09 Arrays (Panopto)]] · **Next:** [[L11 Methods - Signatures, Parameters & Return (Panopto)]] · **Transcript:** [[transcripts/CS-128 Lecture 10 - ArrayLists|Lecture 10 transcript]]

---

## 1. Why ArrayLists? `[00:01]`
- With an array, you must know the size **in advance**. Guess too big and you **waste memory**. Guess too small and you **run out of room**.
- **The size is often unknown:** students enrolling throughout the term, lines read from a file, user input, a music playlist.
- **Growing an array by hand:** create a **new bigger array**, **copy** the elements across in order, add the new one, **discard** the old array. It works, but it's tedious.
- **ArrayList does this for you.** It *looks* like it adds one space at a time, but really it **doubles the capacity** whenever it's full. It can also shrink (remove elements) and shifts everything automatically.

## 2. Creating one `[08:06]`
```java
import java.util.ArrayList;

ArrayList<String>  names  = new ArrayList<>();   // empty, no size needed
ArrayList<Integer> grades = new ArrayList<>();
ArrayList<Double>  prices = new ArrayList<>();
```
- `<Type>` = a **type parameter** (in "diamond" brackets). `<>` on the right lets Java **infer** the type (since Java 7). Older code writes `new ArrayList<String>()`. The **left-hand side must have the type**.
- The `()` are required even when empty: this creates a **new object**.

> [!important] Primitive vs class (wrapper) types
> | Primitive | Class version for `<>` |
> |---|---|
> | `int` | **`Integer`** |
> | `double` | `Double` |
> | `char` | **`Character`** |
> | `boolean` | `Boolean` |
> `ArrayList<int>` is an **error**.

## 3. Methods `[14:16]`
| Operation | Code | Effect / example |
|---|---|---|
| Add to the end | `names.add("Anna")` | [Anna] → [Anna, Ben] |
| Insert at an index | `names.add(1, "Carl")` | [Anna, **Carl**, Ben] (the rest shift right) |
| Read | `names.get(0)` | "Anna" |
| Last element | `names.get(names.size() - 1)` | |
| Size | `names.size()` | (arrays use `.length`) |
| Replace | `String old = names.set(1, "Dev")` | [Anna, **Dev**, Ben]. **Returns the old value** ("Carl"). Can't create new indexes |
| Remove by index | `names.remove(0)` | the rest shift left. Returns the removed element |
| Remove by value | `names.remove("Ben")` | removes the first match |
| Remove everything | `names.clear()` | [] |
| Search | `names.contains("Ben")` | `true`/`false` |
| Position | `names.indexOf("Ben")` | 2, or **−1 if absent** (a **sentinel** value: check for it!) |
| Empty? | `names.isEmpty()` | |
| Print | `System.out.println(names)` | `[Anna, Carl, Ben]` |
- An invalid index gives an **`IndexOutOfBoundsException`** ("Index 9 out of bounds for length 3"). **Click the line link in the stack trace** to jump to the line.

> [!warning] `remove` with Integers
> ```java
> // grades = [83, 95, 76]
> grades.remove(1);                    // removes INDEX 1 → [83, 76]
> grades.remove(83);                   // ✗ IndexOutOfBoundsException (treated as index 83!)
> grades.remove(Integer.valueOf(83));  // ✓ removes the VALUE 83
> ```

> [!warning] Compare elements with `.equals()`
> ```java
> a.add(500); a.add(500);
> a.get(0) == a.get(1)        // false! (it compares objects, as with Strings in L06)
> a.get(0).equals(a.get(1))   // true ✓
> ```
> IntelliJ shows a yellow warning on the `==`.

## 4. Iterating `[28:29]`
```java
for (int i = 0; i < names.size(); i++) {     // size(), not length
    System.out.println(names.get(i));        // get(i), not [i]
}
for (String name : names) {                  // for-each, for reading only
    System.out.println(name);
}
```
- **Adding or removing inside a for-each loop throws a `ConcurrentModificationException`.**

**The same algorithms as with arrays, just different syntax:**
```java
ArrayList<Integer> grades = new ArrayList<>();
grades.add(83); grades.add(95); grades.add(76);

int smallest = grades.get(0);
for (int i = 1; i < grades.size(); i++) {
    if (grades.get(i) < smallest) {
        smallest = grades.get(i);
    }
}
```

## 5. Array vs ArrayList `[30:39]`
| | Array | ArrayList |
|---|---|---|
| Create | `int[] a = new int[5];` | `ArrayList<Integer> a = new ArrayList<>();` |
| Size | `a.length` | `a.size()` |
| Read | `a[i]` | `a.get(i)` |
| Write | `a[i] = x;` | `a.set(i, x);` |
| Add / remove | ✗ (copy to a new array) | `add`, `remove` |
| Print | `Arrays.toString(a)` or a loop | `println(a)` |
| Element type | primitives OK | **class types only** |

**When to use which:** `[36:53]`
- **Array:** the size is **known up front and won't change** (7 days, 12 months, a 3×3 game board, which is multi-dimensional), or **performance** matters (arrays are more efficient).
- **ArrayList:** the size is **unknown or changes** (file input, user input, a playlist), frequent **add/remove**, or you want **`contains`/`indexOf`** and the other conveniences.

## Quick self-test
1. How do you declare an empty list of ints? → **`ArrayList<Integer> list = new ArrayList<>();`**
2. Why not `ArrayList<int>`? → **Type parameters must be class (wrapper) types.**
3. List size vs array length? → **`list.size()` vs `arr.length`**
4. `[A, B]` then `add(1, "C")`? → **`[A, C, B]`**
5. What does `set` return? → **The old value at that index.**
6. What does `indexOf` return when not found? → **−1 (a sentinel value)**
7. How do you remove the value 83 from an `ArrayList<Integer>`? → **`list.remove(Integer.valueOf(83))`**
8. Why is `list.get(0) == list.get(1)` risky? → **It compares objects. Use `.equals()`.**
9. What happens if you remove inside a for-each loop? → **`ConcurrentModificationException`**
10. When should you prefer an array? → **Fixed, known size, or when performance matters.**
11. How does an ArrayList grow internally? → **Copies into a bigger (about double-size) array.**
