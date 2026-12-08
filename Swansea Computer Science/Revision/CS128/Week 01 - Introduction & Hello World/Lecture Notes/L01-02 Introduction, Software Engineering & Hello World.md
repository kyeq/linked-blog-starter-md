---
module: CS128
week: 1
lecture: 1-2
title: Module introduction, programming vs software engineering, Hello World, compiling and running
sources: [Lectures 1-2, Lab Session 1 task, Java Guide Ch 0-1 (topics only)]
tags: [CS128, CS128/week1, java-basics, compiling, revision]
---

# L01-02 · Introduction, Software Engineering & Hello World

> [!summary] In one minute
> Java is a **compiled**, **strongly and statically typed**, **object-oriented** language. You write source in `Name.java`, compile it with **`javac Name.java`** (makes `Name.class`), then run it with **`java Name`** (no extension). The **class name must exactly match the file name**. Every program needs `public static void main(String[] args)`. Programming becomes **software engineering** once code must be on time, on budget, maintainable and *tested* (about half the budget goes on testing). Code is read by **people**, so layout, naming and comments matter.

**Module:** [[CS128 Overview]] · **Prev:** none · **Next:** [[L03 Numbers, Constants & Formatting]] · **Practice:** [[CS128 W01 Practice - Hello World & Basics]]

---

## 1. What the module is about
- Three strands: **programming**, **testing (systematically)**, **software engineering**.
- "Accuracy is the enemy of pedagogy" (Feynman): early explanations are simplified on purpose.
- You only learn by **practising**: labs, lab sign-offs, coursework.
- Assessment: **65% exam** (MCQ + practical programming, January), **20% coursework**, **15% labs**.
- Fowler: good programmers write code that **humans** can understand.

## 2. Programming vs software engineering
Real software must be:
- ready **on time**, **in budget**, **maintainable and changeable**, and it must **work**.
- That needs quality control, standards, testing and maintainability. Roughly **50% of the budget** goes into testing.

Development models:

| Model | Idea | Weakness |
|---|---|---|
| **Waterfall** | Requirements → design → code → test → maintain, one after another | Late feedback; changes are expensive |
| **Spiral** | Repeated loops of plan → risk analysis → build → evaluate | Heavier process |
| **Agile** | Short iterations, working software early, customer involved, embrace change | Needs discipline and close teamwork |

## 3. Programming paradigms
- **Procedural**: a sequence of instructions (the classic mainstream).
- **Functional**: no loops or assignments, just functions.
- **Logic**: give facts and questions, not instructions.
- **Object-oriented**: procedural + **classes and objects** (Java).

**Abstraction** = hiding detail. "Boil the kettle" hides "pick it up, take the lid off, fill it…". Methods and classes are abstractions.

## 4. Hello World
```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello World");
    }
}
```
- Saved as **`HelloWorld.java`**. Class names start with a **capital**, no spaces or underscores.
- `main` is where execution starts.
- `System.out.println(x)` prints `x` then a newline. `System.out.print(x)` prints with **no** newline.
- Every statement ends in `;`. Blocks go in `{ }`.

## 5. Compile, then run
| Step | Command | Result |
|---|---|---|
| Compile | `javac HelloWorld.java` | Creates `HelloWorld.class` (bytecode) or prints compiler errors |
| Run | `java HelloWorld` | Runs the bytecode on the JVM (interpreter) |
| List files | `ls` (Mac) / `dir` (Windows) | Shows the new `.class` |

- `javac` = **compiler**, `java` = **interpreter/JVM**. IDEs hide the compile step, but it still happens.
- Use a **JDK** (not just a JRE) and an **LTS** version: 17, 21 or 25. The labs and autograder use **17**.
- Packages: IDEs like IntelliJ may add `package xyz;` at the top. Remove it for this module (the autograder expects none).

### Reading a compiler error
```
HelloWorld.java:3: error: ';' expected
        System.out.println("Hello World")
                                         ^
```
- **File:line**, the **message**, and the **`^`** pointing near the problem.
- Syntax is case-sensitive: `Println` gives *cannot find symbol*. "Lots of rules and no mercy."

## 6. Variables and input
```java
import java.util.Scanner;

public class HelloYou {
    public static void main(String[] args) {
        Scanner in = new Scanner(System.in);   // reads from the keyboard
        System.out.print("What is your name? ");
        String name = in.nextLine();
        System.out.println("Hello " + name);
    }
}
```
- **Declare** with `type name = value;` or declare now and **assign** later.
- A variable holds **one thing at a time**. Assigning replaces the old value.
- `+` with a String **joins** (concatenates): `"vanilla" + "icecream"` → `vanillaicecream` (no space added).
- `println(4 + 3.5)` prints `7.5`, but `println("4+3.5")` prints the text `4+3.5`.
- The Scanner variable name (`in`) is your choice.

## 7. Layout and comments
- Indent every block consistently. Either brace style is fine, but be consistent.
- `// one line` and `/* multi-line */`. `/** Javadoc */` comes later (week 10).
- Comment **what and why**, not the obvious. Don't comment every line; the code should mostly explain itself.
- A good layout for the lab: one comment at the top saying what the program does, and one before each block.

## 8. Problem-solving advice
- **Divide and conquer**: break the problem into steps.
- Write it in **words**, then **pseudocode**, then Java. Flowcharts help for decisions and loops.
- Build in **stages**, compiling and testing each one.

---

## ⚠️ Common mistakes
- File name ≠ class name (`Hello.java` containing `class HelloWorld`) → compile error.
- Running `java HelloWorld.class` or `java HelloWorld.java` in the old style. Use `java HelloWorld`.
- Missing `;`, mismatched `{ }`, `Println` / `system` capitalisation.
- Curly "smart quotes" pasted from a document → `illegal character`.
- Forgetting `import java.util.Scanner;`.
- Expecting `+` to add a space when joining strings.

## 🔗 Related
[[L03 Numbers, Constants & Formatting]] · [[CS128 Cheat Sheet]] · [[CS128 Exam Prep]]

## 🃏 Flashcards
#flashcards/CS128/basics

What command compiles `Hello.java`?::`javac Hello.java`, which creates `Hello.class`
What command runs the compiled program Hello?::`java Hello` (no file extension)
What must the file name of `public class Planet` be?::`Planet.java`, matching exactly, including case
What is the difference between `print` and `println`?::`println` adds a newline after the output; `print` does not
Java is ___ and ___ typed.::Strongly and statically typed: every variable has a fixed declared type checked at compile time
Which Java versions should you use for this module?::An LTS JDK: 17, 21 or 25 (labs and autograder use 17)
What does `"vanilla" + "icecream"` produce?::`vanillaicecream`: concatenation adds no space
What is abstraction?::Hiding detail behind a simpler idea, e.g. "boil the kettle"
About how much of a software budget typically goes on testing?::Around half
What three parts does a Java compiler error show?::The file and line number, the error message, and a `^` marking where the error was found
How do you create a keyboard reader?::`Scanner in = new Scanner(System.in);` with `import java.util.Scanner;`

## ✍️ Self-test
> [!question]- 1. What two steps turn `Hello.java` into running output, and what program does each?
> Compile with `javac` (the compiler) into `Hello.class` bytecode, then run with `java` (the JVM interpreter).

> [!question]- 2. Spot the two errors: `public class Hello { public static void main(String[] args) { System.out.Println("Hi") } }`
> `Println` should be `println`, and the statement is missing `;`.

> [!question]- 3. What does `System.out.println(4 + 3.5);` print? And `System.out.println("4" + 3.5);`?
> `7.5`. Then `43.5`, because a String on the left makes `+` mean concatenation.

> [!question]- 4. Write a statement that prints `What is your planet? ` and leaves the cursor on the same line.
> `System.out.print("What is your planet? ");` (note the trailing space).

> [!question]- 5. Name the four development models or paradigms mentioned and say which one Java is.
> Paradigms: procedural, functional, logic, object-oriented. Java is object-oriented (procedural + classes/objects).

> [!question]- 6. Why does the module care so much about readable code?
> Programs are read by people (including future you), software is collaborative, and maintenance is a big part of the cost.

> [!question]- 7. Give one advantage of Agile over Waterfall.
> Working software and feedback arrive early, so changing requirements are cheaper to handle.

> [!question]- 8. You get `cannot find symbol ... class Scanner`. What's the fix?
> Add `import java.util.Scanner;` at the top of the file.
