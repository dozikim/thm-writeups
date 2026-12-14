# Unified Kill Chain

![83 Unified Kill Chain](../assets/unifiedkillchain.jpg)

- **Room:** https://tryhackme.com/room/unifiedkillchain
- **Difficulty:** Easy
- **Duration:** 40 min
- **Type:** Walkthrough — blue team / SOC Level 1 path, Cyber Defence Frameworks module; theory with one static-site practical
- **Creator:** Not stated on the room page
- **Official description:** "The Unified Kill Chain is a framework which establishes the phases of an attack, and a means of identifying and mitigating risk to IT assets."

## Learning objectives

- Understanding why frameworks such as the UKC are important and helpful in establishing a good cybersecurity posture.
- Using the UKC to understand an attacker's motivation, methodologies and tactics.
- Understanding the various phases of the UKC.
- Discover that the UKC is a framework that is used to complement other frameworks such as MITRE.

## Tools used

Browser only — no lab machine. Task 8 is a static-site scenario-matching practical. The framework itself (Paul Pols, 2017) is the tool: 18 phases grouped into three goals — In, Through, Out — cross-referenced to MITRE ATT&CK tactic IDs.

## Diagrams

### Three goals, eighteen phases

```mermaid
flowchart LR
    A[Goal: In<br/>initial foothold] --> B[Goal: Through<br/>network propagation]
    B --> C[Goal: Out<br/>action on objectives]
    A -.-> A1[Reconnaissance, Weaponization,<br/>Delivery, Social Engineering,<br/>Exploitation, Persistence,<br/>Defense Evasion, C2, Pivoting]
    B -.-> B1[Pivoting, Discovery,<br/>Privilege Escalation, Execution,<br/>Credential Access, Lateral Movement]
    C -.-> C1[Collection, Exfiltration,<br/>Impact, Objectives]
```

*Diagram: the UKC groups its 18 phases under In / Through / Out, and phases can re-occur as the attack develops. Diagram created for this writeup.*

### Mapping SOC alerts to phases

```mermaid
flowchart TD
    A[Failed admin logins] --> A1[Privilege Escalation]
    B[Mimikatz dumping secrets] --> B1[Credential Access]
    C[Outbound traffic spike<br/>to unknown IP] --> C1[Exfiltration]
    D[PII leaked publicly] --> D1[Confidentiality<br/>CIA triad]
```

*Diagram: the room's scenario questions — name the phase from the alert. Diagram created for this writeup.*

## Methodology

### 1. Introduction

Understanding threat behaviours, objectives, and methodologies is how an organisation builds a cybersecurity posture. The Unified Kill Chain explains how attacks actually occur, end to end.

**Answer — "Let's proceed with the room!": No answer needed — checkbox.**

### 2. What is a "Kill Chain"

The term comes from the **military**; in cybersecurity it is the methodology/path attackers (hackers, APTs) use to approach and intrude on a target — scan, exploit a web vulnerability, escalate privileges, and so on. Understanding the chain lets defenders pre-emptively protect or disrupt it.

**Answer: `military`.**

### 3. What is "Threat Modelling"

Four steps: identify the systems/apps to secure and their function; assess vulnerabilities and how exploitable they are; make a plan of action; set policies to prevent recurrence (secure SDLC, phishing training). The UKC encourages threat modelling by identifying attack surfaces. Related frameworks: STRIDE, DREAD, CVSS. A piece of software or hardware in IT is an **asset**.

**Answer: `asset`.**

### 4. Introducing the Unified Kill Chain

Paul Pols' UKC (released **2017**, updated 2022) complements — does not compete with — the Lockheed Martin Cyber Kill Chain and MITRE ATT&CK. It has **18** phases, from reconnaissance to exfiltration to motive: Reconnaissance, Weaponization, Delivery, Social Engineering, Exploitation, Persistence, Defense Evasion, Command & Control, Pivoting, Discovery, Privilege Escalation, Execution, Credential Access, Lateral Movement, Collection, Exfiltration, Impact, Objectives. Its strengths: modern, extremely detailed, covers the entire attack including motivation, and realistic — phases re-occur (e.g. reconnaissance again after exploitation, to pivot).

**Answers: `2017`; `18`; `Defense Evasion`; `Exfiltration`; `Objectives`.**

### 5. Goal: In (Initial Foothold)

Gain access to a system or network. Phases: Reconnaissance (active/passive information gathering), Weaponization (set up C2/payload infrastructure), Social Engineering (manipulate employees — phishing attachment, fake login page, impersonation/password reset), Exploitation (abuse vulnerabilities for code execution), Persistence (services, backdoors, C2 enrolment), Defence Evasion (evade WAF/firewall/AV/IDS), Command & Control (execute commands, steal data, pivot), Pivoting (reach non-internet-facing internal systems via a compromised host).

**Answers: `phishing`; `Social Engineering`; `Weaponization`; `Exploitation`; `Pivoting`; `Persistence`.**

### 6. Goal: Through (Network Propagation)

After the foothold, gain more access and privileges, using the pivot point as a base. Phases: Pivoting (staging/tunnel/distribution), Discovery (accounts, permissions, apps, shares, configs), Privilege Escalation (to SYSTEM/ROOT, local admin, or a specific-access account), Execution (trojans, C2 scripts, scheduled tasks), Credential Access (keylogging, credential dumping — legitimate credentials blend in), Lateral Movement (move to other systems stealthily).

Scenario check: failed logins from an administrator account point at **Privilege Escalation**; Mimikatz dumping OS and user secrets is **Credential Access** (note: this question was reworded — older walkthroughs ask the tool's mission, `Credential dumping`; the current wording asks for the phase, so verify in lab).

**Answers: `Privilege Escalation`; `Credential Access` (Verify in lab — reworded question).**

### 7. Goal: Out (Action on Objectives)

Fulfil the attack goals against the CIA triad. Collection (gather data from drives, browsers, audio/video, email), Exfiltration (steal data, encrypted/compressed, via C2 or tunnel), Impact (manipulate, interrupt, destroy — ransomware, wipes, defacement, DoS), Objectives (the strategic goal, e.g. ransom payment or reputational damage via a leak).

Scenario check: a big outbound traffic spike to an unknown IP is **Exfiltration**; PII released publicly hits **Confidentiality**.

**Answers: `Exfiltration`; `Confidentiality`.**

### 8. Practical

Deploy the attached static site and match each attacker action to the correct UKC phase to reveal the flag: gather information about a system → Reconnaissance; install a malicious script for later remote access → Persistence; hacked machine controlled from the attacker's server → Command and Control; use the hacked machine to access other servers on the same network → Pivoting; steal a database and sell it to a third party → Objectives (scenario labels single-sourced — verify in lab).

**Answer: `THM{UKC_SCENARIO}`.**

### 9. Conclusion

The UKC is a modern extension of Lockheed Martin's Cyber Kill Chain. Suggested next rooms: Principles of Security, Pentesting Fundamentals, Cyber Kill Chain.

**Answer — "Complete this task to finish the room!": No answer needed — checkbox.**

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 1 | Let's proceed with the room! | No answer needed — checkbox |
| 2 | Where does the term "Kill Chain" originate from? | `military` |
| 3 | What is the technical term for a piece of software or hardware in IT (Information Technology?) | `asset` |
| 4 | In what year was the Unified Kill Chain framework released? | `2017` |
| 4 | According to the Unified Kill Chain, how many phases are there to an attack? | `18` |
| 4 | What is the name of the attack phase where an attacker employs techniques to evade detection? | `Defense Evasion` |
| 4 | What is the name of the attack phase where an attacker employs techniques to remove data from a network? | `Exfiltration` |
| 4 | What is the name of the attack phase where an attacker achieves their objectives? | `Objectives` |
| 5 | What is an example of a tactic to gain a foothold using emails? | `phishing` |
| 5 | Impersonating an employee to request a password reset is a form of what? | `Social Engineering` |
| 5 | An adversary setting up the Command & Control server is what phase of the Unified Kill Chain? | `Weaponization` |
| 5 | Exploiting a vulnerability present on a system is what phase of the Unified Kill Chain? | `Exploitation` |
| 5 | Moving from one system to another is an example of? | `Pivoting` |
| 5 | Leaving behind a malicious service that allows the adversary to log back into the target is what? | `Persistence` |
| 6 | As a SOC analyst, you pick up an alert pointing to failed logins from an administrator account. What phase of the Unified Kill Chain would an attacker be seeking to achieve? | `Privilege Escalation` |
| 6 | Mimikatz, a known post-exploitation tool, was detected on the IT Manager's workstation. The Security logs show that the tool was attempting to dump OS and user secrets. Which Unified Kill Chain phase does this activity correspond to? | `Credential Access` — Verify in lab (question reworded) |
| 7 | While monitoring the network as a SOC analyst, you observe a big traffic spike. Most of the network traffic is sent to an unknown, suspicious IP address. What Unified Kill Chain phase could describe this activity? | `Exfiltration` |
| 7 | Personally identifiable information (PII) has been released to the public by an adversary. Your organisation is facing reputational losses and scrutiny for the breach. What part of the CIA triad would be affected by this action? | `Confidentiality` |
| 8 | Match the scenario prompt to the correct phase of the Unified Kill Chain to reveal the flag at the end. What is the flag? | `THM{UKC_SCENARIO}` |
| 9 | Complete this task to finish the room! | No answer needed — checkbox |

Note: 20 entries (9 tasks) — 2 no-answer checkboxes and 18 scored answers. Verification: slug `unifiedkillchain`, Easy, 40 min, 9 tasks / 20 questions verified against Bharat's completed-list card (2026-12-14); question wording follows the current official room page (Tasks 5–7 are now titled "Goal: In/Through/Out…", older walkthroughs say "Phase: …") and answers are cross-checked against two walkthroughs. Caveats: Task 6 Q2 was reworded (older answer `Credential dumping` for the old "mission of the tool" wording; `Credential Access` for the current phase wording rests on one walkthrough matching the new text — marked Verify in lab); Task 8 scenario sub-prompts are single-sourced, though the flag is confirmed by both walkthroughs. Paul Pols authored the UKC framework (2017); he is not necessarily the room creator, which the room page does not state.

## Key takeaways

- **18 phases, three goals** — In (foothold), Through (propagation), Out (objectives); phases re-occur as an attack develops, unlike a rigid linear chain.
- **Complement, don't replace** — the UKC (Paul Pols, 2017) sits alongside MITRE ATT&CK and the Lockheed Martin chain, adding motivation and the full attack arc.
- **Map alerts to phases** — failed admin logins → Privilege Escalation, Mimikatz → Credential Access, outbound spike → Exfiltration; the phase tells you what the attacker wants next.
- **Threat modelling finds the assets first** — know what you are protecting and where the attack surfaces are, then place detections on the chain.
- **Objectives is a phase, not an afterthought** — ransom, leak, and reputational damage are modelled explicitly, which focuses defence on impact.

## Sources

- Official room: https://tryhackme.com/room/unifiedkillchain
