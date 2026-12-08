---
module: CS128
week: 7
lecture: 8
title: Classes and objects, fields, private and encapsulation, getters and setters, toString, the Card class sequence
sources: [Lab Session 7 task, Canvas Ch 10 example pages (Card Classes 1-6, Circle), Java Guide Ch 10 (topics only)]
tags: [CS128, CS128/week7, oop, classes, encapsulation, revision]
---

# L08 · Classes & Objects

> [!summary] In one minute
> A **class** is a blueprint; an **object** is one thing built from it with `new`. A class bundles **data (fields)** with the **methods** that work on it. Make fields **`private`** and give controlled access through **getters/setters** (**encapsulation**), so the class can check values and change its insides without breaking other code. Instance methods are **not `static`**: they act on one object (`card.getSuit()`). `toString()` gives a readable description. Classes are **nouns** (Planet, Star, Card); methods are **verbs**.

**Module:** [[CS128 Overview]] · **Prev:** [[L07 Methods]] · **Next:** [[L09 Constructors, Static & the Bank Example]] · **Practice:** [[CS128 W07 Practice - Classes & Objects]]

---

## 1. Class vs object
| | Class | Object |
|---|---|---|
| What | Blueprint / type | One instance |
| Example | `Planet` | Earth, Mars |
| Made by | writing `class Planet { ... }` | `new Planet(...)` |
| How many | one definition | as many as you like |

Each object has its **own copy** of the instance fields.

## 2. Why bother?
- Parallel arrays (`names[i]`, `masses[i]`, ...) are fragile: sort one and forget another and the data is scrambled.
- A `Planet` object keeps its data together, and an `ArrayList<Planet>` replaces all the parallel arrays.
- Classes model the problem in its own terms and make big programs manageable.

## 3. Building up a class step by step
Like the guide's Card classes 1–6, a class improves in stages (the exact versions are on the Canvas "Card Classes 1-6" page):

**1. Data only (public fields)**: works, but anyone can set `suit = "Banana"`.
```java
public class Card {
    public String suit;
    public int value;
}
```
**2. Private fields + getters/setters**: the class controls access.
```java
public class Card {
    private String suit;
    private int value;

    public String getSuit() { return suit; }
    public int getValue() { return value; }

    public void setValue(int newValue) {
        if (newValue >= 1 && newValue <= 13) {   // validate
            value = newValue;
        }
    }
}
```
**3. Behaviour methods**: `getName()` returns "Queen of Hearts" from value 12 and suit Hearts.

**4. `toString()`**: `System.out.println(card)` calls it automatically.
```java
@Override
public String toString() {
    return getName() + " of " + suit;
}
```
**5. Internal representation can change** (e.g. store suit as an int 0–3) without changing any code that uses the class. That's the payoff of encapsulation.

## 4. Using objects
```java
Card c = new Card();          // c holds a reference to a new Card
c.setValue(12);
System.out.println(c.getValue());

Card d = c;                   // same object, two names
d.setValue(1);                // c.getValue() is now 1 too
```
- A variable of class type holds a **reference** (or `null`). Calling a method on `null` → `NullPointerException`.
- `==` checks if two references are the **same object**. For "same contents", write an `equals` method.

## 5. Encapsulation and access
| Modifier | Visible from |
|---|---|
| `private` | inside this class only |
| (none) | same package |
| `public` | everywhere |

- Fields: **private**. Methods other classes need: **public**. Helpers: private.
- Only add setters where change makes sense. An immutable `Fruit` (name and colour fixed at creation) has getters only.
- Put test code in a **separate class/file** so it can't touch private members by accident.

## 6. Instance vs static (preview)
- Instance members belong to **each object** (`planet.getMass()`).
- `static` members belong to the **class** (`Math.sqrt`, constants, `main`). More in week 8.
- An instance method can use `this` to mean "the current object": `this.mass = mass;`.

## 7. Designing classes: nouns and verbs
- Underline **nouns** in the problem: candidates for classes or fields.
- **Verbs** become methods.
- Lab 7: the obvious class is **Planet**; the luminosity from Lab 3 belongs to the **Star**, not the planet, so there are two classes.

## 8. Money: why not double?
Floating-point can't represent 0.1 exactly, so sums of money drift. Store an integer number of the **smallest unit** (`long pence`) or use `BigDecimal`.

---

## ⚠️ Common mistakes
- Making fields `public` (breaks encapsulation).
- Making instance methods `static` (then they can't see the object's fields).
- Forgetting `new`: `Card c; c.setValue(3);` → not initialised / `NullPointerException`.
- Using `==` to compare objects' contents.
- Setters with no validation, or setters for things that should never change.
- Printing inside getters instead of returning.

## 🔗 Related
[[L07 Methods]] · [[L09 Constructors, Static & the Bank Example]] · [[L10 Unit Testing with JUnit]] · [[L11 Javadoc, UML & Software Engineering]]

## 🃏 Flashcards
#flashcards/CS128/classes

What is the difference between a class and an object?::A class is the blueprint/type; an object is one instance created with `new`
What is encapsulation?::Keeping fields private and controlling access through methods, hiding the internal representation
Why make fields private?::So the class can validate changes and change its internals without breaking other code
What is a getter? A setter?::A method returning a field's value; a method changing it (ideally with validation)
When is `toString()` called automatically?::When an object is printed or joined to a String
What does a class-type variable actually hold?::A reference to an object (or null)
What happens if you call a method on null?::`NullPointerException`
Should instance methods be static?::No: static methods belong to the class and can't use an object's fields
Classes are ___, methods are ___.::Nouns; verbs
Why store money as a long of pence rather than a double?::Doubles are inexact, so money is "gained" or "lost" in rounding
What does `this` mean inside an instance method?::The current object
Why put test code in a separate class?::So it can only use the public interface, not private members

## ✍️ Self-test
> [!question]- 1. Write a `Fruit` class with a name and colour that can't change after creation.
> ```java
> public class Fruit {
>     private final String name;
>     private final String colour;
>
>     public Fruit(String name, String colour) {
>         this.name = name;
>         this.colour = colour;
>     }
>
>     public String getName() { return name; }
>     public String getColour() { return colour; }
> }
> ```

> [!question]- 2. What's printed? `Card a = new Card(); a.setValue(5); Card b = a; b.setValue(9); System.out.println(a.getValue());`
> 9: a and b refer to the same Card.

> [!question]- 3. `setValue(20)` on the Card above. What happens?
> Nothing: validation rejects values outside 1–13, so the old value stays.

> [!question]- 4. Write `toString()` for `Money` (amount in cents as `long`, currency name) so 1000 Euro → "10.00 Euros".
> `return String.format("%d.%02d %ss", amount / 100, amount % 100, currency);` (negative amounts need extra care.)

> [!question]- 5. Why is `ArrayList<Planet>` better than five parallel ArrayLists?
> Each planet's data stays together, so it can't get out of step; adding a field touches one class; methods live with the data.

> [!question]- 6. In the planet lab, why should luminosity be in a separate class?
> It's a property of the star, not the planet. Several planets can share one star.

> [!question]- 7. Chessboard: how do you turn `(char col, int row)` into array indexes, and what do you validate?
> `board[row - 1][col - 'a']`. Check 1 ≤ row ≤ 8 and 'a' ≤ col ≤ 'h' first.

> [!question]- 8. What's the difference between `c1 == c2` and `c1.equals(c2)` for two Card objects?
> `==` asks if they're the same object. `equals` (if you've written it) compares contents; without overriding it, it behaves like `==`.
