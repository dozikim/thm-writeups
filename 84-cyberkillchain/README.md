# Cyber Kill Chain

![84 Cyber Kill Chain](../assets/cyberkillchain.jpg)

- **Room:** https://tryhackme.com/room/cyberkillchain
- **Difficulty:** Medium
- **Duration:** 50 min
- **Type:** Walkthrough — theory / Q&A, Penetration Testing Foundations module (Jr Penetration Tester path); no lab machine, final static-site activity
- **Creator:** Not stated on the room page
- **Official description:** "Explore the Cyber Kill Chain by Lockheed Martin."

## Learning objectives

- The seven stages of the Cyber Kill Chain.
- Explore various attack examples within each stage.
- Visit different defence examples related to each stage.

## Tools used

Browser only. Each task pairs attack examples with defence examples for one stage, and Task 9 is a static-site activity matching examples to stages. Recommended prerequisite: the Cyber Security 101 path.

## Diagrams

### Seven stages, attack and defence at each

```mermaid
flowchart LR
    A[1 Reconnaissance<br/>Google Dorking] --> B[2 Weaponisation<br/>obfuscated macro]
    B --> C[3 Delivery<br/>malvertising, smishing]
    C --> D[4 Exploitation<br/>zero-day]
    D --> E[5 Installation<br/>web shell]
    E --> F[6 Command & Control<br/>DNS tunnelling, HTTPS]
    F --> G[7 Actions on Objectives<br/>exfiltration, ransomware]
```

*Diagram: Lockheed Martin's chain (2011) with this room's signature example per stage. Diagram created for this writeup.*

### Where defenders break it

```mermaid
flowchart TD
    A[Reduce OSINT exposure] --> B[Restrict macros]
    B --> C[Filter email / web delivery]
    C --> D[Patch + MFA]
    D --> E[Allowlisting + EDR]
    E --> F[Inspect DNS / HTTPS C2]
    F --> G[Least privilege, segmentation,<br/>DLP, backups]
```

*Diagram: one defensive control per stage — breaking any link stops the attack. Diagram created for this writeup.*

## Methodology

### 1. Introduction

Inspired by military kill chains, the Cyber Kill Chain was introduced by Lockheed Martin in 2011 to help organisations defend against cyber attacks by understanding how they are conducted. It divides an attack into **7** stages: Reconnaissance, Weaponisation, Delivery, Exploitation, Installation, Command & Control, and Actions on Objectives. Learning each stage improves the chance of breaking the chain mid-attack.

**Answer: `7`.**

### 2. Reconnaissance

Distinguish passive recon (OSINT, WHOIS/DNS, social media, **Google Dorking** — search engines revealing sensitive information and confidential files; no noise on the target) from active recon (port/vulnerability scanning, social engineering, physical recon). Checking the target's social media pages is **passive reconnaissance**. Defences: minimise public exposure, WHOIS privacy, monitor logs and traffic for scans.

**Answers: `Google Dorking`; `passive reconnaissance`.**

### 3. Weaponisation

The attacker builds or tailors a deliverable payload: exploit kits, malicious Office documents, code hidden in Word/PDF. **Obfuscation** makes the malicious code challenging to analyse and evades detection; the built-in Office feature that makes a malicious document possible is the **Macro**. Defences: user training, disable or restrict macros to signed/trusted, remove unnecessary software and features, Group Policy.

**Answers: `Obfuscation`; `Macro`.**

### 4. Delivery

The weapon is transmitted: phishing/spear phishing, malicious links, file-sharing platforms, social engineering, physical USB/DVD. **Malvertising** shows advertisements on legitimate websites to redirect users to malicious pages; **Smishing** sends text messages with malicious links or instructions to download malware. Defences: awareness training, email/web filtering, WAF, network monitoring, patch management.

**Answers: `Malvertising`; `Smishing`.**

### 5. Exploitation

The payload triggers via a software vulnerability, weak/default/phished credentials, misconfiguration, SQL injection, buffer overflow — or a **Zero-day exploit**, used before the vendor becomes aware of the vulnerability. **MFA** prevents an attacker gaining access even with valid login credentials. Defences: strong passwords plus MFA, patch management, vulnerability scanning, IPS, WAF.

**Answers: `Zero-day exploit`; `MFA`.**

### 6. Installation

Persistence is established: scheduled tasks/cron, startup scripts, new services/daemons, malware/backdoors/rootkits, LOLBins, and the **web shell** — executing operating system commands on the target via a web browser interface. **Allowlisting** prevents unauthorised software by only allowing approved applications to run. Defences: process/service monitoring, EDR, audits against a secure baseline.

**Answers: `web shell`; `allowlisting`.**

### 7. Command and Control (C2)

A covert channel over HTTP/HTTPS/DNS/SMTP, social media or cloud services, with DGA and Fast Flux for resilient domains. **DNS tunnelling** hides data within DNS queries; **HTTPS** smuggles data as encrypted web traffic. Defences: firewall/IDS/IPS monitoring, DNS query analysis (long or high-volume queries), web-traffic monitoring and content filtering, HTTPS inspection, honeypots.

**Answers: `DNS tunnelling`; `HTTPS`.**

### 8. Actions on Objectives

The final goal: **Data Exfiltration** (stealing sensitive files), service disruption, **Ransomware** (encrypting files and demanding payment for the decryption key), financial theft, espionage, lateral movement, ICS manipulation. The **principle of least privilege** limits who can access sensitive systems and data to minimise damage. Defences: DLP, backups and recovery, segmentation, strict access control, user-activity monitoring, EDR.

**Answers: `Data Exfiltration`; `principle of least privilege`; `Ransomware`.**

### 9. Conclusion

Complete the attached static-site activity — match the examples to their kill-chain stages (the examples reportedly change between attempts) — to reveal the flag, then submit it.

**Answer: `THM{CKC_NJHERDX327}` (Verify in lab).**

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 1 | How many phases comprise the Cyber Kill Chain? | `7` |
| 2 | What is the term for using search engines to reveal sensitive information and confidential files? | `Google Dorking` |
| 2 | What type of reconnaissance is it where the attacker checks the social media pages? | `passive reconnaissance` |
| 3 | What technique is mentioned to evade detection by making it challenging to analyse the malicious code? | `Obfuscation` |
| 3 | What built-in feature makes creating a malicious MS Office document possible? | `Macro` |
| 4 | What method involves showing advertisements on legitimate websites to redirect users to malicious pages? | `Malvertising` |
| 4 | What phishing attack sends text messages with malicious links or instructions to download malware? | `Smishing` |
| 5 | What type of exploit is used before the vendor becomes aware of a vulnerability? | `Zero-day exploit` |
| 5 | What technology is mentioned to prevent an attacker from gaining access even with valid login credentials? | `MFA` |
| 6 | What tactic allows attackers to execute operating system commands on a target via a web browser interface? | `web shell` |
| 6 | What technique is mentioned to prevent the execution of unauthorised or malicious software by only allowing approved applications to run? | `allowlisting` |
| 7 | What is the name of the tactic where data is hidden within DNS queries? | `DNS tunnelling` |
| 7 | What protocol would the attacker use to smuggle his data as encrypted web traffic? | `HTTPS` |
| 8 | What is the term for stealing sensitive files from a target network? | `Data Exfiltration` |
| 8 | What principle limits who can access sensitive systems and data to minimise damage caused by an attacker? | `principle of least privilege` |
| 8 | What type of attack involves encrypting files and demanding payment in exchange for the decryption key? | `Ransomware` |
| 9 | What is the flag after you complete the static site? | `THM{CKC_NJHERDX327}` — Verify in lab |

Note: 17 entries (9 tasks), all scored — no checkbox questions. Verification: slug `cyberkillchain`, Medium, 50 min, 9 tasks verified against Bharat's completed-list card (2026-12-14); the official room page confirms the description, introduction, learning objectives, prerequisite, and Task 1 (the rest is premium-locked in the public fetch), and the full 17-answer set is corroborated by three walkthroughs, one of which links to this exact slug. The Task 9 flag is corroborated by two walkthroughs but the static-site examples change per attempt, so it is marked Verify in lab. This is the Jr Penetration Tester / theory Cyber Kill Chain room (British spelling "Weaponisation") — not the Easy SOC Level 1 `cyberkillchainzmt` room written up separately in this batch, and not the scenario-based `cyberkillchainkk` variant.

## Key takeaways

- **The chain is a shared vocabulary** — name the phase (web shell = Installation, DNS tunnel = C2, encrypted files = Actions on Objectives) to turn alerts into an intrusion story and predict the next move.
- **Defenders only need to break one link** — reduce OSINT exposure, restrict macros, filter delivery, patch + MFA, allowlist + EDR, inspect DNS/HTTPS, cap blast radius with least privilege, segmentation, DLP, and backups.
- **Passive recon is invisible** — Google Dorking and social-media checks leave no trace on the target; absence of noise does not mean absence of an attacker.
- **Credentials are not identity** — MFA is the control that still works after a password is phished.
- **A client-side flag is not a security gate** — anything shipped to the browser for a static-site activity can be read from it; complete the exercise, but never design a real check that way.

## Sources

- Official room: https://tryhackme.com/room/cyberkillchain
