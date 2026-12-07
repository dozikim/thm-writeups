# XSS - Merry XSSMas

![47 XSS - Merry XSSMas](../assets/xss-aoc2025-c5j8b1m4t6.jpg)

- **Room:** https://tryhackme.com/room/xss-aoc2025-c5j8b1m4t6
- **Difficulty:** Easy
- **Duration:** ~30 minutes (single-source walkthrough estimate — treat as approximate)
- **Type:** Advent of Cyber 2025 — Day 11: Web Application Security, reflected and stored cross-site scripting in one vulnerable portal
- **Creator:** Not stated on the room page
- **Official description:** "Learn how XSS attacks work and how to prevent them."

## Learning objectives

- Understand how XSS works
- Learn to prevent XSS attacks

## Tools used

A web browser in the TryHackMe AttackBox (or your own machine over OpenVPN) — no command-line tools are required. Optional: `curl` to confirm the escaped-vs-raw reflection and the stored write, and the PortSwigger XSS cheat sheet linked from the room for advanced payloads.

## Diagrams

### Reflected vs stored — where the payload lives

```mermaid
flowchart TD
    A[Attacker crafts a\n<script> payload] --> B{Where does it live?}
    B -->|Bounces off one request\nvictim must click a link| C[Reflected XSS\nsearch box echoes\nthe term raw]
    B -->|Saved on the server\nfires for every viewer| D[Stored XSS\nmessage saved\nruns on every load]
    C --> E[Script runs in the\nvictim's browser\nas the trusted site]
    D --> E
    E --> F[Impact: session theft\ndefacement, phishing\nflag revealed]
```

*Diagram: reflected bounces off a single request; stored persists server-side and fires for every future viewer — which is why stored XSS is the more dangerous variant. Diagram created for this writeup.*

### The portal's flaw — escaped in one place, raw in another

```mermaid
flowchart LR
    A[Search term\nentered] --> B{Output context}
    B -->|input value=""| C[Escaped\nsafe]
    B -->|results block| D[Raw — NOT escaped\nthe hole]
    D --> E[<script> executes\nflag revealed]
```

*Diagram: output encoding must be applied at every output context — this app escaped the search term in the input value but left it raw in the results block. Diagram created for this writeup.*

## Methodology

The story: McSkidy's "Write to McSkidy" message portal at Santa's workshop is logging odd messages, suspicious search terms, and scripts in Santa's letters. The portal has two flaws in one app — a reflected XSS in the search box and a stored XSS in the message form.

### 1. Introduction — start the machines

Start the target machine (about 2 minutes to boot) and the AttackBox, or connect via OpenVPN. The room teaches the two XSS types first: **reflected** XSS bounces a payload off a single request (usually via a crafted link), while **stored** XSS persists on the server and fires for every user who views the page.

**Answer — "I have successfully started the AttackBox and target machine!": No answer needed — checkbox.**

### 2. Leave the Cookies, Take the Payload — two payloads, two flags

Open the portal at `http://MACHINE_IP` in the AttackBox browser (the IP is per-instance — a walkthrough's `10.80.139.64` is that author's instance, not reusable).

**Reflected XSS — the search box.** The search term is reflected raw into the results block (it is escaped inside the input's `value=""` but raw in the results — that is the hole). Test it with:

```
<script>alert('Reflected Meow Meow')</script>
```

Enter it in the search bar and click **Search Messages** — the alert box confirms reflected XSS. The flag-bearing form, as given in the official room text:

```
https://trygiftme.thm/search?term=<script>alert(atob("VEhNe0V2aWxfQnVubnl9"))</script>
```

The Base64 decodes to the flag (verify it yourself: `echo 'VEhNe0V2aWxfQnVubnl9' | base64 -d`). The flag sits in an off-screen `.hidden-flag` element and the app prints `Flag: ...` once the injection fires. Check the **System Logs** tab at the bottom to see how the app processed the payload.

**Answer — "Which type of XSS attack requires payloads to be persisted on the backend?": `stored`**

**Answer — "What's the reflected XSS flag?": `THM{Evil_Bunny}`**

**Stored XSS — the message form.** Messages are stored server-side for McSkidy to view later. Test it with:

```
<script>alert('Stored Meow Meow')</script>
```

Enter it in the message form and click **Send Message** — the alert fires on every page load and refresh, confirming persistence. The flag-bearing form, as given in the official room text:

```
<script>alert(atob("VEhNe0V2aWxfU3RvcmVkX0VnZ30="))</script>
```

Again, the Base64 decodes to the flag: `echo 'VEhNe0V2aWxfU3RvcmVkX0VnZ30=' | base64 -d`. Equivalent `curl` form: `POST /` with `action=comment&comment=<script>...</script>` — the server source comments that the comment is intentionally unescaped to demonstrate stored XSS.

**Answer — "What's the stored XSS flag?": `THM{Evil_Stored_Egg}`**

**Prevention (taught in the room):** use `textContent` instead of `innerHTML`; set cookies `HttpOnly`, `Secure`, and `SameSite`; sanitise input and context-encode output; add a Content Security Policy.

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 1 | I have successfully started the AttackBox and target machine! | No answer needed — checkbox |
| 2 | Which type of XSS attack requires payloads to be persisted on the backend? | `stored` |
| 2 | What's the reflected XSS flag? | `THM{Evil_Bunny}` |
| 2 | What's the stored XSS flag? | `THM{Evil_Stored_Egg}` |

Note: 4 prompts (2 tasks) — 3 answerable questions plus 1 checkbox. Every question above is taken verbatim from the official room page (fetched 7 Dec 2026). All three answers are corroborated by at least three independent walkthroughs, and both flags are additionally derivable from the official room page's own example payloads (the Base64 strings decode to the flags). The duration (~30 min) is single-source and approximate; difficulty "Easy" comes from walkthroughs, as the room page's text fetch does not expose difficulty metadata. The target machine IP is per-instance and cannot be verified publicly. This room is Advent of Cyber 2025 Day 11 — it is a DIFFERENT room from the in-depth XSS room `/room/axss` (Batch 9); do not mix in that room's answers.

## Key takeaways

- Reflected vs stored is about **where the payload lives** — reflected bounces off one request (often via a crafted link/phishing); stored persists server-side and fires for every future viewer, so it is the more dangerous variant.
- The same unsanitised input can be reflected in one place and stored in another — this portal had both flaws in one app.
- Output encoding must be applied at **every** output context: this app escaped the search term in the input value but left it raw in the results block.
- Never trust user input; defence is layered — validation + encoding + CSP + secure cookie flags (`HttpOnly`, `Secure`, `SameSite`).
- Base64 is not encryption: the room's own example payloads carried the flags in plain sight once decoded.

## Sources

- Official room: https://tryhackme.com/room/xss-aoc2025-c5j8b1m4t6
