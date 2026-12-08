---
module: CS107
week: 5
lecture: 13-14
title: Assembly Language (Pep/9) & Little Man Computer
source: Panopto recording "Lecture 13 & 14 Assembly Pep/9 and Little Man Computer" (90 min, Troy), auto-captions
tags: [CS107, CS107/week5, panopto, assembly, pep9, little-man-computer, branching, revision]
---

# L13–14 · Assembly Language & Little Man Computer (Panopto notes)

> [!summary] In one minute
> **Assembly language** replaces binary opcodes with **mnemonics** (`LDWA`, `STBA`, `ADDA`…). An **assembler** translates it to machine code: almost 1-to-1 for Pep/9, but more complex across real architectures (ARM, x86). Bugs in assemblers and compilers are rare but chaotic. **Pseudo-ops** (`.END`, `.ASCII`, `.WORD`, `.BLOCK`) instruct the *assembler*, not the CPU. In mnemonics, the **`i` / `d` suffix = immediate / direct** addressing. **Labels** name memory locations (like variables). **Branching** works by **changing the PC**: `BR` (always), `BRLT`, `BREQ`… test the **accumulator**. Lecture 14 uses the **Little Man Computer (LMC)**, with `INP`, `OUT`, `STA`, `LDA`, `ADD`, `SUB`, `BRA`, `BRZ`, `BRP`, `HLT`, `DAT`. **The Pep/9 mnemonics on the slides are examinable.**

**Lecture notes:** [[L13-14 Assembly Language; Little Man Computer]] · **Prev:** [[L12 Introduction to Low Level Languages (Panopto)]] · **Next:** [[L15 Operating Systems (Panopto)]] · **Transcript:** [[transcripts/Lecture 13 14 Assembly Pep 9 and Little Man Computer|Lecture 13+14 transcript]]

> [!note] The recording starts at about 07:37. The first few minutes weren't captured.

---

## Part 1: Assembly with Pep/9

### 1. Assembly & assemblers `[07:37]`
- **Assembly language** uses **mnemonic codes** for machine instructions instead of bit strings.
- The **assembler** is a program that translates assembly → **machine code**. Only machine code ever actually executes, never the assembly or Java source.
- For Pep/9 the mapping is basically **1-to-1**. Across real processor families it's more involved.
- **Why it matters:** if an assembler or compiler has a bug, your *correct* high-level program can still produce **wrong results**. It's rare, because a lot of effort goes into getting them right, but it has happened and caused chaos.
- Common real assembly languages: **ARM**, **x86**.
- Flow: **assembly program + input → assembler → machine code (+ output)**.

### 2. Pep/9 mnemonics `[11:43]`
| Mnemonic | Meaning |
|---|---|
| `STOP` | halt |
| `LDWA x,i` / `LDWA x,d` | **load word** into A (immediate / direct) |
| `LDBA` | load **byte** into A |
| `STWA x,d` | **store word** from A to memory |
| `STBA x,d` | store **byte** from A (used for character output) |
| `ADDA` / `SUBA` | add to / subtract from A |
| `DECI x,d` | read a **decimal** number into memory |
| `DECO x,d` (or `,i`) | output a **decimal** number |
| `STRO` | output a **string** |
| `BR` | branch **always** |
| `BRLT` / `BREQ` / `BRGT`… | branch if A **<0 / =0 / >0** |
| `CPWA` | **compare** A (sets the status for branching) |

> [!question] What do `i` and `d` stand for?
> The **addressing mode**: **immediate** (operand is the value) and **direct** (operand is a memory address).

**Not examinable (extra slide) `[13:51]`:** the addressing mode has **3 bits because Pep/9 has 8 modes**: immediate, direct, **indirect**, **stack-relative**, **indexed**, and so on.

### 3. Pseudo-ops `[14:00]`
Instructions **to the assembler**, with no direct machine-code equivalent (though they can reserve memory):
| Pseudo-op | Meaning |
|---|---|
| `.END` | **end of the program** (required) |
| `.ASCII "…"` | store a character string |
| `.WORD v` | reserve one word holding v |
| `.BLOCK n` | reserve n bytes |

### 4. Live coding: print "Hi" `[16:01]`
```asm
        LDBA    0x0048,i    ; load 'H' (ASCII 0x48 = 72)
        STBA    0xFC16,d    ; store to the output device (memory-mapped)
        LDBA    0x0069,i    ; load 'i' (0x69)
        STBA    0xFC16,d
        STOP
        .END
```
- **The character value is immediate. The output address is direct** (it's a *location*, not a number).
- `0x` prefix = hex. `;` starts a comment.
- Use **Debug → Single Step** to watch **A** and **PC** change. The PC jumps by **3 bytes** per instruction (**1-byte instruction specifier + 2-byte operand specifier**).

### 5. Labels (naming memory) `[24:09]`
- Remembering raw addresses gets hard with dozens of locations, so **name them like variables**: `label: instruction/pseudo-op`.
- `five: .WORD 0x0005` reserves memory holding **the number 5**, and later code can refer to `five`.
- You can also label **instructions**, since memory holds data *or* program.
- **Number vs numeral:** a *number* is the abstract quantity. A *numeral* is the symbols that represent it. "5" and "101₂" are two numerals for one number. Writing `0x15` means the number **21**, not 15.
- *(The live labelling demo hit "invalid mnemonic" errors and wasn't finished. See the slides for working syntax.)*

### 6. Branching & loops `[30:29]`
- Branching = **loading a new address into the PC** instead of letting it step to the next instruction.
- Conditions test **only the accumulator** (no arbitrary `if (test)`).
- If the condition is **false**, execution continues at the **next sequential instruction**.

**Branch if negative:**
```asm
        DECI    num,d       ; read a decimal into num
        LDWA    num,d
        BRLT    end         ; if A < 0 jump to end
        DECO    num,d       ; otherwise print it
end:    STOP
num:    .BLOCK  2
        .END
```
**Loop:** `loop: DECI … LDWA … BRGT loop`. This keeps reading while the input is > 0, then falls through to output and STOP.
- Live-coding quirks: `DECI` needs **direct** mode (it stores into a location; immediate gives "illegal addressing"). Single-stepping sometimes reported "invalid decimal input" even though Run worked. Negative output looked odd (`DECO` showed 241).

### 7. Bigger example: `addtwo.pep` `[44:56]`
Reads two numbers, adds them, and **prints the sum, or prints "error" if it's negative**.
- 15 + (−10) → prints **5**.
- 10 + (−15) → sum −5 → `BRLT` to the error branch → `STRO` prints the "error" message.
- Example `.pep` programs are on Canvas (`hi.pep`, `ex1.pep`, `ex2.pep`, `addtwo.pep`, `delay.pep`).

### Intermezzo `[48:58]`
Attention lasts about **20–25 minutes**, so a break doing something different (a "who's done the coolest thing with a computer" game) helps you refocus.

---

## Part 2: Little Man Computer (LMC) `[55:05]`
A **web-based emulator** with an accumulator, PC, input/output boxes and **visible RAM**, so you can watch fetch-decode-execute happen. *Better for learning, but **Pep/9 is what's assessed**.*

### LMC instruction set
| Mnemonic | Code | Meaning |
|---|---|---|
| `INP` | 901 | input → A |
| `OUT` | 902 | output A |
| `STA x` | 3xx | **store** A → address x |
| `LDA x` | 5xx | **load** address x → A |
| `ADD x` | 1xx | A = A + mem[x] |
| `SUB x` | 2xx | A = A − mem[x] |
| `BRA x` | 6xx | branch **always** |
| `BRZ x` | 7xx | branch if A **= 0** |
| `BRP x` | 8xx | branch if A **≥ 0** |
| `HLT` | 000 | halt |
| `name DAT v` | | reserve a labelled memory cell (initial value v) |

### Key observations
- **`HLT` = 000 = empty memory.** If you forget HLT, the program stops at the first empty cell, which is safer than running on into data.
- **Danger of mixing code and data** `[61:20]`: `STA 2` overwrote memory cell 2, which held an *instruction*. The stored number then got **fetched and executed as an instruction**.
- **`DAT` cells** are placed where you declare them. Labels get turned into addresses (e.g. `var` → address 7).
- **Output always comes from the accumulator.** `OUT` takes no address, so `LDA` first.

### Worked programs
**Echo two inputs (second, then first) `[67:27]`**
```
        INP
        STA var
        INP
        OUT        ; prints the 2nd
        LDA var
        OUT        ; prints the 1st
        HLT
var     DAT
```

**(a + b) − c, efficiently `[73:33]`**
```
        INP
        STA c      ; store the value to subtract first
        INP
        STA b
        INP        ; a stays in A
        ADD b
        SUB c
        OUT
        HLT
b       DAT
c       DAT
```
> [!warning] First-attempt bug: the third input was **still in the accumulator** when `ADD v1` ran, giving 12+32+42−42 instead of 12+32−42. **Remember what's already in A.** Reordering so the last input stays in A also saves an instruction.

**Output the smaller of two numbers `[77:43]`** *(live attempt printed the **larger**; here's a correct version)*
```
        INP
        STA a
        INP
        STA b
        SUB a      ; A = b − a
        BRP printa ; b ≥ a → a is the smaller
        LDA b
        OUT
        HLT
printa  LDA a
        OUT
        HLT
a       DAT
b       DAT
```
- Lesson: a branch is **not an if/else**. If you don't branch you **fall through**, so you need an extra `BRA done` or `HLT` to skip the other branch.

> [!important] Exam guidance
> **Pep/9 mnemonics from the slides ARE examinable** (you might write assembly). **Binary opcodes are not.** Practise in the Pep/9 simulator.

## Quick self-test
1. What does an assembler do? → **Translates assembly mnemonics into machine code.**
2. What's a pseudo-op? Give two. → **An instruction to the assembler: `.END`, `.BLOCK`, `.WORD`, `.ASCII`**
3. In `STBA 0xFC16,d`, why direct? → **0xFC16 is the output *location*, not a value.**
4. How does branching work in hardware? → **It loads a new address into the PC.**
5. LMC `BRP` branches when? → **A ≥ 0**
6. Why is HLT = 000 useful? → **Running into empty memory halts the program.**
7. What happens if you `STA` over an instruction? → **It's later fetched and executed as an instruction.**
