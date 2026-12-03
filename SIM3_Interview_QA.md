# SIM3 Interview Q&A: Learn by Explaining

**How to use this file.** Don't read it straight through once. For each question: (1) cover the answer and try to say it out loud in English, (2) read the answer, (3) say it again in your own words. If you can explain the *reasoning* in your own words, you have understood it. Memorising the sentences is not the goal.

Each answer has two parts where useful:
- **Say this**: a short answer (20 to 40 seconds) you can speak in the interview.
- **Understand this**: the deeper explanation, so you can handle follow-up questions.

The running example is **GreenMart**, an imaginary online grocery company with a small security team. Keep it in your head. Every abstract idea below gets tied back to it.

> **Honesty note.** The structure, quadrants, levels and parameter names below come from the official SIM3 v2 interim documents (Open CSIRT Foundation, 1 January 2023). A full SIM3 v2 was expected during 2026, so if the interviewer mentions a newer version, say: "I studied v2 interim; I know the newest version may have changed details, but the core idea is the same."

---

## Contents

1. The big picture (Q1–Q8)
2. Words that confuse beginners (Q9–Q14)
3. The four quadrants (Q15–Q20)
4. The five levels (Q21–Q28)
5. Specific parameters (Q29–Q40)
6. Using the model in practice (Q41–Q47)
7. Connections to the other interview topics (Q48–Q51)
8. Tricky and "gotcha" questions (Q52–Q57)
9. Full mock answers: 30 seconds and 2 minutes
10. Last-minute checklist

---

# 1. The big picture

## Q1. What is SIM3?

**Say this.**
SIM3 stands for *Security Incident Management Maturity Model*. It is a framework that lets a security team measure how mature its incident handling is. It breaks the work of a team into 45 small topics, called parameters, and for each one you give a maturity score from 0 to 4. The result is a map of the team's strengths and weaknesses.

**Understand this.**
Think of a school report card. A student does not get one vague word like "good". They get a mark in maths, a mark in English, a mark in science. You see at once where they are strong and where they need help. SIM3 is a report card for a security team: instead of subjects, it has 45 parameters, and instead of marks out of 100, it has levels 0 to 4.

It was created by Don Stikvoort and is now maintained by the Open CSIRT Foundation. It was first built for CSIRTs (Computer Security Incident Response Teams), but it works for any team that handles security incidents, such as a SOC (Security Operations Center).

---

## Q2. Why does an organization need a maturity model? Can't a team just do its job?

**Say this.**
A team can do good work by luck or because of one skilled person. A maturity model checks whether the good work is *dependable*: written down, approved, repeatable and checked. It also gives a roadmap for improvement, and a common language to compare with other teams.

**Understand this.**
Imagine GreenMart's security team has one brilliant person, Rafi, who handles every phishing email perfectly. Everything works. Then Rafi goes on holiday, and a phishing attack arrives. Nobody knows what to do, because the knowledge was only in Rafi's head.

SIM3 asks questions that expose exactly this danger:
- Is the procedure written down? (so it does not depend on Rafi)
- Has management approved it? (so it has authority)
- Is anyone checking that it works? (so it stays correct over time)
- Can the team still work if three people are ill? (resilience)

So the model measures **dependability**, not just skill. A team that is good today but fragile is "immature".

---

## Q3. What does "maturity" mean here?

**Say this.**
Maturity means how organised, documented, approved and checked the team's way of working is. It is not about how many tools or how big the team is.

**Understand this.**
Compare two kitchens. In kitchen A, a talented cook makes great food from memory and nobody else knows the recipes. In kitchen B, every recipe is written down, the owner has approved them, and an inspector visits yearly. Kitchen A may taste better today, but kitchen B is more *mature*, because it works whoever is on shift and is checked for quality.

A small team can be very mature. A large team with expensive tools can be immature if everything is informal.

---

## Q4. How is SIM3 structured? Give me the overview.

**Say this.**
SIM3 has 45 parameters, grouped into four quadrants: Organisation (11 parameters), Human (7), Tools (10) and Processes (17). Each parameter is rated on five levels, 0 to 4.

**Understand this.**
Draw it as a table in your head:

```
        SIM3  =  45 parameters,  each rated 0..4

   +---------------------+---------------------+
   |  O  Organisation    |  H  Human           |
   |  11 parameters      |  7 parameters       |
   |  "rules & mandate"  |  "the people"       |
   +---------------------+---------------------+
   |  T  Tools           |  P  Processes       |
   |  10 parameters      |  17 parameters      |
   |  "the equipment"    |  "how work is done" |
   +---------------------+---------------------+

   11 + 7 + 10 + 17 = 45
```

An easy memory trick is **O-H-T-P**. In plain words: *Who gave us permission and what is our role (O). Who are our people (H). What equipment do we have (T). How do we actually do the work (P).*

---

## Q5. Who created SIM3, and where does it come from?

**Say this.**
It was created by Don Stikvoort, in the context of the CSIRT community in Europe, and it is now maintained by the Open CSIRT Foundation. It is widely used by CSIRTs and was adopted as a basis for the certification and membership programmes of the Trusted Introducer (TI), FIRST and ENISA.

**Understand this.**
You don't need to remember dates. Remember this: it is an **open, community-maintained** model from the CSIRT world, not a product of one company. That is why it is trusted: many national and organisational CSIRTs use it to assess themselves.

If asked "which versions exist?": the original had 44 parameters; version 2 interim (1 January 2023) has 45, because one parameter was added (O-6, Public Media Policy).

---

## Q6. Is SIM3 a standard, a certification, or a tool?

**Say this.**
It is a *model*, which means a way of measuring. It is not a certification by itself. Some programmes, like Trusted Introducer certification, *use* SIM3 as their measuring stick. And there is an online self-assessment tool that helps you score yourself.

**Understand this.**
Compare: a ruler is not a competition. But a competition can use a ruler to decide who jumped furthest. SIM3 is the ruler. Certification programmes decide what scores are required to pass. Those required scores are called **baselines** (see Q40).

It is also not a technical standard like a list of firewall settings. It says nothing about *which tool* you must use. It only asks whether you have capability X and how mature it is.

---

## Q7. Does SIM3 give one overall score?

**Say this.**
No. It gives a score per parameter, usually shown as a radar chart, and deliberately no single overall number.

**Understand this.**
An overall score would hide the important part. Suppose GreenMart scores 3 on forty parameters and 0 on "Secure Information Handling". An average would look fine, while the team may be leaking confidential data. The per-parameter view shows that single weak spot clearly. The question the model answers is *"where exactly are we weak?"*, not *"are we good?"*.

---

## Q8. What do the "tools" and the "tool for SIM3 check" do?

**Say this.**
The Open CSIRT Foundation provides a free online self-assessment (sim3-check.opencsirt.org). You go through the parameters, choose a level for each, and the tool displays the results, typically as a chart across the quadrants.

**Understand this.**
The tool does not "audit" you. It records *your own honest answers* and visualises them. The value is in the discussion it triggers: when the team sits together and argues "is this level 2 or level 3?", they discover gaps. If asked in the interview, say you explored how the assessment is structured and that you understand each answer is a judgement made against the level definitions.

(Tip: open the tool before the interview and click through a few parameters so you can talk about it from direct experience.)

---

# 2. Words that confuse beginners

## Q9. What is a "team" in SIM3? Do they mean the whole company?

**Say this.**
The "team" is the group that handles security incidents: a CSIRT, a SOC, or a security team. It is the thing being assessed. It is not the entire company.

**Understand this.**
At GreenMart, the company has 500 employees: shop staff, drivers, finance, marketing. Within it there is a small group of five people who handle security incidents. SIM3 assesses *those five*, not the 500.

```
   GreenMart company (500 people)
   +--------------------------------------------+
   |  Management     Finance   Drivers  Shop ...  |
   |                                              |
   |    +-----------------------------+           |
   |    |  Security team  (5 people)  |  <-- the TEAM being assessed
   |    +-----------------------------+           |
   +--------------------------------------------+
```

---

## Q10. What does "their head" or "team head" mean?

**Say this.**
The team head is simply the manager who leads the security team: the person the team reports to. Levels 3 and 4 involve this person (level 3) or someone above them (level 4).

**Understand this.**
It is a job role, not a technical thing. At GreenMart, the security team leader is Nadia. When a document is "formalised by the team head", it means Nadia has read it and officially approved it. "Governance above the team head" means someone *higher than Nadia*, for example the IT director or an audit department.

Why does this matter? Because a rule approved by the boss carries weight. A rule that only lives in a colleague's notes can be ignored.

---

## Q11. What is a "constituency"?

**Say this.**
The constituency is the group of people, departments or organisations the team serves and protects.

**Understand this.**
It is a slightly formal word for "our customers". For GreenMart's security team, the constituency is all GreenMart employees, systems and maybe its partner stores. For a national CSIRT, the constituency might be all organisations in a country. The question of who the constituency is matters because everything else depends on it: if you don't know whom you protect, you can't define what you are responsible for.

---

## Q12. What is a "mandate"?

**Say this.**
A mandate is the official assignment from a higher level of management that says: "this team exists, and this is its job".

**Understand this.**
Without a mandate, you are a group of volunteers. Imagine Nadia's team asks the finance department to shut down a suspicious server. Finance replies: "Who says you may tell us what to do?" If there is a written mandate from the company's directors, the answer is simple: "The directors did." The mandate is the team's *permission slip*.

---

## Q13. "Authority" and "Responsibility": aren't they the same?

**Say this.**
No. Authority is what the team is *allowed to do*. Responsibility is what the team is *expected to do*. A healthy team has both, in balance.

**Understand this.**
- **Authority (O-3)**: GreenMart's team may disconnect an infected laptop from the network without asking permission.
- **Responsibility (O-4)**: GreenMart's team must investigate every reported security incident.

A common problem is responsibility without authority: "You must stop all attacks, but you may not touch any system." That is a recipe for failure. SIM3 helps you notice such mismatches. A bit more responsibility than authority is normal, but a big gap is a warning sign.

---

## Q14. What does "written down", "wiki", "formal" and "audited" mean?

**Say this.**
They describe how far a practice has been made official. "Written down" means documented (for example, on an internal wiki). "Formal" means the team head approved it. "Audited" means someone above the team checks that it is really followed.

**Understand this.**
A wiki is just an internal shared web page where a team keeps its documents. It is the lowest level of "written down": easy to write, but nobody has necessarily approved it. Picture a ladder:

```
  Level 4  Audited    -> an outsider/higher authority checks & gives feedback
  Level 3  Formal     -> the team head approved it
  Level 2  Written    -> it is documented internally (e.g., wiki)
  Level 1  Implicit   -> people just do it, nothing written
  Level 0  Absent     -> it does not exist
```

Each rung adds *trust*.

---

# 3. The four quadrants

## Q15. Explain the Organisation quadrant (O).

**Say this.**
O is about the team's official place in the organisation: its mandate, whom it serves, its powers and duties, the services it offers, how it responds and how it deals with the outside world. It has 11 parameters, O-1 to O-11.

**Understand this.**
Think of it as the **"who are we officially and what do we promise"** quadrant. Walk through GreenMart:

| Param | Plain-English meaning at GreenMart |
|---|---|
| O-1 Mandate | The directors wrote: "the security team exists to handle incidents." |
| O-2 Constituency | We serve all staff and systems. |
| O-3 Authority | We may isolate infected computers. |
| O-4 Responsibility | We must investigate reported incidents. |
| O-5 Service Description | A page says what we do and how to contact us. |
| O-6 Public Media Policy | Only the communications office talks to journalists. |
| O-7 Service Level Description | We promise to reply within 1 hour for urgent reports. |
| O-8 Incident Classification | A scheme: low, medium, high, with categories like phishing, malware. |
| O-9 Participation in CSIRT Systems | We belong to a community of other CSIRTs. |
| O-10 Organisational Framework | One charter document tying O-1 to O-9 together. |
| O-11 Security Policy | The overall security rules we operate under. |

---

## Q16. Explain the Human quadrant (H).

**Say this.**
H is about the people: their behaviour, backup when someone is absent, skills, development, training and networking. It has 7 parameters, H-1 to H-7.

**Understand this.**
It is the **"are our people ready, and what if one disappears?"** quadrant.

| Param | Plain meaning |
|---|---|
| H-1 Code of Conduct / Practice / Ethics | Rules on professional behaviour, e.g. keeping secrets. |
| H-2 Staff Resilience | Can the service continue if someone is ill or leaves? |
| H-3 Skillset Description | The skills each role needs, written down. |
| H-4 Staff Development | A plan for each person's growth. |
| H-5 Technical Training | How people learn technical skills. |
| H-6 Soft Skills Training | Learning to communicate and present clearly. |
| H-7 External Networking | Attending community events and meeting peers. |

The logical chain is: **define the skills needed (H-3) → plan growth (H-4) → train (H-5, H-6) → meet peers (H-7)**.

---

## Q17. Explain the Tools quadrant (T).

**Say this.**
T is about the equipment and systems the team uses: knowing what it protects, sources of threat information, messaging and tracking, resilient communication, and the tools for preventing, detecting and resolving incidents. 10 parameters, T-1 to T-10.

**Understand this.**
It is the **"what equipment do we have and is it dependable?"** quadrant.

| Param | Plain meaning |
|---|---|
| T-1 IT Assets and Configurations | We know what systems the constituency runs. |
| T-2 Information Sources List | A list of where we get threat and vulnerability news. |
| T-3 Consolidated Messaging Systems | All members can see team messages. |
| T-4 Incident Tracking System | A ticket system recording each incident. |
| T-5 Resilient Voice Calls | A backup way to phone if the main system fails. |
| T-6 Resilient Messaging | Messaging stays available. |
| T-7 Resilient Internet Access | Internet stays available. |
| T-8 Incident Prevention Toolset | Tools that stop incidents (e.g. patching, filters). |
| T-9 Incident Detection Toolset | Tools that detect incidents (e.g. SIEM, Suricata). |
| T-10 Incident Resolution Toolset | Tools used to fix incidents. |

Note something subtle: SIM3 does **not** say "use Wazuh". It just checks that *some* detection toolset exists and is mature (T-9). That is why Wazuh, Suricata and the others from your friend's list are *examples that fill T-9*.

---

## Q18. Explain the Processes quadrant (P).

**Say this.**
P is about how the team actually works: escalation, prevention, detection, resolution, audit, reachability, information handling, reporting, meetings and peer collaboration. It has 17 parameters, the largest quadrant.

**Understand this.**
It is the **"what are our written steps and routines?"** quadrant. Group the 17 into themes so you can remember them:

```
 ESCALATION        P-1 governance, P-2 press, P-3 legal
 THE INCIDENT      P-4 prevention, P-5 detection, P-6 resolution,
 LIFE CYCLE        P-7 specific incident types
 BEING CHECKED     P-8 audit and feedback
 BEING REACHABLE   P-9 emergency reachability, P-10 internet presence
 INFORMATION       P-11 secure handling, P-12 information sources
 COMMUNICATION     P-13 outreach, P-14 report to management,
                   P-15 report to constituency
 TEAMWORK          P-16 meetings, P-17 peer collaboration
```

---

## Q19. Why is the Processes quadrant the biggest?

**Say this.**
Because the real work of incident handling is a set of procedures, and many different procedures must exist: detecting, resolving, escalating, reporting and so on.

**Understand this.**
Organisation says *who we are*, Tools say *what we have*, Humans say *who is there*. But on a bad day, what decides success is whether people follow clear steps. Processes turn the other three quadrants into action, which is why they get the most parameters.

---

## Q20. How do the four quadrants fit together? Give an example.

**Say this.**
They all contribute to every incident. Take a phishing email at GreenMart: the Organisation quadrant gives the team the right to act, Tools detect the threat, Humans (skilled staff) analyse it, and Processes define the steps that are followed.

**Understand this.**

```
   Employee reports phishing email
              |
   [O-4] team is RESPONSIBLE to look at it
   [O-8] classify it: "phishing, medium"
   [O-7] promised response time starts: 1 hour
              |
   [T-9] detection tool also flagged similar mail
   [T-4] ticket opened in tracking system
              |
   [H-3/H-5] a trained analyst (right skills) takes it
   [P-5] follows the detection / triage process
   [P-6] follows the resolution process
   [P-7] extra phishing steps: find other recipients
              |
   [O-3] AUTHORITY: block the sender, reset passwords
              |
   [P-1] if serious: escalate to management
   [P-14] report in monthly statistics
   [P-4] afterwards improve the mail filter (prevention)
```

One incident touches parameters from all four quadrants. That is the point: SIM3 shows that good incident handling is more than good tools.

---

# 4. The five levels

## Q21. Explain the maturity levels.

**Say this.**
There are five levels. 0 means not available. 1 means implicit: it happens but is not written down. 2 means explicit and internal: it is documented inside the team. 3 means formalised: the team head has approved it. 4 means audited: someone above the team head regularly checks it and gives feedback.

**Understand this.**
Use one parameter to walk the ladder, say **P-5, the detection process** at GreenMart:

| Level | What it looks like at GreenMart |
|---|---|
| 0 | No detection process; the team only reacts if someone complains. |
| 1 | Analysts watch alerts, but each in their own way; nothing written. |
| 2 | The steps are written on the team wiki. |
| 3 | Nadia (team head) reviewed and approved the document. It is the official process. |
| 4 | The internal audit department checks every year that analysts follow it and reports back with improvements. |

Notice that the *activity is the same* at levels 1 to 4. What changes is how reliable and official it is.

---

## Q22. What exactly is "level 0"? Is it the same as "bad"?

**Say this.**
Level 0 means "not available": the team simply doesn't have that thing. It is not automatically bad. It means that, honestly, nothing exists for that parameter.

**Understand this.**
Some parameters may genuinely not apply, such as incident prevention tools for a purely coordinating team. And some parameters, if 0, are serious (see Q35 about minimum requirements). Level 0 tells you exactly where to start building.

---

## Q23. What is "implicit" (level 1)? Give a real example.

**Say this.**
Implicit means the team does the thing, but only informally. It lives in people's habits and heads and isn't written down.

**Understand this.**
At GreenMart, the senior analyst "just knows" to email the legal office whenever customer data is involved. Nothing says so. It works because he is experienced. If he leaves, the habit disappears. That is level 1: *it exists, but it is fragile*.

---

## Q24. What is "explicit, internal" (level 2)?

**Say this.**
It means the practice has been written down and is available within the team, such as on a wiki, but nobody above the team has approved it.

**Understand this.**
Now the senior analyst writes a wiki page: "If customer data is involved, email legal." New team members can read it, so it survives staff changes. This is a big step up from level 1. What's still missing is *authority*: the page could be out of date, or wrong, and nobody senior has confirmed it.

---

## Q25. What is "formalised" (level 3)?

**Say this.**
At level 3 the team head, or someone higher, has officially approved the documented practice, so it becomes the team's official policy.

**Understand this.**
Nadia reads the wiki page, fixes a detail, and signs it off: "this is our official process". Now it is not just someone's note but a rule. If an analyst ignores it, that can be raised as a real problem.

---

## Q26. What is "audited" (level 4)?

**Say this.**
At level 4, someone above the team head, for example audit or governance, checks regularly that the practice is followed and that it works, and feeds back improvements.

**Understand this.**
Two key words: **regularly** and **feedback**. A one-off check is not enough. Best practice is at least every two years, and many organisations do it yearly. The feedback closes the loop: *write → approve → check → improve → repeat*. That loop is what keeps a process alive instead of rotting in a folder.

The reason the checker must be above the team head is independence. If Nadia only checked her own team, she would be marking her own homework.

---

## Q27. Is level 4 always the goal? Should every parameter be level 4?

**Say this.**
No. The right level depends on the team's needs and risk. Chasing level 4 everywhere costs time and effort. A sensible approach is to raise the important parameters first.

**Understand this.**
A tiny new team that tries to audit all 45 parameters will drown in paperwork instead of handling incidents. The wise approach is to be honest about where you are, decide which parameters matter most for your constituency, and improve those. Certification baselines (Q40) also set specific required levels, not 4 for everything.

---

## Q28. How do you decide a level when you assess yourself? Is there a method?

**Say this.**
Ask four questions in order: Does it exist at all? Is it written down? Has the team head approved it? Is it regularly audited with feedback? The first "no" tells you the level.

**Understand this.**

```
   Does it exist at all? ---- no ----> Level 0
        | yes
   Is it written down? ------ no ----> Level 1
        | yes
   Approved by team head? --- no ----> Level 2
        | yes
   Regularly audited above
   the team head, with feedback? - no -> Level 3
        | yes
   Level 4
```

Be honest and be strict. If the answer is "sort of", choose the lower level. The model is only useful if it shows the truth.

---

# 5. Specific parameters

You do **not** need all 45. Know the ones below very well, and be able to say "the others work the same way."

## Q29. What is O-1 Mandate and why is it important?

**Say this.**
O-1 is the formal assignment from higher management that gives the team its reason for existence. It matters because without it, the team has no official standing.

**Understand this.**
See Q12. It is the foundation parameter: others, like authority (O-3) and responsibility (O-4), hang from it. If you say one thing: "The mandate is the team's permission slip from top management."

---

## Q30. What is O-8 Incident Classification?

**Say this.**
It is a scheme for categorising incidents, by type (phishing, malware, DDoS) and by severity (low, medium, high), so every incident is treated consistently.

**Understand this.**
Hospitals use triage: a broken toe and a heart attack are not treated in the same order. In security, a classification scheme does the same job. Without it, two analysts might label the same incident differently, report it differently and give it different priority. A shared scheme also lets the team produce meaningful statistics ("we had 30 phishing incidents this month").

---

## Q31. What is O-7 Service Level Description, and why is it a minimum requirement?

**Say this.**
It describes what the team's constituency can expect in terms of response time and quality, such as "we answer urgent reports within an hour". It is one of the eight parameters with a minimum requirement.

**Understand this.**
It is a *promise*. Without it, nobody knows whether to expect help in ten minutes or ten days. The minimum for O-7 is to describe, for example, how fast the team reacts to incoming reports. Important: the promise is the team's own choice, as long as it is clear.

---

## Q32. What is H-2 Staff Resilience?

**Say this.**
It asks whether the team can keep working when people are sick, on holiday or leave. The minimum requirement is at least three members, part-time or full-time.

**Understand this.**
With one person, any absence stops the service. With two, one absence leaves a single person overloaded. Three is the minimum for basic cover. This is the "Rafi on holiday" parameter from Q2.

---

## Q33. What is T-4 Incident Tracking System?

**Say this.**
It is the tool, usually a ticketing system, where each incident is recorded and followed from start to finish.

**Understand this.**
Without it, incidents live in emails and memories. With it, every incident has a ticket showing who owns it, what has been done and what remains. It supports almost everything else: classification, statistics, reporting and learning from past cases.

---

## Q34. What are T-8, T-9, T-10, and how do they relate to P-4, P-5, P-6?

**Say this.**
T-8, T-9 and T-10 are the *tools* for prevention, detection and resolution. P-4, P-5 and P-6 are the *processes* for the same three jobs. Tools are the equipment, processes are the steps.

**Understand this.**

| Job | Tools (T) | Process (P) |
|---|---|---|
| Prevent | T-8 e.g. patching, filtering | P-4 how we decide what to patch and when |
| Detect | T-9 e.g. Wazuh SIEM, Suricata | P-5 how we triage alerts |
| Resolve | T-10 e.g. isolation, cleaning tools | P-6 steps from analysis to closure |

A knife and a recipe. Owning the best SIEM (T-9) does not help if nobody has a procedure for what to do when it alerts (P-5). SIM3 checks both.

---

## Q35. What are the "minimum requirements" in SIM3?

**Say this.**
Eight parameters have a minimum requirement that must be met for the parameter to count at all: O-5, O-7, O-10, H-2, T-5, P-10, P-11 and P-17. For example, H-2 needs at least three team members, and P-11 needs the process to support TLP.

**Understand this.**
These are the basics that any serious team should have. Explain a few:
- **O-5 Service Description**: contact information, service hours and a brief description of what you offer.
- **O-7 Service Level**: a described response time.
- **O-10 Organisational Framework**: a charter that brings O-1 to O-9 together.
- **H-2 Resilience**: three members at least.
- **T-5 Resilient Voice Calls**: a fallback if phone systems fail.
- **P-10 Internet Presence**: standard security mailboxes (like security@) and some web presence.
- **P-11 Secure Information Handling**: supports TLP, the Traffic Light Protocol.
- **P-17 Peer Collaboration**: defines who the peers are and ensures two-way trusted communication with them.

You don't need to memorise all eight. Remember "eight parameters have a basic minimum, for example three people in H-2".

---

## Q36. What is TLP (in P-11)?

**Say this.**
TLP, the Traffic Light Protocol, is a simple labelling system that tells recipients how widely a piece of sensitive information may be shared: for example RED means only the named recipients, while CLEAR (formerly WHITE) means it can be shared freely.

**Understand this.**
When GreenMart's team shares an indicator with a partner, a label such as TLP:AMBER says "share only within your organisation and with those who need to know". It prevents accidental leaks. Colours go from strict to open: RED, AMBER, GREEN, CLEAR (with AMBER+STRICT in newer versions of the protocol).

---

## Q37. What is P-1 Escalation to Governance Level, and why does it matter?

**Say this.**
It is the process for raising serious incidents to the right level of management, so that important decisions are made by those with authority.

**Understand this.**
Some decisions are not the analyst's to make: "Should we shut the online shop for two hours?" costs real money. P-1 defines who is told, when, and how. Together with P-2 (press) and P-3 (legal), it is the "crisis ladder" that should be set up *before* a crisis, because discovering it during an attack is too late.

---

## Q38. What is P-8 Audit and Feedback Process?

**Say this.**
It is how the team itself is assessed and how feedback from those assessments returns to the team to drive improvement.

**Understand this.**
It is the process that *produces* level 4 across the other parameters. It answers: who checks us, how often, and how do the findings change what we do? Interviewers like this parameter because it shows you understand that maturity is a loop and not a one-time paperwork exercise.

---

## Q39. What are O-9 and P-17: why does SIM3 care about cooperation?

**Say this.**
O-9 is about participating in CSIRT systems, such as being a member of an established cooperation. P-17 is about working with peer teams. SIM3 values this because attackers don't stay inside one organisation, so defenders need to share information.

**Understand this.**
An attacker who hits GreenMart may attack other grocery companies next week. If teams warn each other, everybody is safer. This is also where threat-intelligence sharing (OpenCTI, IOCs, TLP) connects to SIM3.

---

## Q40. What are "baselines"? What is a certification baseline?

**Say this.**
A baseline is a set of required levels for particular parameters that a team must reach for a given programme. Examples include Trusted Introducer certification, the ENISA maturity levels (Basic, Intermediate, Advanced, and an Expert level added in 2024), FIRST membership and the CSIRTAmericas framework.

**Understand this.**
The model itself is just the ruler. Each programme decides "to be a member, you need at least level X on parameters Y." That's a baseline. The advantage is that a young team gets a clear target: reach Basic first, then Intermediate, then Advanced, instead of guessing.

If asked for details of a specific baseline, it is fine to say: "I know the general structure, but I'd have to check the exact parameter levels in the official document."

---

# 6. Using the model in practice

## Q41. How would a team actually perform a SIM3 assessment?

**Say this.**
The team goes through the parameters, discusses each, and assigns an honest level 0 to 4 using the definitions. Then it looks at the chart to find weak spots, sets priorities, and plans improvements. Later it repeats the assessment to measure progress.

**Understand this.**
A realistic sequence:

```
 1. Gather the team (and ideally someone senior)
 2. For each parameter, ask the 4 questions from Q28
 3. Record the level and write down the evidence ("wiki page X")
 4. Visualise: radar chart per quadrant
 5. Choose 3 to 5 gaps with the biggest risk
 6. Make an action plan with owners and dates
 7. Repeat in 6-12 months and compare
```

Notice the "evidence" step: a level should be backed by something real, like a document or a record.

---

## Q42. If you joined a team with very low maturity, what would you improve first?

**Say this.**
I would start with the basics that everything else depends on: a mandate and clear responsibilities, a way to track incidents, a basic incident process written down, a classification scheme and enough people to cover absences. Then I would move on to approval, reporting and audit.

**Understand this.**
Explain your *reasoning*, because that is what impresses. For example: "Mandate and responsibility come first because without them nothing else has authority. A tracking system comes next because I can't improve what I don't measure. Then a written detection and resolution process so that quality doesn't depend on one person." Good answers show an order and a reason, not a random list.

A suggested priority list (my suggestion, not an official rule): **O-1, O-2, O-5, O-8, H-2, H-3, T-4, T-9, P-5, P-6, P-8, P-11.**

---

## Q43. Give me an example of improving one parameter from level 1 to level 3.

**Say this.**
Take the escalation process P-1. At level 1 everyone just knows to call the manager. I would write it down with who to call, in what order and for which severities (level 2), then have the team head review and approve it (level 3).

**Understand this.**
Show that you can think in terms of *actions*:
- Level 1 → 2: **write it down** and share it (cheap and fast).
- Level 2 → 3: **get approval** from the team head (short conversation).
- Level 3 → 4: **arrange a regular audit** with feedback (needs support from above).

The first jump is the easiest and gives the biggest immediate gain.

---

## Q44. Does SIM3 apply to a SOC, or only to CSIRTs?

**Say this.**
It was designed for CSIRTs but applies well to SOCs, because both detect, triage and respond to security incidents. Many parameters, like detection tools, incident processes and escalation, match a SOC's daily work directly.

**Understand this.**
A CSIRT and a SOC overlap heavily. A common distinction is that a SOC emphasises continuous monitoring (watching alerts around the clock), while a CSIRT emphasises responding to and coordinating incidents. SIM3 covers both views: T-9/P-5 (detection) lean towards SOC, P-6/P-7 (resolution) lean towards CSIRT.

---

## Q45. What are the limitations or criticisms of SIM3?

**Say this.**
It measures maturity of management and process, not technical effectiveness. A team can score high yet still miss a clever attack. It is also self-assessed unless audited, so results depend on honesty, and 45 parameters can feel heavy for small teams.

**Understand this.**
It's a good sign to be able to criticise a framework. Frame it as: "SIM3 is excellent at telling you whether your *way of working* is dependable, but it must be combined with technical testing, like detection quality checks, to know whether you actually catch threats."

---

## Q46. How does SIM3 differ from ISO 27001 or NIST?

**Say this.**
SIM3 focuses specifically on the maturity of an *incident-handling team*. ISO 27001 is a broader management standard for an organisation's whole information security. NIST SP 800-61 describes *how to handle incidents* (the life cycle), while SIM3 measures how mature the team doing that is.

**Understand this.**
- NIST 800-61: "Here are the steps of incident response". The classic version (Rev. 2) uses four phases: Preparation, Detection and Analysis, Containment/Eradication/Recovery, Post-incident activity. Rev. 3 (April 2025) reorganises incident response around the NIST Cybersecurity Framework 2.0 functions, but the underlying life cycle idea is the same.
- SIM3: "How well-organised, documented and checked is the team that performs those steps?"

They complement each other: NIST tells you what to do; SIM3 checks how mature your doing is.

---

## Q47. Why would a company want to be assessed with SIM3?

**Say this.**
To find weak spots objectively, to justify budget and staff to management with evidence, to meet customer or regulator expectations, and to qualify for programmes such as TI certification or FIRST membership.

**Understand this.**
A security manager asking for more staff gets a better hearing with "our H-2 score is 1; with one person on leave we cannot cover the service" than with "we feel busy". The model turns feelings into evidence.

---

# 7. Connections to the other interview topics

## Q48. How does Wazuh relate to SIM3?

**Say this.**
Wazuh is a tool that can fill the detection toolset parameter, T-9. SIM3 does not require Wazuh. It checks whether a detection capability exists and how mature it is, including the process around it (P-5).

**Understand this.**
Say it with this structure: Wazuh (T-9) detects, the tracking system (T-4) records the incident, the triage process (P-5) says what the analyst does, and the classification scheme (O-8) labels it. A mature team has all four pieces, not just the tool.

---

## Q49. How does Suricata relate to SIM3?

**Say this.**
Suricata is a network intrusion detection system, so it is another example of a detection tool (T-9) and can also act as prevention if used in IPS mode (T-8).

**Understand this.**
Same logic as Wazuh: the tool is just one parameter's content. SIM3 asks whether you also have the process around it.

---

## Q50. How do OpenCTI and TLP relate to SIM3?

**Say this.**
OpenCTI is a threat intelligence platform. It supports the information sources parameters (T-2 and P-12) and the peer collaboration and outreach processes (P-17, P-13). TLP, required in P-11, labels how shared intelligence may be distributed.

**Understand this.**
Threat intelligence is information about attackers' behaviour and indicators. A mature team collects it from known sources (T-2), has a process for adding or removing sources (P-12), shares it with peers (P-17) and labels it safely with TLP (P-11).

---

## Q51. How does Tracecat (SOAR) relate to SIM3?

**Say this.**
Tracecat automates incident response workflows, so it supports the resolution toolset (T-10) and helps make the resolution processes (P-6, P-7) consistent and repeatable.

**Understand this.**
SOAR (Security Orchestration, Automation and Response) turns written procedures into automatic workflows. It is a good example of moving from "written down" (level 2) towards "consistent and reliable". But the process still needs approval (level 3) and checks (level 4): automation doesn't replace governance.

---

# 8. Tricky and "gotcha" questions

## Q52. "You say you know SIM3. Have you actually used it?"

**Say this (honest).**
I haven't assessed a real team, but I've studied the model in depth and I explored the open online self-assessment tool. I can explain the structure, the levels and how I would apply it.

**Understand this.**
Never claim experience you don't have. Interviewers for junior roles value honesty plus clear understanding far more than inflated claims. Then redirect to what you do know: "For example, I can walk you through how a phishing incident touches all four quadrants."

---

## Q53. "Which parameter do you think is the most important?"

**Say this.**
There's no single answer, but I would argue the mandate (O-1), because without official backing the team cannot act with authority. Closely followed by incident tracking (T-4) and the core incident processes (P-5, P-6).

**Understand this.**
They want to see reasoning, so give a reason and stay open: "It depends on the team's maturity. For a brand-new team it's the mandate and basic processes; for an established team it may be audit and feedback (P-8)."

---

## Q54. "Can a team have a high-maturity process but poor tools?"

**Say this.**
Yes. SIM3 measures each parameter separately, so a team can have excellent written processes with weak tools, or the other way round. The radar chart shows exactly that imbalance.

**Understand this.**
This is why the model is split into quadrants. Tool-heavy teams often have low scores in processes and people; process-heavy teams may lack tooling. The best result is balance.

---

## Q55. "If a SIEM raises an alert at 2 a.m., which SIM3 parameters are involved?"

**Say this.**
Quite a few: detection tools (T-9), the detection and triage process (P-5), classification (O-8), the tracking system (T-4), the promised service level (O-7), resolution processes (P-6, P-7), escalation if severe (P-1), and staff availability and resilience (H-2).

**Understand this.**
This question tests whether you can *connect theory to a real situation*. Use the Q20 diagram in your head and tell it as a story: alert → classify → ticket → triage → resolve → escalate if needed → learn.

---

## Q56. "What's the difference between level 3 and level 4?"

**Say this.**
Level 3 means the team head approved it. Level 4 means it is regularly audited by a governance level above the team head, with feedback. Approval says "this is the rule"; audit says "and we verified that you actually follow it and it works."

**Understand this.**
A writing analogy: level 3 is when the editor approves the style guide; level 4 is when an external reviewer checks every year that articles really follow the guide and reports what to improve.

---

## Q57. "Why 45 parameters? Isn't that too many?"

**Say this.**
The parameters cover everything an incident-handling team needs: organisation, people, tools and processes. Many are small and quick to assess, and not all matter equally at every stage. Teams focus first on the minimum and baseline parameters.

**Understand this.**
Also mention that the model grew from 44 to 45 when a Public Media Policy parameter (O-6) was added, which shows it evolves with community experience. And that the radar chart makes 45 numbers easy to read at a glance.

---

# 9. Full mock answers

## "Explain SIM3 in 30 seconds."

> SIM3 is the Security Incident Management Maturity Model. It measures how mature an incident-handling team is. It has 45 parameters in four quadrants: Organisation, Human, Tools and Processes. Each parameter is scored from level 0, not available, up to level 4, audited. The result is a profile of strengths and weaknesses, not one single score, so a team can see exactly what to improve first.

## "Explain SIM3 in 2 minutes."

> SIM3 stands for Security Incident Management Maturity Model. It was created for CSIRTs and is maintained by the Open CSIRT Foundation, but it also fits SOC teams.
>
> The core idea is that good incident handling must be dependable, not dependent on one skilled person. So SIM3 splits the work of a team into 45 parameters, grouped into four quadrants. Organisation covers the team's mandate, authority and service promises. Human covers staff, skills and training. Tools covers the systems used to detect, track and resolve incidents. Processes, the largest quadrant, covers the actual procedures: detection, resolution, escalation, reporting and so on.
>
> Each parameter is rated from 0 to 4. Zero means it doesn't exist. One means it's done informally. Two means it's written down internally, for example on a wiki. Three means the team head has formally approved it. Four means it's regularly audited by someone above the team head, with feedback.
>
> The result is shown per parameter, usually as a radar chart, and not as a single score, because a single score would hide weak spots. A team uses the picture to prioritise improvements, repeats the assessment later, and can also use it to meet baselines like those for certification or FIRST membership.
>
> To make it concrete: when a phishing alert arrives, the tool that detects it, the process to triage it, the classification scheme, the ticketing system, the skilled analyst and the authority to block the sender are all different SIM3 parameters. A mature team has every one of them covered, written down, approved and checked.

## "Walk me through SIM3 with an example."

> Imagine an online grocery company with a five-person security team. A staff member reports a phishing email. Because the team has a **mandate (O-1)** and is **responsible (O-4)** for incidents, it acts. It **classifies (O-8)** the report as medium-severity phishing and the promised **response time (O-7)** starts. A ticket opens in the **tracking system (T-4)**. A trained analyst follows the **detection (P-5)** and **resolution (P-6)** processes, plus the extra phishing steps in **specific incident processes (P-7)**. With **authority (O-3)** they block the sender and reset passwords. If customer data may be affected, the **escalation processes (P-1, P-3)** tell them who to inform. Afterwards they improve filters (**P-4**) and report the numbers (**P-14**). SIM3 checks that each of those pieces exists and how mature it is.

---

# 10. Last-minute checklist

Say each of these out loud in English without looking:

- [ ] SIM3 = Security Incident Management Maturity Model, measures how mature an incident team is.
- [ ] 45 parameters in 4 quadrants: **O**rganisation 11, **H**uman 7, **T**ools 10, **P**rocesses 17.
- [ ] Levels 0 to 4: not available, implicit, explicit internal, formalised (team head), audited (above team head, regular, with feedback).
- [ ] No overall score; per-parameter results, shown as a radar chart.
- [ ] Team = the security/incident team. Team head = its manager. Constituency = who it serves. Mandate = official assignment. Wiki = internal documentation page.
- [ ] Authority (allowed to do) vs Responsibility (expected to do).
- [ ] Tools (T-8/9/10) vs Processes (P-4/5/6) for prevent / detect / resolve.
- [ ] 8 parameters have minimum requirements (e.g. H-2 needs 3 people, P-11 needs TLP).
- [ ] Baselines: TI certification, ENISA, FIRST, CSIRTAmericas.
- [ ] v1 = 44 parameters; v2 interim (2023) = 45 (added O-6 Public Media Policy); a full v2 was expected in 2026.
- [ ] Wazuh/Suricata = T-9 examples; OpenCTI = T-2/P-12/P-17; Tracecat = T-10/P-6.
- [ ] One incident story (phishing) that touches all four quadrants.
- [ ] Be honest: "I studied it and explored the tool, I haven't assessed a real team."

**If you freeze in the interview:** go back to the report-card idea. *"SIM3 is a report card for a security team, with 45 subjects and marks from 0 to 4."* Then add one sentence per quadrant. That alone is already a good answer.
