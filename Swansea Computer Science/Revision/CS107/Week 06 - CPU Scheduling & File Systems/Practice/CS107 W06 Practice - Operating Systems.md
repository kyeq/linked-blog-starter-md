---
module: CS107
week: 6
type: practice
sources: [Worksheet 6 – Operating Systems (+ solutions)]
tags: [CS107, CS107/week6, practice]
---

# W06 Practice · Operating Systems

Based on **Worksheet 6**. Draw a timeline (Gantt chart) for every scheduling question.
Notes: [[L15 Operating Systems]] · [[L16-17 CPU Scheduling; Files, Directories & Systems]]

## 1. CPU scheduling
| Process | Arrival | Service |
|---|---|---|
| P1 | 0 | 10 |
| P2 | 20 | 10 |
| P3 | 0 | 50 |
| P4 | 10 | 20 |

> [!question]- 1a. FCFS: give each start and finish time.
> P1 0/10, P3 10/60, P4 60/80, P2 80/90.
> Turnaround: P1 10, P3 60, P4 70, P2 70 → average 52.5.

> [!question]- 1b. Shortest Job Next: give each start and finish time.
> P1 0/10, P4 10/30, P2 30/40, P3 40/90.
> Turnaround: P1 10, P4 20, P2 20, P3 90 → average 35.

> [!question]- 1c. Round Robin with a time slice of 10: when does each process first start and finish?
> Timeline: P1, P3, P4, P2, P3, P4, P3, P3, P3 (each 10 units).
> Starts: P1 0, P3 10, P4 20, P2 30. Finishes: P1 10, P2 40, P4 60, P3 90.
> Turnaround: P1 10, P2 20, P4 50, P3 90 → average 42.5.

> [!question]- 1d. Work out the % delay of every process under FCFS. What does it show?
> P1 0 %, P3 (60−50)/50 = 20 %, P4 (70−20)/20 = 250 %, P2 (70−10)/10 = 600 %.
> Short jobs suffer most under FCFS when they queue behind long jobs.

> [!question]- 1e. Which algorithm gave the best average turnaround, and why might you still not use it?
> SJN (35). It needs to know service times in advance, and a long job like P3 can be delayed indefinitely if short jobs keep arriving (starvation).

## 2. Partition selection
Requests in order: **R1 250, R2 500, R3 275, R4 310, R5 400**.
Fixed partitions in order: **A 1000, B 400, C 500, D 300, E 270, F 350**.

> [!question]- 2a. First Fit: which partition does each request get? Give the internal fragmentation.
> - A ← R1 (750 wasted)
> - C ← R2 (0)
> - B ← R3 (125)
> - F ← R4 (40)
> - R5 (400) **cannot be allocated**: A, B and C are taken, and D, E, F are too small or used.
> - D and E are unused.

> [!question]- 2b. Best Fit?
> - E ← R1 (20 wasted)
> - C ← R2 (0)
> - D ← R3 (25)
> - F ← R4 (40)
> - B ← R5 (0)
> - A is unused. Every request is placed.

> [!question]- 2c. Next Fit?
> - A ← R1 (750)
> - C ← R2 (0), searching on from B
> - D ← R3 (25)
> - F ← R4 (40)
> - B ← R5 (0), after wrapping round
> - E is unused.

> [!question]- 2d. Which method worked best here, and what is its general drawback?
> Best fit placed every request with the least waste. In general it must search the whole list and leaves small gaps that can't be used.

## 3. Directory trees
> [!question]- 3. Draw the directory tree for these files: `\Documents\fileA.txt`, `fileB.txt`, `fileC.txt`; `\Media\Photos\photoA.jpg`, `photoB.jpg`; `\Media\Videos\videoA.mp4`, `videoB.mp4`, `videoC.mp4`; `\Media\Videos\EditedVideos\videoA.mp4`, `videoB.mp4`.
> ```
> \ (root)
> ├── Documents
> │   ├── fileA.txt
> │   ├── fileB.txt
> │   └── fileC.txt
> └── Media
>     ├── Photos
>     │   ├── photoA.jpg
>     │   └── photoB.jpg
>     └── Videos
>         ├── videoA.mp4
>         ├── videoB.mp4
>         ├── videoC.mp4
>         └── EditedVideos
>             ├── videoA.mp4
>             └── videoB.mp4
> ```
> The two `videoA.mp4` files can share a name because they are in different directories.

> [!question]- 3b. With `\Media\Videos` as the working directory, give a relative path to `photoB.jpg`.
> `..\Photos\photoB.jpg`

## 4. Challenge
> [!question]- 4. Plan a simple scheduler simulator program (in Java, from CS128). What data and steps does it need?
> - A `Process` class with name, arrival, service, remaining time and finish time.
> - A ready queue, a clock and a loop that advances time.
> - FCFS: sort by arrival. SJN: at each free moment pick the arrived process with the least service. RR: run for min(slice, remaining), then requeue.
> - At the end, print each turnaround and % delay and the averages. Check your output against question 1.
