# Phishing - Phishmas Greetings

![53 Phishing - Phishmas Greetings](../assets/spottingphishing-aoc2025-r2g4f6s8l0.jpg)

- **Room:** https://tryhackme.com/room/spottingphishing-aoc2025-r2g4f6s8l0
- **Difficulty:** Easy (beginner — the CrackingStation walkthrough lists "Level: beginner"; the room page's text fetch does not expose the difficulty badge)
- **Duration:** Not stated on the room page
- **Type:** Advent of Cyber 2025 — Day 12: phishing email triage in the Wareville Email Threat Inspector
- **Creator:** Not stated on the room page
- **Official description:** "Learn how to spot phishing emails from Malhare's Eggsploit Bunnies sent to TBFC users."

## Learning objectives

- Spotting phishing emails
- Learn trending phishing techniques
- Understand the differences between spam and phishing

## Tools used

A web browser in the AttackBox — the whole room is done in the Wareville Email Threat Inspector web app at `https://LAB_WEB_URL.p.thmlabs.com` (the link appears once the target machine boots, about 2–3 minutes; a 502 means it is still booting). No nmap, SSH, or terminal exploitation is needed. The inspector's automatic classification is disabled, so every email is triaged by hand.

## Diagrams

### The triage loop — six emails, one decision each

```mermaid
flowchart TD
    A[Open the Wareville Email\nThreat Inspector\n6 unclassified emails] --> B[Pick an email\nunder Available Emails]
    B --> C[Read the From: and subject\nis the sender who they claim?]
    C --> D[Check Headers\nAuthentication-Results:\nSPF / DKIM / DMARC]
    D --> E[Check Return-Path\ndoes it match the sender?]
    E --> F[Check body, links\nand attachments\nreal file type? fake login?]
    F --> G[Pick the signals you found\nat least 3 for a phishing mail]
    G --> H{Classification\naccepted?}
    H -->|Yes| I[Flag revealed\nnext email]
    H -->|No| C
    I --> J{All 6 classified?}
    J -->|No| B
    J -->|Yes| K[SOC-mas saved]
```

*Diagram: every email goes through the same four checks — sender, headers, Return-Path, body/attachments — before you commit a classification. Diagram created for this writeup.*

### Spoofing — the display name lies, the headers don't

```mermaid
flowchart LR
    A[Email arrives\nFrom: McSkidy @ TBFC] --> B{Authentication-Results}
    B -->|spf=pass\ndkim=pass\ndmarc=pass| C[Probably genuine\nkeep checking]
    B -->|spf=fail\ndkim=fail\ndmarc=fail| D[Spoofed — the sender\nis not who they claim]
    D --> E[Return-Path check]
    E -->|matches sender| F[Inconclusive\nlook at the body]
    E -->|points elsewhere\ne.g. zxwsedr@easterbb.com| G[Confirmed spoof\nreport as phishing]
    C --> H[Still check intent:\nmarketing mail with no\nmalicious aim = spam]
```

*Diagram: SPF, DKIM and DMARC failing together is the strongest single spoofing signal in this room; the Return-Path names the real sender. Diagram created for this writeup.*

## Methodology

The story: McSkidy has disappeared, TBFC's Email Protection Platform is down, and the SOC team suspects Malhare's Eggsploit Bunnies have sent phishing messages to TBFC users to steal credentials and disrupt SOC-mas. You join the Incident Response Task Force to triage the inbox manually. There is no penalty for a wrong classification — the inspector tells you immediately whether your chosen signals are right, and you can retry until they are.

### 1. Introduction — start the machine

Start the target machine and the AttackBox (about 2–3 minutes to boot), then open the Wareville Email Threat Inspector at the `https://LAB_WEB_URL.p.thmlabs.com` link the room gives you. The room first teaches the concepts: phishing vs spam (spam is bulk marketing noise; phishing is a precision strike aimed at credentials, malware delivery, data exfiltration or financial fraud), and the techniques to watch for — impersonation, social engineering, typosquatting, punycode, spoofing and malicious attachments.

**Answer — "I have access to the Wareville Email Threat Inspector!": No answer needed — checkbox.**

### 2. Spotting Phishing Emails — triage all six messages

The inspector holds six emails. For each one, read the sender and subject, open the **Headers** view to check `Authentication-Results` (SPF / DKIM / DMARC) and `Return-Path`, inspect any attachment's real file type, then select the signals you found (three clear signals for each phishing mail) and submit the classification. A correct classification reveals that email's flag.

**Email 1 — spoofing + urgency + fake invoice.** The display name and `From:` look internal, but the headers give it away: `Authentication-Results` shows `spf=fail`, `dkim=fail` and `dmarc=fail`, and the `Return-Path` does not match the advertised sender. The body pushes urgency and a fake invoice.

**Answer — "Classify the 1st email, what's the flag?": `THM{yougotnumber1-keep-it-going}`**

Classification: Phishing – Spoofing, Sense of Urgency, Fake Invoice.

**Email 2 — "New Audio Message from McSkidy": malicious attachment.** The body claims a voice message from McSkidy, but the attachment is an `.html` file (`Play-Now.mp3-29a-otpqw-warq-29.html`) masquerading as an MP3 — HTML/HTA attachments run without browser sandboxing, so this is a live grenade, not audio. The headers fail SPF, DKIM and DMARC as well, and the `Return-Path` is `zxwsedr@easterbb.com`, not a TBFC address.

**Answer — "Classify the 2nd email. What's the flag?": `THM{nmumber2-was-not-tha-thard!}`**

Classification: Phishing – Impersonation, Spoofing, Malicious Attachment.

**Email 3 — "URGENT: McSkidy VPN access for incident response": impersonation + social engineering.** The sender impersonates McSkidy from a free Gmail domain instead of TBFC's domain, the body is full of urgency words ("urgent", "immediately"), it tries to move the conversation off official channels to a personal email (side channel), and the ask is VPN credentials (malicious intention).

**Answer — "Classify the 3rd email. What's the flag?": `THM{Impersonation-is-areal-thing-keepIt}`**

Classification: Phishing – Impersonation, Social Engineering Text, Sense of Urgency.

**Email 4 — Dropbox share from an external domain.** The mail shares a document via Dropbox, but the sharing account is on `outlook.com` instead of the company domain `tbfc.com` — a domain mismatch on a trusted file-sharing service, a classic modern lure (legitimate app, fake login or malicious file waiting behind it).

**Answer — "Classify the 4th email. What's the flag?": `THM{Get-back-SOC-mas!!}`**

Classification: Phishing – Impersonation, External Sender Domain, Social Engineering Text.

**Email 5 — spam, not phishing.** This one is a marketing/logistics email for the SOC-mas event. The authentication headers pass, the `Return-Path` matches the sender, and there is no attachment and no link. Its intention is pure promotion — annoying, but not a threat.

**Answer — "Classify the 5th email. What's the flag?": `THM{It-was-just-a-sp4m!!}`**

Classification: Spam.

**Email 6 — "TBFC-IT shared "Christmas Laptop Upgrade Agreement" with you": punycode.** The sender domain looks like TBFC-IT, but one letter is a Latin `ƒ` instead of an ASCII `f` — a punycode look-alike domain. Check the `Return-Path` header: it shows the ACE-encoded form of the domain (the `xn--` prefix), exposing the non-ASCII characters. The lure is an attractive laptop-upgrade proposal via OneDrive, a legitimate app abused for credibility.

**Answer — "Classify the 6th email. What's the flag?": `THM{number6-is-the-last-one!-DX!}`**

Classification: Phishing – Impersonation, Typosquatting/Punycode, Social Engineering Text.

**Answer — "If you enjoyed today's room, you can explore the Phishing Analysis Tools room in detail!": No answer needed.**

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 1 | I have access to the Wareville Email Threat Inspector! | No answer needed — checkbox |
| 2 | Classify the 1st email, what's the flag? | `THM{yougotnumber1-keep-it-going}` |
| 2 | Classify the 2nd email. What's the flag? | `THM{nmumber2-was-not-tha-thard!}` |
| 2 | Classify the 3rd email. What's the flag? | `THM{Impersonation-is-areal-thing-keepIt}` |
| 2 | Classify the 4th email. What's the flag? | `THM{Get-back-SOC-mas!!}` |
| 2 | Classify the 5th email. What's the flag? | `THM{It-was-just-a-sp4m!!}` |
| 2 | Classify the 6th email. What's the flag? | `THM{number6-is-the-last-one!-DX!}` |
| 2 | If you enjoyed today's room, you can explore the **Phishing Analysis Tools** room in detail! | No answer needed |

Note: 8 entries (2 tasks) — 6 scored questions plus 2 no-answer items. Every question above is taken verbatim from the official room (the room page's text fetch does not include the questions section, so the wording is reproduced from the walkthroughs, which quote the room's Q&A). All six flags agree across three independent walkthroughs (CrackingStation, Motasem Notes, Fazal), with one spelling conflict on the 3rd flag, read this: CrackingStation prints `THM{Impersonation-is-aral-thing-keepIt}` ("aral"), while Motasem Notes and Fazal both print `THM{Impersonation-is-areal-thing-keepIt}` ("areal"). This writeup uses "areal", which two independent authors agree on; if it ever fails in the lab, try the "aral" variant. The flags are lab-only values revealed by a correct classification — they cannot be verified from any public page; re-run the lab and classify each email to confirm. Two smaller caveats: the live room page now renders the 3rd email's subject as "URGENT: McSkidy access for incident response", while the walkthroughs quote it as "URGENT: McSkidy VPN access for incident response" — the room text appears to have been edited since the walkthroughs were written. And the 2nd email's attachment name contains a random-looking middle segment (`Play-Now.mp3-29a-otpqw-warq-29.html`), which may vary per lab instance — identify it by the `.html` extension, not the exact name. This is Advent of Cyber 2025 Day 12 — not Day 2 "Phishing - Merry Clickmas" (already published in Batch 8), which is about building a phishing campaign from the attacker's side; this room is the defender's side.

## Key takeaways

- **The display name is a mask; the headers are the DNA test** — a perfect-looking `From:` means nothing if SPF, DKIM and DMARC all fail and the `Return-Path` points elsewhere.
- **Look for the intention behind the email** — a marketing mail with passing authentication and no links is spam, not phishing; the same inbox can hold both.
- **Free domains impersonating internal staff are a giveaway** — a "McSkidy" asking for VPN credentials from Gmail is not McSkidy.
- **Check the real file type, not the advertised one** — a "voicemail" that is actually an `.html` file is a script waiting to run, not audio.
- **Look-alike domains beat the eye, not the headers** — a Latin `ƒ` for an `f` is invisible at a glance; the ACE-encoded `Return-Path` exposes it.
- **Modern phishing steals access, not just drops malware** — legitimate apps (OneDrive, Dropbox) and fake login pages are the lure now, because they sail past reputation filters.

## Sources

- Official room: https://tryhackme.com/room/spottingphishing-aoc2025-r2g4f6s8l0
