# Advent of Cyber Prep Track

![34 Advent of Cyber Prep Track](../assets/advent-of-cyber-prep-track.jpg)

- **Room:** https://tryhackme.com/room/adventofcyberpreptrack
- **Difficulty:** —
- **Type:** Beginner warm-up track — 10 interactive "View Site" challenges, no machine to deploy, no terminal needed
- **Creator:** Not stated on the room page
- **Official description:** "Get ready for the Advent of Cyber 2025 with the 'Advent of Cyber Prep Track', a series of warm-up tasks aimed to get beginners ready for this year's event."

## Learning objectives

- Build a strong password that passes length, complexity, and breach-list checks
- Judge whether a suspicious file is malicious using a VirusTotal-style scan report
- Navigate Linux and Windows command lines to find hidden files (`ls`, `cat`, `dir /a`, `type`)
- Check whether an email address has appeared in a data breach
- Secure a router by replacing default credentials with a strong password
- Audit connected third-party apps and revoke one with excessive permissions
- Spot sensitive data (API keys, internal IPs, passwords, customer PII) leaking through an AI chatbot
- Identify a suspicious User Agent in HTTP logs

## Tools used

Web browser (TryHackMe "View Site" split-screen challenges), TryHackMe AttackBox (optional, for the Linux challenges) — no exploit tooling is needed for this room

## Diagrams

### The ten warm-up missions at a glance

```mermaid
flowchart TD
    A[1 Password Pandemonium\nstrong password] --> B[2 The Suspicious Chocolate.exe\nmalware triage]
    B --> C[3 Welcome to the AttackBox!\nLinux basics]
    C --> D[4 The CMD Conundrum\nWindows basics]
    D --> E[5 Linux Lore\nhidden files]
    E --> F[6 The Leak in the List\nbreach check]
    F --> G[7 WiFi Woes in Wareville\ndefault credentials]
    G --> H[8 The App Trap\nconnected apps]
    H --> I[9 The Chatbot Confession\nAI data leakage]
    I --> J[10 The Bunny's Browser Trail\nUser Agent analysis]
    J --> K[Ready for Advent of Cyber 2025]
```

*Diagram: the ten challenges run from basic hygiene (passwords, malware) through command-line skills to defender analysis (breaches, logs) — each one teaches one skill the main event will need. Diagram created for this writeup.*

### Defender instincts the track builds

```mermaid
flowchart LR
    subgraph Hygiene["Everyday hygiene"]
        P[Strong, unique\npasswords]
        D[No default\ncredentials]
        A[Audit app\npermissions]
    end
    subgraph Triage["Spot the suspicious"]
        M[Scan unknown files\nbefore opening]
        B[Check emails\nagainst breaches]
        U[Read logs for odd\nUser Agents]
    end
    subgraph Investigate["Dig deeper"]
        H[Find hidden files\nwith ls -la / dir /a]
        S[Flag sensitive data\nin AI chats]
    end
    Hygiene --> Triage
    Triage --> Investigate
```

*Diagram: the track's skills group into three defender habits — hygiene, triage, and investigation — and every challenge practises one of them. Diagram created for this writeup.*

## Methodology

This room has no machine to deploy and no shell work outside the browser. Every challenge loads its own interactive site: click **"View Site"** in the top-right corner of the task page — press it again for every new task, as each challenge loads a different site in a split-screen view (instructions on the left, challenge on the right). Each challenge ends by revealing a flag, which you submit as the task answer.

### 1. Welcome to Advent of Cyber 2025 — the story

The event is set in **Wareville**, home of *The Best Festival Company (TBFC)*, preparing for SOCMAS, the annual cyber celebration. Systems are glitching, passwords are failing, and the name **King Malhare** keeps coming up. Completing rooms earns raffle tickets for a prize draw worth over $150,000, and completing every room in the event earns a certificate of completion. The rules: no probing `.tryhackme.com` or the OpenVPN server, only hack machines deployed in rooms you have access to, never target other users, one account per person, no cheating and no bots.

**Answer — Task 1 ("Got it!") has no graded answer.**

### 2. How to use TryHackMe — the connection card

This task explains the three ways you will interact with labs during the event:

- **AttackBox** — an Ubuntu lab machine hosted in the cloud, free for 1 hour a day (unlimited if subscribed); start it with the "Start AttackBox" button.
- **Lab machines** — start with "Start Lab Machine"; the frame at the top of the room shows the machine's IP address and timer.
- **Split-screen / direct link / direct connection** — some machines open in a split-screen view, some give a direct link (deploy the machine first), and some allow RDP, SSH, or VNC with credentials shown in the task.

You can also use your own attacker machine instead of the AttackBox by connecting with OpenVPN.

**Answer — Task 2 ("Got it!") has no graded answer.**

### 3. Join our community — Discord and socials

The task points to the TryHackMe Discord (over 326,000 members) and social channels for daily challenge posts, giveaways, and support, plus the Advent of Cyber swag store.

**Answer — Task 3 ("Got it!") has no graded answer.**

### 4. Introduction — ten missions to join the SOCMAS Response Team

Before joining the SOCMAS Response Team, you complete **10 short missions**, each teaching an essential cyber security skill and uncovering clues for Advent of Cyber 2025. Every mission is started from its task page with the "View Site" button.

**Answer — Task 4 ("Warm me up!") has no graded answer.**

### 5. Challenge 1 — Password Pandemonium

An alert on your new TBFC workstation reports weak passwords on 73 accounts — even McSkidy's `P@ssw0rd123` is flagged. The challenge site asks you to create a replacement password that passes all checks:

1. At least 12 characters
2. Uppercase, lowercase, numbers, and symbols
3. Not present in the leaked password list

Enter a password meeting all three rules (for example, a long random passphrase with mixed case, digits, and symbols) and submit it — the site accepts it and reveals the flag.

**Answer — flag: `THM{StrongStart}`**

### 6. Challenge 2 — The Suspicious Chocolate.exe

A USB labelled "SOCMAS Party Playlist" contains `chocolate.exe`. Never trust a file by its name — scan it first:

1. Click **"Scan"** to run the file through the simulated VirusTotal-style tool.
2. Read the report: **49 engines clean, 1 engine flags it as malicious**.
3. Decide: one detection is enough — the file is **Dangerous**, not safe.

Selecting "Dangerous" reveals the flag. The lesson: a single malicious verdict among many clean ones is still a verdict, and a festive filename is not evidence of safety.

**Answer — flag: `THM{NotSoSweet}`**

### 7. Challenge 3 — Welcome to the AttackBox!

Your first terminal work: find the hidden welcome message inside the AttackBox.

```bash
ls
cd challenges/
cat welcome.txt
```

`ls` lists the files in the current directory, `cd challenges/` moves into the challenges folder, and `cat welcome.txt` prints the file's contents — the flag is in the welcome message.

**Answer — flag: `THM{Ready2Hack}`**

### 8. Challenge 4 — The CMD Conundrum

McSkidy's Windows workstation shows signs of tampering — files moved, logs wiped, a strange folder named `mystery_data`. The GUI does not show everything, so use the Windows Command Prompt:

```cmd
dir
dir /a
type hidden_flag.txt
```

`dir` lists the visible files; `dir /a` (the `/a` attribute switch) reveals hidden files, including `hidden_flag.txt`; `type hidden_flag.txt` prints its contents.

**Answer — flag: `THM{WhereIsMcSkidy}`**

### 9. Challenge 5 — Linux Lore

TBFC's delivery drones are glitching, and McSkidy's last login came from a Linux server. His home directory may hold a hidden message. In Linux, files starting with a dot (`.`) are hidden by default — plain `ls` will not show them:

```bash
cd /home/mcskidy/
ls -la
cat .secret_message
```

`cd /home/mcskidy/` enters his home directory, `ls -la` lists all files including hidden ones (`-l` for detail, `-a` for all), revealing `.secret_message`, and `cat .secret_message` prints the flag.

**Answer — flag: `THM{TrustNoBunny}`**

### 10. Challenge 6 — The Leak in the List

Rumours say TBFC's data has been leaked. Defenders check compromised accounts with tools like Have I Been Pwned:

1. Enter `mcskidy@tbfc.com` into the breach checker.
2. Review the results for each domain.
3. Identify the entry marked **"Compromised"** — that domain is where his data was stolen and leaked.

Submitting the compromised domain's result reveals the flag. Early breach detection is what lets a defender lock an account down before the attacker spreads.

**Answer — flag: `THM{LeakedAndFound}`**

### 11. Challenge 7 — WiFi Woes in Wareville

The TBFC drones are looping over Wareville Square — someone logged into the company router using default credentials:

1. Log in with the factory defaults: username `admin`, password `admin`.
2. Go to **"Security Settings"**.
3. Set a new strong password that passes the validation checks.

Saving the new password locks the router down and reveals the flag. Default credentials are the digital equivalent of leaving the front gate wide open.

**Answer — flag: `THM{NoMoreDefault}`**

### 12. Challenge 8 — The App Trap

McSkidy's social account is posting strange messages about "EASTMAS" — a suspicious third-party app may be behind it:

1. Review the list of connected apps.
2. Look for one with unusual permissions — a simple app asking for **"password vault"** or private-message access is the red flag.
3. Click **"Revoke Access"** on that app.

Revoking the over-privileged app reveals the flag. The lesson: audit connected apps regularly, because permissions are a backdoor if you never review them.

**Answer — flag: `THM{AppTrapped}`**

### 13. Challenge 9 — The Chatbot Confession

TBFC's AI assistant, **FestiveBot**, was meant to write cheerful emails, but it has been spilling secrets — internal URLs and even passwords. Playing the Data Privacy Officer:

1. Read each line of the chatbot conversation.
2. Select the messages containing sensitive information: **API keys or secrets, internal IP addresses, passwords or credentials, and customer PII**.
3. Submit your findings.

Identifying every leaking message reveals the flag. AI tools are powerful, but defenders must stop them from oversharing company data.

**Answer — flag: `THM{DontFeedTheBot}`**

### 14. Challenge 10 — The Bunny's Browser Trail

SOCMAS web servers show heavy traffic, and one log entry stands out:

> "User Agent: BunnyOS/1.0 (HopSecBot)"

A User Agent is the digital ID card a browser shows a website — it says "I'm Chrome on Windows" or "I'm Safari on an iPhone". Automated tools carry very different ID cards:

1. Read the provided web log entries, focusing on the quoted text at the end of each line.
2. Filter out the normals: Chrome, Firefox, Edge, Safari.
3. Select the odd one out — `BunnyOS/1.0 (HopSecBot)` — a bot, not a human browser.

Selecting the suspicious entry reveals the flag.

**Answer — flag: `THM{EastmasIsComing}`**

### 15. The Finish Line — warmed up

Completing all ten missions means you are warmed up for Advent of Cyber 2025, with hands-on practice in password creation, malware detection, Linux and Windows command lines, hidden-file discovery, breach verification, router security, third-party app inspection, AI oversharing detection, and log analysis — from Linux CLI to prompt injection, the skills the main event will build on.

**Answer — Task 15 ("Bring on Advent of Cyber 2025!") has no graded answer.**

## All Questions & Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | Got it! (Welcome to Advent of Cyber 2025) | No answer needed — read the task |
| 2 | Got it! (How to use TryHackMe) | No answer needed — read the task |
| 3 | Got it! (Join our community) | No answer needed — read the task |
| 4 | Warm me up! (Introduction) | No answer needed — read the task |
| 5 | What's the flag? (Challenge 1 — Password Pandemonium) | `THM{StrongStart}` |
| 6 | What's the flag? (Challenge 2 — The Suspicious Chocolate.exe) | `THM{NotSoSweet}` |
| 7 | What's the flag? (Challenge 3 — Welcome to the AttackBox!) | `THM{Ready2Hack}` |
| 8 | What's the flag? (Challenge 4 — The CMD Conundrum) | `THM{WhereIsMcSkidy}` |
| 9 | What's the flag? (Challenge 5 — Linux Lore) | `THM{TrustNoBunny}` |
| 10 | What's the flag? (Challenge 6 — The Leak in the List) | `THM{LeakedAndFound}` |
| 11 | What's the flag? (Challenge 7 — WiFi Woes in Wareville) | `THM{NoMoreDefault}` |
| 12 | What's the flag? (Challenge 8 — The App Trap) | `THM{AppTrapped}` |
| 13 | What's the flag? (Challenge 9 — The Chatbot Confession) | `THM{DontFeedTheBot}` |
| 14 | What's the flag? (Challenge 10 — The Bunny's Browser Trail) | `THM{EastmasIsComing}` |
| 15 | Bring on Advent of Cyber 2025! (The Finish Line) | No answer needed — read the task |

Note: the Challenge 10 flag (`THM{EastmasIsComing}`) is single-sourced from one public walkthrough — the other walkthrough used for this writeup omits the Challenge 10 answer. All other flags were confirmed by two independent walkthroughs.

## Key takeaways

- Strong passwords need length, mixed character classes, and absence from breach lists — even `P@ssw0rd123` fails that test.
- Never trust a file by its name: one malicious engine verdict among 49 clean ones still means the file is dangerous.
- Hidden files are a core investigation technique on both platforms — `ls -la` on Linux and `dir /a` on Windows — and dot-prefixed files are invisible to a plain `ls`.
- Default credentials (`admin`/`admin`) are an open door, and connected apps with excessive permissions are a backdoor — audit both regularly.
- AI chatbots leak what they are fed: API keys, internal IPs, passwords, and customer PII must never reach a chatbot, and defenders must be able to spot the leak in a transcript.
- Log analysis starts with knowing what normal looks like: a User Agent that is not a real browser (like `BunnyOS/1.0 (HopSecBot)`) stands out immediately once you compare it against Chrome, Firefox, Edge, and Safari.
- The Prep Track is a warm-up by design: ten small, single-skill missions that together cover the hygiene, triage, and investigation habits the main Advent of Cyber event builds on.

## Sources

- Official room: https://tryhackme.com/room/adventofcyberpreptrack
