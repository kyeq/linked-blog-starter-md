---
module: CS107
week: 5
type: practice
sources: [Worksheet 5 – Low Level Programming (+ solutions), Pep/9 cheat sheet]
tags: [CS107, CS107/week5, practice]
---

# W05 Practice · Low‑Level Programming

Based on **Worksheet 5**. Try the programs in the **Pep/9 online simulator** and the **LMC simulator** (links on Canvas, Week 5 → Extra Materials).
Notes: [[L12 Introduction to Low Level Languages]] · [[L13-14 Assembly Language; Little Man Computer]]

> [!question]- 1. What do `LDBA 42, i`, `C0 00 2A` and `110000000000000000101010` do?
> They all **load decimal 42 into the accumulator**.

> [!question]- 2. Name the four Pep/9 pseudo‑ops from the course and what they do.
> - **.BLOCK n:** reserve n bytes.
> - **.WORD v:** reserve a 2‑byte word initialised to v.
> - **.ASCII "…":** reserve memory holding the string.
> - **.END:** stop assembling.

> [!question]- 3. Write Pep/9 assembly that reads two numbers and prints the larger.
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

> [!question]- 4. Write Pep/9 assembly that reads A, B, C and prints A + B − C.
> ```
>         BR    main
> result: .WORD 0x0000
> num1:   .BLOCK 2
> num2:   .BLOCK 2
> num3:   .BLOCK 2
> main:   DECI  num1, d
>         DECI  num2, d
>         DECI  num3, d
>         LDWA  num1, d
>         ADDA  num2, d
>         SUBA  num3, d
>         STWA  result, d
>         DECO  result, d
>         STOP
>         .END
> ```

> [!question]- 5. Challenge: Pep/9 program that multiplies two numbers (repeated addition).
> ```
>         BR    main
> a:      .BLOCK 2
> b:      .BLOCK 2
> total:  .WORD 0
> main:   DECI  a, d
>         DECI  b, d
> loop:   LDWA  b, d
>         BRLE  done        ; stop when counter b ≤ 0
>         LDWA  total, d
>         ADDA  a, d
>         STWA  total, d
>         LDWA  b, d
>         SUBA  1, i        ; b = b − 1
>         STWA  b, d
>         BR    loop
> done:   DECO  total, d
>         STOP
>         .END
> ```
> (Assumes b ≥ 0. The trick is juggling values between memory and A.)

## LMC drill
> [!question]- 6. LMC: read three numbers and output their sum.
> `INP` · `STA a` · `INP` · `ADD a` · `STA a` · `INP` · `ADD a` · `OUT` · `HLT` · `a DAT`

> [!question]- 7. LMC: read four inputs and output the third.
> `INP` · `INP` · `INP` · `STA c` · `INP` · `LDA c` · `OUT` · `HLT` · `c DAT`

> [!question]- 8. LMC: output 1 if the input is 0, otherwise output the input.
> ```
>       INP
>       BRZ zero
>       OUT
>       HLT
> zero  LDA one
>       OUT
>       HLT
> one   DAT 1
> ```

> [!question]- 9. Convert to LMC machine code, assuming the data label `a` ends up at address 05: `INP`, `STA a`, `LDA a`, `OUT`, `HLT`.
> 901, 305, 505, 902, 000
