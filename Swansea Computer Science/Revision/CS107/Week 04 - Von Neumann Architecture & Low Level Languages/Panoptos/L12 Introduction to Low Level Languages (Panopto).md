---
module: CS107
week: 4
lecture: 12
title: Introduction to Low Level Languages
source: Panopto recording "Lecture 12: Introduction to Low Level languages" (35 min, Troy), auto-captions
tags: [CS107, CS107/week4, panopto, machine-language, pep9, addressing-modes, revision]
---

# L12 · Introduction to Low Level Languages (Panopto notes)

> [!summary] In one minute
> **Machine language** is binary instructions **as close to the hardware as possible** and **processor-specific** (Apple Silicon ≠ AMD). It gives **fine-grained control** and descends from flipping switches. We study it with **Pep/9**, a **virtual (abstract) machine** from the Warford textbook: **40 instructions**, **16-bit**, **64 KB** byte-addressed memory, with a **PC**, **IR** and **accumulator (A)**. Each instruction has an **instruction specifier** (opcode + register + **addressing mode**) and an **operand specifier**. **Immediate** = the operand *is* the value. **Direct** = the operand is a *memory address*. Input and output are **memory-mapped**. **You will NOT be asked to write binary machine code in the exam**, but you may write **assembly**.

**Lecture notes:** [[L12 Introduction to Low Level Languages]] · **Prev:** [[L10-11 Von Neumann Architecture; Memory & Processing (Panopto)]] · **Next:** [[L13-14 Assembly Language; Little Man Computer (Panopto)]] · **Transcript:** [[transcripts/Lecture 12 Introduction to Low Level languages|Lecture 12 transcript]]

---

## 1. Recap `[00:00]`
- **Stored-program paradigm:** one memory holds instructions and data. At power-on a ROM program loads another program, which loads another… until you can interact (**booting**).
- Five parts: **input, output, memory, ALU, control unit**. CPU = ALU + CU + its own registers. "One memory" is really spread across CPU, RAM, GPU, NIC and motherboard.
- Buses: **address, data, control**.
- **Von Neumann bottleneck** (which annoyed **John Backus**): instructions and data share one path, so the CPU waits on memory. Fixes: **cache** and **registers**.
- **Memory hierarchy:** fast memory is **expensive to build *and* run**, so keep a little fast memory close to the CPU (registers, cache), more medium (RAM), and lots of slow (disk/flash, for your "photos from 2018").
- Turing's **ACE** design distributed control units next to their own memory: faster but harder to program, much like today's multi-core CPUs.
- Everything is **64-bit** now (the consumer switch from 32-bit happened about 5–10 years ago). Bigger words mean more work per instruction.

## 2. Language hierarchy & abstraction `[08:09]`
- Languages are layered above the hardware (machine → assembly → high-level), with a **translator/compiler** between each layer.
- **Machine language:** instructions coded as **binary digits**, **specific to the processor**. Each instruction does **one very low-level task**. The CPU has an internal **instruction table** (Turing's term) mapping each code to an action.
- **Why use it?** For **direct, fine-grained control of the hardware**. It was the earliest way to program (switches, wiring).

## 3. Pep/9 `[10:12]`
- A **virtual computer / abstract machine**: it doesn't physically exist, but emulators do. It models real machine features.
- **40 instructions**, **16-bit** architecture, **64 KB** main memory with **single-byte locations**.
- Registers:
  - **PC (program counter):** address of the next instruction.
  - **IR (instruction register):** the instruction currently executing.
  - **A (accumulator):** where loaded values and results of arithmetic go. *"It features very heavily over the next three lectures."*

### Instruction format `[12:17]`
```
| Instruction specifier (8 bits)          | Operand specifier (16 bits) |
| opcode (4) | reg r (1) | addr mode (3)  |   value OR address          |
```
- **Operator** = what to do, **operand** = what to do it to (in 5 + 4 the operands are 5 and 4).
- **Opcode:** the operation (some opcodes are 5 bits, using the register bit).
- **Register bit:** which register. **We always use the accumulator, so 0.**
- **Addressing mode:** how to interpret the operand.

### Addressing modes `[14:25]`
| Mode | Bits | Operand means | Java analogy |
|---|---|---|---|
| **Immediate** | 000 | **The value itself** | `int i = 5 + 4;` |
| **Direct** | 001 | **A memory address**: go and fetch the value there | `int a = 4, b = 5; int i = a + b;` |
> [!tip] "Terrible naming: they both sound the same." Remember: **Immediate = it's right there in the instruction.**

*(A student asked why addressing mode uses 3 bits. Answer: 3 bits allow up to **8 modes**, and Pep/9 has more than these two.)*

### Opcodes covered `[16:34]`
| Opcode | Meaning |
|---|---|
| 0000 | **STOP** (halt). *Suggested by **Betty Holberton**: early machines had no stop instruction, and you had to cut the power!* |
| 1100 | **Load word** from memory/operand → A |
| 1101 | Load byte → A |
| 1110 | **Store word** A → memory |
| 1111 | Store byte A → memory |
| 0110 | **Add** operand to A |
| 0111 | **Subtract** operand from A |
*(Check the exact codes against the slides. In the lecture the add example was read out as "0100", which doesn't match the textbook's 0110. The lecturer said "I remember the mnemonics, not the opcodes", and **you won't need to memorise the binary opcodes**.)*

### Decoding examples `[18:42]`
1. `1100 0 000 | 0000000000000101` → **load word, immediate, 5** → A = 5.
2. Add with immediate mode → add the operand's value to A.
3. Subtract with immediate → subtract **14** (1110₂) from A.
4. Subtract with **direct** mode → subtract the **value stored at address 14**.
   *(Live binary → decimal: 1110₂ = 8 + 4 + 2 = **14**, after a false start.)*

## 4. Input/output: memory-mapped I/O `[22:48]`
- Certain memory locations are **wired to I/O devices**: **input** at **FC15**, **output** at **FC16**. *(Check the slides.)*
- **Input** = *load* from the input address into A. **Output** = *store* A to the output address.
- **One byte at a time**, so longer data means repeated reads and writes.

## 5. Example programs `[26:55]`
### Hello World
- For each letter: **load the character (immediate) into A → store A to the output address**. Repeat for every letter, then **STOP**.
- Characters are **ASCII**: **'H' = 72 = 0x48**, **'e' = 101 = 0x65**.
- Writing it all in binary (or even hex) is **tedious and error-prone**, which is the motivation for assembly.

### Add 4 + 5 and store the result
1. **Load** 5 → A (immediate, 000)
2. **Add** 4 → A (immediate)
3. **Store** A → address 00001100 (**direct**, 001)
4. **STOP**
*(The order of 4 and 5 doesn't matter because addition is **commutative**.)*

> [!important] Exam guidance (from the lecturer)
> - **No writing machine language (binary) in the exam.** Understand the **principles**: specifier, operand, addressing modes, everything going through the accumulator.
> - **You may be asked to write assembly code**, which uses mnemonics like `LDWA`, `ADDA`, `STWA`.

## 6. Admin `[32:55]`
- **Coursework 1** (a Canvas **quiz**) opened on the 21st and runs until **4 November**. **One attempt only**, so take your time. Answers are released on 18 November.
- The lecturer uses an **"intermezzo"** (a short unrelated game) mid-lecture to help attention and retention.

## Quick self-test
1. Why is machine language processor-specific? → **Each CPU has its own instruction table and encoding.**
2. Pep/9 specs? → **40 instructions, 16-bit, 64 KB byte-addressed memory**
3. What does the accumulator do? → **It's where loaded values and arithmetic results go.**
4. Immediate vs direct? → **Operand is the value vs operand is a memory address.**
5. How does Pep/9 output a character? → **Load it into A, then store A to the memory-mapped output location.**
6. Who suggested a STOP instruction? → **Betty Holberton**
7. Will you write binary machine code in the exam? → **No. You may write assembly.**
