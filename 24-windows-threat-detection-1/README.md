# Windows Threat Detection 1

![24 Windows Threat Detection 1](../assets/windows-threat-detection-1.jpg)

- **Room:** https://tryhackme.com/room/windowsthreatdetection1
- **Difficulty:** Easy
- **Type:** Defensive / SOC — part of the TryHackMe SOC Level 1 learning path, "Windows Security Monitoring" module (alongside Windows Logging for SOC, Windows Threat Detection 2 & 3)
- **Creator:** TryHackMe official room
- **Official description:** "Explore common Initial Access methods on Windows and learn how to detect them."
- **Prerequisite:** Windows Logging for SOC room; MITRE ATT&CK concepts; core Windows processes (especially explorer.exe)

> Note: this room is very new (November 2026) and no public walkthrough publishes the lab-only answers. Eleven of the seventeen questions can only be answered by running the lab VM and reading its `.evtx` files — those are marked **"Verify in lab"** below with the exact method to find them, rather than guessed. Do not reuse values from the predecessor room "Windows Logging for SOC" — different room, different logs.

## Learning objectives

- Explore how threat actors access and breach Windows machines
- Learn common Initial Access techniques via real-world examples
- Practice detecting every technique using Windows event logs

## Tools used

- **Windows Event Viewer** — Security log (Event IDs 4624 successful logon, 4625 failed logon; Logon Types 3 = network, 10 = RemoteInteractive/RDP) and Sysmon log (Event ID 1 process creation, 11 file creation, 22 DNS query)
- **File Explorer** — LNK shortcut Properties → Shortcut → Target field; View → File name extensions
- **Sysmon** (pre-installed in the lab) — process/file/DNS telemetry
- **PowerShell** (inside LNK payloads; also `Get-WinEvent` style filtering as an alternative to the Event Viewer GUI)

## Diagrams

### Initial Access methods covered

```mermaid
flowchart TD
    A[Initial Access] --> B[Exposed services\nT1133, T1190]
    A --> C[User-driven attacks\nT1566, T1091]
    B --> D[RDP brute force\n4624 / 4625]
    C --> E[Phishing\nLNK, .com, double ext.]
    C --> F[USB\nremovable media]
    D --> G[Detect in\nSecurity log]
    E --> G
    F --> G
    G --> H[Sysmon\nEvent IDs 1, 11, 22]
```

*Diagram: two families of Initial Access — exposed services and user-driven attacks — both detected through Windows event logs. Diagram created for this writeup.*

### The detection flow for each case

```mermaid
flowchart LR
    A[Filter Event Viewer\nby Event ID] --> B[Match account /\nIP / ProcessId]
    B --> C[Read the field\nthe question asks for]
    C --> D[Correlate across\n4624, 1, 11, 22]
```

*Diagram: filter by Event ID, match the chain (account, IP, ProcessId), then read the answer field — correlation across event types is the skill. Diagram created for this writeup.*

## Methodology

### 1. Introduction (Task 1)

Start the lab machine, wait ~2 minutes for the desktop. Confirm the `Practice` folder exists on the Desktop. The lab is a Windows VM, RDP as `Administrator` / `Secure!` (or split-view in the browser). Practice artifacts live under `C:\Users\Administrator\Desktop\Practice` — `RDP Case\RDP-Security.evtx`, `Phishing Case 1–3`, `Phishing Case 3\Phishing-Sysmon.evtx`, `USB Case\USB-Sysmon.evtx`.

### 2. Intro to Initial Access (Task 2)

Read the room text. Exposed services (T1133 External Remote Services, T1190 Exploit Public-Facing Application) vs user-driven methods (T1566 Phishing, T1091 Removable Media). A vulnerable mail server is a public-facing application, and opening a malicious email attachment is phishing.

**Answers — vulnerable mail server technique: `T1190` (Exploit Public-Facing Application); method relying on a user opening a malicious email attachment: `Phishing` (T1566)**

### 3. Initial Access via RDP (Task 3)

Open `RDP Case\RDP-Security.evtx` in Event Viewer:

1. Filter Current Log → Event ID `4625` (failed logons); check Logon Types 3/10 and Source Network Address. The most-targeted Account Name is the brute-force victim — the scenario's exposed credentials are `Administrator:Summer2025`, and the room's brute-force example lists Administrator first.

**Answer — user most actively brute-forced by botnets: `Administrator`**

2. Change the filter to `4624` (successful logons — only 8 events in this log); find Logon Type **10** (RemoteInteractive = RDP); read the New Logon account and Network Information → Source Network Address is the breaching IP.

**Answer — IP that breached the host via RDP (Logon Type 10): verify in lab** — read Source Network Address from the Logon Type 10 event 4624 in `RDP-Security.evtx`. Not published in any public source.

3. Find the nearby preceding Logon Type **3** event with the same account, source IP and timing; read its Network Information → **Workstation Name** — the attacker's real hostname. Do **not** use the event's Computer field.

**Answer — real Workstation Name (hostname) of the threat actor: verify in lab** — from the matching Logon Type 3 event. Not published in any public source.

### 4. Initial Access via Phishing (Task 4)

**Case 1:** Double-click `www.skype.com` in the VM — a `.com` MS-DOS executable disguised as a website link — and record the flag it prints.

**Answer — flag from running www.skype.com: verify in lab** — produced only by executing the file inside the training VM; not published anywhere.

**Case 2:** Extract the ZIP, right-click the shortcut → Properties → Shortcut → read the **Target** field (copy into Notepad to see it fully). It runs `powershell.exe` with `iwr <URL>` + `.Content` + `iex` — the URL is the answer. Do not launch the shortcut.

**Answer — URL the malicious LNK downloads the next-stage malware from: verify in lab** — read the LNK Target field. Not published in any public source. (Do not use `https://breacheddomain.thm/FILTERED/r.exe` — that is a redacted illustrative example in the room's lesson text, not the Case 2 shortcut's actual URL.)

**Case 3:** Enable View → File name extensions; the file with an image extension followed by an executable extension is the double-extension file.

**Answer — name of the double-extension file in Phishing Case 3: `best-cat.jpg.exe`**

### 5. Continuing Phishing (Task 5)

Open `Phishing Case 3\Phishing-Sysmon.evtx` (48 events):

1. Filter Sysmon Event ID `11` (file creation): Edge (`msedge.exe`) writing to Downloads identifies the downloaded archive (watch for the `:Zone.Identifier` alternate data stream — strip it, submit the archive path); a later Explorer event writing the double-extension file shows the extraction folder.
2. Filter Event ID `1` (process creation): the launched executable (parent = explorer.exe) gives the **ProcessId** — read ProcessId, not ParentProcessId.
3. Filter Event ID `22` (DNS query): match Image/ProcessId/ProcessGuid to the launch and read **QueryName** — the malicious domain (the query fails, no resolved address — attempted lookup only).

**Answers — file downloaded via the web browser: verify in lab; folder the suspicious file was unarchived into: verify in lab; process ID of the launched phishing malware: verify in lab; malicious domain the malware tried to connect to: verify in lab.** (Do not use `invoice.zip` / `invoice.pdf.exe` — those are the room's generic Sysmon event-chain illustration, not the Case 3 evidence.)

### 6. Initial Access via USB (Task 6)

Open `USB Case\USB-Sysmon.evtx` (39 events):

1. Filter Event ID `1`: find the executable launched from a removable-drive path (parent = explorer.exe) — its full path is the answer.
2. Note its ProcessId/ProcessGuid, switch to Event ID `11`: one write drops an executable into a local public-user directory (full path); another write creates a USB-themed executable on a different drive — that drive letter is the answer (letter only, e.g. `X:`).

**Answers — USB file launched by the user: verify in lab; suspicious file dropped to disk (full path): verify in lab; other USB the malware propagated to (letter only): verify in lab.**

### 7. Conclusion (Task 7)

Recap the room. No graded answer.

## All Questions & Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | Let's begin! | No answer needed — start the lab machine |
| 2 | Which MITRE technique ID describes Initial Access via a vulnerable mail server? | `T1190` |
| 3 | Which Initial Access method relies on a user opening a malicious email attachment? | `Phishing` |
| 4 | Which user seems to be most actively brute-forced by botnets? | `Administrator` |
| 5 | Which IP managed to breach the host via RDP (Logon Type 10)? | Verify in lab — Source Network Address of the Logon Type 10 event 4624 in `RDP-Security.evtx` |
| 6 | Can you get the real Workstation Name (hostname) of the threat actor? | Verify in lab — Workstation Name from the matching Logon Type 3 event |
| 7 | Run the www.skype.com file from Phishing Case 1 — which flag do you get? | Verify in lab — run the file inside the training VM |
| 8 | From which URL does the malicious LNK (Phishing Case 2) download the next-stage malware? | Verify in lab — URL in the LNK Target field (Properties → Shortcut) |
| 9 | What is the name of the double-extension file in Phishing Case 3? | `best-cat.jpg.exe` |
| 10 | Which file did the user download via the web browser? | Verify in lab — Sysmon Event ID 11, Edge writing to Downloads in `Phishing-Sysmon.evtx` |
| 11 | In which folder did the user unarchive the suspicious file? | Verify in lab — Sysmon Event ID 11, explorer.exe writing the double-extension file |
| 12 | What is the process ID of the launched phishing malware? | Verify in lab — Sysmon Event ID 1, Image = extracted executable, ParentImage = explorer.exe |
| 13 | Which malicious domain did the malware try to connect to? | Verify in lab — Sysmon Event ID 22, match Image/ProcessId/ProcessGuid to the launch |
| 14 | Which USB file was launched by the user? | Verify in lab — Sysmon Event ID 1 in `USB-Sysmon.evtx`, executable from a removable-drive path |
| 15 | Which suspicious file did the malware drop to the disk? (full path) | Verify in lab — Sysmon Event ID 11, same ProcessId/ProcessGuid, executable in a public-user directory |
| 16 | To which other USB did the malware propagate? (letter only, e.g. X:) | Verify in lab — Sysmon Event ID 11 write by the same process on a different drive letter |
| 17 | I am ready to move on! | No answer needed — proceed to the next room |

## Key takeaways

- The two most common Windows Initial Access methods are exposed services and user-driven attacks.
- RDP Initial Access is easily detected with default authentication logs (4624/4625) — Logon Type 10 marks the RDP session, Logon Type 3 the network logon that precedes it.
- User-driven attacks are best detected by process-execution events, preferably Sysmon ones — Event IDs 1 (process creation), 11 (file creation) and 22 (DNS query) reconstruct the whole chain.
- Each Initial Access method (e.g. LNK) has unique features learned through practice — the LNK Target field, double extensions, and `.com` executables are all tells.
- Correlation is the skill: matching account, source IP, ProcessId and ProcessGuid across event types turns isolated log lines into one attack story.

## Sources

- Official room: https://tryhackme.com/room/windowsthreatdetection1
