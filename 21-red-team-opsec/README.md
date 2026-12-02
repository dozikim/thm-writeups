# Red Team OPSEC

![21 Red Team OPSEC](../assets/red-team-opsec.jpg)

- **Room:** https://tryhackme.com/room/opsec
- **Difficulty:** Easy
- **Type:** Theory / walkthrough room — no attack VM; static "View Site" quiz sites in Tasks 2 and 7. Part of the Red Team pathway, Red Team Fundamentals module
- **Creator:** TryHackMe official room
- **Official description:** "Learn how to apply Operations Security (OPSEC) process for Red Teams."

## Learning objectives

- Understand OPSEC (NIST definition) and apply its five-step process to red team operations: (1) identify critical information, (2) analyse threats, (3) analyse vulnerabilities, (4) assess risks, (5) apply appropriate countermeasures
- Recognise what counts as critical information for a red team — identities, plans, TTPs, OS/hosting provider, C2 framework, public IPs, registered domains, phishing sites, client data
- Apply the threat formula: `threat = adversary + intent + capability` — an adversary without intent or capability is not a threat
- Recognise OPSEC vulnerabilities and assess their risk based on the adversary's detection capability (SIEM/IDS)
- Apply countermeasures: separate IPs per activity, camouflage OS/hostnames, set a common user-agent, secure databases, keep client names off public channels

## Tools used

No exploitation tooling is run hands-on — this is a theory room. Tools and concepts discussed: Nmap (with `-sC` and `--script-args http.useragent="CUSTOM_AGENT"`), Metasploit Framework, THC-Hydra, Lynx text browser, Pentoo (offensive Linux distro), MITRE ATT&CK, Lockheed Martin Cyber Kill Chain, SIEM, IDS, VPN, Principle of Least Privilege (PoLP)

## Diagrams

### The five-step OPSEC process

```mermaid
flowchart LR
    A[1. Identify\ncritical information] --> B[2. Analyse\nthreats]
    B --> C[3. Analyse\nvulnerabilities]
    C --> D[4. Assess\nrisks]
    D --> E[5. Apply\ncountermeasures]
```

*Diagram: OPSEC is a five-step process, not a set of rules — each step feeds the next. Diagram created for this writeup.*

### Threat = adversary + intent + capability

```mermaid
flowchart TD
    A[Adversary] --> D{Threat?}
    B[Intent] --> D
    C[Capability] --> D
    D -->|All three present| E[Threat]
    D -->|Any one missing| F[Not a threat]
```

*Diagram: an adversary is only a threat when it has both intent and capability. Diagram created for this writeup.*

## Methodology

### 1. Learn the five OPSEC steps (Task 1)

Read Task 1 and memorise the five steps and the NIST definition of OPSEC: the process of identifying critical information and analysing friendly actions attendant to military operations and other activities to (a) identify those actions that can be observed by adversary intelligence systems, (b) determine indicators that adversary intelligence systems might obtain that could be interpreted or pieced together to derive critical information in time to be useful to adversaries, and (c) select and execute measures that eliminate or reduce to an acceptable level the vulnerabilities of friendly actions to adversary exploitation.

### 2. Critical information identification (Task 2)

Click **View Site** and work through the 5-question static quiz, marking each statement as critical information or not. Rule of thumb from the room: common/generic choices are **not** critical; distinctive choices **are** critical.

- A common browser such as Firefox — **not** critical information
- A distinctive tool such as the Lynx text browser — **critical information** (it fingerprints the operator)
- An offensive Linux distro running on a named cloud provider — **critical information**
- A phishing domain such as `webmai1.thm` — **critical information**

Answering all five correctly reveals the flag.

**Answer — flag: `THM{OPSEC_CRITICAL_INFO}`**

### 3. Threat analysis (Task 3)

Identify the adversaries — the blue team defending the target, plus malicious third parties who might observe the operation — and apply `threat = adversary + intent + capability`. Think of one adversary who is a threat and one who is not: an adversary with no intent to interfere, or no capability to detect the operation, is not a threat.

### 4. Vulnerability analysis (Task 4)

Judge each of the five scenarios as an OPSEC vulnerability (Y/N):

| Scenario | Answer | Why |
|----------|--------|-----|
| Red team uses THC-Hydra and Metasploit on the same system | Y | One system links two activities — correlation |
| Team member posts a photo of his cat every day, no identifying details, metadata stripped | N | No linkable information |
| Team goes for dinner, takes a photo, tags every member on social media | Y | Links team members together publicly |
| Team posts a list of clients it regularly conducts red team exercises with on its website | Y | Exposes client relationships |
| Team member posts a photo of her morning coffee | N | No linkable information |

### 5. Risk assessment (Task 5)

Reassess the Hydra + Metasploit scenario knowing the target uses a properly configured IDS: the detection likelihood makes the same vulnerability **high risk**. Risk depends on the adversary's detection capability — the same vulnerability is low risk against a weak defender and high risk against a SIEM/IDS-equipped one.

### 6. Countermeasures (Task 6)

Apply the countermeasure checklist — the fifth element of the OPSEC process:

- Use a separate public IP per activity (scanning, phishing, exploitation)
- Rename VMs/hosts to blend in — not `AttackBox` or `kali2021vm`
- Use a common user-agent instead of tool defaults
- Secure any database holding captured data
- Keep client names off public channels

### 7. More practical examples (Task 7)

Run the five-step process over the programs, OS and VM you use. Key example — Nmap's `-sC` scripts leak a `Nmap Scripting Engine` user-agent into web-server logs; mask it with a common browser user-agent:

```bash
nmap -sC --script-args http.useragent="Mozilla/5.0 (Windows NT 10.0; Win64; x64)" <target>
```

Then click **View Site** and complete the 4-case quiz. Each case asks you to classify statements as critical information / threat / vulnerability / risk / countermeasure; each answer is five digits separated by spaces. Completing all four cases reveals the final flag.

**Answer — flag: `THM{OPSEC-RED-TEAM}`**

> Note: the four intermediate 5-digit answers are not published in text in any public walkthrough (only their starting digit pairs are known), so they are not listed here — work them out in the room's quiz site.

### 8. Summary (Task 8)

Recap the five elements of the OPSEC process and how to apply them to the different aspects of your cybersecurity work. No graded answer.

## All Questions & Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | Aim to memorize the five steps of the OPSEC process as we explain each one in its own task. | No answer needed — read Task 1 |
| 2 | Click on View Site and follow through till you get the flag. | `THM{OPSEC_CRITICAL_INFO}` |
| 3 | Try to think of at least one adversary who is not a threat and one who is a threat. | No answer needed — reflect on `threat = adversary + intent + capability` |
| 4 | Your red team uses THC-Hydra to find the password for a specific login page, and uses the Metasploit framework on the same system as THC-Hydra. Would you consider this an OPSEC vulnerability? (Y/N) | `Y` |
| 5 | One red team member posts a photo of his cat every day (no identifying details, metadata stripped). Would this be considered an OPSEC vulnerability? (Y/N) | `N` |
| 6 | Your red team went for dinner, took a photo, and tagged every team member on a popular social media platform. Would you consider this an OPSEC vulnerability? (Y/N) | `Y` |
| 7 | Your red team posts on its website a list of clients you regularly conduct red team exercises with. Would you consider this an OPSEC vulnerability? (Y/N) | `Y` |
| 8 | One of your red team members posted a photo of her morning coffee. Would you consider this an OPSEC vulnerability? (Y/N) | `N` |
| 9 | Same Hydra + Metasploit setup; knowing your target uses a properly configured IDS, would you consider this vulnerability as high risk? (Y/N) | `Y` |
| 10 | This concludes the fifth element in the OPSEC process. Let's get ready before we apply all five elements to other instances of critical information. | No answer needed — apply the countermeasure checklist |
| 11 | Click on View Site and follow through till you get the flag. (4 cases; each answer is five digits separated by spaces.) | `THM{OPSEC-RED-TEAM}` — intermediate 5-digit answers not published in text sources; work them out in the quiz site |
| 12 | Memorise the five elements of the OPSEC process and learn how to apply them to the different aspects of your cybersecurity work. | No answer needed — recap |

## Key takeaways

- OPSEC is a five-step *process*, not a set of rules: identify critical information → analyse threats → analyse vulnerabilities → assess risks → apply countermeasures.
- A threat only exists when an adversary has both intent and capability.
- The most common OPSEC failure in the room's examples is correlation: one IP, one system, one hostname or one social-media post linking separate activities together.
- Risk depends on the adversary's detection capability — the same vulnerability is low risk against a weak defender and high risk against a SIEM/IDS-equipped one.
- Practical camouflage matters as much as tooling: rename hosts, blend user-agents, separate infrastructure per activity.

## Sources

- Official room: https://tryhackme.com/room/opsec
