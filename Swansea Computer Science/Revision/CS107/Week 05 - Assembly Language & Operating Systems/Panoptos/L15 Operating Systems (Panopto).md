---
module: CS107
week: 5
lecture: 15
title: "Operating Systems: role, services, evolution, processes & process management"
source: Panopto recording "Lecture 15 Operating Systems" (46 min). Transcribed locally with Whisper (the Panopto captions were garbled)
tags: [CS107, CS107/week5, panopto, operating-systems, processes, multiprogramming, timesharing, pcb, context-switch, revision]
---

# L15 · Operating Systems (Panopto notes)

> [!summary] In one minute
> **Application software** solves real-world tasks ("app" comes from *application*). **System software** manages the computer itself: **operating systems**, plus compilers, drivers, firmware and the BIOS. An **OS** (1) **manages resources** (CPU, memory, I/O, files) and (2) provides a **user interface** (GUI or **command line**), while **mediating** between applications and hardware. Its job is "**sharing nicely**". **Services:** program development, program execution, controlled **system and file access**, **I/O via device drivers**, **error handling**, and **accounting/logging**. **Evolution:** a human **operator** → **batch processing** (protect the monitor, **timers**, **interrupts**) → **multiprogramming** (switch jobs while one waits for slow I/O) → **timesharing** (Strachey, MIT's Project MAC: many **terminals** share one computer) → **real-time** systems. A **process** = a program in execution. States: **New → Ready → Running → Blocked/Waiting → Exit**, plus **Suspended** (swapped to disk). Use **ready and blocked queues**. **Interrupts** (Ctrl+C). **Parent/child** processes (**fork**). The **Process Control Block (PCB)** stores the PC, registers and accounting info. A **context switch** saves one PCB and loads another. The **kernel** is near the hardware. The **shell** faces the user.

**Lecture notes:** [[L15 Operating Systems]] · **Prev:** [[L13-14 Assembly Language; Little Man Computer (Panopto)]] · **Next:** [[L16-17 CPU Scheduling; Files, Directories & Systems (Panopto)]] · **Transcript:** [[transcripts/Lecture 15 Operating Systems|Lecture 15 transcript]]

---

## 0. Recap of the previous lecture `[00:00]`
- **Assembly language** = **mnemonics** instead of binary. The **assembler** translates opcodes and operands into machine code, and also handles **pseudo-ops** (assembler directives such as **labels** for addresses and branch targets).
- **Branching** changes the **program counter** so control jumps elsewhere (also called **jumps** / **go-tos**).
- **Little Man Computer** simulator: watch the **fetch–decode–execute** cycle and the data moving along the buses.

## 1. Application vs system software `[04:02]`
| | Application software | System software |
|---|---|---|
| Purpose | solves **real-world tasks** (originally one task, e.g. calculating aircraft wing flutter in the 1950s. Now multi-function, e.g. WeChat) | manages the **computer system** at a fundamental level, so users don't have to (e.g. paging, process management) |
| Examples | apps, PowerPoint, browsers | **operating systems**, plus **compilers, drivers, firmware, BIOS** |
- "App" ← "application" ← *applied* (like applied mathematics).

## 2. What an OS does `[06:06]`
- **Lower level:** **manages computer resources**: CPU, memory, storage, peripherals.
- **Upper level:** an **interface** for humans: a **GUI**, or a **command-line interface (CLI)**, which came historically first after "moving wires". CLIs are still widely used, e.g. **SSH** to remote servers.
- **Mediates application programs.** E.g. PowerPoint on macOS: the OS turns **key presses** into input the app can use, and sends the app's **display output** to the HDMI port.
- **"Sharing nicely":** no single process should hog the resources. Freezes and stutters happen when the OS can't manage the sharing (usually there aren't enough resources).

### Typical OS services `[09:00]`
| Service | Notes |
|---|---|
| **Program development** | editors and tools. Early ones were written by MIT students on the **TX-0** (the original "**hackers**") |
| **Program execution** | many processes at once (Activity Monitor). The macOS **WindowServer** turns app output into what you see |
| **Controlled system access** | permissions, e.g. PowerPoint may read key presses but not shut down the machine or share the screen |
| **Controlled file access** | file browsers (Finder) go through the OS. Hidden files. **Per-user permissions** |
| **I/O device access** | **device drivers** are small programs bridging the OS and a device (once needed a separate install disk. Now mostly built in) |
| **Error handling** | contains crashes (a crashing app doesn't bring down the system). Can shut down to prevent overheating |
| **Accounting / logging** | usage statistics, performance, **log files** (e.g. to diagnose a failing server or MySQL) |

### Key terms `[16:24]`
- **Multiprogramming** = keeping **several programs in memory at once** so they can take turns using the CPU.
- **Memory management** = tracking what's in memory and **swapping** between main memory and storage.
- **Process** = a **program in execution** (or part of one). One program may have many processes (e.g. one per Firefox tab).
- **Process management** and **CPU scheduling** (next lecture) = deciding **which process uses the CPU when**. Multiple cores add complexity, but the ideas can be understood with **one CPU** (as in many IoT devices).

## 3. Evolution of operating systems `[20:36]`
1. **Bare machine + human operator:** every program is entered directly, e.g. by **toggle switches** (the **Altair** kit, mid-1970s: one switch per bit) to load a loader, then paper tape. A **console** with lights and switches. **The OS is a human operator** who decides what runs when.
2. **Batch processing:** the same program runs over **many data sets** (e.g. **payroll**, one of the earliest business uses). Users hand jobs to the operator. Then a **batch monitor program** automates it. It needs:
   - **memory protection**: jobs can't overwrite the monitor (cf. data being executed as instructions in assembly).
   - **timers**: stop jobs stuck waiting for missing input (operators used to *listen* to the machine to spot problems!).
   - **interrupts**: a privileged user can pause or stop a job for an urgent one.
3. **Problem: the CPU sits idle** because **I/O devices** (paper tape readers, line printers) are **far slower** than the CPU and memory. **Uniprogramming** = the CPU waits for each I/O operation.
4. **Multiprogramming:** while one job **waits for I/O**, switch to another → better **CPU utilisation**.
5. **Timesharing** (late 1950s–60s: **Christopher Strachey** in the UK, MIT's **Project MAC**): slice the CPU between **users**. Many **terminals** (display + keyboard, no real processing) connect to **one central computer**. Each user feels they have their own machine. ("Terminal" = the end of the line, like a rail terminus. Hence the macOS **Terminal** app.)
6. **Real-time systems:** guaranteed **immediate response**.

## 4. Processes `[28:57]`
### Two-state model
**Not running ⇄ Running** (enter → created → *dispatch* → running → *pause* → not running … → exit).

### Five-state model `[30:57]`
```
New ──admit──▶ Ready ──dispatch──▶ Running ──release──▶ Exit
                ▲   ◀──timeout───────┘   │
                └──event occurs── Blocked/Waiting ◀── event wait (I/O)
```
- **New:** created ("spawned"/"forked"). The OS may limit how many processes it **admits**.
- **Ready:** waiting for the CPU. **Running:** executing.
- **Blocked/Waiting:** waiting for an **event** (e.g. a trackpad touch) or **I/O** (e.g. finishing writing a file).
- **Interrupts** (one of the earliest OS inventions): stop or pause a running process, like a human pressing "stop". E.g. **Ctrl+C** in a terminal kills a long `ls`. Early **I/O was interrupt-driven**: new input interrupts the running process.

### Creating and terminating processes `[33:03]`
- The OS creates most processes, but **processes can create processes**: the **parent** creates a **child** (e.g. via **`fork`**, an early instruction that copies or spawns a process).
- **Reasons to terminate:** normal completion / a **halt** instruction, a user logs off, a **fault or error**, the OS or user kills it, or the **parent terminates** (quitting Firefox kills all its tab child processes).
- **Reasons to suspend:** a needed resource is unavailable (e.g. a background app doesn't need the display), the OS suspects a problem (it's run too long or used too much), the user pauses it (debugging), periodic tasks (clock updates, update checks), or **to free up memory**. Most processes are suspended most of the time (16 GB of RAM would run out quickly otherwise).

### Queues `[39:08]`
- Simple: one **queue** → dispatch → processor → (paused → back of the queue) → exit.
- Better: separate **Ready** and **Blocked** queues. Only take from **Ready** when the CPU is free.
- Best: **multiple blocked queues, one per event type**, so you don't scan a single blocked queue repeatedly.
- **The recurring theme:** **parts of a computer run at very different speeds**. The OS's job is to squeeze out value despite this. It still matters for **embedded and IoT** devices and for peak performance.

### Suspended states (swapping) `[41:10]`
- If every process in memory is waiting, **swap** some to **disk/flash storage** (non-volatile, slower than **volatile RAM**) to free memory.
- New states: **Blocked/Suspend** (waiting *and* swapped out) and **Ready/Suspend** (could run, but swapped out). This is the **seven-state model**. *(Swapping applied to data is covered in memory management, later.)*

## 5. Process Control Block & context switching `[43:10]`
- **PCB** = the OS data structure for each process. It holds the **program counter**, **CPU register values**, state, **accounting info** (run time…), etc.
- Each **state** (ready, blocked…) is represented as **a list of PCBs**.
- **Context switch:** a single CPU has one set of registers. To switch processes, **save** the current register values into its PCB, then **load** the next process's PCB values into the CPU. (This is the "snapshot" that lets a process **resume** exactly where it stopped.)

## 6. Summary `[45:11]`
- The OS sits between **hardware and applications**. **Kernel** = the part near the hardware. **Shell** = the part the user interacts with.
- It provides services and **manages resources**. Its evolution runs operator → batch → multiprogramming → timesharing → real-time.
- **Processes** have **states**, are managed with **queues**, can be **swapped** to disk, and are tracked by **PCBs**, with **context switches** between them.

## Quick self-test
1. Application vs system software? → **Real-world tasks vs managing the computer (OS, compilers, drivers, firmware).**
2. Two main roles of an OS? → **Manage resources, and provide a user interface (while mediating between apps and hardware).**
3. Name four OS services. → **Program execution, file/system access control, I/O via drivers, error handling (also development tools, accounting).**
4. What problem did multiprogramming solve? → **The CPU sitting idle while waiting for slow I/O.**
5. What is timesharing? → **Slicing CPU time between many users at terminals, so each feels they have their own computer.**
6. Three features a batch monitor needs? → **Memory protection, timers, interrupts.**
7. What are the five process states? → **New, Ready, Running, Blocked/Waiting, Exit.**
8. Why separate ready and blocked queues? → **Only ready processes can be dispatched, so there's no need to scan blocked ones.**
9. What does Ready/Suspend mean? → **Able to run, but swapped out to disk.**
10. What's in a PCB? → **The PC, register values, process state and accounting info.**
11. What is a context switch? → **Saving the running process's CPU state to its PCB and loading another's.**
12. Kernel vs shell? → **The core near the hardware vs the user-facing interface.**
