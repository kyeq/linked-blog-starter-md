---
module: CS107
week: 4
lecture: 12
title: Introduction to Low Level Languages
sources: [Lecture 12 slides (Canvas)]
tags: [CS107, CS107/week4, machine-code, pep9, addressing-modes, revision]
---

# L12 · Introduction to Low Level Languages

> [!summary] In one minute
> **Machine language** is binary‑coded instructions built into a particular CPU. Each one does a single very low‑level task, and every processor family has its own set. **Pep/9** is a **virtual computer** (Stanley Warford) with **40 instructions**, a **16‑bit** word, **64 KB byte‑addressable memory** and registers **PC, IR, A (accumulator)**. An instruction is an **instruction specifier (1 byte)** plus an optional **operand specifier (2 bytes)**. The specifier holds **opcode + register (r) + addressing mode (aaa)**. **Immediate (i, 000)** means the operand **is** the value. **Direct (d, 001)** means the operand is the **address** of the value. I/O is **memory‑mapped**: input at **FC15**, output at **FC16**.

**Module:** [[CS107 Overview]] · **Prev:** [[L10-11 Von Neumann Architecture; Memory & Processing]] · **Next:** [[L13-14 Assembly Language; Little Man Computer]] · **Practice:** [[CS107 W04 Practice - Architectures]]

---

## 1. Machine language
- **Definition:** binary‑coded instructions built into the hardware of a particular computer and used directly by it.
- **Why did people use it?** Early on they **had no choice**: there were no assemblers or compilers yet.
- **Characteristics:**
  - Each **processor type** has its own instruction set.
  - The CPU's digital logic recognises the binary patterns.
  - Each instruction does **one very low‑level task**.
- **Abstraction:** low‑level languages expose the hardware, while high‑level ones hide it.

## 2. Pep/9 virtual computer
- A **virtual computer** is a hypothetical machine that keeps the important features of a real one for teaching.
- **Pep/9:** **40 machine instructions**, a **16‑bit** processor and **64 KB** of memory with **one‑byte locations**.
- **Registers:**
  - **PC (program counter):** address of the next instruction
  - **IR (instruction register):** copy of the current instruction
  - **A (accumulator):** holds data and results
  - (also an index register X and status bits NZVC)

## 3. Instruction format
```
| instruction specifier (8 bits) | operand specifier (16 bits) |
|  opcode  | r |  aaa  |
```
- **Opcode:** which operation.
- **Register specifier (r):** 0 = accumulator A, 1 = index register X. In this module it's always A.
- **Addressing‑mode specifier (aaa):** how to read the operand.
  - **000 = immediate (i):** the operand **is** the value.
  - **001 = direct (d):** the operand is a **memory address**, and the value is stored there.
- Some instructions (such as STOP) have **no operand** and take 1 byte. The rest take 3 bytes.

## 4. Key Pep/9 instructions used in lectures
| Hex | Binary specifier | Meaning |
|---|---|---|
| `C0` | 1100 0 000 | **LDWA, i**: load word into A (immediate) |
| `C1` | 1100 0 001 | **LDWA, d**: load word into A from memory |
| `60` | 0110 0 000 | **ADDA, i**: add operand to A |
| `70` | 0111 0 000 | **SUBA, i**: subtract operand from A |
| `E1` | 1110 0 001 | **STWA, d**: store A's word to memory address |
| `F1` | 1111 0 001 | **STBA, d**: store A's low **byte** to an address (used for output) |
| `D1` | 1101 0 001 | **LDBA, d**: load a **byte** into A (used for input) |
| `00` | 0000 0000 | **STOP** |

### Reading examples
- `C0 0005`: load **5** into A (immediate).
- `60 0003`: add **3** to A.
- `70 000E`: subtract **14** from A.
- `E1 000D`: store A into **memory address 000D**. It's direct, so the operand is an **address**, not a value.

## 5. Memory‑mapped I/O
- I/O devices are wired to **memory addresses**.
- **Input: FC15.** Load from it to read a character.
- **Output: FC16.** Store to it to print a character.
- Both handle **one byte** at a time.

## 6. Worked programs
### Program 1: print "Hello World"
For each character: **load its ASCII code (immediate), then store the byte to FC16.**
```
C0 00 48   ; LDWA 'H' (0x48 = 72)
F1 FC 16   ; STBA to output
C0 00 65   ; 'e' (0x65 = 101)
F1 FC 16
C0 00 6C   ; 'l'
F1 FC 16
...        ; l, o, space(0x20), W(0x57), o, r(0x72), l, d(0x64)
00         ; STOP
```

### Program 2: 5 + 4, stored at 000C
```
C0 0005   ; 11000000 0000000000000101   load 5 into A
60 0004   ; 01100000 0000000000000100   add 4
E1 000C   ; 11100001 0000000000001100   store A at address 000C
00        ; STOP
```

---

## ⚠️ Common mistakes
- Mixing **immediate** and **direct**. Immediate uses the number itself; direct uses the number at that address.
- Using `STWA` (a word, 2 bytes) for output. Output takes **one byte**, so use **STBA**.
- Forgetting **STOP**. The CPU will carry on executing whatever bytes come next.
- Forgetting characters must be written as **ASCII codes in hex** ('A' = 41, 'a' = 61, '0' = 30, space = 20).

## 🔗 Related
- [[L10-11 Von Neumann Architecture; Memory & Processing]]
- [[L13-14 Assembly Language; Little Man Computer]]: writing the same programs with mnemonics
- [[L06 Data Representation]]: ASCII codes

---

## 🃏 Flashcards
#flashcards/CS107/machine-code

What is machine language?::Binary‑coded instructions built into a particular CPU and executed directly
Why does each CPU type have its own machine language?::The instruction set is built into that processor's digital logic
Pep/9 word size and memory?::16‑bit, 64 KB of byte‑addressable memory
Pep/9 registers used in CS107?::PC (next instruction address), IR (current instruction), A (accumulator)
Two parts of a Pep/9 instruction?::Instruction specifier (1 byte) + operand specifier (2 bytes, optional)
Three fields of the instruction specifier?::Opcode, register specifier, addressing‑mode specifier
Immediate addressing?::The operand is the value itself (aaa = 000)
Direct addressing?::The operand is a memory address holding the value (aaa = 001)
Pep/9 input and output addresses?::Input FC15, output FC16 (memory‑mapped I/O)
What does C0 0007 do?::Loads the value 7 into the accumulator (LDWA immediate)
What does E1 0020 do?::Stores the accumulator's word to memory address 0020 (STWA direct)
What does F1 FC16 do?::Stores A's low byte to the output device (prints a character)
What's a virtual computer?::A hypothetical machine with the key features of a real one, used for teaching

---

## ✍️ Self‑test
> [!question]- Q1. Decode `C0 000A`.
> Opcode 1100 = load word, r = 0 (A), aaa = 000 (immediate). It **loads 10 into A**.

> [!question]- Q2. What's the difference between `C0 0010` and `C1 0010`?
> `C0` is immediate, so it loads the **value 16**. `C1` is direct, so it loads **the word stored at address 0010**.

> [!question]- Q3. Write Pep/9 machine code to output the letter "A".
> `C0 0041` (load 0x41) then `F1 FC16` (store byte to output), then `00` (stop).

> [!question]- Q4. Write machine code to compute 10 − 3 and store it at 0020.
> `C0 000A` · `70 0003` · `E1 0020` · `00`

> [!question]- Q5. Why might a programmer in the 1950s write machine code?
> No higher‑level tools (assemblers, compilers) existed yet, so binary was the only option.

> [!question]- Q6. How many bytes does `C0 0005 60 0004 E1 000C 00` take?
> 3 + 3 + 3 + 1 = **10 bytes**
