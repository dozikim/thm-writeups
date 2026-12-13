# Enumeration & Brute Force

![77 Enumeration & Brute Force](../assets/enumerationbruteforce.jpg)

- **Room:** https://tryhackme.com/room/enumerationbruteforce
- **Difficulty:** Easy
- **Duration:** 30 min
- **Type:** Web application pentesting — authentication enumeration via verbose errors, predictable password-reset tokens, and HTTP Basic Authentication brute forcing against the `enum.thm` lab
- **Creator:** Not stated on the room page
- **Official description:** "Enumerate and brute force authentication mechanisms."

## Learning objectives

- Understand the significance of enumeration and how it sets the stage for effective brute-force attacks.
- Learn advanced enumeration methods, mainly focusing on extracting information from verbose error messages.
- Comprehend the relationship between enumeration and brute-force attacks in compromising authentication mechanisms.
- Gain practical experience using tools and techniques for both enumeration and brute-force attacks.

## Tools used

A browser plus Burp Suite (Proxy and Intruder) to capture requests and brute-force the reset token and the Basic Auth header, a Python `requests` script supplied by the room to automate email enumeration, Crunch to generate the numeric token list, the SecLists `500-worst-passwords.txt` wordlist (`/usr/share/wordlists/SecLists/Passwords/Common-Credentials/500-worst-passwords.txt` on the AttackBox), and Hydra as the command-line alternative for the Basic Auth brute force. Task 6 also introduces `waybackurls` and Google dorks for OSINT, though installing `waybackurls` is explicitly out of scope for the room. Everything runs against the lab machine only — start it from the room page, add its IP to `/etc/hosts` as `enum.thm`, and use the AttackBox or your own VM on the TryHackMe VPN.

## Diagrams

### Enumeration first, brute force second

```mermaid
flowchart LR
    A[Candidate emails<br/>wordlist] --> B[Verbose login lab<br/>enum.thm/labs/verbose_login/]
    B -->|Email does not exist| C[Invalid account<br/>discard]
    B -->|Invalid password| D[Valid account<br/>keep]
    D --> E[Focused attack<br/>only the password<br/>or token is unknown]
    E --> F[Predictable reset token<br/>mt_rand 100-200]
    E --> G[HTTP Basic Auth<br/>admin + weak password]
    F --> H[Account takeover<br/>flag]
    G --> I[Authenticated page<br/>flag]
```

*Diagram: enumeration turns a two-dimensional guessing problem (username and password) into a one-dimensional one — confirm the account exists first, then spend every guess on the secret. Diagram created for this writeup.*

### Why the verbose error leaks accounts

```mermaid
flowchart TD
    A[Submit email +<br/>any password] --> B{Email registered?}
    B -->|No| C[Email does not exist.]
    B -->|Yes, wrong password| D[Invalid password]
    C --> E[Attacker learns:<br/>not a real account]
    D --> F[Attacker learns:<br/>real account confirmed]
    F --> G[Script the check over<br/>a whole wordlist]
    G --> H[Valid-email list for<br/>brute force / phishing]
```

*Diagram: two different error messages for the same failed login are an oracle — each response answers "does this account exist?" for free. Diagram created for this writeup.*

## Methodology

### 1. Introduction — deploy the lab

Start the target VM from Task 1, note its generated IP, and map it to `enum.thm` in `/etc/hosts`:

```text
<machine-ip>    enum.thm
```

Wait about three minutes, then visit `http://enum.thm`. The room recommends the AttackBox. Authentication enumeration means methodically probing the mechanisms that protect a web application — username validation, password policies, session management — because each one can become the weak point.

**Answer — deploy the target VM: No answer needed — checkbox.**

### 2. Authentication Enumeration

The core idea: knowing a valid username lets an attacker focus only on the password. Usernames leak wherever the application responds differently for real and fake accounts:

- **Registration pages** — "username/email already taken" confirms the account exists.
- **Password reset features** — different feedback for existing vs non-existing accounts verifies identities.
- **Verbose errors** — "username not found" vs "incorrect password" gives definitive clues.
- **Data breach information** — leaked credentials from one platform get tested for reuse on others.

Password policies leak information too: if an error message reveals the policy (for example a regex requiring an uppercase letter, a number, and a symbol), an attacker can generate a dictionary that satisfies it instead of guessing blindly.

**Answer: `Verbose Errors`.**

### 3. Enumerating Users via Verbose Errors

The lab at `http://enum.thm/labs/verbose_login/` demonstrates the oracle directly. Submit any email with any password:

- Unregistered email → **"Email does not exist."**
- Registered email, wrong password → **"Invalid password"**

That difference is all an enumeration script needs. The room supplies a Python script (`script.py`) that POSTs each candidate email to `http://enum.thm/labs/verbose_login/functions.php` with a placeholder password and `function=login`, then classifies the JSON response: if the message contains `Email does not exist` the email is `[INVALID]`, otherwise it is `[VALID]`. Download the room's common email list (`usernames_gmail.com.txt`) and run it:

```bash
python3 script.py usernames_gmail.com.txt
```

The output is a long run of `[INVALID]` lines with a single `[VALID]` hit — that address is the answer.

**Answer: `canderson@gmail.com`.**

### 4. Exploiting Vulnerable Password Reset Logic

Reset flows fail in predictable ways: guessable tokens, tokens that never expire, weak identity checks, information disclosure, and insecure transport. This lab uses the first one. The vulnerable code generates the reset token with:

```php
$token = mt_rand(100, 200);
```

That is a three-digit PIN with only 101 possible values — trivially brute-forceable. Go to `http://enum.thm/labs/predictable_tokens/`, submit `admin@admin.com` on the password reset page, and note the reset link format: `reset_password.php?token=<value>`. Capture that request in Burp, send it to Intruder, and mark the token value as the payload position. Generate the candidate list with Crunch:

```bash
crunch 3 3 -o otp.txt -t %%% -s 100 -e 200
```

Load `otp.txt` as the Intruder payload list (or use Intruder's Numbers payload type, range 100–200, step 1) and start the attack. Almost every response says "Invalid token"; the correct token returns a much larger response containing the new password ("Your new password is: …"). Log in as `admin@admin.com` with that password to reach the dashboard and the flag. The room notes real applications usually use 6-digit codes — the smaller range here is only to keep Burp Community Edition fast, and even 6 digits needs rate limiting and expiry to be safe.

**Answer: `THM{50_pr3d1ct4BL333!!}`.**

### 5. Exploiting HTTP Basic Authentication

HTTP Basic Authentication (RFC 7617) sends credentials as a Base64-encoded `username:password` string in the `Authorization` header on every request:

```text
Authorization: Basic <base64(username:password)>
```

Base64 is encoding, not encryption, and the scheme has no built-in lockout or rate limiting — so a weak password falls to brute force. Go to `http://enum.thm/labs/basic_auth/`, enter any credentials in the browser pop-up, and capture the request in Burp. Send it to Intruder, decode the Base64 string in the `Authorization` header in the Positions tab, and mark the decoded value as the payload position. Then configure the attack:

1. Payload type **Simple list**, loaded with SecLists `500-worst-passwords.txt`.
2. Payload processing rule 1: prepend the username, so each payload becomes `admin:<password>`.
3. Payload processing rule 2: Base64-encode the combined string.
4. In Payload encoding, remove `=` from the characters to URL-encode, since Base64 uses it for padding.

Start the attack. The successful guess stands out with a **200** status code instead of 401; decode its Base64 value to recover the working credentials and log in to read the flag.

**Answer: `THM{b4$$1C_AuTTHHH}`.**

The second question asks you to repeat the brute force with Hydra instead of Burp — the same username and wordlist against the same lab path:

```bash
hydra -l admin -P /usr/share/wordlists/SecLists/Passwords/Common-Credentials/500-worst-passwords.txt enum.thm http-get /labs/basic_auth/
```

**Answer — "Try using Hydra instead of Burp to brute force the password.": No answer needed — checkbox.**

### 6. OSINT

Enumeration does not have to touch the target. The Wayback Machine archives old versions of sites, and `waybackurls` dumps every archived URL for a domain, surfacing forgotten files and directories:

```bash
./waybackurls tryhackme.com
```

Google dorks do the same through search indexes, for example:

```text
site:example.com inurl:admin
filetype:log "password" site:example.com
intitle:"index of" "backup" site:example.com
```

Names, email formats, and leaked files found this way feed the candidate lists used in the earlier tasks.

**Answer — "Click me to proceed to the next task.": No answer needed — checkbox.**

### 7. Conclusion

The room closes on three points: effective enumeration identifies the vulnerabilities worth attacking, brute-force efficiency comes from intelligent wordlists and managing rate limiting/lockout, and all of it requires explicit permission from the system owner.

**Answer — "I can now attack authentication forms!": No answer needed — checkbox.**

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 1 | Deploy the target VM attached to this task by pressing the green Start Lab Machine button. After obtaining the machine's generated IP address, you can either use the AttackBox or your own VM connected to TryHackMe's VPN. Add MACHINE_IP to your /etc/hosts file. After 3 minutes, visit http://enum.thm to access the machine. We recommend using the AttackBox for this room. | No answer needed — checkbox |
| 2 | What type of error messages can unintentionally provide attackers with confirmation of valid usernames? | `Verbose Errors` |
| 3 | What is the valid email address from the list? | `canderson@gmail.com` |
| 4 | What is the flag? | `THM{50_pr3d1ct4BL333!!}` |
| 5 | What is the flag? | `THM{b4$$1C_AuTTHHH}` |
| 5 | Try using Hydra instead of Burp to brute force the password. | No answer needed — checkbox |
| 6 | Click me to proceed to the next task. | No answer needed — checkbox |
| 7 | I can now attack authentication forms! | No answer needed — checkbox |

Note: 8 entries (7 tasks) — 4 scored answers and 4 no-answer checkboxes, all published and cross-checked, so none needed a "Verify in lab" marker. Verification: the official room page at the URL above confirms the title, description, learning objectives, every task and question in order, the `enum.thm` setup, the verbose-login lab and its two error messages, the supplied enumeration script and `usernames_gmail.com.txt` list, the `mt_rand(100, 200)` reset-token code with the Crunch command, and the Basic Auth lab with the SecLists wordlist and Intruder payload-processing steps; the fetched room text does not state a difficulty, duration, or creator, so the creator field says so, and difficulty Easy, duration 30 min, and the slug `enumerationbruteforce` are verified against Bharat's completed-list card (2026-12-13), matching one walkthrough's description of it as an easy, roughly 30-minute room. All 4 scored answers agree across two independent walkthroughs. Conflicts to be aware of: one walkthrough describes Task 3 as fuzzing a registration/signup endpoint with ffuf and Task 4 as tampering with an identity parameter in a reset request — neither matches the official room, whose Task 3 is the verbose-login Python script and whose Task 4 is brute-forcing the predictable `mt_rand(100, 200)` token, so this writeup follows the official method throughout; the same walkthrough's Hydra example targets an `/admin/` path with rockyou, while the official lab path is `/labs/basic_auth/` and the official wordlist is `500-worst-passwords.txt`, which is what the Hydra command above uses. This is the `enum.thm` authentication-enumeration room — not the separate Authentication Bypass or Broken Authentication rooms.

## Key takeaways

- **Enumeration before brute force** — confirming which accounts exist first turns username-plus-password guessing into password-only guessing, which is why verbose errors matter so much.
- **Generic errors, everywhere** — login, registration, and password reset must respond identically whether or not the account exists ("Invalid username or password"), in body, status code, and timing.
- **Reset tokens must be unguessable** — a `mt_rand(100, 200)` PIN has 101 possibilities; real tokens need cryptographic randomness, short expiry, and single use, with rate limiting on top.
- **Basic Auth is only as strong as the password** — Base64 is not encryption, there is no lockout, and `admin` plus a top-500 worst password falls in under two minutes; use TLS, strong credentials, and throttling, or a modern auth scheme.
- **Wordlists and tooling do the heavy lifting** — a short Python script, Crunch, Burp Intruder payload processing, and Hydra each automate one stage; the skill is knowing which response difference marks success.
- **OSINT feeds enumeration** — archived URLs and Google dorks reveal old files, admin panels, and email formats without touching the target, so minimise what is publicly exposed.

## Sources

- Official room: https://tryhackme.com/room/enumerationbruteforce
