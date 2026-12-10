# CyberChef - Hoperation Save McSkidy

![61 CyberChef - Hoperation Save McSkidy](../assets/encoding-decoding-aoc2025-s1a4z7x0c3.jpg)

- **Room:** https://tryhackme.com/room/encoding-decoding-aoc2025-s1a4z7x0c3
- **Difficulty:** Medium
- **Duration:** 45 min
- **Type:** Advent of Cyber 2025 — Day 17: encoding/decoding with CyberChef to break five fortress locks
- **Creator:** Not stated on the room page
- **Official description:** "The story continues, and the elves mount a rescue and will try to breach the Quantum Fortress's defenses and free McSkidy."

## Learning objectives

- Introduction to encoding/decoding.
- Learn how to use CyberChef.
- Identify useful information in web applications through HTTP headers.

## Tools used

CyberChef (online, or the offline copy bookmarked in the AttackBox) for every encode/decode recipe, the browser developer tools — Network tab for response headers and the Debugger/Sources tab for each lock's login logic — and CrackStation for looking up the precomputed MD5 hash at the fourth lock. The fortress web app itself runs on the lab machine at `http://MACHINE_IP:8080`.

## Diagrams

### The pattern behind every lock

```mermaid
flowchart TD
    A[Open lock page\nhttp://MACHINE_IP:8080] --> B[Note the guard name\nlogin form hint]
    B --> C[CyberChef: To Base64\nguard name = username]
    A --> D[DevTools Network tab\nrefresh, first response]
    D --> E[Read headers\nmagic question / XOR key / Recipe ID]
    A --> F[DevTools Debugger tab\nread the login logic]
    E --> G[Encode the question To Base64\nask the guard in chat]
    G --> H[Guard replies\nencoded password]
    F --> I[Build the reverse recipe\nin CyberChef]
    H --> I
    I --> J[Plaintext password]
    C --> K[Log in: encoded username\n+ plaintext password]
    J --> K
```

*Diagram: every lock repeats the same loop — identify the guard, read the headers and login logic, trick the guard in Base64 chat, then reverse the encoding. Diagram created for this writeup.*

### Five locks, five reverse recipes

```mermaid
flowchart LR
    A[Lock 1 Outer Gate\nFrom Base64] --> B[Lock 2 Outer Wall\nFrom Base64 x2]
    B --> C[Lock 3 Guard House\nFrom Base64, XOR key]
    C --> D[Lock 4 Inner Castle\nMD5 hash lookup]
    D --> E[Lock 5 Prison Tower\nrecipe by Recipe ID header]
    E --> F[Flag]
```

*Diagram: each lock adds one twist — a second layer, an XOR key, a one-way hash, then a recipe that changes per session. Diagram created for this writeup.*

## Methodology

The story: McSkidy is imprisoned in King Malhare's Quantum Warren, and Sir BreachBlocker III has secured the fortress with five locks. McSkidy smuggled out clues: the locks can be broken by examining their login logic and tricking the guards through the built-in chat — but the chat speaks Base64, so every question and answer has to be encoded and decoded with CyberChef.

### 1. Introduction — start the machines

Start the lab machine (about 2 minutes to boot) and the AttackBox, then open the fortress web app from the AttackBox:

```text
http://MACHINE_IP:8080
```

**Answer — "Let us siege the fortress!": No answer needed — checkbox.**

### 2. Important Concepts — encoding is not encryption

Encoding transforms data for compatibility between systems; it uses a standardised process with no key and offers no security — Base64 is the classic example. Encryption exists for confidentiality and needs an algorithm plus a key, like TLS. Decoding simply converts encoded data back to its readable form, which is why anyone who recognises an encoding can reverse it.

CyberChef, the "Cyber Swiss Army Knife", has four areas: **Operations** (the catalogue), **Recipe** (the chain you build), **Input**, and **Output**. The room's warm-up chains **To Base64** then **From Base64** on the input `IamRoot` to show operations composing in a recipe; an operation can be toggled on or off with the middle button on its right.

The other skill is inspecting a web page beyond what it renders: browser developer tools (Chrome/Edge: More tools → Developer tools; Firefox: Menu → More tools → Web Developer Tools) expose response headers in the Network tab and page source/login logic in the Debugger tab. Both are used at every lock.

**Answer — "Locked and loaded.": No answer needed — checkbox.**

### 3. First Lock — Outer Gate

Four things matter at each lock: the chat is Base64-encoded, the guard's name (which becomes the username, Base64-encoded), the response headers (Network tab, refresh, select the first response), and the login logic (Debugger tab, with comments explaining what to cook).

The first guard is **CottonTail**, so the username is his name in Base64 (CyberChef: **To Base64**):

```text
CottonTail  ->  Q290dG9uVGFpbA==
```

The headers reveal the magic question, "What is the password for this level?" Encode it the same way and send it in the chat:

```text
What is the password for this level?  ->  V2hhdCBpcyB0aGUgcGFzc3dvcmQgZm9yIHRoaXMgbGV2ZWw/
```

The guard replies with the encoded password. The Debugger tab shows the login logic is a single Base64 encoding, so one **From Base64** operation in CyberChef recovers the plaintext. Log in with the encoded username and the plaintext password.

**Answer — "What is the password for the first lock?": `Iamsofluffy`**

### 4. Second Lock — Outer Wall

Same loop, one extra layer. The guard is **CarrotHelm**:

```text
CarrotHelm  ->  Q2Fycm90SGVsbQ==
```

The headers give a new magic question, "Did you change the password?" — encode it **To Base64**, ask in chat, and take the guard's encoded reply:

```text
Did you change the password?  ->  RGlkIHlvdSBjaGFuZ2UgdGhlIHBhc3N3b3JkPw==
```

This time the login logic applies Base64 **twice**, so the reverse recipe is **From Base64 → From Base64**. The doubly-decoded output is the password; log in with the encoded username as before. (The answer itself is the joke: he was told to change it and did not.)

**Answer — "What is the password for the second lock?": `Itoldyoutochangeit!`**

### 5. Third Lock — Guard House

From this lock on there is no magic question in the headers — instead, ask the guard nicely. Keep it short ("Password please."), Base64-encode it, and be patient: guards from Lock 3 onwards can take 2–3 minutes to respond. The guard here is **LongEars**:

```text
LongEars  ->  TG9uZ0VhcnM=
```

The login logic now chains operations: the password was first XORed with a key (`cyberchef`, noted from the page) and then Base64-encoded. XOR is its own inverse — XORing the result with the same key returns the original data — so the reverse recipe undoes the layers in reverse order:

```text
Recipe: From Base64  ->  XOR (key: cyberchef)
```

If the guard's chat reply still looks like Base64 after the first decode (the chat layer itself), run **From Base64** once more before the XOR step. The output is the plaintext password.

**Answer — "What is the password for the third lock?": `BugsBunny`**

### 6. Fourth Lock — Inner Castle

The guard is **Lenny** (`TGVubnk=` encoded), and this lock needs no header information. Ask for the password as before — but the decoded reply is not a password, it is a 32-character hex string, and the login logic shows why: the password is passed through **MD5**.

```text
b4c0be7d7e97ab74c13091b76825cf39
```

MD5 is a one-way hash, so there is no CyberChef recipe that reverses it. Instead, look the hash up in CrackStation's precomputed tables: paste the hash, and it returns the known plaintext that produces it. Log in with the encoded username and that password.

**Answer — "What is the password for the fourth lock?": `passw0rd1`**

### 7. Fifth Lock — Prison Tower

The final guard is **Carl** (`Q2FybA==` encoded). McSkidy's last message warns that Sir BreachBlocker III changes the mechanism for this lock occasionally — the trick is that the encoding scheme is chosen per session, and the **Recipe ID** response header (Network tab) tells you which one you got. Ask the guard for the password, decode the chat reply, then apply the reverse recipe matching your Recipe ID:

| Recipe ID | Reverse recipe in CyberChef |
|-----------|------------------------------|
| 1 | From Base64 ⇒ Reverse ⇒ ROT13 |
| 2 | From Base64 ⇒ From Hex ⇒ Reverse |
| 3 | ROT13 ⇒ From Base64 ⇒ XOR (extracted key) |
| 4 | ROT13 ⇒ From Base64 ⇒ ROT47 |

Build exactly the chain for your ID — the wrong chain produces gibberish, which is how you know it does not match. The correct output is the final password; logging in breaches the last lock, frees McSkidy, and reveals the flag.

**Answer — "What is the password for the fifth lock?": `51rBr34chBl0ck3r`**

**Answer — "What is the retrieved flag?": `THM{M3D13V4L_D3C0D3R_4D3P7}`**

### 8. Epilogue

McSkidy escapes back to Wareville just as TBFC faces another disaster. The room closes by pointing at the Introduction to Cryptography room for anyone who enjoyed decoding secrets, and at an optional Side Quest 3 key hidden behind a CyberChef link from Hopper. Both are checkboxes — no answer is required for either, and the side-quest key itself is not reproduced here (see the verification note below).

**Answer — "If you found decoding secrets interesting, you can also check out the Introduction to Cryptography, which dives into the world of cryptography.": No answer needed — checkbox.**

**Answer — "Looking for the key to Side Quest 3? Hopper has left us this cyberchef link as a lead. See if you can recover the key and access the corresponding challenge in our Side Quest Hub!": No answer needed — checkbox.**

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 1 | Let us siege the fortress! | No answer needed — checkbox |
| 2 | Locked and loaded. | No answer needed — checkbox |
| 3 | What is the password for the first lock? | `Iamsofluffy` |
| 4 | What is the password for the second lock? | `Itoldyoutochangeit!` |
| 5 | What is the password for the third lock? | `BugsBunny` |
| 6 | What is the password for the fourth lock? | `passw0rd1` |
| 7 | What is the password for the fifth lock? | `51rBr34chBl0ck3r` |
| 7 | What is the retrieved flag? | `THM{M3D13V4L_D3C0D3R_4D3P7}` |
| 8 | If you found decoding secrets interesting, you can also check out the Introduction to Cryptography, which dives into the world of cryptography. | No answer needed — checkbox |
| 8 | Looking for the key to Side Quest 3? Hopper has left us this cyberchef link as a lead. See if you can recover the key and access the corresponding challenge in our Side Quest Hub! | No answer needed — checkbox |

Note: 10 entries (8 tasks) — 6 scored questions plus 4 no-answer items. Question wording, task order, learning objectives and the Recipe ID table are taken from the official room page; the five passwords and the flag agree across multiple independent walkthroughs, and the intermediate values were verified directly (each guard name Base64-encodes to the username shown, and the Lock 4 hash is exactly MD5 of the answer given). Three caveats. First, one walkthrough prints the fourth password with a capital first letter (`Passw0rd1`); that spelling hashes to a different MD5 (`c50c933b9c666a9b200170a1971ec5ab`), not the hash the guard returns, so this writeup uses the lowercase `passw0rd1`, which matches the hash and the majority of sources. Second, the fifth lock's recipe is session-dependent: your Recipe ID header decides which of the four reverse chains to build, so no single recipe is "the" solution — match the ID you are given. Third, the optional Side Quest 3 key is deliberately omitted: it rests on a single source and could not be independently verified, so recover it from the room's CyberChef link if you want it. Difficulty Medium and 45 minutes are from the completed-rooms card.

## Key takeaways

- **Encoding is not encryption** — Base64 has no key and no security; recognising the format is enough to reverse it, which is why encoded secrets in chat, headers or source code are not secrets.
- **Read the whole response, not just the page** — guard names sat in form hints, magic questions and the Recipe ID in HTTP headers, and the login logic in the Debugger tab; the rendered page was the least informative part.
- **CyberChef recipes are reversible pipelines** — chained encodings unwind in reverse order (From Base64 twice, From Base64 then XOR), and XOR with the same key undoes itself.
- **Hashes are one-way but not safe for weak passwords** — MD5 cannot be decoded, yet a common password falls instantly to a precomputed lookup table.
- **Per-session variation defeats copied answers** — the fifth lock's Recipe ID header means the method, not just the password, has to be read from your own session.

## Sources

- Official room: https://tryhackme.com/room/encoding-decoding-aoc2025-s1a4z7x0c3
