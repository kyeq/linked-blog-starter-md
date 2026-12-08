---
module: CS107
week: 6
lecture: 16-17
title: CPU Scheduling; Files, Directories & Systems
sources: [Lecture 16 & 17 slides (vault/Canvas), Worksheet 6 solutions (Canvas)]
tags: [CS107, CS107/week6, scheduling, memory-management, file-systems, revision]
---

# L16-17 · CPU Scheduling; Memory Management; Files, Directories & File Systems

> [!summary] In one minute
> **CPU scheduling** decides which Ready process gets the CPU next. Schedulers are **non‑pre‑emptive** (a process keeps the CPU until it finishes or blocks) or **pre‑emptive** (the OS can take the CPU away). The three algorithms are **FCFS**, **SJN** and **Round Robin**, compared by **turnaround time** (finish − arrival) and **% delay**. **Memory management** maps **logical addresses** to **physical addresses** (physical = **base + logical**, checked against a **bounds** register), using single contiguous memory, **fixed** or **dynamic partitions** (chosen by **first / next / best / worst fit**), or **paging** (pages → frames, demand paging, virtual memory, thrashing). A **file system** organises files into a **directory tree** reached by **absolute** or **relative paths**, and stores files on disk using **contiguous**, **chained (linked)** or **indexed** allocation.

**Module:** [[CS107 Overview]] · **Prev:** [[L15 Operating Systems]] · **Next:** [[L19-20 Introduction to Shell; Working with Files]] · **Practice:** [[CS107 W06 Practice - Operating Systems]]

---

## Part A · CPU scheduling (L16)

### 1. Pre‑emptive vs non‑pre‑emptive
| | Non‑pre‑emptive | Pre‑emptive |
|---|---|---|
| When does a process lose the CPU? | Only when it **finishes** or **blocks** (e.g. waits for I/O) | The OS can **interrupt** it at any time (e.g. a time slice runs out) |
| Examples | FCFS, SJN | Round Robin |

### 2. Measuring a scheduler
- **Service time:** how much CPU time the process needs.
- **Turnaround time** = **finish time − arrival time**. This is the time from arriving in the Ready state to finishing.
- **% delay** = (turnaround − service) ÷ service × 100. It measures how much longer than necessary the process took.
- **Processor utilisation:** the fraction of time the CPU is doing useful work.
- Average turnaround time is the usual way to compare algorithms.

### 3. The three algorithms
| Algorithm | Rule | Pre‑emptive? | Pros | Cons |
|---|---|---|---|---|
| **FCFS** (First Come First Served) | Run processes in **arrival order** | No | Simple and fair in order | Short jobs get stuck behind long ones (big % delay) |
| **SJN** (Shortest Job Next) | When the CPU is free, pick the arrived process with the **smallest service time** | No | **Optimal average turnaround** | Needs to know service times in advance. Long jobs can **starve** |
| **RR** (Round Robin) | Each process gets a **time slice** (quantum), then goes to the **back of the queue** | **Yes** | Fair and responsive, good for timesharing | Context‑switch overhead. Performance depends on slice size |

> [!tip] Time slice size
> If the slice is too big, RR behaves like FCFS. If it is too small, the CPU spends most of its time on context switches.

### 4. Worked example (Worksheet 6.1)
| Process | Arrival | Service |
|---|---|---|
| P1 | 0 | 10 |
| P2 | 20 | 10 |
| P3 | 0 | 50 |
| P4 | 10 | 20 |

**FCFS:** P1 0→10, P3 10→60, P4 60→80, P2 80→90
```
|P1|-------P3--------|---P4---|P2|
0  10               60       80  90
```
Turnaround: P1 10, P3 60, P4 70, P2 70 → **average 52.5**.

**SJN:**
- At t=0, P1 (10) and P3 (50) have arrived, so P1 runs 0→10.
- At t=10, P3 (50) and P4 (20) are waiting, so P4 runs 10→30.
- At t=30, P2 (10) has arrived and is shortest, so P2 runs 30→40.
- P3 runs 40→90.

Turnaround: P1 10, P4 20, P2 20, P3 90 → **average 35**, the best of the three.

**Round Robin (slice 10):**
```
|P1|P3|P4|P2|P3|P4|P3|P3|P3|
0  10 20 30 40 50 60 70 80 90
```
First starts: P1 0, P3 10, P4 20, P2 30. Finishes: P1 10, P2 40, P4 60, P3 90.
Turnaround: P1 10, P2 20, P4 50, P3 90 → **average 42.5**.

> [!example] % delay for P2 under FCFS
> Turnaround 70, service 10 → (70 − 10)/10 × 100 = **600 %**. P2 is a short job stuck behind long ones, which is exactly FCFS's weakness.

---

## Part B · Memory management (L16)

### 5. Logical vs physical addresses
- A **logical address** is relative to the start of the program (as if it were loaded at 0).
- A **physical address** is the real location in main memory.
- **Address binding:** physical = **base register + logical address**.
- The **bounds register** holds the program's size. If logical ≥ bounds, the access is outside the program and is refused, which **protects** other programs.

### 6. Techniques
| Technique | Idea | Problem |
|---|---|---|
| **Single contiguous** | One program in memory alongside the OS | No multiprogramming |
| **Fixed partitions** | Memory divided into partitions of set sizes **before** programs load | **Internal fragmentation** (wasted space inside a partition) |
| **Dynamic partitions** | Partitions are created to fit each program as it loads | **External fragmentation** (lots of small gaps between partitions). Fix by **compaction** |
| **Paging** | Program split into fixed‑size **pages**, memory into equal **frames** (e.g. 4 KB). Pages can go in any free frame | Page‑table overhead. Thrashing if too few frames |

### 7. Choosing a partition
| Rule | Picks | Issue |
|---|---|---|
| **First fit** | The **first** partition big enough | Fast, but can waste a big partition on a small job |
| **Next fit** | Like first fit but continues from **where the last search stopped** | Spreads allocations around |
| **Best fit** | The **smallest** partition big enough | Least waste per job, but leaves tiny unusable gaps and must search everything |
| **Worst fit** | The **largest** partition | Leaves big leftover gaps that can still be used. Uses up large partitions |

### 8. Paging vocabulary
- **Page management table (PMT):** maps each page of a process to the frame holding it.
- **Logical address in paging** = (page number, offset). Physical = frame start + offset.
- **Demand paging:** a page is loaded only **when it is needed**.
- **Page swap:** moving a page out to disk to make room for another.
- **Virtual memory:** because not all pages need to be in memory, a program can be **larger than physical memory**.
- **Thrashing:** constant page swapping, so the system spends its time swapping instead of computing.

---

## Part C · Files, directories & file systems (L17)

### 9. Files
- **File:** a named collection of related data stored on secondary storage.
- **File system:** the OS's logical view of files and how they are organised and stored.
- **Directory (folder):** a named group of files.
- **Text file:** bytes are characters (ASCII/Unicode). **Binary file:** bytes have a format defined by the program (images, executables).
- **File type** is often shown by the **extension** (`.txt`, `.java`, `.jpg`). The extension is a convention, not a guarantee.
- **Metadata:** name, type, size, location, owner, permissions, timestamps.
- **File operations:** create, delete, open, close, read, write, reposition, append, truncate, rename, copy.

### 10. Access
- **Sequential access:** read in order from the start, like a tape.
- **Direct (random) access:** jump straight to a logical record by number.
- **Unix protection:** read/write/execute permissions for **owner**, **group** and **world (others)**, e.g. `rwxr-x---`.

### 11. Directory trees and paths
- The **root** directory is the top of the tree. Every other directory has a **parent**. A directory inside another is a **subdirectory**.
- The **working (current) directory** is where you are now.
- `.` means the current directory and `..` means the parent.
- An **absolute path** starts at the root: `C:\Users\Kye\csc101\proj1.java` or `/home/kye/csc101/proj1.java`.
- A **relative path** starts at the working directory: `..\csc101\proj1.java`.

### 12. Storing files on disk
| Allocation | How | + | − |
|---|---|---|---|
| **Contiguous** | Each file occupies **consecutive blocks** | Fast sequential and direct access | External fragmentation. Hard to grow a file |
| **Chained (linked)** | Each block holds a **pointer to the next** | No fragmentation. Easy to grow | Direct access is slow (must follow the chain). A broken pointer loses the rest |
| **Indexed** | An **index block** lists all of a file's blocks | Fast direct access, no fragmentation | Extra space for the index |

- Free space is tracked with a **free list** or a **bitmap** (one bit per block).
- **Deleting a file** usually only **marks its blocks as free**. The data stays until overwritten, which is why "deleted" files can be recovered.

### 13. Real file systems
| System | Allocation style |
|---|---|
| **FAT** (File Allocation Table) | **Chaining**, with the chain stored in a table |
| **Unix inodes** | **Indexed** |
| **NTFS** | **Master File Table** (MFT) records |
| **CDs/DVDs** | **Contiguous** (files are written once) |

---

## ⚠️ Common mistakes
- Turnaround is **finish − arrival**, not finish − start. A process that arrives at 20 and finishes at 40 has turnaround 20.
- In SJN you can only choose from processes that **have already arrived**.
- In RR, a newly arrived process joins the queue. Be consistent and check your timeline adds up to the total service time.
- **Internal** fragmentation belongs to **fixed** partitions and paging (waste inside). **External** belongs to **dynamic** partitions and contiguous file allocation (gaps between).
- Best fit means the **smallest that fits**, not the closest size overall.
- Relative paths are relative to the **working directory**, not the root.

## 🔗 Related
- [[L15 Operating Systems]] for process states and context switches.
- [[L10-11 Von Neumann Architecture; Memory & Processing]] for memory, disks, blocks and sectors.
- [[L19-20 Introduction to Shell; Working with Files]] for navigating directory trees with `cd`, `ls` and paths.
- [[CS107 W06 Practice - Operating Systems]]

---

## 🃏 Flashcards
#flashcards/CS107/operating-systems

Non‑pre‑emptive vs pre‑emptive scheduling?::Non‑pre‑emptive: a process keeps the CPU until it finishes or blocks. Pre‑emptive: the OS can take the CPU away (e.g. when a time slice ends)
Turnaround time?::Finish time − arrival time
% delay formula?::(turnaround − service) ÷ service × 100
FCFS rule?::Run processes in arrival order (non‑pre‑emptive)
SJN rule?::Run the arrived process with the shortest service time next (non‑pre‑emptive)
Which algorithm gives optimal average turnaround?::Shortest Job Next
Main problem with SJN?::Needs service times in advance; long jobs can starve
Round Robin rule?::Each process gets a time slice, then goes to the back of the queue (pre‑emptive)
Effect of too large / too small an RR time slice?::Too large → behaves like FCFS. Too small → too much context‑switch overhead
Logical → physical address?::Physical = base register + logical address
Purpose of the bounds register?::Holds the program's size so accesses outside the program are refused (protection)
Internal fragmentation?::Wasted space inside an allocated partition (fixed partitions, paging)
External fragmentation?::Free memory split into gaps too small to use (dynamic partitions). Fixed by compaction
First fit / next fit / best fit / worst fit?::First big‑enough / first big‑enough after last position / smallest big‑enough / largest
Page vs frame?::A page is a fixed‑size piece of a program. A frame is an equal‑size piece of memory that holds a page
Demand paging?::Load a page only when it is needed
Virtual memory?::Programs can be larger than physical memory because only needed pages are in memory
Thrashing?::Constant page swapping so little useful work gets done
Text vs binary file?::Text: bytes are characters. Binary: bytes follow a program‑defined format
Sequential vs direct access?::Sequential: read in order from the start. Direct: jump straight to any record
Unix permission classes?::Owner, group, world (others), each with read/write/execute
`.` and `..`?::Current directory and parent directory
Absolute vs relative path?::Absolute starts at the root. Relative starts at the working directory
Contiguous, chained, indexed allocation?::Consecutive blocks / each block points to the next / an index block lists all blocks
Which allocation is FAT? Unix inodes?::FAT = chained (via a table). Inodes = indexed
What happens to data when a file is deleted?::Its blocks are just marked free; the data stays until overwritten

---

## ✍️ Self‑test
> [!question]- Q1. Processes A (arrive 0, service 8), B (arrive 1, service 4), C (arrive 2, service 2). Give the FCFS and SJN finish times and average turnaround.
> **FCFS:** A 0→8, B 8→12, C 12→14. Turnaround 8, 11, 12 → average **10.33**.
> **SJN:** A 0→8 (only A had arrived at 0). Then C (2) before B (4): C 8→10, B 10→14. Turnaround A 8, C 8, B 13 → average **9.67**.

> [!question]- Q2. Why is Round Robin suited to timesharing systems?
> Every process gets the CPU regularly, so every user sees a quick response. It is pre‑emptive, so one long job cannot hog the CPU.

> [!question]- Q3. A program has base 3000 and bounds 500. What physical address does logical address 120 map to? What about logical 650?
> 120 → 3000 + 120 = **3120**. 650 ≥ 500, so it is **outside the bounds and refused**.

> [!question]- Q4. Free partitions are 100, 500, 200, 300, 600 (in order). Where does a request of 212 go under first, best and worst fit?
> First fit: **500**. Best fit: **300**. Worst fit: **600**.

> [!question]- Q5. Explain thrashing and why it happens.
> Too few frames for the pages a process actively uses, so pages are constantly swapped out and straight back in. The CPU spends its time waiting on swaps instead of doing work.

> [!question]- Q6. Working directory is `C:\Users\Kye\cs107`. Give the absolute path of `..\cs128\Main.java`.
> `C:\Users\Kye\cs128\Main.java`

> [!question]- Q7. Why is direct access slow with chained allocation?
> To reach block n you must follow the pointers from block 1 to n, because there is no index of where each block is.

> [!question]- Q8. Why can "deleted" files often be recovered?
> Deleting only marks the file's blocks as free in the free list or bitmap. The data stays on disk until new data overwrites it.
