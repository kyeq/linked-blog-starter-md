---
module: CS107
week: 7
lecture: 19-20
title: Introduction to Shell; Working with Files
sources: [Lecture 19 & 20 slides (vault/Canvas), Worksheet 7 solutions (Canvas)]
tags: [CS107, CS107/week7, bash, command-line, unix, revision]
---

# L19-20 · Introduction to the Shell; Working with Files

> [!summary] In one minute
> **Unix** systems treat almost everything as a **file** in one hierarchical tree (directories are just special files containing `.` and `..`). The **kernel** is the core of the OS that manages hardware and resources. The **shell** is the outer layer, a **command‑line interpreter** between the user and the kernel. **sh** (Bourne shell, 1974) was the original. **bash** (Bourne‑again shell) is a superset of sh and the Linux default. Commands look like `command -flags args`. Get help with `man` or `--help`. Core commands: **ls, cd, mkdir, rmdir, pwd, touch, cat, cp, mv, rm, head, less, echo**. Permissions are **user/group/other × r/w/x**, set with **chmod** (e.g. `chmod 774`) and **chown**. Redirection: **`>` overwrite**, **`>>` append**, **`<` input**, and **`|` pipe** output into another command.

**Module:** [[CS107 Overview]] · **Prev:** [[L16-17 CPU Scheduling; Files, Directories & Systems]] · **Next:** [[L21 Scripting, Permissions, Wildcards & Process Control]] · **Practice:** [[CS107 W07 Practice - Command Line]]

---

## 1. Unix and the file system
- **Unix** is a family of OSs using the hierarchical Unix file system, first developed at **AT&T / Bell Labs** (1969).
- **Linux** is an open‑source re‑implementation of Unix. Strictly, Linux is the **kernel**. Distributions (Ubuntu, openSUSE) package the kernel with the rest of an OS.
- Unix treats OS behaviour as **files**. File types include text files, **directories**, **symbolic links** and **FIFOs (pipes)**.
- A **directory** is a special file listing the files below it, pointing to itself (`.`) and its parent (`..`).
- **Absolute path:** from the root `/`. **Relative path:** from the current directory.
- **Hidden files** start with a dot: `MyFile.txt` is visible, `.MyFile.txt` is hidden.

## 2. Kernel and shell
| | Kernel | Shell |
|---|---|---|
| What | The **core** of the OS | The **outer layer**, an interface between user and kernel |
| Does | Talks to hardware, manages RAM, CPU and buses, keeps processes from corrupting each other | Interprets commands you type and runs programs |

- **Shell prompt:** shows the shell is ready. `$` for normal users and `#` for **root** (admin).
- **sh** (Bourne shell): original Unix shell by **Stephen Bourne**, Bell Labs, **1974**. Small with few features.
- **bash** (Bourne‑again shell): **default on Linux**, written for the **GNU** project by Brian Fox and Chet Ramey. A **superset of sh**, so sh commands work in bash but not always the reverse.

## 3. GUI vs CLI
| GUI | CLI |
|---|---|
| Visual, needs a mouse/touch | Text only, keyboard only |
| Explore without knowing commands | Must know command names and syntax |
| | Works without a screen (e.g. remote access), easy to **script and automate** |

- Early interfaces ran **batches** of commands (punch cards, tape). Today these are **scripts** (`.sh` on Unix, `.bat` on Windows).
- Each user has a **home directory**. A shell usually starts there (the **starting directory**).

## 4. Command structure and help
```
$ command [flags] [arg1] [arg2] ... [argN]
```
- Commands are terse: `ls` = list, `cd` = change directory, `grep` = globally search a regular expression and print.
- **Flags** (options) start with `-` or `--`. They are just extra arguments. Single‑letter flags can be combined and order usually doesn't matter:
  `ls -l -R ./Documents` = `ls -R -l ./Documents` = `ls -lR ./Documents`
  (`-l` long listing, `-R` recursive.)
- Help: `man ls` (manual page), `man man`, `ls --help` (or `-h`, `-?`), `help` for shell **built‑ins**.
- **Built‑in commands** ship with the shell: `cd`, `pwd`, `exec`, `clear`. **External executables** are separate programs: `nano`, `httpd`, `ssh`.

## 5. Directory commands
| Command | Does | Example |
|---|---|---|
| `ls` | list contents (`-a` includes hidden, `-l` long, `-R` recursive, `-s` sizes) | `ls -a mydir`, `ls ..` |
| `cd` | change directory. No argument = home | `cd mydir`, `cd ..` |
| `mkdir` | make directory (creates `.` and `..` inside it) | `mkdir "name with spaces"` |
| `rmdir` | remove directory, **only if empty** | `rmdir myfolder` |
| `pwd` | print working directory as an **absolute** path | `pwd` |

## 6. File commands
| Command | Does | Example |
|---|---|---|
| `touch` | create an empty file if missing, otherwise **update its timestamp** | `touch newfile` |
| `cat` | con**cat**enate files and print to stdout (`-` = stdin) | `cat a.txt b.txt > both.txt` |
| `cp` | copy file(s) to a destination or directory (`-v` verbose) | `cp -v readme.txt myfolder` |
| `mv` | move, or **rename** if given two file names | `mv old.txt new.txt` |
| `rm` | remove files. Needs **`-r`** for directories. Use `shred` for secure deletion | `rm notes.txt` |
| `head` | first **10 lines** by default | `head *.txt` |
| `less` | page through text one screen at a time, with search | `less readme.txt` |
| `echo` | print a string to stdout. `-e` enables escapes like `\n` | `echo -e "two\nlines"` |

- `#` starts a **comment**: `echo #hello` prints an empty line.

## 7. Permissions and ownership
- Three classes: **User** (owner), **Group** (owning group), **Other** (everyone else, "the world").
- Each class gets **r = 4, w = 2, x = 1**. Add them up per class:

| Value | Symbolic | Meaning |
|---|---|---|
| 7 | `rwx` | read, write, execute |
| 6 | `rw-` | read, write |
| 5 | `r-x` | read, execute |
| 4 | `r--` | read only |
| 3 | `-wx` | write, execute |
| 2 | `-w-` | write only |
| 1 | `--x` | execute only |
| 0 | `---` | none |

- `chmod 774 myscript.sh` → user `rwx`, group `rwx`, other `r--`.
- `chown root:new_group hello.c` changes the owner and group.
- `ls -l` shows them, e.g. `-rwxr-xr--`.

## 8. Redirection and pipes
Every process has three standard streams:

| Stream | Channel | Default |
|---|---|---|
| stdin | 0 | keyboard |
| stdout | 1 | screen |
| stderr | 2 | screen (errors) |

| Syntax | Effect |
|---|---|
| `cmd > file` | send stdout to file, **creating or overwriting** it |
| `cmd >> file` | send stdout to file, **creating or appending** |
| `cmd < file` | take stdin from file |
| `cmd1 \| cmd2` | **pipe**: stdout of cmd1 becomes stdin of cmd2 |

> [!example] Examples
> - `ls -lR > dir-tree.list` writes a recursive listing to a file.
> - `cat | sort > sortdata.txt`, then type lines and press **Ctrl+D**, saves them sorted.
> - `cat long.txt | less` pages through a long file.

---

## ⚠️ Common mistakes
- `>` **overwrites**. Use `>>` when the question says *append*.
- `rmdir` fails on a non‑empty directory, and `rm` needs `-r` for directories.
- `mv a b` **renames** when b isn't an existing directory.
- Linux is the kernel, not a whole OS. Unix and Linux are not the same thing.
- `chmod` digits go **user, group, other** in that order.
- `touch` on an existing file doesn't empty it, it only updates the timestamp.

## 🔗 Related
- [[L16-17 CPU Scheduling; Files, Directories & Systems]] for directory trees, paths and Unix protection.
- [[L21 Scripting, Permissions, Wildcards & Process Control]]
- [[CS107 W07 Practice - Command Line]]

---

## 🃏 Flashcards
#flashcards/CS107/command-line

Kernel vs shell?::Kernel = core of the OS managing hardware and resources. Shell = outer layer, a command‑line interpreter between user and kernel
What is bash?::Bourne‑again shell, the Linux default; a superset of sh, written for GNU
Who wrote sh and when?::Stephen Bourne, Bell Labs, 1974
Prompt symbols for normal user and root?::`$` for normal users, `#` for root
How do you make a file hidden in Unix?::Start its name with a dot, e.g. `.config`
Two ways to get help on `ls`?::`man ls` and `ls --help`
Built‑in vs external command?::Built‑ins ship with the shell (cd, pwd); externals are separate programs (nano, ssh)
`ls -a`, `-l`, `-R`?::Include hidden files / long listing / recursive
`cd` with no argument?::Goes to your home directory
`rmdir` restriction?::Only removes empty directories
`touch` on an existing file?::Updates its timestamp
What does `cat` stand for and do?::Concatenate: joins files and prints them to stdout
`mv a.txt b.txt`?::Renames a.txt to b.txt
How do you delete a directory with `rm`?::`rm -r dirname`
`head` prints how many lines by default?::10
Numeric values of r, w, x?::4, 2, 1
`chmod 754 f`?::user rwx, group r-x, other r--
`>` vs `>>`?::`>` creates/overwrites, `>>` creates/appends
What does `<` do?::Takes stdin from a file
What does a pipe `|` do?::Sends one command's stdout to the next command's stdin
stdin, stdout, stderr channel numbers?::0, 1, 2
`echo -e`?::Enables escape characters like `\n`

---

## ✍️ Self‑test
> [!question]- Q1. You are in your home directory. Create `cs-107/labs/readme.txt` without changing directory (three commands).
> `mkdir cs-107` · `mkdir cs-107/labs` · `touch cs-107/labs/readme.txt`
> (Or `mkdir -p cs-107/labs` in one go.)

> [!question]- Q2. Save a listing of the current directory into `list.txt` without printing anything.
> `ls > list.txt`

> [!question]- Q3. What permissions does `chmod 640 notes.txt` give?
> User `rw-`, group `r--`, other `---`.

> [!question]- Q4. Give the chmod number for user rwx, group r-x, other none.
> **750**

> [!question]- Q5. Join `a.txt` and `b.txt` and add the result to the end of `log.txt`.
> `cat a.txt b.txt >> log.txt`

> [!question]- Q6. Explain the difference between `ls -l | less` and `ls -l > less`.
> The first **pipes** the listing into the `less` program to page through it. The second **writes** the listing into a file called `less`.

> [!question]- Q7. Why might you use a CLI over a GUI?
> It works without a screen (remote access over ssh), is faster for experienced users, and commands can be combined and saved as scripts to automate tasks.

> [!question]- Q8. What's the difference between an absolute and a relative path? Give one of each.
> Absolute starts at the root (`/home/kye/cs-107`). Relative starts at the working directory (`../cs-107/labs`).
