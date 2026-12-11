# Race Conditions - Toy to The World

![68 Race Conditions - Toy to The World](../assets/race-conditions-aoc2025-d7f0g3h6j9.jpg)

- **Room:** https://tryhackme.com/room/race-conditions-aoc2025-d7f0g3h6j9
- **Difficulty:** Easy
- **Duration:** 30 min
- **Type:** Advent of Cyber 2025 — Day 20: exploiting a checkout race condition to oversell limited stock
- **Creator:** Not stated on the room page
- **Official description:** "Learn how to exploit a race condition attack to oversell the limited-edition SleighToy."

## Learning objectives

- Understand what race conditions are and how they can affect web applications.
- Learn how to identify and exploit race conditions in web requests.
- See how concurrent requests can manipulate stock or transaction values.
- Explore simple mitigation techniques to prevent race condition vulnerabilities.

## Tools used

Burp Suite (Proxy HTTP history and Repeater tab groups with parallel sending) on the AttackBox, with Firefox routed through Burp via the FoxyProxy `Burp` profile — Burp's built-in browser works too. The target is the TBFC shopping-cart web app at `http://MACHINE_IP`. No shell or scripting is needed: the whole exploit is replaying one captured checkout request many times at once.

## Diagrams

### The check-then-act gap

```mermaid
sequenceDiagram
    participant A as Checkout request 1
    participant B as Checkout request 2
    participant S as TBFC server / stock
    A->>S: Check stock (10 available)
    B->>S: Check stock (still 10 — not yet updated)
    A->>S: Create order, deduct stock
    B->>S: Create order, deduct stock
    Note over S: Both passed the check before either write landed.<br/>Repeat with 15 parallel copies and stock goes negative.
```

*Diagram: each request reads a stock value that the others have not yet changed, so every copy passes a check that only some of them should. Diagram created for this writeup.*

### Attack flow

```mermaid
flowchart TD
    A[Log in as attacker] --> B[Buy 1 SleighToy normally<br/>Add to Cart, Checkout, Confirm and Pay]
    B --> C[Burp Proxy, HTTP history:<br/>find POST /process_checkout]
    C --> D[Send to Repeater,<br/>add tab to a group, e.g. cart]
    D --> E[Duplicate tab<br/>about 15 copies]
    E --> F[Send group in parallel<br/>last-byte sync, then Send group]
    F --> G[Refresh the shop:<br/>multiple orders, negative stock, flag shown]
    G --> H[Repeat the whole flow<br/>for Bunny Plush Blue]
```

*Diagram: one legitimate purchase provides the exact request to clone; parallelism, not modification, is the exploit. Diagram created for this writeup.*

## Methodology

The Best Festival Company (TBFC) released a limited-edition SleighToy with only ten units, yet more than ten buyers got success confirmations. The cause was timing: many checkouts landed in the same instant, each seeing stock that the others had not yet deducted. This room reproduces that flaw and then oversells a second product the same way.

### 1. Introduction

Start the target machine and the AttackBox (the machine needs roughly two minutes to boot), then open the app at `http://MACHINE_IP` in the AttackBox browser to confirm you can reach it.

**Answer — "I can successfully connect to the machine.": No answer needed — checkbox.**

### 2. Race Condition

A race condition is what happens when concurrent actions touch shared state — inventory, a balance, a one-time token — without proper synchronisation, so the result depends on the order in which they happen to finish. The room groups them into three kinds:

- **Time-of-Check to Time-of-Use (TOCTOU):** something is checked, then used later, but it changed in between — for example, stock is checked before it is updated, so two buyers both claim the last item.
- **Shared resource:** several actors update the same data at once with no control, and whichever write lands last wins, silently overwriting the others.
- **Atomicity violation:** an operation that should happen all-or-nothing is split into steps, and another request slips between the steps, leaving the state inconsistent.

The TBFC checkout is the first kind in practice: the stock check and the stock deduction are separate moments, and parallel requests all fit through the gap.

**Set up Burp.** In Firefox on the AttackBox, open FoxyProxy and select the `Burp` profile so traffic goes through Burp Suite. Launch Burp from the Desktop icon, choose `Temporary project in memory`, click `Next`, then `Start Burp`. In `Proxy > Intercept`, make sure intercept is **off** (the button should read "Intercept off") so normal browsing is not held up. Burp's built-in browser (`Proxy > Intercept > Open browser`) is an equally good alternative and skips the FoxyProxy step.

**Make one legitimate purchase.** Browse to `http://MACHINE_IP` and log in with the account given in the room: username `attacker`, password `attacker@123`. The dashboard shows the SleighToy Limited Edition with 10 units. Click `Add to Cart`, then `Checkout`, then `Confirm & Pay` on the checkout page, and confirm the order succeeds. This normal order is not wasted effort — it creates the exact request you are about to clone, with a valid session cookie attached.

**Capture and clone the checkout request.** In Burp, open `Proxy > HTTP history` and find the `POST` request to `/process_checkout` from that purchase. Right-click it and choose `Send to Repeater`. In the Repeater tab, right-click the request tab, choose `Add tab to group`, then `Create tab group`, name the group something like `cart`, and click **Create**. Right-click the tab again, choose `Duplicate tab`, and enter about **15** copies — comfortably more than the remaining stock, so several requests must oversell if they all pass the check.

**Fire them all at once.** From the Repeater `Send` dropdown, select `Send group in parallel (last-byte sync)`. Last-byte synchronisation holds each request until only its final byte remains unsent, then releases them together, which squeezes the requests into the narrowest possible timing window. Then click `Send group (parallel)` to actually launch the group. Sending the copies one after another would not work: sequentially, each request would see the updated stock and the extra ones would be refused.

**Collect the first flag.** Refresh the shop in the browser. Instead of one order, there are many confirmed orders, and the SleighToy stock has dropped below zero — the app shows the flag once the stock is negative.

**Answer — SleighToy Limited Edition flag: `THM{WINNER_OF_R@CE007}`.**

**Repeat for the second product.** Do the same sequence again for **Bunny Plush (Blue)**: add it to the cart, check out once normally, capture that product's `POST /process_checkout` request from HTTP history, send it to Repeater, group and duplicate the tab, and send the group in parallel with last-byte sync. When its stock also goes negative, the second flag appears in the app.

**Answer — Bunny Plush (Blue) flag: `THM{WINNER_OF_Bunny_R@ce}`.**

**Mitigation.** The fix is to make check-and-deduct indivisible and duplicates harmless:

- Wrap stock deduction and order creation in a single **atomic database transaction**, so they succeed or fail together.
- **Re-validate stock immediately before committing**, inside that transaction, rather than trusting an earlier read.
- Give checkout requests **idempotency keys**, so a duplicated submission is recognised and processed only once.
- Add **rate limiting / concurrency controls** so one session cannot fire many simultaneous checkouts.

**Answer — "Feel free to check out the Race Conditions room if you enjoyed this task.": No answer needed — checkbox.**

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 1 | I can successfully connect to the machine. | No answer needed — checkbox |
| 2 | What is the flag value once the stocks are negative for SleighToy Limited Edition? | `THM{WINNER_OF_R@CE007}` |
| 2 | Repeat the same steps as were done for ordering the SleighToy Limited Edition. What is the flag value once the stocks are negative for Bunny Plush (Blue)? | `THM{WINNER_OF_Bunny_R@ce}` |
| 2 | Feel free to check out the Race Conditions room if you enjoyed this task. | No answer needed — checkbox |

Note: 4 entries (2 tasks) — 2 no-answer checkboxes and 2 flags. Verification: the official room page confirms the URL, description, learning objectives, the `attacker` account, the 10-unit SleighToy stock, the `POST /process_checkout` endpoint, and the Repeater group / duplicate / send-in-parallel (last-byte sync) method; difficulty (Easy) and duration (30 min) are from the completed-room card, and no creator is stated in the fetched text. Both flags were cross-checked against multiple independent public walkthroughs: the SleighToy flag agrees everywhere, and the Bunny Plush flag is given in the mixed-case form used above by two sources, while one source prints it in all caps (`THM{WINNER_OF_BUNNY_R@CE}`) — if the mixed-case form is rejected, try that variant, and in either case read the flag from the app once the stock is negative rather than trusting print. Minor method variations between sources do not change the result: the room's example duplicates the tab 15 times (one walkthrough used 50), and intercept is turned off for browsing in the room text while one walkthrough turns it on to catch the checkout request — either way, what matters is capturing one genuine `POST /process_checkout` and sending its copies truly in parallel.

## Key takeaways

- **Sequential testing hides race conditions** — the checkout looks correct one request at a time; the bug only exists when requests overlap, so concurrency has to be part of testing.
- **Check-then-act is the pattern to hunt** — any "read a value, decide, then write" flow (stock, balance, coupon, one-time token) has a window where parallel copies all pass the check.
- **Last-byte sync maximises overlap** — holding requests until their final byte and releasing them together is far more reliable than just clicking fast or scripting near-simultaneous sends.
- **Clone a real request** — capturing a legitimate checkout keeps cookies and parameters valid, so the attack needs no tampering at all, only timing.
- **Fixes must be atomic, not faster** — transactions with final validation, idempotency keys, and concurrency limits close the window; merely speeding up the stock update only narrows it.

## Sources

- Official room: https://tryhackme.com/room/race-conditions-aoc2025-d7f0g3h6j9
