# File and Hash Threat Intel

![26 File and Hash Threat Intel](../assets/file-and-hash-threat-intel.jpg)

- **Room:** https://tryhackme.com/room/fileandhashthreatintel
- **Difficulty:** —
- **Type:** Guided SOC lab — Windows VM with the offline TryDetectThis threat-intel tool, 6 tasks with 20 questions
- **Creator:** Not stated on the room page
- **Official description:** "This room seeks to teach on enriching file and hash artefacts using threat intelligence."

## Learning objectives

- Interpret suspicious filepaths and filenames using heuristics
- Generate and validate file hashes
- Leverage VirusTotal and MalwareBazaar to enrich newly observed binaries
- Extract behaviour from sandbox telemetry and map it to MITRE ATT&CK

## Tools used

Windows PowerShell / Command Prompt, `certutil`, `Get-FileHash`, `sha256sum`, VirusTotal, MalwareBazaar, Hybrid Analysis, TryDetectThis (offline threat-intel tool on the lab VM), MITRE ATT&CK

## Diagrams

### The SOC triage pipeline — file and hash intel is the enrich step

```mermaid
flowchart LR
    A[EDR alert\nsuspicious binary] --> B[Verify\nfilename + path heuristics]
    B --> C[Enrich\nSHA256 hash → VirusTotal\n/ MalwareBazaar]
    C --> D[Enrich\nsandbox report → behaviour\n+ ATT&CK mapping]
    D --> E[Decide\nbait, benign, or malicious]
```

*Diagram: every alert follows verify, enrich, decide — this room lives in the enrich phase. Diagram created for this writeup.*

### One hash pivots into every enrichment source

```mermaid
flowchart TD
    A[SHA256 hash\nof the sample] --> B[VirusTotal\nthreat label + first submission]
    A --> C[MalwareBazaar\nvendor verdicts]
    A --> D[Hybrid Analysis\ntags + process tree\n+ dropped files + strings]
    B --> E[TryDetectThis\nall of the above, offline]
    C --> E
    D --> E
    E --> F[ATT&CK technique\n+ triage verdict]
```

*Diagram: the hash is the immutable pivot — filenames change, hashes do not. TryDetectThis ingests the VirusTotal, MalwareBazaar and Hybrid Analysis data so the room works offline. Diagram created for this writeup.*

## Methodology

### 1. Start the lab and read the scenario

Start the **Lab Machine** from the room page and wait for the Windows desktop in split view (about 2 minutes). The scenario: it is a Monday in April, "Try Daily" is preparing a release, and the EDR has flagged several binaries on workstations. You are the L1 analyst, shadowing an L2 mentor, with 60 minutes to show whether the files are bait, benign, or malicious.

On the Desktop you will find:

- **CTI Files** — the folder of case files to triage
- **TryDetectThis** — a desktop shortcut (also at `http://TryDetectThis.thm:8080`) to the offline threat-intel tool. Because live threat-intel data changes, the room ships all the data it needs in TryDetectThis — use it for every question, even when VirusTotal is reachable, if the live data does not match the answer format.

### 2. Spot the suspicious filename (Task 2)

Open **CTI Files** in File Explorer and turn on **View → File name extensions** — Windows hides extensions by default, which is exactly what the double-extension trick relies on. The room teaches four filename heuristic indicators:

- **Double extensions** — `invoice.pdf.exe` looks like a document but is an executable
- **System binary impersonation** — `scvhost.exe` abuses familiarity with real system processes
- **High-entropy strings** — `jh8F21.exe` suggests automated packing or polymorphic generation
- **Masquerading** — `backup-2300.exe` blends in with routine files

One file in the folder shows one of these indicators: it displays as `payroll.pdf` with a PDF icon, but with extensions visible it is `payroll.pdf.exe` — a document name hiding an executable.

**Answer — file and indicator: `payroll.pdf, Double extensions`**

A filename is only a triage clue, not a verdict — the hash and sandbox reports in the next tasks provide the stronger evidence.

### 3. Hash bl0gger.exe and enrich it (Task 3)

Hashes tie a file back to the same binary no matter how often attackers rename it. Hash the first sample without launching it — open PowerShell from File Explorer's address bar (type `powershell`, press Enter) inside the `CTI Files` folder:

```powershell
Get-FileHash .\bl0gger.exe -Algorithm SHA256
```

```cmd
:: Command Prompt alternative:
certutil -hashfile bl0gger.exe SHA256
```

```bash
# Linux equivalent:
sha256sum bl0gger.exe
```

**Answer — SHA256 of bl0gger.exe: `2672b6688d7b32a90f9153d2ff607d6801e6cbde61f509ed36d0450745998d58`**

Store hashes in lowercase to avoid needless differences, and remember that any single byte change produces a completely different hash.

Paste the hash into TryDetectThis (desktop shortcut) and open the matching file report — confirm the report's filename/SHA256 matches the file you hashed, so you do not mix up similarly named samples. The report's vendor detections and family classification give the threat label:

**Answer — threat classification label: `trojan.graftor/flystudio`**

For the first-submission question, read the report's **Submitted** timestamp and convert the displayed ISO UTC form to the room's `YYYY-MM-DD HH:MM:SS` format (replace `T` with a space, drop the trailing `Z`). Do not substitute the **Analyzed** or **ITW** (in the wild) timestamps — the labels describe different events.

**Answer — first submitted: `2025-05-15 12:03:49`**

Now hash the second named sample the same way:

```powershell
Get-FileHash .\Morse-Code-Analyzer.exe -Algorithm SHA256
```

**SHA256 of Morse-Code-Analyzer.exe: `1f8806869616c18cbae9ffcf581c0428915d32fb70119df16d08078d92d1a5e3`**

Search that hash in TryDetectThis. In **Vendor Analysis → MalwareBazaar intelligence**, find the vendor whose verdict is non-malicious:

**Answer — vendor classifying Morse-Code-Analyzer as non-malicious: `CyberFortress`**

A single benign verdict does not make a file safe — it is one vendor's opinion against the rest of the report. Then, in the same file's **Behavioral Analysis → Technique Mapping**, find the technique marked for both **Persistence** and **Privilege Escalation**:

**Answer — MITRE technique: `DLL Side-Loading`**

### 4. Read the sandbox report for bl0gger.exe (Task 4)

Static properties (hashes, strings, sections) tell you identity; to understand impact you detonate the file in a sandbox — a disposable, instrumented VM that captures every process, registry write and network packet. Hybrid Analysis focuses on behaviour trees and a clean MITRE ATT&CK heatmap; Joe Sandbox goes deeper into system calls, strings and memory dumps. TryDetectThis has the Hybrid Analysis report for bl0gger.exe already ingested — search the same hash (`2672b6688d7b32a90f9153d2ff607d6801e6cbde61f509ed36d0450745998d58`) and open **Sandbox Analysis**.

**Tags** — in the sandbox summary / classification tags:

**Answer — Hybrid Analysis tags: `BlackMoon, Discovery, windows-server-utility`**

**Stealth command line** — in **Sandbox Analysis → Command Execution / Process Tree**. This command quietly installs a helper component without popups or noise; record it, do not run it:

**Answer — stealth command line: `regsvr32 %WINDIR%\Media\ActiveX.ocx /s`**

**Spawned process** — follow the branch from the analysed file in the **Process Tree**:

**Answer — other process spawned: `werfault.exe`**

**payroll.pdf masquerade** — go back to PowerShell and hash the payroll file, using the full filename as shown in your folder (extensions visible):

```powershell
Get-FileHash .\payroll.pdf.exe -Algorithm SHA256
```

**SHA256 of payroll.pdf.exe: `d202ed020ed8e36bd8a0f5b571a19d386c12abecb2a28c989d50bbf92c78f54e`**

Search that hash in TryDetectThis and open **Sandbox Analysis → Impersonation Behavior**. The report shows which known Windows file the sample imitates — preserve its actual extension, because an executable and a DLL with a similar base name are different answers:

**Answer — payroll.pdf masquerades as: `svchost.dll`**

> Caveat: an August 2025 walkthrough of the pre-TryDetectThis version of this room gives `svchost.exe` here. The current room's TryDetectThis impersonation-behavior section shows `svchost.dll`, and a November 2026 walkthrough confirms it — verify the extension in the report before submitting.

**Associated URL** — in the same file's **Sandbox Analysis → Network Indicators**:

**Answer — associated URL: `hxxp://121.182.174.27:3000/server.exe`**

The URL is shown defanged (`hxxp` instead of `http`) — keep that form for the room field, and do not browse to the address.

**Extracted strings** — in the payroll sample's **Sandbox Analysis → Extracted Strings** summary, read the total count (not the number of rows visible in a scrolled table):

**Answer — extracted strings: `454`**

Sandboxing has limits worth remembering: malware can detect sandboxes and stay quiet (false negatives), most sandboxes stop after 2–5 minutes so multi-stage or time-delayed malware may not fully execute, encrypted traffic is a blind spot, and fileless / living-off-the-land malware never touches disk.

### 5. Investigate the challenge sample (Task 5)

The final task is a solo investigation of a suspected file, **Challenge.bin.sample**, in the `CTI Files` folder. Hash it without executing it:

```powershell
Get-FileHash .\Challenge.bin.sample -Algorithm SHA256
```

**Answer — SHA256 of Challenge.bin.sample: `43b0ac119ff957bb209d86ec206ea1ec3c51dd87bebf7b4a649c7e6c7f3756e7`**

Paste the hash into TryDetectThis and verify the SHA256 in **File Overview** before taking any other value from the page. Read the report's family/classification labels in their displayed order:

**Answer — family labels: `akira, filecryptor`**

The sample is Akira ransomware. For the submission timestamp, compare the report's three timestamp fields — **ITW** (in the wild), **Submitted**, and **Analyzed** are three different events. The room asks when the file was submitted to TryDetectThis, so take the **Submitted** value and format it as `YYYY-MM-DD HH:MM:SS`:

**Answer — submitted to TryDetectThis: Verify in lab — in TryDetectThis, search hash `43b0ac119ff957bb209d86ec206ea1ec3c51dd87bebf7b4a649c7e6c7f3756e7`, open the report and read the `Submitted` timestamp (convert ISO UTC by replacing `T` with a space and dropping the trailing `Z`). Do NOT use the `ITW` value `2024-10-30 17:17:24` — the checker rejects it.**

In **Sandbox Analysis → Dropped Files**, find the text file written during execution:

**Answer — dropped text file: `akira_readme.txt`**

In **Sandbox Analysis → Command Execution**, read the PowerShell command that acts on shadow copies — copy the full command line, including the pipeline. Treat it as report evidence, not a command to execute in the lab:

**Answer — PowerShell command: `Get-WmiObject Win32_Shadowcopy | Remove-WmiObject`**

Deleting shadow copies is a classic ransomware step: it removes the victim's backups so the encrypted files cannot be restored for free. In **Sandbox Analysis → Technique Mapping**, find the technique linked to that shadow-copy action:

**Answer — MITRE ATT&CK ID: `T1490`** (Inhibit System Recovery)

### 6. Conclusion (Task 6)

Read the conclusion and complete its acknowledgement. Confirm every assessed field shows **Correct Answer** and the room progress reads **100%**.

## All Questions & Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | Dive into file threat intelligence. | No answer needed — read the introduction and start the lab machine |
| 2 | One of the files included in the `CTI Files` folder on the Desktop shows one of the indicators mentioned. Can you identify the file and the indicator? (Answer: file, property) | `payroll.pdf, Double extensions` |
| 3 | What is the SHA256 hash of the file bl0gger? | `2672b6688d7b32a90f9153d2ff607d6801e6cbde61f509ed36d0450745998d58` |
| 4 | What is the threat classification label used to identify the malicious file? | `trojan.graftor/flystudio` |
| 5 | When was the file first submitted for analysis? (Answer format: YYYY-MM-DD HH:MM:SS) | `2025-05-15 12:03:49` |
| 6 | Which vendor classified the Morse-Code-Analyzer file as non-malicious? | `CyberFortress` |
| 7 | What MITRE technique has been flagged for persistence and privilege escalation for the Morse-Code-Analyzer file? | `DLL Side-Loading` |
| 8 | What tags are used to identify the bl0gger.exe malicious file on Hybrid Analysis? (Answer: Tag1, Tag2, Tag3) | `BlackMoon, Discovery, windows-server-utility` |
| 9 | What was the stealth command line executed from the file? | `regsvr32 %WINDIR%\Media\ActiveX.ocx /s` |
| 10 | Which other process was spawned according to the process tree? | `werfault.exe` |
| 11 | Analyze the payroll.pdf file located in the `CTI Files` folder. Which known Windows file is payroll.pdf masquerading as? | `svchost.dll` |
| 12 | What associated URL is linked to the file? | `hxxp://121.182.174.27:3000/server.exe` |
| 13 | How many extracted strings were identified from the sandbox analysis of the file? | `454` |
| 14 | What is the SHA256 hash of the file? (Challenge.bin.sample) | `43b0ac119ff957bb209d86ec206ea1ec3c51dd87bebf7b4a649c7e6c7f3756e7` |
| 15 | What family labels are assigned to the file? | `akira, filecryptor` |
| 16 | When was the file submitted to TryDetectThis? (Answer Format: YYYY-MM-DD HH:MM:SS) | Verify in lab — read the `Submitted` timestamp in the TryDetectThis report for hash `43b0ac119ff957bb209d86ec206ea1ec3c51dd87bebf7b4a649c7e6c7f3756e7` (not `ITW`, not `Analyzed`); do NOT use the ITW value `2024-10-30 17:17:24`, which the checker rejects |
| 17 | Name the text file dropped during the execution of the malicious file. | `akira_readme.txt` |
| 18 | What PowerShell command is observed to be executed? | `Get-WmiObject Win32_Shadowcopy \| Remove-WmiObject` |
| 19 | What MITRE ATT&CK ID is associated with the actions of the command? | `T1490` |
| 20 | I am ready to continue with more threat intelligence! | No answer needed — acknowledgement checkbox |

Supporting hashes (steps, not graded questions): Morse-Code-Analyzer.exe SHA256 `1f8806869616c18cbae9ffcf581c0428915d32fb70119df16d08078d92d1a5e3`; payroll.pdf.exe SHA256 `d202ed020ed8e36bd8a0f5b571a19d386c12abecb2a28c989d50bbf92c78f54e`.

## Key takeaways

- Verify, enrich, decide: file and hash intelligence is the enrich phase of SOC triage — a lone path or hash becomes context (malicious, benign, or bait) only after enrichment.
- Filenames are the earliest, weakest clue: double extensions, system-binary impersonation, high-entropy names and masquerading flag files for investigation, but they never prove maliciousness on their own.
- The hash is the immutable pivot: attackers rename files constantly, but the SHA256 stays the same, so one hash unlocks VirusTotal labels, MalwareBazaar vendor verdicts and Hybrid Analysis sandbox behaviour.
- Read the right timestamp: a report carries Submitted, Analyzed and ITW (in the wild) timestamps for different events — using the wrong one fails the check even when the value itself is real.
- One benign vendor verdict does not clear a file: Morse-Code-Analyzer was called non-malicious by CyberFortress while the rest of the report flagged persistence behaviour.
- Sandbox behaviour closes the story: the process tree, stealth command lines, dropped files and shadow-copy deletion turn a suspicious hash into an attack narrative — bl0gger.exe's regsvr32 execution and the Akira sample's `T1490` shadow-copy wipe map cleanly to MITRE ATT&CK.
- Sandbox evidence has limits: evasion, 2–5 minute execution windows, encrypted traffic and fileless techniques can all produce false negatives, so corroborate before claiming the same actions happened on an endpoint.

## Sources

- Official room: https://tryhackme.com/room/fileandhashthreatintel
