# Introduction to SIEM

![75 Introduction to SIEM](../assets/introtosiem.jpg)

- **Room:** https://tryhackme.com/room/introtosiem
- **Difficulty:** Easy
- **Duration:** 120 min
- **Type:** SOC / blue-team fundamentals — what a SIEM is, log sources and ingestion, detection rules, and a guided alert-investigation lab
- **Creator:** Not stated on the room page
- **Official description:** "Learn the fundamentals of SIEM and explore its features and functionality."

## Learning objectives

- Understand the different types of log sources
- Identify the limitations of working with isolated logs
- Recognize the importance of a SIEM solution
- Explore the features of a SIEM solution
- Learn various types of log sources and their ingestion in the SIEM
- Understand the process behind alerting and alert analysis

## Tools used

No VM or AttackBox is needed. The room is theory plus a static, in-browser simulated SIEM dashboard (opened with the **View Site** button in Task 6) with sample events, a pre-built detection rule, and an analysis/action workflow. Splunk is used in the room's screenshots as the example SIEM (dashboard and log-ingestion options), and Windows Event Viewer is shown as the native way to inspect Windows logs before they are forwarded. The key "tools" are really the concepts: log sources, ingestion methods (agent/forwarder, syslog, manual upload, port-forwarding), parsing/normalization, correlation, and detection rules built from field–value pairs.

## Diagrams

### From scattered logs to one alert

```mermaid
flowchart LR
    A[Host-centric sources<br/>Windows / Linux endpoints,<br/>servers: file access, auth,<br/>process, registry, PowerShell] --> C[Ingestion<br/>agent / forwarder, syslog,<br/>manual upload, port-forwarding]
    B[Network-centric sources<br/>firewall, IDS/IPS, router:<br/>SSH, FTP, web, VPN,<br/>file sharing] --> C
    C --> D[Parsing + normalization<br/>raw logs broken into fields,<br/>one consistent format]
    D --> E[Correlation + detection rules<br/>field-value conditions<br/>across sources]
    E --> F[Alert + dashboard<br/>analyst investigates<br/>true vs false positive]
```

*Diagram: a SIEM's whole job is this pipeline — collect from everywhere, standardize, correlate, then alert. Diagram created for this writeup.*

### Investigating an alert

```mermaid
flowchart TD
    A[Alert triggered<br/>rule conditions matched] --> B[Open the event<br/>note UserName, HostName,<br/>process, Event ID]
    B --> C[Examine the rule<br/>which field / term matched?]
    C --> D{Real malicious<br/>activity?}
    D -->|No: False Positive| E[Tune the rule<br/>to stop repeats]
    D -->|Yes: True Positive| F[Investigate further<br/>contact asset owner]
    F --> G[Respond<br/>isolate host, block IP]
```

*Diagram: every alert ends in a verdict — tune it away if it is noise, contain it if it is real. Diagram created for this writeup.*

## Methodology

### 1. Introduction

A SIEM — **Security Information and Event Management system** — is the central platform a SOC analyst works in. Devices across a network constantly generate logs; the SIEM collects them in one place, normalizes them into a consistent format, and correlates them so related events can be seen together instead of one device at a time.

**Answer: `Security Information and Event Management system`.**

### 2. Logs Everywhere, Answers Nowhere

Log sources split into two families:

- **Host-centric** — events on the machine itself: file access, authentication attempts, process execution, registry key changes, PowerShell execution. Windows/Linux endpoints and servers generate these.
- **Network-centric** — events from hosts talking to each other or the internet: SSH connections, FTP file access, web traffic, VPN access, network file sharing. Firewalls, IDS/IPS, and routers generate these.

Working with these logs in isolation hurts in five ways: there are numerous sources producing hundreds of events per second; there is no centralization, so you would SSH/RDP into each device; individual logs give limited context (a file access looks harmless until correlated with the lateral movement that preceded it); manual analysis at that volume is impossible; and every source uses a different format.

**Answers: registry activity is `host-centric`; VPN activity is `network-centric`.**

### 3. Why SIEM?

The SIEM fixes each of those problems:

- **Centralized log collection** — agents or APIs pull logs from endpoints, servers, and firewalls into one place.
- **Normalization** — parsing breaks each raw log into fields, then normalization presents every source in one consistent format (a Windows log and a Linux log end up comparable).
- **Correlation** — events from different sources are linked. The room's example: within five minutes a user logs in via VPN from a new IP, opens shared-drive documents, runs a PowerShell script, and the system makes an outbound connection — individually fine, together a possible data-exfiltration story from compromised VPN credentials.
- **Real-time alerting** — detection rules (default ones plus analyst-written ones) fire alerts when their conditions match.
- **Dashboards and reporting** — alert highlights, failed-login lists, ingested-event counts, triggered rules, top domains, and similar summaries, with custom dashboards possible.

Threat-intel integration, long retention, and powerful search are mentioned as further features not covered in depth.

**Answer — "Read the task above.": No answer needed — checkbox.**

### 4. Log Sources and Ingestion

What the raw logs look like before ingestion:

- **Windows** — events live in Event Viewer, each activity type carrying a unique Event ID; endpoint logs are forwarded to the SIEM.
- **Linux** — common locations include `/var/log/httpd` (HTTP request/response and error logs), `/var/log/cron` (scheduled jobs), `/var/log/auth.log` and `/var/log/secure` (authentication), and `/var/log/kern` (kernel events).
- **Web server** — Apache logs commonly sit in `/var/log/apache` or `/var/log/httpd`; monitoring requests/responses is how web attacks get spotted. A sample Apache line carries source IP, timestamp, request (`GET /cgi-bin/try/ HTTP/1.0`), status code, size, and user agent — exactly the fields parsing later extracts.

Four common ingestion methods: an **agent/forwarder** installed on the endpoint (Splunk's forwarder is the example), **syslog** for real-time collection from systems like web servers and databases, **manual upload** of offline data (Splunk/ELK style), and **port-forwarding**, where the SIEM listens on a port and endpoints send data to it.

**Answer: `/var/log/httpd`.**

### 5. Alerting Process and Analysis

Detection rules are logical expressions over normalized fields. Room examples: five failed logins in 10 seconds → `Multiple Failed Login Attempts`; a success after many failures → `Successful Login After multiple Login Attempts`; any USB plug-in (if policy restricts USB); outbound traffic over 25 MB → possible exfiltration.

Two worked rule builds:

- **Log clearing** — attackers delete logs post-exploitation; Event ID **104** is generated when event logs are cleared/removed, so: `WinEventLog AND EventID = 104` → alert `Event Log Cleared`.
- **whoami execution** — process creation is Event ID **4688**, so: `WinEventLog AND EventCode = 4688 AND NewProcessName contains whoami` → alert `WHOAMI command Execution DETECTED`. This only works because normalization exposes `NewProcessName` as a field.

When an alert fires, the analyst examines the associated events and which rule conditions matched, then decides true vs false positive. A **false positive** may require tuning the rule so it stops recurring; a true positive gets further investigation, possibly contacting the asset owner, isolating the infected host, and blocking the suspicious IP.

**Answers: `104`; `False Positive`.**

### 6. Lab Work

Click **View Site** to open the static simulated SIEM (sample dashboard and events), then work the guided investigation:

1. Click **Start Suspicious Activity**. An alert fires for potential crypto-miner activity; the process behind it is `cudominer.exe`.
2. Open the event that triggered the alert and read its fields before continuing — the room explicitly tells you to note `UserName` and `HostName`. The user responsible for the process execution is `chris` (process path under that user's temp folder), and the hostname is `HR_02`.
3. Examine the detection rule: it matches Windows process-creation events (Event ID 4688) whose process name contains `miner` or `crypt`. `cudominer.exe` matched on the term `miner` — a keyword rule like this is also why renaming a malicious binary can evade naive detections.
4. Classify the event: a real miner process ran, so it is a **True Positive**, not a false alarm.
5. Choose the response action **"True Positive and isolate the host"** and save it; selecting the right action displays the flag: `THM{000_SIEM_INTRO}`.

**Answers: `cudominer.exe`; `chris`; `HR_02`; `miner`; `True Positive`; `THM{000_SIEM_INTRO}`.**

### 7. Conclusion

The room closes by pointing onward to deeper investigation rooms (Splunk/ELK investigation, incident handling, benign-alert triage).

**Answer — "Complete this room.": No answer needed — checkbox.**

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 1 | What does SIEM stand for? | `Security Information and Event Management system` |
| 2 | Is Registry-related activity host-centric or network-centric? | `host-centric` |
| 2 | Is VPN-related activity host-centric or network-centric? | `network-centric` |
| 3 | Read the task above. | No answer needed — checkbox |
| 4 | In which location within a Linux environment are HTTP logs stored? | `/var/log/httpd` |
| 5 | Which Event ID is generated when event logs are removed? | `104` |
| 5 | What type of alert may require tuning? | `False Positive` |
| 6 | After clicking on the Start Suspicious Activity button, which process caused the alert? | `cudominer.exe` |
| 6 | Find the event that caused the alert and identify the user responsible for the process execution. | `chris` |
| 6 | What is the hostname of the suspect user? | `HR_02` |
| 6 | Examine the rule and the suspicious process; which term matched the rule that caused the alert? | `miner` |
| 6 | Which option best represents the event? Choose from the following: False Positive / True Positive | `True Positive` |
| 6 | Selecting the right ACTION will display the FLAG. What is the FLAG? | `THM{000_SIEM_INTRO}` |
| 7 | Complete this room. | No answer needed — checkbox |

Note: 14 entries (7 tasks) — 2 no-answer checkboxes and 12 scored answers, all published and cross-checked, so none needed a "Verify in lab" marker. Verification: the official room page at the URL above confirms the title, description, learning objectives, every task and question in order, the host-/network-centric examples, the `/var/log/httpd` location, Event IDs 104 and 4688, and the lab instructions (including noting `UserName`/`HostName`); difficulty Easy and duration 120 min are from Bharat's completed-list card for this room (verified 2026-12-12; a secondary listing says 90 min), and the creator is left unstated rather than guessed. All 12 scored answers agree across two current walkthroughs. Conflicts in older material, resolved as shown in the table: one older walkthrough (pre-restructure task order) gives the tuning answer as "False Alarm" — the room's own text and both current walkthroughs say `False Positive`; the same older walkthrough gives the lab user as `chris.fort` and writes `True-Positive` hyphenated, while both current walkthroughs give `chris` and `True Positive` (the event's `UserName` field shows "Chris", so submit lowercase `chris`); and a very old copy of the room answers the HTTP-log question `/var/log/http` (missing the final "d") — the current room text and all current walkthroughs give `/var/log/httpd`. This room is the general SIEM-fundamentals room — not "Log Analysis with SIEM" (Splunk lab, correlation/centralisation questions) and not the Advent of Cyber "Splunk Basics - Did you SIEM?" room.

## Key takeaways

- **Host-centric vs network-centric** is the first sorting question for any log source — registry/process/auth on the box; VPN/SSH/web/firewall on the wire.
- **Isolated logs lie by omission** — volume, no centralization, thin context, and mixed formats are exactly the problems a SIEM exists to solve.
- **Parsing then normalization** — rules can only match fields (`EventCode`, `NewProcessName`) once raw logs are broken down and standardized.
- **Correlation turns trivia into a story** — new-IP VPN login + shared-drive access + PowerShell + outbound connection is an exfiltration lead only when seen together.
- **Rules are field–value logic** — `4688 + process name contains miner` caught `cudominer.exe`; Event ID 104 catches log clearing. Keyword rules are evadable by renaming, which is why tuning and richer context matter.
- **Every alert ends in a verdict** — false positives get tuned, true positives get investigated and contained (isolate the host, block the IP).

## Sources

- Official room: https://tryhackme.com/room/introtosiem
