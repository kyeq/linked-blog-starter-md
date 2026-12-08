---
module: CS107
week: 10
lecture: 30
title: Module Review & Exam Preparation
source: Panopto recording "Lecture 30" (52 min, Troy), auto-captions
tags: [CS107, CS107/week10, panopto, revision, exam, module-review]
---

# L30 · Module Review & Exam Preparation (Panopto notes)

> [!summary] In one minute
> The **whole module in 30 minutes**, with exam-style **true/false and multiple-choice** questions for every topic, then the **exam format** and tips. The exam is **in January**: **half MCQ** (on a **Scantron sheet**, each question with **exactly one** correct answer) and **half longer answers** (written in the booklet). Past papers on Canvas are from **CS150**: this module is a **rebadged CS150**, so they're fully relevant (they have no MCQs). **Best revision method:** **answer without notes, then check against them**. Getting it wrong and correcting yourself is how you learn.

**Prev:** [[L28-29 Computer Networks & the Web (Panopto)]] · **Transcript:** [[transcripts/Lecture 30|Lecture 30 transcript]]

> [!tip] Use this note as a checklist
> Each topic below links to the full Panopto notes. If you can't answer the quiz questions from memory, revisit that note.

---

## Module map + quiz questions
*(The quiz isn't the real exam, but it uses the right question types and topics. "Animal husbandry" was the running joke distractor. It's never correct.)*

### 0. The big picture `[00:00]` → [[L01-02 The Big Picture (Panopto)]]
- What is a computer? **Abstraction** (Peter Denning: *the* key idea of computer science). Origins of computation and the history of modern computers. *(This part is not examined.)*
- **T/F: "Abstraction is about precision."** Ambiguous. It's about being **as precise as needed and no more** (hiding unnecessary detail).
- **Which practices heavily influenced computing?** **Calculation** and **data processing** (communication came later).

### 1. Number systems `[03:00]` → [[L03 Number Systems (Panopto)]] · [[L04-05 Binary Arithmetic & Two's Complement (Panopto)]]
- Bases **2, 8, 10, 16**, conversions (including octal ↔ hex directly), binary arithmetic (carry and borrow), **two's complement**.
- **T/F: "×2 in binary = shift one place right."** → **FALSE.** **Shift LEFT** (like appending a 0 in decimal).
- **In two's complement, where do the negative numbers go?** → **After the positive numbers** (the top half of the bit patterns).

### 2. Data representation `[06:02]` → [[L06 Data Representation (Panopto)]] · [[L07-08 Encoding & Storage; Logic Gates & Tables (Panopto)]]
- Analogue world → digital via **discretisation and sampling**. **Fixed-length** numbers. **IEEE floating point (you're expected to know and *do* this)**. Text (**Unicode**: emoji are text too), audio, images.
- **Compression:** **lossy vs lossless**. **Keyword encoding, run-length encoding, Huffman encoding.**
- **T/F: "Compression always reduces size."** → **FALSE.** An unsuitable technique can **increase** the size.
- **Replaces frequent strings with a single character?** → **Keyword encoding.** (Huffman is a type of variable-length bit-string encoding.)

### 3. Logic gates & circuits `[10:07]` → [[L07-08 Encoding & Storage; Logic Gates & Tables (Panopto)]] · [[L09 Building Circuits (Panopto)]]
- Boolean expressions, **truth tables**, gates built from **transistors**, **Boolean algebra laws**, combining gates into circuits: **adders, multiplexers, SR latches**.
- **T/F: "Two switches in series make an AND gate."** → **TRUE.** Both must be closed. (In **parallel** they make **OR**.)
- **Uses control signals to choose which data input to route?** → **Multiplexer**

### 4. Architecture `[13:30]` → [[L10-11 Von Neumann Architecture; Memory & Processing (Panopto)]]
- **Von Neumann:** **fetch–decode–execute**, memory separate from control, the **stored-program concept** (data and instructions in the same memory).
- **Memory hierarchy:** closer to the CPU means **faster but more expensive**. **RAM** = random access, **volatile**. **ROM** = read-only, **non-volatile** (e.g. start-up instructions). Secondary storage is bigger and slower.
- **Parallelism** at the **bit, instruction, data or task** level.
- **T/F: "The von Neumann bottleneck = mixing data and instructions limits available memory."** → **FALSE.** Mixing them makes memory *more* flexible. The bottleneck is the **shared path** between CPU and memory.
- **The communication system that moves data around a computer?** → **Bus** 🚌

### 5. Low-level programming `[17:30]` → [[L12 Introduction to Low Level Languages (Panopto)]] · [[L13-14 Assembly Language; Little Man Computer (Panopto)]]
- **LMC** (visual) and **Pep/9 (the one you need for the exam)**. Machine language (binary) → **assembly** (mnemonics) via an **assembler**. Both are processor-specific.
- **Addressing modes** (immediate = the number itself, direct = a memory location). **Opcodes**: load/store, arithmetic, logic, testing, **branching**.
- **Registers:** **PC, IR, accumulator** (know these). **Pseudo-ops** don't translate to machine code.
- **T/F: "The accumulator stores the most recently decoded instruction."** → **FALSE.** That's the **instruction register**. The accumulator holds values before and after operations.
- **Which Pep/9 mnemonic is conditional branching: `LDBA`, `STBA`, `DECI`, `BRGT`?** → **`BRGT`** (branch if > 0). LDBA = load byte, STBA = store byte, DECI = decimal input.

### 6. Operating systems `[21:00]` → [[L15 Operating Systems (Panopto)]] · [[L16-17 CPU Scheduling; Files, Directories & Systems (Panopto)]]
- Managing **resources, processes, memory**. **CPU scheduling** algorithms, **process states and transitions**, **partition selection**, files, directories, directory trees, **absolute and relative paths**.
- **T/F: "Both fixed and dynamic partitioning waste memory."** → **TRUE.** Fixed wastes space **inside** partitions (internal fragmentation). Dynamic leaves **gaps between** partitions (external fragmentation). *("On the trickier side.")*
- **Lowest average turnaround time?** → **Shortest Job Next** (but long jobs can wait indefinitely).

### 7. Command line `[24:26]` → [[L19-20 Introduction to Shell; Working with Files (Panopto)]] · [[L21 Shell Scripting (Panopto)]]
- The shell, commands with **flags and arguments**, file and directory commands (`touch`, `cd`, `mkdir`…), **scripts**, **Unix permissions**, process management.
- **T/F: given `-rw-r--r-- tca staff … myscript.sh`, can user tca execute it?** → **FALSE.** The **user** triad (first `rwx`) has **no `x`**, so permission is denied.
- **What gives help for `cmd`?** → **`man cmd`, `cmd --help`, `cmd -h`** (shell-dependent). **Not `help cmd`.**

### 8. High-level languages `[28:31]` → [[L22-23 High Level Languages; Limits of Hardware (Panopto)]]
- HLLs (Java, Python, C, C++) need **compiling or interpreting**. **Portability:** ship source (the user compiles it) vs ship a compiled executable (easy to run, but the source is hidden).
- **Paradigms.** **OO terms to know:** classes, objects, methods, attributes, interfaces, responsibilities. **Declarative = functional + logic.**
- **T/F: "You cannot examine the source of a program distributed post-compilation."** → **Mostly TRUE.** **Decompilation** can be attempted with varying success.
- **Which languages define *what* the solution is rather than *how*?** → **Declarative**

### 9. Limits of computing `[31:30]` → [[L22-23 High Level Languages; Limits of Hardware (Panopto)]] · [[L24 Errors, Complexity & Computability (Panopto)]]
- **Communication errors:** detection and correction (parity, check digits, 2D parity). **Representation limits** (discrete vs continuous). Software bugs. **Big-O**. **Computability** and **Turing completeness**. **P and NP**.
- **Complexity is a property of a *solution*. Computability is a property of a *problem*.**
- **T/F: "An n-dimensional parity check catches at most n/2 errors."** → **TRUE** (per the lecture: 2D → 1, 4D → 2).
- **Highest (worst) complexity: O(n), O(log n), O(n log n), O(n²)?** → **O(n²)**

### 10. Searching & sorting `[34:37]` → [[L25-26 Searching & Sorting (Panopto)]] · [[L27 Recursion & Quicksort (Panopto)]]
- What an algorithm is, **pseudocode**. **Searching:** sequential, binary. **Sorting:** selection, insertion, **merge sort, quicksort**. **Divide and conquer** (better named "divide and recombine").
- **T/F: "Quicksort works best when the pivot is the largest value."** → **FALSE.** Best when the pivot is the **median** (you choose an *index*, so you can't guarantee it).
- **Better use of memory space?** → Lecture answer: **selection sort and bubble sort** (in place, one temp cell per swap). Merge sort needs extra arrays.
  > [!note] Insertion sort as written in L26 also works **in place** (it shifts within the array). If an exam question asks this, think about which version is meant. **Merge sort** is the clear "uses extra space" one.

### 11. Networks & the web `[37:00]` → [[L28-29 Computer Networks & the Web (Panopto)]]
- Network components and **topologies**, **packet switching**, the **OSI model** (conceptual layers) vs **TCP/IP** (the real protocol stack). A **protocol** = a set of rules that can be implemented in different ways.
- **Addressing**, and **NAT** to cope with the limited IPv4 space.
- **Web:** hypertext. **HTML = content and structure**, **CSS = appearance** (colour, size, placement), **dynamic content:** **client-side** (JavaScript, runs after the page arrives) vs **server-side** (PHP, JSP, runs before sending; databases are usually server-side).
- **T/F: "Network protocols are associated with specific port numbers."** → **TRUE.** Ports ≈ identifiers for protocols, opened in a firewall.
- **What belongs in HTML: placement, hyperlinks, colours/sizes?** → **Hyperlinks.** (Placement is mostly CSS. Colours and sizes are CSS.)

---

## Exam format `[41:00]`
| Part | Details |
|---|---|
| **Multiple choice (≈ half)** | answer on a separate **Scantron (bubble) sheet**. **Exactly one correct answer each** |
| **Longer answers (≈ half)** | write in the **question booklet** (space provided) |
- **MCQ question types:**
  - **Perform an operation:** convert a number, do some arithmetic, manipulate an expression, work a truth table.
  - **Show knowledge:** which statement is correct, match a term ↔ definition.
- **Long-answer question types:** **describe**, **apply** knowledge, **sketch a diagram**, **"here's a situation, discuss it"**.
- **Past papers:** the last **3 years** on Canvas, from **CS150**. They have no MCQs, but the long-answer questions are very relevant.
- There's a **blank working-out page** at the end (some MCQs need it). Ask for more paper if needed. **One line through** anything you don't want marked.
- **Suspected error in a question:** follow the instructions on the front cover and tell an invigilator *afterwards*. If it's confirmed, the question may be discounted. **No clarifications during the exam** (students are spread across rooms).
- **Special provisions** (extra time, coloured paper, a quieter room): contact **Disability & Wellbeing** **now**.

## Revision advice `[43:00]`
1. **Answer without notes, then check with notes.** It's evidence-based: making mistakes and correcting them is how you learn. Doing a past paper with notes open **wastes the paper**.
2. **Write your own exam questions** from each slide deck, **swap them with a friend**, then discuss.
3. First year doesn't count towards your classification, so **experiment** with different revision methods per module.

## Exam-day tips `[45:00]`
- Nerves are normal, so **don't worry about being worried**.
- **Read the whole paper first.** **Start with questions you're confident about** for an early win.
- **Answer every question.** In MCQs, eliminate to 1-in-2 or 1-in-3, then guess. In long answers, **show working and reasoning**: **partial marks are given**.

*(Monday's final session: a fun quiz for exam prep.)*

## Quick self-test (one per topic)
1. Shift which way to ×2 in binary? → **Left**
2. Does compression always shrink data? → **No.**
3. Two switches in series = ? → **AND**
4. Which register holds the decoded instruction? → **IR**
5. Fixed vs dynamic partitioning waste? → **Internal vs external fragmentation (both waste memory).**
6. `-rw-r--r--`: can the owner run it? → **No (no x).**
7. Declarative languages specify…? → **What, not how.**
8. Complexity vs computability? → **A property of a solution vs a property of a problem.**
9. Best quicksort pivot? → **The median**
10. HTML vs CSS? → **Structure and links vs appearance and layout**
