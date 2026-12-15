# Introduction to EDR

![86 Introduction to EDR](../assets/introductiontoedrs.jpg)

- **Room:** https://tryhackme.com/room/introductiontoedrs
- **Difficulty:** Easy
- **Duration:** 60 min
- **Type:** Walkthrough — blue team / SOC, Core SOC Solutions (SOC Level 1 path), simulated EDR dashboard investigation
- **Creator:** Not stated on the room page
- **Official description:** "Learn the fundamentals of EDR and explore its features and working."

## Learning objectives

- Understand the basics of EDR and how it works.
- Differentiate EDR from traditional antivirus solutions.
- Examine the architecture of an EDR solution.
- Analyse the types of telemetry it collects from endpoints.
- Understand the detection and response capabilities of an EDR.
- Investigate a realistic alert in the EDR.

## Tools used

Browser only, working in the room's simulated/static EDR dashboard. Platforms named in the room: CrowdStrike Falcon (screenshots, including Real Time Response), Symantec EDR, SentinelOne EDR, and Microsoft Defender for Endpoint. Concepts reference MITRE ATT&CK mapping, threat-intelligence / IOC feeds, and SIEM integration. No deployable VM or terminal work is required.

## Diagrams

### EDR architecture — agents feed the console, the analyst responds

```mermaid
flowchart LR
    A[Endpoints<br/>Windows / Linux / Mac] --> B[EDR agent / sensor<br/>collects telemetry]
    B --> C[EDR console<br/>correlation + ML + threat intel]
    C --> D[SOC analyst<br/>triage: true vs false positive]
    D --> E[Response<br/>isolate / terminate / quarantine / remote shell]
    C --> F[SIEM<br/>central investigation]
```

*Diagram: telemetry flows up from endpoint agents to the console; response actions flow back down. Diagram created for this writeup.*

### The scenario antivirus misses and EDR catches

```mermaid
flowchart LR
    A[Phishing Word doc] --> B[winword.exe<br/>macro runs]
    B --> C[PowerShell<br/>obfuscated download]
    C --> D[Payload injected<br/>into svchost.exe]
    D --> E[Remote access<br/>outbound traffic]
    B -.->|unusual parent-child| F[EDR alert<br/>full attack chain]
    C -.-> F
    D -.-> F
    E -.-> F
```

*Diagram: each step looks legitimate in isolation; the parent-child chain and injection are what EDR flags. Diagram created for this writeup.*

## Methodology

### 1. Introduction

Endpoint Detection and Response (EDR) monitors, detects, and responds to advanced threats at the endpoint level. Prerequisites: basic knowledge of endpoints (Windows, Linux, Mac) and common attacks on them, and awareness of the SOC team's role.

**Answer — "I am all set!": No answer needed — checkbox.**

### 2. What is an EDR?

An EDR has three pillars:

- **Visibility** — detailed endpoint data: process, registry, and file/folder modifications, user actions, process trees, and historical data, giving complete context for every detection.
- **Detection** — signature-based plus behaviour-based detection (including fileless malware), custom IOCs, and MITRE ATT&CK mapping on detection rows.
- **Response** — isolate the endpoint, terminate a process, quarantine a file, or connect remotely, all from the console.

Caveat from the room: EDR is a host-only solution and does not detect network-level threats by itself. In the room's process-tree screenshot, `sc.exe` was spawned by `cmd.exe` — parent-child relationships are exactly the context visibility provides.

**Answers: `Visibility`; `cmd.exe`.**

### 3. Beyond the Antivirus

Airport analogy: antivirus is the **immigration check** — it compares arrivals against a known-bad list and lets everyone else through. EDR is the security officers plus CCTV inside the airport, continuously watching behaviour.

The scenario walks a six-step attack: phishing email with a macro Word document → user opens it (`winword.exe` is legitimate) → macro spawns PowerShell (unusual parent-child, flagged) → obfuscated PowerShell downloads a second-stage payload (flagged; often missed by AV) → payload is injected into the legitimate **`svchost.exe`** (EDR detects the injection; AV lacks memory-injection monitoring) → attacker gets remote access (unexpected outbound `svchost.exe` behaviour, flagged). The **Antivirus** might mark the whole activity clean; the EDR raises an alert with the full chain and response options.

**Answers: `immigration check`; `svchost.exe`; `Antivirus`.**

### 4. How an EDR works?

Architecture: endpoint **agents** (also known as **sensors**) monitor in real time and send detailed activity and detections to the central EDR console. The console correlates the data with complex logic, machine learning, and threat intelligence to form detections. The analyst then acknowledges, prioritises by severity (Critical, High, Medium, Low, Informational), investigates the file/process/network/registry context, decides true vs false positive, and responds from the console if it is a true positive. EDR sits alongside firewalls, DLP, email gateways, and IAM, integrated into the SIEM as the central investigation point.

**Answers: `Agent`; `sensor`.**

### 5. EDR Telemetry

Telemetry is the data agents collect and push to the console — the endpoint's "black box":

- **Process executions and terminations** — parent-child relationships, suspicious executables.
- **Network Connections** — C2 communication, unusual ports, exfiltration, lateral movement.
- **Command-line activity** — CMD/PowerShell, malicious or obfuscated commands.
- **File and folder modifications** — staging, ransomware, dropped malware.
- **Registry modifications** — Windows configuration settings are primarily stored in the **registry**, so changes there can mean persistence.

Individually harmless legitimate-utility actions tell a different story together; telemetry lets you reconstruct the full chain, root cause, and timeline.

**Answers: `Network Connections`; `registry`.**

### 6. Detection And Response Capabilities

Detection techniques: **behavioural detection** (e.g. `winword.exe` spawning `PowerShell.exe`), **anomaly detection** (deviation from baseline, e.g. an auto-start registry key change — context helps with false positives), **IOC Matching** (matching known malicious behaviours/indicators from threat-intel feeds, e.g. a known malicious hash), **MITRE ATT&CK mapping** (e.g. scheduled task creation → Persistence), and **machine learning** for complex, fileless, multi-stage patterns.

Response actions: isolate host, terminate process, quarantine file, remote access / RTR shell with scripts and custom actions, and artefacts collection (memory dump, event logs, folder contents, registry hives).

**Answer: `IOC Matching`.**

### 7. Investigate an alert on EDR

Open the simulated dashboard (**View Site** / **EDR Dashboard**) and triage detections by hostname. Acknowledgement and containment actions are explicitly out of scope — this is a visibility exercise.

- **DESKTOP-HR01** — `CMD.exe` launched **`cURL.exe`** to download the payload; the downloaded malware sits at `C:\Users\Public\install.exe` (a world-writable staging path).
- **WIN-ENG-LAPTOP03** — suspicious `syncsvc.exe` runs from `C:\Users\haris.khan\AppData\Local\Temp\syncsvc.exe` (Temp is a classic drop location); its process details show an exfiltration attempt to a lookalike file-sharing URL (defanged: `hxxps[://]files-wetransfer[.]com/upload/session/ab12cd34ef56/dump_2025[.]dmp`).
- **DESKTOP-DEV01** — `UpdateAgent.exe` is labelled by Threat Intel as a `Known internal IT utility tool` — the benign/false-positive contrast case: triage means clearing the known-good, not just chasing the malicious.

**Answers: `cURL.exe`; `C:\Users\Public\install.exe`; `C:\Users\haris.khan\AppData\Local\Temp\syncsvc.exe`; `https://files-wetransfer.com/upload/session/ab12cd34ef56/dump_2025.dmp`; `Known internal IT utility tool`.**

### 8. Conclusion

Recap: architecture, AV difference, telemetry, detection/response, and the simulated investigation.

**Answer — "Complete the room.": No answer needed — checkbox.**

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 1 | I am all set! | No answer needed — checkbox |
| 2 | Which feature of EDR provides a complete context for all the detections? | `Visibility` |
| 2 | Which process spawned sc.exe? | `cmd.exe` |
| 3 | In the given analogy, what presents an AV? | `immigration check` |
| 3 | Which legitimate process was hijacked by the attacker in the scenario? | `svchost.exe` |
| 3 | Which security solution might mark this activity as clean? | `Antivirus` |
| 4 | Which component of the EDR is responsible for collecting telemetry from the endpoints? | `Agent` |
| 4 | An EDR agent is also known as a? | `sensor` |
| 5 | Which telemetry data helps in detecting C2 communications? | `Network Connections` |
| 5 | Where are the configuration settings of a Windows system primarily stored? | `registry` |
| 6 | Which feature of the EDR helps you identify threats based on known malicious behaviours? | `IOC Matching` |
| 7 | Which tool was launched by CMD.exe to download the payload on DESKTOP-HR01? | `cURL.exe` |
| 7 | What is the absolute path to the downloaded malware on the DESKTOP-HR01 machine? | `C:\Users\Public\install.exe` |
| 7 | What is the absolute path to the suspicious syncsvc.exe on the WIN-ENG-LAPTOP03 machine? | `C:\Users\haris.khan\AppData\Local\Temp\syncsvc.exe` |
| 7 | On which URL was the exfiltration attempt being made on WIN-ENG-LAPTOP03? | `https://files-wetransfer.com/upload/session/ab12cd34ef56/dump_2025.dmp` |
| 7 | What was UpdateAgent.exe labelled by Threat Intel on DESKTOP-DEV01? | `Known internal IT utility tool` |
| 8 | Complete the room. | No answer needed — checkbox |

Note: 17 entries (8 tasks) — 2 no-answer checkboxes and 15 scored answers. Verification: slug `introductiontoedrs` (note the plural "edrs"), Easy, 60 min verified against Bharat's completed-list card (2026-12-15); question wording follows the official room page. Task 2–6 answers agree across three walkthroughs apart from capitalisation (`Agent`/`agent`, `Network Connections`, `IOC Matching`); Task 7 answers agree across two text walkthroughs. The only casing conflict is `cURL.exe` vs `CURL.exe` — verify in lab if exact case is required. The vendor list has been updated since older walkthroughs (OpenEDR no longer listed); the current official list is used here. Creator is not stated on the room page, so none is claimed.

## Key takeaways

- **Visibility, Detection, Response** are the three pillars — context first, then behaviour-based detection, then console-driven response.
- **AV checks identity, EDR watches behaviour.** A macro spawning PowerShell and injecting into `svchost.exe` uses legitimate processes end to end; only the chain gives it away.
- **Agents/sensors collect, the console correlates.** Process, network, command-line, file, and registry telemetry together reconstruct root cause and timeline.
- **Detection is layered** — behavioural, anomaly, IOC matching, ATT&CK mapping, and ML; no single technique covers fileless, multi-stage attacks.
- **Triage includes clearing the benign.** A threat-intel label of "known internal IT utility" is as much a triage outcome as confirming `install.exe` in `C:\Users\Public`.
- **EDR is host-only.** Pair it with network controls and feed it into the SIEM for the full picture.

## Sources

- Official room: https://tryhackme.com/room/introductiontoedrs
