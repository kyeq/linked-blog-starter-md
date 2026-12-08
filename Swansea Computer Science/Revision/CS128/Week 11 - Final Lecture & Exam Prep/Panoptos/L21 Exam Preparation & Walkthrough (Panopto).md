---
module: CS128
week: 11
lecture: 21
title: Final lecture. Coursework feedback, the two January exams (MCQ + programming), a worked sample question, rules and tips
source: Panopto recording "CS-128 Lecture 21" (24 min, Neil Harman), auto-captions
tags: [CS128, CS128/week11, panopto, exam, autograder, mcq, revision]
---

# L21 · Exam Preparation & Walkthrough (Panopto notes)

> [!summary] In one minute
> **Two exams (around 18 January, morning, in multiple lab rooms):** (1) **20 MCQs**, easy → medium → hard, **no negative marking** (never leave a blank), done **closed-book in full screen**. (2) **Programming:** **5 questions × 6 marks** in **1h20** (plus any extra time and rest breaks you're entitled to). **Open-book (look up anything), but NO communication and NO AI.** Cheating in an exam is "the quickest way to get thrown out of university". Content: **basic Java up to methods and arrays. No OOP** (that was the coursework). **Before you start:** open IntelliJ (lab PCs may need to install it), know how to log in (password + authenticator!), and have a **backup online Java compiler** (Chapter 0). **For each question:** write code in **`answer()`**, **use the provided variables** (they're replaced with hidden values), never hard-code results, ignore Checkstyle, find your answer among the options, **drag the `.java` to Auto-grader**, then move on. "Error in setup" = it doesn't compile, or you changed or deleted the provided variables. **Read the pre-release information (published the day before) and do the three sample papers** (checksums, time, rewriting). About half the class don't, and go in blind. **You need to *know* Java**: looking everything up eats your time.

**Prev:** [[L20 Software Engineering - Process Models, Agile & UML (Panopto)]] · **Module overview:** [[L01 Module Introduction (Panopto)]] · **Transcript:** [[transcripts/CS-128 Lecture 21|Lecture 21 transcript]]

---

## 1. Admin `[00:00]`
- Thursday's lecture was **cancelled** (no new material). Ask questions by **email**, Canvas **message**, or the **discussion forum** (anonymous posting is allowed).
- **Dev log in the wrong place?** It's fine **as long as Neil can find it**. Only a **missing** log gets 0.
- **Coursework feedback:** an individual **video + completed rubric**, plus a **sample solution** and **general feedback**. **Read the general feedback.** It explains and expands on the individual comments, and many students skip it.
- Jay runs a final lab session on Friday (mainly for **Lab 8 sign-offs**).

## 2. Exam 1: Multiple choice `[02:00]`
- **20 questions**: the first are easy, the middle medium, the last hard (to **spread marks out**).
- **Two sample papers** are on Canvas → "End of module programming exam information".
- **Strategy:** answer the ones you're sure of first, then return. **No negative marking, so always guess** (random guessing averages ~20%, and that's accounted for).
- **No outside sources.** Recommended: do it first, in **full screen**. Phones away. Blank paper is OK. *(Previously an informal class test. It's now a formal exam, so expect formal invigilation.)*

## 3. Exam 2: Programming `[03:30]`
| | |
|---|---|
| Format | **5 questions, 6 marks each**, in **1h20** + extra time. **Rest breaks are added to your timer** (generously). The timer starts **when you click Start**, but the room may be needed afterwards |
| Content | **basic Java up to methods and arrays**. **No OO** (covered by the coursework) |
| Allowed | **anything you can look up**: notes, docs, StackOverflow *reading*, your own Google Doc of syntax (allowed, but knowing it is faster) |
| **Forbidden** | **communicating with anyone or anything**: messaging, phoning, **posting questions**, **any AI** (Claude, Copilot, ChatGPT… Don't get drawn into search-engine AI answers either) |
| Samples | **three sample papers**: *checksums*, *time*, *rewriting*. The real exam starts *harder* than the samples' first questions but doesn't get as hard as the *time* paper's last ones |
| Pre-release info | **published the day before**: background for the question theme. **Read it** |

### Before the start `[05:00]`
- **Open your tools *before* clicking Start.** Lab PCs sometimes need to **install IntelliJ** (the little install icon), which wastes minutes.
- **Practise on the lab PCs** beforehand. "How do I start IntelliJ?" in the exam is too late.
- **Have a backup:** an **online Java compiler** (URLs in **Chapter 0**). Each answer is only a few lines.
- **Make sure you can log in** (password, **authenticator**). Last year students were sent to the library to fix this and **lost time**.

### Worked sample questions `[10:12]`
**Q1: sum of two numbers** (`val1 = 42`, `val2 = 36`):
```java
public static int answer() {
    return val1 + val2;          // ✓   NOT "return 78;" or "return 42 + 36;"
}
```
**Q2: how many numbers in the array are odd?**
```java
public static int[] possOdds = { 1, 2, 3, ..., 49 };   // provided (replaced when testing)

public static int answer() {
    int countOdd = 0;
    for (int i = 0; i < possOdds.length; i++) {
        if (possOdds[i] % 2 == 1) {
            countOdd++;
        }
    }
    return countOdd;             // 25 → find it among the options
}
```
**Workflow:**
1. **Copy the template** into a class with **the same name** (e.g. `Odds`).
2. Write code **only in `answer()`** (extra helper methods are OK). **Don't rename or delete the provided variables.**
3. **Ignore Checkstyle.** Nothing is checked for style. It only has to **work**.
4. Run it, find the answer among the options, and tick it.
5. **Right-click → Open in Explorer**, find `src/YourClass.java`, **drag it to Auto-grader → Submit**.
6. It now shows results quickly. If it's slow, **move on and come back**.
- **Hidden setup failure** ("Error in setup") has only two possible causes: **your code doesn't compile**, or the **test code can't compile** because you changed or deleted provided variables. The setup is hidden so the new values aren't revealed.
- **Not submitting working code = no credit**, even if you ticked the right answer. **If your code doesn't use every provided variable, it's almost certainly wrong.**
- The instruction text is **the same on every question and every paper**. Learn it from the samples, then **skip it on the day**.

## 4. Final advice `[18:27]`
- **Practise the samples now.** About half the students never look at them or at the pre-release info.
- **You need to *know* the basics** (loops, arrays, conditions, methods) **without looking them up**. Students who look everything up get stuck adapting "nearly right" code and run out of time. Lookups should only be for **clarifying details**.
- **Why such strict rules?** To make sure everyone can **write simple programs on their own** before semester 2. Studies suggest **~1 in 3 people cheat when they think they won't be caught**.
- Enjoy the break, but **come back prepared**.

## Quick self-test
1. MCQ: is there negative marking? → **No, so always answer.**
2. How many programming questions, and how long? → **5 × 6 marks in 1h20 (+ extra time).**
3. What's allowed in the programming exam? → **Looking up anything online or in the notes. No communication, no AI.**
4. Why must you use the provided variables? → **Auto-grader replaces their values with hidden test data.**
5. "Error in setup" means? → **Your code doesn't compile, or you altered or deleted the provided variables.**
6. Does Checkstyle matter in the exam? → **No, only correctness.**
7. What should you do before clicking Start? → **Open IntelliJ (and a backup compiler), and make sure you can log in.**
8. What topics are on the programming exam? → **Basic Java up to methods and arrays. No OOP.**
9. What's released the day before? → **The pre-release background information for the question theme.**
10. Where do you find the sample papers? → **Canvas → "End of module programming exam information".**
