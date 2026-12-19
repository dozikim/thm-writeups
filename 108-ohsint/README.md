# OhSINT

![108 OhSINT](../assets/ohsint.jpg)

- **Room:** https://tryhackme.com/room/ohsint
- **Difficulty:** Easy
- **Duration:** 60 min
- **Type:** OSINT challenge — a single image file, no target machine to exploit
- **Creator:** Not stated
- **Official description:** "Are you able to use open source intelligence to solve this challenge?" The room opens with: "What information can you possibly get with just one image file?" Note: this challenge was updated on 2024-02-01, so older walkthroughs may differ slightly; the file is also available on the AttackBox under `/Rooms/OhSINT`.

## Learning objectives

- Extract metadata from an image with `exiftool` and recognise which fields are useful pivots.
- Pivot on a reused username across social media, code-hosting, and blog platforms.
- Geolocate a wireless access point from its BSSID using Wigle.
- Distinguish a BSSID (the access point's hardware MAC address) from an SSID (the network name).
- Read public repository READMEs and blog posts as OSINT sources.
- Spot content hidden in a web page — white-on-white text that only appears when selected or when viewing the page source.

## Tools used

ExifTool (`exiftool`), a web browser and search engine, Twitter/X, Wigle (wigle.net, free account required for searching), GitHub, and the browser's view-source / developer tools for inspecting the WordPress blog. No VPN or target machine is needed — the only starting artefact is the downloaded image.

## Diagrams

### The pivot chain — one image to a whole identity

```mermaid
flowchart LR
    A[Image file<br/>Windows XP wallpaper] --> B[exiftool<br/>Copyright: OWoodflint]
    B --> C[Username search<br/>OWoodflint]
    C --> D[Twitter/X profile<br/>avatar: cat]
    D --> E[Post with BSSID<br/>B4:5D:50:AA:86:41]
    E --> F[Wigle lookup<br/>London / UnileverWiFi]
    C --> G[GitHub repo README<br/>OWoodflint@gmail.com]
    G --> H[WordPress blog<br/>holiday: New York]
    H --> I[White-on-white text<br/>pennYDr0pper.!]
```

*Diagram: every answer comes from pivoting on the previous one — metadata gives a username, the username gives accounts, and each account leaks the next clue. Diagram created for this writeup.*

### Where each answer hides

```mermaid
flowchart TD
    A[OWoodflint] --> B[Twitter/X]
    B --> B1[Profile picture<br/>cat]
    B --> B2[BSSID in a post<br/>Wigle: London, UnileverWiFi]
    A --> C[GitHub<br/>people_finder README]
    C --> C1[Email address<br/>OWoodflint@gmail.com]
    A --> D[WordPress blog]
    D --> D1[Visible post<br/>New York holiday]
    D --> D2[Hidden white text<br/>password]
```

*Diagram: three public profiles, seven answers — nothing here required exploiting anything, only reading what was already public. Diagram created for this writeup.*

## Methodology

Download the task file from the room (or find it on the AttackBox under `/Rooms/OhSINT`). It looks like the standard Windows XP wallpaper, `WindowsXP_1551719014755.jpg`. There is no machine to scan — the image itself is the target.

### 1. Image metadata — the username in the Copyright field

Run `exiftool` on the image:

```bash
file WindowsXP_1551719014755.jpg
exiftool WindowsXP_1551719014755.jpg
```

Among the usual file attributes, one field stands out:

```text
Copyright : OWoodflint
```

`OWoodflint` looks like a username, and people reuse handles across platforms — that single string is the pivot for the whole room. (The room's own hint points the same way: "`exiftool` is your friend. Who is the author of the image? Do they have any social media accounts?")

### 2. Username search — Twitter/X and the avatar

Search `OWoodflint` in a search engine. Two profiles surface immediately: a Twitter/X account (`twitter.com/OWoodflint`) and a GitHub repository. The Twitter/X profile picture answers the first question:

**Answer — What is this user's avatar of? `cat`**

### 3. The BSSID post — Wigle for city and SSID

One of the Twitter/X posts mentions getting free Wi-Fi and publishes a BSSID — the unique hardware MAC address of the wireless access point:

```text
B4:5D:50:AA:86:41
```

Wigle (wigle.net) is a database of user-contributed wireless network observations. Create a free account, open the search, paste the BSSID into the BSSID/netid search box, and filter. The map may not centre on the result at first — zoom out, find the marker, and zoom back in. The access point sits in **London**, and the entry lists its network name:

**Answer — What city is this person in? `London`**

**Answer — What is the SSID of the WAP he connected to? `UnileverWiFi`**

Note the distinction the room is teaching: the BSSID identifies the physical access point, while the SSID (`UnileverWiFi`) is just the broadcast network name — and a BSSID alone is enough to geolocate it in a public database.

### 4. GitHub README — the personal email

The other search result is a GitHub repository, `people_finder`, under the account `OWoodfl1nt` (note the digit `1` in place of the letter `i` — close enough to be the same persona, and the profiles cross-reference each other). Its README says the project is starting soon and invites contact by email:

```text
OWoodflint@gmail.com
```

**Answer — What is his personal email address? `OWoodflint@gmail.com`**

**Answer — What site did you find his email address on? `GitHub`**

### 5. The WordPress blog — holiday destination

Further searching on the name turns up a WordPress blog, `oliverwoodflint.wordpress.com` (the GitHub profile also links out to the website). A post on the blog says, in effect, "I'm in New York right now, so I will update this site right away with new photos!" — he is away on holiday:

**Answer — Where has he gone on holiday? `New York`**

### 6. White-on-white text — the password

The last answer is hidden on that same blog page. Below the New York line there is text rendered in white on a white background — invisible at a glance, but revealed by selecting all the text on the page (`Ctrl+A`), or by viewing the page source:

```bash
# Or fetch the page and read the raw HTML
curl -s https://oliverwoodflint.wordpress.com/ | grep -i -A2 -B2 "New York"
```

The hidden string is the password:

**Answer — What is the person's password? `pennYDr0pper.!`**

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 1 | What is this user's avatar of? | cat |
| 1 | What city is this person in? | London |
| 1 | What is the SSID of the WAP he connected to? | UnileverWiFi |
| 1 | What is his personal email address? | OWoodflint@gmail.com |
| 1 | What site did you find his email address on? | GitHub |
| 1 | Where has he gone on holiday? | New York |
| 1 | What is the person's password? | pennYDr0pper.! |

Note: Verification — all seven questions were checked against the official room page, which also carries the 2024-02-01 update note and the AttackBox path `/Rooms/OhSINT`; every answer above is corroborated by multiple public walkthroughs. Difficulty is Easy per walkthroughs; the room page itself does not state a duration or creator in its public text, and walkthrough time estimates vary (roughly 20–60 minutes), so duration is recorded as not stated rather than guessed. Details to preserve exactly: the `exiftool` Copyright field reads `OWoodflint`; the Twitter/X handle is `OWoodflint` while the GitHub account is `OWoodfl1nt` (digit `1`) with the `people_finder` repository README holding the email; the BSSID from the Twitter/X post is `B4:5D:50:AA:86:41`, which Wigle places in London with SSID `UnileverWiFi`; and the password `pennYDr0pper.!` is white-on-white text on the WordPress blog, visible on select-all or in the page source. The persona is fictional and belongs to the room — the method is the lesson, and it should only ever be applied to targets you are authorised to investigate.

## Key takeaways

- **Metadata is a fingerprint.** A single image's EXIF Copyright field handed over the username that unlocked everything else. Strip metadata before publishing photos (`exiftool -all= file.jpg`) if you do not want it read.
- **Username reuse links your accounts.** The same handle (or a near-identical variant like `OWoodfl1nt`) connected Twitter/X, GitHub, and a blog into one identity graph.
- **A BSSID is a location.** Publishing your access point's BSSID lets anyone look it up on Wigle and place you in a city — and read off the SSID — without ever touching your network.
- **READMEs and bios leak contact details.** A friendly "email me if you want to help" line in a public repository is an email address handed to every scraper.
- **Hidden is not the same as absent.** White-on-white text is still in the page; select-all and view-source reveal it instantly. Never put secrets in client-side content, however well camouflaged.
- **OSINT is chaining, not hacking.** No exploit was used anywhere in this room — each answer was a pivot from one public artefact to the next. Defensive OSINT on yourself (searching your own handles, emails, and BSSIDs) shows exactly what an attacker would find.

## Sources

- Official room: https://tryhackme.com/room/ohsint
