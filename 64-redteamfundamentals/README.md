# Red Team Fundamentals

![64 Red Team Fundamentals](../assets/redteamfundamentals.jpg)

- **Room:** https://tryhackme.com/room/redteamfundamentals
- **Difficulty:** Easy
- **Duration:** 20 min
- **Type:** Theory — red team engagements, stakeholders, and how red teaming differs from vulnerability assessments and penetration tests
- **Creator:** Not stated on the room page
- **Official description:** "Learn about the basics of a red engagement, the main components and stakeholders involved, and how red teaming differs from other cyber security engagements."

## Learning objectives

- Learn about the basics of red team engagements.
- Identify the main components and stakeholders involved in a red team engagement.
- Understand the main differences between red teaming and other types of cybersecurity engagements.

## Tools used

No lab machine or terminal is needed. This is a theory room: the answers come from reading each task, and the only interactive element is the green **View Site** button in Task 6, which walks through a simplified example engagement and reveals the flag. Tools named in the room — Mimikatz, Rubeus, Empire, Cobalt Strike — are examples used to illustrate kill-chain stages; none of them is run.

## Diagrams

### From finding vulnerabilities to testing detection and response

```mermaid
flowchart LR
    A[Vulnerability assessment\nscan many hosts,\nidentify and protect] --> B[Penetration test\nexploit and post-exploit,\nstill loud and broad]
    B --> C[Red team engagement\nemulate adversary TTPs,\nstealthy, goal-driven]
    C --> D[Measure blue team\ndetection and response]
```

*Diagram: each step trades breadth for realism — red teaming complements, rather than replaces, the earlier assessments. Diagram created for this writeup.*

### The three cells of an engagement

```mermaid
flowchart TD
    W[White Cell\nreferee, controls the environment,\nmonitors rules of engagement] --> R[Red Cell\noffensive operations,\nadversary emulation]
    W --> B[Blue Cell\ndefenders, internal staff,\nmanagement]
    R -->|stealthy attack on\nthe crown jewels| B
    B -->|detect and respond| R
```

*Diagram: red attacks, blue defends, and white referees — the trusted agent sits with the white cell. Diagram created for this writeup.*

### Lockheed Martin cyber kill chain

```mermaid
flowchart LR
    A[Reconnaissance] --> B[Weaponization]
    B --> C[Delivery]
    C --> D[Exploitation]
    D --> E[Installation]
    E --> F[Command & Control]
    F --> G[Actions on Objectives]
```

*Diagram: the seven stages used throughout the room — deploying Mimikatz is Installation, while exploiting a system to execute code is Exploitation. Diagram created for this writeup.*

## Methodology

Conventional assessments show where a network is weak, but they may not teach a company how to respond to a motivated adversary already inside it. This room builds up from those limitations to what a red team engagement is, who takes part, and how it is structured.

### 1. Introduction

Cybersecurity is a race between white-hat and black-hat hackers, and specialised services exist so companies can prepare for real attacks. Vulnerability assessments and penetration tests give a good overview of technical posture, but they can overlook what a real attacker would exploit, and they do not necessarily prepare a team to respond to an ongoing attack. Familiarity with general hacking techniques is assumed; the Jr. Penetration Tester path is recommended but not strictly required.

**Answer — "Click to continue to the next task": No answer needed — checkbox.**

### 2. Vulnerability Assessment and Penetration Tests Limitations

A **vulnerability assessment** is the simplest assessment: identify as many vulnerabilities in as many systems as possible, usually with automated scanning and without exploiting anything. Concessions such as allowlisting the scanner are acceptable, because the goal is a prioritised picture of where to remediate — identify and protect, host by host.

A **penetration test** goes further: exploit the vulnerabilities found, then carry out post-exploitation to extract useful information or pivot to other hosts. It shows how weaknesses chain together across the network as a whole. It gives some insight into detection, but only a limited amount: scope is broad, time is short, and pentesters are **loud** — they do not much care about generating alerts. Social-engineering and physical-intrusion vectors are usually out of scope, and security mechanisms such as IDS/IPS or a WAF may be relaxed so time is spent on the critical infrastructure rather than exotic bypasses.

Real attackers follow none of those constraints. The most prominent are **Advanced Persistent Threats (APTs)** — highly skilled, often nation- or organised-crime-sponsored groups targeting critical infrastructure, finance, and government, called persistent because they can remain undetected on a compromised network for long periods. A pentest does not answer whether the company could detect such an actor, a phished attachment, or a zero-day — which is why red team engagements were created.

**Answer — "Would vulnerability assessments prepare us to detect a real attacker on our networks? (Yay/Nay)": `Nay`**

**Answer — "During a penetration test, are you concerned about being detected by the client? (Yay/Nay)": `Nay`**

**Answer — "Highly organised groups of skilled attackers are nowadays referred to as ...": `Advanced Persistent Threats`**

### 3. Red Team Engagements

Red teaming shifts the focus from prevention to measuring the blue team's ability to **detect** and **respond** to a real threat actor. The term comes from military exercises, where a red team simulates adversary strategies against a defending blue team. In cybersecurity, the red team emulates a threat actor's **Tactics, Techniques and Procedures (TTPs)** so the blue team's response can be measured and controls improved.

Every engagement starts with clear goals — **crown jewels**, or flags — such as compromising a critical host or stealing sensitive information. The blue team is usually not told, to avoid bias. The red team works stealthily, evading firewalls, antivirus, EDR, and IPS, and only needs one path to the goal; it does not noisily scan every host. The point is never for red to "beat" blue, but to simulate enough TTPs for blue to learn to react to a real threat.

Three attack surfaces are considered: **technical infrastructure** (with far more emphasis on stealth and evasion), **social engineering** (phishing, calls, social media), and **physical intrusion** (lockpicking, RFID cloning, access-control weaknesses). Depending on resources, an exercise can be a **full engagement** (initial compromise to final goal), an **assumed breach** (starting from given credentials or an internal workstation), or a **table-top exercise** (a discussed simulation, useful when a live one is impractical).

**Answer — "The goals of a red team engagement will often be referred to as flags or...": `crown jewels`**

**Answer — "During a red team engagement, common methods used by attackers are emulated against the target. Such methods are usually called TTPs. What does TTP stand for?": `Tactics, techniques and procedures`**

**Answer — "The main objective of a red team engagement is to detect as many vulnerabilities in as many hosts as possible (Yay/Nay)": `Nay`** — that breadth-first objective belongs to a vulnerability assessment; a red team pursues its crown jewels while staying undetected.

### 4. Teams and Functions of an Engagement

An engagement breaks into three cells. The **Red Cell** is the offensive component, simulating the adversary's strategic and tactical responses. The **Blue Cell** is everything defending the target — blue team members, defenders, internal staff, and management. The **White Cell** referees between the two: it controls the engagement environment, monitors adherence to the rules of engagement (ROE), coordinates the activities needed to reach the goals, correlates red activity with defensive actions, and keeps the exercise unbiased. The trusted agent — the insider who knows the exercise is happening — is considered part of the white cell.

Inside the red cell, a typical hierarchy is the **Red Team Lead** (plans and organises at a high level and delegates assignments), the **Red Team Assistant Lead** (supports the lead and helps with plans and documentation), and **Red Team Operators** (execute the delegated assignments). Structures vary by team and company; this is an example.

**Answer — "What cell is responsible for the offensive operations of an engagement?": `Red Cell`**

**Answer — "What cell is the trusted agent considered part of?": `White Cell`**

### 5. Engagement Structure

Adversary emulation is a core red team function, and cyber kill chains summarise the steps of an engagement so TTPs can be mapped to them — the same mapping the blue team uses to break down an adversary's movement. The room references the **Lockheed Martin Cyber Kill Chain**, a standardised, perimeter-focused chain that summarises behaviour without detailing internal movement. Other named frameworks include the Unified Kill Chain, the Varonis Cyber Kill Chain, the Active Directory Attack Cycle, and MITRE ATT&CK.

| Technique | Purpose | Examples |
|-----------|---------|----------|
| Reconnaissance | Obtain information on the target | Harvesting emails, OSINT |
| Weaponization | Combine the objective with an exploit, usually producing a deliverable payload | Exploit with backdoor, malicious office document |
| Delivery | Deliver the weaponised payload to the target | Email, web, USB |
| Exploitation | Exploit the target's system to execute code | MS17-010, Zero-Logon |
| Installation | Install malware or other tooling | Mimikatz, Rubeus |
| Command & Control | Control the compromised asset from a remote central controller | Empire, Cobalt Strike |
| Actions on Objectives | End objectives such as ransomware or data exfiltration | Conti, LockBit 2.0 |

Reading the table by purpose answers both questions: deploying a tool such as Mimikatz is installing tooling, and the stage defined by exploiting a system to execute code is Exploitation.

**Answer — "If an adversary deployed Mimikatz on a lab machine, where would they be placed in the Lockheed Martin cyber kill chain?": `Installation`**

**Answer — "What technique's purpose is to exploit the target's system to execute code?": `Exploitation`**

### 6. Overview of a Red Team Engagement

Click the green **View Site** button and follow the simplified example engagement. It maps naturally onto the kill chain: **recon** gathers intel on the target; **weaponization** and **delivery** send a phishing email with a malicious attachment; **exploitation** and **installation** use local exploits to elevate privileges on BOB-PC, then install tools on compromised hosts to dump password hashes and move laterally; and **actions on objectives** completes the connection to the target. Following the example to its end reveals the flag.

**Answer — "Click the "View Site" button and follow the example engagement to get the flag": `THM{RED_TEAM_ROCKS}`**

### 7. Conclusion

The room closes with a simplified overview in place: the main concepts, components, and stakeholders of a red team engagement. Later rooms cover planning a real engagement and the techniques an attacker uses along the way — threat intelligence, evading host security mechanisms, lateral movement, and avoiding detection.

**Answer — "Read the above and continue learning!": No answer needed — checkbox.**

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 1 | Click to continue to the next task | No answer needed — checkbox |
| 2 | Would vulnerability assessments prepare us to detect a real attacker on our networks? (Yay/Nay) | `Nay` |
| 2 | During a penetration test, are you concerned about being detected by the client? (Yay/Nay) | `Nay` |
| 2 | Highly organised groups of skilled attackers are nowadays referred to as ... | `Advanced Persistent Threats` |
| 3 | The goals of a red team engagement will often be referred to as flags or... | `crown jewels` |
| 3 | During a red team engagement, common methods used by attackers are emulated against the target. Such methods are usually called TTPs. What does TTP stand for? | `Tactics, techniques and procedures` |
| 3 | The main objective of a red team engagement is to detect as many vulnerabilities in as many hosts as possible (Yay/Nay) | `Nay` |
| 4 | What cell is responsible for the offensive operations of an engagement? | `Red Cell` |
| 4 | What cell is the trusted agent considered part of? | `White Cell` |
| 5 | If an adversary deployed Mimikatz on a lab machine, where would they be placed in the Lockheed Martin cyber kill chain? | `Installation` |
| 5 | What technique's purpose is to exploit the target's system to execute code? | `Exploitation` |
| 6 | Click the "View Site" button and follow the example engagement to get the flag | `THM{RED_TEAM_ROCKS}` |
| 7 | Read the above and continue learning! | No answer needed — checkbox |

Note: 13 entries (7 tasks) — 11 scored questions plus 2 no-answer items. Question wording was checked against the official room page, and every answer, including the flag, agrees across multiple independent walkthroughs. One wording difference to be aware of: the official room asks about Mimikatz deployed on a "lab machine", while some walkthroughs quote it as "target machine" — the answer, Installation, is the same either way. Capitalisation also varies between walkthroughs (for example "advanced persistent threats" and "white cell" in lower case); the forms above follow the room's own text. Difficulty Easy and 20 minutes are from the completed-rooms card.

## Key takeaways

- **Breadth is not realism** — vulnerability assessments identify and pentests exploit, but both are broad and loud; neither proves the blue team can detect a stealthy adversary.
- **Red teaming tests detection and response** — it emulates an APT's TTPs against defined crown jewels, and complements rather than replaces pentesting.
- **One quiet path beats a noisy scan** — a real attacker needs a single route to the goal, across technical, social-engineering, or physical surfaces.
- **Three cells keep the exercise honest** — red attacks, blue defends without warning, and white referees, enforces the ROE, and holds the trusted agent.
- **The kill chain is a shared language** — mapping activity to Reconnaissance through Actions on Objectives lets red plan emulation and blue pinpoint where detection should have fired.

## Sources

- Official room: https://tryhackme.com/room/redteamfundamentals
