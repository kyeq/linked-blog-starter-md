---
module: CS128
week: 8
lecture: 9
title: Constructors, this, overloading, static vs instance, nouns and verbs, classes that use classes, the Bank example
sources: [Canvas Ch 11-12 example pages (Card Classes 7-10, Point/Line, Cash Register, Static, Bank), Java Guide Ch 11-12 (topics only)]
tags: [CS128, CS128/week8, oop, constructors, static, revision]
---

# L09 · Constructors, Static & the Bank Example

> [!summary] In one minute
> A **constructor** has the class's name and **no return type**; it runs on `new` and sets up a valid object. Use `this.field = param` when names clash. You can **overload** constructors and **chain** them with `this(...)`. If you write no constructor, Java gives a default no-argument one; write any constructor and that default disappears. **`static`** fields/methods belong to the **class** (one shared copy); instance ones belong to **each object**. Real programs are several classes working together: the **Bank** example has `BankAccount` (one account), `Bank` (an `ArrayList<BankAccount>`) and a `Menu` class for input/output.

**Module:** [[CS128 Overview]] · **Prev:** [[L08 Classes & Objects]] · **Next:** [[L10 Unit Testing with JUnit]] · **Practice:** [[CS128 W08 Practice - Constructors, Static & Bank]]

---

## 1. Constructors
```java
public class Card {
    private int value;
    private String suit;

    public Card(int value, String suit) {   // same name as class, no return type
        this.value = value;
        this.suit = suit;
    }
}

Card c = new Card(12, "Hearts");
```
- Guarantees every object starts **valid**: no half-built cards.
- Validate in the constructor (reject or correct bad values, or throw an exception).
- `this.value` = the field; plain `value` = the parameter (it **shadows** the field).

### Default constructor
- No constructor written → Java supplies `public Card() {}`.
- Write *any* constructor and the default **goes away**: `new Card()` then fails to compile unless you write it yourself.

### Overloading and chaining
```java
public Card(int value, String suit) { ... }
public Card(int value) {
    this(value, "Spades");     // call the other constructor; must be the first line
}
```

## 2. Improving a class step by step
The guide's Card classes 7–10 keep refining one class. The general direction (check the Canvas "Card Classes 7-10" page for the exact steps):
- a constructor replaces "create, then call setters";
- validation moves into the constructor;
- setters that shouldn't exist are removed, so objects can be immutable;
- `toString` (and `equals` where needed) are overridden.

## 3. static vs instance
| | static | instance |
|---|---|---|
| Belongs to | the class | each object |
| Copies | one, shared | one per object |
| Access | `ClassName.member` | `object.member` |
| Can use instance fields? | **no** | yes |
| Examples | `Math.sqrt`, constants, `main`, object counters | `getMass()`, `deposit()` |

```java
public class BankAccount {
    private static int nextAccountNumber = 1000;   // shared counter
    private final int accountNumber;               // each account's own

    public BankAccount() {
        accountNumber = nextAccountNumber;
        nextAccountNumber++;
    }
}
```
- Good uses of static: constants, utility methods with no state, counters/ID generators.
- Bad use: making everything static to "make it compile". That throws away objects.

## 4. Classes using classes
- **Point, Line, LineSequence**: a `Line` has two `Point`s; a `LineSequence` has an `ArrayList<Point>`. Objects as fields = **composition** ("has-a").
- **Cash register + Menu**: separate the **logic** (register) from the **user interface** (menu reading input). Logic classes shouldn't print or read; that keeps them testable.

## 5. The Bank example
The guide splits it into an account class, a bank class and a menu class. The method names below are a typical version of that design; the Canvas "Bank Example Code" page has the exact code.

| Class | Job | Key methods |
|---|---|---|
| `BankAccount` | One account: number, holder, balance (in pence) | `deposit(amount)`, `withdraw(amount)` (refuses overdraft, returns boolean), `getBalance()`, `toString()` |
| `Bank` | Collection of accounts | `openAccount(name)`, `findAccount(number)` (returns account or null), `closeAccount`, `totalDeposits()` |
| `Menu` | Text menu: reads choices, calls Bank | `run()` loop with a `switch` on the choice |
| `BankApp` | `main` only | creates a Bank and a Menu and runs it |

Design points:
- Each class does **one job** (high cohesion).
- Validation lives with the data (`withdraw` checks the balance).
- Money in whole pence (`long`), not double.

## 6. Nouns and verbs, again
From the spec: "A **customer** opens an **account** at the **bank**, **deposits** and **withdraws** money." Nouns → classes/fields; verbs → methods. Not every noun needs a class: "money" is just a `long`.

## 7. Coursework (Solar System Model)
Week 8's coursework built a solar system from **Star** and **Planet** classes, using everything up to here. It's marked through the autograder, so exact output format matters.

---

## ⚠️ Common mistakes
- Giving a constructor a return type (`public void Card(...)`): it becomes an ordinary method and `new Card(3, "Hearts")` won't compile.
- `value = value;` in a constructor (shadowing). Use `this.value = value;`.
- Calling `new Card()` after writing only a 2-argument constructor.
- `this(...)` not on the first line.
- Static fields used for per-object data: every object then shares one value.
- Calling an instance method from `static main` without an object.

## 🔗 Related
[[L08 Classes & Objects]] · [[L10 Unit Testing with JUnit]] · [[L11 Javadoc, UML & Software Engineering]] · [[CS128 Cheat Sheet]]

## 🃏 Flashcards
#flashcards/CS128/constructors-static

What are the two rules for a constructor's header?::Same name as the class and no return type
When does Java supply a default constructor?::Only when you write no constructors at all
How do you call one constructor from another?::`this(args);` as the first statement
What does `this.mass = mass;` do?::Copies the parameter `mass` into the field `mass`
What does static mean for a field?::One shared copy belonging to the class, not one per object
Can a static method use instance fields?::No: it has no object
Give two sensible uses of static.::Constants and utility methods (e.g. `Math.sqrt`), or a shared counter for IDs
What is composition?::An object having other objects as fields ("has-a"), e.g. Line has two Points
Why separate a Menu class from the Bank logic?::So logic doesn't do I/O: it stays reusable and testable
What should `withdraw` do if there isn't enough money?::Refuse (leave the balance) and report failure, e.g. return false
In the Bank example, what does `findAccount` return when no account matches?::null

## ✍️ Self-test
> [!question]- 1. Write a `Planet` constructor taking name, mass and radius that rejects non-positive mass by setting it to 1.0.
> ```java
> public Planet(String name, double mass, double radius) {
>     this.name = name;
>     this.mass = (mass > 0) ? mass : 1.0;
>     this.radius = radius;
> }
> ```

> [!question]- 2. What's wrong? `public class Star { private double luminosity; public Star(double luminosity) { luminosity = luminosity; } }`
> Shadowing: the field is never set (stays 0.0). Use `this.luminosity = luminosity;`.

> [!question]- 3. Three accounts are created with the static counter starting at 1000. What are their numbers, and what is `nextAccountNumber` afterwards?
> 1000, 1001, 1002; counter is 1003.

> [!question]- 4. Write `withdraw` for a balance in pence.
> ```java
> public boolean withdraw(long amount) {
>     if (amount <= 0 || amount > balance) {
>         return false;
>     }
>     balance -= amount;
>     return true;
> }
> ```

> [!question]- 5. Why won't this compile? `public static void main(String[] args) { deposit(500); }` (inside `BankAccount`)
> `deposit` is an instance method; `main` is static and has no account. Create one: `new BankAccount().deposit(500);`.

> [!question]- 6. A class has only `public Fruit(String name)`. Does `new Fruit()` compile?
> No. Writing a constructor removes the default one.

> [!question]- 7. Pick out classes and methods: "A library lends books to members; members borrow and return books."
> Classes: Library, Book, Member. Methods: lend/borrow, return (e.g. `library.lend(book, member)`, `member.returnBook(book)`).

> [!question]- 8. Why is a static `balance` field in BankAccount a disaster?
> All accounts would share one balance.
