---
module: CS107
week: 9
lecture: 27
title: "Divide and conquer: merge sort, quicksort (Hoare), complexity, the n log n lower bound for comparison sorts, choosing a sort"
source: Panopto recording "Lecture 27" (49 min). Transcribed locally with Whisper (the Panopto captions were garbled)
tags: [CS107, CS107/week9, panopto, algorithms, sorting, mergesort, quicksort, divide-and-conquer, complexity, revision]
---

# L27 · Mergesort & Quicksort (Panopto notes)

> [!summary] In one minute
> **Divide and conquer** ("divide and *recombine*" is a better name): split a problem into smaller pieces until each is **trivial**, then **recombine** in a way that keeps the property you want. **Merge sort:** split at the **midpoint** repeatedly down to **singletons** (already sorted), then **merge** sorted pairs by repeatedly taking the **smaller head** of the two lists, then appending the leftovers. It's **O(n log n) always**: log n levels of splitting × O(n) merging per level. But it needs **extra memory** (new sub-arrays). **Quicksort** (Tony Hoare, c. 1960, Elliott Brothers, published in *CACM*): choose a **pivot** and **partition in place** (left and right **pointers** move inwards and **swap** out-of-place elements. When they **cross**, swap the pivot into its final slot). Then recurse on each side. **No merge step is needed.** It's **O(n log n) on average and at best, in place**, but **O(n²) in the worst case** (the pivot is always the min or max, e.g. already-sorted or reverse-sorted input with a first-element pivot). **Lower bound:** any **comparison** sort needs **≥ log₂(n!) ≈ n log n** comparisons. **Choosing:** quicksort is the usual best. Use merge sort if the worst case is likely. Use insertion or bubble sort for **nearly sorted or streaming** data. **Bucket sort** is great in practice (e.g. sorting exam scripts by student number).

**Lecture notes:** [[L27 Mergesort & Quicksort]] · **Prev:** [[L25-26 Searching & Sorting (Panopto)]] · **Next:** [[L28-29 Computer Networks & the Web (Panopto)]] · **Transcript:** [[transcripts/Lecture 27|Lecture 27 transcript]]

---

## 1. Divide and conquer `[00:00]`
- First attempts at algorithms tend to be **iterative**: step through the data one item at a time. **Binary search** showed that a less obvious approach can be far faster.
- **Divide and conquer:** **split** the problem into smaller chunks, **keep splitting** until each chunk is trivial, then **recombine**. **The recombining step must preserve the property you want** (here: sortedness), or the work is wasted.
- It's naturally **recursive**. Recursion comes in later modules. This lecture describes it in terms of repeated splitting and while loops.

## 2. Merge sort `[02:02]`
### Idea
```
mergeSort(A):
    if length(A) ≤ 1: return A          // a singleton is already sorted
    (left, right) ← split(A)            // at the midpoint (integer division)
    return merge(mergeSort(left), mergeSort(right))
```
- **split** just cuts the array in two at `mid = length div 2` (put the middle item on either side, **consistently**). It returns **two new arrays**.
- **merge does the real work:**
```
merge(left, right):
    merged ← []
    while left and right are both non-empty:
        if left[0] ≤ right[0]: move left[0] to the end of merged
        else:                  move right[0] to the end of merged
    append whatever remains of left     // already sorted
    append whatever remains of right
    return merged
```

### Example (merging two sorted halves)
`[18, 25, 42]` and `[23, 35, 48]`:
- 18 vs 23 → take **18**
- 25 vs 23 → take **23**
- 25 vs 35 → take **25**
- 42 vs 35 → take **35**
- 42 vs 48 → take **42**
- right has leftovers → append **48**

→ `[18, 23, 25, 35, 42, 48]`

> [!question] "Why split everything down only to move things again when merging?" `[12:19]`
> Because each sub-list is **already sorted**, the smallest remaining element is **always at the head of one of the two lists**. You compare just **two heads per step**, and never hunt through a long list for the minimum (which is what made the simple sorts O(n²)).

### Complexity `[18:21]`
- **Splitting:** halving n items takes **log₂ n levels**.
- **Merging:** at each level, every element is handled once: **O(n)** (≈2n, but constants don't matter).
- Total: **O(n log n)** in the best, average **and** worst case. That beats every sort from the previous lecture.
- **Possible improvements:** split smarter than "the middle" if you know the data's distribution. **Its drawback: extra memory.** It creates many new sub-arrays, unlike **in-place** sorts that only swap within the array.

## 3. Quicksort `[22:28]`
**Aim:** keep n log n time **and** sort **in place**. Use **pointers (indices)** instead of new sub-arrays, and move the hard work **from merging into splitting**.

### History `[24:29]`
- Devised by **Tony Hoare** (C. A. R. Hoare) around **1959–60** while at **Elliott Brothers** (a UK computer maker that supplied software with its machines). He'd just met **ALGOL 60**, which supported **recursion**. Hoare later did major work on **program correctness**. (Fun fact: he's the lecturer's "PhD grandfather".)
- Published in ***Communications of the ACM***, whose regular algorithms column was *the* place to share new algorithms.

### Idea `[23:30]`
1. **Choose a pivot** (first, last, middle, or random element).
2. **Partition:** move everything **< pivot to its left** and everything **> pivot to its right**. The pivot is now in its **final position**.
3. **Recurse** on the left part and the right part. Stop when `first ≥ last` (the pointers cross, so a chunk has ≤ 1 element).
4. **No merge**: it's all done in place.
```
quickSort(A, first, last):
    if first < last:
        split ← partition(A, first, last)
        quickSort(A, first, split − 1)
        quickSort(A, split + 1, last)
```

### Partition (pivot = first element) `[36:37]`
```
partition(A, first, last):
    pivot ← A[first]
    left ← first + 1;  right ← last
    while left ≤ right:
        while left ≤ right and A[left] ≤ pivot:  left  ← left + 1    // skip items already on the correct side
        while left ≤ right and A[right] > pivot: right ← right − 1
        if left < right: swap A[left], A[right]                      // both stopped on wrong-side items
    swap A[first], A[right]          // put the pivot in its final slot
    return right
```

### Worked partition *(a clean example. The lecture's slide walkthrough was hard to follow)*
`[48, 35, 67, 23, 18, 56, 25]`, pivot **48**
1. `left` skips 35 and stops at **67**. `right` stops at **25** → swap → `[48, 35, 25, 23, 18, 56, 67]`
2. `left` skips 23 and 18, and stops at **56**. `right` skips 56 and stops at **18** → the pointers have **crossed**
3. Swap the pivot with `A[right]` → `[18, 35, 25, 23, **48**, 56, 67]`

48 is now in its final place, with everything smaller to its left and everything larger to its right. Recurse on `[18, 35, 25, 23]` and `[56, 67]`.

### Complexity `[38:42]`
| Case | When | Time |
|---|---|---|
| **Best / average** | the pivot splits the list roughly **in half** | **O(n log n)** |
| **Worst** | the pivot is **always the smallest or largest** element (e.g. **sorted or reverse-sorted input with a first-element pivot**), so each pass removes only one item | **O(n²)** |
- **Memory:** **in place**, needing about one extra slot for swapping. That's its advantage over merge sort.
- **Mitigation:** a **middle or random pivot** makes the worst case unlikely.

## 4. The lower bound for comparison sorting `[40:42]`
- n items have **n! orderings** (3 items → 6 orderings, only 1 of them sorted).
- Each **comparison** has 2 outcomes (in order, or swap), so it can at best **halve** the remaining possible orderings. This is a **decision tree**.
- To single out the correct ordering, the tree must be **log₂(n!)** levels deep, and **log₂(n!) ≈ n log n**.
- **∴ No comparison-based sort can beat O(n log n) in general.** Merge sort and quicksort (on average) are **optimal**.

## 5. Choosing a sorting algorithm `[43:30]`
| Algorithm | Best | Average | Worst | In place? | Good for |
|---|---|---|---|---|---|
| Bubble | O(n) | O(n²) | O(n²) | ✅ | **nearly sorted** data |
| Insertion | O(n) | O(n²) | O(n²) | ✅ | **nearly sorted or streaming** data (slot each new item in) |
| **Merge** | O(n log n) | O(n log n) | **O(n log n)** | ❌ (extra memory) | when quicksort's worst case is **likely** |
| **Quick** | O(n log n) | **O(n log n)** | O(n²) | ✅ | **the usual best all-rounder** |
- **Bucket sort** (not covered in detail) is very effective in practice: first **distribute items into buckets** by some criterion, sort each small bucket, then concatenate. *E.g. 200 exam scripts: bucket by the first digits of the student number (261…, 262…), then sort each pile.*
- **Tip:** implement these yourself with **print statements at each stage**, and watch online animations.

## Quick self-test
1. What are the steps of divide and conquer? → **Split into smaller sub-problems until trivial, solve them, then recombine.**
2. Where does merge sort do most of its work? → **In merge (taking the smaller head each time).**
3. Merge `[2, 9]` and `[3, 4, 10]`. → **[2, 3, 4, 9, 10]**
4. Merge sort's complexity and why? → **O(n log n): log n levels × O(n) merging per level.**
5. What is merge sort's main drawback? → **Extra memory: it isn't in place.**
6. What does one partition step guarantee? → **The pivot is in its final position, with smaller items left and larger ones right.**
7. Quicksort's worst case: when and how bad? → **The pivot is always the min or max (e.g. sorted input with a first-element pivot): O(n²).**
8. Why does quicksort need no merge step? → **It sorts in place relative to the pivots.**
9. What is the lower bound for comparison sorting, and why? → **Ω(n log n): you need log₂(n!) comparisons to identify one of n! orderings.**
10. Which sort for data arriving one item at a time into a sorted list? → **Insertion sort.**
11. Who invented quicksort? → **Tony Hoare (c. 1960, Elliott Brothers. Published in CACM).**
