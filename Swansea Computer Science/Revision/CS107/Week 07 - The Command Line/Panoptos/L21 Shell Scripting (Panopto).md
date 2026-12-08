---
module: CS107
week: 7
lecture: 21
title: Shell Scripting (variables, conditionals, loops, functions, scripts, wildcards, process control)
source: Panopto recording "Lecture 21" (47 min), auto-captions
tags: [CS107, CS107/week7, panopto, bash, shell-scripting, wildcards, process-control, revision]
---

# L21 · Shell Scripting (Panopto notes)

> [!summary] In one minute
> Bash is a small programming language. **Variables:** `name=value` (**no spaces around `=`**), read with **`$name`**. Everything is **stored as a string** (untyped). Variables are **scoped to the shell session**. **Arrays:** `pets=(a b c)`, read with `${pets[0]}`. **Conditionals:** `if [ … ]; then …; elif …; else …; fi`. Use **`=`/`!=`** for strings and **`-eq -ne -lt -le -gt -ge`** for numbers. **Loops:** `for w in list; do …; done`, `for ((i=0; i<2; i++))`, `while [ … ]; do …; done`. **Functions:** `name() { … }`, arguments **`$1 $2 …`**, count **`$#`**. A **script** is a file starting with a **shebang** `#!/bin/bash`, and it needs **execute permission** (`chmod u+x`) to run as `./script.sh`. **Wildcards:** `*` `?` `[1-2]` `{a,b}`. **Process control:** Ctrl-C kill, Ctrl-Z suspend (`fg` to resume), Ctrl-D end of input/exit shell, Ctrl-A/E line start/end.

**Prev:** [[L19-20 Introduction to Shell; Working with Files (Panopto)]] · **Next:** [[L22-23 High Level Languages; Limits of Hardware (Panopto)]] · **Transcript:** [[transcripts/Lecture 21|Lecture 21 transcript]]

> [!warning] The live demos had several syntax slips (quoting and spacing). These notes give the **correct** bash syntax, with the gotchas the demos ran into flagged.

---

## 1. Variables `[00:00]`
```bash
cat_name=Misty              # assignment: NO spaces around =
two_cats='Ezio and Chloe'   # quote values that contain spaces
echo $cat_name              # $ to READ a variable → Misty
echo cat_name               # without $ → just the text "cat_name"
```
- **No `$` when assigning, `$` when reading.**
- `x = 5` fails: the shell treats `x` as a **command** and `=`, `5` as its arguments.
- `x=Ezio and Chloe` (unquoted) assigns `Ezio`, then tries to run `and` as a command.
- The quotes **aren't part of the value**. They just delimit it.
- Variables are **untyped**: everything is a **string**, and numbers are interpreted as numbers when needed (e.g. in arithmetic).
- **Substrings:** `${var:offset:length}` → `${two_cats:5:3}` = `and`.
  > [!note] Correction: bash substring offsets are **0-based** (E=0, z=1, i=2, o=3, space=4, **a=5**). The lecturer concluded "1-based" live, but `:5:3` giving `and` confirms 0-based.
- **Scope = the shell session.** Variables vanish when you `exit` and aren't visible in a different shell (bash vs zsh). Command **history** persists, but **variables don't**.

## 2. Arrays `[08:15]`
```bash
pets=(Layla Misty Ezio Chloe Neve)
echo $pets          # only the FIRST element
echo ${pets[0]}     # Layla (arrays ARE 0-indexed)
echo ${pets[4]}     # Neve
echo ${pets[@]}     # all elements
```
- These constructs are mostly useful in **scripts** rather than typed interactively.
- **Interactive vs batch:** typing commands one at a time is *interactive* use. Writing a script and running it is like *batch* use.
- *Aside:* in the 1980s home computers booted to a command line. People typed in programs from **magazine listings** and loaded them from **cassette tapes**, and some programs were even **broadcast over the radio** as tones and recorded.

## 3. Conditionals `[12:25]`
```bash
if [ "$cat_age" -gt 1 ]; then
    echo "not kitten"
elif [ -n "$cat_name" ]; then
    echo "there is a cat"
else
    echo "no cat"
fi
```
- Keywords: **`if … then … elif … else … fi`** (`fi` = "if" backwards).
- Across lines, the shell waits for `fi`. On one line you need **`;`** before `then`, `else` and `fi`.
- **Spaces inside `[ ]` are required:** `[ "$a" = "$b" ]`, not `["$a"="$b"]`.
- `[ anything ]` with a **non-empty string is TRUE**, so `[ false ]` is true. **Empty string = false.** (This is the hazard of untyped languages.)

### Comparison operators `[16:41]`
| Strings | Numbers |
|---|---|
| `=` (or `==`) equal | `-eq` equal |
| `!=` not equal | `-ne` not equal |
| `\<` `\>` less/greater (alphabetical) | `-lt` `-le` `-gt` `-ge` |
| `-z s` string is **empty** | |
| `-n s` string is **not empty** | |

> [!warning] Gotchas from the live demo
> - Using **`>` on numbers** does a **string** comparison (and inside `[ ]` it actually **redirects** to a file). For numbers use **`-gt`**, because bash is "string-first".
> - **Forgetting `$`** compares the literal *name* `cat_name`, which is never empty.
> - **Always quote variables**: `[ -n "$cat_name" ]`. Unquoted and empty, it becomes `[ -n ]`, which is **true**, which is why the "empty" test kept failing.

## 4. Loops `[25:04]`
```bash
# for-in over a list of words
for word in Misty Ezio Chloe; do
    echo "The word is $word"
done

# C-style numeric for: double round brackets, spaces OK, real < sign
for (( i=0; i<2; i++ )); do
    echo "number is $i"
done          # → 0, 1

# while: square brackets + test operators
i=0
while [ $i -lt 3 ]; do
    echo $i
    i=$((i+1))
done
```
- Loop bodies go between **`do … done`**.
- **`(( ))`** = arithmetic context (C-style, `<` allowed). **`[ ]`** = test context (`-lt`). It's confusing, but the lecturer thinks the reason is that the shell is **built around strings**, so the list-of-words `for` is the "native" form.

## 5. Functions `[29:05]`
```bash
greet() {
    echo "Hello"
}
greet                 # call by name: no $ and no brackets

greet_me() {
    echo "Number of args: $#"
    echo "Hello $1"
}
greet_me Troy a b     # → Number of args: 3 / Hello Troy
```
- Arguments are **positional**: **`$1`, `$2`, …**. **`$#`** = how many. **`$0`** = the script or shell name (it printed `bash`, **not** the function name). `$@` = all of them.
- Any number of arguments can be passed. The function decides which ones it uses.
- **"Return" values are output with `echo`**, which goes to stdout, so you can **redirect or pipe** them: `greet_me Troy > greetings.txt`, or capture with `x=$(greet_me Troy)`.
- The **`return`** keyword **ends the function with a status code** (0 = success). It does **not** return data.
- (In the demo, single vs double quotes mattered: **variables only expand inside double quotes**, `"Hello $1"`. Single quotes are literal.)

## 6. Scripts `[35:15]`
- Save repeated commands in a **`.sh`** file (edit it with `nano`, vim, or any editor).
- **Line 1 = the shebang (hash-bang)**, which names the interpreter:
```bash
#!/bin/bash
echo "You have run a script"
```
- Run it:
  - `bash myscript.sh`: works without execute permission.
  - `./myscript.sh`: **"permission denied"** until you add **execute permission**:
```bash
chmod u+x myscript.sh
./myscript.sh        # → You have run a script
```
- This links back to L20: **new files are never executable by default**.

## 7. Wildcards (globbing) `[39:23]`
| Pattern | Matches | Example |
|---|---|---|
| `*` | **any** characters (including none) | `ls *.txt`, `ls *-*` (anything with a hyphen) |
| `?` | **exactly one** character | `ls *.??` → `myscript.sh` only. `*.???` → `.txt` files |
| `[1-2]` | **one character from a range/set** | `ls test[1-2]*` → test1…, test2… but not test3 |
| `{a,b}` | **a list of alternatives** (brace expansion) | `ls *{1,3}*` → files with 1 or 3, **not 2** (a list, not a range) |

## 8. Process control `[41:24]`
| Keys | Effect |
|---|---|
| **Ctrl-C** | **kill** the running foreground process (e.g. a `cat` waiting for input, or a half-typed `if`) |
| **Ctrl-Z** / `suspend` | **suspend** it to the background. **`fg`** brings it back |
| **Ctrl-D** | **end of input**. In an empty shell it **exits the shell** |
| **Ctrl-A** / **Ctrl-E** | move the cursor to the **start / end** of the line |
| `q` | quit pagers like `man` / `less` (Ctrl-C doesn't) |
- These use **Ctrl even on a Mac**, not Cmd.

## Quick self-test
1. Why does `x = 5` fail? → **The spaces make `x` a command, with `=` and `5` as arguments.**
2. `echo name` vs `echo $name`? → **The literal text vs the variable's value**
3. How long does a shell variable live? → **For the current shell session.**
4. Compare numbers a > b in `[ ]`? → **`[ "$a" -gt "$b" ]`**
5. Test whether a string is empty? → **`[ -z "$s" ]`** (non-empty: `-n`)
6. Is `[ false ]` true or false? → **True (it's a non-empty string).**
7. Close an `if` / a loop body? → **`fi` / `done`**
8. How do functions access their arguments and the argument count? → **`$1`, `$2`… and `$#`**
9. How does a function "return" a value? → **`echo` it to stdout. `return` only gives a status code.**
10. What is the shebang for, and what is a typical one? → **It names the interpreter: `#!/bin/bash`**
11. `./script.sh` gives "permission denied". Fix? → **`chmod u+x script.sh`**
12. `?` vs `*` vs `[1-3]` vs `{1,3}`? → **One char / any chars / one char in a range / a list of alternatives**
13. Ctrl-C vs Ctrl-Z vs Ctrl-D? → **Kill / suspend / end of input (exit)**
