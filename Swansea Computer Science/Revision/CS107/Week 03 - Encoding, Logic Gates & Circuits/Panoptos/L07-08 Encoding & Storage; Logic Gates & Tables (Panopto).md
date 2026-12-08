---
module: CS107
week: 3
lecture: 7-8
title: Encoding & Storage; Logic Gates & Tables
source: Panopto recording "Lecture 7+8" (90 min, Megan), auto-captions
tags: [CS107, CS107/week3, panopto, compression, run-length-encoding, huffman, logic-gates, truth-tables, transistors, revision]
---

# L07–08 · Encoding & Storage; Logic Gates & Tables (Panopto notes)

> [!summary] In one minute
> **Part 1, compression:** data (especially audio and video) is huge, so we compress it. **Compression ratio = compressed size ÷ original size** (smaller is better and it *can* be > 1). **Lossless** keeps everything (medical, rockets). **Lossy** throws away what you won't notice (Netflix, games). Techniques: **keyword encoding** (swap common words for symbols), **run-length encoding** (flag + char + count, only for runs ≥ 3), **zero-run-length encoding** for bitmaps, and **Huffman coding** (variable-length **prefix codes**: frequent symbols get short codes). **Part 2, gates:** NOT, AND, OR, XOR, NAND, NOR, each with an everyday example, a truth table and notation. Gates are built from **transistors**: **series = AND**, **parallel = OR**, and a transistor pulling the output to ground = **NOT**.

**Lecture notes:** [[L07-08 Encoding & Storage; Logic Gates & Tables]] · **Prev:** [[L06 Data Representation (Panopto)]] · **Next:** [[L09 Building Circuits (Panopto)]] · **Transcript:** [[transcripts/Lecture 7 8|Lecture 7+8 transcript]]

---

## 0. Admin `[00:03]`
- **Personal tutors** have been assigned and will email you. They're your main point of contact.

## 1. Finishing L06: representing sound `[00:03]`
- Sound is **pressure changes**, captured as **analogue** or **digital**.
- Digital audio **samples** the wave at intervals. **More samples, more often = higher quality but bigger files** (phone vs car audio, radio vs CD; vinyl claims higher fidelity).
- File size depends on **channels (tracks) × samples per second × bytes per sample**, giving MB per minute. Formats (WAV, MP3, …) are different sampling and compression protocols. **MP3 is much smaller.**
- **Why it matters:** you must know your data's format to do the right operations. Example: **"salami-slicing" fraud**, where someone skimmed **fractions of a penny** lost to rounding in bank transactions into their own account (millions in total, and they were caught). Also: overflow bugs and garbled accents from the wrong text encoding.

## 2. Data compression `[06:10]`
- Goal: **reduce the space data takes** for **storage and transmission** (stream to match the bandwidth available).
- **Compression ratio = compressed length ÷ original length**, e.g. 61/69 ≈ **0.88**.
  > [!warning] The commonest mistake is dividing the **wrong way round**. Write both sizes down clearly. An "encoding" can sometimes make data **bigger** (ratio > 1).
- **Lossless:** the original can be **recovered exactly**. Needed for rockets, healthcare, anything precise.
- **Lossy:** some data is thrown away. Fine for video streaming, games, photos.

### 2a. Keyword encoding `[10:20]`
- Replace frequently repeated **words** with a single **symbol**.
- "This shop sells fruit **and** bread **and** drinks **and** clothes **and** vegetables" → replace "and" with a symbol: **69 → 61 characters, ratio 0.88**.
- You need a **mapping table** (the "cheat sheet") to decode, and it has to be sent too. Without it the data is meaningless (a cybersecurity angle later).

### 2b. Run-length encoding (RLE) `[14:21]`
- Replace a long run of the same character with **flag · character · count**, e.g. `*A5` for AAAAA.
- **Only for runs of ≥ 3**, because a run of 2 is already shorter than 3 encoded characters.
- Example: 22 characters → 13 encoded.
- **In-class exercise `[16:26]`:** decode an RLE string and compute its ratio. The answer was **10 ÷ 13 ≈ 0.77** (encoded ÷ decoded).

### 2c. Zero-run-length encoding (bitmaps) `[20:28]`
For a 1-bit 8×8 image (**64 bits**), treat the whole image as **one long bit string** (rows joined end to end):
1. Count the **zeros before each 1**. Each run is **ended by a 1** (black pixel), so the 1s are implied.
2. **Two 1s in a row** → a run of **0** zeros between them.
3. Find the **largest count** (here **6**) to choose a fixed code width: 6 needs **3 bits**.
4. Write every count in 3-bit binary: **17 counts × 3 bits = 51 bits** (saves 13 bits from 64, and much more on bigger images).
- **Lossless**: the receiver can rebuild the exact image **if it's told the chunk size** (3 bits), which is also sent.
- Applied to the wrong data (e.g. counting runs of 1s in a mostly white image) it can make the file **bigger**.

> [!question] Student question: "How do you know there are two black pixels together?"
> A **0** in the run list means "zero white pixels before the next black one", so two black pixels are adjacent. "0 0" means three in a row.

- **ZIP** files use similar ideas.

### 2d. Variable-length codes: Morse & Huffman `[30:51]`
- **Morse code:** **E = "·"** (most frequent letter in English); rare letters get long codes. *(The first radio Morse transmission was from **Cardiff**.)*
- Variable-length codes need a way to know **where one code ends**, which is solved by **prefix codes**: **no code is the prefix of another**.
- **Telephone area codes are prefix codes:** 020 London, 0191 Newcastle, **01792 Swansea**, 01790 Spilsby, 01793 Swindon. There's no "0179" on its own, so nothing is ambiguous.

**Building a Huffman tree `[34:53]`**
1. Count the **frequency** of each character. Each one is a **leaf**.
2. Repeatedly **merge the two lowest-frequency** nodes into a new node whose frequency is their **sum**.
   - On a tie, the **"heavier" node (the one already containing more characters) goes on the right**.
3. Repeat until one tree remains.
4. Label every **left branch 0** and every **right branch 1**.
5. Each character's code is the **path from the root**.
- Frequent characters end up near the top (short codes, e.g. A = 00, C = 01). Rare ones end up deep (e.g. B = 1110).
- **Decoding:** read bits one by one, ruling out characters until only one code matches. Prefix-freeness guarantees there's no ambiguity.
- In the example, 8-bit characters dropped to **under 5 bits per character on average**.

> [!question] "Wouldn't a balanced tree be more efficient?"
> No. A balanced tree gives every character the same length. The point is **short codes for frequent symbols**, while staying prefix-free.

**Choosing a technique:** consider the data (how repetitive), **compute time** to compress/decompress, **transmission cost**, and **lossy vs lossless**. *"There's never enough storage or bandwidth, so compression is mostly worthwhile."*

---

## 3. Logic gates `[51:16]`
- A **gate** is the smallest circuit component: it performs **one logical operation** on input signals. Combine gates to make **circuits**.
- Three ways to describe a gate: a **Boolean expression**, a **logic diagram** (symbol) and a **truth table**.
- Try them in **Logicly** or truth-table tools (works on a laptop, not on mobile).

| Gate | Expression | Output is 1 when… | Lecturer's example |
|---|---|---|---|
| **NOT** | X = A' | input is **0** (inverts; one input only) | **Car park light:** sensor 1 (car present) → light off; sensor 0 → "space free" light on |
| **AND** | X = A·B | **both** inputs are 1 | **Microwave:** runs only if door closed AND start pressed |
| **OR** | X = A+B | **at least one** is 1 | **Car interior light:** driver OR passenger door open (both open is still on) |
| **XOR** | X = A⊕B | inputs **differ** | **Two-way stair light switches:** flipping either switch toggles the light |
| **NAND** | X = (A·B)' | NOT both are 1 | **Level crossing:** warning light stays on until **both** barriers are down |
| **NOR** | X = (A+B)' | **both** are 0 | **Lift:** moves only when **neither** door sensor is blocked |

- The **bubble** on a symbol means **negation** (NOT, NAND, NOR).
- Implication and equivalence aren't basic gates.

### Notation equivalents `[71:35]`
| Operation | Boolean | Propositional logic (CS117) | Words | Code |
|---|---|---|---|---|
| NOT | A' or Ā | ¬A | negation | `!a` |
| AND | A·B | A ∧ B | conjunction | `a && b` |
| OR | A+B | A ∨ B | disjunction | `a \|\| b` |

> [!tip] In coursework and exams, **pick one notation and stick to it**. Don't mix `+` with `∨`.

## 4. From gates to circuits: transistors `[73:39]`
- **High (1) ≈ +5 V or 3.3 V, low (0) = 0 V (ground)**. Real voltages **fluctuate** (age, heat, possibly cosmic radiation), so **thresholds** decide high or low. **Only two levels** keeps the thresholds far apart and reliable. Multi-level systems were tried but broke.
- Components: **wires** (lines), **resistors** (zigzag, which stop the source shorting straight to ground and "blowing up"), and **transistors** (circles, made of semiconductor). *South Wales, including the Swansea campus, is big in semiconductor manufacturing, and tours are available.*
- A transistor (NPN) has three terminals: **Base, Collector, Emitter**. A high signal at the base makes it **conduct**, connecting the source to ground and **pulling the output low**.

| Gate | Construction | Why |
|---|---|---|
| **AND** | two switches/transistors **in series** | there's a path only if **both** are closed |
| **OR** | two switches/transistors **in parallel** | **either** one completes the path |
| **NOT** | one transistor between output and ground | input high → output pulled to ground (0); input low → output stays high (1) |

- The same components, arranged differently, make different gates.
- Larger circuits = combined gates, described by **bigger Boolean expressions and truth tables** (e.g. a 3-input circuit with two gates in parallel feeding a third). The **Turing Tumble** marble computer models this.

## Quick self-test
1. What's the compression ratio formula? → **compressed ÷ original**
2. When is RLE worth using? → **Runs of 3 or more**
3. In zero-RLE, what does a count of 0 mean? → **Two black pixels are adjacent.**
4. What's a prefix code? → **No code is the start of another**, e.g. UK area codes.
5. Which nodes do you merge first in Huffman? → **The two lowest frequencies.** Left = 0, right = 1.
6. Which gate is the microwave door + start button? → **AND**. The two-way stair light? → **XOR**
7. How do you build AND vs OR from switches? → **Series vs parallel**
8. Why binary voltages? → **Fluctuations, so wide thresholds make it reliable.**
