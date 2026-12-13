# SOC L1 Alert Triage

![78 SOC L1 Alert Triage](../assets/socl1alerttriage.jpg)

- **Room:** https://tryhackme.com/room/socl1alerttriage
- **Difficulty:** Easy
- **Duration:** 60 min
- **Type:** SOC / blue-team fundamentals — alert lifecycle, alert properties, prioritisation, and hands-on triage of three alerts in a simulated SOC dashboard
- **Creator:** Not stated on the room page
- **Official description:** "Learn more about SOC alerts and build a systematic approach to efficiently triaging them."

## Learning objectives

- Familiarise with the concept of SOC alert
- Explore alert fields, statuses, and classification
- Learn how to perform alert triage as an L1 analyst
- Practice with real alerts and SOC workflows
- Prepare for SOC Simulator and SAL1 certification

## Tools used

No VM or AttackBox is needed. The room is theory plus the attached **SOC dashboard in the TryHackMe SIEM** (opened from Task 1 in a separate window), a small simulated alert queue where you assign alerts to yourself, change status and verdict, add a comment, and close them. A threat-intelligence lookup such as VirusTotal is the natural supporting tool for checking a suspicious file hash, domain, or URL during investigation. The concepts are the real tools here: alert properties, severity/status/verdict, prioritisation rules, and the initial-actions → investigation → final-actions triage flow.

## Diagrams

### From event to alert

```mermaid
flowchart LR
    A[Event<br/>login, process launch,<br/>file download] --> B[Logged by the system<br/>OS, firewall,<br/>cloud provider]
    B --> C[Shipped to a<br/>security solution<br/>SIEM / EDR]
    C --> D{Detection rule<br/>matches?}
    D -->|No| E[Stays in the logs<br/>millions per day]
    D -->|Yes| F[Alert<br/>dozens per day<br/>for analysts to triage]
```

*Diagram: alerts exist so analysts review dozens of highlighted events instead of millions of raw logs. Diagram created for this writeup.*

### Prioritise, then triage

```mermaid
flowchart TD
    A[Alert queue] --> B[Filter<br/>only new, unassigned,<br/>unresolved alerts]
    B --> C[Sort by severity<br/>Critical, High,<br/>Medium, Low]
    C --> D[Sort by time<br/>oldest first]
    D --> E[Take ownership<br/>assign to yourself,<br/>status In Progress]
    E --> F[Investigate<br/>who / what is affected,<br/>surrounding events,<br/>threat intel]
    F --> G{Real threat?}
    G -->|Yes| H[True Positive<br/>comment, close,<br/>escalate to L2]
    G -->|No| I[False Positive<br/>comment, close,<br/>tune if noisy]
```

*Diagram: first decide which alert to take, then work it in a fixed order so no real attack is missed or double-handled. Diagram created for this writeup.*

## Methodology

### 1. Introduction

An alert is a core SOC concept: handling it properly decides whether a breach is detected and prevented or missed. This is an entry-level room for SOC L1 analysts covering the alert lifecycle from event generation to correct resolution. Open the attached SOC dashboard in a separate window — you need it for most tasks.

**Answer — "I am ready to start!": No answer needed — checkbox.**

### 2. Events and Alerts

The chain is: an **event** occurs (user login, process launch, file download), the system (OS, firewall, cloud provider) **logs** it, logs are **shipped** to a security solution such as a SIEM or EDR, and an **alert** — a notification generated when a specific event or sequence of events matches a detection rule — highlights only the suspicious, anomalous events. That turns millions of logs per day into dozens of alerts to triage.

Alert management platforms: **SIEM** systems (e.g. Splunk ES, Elastic — the usual choice), **EDR/NDR** (e.g. MS Defender, CrowdStrike — own dashboards, but SIEM/SOAR preferred for aggregation), **SOAR** (e.g. Splunk SOAR, Cortex SOAR — centralises alerts from multiple solutions in bigger teams), and **ITSM** ticket systems (e.g. Jira, TheHive).

Roles: **L1** analysts review alerts, distinguish bad from good, and notify L2 of real threats; **L2** analysts take escalations for deeper analysis and remediation; **SOC engineers** make sure alerts carry enough information for efficient triage; the **SOC manager** tracks speed and quality so real attacks are not missed.

Open the dashboard and count: there are **5 alerts**, and the most recent (latest alert time) is **Double-Extension File Creation**.

**Answers: `5`; `Double-Extension File Creation`.**

### 3. Alert Properties

Every alert generally carries eight properties:

1. **Alert Time** — when the alert was created, usually a few minutes after the actual event.
2. **Alert Name** — a summary from the detection rule's name (e.g. Unusual Login Location, Potential Data Exfiltration).
3. **Alert Severity** — urgency, initially set by detection engineers: Low/Informational, Medium/Moderate, High/Severe, Critical/Urgent.
4. **Alert Status** — New/Unassigned, In Progress/Pending, Closed/Resolved, plus custom statuses.
5. **Alert Verdict** (classification) — True Positive / real threat, or False Positive / no threat, plus custom verdicts.
6. **Alert Assignee** (owner) — the analyst responsible for the alert.
7. **Alert Description** — the rule logic, why the activity can indicate an attack, and optionally how to triage it.
8. **Alert Fields** — analyst comments and the values the alert triggered on (affected hostname, entered command line, and so on).

In the dashboard, find the already-closed **"Unusual VPN Login Location"** alert: its verdict column reads **False Positive**. Expand its details (dropdown on the right) and the source user mentioned is **M.Clark**.

**Answers: `False Positive`; `M.Clark`.**

### 4. Alert Prioritisation

With many alerts in the queue, deciding which to take first is **alert prioritisation**. The generic approach:

1. **Filter** — only take new, unseen, unresolved alerts; never one a teammate already reviewed or is investigating.
2. **Sort by severity** — Critical first, then High, Medium, Low, because critical rules are designed to be much more likely to be real, high-impact threats.
3. **Sort by time** — oldest first: if two alerts are both breaches, the older attacker is likely already dumping data while the newcomer is still discovering.

So medium before low is **Yea**, and newest-first is **Nay** (oldest first). Applying the rules to the dashboard's unresolved alerts gives the queue: first **Potential Data Exfiltration** (Critical), second **Double-Extension File Creation** (High), third **Download from GitHub Repository** (Low). Assign the first-priority alert to yourself and set its status to **In Progress**; its name is the answer.

**Answers: `Yea`; `Nay`; `Potential Data Exfiltration`.**

### 5. Alert Triage

Triage (also called alert handling/processing/investigation/analysis) runs in three stages:

- **Initial actions** — assign the alert to yourself, move it to In Progress, and familiarise yourself with its name, description, and key indicators, so you take ownership without interfering with teammates' alerts.
- **Investigation** — the complex step: understand who/what is under threat (user, hostname, cloud, network, website), note the action described (suspicious login, malware, phishing), review surrounding events just before/after, and verify with threat-intelligence platforms. Many teams provide **workbooks** (playbooks/runbooks) for specific alert categories.
- **Final actions** — decide True Positive (malicious) or False Positive (not), write a detailed comment explaining your analysis and verdict reasoning, and move the alert to **Closed**. Escalation and commenting are covered in following rooms. If no flag appears after triage, the values you set are wrong; the dashboard can be reset with **Restart** at the top right of the TryHackMe SIEM.

Work the three unresolved alerts in priority order — for each: assign to yourself, investigate the fields, set the verdict, comment, and close:

1. **Potential Data Exfiltration (Critical) → False Positive.** The large outbound transfer goes to a legitimate Zoom destination and fits video-meeting bandwidth rather than exfiltration to an attacker-controlled host. Closing it correctly as a false positive displays the flag: `THM{looks_like_lots_of_zoom_meetings}`.
2. **Double-Extension File Creation (High) → True Positive.** The "video" file has a double extension and is actually an executable; checking its hash on VirusTotal confirms it as a trojan. Closing it correctly as a true positive displays the flag: `THM{how_could_this_user_fall_for_it?}`.
3. **Download from GitHub Repository (Low) → False Positive.** The download is the official React repository from GitHub — normal developer activity, and a candidate for tuning the noisy rule. Closing it correctly as a false positive displays the flag: `THM{should_we_allow_github_for_devs?}`.

**Answers: `THM{looks_like_lots_of_zoom_meetings}`; `THM{how_could_this_user_fall_for_it?}`; `THM{should_we_allow_github_for_devs?}`.**

### 6. Conclusion

Closing an alert as True Positive does not by itself prevent the attack, but it is the essential first step. The room points onward to alert commenting and case reporting, escalation procedures, and what L2 analysts do after escalation.

**Answer — "I am ready to move on!": No answer needed — checkbox.**

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 1 | I am ready to start! | No answer needed — checkbox |
| 2 | What is the number of alerts you see in the SOC dashboard? | `5` |
| 2 | What is the name of the most recent alert you see? | `Double-Extension File Creation` |
| 3 | What was the verdict for the "Unusual VPN Login Location" alert? | `False Positive` |
| 3 | What user was mentioned in the "Unusual VPN Login Location" alert? | `M.Clark` |
| 4 | Should you first prioritise medium over low severity alerts? (Yea/Nay) | `Yea` |
| 4 | Should you first take the newest alerts and then the older ones? (Yea/Nay) | `Nay` |
| 4 | Assign yourself to the first-priority alert and change its status to In Progress. The name of your selected alert will be the answer to the question. | `Potential Data Exfiltration` |
| 5 | Which flag did you receive after you correctly triaged the first-priority alert? | `THM{looks_like_lots_of_zoom_meetings}` |
| 5 | Which flag did you receive after you correctly triaged the second-priority alert? | `THM{how_could_this_user_fall_for_it?}` |
| 5 | Which flag did you receive after you correctly triaged the third-priority alert? | `THM{should_we_allow_github_for_devs?}` |
| 6 | I am ready to move on! | No answer needed — checkbox |

Note: 12 entries (6 tasks) — 2 no-answer checkboxes and 10 scored answers, all published and cross-checked, so none needed a "Verify in lab" marker. Verification: the official room page at the URL above confirms the title, description, learning objectives, prerequisites, every task and question in order, the eight alert properties, the filter → severity → time prioritisation rules, and the three-stage triage flow (including the no-flag-means-wrong-values and Restart notes); the fetched room text does not state a difficulty, duration, or creator, so the creator field says so, and difficulty Easy, duration 60 min, and the slug `socl1alerttriage` are verified against Bharat's completed-list card (2026-12-13), matching secondary listings of TryHackMe's room-page values. All 10 scored answers, including the three flags and the Critical/High/Low priority order with False/True/False Positive verdicts, agree across at least two independent walkthroughs; finer dashboard field details (exact byte counts, hostnames, file hashes, IP addresses) appear in only one detailed walkthrough and are deliberately not claimed here. This is the SOC Level 1 path's general L1 triage room — not the Advent of Cyber "SOC Alert Triaging - Tinsel Triage" room and not the later "SOC L2 Alert Triage" room.

## Key takeaways

- **Alerts compress millions of logs into dozens of decisions** — an event is logged, shipped to a SIEM/EDR, and only rule matches become alerts an L1 analyst must judge.
- **Read an alert by its eight properties** — time, name, severity, status, verdict, assignee, description, and fields; severity, status, and verdict drive most queue decisions.
- **Prioritise in a fixed order** — filter to new/unresolved, sort Critical → Low, then oldest first; the scariest-sounding alert (Critical "Potential Data Exfiltration") still has to earn a True Positive verdict.
- **Severity is not verdict** — the Critical alert was Zoom meeting traffic (False Positive), the High double-extension executable was real malware (True Positive), and the Low GitHub download was normal developer work (False Positive).
- **Triage is ownership, investigation, then a documented verdict** — assign and set In Progress, check who/what and surrounding events with threat intel, then comment your reasoning and close; no flag means the values set were wrong.
- **False positives are tuning signals** — benign-but-noisy rules (developer GitHub downloads, conferencing bandwidth) should be tuned so the queue stays worth an analyst's attention.

## Sources

- Official room: https://tryhackme.com/room/socl1alerttriage
