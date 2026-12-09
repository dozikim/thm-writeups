# Forensics - Registry Furensics

![58 Forensics - Registry Furensics](../assets/registry-forensics-aoc2025-h6k9j2l5p8.jpg)

- **Room:** https://tryhackme.com/room/registry-forensics-aoc2025-h6k9j2l5p8
- **Difficulty:** Medium
- **Duration:** 60 min
- **Type:** Advent of Cyber 2025 — Day 16: Windows Registry forensics on a compromised dispatch server
- **Creator:** Not stated on the room page
- **Official description:** "Learn what the Windows Registry is and how to investigate it."

## Learning objectives

- Understand what the Windows Registry is and what it contains.
- Dive deep into Registry Hives and Root Keys.
- Analyze Registry Hives through the built-in Registry Editor tool.
- Learn Registry Forensics and investigate through the Registry Explorer tool.

## Tools used

Registry Explorer (Eric Zimmerman's offline hive viewer, pinned to the lab machine's taskbar) for loading collected hives, replaying transaction logs, and using bookmarks and search. The built-in Registry Editor is covered for understanding root keys on a live system, but it cannot safely open offline hive files from a compromised machine. The collected hives sit on the lab machine at `C:\Users\Administrator\Desktop\Registry Hives`.

## Diagrams

### Which hive answers which question

```mermaid
flowchart TD
    A[Collected hives] --> B[SYSTEM\nhostname, services]
    A --> C[SOFTWARE\ninstalled programs,\nmachine autostarts]
    A --> D[NTUSER.DAT\nper-user execution]
    C --> E[Uninstall key\nwhat was installed?]
    D --> F[Execution artefacts\nwhere was it launched from?]
    C --> G[Run key\nhow does it persist?]
```

*Diagram: each investigation question maps to a different hive. Diagram created for this writeup.*

### The infection timeline in three artefacts

```mermaid
flowchart LR
    A[Installer launched from\nDownloads folder] --> B[DroneManager Updater\ninstalled]
    B --> C[Run value added\ndronehelper.exe --background]
    C --> D[Abnormal activity\nfrom 21 October 2025]
```

*Diagram: launch path, installation, and persistence reconstruct how the compromise took hold. Diagram created for this writeup.*

## Methodology

The story: `dispatch-srv01` coordinates drone-based gift delivery for SOCMAS, and King Malhare's bandits compromised it. Abnormal activity started on 21 October 2025. The registry hives were collected from the machine, and the job is to reconstruct what was installed, where it was launched from, and how it persists.

The Windows Registry is the configuration database the operating system runs on, stored not in one file but in several hive files: `SYSTEM` (services, drivers, hardware, hostname), `SOFTWARE` (installed programs and machine-wide settings), `SAM` (accounts), `SECURITY` (policy), and a per-user `NTUSER.DAT` (that user's activity). Keys are the folders, values are the data inside them.

### 1. Introduction — access the machine

Start the target machine and confirm access.

**Answer — "I successfully have access to my target machine!": No answer needed — checkbox.**

### 2. Investigate the Gifts Delivery Malfunctioning

**Load the hives correctly.** In Registry Explorer, use **File → Load hive**, navigate to `C:\Users\Administrator\Desktop\Registry Hives`, select a hive, and **hold SHIFT while clicking Open**. Hives collected from a live system can be "dirty" — incomplete transactions still sitting in the transaction logs rather than the hive itself. Holding SHIFT replays those logs, merging the pending data back in for a clean, consistent view; the tool confirms the replay succeeded. Skipping this step risks analysing a stale state.

As a practice step, load `SYSTEM` and open `ROOT\ControlSet001\Control\ComputerName\ComputerName` — the Data value confirms the host is `DISPATCH-SRV01`.

**What was installed?** Load the `SOFTWARE` hive and open the installed-programs ledger:

```text
ROOT\Microsoft\Windows\CurrentVersion\Uninstall
```

Inspect the subkeys' display names and install dates around 21 October 2025. One entry stands out as the odd one in a dispatch server's software list: the DroneManager updater, installed just before the abnormal activity began.

**Answer — "What application was installed on the `dispatch-srv01` before the abnormal activity started?": `DroneManager Updater`**

**Where was it launched from?** Load `NTUSER.DAT`, the per-user hive that records execution. The Program Compatibility Assistant store preserves full paths of executables it has seen run:

```text
ROOT\Software\Microsoft\Windows NT\CurrentVersion\AppCompatFlags\Compatibility Assistant\Store
```

GUI-execution artefacts such as `UserAssist` (`ROOT\Software\Microsoft\Windows\CurrentVersion\Explorer\UserAssist`) corroborate that the user ran it. The value names give the full launch path — a Downloads folder, the classic staging area for an installer a user was tricked into running:

**Answer — "What is the full path where the user launched the application (found in question 1) from?": `C:\Users\dispatch.admin\Downloads\DroneManager_Setup.exe`**

**How does it persist?** Back in the `SOFTWARE` hive, check the machine-wide autostart location:

```text
ROOT\Microsoft\Windows\CurrentVersion\Run
```

A value added by the application launches its helper in the background at every logon:

**Answer — "Which value was added by the application to maintain persistence on startup?": `"C:\Program Files\DroneManager\dronehelper.exe" --background`**

The same hives can also be queried from PowerShell by mounting them with `reg load`, for example:

```powershell
reg load HKLM\Investigate "C:\Users\Administrator\Desktop\Registry Hives\SOFTWARE"
Get-ItemProperty -Path "HKLM:\Investigate\Microsoft\Windows\CurrentVersion\Run"
reg unload "HKLM\Investigate"
```

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 1 | I successfully have access to my target machine! | No answer needed — checkbox |
| 2 | What application was installed on the `dispatch-srv01` before the abnormal activity started? | `DroneManager Updater` |
| 2 | What is the full path where the user launched the application (found in question 1) from? | `C:\Users\dispatch.admin\Downloads\DroneManager_Setup.exe` |
| 2 | Which value was added by the application to maintain persistence on startup? | `"C:\Program Files\DroneManager\dronehelper.exe" --background` |
| 2 | If you enjoyed today's room, feel free to check out the Expediting Registry Analysis room. | No answer needed — checkbox |

Note: 5 entries (2 tasks) — 3 scored questions plus 2 no-answer items. The three answers agree across multiple walkthroughs, with two spelling traps to avoid: the application is `DroneManager Updater` with no space between "Drone" and "Manager" (one walkthrough claims a spaced form; the majority and the display name say otherwise), and the persistence value uses straight quotes and two hyphens in `--background` (some writeups render it with curly quotes and an em dash, which the checker will not accept). Walkthroughs differ on which NTUSER.DAT artefact they used for the launch path — Compatibility Assistant Store gives the full path directly, UserAssist corroborates GUI execution — but the path itself is unanimous. Difficulty Medium and 60 minutes are from the completed-rooms card.

## Key takeaways

- **The registry is a timeline** — install records, execution artefacts and autostarts together reconstruct an infection step by step.
- **Replay the transaction logs** — holding SHIFT when loading a hive merges dirty-hive logs back in; without it you may analyse stale data.
- **Offline tools for offline evidence** — Registry Explorer parses collected hives safely, where the live Registry Editor would risk modifying evidence.
- **Uninstall, execution, Run** — the three keys that answered this case: what was installed, where it ran from, and how it persists.
- **Downloads is a staging area** — an installer launched from a user's Downloads folder is a social-engineering smell worth chasing.
- **Exact strings matter** — one missing space or a curly quote is the difference between evidence and a wrong answer.

## Sources

- Official room: https://tryhackme.com/room/registry-forensics-aoc2025-h6k9j2l5p8
