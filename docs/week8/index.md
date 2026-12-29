# Week 8 – Governance, the red/blue capstone and the final project

In Week 8 students test their systems against a live red team, then assemble seven weeks of evidence into one plan and defend it to two audiences. There is no new lab. CLO 8, integrating CLOs 1–7.


## Discussion (20 pts)

The primary post is due Thursday at 11:59 p.m. Pacific; two replies by Sunday.

**Prompt.** You have budget for one of three things next year: a second detection engineer, a developer security champions program, or a commercial tool that replaces your open-source pipeline scanners. Choose one for the case-study retailer and defend it to the CFO in plain language, with one metric that would prove you right in 12 months. Use your capstone results as evidence, and close with the one skill you need to develop to lead such a program.

**What a full-marks post does**

- Makes a clear choice and defends it in business terms a CFO would accept, not just technical ones.
- Uses the capstone result as evidence: a gap the exercise exposed that this investment would close.
- Names one concrete metric that would show the investment paid off in 12 months.
- Reflects honestly on one leadership skill to develop, tied to running this kind of program.
- Cites at least one primary source beyond Anderson, in APA 7, in at least 200 words.
- Replies to two classmates (50 words or more each), engaging with their choice and metric.

## Capstone: red team versus blue team

The capstone runs live in the second half of the Week 8 session and is graded within the final project. It counts as Week 8 participation (20 pts) and feeds the final plan's detection and residual-risk sections.

### How it runs

The class forms four teams of three or four. Two engagements run in parallel; teams then swap roles, so every student plays red once and blue once. Each round is 60 minutes, followed by a 30-minute joint debrief.

![Week 8 capstone red and blue round timeline](week8_capstone_red_blue_round_timeline.png)

### Targets

Twenty-four hours before the session, the instructor randomly picks one member's cluster per blue team and restores it from that student's pre-capstone snapshot. Everyone keeps their own cluster ready, since anyone's could be chosen.

### Red team

- **Starting point:** the public URL, one low-privilege shop account, and a shell in a pod in the shop namespace, simulating a compromised dependency.
- **Objectives:** read mock customer records in Postgres, steal a service-account token, persist or escalate in the cluster, and exfiltrate data.
- **Tools:** Caldera or Atomic Red Team, plus manual technique.
- **Evidence:** every action is logged with a timestamp and its ATT&CK technique.

### Blue team

- **Defend** the assigned cluster using only the controls built in Labs 3–7, the Lab 6 detections, the dashboards and the runbooks.
- **Rules:** policies may change during the round; no new tooling may be installed.
- **Measured on:** time to detect, time to contain, and detection coverage.

### Out of scope

Denial of service, the CloudStack host and its API, the bastion, the class services, and any cluster not assigned as a target. Rules of engagement are re-signed before the session.

### Scoring

| Side | Scored on |
| --- | --- |
| Red | Objectives reached, and time to reach each |
| Blue | Time to detect, time to contain, and detection coverage |

The debrief reconciles the red team's timeline against the blue team's alerts to find the gaps: what red did that blue never saw.

### Cannot attend live

Within 48 hours, replay the red team's recorded Caldera operation against your own cluster and reconcile it against your alerts, for the same participation points.

### After-action note

Within 48 hours, each student writes a one-page after-action note: what their side did, what worked, what the other side did that they missed, and the two highest-priority fixes. It becomes the capstone section of the final plan.

### Capstone participation rubric (20 pts)

| Criterion | Points |
| --- | --- |
| Active role in both rounds, or a completed asynchronous replay | 10 |
| Actions or alerts logged with timestamps and ATT&CK techniques | 6 |
| Contribution to the joint debrief | 4 |

## Final Project: Comprehensive Software and Systems Security Plan and Presentation (140 pts)

**Due Sunday of Week 8, 11:59 p.m. Pacific. CLO 8, integrating CLOs 1–7.**

The plan covers your own system as built across Labs 1–7 and tested in the capstone. Assemble it from `SECURITY-PLAN.md`, which you have extended since Week 2. This is the capstone deliverable of the course; write it in your own words from your own evidence, and disclose any AI use.

### Part A – Written plan (90 pts, 8–10 pages plus evidence appendix, APA 7)

Required sections:

- **Executive summary**: one page, no jargon, top three risks and the ask.
- **System architecture and threat model summary**: the design and the top risks from your Lab 2 register.
- **Software lifecycle controls**: mapped to SSDF and OWASP SAMM.
- **IAM model and network defense**: your identity design and your Zero Trust segmentation.
- **Monitoring and incident detection**: with the coverage results from Lab 6.
- **DevSecOps automation and supply chain integrity**: the pipeline, signing and admission control.
- **Governance and compliance**: control mapping to NIST CSF 2.0 and ISO/IEC 27001:2022 Annex A.
- **Residual risk register with owners, and a 12-month improvement roadmap with metrics.**
- **Capstone findings** (20 of the 90 points): your after-action note, the reconciled timeline, and the changes the exercise drove.
- **Appendix**: a link to repository evidence for every claim.

### Part B – Presentation and defense (50 pts, 10–12 slides)

- A 12-minute presentation in two parts: 4 minutes to an executive audience (risk, cost, decision needed) and 8 minutes to a technical audience (architecture, evidence, trade-offs).
- Then 5 minutes of questions from the instructor and two assigned peer reviewers. Students who present by recording answer written questions within 48 hours.
- Submit both parts to the LMS.

### Grading rubric (140 pts)

| Criterion | Points | Full marks look like |
| --- | --- | --- |
| Architecture, threat model and lifecycle controls | 20 | The design is sound and mapped to SSDF and SAMM |
| IAM, network defense and supply-chain integrity | 20 | Controls across Labs 3, 5 and 7 are integrated and justified |
| Monitoring and detection | 12 | Lab 6 coverage results are used; gaps are acknowledged |
| Governance and compliance mapping | 12 | Controls map cleanly to CSF 2.0 and ISO/IEC 27001 Annex A |
| Residual risk and roadmap | 6 | Prioritized, with owners and metrics |
| Capstone findings | 20 | The after-action note and reconciled timeline drive concrete changes |
| Evidence appendix | 10 | Every claim links to committed evidence |
| Part B: executive communication | 12 | Four minutes land the risk, cost and decision in plain language |
| Part B: technical depth and defense | 20 | Eight minutes show the evidence; answers hold up under questions |
| Professional writing and APA 7 | 8 | Clear, well-cited, within the page limit |

### Common deductions

- A plan that describes controls but never maps them to the governance frameworks.
- A capstone section that narrates the exercise without drawing changes from it.
- Claims with no appendix evidence.
- A Part B that describes the system but cannot defend a trade-off under questions.

## Instructor notes

Week 8 is logistics-heavy: a live exercise, an asynchronous alternative, and presentations with peer review. Rehearse the capstone end to end on the cloud before term, including the gateway and the snapshot restore.

### Capstone setup

| Item | Detail |
| --- | --- |
| Range | A shared-project VM with Caldera and an attack box, started for Week 8 only |
| Gateway | The instructor-controlled external path; open red-to-target routes only for the assigned ranges during a round |
| Snapshots | Confirm every student took a pre-capstone snapshot; restore the chosen one per blue team 24 hours ahead |
| Scope enforcement | Security-group changes scripted, so red reaches only its assigned target and nothing else |
| Scoring sheet | One row per objective with a timestamp; a timeline-reconciliation template for the debrief |

### Scheduling

- The diagram assumes two parallel engagements and a swap, finishing in about three hours. With more than four teams, run additional parallel pairs, not more rounds.
- Online students who cannot attend get the recorded Caldera operation to replay within 48 hours. Prepare that recording from your dry run.
- Presentations can be live in a later slot or recorded. For recordings, collect written questions from the instructor and two peer reviewers and require answers within 48 hours.


### End-of-term checklist

- Pre-capstone snapshots confirmed for every student
- Range VM, Caldera, attack box and gateway tested end to end
- Red/blue teams, target ranges and the scoring sheet assigned
- Recorded Caldera operation prepared for the asynchronous option
- Presentation slots or recording instructions sent, with peer-reviewer assignments
- Final-project and capstone rubrics loaded in the LMS
- Student clusters and the capstone range scheduled for teardown after grading, keeping only what you need for appeals

### Problems to expect

- A student with no usable snapshot: keep a known-good reference cluster as a fallback target so their blue team can still play.
- The gateway opening too much: test that red cannot reach an unassigned cluster before the first round.
- Presentations overrunning: hold the 4-and-8-minute split firmly; it is part of the executive-communication grade.
- Capstone evidence folded into the plan at the last minute: remind students the after-action note is due within 48 hours, well before the plan.