---
module: CS107
week: 9
lecture: 27
title: Mergesort and Quicksort
sources: [Lecture 27 slides (Canvas)]
tags: [CS107, CS107/week9, algorithms, sorting, divide-and-conquer, revision]
---

# L27 · Mergesort and Quicksort

> [!summary] In one minute
> **Divide and conquer:** split a problem into smaller ones, solve them, and combine the answers. **Merge sort** splits the list in half (at the midpoint), sorts each half **recursively**, then **merges** the two sorted halves by repeatedly taking the smaller front item. It is **O(n log n)** in every case but needs **extra space (2n)**. **Quicksort** picks a **pivot**, **partitions** the list so smaller values go left and larger go right, puts the pivot in its final place, then quicksorts each side **in place**. It is **O(n log n)** on average but **O(n²)** in the worst case (bad pivots). Any sort that works by **comparing** items needs at least **n log n** comparisons, because there are **n!** possible orderings and each comparison halves them.

**Module:** [[CS107 Overview]] · **Prev:** [[L25-26 Searching & Sorting]] · **Next:** [[L28-29 Computer Networks & the Web]] · **Practice:** [[CS107 W09 Practice - Searching & Sorting]]

---

## 1. Divide and conquer
- The earlier sorts build the sorted list **one item at a time**.
- Splitting in half helped searching (binary search), so try it for sorting: **merge sort** and **quicksort**.

## 2. Merge sort
```
mergesort(myArray):
    IF (length(myArray) > 1)
        SET mid_pt TO length(myArray) // 2
        SET left, right TO split(myArray, mid_pt)
        SET left TO mergesort(left)
        SET right TO mergesort(right)
        SET myArray TO merge(left, right)
    RETURN myArray
```
- **split:** copy items 0 … mid_pt−1 into `left` and mid_pt … end into `right`. E.g. A C E D B with mid_pt 2 → left A C, right E D B.
- **merge** uses three loops:
  1. While both lists are non‑empty, move the **smaller front item** into `merged`.
  2. Append what's left of `left`.
  3. Append what's left of `right`.

> [!example] Merge sort 48, 35, 67, 23, 51, 56, 25, 18, 42
> **Split down:**
> ```
> [48 35 67 23 | 51 56 25 18 42]
> [48 35 | 67 23]      [51 56 | 25 18 42]
> [48][35] [67][23]    [51][56] [25 | 18 42]
>                                [18][42]
> ```
> **Merge up:**
> - [48]+[35] → 35 48 · [67]+[23] → 23 67 · [51]+[56] → 51 56 · [18]+[42] → 18 42
> - [25]+[18 42] → 18 25 42
> - [35 48]+[23 67] → **23 35 48 67** · [51 56]+[18 25 42] → **18 25 42 51 56**
> - Final merge → **18 23 25 35 42 48 51 56 67**

**Complexity**
- The list is **halved** each level, giving **log n** levels.
- Each level's merging touches all n items → O(n) per level.
- Total **O(n log n)** in best, average and worst cases.
- **Space:** needs extra arrays for the halves (**2n** space).

## 3. Improving on merge sort → Quicksort
- Merge sort splits naively at the midpoint and copies sub‑arrays into new memory.
- **Use pointers** (first, last) to the part being sorted, so we sort **in place** (no extra storage).
- **Split around a value** (the pivot) instead of a position, so each split also gets the data closer to sorted.

## 4. Quicksort
```
Quicksort(first, last):
    IF (first < last)
        Select splitPoint                 // e.g. the first value is the pivot
        Partition(splitPoint)             // returns the pivot's final position
        Quicksort(first, splitPoint - 1)
        Quicksort(splitPoint + 1, last)
```
**Partition**
```
SET pivot TO myArray[splitPoint]
SET left TO first + 1, SET right TO last
WHILE (left <= right)
    INCREMENT left UNTIL myArray[left] > pivot OR left > right
    DECREMENT right UNTIL myArray[right] < pivot OR left > right
    IF (left < right) SWAP myArray[left] AND myArray[right]
SET splitPoint TO right
SWAP myArray[first] AND myArray[splitPoint]
RETURN splitPoint
```
- Pivot choices: first, last, random or middle value.
- After partitioning: everything left of the pivot is **smaller**, everything right is **larger**, and the pivot is in its **final position**.

> [!example] Quicksort 48, 35, 67, 23, 51, 56, 25, 18, 42 (pivot = first value)
> 1. Pivot **48**: left stops at 67, right stops at 42 → swap. Then left at 51, right at 18 → swap. Then left at 56, right at 25 → swap. Pointers cross; swap pivot with position 5.
>    → `25 35 42 23 18 | 48 | 56 51 67`
> 2. Left part, pivot **25** → `23 18 | 25 | 42 35`
> 3. `23 18` pivot 23 → `18 23`. `42 35` pivot 42 → `35 42`.
> 4. Right part `56 51 67`, pivot **56** → `51 | 56 | 67`
> 5. Result: **18 23 25 35 42 48 51 56 67**

**Complexity**
- **Best/average:** the pivot splits the list roughly in half each time → **O(n log n)**, and it's **in place**, so better than merge sort for space.
- **Worst:** the pivot is always the smallest or largest (e.g. an already sorted list with the first value as pivot), so each partition removes only one item → **O(n²)**.

## 5. The n log n lower bound
- n items have **n!** possible orderings (3 items → 6 orderings).
- Each comparison eliminates about **half** of the remaining orderings (think of a binary decision tree).
- To reach a single ordering you need a tree of depth **log₂(n!)**, and log(n!) = log n + log(n−1) + … + log 1, which grows like **n log n**.
- So **no comparison‑based sort can beat O(n log n)** in the worst case.

## 6. Sorting summary
| Algorithm | Time | Exchanges | Space / notes |
|---|---|---|---|
| Selection | O(n²) | O(n) | In place |
| Bubble | O(n²) | max O(n²) | Much better on almost sorted data |
| Insertion | O(n²) | max O(n²) | Good for data as it is generated |
| **Merge** | **O(n log n)** always | O(n) | Needs **2n** space |
| **Quick** | **O(n log n)** best/average, **O(n²)** worst | varies | **No extra space** |

---

## ⚠️ Common mistakes
- Merge sort's work happens in the **merge**, quicksort's in the **partition**.
- Quicksort is **not** always O(n log n). Its worst case is O(n²).
- Merge sort is O(n log n) even in the worst case, but it isn't in place.
- After a partition, only the **pivot** is guaranteed in its final place. The two sides are not yet sorted.
- With odd lengths, `length // 2` rounds **down**, so the right half is the bigger one.

## 🔗 Related
- [[L25-26 Searching & Sorting]] for binary search (the same halving idea).
- [[L24 Errors, Complexity & Computability]] for O(n log n) and lower bounds.
- [[CS107 W09 Practice - Searching & Sorting]]

---

## 🃏 Flashcards
#flashcards/CS107/searching-sorting

Divide and conquer?::Split a problem into smaller sub‑problems, solve them, combine the results
Merge sort's three steps?::Split the list in half, recursively sort each half, merge the sorted halves
How does merge combine two sorted lists?::Repeatedly move the smaller front item, then append whatever remains
Merge sort complexity?::O(n log n) in all cases
Merge sort's drawback?::Needs extra space (2n)
Quicksort idea?::Choose a pivot, partition smaller values left and larger right, recurse on each side
What is true after a quicksort partition?::The pivot is in its final position; left side < pivot < right side
Quicksort best/average and worst complexity?::O(n log n) / O(n²)
When does quicksort hit its worst case?::When the pivot is always the smallest or largest (e.g. sorted input with first‑value pivot)
Quicksort's advantage over merge sort?::Sorts in place, no extra array
Lower bound for comparison sorts?::n log n (log₂ of n! orderings)
How many possible orderings do n items have?::n!

---

## ✍️ Self‑test
> [!question]- Q1. Merge the sorted lists [3, 9, 14] and [2, 10, 11, 20]. Show each step.
> Take 2, 3, 9, 10, 11, 14 (left is now empty), then append 20 → **2, 3, 9, 10, 11, 14, 20**.

> [!question]- Q2. Merge sort 6, 2, 9, 4, 1. Show the splits and merges.
> Split: [6 2 | 9 4 1] → [6][2] and [9 | 4 1] → [4][1].
> Merge: [2 6], [1 4], [1 4 9], then [2 6]+[1 4 9] → **1 2 4 6 9**.

> [!question]- Q3. Partition 30, 10, 50, 20, 40 using the first value as pivot.
> Pivot 30. left stops at 50, right stops at 20 → swap → 30 10 20 50 40. Next left stops at 50, right stops at 20 and the pointers have crossed. Swap the pivot with position 2 → **20 10 30 50 40**. 30 is in its final place.

> [!question]- Q4. Why is quicksort O(n²) on an already sorted list when the first value is the pivot?
> Every partition puts nothing on the left and everything else on the right, so each level removes only one item: n levels of up to n comparisons.

> [!question]- Q5. You must sort 10 GB of data with very little spare memory. Merge sort or quicksort?
> **Quicksort**, because it sorts in place. (Pick the pivot randomly to make the O(n²) worst case unlikely.)

> [!question]- Q6. You need a guaranteed worst‑case time. Merge sort or quicksort?
> **Merge sort**: O(n log n) in every case.

> [!question]- Q7. Why can't any comparison sort be faster than O(n log n)?
> There are n! orderings and each comparison only halves the possibilities, so you need at least log₂(n!) ≈ n log n comparisons.
