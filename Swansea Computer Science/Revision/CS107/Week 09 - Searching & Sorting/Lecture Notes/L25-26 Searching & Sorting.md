---
module: CS107
week: 9
lecture: 25-26
title: Searching and Sorting (1 & 2)
sources: [Lecture 25-26 slides (vault/Canvas), Worksheet 9 solutions (Canvas)]
tags: [CS107, CS107/week9, algorithms, searching, sorting, big-o, revision]
---

# L25-26 · Searching and Sorting

> [!summary] In one minute
> An **algorithm** is a set of **unambiguous** instructions that solves a problem in **finite time** with **finite data**. **Sequential search** checks each item in turn: **O(n)**. A **sentinel** (a copy of the target placed at the end) removes the bounds check from the loop. **Binary search** needs a **sorted** array: check the middle and throw away half each time, **O(log₂ n)**. **Selection sort** repeatedly **selects the smallest** unsorted item and swaps it into place: O(n²) comparisons but at most **n exchanges**. **Bubble sort** compares neighbouring pairs from the end and swaps them, so the smallest "bubbles" to the front: O(n²) comparisons and up to O(n²) exchanges, but it **stops early** if a pass makes no swaps. **Insertion sort** takes each next item and **inserts it into the sorted part**: O(n²), good for data arriving as a stream.

**Module:** [[CS107 Overview]] · **Prev:** [[L24 Errors, Complexity & Computability]] · **Next:** [[L27 Mergesort & Quicksort]] · **Practice:** [[CS107 W09 Practice - Searching & Sorting]]

---

## 1. Algorithms
- **Algorithm:** unambiguous instructions that solve a problem or sub‑problem in a **finite amount of time** using a **finite amount of data**.
- **Abstract step:** some details unspecified. **Concrete step:** every detail specified.
- **Top‑down design** focuses on the **tasks**. **Object‑oriented design** focuses on the **data**.
- **Pseudocode** describes an algorithm without a particular language's syntax.

## 2. Arrays
- A **homogeneous** collection where each item is accessed by its **index** (position).
- `myArray[0]` is the first item. The last index is **length − 1**.

## 3. Sequential (linear) search
```
SET position TO 0
SET found TO FALSE
WHILE (position < length(myArray) AND NOT found)
    IF (myArray[position] EQUALS searchItem)
        SET found TO TRUE
    ELSE
        SET position TO position + 1
RETURN found
```
- A loop with **two ending conditions**: found it, or ran out of items.
- Worst case checks all **n** items → **O(n)**.
- **Sentinel:** append the search item to the end, so it is always found. The loop then needs only `WHILE NOT found`. If `position == original length`, the item wasn't really there.
- Sorting the array lets you stop once you pass where the item would be, but the **worst case is still O(n)**.

## 4. Binary search (sorted arrays only)
```
SET lower TO 0
SET upper TO length(myArray) - 1
SET found TO FALSE
WHILE (upper >= lower AND NOT found)
    SET middle TO (upper + lower) // 2      // integer division (floor)
    IF (data[middle] EQUALS searchItem)
        SET found TO TRUE
    ELSE IF (data[middle] > searchItem)
        SET upper TO middle - 1
    ELSE
        SET lower TO middle + 1
RETURN found
```
> [!example] Search for 23 in `1, 23, 25, 32, 39, 40, 41, 50, 51, 51, 60` (Worksheet 9.3)
> | Step | lower | upper | middle | data[middle] | Action |
> |---|---|---|---|---|---|
> | 1 | 0 | 10 | 5 | 40 | 40 > 23 → upper = 4 |
> | 2 | 0 | 4 | 2 | 25 | 25 > 23 → upper = 1 |
> | 3 | 0 | 1 | 0 | 1 | 1 < 23 → lower = 1 |
> | 4 | 1 | 1 | 1 | 23 | **found** |

- Each step **halves** the search space. If n = 2ᵏ, you can halve it k = log₂ n times.
- Unsuccessful search: about log₂ n midpoints. Successful: between 1 and log₂ n.
- **O(log₂ n)**: for n = 1,000,000, only about 20 steps (sequential could need 1,000,000).

| n | 10 | 100 | 1,000 | 10,000 | 100,000 | 1,000,000 |
|---|---|---|---|---|---|---|
| log₂ n | 3.32 | 6.64 | 9.97 | 13.29 | 16.61 | 19.93 |

## 5. Sorting vocabulary
- **Sorting:** arranging items so there is an order on one or more fields.
- **Sort key:** the field(s) the order is based on (e.g. sort students by surname).
- **Stable sort:** doesn't reorder items that are already in order relative to each other (equal keys keep their original order).
- You need a way to **compare** items. Easy for numbers, but you must define it for things like students.

## 6. Selection sort
Find the **smallest** unsorted value and **swap** it into the current position, then move the position on.
```
SET currentIndex TO 0
WHILE (currentIndex < length(myArray))
    SET indexOfSmallest TO currentIndex
    SET index TO currentIndex + 1
    WHILE (index < length(myArray))
        IF (myArray[index] < myArray[indexOfSmallest])
            SET indexOfSmallest TO index
        SET index TO index + 1
    SWAP myArray[currentIndex] WITH myArray[indexOfSmallest]
    SET currentIndex TO currentIndex + 1
```
**Swap** uses a temporary variable: `temp = A; A = B; B = temp`.

> [!example] 64, 25, 12, 22, 11
> - Pass 1: smallest 11 → **11**, 25, 12, 22, 64
> - Pass 2: smallest 12 → 11, **12**, 25, 22, 64
> - Pass 3: smallest 22 → 11, 12, **22**, 25, 64
> - Pass 4: 25 already in place → 11, 12, 22, **25**, 64

- Comparisons: (n−1) + (n−2) + … + 1 → **O(n²)**. Exchanges: at most **n**.

## 7. Bubble sort
Starting from the **end**, compare each pair of neighbours and swap if they're out of order. The smallest value bubbles to the front. Repeat while a pass made a swap.
```
SET firstUnsorted TO 0
SET swapped TO TRUE
WHILE (swapped)
    SET swapped TO FALSE
    SET index TO length(myArray) - 1
    WHILE (index > firstUnsorted)
        IF (myArray[index] < myArray[index - 1])
            SWAP myArray[index] AND myArray[index - 1]
            SET swapped TO TRUE
        SET index TO index - 1
    SET firstUnsorted TO firstUnsorted + 1
```
> [!example] 29, 10, 14, 37, 13
> - Pass 1: 10, 29, 13, 14, 37
> - Pass 2: 10, 13, 29, 14, 37
> - Pass 3: 10, 13, 14, 29, 37
> - Pass 4: no swaps → stop

- Comparisons **O(n²)**, exchanges up to **O(n²)** (lots of local swaps make it slow).
- **Fast case:** nearly sorted data. If a pass makes no swaps it stops, so already sorted data takes one pass (O(n)).
- There's always one extra pass at the end with no swaps, because the loop only stops when `swapped` stays FALSE.

## 8. Insertion sort (L26)
**Rethinking sorting:** an empty list and a 1‑item list are sorted. A sorted list of length n can be made by **inserting** one item into a sorted list of length n−1.
```
SET currentIndex TO 1
WHILE currentIndex < length(myArray)
    SET value TO myArray[currentIndex]
    SET gapIndex TO currentIndex
    WHILE gapIndex > 0 AND myArray[gapIndex - 1] > value
        SET myArray[gapIndex] TO myArray[gapIndex - 1]   // shift up
        SET gapIndex TO gapIndex - 1
    SET myArray[gapIndex] TO value                       // drop into the gap
    SET currentIndex TO currentIndex + 1
```
- **Selection** sort searches the **unsorted** part for the next item. **Insertion** sort searches the **sorted** part for where the next item goes.
- Comparisons and shifts are both up to **O(n²)**, so no real improvement, but it works well when data **arrives as a stream** (insert each new item as it comes).

## 9. Comparison table
| Algorithm | Time | Exchanges | Notes |
|---|---|---|---|
| Sequential search | O(n) | – | Any array |
| Binary search | O(log n) | – | **Sorted** array only |
| Selection sort | O(n²) | **O(n)** max | Fewest swaps |
| Bubble sort | O(n²) | O(n²) max | Stops early on nearly sorted data |
| Insertion sort | O(n²) | O(n²) max | Good for streams of incoming data |

---

## ⚠️ Common mistakes
- Using binary search on **unsorted** data.
- `middle = (upper + lower) // 2` uses **integer division** (round down).
- After checking the middle, set `upper = middle − 1` or `lower = middle + 1`, not `middle`, or the loop can run forever.
- In this course, bubble sort runs **from the end towards the front**, so the **smallest** item settles first. Follow the given pseudocode in the exam.
- Count the **final pass with no swaps** in bubble sort traces.
- Selection sort makes **at most n swaps**, even though it does O(n²) comparisons.

## 🔗 Related
- [[L24 Errors, Complexity & Computability]] for Big‑O.
- [[L27 Mergesort & Quicksort]]
- [[CS107 W09 Practice - Searching & Sorting]]

---

## 🃏 Flashcards
#flashcards/CS107/searching-sorting

Algorithm definition?::Unambiguous instructions that solve a problem in finite time using finite data
Abstract vs concrete step?::Abstract has unspecified details; concrete has every detail specified
Last index of an array?::length − 1
Sequential search Big‑O?::O(n)
What is a sentinel in sequential search?::A copy of the search item appended to the end, so the loop only needs one condition
Binary search requirement?::The array must be sorted
Binary search Big‑O?::O(log₂ n)
How does binary search pick the next half?::If data[middle] > target, upper = middle − 1; else lower = middle + 1
Sort key?::The field(s) the ordering is based on
Stable sort?::Keeps equal items in their original relative order
Selection sort idea?::Repeatedly select the smallest unsorted item and swap it into place
Selection sort complexity and exchanges?::O(n²) comparisons, at most n exchanges
Bubble sort idea (course version)?::Compare neighbours from the end, swapping if out of order; smallest bubbles to the front; repeat while swaps happen
When is bubble sort fast?::On nearly sorted data (stops when a pass makes no swaps)
Insertion sort idea?::Take the next item and insert it into the correct place in the sorted part
When is insertion sort a good choice?::When data arrives as a stream
Selection vs insertion: where does each search?::Selection searches the unsorted part; insertion searches the sorted part

---

## ✍️ Self‑test
> [!question]- Q1. Why is binary search O(log n)?
> Each comparison halves the remaining search space, and you can only halve n about log₂ n times before one item is left.

> [!question]- Q2. Binary search for 41 in `1, 23, 25, 32, 39, 40, 41, 50, 51, 51, 60`. Give lower, upper and middle each step.
> (0,10,5) 40 < 41 → lower 6 · (6,10,8) 51 > 41 → upper 7 · (6,7,6) **41 found**. Three midpoints.

> [!question]- Q3. Selection sort 5, 3, 8, 1, 9, 2. Show the list after each pass.
> 1,3,8,5,9,2 → 1,2,8,5,9,3 → 1,2,3,5,9,8 → 1,2,3,5,9,8 → 1,2,3,5,8,9

> [!question]- Q4. Bubble sort (course version) 4, 1, 3, 2. Show each pass.
> Pass 1: 1, 4, 2, 3 · Pass 2: 1, 2, 4, 3 · Pass 3: 1, 2, 3, 4 · Pass 4: no swaps, stop.

> [!question]- Q5. Insertion sort 7, 4, 5, 1. Show the list after each insertion.
> 4, 7, 5, 1 → 4, 5, 7, 1 → 1, 4, 5, 7

> [!question]- Q6. Which simple sort would you choose to minimise the number of swaps, and why?
> **Selection sort**. It makes at most one swap per pass, so at most n swaps.

> [!question]- Q7. A list of 1,000,000 sorted names. Roughly how many comparisons does each search need in the worst case?
> Sequential: **1,000,000**. Binary: about **20** (log₂ 1,000,000 ≈ 19.9).
