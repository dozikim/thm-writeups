# Linux Fundamentals Part 1

![18 Linux Fundamentals Part 1](../assets/linux-fundamentals-part-1.jpg)

- **Room:** https://tryhackme.com/room/linuxfundamentalspart1
- **Difficulty:** Easy
- **Type:** Walkthrough — hands-on terminal practice on a deployed Ubuntu VM in the browser
- **Official description:** "Embark on the journey of learning the fundamentals of Linux. Learn to run some of the first essential commands on an interactive terminal."

## Learning objectives

- Deploy your first Linux machine on TryHackMe and interact with it through the in-browser terminal
- Run your first commands — `whoami` and `echo` — and understand that the terminal is a conversation: you give an instruction, Linux gives you output
- Navigate the filesystem without a mouse using `ls`, `cd`, `cat` and `pwd`
- Search for files and search inside files with `find` and `grep`, and pull a flag out of a web server log
- Combine commands and capture their output with shell operators: `&`, `&&`, `>` and `>>`

## Tools used

The TryHackMe in-browser Ubuntu terminal (the room's deployed lab machine, user `tryhackme`). No extra tools are needed — everything in this room is done with built-in Linux commands.

## Diagrams

### The terminal is a conversation

```mermaid
flowchart LR
    A[You type a command\nan instruction] --> B[Linux runs it]
    B --> C[Output\ntext back to you]
    C --> A
```

*Diagram: interacting with Linux is a loop — you type a command, Linux runs it and prints output, and you use that output to decide the next command. Knowing who you are on the system (`whoami`) is the first thing to check, because it tells you what access you have. Diagram created for this writeup.*

### Finding your way around the filesystem

```mermaid
flowchart TB
    HOME["/home/tryhackme\n(home folder)"] --> F1[folder1]
    HOME --> F2[folder2]
    HOME --> F3[folder3]
    HOME --> F4[folder4\ncontains note.txt]
    F4 --> NOTE["note.txt\n\"Hello World!\""]
```

*Diagram: the deployed machine's home folder holds four folders, and only `folder4` contains a file — `note.txt`, which reads "Hello World!". The commands `ls`, `cd`, `cat` and `pwd` are all you need to walk this tree. Diagram created for this writeup.*

## Methodology

### 1. Introduction — deploy your first Linux machine

Linux is considerably more lightweight than Windows, and you have almost certainly used it today without noticing — it powers websites you visit, car entertainment and control panels, point-of-sale tills, traffic-light controllers and industrial sensors, phones and similar small devices. This room is the first of a three-part series and walks you through your first commands on a real machine.

Press the green **Start Machine** button, then **Start Lab Machine** to open the terminal in your browser. The card at the top of the room shows the machine's IP address and expiry timer. Remember to **Terminate** the machine when you are done.

**Answer — I've deployed my machine and am ready to go: `No answer needed`**

### 2. Talking to Linux — `whoami` and `echo`

Linux is a popular choice for servers and for the machines you will meet in cyber security, and that interaction starts with the terminal, not a mouse. A command is an instruction you give the computer; the text it prints back is called output.

Two commands open the conversation:

```bash
whoami
# tryhackme
```

`whoami` tells you who you are on the system. That matters in cyber security because you will often switch users on a machine, and the user determines what you can and cannot do.

```bash
echo TryHackMe
# TryHackMe
```

`echo` outputs the text you give it. For multiple words, wrap them in quotes: `echo "hello world"`. Echo is the start of a very important skill — creating output and sending it somewhere — which the later tasks build on.

**Answers — what command would we use to find out who we are on the system: `whoami`; what command would we use to output some text: `echo`**

### 3. Finding your way around — `ls`, `cd`, `cat`, `pwd`

Four commands do almost all filesystem navigation:

| Command | What it does |
|---------|--------------|
| `ls` | List what's in the current folder |
| `cd` | Change directory — move into a folder |
| `cat` | Show the contents of a file |
| `pwd` | Print working directory — "where am I?" |

On this system folders are shown in blue, which makes them easy to tell apart from files. Walk the home folder step by step:

```bash
ls
# folder1  folder2  folder3  folder4
```

There are four folders. Check each one for a file — only `folder4` has one:

```bash
ls folder4
# note.txt

cd folder4
cat note.txt
# Hello World!

pwd
# /home/tryhackme/folder4
```

`pwd` confirms where you ended up: `/home/tryhackme/folder4`. Navigating like this feels unfamiliar at first, but with practice it becomes quicker than using a mouse — and in cyber security, being able to move around a system from the terminal is an essential skill.

**Answers — run `ls` in the current folder, how many folders are there: `4`; one of those folders contains a file, which folder is it: `folder4`; use `cat` to read the file within this folder, what does it say: `Hello World!`**

### 4. Let the machine do the searching — `find` and `grep`

Scrolling through files by hand does not scale. Two commands do the searching for you:

| Command | What it does |
|---------|--------------|
| `find` | Search for files by name, e.g. `find -name passwords.txt` |
| `grep` | Search *inside* files for text, e.g. `grep "password123" passwords.txt` |

There is a web server log in your home folder called `access.log`, hundreds of lines long, with a flag hidden somewhere inside it. Return home and let `grep` do the work:

```bash
cd /home/tryhackme
grep "THM" access.log
```

`grep` prints only the lines containing `THM`, and one of them carries the flag:

```
... THM{ACCESS} ...
```

Real systems have millions of lines of logs. `find` and `grep` are the efficient way to pull out the one piece of information you are looking for — a pattern you will use constantly when hunting through logs as a defender.

**Answer — after using `grep THM access.log` a flag was found, what is the flag: `THM{ACCESS}`**

### 5. Shell operators — combining commands and capturing output

Special characters called operators tell Linux how to process commands together, including sending output somewhere else (redirection):

| Operator | What it does |
|----------|--------------|
| `&` | Runs the command in the background — does not wait for it to finish before you can do anything else |
| `&&` | Runs both commands, but waits for the first to finish first, like a set of dominoes |
| `>` | Redirects output into a file, overwriting anything that exists in the file |
| `>>` | Redirects output into a file, appending to the bottom of the file instead of overwriting |

Try it — first write, then append, and check the result each time:

```bash
echo hey > welcome
cat welcome
# hey

echo "TryHackMe" > thm
echo "thm" >> thm
cat thm
# TryHackMe
# thm
```

The `>` in the first command created `thm` containing "TryHackMe"; the `>>` in the second added "thm" underneath without deleting the first line. This is where the terminal stops being just a way to read things and becomes a way to produce and save output — a habit you will use constantly in cyber security.

**Answers — what operator waits for the first command to finish before running the next command: `&&`; what redirector allows us to save the output of a command without overwriting the contents of a file: `>>`**

## All Questions & Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | I've deployed my machine and am ready to go | `No answer needed` |
| 2 | What command would we use to find out who we are on the system? | `whoami` |
| 3 | What command would we use to output some text? | `echo` |
| 4 | Run `ls` in the current folder. How many folders are there? | `4` |
| 5 | One of those folders contains a file. Which folder is it? | `folder4` |
| 6 | Use `cat` to read the file within this folder. What does it say? | `Hello World!` |
| 7 | After using `grep THM access.log` a flag was found. What is the flag? | `THM{ACCESS}` |
| 8 | What operator waits for the first command to finish before running the next command? | `&&` |
| 9 | What redirector allows us to save the output of a command without overwriting the contents of a file? | `>>` |

Notes on questions 4–7: these answers are read from the deployed lab machine, not printed in the room text. The folder count (`4`), the folder with the file (`folder4`), the file contents (`Hello World!`) and the flag (`THM{ACCESS}`) agree across the public walkthroughs consulted. One walkthrough gives the file contents without the exclamation mark ("Hello World"); the majority, including the two that show the `cat note.txt` output verbatim, give "Hello World!".

Note on the room itself: TryHackMe has restructured this room since the older walkthroughs were written — it now has five tasks and the nine questions listed above. Questions from the old version (the year of Linux's first release, the logged-in username, and the full path to `folder4`) no longer appear in the room and are not listed here.

## Key takeaways

- The terminal is a conversation: a command is an instruction, output is the reply, and `whoami` is always the first thing to check — it tells you what access you have on the machine.
- Four commands cover almost all navigation: `ls` to see, `cd` to move, `cat` to read, `pwd` to find yourself again. Learning them by hand beats clicking through a file manager.
- Never search by eye when the machine can search for you: `find` locates files by name, `grep` locates text inside files, and together they turn a hundreds-of-lines log into one matching line.
- Operators turn the terminal from a reader into a producer: `&` backgrounds a command, `&&` chains commands in order, `>` overwrites a file with output and `>>` appends to it — know which one you are using before you run it, because `>` destroys what was there.
- Terminate the lab machine when you are done, and keep practising these commands — they are the foundation every later Linux room builds on.

## Sources

- Official room: https://tryhackme.com/room/linuxfundamentalspart1
