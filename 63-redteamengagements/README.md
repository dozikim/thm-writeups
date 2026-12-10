# Red Team Engagements

![63 Red Team Engagements](../assets/redteamengagements.jpg)

- **Room:** https://tryhackme.com/room/redteamengagements
- **Difficulty:** Easy
- **Duration:** 90 min
- **Type:** Red team planning and engagement documentation
- **Official description:** "Learn the steps and procedures of a red team engagement, including planning, frameworks, and documentation."

## Learning objectives

- Understand the components and functions of a red team engagement.
- Learn how to plan an engagement around the client's needs, available resources, and the TTPs to be emulated.
- Understand how to write engagement documentation that follows from the client's objectives.

## Tools used

This is a documents-and-plans room, not a hands-on exploitation room. The work is reading example client objectives, a downloadable sample Rules of Engagement document, an example Concept of Operations (CONOPS), and the resource, operations, and mission plans reached through the room's "View Site" buttons, then extracting the answers those documents contain. Cobalt Strike and vectr.io appear inside the example plans as the named primary tool and communications site; neither is operated here. **There are no commands to run in this room** — the skill being practised is reading engagement paperwork carefully enough to know exactly what is permitted, when, and by whom.

## Diagrams

### From client objectives to operator actions

```mermaid
flowchart TD
    A[Client objectives] --> B[Scope: permitted and prohibited targets]
    B --> C[Rules of Engagement\nlegally binding authorisation]
    C --> D[Campaign planning]
    D --> E[CONOPS\nhigh-level overview]
    E --> F[Resource plan\ndates, people, budget]
    F --> G[Operations plan\nspecifics, comms, stopping conditions]
    G --> H[Mission plan\nexact operator actions]
    H --> I[Remediation plan\nreport and consultation]
```

*Diagram: each document narrows the one before it, from what the client wants down to what an individual operator does. Diagram created for this writeup.*

### Who each plan is written for

```mermaid
flowchart LR
    A[CONOPS] --> A1[Client and business readers\nsemi-technical summary]
    B[Resource plan] --> B1[Planners\nbulleted dates and requirements]
    C[Operations plan] --> C1[Client and red cell\nspecifics and communications]
    D[Mission plan] --> D1[Operators only\nexact actions and targets]
```

*Diagram: detail increases and the audience narrows as planning moves from CONOPS to the mission plan. Diagram created for this writeup.*

## Methodology

### 1. Introduction

A successful engagement depends on coordinated planning and communication between everyone involved. Red team engagements take several forms — tabletop exercises, adversary emulation, and physical assessments among them — and this room walks through how one is planned and documented. No prerequisite knowledge is required.

### 2. Defining Scope and Objectives

Everything starts with clearly defined client objectives, agreed between the client and the red team. Objectives set the tone for all later documentation; without them the campaign is unstructured. They also decide how focused the work is: a general internal/network penetration test uses standard TTPs, while a focused adversary emulation reproduces a specific threat group that targets the client's industry.

Scope is set by the client and typically states what the red team may **not** do or target, as well as what it may — for example, no data exfiltration, production servers off-limits, no system downtime, no exfiltration of PII, and specific in-scope and out-of-scope network ranges.

The task then gives example objectives for a mature organisation ("Global Enterprises"): identify misconfigurations and network weaknesses on exterior systems, test endpoint detection and response, evaluate overall posture, SIEM and detection, remediation, and DMZ/internal segmentation, with white cards permitted depending on downtime and length. Its scope prohibits downtime, any DDoS/DoS, harmful malware including ransomware, and PII exfiltration (arbitrary data is used instead); attacks within `10.0.4.0/22` are permitted while `10.0.12.0/22` is prohibited, interaction with `*.bethechange.xyz` is prohibited, and interaction with `*.globalenterprises.thm` is permitted.

**Answers — permitted CIDR: `10.0.4.0/22`; white cards permitted: `Y`; access to `*.bethechange.xyz`: `N`.**

### 3. Rules of Engagement

The Rules of Engagement (RoE) are the legally binding document that turns objectives and scope into an authorised agreement between client and red team — effectively the contract for the engagement, sometimes alongside a separate contract or NDA. Typical sections include an executive summary, purpose, references, scope, definitions, obligations and technical expectations, provisions, requirements/restrictions/authority, ground rules, points of contact, authorisation, approval signatures, and an appendix. The RoE is still only a summary; detailed planning expands on it later.

For this task, download the sample RoE from the task files and read it before answering.

**Answers — explicit restrictions specified: `3`; first access type mentioned: `Phishing`; permitted to attack `192.168.1.0/24`: `N`.**

### 4. Campaign Planning

Campaign planning converts the objectives and RoE into plans describing how the red team will actually operate. The room uses a set of plans adapted from military operations documents:

| Plan | Purpose | Contents |
|------|---------|----------|
| Engagement Plan | Overarching description of the red team's technical requirements | CONOPS, resource and personnel requirements, timelines |
| Operations Plan | Expansion of the engagement plan into specifics | Operators, known information, responsibilities |
| Mission Plan | Exact actions and execution times | Actions to run, time objectives, responsible operator |
| Remediation Plan | What happens after the campaign | Report, remediation consultation |

### 5. Engagement Documentation

Engagement documentation is where campaign-planning ideas become official — though "document" can be as simple as an email for some plans. The engagement plan contains the CONOPS (a non-technical overview of how the red team will meet the objectives) and the resource plan (timelines, personnel, hardware, and cloud requirements). The operations plan adds personnel detail, stopping conditions, technical requirements, and optionally the RoE. The mission plan holds optional command playbooks, execution times, and operator responsibilities. An optional remediation plan covers the report and remediation consultation.

### 6. Concept of Operations

The CONOPS is the high-level, semi-technical overview of the engagement — comparable to the executive summary of a penetration test report. It is written for readers with little technical knowledge, but still names things like common tooling and the target group. A CONOPS typically covers the client name, service provider, timeframe, general objectives/phases, other training objectives such as exfiltration, high-level tools and techniques, and any threat group being emulated.

The example CONOPS ("Holo Enterprises") describes a month-long network infrastructure assessment using an assumed-breach model starting in Tier 3 infrastructure, with reconnaissance, lateral movement and privilege escalation if goals are not met, persistence maintained for three weeks, a trusted agent able to intervene if the red cell is burned, and the final day reserved for clean-up, remediation, and consultation. Cobalt Strike is the primary tool, other tooling must match the targeted threat, and the emulated group's TTPs are those of FIN6.

**Answers — engagement length: `1 Month`; persistence duration: `3 Weeks`; primary tool: `Cobalt Strike`.**

### 7. Resource Plan

The resource plan extends the CONOPS with concrete logistics, written as bulleted subsections rather than prose: a header (personnel writing it, dates, customer), engagement dates (reconnaissance, initial compromise, post-exploitation/persistence, miscellaneous), optional knowledge required per phase, and resource requirements (personnel, hardware, cloud, miscellaneous). It should define what is needed without becoming overbearing.

Open the provided resource plan via the "View Site" button and read it before answering.

**Answers — engagement end date: `11/14/2021`; AWS cloud budget: `$1000`; miscellaneous requirements: `N`.**

### 8. Operations Plan

The operations plan is the flexible, detailed expansion of the CONOPS and can also hold the RoE. Like the resource plan it uses bulleted subsections: a header, halting/stopping conditions, required personnel, specific TTPs and attacks planned, a communications plan, and optionally the RoE. The communications plan is the notable addition — it states how the red cell talks to the other cells and the client, whether through a platform such as vectr.io, email, or Slack.

Open the provided operations plan via the "View Site" button and read it before answering.

**Answers — initial-access phishing method: `Spearphishing`; client/red-cell communication site: `vectr.io`; "if there is a system outage, the red cell will continue": `F`.**

### 9. Mission Plan

The mission plan is the operator-level document: it takes the earlier plans and assigns exact actions to named operators. At minimum it covers objectives, operators, exploits/attacks, targets (users, machines, objectives), and execution-plan variations. Where the operations plan is written from a business/client perspective, the mission plan is written from the operator/red-cell perspective, and because it is internal its format can be as simple as an email to all operators.

Open the provided mission plan via the "View Site" button and read it before answering.

**Answers — phishing campaign end date: `10/23/2021`; permitted to attack `10.10.6.78`: `N`; "when a stopping condition is encountered, continue without a team lead": `F`.**

### 10. Conclusion

The room closes by stressing that every red team has its own internal documents and way of working: the plans shown are a framework to adapt, not a definitive step-by-step manual, and the number-one goal when planning is meeting the client's objectives. Planning and documenting are often overlooked, and they are crucial to a successful engagement. The exact prompt for this task could not be verified from the sources available for this writeup, so it is not reproduced or guessed here.

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 2 | Read the example client objectives and answer the questions below. | No answer needed — checkbox |
| 2 | Below is an example of the client objectives of a mature organization with a strong security posture. (Example 1 — Global Enterprises) | No answer needed — checkbox |
| 2 | What CIDR range is permitted to be attacked? | `10.0.4.0/22` |
| 2 | Is the use of white cards permitted? (Y/N) | `Y` |
| 2 | Are you permitted to access "*.bethechange.xyz?" (Y/N) | `N` |
| 3 | Once downloaded, read the sample document and answer the questions below. | No answer needed — checkbox |
| 3 | How many explicit restriction are specified? | `3` |
| 3 | What is the first access type mentioned in the document? | `Phishing` |
| 3 | Is the red team permitted to attack 192.168.1.0/24? (Y/N) | `N` |
| 4 | Read the above and move on to engagement documentation. | No answer needed — checkbox |
| 5 | Read the above and move on to upcoming engagement specific tasks. | No answer needed — checkbox |
| 6 | Read the example CONOPS and answer the questions below. | No answer needed — checkbox |
| 6 | Below is an example of the CONOPS for a mature organization with a strong security posture. (Example 1 — Holo Enterprises) | No answer needed — checkbox |
| 6 | How long will the engagement last? | `1 Month` |
| 6 | How long is the red cell expected to maintain persistence? | `3 Weeks` |
| 6 | What is the primary tool used within the engagement? | `Cobalt Strike` |
| 7 | Navigate to the "View Site" button and read the provided resource plan. Once complete, answer the questions below. | No answer needed — checkbox |
| 7 | When will the engagement end? (MM/DD/YYYY) | `11/14/2021` |
| 7 | What is the budget the red team has for AWS cloud cost? | `$1000` |
| 7 | Are there any miscellaneous requirements for the engagement? (Y/N) | `N` |
| 8 | Navigate to the "View Site" button and read the provided operations plan. Once complete, answer the questions below. | No answer needed — checkbox |
| 8 | What phishing method will be employed during the initial access phase? | `Spearphishing` |
| 8 | What site will be utilized for communication between the client and red cell? | `vectr.io` |
| 8 | If there is a system outage, the red cell will continue with the engagement. (T/F) | `F` |
| 9 | Navigate to the "View Site" button and read the provided mission plan. Once complete, answer the questions below. | No answer needed — checkbox |
| 9 | When will the phishing campaign end? (mm/dd/yyyy) | `10/23/2021` |
| 9 | Are you permitted to attack 10.10.6.78? (Y/N) | `N` |
| 9 | When a stopping condition is encountered, you should continue working and determine the solution yourself without a team lead. (T/F) | `F` |
| 10 | Prompt unverified — not reproduced here rather than guessed. | Unknown |

Verification note: the 18 substantive answers above (Tasks 2, 3, 6, 7, 8, and 9) agree across two independent walkthroughs of the room. The checkbox/read-and-continue prompt wording is detailed in only one of those sources — the other lists some of the same prompts more briefly or omits the example-document prompts — so treat that wording as single-source. Task 1 (Introduction) shows no scored question in either source, and the Task 10 (Conclusion) prompt is unknown: neither source lists a question for it, so none is invented here. Difficulty Easy and 90 minutes are from the room listing.

## Key takeaways

- **Objectives drive everything** — scope, RoE, and every later plan exist to serve the client's stated goals; without clear objectives the campaign is unstructured.
- **Scope is the client's call** — it defines permitted and prohibited targets and actions (ranges, domains, downtime, exfiltration), and reading it literally is what the scored questions test.
- **The RoE is the legal authorisation** — it converts objectives and scope into a binding agreement before any activity begins.
- **Plans narrow in audience and grow in detail** — CONOPS for the client, resource plan for logistics, operations plan for specifics and communications, mission plan for exact operator actions.
- **Stopping conditions are real** — a system outage or a stopping condition means halt and involve the team lead, not push on alone.
- **No template is universal** — each red team adapts these documents; the framework matters more than the exact format.

## Sources

- Official room: https://tryhackme.com/room/redteamengagements
