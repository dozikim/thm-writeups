# Cache Me Outside

![107 Cache Me Outside](../assets/cachemeoutside.jpg)

- **Room:** https://tryhackme.com/room/cachemeoutside
- **Difficulty:** Medium
- **Duration:** 60 min
- **Type:** OSINT challenge — identify a retired hacker from public profiles, exposed metadata, an email auto-reply, and image geolocation; includes an active-OSINT step inside the controlled challenge setup
- **Creator:** Not stated
- **Official description:** "Can you find this ex hacker turned outdoorsman?"

## Learning objectives

- Pivot from a single leaked screenshot to a public profile, then across platforms by linked accounts and username reuse.
- Extract an accidentally exposed email address from Git commit metadata, even when a repository looks empty.
- Recognise how an out-of-office auto-reply signature can leak a phone number and confirm an identity.
- Geolocate a social-media photo from small visual clues — signage, a country-code domain, tram infrastructure, and street layout.
- Narrow a city-level geolocation to one exact tram station by matching the post's context against map and street-level evidence.

## Tools used

A web browser, Komoot, GitHub, Git (`git clone`, `git log`) or GitHub's `.patch` view of a commit, an email account for the controlled auto-reply step, username search across Instagram/Threads, a search engine, and Google Maps (including Street View) for geolocation. No target machine or VPN is needed — this is an OSINT trail across public services.

## Diagrams

### The identity trail — screenshot to phone number

```mermaid
flowchart LR
    A[Conversation screenshot<br/>in the room] --> B[Komoot profile<br/>Jim Lee]
    B --> C[Linked GitHub<br/>jiml33t]
    C --> D[jiml33t repository<br/>single initial commit]
    D --> E[Commit metadata<br/>jimleepro1@gmail.com]
    E --> F[Send email<br/>controlled challenge step]
    F --> G[Auto-reply signature<br/>phone number]
```

*Diagram: each hop is a small public leak — a profile link, a linked account, commit metadata, and finally an auto-reply that hands over the phone number. Diagram created for this writeup.*

### The location trail — username to tram station

```mermaid
flowchart TD
    A[Username reuse<br/>jiml33t] --> B[Instagram / Threads<br/>@jiml33t]
    B --> C[Threads post 7 May 2026<br/>tram to a French supermarket]
    C --> D[Photo clue<br/>irigatii.ro sign]
    D --> E[.ro domain<br/>Romania, not France]
    E --> F[Maps + Street View match<br/>Timisoara]
    F --> G[Auchan supermarket<br/>near the tram line]
    G --> H[Piata Gheorghe<br/>Domasneanu (Auchan)]
```

*Diagram: the post tries to point at France with a French supermarket, but the signage and street scene place the photo in Romania, and the supermarket clue then pins the exact station. Diagram created for this writeup.*

## Methodology

This room is a controlled OSINT exercise: the profiles and mailbox were set up for the challenge. In the real world, interacting with a discovered person's accounts or infrastructure can alert them and should only be done with proper authorisation — the room itself flags the email step as active OSINT that is part of its controlled setup.

### 1. The screenshot — a Komoot profile

The room opens with a leaked conversation screenshot. Buried in it is a Komoot profile link:

```text
https://www.komoot.com/user/5667624959835
```

The profile belongs to **Jim Lee** — the retired hacker's full name — and, usefully, it links out to his GitHub account. That is the first pivot: one platform's public profile naming the next.

**Answer — full name: Jim Lee.**

### 2. GitHub — commit metadata leaks the email

The linked GitHub account is `jiml33t`, and it has a repository of the same name. The repository looks almost empty — a single initial commit — but "empty" repositories still carry commit metadata. Clone it and inspect the log, or append `.patch` to the commit URL on GitHub to see the raw author headers:

```bash
git clone https://github.com/jiml33t/jiml33t.git
cd jiml33t
git log
# Author: ... <jimleepro1@gmail.com>
```

```text
# Equivalent without cloning — view the commit as a patch:
https://github.com/jiml33t/jiml33t/commit/<commit-hash>.patch
```

The commit author email is the accidentally exposed address:

**Answer — exposed email: `jimleepro1@gmail.com`.**

### 3. The auto-reply — phone number in the signature

Searching the open web for the phone number goes nowhere; the intended step is the active one the room warns about. Send an email to the exposed address and the mailbox answers with an out-of-office auto-reply: he is away preparing for a marathon, and the signature — "JIM LEE, CYBERSECURITY CONSULTANT, L33T SECURITY" — includes his phone number for urgent contact. The signature also independently confirms the Jim Lee identity from step 1.

**Answer — phone number: Verify in lab — send an email to `jimleepro1@gmail.com` and read the phone number in the auto-reply signature** (the number is not printed as text in public walkthroughs; it appears only in screenshots/redacted form, so no value is claimed here).

### 4. Username reuse — Instagram and Threads

The handle `jiml33t` is reused on social media. Searching it finds an Instagram account and a linked Threads profile, `@jiml33t`. A Threads post dated 7 May 2026 says he finished his last run before the big day (the marathon from the auto-reply) and is taking the tram to get coffee at his favourite French supermarket. The attached photo is the geolocation evidence.

### 5. Geolocating the photo — Romania, not France

The "French supermarket" line is a decoy for the country. The photo's road design, tram infrastructure, buildings, and urban layout look Eastern European, and there is a harder clue: signage in the image reads `irigatii.ro`. The `.ro` domain is Romania's country code. Searching that name and comparing the result in Google Maps and Street View — road, tram line, building position, and the `IRIGATII.RO` sign — matches a street in one Romanian city:

**Answer — city: Timisoara** (written with diacritics as Timișoara; the plain-ASCII spelling is the form shown in walkthrough answer screenshots).

### 6. The tram station — follow the supermarket

Return to the post's context: he got off the tram to get coffee at his favourite French supermarket. The French chain in question is Auchan. With the photo's area already fixed in Timisoara, checking the tram stops near the matched location against the Auchan supermarket gives the stop he used on 7 May 2026:

**Answer — tram station: Piata Gheorghe Domasneanu (Auchan)** (with diacritics: Piața Gheorghe Domășneanu).

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 1 | What is the retired hacker's full name? | Jim Lee |
| 1 | What email address did he accidentally expose? | jimleepro1@gmail.com |
| 1 | What is his phone number? | Verify in lab — send an email to jimleepro1@gmail.com and read the number in the auto-reply signature |
| 1 | In which city is he located? | Timisoara |
| 1 | Submit the name of the tram station where he got off on the 7th of May, 2026. | Piata Gheorghe Domasneanu (Auchan) |

Note: Verification — slug `cachemeoutside` and the five questions above were verified against the official room page; the official description is "Can you find this ex hacker turned outdoorsman?" and the room warns that the email step is active OSINT inside a controlled setup. Difficulty Medium and duration 60 min verified against the completed-room card; creator not stated. Caveats: the phone number is not printed as text in public walkthroughs (screenshot-only/redacted), so it is marked Verify in lab with the exact method instead of an invented value. Answer formats: walkthrough answer screenshots show the plain-ASCII forms `Timisoara` and `Piata Gheorghe Domasneanu (Auchan)`; the diacritic spellings are Timișoara and Piața Gheorghe Domășneanu, and one walkthrough lists the station without the `(Auchan)` suffix — if the plain form is rejected, try the diacritic form. Details to preserve exactly: the Komoot profile is `https://www.komoot.com/user/5667624959835`; the GitHub/Instagram/Threads handle is `jiml33t`; the exposed email is `jimleepro1@gmail.com`; the photo's decisive clue is the `irigatii.ro` sign; and the supermarket is Auchan.

## Key takeaways

- **One link is enough to start.** A single profile URL in a screenshot chained Komoot → GitHub → email → social media → a street in Timisoara. OSINT is mostly patient pivoting.
- **Commit metadata is forever.** An "empty" repository still published the author's real email in its initial commit. Use a `noreply` commit email and check `git config user.email` before the first push.
- **Auto-replies leak.** An out-of-office message with a full signature handed a stranger a phone number and confirmed the target's identity and employer branding. Keep external auto-replies minimal.
- **Username reuse connects identities.** The same `jiml33t` handle on GitHub, Instagram, and Threads made the social-media hop trivial. Unique handles per platform break the chain.
- **Read the background of photos.** The post text pointed at France; a small `irigatii.ro` sign, tram lines, and street layout proved Romania. Signage and infrastructure beat captions.
- **Context narrows the final answer.** City alone was not enough — the "French supermarket" detail (Auchan) selected the exact tram stop, Piata Gheorghe Domasneanu (Auchan).
- **Active OSINT has consequences.** Emailing the target is interaction, not passive observation; the room allows it only because the mailbox is part of the controlled setup. In real investigations, get authorisation first.

## Sources

- Official room: https://tryhackme.com/room/cachemeoutside
