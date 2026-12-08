---
module: CS107
week: 6
lecture: 16-17
title: CPU Scheduling; Files, Directories & Systems
source: Panopto recording "L16+L17" (88 min, Megan), auto-captions
tags: [CS107, CS107/week6, panopto, cpu-scheduling, memory-management, paging, file-systems, revision]
---

# L16–17 · CPU Scheduling; Files, Directories & Systems (Panopto notes)

> [!summary] In one minute
> **CPU scheduling** decides which ready process runs next. **Non-pre-emptive:** **FCFS** (simple, but long jobs delay everyone) and **SJN / shortest job next** (lowest average turnaround, but needs time estimates and can starve big jobs). **Pre-emptive:** **Round Robin** (fixed **time slice**, fair, but context switches cost time). Metrics: **turnaround = finish − arrival**, **% delay = (turnaround − service) ÷ service × 100**. **Memory management:** **physical address = base + logical address**. Single contiguous, then **partitions** (fixed/dynamic, with **base & bound** registers, chosen by **first/next/best/worst fit**), then **paging** (pages = frames, e.g. 4 KB, tracked in a **page table**). **Files:** text vs binary, extensions, operations, **sequential vs direct access**, **Unix permissions (owner/group/others)**, **directory trees**, **absolute vs relative paths** (`..`). **Disk allocation:** **contiguous / chained (linked) / indexed**.

**Lecture notes:** [[L16-17 CPU Scheduling; Files, Directories & Systems]] · **Prev:** [[L15 Operating Systems (Panopto)]] · **Next:** [[L19-20 Introduction to Shell; Working with Files (Panopto)]] · **Transcript:** [[transcripts/L16 L17|L16+L17 transcript]]

---

## 0. Admin `[00:00]`
- If all the content is finished (it was), **Friday's lecture becomes a revision session**. Labs still run.
- **CW1 quiz:** if submission glitches, back out and re-enter. The lecturer confirmed submissions arrive.

## 1. OS recap `[02:04]`
- **Application software** (for users) vs **system software** (runs the machine). This lecture is about system software: managing **memory and processor time**.
- **Process** = a program **in execution**. It can be **created, terminated, suspended**, and it waits in **queues**.

## 2. CPU scheduling `[04:08]`
- Assume **one processor**: many processes are *ready*, only one *runs*.
- **Non-pre-emptive:** the running process **keeps the CPU until it finishes**. No interruptions.
- **Pre-emptive:** the OS can **interrupt** the running process and choose another.

**Metrics `[08:09]`**
- **Turnaround time = finish time − arrival time**
- **% delay = (turnaround − service time) ÷ service time × 100**
- **Processor utilisation** = how much of the time the CPU does useful work.

### Worked example (same 5 processes throughout)
| Process | Arrival | Service |
|---|---|---|
| P1 | 0 | 140 |
| P2 | 20 | 75 |
| P3 | 40 | 320 |
| P4 | 60 | 280 |
| P5 | 80 | 125 |

#### First Come First Served (FCFS): non-pre-emptive `[10:11]`
Run them in arrival order.
| | Start–Finish | Turnaround | % delay |
|---|---|---|---|
| P1 | 0–140 | 140 | 0% |
| P2 | 140–215 | 195 | 160% |
| P3 | 215–535 | 495 | 55% |
| P4 | 535–815 | 755 | 170% |
| P5 | 815–940 | **860** | **588%** |
✔ Simple to implement. ✘ **A long job delays everything behind it**, so short P5 waits ages.

#### Shortest Job Next (SJN): non-pre-emptive `[14:14]`
When the CPU is free, pick the **shortest waiting job**. A shorter job arriving mid-run still waits.
| | Start–Finish | Turnaround | % delay |
|---|---|---|---|
| P1 | 0–140 | 140 | 0% |
| P2 | 140–215 | 195 | 160% |
| P5 | 215–340 | 260 | **108%** |
| P4 | 340–620 | 560 | 100% |
| P3 | 620–940 | 900 | 181% |
✔ **Lowest average turnaround** (the worst delay drops from 588% to 181%). ✘ **The OS has to estimate service times** (modern OSs do, based on similar past processes), and **big jobs can wait forever** if short ones keep arriving.

#### Round Robin (time slice = 100): **pre-emptive** `[20:19]`
Each process gets up to one slice. If it's unfinished, it goes to the **back of the queue**.
Timeline: P1 0–100 (40 left) → P2 100–175 ✔ → P3 175–275 → P4 275–375 → P5 375–475 → **P1 475–515 ✔** → P3 515–615 → P4 615–715 → **P5 715–740 ✔** → P3 740–840 → **P4 840–920 ✔** → **P3 920–940 ✔**
| | Finish | Turnaround | % delay |
|---|---|---|---|
| P1 | 515 | 515 | 268% |
| P2 | 175 | 155 | 106% |
| P3 | 940 | 900 | 181% |
| P4 | 920 | 860 | 207% |
| P5 | 740 | 660 | 428% |
✔ **Shares the CPU fairly**. ✘ **Context switches take time**. 100 is unrealistically large (it's used here so the example is readable), but a tiny slice means constant switching overhead.

| | FCFS | SJN | Round Robin |
|---|---|---|---|
| Pre-emptive? | No | No | **Yes** |
| Picks next by | arrival order | shortest service | rotation + time slice |
| Strength | simplest | lowest average turnaround | fair sharing |
| Weakness | long jobs block others | needs estimates, starvation | switching overhead, slice size choice |

## 3. Memory management `[29:00]`
- **Logical address:** relative to the program. **Physical address:** the actual location in memory.
- **Physical address = base register (program start) + logical address**
- Less critical now that memory is cheap ("we can be sloppier"), but still vital in **embedded systems, robotics, sensors**.

### Single contiguous memory `[32:29]`
- **OS + one program**, and the program can use all the rest. Early machines sometimes **overwrote the OS and broke themselves**.
- Example: a **Build-A-Bear voice box**: "button pressed → play audio". Fine for cheap, single-purpose embedded or real-time devices.

### Partitioned memory `[34:33]`
- Memory is split into **partitions**, one program each, enforced by **base and bound registers**. A program **can't run outside its partition** ("enclosed dog park").
- **Fixed partitions** (sizes decided in advance) or **dynamic partitions** (sized to the program).
- Partitions leave **unused space** (fragmentation).

**Partition selection `[38:37]`**
| Strategy | Picks | Issues |
|---|---|---|
| **First fit** | the first partition big enough | jumping back and forth, search time |
| **Next fit** | the next big-enough partition **after the last one used** (never goes back) | spreads use, leaves scattered gaps |
| **Best fit** | the partition with the **least space left over** (checks *all* of them) | search time, lots of small fragments |
| **Worst fit** | the **largest** partition | big partitions get used up, so large programs may become impossible to load |
- In the example a **1600-size process fit nowhere** with fixed partitions, which is the motivation for paging.
- *(The slide labelled "best fit" for the second example is actually **next fit**: cross out the title.)*

### Paged memory management `[46:49]`
- Split each process into equal **pages** (commonly **4 KB**). Main memory is split into **frames** of the **same size**, so **any page fits any frame**.
- A process's pages can be **scattered** (non-contiguous memory), with **no gaps wasted**.
- A **Page Map Table (PMT)** per process records **page → frame**, e.g. P1: page 0 → frame 5, page 1 → frame 12.
- **Terms to know** (worth a quick Google):
  - **Demand paging:** bring a page into memory **only when it's needed**.
  - **Page swap:** write a less-used page back to secondary memory and bring another in.
  - **Virtual memory:** the illusion of more memory than physically exists, using pages on disk.
  - **Thrashing:** so much swapping that performance collapses.

---

## 4. Files `[59:22]`
- **File** = a named collection of data. **Directory** = how files are organised.
- The OS stores: name, type, size, **location**, **number of blocks**, owner, last modified, **permissions**.
- **Text vs binary files:** binary files have data in a specific format that needs the right program to interpret it (a PDF; a game's `.bin` config is meaningless to a different game). Everything is ultimately binary, and **metadata/extension** tells the system how to interpret it.
- **Operations:** create, read, write, delete, move/copy, change permissions. Tiered permissions underpin a lot of **cybersecurity** (and **social engineering** targets them).

### Access methods `[63:26]`
| Sequential | Direct (random) |
|---|---|
| read in order (like a **vinyl record** or streaming) | jump straight to any point via a pointer (like **CD tracks**) |

### Protection: Unix permissions `[65:26]`
- **Owner, group, others**, each with **read / write / execute** (written in octal, e.g. `755`).
- A cautionary tale: a shared project folder plus an externally shared link exposed data people shouldn't have seen. Think about **who can read, write and share**, especially with personal data.

## 5. Directories `[67:27]`
- **Directory tree:** the **root** with subdirectories branching out (drawn upside down). Computers don't need it, since a flat structure works, but it helps **humans find things**.
- **Parent directory** contains **subdirectories**.
- **Windows:** `C:\` → `Windows\` (system files), `My Documents\`, `Program Files\`.
- **Unix:** `/` → `bin` (utility commands such as `cat`), `etc` (system configuration, literally "et cetera" for miscellaneous files), `dev` (**devices**, not development), `home/smith`, `home/jones` (user files).

### Paths `[73:33]`
- **Absolute path:** from the root, e.g. `C:\My Documents\CSC101\Project1.java`
- **Relative path:** from the **working directory**. **`..` = up one level.** From `C:\My Documents\Letters`: `..\CSC101\Project1.java`
- From `C:\Windows` to `System`: just `System\…` (no `..` needed). *(The slide had this wrong.)*
- This matters on the **command line** (coming up in Week 7).

## 6. Disk allocation methods `[75:38]`
**Deleting doesn't erase data.** The blocks are just **flagged as free**, so forensics can recover them.
| Method | How | ✔ | ✘ |
|---|---|---|---|
| **Contiguous** | each file in **one continuous run** of blocks (start + length) | fast and simple to find | **fragmentation**: gaps too small to reuse (needs **defrag**). Files can't grow in place |
| **Chained (linked)** | each block holds a **pointer to the next** block. The last marks the end | uses any free block, files can grow and shrink | must walk the chain. **One corrupt pointer loses the rest of the file**. Pointer overhead in every block |
| **Indexed** | an **index block** lists all the file's block locations | **fast lookup**, no fragmentation, can grow, and a corrupt data block doesn't lose the others | **extra space** for the index. If the index block is corrupt, you lose the file |
- **Real-world:** **USB sticks** tend to use **chained** allocation (FAT). **Windows (NTFS)** uses **indexed**. **CDs/DVDs** use **contiguous**, because they aren't rewritten.

## Quick self-test
1. Turnaround and % delay formulas? → **finish − arrival**; **(turnaround − service) / service × 100**
2. Which scheduler is pre-emptive? → **Round Robin**
3. SJN's main weakness? → **Needs service-time estimates, and big jobs can starve.**
4. Physical address formula? → **Base + logical**
5. Best fit vs next fit? → **Least leftover space (searches all) vs next big-enough after the last used.**
6. Page vs frame? → **A fixed-size piece of a process vs a same-size slot in memory.** Tracked by the **page table**.
7. What is thrashing? → **Constant page swapping that kills performance.**
8. Relative path up one level? → **`..`**
9. Which allocation method loses the rest of a file if one pointer breaks? → **Chained**
