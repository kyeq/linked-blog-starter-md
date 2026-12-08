---
module: CS107
week: 7
lecture: 19-20
title: Introduction to the Shell; Working with Files
source: Panopto recording "Lecture 19 & 20" (88 min), auto-captions
tags: [CS107, CS107/week7, panopto, shell, unix, command-line, permissions, redirection, pipes, revision]
---

# L19–20 · Introduction to the Shell; Working with Files (Panopto notes)

> [!summary] In one minute
> An OS has a **kernel** (talks to the hardware) and a **shell** (the layer the user talks to). Colloquially "shell" means a **command-line interface (CLI)**: terminal, `sh`, `bash`, `zsh`. **Unix** (Bell Labs, 1970s) gave us C, the **hierarchical file system** and the philosophy of **small programs that do one thing well**. Linux, macOS and Android are **Unix-like**. **Everything is a file** (including directories, devices and links). Commands take the form **`command -flags arguments`**, separated by **spaces**. L20 covers file commands (`ls cd pwd mkdir rmdir touch cat cp mv rm head less echo`), **permissions** (user/group/others × rwx, `chmod 755`), and **redirection** (`>` overwrite, `>>` append, `<` input) and **pipes** (`|`), which chain small programs together.

**Prev:** [[L16-17 CPU Scheduling; Files, Directories & Systems (Panopto)]] · **Next:** [[L21 Shell Scripting (Panopto)]] · **Transcript:** [[transcripts/Lecture 19 20|Lecture 19+20 transcript]]

---

# Lecture 19: Introduction to the Shell

## 1. Kernel vs shell `[00:00]`
- **Kernel:** at the centre, **interfaces with the hardware** and manages resources.
- **Shell:** the **outer layer** the user interacts with: an interface between the user and the OS internals.
- In everyday use, "shell" = a **command-line interface**: you type commands and get (usually) text back. It's also called a **terminal** or named after the program (`sh`, `bash`, `zsh`).
- **Why "terminal"?** Historically, terminals were the screen-and-keyboard **end points of a network** around a central mainframe that did all the processing.
- **CLI vs GUI:** a CLI is just another way to run programs (data in, data out), with text only. Mostly used by advanced users. It's **essential for remote servers**: `ssh` opens a **secure shell** on another machine (shown live, logging into the lecturer's web server).

## 2. Unix and its descendants `[04:02]`
- **Unix** was developed at **Bell Labs in the 1970s**, initially for internal use. Its fingerprints are everywhere:
  - The **C language** was created to write the Unix kernel.
  - The names of common command-line utilities.
  - The **hierarchical file system** (a root, with subfolders beneath it).
- **Bell Labs** was the R&D arm of **AT&T**, a regulated US telephone monopoly (like BT). It **couldn't commercialise products**, so many inventions were shared freely, in the spirit of open source.
- **Linux:** an **open-source re-implementation** of a Unix kernel. Usually bundled into a **distribution** (e.g. **Ubuntu**, or Kubuntu with the KDE desktop).
- **Unix-like systems:** **Linux**, **macOS** (via **BSD/Darwin**), **Android**.
- Careful dual-booting Linux: editing partition tables gets messy fast. Adding Linux is easy, but removing it is hard.

## 3. "Everything is a file" `[06:11]`
- Data, **programs**, **peripherals** (a USB stick, the display) are all treated as files.
- File kinds: **text** (human-readable) and **binary** (data files), **directories** (a file listing other files), **symbolic links** (pointers to a file elsewhere), **pipes** (linking commands).
- Unix paths start with **`/` = root**. Typical top-level folders: `bin`, `etc`, `dev`, `home`, `var`, … You mostly live in your **home directory** (`~`).
- Every directory contains **`.` (itself)** and **`..` (its parent)**.
- **Hidden files** start with a **dot**, e.g. `.first-file.txt`. `ls` hides them, and `ls -a` shows them. (macOS's `.DS_Store` is one.)

## 4. Shells `[16:35]`
| Shell | Notes |
|---|---|
| **`sh`: Bourne shell** | the **original** Unix shell, written by **Stephen Bourne in 1974**. Small and simple, still widespread |
| **`bash`: Bourne-Again shell** | the default on many Linux systems. Written for the **GNU project** (Brian Fox, Chet Ramey; GNU was led by **Richard Stallman**). More powerful |
| **`zsh`** | the default in the macOS Terminal (used in the demos) |
- **Unix philosophy:** build systems from **lots of simple programs that each do one thing well**. The shell does the minimum, and users add functionality.
- "Linux" really means **the Linux kernel + GNU tools** on top.
- **Shell prompt:** shows that the shell is ready for input, e.g. `user@machine folder %`. Conventionally **`$` for an ordinary user** and **`#` for root** (admin). It's customisable.

## 5. GUI vs CLI `[22:45]`
- **GUI:** invented at **Xerox PARC** (early 1980s), based on a **desktop metaphor**: windows, icons, menus. You can explore without memorising commands.
- **CLI:** text-only, **keyboard only**, and you must **know command names and arguments exactly** (spelling and case matter: `/Users` not `/User`).
- Batch processing evolved into **batch files** (`.bat`, Windows) and **shell scripts** (Unix).

## 6. Command anatomy `[26:52]`
```
command  -flags  arguments
ls       -l -R   Documents
```
- **Arguments are separated by spaces**. Some commands take none (`ls` lists the current folder).
- **Flags/options** start with `-` (short, e.g. `-l`) or `--` (long, e.g. `--help`). They're really just more inputs.
- Flags can be **combined and in any order**: `ls -lR` = `ls -R -l`. By convention they go **before** the arguments.
- A `-` **inside** a word isn't a flag: in `ls CS-107` the `-107` is part of the name.
- **Spaces in names:** escape them (`Native\ Instruments`) or quote them (`"space folder"`). Otherwise each word becomes a separate argument.
- Commands are **terse**: `ls` (list), `cd` (change directory), `grep` (**g**lobally search a **r**egular **e**xpression and **p**rint).

**Productivity:** `↑`/`↓` scroll through command history. **Tab** autocompletes file and folder names (tab twice shows the options).

## 7. Getting help `[35:00]`
- **`man ls`**: the manual page (press **`q`** to quit). `man man` is the manual for the manual.
- **`--help`**, **`-h`**, **`-?`**: support varies by command and shell.
- In syntax descriptions, **`[ ]` means optional**, e.g. `pwd [-L | -P]`.

## 8. Built-in and basic commands `[37:10]`
| Command | Does |
|---|---|
| `cd dir` / `cd ..` / `cd` | change directory, go up one level, go home |
| `pwd` | **print working directory** |
| `ls`, `ls -l`, `ls -a`, `ls -R` | list; long form (permissions, owner, group, size, date); all (including hidden); recursive |
| `mkdir name` | make a directory |
| `clear` | clear the screen |
| `nano file` | a simple terminal text editor (`^O` write out, `^X` exit; `^` = Ctrl) |
| `touch file` | **create an empty file**, or **update the timestamp** of an existing one (shows how easy metadata is to change) |
| `open x` | (macOS) open with the default app |
| `ssh user@host` | open a shell on a remote machine |
| `exec` | run an external command |
| `locate name` | search a prebuilt database of file locations (maintained by a **daemon**) |
- **Services / daemons:** programs that keep running in the background until told to stop (e.g. a web server).

---

# Lecture 20: Working with Files `[47:21]`

## 9. Directory commands
- `ls .` = the current folder. `ls ..` = the parent.
- In `ls -l` output, a **leading `d` means a directory**.
- `mkdir space folder` makes **two** folders (`space` and `folder`). Use `mkdir "space folder"`.
- `rmdir dir` removes a directory **only if it's empty**.
- `cd` with no argument → **home**. `~` = home.

## 10. File commands `[55:36]`
| Command | Does |
|---|---|
| `cat f1 f2` | **concatenates** files and prints them to **standard output** (`cat -` reads stdin) |
| `cp src dest` | **copy** (into a folder, or to a new name) |
| `mv src dest` | **move or rename**: renaming is just moving to a new path in the same folder |
| `rm file` | **remove** a file |
| `rm -r dir` | **recursively** remove a folder and everything in it |
| `shred` | *secure* deletion (`rm` only unlinks, so data is recoverable) |
| `head file` | the **first 10 lines** (`-n` to change it) |
| `tail file` | the last lines |
| `less file` / `more` | page through a long file (space = next page, `q` = quit) |
| `echo 'text'` | print a string to stdout (`\n` = newline). *zsh treated double quotes differently, so use single quotes* |
| `grep pattern file` | print the **lines that match** the pattern |
| `sort` | sort lines |
| `#` | a **comment** (useful in scripts) |
- **Wildcard `*`** matches any characters: `cp lecture-files/* test-files/`.
- **Ctrl-C** = **cancel/kill** the running command. **Ctrl-D** = **end of input** ("done").

## 11. Permissions & ownership `[70:01]`
- Multi-user systems must control **who can do what**. "Users" needn't be human: **daemons** (e.g. the Apache web server) have their own users, so the server can't edit its own config files.
- Each file has an **owner (user)** and an **owning group**. Everyone else is **others**. This is the **UGO** model: **U**ser, **G**roup, **O**thers.
- `ls -l` shows e.g. `drwxr-xr-x`: **type** (`d` = directory), then three **rwx triads** for **user | group | others**.

| Perm | Files | Directories |
|---|---|---|
| **r** (4) | read | list contents |
| **w** (2) | modify | create/delete inside |
| **x** (1) | **run** it as a program/script | **`cd` into it** (without it you get "permission denied") |

- **Defaults:** directories `rwxr-xr-x` (**755**). Files `rw-r--r--` (**644**). **New files are never executable.**
- **`chmod`** (change mode):
  - Symbolic: `chmod u+x file`, `chmod u-x dir`
  - **Numeric (octal):** each triad is a 3-bit number, r=4, w=2, x=1 → `chmod 755 dir` = rwx r-x r-x.
- **`chown`** changes the owner/group (not demoed: only one user on the machine).

## 12. Standard streams, redirection & pipes `[78:13]`
Three files are **always open**:
| Stream | Default |
|---|---|
| **stdin** | keyboard |
| **stdout** | screen |
| **stderr** | screen (used for errors/debugging) |

**Redirection** = capturing output and sending it somewhere else:
| Syntax | Meaning |
|---|---|
| `cmd > file` | stdout → file, **overwriting** it (creates it if missing) |
| `cmd >> file` | stdout → file, **appending** |
| `cmd < file` | file → stdin |
- Example: `ls -lR > directory-tree.list`, then `echo 'end' >> directory-tree.list`
- Example: `grep .txt directory-tree.list` → only the lines containing `.txt`.

**Pipes `|`** send one program's **output into the next program's input**. This is how tiny single-purpose programs combine into powerful tools.
```sh
cat | sort > sorted-data2.txt   # type lines, Ctrl-D, saved sorted
# Misty, Ezio, Chloe, Leo, Layla → Chloe, Ezio, Layla, Leo, Misty
```

## Quick self-test
1. Kernel vs shell? → **The kernel drives the hardware; the shell is the user's interface to the OS.**
2. Where/when was Unix created, and which language came from it? → **Bell Labs, 1970s; C**
3. Name three Unix-like OSs. → **Linux, macOS, Android**
4. What do `.` and `..` mean? → **Current directory; parent directory**
5. How do you show hidden files? → **`ls -a`** (hidden = name starts with `.`)
6. `mkdir my notes` does what? → **Makes two folders, `my` and `notes`.**
7. Why do `mv` and rename share a command? → **Renaming = moving to a new path.**
8. How do you delete a non-empty folder? → **`rm -r dir`** (`rmdir` only works on empty ones)
9. What is `chmod 750 f`? → **rwx for user, r-x for group, nothing for others**
10. What does `x` mean on a directory? → **Permission to `cd` into it.**
11. `>` vs `>>`? → **Overwrite vs append**
12. What does `ls -l | grep txt` do? → **Lists only the lines containing "txt" (pipe = output → input).**
13. Ctrl-C vs Ctrl-D? → **Kill the command vs end of input**
