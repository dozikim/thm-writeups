# Memory Analysis Introduction

![31 Memory Analysis Introduction](../assets/memory-analysis-introduction.jpg)

- **Room:** https://tryhackme.com/room/memoryanalysisintroduction
- **Difficulty:** —
- **Type:** Theory / reading room with an interactive matching exercise — no machine to deploy, no terminal needed
- **Creator:** Not stated on the room page
- **Official description:** "Learn how memory analysis helps detect threats during live investigations."

## Learning objectives

- Understand the role and importance of memory analysis in cyber security investigations
- Identify the structure and behavior of volatile memory, including memory hierarchy and RAM layout
- Explain what memory dumps are, how they are created, and the challenges in acquiring them
- Recognize common attack fingerprints in memory based on real-world techniques

## Tools used

Web browser (TryHackMe room text and the "View Site" interactive matching exercise) and note-taking — no machine to deploy and no exploit tooling is needed for this room. The acquisition and analysis tools the room teaches (WinPmem, FTK Imager, LiME, Volatility) are covered as reference commands in the Methodology below.

## Diagrams

### Memory hierarchy — fastest to slowest

```mermaid
flowchart LR
    REG[CPU Registers\nfastest, smallest]
    CACHE[CPU Cache\nvery fast, small]
    RAM[RAM\nmain working memory]
    DISK[Disk Storage\nslowest, largest]
    REG --> CACHE --> RAM --> DISK
    RAM -.->|overflow when full| SWAP[Swap / pagefile.sys\nRAM data parked on disk]
```

*Diagram: registers and cache are the fastest but smallest; RAM is the working memory investigators capture first; disk is slowest and keeps data after shutdown. When RAM fills up, the OS parks data in swap — which is why swap can still hold forensic fragments. Diagram created for this writeup.*

### RAM layout inside a user process

```mermaid
flowchart TD
    subgraph RAM["RAM"]
        subgraph KERNEL["Kernel space"]
            KD[OS kernel, drivers\nmemory management]
        end
        subgraph USER["User space — one isolated region per process"]
            STACK[Stack\nfunction arguments\nreturn addresses\nshell commands]
            HEAP[Heap\ndynamic allocation\nobjects, buffers\nencryption keys]
            TEXT[.text — Executable\nCPU instructions]
            DATA[Data sections\nglobal variables]
        end
    end
    KERNEL --- USER
```

*Diagram: kernel space belongs to the OS; each user process gets its own isolated user space split into stack, heap, executable code, and data. Encryption keys usually sit on the heap, shell commands on the stack — knowing the layout tells you where to look. Diagram created for this writeup.*

### From acquisition to attack fingerprint

```mermaid
flowchart LR
    ACQ[Acquire RAM\nWinPmem / FTK Imager\nLiME / dd] --> DUMP[Memory dump\nsnapshot of RAM]
    DUMP --> ANALYSE[Analyse\nVolatility 3\nstrings, carving]
    ANALYSE --> FIND[Find fingerprints\nprocess hollowing\nDLL injection\nAPI hooking\nLSASS dumping\npersistence & lateral movement]
    FIND --> RESPOND[Respond early\nbefore shutdown\nwipes the evidence]
```

*Diagram: capture RAM first because it vanishes on shutdown, then analyse the dump for the attack fingerprints the room maps to MITRE ATT&CK techniques. Diagram created for this writeup.*

## Methodology

This room has no machine to deploy and no shell work. The work is reading each task carefully, then answering from the text — the one flag comes from the interactive matching exercise in Task 5, launched with "View Site". Read Tasks 2–4 first: every matching pair in the exercise is a term or definition taken straight from those tasks.

### 1. Introduction — why memory matters

Memory analysis supports investigations from a blue-team perspective: RAM reveals active threats, user activity, and artifacts that are lost after shutdown. The room's arc is: volatile memory basics → how memory dumps are created → attack fingerprints in memory → an interactive exercise that visualises memory structure and forensic evidence.

Prerequisites named by the room: DFIR Introduction, Windows Internals, Linux Fundamentals.

**Answer — Task 1 ("Click to continue") has no graded answer.**

### 2. Volatile memory — the hierarchy and the RAM layout

Volatile memory holds system and user-level data only while the computer runs; switch it off and the data is gone, so investigators capture RAM as early as possible. RAM holds open files, running processes, encrypted data, and decrypted content such as encryption keys.

The memory hierarchy, fastest to slowest: **CPU registers → CPU cache → RAM → disk storage**. Virtual memory maps a program's virtual addresses to physical RAM or, when RAM is full, to disk-based **swap** — a reserved area the OS uses to park RAM data temporarily. That matters for forensics because some artifacts live in RAM while others sit in swap files.

RAM splits into **kernel space** (OS and low-level services: drivers, memory access) and **user space** (one isolated region per process). Inside a user process:

- **Stack** — temporary data: function arguments, return addresses; shell commands often land here
- **Heap** — dynamic allocation at runtime: objects, buffers; encryption keys are often found here
- **Executable (.text)** — the code the CPU runs
- **Data sections** — global variables and other data the executable needs

A RAM snapshot shows running processes and loaded executables, open network connections and ports, logged-in users and recent commands, decrypted content including encryption keys, and injected code or fileless malware — evidence disk forensics often cannot see, especially for attacks that never write files to disk.

**Answers — what type of memory is prioritized because its data disappears after shutdown: `RAM`; slowest component in the memory hierarchy: `disk`; memory region that typically contains dynamically allocated data like encryption keys: `heap`; disk-based area that temporarily stores RAM data when memory is full: `swap`**

### 3. Memory dumps — capture, types, and anti-forensics

A memory dump is a snapshot of a system's RAM at a specific point in time: running processes, active sessions, network activity, sometimes credentials. Security teams analyse dumps for forensic investigations, malware analysis, and threat hunting — and attackers use tools like **Mimikatz** to extract credentials directly from memory, which is why dumps are a defensive focus.

How dumps are created, by OS:

- **Windows** — built-in crash dumps, Sysinternals RAMMap, WinPmem, FTK Imager; kernel-mode dumps live at `%SystemRoot%\MEMORY.DMP`, hibernation data in `%SystemDrive%\hiberfil.sys`
- **Linux / macOS** — **LiME** (Linux Memory Extractor), or `dd` with access to `/dev/mem` or `/proc/kcore`, depending on kernel protections

Types of dump:

- **Full Memory Dump** — captures all RAM, user and kernel space; for complete forensic investigations and malware analysis
- **Process Dump** — captures one running process; for reverse engineering or isolating malicious behaviour in a single application
- **Pagefile and Swap Analysis** — `pagefile.sys` on Windows, the swap partition or swapfile on Linux; fragments of data once in RAM
- **Hibernation file** (`hiberfil.sys`) — can also be parsed to recover RAM contents saved when the machine hibernates

Acquisition is hard because attackers fight back with anti-forensics:

- **Unlinked or hidden modules** — malware unlinks itself from process lists
- **DKOM (Direct Kernel Object Manipulation)** — alters kernel structures to hide processes, threads, or drivers
- **Code injection** — malicious code injected into legitimate processes such as `explorer.exe` or `svchost.exe`
- **Memory patching** — modifies memory content or system APIs at runtime
- **Hooking APIs or system calls** — intercepts functions like `ReadProcessMemory` or `ZwQuerySystemInformation`
- **Encrypted or packed payloads** — decrypt only at execution time
- **Trigger-based payloads** — unpack only when specific conditions are met

The counter is to go beyond default tools: memory carving, kernel-level inspection, and behaviour-based techniques.

**Answers — tool commonly used by attackers to extract credentials from memory: `Mimikatz`; type of memory dump that captures all RAM, including user and kernel space: `full` (Full Memory Dump); Linux tool for extracting memory for forensic purposes: `LiME`; file on Windows systems that stores memory during hibernation: `hiberfil.sys`; anti-forensics technique that hides processes by altering kernel structures: `DKOM`**

### 4. Attack fingerprints in memory — MITRE ATT&CK mapping

Memory analysis is strongest against threats that leave no trace on disk. The artifacts analysts hunt for: suspicious processes running with no corresponding file on disk, DLL injection, process hollowing, API hooking, and kernel-space rootkits. The tells are unusual memory regions, non-matching PE headers, and code executing in writable memory areas.

The room maps the common techniques to MITRE ATT&CK:

- **Credential Access (T1003)** — in-memory credential extraction such as LSASS dumping; fileless malware also talks to C2 over HTTP, HTTPS, or DNS (T1071, Application Layer Protocol), leaving decrypted C2 configurations, IPs, or beacons in memory
- **In-Memory Script Execution (T1086, PowerShell)** — scripts run directly from memory via PowerShell, Python, or WMI, leaving full script contents, encoded commands, or runtime artifacts in the PowerShell process memory
- **Persistence — Scheduled Task (T1053.005)** — look for `schtasks.exe` and memory strings holding task names or payload paths
- **Persistence — Windows Service (T1543.003)** — malicious services under `services.exe` with unusual names or binaries
- **Persistence — Registry Run Keys / Startup Folder (T1547.001)** — entries under `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`, recoverable from memory or registry hives cached in RAM
- **Lateral Movement — PsExec (T1021.002, SMB / Windows Admin Shares)** — PsExec-related services or command-line arguments in memory
- **Lateral Movement — WinRM (T1021.006)** — PowerShell remoting; look for `wsmprovhost.exe` and remote-session references
- **Lateral Movement — PowerShell Remote (T1059.001)** — base64-encoded or obfuscated commands in PowerShell process memory
- **Lateral Movement — WMI (T1047)** — `wmic process call create` strings cached in memory

**Answers — technique that replaces a trusted process's memory with malicious code: `Process hollowing`; Windows service that provides PowerShell remoting: `WinRM`; MITRE technique ID for in-memory PowerShell execution: `T1086`; command-line tool for remote execution linked to lateral movement (T1021.002): `PsExec`; MITRE technique for setting tasks that persist through reboots (e.g. `schtasks.exe`): `T1053.005`**

### 5. Practical — the interactive matching exercise and the flag

Task 5 opens an interactive exercise ("View Site") on TryHackMe's static labs site: place each term on its proper definition, and the exercise reveals the flag. Every pair comes from Tasks 2–4, so answer from the notes above:

- Main working memory in an OS → **RAM**
- Contains processes launched by the user or applications → **User-Space**
- PsExec enables command execution on remote systems → **T1021.002 — Remote Services**
- Stores temporary data like function arguments and return addresses → **Stack**
- Captures all RAM, including user and kernel space → **Full Memory Dump**
- Malicious code is injected into legitimate processes → **Code Injection**

Match all six pairs and the exercise displays the flag — submit that value as the answer to Task 5.

**Answer — flag: Verify in lab — complete the matching exercise in Task 5 ("View Site") with the six pairs above; the flag is displayed by the exercise once all pairs are matched. The flag value is not published anywhere public, so do not guess it — run the exercise and copy the flag it shows.**

### 6. Conclusion — recap

The room closes by recapping volatile memory and RAM's role in early-stage investigations, memory dumps and their acquisition challenges, and the attack techniques memory analysis exposes: credential dumping, DLL injection, script execution, persistence, and lateral movement.

**Answer — Task 6 ("Click to complete the room") has no graded answer.**

### Reference commands — the tools this room teaches

No commands are needed to complete the room itself. These are the acquisition and analysis commands the room's techniques map to, for practising on your own lab VM or a legally obtained memory image:

```bash
# --- Acquire memory (Windows, run as Administrator) ---
# WinPmem: capture a full physical memory image
winpmem.exe memdump.raw

# FTK Imager (GUI): File > Capture Memory, or from the command line
#   FTK Imager.exe --memdump memdump.raw

# --- Acquire memory (Linux) ---
# LiME: load the kernel module to dump RAM to a file
sudo insmod lime.ko "path=/tmp/memdump.lime format=lime"

# dd against kernel memory (where kernel protections allow)
sudo dd if=/dev/mem of=/tmp/memdump.raw bs=1M
sudo dd if=/proc/kcore of=/tmp/memdump.raw bs=1M

# --- Analyse a dump with Volatility 3 ---
# Show basic image info (also builds the symbol table on first run)
vol -f memdump.raw windows.info

# List the process tree — look for processes with no on-disk file,
# odd parents, or unexpected paths (process hollowing / injection)
vol -f memdump.raw windows.pstree

# List loaded DLLs per process (DLL injection leaves anomalies here)
vol -f memdump.raw windows.dlllist

# Scan for injected code / hollowed processes
vol -f memdump.raw windows.malfind

# Check network connections visible in memory (C2 beacons, lateral movement)
vol -f memdump.raw windows.netscan

# Recover command history / script content from memory
vol -f memdump.raw windows.cmdline
vol -f memdump.raw windows.registry.hivelist
```

Work on a copy of the dump, never the original — the dump is evidence, and every analysis step should leave the original untouched.

## All Questions & Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | Click to continue. (Introduction) | No answer needed — click to continue |
| 2 | What type of memory is prioritized because its data disappears after shutdown? | `RAM` |
| 3 | What is the slowest component in the memory hierarchy? | `disk` |
| 4 | Which memory region typically contains dynamically allocated data like encryption keys? | `heap` |
| 5 | What disk-based area temporarily stores RAM data when memory is full? | `swap` |
| 6 | What tool is commonly used by attackers to extract credentials from memory? | `Mimikatz` |
| 7 | What type of memory dump captures all RAM, including user and kernel space? | `full` — Full Memory Dump |
| 8 | What Linux tool can be used to extract memory for forensic purposes? | `LiME` |
| 9 | Which file on Windows systems stores memory during hibernation? | `hiberfil.sys` |
| 10 | What anti-forensics technique hides processes by altering kernel structures? | `DKOM` |
| 11 | What technique involves replacing a trusted process's memory with malicious code? | `Process hollowing` |
| 12 | Which Windows service provides PowerShell remoting? | `WinRM` |
| 13 | What MITRE technique ID is associated with in-memory PowerShell execution? | `T1086` |
| 14 | What command-line tool enables remote execution and is linked to lateral movement (T1021.002)? | `PsExec` |
| 15 | Which MITRE technique involves setting tasks that persist through reboots (e.g., schtasks.exe)? | `T1053.005` |
| 16 | What is the value of the flag? (Practical matching exercise) | Verify in lab — complete the Task 5 matching exercise; the flag is displayed once all six pairs are matched |
| 17 | Click to complete the room. (Conclusion) | No answer needed — click to complete |

Note: the Task 5 flag is generated by the interactive matching exercise on TryHackMe's static labs site and is not printed in the room text. Match the six term-definition pairs listed in the Methodology (all taken from Tasks 2–4) and copy the flag the exercise displays.

## Key takeaways

- RAM is the first thing to capture in an incident: it holds live processes, network connections, decrypted content, and fileless malware — and all of it vanishes on shutdown.
- The memory hierarchy runs CPU registers → cache → RAM → disk, and swap is the overflow valve — so forensic fragments can survive in swap and pagefile.sys even after RAM is gone.
- RAM layout is the map for where evidence lives: encryption keys on the heap, shell commands on the stack, kernel space for the OS and drivers.
- A full memory dump captures everything, but attackers fight acquisition with DKOM, code injection, API hooking, and packed payloads — so carving and kernel-level inspection matter as much as the capture tool.
- Memory fingerprints map cleanly to MITRE ATT&CK: LSASS dumping (T1003), in-memory PowerShell (T1086), scheduled-task persistence (T1053.005), PsExec (T1021.002), WinRM (T1021.006), and WMI (T1047) — learn the technique IDs and the process names (`schtasks.exe`, `wsmprovhost.exe`, `services.exe`) that betray them.
- Process hollowing, DLL injection, and API hooking all leave the same kinds of tells: processes with no file on disk, mismatched PE headers, and code running in writable memory.

## Sources

- Official room: https://tryhackme.com/room/memoryanalysisintroduction
