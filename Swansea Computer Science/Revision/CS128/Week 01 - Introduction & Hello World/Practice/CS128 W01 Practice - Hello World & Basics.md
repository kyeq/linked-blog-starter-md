---
module: CS128
week: 1
type: practice
sources: [Lab Session 1 task, Lectures 1-2]
tags: [CS128, CS128/week1, practice]
---

# W01 Practice · Hello World & Basics

Based on **Lab Session 1**. Type each program yourself (no copy-paste), compile with `javac`, run with `java`.
Notes: [[L01-02 Introduction, Software Engineering & Hello World]]

## Predict the output
> [!question]- 1. `System.out.println(4+3.5);` and `System.out.println("4+3.5");`
> `7.5` then `4+3.5`. The quotes make it text.

> [!question]- 2. `System.out.println(17 * 1.75);`
> `29.75`.

> [!question]- 3. `System.out.println(687/365);` (Mars orbit in Earth years)
> `1`. Both are `int`, so integer division throws away the fraction. Use `687/365.0` to get `1.882...`.

> [!question]- 4. `System.out.print("A"); System.out.println("B"); System.out.print("C");`
> `AB` on one line, then `C` on the next.

> [!question]- 5. `System.out.println("vanilla" + "icecream");` How do you add a space?
> `vanillaicecream`. Use `"vanilla" + " " + "icecream"` or put a space inside one string.

## Fix the compiler errors
> [!question]- 6. `public class Hello { public static void Main(String[] args) { System.out.println("Hi"); } }` compiles but won't run. Why?
> `Main` must be `main`. Java finds no `main` method, so it can't start the program.

> [!question]- 7. The file is `hello.java` and holds `public class Hello`. What happens?
> Compile error: a public class must be in a file with exactly the same name, `Hello.java`.

> [!question]- 8. `String name = in.nextLine()` reports `';' expected`. Which line does the error point at?
> Usually the line of the missing `;` (the `^` sits just after it), occasionally the next line. Look at the line given and the one before.

## Write it
> [!question]- 9. Write `HelloYou`: ask for a name and greet the person, with the answer on the same line as the question.
> ```java
> import java.util.Scanner;
>
> /* Asks for the user's name and greets them. */
> public class HelloYou {
>     public static void main(String[] args) {
>         Scanner in = new Scanner(System.in);
>
>         // Ask for the name and greet
>         System.out.print("What is your name? ");
>         String name = in.nextLine();
>         System.out.println("Hello " + name + "!");
>     }
> }
> ```

> [!question]- 10. Sign-off style: extend it to a 2-question dialogue about a planet, answers on the same line, commented properly.
> ```java
> import java.util.Scanner;
>
> /* A short question-and-answer dialogue about the user's planet. */
> public class PlanetChat {
>     public static void main(String[] args) {
>         Scanner keyboard = new Scanner(System.in);
>
>         // Planet name: ask, read, respond
>         System.out.print("What is the name of your planet? ");
>         String planet = keyboard.nextLine();
>         System.out.println(planet + " sounds lovely.");
>
>         // Star name: ask, read, respond
>         System.out.print("What star does it orbit? ");
>         String star = keyboard.nextLine();
>         System.out.println("So " + planet + " orbits " + star + ".");
>     }
> }
> ```

> [!question]- 11. Optional extra: miles to km (1 mile = 1.609 km). Read a whole number of miles and print the km.
> ```java
> Scanner in = new Scanner(System.in);
> System.out.print("Miles: ");
> int miles = in.nextInt();
> System.out.println(miles + " miles is " + miles * 1.609 + " km");
> ```

## Concepts
> [!question]- 12. Why must you sign off a lab in the lab session rather than just uploading it?
> Sign-off is in person in the lab of that week or the next; that's when the TA checks you understand it.

> [!question]- 13. Explain "compiled" vs "interpreted" for Java in one sentence each.
> `javac` compiles the whole source into bytecode, checking for errors first; the `java` JVM then interprets/runs that bytecode.
