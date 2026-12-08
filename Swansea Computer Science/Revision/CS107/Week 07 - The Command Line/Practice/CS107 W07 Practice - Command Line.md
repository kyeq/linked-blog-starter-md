---
module: CS107
week: 7
type: practice
sources: [Worksheet 7 – Command Line Interfaces (+ solutions)]
tags: [CS107, CS107/week7, practice]
---

# W07 Practice · Command Line

Based on **Worksheet 7**. Do these in a real shell: Terminal on your Mac (zsh/bash), Git Bash on uni PCs, or a web terminal. Do the tasks **in order** and **don't change directory unless told to**. Each answer is one line.
Notes: [[L19-20 Introduction to Shell; Working with Files]] · [[L21 Scripting, Permissions, Wildcards & Process Control]]

## 7.1 Getting help
> [!question]- 1. How do you read the manual for the manual, the help for `help`, and two kinds of help for `ls`?
> `man man` · `help help` · `man ls` · `ls --help`
> `man` gives the full manual page. `--help` gives a shorter summary printed straight to the terminal.

## 7.2 Creating directories and files
> [!question]- 2. Create `cs-107` in your starting directory.
> `mkdir cs-107`

> [!question]- 3. Create the sub‑directory `labs` inside it, without changing directory.
> `mkdir cs-107/labs`

> [!question]- 4. Create an empty `readme.txt` in `cs-107/labs` from your starting directory.
> `touch cs-107/labs/readme.txt`

## 7.3 Flags and redirection
> [!question]- 5. List the starting directory (no hidden files) into `cs-107/labs/myfiles.txt`, printing nothing.
> `ls > cs-107/labs/myfiles.txt`

> [!question]- 6. List it with sizes, sorted by size, into `cs-107/labs/sortedfiles.txt`.
> `ls -s --sort=size > cs-107/labs/sortedfiles.txt`
> (`ls -sS` also works. On macOS use `ls -sS` because `--sort` is GNU‑only.)

## 7.4 Copying, moving and removing
> [!question]- 7. Create `cs-107/duplicates`.
> `mkdir cs-107/duplicates`

> [!question]- 8. Copy only `myfiles.txt` and `sortedfiles.txt` (not readme.txt) into `duplicates` with one command.
> `cp cs-107/labs/*files.txt cs-107/duplicates`

> [!question]- 9. Move `duplicates` and its contents into `labs`.
> `mv cs-107/duplicates cs-107/labs`

> [!question]- 10. Delete both `*files.txt` from `cs-107/labs` with one command.
> `rm cs-107/labs/*files.txt`
> The tree is now `cs-107/labs/{readme.txt, duplicates/{sortedfiles.txt, myfiles.txt}}`.

## 7.5 Changing directories
> [!question]- 11. Go into `cs-107`, then back up using the parent shorthand.
> `cd cs-107` then `cd ..`

> [!question]- 12. Go to `duplicates` with one relative path, then print where you are.
> `cd cs-107/labs/duplicates` then `pwd`

## 7.6 Overwriting, appending and piping
> [!question]- 13. Print `myfiles.txt`.
> `cat myfiles.txt`

> [!question]- 14. Put `myfiles.txt` followed by `sortedfiles.txt` into a new `longfile.txt` without changing either.
> `cat myfiles.txt sortedfiles.txt > longfile.txt`

> [!question]- 15. Concatenate `longfile.txt` with itself 4 times and **append** the result to `myfiles.txt`, printing nothing.
> `cat longfile.txt longfile.txt longfile.txt longfile.txt >> myfiles.txt`
> ⚠️ The published solution shows `>`, but the task says *append*, so `>>` is correct. `>` would overwrite myfiles.txt.

> [!question]- 16. View `myfiles.txt` one screen at a time.
> `less myfiles.txt` (press `q` to quit, `/word` to search).

## Extra practice (from L20–L21)
> [!question]- 17. Make `run.sh` executable by you only, and readable by everyone else.
> `chmod 744 run.sh`

> [!question]- 18. Count how many `.txt` files are in the current directory using a pipe.
> `ls *.txt | wc -l`

> [!question]- 19. Write a script `greet.sh` that takes a name argument and prints "Hello, <name>", or "Hello, stranger" if none is given.
> ```bash
> #!/bin/bash
> if [ -z "$1" ]
> then
>   echo "Hello, stranger"
> else
>   echo "Hello, $1"
> fi
> ```
> Run it with `bash greet.sh Kye`.

> [!question]- 20. Write a loop that creates `test1.txt` to `test5.txt`, then list only test2 and test4 with one wildcard.
> `for (( i=1; i<=5; i++ )); do touch test$i.txt; done`
> `ls test{2,4}.txt`

## Challenge
> [!tip] task_builder.sh
> Canvas has a `task_builder.sh` script for Week 7. Run it with `bash task_builder.sh`, then read the readme it creates in the top‑level directory. The "extras" slides on Canvas explain the more advanced bits it uses.
