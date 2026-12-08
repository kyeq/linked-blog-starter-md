---
module: CS107
week: 1
type: practice
sources: [Worksheet 1 – Number Conversions (+ solutions)]
tags: [CS107, CS107/week1, practice]
---

# W01 Practice · Number Conversions

Based on **Worksheet 1**. Do each question on paper and show your working, then open the answer.
Notes: [[L03 Number Systems]]

## Part A · Worksheet questions

### Decimal → base x
> [!question]- A1. Convert 12₁₀ to binary.
> 12/2 = 6 r0, 6/2 = 3 r0, 3/2 = 1 r1, 1/2 = 0 r1. Read bottom‑up: **1100₂**

> [!question]- A2. Convert 9002₁₀ to binary.
> Repeated ÷2 gives remainders (bottom‑up) **10001100101010₂**.
> Check: 8192 + 512 + 256 + 32 + 8 + 2 = 9002 ✓

> [!question]- A3. Convert 341₁₀ to octal.
> 341/8 = 42 r5, 42/8 = 5 r2, 5/8 = 0 r5, giving **525₈**

> [!question]- A4. Convert 55₁₀ to octal.
> 55/8 = 6 r7, 6/8 = 0 r6, giving **67₈**

> [!question]- A5. Convert 150₁₀ to hex.
> 150/16 = 9 r6, 9/16 = 0 r9, giving **96₁₆**

> [!question]- A6. Convert 2019₁₀ to hex.
> 2019/16 = 126 r3, 126/16 = 7 r14 (E), 7/16 = 0 r7, giving **7E3₁₆**

### Base x → decimal
> [!question]- A7. Convert 1101110110₂ to decimal.
> 512 + 256 + 64 + 32 + 16 + 4 + 2 = **886₁₀**

> [!question]- A8. Convert 100101₂ to decimal.
> 32 + 4 + 1 = **37₁₀**

> [!question]- A9. Convert AB23₁₆ to decimal.
> 10·4096 + 11·256 + 2·16 + 3 = 40960 + 2816 + 32 + 3 = **43811₁₀**

> [!question]- A10. Convert 39F₁₆ to decimal.
> 3·256 + 9·16 + 15 = 768 + 144 + 15 = **927₁₀**

## Part B · Extra drill (new questions)
> [!question]- B1. Convert 255₁₀ to binary, octal and hex.
> **11111111₂ = 377₈ = FF₁₆**

> [!question]- B2. Convert 1010 1011 1100₂ straight to hex and to octal.
> Hex (groups of 4): **ABC₁₆**. Octal (groups of 3): 101 010 111 100 → **5274₈**

> [!question]- B3. Convert 777₈ to decimal and to binary.
> 7·64 + 7·8 + 7 = **511₁₀** = **111111111₂**

> [!question]- B4. Convert 1000₁₀ to hex.
> 1000/16 = 62 r8, 62/16 = 3 r14 (E), 3/16 = 0 r3, giving **3E8₁₆**

> [!question]- B5. Convert 120₁₀ to base 5.
> 120/5 = 24 r0, 24/5 = 4 r4, 4/5 = 0 r4, giving **440₅** (check: 4·25 + 4·5 + 0 = 120)

> [!question]- B6. Which is larger: 1F₁₆ or 37₈?
> 1F₁₆ = 31 and 37₈ = 31. **They're equal.**

## Challenge (from the worksheet)
Write a Java or Python program that converts an integer to any base using **repeated division** (use `/` and `%`). Then extend it to handle real numbers.

> [!example]- One possible Python solution
> ```python
> DIGITS = "0123456789ABCDEF"
> def to_base(n: int, b: int) -> str:
>     if n == 0:
>         return "0"
>     out = ""
>     while n > 0:
>         out = DIGITS[n % b] + out   # remainder becomes the next digit (prepended = bottom-up)
>         n //= b                     # quotient becomes the new number
>     return out
>
> def frac_to_base(x: float, b: int, places: int = 8) -> str:
>     # fractional part: repeatedly MULTIPLY by b, take the integer part
>     out = ""
>     for _ in range(places):
>         x *= b
>         d = int(x)
>         out += DIGITS[d]
>         x -= d
>     return out
>
> print(to_base(239, 8))   # 357
> print(to_base(239, 16))  # EF
> ```
