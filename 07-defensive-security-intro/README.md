# Defensive Security Intro

![07 Defensive Security Intro](../assets/defensive-security-intro.jpg)

- **Room:** https://tryhackme.com/room/defensivesecurityintro
- **Difficulty:** Easy
- **Type:** Walkthrough — hands-on SOC scenario, defend the site
- **Official description:** "Get a taster for how cyber defenders stop a hacker in this interactive scenario"

## Learning objectives

- Understand what a defender does when a hack is detected
- Read a security monitoring dashboard and spot the suspicious alert among the noise
- Investigate what a hacker is after by looking at the pages they tried to visit
- Stop an attack: block the attacker's IP, slow the activity, and turn on protection

## Tools used

TryHackMe lab (simulated security dashboard with Investigate view and protection controls), web browser. No command-line tools needed — the whole defence happens in the dashboard.

## Diagrams

### The defence loop — detect, investigate, stop

```mermaid
flowchart LR
    A[Dashboard alerts\nspot the suspicious one] --> B[Attacker IP\n32.122.195.63]
    B --> C[Investigate\nlatest URL found]
    C --> D[Block IP +\nslow activity]
    D --> E[Turn on protection\nflag appears]
```

*Diagram: the SOC workflow in miniature — an alert becomes an IP, investigating the IP shows what the hacker wants, and three protections end the attack. Diagram created for this writeup.*

### Offense vs defence — the same target, the other side

```mermaid
flowchart TD
    A[FakeBank] --> B[Attacker\nfinds hidden pages\nmoves money]
    A --> C[Defender\nwatches dashboard\nblocks the IP]
    B -.->|Offensive Security Intro| D[Break in]
    C -.->|This room| E[Detect + respond]
```

*Diagram: the previous room attacked FakeBank; this room defends a site against the same kind of directory-probing attack. Diagram created for this writeup.*

## Methodology

This room is the mirror image of Offensive Security Intro: you play a defender watching a security dashboard while a hacker probes the site.

### 1. You're the First Line of Defence

Defenders are the people whose job is to notice hackers, protect the company and stop them. When a hack is detected, a defender's job is to detect it and respond — not to attack back.

**Answer — what does a defender do when a hack is detected: `Detect and respond to attacks`**

### 2. Something Looks Wrong...

Click "View Site" to launch the simulated security dashboard. It holds alerts about everything happening on the company computers — the skill of a good defender is recognising the important alert among the noisy ones. Review the recent alerts: one external IP address is generating an unusually high number of requests compared to normal users. That volume anomaly is the suspicious alert.

**Answer — the IP address the attack is coming from: `32.122.195.63`**

### 3. What are Hackers Looking For?

Click "Investigate" in the security dashboard and look at the pages the hacker has tried to visit. The most recent page they found is an admin endpoint — the hacker is systematically guessing paths to find hidden pages, the same automated directory enumeration used to find `/bank-transfer` in the previous room. Thinking about how a hacker works helps you understand what to defend.

**Answer — the latest URL the hacker found: `https://fakebank.com/admin`**

### 4. Stop The Hack

Now stop the hacker in their tracks. The dashboard offers three protections, and all three must be turned on:

1. **Block the hacker's connection and IP address** (`32.122.195.63`)
2. **Slow the activity** — rate-limit how quickly the important pages can be accessed
3. **Turn on protection** — so another hack like this cannot happen again

When all three protections are on, the security dashboard shows a flag — proof the hacker has been stopped.

**Answer — flag: `THM{FAKEBANK-SECURED}`**

## All Questions & Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | What does a defender do when a hack is detected? | `Detect and respond to attacks` |
| 2 | What IP address is the attack coming from? | `32.122.195.63` |
| 3 | What is the latest URL the hacker found? | `https://fakebank.com/admin` |
| 4 | Copy the flag that appears when the hacker has been stopped | `THM{FAKEBANK-SECURED}` |

Note: this room was reworked in 2026 into the interactive dashboard scenario above — the question list here is taken from the current official room page. Older walkthroughs cover a previous theory version (Blue Team, SOC, DFIR, Ransomware, flag `THM{THREAT-BLOCKED}`).

## Key takeaways

- Detection starts with baselines: the attack was visible because one IP's request volume was far above normal user behaviour. Without knowing what normal looks like, nothing looks suspicious.
- Investigate before you act: the IP alone does not say what the hacker wants — the pages they probed (admin endpoints) reveal the intent, which is automated directory enumeration.
- Response is layered: block the IP, slow the activity, and turn on lasting protection. One control stops this attack; the other two stop the next one.
- Offense and defence are two halves of one skill: attacking FakeBank taught how the break-in works; defending a site taught how it looks from the SOC and how it is stopped.

## Sources

- Official room: https://tryhackme.com/room/defensivesecurityintro
