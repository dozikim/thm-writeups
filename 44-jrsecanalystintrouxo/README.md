# Security Analyst Intro

![44 Security Analyst Intro](../assets/jrsecanalystintrouxo.jpg)

- **Room:** https://tryhackme.com/room/securityanalystintroda
- **Note:** This room was formerly listed under the `jrsecanalystintrouxo` slug.
- **Difficulty:** Easy (Beginner) — not stated on the room page; described as a beginner room in walkthroughs and the first room of the SOC Level 1 path
- **Type:** SOC Level 1 introduction — guided reading, an interactive journal, and a simulated SIEM lab in a static site (no machine to deploy, no terminal needed)
- **Creator:** Not stated on the room page
- **Official description:** "Enter the Security Operations Centre environment to discover the roles and responsibilities of a defensive security team and experience a day in the life of a Security Analyst."

## Learning objectives

- Understand what a Security Operations Centre (SOC) is and the roles within it
- Understand the daily duties of a security analyst
- Experience a typical day as a member of a security analyst team
- Investigate a real alert end to end: detect it, check the attacker's reputation, escalate it, and contain it

## Tools used

A web browser only. The hands-on lab is the **Junior SOC Analyst Web App**, opened from the room with the green **View Site** button (split view, static site — no AttackBox, VPN, or SSH needed). Its four tabs mirror a real triage workflow: **SIEM Dashboard**, **IP Hunter**, **Escalation**, and **Firewall**. The IP Hunter step mentions the same open reputation databases analysts use in real work — AbuseIPDB and Cisco Talos Intelligence.

## Diagrams

### The SOC team — who does what

```mermaid
flowchart TD
    subgraph SOC["Security Operations Centre (24/7)"]
        WG[Will Griffin\nSecurity Analyst\nfirst line of defence\nmonitors + investigates alerts]
        CS[Corey Stevens\nSOC Engineer\nkeeps the tools running\ntunes alerts — not on shift]
        EC[Emily Conway\nSOC Manager\nruns the team day to day\nreports to senior management]
        DH[Daniel Herrera\nIncident Responder\nonly pulled in for\nmajor incidents]
    end
    WG -->|escalates complex cases| EC
    WG -->|major incident| DH
    CS -->|working tools + useful alerts| WG
```

*Diagram: the four colleagues the room introduces — the analyst watches the alerts, the engineer keeps the tools that produce them working, the manager runs the team, and the incident responder only appears when something serious happens. Diagram created for this writeup.*

### The L1 loop — one alert from detection to containment

```mermaid
flowchart LR
    A[SIEM Dashboard\n2 Critical SSH alerts\nsame source IP] --> B[Copy the IP\nunlocks IP Hunter]
    B --> C[IP Hunter\nreputation lookup\nMalicious — 4 attacks]
    C --> D[Escalation\nWill Griffin\nSOC Team Lead]
    D --> E[Firewall\nblock the IP\nflag revealed]
    E --> F[Investigate further\nwhile the attacker\nis locked out]
```

*Diagram: the lab is the junior analyst's loop in miniature — detect, enrich, escalate, contain — and each tab only unlocks after the previous step is done. Diagram created for this writeup.*

## Methodology

### 1. Meet the Security Operations Centre (SOC)

A SOC is the team that watches over a company's systems and steps in when something is wrong. The room introduces the four people you will work with:

- **Will Griffin, Security Analyst** — the first line of defence. He monitors for suspicious activity and investigates it. Analysts come in multiple levels of seniority.
- **Corey Stevens, SOC Engineer** — not on shift and doesn't look at alerts himself. He keeps the security tools running and set up properly, which is what makes those alerts useful in the first place.
- **Emily Conway, SOC Manager** — runs the team day to day and reports up to senior management. If something is stuck outside your own work, she is usually who sorts it.
- **Daniel Herrera, Incident Responder** — you won't see much of him most weeks. When he shows up, it usually means something serious is going on; he is only pulled in for major incidents.

The SOC's daily duties — the work a junior analyst grows into — include spotting and stopping malware on a coworker's laptop, investigating a phishing campaign aimed at the finance team, playing a part in a bigger incident where an attacker steals company-wide data, teaming up with colleagues to build new rules to detect hackers, and training the rest of the organisation on good cyber security practice (strong passwords, data handling, spotting phishing emails).

The task closes with a True/False check on what a SOC is allowed to do. A SOC monitors, investigates, reports, and responds within its own network — it does not attack back. Hacking the attackers is not part of the job, and in most places it would be illegal.

**Answer — "When the SOC team detect hackers in their network, they hack them back. True or False?": `False`**

### 2. A day in the life of a security analyst

A security analyst monitors the activity in the organisation's systems for anything untoward, investigates, determines whether there is malicious activity, and reports it to the wider team. A normal shift might start with a scroll through the security news — a big company breached, a group running a fresh campaign, a new vulnerability announced. Staying aware of it all is part of the job, because you are the one keeping your own company off that list.

A junior analyst's daily duties are:

- Reviewing security alerts as they come in
- Sitting in on team discussions about ongoing issues
- Working with other teams when something affects them too
- Keeping up with new attack techniques, since they change often

Then the room hands you Sam's working day: click the **Open Journal** button, which opens Sam's journal on the right, and work through his Monday by interacting with the various stages. Retracing the day gives you a flag.

**Answer — "After retracing Sam's working day, what flag was given to you?": verify in the lab (see the note after the Q&A table — no public walkthrough covers this task yet).**

### 3. Become a security analyst — the lab

This is the hands-on part. Click the green **View Site** button to open the **Junior SOC Analyst Web App** in split view. It has four tabs, and each one unlocks only after the previous step is done. The whole lab is one investigation: an outside IP brute-forced SSH and got in, and you confirm it, escalate it, and block it.

**Step 1 — Spot the alert in the SIEM Dashboard.** The Alerts table lists five events. Two are marked **Critical** and both name the same source, `221.181.185.159`: first unauthorised login attempts to port 22, then a *successful* SSH login four minutes later. That sequence — failed attempts followed by a success from the same IP — is the classic sign of a brute-force attack that worked. The Low and Medium alerts about John Doe and the IT Automation account are noise for this case. Click the copy icon at the end of a critical alert row; a green "IP Address copied to clipboard" notice confirms it and unlocks the next tab. Opening the IP Hunter tab too early gives an "Unauthorized Access" message.

**Step 2 — Check the IP's reputation in IP Hunter.** Paste the IP into the field and press **Submit**. The lookup returns **Malicious — Involved in 4 Cyber Attacks**, with ISP China Mobile Communications Corporation, country China, and the categories Port Scan, C2 Server, and PlugX. In real work, analysts run this same check on open databases such as AbuseIPDB or Cisco Talos Intelligence, and can report bad IPs back to them.

**Step 3 — Escalate to the right person.** A failed login alone would not be urgent, but a successful login from a known-malicious IP is an incident, so it has to be escalated. The lab offers four staff members: Will Griffin (SOC Team Lead), Carolyn Stone (Security Architect), Nadia Watson (Python Developer), and Gideon Gean (Sales Executive). Picking someone outside the SOC is rejected — choosing Nadia, for example, returns "Nadia is a Python Guru, not a cyber security expert!" Select **Will Griffin**, then click **Escalate**.

**Step 4 — Block the IP on the firewall.** While Will analyses the alert, you have permission to contain the attack. On the Firewall tab, enter `221.181.185.159`, add an optional comment (for example, "Successful SSH login from malicious IP"), and click **Block IP Address**. The IP joins the block list next to earlier entries for SSH brute force, phishing, and website scanning, and a pop-up shows the flag.

**Answer — "Investigate the alert and stop the attacker. What flag is provided at the end?": `THM{until-we-meet-again}`**

## All Questions & Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | When the SOC team detect hackers in their network, they hack them back. True or False? | `False` |
| 2 | After retracing Sam's working day, what flag was given to you? | Verify in lab |
| 3 | Investigate the alert and stop the attacker. What flag is provided at the end? | `THM{until-we-meet-again}` |

Note: the question list above follows the live official room page (fetched 6 Dec 2026), which has 3 tasks and 3 graded questions. This room has been restructured since the public walkthroughs were written: the Medium walkthrough (Emman Cajucom, 11 Nov 2026) and the DEV walkthrough (2025) describe an older version whose Task 1 asked "Which team do you work with as a Junior Security Analyst?" (answer `SOC`) and whose lab task had three separately graded questions — the malicious IP (`221.181.185.159`), the escalation target (`Will Griffin`), and the flag. Those questions do not appear on the current live room page, which asks only for the final flag in Task 3; the IP and escalation steps are still the lab workflow, so they are documented in the methodology above rather than as graded questions. The True/False question in Task 1 and the Sam's journal task in Task 2 are new in the restructured room — no public walkthrough covers either. The `False` answer follows directly from the room's own teaching text (the SOC monitors, investigates, and reports; nothing in the room describes hacking back), but it is single-sourced to the room page. The Task 2 journal flag is not published in any public source found, so it is marked "Verify in lab" — do not reuse the Task 3 flag for it. The Task 3 flag `THM{until-we-meet-again}` is confirmed in plain text by the Medium walkthrough and corroborated by the DEV walkthrough, which masks it as `THM{*******************}` — 19 asterisks, exactly the length of `until-we-meet-again` — and by a third walkthrough (motasem-notes) which prints it in uppercase as `THM{UNTIL-WE-MEET-AGAIN}`; the lowercase form is used here, matching the Medium walkthrough. The same flag value also appears as the final flag of the Linux CLI — Shells Bells room (Batch 8), so it looks like a reused generic flag rather than one unique to this room. The IP Hunter details (ISP, country, categories) come from the Medium walkthrough only, in text; the DEV walkthrough shows the same lookup only in screenshots.

## Key takeaways

- A SOC is a team, not a single role: the analyst triages alerts, the engineer keeps the detection tools working, the manager runs the team, and the incident responder is reserved for major incidents.
- A junior (Tier 1 / SOC L1) analyst is the first line of defence — monitoring and investigating alerts in a 24/7 operation, and escalating what they cannot close themselves.
- Triage by severity and pattern, not by single alerts: failed logins followed by a success from the same IP matter far more than any one event on its own.
- Enrich before acting: a reputation lookup turns a suspicious IP into a confirmed malicious one (involved in 4 cyber attacks, with C2 and PlugX categories) before anyone is bothered.
- Escalate to the right role: a confirmed incident goes to the SOC lead / senior analyst, not to whoever is available — the lab rejects developers, architects, and sales staff.
- Contain quickly: blocking the IP at the firewall slows the attacker while the deeper investigation continues.
- A SOC defends its own network — it does not hack attackers back.
- The whole L1 loop fits in four steps: detect, enrich, escalate, contain.

## Sources

- Official room: https://tryhackme.com/room/securityanalystintroda
