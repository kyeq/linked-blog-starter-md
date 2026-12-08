---
module: CS107
week: 2
type: practice
sources: [Worksheet 2 – Number Representation and Arithmetic (+ solutions)]
tags: [CS107, CS107/week2, practice]
---

# W02 Practice · Number Representation & Arithmetic

Based on **Worksheet 2**. Show your working.
Notes: [[L04-05 Binary Arithmetic & Two's Complement]] · [[L06 Data Representation]]

## Binary addition (no width limit)
> [!question]- 1. 101010 + 11010
> **1000100** (42 + 26 = 68)

> [!question]- 2. 11101101 + 1111011
> **101101000** (237 + 123 = 360)

## Decimal ↔ 8‑bit two's complement
> [!question]- 3. 34 → 8‑bit two's complement
> 34 = 100010, padded to **00100010**

> [!question]- 4. −50 → 8‑bit two's complement
> 50 = 00110010. Invert to get 11001101, add 1 to get **11001110**

> [!question]- 5. 10111011 → decimal
> Negative, so invert and add 1 to get 01000101 = 69. The answer is **−69**

> [!question]- 6. 00100101 → decimal
> 32 + 4 + 1 = **37**

## Two's complement arithmetic (8‑bit)
> [!question]- 7. 00010101 + 00101110
> **01000011** (21 + 46 = 67)

> [!question]- 8. 10010110 + 00010111
> **10101101** (−106 + 23 = −83)

> [!question]- 9. 00110111 − 00001101
> 00110111 + 11110011 = 1 00101010, drop the carry to get **00101010** (55 − 13 = 42)

> [!question]- 10. 01011010 − 11101111
> −(11101111) = 00010001. 01011010 + 00010001 = **01101011** (90 − (−17) = 107)

## Real numbers
> [!question]- 11. 10.125₁₀ → binary
> 10 = 1010. Then .125 → .25(0) → .5(0) → 1.0(1). So **1010.001₂**

> [!question]- 12. 223.25₁₀ → binary
> **11011111.01₂**

> [!question]- 13. 10010111100.0111₂ → hex
> Group in 4s from the point outwards: 0100 1011 1100 . 0111 = **4BC.7₁₆**

> [!question]- 14. 1100.0010101₂ → hex
> 1100 . 0010 1010 (pad right with 0) = **C.2A₁₆**

## Sign × mantissa × base^exp (5‑digit mantissa, truncate, no rounding)
> [!question]- 15. 23.451
> Sign +1, mantissa **23451**, base 10, exponent **−3**

> [!question]- 16. 0.123141
> Sign +1, mantissa **12314**, base 10, exponent **−5**

> [!question]- 17. Sign −1, mantissa 57231, base 10, exponent 5. What value is this?
> **−5,723,100,000**

> [!question]- 18. Sign +1, mantissa 13123, base 10, exponent −7. What value is this?
> **0.0013123**

## Scientific notation (5 significant digits)
> [!question]- 19. 5240.82
> **5.2408E3**

> [!question]- 20. 249236.23
> **2.4924E5** (2.49236 rounds to 2.4924)

> [!question]- 21. 0.0014210
> **1.4210E−3** (the trailing 0 is significant)

## Extra drill
> [!question]- 22. In 4‑bit two's complement, compute 6 + 3. What happens?
> 0110 + 0011 = 1001 = **−7**. **Overflow**, because 9 > 7.

> [!question]- 23. What is the most negative 16‑bit two's complement value, in binary and decimal?
> **1000 0000 0000 0000 = −32768**

> [!question]- 24. Convert 0.8125₁₀ to binary.
> .8125→1.625(1)→1.25(1)→0.5(0)→1.0(1), giving **0.1101₂**

## Challenge (from the worksheet)
Write a program that takes a decimal floating‑point number and a mantissa length, then prints the **sign, mantissa, base (10) and exponent**. For example, 3.14159265359 with length 5 gives `Positive, 31415, 10, -4`.
