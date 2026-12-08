---
module: CS107
week: 7
lecture: 21
title: Scripting, Permissions, Wildcards & Process Control
sources: [Lecture 21 slides (vault/Canvas)]
tags: [CS107, CS107/week7, bash, scripting, revision]
---

# L21 · Scripting, Permissions, Wildcards & Process Control

> [!summary] In one minute
> bash variables are **typeless strings**, assigned with **no spaces**: `myVar=10`, and read with `$myVar`. Strings are sliced with `${s:pos:len}` and arrays are `A=(cat dog fish)`, indexed from 0 with `${A[1]}`. Conditionals use `if [ cond ] then … elif … else … fi` (spaces inside the brackets). Compare **strings** with `== != < > -z -n` and **numbers** with `-eq -ne -lt -gt -le -ge`. Loops: `for x in list; do … done`, `for (( i=0; i<n; i++ ))` and `while [ … ]; do … done`. **Functions** take arguments as `$1, $2…` (`$#` = how many) and **return values by echoing** them (`return` only gives a status code). Scripts are `.sh` files, ideally starting with the **shebang** `#!/bin/bash`, and run with `bash script.sh`. **Wildcards:** `*` any characters, `?` one character, `[1-2]` a range, `{1,3}` a list. **Ctrl+C** kills, **Ctrl+Z** suspends (`fg` resumes), **Ctrl+D** exits the shell.

**Module:** [[CS107 Overview]] · **Prev:** [[L19-20 Introduction to Shell; Working with Files]] · **Next:** [[L22-23 High Level Languages; Limits of Hardware]] · **Practice:** [[CS107 W07 Practice - Command Line]]

---

## 1. Variables
```bash
myVar=10              # no spaces around =
myString="Hello World" # quotes for values with spaces
echo $myVar           # 10
echo myVar            # prints the text "myVar"
```
**Why no spaces?**
- `myVar = 10` → bash runs a command called `myVar`: *command not found*.
- `myVar= 10` → bash runs `10` as a command: *10: command not found*.
- `myString=hello world` → runs `world` as a command. Quote it instead.

- Variables are stored as **strings**, but bash can treat them as numbers when needed.
- **Substring:** `${String:position:length}`. With `myVar=Hello`, `${myVar:1:2}` is `el` (positions start at 0).

## 2. Arrays
```bash
A=(cat dog fish)
echo ${A[1]}    # dog (index from 0)
```

## 3. Conditionals
```bash
if [ 0 -eq 1 ]
then
  echo "hello there"
elif [ 1 -eq 1 ]
then
  echo "middle"
else
  echo "goodbye"
fi
```
Spaces are required inside `[ … ]`.

| Strings | Meaning | Numbers | Meaning |
|---|---|---|---|
| `==` | equal | `-eq` | equal |
| `!=` | not equal | `-ne` | not equal |
| `<` `>` | less / greater | `-lt` `-gt` | less / greater than |
| `-z` | empty string | `-le` `-ge` | ≤ / ≥ |
| `-n` | not empty | | |

Examples: `"cat" == "cat"` true · `-z ""` true · `-z "cat"` false · `1 -lt 1` false · `1 -le 1` true.

## 4. Loops
```bash
for word in hello world
do
  echo "The word is $word"
done

for (( i = 0; i < 2; i++ ))
do
  echo "The number is $i"
done

count=0
while [ $count -lt 2 ]
do
  echo "The number is $((count++))"
done
```
All three print two lines. `$(( … ))` does arithmetic.

## 5. Functions
```bash
function myFunc () {
  echo $#     # number of arguments
  echo $2     # second argument
}
myFunc cat dog    # prints 2 then dog
```
- Arguments are `$1 … $n`. `$0` is reserved. `$#` is the count.
- **Returning a value:** `echo` it, then capture it with **command substitution**:
```bash
function gimme_five () { echo 5; }
myVar=$(gimme_five)
echo $myVar   # 5
```
- `return` **ends the function with a status code**. It is not how you pass back data.

## 6. Scripts
- A script is a `.sh` file of bash commands and control flow.
- Write it with an editor such as **nano**: **Ctrl+O** to save (write out), Enter to confirm the name, **Ctrl+X** to exit.
- Run it with `bash script.sh` or `sh script.sh`.
- **Shebang (hashbang)**: the first line `#!/bin/bash` names the interpreter, so the script runs in bash. It also helps editors highlight syntax.
- To run it directly as `./script.sh`, it needs **execute permission**: `chmod +x script.sh` or e.g. `chmod 755 script.sh`.

## 7. Wildcards
| Wildcard | Matches | Example |
|---|---|---|
| `*` | any number of characters | `ls *.txt` |
| `?` | exactly one character | `cat *.??` (two‑letter extensions) |
| `[ ]` | one character from a range | `ls test[1-2].txt` → test1, test2 |
| `{ }` | each item in a list | `ls test{1,3}.txt` → test1, test3 |

## 8. Process control and editing keys
| Keys | Effect |
|---|---|
| **Ctrl+C** | kill the running process |
| **Ctrl+Z** | suspend it into the background. **`fg`** brings it back to the foreground |
| **Ctrl+D** | exit the current shell (or end input to `cat`) |
| Ctrl+A / Ctrl+E | cursor to start / end of line |
| Ctrl+U | cut everything **before** the cursor into the buffer |
| Ctrl+K | cut everything **after** the cursor into the buffer |
| Ctrl+Y | paste the buffer |

---

## ⚠️ Common mistakes
- Spaces around `=` in assignments break them.
- Forgetting the `$` when reading a variable: `echo myVar` prints the name.
- Using `-eq` on strings or `==` for numbers. Use the right family of operators.
- Missing spaces inside `[ ]`: `[$x -eq 1]` is an error.
- Thinking `return 5` gives the caller the value 5. It sets the **exit status**. Use `echo` and `$( )`.
- Arrays and substrings index from **0**.
- `Ctrl+Z` does **not** kill a process. It suspends it.

## 🔗 Related
- [[L19-20 Introduction to Shell; Working with Files]] for chmod, redirection and pipes.
- [[CS107 W07 Practice - Command Line]]

---

## 🃏 Flashcards
#flashcards/CS107/bash-scripting

How do you assign 10 to x in bash?::`x=10` with no spaces
How do you read a variable's value?::Put `$` in front: `$x`
`${s:1:2}` where s=Hello?::el
Declare an array and get its 2nd element?::`A=(cat dog fish)` then `${A[1]}` → dog
bash if‑statement shape?::`if [ cond ]` then … `elif` … `else` … `fi`
Numeric comparison operators?::-eq -ne -lt -gt -le -ge
String tests for empty / non‑empty?::`-z` empty, `-n` not empty
Two styles of for loop?::`for x in a b c` and `for (( i=0; i<n; i++ ))`
How are function arguments accessed?::`$1, $2, …`; `$#` is how many
How does a bash function return a value?::It echoes it; the caller captures with `$(func)`
What does `return` do in bash?::Ends the function with a status code
What is a shebang?::First line `#!/bin/bash` naming the interpreter for the script
Two ways to run script.sh?::`bash script.sh`, or `chmod +x` then `./script.sh`
nano save and exit keys?::Ctrl+O to save, Ctrl+X to exit
Wildcards `*` and `?`?::`*` any characters, `?` exactly one character
`ls test[1-2].txt` vs `ls test{1,3}.txt`?::Range: test1, test2. List: test1, test3
Ctrl+C vs Ctrl+Z?::Ctrl+C kills; Ctrl+Z suspends (resume with `fg`)
Ctrl+D?::Exits the current shell / ends input
Ctrl+U, Ctrl+K, Ctrl+Y?::Cut before cursor / cut after cursor / paste

---

## ✍️ Self‑test
> [!question]- Q1. Why does `name = Kye` fail?
> bash treats `name` as a command with arguments `=` and `Kye`, giving *command not found*. It must be `name=Kye`.

> [!question]- Q2. Write a loop that prints the numbers 1 to 5.
> ```bash
> for (( i = 1; i <= 5; i++ ))
> do
>   echo $i
> done
> ```

> [!question]- Q3. Write an if‑statement that prints "big" if `$n` is greater than 100, otherwise "small".
> ```bash
> if [ $n -gt 100 ]
> then
>   echo "big"
> else
>   echo "small"
> fi
> ```

> [!question]- Q4. Write a function `add` that returns the sum of its two arguments, and store `add 3 4` in `total`.
> ```bash
> function add () {
>   echo $(( $1 + $2 ))
> }
> total=$(add 3 4)   # 7
> ```

> [!question]- Q5. Which files does `ls report?.txt` match out of report1.txt, report12.txt, report.txt?
> Only **report1.txt**. `?` matches exactly one character.

> [!question]- Q6. What does `#!/bin/bash` do, and why is `chmod +x` also needed to run `./run.sh`?
> The shebang tells the system which interpreter to run the script with. Without execute permission the system refuses to run the file directly.

> [!question]- Q7. A program is hanging in the terminal. How do you stop it, and how could you pause it instead?
> **Ctrl+C** kills it. **Ctrl+Z** suspends it, and `fg` resumes it.

> [!question]- Q8. Given `A=(red green blue)`, what does `echo ${A[2]}` print?
> **blue**
