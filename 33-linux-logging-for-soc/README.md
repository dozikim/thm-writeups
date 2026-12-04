# Linux Logging for SOC

![33 Linux Logging for SOC](../assets/linux-logging-for-soc.jpg)

- **Room:** https://tryhackme.com/room/linuxloggingforsoc
- **Difficulty:** —
- **Type:** Hands-on lab with an attached Ubuntu VM — read and filter real log files, then hunt an intruder with auditd
- **Creator:** Not stated on the room page
- **Official description:** "Explore key Linux log sources and learn how to use them in your SOC triage."

## Learning objectives

- Explore authentication, runtime, and system logs on Linux
- Learn the commands and pitfalls when working with logs
- Uncover how tools like auditd monitor and report the events
- Practice every learned log source in the attached VM

## Tools used

Attached Ubuntu VM (SSH as `ubuntu`, password `Secure!`, or split-view terminal; `sudo su` for root), `cat`, `grep`, `ls`, `history`, `ausearch` — no exploit tooling is needed for this room

## Diagrams

### The Linux log sources a SOC analyst reaches for

```mermaid
flowchart TD
    VM[Linux host] --> SYS["/var/log/syslog\naggregated system events"]
    VM --> AUTH["/var/log/auth.log\nlogins, sudo, user management"]
    VM --> PKG["/var/log/dpkg.log\npackage installs"]
    VM --> BASH["~/.bash_history\ninteractive commands only"]
    VM --> AUDIT["/var/log/audit/audit.log\nkernel-level runtime events"]
    SYS --> SIEM[SIEM / SOC triage]
    AUTH --> SIEM
    PKG --> SIEM
    BASH --> SIEM
    AUDIT --> SIEM
    BASH -.->|unreliable: leading space,\nscripts, /bin/sh| SIEM
```

*Diagram: syslog, auth.log, package logs, bash history and auditd all feed the SOC — but bash history is the one source an attacker can dodge. Diagram created for this writeup.*

### The intrusion the logs reconstruct

```mermaid
flowchart LR
    A[SSH brute force\nfrom 10.14.94.82\nagainst root, admin, support] --> B[Rogue user xerxes\ncreated with useradd\nadded to sudo]
    B --> C[Attacker opens\nsecret.thm\n08/13/25 18:36:54]
    C --> D[wget downloads\nnaabu_2.3.5_linux_amd64.zip\nfrom GitHub]
    D --> E[naabu scans\n192.168.50.0/24]
    A -.->|seen in| AUTH["/var/log/auth.log"]
    B -.->|seen in| AUTH
    C -.->|seen in| AUD["auditd key file_thmsecret"]
    D -.->|seen in| AUD2["auditd key proc_wget"]
    E -.->|seen in| AUD3["ausearch -i | grep naabu"]
```

*Diagram: each stage of the attack leaves its trace in a different log — no single source tells the whole story. Diagram created for this writeup.*

## Methodology

Start the lab machine and open a terminal on the VM (split view, or SSH as `ubuntu` with the password `Secure!`). Switch to root with `sudo su` where a log file needs elevated permissions. Work through the log sources in order: syslog first, then auth.log, then package logs and bash history, and finally auditd — the same order a SOC analyst would use to build a timeline.

### 1. Introduction — why Linux logs matter for a SOC analyst

Linux powers most servers and cloud workloads, so a SOC analyst will almost certainly investigate Linux alerts — from on-premises servers or cloud-native containerised workloads. This room walks through the Linux logs most commonly sent to a SIEM and shows how to read them directly on the host.

The room recommends completing the Linux Fundamentals module, the Linux Shells room, and Logs Fundamentals first. It is a hands-on room: every question is answered from the attached VM.

**Answer — Task 1 ("Let's start!") has no graded answer.**

### 2. Working with text logs — syslog

Unlike Windows, Linux logs most events into plain-text files, so any text editor or shell command can read them — no Event Viewer needed. The trade-off is that default Linux logs are less structured: no event codes and no strict formatting rules. Most logs live in `/var/log/`, and the room starts with `/var/log/syslog`, the aggregated stream of system events:

```bash
root@thm-vm:~$ cat /var/log/syslog | head
2025-08-13T13:57:49.388941+00:00 thm-vm systemd-timesyncd[268]: Initial clock synchronization to Wed 2025-08-13 13:57:49.387835 UTC.
2025-08-13T14:05:01.999677+00:00 thm-vm CRON[1027]: (root) CMD (command -v debian-sa1 > /dev/null && debian-sa1 1 1)
```

A syslog file holds thousands of events, so filter with `grep` — for example, `cat /var/log/syslog | grep CRON` shows only cron job runs (use `grep -v CRON` to exclude them). If you don't know where a kind of event is logged, list the folder and search across all of it:

```bash
root@thm-vm:~$ ls -l /var/log
root@thm-vm:~$ grep -R -E "auth|login|session" /var/log
```

Two caveats before trusting what you see: Linux lets you change log format, verbosity, and storage location, and every distribution customises logging slightly — logs in the room may look different, or not exist at all, on another system.

**Answers — time server domain: `ntp.ubuntu.com`; Yama kernel message: `Yama: becoming mindful.`**

The time-sync answer comes from the `systemd-timesyncd` line in syslog: the VM syncs its clock against `ntp.ubuntu.com`. The Yama message is the kernel security module's status line in the same file — Yama reports that it is "becoming mindful" when it activates.

### 3. Authentication logs — auth.log

The first and most useful log file for a SOC analyst is `/var/log/auth.log` (`/var/log/secure` on RHEL-based systems). It holds authentication events, user management events, and sudo commands. Each log line is event time, hostname, the service that generated it, and an unstructured message.

Login and logout events use `session opened` / `session closed`:

```bash
root@thm-vm:~$ cat /var/log/auth.log | grep -E 'session opened|session closed'
2025-08-02T16:04:43 thm-vm login[1138]: pam_unix(login:session): session opened for user bob(uid=1001) by bob(uid=0)
2025-08-04T09:09:06 thm-vm sshd[839]: pam_unix(sshd:session): session opened for user alice(uid=1002) by alice(uid=0)
2025-08-06T19:35:01 thm-vm CRON[41925]: pam_unix(cron:session): session opened for user root(uid=0) by root(uid=0)
2025-08-07T09:12:32 thm-vm sudo: pam_unix(sudo:session): session opened for user root(uid=0) by carol(uid=1003)
```

The same file also carries the SSH daemon's own log of successful and failed logins, in the format `<result> <auth-method> for <user> from <ip>`:

```bash
root@thm-vm:~$ cat /var/log/auth.log | grep "sshd" | grep -E 'Accepted|Failed'
```

To find the brute-force source, count the failed attempts per IP — one IP stands out, failing against several different usernames (`root`, `admin`, `support`) in a short window. That is the automated password-guessing pattern: many failures, multiple accounts, one source.

User management events are found by grepping for the command names — `useradd`, `usermod`, `userdel`, `passwd`:

```bash
root@thm-vm:~$ cat /var/log/auth.log | grep -E '(passwd|useradd|usermod|userdel)\['
2025-08-07T22:11:11 thm-vm userdel[1887]: delete user 'oldbackdoor'
2025-08-07T22:11:29 thm-vm useradd[1878]: new user: name=backdoor, UID=1002, GID=1002, shell=/bin/sh
2025-08-07T22:11:54 thm-vm usermod[1906]: add 'backdoor' to group 'sudo'
```

Note the example above is from the room's teaching text — the VM's own logs show a different rogue account (see the answers below). The pattern is the same: a new user created and immediately added to the `sudo` group is a persistence move, and the `userdel` of an old backdoor account just before it shows the attacker cleaning up.

Sudo commands are also in auth.log, and they show what the attacker did with their access — in the room's example, stopping EDR, reading the firewall state, and then getting root:

```bash
root@thm-vm:~$ cat /var/log/auth.log | grep -E 'COMMAND='
2025-08-07T11:21:49 thm-vm sudo: ubuntu : TTY=pts/0 ; [...] COMMAND=/usr/bin/systemctl stop edr
2025-08-07T11:23:18 thm-vm sudo: ubuntu : TTY=pts/0 ; [...] COMMAND=/usr/bin/ufw status numbered
2025-08-07T11:23:33 thm-vm sudo: ubuntu : TTY=pts/0 ; [...] COMMAND=/usr/bin/su
```

**Answers — IP that failed to log in on multiple users via SSH: `10.14.94.82`; user created and added to the `sudo` group: `xerxes`**

### 4. Common Linux logs — package logs and bash history

Other logs scattered across `/var/log/` matter during DFIR but are rarely part of a daily SOC routine because they are noisy and hard to parse:

- `/var/log/kern.log` — kernel messages and errors
- `/var/log/syslog` (or `/var/log/messages`) — consolidated system events
- `/var/log/dpkg.log` (or `/var/log/apt`) — package manager logs on Debian-based systems
- `/var/log/dnf.log` (or `/var/log/yum.log`) — package manager logs on RHEL-based systems

Package logs record what was installed, which matters when an attacker installs a tool to unpack a payload. Check the version of a specific package directly:

```bash
root@thm-vm:~$ grep "unzip" /var/log/dpkg.log*
```

App-specific logs are the other half of this task: database logs show which queries ran, mail logs help investigate phishing, container logs catch anomalies, and web server logs show which pages were opened, when, and by whom — for example, a typical Nginx access log line:

```
10.0.5.21 - - [11/08/2025:17:56:23 +0000] "GET /admin HTTP/1.1" 403 104
```

Bash history is the last source here. Commands are stored in memory during a session and written to `~/.bash_history` on logout; `history` shows the current session plus past ones:

```bash
ubuntu@thm-vm:~$ cat /home/ubuntu/.bash_history
ubuntu@thm-vm:~$ history
```

To find the flag, search every user's history file for it (root's history needs `sudo`):

```bash
root@thm-vm:~$ sudo grep -rn "THM{" /home/*/.bash_history /root/.bash_history
```

But bash history is unreliable for SOC work, and the room is explicit about why: it only records interactive Bash commands, and an attacker can dodge it three ways — a leading space before the command, pasting commands into a script and running that, or switching to a shell like `/bin/sh` that doesn't save history. That gap is exactly what the next tasks close with auditd.

**Answers — installed version of unzip: `6.0-28ubuntu4.1`; flag in a user's bash history: `THM{note_to_remember}`**

### 5. Runtime monitoring — system calls

Text logs cannot answer questions like "Which programs did Bob launch today?" or "Who deleted my home folder, and when?" — by default, Linux does not log process creation, file changes, or network events, collectively called **runtime** events. Windows has the same gap, which is why the Windows Logging for SOC room uses Sysmon; Linux takes a similar approach with auditd.

The key concept is the **system call**: every time a program opens a file, creates a process, or requests any OS service, it makes a system call. There are over 300 in Linux, and `execve` is the one used to execute a program. Modern EDRs and logging tools work by monitoring the main system calls and logging them in human-readable form — and since there is nearly no way for a program to bypass system calls, monitoring them gives ground truth that text logs cannot.

**Answers — system call commonly used to execute a program: `execve`; can a typical program open a file or create a process bypassing system calls: `Nay`**

### 6. Using auditd — catching what bash history missed

auditd (the Audit Daemon) is a built-in auditing solution SOC teams use for runtime monitoring. Its rules live in `/etc/audit/rules.d/` and define which system calls to monitor and which filters to apply. Monitoring everything would produce gigabytes of logs a day, so SOC teams focus on the highest-risk events and build balanced rulesets — more logs don't mean better detection, because an attack buried in a terabyte of noise is still invisible.

The generated logs live in `/var/log/audit/audit.log`, but `ausearch` is easier: it formats the output and supports filtering. Searching by the `proc_wget` rule key shows a single `wget` execution split into four lines — PROCTITLE (command line), CWD (working directory), EXECVE, and SYSCALL:

```bash
root@thm-vm:~$ ausearch -i -k proc_wget
----
type=PROCTITLE msg=audit(08/12/25 12:48:19.093:2219) : proctitle=wget https://files.tryhackme.thm/report.zip
type=CWD msg=audit(08/12/25 12:48:19.093:2219) : cwd=/root
type=EXECVE msg=audit(08/12/25 12:48:19.093:2219) : argc=2 a0=wget a1=https://files.tryhackme.thm/report.zip
type=SYSCALL msg=audit(08/12/25 12:48:19.093:2219) : arch=x86_64 syscall=execve [...] ppid=3752 pid=3888 auid=ubuntu uid=root tty=pts1 exe=/usr/bin/wget key=proc_wget
```

The fields worth reading in a SYSCALL line:

- `pid` / `ppid` — process ID and parent process ID, for linking events and building a process tree
- `auid` — the audit user, the account originally used to log in (locally or via SSH)
- `uid` — the user who ran the command; it differs from `auid` after `sudo` or `su`
- `tty` — session identifier, to separate events when several people work on the same server
- `exe` — absolute path of the executed binary, often used to build detection rules
- `key` — the tag from the auditd rule, used to filter events

File events work the same way. Searching the `file_sshconf` key shows `nano` opening `/etc/ssh/sshd_config` — SOC teams watch changes to critical files like SSH config, cron definitions, and system settings.

Now use the same technique to hunt the intruder. Each question names the auditd key to search; the first file access is the earliest event for that key:

```bash
root@thm-vm:~$ sudo ausearch -i -k file_thmsecret
root@thm-vm:~$ sudo ausearch -i -k proc_wget
root@thm-vm:~$ sudo ausearch -i | grep naabu
```

The `wget` download has no dedicated key for the scan that follows, so filter the full `ausearch -i` output for the downloaded tool's name (`naabu`) — its command line shows the target range.

auditd's output is verbose and hard to read or ingest into a SIEM, so many SOC teams use alternatives that work on the same principle — monitoring system calls: Sysmon for Linux, Falco (ideal for containers), Osquery, or a full EDR. Once you understand system calls, each of these is easy to pick up.

**Answers — secret.thm first opened: `08/13/25 18:36:54`; file downloaded from GitHub via wget: `naabu_2.3.5_linux_amd64.zip`; network range scanned with the downloaded tool: `192.168.50.0/24`**

### 7. Conclusion — putting the log sources together

Linux logging can look chaotic, but it usually stores enough detail to detect the threat. The top three log sources for SOC work are auth.log, app-specific logs, and runtime logs — and bash history is unreliable, so auditd or an alternative is the better answer for what actually ran on the machine. The follow-up rooms use these sources to trace full breaches on Linux, from initial access to the final attack steps.

**Answer — Task 7 ("Complete the room!") has no graded answer.**

## All Questions & Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | Let's start! | No answer needed — read the task |
| 2 | Which time server domain did the VM contact to sync its time? | `ntp.ubuntu.com` |
| 3 | What is the kernel message from Yama in **/var/log/syslog**? | `Yama: becoming mindful.` |
| 4 | Which IP address failed to log in on multiple users via SSH? | `10.14.94.82` |
| 5 | Which user was created and added to the "sudo" group? | `xerxes` |
| 6 | According to the VM's package manager logs, which version of **unzip** was installed on the system? | `6.0-28ubuntu4.1` |
| 7 | What is the flag you see in one of the users' bash history? | `THM{note_to_remember}` |
| 8 | Which Linux system call is commonly used to execute a program? | `execve` |
| 9 | Can a typical program open a file or create a process bypassing system calls? (Yea/Nay) | `Nay` |
| 10 | When was the **secret.thm** file opened for the first time? (MM/DD/YY HH:MM:SS) | `08/13/25 18:36:54` |
| 11 | What is the original file name downloaded from GitHub via wget? | `naabu_2.3.5_linux_amd64.zip` |
| 12 | Which network range was scanned using the downloaded tool? | `192.168.50.0/24` |
| 13 | Complete the room! | No answer needed — complete the room |

## Key takeaways

- Linux logs are plain text in `/var/log/`, which makes them easy to read with `cat` and `grep` — but they are unstructured, and every distribution customises them, so never assume a log looks the same on another host.
- `auth.log` is the first file to reach for in an incident: failed SSH logins expose brute force, and `useradd`/`usermod` lines expose persistence — a brand-new user added straight to `sudo` is a red flag.
- Bash history is not a reliable log source: a leading space, a script, or a different shell all dodge it, which is why the flag in this room is found there only by luck of the attacker's sloppiness.
- Runtime events are invisible to text logs — process creation, file access, and network activity only appear when something watches system calls, which is what auditd does.
- `ausearch -i -k <key>` turns auditd's verbose output into a readable timeline: `auid` tells you who originally logged in, `uid` tells you who ran the command, and `pid`/`ppid` let you rebuild the process tree.
- No single log tells the whole story: the intrusion in this room only becomes clear when syslog, auth.log, package logs, bash history, and auditd are read together.

## Sources

- Official room: https://tryhackme.com/room/linuxloggingforsoc
