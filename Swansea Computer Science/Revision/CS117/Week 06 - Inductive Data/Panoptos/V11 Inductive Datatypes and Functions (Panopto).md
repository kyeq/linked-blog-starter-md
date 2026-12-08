---
module: CS117
week: 6
lecture: V11
title: "Inductive datatypes and functions: program syntax in BNF, lists, binary trees, inductively defined sequences, recursive functions (length, height, append, insertion sort)"
source: Pre-recorded video "Video - 11 - Inductive Datatypes and Functions" (~15 min). Transcribed locally with Whisper
tags: [CS117, CS117/week6, panopto, induction, recursion, lists, trees, bnf, revision]
---

# V11 · Inductive Datatypes and Functions (video notes)

> [!summary] In one minute
> **Programs** are inductively defined data:
> - `P ::= x := E | P; P | if B then P else P | while B do P`
> - `B` and `E` (Boolean and numerical expressions) are defined in the same way.
> - Any program can be **broken down** by these clauses.
>
> **Datatypes:**
> - **Lists:** `L ::= [] | n : L`. The **head** is the first element and the **tail** is the rest, e.g. `[1,2,3] = 1 : (2 : (3 : []))`.
> - **Binary trees:** `T ::= * | N(T, T)`.
>
> **Sequences** are functions on ℕ, so they can be defined inductively:
> - n! (`0! = 1`, `n! = n·(n−1)!`)
> - Fibonacci (`F₀ = 0`, `F₁ = 1`, `Fₙ = Fₙ₋₁ + Fₙ₋₂`)
> - harmonic numbers (`H₀ = 0`, `Hₙ = Hₙ₋₁ + 1/n`)
>
> **A function on an inductive type is defined by giving its value on the base cases, then its value on the other cases in terms of smaller data.** Examples: word and list **length**, tree **height**, list **append** `++`, and **insertion sort** (sort the tail, then **insert** the head).

**Lecture notes:** [[L11 Inductive Data and Functions]] · **Prev video:** [[V10 Inductive Definitions (Panopto)]] · **Next video:** [[V12 Induction Proofs (Panopto)]] · **Live lecture:** [[R12 Inductive Data and Functions (Panopto)]] · **Transcript:** [[transcripts/Video - 11 - Inductive Datatypes and Functions|Video 11 transcript]]

---

## 1. A simple programming language in BNF `[00:00]`
```
P ::= x := E                    assignment
    | P₁ ; P₂                   sequential composition (run P₁, then P₂)
    | if B then P₁ else P₂      conditional
    | while B do P              loop
B ::= true | false | B₁ ∨ B₂ | B₁ ∧ B₂ | E₁ = E₂ | …        Boolean expressions
E ::= n | E₁ + E₂ | E₁ − E₂ | …                               numerical expressions
```
There are three **syntax classes** (P, B, E), each defined inductively. x ranges over program variables.

**Example:** sum the first n positive integers:
```
i := 0; s := 0; while i < n do { i := i + 1; s := s + i }
```
- Its structure: `P₁ ; P₂`, where P₁ is `i := 0` (an assignment) and P₂ is `s := 0 ; while … do { … }`. That `while` body breaks down again.
- (Braces `{}` are added only to help parse the program.)

## 2. Lists `[04:05]`
```
L ::= [] | n : L          (n ranges over integers; ":" adds an element to the front)
```
- A non-empty list has a **head** (the first element) and a **tail** (the rest of the list).
- `[1, 2, 3] = 1 : (2 : (3 : []))`. It's built from `[]` by adding 3, then 2, then 1. Its head is 1 and its tail is `[2, 3]`.

## 3. Binary trees `[06:05]`
```
T ::= * | N(T₁, T₂)       (* is a leaf; N is an internal node with left and right subtrees)
```
For example, `N(N(*, *), N(*, N(*, *)))`. You can draw it as a tree growing downwards.

## 4. Inductively defined sequences `[07:00]`
A sequence a₀, a₁, a₂, … is a **function with domain ℕ**, so give its **first value(s)** and how to get each value from the previous ones:

| Sequence | Definition | Values |
|---|---|---|
| **Factorial** | `0! = 1`, `n! = n · (n − 1)!` | 3! = 3·2! = 3·2·1! = 3·2·1·0! = **6** |
| **Fibonacci** | `F₀ = 0`, `F₁ = 1`, `Fₙ = Fₙ₋₁ + Fₙ₋₂` | 0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, … |
| **Harmonic** | `H₀ = 0`, `Hₙ = Hₙ₋₁ + 1/n` | Hₙ = 1 + 1/2 + … + 1/n |

## 5. Functions on inductive data (recursion) `[09:30]`
**The recipe:** give the value for each **basis** case, then define each **inductive** case in terms of the value on the **smaller** parts.
```
length(ε)        = 0                 |  len([])    = 0
length(a w)      = 1 + length(w)     |  len(a : L) = 1 + len(L)

height(*)        = 0
height(N(T₁,T₂)) = 1 + max(height(T₁), height(T₂))

[]      ++ L = L                       -- append, defined by recursion on the FIRST list
(a : L₁) ++ L = a : (L₁ ++ L)
```

### Insertion sort `[13:00]`
"To sort a non-empty list, sort its **tail**, then **insert** the head in the right place":
```
sort([])      = []
sort(a : L)   = insert(a, sort(L))

insert(a, [])     = [a]
insert(a, b : L)  = a : b : L             if a < b
                  = b : insert(a, L)      otherwise
```
**Example:** `sort([3,1,2]) = insert(3, sort([1,2])) = insert(3, [1,2]) = 1 : insert(3, [2]) = 1 : 2 : insert(3, []) = [1,2,3]`

> [!tip] Inductive data ↔ recursive programs
> Each case of the data definition becomes one case of the function. Recursion is applied only to **smaller** parts, so the function always terminates.

## Quick self-test
1. Name the four kinds of program in the BNF. → **Assignment, sequencing, if-then-else, while.**
2. Write `[5, 7]` using `:` and `[]`. → **5 : (7 : [])**
3. What are the head and tail of `[4, 8, 9]`? → **4 and [8, 9].**
4. What is `height(N(*, N(*, *)))`? → **2**
5. What is F₇? → **13**
6. Compute `[1,2] ++ [3]` step by step. → **1 : ([2] ++ [3]) = 1 : 2 : ([] ++ [3]) = [1,2,3]**
7. In insertion sort, what is done with the head? → **It's inserted into the sorted tail.**
