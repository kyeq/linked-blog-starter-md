---
module: CS107
week: 10
lecture: 30
title: Exam Prep & Revision
sources: [Lecture 30 slides (Canvas)]
tags: [CS107, CS107/week10, exam-prep, revision]
---

# L30 · Exam Prep & Revision

> [!summary] In one minute
> The lecture recaps the whole module in 12 parts and explains the exam. **Half the paper is multiple choice** (on a **separate answer sheet**, one correct answer each). **Half is longer written answers** in the booklet. Use **CS‑150 past papers** on Canvas. Expect to **perform operations** (convert numbers, binary arithmetic, simplify logic, truth tables) and **show knowledge** (true/false, match the term).

**Module:** [[CS107 Overview]] · **Prev:** [[L28-29 Computer Networks & the Web]] · **Exam Prep:** [[CS107 Exam Prep]] · **Cheat sheet:** [[CS107 Cheat Sheet]]

---

## 1. The module in 12 parts
| Part | Topic | Revise in |
|---|---|---|
| 0 | Big picture, abstraction, history (**not examined**) | [[L01-02 The Big Picture]] |
| 1 | Number systems, bases 2/8/10/16, conversion, binary arithmetic, carrying/borrowing, two's complement | [[L03 Number Systems]], [[L04-05 Binary Arithmetic & Two's Complement]] |
| 2 | Analog vs digital, sampling, fixed‑length numbers, floating point, compression (keyword, run‑length, Huffman) | [[L06 Data Representation]], [[L07-08 Encoding & Storage; Logic Gates & Tables]] |
| 3 | Boolean logic, gates, truth tables, transistors, Boolean laws, adders, multiplexers, S‑R latches | [[L07-08 Encoding & Storage; Logic Gates & Tables]], [[L09 Building Circuits]] |
| 4 | Von Neumann, fetch‑decode‑execute, primary vs secondary memory, RAM/ROM, storage, parallel computing | [[L10-11 Von Neumann Architecture; Memory & Processing]] |
| 5 | Machine and assembly language, addressing modes, opcodes, load/store, branching, registers (PC, IR, accumulator) | [[L12 Introduction to Low Level Languages]], [[L13-14 Assembly Language; Little Man Computer]] |
| 6 | OS, processes, memory, CPU scheduling, partition selection, file systems, paths | [[L15 Operating Systems]], [[L16-17 CPU Scheduling; Files, Directories & Systems]] |
| 7 | Unix, shells, flags, files and directories, bash scripting, permissions, process control | [[L19-20 Introduction to Shell; Working with Files]], [[L21 Scripting, Permissions, Wildcards & Process Control]] |
| 8 | Compilation vs interpretation, portability, paradigms, OO design | [[L22-23 High Level Languages; Limits of Hardware]] |
| 9 | Error detection/correction, representation limits, software limits, Big‑O, P/NP, Turing completeness | [[L22-23 High Level Languages; Limits of Hardware]], [[L24 Errors, Complexity & Computability]] |
| 10 | Searching (sequential, binary), sorting (selection, insertion, bubble, merge, quick) | [[L25-26 Searching & Sorting]], [[L27 Mergesort & Quicksort]] |
| 11 | Networks, topologies, TCP/IP, addressing, the Web, HTML/CSS, static vs dynamic | [[L28-29 Computer Networks & the Web]] |

## 2. Exam format
- **Half MCQ**, answered on a **separate sheet**. Each has **only one** correct answer.
- **Half longer answers** in the booklet: describe something, apply knowledge, sketch a diagram.
- **Past papers:** on Canvas under **CS‑150** (the old module code). Answer without notes first, then check.
- Make up your own questions from each topic.

## 3. Exam technique (from the lecture)
- Nerves are normal.
- **Read the whole paper first.**
- Start with the questions you're confident about.
- **Answer every question**, even if unsure (especially MCQs).
- If you think a question is wrong, tell the invigilator.
- Use spare space or ask for paper for working out, and **cross out** anything you don't want marked.

---

## ✍️ The lecture's quick quizzes (with answers)
> [!question]- Part 1. True/false: multiplying a binary number by two shifts it one place to the right. And where do negative numbers go in two's complement?
> **False**, it shifts **left**. In two's complement the negative bit patterns (leading 1) come **after the positive ones** (0000…0111, then 1000…1111).

> [!question]- Part 2. True/false: compression always reduces data size. Which encoding replaces frequent strings with a single character?
> **False** (e.g. run‑length encoding of data with no runs can make it bigger). **Keyword encoding**.

> [!question]- Part 3. True/false: two switches in a row make an AND gate. Which circuit routes data using control signals?
> **True** (current only flows if both are closed). A **multiplexer**.

> [!question]- Part 4. True/false: the Von Neumann bottleneck means mixing data and instructions limits the memory available. What carries data between components?
> **False**. The bottleneck is the limited **throughput** of the single path between CPU and memory, shared by data and instructions. The **bus**.

> [!question]- Part 5. True/false: the accumulator stores the most recently decoded instruction. Which Pep/9 mnemonic is a conditional branch: LDBA, STBA, DECI, BRGT?
> **False**, that's the **instruction register (IR)**. **BRGT** (branch if greater than).

> [!question]- Part 6. True/false: both fixed and dynamic partitioning waste memory. Which scheduling gives the lowest average turnaround?
> **True** (internal fragmentation in fixed, external in dynamic). **Shortest job next**.

> [!question]- Part 7. True/false: it is possible to execute `myscript.sh`. Which might give more information on `cmd`: `man cmd`, `cmd --help`, `help cmd`, `cmd -h`?
> **True** (`bash myscript.sh`, or `chmod +x` then `./myscript.sh`). **All four** might, depending on the command (`help` is for built‑ins).

> [!question]- Part 8. True/false: you cannot examine the source code of a program distributed after compilation. Which languages define solutions rather than how they're reached?
> **True**: you get machine code, not the original source. **Declarative** (also called applicative) languages.

> [!question]- Part 9. True/false: an n‑dimensional parity check can handle up to n/2 errors. Which is the worst class: O(n), O(log n), O(n log n), O(n²)?
> **True** as taught (it can correct up to n/2). **O(n²)**.

> [!question]- Part 10. True/false: quicksort works best when the pivot is the largest value. Which sorts make better use of memory: insertion, selection, bubble or merge?
> **False**, that's the **worst** case (O(n²)). **Insertion, selection and bubble** sort in place. Merge sort needs extra space.

> [!question]- Part 11. True/false: network protocols are associated with specific port numbers. Which should be dealt with in HTML: placement of elements, hyperlinking, colours and sizes?
> **True** (HTTP 80, HTTPS 443, SMTP 25…). **Placement of elements and hyperlinking**. Colours and sizes belong in **CSS**.
