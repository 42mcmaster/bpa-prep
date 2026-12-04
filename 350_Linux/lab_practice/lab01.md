# BPA 350 Linux — Terminal Lab 01: First Look Around

## Overview

In this lab you open the terminal on Ubuntu and start typing commands. You will find out who you are logged in as, move around the Linux directory tree, look inside a few important folders, and learn how to get help when you forget a command.

Nothing in this lab can break the computer. You are only looking, not changing anything.

**Time Estimate:** 40-50 minutes

**What you need:**
- A computer running Ubuntu
- [350 Linux Reference Guide](../350_Linux_Reference_Guide.md), Sections 2-5 (printed or open on another screen)
- A sheet of paper or a text file for the [Write It Down](#part-8-write-it-down) answers

**How to use this lab:**
- Type every command yourself. Do not copy and paste. Typing is how you remember them.
- After each command, read what the screen shows before moving on.
- Gray boxes that start with `$` are what you type. Do **not** type the `$`.
- Boxes labeled **You will see** show roughly what comes back. Your names and numbers will be different.

---

## Table of Contents

- [Part 1: Open the Terminal and Read the Prompt](#part-1-open-the-terminal-and-read-the-prompt)
- [Part 2: Your First Commands](#part-2-your-first-commands)
- [Part 3: Where Am I and What Is Here](#part-3-where-am-i-and-what-is-here)
- [Part 4: Moving Around](#part-4-moving-around)
- [Part 5: Tour of the Directory Tree](#part-5-tour-of-the-directory-tree)
- [Part 6: Getting Help](#part-6-getting-help)
- [Part 7: History and Keyboard Shortcuts](#part-7-history-and-keyboard-shortcuts)
- [Part 8: Write It Down](#part-8-write-it-down)
- [Part 9: Challenge Without Directions](#part-9-challenge-without-directions)
- [Connect It to the Test](#connect-it-to-the-test)
- [Turn It In](#turn-it-in)

---

## Part 1: Open the Terminal and Read the Prompt

Press **Ctrl + Alt + T**. A window opens with a line of text and a blinking cursor. This window is the **terminal**. The program inside it that reads your commands is the **shell**. On Ubuntu the shell is **bash**.

The text before the cursor is the **prompt**. It looks something like this:

```text
student@lab-pc:~$
```

| Part | Meaning |
|---|---|
| `student` | Your user name |
| `@lab-pc` | The computer's name (the **hostname**) |
| `:~` | The folder you are in right now. `~` means your **home** folder. |
| `$` | You are a regular user. If it ever shows `#`, you are **root**, the administrator account. |

Linux calls folders **directories**. This lab uses both words, but the test says "directory."

---

## Part 2: Your First Commands

Type each command and press **Enter**.

```bash
$ whoami
```

**You will see** your user name.

```bash
$ hostname
```

**You will see** the computer's name. It should match what is in your prompt.

```bash
$ date
```

```bash
$ uptime
```

**You will see** how long the computer has been on and how busy it is:

```text
 10:42:15 up 2:13,  1 user,  load average: 0.15, 0.20, 0.18
```

```bash
$ echo Hello from the terminal
```

`echo` prints back whatever you give it. It looks useless now, but scripts use it all the time.

```bash
$ uname -r
```

**You will see** the version of the Linux **kernel**, the core of the operating system:

```text
6.8.0-49-generic
```

```bash
$ lsb_release -a
```

**You will see** which version of Ubuntu this is.

### Linux is case sensitive

Now type this with a capital D:

```bash
$ Date
```

**You will see:**

```text
Date: command not found
```

Commands are lowercase. `date` works. `Date` does not. File names work the same way: `notes.txt` and `Notes.txt` are two different files.

```bash
$ clear
```

`clear` wipes the screen. Your commands are still remembered; the screen is just clean.

---

## Part 3: Where Am I and What Is Here

```bash
$ pwd
```

`pwd` means **print working directory**. It shows the full path of the folder you are in:

```text
/home/student
```

This is your **home directory**. Every user gets one inside `/home`. The `~` in your prompt is a shortcut for it.

```bash
$ ls
```

`ls` **lists** what is in the current folder. You will probably see `Desktop`, `Documents`, `Downloads`, and others.

### ls with options

Most commands take **options** that change what they do. Options start with a dash.

```bash
$ ls -l
```

`-l` means **long** listing. You now see one item per line with details:

```text
drwxr-xr-x 2 student student 4096 Dec  4 09:15 Desktop
-rw-r--r-- 1 student student  220 Dec  1 14:02 notes.txt
```

| Column | Example | Meaning |
|---|---|---|
| 1 | `drwxr-xr-x` | Type and permissions. The first letter is the type: `d` = directory, `-` = regular file, `l` = link. The rest are permissions (Lab 05 covers these). |
| 2 | `2` | Number of links |
| 3 | `student` | Owner (user) |
| 4 | `student` | Group |
| 5 | `4096` | Size in bytes |
| 6 | `Dec 4 09:15` | Last time it was changed |
| 7 | `Desktop` | Name |

```bash
$ ls -a
```

`-a` means **all**. Now you see extra items that start with a dot, like `.bashrc` and `.profile`. In Linux, **any file whose name starts with a dot is hidden**. Hidden files usually hold settings.

You also see `.` and `..`:

- `.` means **this directory**
- `..` means **the directory above this one** (the parent)

Options can be combined:

```bash
$ ls -la
```

```bash
$ ls -lh
```

`-h` means **human-readable**. Sizes show as `4.0K` or `2.1M` instead of raw bytes.

You can also list a folder without going into it:

```bash
$ ls -l /etc
```

That list is long. Scroll up with the mouse wheel, or use **Shift + Page Up**.

---

## Part 4: Moving Around

`cd` means **change directory**.

```bash
$ cd /
$ pwd
$ ls
```

You are now at `/`, the **root directory**. This is the top of the whole Linux directory tree. Everything on the computer is somewhere below it. Linux does not use drive letters like `C:`.

```bash
$ cd /etc
$ pwd
```

```bash
$ cd ..
$ pwd
```

`..` took you up one level, back to `/`.

```bash
$ cd
$ pwd
```

`cd` by itself always takes you **home**. These three all do the same thing:

```bash
$ cd
$ cd ~
$ cd /home/student      (use your own user name)
```

```bash
$ cd /var/log
$ cd -
```

`cd -` jumps back to the **last** directory you were in. Run `cd -` again and you bounce back.

### Absolute and relative paths

| Kind | Starts with | Example | Meaning |
|---|---|---|---|
| **Absolute** | `/` | `cd /var/log` | The full path from the top of the tree. Works from anywhere. |
| **Relative** | anything else | `cd Documents` | Starts from where you are now. |

Try it:

```bash
$ cd /var
$ cd log           (relative: "log" inside where I am)
$ pwd
$ cd /usr/share    (absolute)
$ cd ../bin        (relative: up one, then into bin)
$ pwd
```

**You will see** `/usr/bin` at the end.

### Tab completion

Typing full paths is slow. Press **Tab** to let the shell finish the name for you.

```bash
$ cd /usr/sh
```

Press **Tab** before Enter. The shell fills in `/usr/share/`. If nothing happens, there is more than one match; press **Tab** twice to see all the choices.

Use Tab all the time from now on. It saves typing and prevents spelling mistakes.

---

## Part 5: Tour of the Directory Tree

Linux puts the same kinds of files in the same places on every computer. The test asks about these locations a lot. Visit each one.

```bash
$ cd /
$ ls
```

Now go through this list. For each line, type the commands and notice what you find.

| Directory | Type this | What lives here |
|---|---|---|
| `/etc` | `ls /etc` then `cat /etc/hostname` then `cat /etc/os-release` | **Settings (configuration) files** for the whole system. `cat` prints a file's contents to the screen. |
| `/home` | `ls /home` | Each regular user's home directory |
| `/root` | `ls /root` | The **root user's** home directory. You should get **Permission denied**, because only root can look in it. |
| `/bin` and `/usr/bin` | `ls /usr/bin` | The programs (commands) everyone can run. `ls`, `cat`, and `date` are in here. |
| `/sbin` and `/usr/sbin` | `ls /usr/sbin` | System administration programs, mostly for root |
| `/var/log` | `ls /var/log` | **Log files**. `syslog` and `auth.log` are the main ones on Ubuntu. |
| `/tmp` | `ls /tmp` | Temporary files. Cleared out when the computer restarts. |
| `/boot` | `ls /boot` | Files needed to start the computer: the kernel (`vmlinuz`), and the `grub` folder for the boot menu |
| `/dev` | `ls /dev` | **Device files**. Each disk, USB drive, and terminal shows up here as a file. Look for `sda` or `nvme0n1`: those are disks. |
| `/proc` | `cat /proc/version` | Live information about the running system. These files are not really on the disk; the kernel makes them up when you read them. |
| `/media` and `/mnt` | `ls /media` | Where USB drives and other disks are attached (**mounted**) |
| `/opt` | `ls /opt` | Extra software installed by hand |
| `/usr/share/doc` | `ls /usr/share/doc` | Documentation for installed programs |

**`/` vs `/root`:** these are easy to mix up on the test. `/` is the **root directory**, the top of the tree. `/root` is the **root user's home directory**.

---

## Part 6: Getting Help

Nobody remembers every option. Linux has help built in. You will not have the internet at the competition, but you will have the reference guide, and on a real job you will have these.

### man (manual pages)

```bash
$ man ls
```

This opens the **manual page** for `ls`. Inside the manual:

| Key | What it does |
|---|---|
| Space or Page Down | Next page |
| b | Back a page |
| `/` then a word, then Enter | Search for that word. Try `/human` to find the `-h` option. |
| n | Next search match |
| **q** | **Quit** and go back to the prompt |

If you are ever stuck in a screen and the prompt is gone, try **q** first. If that does nothing, press **Ctrl + C**.

### Short help

```bash
$ ls --help
```

Most commands print a short summary with `--help` (two dashes).

```bash
$ whatis cp
```

One line about what a command does.

```bash
$ apropos copy
```

Searches every manual page for a word. Use it when you know **what** you want to do but not the command name. `man -k copy` does the same thing.

```bash
$ which ls
```

Shows the full path of the program that runs when you type `ls`.

---

## Part 7: History and Keyboard Shortcuts

Press the **Up arrow** a few times. Your old commands come back. Press **Down** to go forward again.

```bash
$ history
```

Every command you have typed, numbered. Pick a number from the list, then run that command again with `!` and the number:

```bash
$ !5
```

(Use a number from **your** list.)

```bash
$ !!
```

`!!` runs the last command again.

### Shortcuts to try

| Keys | What it does | Try it |
|---|---|---|
| **Ctrl + C** | Stops (kills) the running command | Type `sleep 100`, press Enter, then Ctrl + C. The prompt comes right back. |
| **Ctrl + L** | Clears the screen | Same as `clear` |
| **Ctrl + A** / **Ctrl + E** | Jump to the start / end of the line | Type a long command without pressing Enter, then try both |
| **Ctrl + R** | Search your history | Press Ctrl + R, type `uname`, press Enter |
| **Tab** | Finish a command or file name | Type `hist` then Tab |
| **Ctrl + D** | Log out of the shell | **Do this last.** It closes the terminal window. |

`sleep 100` just waits 100 seconds doing nothing. It is useful for practicing how to stop a command.

---

## Part 8: Write It Down

Answer these from **your** computer. Write the command you used next to each answer.

1. What is your user name, and what is the computer's hostname?
2. What version of Ubuntu is this? (Hint: `/etc/os-release`)
3. What version of the kernel is running?
4. Name three files or folders inside `/boot`.
5. What happened when you ran `ls /root`, and why?
6. In `ls -l`, what does a `d` at the start of a line mean? What does a `-` mean?
7. Write three different commands that all take you to your home directory.
8. You are in `/usr/share`. Write a **relative** path command that takes you to `/usr/bin`.
9. What key gets you out of a `man` page?
10. What is the difference between Ctrl + C and Ctrl + D?

---

## Part 9: Challenge Without Directions

Figure these out on your own. Use `man`, `--help`, or the reference guide.

1. Find the option for `ls` that sorts by **time**, newest first. Use it on `/var/log`.
2. Find the option for `ls` that lists folders **recursively** (shows what is inside every subfolder). Try it on `/etc/apt`.
3. Use `apropos` to find a command that shows **free memory**. Run it.

---

## Connect It to the Test

These are the things from this lab that the BPA test asks about most:

| What you did | Guide section | How the test asks it |
|---|---|---|
| Read the prompt (`$` vs `#`, `~`) | [2. Linux Big Picture](../350_Linux_Reference_Guide.md#2-linux-big-picture-and-vocabulary) | "What does `#` at the end of the prompt mean?" |
| `man`, `--help`, `whatis`, `apropos` | [3. Shell Basics](../350_Linux_Reference_Guide.md#3-shell-basics-and-getting-help) | "Which command opens the manual page for a command?" |
| Ctrl + C, Ctrl + D, history, `!!` | [3. Shell Basics](../350_Linux_Reference_Guide.md#3-shell-basics-and-getting-help) | "Which key combination stops a running program?" |
| `/etc`, `/var/log`, `/home`, `/root`, `/boot`, `/dev`, `/proc`, `/tmp` | [4. Directory Layout](../350_Linux_Reference_Guide.md#4-the-linux-directory-layout) | "Which directory holds system configuration files?" |
| `pwd`, `ls -la`, `cd ..`, `cd -`, absolute vs relative paths | [5. Moving Around](../350_Linux_Reference_Guide.md#5-moving-around-and-managing-files) | "Which option shows hidden files with `ls`?" |

---

## Turn It In

1. In the Google Classroom **BPA Friday** assignment, post a private comment that says *Linux terminal lab 01 done* and your answers to the 10 [Write It Down](#part-8-write-it-down) questions.
2. Keep your paper. Lab 02 starts by setting up a practice folder you will use for the rest of the labs.

### Grading

| What you turned in | Grade |
|---|---|
| All 10 answers, mostly correct | 5 |
| Most answers, a few wrong | 4 |
| About half | 3 |
| Started but mostly missing | 2 |
| Not turned in | 0 |

---

## Submission Checklist

- [ ] Typed every command in Parts 2-7
- [ ] Toured every directory in the Part 5 table
- [ ] Answered the 10 Write It Down questions
- [ ] Tried the Part 9 challenges
- [ ] Private comment posted in Classroom

**Next lab:** Making, copying, moving, and deleting files in your own practice folder.
