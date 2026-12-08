---
module: CS107
week: 3
lecture: 7-8
title: Encoding & Storage; Logic Gates & Tables
sources: [Lecture 7 & 8 slides (Canvas)]
tags: [CS107, CS107/week3, compression, huffman, logic-gates, revision]
---

# L07–08 · Encoding & Storage; Logic Gates & Tables

> [!summary] In one minute
> **Compression** reduces storage and bandwidth. **Compression ratio = compressed size ÷ original size** (smaller is better). **Lossless** methods rebuild the data exactly; **lossy** ones throw some away. **Keyword encoding** swaps common words for symbols. **Run‑length encoding (RLE)** replaces runs with *flag + value + count*. **Huffman coding** gives frequent symbols shorter bit strings using a tree, which produces a **prefix code**. **Logic gates** do one operation on electrical signals: **NOT, AND, OR, XOR, NAND, NOR**. Each can be described by a **Boolean expression, a logic diagram or a truth table**. Gates are built from **transistors**: **series = AND, parallel = OR**.

**Module:** [[CS107 Overview]] · **Prev:** [[L06 Data Representation]] · **Next:** [[L09 Building Circuits]] · **Practice:** [[CS107 W03 Practice - Encoding, Gates & Circuits]]

---

# Part 1 · Encoding and storage (L07)

## 1. Why compress?
- An HD image (1920×1080 × 24 bits) is about **50 million bits, roughly 6 MB**.
- **Compression** cuts the space needed to store data or the bandwidth to send it.
- **Compression ratio = compressed ÷ original.** A ratio of 0.3 means the result is 30% of the original size.

| Lossless | Lossy |
|---|---|
| The exact original can be rebuilt | Some information is lost for good |
| Text, code, spreadsheets, PNG, ZIP | Photos (JPEG), audio (MP3), video |
| Use when every bit matters | Use when "close enough" is fine and size matters more |

> All compression works by **removing redundancy**.

## 2. Keyword encoding
Replace **frequently used words or patterns** with a single character, and keep a **mapping table**.
- "The shop sells fruit **and** bread **and** drinks…": replacing *and* with **&** takes 69 characters down to 61, a ratio of **61/69 ≈ 0.88**.
- The table also takes space, which reduces the real saving (often ignored in exercises).

## 3. Run‑length encoding (RLE)
Replace a run of repeated values with **flag + value + count**, e.g. `*A10`.
- The flag (such as `*`) marks where an encoding starts.
- **Only worth it for runs longer than 3**, because the encoding itself costs 3 characters.
- It's rare in natural text but **common in binary and image data**.

**Image example:** an 8×8 1‑bit picture (64 bits) encoded as lengths of **zero‑runs**: 3,0,5,2,3,4,1,6,0,6,1,4,3,2,5,0,3. That's 17 values, each fitting in **3 bits** (max 6 = 110), so **51 bits**, a saving of 13 bits.
- Gains are larger on bigger images. RLE is **lossless**.
- **No lossless algorithm compresses all data**, so algorithms are designed around particular kinds of redundancy.

## 4. Variable‑length codes and Huffman trees
- **Idea (Morse code):** common letters get short codes. E = `·`, X = `-··-`.
- Fixed‑length codes (8‑bit ASCII, 16‑bit UTF‑16) waste bits on common characters.
- Variable‑length codes need a **prefix code**: **no code is a prefix of another**, so decoding is unambiguous. (UK phone area codes work the same way: 020, 0113, 01792…)

### Huffman algorithm
1. Make a leaf for each symbol with its **frequency**.
2. **While more than one node is left:** join the **two lowest‑frequency** nodes under a new parent whose frequency is their **sum**.
3. Label **left = 0, right = 1**. Each symbol's code is its **path from the root**.

**Worked example:** `CABAEACABCDEAEEFCEFF` (20 chars)
| Char | A | B | C | D | E | F |
|---|---|---|---|---|---|---|
| Freq | 5 | 2 | 4 | 1 | 5 | 3 |
| Code | 00 | 1110 | 01 | 1111 | 10 | 110 |

Merges: B+D=3 → F+(B+D)=6 → A+C=9 → E+6=11 → root=20.
- **Encoded length:** 5·2 + 2·4 + 4·2 + 1·4 + 5·2 + 3·3 = **49 bits**
- Against 8‑bit ASCII (160 bits) the ratio is **49/160 ≈ 0.31**. Against UTF‑16 (320 bits) it's ≈ 0.15.
- **Decoding:** read left to right until the bits match a code, output that symbol, and carry on. `01 00 1110…` gives C A B…

### Is it worth it?
- Compressed data can come out **bigger** (e.g. RLE on runs of 1s in that image, or tiny files once the decoding table is added).
- Compressing and decompressing **costs computation**. It's worth it when storage or bandwidth cost more than the processing, which is usually the case.

---

# Part 2 · Logic gates and tables (L08)

## 5. Three ways to describe a gate
- **Boolean expression:** algebra notation (+ for OR, · for AND, ′ for NOT)
- **Logic diagram:** a symbol for each gate
- **Truth table:** every input combination with its output

> Notation varies: +, ·, ′ here; ∨, ∧, ¬ in CS117; or words, `!`, `~`. **Pick one and don't mix them.**

## 6. The six gates
| Gate | Expression | Output is 1 when… | Real‑world example |
|---|---|---|---|
| **NOT** | X = A′ | A is 0 | car‑park "VACANT" sign (bay not occupied) |
| **AND** | X = A·B | **both** inputs are 1 | microwave interlock (door shut **and** start pressed) |
| **OR** | X = A+B | **at least one** input is 1 | car interior light (either door open) |
| **XOR** | X = A⊕B | inputs **differ** | two‑way stair light switch |
| **NAND** | X = (A·B)′ | **not both** are 1 | level‑crossing warning (off only when both barriers are down) |
| **NOR** | X = (A+B)′ | **both** are 0 | lift "all clear" (no sensor blocked) |

### Truth tables
| A | B | AND | OR | XOR | NAND | NOR |
|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 1 | 1 | 1 | 0 |
| 1 | 0 | 0 | 1 | 1 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 |

## 7. Building gates
- **Voltage:** near supply (3.3 V or 5 V) = 1, near **ground** (0 V) = 0.
- **Why only two levels?** Interference, heat, age and manufacturing tolerance shift voltages. Two widely separated levels stay distinguishable, but ten levels would be misread. **Binary is an engineering choice for reliability.**
- **Transistor:** a semiconductor **switch** with no moving parts, acting as a wire or a resistor depending on its input. It has three terminals: **base, collector, emitter**. **Resistors** stop source and ground shorting and burning the transistor out.
- **Circuit diagrams:** source at the top (always 1), ground at the bottom (always 0). A dot where wires cross means joined, no dot means not joined.

| Construction | Gives | Why |
|---|---|---|
| One transistor between output and ground | **NOT** | high input → transistor conducts → output pulled **low** |
| Two switches/transistors **in series** | **AND** | only one path, and it needs **both** closed |
| Two switches/transistors **in parallel** | **OR** | two paths, and **either** will do |

## 8. Combinational circuits
Connect one gate's output to another's input. Example: **X = A·B + A·C**
| A | B | C | X |
|---|---|---|---|
| 0 | * | * | 0 |
| 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 1 |
| 1 | 1 | 1 | 1 |

---

## ⚠️ Common mistakes
- Thinking a **bigger** compression ratio is better. It's compressed ÷ original, so **smaller is better**.
- Using RLE on runs of 3 or fewer (it makes things longer).
- Huffman: merging the two **highest** frequencies instead of the **lowest**, or forgetting the parent's frequency is the **sum**.
- Producing a code where one symbol's code is a **prefix** of another's.
- Confusing **XOR** (1 when different) with **OR** (1 when at least one is 1). They differ on 1,1.
- Mixing notations (e.g. `A + ¬B · C′`).

## 🔗 Related
- [[L06 Data Representation]]: JPEG and MP3 (lossy)
- [[L09 Building Circuits]]: adders, multiplexers, latches
- CS117 [[L01 Propositional Logic I]]: the same logic with ∧ ∨ ¬

---

## 🃏 Flashcards
#flashcards/CS107/encoding-gates

Compression ratio formula?::Compressed size ÷ original size (smaller = better compression)
Lossless vs lossy?::Lossless rebuilds the original exactly. Lossy permanently discards some information
Keyword encoding?::Replace frequent words/patterns with single symbols, using a mapping table
What three parts make up a run‑length encoding?::Flag character, value to repeat, repeat count
Why only use RLE for runs longer than 3?::The encoding itself takes 3 characters, so shorter runs gain nothing
What property must a variable‑length code have?::Prefix property. No code is a prefix of another
Huffman algorithm in one line?::Repeatedly merge the two lowest‑frequency nodes into a subtree (frequency = sum) until one tree is left. Left = 0, right = 1
What do all compression schemes remove?::Redundancy
NAND output?::0 only when both inputs are 1, otherwise 1
NOR output?::1 only when both inputs are 0
XOR output?::1 when the inputs differ
Why do computers use only two voltage levels?::Two well‑separated levels stay distinguishable despite noise, heat and tolerances. It's a reliability choice
Transistors in series make which gate?::AND
Transistors in parallel make which gate?::OR
Three ways to describe a gate?::Boolean expression, logic diagram, truth table

---

## ✍️ Self‑test
> [!question]- Q1. Apply RLE (flag `*`) to `XXXXXXYYZZZZZZZZW`. What is the ratio?
> `*X6YY*Z8W` = 9 characters, against 17. The ratio is **9/17 ≈ 0.53**

> [!question]- Q2. Build a Huffman code for `AAAABBC` and give the encoded length.
> A=4, B=2, C=1. Merge C+B=3, then A+3=7. Codes **A=0, B=11, C=10** (or the mirror). Length 4·1 + 2·2 + 1·2 = **10 bits** (against 56 in 8‑bit ASCII)

> [!question]- Q3. With codes A=0, B=10, C=11, decode `0101100`.
> 0|10|11|0|0 → **ABCAA**

> [!question]- Q4. Is {A=0, B=01, C=11} a valid prefix code? Why?
> **No.** A's code `0` is a prefix of B's code `01`, so `01` is ambiguous.

> [!question]- Q5. Write the truth table for (A + B)′ · C.
> 1 only when A=0, B=0, C=1. That's 001 → 1, and every other row is 0.

> [!question]- Q6. Which gate fits "the alarm sounds unless both keys are turned"?
> **NAND**. The output is 0 only when both inputs are 1.

> [!question]- Q7. Why would you choose lossless compression for a spreadsheet?
> Every value has to be restored exactly. Losing even one digit corrupts the data.

> [!question]- Q8. Explain how two transistors make an AND gate.
> Put them **in series** between source and output. Current reaches the output only if **both** conduct (both bases high), so the output is 1 only when both inputs are 1.
