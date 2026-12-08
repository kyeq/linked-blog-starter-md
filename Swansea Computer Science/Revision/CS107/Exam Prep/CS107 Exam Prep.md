---
module: CS107
title: CS107 Exam Prep
tags: [CS107, exam-prep, revision]
---

# CS107 Exam Prep

**Module:** [[CS107 Overview]] · **Cheat sheet:** [[CS107 Cheat Sheet]] · **Lecture:** [[L30 Exam Prep & Revision]]

## 1. The paper
- **Half multiple choice** on a separate answer sheet. One correct answer each, so **never leave one blank**.
- **Half longer answers** in the booklet: describe, apply, sketch.
- Past papers: Canvas, under the old code **CS‑150**.

## 2. Question types to drill
| Type | Where to practise |
|---|---|
| Convert between bases 2, 8, 10, 16 | [[CS107 W01 Practice - Number Conversions]] |
| Binary add/subtract/multiply, two's complement, overflow | [[CS107 W02 Practice - Representation & Arithmetic]] |
| Compression ratios, Huffman codes, truth tables, circuit expressions | [[CS107 W03 Practice - Encoding, Gates & Circuits]] |
| Fetch‑decode‑execute, memory and storage facts | [[CS107 W04 Practice - Architectures]] |
| Read/write short Pep/9 and LMC programs | [[CS107 W05 Practice - Low Level Programming]] |
| Scheduling timelines and partition fitting | [[CS107 W06 Practice - Operating Systems]] |
| One‑line bash commands, chmod numbers, redirection | [[CS107 W07 Practice - Command Line]] |
| Rounding to n significant figures, parity, 2D check digits | [[CS107 W08 Practice - Limits of Computing]] |
| Trace sorts pass by pass, binary search pointers | [[CS107 W09 Practice - Searching & Sorting]] |
| Networking terms, DNS parts, HTML tags | [[CS107 W10 Practice - Networks & the Web]] |

## 3. Mixed mock (do without notes, ~45 min)
> [!question]- 1. Convert 0xB7 to binary, octal and decimal.
> 1011 0111₂ · 267₈ · 183₁₀

> [!question]- 2. Give −45 in 8‑bit two's complement, then compute 45 + (−45).
> 45 = 00101101 → invert 11010010 → +1 → **11010011**. Sum 1 00000000 → drop carry → **00000000**.

> [!question]- 3. Simplify (A·B)′ + A using De Morgan and the complement law.
> (A·B)′ = A′ + B′, so A′ + B′ + A = (A + A′) + B′ = 1 + B′ = **1**.

> [!question]- 4. Write a full adder's sum and carry‑out expressions.
> Sum = A ⊕ B ⊕ C. Carry = A·B + C·(A ⊕ B).

> [!question]- 5. Describe the fetch‑decode‑execute cycle.
> **Fetch:** copy the instruction at the address in the PC into the IR, and increment the PC. **Decode:** the control unit works out the operation and fetches any operands. **Execute:** the ALU or other units carry it out, and results go to registers or memory.

> [!question]- 6. Processes A (arrive 0, service 6), B (2, 2), C (3, 4). Give Round Robin (slice 2) finish times.
> A 0–2, B 2–4 (done 4), A 4–6, C 6–8, A 8–10 (done 10), C 10–12 (done 12). Finish: **B 4, A 10, C 12**.
> (At 2, newly arrived B is ahead of the re‑queued A. At 4 the queue is A, C; at 6 it is C, A.)

> [!question]- 7. Write one bash command that appends a long listing of the current directory to `log.txt`.
> `ls -l >> log.txt`

> [!question]- 8. Round 4.86500 to 3 significant figures with truncation and ties to even.
> Truncation **4.86**. Ties to even: the rest is exactly half and 6 is even → **4.86**.

> [!question]- 9. Encode 3141 with 2D check digits (width 2).
> 3 1 | 4 · 4 1 | 5 · columns 7, 2 · corner 9 → **314415729**.

> [!question]- 10. Trace insertion sort on 9, 4, 7, 1 (list after each insert).
> 4 9 7 1 → 4 7 9 1 → 1 4 7 9

> [!question]- 11. Why is quicksort usually preferred to merge sort, and when isn't it?
> It sorts in place with O(n log n) average time. When a guaranteed worst case matters (quicksort can be O(n²)), use merge sort.

> [!question]- 12. Explain packet switching and name the device that forwards packets.
> Messages are split into numbered packets, each routed separately and reassembled at the destination. **Routers** forward them.

## 4. Exam‑day checklist
- [ ] Read the whole paper first.
- [ ] Do the confident questions first.
- [ ] Answer **every** MCQ.
- [ ] Show working on conversions and traces.
- [ ] Cross out anything you don't want marked.
