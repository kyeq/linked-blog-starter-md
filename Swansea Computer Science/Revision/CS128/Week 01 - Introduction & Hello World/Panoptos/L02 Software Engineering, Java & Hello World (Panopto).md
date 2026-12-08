---
module: CS128
week: 1
lecture: 2
title: Software Engineering, Java & Hello World
source: Panopto recording "CS-128 Lecture 2" (50 min, Neil Harman), auto-captions
tags: [CS128, CS128/week1, panopto, java, hello-world, compiler, variables, types, revision]
---

# L02 · Software Engineering, Java & Hello World (Panopto notes)

> [!summary] In one minute
> Java is **"lots of rules and no mercy"**: attention to detail is everything. Software development is **engineering**: code must be **on time, on budget, maintainable and working** (testing ≈ **half the budget**, ~90% for airliners). You'll mostly **maintain other people's code**, so write it to be **readable**. Java is **compiled** (all errors are caught before running), **strongly and statically typed**, **runtime-checked**, and **object-oriented**. The workflow: write `HelloWorld.java` → **`javac HelloWorld.java`** → `HelloWorld.class` → **`java HelloWorld`**. The **class name must match the filename**. Statements end with **`;`**. **Variables** are declared with a **type** (`String text;`, `int value = 5;`) and can't hold another type. Read `=` as **"becomes"**. `+` both **adds numbers** and **joins strings**. Use **comments** (`//`, `/* */`) and **meaningful camelCase names**.

**Prev:** [[L01 Module Introduction (Panopto)]] · **Next:** [[L03 Input, Arithmetic & Data Types (Panopto)]] · **Transcript:** [[transcripts/CS-128 Lecture 2|Lecture 2 transcript]]

---

## 1. From novelty to engineering `[00:04]`
- Early computational devices were **novelties**: the **Antikythera mechanism** (an ancient astronomical calculator, Athens), **Jacquard's punched-card loom** (early 1800s; the slide shows a portrait *woven* by it), **Babbage's** (unfinished) mechanical computer, and the first real electronic computers (some programmed by **plugging wires**, so not fully software-driven).
- Now we *know* it works, so it's **engineering**. Code must be:
  - **On time** and **on budget** (historically big problems).
  - **Maintainable and changeable**. Unlike a bridge, people expect to "add a lane" to software after 5 years.
  - **Working**: lives, identities, finances and your employer depend on it.
- That means **quality control, standards, testing**. **Testing ≈ 50% of a typical budget, ~90% for airliner software.**
- **Software engineering** = *how* we manage the process (not just writing code), including maintenance over time.
- **Good news:** beginners know more than they think (it's partly common sense and project management). **Bad news:** experienced coders may know less than they think.

## 2. Programming is like cooking `[04:06]`
- **Data = ingredients, program = recipe.** Following a recipe is easy. The hard part is being handed ingredients and told "make a lemon cheesecake" and working out *how*.
- **Strategies:** start simple (toast before cheesecake), **divide the problem** (base + topping), **practise and experiment**. Nobody gets something complex right first time.
- Real development is **collaborative**, so you must write **readable, maintainable code**. A typical job: you and 5 others maintain **10 million lines started 30 years ago**. You're the code's temporary **custodian**.
- **The syntax is the easy bit. The hard part is turning a problem into a solution**: decomposition, algorithms, professionalism.

## 3. Java's properties `[08:08]`
- Hello World in dozens of languages shows **shared features**: `{ }` braces for grouping, `public`, `class`, `public static void main`. Java's family tree goes back to **BCPL** (1960s).

| Property | Meaning | Why it helps |
|---|---|---|
| **Compiled** | a **compiler** checks and translates the *whole* program **before** it runs | catches errors early. Interpreted languages fail only when execution reaches the bad line (maybe years later) |
| **Strongly & statically typed** | you **declare the type** of every variable, and it **can't change** | no guessing about what you meant, so fewer errors |
| **Runtime checked** | checks while running (e.g. illegal memory access) and **stops with an error** | errors surface immediately instead of corrupting things silently |
| **Object-oriented** | procedural code + **classes and objects** | today's mainstream paradigm (more at the end of the module and in semester 2) |
- **Paradigms:** procedural (the long-time mainstream), **logic** (state relationships, ask questions), **functional** (no loops, no assignment: now creeping into Java, but **not assessed**), **object-oriented** (mainstream).
- **Abstraction:** billions of transistors, each modelled by "hideous partial differential equations" → switches → gates → … → high-level languages. Languages keep getting **more abstract** ("boil the water", not "operate the kettle").

## 4. Tools: start simple, then move to an IDE `[16:15]`
- **IDE (e.g. IntelliJ)** = an airliner: complex, but it does loads for you (**auto-compiles**, suggests code). **Text editor + command line** = a simple light aircraft: less help, but less intimidating.
- **Start with the command line and editor** (for the first lab) so you understand **compiling** and have an **emergency fallback**. Then **move to an IDE** (IntelliJ recommended; Eclipse, NetBeans and VS Code are OK). Don't just stick with what you know: university is about learning to **teach yourself** new tools.
- **Read Chapter 0** on Canvas (Windows vs Mac setup, which Java to install, style checker). Read **"Lab sessions start here"**: **lab PCs run Java differently** from your laptop, and **the exam is on lab PCs**, so learn how to use them.
- The command line matters professionally (scripts, automation).

## 5. Demo: Hello World `[22:19]`
```sh
java -version    # runtime   (25.0.1 in the demo)
javac -version   # compiler: you need BOTH
```
**Save the file first** (as `HelloWorld.java`) so the editor (Notepad++ on Windows) knows it's Java: **syntax colouring** and **auto-indenting**.
```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello World");
    }
}
```
| Piece | Notes |
|---|---|
| `public`, `class`, `static`, `void` | **reserved words** (purple). They can't be used as names |
| `HelloWorld` | an **identifier** (a made-up name). **Must match the filename exactly**: `HelloWorld.java` |
| Class names | **UpperCamelCase**: capital first letter, capital for each word, no spaces or underscores |
| `main` | an identifier, chosen historically as **where the program starts** |
| `System.out.println(...)` | **print** the text + a new line |
| `"Hello World"` | a **string literal**: a sequence of characters, *literally* that value |
| `;` | ends each **statement** ("Python programmers take note") |
| `{ }` | group code. **Indent** one level (4 spaces) inside each brace |
*(Treat the rest as "magic words" for now. All of it will be explained by Christmas.)*

```sh
javac HelloWorld.java   # compile → silent = success ("no news is good news") → creates HelloWorld.class
java HelloWorld         # run → Hello World   (NOT java HelloWorld.class)
```
- **Errors:** remove the `;` → `HelloWorld.java:3: error: ';' expected`, with the line and a caret. The compiler points to where it *noticed* the problem, which **may be after the real mistake**. Some messages are cryptic.
- **Remember to save** before recompiling. ↑ recalls previous commands.
- Statements run **in order** (a **sequential / straight-line** program). Choices (`if`) and repetition (loops) come later.
- **No mercy:** Java *could* guess missing semicolons, but doing so made programmers sloppy.

## 6. Variables & types `[34:32]`
```java
String text;              // DECLARATION: reserve memory named 'text' that holds Strings
text = "Hello World";     // assignment
System.out.println(text);
text = "Something else";  // a variable's value can change
```
- A **variable** = a **named piece of memory** (instead of a numeric memory address).
- `text = 5;` → **compile error: incompatible types**. A `String` variable can't hold an `int`. `"5"` (in quotes) is fine: it's text, not a number you can do arithmetic on.
```java
int value = 5;            // declare + initialise in one line
value = value + 1;        // read '=' as "BECOMES": value becomes value + 1
```
> [!warning] Common mistake
> Only write the **type once**, when you declare the variable. `int volumeInGallons = volumeInGallons + 1;` later is wrong. It should be `volumeInGallons = volumeInGallons + 1;`

## 7. A bigger example: VolumeConverter `[40:38]`
```java
/* Program to convert gallons to litres */
public class VolumeConverter {
    public static void main(String[] args) {
        int volumeInGallons = 5;          // meaningful name → no comment needed
        System.out.println(volumeInGallons + " gallons is "
                + volumeInGallons * 4.54609 + " litres");
    }
}
```
- **Comments:** `/* … */` (multi-line) and `// …` (to the end of the line). Don't overdo them. A **meaningful name** beats `int volume; // in gallons`.
- **Variable names:** **lowerCamelCase** (`volumeInGallons`). Class names: **UpperCamelCase**.
- **`+` is overloaded:** **addition** for numbers and **concatenation** for strings ("gallons is " + number → text).
- **Long lines** (e.g. 90 columns) are hard to read. **Break them** at a sensible point (not inside a string literal). Java reads it as **one statement**, and the **style checker** will flag long lines.
- The output showed ugly decimals like `22.7304999999…` (floating point). Formatting is fixed later and covered in the notes.
- Next: **reading input** from the user (Friday's lab).

## Quick self-test
1. What do `javac` and `java` each do? → **Compile `.java` → `.class`; run the class.**
2. What must the file containing `public class VolumeConverter` be called? → **`VolumeConverter.java`**
3. Run it with `java VolumeConverter.class`? → **No: `java VolumeConverter`**
4. What does "statically typed" mean? → **A variable's type is declared and fixed.**
5. What happens if you assign `5` to a `String`? → **Compile error: incompatible types.**
6. How do you read `x = x + 1`? → **x becomes x + 1**
7. Two uses of `+`? → **Addition and string concatenation (overloading).**
8. Naming conventions? → **Classes: UpperCamelCase. Variables: lowerCamelCase.**
9. Why is testing a big deal? → **About half of software budgets (around 90% for airliners).**
10. Why start with the command line before an IDE? → **To understand compiling, and as a fallback (the exam uses lab PCs).**
