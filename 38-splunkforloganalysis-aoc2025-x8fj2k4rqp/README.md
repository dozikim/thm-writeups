# Splunk Basics - Did you SIEM?

![38 Splunk Basics - Did you SIEM?](../assets/splunkforloganalysis-aoc2025-x8fj2k4rqp.jpg)

- **Room:** https://tryhackme.com/room/splunkforloganalysis-aoc2025-x8fj2k4rqp
- **Difficulty:** Easy
- **Type:** Advent of Cyber 2025 Day 3 — SIEM log-analysis investigation in Splunk; deployable Splunk lab machine accessed from the browser, no terminal needed
- **Creator:** Not stated on the room page
- **Official description:** "Learn how to ingest and parse custom log data using Splunk."

## Learning objectives

- Ingest and interpret custom log data in Splunk
- Create and apply custom field extractions
- Use Search Processing Language (SPL) to filter and refine search results
- Conduct an investigation within Splunk to uncover key insights

## Tools used

Splunk (Search & Reporting app, Search Processing Language), web browser — no exploit tooling is needed for this room

## Diagrams

### The investigation at a glance

```mermaid
flowchart TD
    A[Start Splunk machine\n2 datasets pre-ingested] --> B[Initial triage\nindex=main sourcetype=web_traffic]
    B --> C[Visualize timeline\ntimechart span=1d count]
    C --> D[Filter out legit browsers\nuser_agent != Mozilla/Chrome/Safari/Firefox]
    D --> E[Attacker IP identified\n198.51.100.55]
    E --> F[Trace the attack chain\nrecon -> enumeration -> SQLi -> exfiltration -> RCE]
    F --> G[Correlate firewall logs\nC2 contact + bytes exfiltrated]
    G --> H[Attack reconstructed\nransomware staged, C2 confirmed]
```

*Diagram: the investigation runs from broad triage (all 17,172 web events) down to one attacker IP, then rebuilds the attack stage by stage and confirms it in the firewall logs. Diagram created for this writeup.*

### The attack chain reconstructed from the logs

```mermaid
flowchart LR
    subgraph Web["web_traffic — 17,172 events"]
        R[Recon\ncurl/wget probe\n/.env, phpinfo, .git]
        E[Enumeration\npath traversal ../../\nopen redirect]
        S[SQL injection\nsqlmap + Havij\nSLEEP(5), 504s]
        X[Exfiltration\nbackup.zip\nlogs.tar.gz]
        P[RCE\nshell.php?cmd=\n./bunnylock.bin]
        R --> E --> S --> X --> P
    end
    subgraph FW["firewall_logs"]
        C[C2 contact\nsrc 10.10.1.5 -> 198.51.100.55\nALLOWED, reason=C2_CONTACT]
        B[126,167 bytes\nexfiltrated]
        C --> B
    end
    P --> C
```

*Diagram: web logs show the attack progressing from recon to ransomware staging, and the firewall logs confirm the post-exploitation C2 channel and the volume exfiltrated. Diagram created for this writeup.*

## Methodology

The story: it is almost Christmas in Wareville, and The Best Festival Company (TBFC) is preparing for SOCMAS when the SOC dashboard flashes red — a ransom message from **King Malhare**, ruler of HopSec Island, who wants to turn Christmas into "EAST-mas". His Bandit Bunnies are attacking TBFC's systems, McSkidy is missing, and the SOC team must use Splunk to find how the ransomware got in.

### 1. Start the machine and open Splunk

Click **"Start Machine"** and wait 2–3 minutes for it to boot. The room gives you a Splunk URL (a reverse-proxy address unique to your deployment) — open it in the browser. If you get a **502** error, the Splunk instance is still starting; wait and retry.

**Answer — Task 1 ("I successfully have access to the Splunk instance!") has no graded answer.**

### 2. Explore the pre-ingested logs

In the Splunk interface, click **Search & Reporting** in the left panel, set the time range to **All time**, and run:

```spl
index=main
```

Two datasets have been pre-ingested:

- `web_traffic` — events for web connections to and from the web server (17,172 events)
- `firewall_logs` — traffic allowed or blocked by the firewall; the local IP assigned to the web server is `10.10.1.15`

Click the `sourcetype` field in the left-hand fields list to confirm both datasets are present. The interesting fields Splunk has extracted — `user_agent`, `path`, `client_ip`, `status` — are what the whole investigation runs on.

Start with the web traffic:

```spl
index=main sourcetype=web_traffic
```

### 3. Initial triage — find the attack window

Chart the event count per day to spot the abnormal day:

```spl
index=main sourcetype=web_traffic | timechart span=1d count
```

One day shows a massive spike in traffic — that is when King Malhare launched the main attack phase. Sort descending to put the busiest day first:

```spl
index=main sourcetype=web_traffic | timechart span=1d count | sort by count | reverse
```

**Answer — peak traffic day: `2025-10-12`**

### 4. Anomaly detection — user agents, IPs, and paths

Go back to the **Events** tab and inspect the fields in the left panel:

- `user_agent` — alongside legitimate browsers (Mozilla, Chrome, Safari, Firefox) there are automated attack tools: **sqlmap**, **Havij**, **curl**, **wget**, **zgrab**.
- `client_ip` — one IP address stands out with an overwhelming number of requests.
- `path` — clear attack attempts: path traversal (`../../etc/passwd`), config probes (`/.env`, `/phpinfo.php`), webshells (`/shell.php?cmd=`), ransomware payloads (`/bunnylock.bin`).

Filter out every legitimate browser to isolate the attacker traffic:

```spl
index=main sourcetype=web_traffic user_agent!=*Mozilla* user_agent!=*Chrome* user_agent!=*Safari* user_agent!=*Firefox*
```

A single IP is responsible for all the suspicious user agents. Confirm it is the top offender:

```spl
sourcetype=web_traffic user_agent!=*Mozilla* user_agent!=*Chrome* user_agent!=*Safari* user_agent!=*Firefox* | stats count by client_ip | sort -count | head 5
```

(The `-` in `sort -count` sorts by count in descending order, the same as appending `reverse`.)

**Answer — attacker IP: `198.51.100.55`**

Use this IP in place of `<ATTACKER_IP>` in every query below.

### 5. Count the Havij events

Filter the web traffic to the Havij user agent and count the events:

```spl
index=main sourcetype=web_traffic user_agent="*Havij*" | stats count
```

**Answer — Havij user_agent events: `993`**

### 6. Trace the attack chain — reconnaissance

The attacker first probed for exposed configuration files with low-level tools:

```spl
sourcetype=web_traffic client_ip="198.51.100.55" AND path IN ("/.env", "/*phpinfo*", "/.git*") | table _time, path, user_agent, status
```

The results show `curl` and `wget` requests met with **404/403/401** status codes — systematic footprinting, nothing retrieved yet.

### 7. Enumeration — path traversal attempts

Next the attacker tested path traversal and open redirects:

```spl
sourcetype=web_traffic client_ip="198.51.100.55" AND path="*..*" OR path="*redirect*"
```

Count the traversal attempts by escaping the `../` characters and grouping by path:

```spl
sourcetype=web_traffic client_ip="198.51.100.55" AND path="*..\/..\/*" OR path="*redirect*" | stats count by path
```

The results show attempts to read system files (`../../*`) — the attacker has moved from scanning to active vulnerability testing.

**Answer — path traversal attempts: `658`**

### 8. Exploitation — SQL injection

Find the automated SQL injection tooling and its payloads:

```spl
sourcetype=web_traffic client_ip="198.51.100.55" AND user_agent IN ("*sqlmap*", "*Havij*") | table _time, path, status
```

The results confirm **sqlmap** and **Havij** with payloads such as `SLEEP(5)`. The walkthroughs read the **504** status codes here as evidence of successful time-based SQL injection; the room's own text is more cautious, noting the requests show an attempted injection and to check application or database logs for evidence it succeeded.

### 9. Exfiltration attempts

Look for downloads of large, sensitive files:

```spl
sourcetype=web_traffic client_ip="198.51.100.55" AND path IN ("*backup.zip*", "*logs.tar.gz*") | table _time path, user_agent
```

The attacker used tools like `curl` and `zgrab` to pull compressed backups and logs off the server. The firewall logs confirm the details.

### 10. Ransomware staging and RCE

Requests for `/bunnylock.bin` and `/shell.php?cmd=` show the endgame:

```spl
sourcetype=web_traffic client_ip="198.51.100.55" AND path IN ("*bunnylock.bin*", "*shell.php?cmd=*") | table _time, path, user_agent, status
```

The webshell succeeded — the attacker gained full control of the web server (Remote Code Execution), and `/shell.php?cmd=./bunnylock.bin` executed the ransomware-like program. This is the double-extortion pattern: steal the data first, then encrypt.

### 11. Correlate the outbound C2 communication

Pivot to the firewall logs, using the compromised server as the source and the attacker IP as the destination:

```spl
sourcetype=firewall_logs src_ip="10.10.1.5" AND dest_ip="198.51.100.55" AND action="ALLOWED" | table _time, action, protocol, src_ip, dest_ip, dest_port, reason
```

The compromised server immediately established an **outbound** connection to the attacker IP. `ACTION=ALLOWED` and `REASON=C2_CONTACT` confirm the malware communication channel was active.

### 12. Volume of data exfiltrated

Sum the bytes transferred on that C2 channel:

```spl
sourcetype=firewall_logs src_ip="10.10.1.5" AND dest_ip="198.51.100.55" AND action="ALLOWED" | stats sum(bytes_transferred) by src_ip
```

**Answer — bytes transferred to the C2 server: `126167`**

## All Questions & Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | I successfully have access to the Splunk instance! (Task 1 — Introduction) | No answer needed — confirm access to Splunk |
| 2 | What is the attacker IP found attacking and compromising the web server? | `198.51.100.55` |
| 3 | Which day was the peak traffic in the logs? (Format: YYYY-MM-DD) | `2025-10-12` |
| 4 | What is the count of Havij user_agent events found in the logs? | `993` |
| 5 | How many path traversal attempts to access sensitive files on the server were observed? | `658` |
| 6 | Examine the firewall logs. How many bytes were transferred to the C2 server IP from the compromised web server? | `126167` |
| 7 | If you enjoyed today's room, check out the Incident Handling With Splunk room to learn more about analyzing logs with Splunk. | No answer needed — cross-promotion question |

Note: all five graded answers were confirmed by three independent public walkthroughs (CrackingStation, Narayan Regmi on Medium, blackhat on Medium) and the question wording matches the official room page. Two caveats: the difficulty (Easy) is from the walkthroughs — the official room page fetch does not show difficulty or creator metadata. Also, the room's own text lists the web server IP as `10.10.1.15` in the dataset description but the firewall correlation queries use `10.10.1.5` as the source IP — use `10.10.1.5` in the firewall queries as the room does. The Task 1 connection-check question is shown in the CrackingStation walkthrough; the other two walkthroughs list only the five graded answers plus the cross-promotion question.

## Key takeaways

- Start wide, then narrow: `index=main` plus a `timechart` finds the attack window before you ever look at a single event, and filtering out legitimate user agents (`!=*Mozilla*` etc.) collapses thousands of events to one attacker IP.
- `stats`, `sort`, and `table` are the core of SPL triage — `stats count by client_ip` ranks offenders, `timechart span=1d count` finds the spike, and `stats sum(bytes_transferred)` measures the damage.
- The attack follows a textbook chain — recon (`curl`/`wget` probing `/.env`), enumeration (path traversal), exploitation (sqlmap/Havij SQL injection), exfiltration (`backup.zip`, `logs.tar.gz`), RCE (`shell.php?cmd=./bunnylock.bin`) — and each stage leaves a different footprint in the logs.
- One source is never the whole story: the web logs show the intrusion, but only the firewall logs prove the C2 channel (`REASON=C2_CONTACT`) and the 126,167 bytes exfiltrated.
- A 504 on a time-based injection payload is a signal, not proof — the room itself says to check application or database logs before calling the SQL injection successful.
- Defence follows the same chain in reverse: a WAF blocks the automated tooling, input validation stops the injection and traversal, file integrity monitoring catches the webshell, and egress filtering blocks the C2 callback.

## Sources

- Official room: https://tryhackme.com/room/splunkforloganalysis-aoc2025-x8fj2k4rqp
