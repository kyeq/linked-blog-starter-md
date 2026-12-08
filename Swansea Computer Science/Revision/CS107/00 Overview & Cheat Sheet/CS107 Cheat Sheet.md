---
module: CS107
title: CS107 Cheat Sheet
tags: [CS107, cheat-sheet, revision]
---

# CS107 Cheat Sheet

**Module:** [[CS107 Overview]] · **Exam:** [[CS107 Exam Prep]]

## 1. Number systems
- Value of digit = digit × base^position (rightmost position 0).
- **Decimal → base b:** divide repeatedly by b, read remainders **bottom to top**.
- **Binary ↔ octal:** groups of **3** bits. **Binary ↔ hex:** groups of **4** bits, grouping from the **right**.
- Hex digits: A=10, B=11, C=12, D=13, E=14, F=15.
- e.g. (1001001101111)₂ = (11157)₈ = (126F)₁₆.

## 2. Two's complement
- Negate: **invert all bits, add 1**. Leading 1 = negative.
- n bits: range **−2ⁿ⁻¹ … 2ⁿ⁻¹ − 1** (8 bits: −128 … 127). Unsigned 8 bits: 0 … 255.
- Add normally and drop any carry out of the top bit.
- **Overflow:** two positives give a negative, or two negatives give a positive.
- Shift **left** = × 2. Shift right = ÷ 2.

## 3. Representation
- Float = **sign × mantissa × base^exponent**. IEEE 754 single = 1 + 8 + 23 bits, double = 1 + 11 + 52.
- Errors: **overflow** (too big), **underflow** (too close to 0), **round‑off** (too many digits), **cancellation** (loss of significance).
- Rounding: truncation (avg error −0.5), ties away from zero (+0.5), **ties to even** (0, IEEE 754).
- Compression ratio = compressed size ÷ original size. **Keyword** replaces common words with symbols. **RLE** replaces runs with a flag, character and count. **Huffman** gives frequent characters shorter codes (prefix‑free).

## 4. Logic
| Gate | Expression | Output 1 when |
|---|---|---|
| NOT | X = A′ | A = 0 |
| AND | X = A·B | both 1 |
| OR | X = A+B | at least one 1 |
| XOR | X = A⊕B | inputs differ |
| NAND | X = (A·B)′ | not both 1 |
| NOR | X = (A+B)′ | both 0 |

- **De Morgan:** (A·B)′ = A′+B′ and (A+B)′ = A′·B′.
- **Half adder:** sum = A⊕B, carry = A·B. **Full adder** adds A, B and carry‑in.
- **Multiplexer:** select lines choose which input goes to the output. **S‑R latch** stores one bit.

## 5. Architecture
- Von Neumann: **memory, ALU, control unit, input, output**. Data and instructions share memory and the **bus** (the bottleneck).
- **Fetch → decode → execute**: PC holds the next address, IR holds the current instruction.
- RAM is volatile read/write. ROM is non‑volatile.

## 6. Pep/9 and LMC
- Pep/9: `LDWA/LDBA` load, `STWA/STBA` store, `ADDA/SUBA`, `DECI/DECO` decimal in/out, `STRO` string out, `BR` always, `BRLT BRLE BREQ BRNE BRGE BRGT`, `STOP`. Modes `i` immediate, `d` direct. Pseudo‑ops `.BLOCK .WORD .ASCII .END`.
- LMC: INP 901, OUT 902, HLT 000, ADD 1xx, SUB 2xx, STA 3xx, LDA 5xx, BRA 6xx, BRZ 7xx, BRP 8xx, DAT.

## 7. Operating systems
- Process states: **New → Ready → Running → Waiting → Terminated** (+ suspended). PCB stores PC, registers, base/bound. Context switch swaps them.
- Turnaround = finish − arrival. % delay = (turnaround − service)/service × 100.
- FCFS (arrival order), **SJN** (shortest first, best average turnaround), **RR** (time slice, pre‑emptive).
- Physical = **base + logical**, checked against **bounds**.
- Fixed partitions → internal fragmentation. Dynamic → external. First / next / best / worst fit.
- Paging: pages → frames, demand paging, virtual memory, thrashing.
- File allocation: contiguous, chained (FAT), indexed (inodes).

## 8. bash
| Do | Command |
|---|---|
| list / change / make / remove dir | `ls -la` · `cd` · `mkdir` · `rmdir` (empty only) |
| where am I | `pwd` |
| create file / print / copy / move / delete | `touch` · `cat` · `cp` · `mv` · `rm` (`-r` for dirs) |
| help | `man cmd` · `cmd --help` · `help` (built‑ins) |
| overwrite / append / input / pipe | `>` · `>>` · `<` · `|` |
| permissions | r4 w2 x1, user‑group‑other: `chmod 754 f` |
| variables | `x=5` (no spaces), `$x`, `${s:1:2}`, `A=(a b c)`, `${A[0]}` |
| compare numbers / strings | `-eq -ne -lt -gt -le -ge` / `== != -z -n` |
| wildcards | `*` any, `?` one, `[1-3]` range, `{1,3}` list |
| keys | Ctrl+C kill, Ctrl+Z suspend (`fg`), Ctrl+D exit |

## 9. Languages
- Compiler: whole program first, fast, less portable. Interpreter: line by line, portable, slower. Java → **Bytecode** → **JVM**.
- Imperative: procedural (C), OO (Java). Declarative: functional (Lisp, ML), logic (Prolog).

## 10. Errors and complexity
- Even parity: total 1s even. Check digit = units digit of the sum. 2D parity fixes one error at the bad row × bad column.
- O(1) < O(log n) < O(n) < O(n log n) < O(n²) < O(2ⁿ) < O(n!).
- P: solve + verify fast. NP: verify fast. NP‑complete: hardest in NP. Halting Problem: unsolvable.

## 11. Searching and sorting
| Algorithm | Time | Notes |
|---|---|---|
| Sequential search | O(n) | any data |
| Binary search | O(log n) | sorted data, mid = (lo+hi)//2 |
| Selection | O(n²) | ≤ n swaps |
| Bubble | O(n²) | stops early if no swaps |
| Insertion | O(n²) | good for streams |
| Merge | O(n log n) always | 2n space |
| Quick | O(n log n) avg, O(n²) worst | in place |

Lower bound for comparison sorts: **n log n**.

## 12. Networks
- LAN/MAN/WAN. Ring, star, bus. Gateway, firewall, ISP, backbone.
- Packet switching + routers. TCP/IP layers: Application, Transport, Internet, Network Interface. OSI has 7.
- TCP reliable (handshake), IP routes, UDP fast/unreliable. SMTP email, FTP files, Telnet remote login, HTTP web.
- IPv4 32 bits (4 × 0–255). IPv6 128 bits (8 × 4 hex digits). DNS: hostname → IP.
- HTML = content, CSS = style (external → head → inline). JavaScript client‑side, JSP server‑side. XML = meaning (DTD, XSL).
