# Cyber Kill Chain

![82 Cyber Kill Chain](../assets/cyberkillchainzmt.jpg)

- **Room:** https://tryhackme.com/room/cyberkillchainzmt
- **Difficulty:** Easy
- **Duration:** 45 min
- **Type:** Walkthrough — blue team / SOC Level 1 path, theory with a static-site practice analysis
- **Creator:** Not stated on the room page
- **Official description:** "The Cyber Kill Chain framework is designed for identification and prevention of the network intrusions. You will learn what the adversaries need to do in order to achieve their goals."

## Learning objectives

- Learn each phase of the Cyber Kill Chain framework.
- Understand the advantages and disadvantages of the traditional Cyber Kill Chain.
- Recognise adversary phases in a real breach and break the "kill chain".

## Tools used

Browser only — no lab machine. The room names OSINT tooling (theHarvester, Hunter.io, OSINT Framework) and ends with a static-site drag-and-drop practice based on the 2013 Target breach. The attacker persona through the examples is "Megatron".

## Diagrams

### The seven phases

```mermaid
flowchart LR
    A[1 Reconnaissance] --> B[2 Weaponization]
    B --> C[3 Delivery]
    C --> D[4 Exploitation]
    D --> E[5 Installation]
    E --> F[6 Command & Control]
    F --> G[7 Actions on Objectives]
```

*Diagram: Lockheed Martin's seven phases — the defender only has to break one link. Diagram created for this writeup.*

### Practice analysis — Target 2013 breach mapped to stages

```mermaid
flowchart TD
    A[powershell] --> A1[Weaponization]
    B[spearphishing attachment] --> B1[Delivery]
    C[exploit public-facing application] --> C1[Exploitation]
    D[dynamic linker hijacking] --> D1[Installation]
    E[fallback channels] --> E1[Command & Control]
    F[data from local system] --> F1[Actions on Objectives]
```

*Diagram: the six practice items and their stages (no Reconnaissance item in the exercise). Diagram created for this writeup.*

## Methodology

### 1. Introduction

The Cyber Kill Chain breaks a network intrusion into seven phases. Understanding what the adversary must do at each phase shows where a defender can interrupt them — breaking any single link breaks the chain.

**Answer — "Read the above": No answer needed — checkbox.**

### 2. Reconnaissance

The attacker gathers intelligence on the target: people, emails, infrastructure. Tools named include theHarvester and Hunter.io for email addresses, and the **OSINT Framework** — a web-based interface to common open-source intelligence tools and resources. Gathering email addresses this way is **email harvesting**.

**Answers: `OSINT Framework`; `email harvesting`.**

### 3. Weaponization

The attacker builds the weapon: a malicious payload tailored to the target, often a document carrying an exploit. Automated scripts embedded in Microsoft Office documents are **macros** — legitimate automation that attackers abuse to run code when the document is opened.

**Answer: `macro`.**

### 4. Delivery

The weapon is transmitted to the target — phishing email, malicious attachment or link, or a **watering hole attack**: infecting a website the target group frequently visits, so the victims come to the malware.

**Answer: `watering hole attack`.**

### 5. Exploitation

The payload triggers, exploiting a vulnerability to gain code execution. A **zero-day** exploits a vulnerability unknown to the software vendor, so no patch exists yet.

**Answer: `zero-day`.**

### 6. Installation

The attacker installs persistence so access survives reboots and logoffs: web shells, Meterpreter, Windows services, Run keys. **Timestomping** modifies file time attributes to hide new or changed files among legitimate ones. A **web shell** planted on a web server lets the attacker access it remotely through the browser.

**Answers: `timestomping`; `web shell`.**

### 7. Command & Control

The compromised system talks back to the attacker for instructions and data theft, over HTTP/HTTPS or hidden in DNS. **DNS tunneling** encodes the C2 channel in regular DNS requests to an attacker-controlled domain, slipping through networks that allow DNS out.

**Answer: `DNS tunneling`.**

### 8. Actions on Objectives (Exfiltration)

The attacker achieves the goal: stealing data, encrypting files, disrupting services. Ransomware commonly deletes Windows **shadow copy** backups — the built-in technology that snapshots files and volumes even while they are in use — so victims cannot restore for free.

**Answer: `shadow copy`.**

### 9. Practice Analysis

On the static site, drag each technique from the 2013 Target breach into its kill-chain stage (six of the seven stages are used; there is no Reconnaissance item):

- powershell → **Weaponization**
- spearphishing attachment → **Delivery**
- exploit public-facing application → **Exploitation**
- dynamic linker hijacking → **Installation**
- fallback channels → **Command & Control**
- data from local system → **Actions on Objectives**

Check the answers to reveal the flag.

**Answer: `THM{7HR347_1N73L_12_4w35om3}`.**

### 10. Conclusion

The traditional (2011, Lockheed Martin) chain is perimeter- and malware-focused, misses insider threats, and has not been updated — pair it with MITRE ATT&CK and the Unified Kill Chain for modern coverage.

**Answer — "Read the above": No answer needed — checkbox.**

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 1 | Read the above. | No answer needed — checkbox |
| 2 | What is the name of the Intel Gathering Tool that is a web-based interface to the common tools and resources for open-source intelligence? | `OSINT Framework` |
| 2 | What is the definition for the email gathering process during the stage of reconnaissance? | `email harvesting` |
| 3 | What is the term for automated scripts embedded in Microsoft Office documents that can be used to perform tasks or exploited by attackers for malicious purposes? | `macro` |
| 4 | What do you call an attack targeting a specific group by infecting their frequently visited website? | `watering hole attack` |
| 5 | What is the term for a cyber attack that exploits a software vulnerability that is unknown by software vendors? | `zero-day` |
| 6 | What technique is used to modify file time attributes to hide new or changes to existing files? | `timestomping` |
| 6 | What malicious script can be planted by an attacker on the web server to maintain access to the compromised system and enables the web server to be accessed remotely? | `web shell` |
| 7 | What is the C2 communication where the victim makes regular DNS requests to a DNS server and domain which belong to an attacker. | `DNS tunneling` |
| 8 | What technology is included in Microsoft Windows that can create backup copies or snapshots of files or volumes on the computer, even when they are in use? | `shadow copy` |
| 9 | What is the flag after you complete the static site? | `THM{7HR347_1N73L_12_4w35om3}` |
| 10 | Read the above. | No answer needed — checkbox |

Note: 12 entries (10 tasks) — 2 no-answer checkboxes and 10 scored answers. Verification: slug `cyberkillchainzmt`, Easy, 45 min, 10 tasks / 12 questions verified against Bharat's completed-list card (2026-12-14); question wording follows the current official room page and every answer is cross-verified in two or more walkthroughs (flag in three or more). Question wording has been lightly edited over time but answers are unchanged. This is the SOC Level 1 / blue-team Cyber Kill Chain room — not the Medium `cyberkillchain` room written up separately in this batch.

## Key takeaways

- **Seven phases, one break needed** — reconnaissance through actions on objectives; interrupting any phase stops the intrusion.
- **Each phase has a signature technique** — email harvesting, macros, watering holes, zero-days, timestomping and web shells, DNS tunneling, shadow-copy deletion.
- **Persistence and C2 are where intrusions live** — installation (web shell, services, Run keys) and covert channels (DNS, HTTPS) are the phases defenders can still catch after delivery succeeds.
- **Know the model's limits** — the 2011 chain is perimeter/malware-centric and misses insiders; complement it with MITRE ATT&CK and the Unified Kill Chain.
- **Mapping a real breach teaches the model** — the Target 2013 practice turns abstract phases into a concrete attack story.

## Sources

- Official room: https://tryhackme.com/room/cyberkillchainzmt
