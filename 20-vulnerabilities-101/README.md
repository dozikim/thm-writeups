# Vulnerabilities 101

![20 Vulnerabilities 101](../assets/vulnerabilities-101.jpg)

- **Room:** https://tryhackme.com/room/vulnerabilities101
- **Difficulty:** Easy
- **Type:** Walkthrough — theory plus guided vulnerability research (NVD, Exploit-DB) and a simulated engagement, with a deployable machine
- **Official description:** "Understand the flaws of an application and apply your researching skills on some vulnerability databases."

## Learning objectives

- Understand what a vulnerability is — a weakness or flaw in the design, implementation or behaviour of a system or application — and why it matters to a penetration tester
- Learn the five main categories of vulnerabilities: Operating System, (Mis)Configuration-based, Weak or Default Credentials, Application Logic and Human-Factor
- Compare the two common vulnerability scoring frameworks, CVSS and VPR, and know when to use each
- Research known vulnerabilities using the two core public databases: NVD (National Vulnerability Database) and Exploit-DB
- Practise the core pentest research loop: spot a minor flaw (version disclosure), use it to identify the software version, then look up exploits for that version
- Follow a senior tester's simulated engagement against ACKme IT Services end to end and retrieve the engagement flag

## Tools used

A web browser (for NVD at nvd.nist.gov and Exploit-DB at exploit-db.com) and `searchsploit` (the command-line interface to a local copy of Exploit-DB, available on Kali Linux and the TryHackMe AttackBox). The ACKme showcase in Task 6 uses a deployable TryHackMe machine.

## Diagrams

### What a vulnerability is

```mermaid
flowchart LR
    A[Weakness or flaw\nin design, implementation\nor behaviour] --> B[Vulnerability]
    B --> C[Exploit\naction or behaviour\nthat uses the flaw]
    C --> D[Unauthorised access\nor unauthorised action]
```

*Diagram: a vulnerability is the flaw itself; an exploit is what turns that flaw into unauthorised access or action. A proof of concept (PoC) is the technique or tool that demonstrates the exploitation. Diagram created for this writeup.*

### The five vulnerability categories

```mermaid
flowchart TB
    V[Vulnerability categories]
    V --> OS[Operating System\nflaws in the OS, often\nleading to privilege escalation]
    V --> MC[Misconfiguration\nincorrectly configured\napplication or service]
    V --> WC[Weak or Default Credentials\nshipped credentials like\nadmin/admin left unchanged]
    V --> AL[Application Logic\npoorly designed application\nbehaviour, e.g. broken auth]
    V --> HF[Human-Factor\nleverages human behaviour,\ne.g. phishing emails]
```

*Diagram: the room groups vulnerabilities into five categories. The category tells you where to look and what the impact is likely to be — an OS flaw tends to mean privilege escalation, an application-logic flaw tends to mean impersonation or bypassed checks. Diagram created for this writeup.*

### The vulnerability research loop

```mermaid
flowchart LR
    A[Spot a minor flaw\nVersion Disclosure] --> B[Identify the software\nname and version]
    B --> C[Search Exploit-DB\nfor that version]
    C --> D[Find a PoC / exploit\nthat matches]
    D --> E[Exploit the target\nchain flaws together]
```

*Diagram: one small flaw is rarely the end of the engagement — it is the starting point. Version disclosure reveals the exact software version, the version unlocks Exploit-DB results, and those results give you the exploit. Real engagements chain several small findings like this. Diagram created for this writeup.*

### CVSS vs VPR

```mermaid
flowchart TB
    subgraph CVSS[CVSS — Common Vulnerability Scoring System]
        C1[First published 2005\ncurrent version 3.1] --> C2[Scores severity:\nhow easy to exploit,\nis an exploit available,\nimpact on the CIA triad]
        C2 --> C3[Free and open-source\nrecommended by NIST]
    end
    subgraph VPR[VPR — Vulnerability Priority Rating]
        V1[Developed by Tenable\nmodern, risk-driven] --> V2[Scores risk to the\norganisation itself\n150+ factors, dynamic]
        V2 --> V3[Commercial platform only\nnot open-source]
    end
```

*Diagram: CVSS scores how severe a vulnerability is in the abstract; VPR scores how much risk it poses to a specific organisation. The same vulnerability gets a different number under each framework, and VPR's score changes as the vulnerability ages. Diagram created for this writeup.*

## Methodology

### 1. Introduction

Most hacks in the news come down to exploiting vulnerabilities, so an enormous part of penetration testing is knowing the resources for whatever situation you face. This room introduces the essentials of vulnerability research: what vulnerabilities are, why they matter, how they are rated, the databases used to research them, and a showcase of how that research is used on a real-style engagement for a fictional client, ACKme IT Services.

**Answer — read this task: `No answer needed`**

### 2. Introduction to Vulnerabilities

A vulnerability is a weakness or flaw in the design, implementation or behaviours of a system or application that an attacker can exploit to gain access to unauthorised information or perform unauthorised actions. NIST defines it as a "weakness in an information system, system security procedures, internal controls, or implementation that could be exploited or triggered by a threat source". Vulnerabilities come from poor design, oversights about what a user might do, and human behaviour.

The room groups them into five categories:

| Category | Description | Example |
|----------|-------------|---------|
| Operating System | Flaws within operating systems, often resulting in privilege escalation | Upgrading a system account from "user" to "administrator" |
| (Mis)Configuration-based | An incorrectly configured application or service | A website exposing customer details |
| Weak or Default Credentials | Shipped credentials left unchanged after installation | An admin dashboard with username and password both "admin" |
| Application Logic | Poorly designed application behaviour | A broken authentication mechanism that lets an attacker impersonate a user |
| Human-Factor | Vulnerabilities that leverage human behaviour | Phishing emails designed to look legitimate |

The two questions here are classification exercises — match the scenario to the category. Privilege escalation from "user" to "administrator" is an operating-system flaw, because the flaw sits in how the OS enforces permissions. Bypassing a login panel by reusing cookies to authenticate is an application-logic flaw: the application's own authentication design lets an attacker impersonate a user.

**Answers — attacker upgrades permissions from "user" to "administrator": `Operating System`; bypass a login panel using cookies to authenticate: `Application Logic`**

### 3. Scoring Vulnerabilities (CVSS & VPR)

It is impossible — and a waste of resources — to patch every vulnerability; only about 2% of vulnerabilities are ever exploited. Vulnerability management is therefore about addressing the most dangerous ones first, and scoring frameworks are how that danger is measured.

**CVSS (Common Vulnerability Scoring System)**, first published in **2005** and now at version 3.1 (with 4.0 in draft), scores a vulnerability on factors such as how easy it is to exploit, whether exploits exist, and how it interferes with the CIA triad (confidentiality, integrity, availability). The score maps to a qualitative severity rating:

| Rating | Score |
|--------|-------|
| None | 0 |
| Low | 0.1 – 3.9 |
| Medium | 4.0 – 6.9 |
| High | 7.0 – 8.9 |
| Critical | 9.0 – 10.0 |

CVSS is free, open-source and recommended by organisations such as NIST, and it is popular — but it was designed to assign a severity value, not to prioritise patching. It also leans heavily on whether an exploit is available, even though only about 20% of vulnerabilities have one, and scores rarely change after assessment even when new exploits appear.

**VPR (Vulnerability Priority Rating)**, developed by Tenable, is the risk-driven alternative. It scores the risk a vulnerability poses to the organisation itself, taking into account over 150 factors and whether the vulnerability is even relevant to that organisation (no risk is counted for software the organisation does not use). Its scores are dynamic and can change almost daily as a vulnerability ages. The ranges look like CVSS but with no "None/Informational" category:

| Rating | Score |
|--------|-------|
| Low | 0.0 – 3.9 |
| Medium | 4.0 – 6.9 |
| High | 7.0 – 8.9 |
| Critical | 9.0 – 10.0 |

The trade-offs: VPR is modern and built for prioritising patching, but it is not open-source, it can only be adopted as part of a commercial platform, and it does not weigh the CIA triad as heavily as CVSS does. The same vulnerability will have a different score under each framework.

The three questions follow directly from this comparison: CVSS was first published in 2005; VPR is the framework to use when assessing risk to the organisation; CVSS is the free, open-source one.

**Answers — what year was the first iteration of CVSS published: `2005`; framework for assessing risk to an organisation: `VPR`; free and open-source framework: `CVSS`**

### 4. Vulnerability Databases

When you meet an application on an engagement, you will rarely be the first person to find its flaws — public databases track vulnerabilities for all sorts of software and operating systems. Three terms to keep straight first:

| Term | Definition |
|------|------------|
| Vulnerability | A weakness or flaw in the design, implementation or behaviours of a system or application |
| Exploit | An action or behaviour that utilises a vulnerability on a system or application |
| Proof of Concept (PoC) | A technique or tool that often demonstrates the exploitation of a vulnerability |

**NVD (National Vulnerability Database)** lists all publicly categorised vulnerabilities, classified under CVE — Common Vulnerabilities and Exposures — in the format `CVE-YEAR-IDNUMBER`. The famous WannaCry malware, for example, used `CVE-2017-0144`. NVD lets you filter confirmed CVEs by category and month of submission, which answers the first question: filtering NVD by publication month gives **1585** CVEs published in July 2021. NVD is good for tracking new vulnerabilities, but poor for searching by a specific application or scenario.

**Exploit-DB** is the resource a tester reaches for during an assessment. It stores exploits (PoCs) indexed by the name, author and version of the software or application, so you can search for code that exploits a specific version of a specific product. It is maintained by **Offensive Security** — which answers the second question. You can search it in the browser at exploit-db.com, or from the terminal with `searchsploit`, which queries a local copy of the database:

```bash
searchsploit apache tomcat 9.0.17
```

**Answers — CVEs published in July 2021 (via NVD): `1585`; author of Exploit-DB: `Offensive Security`**

### 5. An Example of Finding a Vulnerability

This task demonstrates the research loop from the diagram above. On an engagement you will often chain multiple vulnerabilities together: a minor flaw leads to information, and that information leads to a much more valuable exploit.

The example starts with **Version Disclosure** — the application helpfully tells you its own name and version, in this case "Apache Tomcat 9.0.17". Version numbers are often left visible with good intentions (so the author can support multiple versions) or by accident, but to a tester they are gold: with the exact version in hand, you search Exploit-DB for exploits that apply to "Apache Tomcat 9.0.17", and the search returns five exploits that may be useful for that specific version.

```bash
searchsploit "apache tomcat" 9.0.17
```

The lesson is the chaining itself: version disclosure on its own is low impact, but it is the key that unlocks the exploit search. Every version number, error message and banner you collect during enumeration is a potential starting point for this loop.

**Answer — what type of vulnerability did we use to find the name and version of the application: `Version Disclosure`**

### 6. Showcase: Exploiting ACKme's Application

The final practical task puts you in the shoes of a junior penetration tester on your first week at ThePentestingCo, shadowing a senior tester on an engagement against ACKme IT Services. Deploy the machine attached to the task and follow the steps the senior tester took:

1. **Reconnaissance** — enumerate the target and find the application, noting any information it discloses about itself.
2. **Version identification** — use the version disclosure from the previous task's technique to pin down the exact software and version running.
3. **Research** — look the version up on Exploit-DB, just as in Task 5, and pick the exploit that matches.
4. **Exploitation** — run the matching exploit against the target to gain access.
5. **Flag** — completing the engagement reveals the flag: `THM{ACKME_ENGAGEMENT}`.

The showcase is deliberately a guided tour rather than a puzzle: its point is to show the whole workflow — recon, research, exploit — as one continuous engagement, the same loop you will repeat on real assessments.

**Answer — the flag from the ACKme engagement: `THM{ACKME_ENGAGEMENT}`**

### 7. Conclusion

The room closes by recapping the ground covered: what vulnerabilities are and their five categories, how CVSS and VPR score them, the NVD and Exploit-DB databases, and how the research loop turns a small disclosure into a working exploit. The next rooms in the module build on this — the vulnerability types introduced here are explored in depth later.

**Answer — continue on your learning with the additional rooms in this module: `No answer needed`**

## All Questions & Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | Read this task! | `No answer needed` |
| 2 | An attacker has been able to upgrade the permissions of their system account from "user" to "administrator". What type of vulnerability is this? | `Operating System` |
| 3 | You manage to bypass a login panel using cookies to authenticate. What type of vulnerability is this? | `Application Logic` |
| 4 | What year was the first iteration of CVSS published? | `2005` |
| 5 | If you wanted to assess vulnerability based on the risk it poses to an organisation, what framework would you use? | `VPR` |
| 6 | If you wanted to use a framework that was free and open-source, what framework would that be? | `CVSS` |
| 7 | Using NVD, how many CVEs were published in July 2021? | `1585` |
| 8 | Who is the author of Exploit-DB? | `Offensive Security` |
| 9 | What type of vulnerability did we use to find the name and version of the application in this example? | `Version Disclosure` |
| 10 | Follow along with the showcase of exploiting ACKme's application to the end to retrieve a flag. What is this flag? | `THM{ACKME_ENGAGEMENT}` |
| 11 | Continue on your learning with the additional rooms in this module. | `No answer needed` |

Note on question 7: the two public walkthroughs consulted both give `1585` for CVEs published in July 2021. One video walkthrough summary gave `1,285` instead; that figure conflicts with both written walkthroughs, so `1585` is used here. The count comes from NVD's publication-month filter and can shift slightly if NVD reclassifies entries, so re-check the filter if the answer is ever rejected.

## Key takeaways

- A vulnerability is the flaw; an exploit is what uses it; a PoC demonstrates it. Keep the three terms separate — they describe different things in a report.
- Classify before you act: the five categories (Operating System, Misconfiguration, Weak/Default Credentials, Application Logic, Human-Factor) tell you where the flaw lives and what its likely impact is.
- You cannot patch everything — only about 2% of vulnerabilities are ever exploited — so scoring exists to prioritise. CVSS scores severity (free, open-source, 2005, v3.1); VPR scores risk to your specific organisation (Tenable, commercial, dynamic).
- NVD tracks *what* is vulnerable (CVEs); Exploit-DB tracks *how* to exploit it (PoCs by software name and version, maintained by Offensive Security). Use both.
- Small flaws chain: version disclosure looks harmless, but it hands you the exact version, and the version hands you the exploit. Always collect banners, version strings and error messages during enumeration.
- The ACKme showcase is the whole workflow in miniature — recon, version identification, database research, exploitation — and that loop is the core of vulnerability-based penetration testing.

## Sources

- Official room: https://tryhackme.com/room/vulnerabilities101
