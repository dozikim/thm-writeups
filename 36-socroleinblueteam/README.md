# SOC Role in Blue Team

![36 SOC Role in Blue Team](../assets/socroleinblueteam.jpg)

- **Room:** https://tryhackme.com/room/socroleinblueteam
- **Difficulty:** Easy
- **Type:** Blue Team walkthrough room (SOC Level 1 path) — theory tasks plus one interactive "View Site" drag-and-drop challenge, no machine to deploy
- **Creator:** Not stated on the room page
- **Official description:** "Discover security roles and learn how to advance your SOC career, starting from the L1 analyst."

## Learning objectives

- Understand the concept and purpose of the Blue Team
- Explore the place of the SOC within the company structure
- Learn how the security hierarchy works — CEO, CISO, department managers, and technical staff
- Meet the Blue Team departments: SOC, CIRT, and the specialized defensive roles
- Compare an internal SOC with a Managed Security Services Provider (MSSP)
- Find out about your career path as a SOC L1 analyst and what comes next

## Tools used

Web browser (TryHackMe "View Site" drag-and-drop challenge in Task 5) — no exploit tooling is needed for this room

## Diagrams

### Where the SOC sits in the company

```mermaid
flowchart TD
    CEO[CEO\nbusiness strategy] --> CISO[CISO\nChief Information Security Officer\nsecurity strategy & decisions]
    CISO --> RT[Red Team\noffensive security\npentesters, ethical hackers]
    CISO --> BT[Blue Team\ndefensive security\nSOC analysts, engineers,\nincident responders]
    CISO --> GRC[GRC Team\ngovernance, risk & compliance\npolicies, PCI DSS, DORA]
    BT --> SOC[SOC\nfirst line of defense\ntriage & investigate alerts]
    BT --> CIRT[CIRT / CSIRT / CERT\nthe firefighters\ncritical or uncontrolled incidents]
    BT --> SPEC[Specialized roles\nDigital Forensics, Threat Intel,\nAppSec, AI Researcher]
```

*Diagram: the CISO reports to the CEO and oversees the Red Team, Blue Team, and GRC team; the SOC is the Blue Team's first line of defence, with CIRT called in when an incident goes out of control. Diagram created for this writeup.*

### The SOC career ladder

```mermaid
flowchart LR
    L1[SOC L1 Analyst\ntriage alerts\nescalate complex cases] --> L2[SOC L2 Analyst\ninvestigate advanced\nattacks]
    L2 --> ENG[SOC Engineer\nconfigure EDR / SIEM\nbuild detections]
    L2 --> CIRT2[CIRT\nincident response\nforensics & threat hunting]
    L2 --> MGR[Manager\nlead the SOC team]
    MGR --> CISO2[CISO\nown security strategy]
    L1 -.->|or join an| MSSP[MSSP\nManaged Security Services\nProvider — outsourced SOC\nfor many clients]
```

*Diagram: SOC L1 is the entry point; the natural next step is SOC L2, from where you can branch into engineering, incident response, or management — or start at an MSSP for broader, faster-paced exposure. Diagram created for this writeup.*

## Methodology

This room has no machine to deploy and no shell work. Read each task, answer the questions from the text, and complete the drag-and-drop challenge in Task 5 with the **"View Site"** button. There are no commands to run.

### 1. Introduction — where a SOC L1 analyst fits

You already met the SOC L1 analyst role in the **Junior Security Analyst Intro** room. This room answers the next questions: where does that role sit in a company structure, who oversees your team, what other security departments exist, and which skills do you need to climb the career ladder? The prerequisites are the Junior Security Analyst Intro room and a refresher on SOC Roles and Processes.

**Answer — Task 1 ("Let's find out!") has no graded answer.**

### 2. Security Hierarchy — who decides, and who defends

Cyber security priorities differ by company: law firms protect the privacy of legal documents, factories protect production-line availability, hospitals protect patient safety — so every company structures its security team differently. In a large company the chain looks like this: technical staff (SOC analysts) report to a department manager, the manager reports to the **CISO (Chief Information Security Officer)**, and the CISO reports to the CEO, who focuses on business strategy rather than technical detail. The CISO oversees the specialised teams:

- **Red Team** — offensive security experts, pentesters, ethical hackers who look for security issues
- **GRC Team** — specialists managing policies and ensuring compliance with regulations like PCI DSS
- **Blue Team** — defensive security experts like SOC analysts, engineers, or incident responders

In tiny companies the IT department does the securing; small-to-medium companies may have a single generic "Information Security" team.

**Answers — "Which senior role typically makes key cyber security decisions?" → `CISO`; "What is the common name for roles like SOC analysts and engineers?" → `Blue Team`.**

### 3. Meet the Blue Team — SOC, CIRT, and the specialists

The Blue Team is about **defensive** security: it constantly monitors for attacks and tries to respond to them quickly. Depending on company size and sector it usually counts **3 to 50 members** and includes these departments:

- **Security Operations Center (SOC)** — the central hub and first line of defence; handles alerts, investigates incidents, and configures detection tools. An efficient SOC is usually made of **L1 Analysts** (triage alerts, pass complex cases to L2), **L2 Analysts** (investigate more advanced attacks), **Engineers** (configure tools like EDR or SIEM), and a **Manager** (runs the whole SOC team).
- **Cyber Incident Response Team (CIRT)** — the "firefighters", also called CSIRT or CERT. Called in when SOC expertise is not enough or an incident goes out of control; members handle breaches without depending on tools like EDR or SIEM. Roles include forensics experts, threat hunters, malware analysts, and threat intelligence specialists. Real examples: JPCERT (Japan), Mandiant, and AWS CIRT.
- **Specialized defensive roles** — found in large companies, tech-focused startups, and government agencies: **Digital Forensics Analyst** (uncover hidden threats in disk and memory), **Threat Intelligence Analyst** (gather data about emerging threat groups), **AppSec Engineer** (maintain a secure software development lifecycle), and **AI Researcher** (study AI threats and how to defend against them).

**Answers — "Does Blue Team focus on defensive or offensive security?" → `defensive`; "Which department handles active or urgent cyber incidents?" → `CIRT`.**

### 4. Advancing SOC Career — internal SOC vs MSSP, and what comes after L1

Starting as a SOC L1 analyst is a great entry point: you deal with real attacks, protect the company from advanced threat groups, and learn a lot in the process. The room's suggested path:

1. Gain core SOC skills (SIEM, incident response) and practice them.
2. Be proactive — try CTFs, stay current with cyber news, and consider the **SAL1 certification**.
3. Prepare for interviews, learn the difference between an internal SOC and an MSSP, and apply for jobs.
4. After some time in a junior position, advance to more senior roles.

Not every organisation can run its own SOC, so many hire a **Managed Security Services Provider (MSSP)** — a company that delivers outsourced security services, most commonly SOC, to its clients. The trade-off:

| Aspect | Internal SOC | MSSP |
|---|---|---|
| Example | You work in a bank's SOC, protecting the bank's systems | You work for a global MSSP protecting sixty customers across Europe |
| Working pace | Usually calm shifts, little time pressure | Shifts start with a queue of urgent alerts |
| Security tools | Few tools, but you know them very well | Sixty diverse tools and platforms |
| Incident practice | Two major attacks in a year | Attacks and breaches every week |

The most natural next step after L1 is **SOC L2 analyst**, but other paths are open: engineering (if you enjoy building systems), CIRT (incident response), or management (leading teams, potentially becoming a CISO). The first year or two is for gaining real work experience.

**Answers — "How would you call a cyber security company providing SOC services?" → `MSSP`; "Which role naturally continues your SOC L1 analyst journey?" → `SOC L2 Analyst`.**

### 5. Final Challenge — you are the CISO of TrySecureMe

Imagine yourself as CISO of **TrySecureMe**, a big multinational company. Seven incidents are happening at the same time, and you must choose the right people to deal with each one. Open the attached website with the **"View Site"** button (resize or open it full screen for a better view), then drag and drop the seven roles on the left onto the incidents on the right. If your choices are correct, you claim the flag. You can reset the website at any time with the **Reset** button.

The seven incidents and the role for each:

| Incident | Who handles it | Why |
|---|---|---|
| SIEM created an alert about FW-NY-01 firewall brute-force | SOC L1 Analyst | Triaging a fresh alert is the classic L1 first-response job |
| HR manager Anna launched a phishing malware — deep analysis needed | SOC L2 Analyst | Investigating a phishing malware is a more advanced attack |
| The office in France was hit with ransomware — immediate response required | CERT Lead | CIRT are the first responders when SOC expertise is not enough |
| Servers storing credit cards require a PCI DSS audit | GRC Auditor | Audits and compliance are a GRC job |
| Who can check the new version of tryhackme.thm for vulnerabilities? | Penetration Tester | Finding vulnerabilities in websites and apps is a Red Team job |
| The SIEM is unavailable due to a storage limit | SOC Engineer | Fixing a broken security tool is engineering work |
| FIN7 threat group actively targets the company — analyse their tactics | Threat Researcher | Researching threat groups and APTs is the threat researcher's job |

Matching all seven correctly reveals the flag: **"TrySecureMe is secured. WOO!"**

**Answer — flag: `THM{trysecureme_is_secured!}`**

### 6. Conclusion — what comes next

You now know how the SOC team works, where it sits in the security structure, and what to do to start your career journey. The room points you to the next rooms in the SOC Level 1 path: **Humans as Attack Vectors** and **Systems as Attack Vectors**, which cover what the SOC actually protects.

**Answer — Task 6 ("Complete the room!") has no graded answer.**

## All Questions & Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | Let's find out! (Task 1 — Introduction) | No answer needed — read the task |
| 2 | Which senior role typically makes key cyber security decisions? (Task 2 — Security Hierarchy) | `CISO` |
| 3 | What is the common name for roles like SOC analysts and engineers? (Task 2 — Security Hierarchy) | `Blue Team` |
| 4 | Does Blue Team focus on defensive or offensive security? (Task 3 — Meet the Blue Team) | `defensive` |
| 5 | Which department handles active or urgent cyber incidents? (Task 3 — Meet the Blue Team) | `CIRT` |
| 6 | How would you call a cyber security company providing SOC services? (Task 4 — Advancing SOC Career) | `MSSP` |
| 7 | Which role naturally continues your SOC L1 analyst journey? (Task 4 — Advancing SOC Career) | `SOC L2 Analyst` |
| 8 | What flag did you claim after completing the final challenge? (Task 5 — Final Challenge) | `THM{trysecureme_is_secured!}` |
| 9 | Complete the room! (Task 6 — Conclusion) | No answer needed — read the task |

Note: all nine answers were confirmed by two independent public walkthroughs against the official room page. The seven role-to-incident matchings in Task 5 are not separately graded questions — the room only grades the final flag — and the matchings themselves come from a single walkthrough, though each one follows directly from the role descriptions in the room's own Tasks 3 and 4 text.

## Key takeaways

- The security hierarchy in a large company runs CEO → CISO → department managers → technical staff; the CISO makes the key cyber security decisions so the CEO can stay focused on business strategy.
- Red Team attacks, Blue Team defends, GRC keeps the company compliant — and the SOC is the Blue Team's first line of defence, with CIRT as the firefighters for incidents that go out of control.
- A SOC is typically L1 analysts (triage and escalate), L2 analysts (deep investigations), engineers (EDR/SIEM configuration), and a manager — plus specialised roles like digital forensics, threat intelligence, AppSec, and AI research in bigger organisations.
- An internal SOC gives depth (few tools, deep expertise, calm shifts); an MSSP gives breadth (many clients and tools, high alert volume, attacks every week) — both are valid first jobs.
- SOC L1 is the entry point and SOC L2 is the natural next step, with engineering, CIRT, and management as branches after that; the SAL1 certification and CTF practice are the room's recommended accelerators.
- Matching the right role to the right incident is the core SOC skill the final challenge tests: triage goes to L1, deep analysis to L2, emergencies to CIRT, audits to GRC, tooling problems to engineers, and threat-group research to threat researchers.

## Sources

- Official room: https://tryhackme.com/room/socroleinblueteam
