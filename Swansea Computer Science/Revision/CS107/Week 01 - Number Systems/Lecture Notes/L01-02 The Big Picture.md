---
module: CS107
week: 1
lecture: 1-2
title: The Big Picture & Introducing the Module
sources: [Lecture 1+2 slides (Canvas)]
tags: [CS107, CS107/week1, history, abstraction, revision]
---

# L01–02 · The Big Picture

> [!summary] In one minute
> Computer science covers **hardware, software and the people using them**. A computer system is built in **layers** (information → hardware → programming → operating systems → applications → communications), and **abstraction** lets each layer hide the detail below it. Computing grew out of practical needs (**agriculture → trade → navigation → taxation → war**), and hardware went through **vacuum tubes → transistors → integrated circuits**. Software went from **machine code → assembly → high‑level languages → compilers/interpreters → applications**.

**Module:** [[CS107 Overview]] · **Next:** [[L03 Number Systems]] · **Practice:** [[CS107 W01 Practice - Number Conversions]]

---

## 1. What is a computer?
The meaning of the word has changed over time (Oxford English Dictionary):
- **1613:** *a person* who computes, such as a calculator or reckoner.
- **1869:** *a device or machine* for performing or facilitating calculation.
- **1945:** *an electronic device* that stores, manipulates and communicates information, performs complex calculations, or controls other machines.

**Computer science** (OED, 1956) is "the construction, programming, operation, and use of computers". It draws on **maths, electronics, psychology and engineering**.

| Hardware | Software |
|---|---|
| The **physical** parts (circuit boards, wires, keyboard, monitor, printer) | The **programs**, meaning the instructions a computer executes |

## 2. The layers of a computing system
From the bottom up:
1. **Information**: how data is represented (bits)
2. **Hardware**: gates, circuits, CPU, memory
3. **Programming**: machine code, assembly, high‑level languages
4. **Operating systems**: manage resources and let us interact with hardware
5. **Applications**: programs that solve users' problems
6. **Communications**: networks and the internet

CS107 works roughly up through these layers over the term.

## 3. Abstraction
- **Abstraction** means hiding lower‑level detail you don't need for the current task.
- **Example from the slides:** ordering a burger on a delivery app. You see a button. Underneath are an interface, a network, servers, databases and a payment system.
- **Abstract vs concrete:** someone eventually has to deal with the detail. That's where an idea becomes **concrete** (the app's databases, API calls and client apps).
- **The big picture:** a system has properties as a *whole*. Change one part (such as payments) and other parts are affected.

## 4. Where did computers come from?
| Need                                | Development                                                                                                                                     |
| ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| **Agriculture** (~12,000 years ago) | surplus → trade → money → a need to count                                                                                                       |
| **Manual calculation**              | **Sumerian** tablets (2700–2300 BCE) with columns for **1s, 10s, 60s, 600s, 3600s**, and the **abacus**                                         |
| **Trade and navigation**            | the **Antikythera mechanism** (~204 BCE): 37+ bronze gears tracking the sun, moon and eclipses. Possibly the first **analogue computer**        |
| **Taxation and census**             | the 1880 US census took **8 years** to process. **Herman Hollerith** made punched **census cards** (inspired by rail tickets and weaving looms) |
| **Warfare**                         | **ENIAC** (WWII) computed ballistics tables at **5,000 additions/s**, but programming it took days of re‑wiring                                 |
|                                     |                                                                                                                                                 |

## 5. Generations of hardware and software
| Era | Hardware | Software |
|---|---|---|
| **1950–60** | **Vacuum tubes** (hot, unreliable), **magnetic drums** (rotating memory, slow), card readers, magnetic tape | **Machine code** (binary), then **assembly languages** (mnemonics, translated by an **assembler**) |
| **1960–65** | **Transistors** (fast, small, cheap), **magnetic cores** (instant access), **magnetic disks** (direct access) | **High‑level languages**: Fortran, Algol, COBOL, Lisp. **Compilers and interpreters** |
| **1965–70+** | **Integrated circuits** (smaller, cheaper, faster, more reliable), transistors used for memory, **terminals** | **Layers of abstraction** between user and machine (operating systems) |
| **Recent** | — | an explosion of **applications**: desktop, mobile, **cloud**, **embedded systems** |

## 6. Why this matters
- **COBOL (1959)** still runs about **95% of ATM transactions**, about **$3 trillion** of daily bank transactions, and 60m+ patient records.
- Understanding the "black box" helps you avoid design mistakes, write efficient software and spot vulnerabilities.

## 7. Module structure
- **Topics:** from numbers to data → building the machine → getting it running → everyday use → wider applications.
- **Assessment:** **CW1** (15%, October: numbers to data and building the machine), **CW2** (20%, November: getting it running and everyday use), **Exam 65%** in January. *Everything on the module can come up in the exam.*

---

## ⚠️ Common mistakes
- Confusing **abstraction** (hiding detail) with **concrete** implementation (dealing with the detail).
- Mixing up the generations. **Tubes → transistors → ICs** is the hardware order. **Machine code → assembly → high‑level** is the software order.
- Thinking "computer" always meant a machine. It originally meant a **person**.

## 🔗 Related
- [[L03 Number Systems]]: why the Sumerian base‑60 columns matter
- [[L10-11 Von Neumann Architecture; Memory & Processing]]: the hardware layer in detail
- [[L12 Introduction to Low Level Languages]]: machine code and assembly
- [[L22-23 High Level Languages; Limits of Hardware]]: compilers vs interpreters

---

## 🃏 Flashcards
#flashcards/CS107/big-picture

What are the six layers of a computing system (bottom to top)?::Information, hardware, programming, operating systems, applications, communications
Define **abstraction**.::Hiding lower‑level details that aren't needed for the current task
Hardware vs software?::Hardware = the physical components. Software = the programs/instructions the computer executes
What did "computer" mean in 1613?::A person who computes (a human calculator)
What was the Antikythera mechanism?::An ancient (~204 BCE) gear‑based device tracking sun/moon movements and eclipses, possibly the first analogue computer
Who invented punched census cards, and why?::Herman Hollerith. The 1880 US census took 8 years to process by hand
What was ENIAC built for?::Calculating ballistics tables in WWII (5,000 additions per second)
What replaced vacuum tubes?::Transistors (fast, small, durable, cheap)
What replaced magnetic drums as memory?::Magnetic cores (then transistor memory)
What does an assembler do?::Translates assembly‑language mnemonics into machine code
Name four early high‑level languages::Fortran, Algol, COBOL, Lisp
Sumerian tablet column values?::1s, 10s, 60s, 600s, 3600s
CS107 assessment split?::CW1 15%, CW2 20%, exam 65%

---

## ✍️ Self‑test
> [!question]- Q1. Explain abstraction using an everyday app as an example.
> In a food delivery app you press "order" and never see the servers, databases, payment processing or network calls underneath. The interface hides (abstracts) them. Developers still have to build those parts concretely.

> [!question]- Q2. Put these in historical order: integrated circuits, vacuum tubes, transistors.
> Vacuum tubes → transistors → integrated circuits.

> [!question]- Q3. Why were assembly languages an improvement over machine code?
> Programmers could write **mnemonics** instead of raw binary. An **assembler** translates them, which is easier to write, read and debug.

> [!question]- Q4. What's the difference between a compiler and an interpreter (from this lecture's overview)?
> A compiler translates the whole high‑level program into machine code before it runs. An interpreter translates and runs it step by step at run time.

> [!question]- Q5. Which layer of a computing system does each belong to: (a) a web browser, (b) TCP/IP, (c) a logic gate, (d) Windows?
> (a) Applications, (b) Communications, (c) Hardware, (d) Operating systems.

> [!question]- Q6. Give one modern reason to understand legacy technology like COBOL.
> COBOL still runs about 95% of ATM transactions and trillions in daily banking, so those systems have to be maintained and understood.
