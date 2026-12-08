---
module: CS107
week: 4
lecture: 10-11
title: Von Neumann Architecture; Memory & Processing
sources: [Lecture 10 & 11 slides (Canvas)]
tags: [CS107, CS107/week4, von-neumann, fetch-decode-execute, memory, storage, parallelism, revision]
---

# L10–11 · Von Neumann Architecture; Memory & Processing

> [!summary] In one minute
> A **stored‑program computer** keeps **instructions and data in the same memory**. The **von Neumann architecture** has five parts: **input, output, memory, ALU and control unit** (ALU + CU = **CPU**), linked by a shared **bus**. The CPU runs the **fetch → decode → (read memory) → execute** cycle, using the **program counter (PC)** and **instruction register (IR)**. Sharing one bus causes the **von Neumann bottleneck**, which **cache, pipelining, split caches (Harvard) and multiple cores** work around. **RAM is volatile, ROM isn't.** **Secondary storage** includes magnetic disks (track/sector/cylinder, **access time = seek + latency**), optical discs and **SSDs**. Parallelism comes at four levels: **bit, instruction, data (SIMD) and task (MIMD)**.

**Module:** [[CS107 Overview]] · **Prev:** [[L09 Building Circuits]] · **Next:** [[L12 Introduction to Low Level Languages]] · **Practice:** [[CS107 W04 Practice - Architectures]]

---

# Part 1 · Von Neumann architecture (L10)

## 1. Before stored programs
- **ENIAC (1945)** was programmed by **setting switches and plugging cables**, which took days per problem. Kay McNulty and Jean Bartik planned the wiring by hand.
- **John von Neumann** (1903–57) was a Hungarian‑born mathematician at Princeton who joined the ENIAC team in 1944.
- His **"First Draft of a Report on the EDVAC" (June 1945)** set out the key idea: **one memory holds instructions and data, so a program is just numbers**. It described five parts: memory, arithmetic unit, control, input and output.
- **Credit is shared.** Eckert and Mauchly (ENIAC's builders) had already proposed stored programs. **Turing's 1936** universal machine treated program and data as the same, and his **1945 ACE report** described a stored‑program computer in detail. Only von Neumann's name was on the draft.

## 2. The first stored‑program machines
| Machine | Year | Note |
|---|---|---|
| **Manchester Baby** | 21 June 1948 | **First program run from memory** (32 words) |
| **EDSAC** (Cambridge) | 1949 | First to do real work for other researchers |
| **EDVAC** | 1951 | Ran six years after the report |

## 3. The five components
| Component | Role |
|---|---|
| **Input device** | gets data into the machine |
| **Output device** | gets results out |
| **Memory** | cells with **unique addresses** (usually byte‑addressable), holding **both instructions and data** |
| **ALU** (arithmetic/logic unit) | does arithmetic (+, ×) and logic (AND, OR, NOT). Has a few fast **registers** |
| **Control unit** | the "organising force". Sends **timing and control signals** and holds the **PC** and **IR** |

- **CPU = control unit + ALU**, plus extra registers and **cache**.
- **Program counter (PC):** the **address of the next** instruction.
- **Instruction register (IR):** the instruction **currently being executed**.
- **Register:** a named store inside the processor, built from latches, that holds a word.
- **Bus:** the communication system between CPU, memory and peripherals (the physical medium plus protocols). The **front‑side bus** connects CPU and main memory and moves one word at a time.

### One byte, many meanings
Address 11111110 holds 01000110. It could be:
- **70** (unsigned)
- **'F'** (ASCII)
- an **instruction**
- a **grey pixel**

**Only context decides.** Memory doesn't record what a pattern "is".

## 4. Von Neumann vs Harvard
| Von Neumann | Harvard |
|---|---|
| One memory and **one shared bus** for instructions and data | **Separate** instruction and data memories and paths |
| Can't fetch an instruction and data at the same time, which is the **bottleneck** | Can fetch both at once |
| Programs can be treated as data | Two memories to build. Programs can't rewrite themselves |
| Most general‑purpose computers | Harvard Mark I (1944), **microcontrollers**, and the **split I/D caches** inside modern CPUs |

## 5. The fetch‑decode‑execute cycle
1. **Fetch:** get the instruction at the address in the **PC**, put it in the **IR**, and **increment the PC**. (The PC already points to the *next* instruction while the IR holds the current one.)
2. **Decode:** the control unit interprets the IR's bit pattern as an **operation + operand**.
3. **Read memory (if needed):** fetch any data the instruction refers to by address.
4. **Execute:** the CU signals the functional units (such as the ALU) to carry it out.
5. **Repeat.**

### Worked trace: add two numbers in memory
Program at 100–103: `LOAD 200`, `ADD 201`, `STORE 202`, `HALT`. Memory: [200] = 45, [201] = 19.

| Step | Action | Bus trip? | PC | IR | Accumulator |
|---|---|---|---|---|---|
| 1 | Fetch LOAD 200 | 1 (instruction) | 101 | LOAD 200 | – |
| 2 | Decode | – | 101 | LOAD 200 | – |
| 3 | Execute: read [200] = 45 | 2 (data) | 101 | LOAD 200 | 45 |
| 4 | Fetch ADD 201 | 3 | 102 | ADD 201 | 45 |
| 5 | Decode, read [201] = 19 | 4 | 102 | ADD 201 | 45 |
| 6 | Execute: ALU adds | – | 102 | ADD 201 | **64** |
| 7 | Fetch STORE 202 and write 64 to [202] | 5, 6 | 103 | STORE 202 | 64 |
| 8 | Fetch HALT and stop | 7 | 104 | HALT | 64 |

**One addition took seven bus trips** (4 instructions + 3 data). The CPU spent most of its time **waiting on the bus**.

## 6. Getting around the bottleneck
- **Cache:** small, fast memory next to the CPU holding **copies** of recently used memory. It holds thousands of words and takes a few cycles to access. **Registers** hold one word each (a few dozen of them) and are accessed immediately. **Main memory** takes hundreds of cycles.
- **Separate instruction and data caches:** Harvard ideas inside a von Neumann machine.
- **Pipelining:** fetch the next instruction while the current one executes.
- **Multiple cores**, each with its own cache.
- **Not every machine is von Neumann:** **GPUs** run thousands of small arithmetic units at once, and **quantum** computers use qubits and interference.

---

# Part 2 · Memory and processing (L11)

## 7. Reading a spec sheet
Key items: **processor, RAM, storage, graphics card, ports**.
- **Processor:** more **cores** means more parallel work. Clock speed in **GHz** is fetch‑decode‑execute cycles per second (billions). **Cache size** is the fast memory near the CPU. (This is the CU + ALU.)
- **RAM:** the main memory the bus reaches on every fetch. **Size** limits how much can run at once, and **speed** is read/write rate.
- **Storage:** secondary memory. Consider **size, speed and type** (SSD vs HDD).

## 8. Types of memory
| RAM | ROM |
|---|---|
| Random Access Memory: **read and write** | Read Only Memory: **read only** |
| **Volatile**: lost when power is removed | **Non‑volatile**: values are hard‑coded |
| holds running programs and data | holds **start‑up code** |

- **Main (primary) memory:** **directly accessed by the CPU** and very fast. Holds active programs and data.
- **Secondary memory:** longer‑term, non‑active storage (magnetic disk, optical disc, SSD).
- **Memory hierarchy** (fastest and most expensive per byte first): **registers → cache → RAM → SSD → magnetic disk**. Data has to reach RAM before it can be processed.

## 9. Magnetic disks
| Term | Meaning |
|---|---|
| **Track** | circular path on the surface where data is stored |
| **Sector** | a subdivision of a track holding a fixed amount of data |
| **Block** | a chunk of data identified by track + sector |
| **Cylinder** | the set of matching tracks across **all** platters |
| Spindle | the shaft spinning all the platters together |
| Read/write head | one per surface. Magnetises to write and senses to read |
| Arm | moves the heads in and out |

> ⚠️ The slides call the **block** the minimal storage unit, but the Worksheet 4 answer key matches **sector** to "minimal storage unit, portion of path around the disk". Know both definitions.

**Timing**
- **Seek time:** move the head to the right **track**.
- **Latency (rotational delay):** wait for the **sector** to spin under the head.
- **Access time = seek time + latency.**
- **Transfer rate:** how fast data moves from disk to memory.

## 10. Optical discs and SSDs
- **CD:** a laser reads data stored optically along a **spiral track**. **DVD:** higher capacity (audio and video). **Blu‑ray:** a **blue laser** gives higher capacity still.
- **SSD:** stores data in **integrated circuits (flash memory)**. **Non‑volatile, no moving parts**, so it's **faster, quieter and shock‑resistant**. Access time doesn't depend on where the data sits.

## 11. Parallelism
| Level | Idea | Example |
|---|---|---|
| **Bit‑level** | a larger **word size** processes more bits per operation | a 16‑bit value needs 2 operations on an 8‑bit CPU but 1 on a 16‑bit CPU |
| **Instruction‑level** | **pipelining** (overlap the stages of consecutive instructions) and **superscalar** (several execution units, so several instructions per cycle) | fetch the next instruction while decoding the current one |
| **Data‑level (SIMD)** | **one instruction applied to many data items** at once | averaging every student's grades in parallel. **GPUs** |
| **Task‑level (MIMD)** | **different tasks** run at the same time, on the same or different data | different users' Google searches. **Multiple cores** |

- **Word size:** the number of bits the processor handles as one unit (the width of registers, ALU and data bus). It sets how much data each instruction moves, the largest native value and the addressable memory.

## 12. Putting it together: a game at 60 fps
- 60 fps gives **about 16 ms per frame** (30 fps gives 33 ms).
- A 4.7 GHz core does about **75 million cycles in 16 ms**, shared between game logic, physics and AI. Each instruction takes at least one cycle.
- The **GPU** handles about **3.7 million pixels per frame at 1440p** using data‑level parallelism.
- Instructions and data share the bus, so **memory transfers limit throughput**.

---

## ⚠️ Common mistakes
- Saying the PC holds the **current** instruction. It holds the **address of the next** one, and the IR holds the current one.
- Getting the formula backwards. **Access = seek + latency**, not "seek = access + latency".
- Calling ROM volatile. **RAM is volatile.**
- Confusing **cache** (automatic copies of memory) with **registers** (named working storage).
- Thinking von Neumann invented the stored‑program idea alone.
- Listing "user‑level" as a type of parallelism. The four are **bit, instruction, data and task**.

## 🔗 Related
- [[L09 Building Circuits]]: registers are built from latches, the ALU from adders
- [[L12 Introduction to Low Level Languages]]: the instructions being fetched
- [[L13-14 Assembly Language; Little Man Computer]]
- [[L15 Operating Systems]]: managing memory and the CPU

---

## 🃏 Flashcards
#flashcards/CS107/architecture

Stored‑program concept?::Instructions and data are stored together in the same memory, so a program is just data
Five components of the von Neumann architecture?::Input, output, memory, ALU, control unit
What is the CPU made of?::The control unit and the ALU (plus registers and cache)
What does the program counter hold?::The address of the next instruction to fetch
What does the instruction register hold?::The instruction currently being decoded/executed
Steps of the instruction cycle?::Fetch, decode, read memory (if needed), execute, repeat
What's the von Neumann bottleneck?::Instructions and data share one bus, so they can't be fetched at the same time and the CPU waits on memory
Name four ways to reduce the bottleneck::Cache, pipelining, separate instruction/data caches, multiple cores
Harvard architecture?::Separate memories and paths for instructions and data, so both can be fetched at once
First machine to run a program from memory?::The Manchester Baby, 21 June 1948
Who wrote the 1945 EDVAC report?::John von Neumann (though the ideas were shared with Eckert, Mauchly and Turing)
RAM vs ROM?::RAM is read/write and volatile. ROM is read‑only and non‑volatile (start‑up code)
Main vs secondary memory?::Main is directly accessed by the CPU (active data). Secondary is long‑term non‑active storage
Access time formula?::Seek time + latency (rotational delay)
Seek time?::Time to move the read/write head over the correct track
Latency (disk)?::Time for the correct sector to rotate under the head
Cylinder?::The set of matching concentric tracks across all platters
Why are SSDs faster than HDDs?::No moving parts. Flash memory in integrated circuits, so no seek or rotation
Four levels of parallelism?::Bit, instruction, data (SIMD), task (MIMD)
Pipelining vs superscalar?::Pipelining overlaps stages of consecutive instructions. Superscalar has several execution units so several instructions run per cycle
What does GHz measure for a CPU?::Billions of clock cycles per second (caps instructions per second)

---

## ✍️ Self‑test
> [!question]- Q1. Describe the fetch‑decode‑execute cycle, mentioning the PC and IR.
> **Fetch:** read the instruction at the address in the PC into the IR, then increment the PC. **Decode:** the CU interprets the IR. **Read memory:** fetch any operand data if needed. **Execute:** the CU signals the ALU and other units to carry it out. Then repeat.

> [!question]- Q2. After fetching the instruction at address 300, what do the PC and IR contain?
> **IR** holds the instruction from 300. **PC** is **301** (or the next instruction address).

> [!question]- Q3. True or false: seek time = access time + latency.
> **False.** Access time = seek time + latency.

> [!question]- Q4. What does the byte 01000001 mean?
> It depends on context. It could be 65 (unsigned), 'A' (ASCII), an instruction or a pixel value. Memory doesn't store the type.

> [!question]- Q5. Why is a cache faster than RAM, and why isn't everything stored in cache?
> It's physically close to the CPU and uses faster technology. But it's **expensive per byte**, so it's kept small.

> [!question]- Q6. Classify each: (a) a GPU shading every pixel, (b) a 64‑bit CPU adding 64‑bit numbers in one go, (c) a web server handling many users on different cores, (d) overlapping fetch and decode.
> (a) **Data‑level/SIMD**, (b) **bit‑level**, (c) **task‑level/MIMD**, (d) **instruction‑level (pipelining)**.

> [!question]- Q7. Why do microcontrollers often use the Harvard architecture?
> Separate instruction and data paths allow simultaneous fetches, so they're fast and predictable. Their programs are fixed and don't need to modify themselves.

> [!question]- Q8. How many bus trips does LOAD/ADD/STORE/HALT take, and what does that show?
> **Seven** (four instruction fetches + three data transfers). Most of the time goes on memory traffic, not computing, which is the **von Neumann bottleneck**.
