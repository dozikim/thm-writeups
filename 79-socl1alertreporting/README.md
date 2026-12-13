# SOC L1 Alert Reporting

![79 SOC L1 Alert Reporting](../assets/socl1alertreporting.jpg)

- **Room:** https://tryhackme.com/room/socl1alertreporting
- **Difficulty:** Easy
- **Duration:** 60 min
- **Type:** SOC / blue-team fundamentals — alert reporting with the Five Ws, escalation to L2, and SOC communication, practised in a simulated SOC dashboard
- **Creator:** Not stated on the room page
- **Official description:** "Learn how to properly report, escalate, and communicate about high-risk SOC alerts."

## Learning objectives

- Understand the need for SOC alert reporting and escalation
- Learn how to write alert comments or case reports properly
- Explore escalation methods and communication best practices
- Apply the knowledge to triage alerts in a simulated environment
- Feel more confident in SOC Simulator and during SAL1 certification

## Tools used

No VM or AttackBox is needed. The room is theory plus the in-browser **SOC Dashboard** (opened from Task 1), a simulated alert queue where you open alert details, assign alerts to yourself or to the L2 on shift, move them to **In Progress**, set a verdict, and fill in the **Analyst Comment** field. The concepts are the tools: the Five Ws report format, verdicts (True Positive / False Positive), and the escalation workflow. Prerequisite per the room: complete the preceding SOC L1 Alert Triage room, know common attacks, and know L1 responsibilities.

## Diagrams

### The alert funnel: report, escalate, communicate

```mermaid
flowchart LR
    A[Alerts arrive<br/>SIEM, EDR, or<br/>ticket platform] --> B[L1 triage<br/>most closed as<br/>False Positive or<br/>handled at L1]
    B --> C[Alert reporting<br/>document findings<br/>and evidence]
    C --> D{Complex or<br/>threatening<br/>True Positive?}
    D -->|No| E[Close at L1<br/>with the report<br/>on record]
    D -->|Yes| F[Alert escalation<br/>reassign to L2<br/>on shift + ping them]
    F --> G[L2 investigates,<br/>remediates, or starts<br/>Incident Response]
    C -.-> H[Communication<br/>IT, HR, management<br/>as needed]
    F -.-> H
```

*Diagram: triage decides, reporting preserves the reasoning, escalation hands the real threats upward — communication runs alongside both. Diagram created for this writeup.*

### Writing a report L2 can use: the Five Ws

```mermaid
flowchart TD
    A[Open the alert<br/>read every field] --> B[Who<br/>user, account,<br/>or process involved]
    B --> C[What<br/>exact action or<br/>event sequence]
    C --> D[When<br/>start and end<br/>timestamps]
    D --> E[Where<br/>device, IP,<br/>or website involved]
    E --> F[Why<br/>reasoning behind<br/>your verdict]
    F --> G[Save Analyst Comment<br/>set verdict, assign<br/>and escalate if needed]
```

*Diagram: a good alert report answers Who, What, When, Where, and — most importantly — Why, so the next analyst never starts from scratch. Diagram created for this writeup.*

## Methodology

### 1. Introduction

During or after triage, an L1 analyst may be unsure how to classify an alert and need senior support or information from the system owner — or may be looking at a real attack that needs immediate action. This room covers that gap with three terms: **alert reporting**, **escalation**, and **communication**. Open the attached SOC Dashboard in a separate window; you will use it to write reports and practise escalating alerts through the rest of the room.

**Answer — "I am ready to start!": No answer needed — checkbox.**

### 2. Alert Funnel

L1 analysts receive alerts in a SIEM, EDR, or ticket management platform. Most are closed as False Positives or handled at L1; the complex and threatening ones go to L2, who remediate most breaches. The room's funnel image makes the proportions concrete: L1 works through the bulk of alerts, a much smaller set of True Positives is escalated to L2, and only a rare incident needs DFIR.

Three definitions carry the whole room:

- **Alert reporting** — before closing or passing an alert to L2, document the investigation in detail (all relevant evidence included), especially for True Positives that require escalation. Depending on team standards and severity, this replaces a short alert comment.
- **Alert escalation** — if a True Positive needs additional actions or deeper investigation, pass it to the L2 analyst following the agreed procedures. Your report gives L2 the initial context so they spend less time re-analysing from scratch.
- **Communication** — coordinate with other departments during or after analysis, e.g. ask IT whether they approved granting admin privileges, or ask HR about a newly hired employee.

**Answers: `Alert Escalation`; `Alert Reporting`.**

### 3. Reporting Guide

Why write reports at all, beyond marking True/False Positive? The room gives three purposes:

- **Provide context for escalation** — a well-written report saves L2 lots of time and helps them quickly understand what happened.
- **Save findings for the records** — raw SIEM logs are stored for 3–12 months, but alerts are kept indefinitely, so keep all the context inside the alert just in case.
- **Improve investigation skills** — if you can't explain it simply, you don't understand it well enough; summarising alerts is a great way to build L1 skill.

The recommended format is the **Five Ws**, written for the L2 analyst, DFIR member, or IT professional who picks the alert up next:

- **Who** — which user logs in, runs the command, or downloads the file
- **What** — what exact action or event sequence was performed
- **When** — when exactly the suspicious activity started and ended
- **Where** — which device, IP, or website was involved
- **Why** — the most important W: the reasoning for your final verdict

Now the dashboard practice. First, find the alert about a sensitive document being shared externally ("Sensitive Document Share to External") and open its details; the source user email field names the leaker: `m.boslan@tryhackme.thm`.

Next, look at the new alerts. One is an email marked as phishing after delivery; its **Sender** field reads `support@microsoft.com` — a legitimate-looking Microsoft address, which is exactly why the details matter. Reading the alert shows the spoofing signs: SPF and DKIM checks (which test whether the sender is authorised to send for that domain) both fail, the message leans on urgency-based social engineering ("urgent notice", a "price increase"), and it carries an archive attachment.

Assign the phishing alert to yourself, move it to **In Progress**, and write a Five Ws report in the **Analyst Comment** — who the sender/recipient were, what the email claimed and attached, when it arrived, where (the mail flow/hosts involved), and why it is malicious (failed SPF/DKIM, urgency triggers, archive attachment, impersonated Microsoft support). Saving a good report displays the flag: `THM{nice_attempt_faking_microsoft_support}`.

**Answers: `m.boslan@tryhackme.thm`; `support@microsoft.com`; `THM{nice_attempt_faking_microsoft_support}`.**

### 4. Escalation Guide

After the verdict and the report, decide whether to escalate. Team rules vary, but the room's general guidance is to escalate when:

1. The alert indicates a major cyberattack requiring deeper investigation or DFIR.
2. Remediation is required — malware removal, host isolation, password reset.
3. Communication with customers, partners, management, or law enforcement is required.
4. You do not fully understand the alert and need help from senior analysts.

In most teams escalation itself is simple: **reassign the alert to the L2 on shift** and ping them in corporate chat or in person (some teams instead require a formal written escalation request with many fields). L2 then reads your report, validates the True Positive, communicates with other departments if needed, and for major incidents starts a formal Incident Response process. Requesting L2 support when something is unclear is explicitly fine — especially in your first months, discussing beats blindly closing an alert you don't understand.

The dashboard workflow is: move the alert to **In Progress** and analyse → write the report and set your **verdict** → if escalation is required, assign it **to your L2** on shift → L2 is notified and starts from your report.

In the dashboard, the in-progress alerts are assigned to the L2 on shift: `E.Fleming`. Escalate the phishing alert from Task 3 to them — set the right assignee and an intermediate verdict (True Positive), keeping it In Progress — and saving displays the flag: `THM{good_job_escalating_your_first_alert}`. (If you already escalated it earlier, edit the alert and click Save again.)

Then investigate the second new alert and write a detailed comment before escalating it the same way. Its details describe classic post-foothold Active Directory reconnaissance — `whoami`, `net user`, `Get-ADUser`, `nltest`, and `net group "Domain Admins" /domain` (plus `dir` and `hostname`) — run as `NT AUTHORITY\SYSTEM` (the highest privilege level, so privilege escalation has already happened) on the mail server `DMZ-MSEXCHANGE-2013` (Windows Server 2012 R2). The process chain tells the story: the IIS worker `w3wp.exe` (`C:\Windows\System32\inetsrv\w3wp.exe`) spawned `revshell.exe` from `C:\Users\Public\` — a suspicious name in a common drop location — which spawned `cmd.exe` to run the enumeration. That points to a web shell / reverse shell on an old, internet-facing Exchange server. A Five Ws comment covering that chain, a True Positive verdict, and escalation to `E.Fleming` earns the flag: `THM{looks_like_webshell_via_old_exchange}`.

**Answers: `E.Fleming`; `THM{good_job_escalating_your_first_alert}`; `THM{looks_like_webshell_via_old_exchange}`.**

### 5. SOC Communication

Escalation and reporting sound straightforward until something unexpected happens. Ideally the team has **Crisis Communication** procedures; the room walks through five cases to be ready for regardless:

- **Urgent critical alert, but L2 is unavailable for 30 minutes** — know where the emergency contacts are. First try to call L2, then L3, and finally your manager. (So no, the manager is not your first call.)
- **Slack/Teams account compromise needing user validation** — do not contact the user through the breached chat; use an alternative method such as a phone call.
- **Overwhelming alert volume, some critical** — prioritise per the workflow, but inform your L2 on shift about the situation.
- **You realise days later that you misclassified an alert and likely missed malicious action** — immediately reach out to your L2 explaining your concerns; threat actors can stay silent for weeks before impact.
- **SIEM logs are not parsed correctly or not searchable** — do not skip the alert; investigate what you can and report the issue to your L2 on shift or the SOC engineer.

**Answers: `Nay`; `Yea`.**

### 6. Conclusion

The room closes by restating the trio: alert reporting preserves and provides activity context for L2, escalation ensures threats are remediated in time, and communication keeps coordination with other departments clear and effective.

**Answer — "I am ready to move on!": No answer needed — checkbox.**

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 1 | I am ready to start! | No answer needed — checkbox |
| 2 | What is the process of passing suspicious alerts to an L2 analyst for review? | `Alert Escalation` |
| 2 | What is the process of formally describing alert details and findings? | `Alert Reporting` |
| 3 | According to the SOC dashboard, which user email leaked the sensitive document? | `m.boslan@tryhackme.thm` |
| 3 | Looking at the new alerts, who is the "sender" of the suspicious, likely phishing email? | `support@microsoft.com` |
| 3 | Open the phishing alert, read its details, and try to understand the activity. Using the Five Ws template, what flag did you receive after writing a good report? Note: Assign yourself, move the alert to In Progress, and fill in the Analyst Comment. | `THM{nice_attempt_faking_microsoft_support}` |
| 4 | Who is your current L2 in the SOC dashboard that you can assign (escalate) the alerts to? | `E.Fleming` |
| 4 | What flag did you receive after correctly escalating the alert from the previous task to L2? Note: Set the right assignee and add an intermediate verdict (TP or FP) | `THM{good_job_escalating_your_first_alert}` |
| 4 | Now, investigate the second new alert and provide a detailed alert comment. What flag did you get after escalating this alert according to the workflow? | `THM{looks_like_webshell_via_old_exchange}` |
| 5 | Should you first try to contact your manager in case of a critical threat (Yea/Nay)? | `Nay` |
| 5 | Should you immediately contact your L2 if you think you missed the attack (Yea/Nay)? | `Yea` |
| 6 | I am ready to move on! | No answer needed — checkbox |

Note: 12 entries (6 tasks) — 2 no-answer checkboxes and 10 scored answers, all published and cross-checked, so none needed a "Verify in lab" marker. Verification: the official room page at the URL above confirms the title, description, learning objectives, prerequisites, every task and question in order, the Five Ws definitions, the escalation criteria and dashboard workflow, and all five communication cases; the fetched room text does not state a difficulty, duration, or creator, so the creator field says so; difficulty Easy, duration 60 min, and the slug `socl1alertreporting` are verified against Bharat's completed-list card (2026-12-13). All 10 scored answers agree across at least two independent walkthroughs, including all three flags in full: one walkthrough redacts the two Task 4 flags (showing only their outer words), but the complete values above are published verbatim in multiple other walkthroughs and match the redacted patterns, so they are stated rather than marked "Verify in lab". Minor variations resolved as shown: Task 2 answers appear in both lower case ("alert escalation") and title case — title case is used here; the Yea/Nay answers likewise appear in both cases, capitalised here to match the question prompt; and one walkthrough describes closing the phishing alert as a false positive, which conflicts with the room's Task 4 instruction to escalate that same alert and with the spoofing evidence (failed SPF/DKIM, urgency triggers, archive attachment) — this writeup follows the room text and treats it as a True Positive to escalate.

## Key takeaways

- **Reporting, escalation, communication** are the three things that happen after triage — document the finding, hand real threats to L2, and coordinate with the rest of the organisation.
- **A verdict without a report wastes L2's time** — the report carries the context and evidence so the next analyst starts from your reasoning, not from zero; it also outlives the raw logs, which expire in months while alerts are kept indefinitely.
- **Write the Five Ws** — Who, What, When, Where, and above all Why (the reasoning behind the verdict). If you can't explain it simply, you don't understand it yet.
- **Escalate on impact or uncertainty** — major attack, remediation needed, external communication required, or simply "I don't fully understand this" are all valid reasons; blindly closing an alert you don't understand is not.
- **Escalation is a handoff, not a shrug** — In Progress, report written, verdict set, reassigned to the L2 on shift, and pinged; L2 validates, remediates, or opens Incident Response from there.
- **Look past the display name** — `support@microsoft.com` was spoofed (SPF/DKIM failures, urgency, archive attachment), and `revshell.exe` under `w3wp.exe` running AD enumeration as SYSTEM on an old Exchange server was a web-shell compromise, not admin work.
- **Crisis communication has an order** — L2 first, then L3, then manager; never validate a compromised account through the compromised channel; and own a misclassification to L2 immediately, because attackers can stay silent for weeks.

## Sources

- Official room: https://tryhackme.com/room/socl1alertreporting
