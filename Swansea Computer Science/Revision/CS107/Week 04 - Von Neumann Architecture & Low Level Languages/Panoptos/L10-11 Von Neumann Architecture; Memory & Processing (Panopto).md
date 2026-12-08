---
module: CS107
week: 4
lecture: 10-11
title: Von Neumann Architecture; Memory & Processing
source: Panopto recording "Lecture 10 + 11" (103 min, Megan), auto-captions
tags: [CS107, CS107/week4, panopto, von-neumann, fetch-decode-execute, memory, storage, parallelism, revision]
---

# L10–11 · Von Neumann Architecture; Memory & Processing (Panopto notes)

> [!summary] In one minute
> Before stored programs, computers like **ENIAC** were reprogrammed by **rewiring**. The **EDVAC report (1945)** described storing **programs and data together in memory**. It's called "von Neumann" only because his name was on the notes: **Eckert & Mauchly** and **Turing** had the idea too. The **von Neumann architecture** has an **input → CPU (Control Unit + ALU + registers) ↔ Memory → output**, all linked by a **bus**. The CPU runs the **fetch–decode–execute cycle** using the **Program Counter (PC)**, **Instruction Register (IR)**, **accumulator** and **data register**. The shared bus creates the **von Neumann bottleneck**, eased by **registers, cache, pipelining, multiple cores**. Part 2 covers **RAM (volatile) vs ROM (non-volatile)**, **HDD** (seek time + latency + transfer), **optical** discs, **SSD** (NAND flash, no moving parts), **word size**, and kinds of **parallelism** (bit, instruction/pipelining, superscalar, **SIMD**, **MIMD**). It ends with a game-spec worked example.

**Lecture notes:** [[L10-11 Von Neumann Architecture; Memory & Processing]] · **Prev:** [[L09 Building Circuits (Panopto)]] · **Next:** [[L12 Introduction to Low Level Languages (Panopto)]] · **Transcript:** [[transcripts/Lecture 10 11|Lecture 10+11 transcript]]

---

## 0. Admin `[00:02]`
- **Year-in-industry students must be enrolled on CS-102** (no credits, a few online sessions) to stay eligible for a placement. Email Megan if you want to switch onto the YINI pathway.

## 1. Recap: full adder, MUX, latch `[02:03]`
- **Full adder trace (A=1, B=0, Cin=1):** XOR(1,0) = 1 → XOR(1, Cin=1) = **sum 0**. AND(1,0) = 0, AND(1,1) = 1 → OR = **carry 1**. So 1 + 0 + 1 = **10₂** ✔
- **A=B=C=1:** XOR(1,1) = 0 → XOR(0,1) = **sum 1**, **carry 1** (= 11₂ = 3).
- **MUX:** control lines **S0=1, S1=0, S2=1 → D5** is connected to the output F. *(YouTube "control unit / multiplexer" walkthroughs are recommended.)*
- **Latch:** two NANDs "holding hands". S = R = 1 holds the value; flipping R resets X to 0. *(The lecturer linked latches to how SSDs store bits.)*

## 2. Why "von Neumann"? (history) `[13:00]`
- **ENIAC (1945):** programmed by **physically moving wires**. It took days to reprogram, with no error messages and a risk of fire. **Jean Bartik** and colleagues were the programmers.
- **John von Neumann** was a Hungarian mathematician who also worked on the Manhattan Project. He was invited to advise on improvements.
- **EDVAC report (1945):** proposed **storing programs in memory**. Von Neumann **took the notes**, so his name went on it. **Eckert & Mauchly** (who built EDVAC) had already proposed it, and **Alan Turing** described it too (the **ACE** computer). *"Names stick because they're the ones that get passed around."*
- The **stored-program concept**: **no real difference between instructions and data in memory**. Fridge analogy: the fridge (memory) holds the food (program), and you take it out to work on it.
- **First stored-program machines:** **Manchester Baby** (**32 words** of storage, now in the Manchester museum), then **EDSAC** (Cambridge, 1949, a few hundred instructions per second). EDVAC itself took **6 years** to run.
- About **99% of computers since 1945** use this architecture. Exceptions: **quantum computers** (qubits), and **GPUs** (many more ALUs).

## 3. The architecture `[22:33]`
```
Input ──► [ CPU: Control Unit (PC, IR) + ALU (+ registers) ] ◄──bus──► Memory ──► Output
```
| Component | Role |
|---|---|
| **Control Unit** | The **conductor of the orchestra**: timing and control signals, tells everything else what to do. Contains the **IR** and **PC** |
| **Instruction Register (IR)** | Holds the instruction **currently being executed** |
| **Program Counter (PC)** | Holds the **address of the next instruction** |
| **ALU** | Arithmetic (add, subtract, multiply) and **logic** (AND/OR/NOT…) on binary |
| **Registers** | Very fast storage **inside the CPU**, accessed in about **1 clock cycle** (main memory takes far longer) |
| **Memory** | Addressed cells, each holding a byte/word. **Address on the left, contents on the right**. Only read or write |
| **Bus** | The shared communication channel (wires, fibre, wireless) between units, controlled by the CU. *(Modern CPUs have dropped the separate "front-side bus".)* |

> [!important] Context problem `[28:50]`
> A memory cell is **just bits**. 00010001 could be **17**, a **signed** integer, an ASCII character, an **instruction**, or **one grey pixel**. The program has to supply the **context**. Mismatched context is also a **security** problem: tweak one byte the program doesn't expect, cause an overflow, and the whole system can go down.

### Harvard architecture `[33:00]`
- **Separate paths (and storage) for instructions and data**. It predates von Neumann; instructions were on punched tape.
- It can fetch an instruction and data **at the same time**, but it's **more costly**.
- Still used in **microcontrollers and embedded devices** (washing machines, traffic lights).

## 4. Fetch–Decode–Execute `[34:58]`
Every program runs on this loop **until HALT** (or power off). Recipe analogy: read a step, understand it, get the ingredients, do it.
1. **Fetch:** the **PC** gives the address → the instruction travels along the bus → into the **IR**. **PC increments.**
2. **Decode:** the CU works out what the instruction means (and whether data is needed from memory). No bus trip.
3. **Execute:** get any data needed (into a data register or the accumulator) → the ALU does the work → write results back if needed.
4. **Repeat.**
- If the PC has nothing, nothing happens (e.g. after "Hello World" finishes).
- **Duplicate IRs** are used in safety-critical systems so you can hot-swap if one fails.

> [!example] Worked example: add two numbers `[41:05]`
> Memory: **100** LOAD 200 · **101** ADD 201 · **102** STORE 202 · **103** HALT · **200** = 45 · **201** = 19 · **202** = empty
> | Cycle | Fetch (PC→IR) | Execute | Accumulator |
> |---|---|---|---|
> | 1 | LOAD 200 (PC→101) | bus trip to 200, put **45** in the accumulator | 45 |
> | 2 | ADD 201 (PC→102) | bus trip to 201, **19** into the data register; ALU adds (no bus) | **64** |
> | 3 | STORE 202 (PC→103) | write the accumulator to **202** | 64 |
> | 4 | HALT | stop | |
> Until STORE runs, **memory hasn't changed**: power off and the result is lost.

## 5. The von Neumann bottleneck `[49:13]`
- Most of the cycle is **waiting for bus trips**. A fast CPU is only as fast as data can reach it (e.g. a fast CPU with an old hard drive).
- **Fixes:**
  - **Registers:** hold **one word**, about 1 cycle, very focused.
  - **Cache:** a **bigger "bin"** of recently used data inside the CPU. Slower than registers but much faster than main memory (which takes hundreds of cycles). GPUs have dedicated caches.
  - **Pipelining and multiple cores:** several control units working at once, which must stay **in sync**.
- Scale today: EDSAC managed hundreds of instructions per second; a modern laptop does **billions**. Speed, size, price and power have exploded, but **the process is the same as in the 1940s**.

---

## 6. Reading a computer spec `[63:38]`
**Processor**
- **Cores** = how many things it can do at once (more is better).
- **Clock speed (GHz)** = fetch-decode-execute **cycles per second**. 4.7 GHz = **4.7 billion** cycles per second.
- Intel vs AMD: the same advertised cores and GHz can perform differently, because the overall architecture matters.
- **Cache size** helps beat the bottleneck.

**RAM:** size, and speed (DDR generation). **Secondary storage:** size and speed. **SSD = faster boot and loading.**

## 7. Types of memory `[73:45]`
| | RAM | ROM |
|---|---|---|
| Access | read **and write** | **read only** |
| Volatility | **volatile**: loses contents without power (unsaved document lost in a power cut) | **non-volatile**: keeps contents |
| Random access? | yes | **also yes** (the name is misleading) |
- **Main memory** = what the CPU accesses (RAM). **Secondary memory** = backup/long-term (HDD, SSD, optical).

### Magnetic hard disk (HDD) `[75:53]`
- **Platters** coated in magnetic material, spinning at thousands of RPM. **Read/write heads** on an arm **hover just above** the surface (one per surface) and move together.
- **Track** = a ring. **Sector** = a fixed-size piece of a track (traditionally **512 bytes**, now about **4 KB**). **Block** = the minimum unit read: **to read 1 byte you read the whole block**.
- **Access time = seek time** (move the arm to the track) + **latency** (rotate the sector under the head) + **transfer time** (read it).
- Milliseconds per access is **enormous** compared with a 4.7 GHz CPU, so HDDs are now rarely used. Dropping one can destroy the data.

### Optical discs `[80:00]`
- **CD → DVD → Blu-ray**, read by a **laser** along a **spiral track** (like vinyl) but with random access (you can skip tracks).
- **Blu-ray** uses a **blue laser** (shorter wavelength), so it holds **more data**.

### Solid-state drive (SSD) `[82:01]`
- **Flash memory**: **NAND memory chips** + a controller + a cache chip + an interface connector.
- **Non-volatile** (keeps data without power), **no moving parts**, so it's **faster, quieter and survives being dropped**.

## 8. Parallelism `[84:01]`
Analogy: one supermarket till vs several. But **one egg can't be cracked faster by more people**: whether parallelism helps depends on the problem.
| Level | Idea | Analogy / example |
|---|---|---|
| **Bit-level** | Wider **word size**: an 8-bit CPU needs **2 operations** for a 16-bit value, a 16-bit CPU needs 1 | |
| **Instruction-level: pipelining** | Overlap the stages of consecutive instructions | **Laundry**: wash load 2 while load 1 dries |
| **Superscalar** | Multiple execution units run several instructions at once | **Motorway lanes** |
| **Data-level: SIMD** | **Single Instruction, Multiple Data** | Apply one marking formula to every exam script; **graphics** on every pixel |
| **Task-level: MIMD** | **Multiple Instructions, Multiple Data** (multi-core). **The most common today** | Browser + Instagram + music at once; **Google** serving everyone |

**Word size** = the **width of a register**: how much the ALU handles and the bus carries per cycle, and it **limits addressable memory**. **32-bit addresses max out at 4 GB**, which is why we moved to **64-bit** (32-bit games run on 64-bit machines, but not the reverse).

## 9. Worked example: can the PC run the game? `[96:28]`
- **30 fps → about 33 ms per frame. 60 fps → about 16 ms per frame.**
- At 4.7 GHz, 16 ms is about **75 million cycles** for physics, enemies, sound, autosave… and the shared bus and memory access all eat into it. If they're too slow, **frames drop**.
- About **3.7 million pixels per frame**, so SIMD on the GPU matters. **VRAM** was what let the lecturer down (only 4 GB).
- Bad **optimisation** (e.g. *Star Wars Jedi: Survivor* at launch) can drop frames on *any* hardware.
- Compare the spec sheet: CPU (i5/Ryzen 5 minimum), RAM 16 GB, SSD 120 GB, OS, VRAM.

## Quick self-test
1. Who really originated the stored-program idea? → **Eckert & Mauchly (EDVAC), Turing (ACE).** Von Neumann wrote up the report.
2. PC vs IR? → **PC = address of the next instruction. IR = the current instruction.**
3. What are the three steps of the cycle? → **Fetch, decode, execute** (repeat until HALT)
4. What is the von Neumann bottleneck? → **The CPU waits on the shared bus to memory.** Fixes: **registers, cache, pipelining, cores**
5. Register vs cache? → **Register holds one word in about 1 cycle. Cache is bigger and slightly slower, but much faster than RAM.**
6. Harvard vs von Neumann? → **Separate instruction and data paths vs a shared one.**
7. RAM vs ROM? → **Volatile read/write vs non-volatile read-only** (both random access).
8. HDD access time = ? → **Seek + latency (rotation) + transfer**
9. SIMD example? → **Graphics: the same operation on every pixel.**
10. Why can't 32-bit address more than 4 GB? → **2³² bytes = 4 GB**
