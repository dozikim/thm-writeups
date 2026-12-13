# Log Analysis with SIEM

![80 Log Analysis with SIEM](../assets/loganalysiswithsiem.jpg)

- **Room:** https://tryhackme.com/room/loganalysiswithsiem
- **Difficulty:** Medium
- **Duration:** 90 min
- **Type:** SOC / blue-team lab — Splunk log analysis across Windows (Sysmon/WinEventLog), Linux (`auth.log`/`syslog`), and web access logs, with three practice investigations
- **Creator:** Not stated on the room page
- **Official description:** "Learn how SIEM solutions can be used to detect and analyse malicious behaviour."

## Learning objectives

- Discover various data sources that are ingested into a SIEM.
- Understand the importance of data correlation.
- Learn the value of Windows, Linux, Web, and Network logs during an investigation.
- Practice analysing malicious behaviour.

## Tools used

The room's own Splunk instance is the only tool needed. Start the lab machine from Task 1, wait 4–5 minutes for Splunk to launch, open the Splunk web interface from the room's lab link, and set the time range to **All Time** for every search — the datasets are historical, so a default recent window returns nothing. Each practice scenario has its own index: `index=task4` (Windows), `index=task5` (Linux), and `index=task6` (web). The worked examples in the theory use `index=winenv`, `index=linux`, and `index=*`; the room warns those example events are **not** in your Splunk instance, which only holds the practice-task logs. Suggested prerequisites are Introduction to SIEM, Windows Logging Capabilities, Cyber Kill Chain, and Sysmon.

## Diagrams

### Why a SIEM beats checking each system by hand

```mermaid
flowchart LR
    A[Host-based sources<br/>workstations, servers<br/>WinEventLog, Sysmon,<br/>auth.log, syslog] --> D[Centralisation<br/>all logs in one<br/>searchable place]
    B[Network-based sources<br/>firewall, router,<br/>IDS / IPS] --> D
    C[Web-based sources<br/>Apache / Nginx<br/>access + error logs] --> D
    D --> E[Normalisation<br/>JSON, XML, plain text<br/>into one format]
    E --> F[Correlation<br/>link events across<br/>sources into a story]
    F --> G[Analyst verdict<br/>malicious or noise,<br/>with history to check]
```

*Diagram: centralisation puts the logs together, normalisation makes them comparable, and correlation turns separate events into one investigation. Diagram created for this writeup.*

### The three practice investigations

```mermaid
flowchart TD
    A[Windows index=task4<br/>WIN-105, port 5678] --> A1[Sysmon EventCode 3<br/>destination IP + process]
    A1 --> A2[EventCode 1 Hashes<br/>MD5 of the process]
    A2 --> A3[schtasks /create<br/>persistence task name]
    B[Linux index=task5<br/>remote-ssh account] --> B1[useradd timestamp]
    B1 --> B2[Who escalated to root,<br/>from which IP,<br/>after how many failures?]
    B2 --> B3[syslog cron<br/>persistence port]
    C[Web index=task6<br/>traffic spike] --> C1[Top uri_path + clientip]
    C1 --> C2[Classify activity,<br/>name the tool<br/>from the user-agent]
```

*Diagram: each scenario starts from one alert and pivots — connection to process to persistence, account to escalation to cron, spike to endpoint to tool. Diagram created for this writeup.*

## Methodology

### 1. Introduction

A modern SOC analyst has to use a SIEM to analyse and correlate logs, quickly identify malicious activity and compromised assets, and understand what each data source adds to the picture. Start the lab machine here so Splunk is ready by the practice tasks, and remember the **All Time** range for every search.

**Answer — "Let's go!": No answer needed — checkbox.**

### 2. Benefits of SIEM for Analysts

Three benefits carry the room:

- **Centralisation** — logs from network devices, cloud services, identity providers, endpoints, and more are gathered in one place, so the analyst does not switch between systems mid-investigation. The room contrasts Ted, who investigates IPS and endpoint alerts from one SIEM, with Emily, who logs into the IPS and EDR separately and spends her time just collecting data.
- **Correlation** — linking separate events into a complete picture. An IDS alert about internal network discovery may carry only the scanning host's IP; correlating it with Windows Event Logs or Sysmon adds who performed the activity, where, and possibly which tool was used.
- **Historical events** — past logs let you check whether an unusual login location or IP has been seen before, which separates a pattern from a one-off.

Visualisation, detection rules, and automation are named as further benefits covered only partially.

**Answers: `Correlation`; `Centralisation`.**

### 3. Log Sources Overview

Log sources group into three families in this room (cloud platforms such as AWS/Azure, identity providers such as Entra ID, and third-party applications are mentioned but out of scope):

- **Host-based** — workstations and servers (web, SQL, DNS, and similar). Nearly every attack involves a host, so this data is invaluable; it is also the source that can show a malicious script executing.
- **Network-based** — firewalls, routers, IDS/IPS: visibility into how devices communicate with each other, and strong correlation material.
- **Web-based** — the organisation's web application and server logs; attackers often enter through web vulnerabilities, so this needs daily monitoring.

Two pitfalls sit on top of the sources. **Time**: sources record time in different time zones (UTC, local, or none), and your local time can differ from the SIEM's — the room's example has an analyst in UTC-2 reading logs normalised to UTC+2, so 5 PM local appears as 9 PM in Splunk without anything being ingested late. **Normalisation**: logs arrive as JSON, XML, or plain text with different field names and structures; normalisation converts them into a single consistent structure so searching, filtering, and linking work the same way for every source.

**Answers: `Normalisation`; `Host-Based`.**

### 4. Windows Logs

Two Windows sources matter here: **WinEventLogs** (built in) and **Sysmon** (installed and configured separately). Together they give clear visibility.

**Sysmon examples (theory, `index=winenv`).** Process creation is EventCode 1, so an encoded PowerShell hunt looks like:

```spl
index=winenv EventCode=1 *powershell* AND *EncodedCommand*
| table _time ComputerName ParentUser ParentImage ParentCommandLine Image CommandLine
```

In the example, a malicious `update_config.js` in `C:\Users\Public` on WINHOST05 made cmd.exe launch PowerShell with an encoded command. Network connections are EventCode 3:

```spl
index=winenv EventCode=3 ComputerName=WINHOST05
| table _time ComputerName Image SourceIp SourcePort DestinationIp DestinationPort Protocol
```

That surfaces `PPn423.exe` from the Temp folder connecting to `83.222.191.2` on the unusual port 9999 — an IP worth checking on threat-intelligence platforms.

**WinEventLog examples.** Windows has over 200 log channels beyond Security, System, and Application. Security logs cover authentication, account creation/modification, file and registry access, process execution, restarts, log clearing, and policy changes. Account creation (4720) and enablement (4722) hunt for a persistence account:

```spl
index=winenv EventCode=4720 OR EventCode=4722
| table _time EventCode ComputerName Subject_Account_Name Target_Account_Name New_Account_Account_Name Keywords
```

The example shows a backup account created and enabled by ted-admin on WINHOST05. System logs record OS and core-service events and are a good place to spot persistence or privilege escalation via services — 7045 (service created) and 7036 (service started/stopped):

```spl
index=winenv EventCode=7045 OR EventCode=7036 ComputerName=WINHOST05
| table _time EventCode ComputerName Service_Name Service_Account Service_File_Name Message
```

There, a "User Updates" service launches `RNSfnsjdf.exe` from Temp as SYSTEM — likely privilege escalation, since the attacker previously only had ted-admin.

**Practice scenario (`index=task4`).** Alert: a suspicious network connection on port 5678 from host WIN-105. Filter the connection event directly on the port (Sysmon EventCode 3 carries the process in `Image`):

```spl
index=task4 ComputerName=WIN-105 DestinationPort=5678
| table _time ComputerName User EventCode Image SourceIp SourcePort DestinationIp DestinationPort
```

One event comes back: the connection was established with `10.10.114.80`, and the process that initiated it was `SharePoInt.exe` — a typosquat of the legitimate `SharePoint.exe` (capital I where the lowercase l belongs), running from `C:\Windows\Temp\`. For its MD5, pivot to the process-creation event and read the `Hashes` field in the raw event (a tabled `MD5` column may come back empty if field extraction misses it):

```spl
index=task4 EventCode=1 Image="*SharePoInt.exe"
| table _time ComputerName User EventCode Image CommandLine Hashes
```

The MD5 is `770D14FFA142F09730B415506249E7D1`. A payload in Temp usually wants to survive a reboot, so hunt the persistence mechanism — scheduled-task creation:

```spl
index=task4 "schtasks /create"
```

The command registers a task named `Office365 Install` (on logon, running the same Temp executable) — another name chosen to blend into normal admin noise.

**Answers: `10.10.114.80`; `SharePoInt.exe`; `770D14FFA142F09730B415506249E7D1`; `Office365 Install`.**

### 5. Linux Logs

Two sources anchor Linux analysis: **`auth.log`** (authentication, logins, sudo — for failed logins, unauthorised access, privilege escalation) and **`syslog`** (general system events, service restarts, cron jobs, background processes — for timelines and persistence). auditd and osquery are named as common real-world additions, out of scope here.

**Authentication examples (theory, `index=linux`).** For an unusual SSH login to the ubuntu user, pull accepted and failed attempts together:

```spl
index=linux source="auth.log" *ubuntu* process=sshd
| search "Accepted password" OR "Failed password"
```

The example shows 97 events ending in successful logins — likely a successful brute force to escalate to L2. For privilege escalation, search `su` activity in time order:

```spl
index=linux source="auth.log" *su*
| sort + _time
```

That shows the attacker reaching root, though `auth.log` alone cannot say exactly how.

**System-log example.** For cron-based persistence, search syslog for cron lines running interpreters or shells:

```spl
index=linux sourcetype=syslog ("CRON" OR "cron")
| search ("python" OR "perl" OR "ruby" OR ".sh" OR "bash" OR "nc")
```

The example finds `pnr5433sw.sh` in `/tmp` run by cron every 5 minutes, plus a Perl reverse shell to `10.10.101.12` on port 9999.

**Practice scenario (`index=task5`).** Alert: possible persistence through a new `remote-ssh` user on an Ubuntu server. Start from the account creation itself:

```spl
index=task5 useradd remote-ssh
```

The creation timestamp is `2025-08-12 09:52:57`. A rogue account needs root first, so check who escalated beforehand — sudo/root-session activity in the same index:

```spl
index=task5
| search sudo
```

The user who successfully escalated to root was `jack-brown`. Pivot to that user's SSH logins for the source:

```spl
index=task5 source="auth.log" "Accepted password" jack-brown
| table _time user clientip
```

He successfully logged in from `10.14.94.82`. Count the failures before that success (ignore any "message repeated" summary lines so attempts are not double-counted):

```spl
index=task5
| search "Failed password for jack-brown"
```

There were `4` failed login attempts — fast, consecutive failures from the same source right before a success reads as targeted password guessing, not a typo. Finally, check whether persistence was also automated through cron/syslog:

```spl
index=task5 sourcetype=syslog ("CRON" OR "cron")
```

A root cron job runs a Python reverse shell connecting out on port `7654` — a scheduled interactive shell for the attacker, on top of the rogue account.

**Answers: `2025-08-12 09:52:57`; `jack-brown`; `10.14.94.82`; `4`; `7654`.**

### 6. Web Application Logs

Web servers (Apache, Nginx, and similar) send **access logs** — requests to website resources, where scanning, DDoS, web attacks, and web shells show up — and **error logs**, useful for failures and issues. Three worked detections:

**Brute force.** Filter POSTs to the login page, bin into 5-minute windows, group by `clientip`, and threshold the count:

```spl
index=* method=POST uri_path="/wp-login.php"
| bin _time span=5m
| stats values(referer_domain) as referer_domain values(status) as status values(useragent) as UserAgent values(uri_path) as uri_path count by clientip _time
| where count > 25
| table referer_domain clientip UserAgent uri_path count status
```

The example catches `167.172.41.141` making 160 requests to `wp-login.php`, with **Hydra** in the User-Agent. (Those example values are from the theory dataset, not the practice index.)

**Possible web shell.** Search successful (status 200) requests to script/executable extensions with both POST and GET activity, grouped by domain:

```spl
index=*
| search status=200 AND uri_path IN(*.php, *.phtm, *.asp, *.aspx, *.jsp, *.exe) AND (method=POST AND method=GET)
| stats values(status) as status values(useragent) as UserAgent values(method) as method values(uri) as uri values(clientip) as clientip count by referer_domain
| where count > 2
| table referer_domain count method status clientip UserAgent uri
```

Among the URIs, `505.php` stands out as a possible web shell needing a closer look.

**DDoS.** Status 503 can mean an overloaded server; bin into 10-minute windows and threshold hard:

```spl
index=* status=503
| bin _time span=10m
| stats values(referer_domain) as referer_domain values(status) as status values(useragent) as UserAgent values(uri_path) as uri_path count by clientip _time
| where count > 100000
| table _time referer_domain clientip UserAgent uri_path count status
```

The example shows over 1.5 million requests in 10 minutes — a confirmed DDoS pattern.

**Practice scenario (`index=task6`).** Alert: a spike in activity on the web server. Rank the fields — top `uri_path`, top `clientip`, then inspect a matching event's method and user-agent:

```spl
index=task6
| stats count by uri_path
| sort - count
```

```spl
index=task6
| stats count by clientip
| sort - count
```

The URI path with the highest number of requests is `wp-login.php` (the field value displays with its leading slash, `/wp-login.php`), and the source of the activity is `10.10.243.134`. Repeated POST submissions concentrated on the WordPress login page classify the activity as `brute-force`, and the user-agent names the tool plainly: `wpscan` (WPScan, which does not hide its identity by default).

**Answers: `wp-login.php`; `10.10.243.134`; `brute-force`; `wpscan`.**

### 7. Conclusion

The room closes on the value of SIEM during log analysis, using Splunk queries to detect malicious behaviour, and the processes of log correlation and normalisation.

**Answer — "Good work!": No answer needed — checkbox.**

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 1 | Let's go! | No answer needed — checkbox |
| 2 | What is the process of linking data from multiple sources to identify relationships between individual events called? | `Correlation` |
| 2 | What is the process of collecting and storing log data from multiple systems and sources into a single, unified location for easier analysis called? | `Centralisation` |
| 3 | What is the process of converting logs from different formats into a single format for easier analysis in a SIEM? | `Normalisation` |
| 3 | Which log source type can be used to detect the execution of a malicious script? | `Host-Based` |
| 4 | Which IP address was the connection established with? | `10.10.114.80` |
| 4 | Which process initiated this suspicious connection? | `SharePoInt.exe` |
| 4 | What is the MD5 hash of the malicious process from the previous question? | `770D14FFA142F09730B415506249E7D1` |
| 4 | What is the name of the scheduled task that was created on the system? | `Office365 Install` |
| 5 | What was the timestamp of the remote-ssh account creation? (Answer Format Example: 2025-01-15 12:30:45) | `2025-08-12 09:52:57` |
| 5 | Which user successfully escalated their privileges to root prior to the action from the first question? | `jack-brown` |
| 5 | From which IP address did the user from the previous question successfully log in to the system? | `10.14.94.82` |
| 5 | How many failed login attempts occurred prior to this successful login? | `4` |
| 5 | Which port is the persistence mechanism configured to connect to? | `7654` |
| 6 | Which URI path had the highest number of requests? | `wp-login.php` |
| 6 | Which IP address was the source of the activity? | `10.10.243.134` |
| 6 | How can this activity be classified? | `brute-force` |
| 6 | Which tool did the threat actor use? | `wpscan` |
| 7 | Good work! | No answer needed — checkbox |

Note: 19 entries (7 tasks) — 2 no-answer checkboxes and 17 scored answers, all published and cross-checked, so none needed a "Verify in lab" marker. Verification: the official room page at the URL above confirms the title, description, learning objectives, prerequisites, lab setup (Splunk, All Time range, per-task indexes), every task and question in order, and all theory examples and queries quoted in the methodology; the fetched room text does not state a difficulty, duration, or creator, so the creator field says so; difficulty Medium, duration 90 min, and the slug `loganalysiswithsiem` are verified against Bharat's completed-list card (2026-12-13). All 13 practice-scenario answers (Tasks 4–6) agree across two independent walkthroughs, and the 4 theory answers (Tasks 2–3) follow the room's own headings and text. Format details resolved as shown in the table: the Task 5 timestamp is given to the second (`2025-08-12 09:52:57`, matching the room's format example; the raw event carries milliseconds), the Task 6 URI is submitted as `wp-login.php` although the `uri_path` field displays `/wp-login.php`, and the tool is submitted lowercase as `wpscan` although the user-agent reads WPScan with a version. The failed-login count of `4` comes from counting distinct "Failed password" events for jack-brown before the success and ignoring "message repeated" summary lines. This room is the hands-on Splunk log-analysis room (correlation/centralisation/normalisation plus Windows, Linux, and web practice indexes) — not "Introduction to SIEM" (the general fundamentals room with the simulated dashboard, listed here as a prerequisite) and not the Advent of Cyber "Splunk Basics - Did you SIEM?" room.

## Key takeaways

- **Centralisation, normalisation, correlation** are the three moves that make a SIEM useful — one place to search, one format to search in, and links between events that no single source shows alone.
- **Know which source answers which question** — host-based logs show script/process execution, network logs show who talked to whom, web access logs show scanning, brute force, shells, and DDoS.
- **Mind the clock** — mixed time zones (and a SIEM normalised to a different zone than yours) can shift events by hours without anything being late; check the zone before building a timeline.
- **Pivot from the alert's one hard fact** — a port (5678) led to a process, its hash, and its scheduled task; an account name (`remote-ssh`) led backwards to escalation, source IP, and failure count, and forwards to a cron shell.
- **Read the raw event when fields fail** — the MD5 lived in Sysmon's `Hashes` field even when a tabled `MD5` column extracted as empty; field extraction gaps are not evidence of absence.
- **Names are camouflage** — `SharePoInt.exe` (capital I for lowercase l) and an `Office365 Install` task are chosen to survive a quick visual scan; check paths (Temp), parents, and hashes, not just names.
- **Failures-then-success is the brute-force signature** — on Linux (4 failures then a login) and on the web (hundreds of POSTs to `wp-login.php` from one IP with a scanner user-agent) alike; volume, concentration, and the user-agent classify the activity.

## Sources

- Official room: https://tryhackme.com/room/loganalysiswithsiem
