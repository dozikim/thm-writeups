# Pyramid Of Pain

![81 Pyramid Of Pain](../assets/pyramidofpainax.jpg)

- **Room:** https://tryhackme.com/room/pyramidofpainax
- **Difficulty:** Easy
- **Duration:** 30 min
- **Type:** Walkthrough — blue team / threat intelligence, Cyber Defence Frameworks module (SOC Level 1 path)
- **Creator:** Not stated on the room page
- **Official description:** "Learn what the Pyramid of Pain is and how it ranks indicators by how painful they are for an adversary to change."

## Learning objectives

- Rank indicator types by how costly they are for an adversary to change: Hash Values (Trivial) → IP Addresses (Easy) → Domain Names (Simple) → Host/Network Artifacts (Annoying) → Tools (Challenging) → TTPs (Tough).
- Use VirusTotal / MetaDefender hash lookups and ANY.RUN sandbox reports (HTTP Requests, Connections, DNS Requests) to extract indicators of compromise.
- Recognise evasion techniques such as Fast Flux, Punycode/homograph domains, and URL shorteners.
- Identify host artifacts (dropped files, process behaviour) and network artifacts (User-Agent, URI/POST patterns) in reports and PCAPs.
- Apply fuzzy hashing, YARA/detection rules, and MITRE ATT&CK TTP mapping, and sort indicators into the correct pyramid tiers.

## Tools used

Browser only for the room itself, working from linked VirusTotal and ANY.RUN reports and a static-site practical. Concepts reference PowerShell `Get-FileHash`, Wireshark/TShark and Snort for PCAP analysis, ssdeep fuzzy hashing, YARA rules, and the MITRE ATT&CK matrix. Do not interact with the malicious IPs/domains in the reports.

## Diagrams

### The pyramid — higher tier, more adversary pain

```mermaid
flowchart BT
    A[Hash Values<br/>Trivial] --> B[IP Addresses<br/>Easy]
    B --> C[Domain Names<br/>Simple]
    C --> D[Host / Network Artifacts<br/>Annoying]
    D --> E[Tools<br/>Challenging]
    E --> F[TTPs<br/>Tough]
```

*Diagram: David Bianco's Pyramid of Pain — detections at the base are cheap for the adversary to evade, detections at the apex force them to change how they operate. Diagram created for this writeup.*

### From report to tier

```mermaid
flowchart LR
    A[Hash lookup<br/>VirusTotal] --> B[Sample filename]
    C[ANY.RUN report<br/>PID 1632] --> D[First IP + domain]
    C --> E[Dropped EXE<br/>POST patterns]
    B --> F[Sort each indicator<br/>into its tier]
    D --> F
    E --> F
    F --> G[Static-site practical<br/>flag]
```

*Diagram: each task pulls one indicator type out of a real report, then the practical makes you place them all. Diagram created for this writeup.*

## Methodology

### 1. Introduction

The Pyramid of Pain (David Bianco's model) is used in cyber threat intelligence, threat hunting, and incident response. The idea: the higher up the pyramid your detection sits, the more pain it causes the adversary, because changing that indicator costs them more.

**Answer — "Read the above": No answer needed — checkbox.**

### 2. Hash Values (Trivial)

A hash is a fixed-length fingerprint of a file (MD5 is no longer cryptographically secure; SHA-256 is the current standard). Look hashes up on VirusTotal or MetaDefender. The catch is triviality: change one bit and the hash is completely new. The room demonstrates this in PowerShell:

```powershell
echo "AppendTheHash" >> .\OpenVPN_2.5.1_I601_amd64.msi
Get-FileHash .\OpenVPN_2.5.1_I601_amd64.msi -Algorithm MD5
```

Appending to the file changes the MD5 from `D1A008E3A606F24590A02B853E955CF7` to `9D52B46F5DE41B73418F8E0DACEC5E9F`. Looking up the room's sample hash `b8ef959a9176aef07fdca8705254a163b50b49a17217a4ff0107487f59d4a35d` gives the filename.

**Answer: `Sales_Receipt 5606.xls`** (note the space).

### 3. IP Address (Easy)

Blocking an IP at the firewall is cheap — and so is the adversary rotating to a new one. **Fast Flux** hides command-and-control behind one domain resolving to many rapidly changing IPs. From the linked ANY.RUN report's network activity for the malicious process (PID 1632), read the first connection and the first domain. Do not interact with these indicators.

**Answers: `50.87.136.52`; `craftingalegacy.com`.**

### 4. Domain Names (Simple)

Domains cost more to rotate (purchase, registration, DNS) but cheap registrars and APIs soften that. Watch for **Punycode** homographs — `adıdas.de` becomes `xn--addas-o4a.de` — and preview URL shorteners by appending `+`. In the ANY.RUN report's Networking tab (HTTP Requests / Connections / DNS Requests), the first suspicious domain request is the same domain as Task 3.

**Answers: `craftingalegacy.com`; `domain name`; `Punycode attack`; `https://tryhackme.com/`** (trailing slash matters).

### 5. Host Artifacts (Annoying)

Traces left on the host: registry values, suspicious process execution (e.g. spawned from Word), dropped files. Reviewing the vendor/ANY.RUN report and the VirusTotal host report: a process named **regidle.exe** POSTs to a US IP on port 8080, the actor drops a malicious executable, and the VirusTotal report counts the vendors flagging the host (malicious + malware labels).

**Answers: No answer needed (review the report); `96.126.101.6`; `G_jugk.exe`; `9`.**

### 6. Network Artifacts (Annoying)

Patterns in traffic: User-Agent strings, C2 details, URI patterns in HTTP POSTs. Hunt them in PCAPs with Wireshark/TShark or Snort alerts:

```bash
tshark -Y http.request -T fields -e http.host -e http.user_agent -r analysis_file.pcap
```

The task text points at the **User-Agent** as the network indicator that identified the malware type (Emotet). Note: this question was reworded in the room refresh — older walkthroughs ask which browser uses the shown User-Agent (`Internet Explorer`). The exact accepted format for the new question is unverified, so verify in lab. Counting the POST requests in the PCAP screenshot gives `6`.

**Answers: `User-Agent` (Verify in lab — reworded question); `6`.**

### 7. Tools (Challenging)

Maldoc builders, backdoors/C2, custom EXE/DLL payloads, password crackers. Counter them with AV signatures, detection/YARA rules, and **fuzzy hashing** (ssdeep) — similarity matching that tolerates small file changes, unlike exact hashes.

**Answers: `Fuzzy Hashing`; `context-triggered piecewise hashes`.**

### 8. TTPs (Tough)

The apex: Tactics, Techniques & Procedures — effectively the whole MITRE ATT&CK matrix. Detecting a technique like Pass-the-Hash through Windows Event Log monitoring forces the adversary to retrain or give up. Counting the top-level techniques under Exfiltration in the room's linked ATT&CK Enterprise **v20.1** matrix gives `10` — note older walkthroughs say `9`, from before v20 added AI-Enabled Exfiltration. Chimera, a China-based group active since 2018, uses Cobalt Strike for C2 beacons and exfiltration (ATT&CK T1041 / S0154).

**Answers: `10`; `Cobalt Strike`.**

### 9. Practical: The Pyramid of Pain

Deploy the static site and place each prompt in the correct tier:

- "The attacker has utilised these to accomplish their objective" → **Tools**
- "The attackers plans and objectives" → **TTP**
- "These signatures can be used to attribute payloads and artefacts to an actor" → **Hash values**
- "An attacker has purchased this and used it in a typo-squatting campaign" → **Domain Names**
- "These addresses can be used to identify the infrastructure an attacker is using" → **IP addresses**
- "These artefacts can present themselves as C2 traffic" → **Network artifacts**

**Answer: `THM{PYRAMIDS_COMPLETE}`.**

### 10. Conclusion

Apply it: pick an APT group, find its indicators, ask what detection you could build and where it falls on the pyramid. As Bianco puts it, the amount of pain you cause an adversary depends on the types of indicators you are able to make use of.

**Answer — "Read the above": No answer needed — checkbox.**

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 1 | Read the above. | No answer needed — checkbox |
| 2 | Analyse the report associated with the hash `b8ef959a9176aef07fdca8705254a163b50b49a17217a4ff0107487f59d4a35d`. What is the filename of the sample? | `Sales_Receipt 5606.xls` |
| 3 | What is the first IP address the malicious process (PID 1632) attempts to communicate with? | `50.87.136.52` |
| 3 | What is the first domain name the malicious process (PID 1632) attempts to communicate with? | `craftingalegacy.com` |
| 4 | Go to the app.any.run report and provide the first suspicious domain request | `craftingalegacy.com` |
| 4 | What term refers to an address used to access websites? | `domain name` |
| 4 | What type of attack uses Unicode characters in the domain name to imitate a known domain? | `Punycode attack` |
| 4 | Provide the redirected website for the shortened URL using a preview: https://tinyurl.com/bw7t8p4u | `https://tryhackme.com/` |
| 5 | A security vendor has analysed the malicious sample for us. Review the report here to answer the following questions. | No answer needed — checkbox |
| 5 | A process named regidle.exe makes a POST request to an IP address based in the United States (US) on port 8080. What is the IP address? | `96.126.101.6` |
| 5 | The actor drops a malicious executable (EXE). What is the name of this executable? | `G_jugk.exe` |
| 5 | Look at the VirusTotal report. How many vendors determine this host to be malicious? | `9` |
| 6 | Which network indicator helped us identify the malware type (Emotet)? | `User-Agent` — Verify in lab (question reworded in room refresh) |
| 6 | How many POST requests are in the screenshot from the PCAP file? | `6` |
| 7 | Provide the method used to determine similarity between the files | `Fuzzy Hashing` |
| 7 | Provide the alternative name for fuzzy hashes without the abbreviation | `context-triggered piecewise hashes` |
| 8 | In the linked MITRE ATT&CK Enterprise v20.1 matrix, how many top-level techniques are listed under Exfiltration? | `10` |
| 8 | Chimera is a China-based hacking group active since 2018. What is the name of the commercial, remote access tool they use for C2 beacons and data exfiltration? | `Cobalt Strike` |
| 9 | Complete the static site. What is the flag? | `THM{PYRAMIDS_COMPLETE}` |
| 10 | Read the above. | No answer needed — checkbox |

Note: 20 entries (10 tasks) — 3 no-answer checkboxes and 17 scored answers. Verification: slug `pyramidofpainax`, Easy, 30 min, 10 tasks / 20 questions verified against Bharat's completed-list card (2026-12-14); question wording follows the current official room page. The room was refreshed (the `ax` slug suffix, new description, Task 9 practical and flag, Task 10), so older walkthroughs differ in places: Task 6 Q1 was reworded from a browser question (old answer `Internet Explorer`) to the network-indicator question, and its exact accepted format is unverified — marked Verify in lab. Task 8 Q1 changed from `9` to `10` when the room pinned ATT&CK v20.1 (AI-Enabled Exfiltration is the new technique); `10` was verified directly on the linked matrix, while walkthroughs still say `9`. All other answers are corroborated by two or more walkthroughs plus the official question text; report-based values come from the room's static linked reports/screenshots.

## Key takeaways

- **Higher tier = more adversary pain = more durable detection.** Invest detection-engineering effort upward; use hashes and IPs as cheap, short-lived hygiene.
- **Hashes and IPs are trivial to rotate** — append one byte, rent a new VPS, or hide behind Fast Flux.
- **Domains add friction but fall to lookalikes** — Punycode homographs, shorteners, and cheap registrars; hunt in DNS and proxy logs.
- **Artifacts force behaviour changes** — dropped files, registry keys, User-Agents, and URI/POST patterns are harder to shake than an address.
- **Tools are countered with similarity** — YARA rules and fuzzy hashing (ssdeep / context-triggered piecewise hashes) tolerate small modifications.
- **TTPs are the apex** — behavioural detections mapped to ATT&CK are the toughest for an adversary to change.

## Sources

- Official room: https://tryhackme.com/room/pyramidofpainax
