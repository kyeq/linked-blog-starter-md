---
module: CS107
week: 5
lecture: 13-14
title: Assembly Language; Little Man Computer
sources: [Lecture 13 & 14 slides (Canvas), Worksheet 5]
tags: [CS107, CS107/week5, assembly, pep9, lmc, revision]
---

# L13–14 · Assembly Language; Little Man Computer

> [!summary] In one minute
> **Assembly language** uses **mnemonics** (one per machine instruction), and an **assembler** translates them into machine code. Real examples are **x86 and ARM**. Pep/9 assembly is written `MNEMONIC operand, mode` (mode **i** = immediate, **d** = direct). **Pseudo‑ops** (`.WORD`, `.BLOCK`, `.ASCII`, `.END`) are instructions **to the assembler**, not the CPU. **Labels** (`name:`) name memory addresses like variables. **Branches** (`BR`, `BRLT`, `BREQ`, `BRGT`…) work by **overwriting the program counter**, and that's how ifs and loops are built. The **Little Man Computer** is a simpler teaching machine with **11 instructions** (INP, OUT, HLT, STA, LDA, DAT, ADD, SUB, BRA, BRZ, BRP).

**Module:** [[CS107 Overview]] · **Prev:** [[L12 Introduction to Low Level Languages]] · **Next:** [[L15 Operating Systems]] · **Practice:** [[CS107 W05 Practice - Low Level Programming]]

---

# Part 1 · Pep/9 assembly (L13)

## 1. Assembly language and the assembler
- **Assembly language:** mnemonic codes that stand for machine‑language instructions. It's much easier to read than binary.
- **Assembler:** a program that translates each mnemonic instruction into its machine‑code equivalent.
- Instruction sets differ between chips, so each family has its own assembly (**ARM, x86**).
- **The assembly process:** assembly source → **assembler** → machine code (object code) → loaded into memory from address 0 → executed.

```
LDBA 0x0048, i     →   C0 00 48   (actually D0 for LDBA; the lecture shows C0 = LDWA)
STBA 0xFC16, d     →   F1 FC 16
```

## 2. Core Pep/9 instructions
| Mnemonic | Meaning |
|---|---|
| `LDWA x, i/d` | load **word** into A |
| `LDBA x, i/d` | load **byte** into A |
| `STWA x, d` | store A's word to address x |
| `STBA x, d` | store A's low byte to x (`STBA 0xFC16,d` prints a character) |
| `ADDA x, i/d` | A ← A + operand |
| `SUBA x, i/d` | A ← A − operand |
| `DECI x, d` | read a **decimal number** from input into memory x |
| `DECO x, i/d` | output a **decimal number** |
| `STRO x, d` | output a string |
| `BR label` | branch **always** |
| `BRLT` / `BRLE` / `BREQ` / `BRNE` / `BRGE` / `BRGT` | branch if A **<0 / ≤0 / =0 / ≠0 / ≥0 / >0** |
| `STOP` | halt |

**Addressing modes:** `i` = **immediate** (the operand is the value) and `d` = **direct** (the operand is an address).

## 3. Pseudo‑ops (assembler directives)
These are **not translated into CPU instructions**. They tell the assembler what to do, and some reserve memory.
| Pseudo‑op | Effect |
|---|---|
| `.BLOCK n` | reserve **n bytes** |
| `.WORD v` | reserve **2 bytes** (one word) initialised to v |
| `.ASCII "str"` | reserve bytes holding an ASCII string |
| `.END` | **stop assembling** (end of source) |

## 4. Labels (naming memory)
`name: mnemonic operand, mode`
- **Data label:** `five: .WORD 0x0005` reserves a word holding 5 and names that address `five`.
- **Instruction label:** `addfive: ADDA 0x0005, i` names the address of that instruction.
- **Using a label:** `ADDA five, d` uses **direct** mode, because `five` is an **address** whose contents (5) you want.
- Labels work like **variables**, so you don't have to remember raw addresses.

## 5. Branching and loops
- A branch **writes a new address into the PC** instead of letting it move to the next instruction.
- **Conditional:** print the input only if it's ≥ 0:
```
        DECI  0x0020, d
        LDWA  0x0020, d
        BRLT  end          ; A < 0 → jump to end
        DECO  0x0020, d
end:    STOP
        .END
```
- **Loop:** keep reading until the value isn't positive:
```
loop:   DECI  0x0020, d
        LDWA  0x0020, d
        BRGT  loop         ; A > 0 → back to loop
        STOP
        .END
```

## 6. Worked programs
**Print "Hi":**
```
        LDBA  0x0048, i    ; 'H'
        STBA  0xFC16, d
        LDBA  0x0069, i    ; 'i'
        STBA  0xFC16, d
        STOP
        .END
```
**Read two numbers and print the sum:**
```
        BR    main
num1:   .BLOCK 2
num2:   .BLOCK 2
main:   DECI  num1, d
        DECI  num2, d
        LDWA  num1, d
        ADDA  num2, d
        STWA  num1, d
        DECO  num1, d
        STOP
        .END
```
> Data is placed **before** `main` with `BR main` jumping over it, so the CPU never tries to execute the data as instructions.

---

# Part 2 · Little Man Computer (L14)

## 7. The LMC simulator
- **Accumulator:** working value. **Program counter:** current location. **MEM address / MEM data:** current instruction and data.
- **In‑box / out‑box:** input and output.
- **Program and data share the same numbered memory** (it's von Neumann).

## 8. LMC instruction set
| Mnemonic | Code | Effect |
|---|---|---|
| `INP` | 901 | in‑box → accumulator |
| `OUT` | 902 | accumulator → out‑box |
| `HLT` | 000 | stop |
| `STA var` | 3xx | accumulator → memory[var] |
| `LDA var` | 5xx | memory[var] → accumulator |
| `ADD var` | 1xx | acc ← acc + memory[var] |
| `SUB var` | 2xx | acc ← acc − memory[var] |
| `BRA label` | 6xx | branch **always** |
| `BRZ label` | 7xx | branch if acc **= 0** |
| `BRP label` | 8xx | branch if acc **≥ 0** (zero or positive) |
| `var DAT n` | — | reserve a memory location named var, initialised to n |

## 9. Example LMC programs
**Echo input:** `INP` · `OUT` · `HLT`

**Read two, print them in order:**
```
      INP
      STA var
      INP
      OUT        ; print the second
      LDA var
      OUT        ; print the first
      HLT
var   DAT
```

**A + B − C:**
```
      INP
      STA a
      INP
      STA b
      INP
      STA c
      LDA a
      ADD b
      SUB c
      OUT
      HLT
a     DAT
b     DAT
c     DAT
```

**Print the smaller of two inputs** (hint: if A − B ≥ 0, A is bigger):
```
        INP
        STA var1
        INP
        STA var2
        LDA var1
        SUB var2
        BRP print2     ; A−B ≥ 0 → B is smaller (or equal)
        LDA var1
        OUT
        BRA done
print2  LDA var2
        OUT
done    HLT
var1    DAT
var2    DAT
```

---

## ⚠️ Common mistakes
- Using **immediate** mode with a label when you want the **contents** of that address. Use `, d`.
- Forgetting `BR main` (or putting data after STOP), so the CPU executes your data.
- Forgetting `.END` (Pep/9) or `HLT` (LMC).
- Thinking pseudo‑ops become machine instructions. They don't.
- LMC **BRP** branches on **zero as well as positive**.
- Using **STWA** to print a character. Use **STBA** to FC16, or **DECO** for numbers.

## 🔗 Related
- [[L12 Introduction to Low Level Languages]]: machine‑code view of the same instructions
- [[L10-11 Von Neumann Architecture; Memory & Processing]]: how branches change the PC in the cycle
- [[L22-23 High Level Languages; Limits of Hardware]]: compilers produce this level of code

---

## 🃏 Flashcards
#flashcards/CS107/assembly

What is an assembler?::A program that translates assembly mnemonics into machine code
Name two real‑world assembly languages::x86 and ARM
What is a pseudo‑op?::A directive to the assembler (not a CPU instruction), e.g. reserving memory
`.BLOCK n`?::Reserves n bytes of memory
`.WORD v`?::Reserves one 2‑byte word initialised to v
`.ASCII`?::Reserves memory holding an ASCII string
`.END`?::Tells the assembler to stop assembling
How does a branch work at the hardware level?::It overwrites the program counter with the target address
Pep/9 BRLT?::Branch if the accumulator is less than 0
Pep/9 DECI / DECO?::Read / output a decimal number
What does `i` vs `d` mean after a Pep/9 operand?::i = immediate (value), d = direct (address)
Why do Pep/9 programs often start with `BR main`?::To jump over the data declarations so they aren't executed
LMC: how many instructions?::11 (INP, OUT, HLT, STA, LDA, DAT, ADD, SUB, BRA, BRZ, BRP)
LMC BRZ vs BRP?::BRZ branches if acc = 0. BRP branches if acc ≥ 0
LMC code for INP and OUT?::INP = 901, OUT = 902
LMC DAT?::Reserves a named memory location (a variable)

---

## ✍️ Self‑test
> [!question]- Q1. What do `LDWA 42, i`, `C0 002A` and `1100 0000 0000 0000 0010 1010` have in common?
> They're the same instruction in three forms: **load decimal 42 into the accumulator**.

> [!question]- Q2. Write Pep/9 assembly that reads two numbers and prints the larger.
> ```
>         BR    main
> num1:   .BLOCK 2
> num2:   .BLOCK 2
> main:   DECI  num1, d
>         DECI  num2, d
>         LDWA  num1, d
>         SUBA  num2, d
>         BRLT  print2
>         DECO  num1, d
>         STOP
> print2: DECO  num2, d
>         STOP
>         .END
> ```

> [!question]- Q3. Write an LMC program that outputs the larger of two inputs.
> ```
>       INP
>       STA a
>       INP
>       STA b
>       SUB a        ; b − a
>       BRP showb    ; b ≥ a
>       LDA a
>       OUT
>       HLT
> showb LDA b
>       OUT
>       HLT
> a     DAT
> b     DAT
> ```

> [!question]- Q4. Write an LMC countdown that prints from an input n down to 0.
> ```
> loop  OUT          ; (after INP the acc holds n)
>       SUB one
>       BRP loop
>       HLT
> one   DAT 1
> ```
> (Start with `INP` before `loop`.) It prints n, n−1, … 0.

> [!question]- Q5. Explain how a loop is created with only branch instructions.
> At the end of the loop body, a conditional branch sets the PC back to the address of the loop's first instruction (a label) while the condition holds. When it fails, the PC moves on to the next instruction.

> [!question]- Q6. In `ADDA five, d`, why `d` and not `i`?
> `five` is a **label for an address**. Direct mode adds the **contents** of that address (5). Immediate would add the address number itself.
