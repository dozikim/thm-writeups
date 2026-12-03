# Security Principles

![30 Security Principles](../assets/security-principles.jpg)

- **Room:** https://tryhackme.com/room/securityprinciples
- **Difficulty:** —
- **Type:** Theory / reading room with two timed quiz games — no machine to deploy, no terminal needed
- **Creator:** Not stated on the room page
- **Official description:** "Learn about the security triad and common security models and principles."

## Learning objectives

- Explain the CIA security triad — Confidentiality, Integrity, Availability — and its opposite, the DAD triad (Disclosure, Alteration, Destruction/Denial)
- Compare the Bell-LaPadula, Biba, and Clark-Wilson security models and know which property each protects
- Apply Defence-in-Depth, Zero Trust, and Trust but Verify
- Use the five ISO/IEC 19249 design principles (Least Privilege, Attack Surface Minimisation, Centralized Parameter Validation, Centralized General Security Services, Preparing for Error and Exception Handling)
- Distinguish vulnerability, threat, and risk, and understand the cloud Shared Responsibility Model

## Tools used

Web browser (TryHackMe "View Site" quiz games), note-taking — no terminal, no machine to deploy, and no exploit tooling is needed for this room

## Diagrams

### CIA vs DAD — the triad and its mirror image

```mermaid
flowchart LR
    subgraph CIA["CIA — what we protect"]
        C[Confidentiality\nonly intended people\ncan access data]
        I[Integrity\ndata cannot be altered\nundetected]
        A[Availability\nsystem/service available\nwhen needed]
    end
    subgraph DAD["DAD — how it is attacked"]
        D[Disclosure\nopposite of\nConfidentiality]
        Al[Alteration\nopposite of\nIntegrity]
        De[Destruction / Denial\nopposite of\nAvailability]
    end
    C --- D
    I --- Al
    A --- De
```

*Diagram: each DAD attack targets exactly one CIA property — name the property that broke and you have named the attack. Diagram created for this writeup.*

### The three security models at a glance

```mermaid
flowchart TD
    BLP[Bell-LaPadula\nprotects Confidentiality\n"no read up, no write down"\nwrite up, read down]
    BIBA[Biba\nprotects Integrity\n"no read down, no write up"\nread up, write down]
    CW[Clark-Wilson\nprotects Integrity\nCDIs change only through\napproved procedures - TPs -\nchecked by IVPs]
    BLP -->|opposite concern| BIBA
    BIBA -->|same goal, different mechanism| CW
```

*Diagram: Bell-LaPadula guards secrecy, Biba and Clark-Wilson guard correctness — Biba by integrity levels, Clark-Wilson by approved procedures. Diagram created for this writeup.*

## Methodology

This room has no machine to deploy and no shell work. The work is reading each task carefully, then answering from the text — the two flags come from short timed quiz games launched with "View Site". Read the task first, then start the game: the clock runs while you play.

### 1. Introduction — know your adversary

The room opens with the framing idea: security is relative to the adversary. Protecting a laptop from a curious toddler and protecting technical designs worth millions from industrial espionage need completely different controls, and no solution is ever 100% secure — the goal is to make access harder for the adversary.

Key terms introduced here and used throughout the room:

- **Asset** — anything of value to protect: data, devices, services
- **Vulnerability** — a weakness an attacker could exploit
- **Threat** — a potential danger that could exploit a vulnerability
- **Risk** — how likely a threat is to exploit a vulnerability, and how much damage that would cause
- **Security control** — any measure that reduces risk, such as a lock, a password, or a firewall

**Answer — Task 1 is a reflective question ("Think how you would describe something as secure") with no graded answer.**

### 2. The CIA triad — and the flag game

Read the task, then play the game. The triad:

- **Confidentiality** — only the intended persons can access the data (online shopping: your card number goes only to the payment processor; a data breach disclosing it costs the company dearly)
- **Integrity** — data cannot be altered, and any alteration can be detected (an intruder changing your shipping address sends the parcel to someone else)
- **Availability** — the system or service is there when needed (a store website that is down loses the sale)

The emphasis need not be equal on all three: a university announcement is usually not confidential, but its integrity is critical.

Beyond CIA, the room adds **Authenticity** (the data really comes from the claimed source) and **Nonrepudiation** (the source cannot deny being the source) — think of a fake order for 1,000 cars: the company must confirm the order is authentic and the customer cannot later deny placing it. Donn Parker's 1998 **Parkerian Hexad** adds two more elements to the four above: **Utility** (information must be usable — an encrypted disk you have lost the key to is available but useless) and **Possession** (protecting information from unauthorised taking, copying, or control — a stolen backup drive, or ransomware encrypting your data, is a loss of possession).

The graded question is the flag at the end of the "View Site" game. The game is timed and asks five questions matching scenarios to Confidentiality, Integrity, or Availability — answer each by asking which property broke: data seen by the wrong eyes is Confidentiality, data changed is Integrity, data unreachable is Availability. Finish all five and the game shows the flag.

**Answer — flag: `THM{CIA_TRIAD}`**

### 3. DAD — the opposite of CIA

The DAD triad is the attacker's mirror of CIA:

- **Disclosure** is the opposite of Confidentiality
- **Alteration** is the opposite of Integrity
- **Destruction/Denial** is the opposite of Availability

Both questions are scenario-matching, and each scenario is lifted almost word-for-word from the task text:

- Customer records stolen and dumped online — the records were *disclosed*, so confidentiality broke.
- Main and backup power supplies both switched off, shutting down the whole network — the network was made *unavailable*, so availability broke.

**Answers — customer records dumped online: `Disclosure`; power supplies switched off, network shut down: `Destruction/Denial`**

Note the balance warning in the task: protecting confidentiality and integrity to an extreme can restrict availability, and pushing availability to an extreme can cost confidentiality and integrity. Good security balances the three.

### 4. The three security models — and the second flag game

Read the three models before starting the timed game:

- **Bell-LaPadula** — protects **confidentiality**. Simple Security Property ("no read up"): a lower-level subject cannot read a higher-level object. Star Security Property ("no write down"): a higher-level subject cannot write to a lower-level object. Summarised as "write up, read down". A soldier with Secret clearance cannot read a Top Secret file.
- **Biba** — protects **integrity**. Simple Integrity Property ("no read down"): a higher-integrity subject should not read from a lower-integrity object. Star Integrity Property ("no write up"): a lower-integrity subject should not write to a higher-integrity object. Summarised as "read up, write down" — the exact opposite of Bell-LaPadula, because one guards secrecy and the other guards correctness. A news editor publishes only from verified sources, never from rumours.
- **Clark-Wilson** — protects **integrity** through procedure, not levels. Constrained Data Items (CDIs) are the data whose integrity matters; Unconstrained Data Items (UDIs) are everything else, such as user input; Transformation Procedures (TPs) are the approved operations that may change CDIs; Integrity Verification Procedures (IVPs) check that CDIs are still valid. A bank teller changes balances only through the bank's transaction software.

The graded question is again the flag at the end of the "View Site" game — four timed questions matching rules and scenarios to the three models. The two rules to keep straight under time pressure: "can't read up, can read down" is Bell-LaPadula; "can read up, can't read down" is Biba.

**Answer — flag: `THM{SECURITY_MODELS}`**

### 5. Defence-in-Depth — layers, not a single lock

Defence-in-Depth (also called Multi-Level Security) is multiple layers of security so that no single control is the only thing standing between an attacker and the asset: a locked drawer, inside a locked room, inside a locked apartment, behind a locked building gate, with cameras along the way. Layers cannot stop every thief, but they block most and slow down the rest.

**Answer — Task 5 ("Make sure you have read the above") has no graded answer.**

### 6. ISO/IEC 19249 — five design principles, numbered 1–5

ISO/IEC 19249:2017 is a catalogue of architectural and design principles for secure products, systems, and applications. The room lists five *architectural* principles (Domain Separation, Layering, Encapsulation, Redundancy, Virtualization) and five *design* principles — the questions use only the design principles, and each answer is a single digit from 1 to 5:

1. **Least Privilege** — give only the permissions needed for the task ("need-to-know basis"); a user who only needs to view a document gets read rights, not write rights
2. **Attack Surface Minimisation** — reduce the vulnerabilities an attacker could use; hardening a Linux system includes disabling services you don't need
3. **Centralized Parameter Validation** — validate all input in one shared library or system, so one fix protects every form; invalid input is behind denial of service and remote code execution
4. **Centralized General Security Services** — centralise security services, e.g. one authentication server (Active Directory domain controllers checking every login) instead of each machine keeping its own user list
5. **Preparing for Error and Exception Handling** — design to fail safe (a crashed firewall blocks all traffic instead of allowing all) and never leak confidential information in error messages

Match each question to the principle by its scenario:

- Turning off an insecure server that is not critical to the business removes a vulnerability — that is shrinking the attack surface.
- Giving a new sales representative access only to the company products and prices is the minimum they need for the job — least privilege.
- A large chunk of ATM code handling unexpected situations (network disconnection, power failure) is preparing for errors and exceptions.

**Answers — turn off the insecure server: `2` (Attack Surface Minimisation); sales rep access only to products and prices: `1` (Least Privilege); ATM error-handling code: `5` (Preparing for Error and Exception Handling)**

### 7. Zero Trust versus Trust but Verify — ungraded exercise

- **Trust but Verify** — verify even when you trust an entity; verification usually means reviewing logs, which needs automated mechanisms (proxy, IDS/IPS) because no one can manually review everything a user does.
- **Zero Trust** — treat trust itself as a vulnerability: "never trust, always verify". Every entity is adversarial until proven otherwise, regardless of location or device ownership, and authentication and authorization are required before any resource is reached. A breach is then more contained. **Microsegmentation** — network segments as small as a single host, with authentication and ACL checks between segments — is one implementation.

The room includes a "Try it yourself" exercise with the answers printed in the room itself: a contractor's laptop downloads an unusually large amount of data overnight. Reviewing the laptop's proxy logs the next morning is **Trust but Verify** (access was already trusted; the check comes after, from the logs). Requiring the laptop to authenticate before reaching any file server, and microsegmenting the network so it can reach only the one host it needs, are **Zero Trust** (nothing is reachable until verified).

**Answer — Task 7 ("Make sure you have read the above") has no graded answer.**

### 8. Threat versus Risk — ungraded exercise

- **Vulnerability** — a weakness (a showroom's standard-glass doors and windows)
- **Threat** — a potential danger tied to that weakness (the glass can be broken)
- **Risk** — the likelihood of the threat exploiting the vulnerability and the resulting impact (how likely a window gets broken, and what that costs the business)

The hospital example in the room: a database system stores all medical records; news arrives that it is vulnerable and a working proof-of-concept exploit has been released. The released exploit makes the threat real, and from there you assess the risk and decide the next steps.

The room's "Try it yourself" exercise, with the answer printed in the room: a web server runs an old version with a publicly known flaw, attackers are scanning the internet for it, and the server holds the customer database. The unpatched software is the **vulnerability**, the attackers scanning for it are the **threat**, and the risk is high because exploitation is likely and the customer database makes the impact severe.

**Answer — Task 8 ("Make sure you have read the above") has no graded answer.**

### 9. Conclusion — the Shared Responsibility Model

The conclusion recaps CIA, DAD, the three models, ISO/IEC 19249, Defence-in-Depth, Trust but Verify, and Zero Trust, then adds the **Shared Responsibility Model** for cloud:

- **IaaS** (e.g. a virtual server on Amazon EC2) — the provider secures the data centres, physical hosts, and virtualization layer; you secure the operating system, applications, and data
- **PaaS** (e.g. Azure App Service) — the provider also manages the operating system and runtime; you secure your application code, its settings, and your data
- **SaaS** (e.g. Microsoft 365) — the provider runs the whole application; you remain responsible for your accounts, access settings, and the data you put in

In every model you keep responsibility for your data and for who can access it. The room points onward to the Intro to Cryptography room.

**Answer — Task 9 ("Make sure you have taken notes of all the key terms and acronyms we covered in this room") has no graded answer.**

## All Questions & Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | Think how you would describe something as secure. | No answer needed — reflective question |
| 2 | Click on "View Site" and answer the five questions. The game is timed, so review this task before you start. What is the flag that you obtained at the end? | `THM{CIA_TRIAD}` |
| 3 | The attacker managed to gain access to customer records and dumped them online. What is this attack? | `Disclosure` |
| 4 | A group of attackers were able to locate both the main and the backup power supply systems and switch them off. As a result, the whole network was shut down. What is this attack? | `Destruction/Denial` |
| 5 | Click on "View Site" and answer the four questions. The game is timed, so review the three models above before you start. What is the flag that you obtained at the end? | `THM{SECURITY_MODELS}` |
| 6 | Make sure you have read the above. (Defence-in-Depth) | No answer needed — read the task |
| 7 | Which principle are you applying when you turn off an insecure server that is not critical to the business? | `2` — Attack Surface Minimisation |
| 8 | Your company hired a new sales representative. Which principle are they applying when they tell you to give them access only to the company products and prices? | `1` — Least Privilege |
| 9 | While reading the code of an ATM, you noticed a huge chunk of code to handle unexpected situations such as network disconnection and power failure. Which principle are they applying? | `5` — Preparing for Error and Exception Handling |
| 10 | Make sure you have read the above. (Zero Trust versus Trust but Verify) | No answer needed — read the task |
| 11 | Make sure you have read the above. (Threat versus Risk) | No answer needed — read the task |
| 12 | Make sure you have taken notes of all the key terms and acronyms we covered in this room. | No answer needed — take notes |

Note: the five CIA game questions (Task 2) and the four security-model game questions (Task 4) are asked inside the timed "View Site" games, not as separate graded questions — the graded answer for each game is the flag it shows at the end. Answer the games by matching each scenario to the property or model it describes, using the task text above.

## Key takeaways

- CIA and DAD are the same triangle viewed from opposite sides: every attack is a disclosure, an alteration, or a destruction/denial, and naming the CIA property that broke names the attack.
- The three security models split cleanly by what they protect: Bell-LaPadula guards confidentiality ("no read up, no write down"), Biba guards integrity ("no read down, no write up"), and Clark-Wilson guards integrity through approved procedures (TPs) and checks (IVPs) instead of levels.
- ISO/IEC 19249's design principles are practical checklists, not abstractions: least privilege, attack surface minimisation, centralised validation, centralised security services, and preparing for errors map directly onto everyday decisions like turning off an unused server or scoping a new hire's access.
- Trust but Verify checks after the fact (logs); Zero Trust verifies before granting anything, wherever the device sits — microsegmentation is how that looks on a network.
- Vulnerability, threat, and risk are three different things: the weakness, the danger tied to it, and the likelihood × impact of it happening. Confusing them is how risk gets misjudged.
- No system is 100% secure, and extreme protection of one CIA property costs the others — security is a balance, layered (Defence-in-Depth) so that no single control is the only line of defence.

## Sources

- Official room: https://tryhackme.com/room/securityprinciples
