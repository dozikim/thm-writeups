# Defensive Security Intro

![35 Defensive Security Intro](../assets/defensive-security-intro-exp.jpg)

- **Room:** https://tryhackme.com/room/defensivesecurityintroexp
- **Difficulty:** Easy
- **Type:** Walkthrough — hands-on SOC scenario, defend the site (10-minute variant)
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

### The four tasks — detect, investigate, stop

```mermaid
flowchart TD
    T1[Task 1 — You're the First Line of Defence\nWhat does a defender do\nwhen a hack is detected?]
    T2[Task 2 — Something Looks Wrong...\nReview the dashboard alerts\nfind the suspicious IP]
    T3[Task 3 — What are Hackers Looking For?\nClick Investigate\nfind the latest URL found]
    T4[Task 4 — Stop The Hack\nBlock the IP, slow the activity,\nturn on protection → flag]
    T1 --> T2
    T2 --> T3
    T3 --> T4
```

*Diagram: the room is a single straight run — each task hands its answer to the next, and the flag only appears once all three protections are on. Diagram created for this writeup.*

### Spotting the attacker in the noise

```mermaid
flowchart LR
    subgraph Noise["Normal dashboard traffic"]
        N1[Routine alerts]
        N2[Normal user requests]
    end
    subgraph Signal["The suspicious alert"]
        S1[One external IP]
        S2[Unusually high\nrequest volume]
        S3[Rapid URL\ndiscovery attempts]
    end
    Noise -->|stands out by volume| Signal
    Signal -->|investigate| IP[Attacker IP\n32.122.195.63]
    IP -->|latest page found| URL[https://fakebank.com/admin]
```

*Diagram: the attack is visible because one IP's request volume is far above normal user behaviour — volume is the signal, the alert list is the noise. Diagram created for this writeup.*

## Methodology

This room drops you straight into a defender's chair: a hacker is probing a company's website, and you watch it happen on a simulated security dashboard, work out what they want, and stop them. There is no machine to deploy and no shell work — every step happens by clicking in the dashboard launched with "View Site".

### 1. You're the First Line of Defence

Defenders are the people whose job is to notice hackers, protect the company, and stop them. When a hack is detected, a defender's job is to detect it and respond — not to attack back.

**Answer — what does a defender do when a hack is detected: `Detect and respond to attacks`**

### 2. Something Looks Wrong...

Click "View Site" to launch the simulated security dashboard. It holds alerts about everything happening on the company computers — the skill of a good defender is recognising the important alert among the noisy ones. Review the recent alerts: one external IP address is generating an unusually high number of requests compared to normal users. That volume anomaly is the suspicious alert.

**Answer — the IP address the attack is coming from: `32.122.195.63`**

### 3. What are Hackers Looking For?

Click "Investigate" in the security dashboard and look at the pages the hacker has tried to visit. The hacker is systematically guessing paths to find hidden pages — automated directory enumeration. The most recent page they found is an admin endpoint.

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

Note: this is the 10-minute Easy variant of the room (slug `defensivesecurityintroexp`), a different room from the 25-minute standard "Defensive Security Intro" (slug `defensivesecurityintro`) and the 15-minute variant (slug `defensivesecurityintroQR`). The question list here is taken from the current official page for this exact slug. The room text itself names the attacker IP (`32.122.195.63`) in Task 4, and the URL and flag are confirmed by the October 2026 walkthrough of this same four-task dashboard scenario — but no public walkthrough names the `exp` slug explicitly, so re-check the flag in the lab if it is ever rejected.

## Key takeaways

- Detection starts with baselines: the attack was visible because one IP's request volume was far above normal user behaviour. Without knowing what normal looks like, nothing looks suspicious.
- Investigate before you act: the IP alone does not say what the hacker wants — the pages they probed (an admin endpoint) reveal the intent, which is automated directory enumeration.
- Response is layered: block the IP, slow the activity, and turn on lasting protection. One control stops this attack; the other two stop the next one.
- Defenders detect and respond — they do not attack back. The whole job in this room is triage, investigation, and containment, in that order.

## Sources

- Official room: https://tryhackme.com/room/defensivesecurityintroexp
