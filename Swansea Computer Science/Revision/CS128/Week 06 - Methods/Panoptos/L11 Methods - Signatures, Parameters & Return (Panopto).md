---
module: CS128
week: 6
lecture: 11
title: "Methods: signatures, parameters, return values, void, call-by-value, side effects"
source: Panopto recording "CS-128 Lecture 11" (44 min, Neil Harman), auto-captions
tags: [CS128, CS128/week6, panopto, java, methods, parameters, return, void, call-by-value, recursion, revision]
---

# L11 · Methods: Signatures, Parameters & Return (Panopto notes)

> [!summary] In one minute
> Repeating the "safely read an int" code for the year, month and day breaks **DRY** and makes `main` too long to see at once. **Methods** package code under a name. (Don't call them subroutines, procedures or functions: that's older terminology.) **Signature:** `static int div3(int value)` = **return type**, **name** (lowerCamelCase), **parameters** (type + name, comma-separated). Use **`return`** to send a value back. **`void`** = returns nothing. A call can go **anywhere a value of that type fits**, including inside another call (`div3(div3(36))`). **Arguments are matched by type and position, not by name.** **Java is call-by-value:** a parameter is a **copy**, so changing it doesn't affect the caller's variable. Mark parameters **`final`**. **Methods are a structuring tool, not just for reuse:** fit on **one screen**, do **one thing** (if your description says "**and**", split it), and have **one header comment**. **Pass data in as parameters and return results.** Don't use "global" variables or **side effects** (not referentially transparent). **Avoid recursion in this module** (Fibonacci example in the notes).

**Prev:** [[L10 ArrayLists (Panopto)]] · **Next:** [[L12 References, Exam Format & AI-Generated Tests (Panopto)]] · **Transcript:** [[transcripts/CS-128 Lecture 11|Lecture 11 transcript]]

---

## 1. Motivation: repeated input code `[00:01]`
- **Valid-date program (Chapter 4 algorithm):** read **year** (≥ 1), **month** (1–12) and **day** (1–31), each using the **two nested loops** from Chapter 7 (not an int → ask again, out of range → ask again).
- That validation code is copy-pasted **three times**. Only the messages and the range differ.
- **Problems:** it breaks **DRY**, and `main` gets so long you have to scroll, so it's **harder to understand**.

## 2. Anatomy of a method `[04:08]`
```java
/** Integer-divides value by 3. */
static int div3(final int value) {   // signature: return type, name, parameters
    int myVariable = value / 3;
    return myVariable;               // go back to the caller with this value
}
```
| Part | Here | Meaning |
|---|---|---|
| `static` | | "magic word, just do it for now" (explained in a few weeks) |
| **Return type** | `int` | the type of value sent back |
| **Name** | `div3` | **lowerCamelCase**, meaningful (like variables. The brackets show it's a method) |
| **Parameters** | `(int value)` | the **data it needs**: **type + name**, comma-separated |
| **Body** | `{ … }` | the code |
| **`return`** | `return myVariable;` | ends the method and passes the value back to where it was **called from** |

**Calling:**
```java
int result = div3(9);              // 3
int someValue = 17;
div3(someValue);                   // 5   (any int expression works)
div3(someValue + 1);               // 6
div3(someValue + 1) * 4;           // 24  (use a call anywhere an int fits)
div3(div3(36));                    // div3(12) = 4  (nested calls)
```
- **Argument names don't have to match parameter names.** Arguments are matched **by position and type**. `div3("hello")` is a **compile error**.
- Don't call variables `param`. Use meaningful names.

## 3. `void` methods `[13:55]`
```java
static void printNTimes(final int num, final String message) {   // two parameters
    for (int i = 0; i < num; i++) {
        System.out.println(message);
    }
}
printNTimes(5, "lemon");
printNTimes(param, fruit + " lemon");
```
- **`void`** = "no type": nothing is returned (a convention from **C**), so there's no `return value;`.
- A bare `return;` exits early, but **it's usually poor practice. Avoid it.**
- You've used methods all along: `System.out.println(...)` (void), `in.hasNextInt()`, `in.nextInt()`. **No parameters? You still write `()`**, which is how you know it's a method. (The `in.` part comes next week.)

## 4. Parameters are copies (call-by-value) `[20:29]`
```java
static int div3(int value) {
    int myVariable = value / 3;
    value++;                                   // changes the LOCAL copy only
    System.out.println("Local value " + value); // 18
    return myVariable;
}
int someValue = 17;
System.out.println(div3(someValue));  // 5
System.out.println(someValue);        // 17 (unchanged!)
```
- **Call by value:** the parameter is a **new variable initialised with a copy** of the argument. Changes are **thrown away** when the method returns.
- **Style:** treat parameters as **sacrosanct**. Don't reassign them. **Declare them `final`** so the compiler enforces this ("cannot assign a value to final variable").

> [!note] Have an opinion!
> When the class was asked to vote on 17 vs 18, few people did. "**You're being trained to have opinions. That's what you'll be paid for.** This is the place where you're allowed to be wrong."

## 5. More examples `[27:00]`
```java
static int sumToN(final int n) {               // 1 + 2 + … + n
    int sum = 0;
    for (int i = 1; i <= n; i++) { sum += i; }
    return sum;                                // sumToN(11) = 66
}

static int averageOfArray(final int[] data) {  // arrays can be parameters too
    int sum = 0;
    for (int value : data) { sum += value; }
    return sum / data.length;                  // {5, 3, 7, 11, 9} → 7
}
```
Meaningful names also help **AI autocomplete** guess what you mean.

## 6. Ground rules for methods `[31:00]`
1. **Sensible names.**
2. **At most about one screen long.** If you have to scroll, break it up.
3. **Do one thing.** If describing it needs the word "**and**", that's probably two methods. (Lots of 2–3 line methods can be very readable, and modern compilers make the efficiency worry irrelevant.)
4. **One comment at the top** saying *what* it does (not how). If you need comments inside, it's probably several methods. **A method is the natural "logical block".**
5. **Make parameters `final`.**
6. **Methods are for structure, not just reuse.** Each one can be understood **on its own**.

> [!warning] Side effects and "global" variables `[33:00]`
> ```java
> static int notAGoodIdea = 24;   // ✗ variable outside main
> static int notAGoodAnswer;
> static void badDiv3() { notAGoodAnswer = notAGoodIdea / 3; }
> badDiv3();
> System.out.println(notAGoodAnswer);   // 8, but where did it come from?
> ```
> It isn't **referentially transparent**: from the call you can't see what data it uses or what it changes. **Pass data in as parameters and return results.** (Later you'll see *legitimate* reasons to put things outside methods. Avoiding parameters isn't one.)

## 7. Recursion: avoid it (for now) `[39:05]`
- A method that **calls itself** is **recursive**. Examples: `factorial(n) = n × factorial(n − 1)`, or `if (value > 1) return doesThisWork(value / 2);`.
- It's elegant and common in maths, but **often expensive in resources**. See the **Fibonacci loop vs recursion** example in the notes.
- **No good reason to use it in this module** (more next semester).

## 8. A real reusable method: `getAnInt` `[41:12]`
```java
static int getAnInt(final String message, final String errorMessage) {
    Scanner in = new Scanner(System.in);
    System.out.print(message);
    while (!in.hasNextInt()) {
        System.out.println(errorMessage);
        in.next();
        System.out.print(message);
    }
    int val = in.nextInt();
    in.close();          // optional: resources are released when the method ends anyway
    return val;
}
```
- It's **parameterised by its messages**, so you can reuse it for year, month and day. (The range check comes next lecture.)
- Next lecture: finish the date example, plus **how the programming exam works** (Auto-grader, January).

## Quick self-test
1. What three things does a signature specify? → **Return type, name, parameters (types + names).**
2. What does `void` mean? → **The method returns nothing.**
3. Must argument variable names match the parameter names? → **No, only the types and order.**
4. `int x = 17; div3(x);`. If div3 does `value++`, what is x afterwards? → **17 (call-by-value copy).**
5. Why mark parameters `final`? → **To stop them being reassigned. Treat them as read-only.**
6. What's the "and" test? → **If the description needs "and", split it into two methods.**
7. How long should a method be? → **No more than about one screen.**
8. What's wrong with methods that read and set variables outside themselves? → **Hidden side effects, not referentially transparent.**
9. Can a method call be an argument? → **Yes, e.g. `div3(div3(36))` = 4.**
10. What's recursion, and should you use it here? → **A method calling itself. Avoid it in this module (resource cost).**
