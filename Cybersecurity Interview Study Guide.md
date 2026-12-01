# Cybersecurity Interview Study Guide

Nov 28, 2026 · @Tanvir

## SIM3: study this first

Your friend's message says: learn **SIM3 first**, explain it clearly in English, and keep the other topics to basic theory with no implementation.

**SIM3 is not SIEM.** SIM3 is a way to **measure how mature a security incident team is**. SIEM is software that collects logs and raises alerts.

### First, picture a real team

GreenMart is an **imaginary** online shop in Dhaka with 500 employees. It has websites, customer data, laptops and servers. Attacks happen, so someone must handle them. GreenMart creates a small security team. We will use it for the whole SIM3 explanation.

&#91;embedded content: GreenMart security team\]

| SIM3 word | At GreenMart | What it means |
| --- | --- | --- |
| **The team** (CSIRT) | Nadia, Rafi, Sumi and Tanim | The people whose job is to handle security incidents. This is the group SIM3 measures, not the whole company |
| **Team head** ("their head" = the team's head) | Nadia | The team's manager or leader. A person, who can approve the team's documents |
| **Higher governance level** | Mr. Karim, the technology director, and the board | Bosses **above** Nadia. They give the team its job, money and power, and check it |
| **Constituency** | GreenMart's employees and systems | Those the team protects and serves, like its customers |
| **Peer teams** | Security teams at other organizations | Friendly teams that share warnings and help |
| **Team wiki** | A private website only the team uses | **Not a person.** A shared notebook of web pages, like a private Wikipedia |

**What is on the wiki?** Pages such as "How to handle phishing", "Emergency phone numbers", "Incident categories" and "Training plan for new members". Any member can read and edit them. A new member learns how the team works from these pages. A wiki is only one option: a shared folder can do the same job.

### What does "mature" mean? Two versions of the same team

Rafi is the only one who knows how to handle a hacked account. At 2 a.m. Rafi is asleep and unreachable.

| Moment | Immature GreenMart team | Mature GreenMart team |
| --- | --- | --- |
| Who responds? | Nobody is sure | An emergency number reaches the person on duty |
| What steps? | Only Rafi knows | Sumi opens the written procedure |
| Is she allowed to lock the account? | Argument and delay | Authority was agreed with management in advance |
| Afterwards | Everyone forgets | Lessons are recorded and the procedure improves |

Both teams may have clever people and good software. The mature one **does not depend on luck or one person's memory**. SIM3 measures exactly this.

### Words to know before SIM3

| Word | Plain meaning |
| --- | --- |
| Security incident | A real security problem, such as a hacked account or malware infection |
| Incident management | Preventing, detecting and resolving incidents, then learning from them |
| CSIRT / CERT | The team that manages security incidents (Computer Security Incident Response Team) |
| SOC | The team that monitors systems and alerts |
| Constituency | The people or organizations the team serves, like its "clients" |
| Governance level | Management above the team head, such as directors or the board |
| Maturity | How well something is organized, written down, approved and checked |
| Parameter | One item that is measured |
| Baseline | A set of target levels to reach |
| Audit | A formal check based on evidence |

### What is SIM3?

**SIM3** stands for **Security Incident Management Maturity Model**. The Open CSIRT Foundation maintains it. The current reference listed on its [model page](https://opencsirt.org/csirt-maturity/sim3-and-references/) is **SIM3 v2 interim** (January 2023). A full version 2 was announced for 2026, so check that page before the interview.

**Intuition:** think of a student's report card. There is a separate mark for each subject, so you can see what is strong and what is weak. SIM3 marks a security team on 45 subjects.

It has three building blocks: **parameters** (what is measured), **quadrants** (four groups of parameters) and **levels** (the score) ([full standard](https://opencsirt.org/wp-content/uploads/2023/11/SIM3_v2_interim_standard.pdf)).

&#91;embedded content: SIM3 structure\]

The older version, v1, had 44 parameters. v2 interim added **O-6, Public Media Policy**, making 45. SIM3 was written for CSIRTs and is also applied to similar teams such as SOCs.

### Why do teams use it?

- To know their strengths and weaknesses
- To plan improvements step by step
- To show management what support is needed
- To meet membership or certification requirements
- To compare with an agreed target

### The five levels

&#91;embedded content: SIM3 maturity levels\]

Example with **O-8 Incident Classification** (how incidents are grouped, such as phishing or DDoS):

| Level | Official idea | In the example |
| --- | --- | --- |
| 0 | Not available, undefined, unaware | Nobody has thought about categories |
| 1 | Implicit: known but not written | Everyone has categories in their head |
| 2 | Explicit, internal: written, not formalised | The list is on the team wiki |
| 3 | Formalised by the team head or above | The team head approved the list |
| 4 | Audited by a level above the team head | Level 3, plus management checks it regularly and gives feedback |

**Memory line: Nothing → Head → Paper → Approved → Audited.**

Level 4 needs three things: a check on the authority of higher governance, done regularly (best practice is at least every two years, usually yearly), with feedback to the team. A team checking itself is not enough.

## Understand the 45 parameters through GreenMart

### What you are actually learning

A **parameter** is one thing an inspector checks in the team. The 45 parameters together are a **health checklist** for a security team. You are learning to look at any team and ask: *what must exist so that it works reliably, and how solid is each thing?*

You do **not** need to memorize question sentences. Learn it in this order:

1. **Must know:** the purpose, the four groups and the five levels.
2. **Know with an example:** O-1, O-2, O-5, O-8, H-2, H-3, T-4, T-9, P-5, P-6, P-8, P-11. This short list is my suggestion for practice.
3. **Recognize:** the others, by understanding the story below. The full list at the end of this part is only for looking up.

### Chapter 1: giving the team its identity (Organisation)

On day one, Nadia faces natural questions.

**Why do we exist?** The board signs a statement: this team is responsible for handling security incidents. That is the **mandate (O-1)**. Without it, another department can say "Who asked you?"

**Whom do we protect?** GreenMart's staff and systems, not the whole country. That is the **constituency (O-2)**.

**What may we do, and what must we do?** The team may disconnect an infected laptop without asking its owner: **authority (O-3)**. It is expected to investigate every reported incident: **responsibility (O-4)**. If it must stop attacks but may not disconnect anything, it cannot do its job.

**What help do we offer, and how fast?** A page says: we handle incidents and analyze suspicious email; contact security@; office hours are listed. That is the **service description (O-5)**. "We reply to urgent reports within one hour" belongs to the **service level (O-7)**. The one hour is GreenMart's own choice.

**How do we name problems?** "Phishing, low" or "ransomware, critical". This **incident classification (O-8)** lets everyone treat the same problem the same way.

**Which security rules apply to us?** The team's own computers and data follow a **security policy (O-11)**, including how to keep working during a disruption.

**Where is all this written together?** One charter document describing the mission and O-1 to O-9 is the **organisational framework (O-10)**.

### Chapter 2: the people (Human)

- Rafi can read private employee data while investigating. Rules on honest and confidential behavior are the **code of conduct (H-1)**.
- Sumi falls ill and Tanim is on leave. Enough members and cover is **staff resilience (H-2)**. The written minimum is three members, part-time or full-time.
- Nadia writes what an incident handler must know: networking, log reading, calm communication. This is the **skillset description (H-3)**.
- Compare that with what Rafi knows today, and plan how he grows: **staff development (H-4)**.
- Part of the plan is a log analysis course, **technical training (H-5)**, and practice explaining incidents clearly, **soft skills training (H-6)**.
- Sumi attends a meeting of security teams and builds contacts: **external networking (H-7)**.

The chain is easy: **needed skills (H-3) → growth plan (H-4) → training (H-5, H-6)**.

### Chapter 3: the equipment (Tools)

**Know the ground.** A warning says a certain web server version is vulnerable. Does GreenMart use it? A list of systems and their settings answers this: **IT assets and configurations (T-1)**. The team learns of such warnings from a chosen **information sources list (T-2)**.

**Work together.** Team email and chat that all members can access are **consolidated messaging (T-3)**. Each incident gets a ticket showing who is doing what: **incident tracking system (T-4)**.

**Stay reachable.** If the office phone fails, mobiles take over: **resilient voice calls (T-5)**. A mail or chat failure must not cut the team off: **resilient messaging (T-6)**. A backup internet line covers an outage: **resilient internet (T-7)**.

**Fight incidents.** A spam filter stops bad mail before damage: **prevention tools (T-8)**. Suricata or a SIEM notices something suspicious: **detection tools (T-9)**. Tools that examine an infected laptop help fix the problem: **resolution tools (T-10)**.

### Chapter 4: an incident happens (Processes)

A **process** is an agreed set of steps: who does what, in which order. One Monday, Mita in accounts enters her password on a fake page, then reports it.

&#91;embedded content: one incident, many parameters\]

1. Mita's mail reaches security@, an address the team watches (**P-10**).
2. Rafi confirms it is real, judges urgency and assigns it. These detection and triage steps are **P-5**.
3. He labels it phishing, high (**O-8**), and the promised response time applies (**O-7**).
4. The general steps of analyze, contain, close and learn are the **resolution process (P-6)**. Extra phishing steps, such as searching for other recipients, are a **specific incident process (P-7)**.
5. If customer data is at risk, Nadia alerts top management (**P-1**), reaches the legal office (**P-3**) and, if journalists may ask, the press office (**P-2**). The rules for dealing with news and social media are the **public media policy (O-6)**.
6. Suppose it had happened at 2 a.m.: the way to reach the team urgently is **P-9**.
7. Mita's information is confidential. Rules for storing and sharing it are **secure information handling (P-11)**.
8. Afterwards the team strengthens the mail filter and warns staff: **incident prevention process (P-4)**.

**Tool or process?** The spam filter is the tool (T-8). Deciding who updates it, when and how is the process (P-4).

### Chapter 5: ordinary weeks and relationships

| What GreenMart does | Parameter |
| --- | --- |
| Adds a reliable news source, drops a poor one | Information sources process (P-12) |
| Meets every Sunday and records action points | Meeting process (P-16) |
| Gives staff awareness sessions and listens to complaints | Outreach (P-13) |
| Sends Mr. Karim a monthly report | Governance reporting (P-14) |
| Sends employees a summary of threats seen | Constituency reporting (P-15) |
| Shares a warning with a friendly security team | Peer collaboration (P-17) |
| Belongs to a recognized community of response teams | Participation in CSIRT systems (O-9) |
| Someone above Nadia checks the team and returns findings | Audit and feedback (P-8) |

For P-10, the team also looks after its web presence and has a social media policy.

### How to give a level: four questions

Pick **one** parameter and look for evidence. Ask these questions in order.

&#91;embedded content: how to find the level\]

The score is **not** "how clever is the team" or "how expensive is the tool". It shows how established that one item is.

### Practice: you are the inspector

Guess each level, then check the answers below.

| Case | What you find at GreenMart |
| --- | --- |
| A | Everyone knows Sumi covers when Rafi is away, but nothing is written (H-2) |
| B | Expensive tracking software has a category menu that Nadia never approved (O-8) |
| C | The phishing steps are on the wiki and Nadia has signed off on them (P-7) |
| D | Nobody has ever discussed dealing with the press (O-6) |
| E | Nadia approved the charter; Mr. Karim's office reviews it yearly and sends findings back (O-10) |
| F | The team reviews its own approved procedure monthly; nobody above checks it (P-6) |

**Answers:** A = 1, known but unwritten. B = 2, written in the tool but not approved. C = 3. D = 0. E = 4. F = 3, because a self-check is not enough for 4.

Case A also shows that level and minimum requirement are different questions: you would still check that the team has at least three members.

### If the interviewer says "Explain with an example"

> "Suppose a team handles phishing. If members know the steps but have not written them, it is level 1. If the steps are on an internal wiki, it is level 2. When the team head approves them, it is level 3. When higher management checks them regularly and gives feedback, it is level 4. SIM3 repeats this kind of check for each parameter, across organisation, people, tools and processes."

---

### Pairs that are easy to confuse

- **O-3 vs O-4:** allowed to do vs expected to do. A large gap is a problem: duties without power.
- **T-8, T-9, T-10 vs P-4, P-5, P-6:** the tools vs the steps, for prevention, detection and resolution.
- **P-6 vs P-7:** the general procedure vs procedures for particular incident types.
- **P-14 vs P-15:** reporting upward to management vs outward to the constituency.
- **P-8 vs P-13:** feedback from management downward vs feedback from the constituency.

### Eight parameters with a written minimum requirement

| ID | Minimum, simplified |
| --- | --- |
| O-5 | Public English description with contacts, service hours, services and information-handling policy |
| O-7 | Response speed is defined; peer teams get a human reply within two working days |
| O-10 | Describes the mission and O-1 to O-9 |
| H-2 | At least three members, part-time or full-time |
| T-5 | A fallback if voice calls fail |
| P-10 | cert@ and security@ mail is tracked, a web presence exists, a social media policy is defined |
| P-11 | Supports TLP (labels that limit how information is shared) |
| P-17 | Defines peers and has two-way trusted communication with them |

Some parameters can be marked not applicable in particular cases: T-8 and P-4 for a team that only coordinates, P-15 for a team that chooses to report only internally, and O-6 when assessing against v1.

### How a team uses SIM3

&#91;embedded content: improvement cycle\]

&#91;embedded content: example gap analysis\]

Here three parameters are below target. The team might first agree an audit process, plan technical training and get the tracking procedure approved. These numbers are invented for practice.

**Results** are usually shown as a level for each parameter and a **radar chart** (a spider-web shaped graph). Do not reduce the whole team to one average number, because it hides weak areas.

**Online tool:** [sim3-check.opencsirt.org](https://sim3-check.opencsirt.org/) is the Open CSIRT Foundation's self-assessment tool. Open it, go through a few parameters, read the manual (Show Manual) and look at the baselines. You do not need to implement anything.

### Baselines

A baseline says which level to aim for ([official list](https://opencsirt.org/sim3-baselines/)).

| Baseline | For |
| --- | --- |
| TI Certification (2010) | Accredited TF-CSIRT members (a European CSIRT community) who choose certification |
| ENISA Basic, Intermediate, Advanced (2019) | National and sector teams in the EU |
| CSIRTAmericas (2024) | Teams joining the Americas government network |

FIRST, a worldwide forum of response teams, also uses SIM3 for new membership applications. ENISA is the EU cybersecurity agency.

**Assessment vs audit:** an assessment aims at improvement and a team can do it itself. A formal SIM3 audit is evidence-based and done by a certified SIM3 auditor.

### How your other topics connect

These are examples, not requirements of the standard. SIM3 does not demand any particular product.

| Topic | Where it can fit |
| --- | --- |
| Suricata, SIEM, Wazuh | T-9 detection tools, supporting P-5 |
| Suricata as IPS | T-8 prevention tools |
| OpenCTI, threat intelligence | T-2 sources and the related process P-12 |
| Tracecat case management | T-4 incident tracking, T-10 resolution tools |
| IOC and IOA | Used while detecting incidents (P-5) |

### Say it in English

**30 seconds:**

> "SIM3 is the Security Incident Management Maturity Model. It measures how mature a security incident team is. It has four areas: Organisation, Human, Tools and Processes. The current interim version has 45 parameters, and each one is scored from 0 to 4."

**About 2 minutes:** say the 30-second answer, then continue:

> "Organisation covers things like mandate, constituency and services. Human covers staffing, skills and training. Tools covers items such as incident tracking and detection tools. Processes covers escalation, detection, resolution and audit."
>
> "Level 0 means not available. Level 1 means known but not written. Level 2 means written. Level 3 means approved by the team head or above. Level 4 means it is also audited regularly by higher management, with feedback."
>
> "A team assesses each parameter, compares the result with a baseline, finds the gaps and improves them. For example, if the incident categories are on a wiki but not approved, that is level 2. Approval would make it level 3."

Speak slowly, use short sentences and pause between the four areas. If you miss a word, ask: "Could you please repeat the question?" If you do not know, say: "I am not sure about that detail, but my understanding is..."

### Interview questions on SIM3

**Why is it called a maturity model?** It shows how developed each capability is, in steps, so a team can improve.

**Who maintains it?** The Open CSIRT Foundation.

**What are the four quadrants?** Organisation (11), Human (7), Tools (10) and Processes (17).

**Difference between level 2 and level 3?** Both are written. Level 3 is formally approved by the team head or above.

**How do you reach level 4?** Be at level 3, then have higher governance check it regularly and give feedback.

**Does buying a good tool raise maturity?** Not by itself. The score depends on whether the parameter is defined, documented, approved and audited.

**What is a baseline?** A set of target levels for a particular purpose.

**Is there one overall score?** No. The useful result is the profile across parameters.

**Where would you start with a new team?** Self-assess, choose a baseline, find the gaps, cover the minimum requirements, then document and get approval.

**How is SIM3 different from SIEM?** SIM3 evaluates a team. SIEM is a technology the team may use.

### Check yourself

- [ ] Give the full form and purpose of SIM3
- [ ] Name the four quadrants with their counts
- [ ] Explain levels 0 to 4 with one example
- [ ] Give at least three parameters from each quadrant
- [ ] Explain assess → baseline → gap → improve
- [ ] Deliver the 2-minute explanation in English without reading

### Reference: all 45 parameters (look up, do not memorize)

The meanings are simplified.

**O: Organisation (11). Who are we and what are we allowed to do?**

| ID | Name | Question it asks |
| --- | --- | --- |
| O-1 | Mandate | Has higher management given the team its job? |
| O-2 | Constituency | Whom do we serve? |
| O-3 | Authority | What are we allowed to do? |
| O-4 | Responsibility | What are we expected to do? |
| O-5 | Service Description | Which services do we offer, and how to reach us? |
| O-6 | Public Media Policy | How do we deal with press and social media? |
| O-7 | Service Level Description | How fast and how well will we respond? |
| O-8 | Incident Classification | How do we categorize incidents? |
| O-9 | Participation in CSIRT Systems | Do we cooperate with the wider CSIRT community? |
| O-10 | Organisational Framework | Is there a charter tying O-1 to O-9 together? |
| O-11 | Security Policy | Which security rules do we work under? |

**H: Human (7). Are our people ready?**

| ID | Name | Question it asks |
| --- | --- | --- |
| H-1 | Code of Conduct / Practice / Ethics | How must members behave? |
| H-2 | Staff Resilience | Can we cope when someone is sick, away or leaves? |
| H-3 | Skillset Description | Which skills does each position need? |
| H-4 | Staff Development | How do members grow? |
| H-5 | Technical Training | How do they learn technical skills? |
| H-6 | Soft Skills Training | How do they learn communication and presentation? |
| H-7 | External Networking | Do they meet other teams? |

**T: Tools (10). Do we have what we need?**

| ID | Name | Question it asks |
| --- | --- | --- |
| T-1 | IT Assets and Configurations | Do we know what systems our constituency uses? |
| T-2 | Information Sources List | Where do threat and vulnerability news come from? |
| T-3 | Consolidated Messaging System(s) | Can all members access team messages? |
| T-4 | Incident Tracking System | Where are incidents recorded and followed? |
| T-5 | Resilient Voice Calls | Can we still call if one system fails? |
| T-6 | Resilient Messaging | Do messages stay available enough? |
| T-7 | Resilient Internet Access | Does internet access stay available enough? |
| T-8 | Incident Prevention Toolset | Which tools prevent incidents? |
| T-9 | Incident Detection Toolset | Which tools detect incidents? |
| T-10 | Incident Resolution Toolset | Which tools help resolve them? |

**P: Processes (17). Do we follow defined steps?**

| ID | Name | Question it asks |
| --- | --- | --- |
| P-1 | Escalation to Governance Level | How do we alert top management? |
| P-2 | Escalation to Press Function | How do we reach the press office? |
| P-3 | Escalation to Legal Function | How do we reach legal experts? |
| P-4 | Incident Prevention Process | How do we prevent incidents? |
| P-5 | Incident Detection Process | How do we detect and triage them? |
| P-6 | Incident Resolution Process | How do we resolve them? |
| P-7 | Specific Incident Processes | What differs for phishing, DDoS and others? |
| P-8 | Audit and Feedback Process | How is the team checked, and how does it learn? |
| P-9 | Emergency Reachability Process | How can we be reached in an emergency? |
| P-10 | Best Practice Internet Presence | Are our security mailboxes, web and social media managed? |
| P-11 | Secure Information Handling | How do we protect confidential information? |
| P-12 | Information Sources Process | How do we add, check and remove sources? |
| P-13 | Outreach Process | How do we raise awareness and hear feedback? |
| P-14 | Governance Reporting Process | What do we report to management? |
| P-15 | Constituency Reporting Process | What do we report to those we serve? |
| P-16 | Meeting Process | How are team meetings run? |
| P-17 | Peer Collaboration Process | How do we work with other teams? |

## How to use this guide

In 2 to 3 days you can learn how these tools fit together and explain it clearly. That is a realistic goal for a fresher. You cannot become an experienced analyst in that time, so do not claim to be one.

One idea connects every topic: **collect data → detect something suspicious → add context → respond**. Wazuh and Suricata detect. OpenCTI adds context. Tracecat automates the response.

Your friend's topics are Wazuh, IOC vs IOA, OpenCTI, Tracecat and Suricata (NIDS). His note on OpenCTI and Tracecat was to learn what they do, without deploying them. The other sections are additions you are likely to need.

| When | Study | You are ready when you can |
| --- | --- | --- |
| Day 1 | Foundations, SOC and SIEM, Wazuh | Draw the Wazuh data flow from memory |
| Day 2 | IOC vs IOA, OpenCTI, Tracecat, Suricata, the end-to-end example | Explain each tool in 3 sentences |
| Day 3 | Attacks, incident response, interview questions | Answer every question aloud without reading |

If you only have 2 days, merge Day 3 into the evenings. After each section, close the page and explain it aloud in your own words.

Added sections: study the role guide and practical basics on Day 1, implementation on Day 2, and the practice exercises on Day 3.

**New to all of this?** Begin with "Start here" before Day 1 topics. If a word is unfamiliar, look it up in its word tables.

**Top priority:** "SIM3: study this first" above. Read the other topics, including SIEM, for basic theory only.

## Which role could this be?

Your friend's topics point most towards a **SOC analyst** or junior **security operations engineer** role. This is an inference from the tool list, so confirm it with him.

| Possible role | Daily work | Focus on |
| --- | --- | --- |
| SOC analyst (L1) | Triage alerts, escalate, write notes | Logs, SIEM, IOC/IOA, scenarios |
| Security or SIEM engineer | Install tools, connect log sources, write rules | Linux, implementation section, rules |
| SOAR / automation engineer | Build playbooks and integrations | APIs, JSON, webhooks, basic Python |
| Threat intelligence analyst | Research threats, manage OpenCTI data | CTI levels, STIX, MITRE ATT&CK |
| Network security | Firewalls, IDS/IPS, VPN | Networking, Suricata |
| Penetration tester | Authorized testing for weaknesses | Mostly outside this guide (web attacks, testing tools) |

Whatever the role, prepare this base: networking, Linux, reading logs, the CIA triad, common attacks and incident response.

Ask your friend:

- [ ] What is the exact job title and description?
- [ ] Is it monitoring alerts, or installing and maintaining tools?
- [ ] Is there a practical test or a live task?
- [ ] Which tools and operating systems does the team use?
- [ ] Is a fresher without security experience acceptable?

## Start here: the whole picture in plain words

Read this first, even if some of it feels easy. Every later section builds on it.

Imagine an office. Employees use **laptops**. Company websites and files sit on **servers**, which are computers that provide a service to others. All of them are connected by a **network** and reach the **internet** through it.

Criminals on the internet may try to get in. So the company needs to do four things: **record** what happens, **notice** what looks wrong, **understand** who or what it is, and **act**. Each tool you were given does one of these jobs.

| Job | Office comparison | Tool |
| --- | --- | --- |
| Record and notice on each computer | A guard inside each room | Wazuh |
| Notice on the network | A camera in the corridor | Suricata |
| Understand the threat | A file of known criminals | OpenCTI |
| Act using fixed steps | An emergency procedure that runs itself | Tracecat |

### Words to learn first

**Computers and networks**

| Word | Plain meaning |
| --- | --- |
| Endpoint | Any device at the end of a network: laptop, server, phone |
| Client / server | The one asking / the one answering |
| IP address | The network address of a device |
| Port | A numbered door on a device; each service listens on one |
| Protocol | Agreed rules for communicating, such as HTTP |
| Packet | A small piece of data travelling on the network |
| SSH / RDP | Ways to log in to another computer remotely (Linux usually SSH, Windows RDP) |
| Command line, PowerShell | Typing instructions to a computer; PowerShell is a Windows tool for this |
| Script | A file of instructions that runs automatically |
| Virtual machine | A computer simulated inside your computer |
| Open source | Software whose code is publicly available |

**Attacks**

| Word | Plain meaning |
| --- | --- |
| Malware | Any harmful software |
| Ransomware | Malware that locks files and demands money |
| Phishing | A fake message that tricks you |
| Brute force | Guessing passwords again and again |
| DDoS | Flooding a service from many machines so real users cannot use it |
| Command-and-control (C2) | The attacker's server that gives orders to infected machines |
| Persistence | The attacker's way of keeping access, such as a new account |

**Data and tools**

| Word | Plain meaning |
| --- | --- |
| Log | A written record of something that happened |
| Rule | A condition: if this is seen, do that |
| Alert | A warning produced when a rule matches |
| Agent | A small program installed on a device to report from it |
| API | A defined way for one program to ask another for data or actions |
| Webhook | A web address that receives a message when something happens elsewhere |
| JSON | A text format of names and values that programs read easily |
| Syslog | A common standard for sending logs over a network |
| TLS | Encryption that protects data while it travels; used by HTTPS |
| Filebeat | A small program that forwards log files to another system |
| Hash | A fixed-length fingerprint of a file |
| MFA / OTP | Login with a second proof / a one-time password |
| WAF | A firewall that protects web applications |

### The map to keep in your head

A **switch** connects devices inside the office. A **firewall** guards the entrance. This is a simplified example layout.

&#91;embedded content: office network map\]

## Foundations: security basics and networking

**In plain words:** before protecting something, you need to know what "safe" means and how computers talk to each other. This section covers both.

Cybersecurity protects systems, networks and data from unauthorized access, change or disruption. Your networking course is your strongest starting point.

### The CIA triad

- **Confidentiality:** only authorized people can read the data. Protected by encryption and access control. Broken by a data leak.
- **Integrity:** data is not changed without permission. Protected by hashing and digital signatures. Broken by someone altering a bank record.
- **Availability:** the service works when needed. Protected by backups and redundancy. Broken by a DDoS attack or ransomware.

### Words that are often confused

- **Asset:** something worth protecting, such as a database server.
- **Vulnerability:** a weakness, such as unpatched software.
- **Threat:** someone or something that could exploit it.
- **Exploit:** the method or code that uses the weakness.
- **Risk:** the chance of that happening combined with the damage it would cause.
- **CVE:** a public ID for a known vulnerability. **CVSS** scores its severity from 0 to 10.

**Authentication** checks who you are (password, OTP). **Authorization** decides what you may do. **MFA** requires two or more different kinds of proof. **Least privilege** gives each user only the access the job needs. **Defense in depth** uses several layers, so one failure does not expose everything.

**Encryption** is reversible with a key. Symmetric encryption (AES) uses one shared key and is fast. Asymmetric encryption (RSA) uses a public and private key pair. **Hashing** (SHA-256) is one-way and is used to check integrity. **Encoding** (Base64) is only a format change and gives no security.

### Networking you must know

- **OSI layers:** 1 Physical, 2 Data Link (MAC, switch), 3 Network (IP, router), 4 Transport (TCP, UDP), 5 Session, 6 Presentation, 7 Application (HTTP, DNS).
- **TCP vs UDP:** TCP sets up a connection and delivers reliably. UDP sends without guarantees and is faster.
- **TCP three-way handshake:** SYN → SYN-ACK → ACK. Many unanswered SYNs suggest a SYN flood or a scan.
- **DNS** turns names into IP addresses. **DHCP** assigns IP addresses. **ARP** maps an IP to a MAC address on the local network. **NAT** lets private addresses share a public one.
- **Private ranges:** 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16.
- **Firewall:** allows or blocks traffic by rules. **VPN:** an encrypted tunnel over an untrusted network. **DMZ:** a separate zone for public-facing servers.

Before a browser and a web server exchange data over TCP, they agree to connect in three messages:

&#91;embedded content: TCP handshake\]

| Port | Service | Why defenders care |
| --- | --- | --- |
| 21 | FTP | Sends passwords unencrypted |
| 22 | SSH | Common brute-force target |
| 23 | Telnet | Unencrypted remote login |
| 25 | SMTP | Email, abused for spam |
| 53 | DNS | Can hide data tunneling |
| 80 / 443 | HTTP / HTTPS | Web attacks; malware also talks over them |
| 445 | SMB | Used to spread between Windows machines |
| 3389 | RDP | Exposed RDP is a common ransomware entry point |

## SOC, logs, SIEM and the alert workflow

**In plain words:** computers write diaries (logs). Nobody can read millions of lines by hand, so one system gathers them and points out the worrying ones. People then check those warnings.

A **SOC** (Security Operations Center) is the team that watches an organization's systems, investigates alerts and responds to incidents.

- **L1 analyst:** reviews new alerts, filters out false ones, escalates real ones. Entry-level roles usually start here.
- **L2 analyst:** investigates deeper and contains incidents.
- **L3 / threat hunter:** searches for hidden attackers and improves detection.

### Logs

A **log** is a record of something that happened: who, what, when and from where. Logs come from servers, laptops, firewalls, applications and cloud services.

- Linux logins: `/var/log/auth.log` (Ubuntu, Debian) or `/var/log/secure` (Red Hat family).
- Windows Security event IDs: **4624** successful logon, **4625** failed logon, **4688** new process, **4720** user account created, **1102** audit log cleared.

### SIEM

**SIEM** (Security Information and Event Management) collects logs from many sources in one place and turns them into alerts. It does five jobs:

1. **Collect** logs.
2. **Parse and normalize** them into common fields such as user and source IP.
3. **Correlate** them against rules.
4. **Alert** when a rule matches.
5. **Store and search** them for investigation and compliance.

Correlation is the key idea. One failed login is normal. Fifty failures from one IP followed by a success looks like a successful brute-force attack.

An **event** is any recorded activity. An **alert** is an event or pattern a rule flagged. An **incident** is a confirmed problem that harms or threatens security.

&#91;embedded content: events to incidents\]

### Judging alerts

| Result | Meaning | Example |
| --- | --- | --- |
| True positive | Alert raised, attack real | Real brute force detected |
| False positive | Alert raised, activity harmless | Admin's own script triggers it |
| True negative | No alert, nothing wrong | Normal day |
| False negative | No alert, attack real (most dangerous) | Malware goes unnoticed |

**Triage** means deciding quickly what an alert is and how urgent it is. Ask:

1. What rule fired, and what does it detect?
2. Which user, machine and IP are involved? How important is that machine?
3. Is this normal for them?
4. Did the attack succeed, or was it only attempted?
5. Is the IP, domain or file hash known to be malicious?
6. Close it with a reason, or escalate it with evidence.

**EDR** watches and responds on endpoints. **XDR** joins detection across endpoints, network, email and cloud. **SOAR** automates the response.

## SIEM explained clearly

SIEM is a different thing from SIM3. It stands for **Security Information and Event Management**. Read this section in order.

### Step 0: four things to know first

**1. A log is a diary line.** Take this one:

```text
Dec 01 14:05:22 web01 sshd[811]: Failed password for admin from 203.0.113.50 port 50122 ssh2
```

| Piece | Question it answers |
| --- | --- |
| `Dec 01 14:05:22` | When? |
| `web01` | On which computer? |
| `sshd` | Which program wrote it? (the SSH login service) |
| `Failed password` | What happened? |
| `admin` | Which account? |
| `203.0.113.50` | From which address? |

**2. Every device writes its own logs**, in its own format.

**3. Time matters.** Computers should have synchronized clocks (using **NTP**), or events cannot be put in the right order.

**4. A rule is an "if this, then that" statement.** If a condition is seen, raise a warning.

### The problem SIEM solves

A company may have hundreds of devices. An attack leaves small traces on several of them, and an attacker may delete the logs on a machine they control. Copying logs to one central system lets you see the whole story.

&#91;embedded content: why a SIEM is needed\]

**Intuition:** a SIEM is a security control room. Cameras everywhere send their feed to one room, something points at the suspicious moment, and recordings are kept for later.

**Definition to remember:** a SIEM collects logs from many sources, normalizes them, correlates them with rules, raises alerts, and stores them for investigation and reporting.

### Architecture: how a log becomes an alert

&#91;embedded content: SIEM architecture\]

| Stage | What happens | With our log line |
| --- | --- | --- |
| Sources | Something creates a log | web01 records a failed password |
| Collection | An agent reads it, or the device sends syslog | The agent on web01 forwards it |
| Parsing | The text is cut into fields | user = admin, source IP = 203.0.113.50 |
| Normalization | Different formats get the same field names | A "failed login" looks alike for all systems |
| Enrichment (optional) | Context is added | Is the IP on a threat list? Is web01 critical? |
| Correlation | Rules examine one or many events | Many failures from the same IP |
| Alert | A warning with a severity | "Possible brute force" |
| Storage and dashboard | Data is indexed and shown | The analyst searches everything this IP did |

### Normalization with an example

Two systems describe the same kind of event differently. These are shortened examples.

| Raw message | event | user | source\_ip |
| --- | --- | --- | --- |
| Linux: `Failed password for admin from 203.0.113.50` | login\_failed | admin | 203.0.113.50 |
| Windows: `Event 4625, Account: admin, Source: 203.0.113.50` | login\_failed | admin | 203.0.113.50 |

Now one rule works for both. The field names here are illustrative; each product has its own.

### Correlation: the heart of SIEM

**Correlation** means connecting events to find a meaning that one event alone does not show.

&#91;embedded content: time-window correlation\]

In plain logic:

```text
IF   8 failed logins
AND  from the same source IP
AND  within 120 seconds
THEN raise a high-severity alert "possible brute force"
```

This mirrors the idea behind Wazuh's SSH brute-force rule. A slow attacker can stay under one rule's limit, so teams also use longer windows and other rules.

| Kind of rule | Example |
| --- | --- |
| Single event | The audit log was cleared |
| Threshold | Many failed logins in a short time |
| Sequence | Failures, then a success, then a new account |
| Across sources | Suricata sees a scan, then the same IP logs in to a server |

### What companies use it for

- Detecting attacks
- Investigating what happened and when
- Keeping logs and producing reports for compliance
- Watching activity on dashboards

### What a SIEM cannot do

- It cannot see what is never sent to it.
- Weak rules miss attacks; noisy rules bury analysts in false positives.
- It needs storage, tuning and people.
- Its main job is detection and investigation. Some products can also respond automatically.

### SIEM and its neighbors

| Tool | Main job |
| --- | --- |
| Log management | Collect, store and search logs |
| SIEM | Add security rules, correlation, alerts and investigation |
| EDR | Detect and respond on endpoints |
| NIDS | Detect attacks in network traffic; can feed the SIEM |
| SOAR | Run response steps after an alert |

Product features overlap. Well-known SIEM products include Splunk, Microsoft Sentinel, IBM QRadar, Elastic Security and Wazuh.

### Wazuh as a SIEM

| SIEM job | Wazuh part |
| --- | --- |
| Collection | Agent, or syslog |
| Parsing | Decoders on the server |
| Correlation and alerting | Rules on the server |
| Storage and search | Indexer |
| Dashboard | Dashboard |

### Explain it in the interview (about 60 seconds)

Say it in your own words, drawing the flow if there is a board:

> "A SIEM brings logs from servers, endpoints and network devices into one place. It parses them into common fields, then rules correlate events. For example, many failed logins from one IP in a short time raise a brute-force alert. An analyst checks whether it is real and escalates if needed. The logs are stored for investigation and compliance. Wazuh does this with agents, a server, an indexer and a dashboard. I have studied it but not yet deployed it."

### Likely follow-up questions

**Why not read logs on each server?** There are too many, patterns span several machines, and local logs can be altered or deleted.

**Parsing vs normalization?** Parsing extracts fields. Normalization gives them consistent names and formats.

**What is a correlation rule?** A condition that links one or more events and raises an alert when met.

**How do you handle too many alerts?** Find the noisiest rules, verify the activity, tune narrowly, and prioritize by severity and asset importance.

**Which logs would you collect first?** Those from critical assets: authentication, firewall, important servers and endpoints.

**An expected log is missing. What do you check?** The source is writing it, the agent or syslog is working, the network path and ports are open, then parsing and rules.

### Check yourself

- [ ] Draw the flow from log source to analyst without looking
- [ ] Explain correlation using the failed-login example
- [ ] Say how Wazuh covers each SIEM job
- [ ] Give the 60-second explanation aloud three times

## Wazuh

**In plain words:** you install a small reporter (the agent) on each computer. It sends the computer's diary to a central brain (the server), which judges it. The results are saved (indexer) and shown on a screen (dashboard).

Wazuh is an open-source security platform that provides SIEM and XDR capabilities. It has an **agent** plus **three central components**: server, indexer and dashboard ([architecture documentation](https://documentation.wazuh.com/current/getting-started/architecture.html)).

Your friend's note counted "Agent" among three components. The precise answer is: one agent and three central components. The server is also called the **Wazuh manager**.

| Part | Where it runs | What it does | Analogy |
| --- | --- | --- | --- |
| Agent | On each monitored endpoint | Collects logs and security data, sends them to the server | CCTV camera |
| Server (manager) | Central machine | Decodes events, matches rules, creates alerts, manages agents | Guard who judges the footage |
| Indexer | Central machine or cluster | Stores and indexes data so it can be searched | Searchable archive |
| Dashboard | Web interface | Shows alerts and charts, manages the setup | Monitoring screen |

### Data flow, step by step

1. Something happens on an endpoint, for example a failed SSH login.
2. The agent reads the log and sends it to the server, encrypted, on TCP **1514** by default.
3. A **decoder** on the server extracts fields such as user and source IP.
4. **Rules** check those fields. A match creates an alert with a rule ID and a severity level.
5. **Filebeat** ships the data from the server to the indexer over TLS.
6. The dashboard queries the indexer, and the analyst sees the alert.

The same journey as a picture:

&#91;embedded content: Wazuh data flow\]

Default ports: 1514 agent data, 1515 agent enrollment, 55000 server API, 9200 indexer, 443 dashboard. These apply to the current 4.x documentation. Newer major versions may differ.

Devices that cannot run an agent, such as routers and firewalls, can send logs by **syslog**.

### Main capabilities

- **Log analysis:** detects suspicious activity from logs.
- **File integrity monitoring (FIM):** alerts when important files are created, changed or deleted.
- **Security configuration assessment:** finds weak settings.
- **Vulnerability detection:** finds installed software with known CVEs.
- **Malware detection:** finds signs of malware and rootkits.
- **Active response:** runs an action automatically, such as blocking an attacking IP.

### Decoders and custom rules

A decoder answers "what are the fields in this log?" A rule answers "is this suspicious, and how serious?" Custom rules usually go in `local_rules.xml`, and you can test them with `wazuh-logtest`.

```xml
<rule id="100001" level="10">
  <if_sid>5716</if_sid>
  <srcip>203.0.113.50</srcip>
  <description>SSH failed login from a watched IP</description>
</rule>
```

Read it as: if the SSH authentication failure rule (5716) matched **and** the source is this IP, raise a level 10 alert.

## IOC vs IOA

**In plain words:** one kind of clue says "we recognize this bad thing" (IOC). The other says "someone is behaving like an attacker" (IOA).

An **IOC** is evidence that a system may have been compromised. An **IOA** is a behavior showing that an attack is being attempted or is in progress ([CrowdStrike explanation](https://www.crowdstrike.com/en-us/cybersecurity-101/threat-intelligence/ioa-vs-ioc/)).

Think of a burglary. A known thief's fingerprint is an IOC. Someone testing door handles at 2 a.m. is an IOA, even if nobody knows who they are.

&#91;embedded content: IOC and IOA in one attack\]

| Point | IOC | IOA |
| --- | --- | --- |
| Question | Has something bad been here? | What is the attacker trying to do? |
| Based on | Known artifacts | Behavior and sequence of actions |
| Examples | Malicious IP, domain, URL, file hash | Word opens PowerShell, which downloads a file |
| Timing | Often after the fact | During the attack |
| New attacks | Misses unknown artifacts | Can catch them by behavior |
| Weakness | Attacker can easily change it | Harder to build; can raise false positives |

### How to tell which is which

Ask: **"Is this a thing I can look up in a list, or an action I have to interpret?"** A thing is usually an IOC. An action or chain of actions is usually an IOA.

| Observation | Type |
| --- | --- |
| A file's SHA-256 matches known ransomware | IOC |
| A server connects to a known command-and-control IP | IOC |
| Many failed logins, then a success, then a new admin account | IOA |
| A process deletes backups and then mass-encrypts files | IOA |
| An office document starts a command shell | IOA |

The line is not absolute, and the two are used together.

### TTPs, MITRE ATT&CK and the Pyramid of Pain

**TTPs** are tactics, techniques and procedures. A **tactic** is the attacker's goal, a **technique** is the method, and a **procedure** is the exact way one group does it.

**MITRE ATT&CK** is a public knowledge base of these. Examples: T1566 Phishing, T1110 Brute Force, T1059 Command and Scripting Interpreter, T1486 Data Encrypted for Impact.

David Bianco's **Pyramid of Pain** ranks how much it hurts an attacker when you block each indicator, from least to most: file hashes → IP addresses → domain names → network and host artifacts → tools → TTPs. Detecting behavior forces the attacker to change how they work.

## Threat intelligence and OpenCTI

**In plain words:** when you see a strange IP address, you want to know whether anyone has seen it attack before, who used it and how. Threat intelligence is that knowledge, and OpenCTI is where it is kept and connected.

**Cyber threat intelligence (CTI)** is analyzed information about attackers that helps you decide what to do. A bare list of IPs is data. "This IP belongs to a group that targets banks using phishing" is intelligence.

| Level | Answers | Used by |
| --- | --- | --- |
| Strategic | Which threats matter to our business? | Management |
| Operational | What campaign is happening and how? | Incident responders |
| Tactical | Which techniques are used? | Detection engineers |
| Technical | Which IPs, domains, hashes? | Security tools, SOC |

Books and vendors draw these levels slightly differently. The **intelligence cycle** is: direction → collection → processing → analysis → dissemination → feedback.

### OpenCTI

OpenCTI is an open-source **threat intelligence platform** for storing, organizing and visualizing threat knowledge. It works as a **knowledge graph**: items are linked by relationships ([OpenCTI getting started](https://github.com/OpenCTI-Platform/docs/blob/main/docs/usage/getting-started.md)).

Example graph: threat actor → uses → malware → communicates with → domain. If you see the domain, you can trace back to the malware and the actor.

What it does:

- **Imports** feeds and reports through **connectors**, for example from MISP or MITRE ATT&CK.
- **Structures** data using the **STIX 2** standard.
- **Enriches** an indicator by asking other services about it.
- **Links** actors, campaigns, malware, vulnerabilities and indicators.
- **Exports** indicators to SIEM, EDR and firewalls for detection.
- **Supports** case management, reports and dashboards.

### Terms around it

- **STIX:** the format for describing threat information.
- **TAXII:** the protocol for exchanging it.
- **Observable:** a technical item seen, such as an IP. An **indicator** adds a detection pattern saying it signals malicious activity.
- **TLP:** labels that limit sharing: RED, AMBER+STRICT, AMBER, GREEN, CLEAR.
- **MISP:** another open-source platform, focused on sharing indicators. OpenCTI is often used with it.

**How it differs from a SIEM:** the SIEM holds what happened inside your network. OpenCTI holds what is known about threats. Matching the two gives context.

## SOAR and Tracecat

**In plain words:** if an analyst repeats the same ten clicks for every alert, a program can do them. You draw the steps once, and the tool runs them each time, pausing for a person when the action is risky.

**SOAR** means Security Orchestration, Automation and Response. It connects security tools and runs repeatable steps so analysts spend less time on manual work.

- **Orchestration:** making different tools work together through APIs.
- **Automation:** doing a task without a person.
- **Response:** acting on the threat and tracking the case.
- **Playbook:** the defined steps for handling one kind of alert.

### Tracecat

Tracecat is an open-source security automation platform, usually described as an alternative to commercial SOAR tools. It targets security teams and AI agents ([project page](https://github.com/TracecatHQ/tracecat)).

- **Workflows:** visual chains of steps, run reliably on an engine called Temporal.
- **Case management:** track, automate and resolve incidents.
- **Integrations:** pre-built connectors to security tools.
- **Tables:** structured data used by workflows.
- **AI agents:** custom agents that can use tools.

### Example playbook: suspicious IP

1. A webhook receives an alert from Wazuh.
2. Extract the source IP.
3. Look it up in OpenCTI or a reputation service.
4. If it is not malicious, record the result and close or lower the priority.
5. If it is malicious, open a case and notify the analyst.
6. Ask for approval, then block the IP on the firewall.
7. Record every action in the case.

High-impact actions, such as isolating a production server, should need human approval. A wrong automated block can cause an outage.

### SIEM vs SOAR vs threat intelligence platform

| Tool type | Main question | Example |
| --- | --- | --- |
| SIEM | What is happening in our systems? | Wazuh |
| Threat intelligence platform | What do we know about this threat? | OpenCTI |
| SOAR | What steps should run now? | Tracecat |

SOAR reduces **MTTR** (mean time to respond) and alert fatigue. **MTTD** is mean time to detect.

## IDS, IPS, NIDS and Suricata

**In plain words:** Suricata watches data moving on the network and compares it with descriptions of attacks. As an IDS it only warns. As an IPS it can also stop the traffic.

An **IDS** detects suspicious activity and alerts. An **IPS** sits in the traffic path and can also block it.

| Type | Watches | Strength | Limit |
| --- | --- | --- | --- |
| NIDS | Network traffic | Covers many devices from one sensor | Cannot read most encrypted content |
| HIDS | One host: logs, files, processes | Sees what happens on the machine | Must be installed per host |

Wazuh's agent does host-based detection. Suricata does network-based detection.

A passive **IDS** receives a copy of traffic from a switch mirror (SPAN) port or a network TAP. An **IPS** is **inline**, so a failure or a wrong rule can interrupt traffic.

&#91;embedded content: IDS compared with IPS\]

- **Signature-based detection:** matches known patterns. Accurate for known attacks, misses new ones.
- **Anomaly-based detection:** flags departures from normal. Can find new attacks, with more false positives.

A **firewall** mainly decides who may talk to whom. An IDS/IPS inspects the traffic for attack signs.

### Suricata

Suricata is an open-source engine from the Open Information Security Foundation. It can work as an IDS, an IPS or a network security monitor. It recognizes protocols such as HTTP, DNS, TLS, SMB and SSH.

Its main output is **eve.json**, which records alerts plus DNS, HTTP, TLS, file and flow events ([EVE format](https://docs.suricata.io/en/latest/output/eve/eve-json-format.html)). Rules are managed with `suricata-update`; Emerging Threats Open is a common free ruleset.

### Reading a rule

A rule has an **action**, a **header** and **options** ([rule format](https://docs.suricata.io/en/latest/rules/intro.html)).

```text
alert icmp any any -> $HOME_NET any (msg:"ICMP ping detected"; sid:1000001; rev:1;)
```

| Part | Meaning |
| --- | --- |
| `alert` | Action to take |
| `icmp` | Protocol |
| `any any` | Any source address and port |
| `->` | Direction |
| `$HOME_NET any` | Our network, any port |
| `msg` | Alert message |
| `sid` / `rev` | Rule ID and revision |

Actions: **alert** (report), **pass** (stop inspecting), **drop** (in IPS mode, discard and alert), **reject** (send a reset or unreachable error).

### Suricata with Wazuh

Suricata writes eve.json on a sensor. A Wazuh agent on that machine reads the file and forwards it. The Wazuh server applies rules, and the network alerts appear in the dashboard beside host alerts.

## Putting it together: one incident end to end

This is the most useful picture to carry into the interview. It is an example design; the connections between tools have to be configured.

&#91;embedded content: example incident pipeline\]

A story you can tell:

1. An attacker repeatedly tries SSH passwords on a server.
2. Suricata sees the network pattern, and the Wazuh agent sees the failed logins.
3. A Wazuh agent on the sensor forwards Suricata's log. The server applies rules and raises alerts.
4. Tracecat receives the alert and asks OpenCTI about the source IP.
5. The IP is linked to known malicious activity (**IOC**). The repeated attempts are suspicious behavior (**IOA**).
6. The analyst checks whether any login succeeded, approves a block and records the case.

In one sentence: **Suricata and Wazuh detect, OpenCTI explains, Tracecat acts, and a person decides.**

## Common attacks and incident response

**In plain words:** this is what attackers commonly try, and what a team does, in order, when one of those attempts works. A parameterized query, mentioned below, means the program sends user input separately from the database command, so input cannot change the command.

For each attack, know what it is, a sign of it and a defense.

| Attack | What happens | Sign to look for | Defense |
| --- | --- | --- | --- |
| Phishing | A fake message steals credentials or delivers malware | Look-alike domain, urgent request | MFA, email filtering, training |
| Brute force | Many password guesses | Repeated failed logins | MFA, lockout, rate limits |
| Password spraying | A few common passwords on many accounts | One source failing across many users | MFA, banned common passwords |
| Ransomware | Files encrypted for payment | Mass file changes, backups deleted | Offline backups, patching, isolation |
| DoS / DDoS | Service flooded until unavailable | Sudden traffic spike | Rate limits, DDoS protection |
| Man-in-the-middle | Attacker intercepts communication | ARP anomalies, certificate warnings | TLS, VPN, switch protections |
| SQL injection | Input changes a database query | Quotes or SQL words in requests | Parameterized queries, WAF |
| Cross-site scripting | Script injected into a web page | Script tags in input | Output encoding, input checks |
| Port scanning | Attacker maps open services | One source hitting many ports | Close unused ports, IDS |

Malware types: a **virus** needs a host file, a **worm** spreads by itself, a **trojan** pretends to be useful, **spyware** collects data, and a **rootkit** hides the attacker. A **zero-day** is a flaw with no available fix when it is exploited.

### Incident response steps

Interviewers often expect the classic **PICERL** model:

1. **Preparation:** tools, roles, backups and playbooks ready.
2. **Identification:** confirm the incident and its scope.
3. **Containment:** stop it spreading, for example by isolating the host.
4. **Eradication:** remove malware and close the entry point.
5. **Recovery:** restore service and watch closely.
6. **Lessons learned:** document and improve.

NIST's current guide, [SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) (April 2025), replaced the older four-phase guide. It organizes incident response around the CSF 2.0 functions: Govern, Identify, Protect, Detect, Respond and Recover.

Preserve evidence while you respond. Record times and actions. Do not wipe or power off a machine without following procedure, because memory evidence can be lost.

## Practical basics

**In plain words:** analysts ask a computer simple questions, such as "who is connected?" or "which programs are running?". These commands are how you ask.

You should know what each command is for, even if you do not remember every option.

| Task | Linux | Windows |
| --- | --- | --- |
| Show IP address | `ip a` | `ipconfig /all` |
| Test reachability | `ping` | `ping` |
| Trace the route | `traceroute` | `tracert` |
| Look up DNS | `dig` or `nslookup` | `nslookup` |
| List connections and open ports | `ss -tulpn` | `netstat -ano` |
| List processes | `ps aux` | `tasklist` |
| Search logs | `grep "Failed password" /var/log/auth.log` | Event Viewer, filter by event ID |
| Follow a log live | `tail -f /var/log/syslog` | Event Viewer |
| Check a service | `systemctl status ssh` | `sc query` |
| Hash a file | `sha256sum file` | `certutil -hashfile file SHA256` |
| Capture packets | `tcpdump -i eth0` | Wireshark |

- **Linux permissions:** read = 4, write = 2, execute = 1. `chmod 640` means owner read and write, group read, others nothing. `root` is the administrator and `sudo` runs a command with those rights.
- **Key folders:** `/etc` configuration, `/var/log` logs, `/tmp` temporary files that attackers often abuse.
- **HTTP status codes:** 200 success, 301/302 redirect, 401 not authenticated, 403 forbidden, 404 not found, 500 server error.
- **Data formats:** JSON is used in logs and APIs. A **webhook** is one system sending data to another's URL when something happens.
- **Wireshark:** a graphical packet analyzer. The filter `ip.addr == 10.0.0.5` shows one host's traffic.

## Implementation: how it is set up and fixed

**In plain words:** setting up a tool means installing it, telling it where to send or read data, testing it with a harmless event and fixing what does not appear. The code boxes are settings files; you do not need to memorize them.

Learn the order of the steps and the reason for each. Reading this is not hands-on experience, so say "I understand the process", not "I have done it".

### Deploying Wazuh

1. Plan: how many endpoints, and one server or several. A small lab can put all central components on one machine.
2. Install the indexer, server and dashboard using the official installation guide.
3. Open the required ports in the firewall.
4. Install the agent on an endpoint, point it to the server address and enroll it.
5. Start the agent and check that it shows as **Active** in the dashboard.
6. Generate a harmless test event, such as a wrong password, and confirm the alert.
7. Tune noisy rules and set up backups and data retention.

### File integrity monitoring

Add this inside the `syscheck` section of the agent's `/var/ossec/etc/ossec.conf`, then restart the agent ([configuration guide](https://documentation.wazuh.com/4.3/user-manual/capabilities/file-integrity/fim-configuration.html)):

```xml
<directories check_all="yes" realtime="yes">/etc</directories>
```

### Brute force and active response

Wazuh correlates repeated failures. Rule **5763** detects SSH brute force, and an active response can run `firewall-drop` to block the source for a set time ([Wazuh community example](https://groups.google.com/g/wazuh/c/_VuzxGXcxCQ)). This goes in the server's configuration:

```xml
<active-response>
  <command>firewall-drop</command>
  <location>local</location>
  <rules_id>5763</rules_id>
  <timeout>180</timeout>
</active-response>
```

`local` means the agent that raised the alert, and the timeout is in seconds.

### Connecting Suricata to Wazuh

1. Install Suricata on a machine that can see the traffic.
2. In `suricata.yaml`, set `HOME_NET` and the network interface.
3. Run `suricata-update` to get rules, test with `suricata -T -c /etc/suricata/suricata.yaml`, and restart.
4. Add this to the agent's `ossec.conf` and restart the agent:

```xml
<localfile>
  <log_format>json</log_format>
  <location>/var/log/suricata/eve.json</location>
</localfile>
```

5. Generate test traffic that matches a rule and check the dashboard.

### OpenCTI and Tracecat, concept level only

Following your friend's advice, skip deployment. Know the connections: OpenCTI takes data in through connectors and is queried through its API. Tracecat receives alerts by webhook, calls other tools' APIs and keeps API keys as secrets.

### Troubleshooting questions

| Problem | Check in order |
| --- | --- |
| Agent shows disconnected | Agent service running → server address → ports 1514/1515 → agent log `/var/ossec/logs/ossec.log` |
| Log arrives but no alert | Log is collected → test it in `wazuh-logtest` → decoder matches → rule matches and level is high enough |
| Dashboard is empty | Time range → server and indexer services → Filebeat → disk space |
| Suricata raises nothing | Right interface → traffic reaches the sensor → rules loaded → `eve.json` growing → agent reads it |
| Too many false positives | Find the noisiest rule → confirm it is harmless → narrow exception or threshold → retest |

## Practice yourself

Write or say your answers before reading the answer key.

### Exercise: investigate this log

These lines are invented for practice.

```text
Nov 28 02:14:01 web01 sshd[2211]: Failed password for root from 203.0.113.50 port 51122 ssh2
Nov 28 02:14:03 web01 sshd[2213]: Failed password for root from 203.0.113.50 port 51124 ssh2
Nov 28 02:14:05 web01 sshd[2215]: Failed password for admin from 203.0.113.50 port 51126 ssh2
Nov 28 02:14:40 web01 sshd[2230]: Accepted password for admin from 203.0.113.50 port 51190 ssh2
Nov 28 02:15:10 web01 useradd[2301]: new user: name=support, UID=1002
```

- [ ] What happened, in two sentences?
- [ ] Which item is an IOC, and which behavior is an IOA?
- [ ] True positive or false positive? What would you check?
- [ ] What are your first three actions?

### Quick self-test

- [ ] Which Wazuh part stores the alerts?
- [ ] Why can an IPS cause an outage when a passive IDS usually cannot?
- [ ] Which Windows event ID means a failed logon?
- [ ] An agent is disconnected. What do you check first?
- [ ] Which tool would you ask "is this domain a known threat?"

### Optional hands-on, if you have time

- [ ] Run the commands from the practical basics table on your own computer
- [ ] Capture your own traffic in Wireshark and find a DNS query and a TCP handshake
- [ ] Only if your computer can run it: try Wazuh in a virtual machine and trigger a failed-login alert

Practice only on machines you own or have permission to test.

### Answer key

**Log exercise:** One IP failed several times, then logged in as admin, and a new account appeared 30 seconds later. This looks like a successful password attack followed by persistence. The IP is an IOC only if it is known to be malicious. The sequence of failures, success and new account is the IOA. Treat it as a likely true positive, but check whether the IP and the new account are authorized. Then escalate, contain (block the IP, isolate the host or disable the accounts according to procedure) and preserve logs before reviewing later activity.

**Self-test:** the indexer; the IPS is inline so it can block legitimate traffic; 4625; whether the agent service is running; OpenCTI.

## Interview questions and model answers

Say these in your own words. A memorized answer breaks at the first follow-up question.

### Be honest about your experience

Adapt this introduction with only true details:

> "I studied computer science and took networking courses. I have no professional cybersecurity experience yet. I have recently been studying how a SOC works, including Wazuh, Suricata, OpenCTI and SOAR. I understand the concepts and I am keen to get hands-on practice."

If asked "Have you used Wazuh?", answer: "Not in practice. I have studied its architecture." Then explain the data flow. When you do not know something, say so and describe how you would find out.

### About you

**Why cybersecurity?** Give your real reason. A possible shape: networking interested you, and security shows how networks are attacked and defended. Add what you studied this week.

**Why should we hire someone without experience?** "I have a computer science and networking base, I learn in a structured way, and I am honest about what I do not know." Add a true example of learning something quickly.

### Concept questions

**What is the CIA triad?** Confidentiality, integrity and availability. Give one example of breaking each.

**Threat, vulnerability and risk?** An unpatched server is a vulnerability. An attacker who could exploit it is a threat. The likelihood and impact together are the risk.

**Hashing vs encryption?** Encryption can be reversed with a key. Hashing is one-way and checks integrity. Passwords should be stored as salted, slow hashes.

**IDS vs IPS?** IDS detects and alerts from a copy of traffic or host data. IPS is inline and can block.

**What is a SIEM?** It centralizes logs, normalizes and correlates them, raises alerts and supports investigation.

**Explain Wazuh's architecture.** Agents collect endpoint data and send it to the server. The server decodes it and applies rules. The indexer stores the results, and the dashboard displays them.

**Decoder vs rule?** A decoder extracts fields. A rule judges them and assigns a level.

**IOC vs IOA?** An IOC is evidence such as a malicious hash. An IOA is attacker behavior such as an office document launching PowerShell to download a file.

**What does OpenCTI do?** It stores and links threat intelligence in a knowledge graph, imports it through connectors and shares it with detection tools.

**What does Tracecat do?** It automates security workflows and manages cases, for example enriching an alert and requesting approval to block an IP.

**What is Suricata?** An open-source network engine for IDS, IPS and monitoring. It matches traffic against rules and logs to eve.json.

**What is a false positive, and how do you reduce them?** A harmless event flagged as bad. Verify it, then tune the rule narrowly with thresholds or exceptions. Do not simply switch detection off.

### Scenario questions

Use the same order every time: **verify → find scope → contain → fix → document**.

**Many failed SSH logins on a server.** Check the source IP, accounts targeted and whether any login succeeded. Check the IP's reputation. Block it according to procedure. If a login succeeded, escalate, secure the account and review what happened afterwards.

**A user clicked a phishing link.** Ask whether they entered a password or opened a file. Reset credentials and end sessions if needed, isolate the device if malware is suspected, block the domain, and find other recipients.

**A machine contacts a known malicious IP.** Confirm the alert, identify the process making the connection, isolate the host, collect evidence, search other hosts for the same IOC and escalate.

**Ransomware appears on one computer.** Isolate it from the network immediately, escalate, preserve evidence, check the spread, and restore from clean backups after removing the cause.

**You are unsure whether an alert is real.** Gather more context, compare with normal behavior, and escalate with your findings. Do not close it on a guess.

### Questions you can ask them

- What would a new joiner handle in the first three months?
- Which tools does the team use daily?
- What training or mentoring is available?

### Final checklist

- [ ] Draw the Wazuh flow from memory
- [ ] Give two examples each of IOC and IOA
- [ ] Explain SIEM, threat intelligence platform, SOAR and NIDS in one sentence each
- [ ] Recite the incident response steps
- [ ] Practice your introduction aloud five times
