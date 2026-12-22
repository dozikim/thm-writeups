# Careers in Cyber

![123 Careers in Cyber](../assets/careersincyber.jpg)

- **Room:** https://tryhackme.com/room/careersincyber
- **Difficulty:** Info
- **Duration:** 30 min
- **Type:** Walkthrough — career exploration, no machine, browser only
- **Creator:** Not stated on the room page
- **Official description:** "Discover the perks and your place within Cyber Security."

## Learning objectives

- Understand why cyber security roles are in demand and open to people from any background.
- See how pay and entry routes compare with fields that need a mandatory degree or a licence earned over years.
- Recognise what is at stake when defences fail, and why prepared teams prevent serious incidents.
- Learn that the field spans more than 50 recognised roles, offensive and defensive, and that exceptional people in them are not only technical.
- Take the interactive careers quiz to find which role fits the way you think.

## Tools used

None — browser only. No VM, no AttackBox, and no flags in this room; each task is a short read followed by one question.

## Diagrams

### Five claims, then the quiz

```mermaid
flowchart LR
    A[Task 1<br/>The Open Door] --> B[Task 2<br/>What It Pays]
    B --> C[Task 3<br/>The Bigger Picture]
    C --> D[Task 4<br/>Find Your Place]
    D --> E[Task 5<br/>Your Starting Point]
    E --> F[Task 6<br/>Careers Quiz]
```

*Diagram: the room makes one claim per task — demand, pay, stakes, range of roles, growth — then matches you to a role with the quiz. Diagram created for this writeup.*

### Ways of thinking, kinds of role

```mermaid
flowchart TD
    A[More than 50 recognised roles] --> B[Think like an attacker<br/>penetration tester]
    A --> C[Work like a detective<br/>incident responder]
    A --> D[Cat and mouse in real time<br/>SOC analyst]
    A --> E[Bigger picture<br/>threat intelligence researcher]
    A --> F[Build the defences<br/>security engineer]
```

*Diagram: Task 4 frames role choice as a fit with how your mind works, not just a list of job titles. Diagram created for this writeup.*

## Methodology

This room is a guided tour of cyber security as a career: five short tasks plus an interactive quiz. Tasks 1–5 each make one claim about the field and ask "Which of these is true?" — the correct choice is the statement that matches the task's own text. The multiple-choice options only render when logged in, so the answers below record the true statement each question tests rather than a guessed option label.

### 1. The Open Door — "The jobs are already there. Are you?"

Millions of cyber security jobs are sitting empty: companies, hospitals, banks and governments have created the roles but cannot find people to fill them. The field is open to anyone — former police officers, healthcare workers, finance professionals, teachers, farmers and more — because it needs people who understand how the world works, not only how computers work. Your background is not a barrier to entry; it may be exactly what the industry is missing.

**Answer — which of these is true: millions of cyber security jobs are unfilled, and cyber security is open to people from any background.**

### 2. What It Pays — "Well paid. And faster to get there than you think."

Cyber security is one of the best-paid fields in technology and does not require a decade of education. Entry-level roles pay competitively and senior roles pay well; the right certifications and practice can take someone from no experience to a well-paying role in significantly less time than qualifying in law, medicine or finance. There is no mandatory degree and no licence that takes years to earn, so the barrier to entry is lower than most people assume.

**Answer — which of these is true: cyber security is among the best-paid fields in tech, entry-level roles pay competitively, and no mandatory degree or decade of education is required.**

### 3. The Bigger Picture — "Protecting the things that can't afford to fail."

When hackers strike and defences fail, the consequences can be critical: hospitals cancel appointments, banks freeze, power grids go down, factories stop production, and stolen personal information has an impact for years. These incidents are happening more often than ever. The people who stop them are not just lucky — they know what to look for and have prepared, and a team of experts with the right knowledge at the right moment prevents serious incidents.

**Answer — which of these is true: failed cyber defences have critical real-world consequences, attacks are happening more often than ever, and prepared expert teams are what prevent serious incidents.**

### 4. Find Your Place — "There's a role for you in Cyber security"

Cyber security is not one thing: it spans more than 50 recognised roles, from penetration testers and SOC analysts to threat intelligence researchers, incident responders and security engineers. Some people think like attackers, testing systems before the wrong people find the weaknesses; others work like detectives after an incident; some thrive on the real-time "cat and mouse" of staying ahead of threats; others research how threats evolve. The skills that make people exceptional are not just technical — problem solving, calm under pressure and curiosity matter, and often come from different careers entirely. What matters is finding the place that fits the way your mind works.

**Answer — which of these is true: cyber security spans more than 50 recognised roles, and succeeding in them takes more than technical skill alone.**

### 5. Your Starting Point — "Every new technology needs someone to protect it."

Cyber security is one of the fastest-growing career fields in the world, with no sign of slowing: AI, cloud computing, connected healthcare and digital banking keep creating more roles. The people filling them do not come from one background, one degree or one path — they start somewhere, often with a question they could not stop asking — and they do not stay in one role; they grow and expand their skills.

**Answer — which of these is true: cyber security is one of the fastest-growing fields, new technologies keep creating roles, and its people come from many backgrounds and paths.**

### 6. Launch Careers Quiz — "Discover what cyber security role suits you"

Complete the interactive careers quiz to see what role fits you, based on the roles, responsibilities and perks covered in the earlier tasks. The result depends on your own answers, so there is no fixed answer; tick the confirmation once you have identified your role.

**Answer: No answer needed — complete the quiz and tick "I've identified my dream Cyber security role!"; the result is personalised.**

## All Questions & Answers

| Task | Question | Answer |
|------|----------|--------|
| 1 The Open Door | Which of these is true? | Millions of cyber security jobs are sitting empty, and cyber security is open to anyone — former police officers, healthcare workers, finance professionals, teachers, farmers and more; your background is not a barrier to entry |
| 2 What It Pays | Which of these is true? | Cyber security is one of the best-paid fields in technology; entry-level roles pay competitively, senior roles pay well, and there is no mandatory degree or decade of education required |
| 3 The Bigger Picture | Which of these is true? | When cyber defences fail the consequences can be critical — hospitals cancel appointments, banks freeze, power grids go down, factories stop — and attacks are happening more often than ever |
| 4 Find Your Place | Which of these is true? | Cyber security spans more than 50 recognised roles, and the skills that make people exceptional in them are not just technical |
| 5 Your Starting Point | Which of these is true? | Cyber security is one of the fastest-growing career fields, with no sign of slowing; AI, cloud computing, connected healthcare and digital banking keep creating more roles, filled by people from many backgrounds |
| 6 Launch Careers Quiz | I've identified my dream Cyber security role! | No answer needed — complete the interactive quiz and tick the confirmation; the role result is personalised |

Note: Verification — slug `careersincyber`, Info difficulty and 30 min duration taken from the completed-room card; the official room page was fetched in full and confirms the current structure of 6 tasks with one question each, the task titles and text above, and the official description. The multiple-choice options for Tasks 1–5 only render when logged in and do not appear in the fetched page, so each answer is recorded as the true statement the task's own text teaches — verify the exact option wording in the lab. Public walkthroughs found still describe the pre-rewrite version of this room (9 tasks: Introduction, one task per role — Security Analyst, Security Engineer, Incident Responder, Digital Forensics Examiner, Malware Analyst, Penetration Tester, Red Teamer — then a Quiz), so none of them can confirm the current questions; they agree with the current room only on the general themes of demand, pay and role variety. Compared with the earlier writeup of this room, the current structure is unchanged (the same 6 tasks and questions); the differences are the Info difficulty and 30 min duration now shown, and the removal of the old per-role detail section, since the current room no longer has a task per role.

## Key takeaways

- **Demand is the opening:** millions of unfilled roles mean the field hires from outside traditional tech backgrounds — a non-technical past can be an asset, not a barrier.
- **Pay without the long qualification:** competitive entry-level pay and no mandatory degree make the route in shorter than law, medicine or finance; certifications plus practice carry the weight.
- **The stakes are real-world:** failed defences cancel hospital appointments and freeze banks, which is why prepared teams — not luck — are the point of the work.
- **Fit beats title-chasing:** with more than 50 roles, the useful question is how your mind works — attacker, detective, real-time defender or researcher — and the quiz exists to surface that fit.
- **Growth follows technology:** AI, cloud, connected healthcare and digital banking each create new roles, and people move between roles as their skills expand.

## Sources

- Official room: https://tryhackme.com/room/careersincyber
