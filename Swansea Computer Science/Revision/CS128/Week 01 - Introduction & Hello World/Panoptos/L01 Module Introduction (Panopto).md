---
module: CS128
week: 1
lecture: 1
title: Module Introduction (logistics, assessment, academic integrity)
source: Panopto recording "cs-128 Lecture 1" (43 min, Neil Harman), auto-captions
tags: [CS128, CS128/week1, panopto, java, admin, assessment, revision]
---

# L01 · Module Introduction (Panopto notes)

> [!summary] In one minute
> **CS128 Programming & Software Engineering 1** (Neil Harman, module coordinator. Jay Paul Morgan helps, mostly in labs). The goal: **read and write basic Java programs**, do **basic systematic testing**, and know **software engineering basics**. **Programming is a skill. Only practice makes you good** ("we can't inject it into your head"). **Assessment:** **65% exam** in January (MCQs + **practical programming** where you submit working code, on the **auto-grader**), **20% coursework** (Solar System Model), **15% lab tasks** (~8, **signed off in the lab** via **Lab Tracker**). The module is **core** for most programmes, so you must pass it. Expect **~13–14 hours of independent work a week**. **No copying, no collusion, no commissioning**: once you touch the keyboard, work alone. **AI:** you have to *earn* the right to use it by first learning to program without it.

**Next:** [[L02 Software Engineering, Java & Hello World (Panopto)]] · **Transcript:** [[transcripts/cs-128 Lecture 1|Lecture 1 transcript]]

---

## 1. Logistics `[00:10]`
- **⚠ Nut allergy in the cohort.** Bring **nothing containing nuts** to any first-year teaching session.
- **Lectures:** 2 per week (Wednesday 10:00 + Thursday, Computational Foundry). One week moves to 9:00 in Engineering B004, so check your timetable. **All recorded on Panopto**, but treat recordings as a backup ("the most tedious box set ever"), not a replacement.
- **Labs:** **Friday 14:00–16:00**. **Surname A–M → CoFo 104. N–Z → CoFo 203.**
- **Optional extra support:** 16:00–17:00 in **CoFo 203 only** (tasks are **not** signed off there). It's usually under-used, so use it!
- *Feynman-style simplification:* early explanations are deliberately simplified. Later you'll find things are "more nuanced", not false.

## 2. What the module is for `[06:12]`
**Learning outcomes:** read and write **basic Java programs**, do **systematic testing**, and know **software-engineering basics**. Programming is the **fundamental skill** of CS, like reading and writing at school.

**Graduate attributes:** professional competence, global challenges (**energy impact** of computing, and the danger of people **building apps they don't understand**), **communication** (documenting code unambiguously), **algorithmic problem solving**, innovation, and **collaboration/leadership** (real development is team-based, even though this module is individual).

## 3. How to succeed `[10:18]`
- **"I'm not going to teach you to program. I can't. You have to do it."** It's like learning an **instrument, a language or a sport**: it takes **practice**.
- **Predictors of success:** doing **all the labs properly** (understanding, not box-ticking) and the **coursework**.
- **Previous experience is *slightly negatively* correlated with success.** If you can already program, **"assume you can't"**: keep an open mind (A-level programming is approached differently). Don't show off.
- Beginners will need **more work**, but **outcomes are the same if you put the work in**.
- **Professionalism matters:** not just "it works" but **documentation, readability, testability, quality control**, i.e. the **engineering**. (Martin Fowler, inventor of **refactoring**: "Any fool can write code a computer understands; good programmers write code humans understand.")
- **Ask questions**: in labs, by email, or on the **Canvas discussion board (you can post anonymously)**. Asking never affects your marks, and others probably have the same question.

## 4. Why Java? `[16:20]`
- **Widely used in industry** and similar to **C#, C++, Swift, JavaScript**, and the basis of **Scala and Kotlin**, so the skills **transfer**. "Languages are all the same-ish with different words."
- **Very strict**: it won't let you get away with anything. It catches mistakes **early** and enforces attention to detail.
- And: "you've probably learnt Python twice already. We don't want a third time."

## 5. Learning materials `[18:20]`
- **Canvas Modules** has chapters (≈ weeks), each with an introduction, sections with text, code and **videos**, example programs, a **self-test quiz** (not assessed, unlimited attempts, staff can't see your score), **exercises** (no solutions, but ask!), and a **syntax summary**.
- There's a week-by-week table and a calendar on the home page. **Read announcements** (don't disable Canvas notifications), and **check your university email daily**.
- **Internet resources:** be careful. Some are wrong, many skip **style** points meant for experienced programmers, and **the people who wrote them aren't setting or marking your assessments**. If it disagrees with the lectures, go with the lectures.

## 6. Assessment `[20:20]`
| Component | Weight | Details |
|---|---|---|
| **Exam / class test** | **65%** | January exam period. **MCQs + practical programming tasks** (submit working code). You must be able to do it **alone** |
| **Coursework** | **20%** | one programming coursework (**Solar System Model**: out 18 Nov, due 4 Dec, per Canvas). A long, precise spec (realistic), **partly auto-tested**, a clear marking scheme, **individual video feedback** + sample solutions |
| **Lab tasks** | **15%** | ~**8 worksheets**, released progressively. Can be worked on outside labs, but **must be signed off in a lab** before the deadline. Optional advanced tasks too |
- **Practice exam quizzes** will appear on Canvas, so **do them** (many students never look).
- **"Don't repeat yourself" (DRY):** dates live only on Canvas, so nothing goes out of sync.
- **Tools:** **CS Lab Tracker** (sign-offs, check your progress; log in with university credentials and report it if you can't) and the **CS Auto-grader** (drag and drop files → automated test feedback; used for coursework *and* exams).

## 7. Workload `[34:38]`
**1 credit ≈ 10 hours** of total study time (UK standard; the lecture's arithmetic: 20 credits = 200 hours). Over ~11 weeks, minus contact time, that's **~13–14 hours of independent work per week**: the exercises and practice tasks are what to spend it on.

## 8. Academic misconduct `[36:39]`
| Offence | What it is | Likely outcome |
|---|---|---|
| **Plagiarism** | copying someone else's work | **0% for the assignment** |
| **Collusion** | **giving** your work to someone, or working together on individual work | **0% for the module** → resit in August |
| **Commissioning** | getting someone else to do it | likely **withdrawal from the university** |
- **Rule of thumb:** discussing ideas is fine, but **"as soon as you touch the keyboard, you're on your own."** Detection tools exist and are "pretty good".
- **Stuck? Ask the staff, not the internet or your neighbour.**

## 9. AI `[38:39]`
- You'll likely use AI heavily in your career, and the lecturers use it too, **because they already know how to program**.
- **You need to earn the right** to use it. Would you want the code in planes, banks, cars, hospitals, industrial machinery or **nuclear power stations** written by people who don't understand it?
- The **65% exam has no AI tools**, so you must be able to program **yourself**. (Guidance on legitimate AI use comes later.)

## 10. Before the first lab `[42:43]`
- **Don't install the latest (non-LTS) Java.** It's not supported long-term and becomes a **security risk**. Follow **Chapter 0** on Canvas for what to install.
- Read **Chapter 1** and the **"Lab sessions start here"** page. The lab machines run Java differently from your own computer.

## Quick self-test
1. Assessment split? → **65% exam (MCQ + practical code), 20% coursework, 15% lab tasks**
2. Where do lab tasks get signed off? → **Only in the Friday labs, not the extra-support hour.**
3. Lab room for surname "Searle"? → **CoFo 203 (N–Z)**
4. Expected independent study per week? → **~13–14 hours**
5. Plagiarism vs collusion vs commissioning? → **Copying vs sharing/working together vs paying or asking someone to do it**
6. The keyboard rule? → **Discuss freely, but write the code alone.**
7. Why Java? → **Industrial, transferable (C#, C++, Swift, Kotlin…), strict (catches errors early).**
8. What does DRY stand for? → **Don't Repeat Yourself**
