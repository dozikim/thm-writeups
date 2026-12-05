# Phishing - Merry Clickmas

![39 Phishing - Merry Clickmas](../assets/phishing-aoc2025-h2tkye9fzU.jpg)

- **Room:** https://tryhackme.com/room/phishing-aoc2025-h2tkye9fzU
- **Difficulty:** —
- **Type:** Advent of Cyber 2025, Day 2 — hands-on red-team phishing simulation (AttackBox + target machine, Social-Engineer Toolkit mass mailer)
- **Creator:** Not stated on the room page
- **Official description:** "Learn how to use the Social-Engineer Toolkit to send phishing emails."

## Learning objectives

- Understand what social engineering is and why attackers target people, not systems
- Learn the types of phishing — email, smishing, vishing, and quishing
- Apply the S.T.O.P. anti-phishing mnemonics to spot suspicious messages
- Build a credential-harvesting trap: a fake TBFC portal login page hosted with a Python script
- Use the Social-Engineer Toolkit (SET) to compose and send a realistic phishing email
- Show how a harvested password gets reused on another service, and why that matters

## Tools used

TryHackMe AttackBox, target machine (TBFC mail server), Python (`server.py` credential-harvesting listener on port 8000), Social-Engineer Toolkit (`setoolkit` mass mailer), Firefox on the AttackBox

## Diagrams

### The phishing campaign at a glance

```mermaid
flowchart TD
    A[Set the trap\nfake TBFC login page\n./server.py on port 8000] --> B[Build the bait\nSET mass mailer email]
    B --> C[Send the email\nfactory@wareville.thm\nfrom updates@flyingdeer.thm]
    C --> D[Victim clicks the link\nand logs in]
    D --> E[Credentials captured\nin the server.py terminal]
    E --> F[Reuse the password\nfactory mailbox on the\nTBFC mail server]
    F --> G[Impact confirmed\n1,984,000 toys at stake]
```

*Diagram: the campaign runs from trap to bait to delivery to credential capture, then proves the impact by reusing the stolen password. Diagram created for this writeup.*

### Attacker vs defender view of the same email

```mermaid
flowchart LR
    subgraph Attacker["Attacker (red team)"]
        T[Convincing lure\nshipping schedule changes]
        S[Spoofed sender\ntrusted shipping company]
        U[Urgent link\nfake login page]
    end
    subgraph Defender["Defender (S.T.O.P.)"]
        Q1[Suspicious?]
        Q2[Telling me to click?]
        Q3[Offering a deal?]
        Q4[Pushing me now?]
    end
    T --> Q1
    S --> Q4
    U --> Q2
    Q1 --> R[Slow down, type the\naddress yourself,\nprove the sender]
    Q2 --> R
    Q3 --> R
    Q4 --> R
```

*Diagram: every element of the attacker's lure maps to one of the S.T.O.P. checks — a convincing email fails the test as soon as any one check fires. Diagram created for this writeup.*

## Methodology

This is Day 2 of Advent of Cyber 2025. You play the TBFC red team — Recon McRed, Exploit McRed, and Pivot McRed — testing whether TBFC staff can dodge "fishy" emails after their security awareness training. Start the target machine and the AttackBox (about 2 minutes for the machine to boot).

### 1. Introduction — social engineering and the S.T.O.P. method

Social engineering is manipulating a user into making a mistake: sharing a password, opening a malicious file, approving a payment. The target is a human being, not a computer system, so the attacker relies on psychological triggers — urgency, curiosity, and authority. This is why social engineering is often called "human hacking".

Phishing is the subset of social engineering where the medium is messages. Email was the classic channel, but smartphones and ubiquitous internet access have spread it to SMS (smishing), voice calls (vishing), QR codes (quishing), and social-media direct messages. The attacker's purpose is always the same: make the target click, open, or reply so the attacker can steal information, money, or access.

TBFC's awareness training teaches two mnemonics, both written as S.T.O.P. The first, from All Things Secured, asks four questions before acting on an email:

- **S**uspicious?
- **T**elling me to click something?
- **O**ffering me an amazing deal?
- **P**ushing me to do something now?

The second S.T.O.P. is a set of instructions:

- **S**low down — scammers run on your adrenaline.
- **T**ype the address yourself — don't use the message's link.
- **O**pen nothing unexpected — verify first.
- **P**rove the sender — check the real From address/number, not just the display name.

After hours of training, the red team checks whether the staff can actually dodge the fishy emails.

**Answer — Task 1 ("I have successfully started the AttackBox and the target machine!") has no graded answer.**

### 2. Building the trap — a fake TBFC login page

A convincing phishing email is only half the attack — you also need a trap. The trap can be anything depending on your objective: a malicious attachment, or a web page that mimics a legitimate login page to steal credentials. Here the objective is the target user's login credentials, so the trap is a fake TBFC portal login page.

The room provides a script that hosts the fake login page and captures every credential entered into it. It is already placed on the AttackBox at `~/Rooms/AoC2025/Day02` (or downloadable via the **Download Task Files** button if you use your own VPN-connected machine — keep both files in the same directory). Run it and leave the terminal open:

```bash
cd ~/Rooms/AoC2025/Day02
./server.py
```

```
Starting server on http://0.0.0.0:8000
```

The page listens on port 8000 and `0.0.0.0` means it is bound to all interfaces. Preview what the victim will see in Firefox on the AttackBox at `http://CONNECTION_IP:8000` or `http://127.0.0.1:8000`.

### 3. Delivery via the Social-Engineer Toolkit (SET)

With the trap ready, the phishing email has to look like it comes from someone the target trusts. Sending it from a personal address is the worst option — instead, impersonate a regular correspondent. The factory team communicates regularly with Flying Deer, the shipping company, so the email will appear to come from them.

SET is an open-source tool by David Kennedy for social engineering attacks; here it composes and sends the phishing email. Start it in a second terminal:

```bash
setoolkit
```

Navigate the menus — option `1` (Social-Engineering Attacks), then `5` (Mass Mailer Attack), then `1` (E-Mail Attack Single Email Address). Option `99` returns to the main menu at any stage; `Ctrl + C` backs out if you make a mistake while writing the email. Fill in the fields as follows:

- **Send email to:** `factory@wareville.thm`
- **How to deliver the email:** `2` — Use your own server or open relay
- **From address:** `updates@flyingdeer.thm`
- **From name:** `Flying Deer`
- **Username / Password for open-relay:** leave blank, just press Enter
- **SMTP email server address:** `MACHINE_IP` (the target machine — the TBFC mail server)
- **Port number for the server:** `25` (default)
- **Flag this message as high priority:** `no`
- **Do you want to attach a file:** `n`
- **Do you want to attach an inline file:** `n`
- **Email subject:** `Shipping Schedule Changes`
- **Send the message as HTML or plain:** plaintext (default)
- **Body of the message** (type `END` in capitals on its own line when finished) — a convincing message that includes the trap link, for example:

```
Dear elves,
Kindly note that there have been significant changes to the shipping schedules due to increased shipping orders.
Please confirm the new schedule by visiting http://CONNECTION_IP:8000
Best regards,
Flying Deer
END
```

Note: the room's example terminal transcript shows the From address as `updates@deershipping.thm` and the From name as `Deer Shipping`, while the room's own instructions above the transcript say `updates@flyingdeer.thm` / `Flying Deer`. Either spoofed identity works — the fields are yours to choose — but follow the written instructions (`updates@flyingdeer.thm`, `Flying Deer`) for consistency.

SET finishes with `[*] SET has finished sending the emails` — press Enter to continue.

### 4. Harvesting the credentials

Switch back to the terminal running `server.py`. You may have to wait 1–2 minutes and watch the terminal — if the target falls for the trick, the credentials they enter appear there. To the red team's surprise, at least one set of working credentials arrives. That is the alarming result: if a red team can do it, a real adversary could too, and with that access they could wreck the whole gift-delivery system.

**Answer — the harvested TBFC portal password is `unranked-wisdom-anthem`.**

### 5. Password reuse — the factory mailbox

The harvested password is only the start. People reuse passwords across services, so check whether the same `admin` password opens the target's mailbox on the TBFC mail server. In Firefox on the AttackBox, browse to `http://MACHINE_IP` and log in as user `factory` with the harvested password `unranked-wisdom-anthem`.

The mailbox contains an urgent production and shipping request from Marta (2025-10-10): the client has asked TBFC to manufacture and ship toys to retail partners and charitable distribution centres within the next couple of weeks. The email repeats the figure twice — once in the subject line ("Urgent: Production & Shipping Request - 1984000 Units (Next 2 Weeks)") and once in the body ("the total requested to be manufactured and shipped is **1984000** units"). That number is the scale of what an attacker with the factory credentials could disrupt.

**Answer — the total number of toys expected for delivery is `1984000`.**

### 6. Wrapping up

The room closes by suggesting the **Phishing Prevention** room for anyone who wants to go further on the defensive side.

**Answer — the Phishing Prevention suggestion has no graded answer.**

## All Questions & Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | I have successfully started the AttackBox and the target machine! (Task 1 — Introduction) | No answer needed — start both machines |
| 2 | What is the password used to access the TBFC portal? (Task 2 — Phishing Exercise for TBFC) | `unranked-wisdom-anthem` |
| 3 | Browse to `http://MACHINE_IP` from within the AttackBox and try to access the mailbox of the `factory` user to see if the previously harvested `admin` password has been reused on the email portal. What is the total number of toys expected for delivery? (Task 2 — Phishing Exercise for TBFC) | `1984000` |
| 4 | If you enjoyed today's room, feel free to check out the Phishing Prevention room. (Task 2 — Phishing Exercise for TBFC) | No answer needed — room suggestion |

Note: both graded answers were confirmed by four independent public walkthroughs (Daniel Schwarzentraub, Fazal, CrackingStation, and motasem-notes), which all report the identical password and toy count — the values are fixed lab values, not per-instance random ones. The room's difficulty and creator are not stated on the room page. The room's example SET transcript disagrees with its own instructions on the spoofed sender (`updates@deershipping.thm` / "Deer Shipping" in the transcript vs `updates@flyingdeer.thm` / "Flying Deer" in the instructions) — see Methodology step 3.

## Key takeaways

- Social engineering targets people, not systems — urgency, curiosity, and authority are the attacker's tools, which is why it is called "human hacking".
- Phishing is no longer just email: smishing, vishing, quishing, and social-media DMs all carry the same trick through different channels.
- The S.T.O.P. checks work both ways — attackers design lures to pass them, and defenders use them to catch the lure. Any single "yes" (suspicious, telling me to click, offering a deal, pushing me now) is enough to stop.
- A phishing attack is a system, not just an email: the trap (fake login page), the delivery (spoofed sender via SET), and the capture (listening server) all have to work together.
- A spoofed sender only needs to look plausible — impersonating a regular correspondent like the shipping company is what makes the email believable.
- One harvested password is never just one account: the `admin` password was reused on the factory mailbox, and that mailbox held the production schedule for 1,984,000 toys. Password reuse turns a single phish into a business-wide incident.

## Sources

- Official room: https://tryhackme.com/room/phishing-aoc2025-h2tkye9fzU
