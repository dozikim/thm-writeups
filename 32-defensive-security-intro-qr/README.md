# Defensive Security Intro

![32 Defensive Security Intro](../assets/defensive-security-intro-qr.jpg)

- **Room:** https://tryhackme.com/room/defensivesecurityintroQR
- **Difficulty:** Easy
- **Type:** Hands-on SOC scenario — simulated security dashboard, defend the site (interactive, no machine to deploy). This is the 15-minute QR variant of the room (slug `defensivesecurityintroQR`); it is a different room from the standard "Defensive Security Intro" (slug `defensivesecurityintro`), which has its own writeup.
- **Creator:** Not stated on the room page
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

This room puts you in the shoes of a defender watching a security dashboard while a hacker probes the site. There is no machine to deploy and no terminal work — everything happens by clicking through the simulated dashboard launched with "View Site".

### 1. You're the First Line of Defence

Defenders are the people whose job is to notice hackers, protect the company and stop them. When a hack is detected, a defender's job is to detect it and respond — not to attack back.

**Answer — what does a defender do when a hack is detected: `Detect and respond to attacks`**

### 2. Something Looks Wrong...

Click "View Site" to launch the simulated security dashboard. It holds alerts about everything happening on the company computers — the skill of a good defender is recognising the important alert among the noisy ones. Review the recent alerts: one external IP address is generating an unusually high number of requests compared to normal users. That volume anomaly is the suspicious alert.

**Answer — the IP address the attack is coming from: `32.122.195.63`**

### 3. What are Hackers Looking For?

Click "Investigate" in the security dashboard and look at the pages the hacker has tried to visit. The most recent page they found is an admin endpoint — the hacker is systematically guessing paths to find hidden pages, the same automated directory enumeration used to find hidden pages in the offensive room. Thinking about how a hacker works helps you understand what to defend.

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

Note: the four questions above are the complete question list from the official room page for this QR variant. The flag in question 4 is shown by the dashboard only after all three protections in Task 4 are turned on — it is not printed anywhere in the room text.

## Key takeaways

- Detection starts with baselines: the attack was visible because one IP's request volume was far above normal user behaviour. Without knowing what normal looks like, nothing looks suspicious.
- Investigate before you act: the IP alone does not say what the hacker wants — the pages they probed (admin endpoints) reveal the intent, which is automated directory enumeration.
- Response is layered: block the IP, slow the activity, and turn on lasting protection. One control stops this attack; the other two stop the next one.
- Offense and defence are two halves of one skill: attacking FakeBank taught how the break-in works; defending a site taught how it looks from the SOC and how it is stopped.

## Sources

- Official room: https://tryhackme.com/room/defensivesecurityintroQR
