---
module: CS107
week: 4
type: practice
sources: [Worksheet 4 – Architectures (+ solutions)]
tags: [CS107, CS107/week4, practice]
---

# W04 Practice · Architectures

Based on **Worksheet 4**.
Notes: [[L10-11 Von Neumann Architecture; Memory & Processing]] · [[L12 Introduction to Low Level Languages]]

> [!question]- 1. Describe the fetch‑decode‑execute cycle.
> **Fetch:** get the instruction from the address in the **program counter**, place it in the **instruction register**, and update the PC to the next address.
> **Decode:** the IR contents are interpreted into operations for the hardware.
> **Read from memory (optional):** if the addressing mode isn't immediate, fetch the data from the address given.
> **Execute:** the **control unit** sends control signals to functional units (such as the **ALU**).
> **Repeat.**

> [!question]- 2. Draw the von Neumann architecture and describe each component.
> - **Input device:** lets users enter information.
> - **Output device:** lets users receive information.
> - **CPU:** houses the **control unit** and **ALU**.
> - **Control unit:** times signals and sends control signals to execute instructions.
> - **ALU:** performs arithmetic and logic.
> - **Memory unit:** storage locations. **There's no distinction between instructions and data.**
> - (They're connected by a **bus**.)

> [!question]- 3. Match each disk term to its description: track, block, cylinder, sector.
> - **Track:** the path on the disk surface where data is stored.
> - **Block:** a chunk of data on disk.
> - **Cylinder:** a set of concentric paths across multiple disks.
> - **Sector:** the minimal storage unit, a portion of a path around the disk.

> [!question]- 4. True or false: seek time = access time + latency.
> **False.** Access time = seek time + latency.

> [!question]- 5. Which of RAM and ROM is volatile?
> **RAM**

> [!question]- 6. What is the purpose of the program counter?
> It points to the **memory address of the next instruction** to be fetched.

> [!question]- 7. Which is NOT one of the four approaches to parallelism: instruction‑level, user‑level, task‑level, bit‑level, data‑level?
> **User‑level**

## Extra drill
> [!question]- 8. Trace PC, IR and A for this program starting at address 0: `C0 0003` / `60 0004` / `00`.
> After fetch 1: PC=3, IR=C00003. After execute: A=3.
> After fetch 2: PC=6, IR=600004. After execute: A=7.
> After fetch 3: PC=7, IR=00, and it stops.

> [!question]- 9. A disk has a 4 ms average seek time and spins at 7,500 rpm. What's the average access time?
> One rotation = 60/7500 s = 8 ms. Average latency is half a rotation = **4 ms**. Access ≈ 4 + 4 = **8 ms**.

> [!question]- 10. Give one reason modern CPUs have split instruction and data caches.
> Instructions and data can be fetched at the **same time**, which eases the von Neumann bottleneck (a Harvard idea inside a von Neumann machine).

## Challenge
Annotate your von Neumann diagram to show how signals and data move during each stage of the cycle: **PC → address bus → memory → data bus → IR → CU → ALU/registers → (memory)**.
