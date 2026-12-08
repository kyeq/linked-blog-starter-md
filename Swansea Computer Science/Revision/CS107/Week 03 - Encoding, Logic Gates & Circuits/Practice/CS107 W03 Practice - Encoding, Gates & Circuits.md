---
module: CS107
week: 3
type: practice
sources: [Worksheet 3 – Encoding, Gates, and Circuits (+ solutions)]
tags: [CS107, CS107/week3, practice]
---

# W03 Practice · Encoding, Gates & Circuits

Based on **Worksheet 3**.
Notes: [[L07-08 Encoding & Storage; Logic Gates & Tables]] · [[L09 Building Circuits]]

## Keyword encoding
> [!question]- 1. Apply keyword encoding to the "Three blind mice" rhyme and give the compression ratio.
> The rhyme: *Three blind mice. Three blind mice. See how they run. See how they run. They all ran after the farmer's wife, Who cut off their tails with a carving knife, Did you ever see such a sight in your life, As three blind mice?*
>
> One mapping (case‑sensitive): **Three→@, blind→#, mice→\*, the→+**, which gives
> `@ # *. @ # *. See how +y run. See how +y run. They all ran after + farmer's wife, Who cut off +ir tails…, As three # *?`
> Length 220 → 181, ratio **181/220 ≈ 0.823**.
> (Another valid mapping: "hree blind mice"→@, which gives `T@. T@. …`.)

## Run‑length encoding (flag `*`)
> [!question]- 2. `AAAAAAAAAAaaaAAAABBCCCCDDDdAAAAaEEEEEE`
> `*A10aaa*A4BB*C4DDDd*A4a*E6`

> [!question]- 3. `1011101101110000000101011111101000001111001000001`. Encode it and give the ratio.
> `101110110111*07 1010*16 01*05*14 001*05 1`. Ratio **37/49 ≈ 0.755**.
> Watch out: multi‑digit counts can be ambiguous, so a real scheme needs a fixed count width or delimiters.

## Circuit diagrams and truth tables
Draw each one, then write its truth table.

> [!question]- 4. (A AND B) OR C, written AB + C
> | A | B | C | Out |
> |---|---|---|---|
> | 0 | 0 | 0 | 0 |
> | 0 | 0 | 1 | 1 |
> | 0 | 1 | 0 | 0 |
> | 0 | 1 | 1 | 1 |
> | 1 | 0 | 0 | 0 |
> | 1 | 0 | 1 | 1 |
> | 1 | 1 | 0 | 1 |
> | 1 | 1 | 1 | 1 |

> [!question]- 5. (A + BC) + D′
> It's 0 only when D=1 **and** A=0 **and** BC=0. The 0 rows are ABCD = 0001, 0011, 0101. Every other row is 1.

> [!question]- 6. (A XOR B) NAND C
> | A | B | C | Out |
> |---|---|---|---|
> | 0 | 0 | 0 | 1 |
> | 0 | 0 | 1 | 1 |
> | 0 | 1 | 0 | 1 |
> | 0 | 1 | 1 | **0** |
> | 1 | 0 | 0 | 1 |
> | 1 | 0 | 1 | **0** |
> | 1 | 1 | 0 | 1 |
> | 1 | 1 | 1 | 1 |

> [!question]- 7. (A OR B) AND (C NOR A)
> It's 1 only for **ABC = 010**. Every other row is 0.

## Boolean expressions from diagrams
> [!question]- 8. "A AND B OR NOT C"
> **A·B + C′** (or AB + ¬C)

> [!question]- 9. "NOT A AND (B NAND C)"
> **A′ · (B·C)′**

> [!question]- 10. "(A XOR B) NOR ((B AND C) OR D)"
> **((A⊕B) + (B·C + D))′**

## Challenge: Huffman tree
> [!question]- 11. Build a Huffman code for `the cat in the hat sat on the mat` and work out the compression ratio.
> Frequencies: space 8, t 7, h 4, a 4, e 3, n 2, and c, i, s, o, m 1 each (33 characters).
> One valid code: **t=00, space=01, h=100, a=101, e=1110, c=11000, i=11001, s=11010, o=11011, m=11110, n=11111**.
> Encoded length is **101 bits**, against 33 × 8 = 264, a ratio of **≈ 0.38**.
> (Tie‑breaking can change individual codes, but any correct Huffman tree gives 101 bits.)

## Extra drill
> [!question]- 12. Draw a half adder and give its truth table.
> XOR for Sum, AND for Carry. Rows 00→(0,0), 01→(1,0), 10→(1,0), 11→(0,1).

> [!question]- 13. How many select lines does a 4‑to‑1 MUX need? Write which input each select value picks.
> **2**. S1S0 = 00→D0, 01→D1, 10→D2, 11→D3.
