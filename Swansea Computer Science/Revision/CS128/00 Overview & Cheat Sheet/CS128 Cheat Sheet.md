---
module: CS128
type: cheat-sheet
tags: [CS128, cheat-sheet, revision]
---

# CS128 Cheat Sheet

**Module:** [[CS128 Overview]] · [[CS128 Exam Prep]]

## Program skeleton
```java
import java.util.Scanner;
import java.util.ArrayList;

public class MyProgram {                         // file: MyProgram.java
    private static final double KM_IN_AU = 149597871;

    public static void main(String[] args) {
        Scanner in = new Scanner(System.in);
        System.out.print("Prompt: ");
        double value = in.nextDouble();
        System.out.printf("Result: %.3f%n", value * KM_IN_AU);
    }
}
```
Compile `javac MyProgram.java` · run `java MyProgram`

## Types
| Type | Example | Notes |
|---|---|---|
| `int` | `42` | ±2.1 billion |
| `long` | `42L` | big whole numbers, time in ms |
| `double` | `3.14` | inexact; compare with tolerance |
| `boolean` | `true` | |
| `char` | `'a'` | a number: `'c' - 'a'` = 2 |
| `byte` | `(byte) 7` | 8-bit, −128 to 127 |
| `String` | `"hi"` | object; `.equals()`, immutable |

Casting: `(int) 3.9` → 3 · `(double) a / b` · `Math.round(x)`

## Operators
- Precedence: `()` → unary → `* / %` → `+ -` → `=`
- `7/2` = 3 · `7%2` = 1 · `7/2.0` = 3.5
- `"A" + 1 + 2` = `A12` · `1 + 2 + "A"` = `3A`
- `&&` `||` `!` (short-circuit) · `==` vs `.equals`
- Bitwise: `&` `|` `<<` `>>>` (zero fill) `>>` (sign fill)

## printf
`%d` int · `%.2f` 2 dp · `%s` string · `%n` newline · `%8.2f` width 8 · `%,d` commas

## Decisions
```java
if (a) { } else if (b) { } else { }
switch (s) { case "x": ...; break; default: ... }
String r = cond ? "yes" : "no";
```

## Loops
```java
while (cond) { ... update ... }
do { ... } while (cond);
for (int i = 0; i < n; i++) { }
for (String s : list) { }
```
for = known count · while = unknown, maybe 0 · do-while = at least once

## Safe input
```java
while (!in.hasNextInt()) { in.next(); System.out.print(prompt); }
int n = in.nextInt();
in.nextLine();   // clear newline before a nextLine()
```

## Arrays and ArrayLists
| Array | ArrayList |
|---|---|
| `int[] a = new int[5];` | `ArrayList<Integer> l = new ArrayList<>();` |
| `a[i]`, `a[i] = x` | `l.get(i)`, `l.set(i, x)` |
| `a.length` | `l.size()` |
| fixed size | `add(x)`, `add(i, x)`, `remove(i)`, `contains`, `indexOf` |

`new ArrayList<>(Arrays.asList(arr))` · `Arrays.toString(a)` · `Arrays.equals(a, b)` · 2D: `int[][] g = new int[8][8];`

## Methods
```java
public static double gravity(double mass, double radius) {
    return mass / (radius * radius);
}
```
Pass by value (references copied) · `void` returns nothing · recursion needs a base case

## Classes
```java
public class Planet {
    private String name;                  // fields private
    private double mass;
    private static int count = 0;         // shared by all

    public Planet(String name, double mass) {   // constructor: no return type
        this.name = name;
        this.mass = mass;
        count++;
    }

    public double getMass() { return mass; }
    public void setMass(double mass) { if (mass > 0) this.mass = mass; }

    @Override
    public String toString() { return name + " (" + mass + " Earths)"; }
}
```

## JUnit 5
```java
@BeforeEach void setUp() { p = new Planet("Earth", 1.0); }
@Test void earthMassIsOne() { Assertions.assertEquals(1.0, p.getMass(), 0.001); }
```
`assertEquals(expected, actual[, delta])` · `assertTrue/False` · `assertNull` · `assertThrows(X.class, () -> ...)`
Test: normal · boundary (39/40/41) · invalid

## Javadoc
`/** Summary. @param x ... @return ... @throws ... */` · `{@link C#m}` · `@see` · `{@code}`

## UML class diagram
`+` public · `-` private · `name : Type` · `method(p : T) : R` · `1 ── *` multiplicity

## Time (exam)
```java
DateTimeFormatter df = DateTimeFormatter.ofPattern("yyyy/MM/dd HH:mm:ss");
long ms = LocalDateTime.parse(s, df).atZone(ZoneId.systemDefault()).toInstant().toEpochMilli();
```
ms → s `/1000` → min `/60` → h `/60` → days `/24`

## Rewriting (exam)
`do { before = s; s = s.replaceAll("AB", "x"); ... } while (!s.equals(before));`

## Top 12 traps
1. `str == "x"` 2. `5/4` = 1 3. `<= length` 4. missing `break` 5. `if (x);` 6. `nextInt` then `nextLine` 7. `count` not initialised 8. `ArrayList<int>` 9. static method using fields 10. constructor with `void` 11. `value = value` shadowing 12. `s.replaceAll(...)` not assigned
