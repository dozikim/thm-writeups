# DNS in Detail

![10 DNS in Detail](../assets/dns-in-detail.jpg)

- **Room:** https://tryhackme.com/room/dnsindetail
- **Difficulty:** Easy
- **Type:** Walkthrough — theory plus an in-browser practical, no VM
- **Official description:** "Learn how DNS works and how it helps you access internet services."

## Learning objectives

- Understand what DNS is and why it exists — translating human-readable domain names into IP addresses
- Understand the domain hierarchy: root domain, TLDs (gTLD vs ccTLD), second-level domains and subdomains, including naming and length rules
- Learn the five common DNS record types: A, AAAA, CNAME, MX, TXT
- Learn the five steps of a DNS request: local cache → recursive DNS server → root servers → TLD server → authoritative server, plus TTL caching
- Practise running DNS queries with `nslookup` in the room's interactive simulator

## Tools used

`nslookup` (in the room's in-browser DNS query simulator, against the fictional domain `website.thm`). No VM is deployed in this room.

## Diagrams

### The domain hierarchy — reading a domain right to left

```mermaid
flowchart TD
    A[Root\n.] --> B[TLD\n.com / .co.uk]
    B --> C[Second-level domain\ntryhackme]
    C --> D[Subdomain\nwww / shop]
    D --> E[Full domain\nwww.tryhackme.com]
```

*Diagram: domains are read right to left — the TLD sits at the top of the hierarchy, then the registered domain, then subdomains. Diagram created for this writeup.*

### A DNS request — five steps from question to answer

```mermaid
flowchart LR
    A[Local cache\nchecked first] --> B[Recursive server\nusually your ISP]
    B --> C[Root servers\nwhere is .com?]
    C --> D[TLD server\nwhere is the domain?]
    D --> E[Authoritative server\nholds the records]
    E --> F[Answer cached\nfor TTL seconds]
```

*Diagram: the resolver walks down the hierarchy — root, then TLD, then authoritative — and caches the answer for the TTL so the next lookup is instant. Diagram created for this writeup.*

## Methodology

### 1. What is DNS?

DNS is the phone book of the internet. Humans remember names like `tryhackme.com`; computers route by IP addresses like `104.26.10.229`. DNS is the system that translates between the two, so you never have to memorise an IP address to visit a site.

**Answer — what does DNS stand for: `Domain Name System`**

### 2. Domain Hierarchy

Domains are structured right to left. The root (`.`) sits at the top, then the top-level domain (TLD), then the second-level domain you register, then subdomains you create under it. TLDs come in two main kinds: generic TLDs (gTLD, e.g. `.com`, `.org`) and country-code TLDs (ccTLD, e.g. `.uk`, `.co.uk`). The naming rules matter for the questions:

- A subdomain can be at most **63** characters.
- A subdomain may use letters, numbers and hyphens — but **not** an underscore (`_`).
- A full domain name can be at most **253** characters.

**Answers — maximum length of a subdomain: `63`; character that cannot be used in a subdomain (3, b, _, -): `_`; maximum length of a domain name: `253`; what type of TLD is .co.uk: `ccTLD`**

### 3. Record Types

Five record types do the actual work of DNS:

| Record | Purpose |
|--------|---------|
| A | Maps a domain to an IPv4 address |
| AAAA | Maps a domain to an IPv6 address |
| CNAME | Aliases one domain to another domain |
| MX | Says where email for the domain should be sent |
| TXT | Holds free-form text (verification strings, policies, notes) |

**Answers — record used to advise where to send email: `MX`; record that handles IPv6 addresses: `AAAA`**

### 4. Making A Request

A DNS lookup is a relay, not a single query:

1. Your machine checks its **local cache** first.
2. If that misses, it asks the **recursive DNS server** — usually provided by your ISP.
3. The recursive server asks the **root servers**, which point it to the right TLD server.
4. The **TLD server** points it to the domain's **authoritative server**.
5. The authoritative server holds all the records for the domain and returns the answer.

The answer is cached for the **TTL (Time To Live)** — the field that specifies how long a DNS record should be cached for — so repeat visits skip the whole chain.

**Answers — field specifying how long a DNS record should be cached for: `TTL`; type of DNS server usually provided by your ISP: `Recursive`; type of server that holds all the records for a domain: `Authoritative`**

### 5. Practical — querying `website.thm` with nslookup

The room provides an in-browser DNS simulator for the fictional domain `website.thm`. Run the queries:

```bash
nslookup --type=CNAME shop.website.thm
nslookup --type=TXT website.thm
nslookup --type=MX website.thm
nslookup --type=A www.website.thm
```

Results:

- `shop.website.thm` is a CNAME pointing to `shops.myshopify.com` — the shop is hosted on Shopify, aliased through DNS.
- The TXT record of `website.thm` holds the flag `THM{7012BBA60997F35A9516C2E16D2944FF}` (a TXT record carrying a verification-style string, exactly the kind of thing TXT records are used for in the real world).
- The MX query returns `website.thm mail exchanger = 30 alt4.aspmx.l.google.com` — the **30** is the numerical priority value (lower means preferred).
- The A record of `www.website.thm` resolves to `10.10.10.10`.

**Answers — CNAME of shop.website.thm: `shops.myshopify.com`; value of the TXT record of website.thm: `THM{7012BBA60997F35A9516C2E16D2944FF}`; numerical priority value for the MX record: `30`; IP address for the A record of www.website.thm: `10.10.10.10`**

## All Questions & Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | What does DNS stand for? | `Domain Name System` |
| 2 | What is the maximum length of a subdomain? | `63` |
| 3 | Which of the following characters cannot be used in a subdomain ( 3 b _ - )? | `_` |
| 4 | What is the maximum length of a domain name? | `253` |
| 5 | What type of TLD is .co.uk? | `ccTLD` |
| 6 | What type of record would be used to advise where to send email? | `MX` |
| 7 | What type of record handles IPv6 addresses? | `AAAA` |
| 8 | What field specifies how long a DNS record should be cached for? | `TTL` |
| 9 | What type of DNS Server is usually provided by your ISP? | `Recursive` |
| 10 | What type of server holds all the records for a domain? | `Authoritative` |
| 11 | What is the CNAME of shop.website.thm? | `shops.myshopify.com` |
| 12 | What is the value of the TXT record of website.thm? | `THM{7012BBA60997F35A9516C2E16D2944FF}` |
| 13 | What is the numerical priority value for the MX record? | `30` |
| 14 | What is the IP address for the A record of www.website.thm? | `10.10.10.10` |

Note on question 4: the official room text states the full domain "must be kept to 253 characters or less", and three of the four walkthroughs consulted give 253. One walkthrough gives 252 — that appears to be an error in that walkthrough, so 253 is used here.

## Key takeaways

- DNS is a hierarchy, and every lookup walks it: cache → recursive → root → TLD → authoritative. Knowing the chain tells you exactly where a lookup can fail or be poisoned.
- Record types are the vocabulary: A/AAAA for addresses, CNAME for aliases, MX for mail routing, TXT for verification strings. Reading a zone file means reading these five.
- TTL is the caching knob: short TTLs mean fast changes but more queries; long TTLs mean fast lookups but stale records during a migration.
- The practical task shows why DNS matters to attackers and defenders alike — a TXT record can carry any string, a CNAME can quietly point a subdomain at a third party, and an MX record decides where an organisation's email goes.

## Sources

- Official room: https://tryhackme.com/room/dnsindetail
