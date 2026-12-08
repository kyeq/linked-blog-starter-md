---
module: CS107
week: 5
lecture: 15
title: Operating Systems
sources: [Lecture 15 slides (Canvas)]
tags: [CS107, CS107/week5, operating-systems, processes, revision]
---

# L15 · Operating Systems

> [!summary] In one minute
> **Application software** solves real‑world problems, and **system software** manages the computer. The **operating system (OS)** is system software that **manages resources** (CPU, memory, I/O), gives humans an **interface** and lets applications use resources, all about **"sharing nicely"**. OS history: **serial processing → simple batch → multiprogrammed batch → timesharing**. A **process** is a **program in execution**, moving through the states **New → Ready → Running → Waiting(Blocked) → Terminated**, plus **suspended** states when swapped to disk. The OS tracks each process in a **process control block (PCB)**. Swapping the running process's registers in and out of PCBs is a **context switch**.

**Module:** [[CS107 Overview]] · **Prev:** [[L13-14 Assembly Language; Little Man Computer]] · **Next:** [[L16-17 CPU Scheduling; Files, Directories & Systems]] · **Practice:** [[CS107 W05 Practice - Low Level Programming]] · [[CS107 W06 Practice - Operating Systems]]

---

## 1. Software categories
- **Application software:** written for specific needs, to solve real‑world problems (word processors, games).
- **System software:** manages the computer at a fundamental level (OS, drivers, utilities).

## 2. What an OS does
- **Manages resources** such as memory and I/O devices.
- Provides an **interface** for humans to interact with the computer.
- Lets **application programs** use those resources.
- The theme is **"sharing nicely"**: resources are shared between competing programs.

### Services provided by the OS
| Service | What it means |
|---|---|
| **Program development** | editors, debuggers |
| **Program execution** | schedules the tasks needed to run a program |
| **System access** | controls access to the system and its resources |
| **Controlled access to files** | a common interface across different media, plus protection in multi‑user systems |
| **Access to I/O devices** | standard interface via **device drivers**, small programs that know how a particular device sends and receives data |
| **Error detection and response** | hardware errors, software errors, refused requests |
| **Accounting** | usage statistics, performance monitoring |

## 3. Resource management vocabulary
- **Multiprogramming:** keeping **several programs in main memory at once**, competing for the CPU.
- **Memory management:** tracking **which programs are in memory and where**.
- **Process:** **a program in execution**.
- **Process management:** tracking each process's progress and states.
- **CPU scheduling:** deciding **which process in memory runs on the CPU** at any moment.

## 4. Evolution of operating systems
| Stage | Description | Problems / features |
|---|---|---|
| **Serial processing** | **No OS.** Run from a console with lights, switches and a printer | **Scheduling** (booking time slots) and **setup time** wasted |
| **Simple batch** | The first "OS" was a **human operator** grouping jobs that needed the same resources | Wanted: **memory protection** for the OS, a **timer** (stop one job hogging the system), **privileged instructions and interrupts** |
| **Multiprogrammed batch** | While one job waits for I/O, the CPU **switches to another** | Fixes CPU idle time (I/O is slow compared with memory). Contrast **uniprogramming**, where the CPU waits for I/O |
| **Timesharing** | **Multiple users interact at the same time** | Each user gets the illusion of their own machine, a **virtual machine** |

**Other terms**
- **Real‑time system:** one where **response time is critical** (e.g. a car's braking system).
- **Response time:** the delay between a stimulus and the response.

## 5. Processes
### States
- **Simple model:** Running / Not Running.
- **Five‑state model:**
```
New ──admit──▶ Ready ──dispatch──▶ Running ──exit──▶ Terminated
                 ▲  ◀──timeout──      │
                 │                    │ waits for I/O/event
                 └──event occurs── Waiting (Blocked)
```
- **New:** being created. **Ready:** could run and is waiting for the CPU. **Running:** on the CPU. **Waiting/Blocked:** waiting for an event or I/O. **Terminated:** finished.

### Creation and termination
- **Parent process** creates **child processes**. Terminating a parent can terminate its children.
- **Reasons for termination:** a HALT/STOP instruction, the user logging off, the task completing, a fault or error, a parent terminating, an OS or user interrupt.

### Suspension and swapping
- **Why suspend?** The process needs an unavailable resource, the OS suspects it of causing a problem, the user pauses it (debugging), it only runs periodically, or the OS needs resources for another process.
- The CPU is much faster than I/O, so **all** processes could end up waiting. The OS **swaps processes out to disk** to free memory.
- Two new states:
  - **Blocked/Suspend:** waiting **and** swapped out.
  - **Ready/Suspend:** could run but is swapped out.

### Queues
- The OS keeps **queues** for each state. A single blocked queue would need scanning on every event, so there are **multiple queues** (one per event type).

## 6. Process control block (PCB) and context switch
**PCB:** the OS data structure holding a process's information:
- current **program counter** value
- values of all **CPU registers**
- **base and bound** register values (memory location and limit)
- **accounting** information
- (state, priority, etc.)

Each state is a **list of PCBs**.

**Context switch:**
1. Save the running process's register values into its PCB.
2. Move that PCB to the list for its new state.
3. Load the next process's register values from its PCB into the CPU.

---

## ⚠️ Common mistakes
- **Program vs process.** A program is static code. A process is that code **running**, with its own state.
- Confusing **multiprogramming** (several programs in memory sharing one CPU) with **multiprocessing** (several CPUs).
- Mixing up **Ready** (waiting for the CPU) and **Waiting/Blocked** (waiting for I/O or an event).
- Forgetting the **suspended** states involve being **swapped to disk**.

## 🔗 Related
- [[L16-17 CPU Scheduling; Files, Directories & Systems]]: how the scheduler picks from the ready queue
- [[L10-11 Von Neumann Architecture; Memory & Processing]]: PC and registers
- [[L21 Scripting, Permissions, Wildcards & Process Control]]: processes in the shell (`ps`, `kill`, Ctrl‑Z)

---

## 🃏 Flashcards
#flashcards/CS107/operating-systems

Application vs system software?::Application = solves users' real‑world problems. System = manages the computer itself
Three roles of an OS?::Manage resources, provide a human interface, let applications use resources
What's a device driver?::A small program that knows how a particular device expects to send and receive data
Multiprogramming?::Keeping multiple programs in main memory at once, competing for the CPU
Process?::A program in execution
CPU scheduling?::Deciding which process in memory gets the CPU at any moment
Memory management?::Tracking which programs are in memory and where
Four stages of OS evolution?::Serial processing → simple batch → multiprogrammed batch → timesharing
Problems with serial processing?::Scheduling (booking time) and setup time
Who was the first "operating system" in batch processing?::A human operator grouping similar jobs
Uniprogramming vs multiprogramming?::Uni: the CPU waits for I/O to finish. Multi: the CPU switches to another job while one waits
Timesharing?::Multiple users interact with the computer at the same time, each with the illusion of their own machine
Real‑time system?::A system where response time is critical
Five process states?::New, Ready, Running, Waiting (Blocked), Terminated
Ready vs Waiting?::Ready = could run, waiting for the CPU. Waiting = waiting for an event or I/O
Blocked/Suspend vs Ready/Suspend?::Both are swapped to disk. Blocked/Suspend is still waiting for an event. Ready/Suspend could run if brought back
What does a PCB contain?::PC value, CPU register values, base/bound registers, accounting info (and state)
Context switch?::Saving the running process's registers to its PCB and loading another process's registers from its PCB

---

## ✍️ Self‑test
> [!question]- Q1. List five services an OS provides.
> Any five of: program development, program execution, system access, controlled access to files, I/O device access, error detection and response, accounting.

> [!question]- Q2. Why did multiprogramming improve on simple batch systems?
> I/O is slow, so the CPU sat idle waiting for it. Multiprogramming keeps several jobs in memory and switches to another job while one waits, which keeps the CPU busy.

> [!question]- Q3. A running process requests data from disk. What state does it move to, and what happens to the CPU?
> It moves to **Waiting/Blocked**. The OS does a **context switch** and dispatches a process from the **Ready** queue.

> [!question]- Q4. When does a process enter Ready/Suspend?
> When it could run but has been **swapped out to disk** to free memory (e.g. a Blocked/Suspend process whose event has now happened).

> [!question]- Q5. What is saved during a context switch, and where?
> The running process's **PC and register values**, into **its PCB**.

> [!question]- Q6. Give an example of a real‑time system and say why it's real‑time.
> An airbag controller or an anti‑lock braking system. A late response is a failure, so response time is critical.
