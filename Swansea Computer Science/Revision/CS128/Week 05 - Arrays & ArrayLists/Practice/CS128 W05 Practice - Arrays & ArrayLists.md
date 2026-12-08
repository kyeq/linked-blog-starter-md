---
module: CS128
week: 5
type: practice
sources: [Lab Session 5 task (Planet Database), Java Guide Ch 8 topics]
tags: [CS128, CS128/week5, practice]
---

# W05 Practice · Arrays & ArrayLists

Based on **Lab Session 5 (Planet Database)**.
Notes: [[L06 Arrays & ArrayLists]]

## Trace
> [!question]- 1. `int[] a = {3, 1, 4, 1, 5}; int s = 0; for (int x : a) if (x > 2) s += x; System.out.println(s);`
> 3 + 4 + 5 = **12**

> [!question]- 2. `ArrayList<String> l = new ArrayList<>(); l.add("a"); l.add("b"); l.add(1, "c"); l.remove(0); System.out.println(l);`
> [a] → [a, b] → [a, c, b] → [c, b]. Prints **[c, b]**.

> [!question]- 3. `int[] a = {1, 2, 3}; int[] b = a; b[2] = 10; System.out.println(a[2]);`
> **10**: same array.

## Lab stages
> [!question]- 4. Stage 1: fill `squares[i] = i*i` for 0..9 and print it in a second loop.
> ```java
> int[] squares = new int[10];
> for (int i = 0; i < squares.length; i++) squares[i] = i * i;
> for (int i = 0; i < squares.length; i++) System.out.println(i + ": " + squares[i]);
> ```

> [!question]- 5. Stage 2: largest and smallest of `{1, 7, -3, 14, 19, 0, 2, -8, 6, 11, 3}`.
> Largest **19**, smallest **−8**. Code: start both at `numbers[0]` and compare with each later element, using `numbers.length`.

> [!question]- 6. Stage 3: Stage 1 with an ArrayList.
> ```java
> ArrayList<Integer> squares = new ArrayList<>();
> for (int i = 0; i < 10; i++) squares.add(i * i);
> for (int i = 0; i < squares.size(); i++) System.out.println(i + ": " + squares.get(i));
> ```

> [!question]- 7. Stage 5: user types a planet name; print that planet's details from parallel arrays.
> ```java
> int index = -1;
> for (int i = 0; i < planetNames.length; i++) {
>     if (planetNames[i].equalsIgnoreCase(wanted)) index = i;
> }
> if (index == -1) {
>     System.out.println("No planet called " + wanted);
> } else {
>     printPlanet(planetNames[index], masses[index], radii[index], distances[index], lifeSigns[index]);
> }
> ```

> [!question]- 8. Assessed Stage 6: keep reading new planets into ArrayLists until the name is `done`, without asking for details of a planet called "done". Sketch the loop.
> ```java
> System.out.print("Planet name (done to finish): ");
> String name = in.nextLine();
> while (!name.equalsIgnoreCase("done")) {
>     namesList.add(name);
>     massesList.add(readDouble(in, "Mass: "));
>     // ... radius, distance, life signs
>     in.nextLine();                                   // clear newline
>     System.out.print("Planet name (done to finish): ");
>     name = in.nextLine();
> }
> for (int i = 0; i < namesList.size(); i++) { /* print in Lab 3 format */ }
> ```

## Challenge
> [!question]- 9. Read ints until −99, inserting each in sorted position.
> ```java
> ArrayList<Integer> sorted = new ArrayList<>();
> int n = in.nextInt();
> while (n != -99) {
>     int pos = 0;
>     while (pos < sorted.size() && sorted.get(pos) < n) pos++;
>     sorted.add(pos, n);
>     n = in.nextInt();
> }
> System.out.println(sorted);
> ```

## Spot the bug
> [!question]- 10. `for (int i = 0; i <= arr.length; i++) total += arr[i];`
> `<=` goes one past the end → `ArrayIndexOutOfBoundsException`. Use `<`.

> [!question]- 11. `for (String p : list) if (p.startsWith("X")) list.remove(p);`
> Modifying a list during for-each → `ConcurrentModificationException`. Loop backwards by index or use `removeIf`.

> [!question]- 12. `int max = 0; for (int x : temps) if (x > max) max = x;` gives 0 for winter temperatures. Why?
> All values are negative, so none beats 0. Start with `temps[0]`.
