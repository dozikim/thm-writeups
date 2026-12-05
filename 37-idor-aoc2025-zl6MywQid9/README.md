# IDOR - Santa's Little IDOR

![37 IDOR - Santa's Little IDOR](../assets/idor-aoc2025-zl6MywQid9.jpg)

- **Room:** https://tryhackme.com/room/idor-aoc2025-zl6MywQid9
- **Difficulty:** Easy
- **Type:** Advent of Cyber 2025, Day 5 — web application security, hands-on IDOR exploitation against the TryPresentMe website (target machine + AttackBox)
- **Creator:** Not stated on the room page
- **Official description:** "Learn about IDOR while helping pentest the TrypresentMe website."

## Learning objectives

- Understand the concepts of authentication and authorization
- Learn how to spot potential opportunities for Insecure Direct Object References (IDORs)
- Exploit IDOR to perform horizontal privilege escalation
- Learn how to turn IDOR into SDOR (Secure Direct Object Reference)

## Tools used

Web browser with Developer Tools (Network and Storage/Local Storage tabs), Burp Suite (Proxy and Intruder), Python 3 (UUIDv1 payload generation), TryHackMe AttackBox

## Diagrams

### The four faces of IDOR in TryPresentMe

```mermaid
flowchart TD
    A[Log in as niels\nuser_id 10] --> B[Sequential IDOR\nchange user_id in Local Storage]
    B --> C[Base64 IDOR\nchild id encoded, e.g. Mg== = 2]
    C --> D[MD5 IDOR\nchild id hidden behind a hash]
    D --> E[UUIDv1 IDOR\nvoucher codes are time-predictable]
    E --> F[Fix: server-side authorization\ncheck on every request]
```

*Diagram: the room walks through four increasingly disguised forms of the same flaw — a plain number, a Base64-encoded number, an MD5-hashed number, and a time-based UUID — and ends with the fix. Diagram created for this writeup.*

### How the sequential IDOR works

```mermaid
flowchart LR
    subgraph Browser["Browser (logged in as niels)"]
        LS[Local Storage\nauth_user: user_id 10]
    end
    subgraph Server["TryPresentMe server"]
        DB[(Database)]
    end
    LS -- "view_accountinfo, user_id=10" --> Server
    Server -- "niels' own account" --> Browser
    LS -- "change user_id to 15,\nrefresh" --> Server
    Server -- "another parent's account\n(no ownership check!)" --> Browser
```

*Diagram: the server trusts the client-supplied `user_id` and never checks that the logged-in user owns the account being requested — changing the number in Local Storage is enough to read someone else's data. Diagram created for this writeup.*

## Methodology

### 1. Introduction — the story

The elves of Wareville are on high alert since McSkidy went missing. Parents cannot activate vouchers on the **TryPresentMe** website, and they are receiving targeted phishing emails containing information that is not public. The support team found a suspiciously named account, **Sir Carrotbane**, with many vouchers assigned to it; the account has been deleted and the vouchers retrieved, but something is still wrong. Your job is to investigate the TryPresentMe website and fix the vulnerabilities.

**Answer — Task 1 ("My target machine and the AttackBox have started and I am ready to learn about IDOR.") has no graded answer.**

### 2. IDOR on the shelf — the theory

IDOR stands for **Insecure Direct Object Reference**, a type of access control vulnerability. Web applications use references to decide what data to return, and if the server does not check that you are allowed to view that data before sending it, sensitive information leaks. The classic example is a package-tracking link such as `https://awesome.website.thm/TrackPackage?packageID=1001`: since `packageID` is a sequential number, anyone can guess other customers' package IDs, and the application never verifies that the requester owns the package. Under the hood the query is simply:

```sql
SELECT person, address, status FROM Packages WHERE packageID = value;
```

Two concepts explain the root cause:

- **Authentication** — verifying who you are (username and password, then a session cookie/token on every subsequent request).
- **Authorization** — verifying what you are allowed to do (are you allowed to view this account, this package, this voucher?).

Authorization cannot happen before authentication: if the application does not know who you are, it cannot check your permissions. And if a feature does not require authentication at all, there is no way to tell who is making the request — authentication must be fixed first.

Privilege escalation comes in two flavours:

- **Vertical** — gaining access to features restricted to a higher role (for example, a normal user performing admin actions).
- **Horizontal** — using a feature you are allowed to use, but gaining access to data belonging to another user at the same privilege level.

IDOR is usually a form of **horizontal** privilege escalation: you are allowed to track packages, but only your own.

A note from one of the room's co-authors: they are not a fan of the name "IDOR" and prefer "Authorization Bypass", because the problem is not the reference itself — it is the missing authorization check. Hiding or encoding the ID (changing `/user/1` to `/user/ea21f09b2`) does not fix anything if the server still never checks permissions.

**Answers — "What does IDOR stand for?" is `Insecure Direct Object Reference`; "What type of privilege escalation are most IDOR cases?" is `Horizontal`.**

### 3. Set up the lab

Start the **target machine** (about 2 minutes to boot) and the **AttackBox**. In the AttackBox browser, open the TryPresentMe application at `http://MACHINE_IP` and log in with the credentials given in the room:

- **Username:** `niels`
- **Password:** `TryHackMe#2025`

### 4. Exploiting the sequential IDOR

Once logged in you see the TryPresentMe dashboard. Open the browser's **Developer Tools** (right-click → Inspect) and go to the **Network** tab, then refresh the page. Among the requests you will see `view_accountinfo`. Click it: the request uses `user_id` with the value of **10** — your user, niels. The response confirms `user_id` 10 is niels' account, so the application is using `user_id` as the reference for fetching account details.

Now go to the **Storage** tab in Developer Tools, expand **Local Storage**, and click the site URL. Find the `auth_user` data entry, double-click its **Value** field, change the `user_id` from `10` to `11`, and press **Enter** to save. Refresh the page — you are suddenly a completely different user. That is the simplest form of IDOR: change the `user_id` and the server hands over another user's data with no ownership check.

To find the parent with 10 children, iterate through the `user_id` values in Local Storage, refreshing after each change:

- `user_id` 11–13 — 0 children each
- `user_id` 14 (pickle) — 2 children
- `user_id` 15 (SirBreedsAlot) — 10 children

**Answer — the `user_id` of the parent that has 10 children is `15`.**

Before continuing, change the id back to `10` using the same steps, or log out and log back in as niels.

### 5. In disguise — Base64-encoded references

Not every IDOR is a plain number. On the loaded profile, click the **eye icon** next to the first child. In the **Network** tab you will see a request to the child endpoint with a value like `Mg==` — that is just the Base64 encoding of the number `2`:

```bash
echo 'Mg==' | base64 -d
# 2
```

You can still perform IDOR here, but you must Base64-encode the number first before sending it.

### 6. In digests — MD5-hashed references

Click the **edit icon** next to a child and watch the request: the identifier now looks like a random hash. Identifying it (for example with a hash-identifier tool such as hashes.com) shows it is an **MD5** hash of the child id. If you understand what value was hashed, you can perform IDOR by replicating the hashing function — generate the MD5 of each candidate id and use it in the request.

### 7. Bonus task 1 — the child born on 2019-04-17

Use either the Base64 or the MD5 child endpoint and brute-force it to find the `id_number` of the child born on 2019-04-17. Burp Suite Intruder makes the iteration fast:

1. Turn on intercept in Burp's **Proxy** tab, then click the **view (eye) icon** on a child in the web app.
2. Send the intercepted request (for example `GET /api/child/b64/MTI=`) to **Intruder**.
3. Set the attack type to **Sniper** and mark only the Base64 value (for example `MTI=`) as the payload position.
4. Set the payload type to **Numbers** (from 1 to 100, step 1).
5. Under **Payload Processing**, add the rule **Encode → Base64-encode** so Burp converts each number before injection.
6. Start the attack and search the response bodies for the target birthdate `"2019-04-17"`.

The matching response reveals the child whose `id_number` is **19**.

**Answer — the `id_number` of the child born on 2019-04-17 is `19`.**

### 8. Bonus task 2 — the voucher valid on 20 November 2025

The voucher codes look random, but their format is a **UUID**. Paste one into a UUID decoder (such as uuidtools.com) and you will see that **UUID version 1** was used. UUIDv1 embeds the generation timestamp, so if you know the exact date a code was generated, you can recover the UUID. Insider information says the voucher was generated exactly on the minute somewhere between **20:00 – 24:00 UTC on 20 November 2025** — 240 possible minutes.

Generate the 240 candidate UUIDv1 values with Python, reusing the fixed clock-sequence and node components from a voucher observed in the app:

```python
import uuid
import datetime

# Fixed UUIDv1 components taken from a voucher observed in the app:
# version 1, clock sequence ac99, node 026ccdf7d769
start = datetime.datetime(2025, 11, 20, 20, 0, 0, tzinfo=datetime.timezone.utc)
gregorian_epoch = datetime.datetime(1582, 10, 15, tzinfo=datetime.timezone.utc)

for i in range(240):
    current = start + datetime.timedelta(minutes=i)
    timestamp = int((current - gregorian_epoch).total_seconds() * 10_000_000)
    voucher = uuid.UUID(fields=(
        timestamp & 0xFFFFFFFF,          # time_low
        (timestamp >> 32) & 0xFFFF,      # time_mid
        0x11f0,                          # time_hi + version 1
        0xAC,                            # clock_seq_hi
        0x99,                            # clock_seq_lo
        0x026CCDF7D769,                  # node
    ))
    print(str(voucher))
```

Then intercept the `POST /parents/vouchers/claim` request in Burp (turn on intercept just before clicking "claim voucher" in the app, enter a dummy value, and send the request to Intruder), load the 240 generated UUIDs as the payload list, and start the attack. Sort by status code: the single valid voucher returns **200 OK** instead of "Voucher not found".

**Answer — the voucher code valid on 20 November 2025 is `22643e00-c655-11f0-ac99-026ccdf7d769`.**

### 9. The fix — turning IDOR into SDOR

The best way to stop IDOR is to make sure the server checks who is asking for the data **every time**. Hiding or changing the ID number is not enough; the system must confirm that the logged-in user is authorized to see or change that information. Do not rely on tricks like Base64 or hashing the IDs — those can still be guessed or decoded. Instead:

- Keep all real permission checks on the server, and on every request ask: *"Does this user own or have permission to view this item?"*
- Use random or hard-to-guess IDs for public links, but remember that random IDs alone do not make an app safe.
- Always test the app by trying to open another user's data and making sure it is blocked.
- Record and monitor failed access attempts — they can be early signs of someone trying to exploit an IDOR.

**Answer — "If you enjoyed today's room, check out our complete IDOR room!" has no graded answer.**

## All Questions & Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | My target machine and the AttackBox have started and I am ready to learn about IDOR. (Task 1 — Introduction) | No answer needed — read the task |
| 2 | What does IDOR stand for? | `Insecure Direct Object Reference` |
| 3 | What type of privilege escalation are most IDOR cases? | `Horizontal` |
| 4 | Exploiting the IDOR found in the `view_accounts` parameter, what is the `user_id` of the parent that has 10 children? | `15` |
| 5 | Bonus Task: Use either the base64 or md5 child endpoint and try to find the `id_number` of the child born on 2019-04-17? | `19` |
| 6 | Bonus Task: Using the `/parents/vouchers/claim` endpoint, find the voucher that is valid on 20 November 2025. What is the voucher code? | `22643e00-c655-11f0-ac99-026ccdf7d769` |
| 7 | If you enjoyed today's room, check out our complete IDOR room! | No answer needed — read the task |

Note: the two bonus answers (`19` and the voucher code) were confirmed by two independent public walkthroughs each; one walkthrough lists both bonus tasks as "No answer needed" because it does not attempt them. The voucher code was additionally verified independently: decoding it as a UUIDv1 gives a generation timestamp of 2025-11-20 21:09:00 UTC, which falls inside the stated 20:00–24:00 UTC window on 20 November 2025. One walkthrough's printed Python generator uses different fixed UUID components (clock sequence `8c4f`, node `83c222be0c4f`) from the voucher it reports, so that script as printed would not reproduce the answer — take the fixed clock-sequence and node components from a voucher observed in the lab instead, as shown in the methodology above.

## Key takeaways

- IDOR is an authorization failure, not a secrecy failure: the server authenticates you but never checks whether you own the object you asked for.
- Sequential, predictable identifiers (`user_id=10`, `packageID=1001`) are the simplest IDOR — if the number is in the request, an attacker will try the next one.
- Encoding (Base64) and hashing (MD5) do not fix IDOR: both are reversible or reproducible once the attacker knows what was encoded or hashed.
- UUIDv1 is time-based, not random: knowing the generation window lets an attacker regenerate every candidate code and brute-force the endpoint.
- The fix is always server-side authorization on every request — "Does this user own or have permission to view this item?" — plus monitoring of failed access attempts.
- Developer Tools alone (Network tab to spot the reference, Local Storage to change it) are enough to exploit the basic form of this vulnerability; Burp Suite Intruder scales the same technique to encoded, hashed, and generated identifiers.

## Sources

- Official room: https://tryhackme.com/room/idor-aoc2025-zl6MywQid9
