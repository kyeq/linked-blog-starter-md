---
module: CS107
week: 9
type: practice
sources: [Worksheet 9 – Searching and Sorting (+ solutions)]
tags: [CS107, CS107/week9, practice]
---

# W09 Practice · Searching and Sorting

Based on **Worksheet 9**. Write out the list after **every pass** (each iteration of the outer loop). Use the pseudocode from the lectures exactly.
Notes: [[L25-26 Searching & Sorting]] · [[L27 Mergesort & Quicksort]]

## 9.1 Bubble sort
List: **29, 84, 25, 6, 58, 82, 47, 72, 45, 70**. The algorithm passes from the end of the list towards the front.

> [!question]- Show the list after every pass.
> | Pass | List |
> |---|---|
> | 1 | **6**, 29, 84, 25, 45, 58, 82, 47, 72, 70 |
> | 2 | 6, **25**, 29, 84, 45, 47, 58, 82, 70, 72 |
> | 3 | 6, 25, **29**, 45, 84, 47, 58, 70, 82, 72 |
> | 4 | 6, 25, 29, **45**, 47, 84, 58, 70, 72, 82 |
> | 5 | 6, 25, 29, 45, **47**, 58, 84, 70, 72, 82 |
> | 6 | 6, 25, 29, 45, 47, **58**, 70, 84, 72, 82 |
> | 7 | 6, 25, 29, 45, 47, 58, **70**, 72, 84, 82 |
> | 8 | 6, 25, 29, 45, 47, 58, 70, **72**, 82, 84 |
> | 9 | 6, 25, 29, 45, 47, 58, 70, 72, 82, 84 |

> [!question]- Why is there a 9th pass when the list is sorted after pass 8?
> A swap happened in pass 8, so `swapped` is TRUE and the `WHILE (swapped)` loop runs once more. Pass 9 makes no swaps, so it stops.

## 9.2 Insertion sort
List: **48, 35, 67, 23, 51, 56, 25, 18, 42**.

> [!question]- Show the list after every pass.
> | Pass | Inserted | List |
> |---|---|---|
> | 1 | 48 | 48, 35, 67, 23, 51, 56, 25, 18, 42 |
> | 2 | 35 | 35, 48, 67, 23, 51, 56, 25, 18, 42 |
> | 3 | 67 | 35, 48, 67, 23, 51, 56, 25, 18, 42 |
> | 4 | 23 | 23, 35, 48, 67, 51, 56, 25, 18, 42 |
> | 5 | 51 | 23, 35, 48, 51, 67, 56, 25, 18, 42 |
> | 6 | 56 | 23, 35, 48, 51, 56, 67, 25, 18, 42 |
> | 7 | 25 | 23, 25, 35, 48, 51, 56, 67, 18, 42 |
> | 8 | 18 | 18, 23, 25, 35, 48, 51, 56, 67, 42 |
> | 9 | 42 | 18, 23, 25, 35, 42, 48, 51, 56, 67 |

## 9.3 Binary search
List: **1, 23, 25, 32, 39, 40, 41, 50, 51, 51, 60**. Search for **23**.

> [!question]- Give lower, upper and the midpoint at each step. How many comparisons?
> | Step | lower | upper | mid | value |
> |---|---|---|---|---|
> | 1 | 0 | 10 | 5 | 40 (too big) |
> | 2 | 0 | 4 | 2 | 25 (too big) |
> | 3 | 0 | 1 | 0 | 1 (too small) |
> | 4 | 1 | 1 | 1 | **23 found** |
> **4** midpoint checks.

## 9.4 Comparisons and exchanges
List: **38, 62, 3, 38, 43, 75, 52, 95, 38, 12**.

> [!question]- How many comparisons and exchanges do insertion sort and bubble sort make?
> | | Comparisons | Exchanges |
> |---|---|---|
> | Insertion sort | **27** | **19** |
> | Bubble sort | **42** | **19** |
> Both make the same number of exchanges: each swap fixes exactly one out‑of‑order pair, and the list has 19 such pairs (inversions).

## Extra practice (L27)
> [!question]- E1. Merge sort 48, 35, 67, 23, 51, 56, 25, 18, 42. Show every merge.
> 35 48 · 23 67 · 51 56 · 18 42 · 18 25 42 · 23 35 48 67 · 18 25 42 51 56 · **18 23 25 35 42 48 51 56 67**

> [!question]- E2. Quicksort the same list with the first value as pivot. What does the list look like after the first partition?
> **25 35 42 23 18 | 48 | 56 51 67**. 48 is in its final place.

> [!question]- E3. Selection sort 29, 84, 25, 6, 58. Show each pass and count the swaps.
> 6, 84, 25, 29, 58 → 6, 25, 84, 29, 58 → 6, 25, 29, 84, 58 → 6, 25, 29, 58, 84. **4 swaps**.

> [!question]- E4. Can you find a list where bubble sort makes fewer comparisons than insertion sort (the worksheet challenge)?
> With these versions, no. On an already sorted list both make n−1 comparisons, and in every other case bubble sort makes at least as many. (Try it in the challenge program to check.)

## Challenge
> [!question]- Implement bubble sort and insertion sort with counters for comparisons and exchanges.
> Add `comparisons += 1` just before each `IF (data[i] < data[i-1])` and `exchanges += 1` inside the swap. Run them on the 9.4 list and check you get 27/19 and 42/19.
