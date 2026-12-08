---
module: CS107
week: 9
lecture: 25-26
title: Searching & Sorting (sequential/binary search; selection, bubble & insertion sort)
source: Panopto recording "Lecture 25 & 26" (64 min, Troy), auto-captions
tags: [CS107, CS107/week9, panopto, algorithms, searching, sorting, big-o, revision]
---

# L25–26 · Searching & Sorting (Panopto notes)

> [!summary] In one minute
> **Algorithm** (from **al-Khwarizmi**) = a sequence of steps that solves a problem. We work on **homogeneous, indexed arrays** (0-based, length = last index + 1). **Searching:** **sequential search** checks every element, **O(n)**. Stopping early on **sorted** data or using a **sentinel** simplifies it but is **still O(n) in the worst case**. **Binary search** needs **sorted** data and **halves** the search space each step, **O(log n)**. **Sorting (all O(n²)):** **selection sort** (find the smallest, **swap** it to the front), **bubble sort** (swap **adjacent pairs** so values "bubble" into place), **insertion sort** (grow a **sorted sub-array** by inserting each item into its **gap**; great for **nearly sorted** data and for keeping arrays sorted). A **swap needs a temp variable**. Sorting by a "neutral" key (student number, name) can carry **hidden bias**.

**Prev:** [[L24 Errors, Complexity & Computability (Panopto)]] · **Next:** [[L27 Recursion & Quicksort (Panopto)]] · **Transcript:** [[transcripts/Lecture 25 26|Lecture 25+26 transcript]]

---

## 1. Algorithms & arrays `[00:00]`
- **"Algorithm"** comes from **Muhammad ibn Musa al-Khwarizmi**, a Persian mathematician writing in Arabic (born in modern Uzbekistan). *(The lecture guessed the "1200s". He actually lived c. **780–850 CE**.)* "Algorism" appeared in English textbooks in the 1500s–1600s alongside geometry and arithmetic.
- Classic approach: **represent the data → define manipulations (= algorithm steps) → implement** in a language. In reality: start quick and dirty, then improve.
- **Top-down** (tasks first) vs **bottom-up / object-oriented** (data first).
- **Array:** a **homogeneous** collection (same type), **ordered**, accessed by **index**. With 0-based indexing, **length = largest index + 1**.
- Operations: **CRUD** (Create, Read, Update, Delete), plus **search**, **sort**, reshape (1D → 2D), **map** (apply a function to every element, e.g. square → square numbers).
- Algorithms are given in **pseudocode**: program-like, but free of any specific language's syntax.

## 2. Sequential (linear) search `[08:18]`
Check each element in turn. **Two stopping conditions:** found it, or reached the end.
```
position ← 0; found ← false
while position < length AND NOT found
    if data[position] = item then found ← true
    else position ← position + 1
return found
```
- Variants return the **value** or **index**, with **−1** for "not found".
- **Worst case** (item absent, e.g. searching for 8) checks **all n** → **O(n)**, linear.
- The bounds check stops you reading memory past the array (or getting **index out of bounds**).

### Improvements (but still O(n)) `[14:26]`
| Idea | How | Effect |
|---|---|---|
| **Sorted data: stop early** | stop once `data[pos] > item` (e.g. reach 9 when looking for 8) | better **average** case. **Worst case still O(n)** (item bigger than everything) |
| **Sentinel** | **append the search item** to the end, so it's always found → **only one loop condition** | simpler loop. Found at index = length means it wasn't really there. **Still O(n)** |

## 3. Binary search `[18:32]`
**Requires a sorted array.** Look at the **middle**: if it's the item, done. Otherwise **discard half** and repeat.
```
lower ← 0; upper ← length − 1; found ← false
while upper ≥ lower AND NOT found
    middle ← (lower + upper) DIV 2        // integer division (floor)
    if data[middle] = item then found ← true
    else if item < data[middle] then upper ← middle − 1   // search left half
    else lower ← middle + 1                              // search right half
return found
```
- Two pointers (**lower, upper**) close in. If they **cross**, the item isn't there.
- `±1` because the middle has **already been checked**.
- The arithmetic is on **indices, not values**. Values can be anything **sortable** (strings, objects with a sort key).
- Example: 16 items → at most **4** midpoint checks (2⁴ = 16).
- **Complexity:** how many times can n be halved? If n = 2ᵏ then k = **log₂ n**. Unsuccessful search: ~log₂n checks. Successful: 1 to log₂n. → **O(log n)**, which grows **far more slowly** than O(n).
- Quick estimate of log_b n: keep dividing n by b until ≤ 1 and count the steps.

> [!question] The catch
> Binary search needs **sorted** data. If sorting costs O(n²), then *sort + binary search* is **worse** than a plain O(n) sequential search for a one-off search. Sorting pays off when you **search many times**.

## 4. Sorting basics `[28:54]`
- Sort by a **sort key / criterion** (one or more fields, e.g. degree programme, then student number).
- **Stable sort:** **equal keys keep their original relative order**. *(The lecture muddled this with binary search. Binary search doesn't sort anything.)*
- Numbers have a natural order. Other data needs a defined comparison.

> [!warning] Sorting isn't neutral `[31:04]`
> - **Swansea student numbers** start with the **application year**, then are issued **sequentially**. A low number means an early applicant, who is statistically more likely to have Swansea as first choice, more organised, and less likely to come via clearing. **Marking in student-number order** could bias marking.
> - Sorting by **name** clusters e.g. Arabic names transliterated as "Al-…" near the start.
> - Always ask **where data came from and how it was allocated**: "arbitrary" IDs can carry information (this is how big-data inference works).

## 5. Selection sort `[33:11]`
**Repeatedly select the smallest remaining item and put it next in line.**
- Naive version: move it into a **second array**, which **doubles the memory**.
- **In-place version:** **swap** the smallest with the item at the current index.

**Names example:** `Sue Cora Beth Ann June`
1. Smallest = Ann → swap with Sue → `Ann Cora Beth Sue June`
2. Beth ↔ Cora → `Ann Beth Cora Sue June`
3. Cora is already in place
4. June ↔ Sue → `Ann Beth Cora June Sue` ✔

*(It's like sorting a hand of playing cards: lowest to the left, then the next lowest…)*

```
for current ← 0 to length − 2
    smallest ← index of minimum in data[current..end]
    swap(data[current], data[smallest])
```
**Swap needs one temporary variable** `[37:20]`:
```
temp ← a;  a ← b;  b ← temp
```
- **Complexity:** the outer loop runs n−1 times. The inner loop scans the remaining 1…n−1 items → ~n²/2 comparisons → **O(n²)** (quadratic). At most **n−1 swaps**.

## 6. Bubble sort `[41:22]`
**Compare adjacent pairs and swap them if they're out of order.** The extreme value "bubbles" into its final place, and the sorted region grows each pass.
```
firstUnsorted ← 0; swapped ← true
while firstUnsorted < length − 1 AND swapped
    swapped ← false
    for index ← length − 1 down to firstUnsorted + 1
        if data[index] < data[index − 1]
            swap(data[index], data[index − 1]); swapped ← true
    firstUnsorted ← firstUnsorted + 1
```
- In the lecture's version the **smallest bubbles down to the front** each pass (scanning from the end).
- **Complexity:** nested loops → **O(n²)** comparisons, with **lots of local swaps** (it can be very slow).
- **The `swapped` flag:** if a whole pass makes **no swaps**, the list is sorted, so **stop early**. On **already or nearly sorted** data this makes bubble sort fast (best case **O(n)**).
- **Cocktail (shaker) sort:** alternate the bubbling direction (forwards, then backwards).

> [!note] Clarification
> The lecture said bubble sort does "fewer data movements". In general **selection sort does fewer swaps** (≤ n−1), while bubble sort can do O(n²) swaps. Both make **O(n²) comparisons**.

## 7. Insertion sort (L26) `[49:44]`
**Key insight:** an **empty list is sorted** (it can't be shown to be *un*sorted), and so is a list of **one** item. A sorted list of n items = a sorted list of n−1 items + one item **inserted in the right place**. This **divides the problem** into smaller ones (more on Friday).
- Treat **index 0 as a sorted sub-array**. For each next item: **save it**, **shift larger sorted items right by one** to open a **gap**, then **insert** it there.
```
for current ← 1 to length − 1
    value ← data[current]
    gap ← current
    while gap > 0 AND data[gap − 1] > value
        data[gap] ← data[gap − 1]     // shift right
        gap ← gap − 1
    data[gap] ← value
```
- Trace (start `48 35 67 …`): 35 < 48 → `35 48`. 67 stays. Each later value (51, 56, 25, 18, 42…) walks **left** to its gap while the bigger ones shift right.
- **Complexity:** up to n−1 inserts, each shifting up to the size of the sorted part → **O(n²)** worst case.
- **Strengths:** excellent on **nearly sorted** data (few shifts, ~O(n)), and ideal for **adding new items to an already sorted array**, which keeps binary search usable.

## 8. Comparison
| Algorithm | Needs sorted? | Worst case | Notes |
|---|---|---|---|
| Sequential search | no | **O(n)** | early stop / sentinel only help the average case or simplicity |
| Binary search | **yes** | **O(log n)** | halves the range each step |
| Selection sort | – | **O(n²)** | ≤ n−1 swaps, always ~n²/2 comparisons |
| Bubble sort | – | **O(n²)** | many swaps. Early exit if no swaps |
| Insertion sort | – | **O(n²)** | fast on nearly sorted data, good for maintaining sorted order |
*(Friday: recursive sorting, especially **quicksort**, O(n log n) on average.)*

## Quick self-test
1. Worst case of sequential search, and why? → **O(n): the item may be absent, so every element is checked.**
2. Does a sentinel change the Big-O? → **No: it removes the bounds check, but it's still O(n).**
3. What does binary search require? → **A sorted array.**
4. Binary search on 1024 items: maximum checks? → **log₂1024 = 10** (+1 at most)
5. Why `upper ← middle − 1` rather than `middle`? → **The middle was already checked.**
6. How many extra memory cells does a swap need? → **One (temp).**
7. Selection sort in one sentence? → **Find the smallest unsorted item and swap it into the next position.**
8. Bubble sort in one sentence? → **Repeatedly swap adjacent out-of-order pairs.**
9. When does bubble sort finish early? → **When a pass makes no swaps.**
10. Insertion sort's best use? → **Nearly sorted data, or inserting into a sorted list.**
11. Define a stable sort. → **Equal keys keep their original order.**
12. Why can sorting by student number bias marking? → **The number encodes application timing, which correlates with applicant characteristics.**
