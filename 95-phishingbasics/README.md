# Phishing Basics

![95 Phishing Basics](../assets/phishingbasics.jpg)

- **Room:** https://tryhackme.com/room/phishingbasics
- **Difficulty:** Easy
- **Duration:** 45 min
- **Type:** Walkthrough — phishing theory, campaign reporting, and a Social-Engineer Toolkit (SET) credential-harvesting practical
- **Creator:** Not stated on the room page
- **Official description:** "Explore phishing techniques and tools for penetration testing."

## Learning objectives

- Understand what phishing is and its role in a pentest.
- Understand the psychology behind phishing.
- Recognise common phishing attacks and delivery techniques.
- Understand the anatomy of a phishing campaign and how its results are reported.
- Use phishing tools in a controlled lab, including a credential harvester and a spoofed internal sender.

## Tools used

SSH, the Social-Engineer Toolkit (SET) credential harvester, Rainloop webmail in the browser, and the room's pre-staged fake login page. Tools named in the theory include GoPhish, Evilginx, and SET; only SET and Rainloop are needed for the practical. Email-authentication controls covered: SPF, DKIM, and DMARC.

## Diagrams

### Anatomy of a phishing campaign

```mermaid
flowchart LR
    A[Planning and scoping<br/>goals + rules of engagement] --> B[Reconnaissance<br/>OSINT on targets]
    B --> C[Scenario and payload<br/>lure + fake login page]
    C --> D[Execution<br/>send + monitor]
    D --> E[Reporting and debrief<br/>metrics + recommendations]
```

*Diagram: a phishing engagement is a scoped campaign with measurable outcomes, not just a convincing email. Diagram created for this writeup.*

### The SET practical — spoofed sender, typosquatted portal, harvested credentials

```mermaid
flowchart LR
    A[SSH to lab VM<br/>attacker] --> B[SET credential harvester<br/>Custom Import, port 80]
    B --> C[Fake portal<br/>tryacounting.thm]
    D[Rainloop webmail<br/>From: support@tryaccounting.thm] --> E[Bob<br/>bob@tryaccounting.thm]
    E -->|clicks link, submits login| C
    C --> F[WE GOT A HIT<br/>username + password flag]
```

*Diagram: the lure looks internal because of the spoofed From alias, and the link leads to a typosquatted domain serving the harvester. Diagram created for this writeup.*

## Methodology

Only run phishing simulations against targets and systems you are explicitly authorised to test, within the agreed rules of engagement. Everything below stays inside the room's lab.

### 1. Introduction

Phishing targets the human element: instead of breaking a technical control, it persuades a person to reveal sensitive information or run malware. In a pentest that can mean initial access, credential theft, or malware deployment even where the technical defences are strong.

**Answer — "Are you ready?": No answer needed — checkbox.**

### 2. Phishing 101

Phishing is social engineering that impersonates a legitimate entity to trick people into revealing sensitive information or running malware. The primary channels are email, SMS, voice calls, and fake websites. SMS phishing is **smishing** and voice phishing is **vishing**.

The type depends on who is targeted:

- **Phishing** — a broad lure sent to many people.
- **Spear phishing** — tailored to a specific person.
- **Whaling** — spear phishing aimed at a senior executive, such as a CEO.

**Answers: `SMS`; `Whaling`.**

### 3. Psychology of Phishing

Campaigns manipulate emotions and decision-making using six social-engineering principles:

- **Scarcity** — fear of missing out on something limited.
- **Urgency** — time pressure to act now.
- **Authority** — compliance with someone perceived as senior or official.
- **Fear** — anxiety, for example over a security alert.
- **Curiosity** — the pull of secret or exclusive information.
- **Trust** — familiarity with a brand, colleague, or routine process.

Cognitive biases such as overconfidence, confirmation bias, and authority bias make these lures more effective.

Mapping the scenarios: an offer expiring in 24 hours is **Urgency**; an executive emphasising their position is **Authority**; credentials supposedly found in a data breach is **Fear**. The trap is the "exclusive access to a new product no one else knows about" scenario — it reads like Scarcity, but the answer is **Curiosity**: the hook is the information gap, wanting to know the thing nobody else knows.

**Answers: `Urgency`; `Authority`; `Curiosity`; `Fear`.**

### 4. Phishing Techniques

URL and domain manipulation hides where a link really goes:

- **URL masking** — disguising the real destination behind innocent-looking text.
- **Homograph attacks** — lookalike characters that make a fake domain appear genuine.
- **Typosquatting** — registering a misspelling of a real domain and relying on users making a typo, for example `tryhacme.com` instead of `tryhackme.com`.

Email spoofing works because SMTP has no built-in sender authentication, so headers can be manipulated to fake the sender. Three layered controls defend against it: **SPF** authorises which hosts may send for a domain, **DKIM** cryptographically signs the message, and **DMARC** ties SPF and DKIM together with an enforcement policy and reporting. The room also covers credential harvesting with cloned login pages and payload delivery through malicious document macros.

**Answers: `Typosquatting`; `DKIM, DMARC, SPF` (alphabetical order, separated by commas, as the question specifies).**

### 5. Anatomy of a phishing campaign and reporting

A campaign runs through planning and scoping (goals and rules of engagement), reconnaissance (OSINT), scenario and payload development (realistic lures and benign payloads such as tracking links and fake login pages), execution and monitoring, and finally reporting and debriefing.

The report turns behaviour into metrics a client can act on. Reading the room's benchmark table:

- A credential entry rate of 6% falls in the above-5% band: **High risk**.
- The percentage of users who open an attachment is the **Attachment Detonation Rate**.
- A 10% click rate maps to a single recommendation: **Focused security awareness training**.

**Answers: `High risk`; `Attachment Detonation Rate`; `Focused security awareness training`.**

### 6. Practical — phish Bob with SET

The scenario is a spear-phishing attack against Bob, head of finance at TryAccounting (`bob@tryaccounting.thm`, found through OSINT). The plan: serve a fake internal login portal, spoof an internal sender, and harvest whatever Bob submits.

#### Start the credential harvester

SSH into the lab VM with the credentials given in the room (`attacker` / `attacker1234`), then launch SET with the VM's alias:

```bash
ssh attacker@<MACHINE_IP>
SET
```

Walk the menus to the credential harvester with a custom import of the pre-staged portal:

```text
1) Social-Engineering Attacks
2) Website Attack Vectors
3) Credential Harvester Attack Method
3) Custom Import

IP address for the POST back in Harvester/Tabnabbing: <MACHINE_IP>
Path to the website to be cloned: /home/attacker/setoolkit/
Copy just the index.html: 1
URL of the website you imported: http://tryacounting.thm
```

Note the typosquat: `tryacounting.thm` is missing one `c` from `tryaccounting.thm`, and in the lab it resolves to the harvester, which now serves the cloned portal on port 80.

#### Send the lure from a spoofed internal address

Open Rainloop webmail at `http://<MACHINE_IP>:8080` and log in as `attacker@phisher.thm` / `attacker1234`. Sending as that external address would trip TryAccounting's email security, so compose a new message and switch the From field to the `support@tryaccounting.thm` alias, making the mail look internal. Send it to `bob@tryaccounting.thm`:

```text
Subject: Action Required: Password Expiration Notice

Dear Bob,

As part of our security policy, we require all TryAccounting employees to
change their passwords every 3 months. Please log in to our internal portal
and update your password before Friday: http://tryacounting.thm

Thank you,
TryAccounting Support Team
```

The lure combines authority (internal support), urgency (before Friday), and trust (a routine password-expiry process).

#### Capture the credentials

Bob is a simulated victim: once the mail lands, he opens the link, fills in the portal, and submits. Back in the SET terminal:

```text
[*] WE GOT A HIT! Printing the output:
POSSIBLE USERNAME FIELD FOUND: username=bob.wilkinson
POSSIBLE PASSWORD FIELD FOUND: password=THM{you_just_got_phished!}
```

The password field is the flag. One gotcha worth knowing: this SET build can throw an error in the harvester's POST handler, so the victim's browser may see a failed response even though the capture already happened. Judge success by the harvester output (`WE GOT A HIT`), not by the client-side response.

**Answer — password flag: `THM{you_just_got_phished!}` — Verify in lab.**

### 7. Conclusion

Recap: the psychology of a lure, delivery techniques and spoofing defences, campaign anatomy and metrics, and a hands-on SET harvest. The room points to the You Got Mail room for more practice.

**Answer — "Well done on completing this room! If you're looking for a challenge, try out our You Got Mail room.": No answer needed — checkbox.**

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 1 | Are you ready? | No answer needed — checkbox |
| 2 | What is the primary channel used during a smishing attack? | `SMS` |
| 2 | You are a CEO and have just received a phishing email sent only to you. What type of phishing is this? | `Whaling` |
| 3 | You receive an email stating that a special offer for the new iPhone will expire in 24 hours if you don't act now. Which principle is being used? | `Urgency` |
| 3 | An executive requests sensitive data via email, emphasising their position within the company. Which principle is being used? | `Authority` |
| 3 | You receive a message promising exclusive access to a new product no one else knows about if you click on a link. Which principle is being used? | `Curiosity` |
| 3 | You receive an email claiming that your account credentials were found in a recent data breach. Which principle is being used? | `Fear` |
| 4 | Which technique relies on users making a typo? | `Typosquatting` |
| 4 | Which three security measures help organisations defend against email spoofing? Answer format: Alphabetical order, separated by commas | `DKIM, DMARC, SPF` |
| 5 | Your campaign shows a credential entry rate of 6%. According to the benchmarks, what risk level does this represent? | `High risk` |
| 5 | Which metric measures the percentage of users who open an attachment? | `Attachment Detonation Rate` |
| 5 | A client has a click rate of 10%. Which single recommendation from the table would you give them? | `Focused security awareness training` |
| 6 | What is the password flag? | `THM{you_just_got_phished!}` — Verify in lab |
| 7 | Well done on completing this room! If you're looking for a challenge, try out our You Got Mail room. | No answer needed — checkbox |

Note: 14 entries (7 tasks) — 2 no-answer checkboxes and 12 scored answers. Verification: slug `phishingbasics`, Easy, 45 min, and the official description verified against the room page; question wording follows the official room. Answers agree across public walkthroughs, including the Curiosity-versus-Scarcity trap in Task 3 and the alphabetical `DKIM, DMARC, SPF` format in Task 4. The Task 6 flag is marked Verify in lab because it is captured from the live harvester output (`username=bob.wilkinson`) rather than read from the room text. The lure domain `tryacounting.thm` is a deliberate typosquat of `tryaccounting.thm` (one missing `c`) — do not "correct" it. Creator is not stated on the room page, so none is claimed.

## Key takeaways

- **Phishing is psychology with technical delivery.** Scarcity, urgency, authority, fear, curiosity, and trust are the payload; the typosquatted domain and spoofed header are just how it arrives.
- **Targeting defines the type.** Broad lure is phishing, tailored to one person is spear phishing, aimed at a senior executive is whaling; SMS is smishing and voice is vishing.
- **"Exclusive access nobody else knows about" is Curiosity, not Scarcity** — the hook is the information gap.
- **SMTP does not authenticate senders.** SPF, DKIM, and DMARC layer together to make spoofing detectable and enforceable.
- **Metrics make the report.** Credential entry rate, click rate, and attachment detonation rate map to risk levels and concrete recommendations such as focused security awareness training.
- **Trust the artefact that records success.** The SET harvester can error on the victim's side after capturing credentials — check for `WE GOT A HIT` before assuming the attack failed.

## Sources

- Official room: https://tryhackme.com/room/phishingbasics
