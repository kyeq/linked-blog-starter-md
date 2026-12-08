---
module: CS128
week: 5
lecture: 9
title: Arrays: declaring, indexing, iterating, enhanced for, common patterns
source: Panopto recording "CS-128 Lecture 9 - Arrays" (50 min, Jay Paul Morgan), auto-captions
tags: [CS128, CS128/week5, panopto, java, arrays, for-each, iteration, revision]
---

# L09 · Arrays (Panopto notes)

> [!summary] In one minute
> One variable per value (`studentGrade1`, `studentGrade2`, …) **doesn't scale**: every new value means editing every calculation, which invites bugs (the lecturer forgot to add grade 6 to the sum in his own example!). An **array** is **one variable holding a fixed number of values of one type**, like a car park with numbered spaces. `int[] scores = new int[5];` or `int[] scores = {83, 95, 76, 88, 91};`. **Indexes start at 0**, so the last index is **`length − 1`**. Read and write with `scores[i]`. Use **`scores.length`** (no brackets) so the code works for any size. **The standard pattern is to loop with `for (int i = 0; i < scores.length; i++)`** and accumulate (sum, max, count). The **enhanced for / for-each** loop `for (int score : scores)` is cleaner when you **only read** values. **To write back, you need the index**, so use the normal `for`. **Arrays can't change size** (ArrayLists, next lecture, can).

**Prev:** [[L08 Building Loops, Testing & Coverage (Panopto)]] · **Next:** [[L10 ArrayLists (Panopto)]] · **Transcript:** [[transcripts/CS-128 Lecture 9 - Arrays|Lecture 9 transcript]]

*Lecturer this week: Jay Paul Morgan.*

---

## 1. The problem with lots of variables `[00:00]`
```java
int studentGrade1 = 83;
int studentGrade2 = 95;
// ... up to studentGrade5
int sum = studentGrade1 + studentGrade2 + /* ... */ studentGrade5;
double average = sum / 5.0;
```
Add a sixth student and you must: add a variable, **edit the sum**, **change 5.0 to 6.0**… In the lecture he forgot to add `studentGrade6` to the sum. **This approach doesn't scale and invites errors.**

## 2. The car park analogy `[04:08]`
| Car park | Array |
|---|---|
| Numbered spaces **0…5** (6 spaces) | **Index** 0…length−1 |
| Space number = **steps from the entrance** | Index = **offset from the start** |
| **Cars only** (no bikes or trucks) | **One element type** only |
| **Can't add or remove spaces** after it's built | **Fixed size** after creation |
"The first police car is at index 3" = the **4th** element.

## 3. Creating arrays `[08:14]`
```java
int[] scores = new int[5];     // type int[], 5 empty spaces (ints start at 0)
scores[0] = 83;                // write to index 0 (the FIRST element)
scores[1] = 95;
// ...
scores[4] = 91;                // the last index is 4, not 5

int[] scores = {83, 95, 76, 88, 91};   // array initialiser: Java counts the elements (5)
```
- `int[]` = "**array of ints**". The name is **plural** (`scores`) because it holds many values.
- `new int[5]` reserves memory for **5 ints**.
- **Read:** `System.out.println(scores[0]);` → 83. **Change:** `scores[1] = 85;`.
- **Type safety:** `scores[0] = "hello";` is a **compile error** (an int is required).

## 4. Pattern: loop through the array `[17:20]`
**Sum and average:**
```java
int sum = 0;
for (int i = 0; i < scores.length; i++) {   // .length is a property, not a method: no ()
    sum += scores[i];
}
double average = (double) sum / scores.length;
```
Trace: sum 0 → 83 → 168 → 244 → 321 → … Add another score to the initialiser and **nothing else needs to change**.

**Highest score:**
```java
int highestScore = 0;                       // or scores[0], then start the loop at i = 1
for (int i = 0; i < scores.length; i++) {
    if (scores[i] > highestScore) {
        highestScore = scores[i];
    }
}
```
Compare this with the variable version, which needs one `if` per variable, by hand.

**Smallest** (start from the first element, then loop from index 1):
```java
int smallest = grades[0];
for (int i = 1; i < grades.length; i++) {
    if (grades[i] < smallest) {
        smallest = grades[i];
    }
}
```
**Count occurrences:**
```java
int lookingFor = 70;
int occurrences = 0;
for (int i = 0; i < scores.length; i++) {
    if (scores[i] == lookingFor) {
        occurrences++;
    }
}
```
**The general pattern:** loop through the elements one at a time, doing a **branch** or **arithmetic** on each, and **accumulate** a result. **Learn these patterns and reuse them.**

## 5. Enhanced for (for-each) `[34:50]`
```java
String[] cardNames = {"Hearts", "Diamonds", "Clubs", "Spades"};

for (String cardName : cardNames) {   // "for each cardName in cardNames"
    System.out.println(cardName);
}
```
- Java handles the index and the length for you. The loop variable is the **element type** (`String`) and is **singular**.
- **`String[] args`** in `main` is an **array of Strings**. Now you know what it means!
- IntelliJ suggests "**Replace with enhanced 'for'**" when it's possible. Write the normal loop and let it convert.

> [!warning] For-each can't write back
> ```java
> for (int score : scores) {
>     int doubled = score * 2;   // there's no index, so where would it go?
> }
> // Use the indexed loop to modify elements:
> for (int i = 0; i < scores.length; i++) {
>     scores[i] = scores[i] * 2;
> }
> ```
> **Only reading → for-each. Writing, or needing the position → the indexed `for`.**

*(Next: **ArrayLists**, for when you don't know in advance how many values there'll be.)*

## Quick self-test
1. What's the index of the last element in an array of length n? → **n − 1**
2. Two ways to create an int array holding 3, 5, 7? → **`new int[3]` and assign each element, or `{3, 5, 7}`**
3. How do you get the number of elements? → **`arr.length` (no brackets)**
4. Why use `scores.length` instead of `5`? → **The code keeps working when the array size changes.**
5. Can an array change size? → **No, it's fixed when it's created.**
6. What's wrong with `scores[0] = "A";` for an `int[]`? → **Type mismatch, so it's a compile error.**
7. When can't you use for-each? → **When writing back to the array or needing the index.**
8. What type is `args` in `main`? → **`String[]`, an array of Strings.**
9. What's a safe starting value for a running max? → **The first element (then loop from index 1), or the lowest possible value.**
