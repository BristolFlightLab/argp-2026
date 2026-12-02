---
title: "AENGM0074 Group Project in Aerial Robotics: Project Handbook 2026–27"
subtitle: "Release 0.1 (draft) · 2 December 2026"
---

# AENGM0074 Group Project in Aerial Robotics

**Project Handbook 2026–27 · Release 0.2 (draft) · 2 December 2026**

This handbook is a live document. Amendments will be issued in response to discussion between Companies and the Flight Lab team, and logged in the release table at the end. The latest version will be published in the project resources repository, `BristolFlightLab/argp-2026` on GitHub.

## 1. Overview

This year the project brief is **open**. Each student team ("Company") proposes its own aerial robotics project, building on the skills its members bring: computer vision and AI, RF sensing, embedded systems, mechanical design, operations, and more.

Every project is framed around a **client**: an organisation with a real need that your system could meet. Your client might be:

- an **industry** user, such as an inspection, energy, agriculture, or survey company,
- a **government** body or public service, such as a fire and rescue service, local authority, or environmental regulator,
- an **NGO** or charity, such as a search and rescue team or a conservation trust,
- a **research group**, at Bristol or elsewhere,
- **your own start-up**, with a credible customer in mind.

Where possible, talk to a real person in that kind of organisation: to capture requirements before G1, to test your thinking, and as a guest at Demo Day. The Flight Lab team can help with introductions. Where that isn't possible, the Flight Lab team will act as a proxy client.

The **Flight Lab team** plays a separate role, as operator and approving authority: we hold the Operator ID, run the gates, review your designs, and authorise your flights.

What is fixed, and published before any project is chosen, is:

- the **common requirements** every project meets (§4),
- the **gates** every project passes through, with their checklists (§6 and §8),
- the **deliverables** and **assessment rubrics** (§9 and §10).

What varies is your mission, your system, and your project requirements. You are assessed on how well you capture, design for, and verify **your own** requirements, not on how difficult your project is.

## 2. Timeline at a glance

All sessions are Wednesdays, 2h, in person. Week numbers follow the [University calendar](https://www.bristol.ac.uk/university/dates/calendar/).

| Week | Date | Location | Session | Gate or deliverable |
|---|---|---|---|---|
| 11 | 2 Dec | QB | Ideation, team formation, project canvas | **G0** canvas and draft charter submitted |
| — | by 11 Dec | — | Flight Lab feedback on canvases | **G0** decision |
| 12 | 9 Dec | — | Revision week: no session | |
| 13 | 20 Jan | QB | Requirements and stakeholders | |
| 14 | 27 Jan | QB | Requirements agreement | **G1** Requirements Agreement |
| 15 | 3 Feb | QB | Architecture and interfaces | |
| 16 | 10 Feb | QB | Architecture review | **G2** Architecture Review |
| 17 | 17 Feb | QB | Preliminary Design Review and Flight Readiness Review | **G3** PDR + FRR |
| 18 | 24 Feb | — | Reading week: no session | |
| 19 | 3 Mar | Fenswood | Test day 1 | Ladder sign-offs |
| 20 | 10 Mar | Fenswood | Test day 2 | Ladder sign-offs |
| 21 | 17 Mar | Fenswood | Test day 3 | Ladder sign-offs; **G4** Demo Scope Freeze |
| — | 24 Mar – 9 Apr | — | Spring vacation | |
| 22 | 14 Apr | Fenswood | Demo Day: showcase and Final Design Review, with invited clients | Showcase |
| 23 | Thu 22 Apr | — | Submission | **D1** Group paper, **D2** Individual reflection |

Dates are subject to weather- and logistics-dependent change. If a test day is lost to weather, the Flight Lab team will decide how the campaign is adjusted. Plan so that your Threshold does not depend on all three days.

**You have three test days.** Plan your test campaign around that number. Demo Day is a showcase, not a test day: you demonstrate what you achieved by the end of test day 3 (see G4).

## 3. Teams, platforms, and equipment

### Teams

The cohort is 11 students and there are three Holybro X650 platforms. Teams of three to six are possible, so two or three Companies. You decide the split, with the Flight Lab team's agreement at G0. With two Companies, the third aircraft is available as a spare or for shared use, by agreement, and additional Flight Lab platforms may be discussed. Collaboration between Companies (a shared ground station, shared datasets, a joint mission) is welcome and should be agreed at G1.

### Research Drone Platform

Each platform is provided assembled and flight-tested:

- Holybro X650 frame,
- CubePilot flight controller running ArduPilot,
- Raspberry Pi 5 companion computer, integrated with the flight controller,
- Raspberry Pi global shutter camera,
- RC transmitter and receiver, and telemetry radio.

Specification links will be published in the project resources repository, `BristolFlightLab/argp-2026` on GitHub. Part of your job is to read these specifications and evaluate what they mean for your design: for example, the payload mass and power available, and what that leaves for your additions.

NVIDIA Jetson Orin Nano companion computers **may** become available during the project. Plan a project that works on the Raspberry Pi 5. If a Jetson becomes available, it belongs in your Going further scope (§5).

Platforms may be modified or augmented only with the Flight Lab team's prior approval (G2). Every platform is returned to its original state after Demo Day.

### Access

Platforms will be available for independent development in QB between sessions, through a booking and sign-out process to be published in the project resources repository. **Propellers stay off indoors**, always. Batteries are charged, stored, and transported only in line with Flight Lab procedures.

## 4. Common requirements

Every project meets these requirements. They come from the University of Bristol's Operator ID and Flight Lab operations manual, from the UK CAA Open category subcategory A3, and from the Fenswood site. Coordinates of the areas below are in `AENGM0074.kml`, published in the project resources repository. The areas are not marked on the ground.

| ID | Requirement |
|--|------------------|
| CR01 | The aircraft shall fly only within the **Flight Area**. An automatic geofence is required. |
| CR02 | The aircraft shall take off and land within 5 m of the designated **Take-Off Location** (TOL), unless another location is agreed at G2. |
| CR03 | The aircraft shall not exceed 50 m above TOL ground level. |
| CR04 | All flights shall be within visual line of sight (VLOS), under the University's Operator ID, within Open category A3, and in line with the Flight Lab operations manual. |
| CR05 | Only one aircraft shall be airborne at a time unless otherwise agreed with the Flight Lab team. |
| CR06 | Every interface (RC, ground station, and any others) shall provide **Return to Home** (RTH) and **motor cut-off** commands, and appropriate failsafes for loss of RC, loss of telemetry, low battery, and geofence breach, and, where a companion computer commands the aircraft, loss of the companion computer. |
| CR07 | Each Company shall nominate a **Company Pilot** holding a CAA Flyer ID. The Company Pilot is supervised by a **Flight Lab Safety Pilot**, who has ultimate responsibility and absolute authority over all flight operations. |
| CR08 | Any modification to the platform, including its mass, power, wiring, or mounting, shall be approved by the Flight Lab team before flight (G2), and the aircraft shall remain within its specified limits. |
| CR09 | Any radio transmission added to the platform shall be in a licence-exempt band permitted for airborne use, within Ofcom power limits, and shall not interfere with the RC, telemetry, or GNSS links. Receive-only systems are preferred. |
| CR10 | Personal data captured in flight, such as imagery of people or vehicles, shall be managed in line with University data protection guidance. Minimise it, and do not publish identifiable data. |
| CR11 | All software and flight logs shall be delivered in a public GitHub repository, excluding personal data, linked from the group paper. Use the MIT licence unless a dependency's licence requires otherwise. |

Teams should report any excursion from the Flight Area verbally at the time and in their post-flight records. Flight logs may be examined to verify compliance.

The KML file also contains areas used in previous years' missions, including a simulated Site of Special Scientific Interest (SSSI) and a survey area. These aren't constraints this year. Your project may define simulated areas like these, such as a no-fly zone or a search area, as project requirements if they suit your client's scenario.

## 5. Project requirements and scope

### Project requirements

Each Company writes its own **project requirements** (PR01, PR02, and so on), agreed with your client, or proxy client, and reviewed by the Flight Lab team at G1. A good project requirement:

- is traceable to a need of your client or another stakeholder,
- is verifiable, with a stated **verification method**: inspection, analysis, simulation, ground test, or flight test,
- states what evidence will show it has been met.

You will keep these in a **requirements verification matrix** that you update through the project and submit in your technical file (§9).

### Scope levels

Projects rarely go exactly to plan, and you have three test days. Define your project at three scope levels, borrowing from defence and aerospace practice, where requirements carry a *threshold* value (the level the system is committed to reach) and an *objective* value (the level it aims for):

| Scope level | Meaning |
|----|------------|
| **Threshold (MVP)** | The minimum viable product: what your Company commits to demonstrating, on the Raspberry Pi 5. Plan to show it in flight within the test campaign, with a SITL demonstration of the same capability as the backup if flights are lost to weather or hardware. |
| **Objective** | The full capability you are aiming for. |
| **Going further** | Opportunities if time, results, or hardware allow, such as moving to a Jetson, or more autonomy. |

Each project requirement can carry values at more than one level. You will choose which level you demonstrate at G4, based on what you have achieved.

### Modelling, simulation, and offline evaluation

The unit description expects modelling and simulation. Every Company uses software-in-the-loop (SITL) simulation before flight, and every project should be able to evaluate its system offline, for example by replaying flight logs or running detection on recorded imagery. Think early about what data you need from the air, and when you need it.

## 6. Gates

Every project passes through the same five gates. A gate is a short, structured conversation between your Company and the Flight Lab team, using the checklist in §8. The outcome of each gate is one of:

- **Approved:** proceed.
- **Approved with actions:** proceed, and close the listed actions by an agreed date.
- **Not yet:** revise and return, usually within a week.

Gates are formative: they do not carry marks themselves, and a "Not yet" does not affect your marks. Your gate records, including the actions and how you closed them, go into your technical file, where they are strong evidence for the summative rubric.

```
 G0 Concept ──▶ G1 Requirements ──▶ G2 Architecture ──▶ G3 PDR + FRR ──▶ Test ladder ──▶ G4 Demo Scope Freeze ──▶ Demo Day
   wk 11           wk 14               wk 16              wk 17          wk 19–21          wk 21                wk 22
```

| Gate | When | Format | Question it answers |
|---|---|---|---|
| **G0 Concept Approval** | wk 11, decision by 11 Dec | One-page project canvas and draft team charter | Is this a viable, safe, assessable project for this team? |
| **G1 Requirements Agreement** | wk 14 | Requirements document and verification matrix, 15 min discussion | Do we agree what the system will do, and how we will know? |
| **G2 Architecture Review** | wk 16 | Architecture pack, 20 min review with the Flight Lab team | Will this design meet the requirements, safely, on this platform? |
| **G3 PDR + FRR** | wk 17 | PDR: 15 min presentation + 10 min questions, in session. FRR: checklist review at the bench, by appointment in wk 17 | Is the plan credible, and is the aircraft ready to fly? |
| **G4 Demo Scope Freeze** | End of test day 3 | One-page demo scope statement | What exactly will we show on Demo Day, backed by what evidence? |

### The test ladder

Between G3 and G4, flight testing follows a **test ladder**. Each rung has entry criteria, and the Flight Lab Safety Pilot signs off each rung before you climb to the next. You may not skip rungs, but you may sign off several rungs on the same day, and a well-prepared team should. Not every project needs every rung: a project whose companion computer never commands the aircraft skips L5.

The FRR clears your aircraft in its **baseline configuration** for L2 and L3. A payload modification needs its own L0 bench sign-off before the rung that first uses it. Flight Lab staff sign off L0 and L1; the Safety Pilot signs off L2 to L6.

| Rung | Name | Where | Entry criteria | Exit criteria (signed off) |
|---|---|---|---|---|
| **L0** | Bench | QB, props off | G2 approved; modifications fitted | Mass and centre of gravity measured and within limits; all links working; every failsafe triggered on the bench; RTH and motor cut-off work from every interface |
| **L1** | Simulation | Desk | Mission and companion software ready | Threshold flight profile flown in SITL, including at least one injected failure (link loss, geofence breach, companion crash), with logs |
| **L2** | Manual shakedown | Fenswood | FRR approved; L0 and L1 complete | Stable manual hover and circuit; RTH demonstrated; Company Pilot current on the platform; log reviewed for vibration, power, and GNSS health |
| **L3** | Automatic flight | Fenswood | L2 | Waypoint mission flown in Auto; geofence response verified against an inner test fence well inside the Flight Area |
| **L4** | Companion passive | Fenswood | L3 | Companion computer runs and records in flight without commanding the aircraft; data retrieved and checked |
| **L5** | Companion in control, limited authority | Fenswood | L4; test box agreed | Companion commands the aircraft (e.g. Guided mode) inside an agreed test box; pilot takeover demonstrated |
| **L6** | Integrated mission | Fenswood | L5, or L4 for passive projects | End-to-end mission flown to a test card |

Every flight is flown to a **flight test card** (§7). Draft cards for test day 1 are reviewed at G3.

## 7. Flight testing

### Flight test cards

**Every flight needs a complete flight test card**, including aborted flights and reflies. Use the template `AENGM0074-flight-test-card.docx`; a worked example is in Appendix A. Sections 1–7 are completed before the flight, and 8–10 after it.

| Section | Contents |
|----|------------|
| 1 Identification | Card ID, date, Company, test day, aircraft, card version |
| 2 Crew | Initials of the Test Coordinator, Student Pilot, Supervising Pilot, Ground station operators 1 and 2, and any observers |
| 3 Objective | Ladder rung and entry evidence, requirements addressed, objective, pass criteria, abort criteria |
| 4 Configuration | Software tag, parameter file, payload and modifications, take-off mass, battery IDs, geofence |
| 5 Conditions and risks | Wind, temperature, visibility, precipitation, GNSS, airspace and site check; flight-specific hazards and mitigations |
| 6 Pre-flight checklist | Stage 1 in the lab, stage 2 at the runway, ending in the Supervising Pilot's "Go" |
| 7 Flight plan | Test points in order: mode, manoeuvre, altitude, time, data to record |
| 8 Flight notes | Arm, take-off, landing, and disarm times; flight time; maximum altitude; notes by test point; anomalies or occurrences |
| 9 Post-flight checklist | Stage 1 at the runway; stage 2 in the lab, including offloading data and updating personal flight logs |
| 10 Outcome | Success, Partial, or Refly; pass criteria met; rung signed off; lessons and actions; next card; initials |

**Card IDs** take the form *Company code – test day – flight number*, for example `HA-D1-03` for Hedgerow Analytics' third flight on test day 1.

**Crew roles.** Each role is held by one person per flight. Roles rotate across flights so that everyone gains experience. In a Company of three, one person may hold two roles, other than Student Pilot, if the Supervising Pilot agrees: for example, the Test Coordinator may also operate the companion ground station on a flight where the companion computer isn't running.

| Role | Responsibility |
|----|------------|
| **Test Coordinator** | Owns the card; runs the briefing, the checklists, and the timeline; keeps the flight notes |
| **Student Pilot** | Flies the aircraft. The Company Pilot or deputy (CR07) |
| **Supervising Pilot** | Flight Lab Safety Pilot; ultimate authority; gives "Go"; signs off rungs |
| **Ground station operator 1** | Flight controller ground station: mission upload, mode changes, telemetry, and failsafe watch |
| **Ground station operator 2** | Companion computer and payload: status, data capture, and any project interface |

**Outcomes.** *Success*: pass criteria met. *Partial*: some test points completed, or criteria partly met. *Refly*: the flight is to be repeated, because it was aborted or its data is unusable.

### Flight log summary

Keep a **flight log summary** through the campaign, using the template `AENGM0074-flight-log-summary.docx`: one row per flight, with card ID, date, test day, rung, objective, pilot, times, flight time, outcome, requirements evidenced, and notes. A worked example is in Appendix B.

### Shape of a test day

All three test days follow the same shape, so that you can plan your cards around it.

| Time | Where | What |
|---|---|---|
| 09:00 | Lab | Lab opens. Collect aircraft and batteries. Pre-flight stage 1 for your first cards; the Supervising Pilot reviews them. |
| 09:30 | Runway | Runway opens. Site set-up and daily safety brief for all Companies. Pre-flight stage 2. |
| 09:45–12:15 | Runway | Flight slots, in rotation |
| 12:15–12:45 | — | Lunch. Runway paused: no flying. |
| 12:45–14:45 | Runway | Flight slots, in rotation. Last take-off in time to land by 14:45. |
| 14:45–15:00 | Runway | Post-flight stage 1 for the last flights. Pack down. Runway closes at 15:00. |
| 15:00–15:30 | Lab | Post-flight stage 2: offload and back up data, batteries to storage charge, aircraft signed in, cards completed. Lab closes at 15:30. |
| 15:30–16:00 | Lab | Debrief: each Company gives a short plus/delta and its plan for the next test day. |
| 16:00 | — | Everyone off site. This is a hard stop. |

**Flight slots** are 30 minutes long and rotate between Companies, because only one aircraft is airborne at a time (CR05). That gives nine slots a day, about three per Company. A slot covers pre-flight stage 2, the flight, and post-flight stage 1, so it fits one flight to a card, or two short ones. While another Company flies, use the time to turn your aircraft round, check your data, and prepare your next card. The slot order is agreed at the previous debrief; a Company that isn't ready passes its slot to the next one that is.

## 8. Gate checklists

The Flight Lab team uses these checklists at each gate. They are published so that you know what we will ask. Bring the evidence; don't just tell us it exists.

### G0 Concept Approval

- [ ] Client identified (industry, government, NGO, research group, or own start-up), with their need, and who could be consulted or invited to Demo Day.
- [ ] Problem statement is clear, from the client's point of view.
- [ ] Concept is achievable with the Research Drone Platform, at Fenswood, under the common requirements.
- [ ] Threshold (MVP), Objective, and Going further scopes are sketched, and the Threshold is plausible in three test days.
- [ ] Team skills map onto the work; gaps are identified.
- [ ] No obvious safety, regulatory, ethical, or legal blocker (e.g. RF transmission, personal data, flight near people).
- [ ] Hardware needs beyond the platform are identified.
- [ ] Team composition and aircraft allocation agreed.
- [ ] Draft team charter: roles, ways of working, and how decisions are made.

### G1 Requirements Agreement

- [ ] Client and other stakeholders identified, and how their needs were captured is described (including any client conversations).
- [ ] Every project requirement is verifiable, with a verification method and expected evidence.
- [ ] Project requirements are traced to client and stakeholder needs, and do not conflict with the common requirements.
- [ ] Requirements are tagged Threshold, Objective, or Going further.
- [ ] Initial STEEPLE scan identifies the context issues that shape requirements.
- [ ] Any collaboration with another Company, or sharing of an aircraft, is agreed.
- [ ] Team charter updated: roles, Company Pilot and deputy, ways of working, and decision making.

### G2 Architecture Review

- [ ] System architecture shows the hardware, software, and data flow, including every link between aircraft, companion computer, and ground.
- [ ] **Communications and software architecture** reviewed with the Flight Lab team: which component commands the aircraft, by which protocol, at what rate, and what happens when each link fails.
- [ ] Conversation held on **scaling and portability**: how the architecture would move from proof of concept on the Pi 5 to more capable hardware, and what the team has chosen to do about it.
- [ ] Mass, power, and centre of gravity budget against the platform specification.
- [ ] Every modification described, with mounting, wiring, and a removal plan; approved or actioned.
- [ ] RF and data protection issues addressed (CR09, CR10).
- [ ] Failsafe design covers CR06 for every interface.
- [ ] SITL environment running.
- [ ] Each requirement mapped to the architecture element that satisfies it.

### G3 Preliminary Design Review

- [ ] Planned system meets each requirement, or the gap and its plan are stated.
- [ ] Progress so far is shown with evidence (SITL runs, bench tests, offline results).
- [ ] Test campaign plan across three test days, mapped to ladder rungs, with draft test cards.
- [ ] Plan states what data will be captured to verify each requirement.
- [ ] Risk register covers technical, schedule, and operational risks, with owners and mitigations.
- [ ] Project plan (e.g. Gantt chart) from now to submission, with contingency.
- [ ] Plus/delta review of team working so far.
- [ ] Every member presents.

### G3 Flight Readiness Review

- [ ] G2 actions closed.
- [ ] L0 (bench) and L1 (simulation) rungs signed off for the baseline configuration.
- [ ] Mass and centre of gravity within limits, measured on the configured aircraft.
- [ ] Geofence configured to the Flight Area, and to any exclusion zones in your project requirements, and checked in SITL.
- [ ] Failsafes configured and tested on the bench; parameters recorded.
- [ ] Company Pilot and deputy nominated, each holding a Flyer ID.
- [ ] Test cards for test day 1 written and reviewed.
- [ ] Pre-flight and post-flight checklists ready, in line with the operations manual.
- [ ] Software versioned; flight configuration tagged in the repository.
- [ ] Flight-day roles assigned: pilot, ground station operator, observer, logger.

### Test ladder sign-off (each rung, each flight day)

- [ ] Entry criteria met for this rung.
- [ ] Test card complete before flight.
- [ ] Pre-flight checklist complete.
- [ ] Flight flown to card, or aborted to card.
- [ ] Logs and data retrieved and backed up.
- [ ] Exit criteria met, or reason and next step recorded.
- [ ] Safety Pilot signature.

### G4 Demo Scope Freeze

- [ ] Highest rung achieved, with signed evidence.
- [ ] Demo scope stated: which requirements, at which scope level, will be shown on Demo Day.
- [ ] Each item in the demo scope has been achieved on a test day, with evidence.
- [ ] Demo Day flight plan and test card agreed with the Safety Pilot.
- [ ] What will be shown by recording, replay, or simulation rather than live flight is stated.

## 9. Deliverables

### Formative

| Deliverable | When | Format | Feeds |
|---|---|---|---|
| G0 project canvas and draft charter | 2 Dec (tidied version by Fri 4 Dec) | One page each, team | Technical file |
| G1 requirements agreement | 27 Jan | Document and matrix, team | Paper, technical file |
| G2 architecture pack | 10 Feb | Slides or document, team | Paper, technical file |
| G3 PDR | 17 Feb | 15 + 10 min presentation, team | Paper |
| G3 FRR | 17 Feb | Checklist review, team | Technical file |
| Flight test cards (one per flight), flight log summary, ladder sign-offs | 3, 10, 17 Mar | Templates provided, team | Technical file |
| G4 demo scope statement | 17 Mar | One page, team | Technical file |
| Demo Day showcase and Final Design Review | 14 Apr | Presentation and flight, team | Paper |
| Plus/delta log | Fortnightly from 20 Jan | Short entries, individual | Individual reflection |

### Summative

| ID | Deliverable | Due | Weight |
|---|---|---|---|
| **D1** | **Group technical paper and technical file** | Thursday wk 23, 22 Apr | 50%, peer weighted |
| **D2** | **Individual reflective report** | Thursday wk 23, 22 Apr | 50% |

Peer weighting of D1 is planned to use the University's Aerobucks system. Details will be published in the project resources repository.

### D1 Group technical paper and technical file

**Technical paper.** A paper in IEEE conference format (two-column), maximum 8 pages including figures and references, written for a technical audience. Suggested structure:

- Abstract
- Introduction: the client, their problem, other stakeholders, and context
- Requirements: summary of common and project requirements
- Design: architecture, and the rationale for key decisions, including STEEPLE considerations
- Verification: test campaign, results, and evidence against each requirement
- Evaluation: technical performance, limitations, the process you followed, and lessons learned
- Conclusions and future work
- Author contributions statement
- References

**Technical file** (mandatory appendix, assessed as evidence). This is the record a certifying body or customer would expect to see behind the paper:

1. Gate records G0 to G4, with actions and how they were closed.
2. Requirements verification matrix, final version.
3. Architecture pack, final version.
4. Completed flight test cards, one per flight, and ladder sign-offs.
5. Flight log summary: dates, flight times, objectives, and outcomes of every flight.
6. Risk register.
7. Project plan, planned against actual.
8. Index of flight logs and data in the repository.

The technical file is assessed as evidence for the rubric criteria, not for its writing. Further optional appendices are not assessed.

### D2 Individual reflective report

Maximum 5 pages excluding cover page and appendices. Use your plus/delta log as evidence. Answer the questions below, reflecting on your specific experiences within your specific team. Your report is read only by the marking team and appropriate exam boards, so you are free to discuss specifics.

- **My role.** What were your roles and responsibilities, which were explicit and which implicit, and how did they change? What are you most proud of? What would you focus on in future?
- **My team.** How was your team structured, was this discussed explicitly, and what changed? Which aspects of team working most affected your outputs? What would you change in a similar project?
- **My impact.** How did your contributions move the team forward? What would you add or refocus on in future?
- **My support.** What did others do that helped you work effectively? What did you do that helped others and the team?

### Academic integrity and AI

Submissions are checked for academic integrity and are subject to University regulations. AI use is permitted in line with [University guidance](https://www.bristol.ac.uk/bilt/sharing-practice/guides/guidance-on-ai/using-ai-in-assessment/), with these categories:

- software development: Category 3, Selective,
- reporting and presentation: Category 2, Minimal.

Late penalties follow §17.4 of the [Regulations and Code of Practice for Taught Programmes](https://www.bristol.ac.uk/academic-quality/assessment/regulations-and-code-of-practice-for-taught-programmes/penalties/).

## 10. Assessment rubrics

Both rubrics are benchmarked against University Level 7 marking criteria. Marks are awarded on the University's categorical scale (0, 7, 15, 22, 29, 35, 42, 45, 48, 52, 55, 58, 62, 65, 68, 72, 75, 78, 83, 94, 100).

### D1 Group technical paper and technical file

| Criterion | ILO | Weight |
|---|---|---|
| A. Client, stakeholders, and requirements | 1 | 15% |
| B. Architecture, modelling, and design decisions | 2 | 30% |
| C. Verification, evaluation, and lessons learned | 1, 2 | 30% |
| D. Context and impact (STEEPLE) | 3 | 10% |
| E. Communication | all | 15% |

The rubric is designed to be fair across very different projects. Verification is judged against the scope levels agreed at G1, and a requirement shown by good evidence **not** to have been met counts as addressed: honest negative results are worth as much as positive ones. Where a real client can't be consulted, the Flight Lab team acts as proxy client; what counts is the quality of your requirements elicitation, not who you spoke to.

| Criterion | 40–49 | 50–59 | 60–69 | 70–79 | 80–100 |
|---|---|---|---|---|---|
| **A. Client, stakeholders, and requirements** | Requirements unclear or largely unverifiable; little link to stakeholder needs. | Requirements stated; some are verifiable; stakeholder link is assumed. | Requirements are verifiable and traced to identified stakeholder needs. | Requirements captured through well-planned elicitation, well traced, with scope levels used to manage risk. | As 70–79, and requirements are kept under control, with any change justified by evidence and agreed. |
| **B. Architecture, modelling, and design decisions** | Architecture incomplete or inconsistent; decisions largely unjustified. | Architecture described; some decisions justified. | Architecture modelled at appropriate levels; key decisions justified with evidence or analysis. | Models used to drive decisions; trade-offs analysed; design is coherent across hardware, software, and comms. | Models are evaluated against results and their limits stated; decisions are consistently evidence-based. |
| **C. Verification, evaluation, and lessons learned** | Little verification evidence; evaluation largely descriptive. | Some requirements verified; evidence partial; some reflection on process. | Each requirement addressed with appropriate evidence; test campaign planned and followed; lessons identified. | Rigorous verification with uncertainty considered; plan adapted to results; honest about limitations; lessons drawn from process and outcomes. | Exemplary, adaptive verification; decisions under uncertainty are well reasoned and justified; lessons are insightful and transferable. |
| **D. Context and impact (STEEPLE)** | Context barely considered. | Context issues listed. | Relevant STEEPLE issues identified and linked to design. | STEEPLE analysis shapes requirements and design, including life-cycle impact. | Critical, well-referenced analysis that demonstrably informs design decisions. |
| **E. Communication** | Communication obscures the work. | Mostly clear; structure or figures limit understanding. | Clear, well structured, appropriate figures and references. | Effective and professional; figures carry the argument; technical file well organised. | Engaging, publication-quality communication. |

Work below 40 shows little evidence against the criteria.

### D2 Individual reflective report

| Criterion | 40–49 | 50–59 | 60–69 | 70–79 | 80–100 |
|---|---|---|---|---|---|
| **Teamwork** | Limited ability to work within a team. | Works with others and contributes productively. | Works effectively in the team, recognises others' contributions, and can manage conflict. | Consistently effective teamworking and leadership; helps the team meet its goals; manages conflict. | Outstanding, creative, flexible teamworking and leadership, responsive to members' interests and team goals. |
| **Self-management** | Limited self-organisation; deadlines often missed. | Some self-organisation; completes most tasks by deadlines. | Good self-organisation and a professional attitude to tasks. | Works autonomously with very good self-organisation. | Works autonomously with outstanding self-organisation on all tasks. |
| **Insight** | Limited awareness of own strengths and weaknesses. | Identifies some strengths and weaknesses; some self-development planning. | Confident self-reflection; proactive self-development. | Assesses own strengths and weaknesses; identifies and implements effective self-development. | As 70–79, sets own goals, and gives effective feedback to others. |

Each criterion is judged on the evidence and quality of your reflection, not on claims alone: draw on your plus/delta log, specific incidents, and what you changed as a result. Work below 40 shows little evidence against the criteria.

## 11. Professional competencies

This project evidences AHEP4 learning outcomes M5, M7, M16, and M17.

- **M5.** Design solutions for complex problems that evidence some originality and meet a combination of societal, user, business, and customer needs as appropriate.
- **M7.** Evaluate the environmental and societal impact of solutions to complex problems and minimise adverse impacts.
- **M16.** Function effectively as an individual, and as a member or leader of a team. Evaluate effectiveness of own and team performance.
- **M17.** Communicate effectively on complex engineering matters with technical and non-technical audiences, evaluating the effectiveness of the methods used.

## Appendix A: Worked example flight test card

This is a fictional, completed card, to show the level of detail expected. The Company, its crew, and its data are invented. The same example is available as `examples/AENGM0074-flight-test-card-example.docx`.

**1 · Identification**

| | |
|----|------------|
| **Card ID** | HA-D1-03 |
| **Date** | Wed 3 March 2027 |
| **Company** | Hedgerow Analytics (fictional) |
| **Test day** | 1 |
| **Aircraft** | X650 #2 |
| **Card version** | v2, reviewed 2 Mar |

**2 · Crew (initials)**

| | |
|----|------------|
| **Test Coordinator** | JM |
| **Student Pilot** | AK |
| **Supervising Pilot** | RP |
| **Ground station operator 1** | LT |
| **Ground station operator 2** | NO |
| **Observer(s)** | JM (east edge) |

**3 · Objective**

| | |
|----|------------|
| **Ladder rung** | L3 Automatic flight |
| **Entry criteria met by** | L2 signed off on HA-D1-01 and HA-D1-02 |
| **Requirements addressed** | PR03, CR01, CR06 |
| **Previous card** | HA-D1-02 |
| **Objective** | Fly the hedgerow survey line in Auto at 20 m, then verify the geofence response against an inner test fence. |
| **Pass criteria** | Survey legs 1–4 completed with cross-track error under 3 m; inner fence breach triggers RTL within 2 s. |
| **Abort criteria** | Gust above 10 m/s; HDOP above 1.5; any uncommanded attitude change; telemetry loss over 5 s; any call from the Supervising Pilot. |

**4 · Configuration**

| | |
|----|------------|
| **Software tag** | flight-v0.3.1 (a1b2c3d) |
| **Parameter file** | x650-2_HA_2027-03-02.param |
| **Payload / mods** | Pi 5 and camera, standard mount, no modifications |
| **Take-off mass** | 2.41 kg |
| **Battery IDs** | Flight B07; companion C02 |
| **Geofence** | Flight Area, plus inner test fence 30 m inside; action RTL |

**5 · Conditions and flight-specific risks**

| | |
|----|------------|
| **Wind (mean / gust / direction)** | 5 / 9 m/s, SW |
| **Temperature** | 8 °C |
| **Visibility / cloud** | > 5 km; broken, 2500 ft |
| **Precipitation** | None |
| **GNSS (satellites / HDOP)** | 18 / 0.7 |
| **Airspace / site check** | Checked 09:20; no restrictions |
| **Flight-specific hazards and mitigations** | Fence test point flies towards the east hedge: flown at 30 m, observer at the east edge, abort if the aircraft is within 20 m of the hedge. |

**6 · Pre-flight checklist**

| Stage 1: Lab | Done | Initials |
|---|---|---|
| Test card complete to this point and reviewed with the Supervising Pilot | ☒ | JM |
| Airframe, arms, motors, propellers, and fasteners inspected; no damage | ☒ | AK |
| Flight and companion batteries charged; IDs and voltages recorded | ☒ | AK |
| Software and parameters match the tagged flight configuration | ☒ | LT |
| Geofence and failsafes loaded and checked against the card | ☒ | LT |
| Storage: flight controller and companion have space; logging enabled | ☒ | LT |
| RC, telemetry, and companion links tested on the bench (props off) | ☒ | AK |
| Kit list packed: aircraft, batteries, RC, ground station, tools, spares | ☒ | JM |

| Stage 2: Runway | Done | Initials |
|---|---|---|
| Weather within card limits; airspace and site checks done | ☒ | RP |
| Crew briefed: roles, test points, abort calls, emergency procedure | ☒ | JM |
| Take-off area and Flight Area clear; observers positioned | ☒ | JM |
| Propellers fitted and secure; payload secure | ☒ | AK |
| GNSS fix, compass, and EKF healthy; pre-arm checks pass | ☒ | AK |
| Mode switches, RTH, and motor cut-off confirmed from every interface | ☒ | AK |
| Ground station link and companion status confirmed; logging started | ☒ | LT |
| Supervising Pilot gives "Go" | ☒ | RP |

"Go" given by RP at 10:40.

**7 · Flight plan**

| # | Mode | Manoeuvre / test point | Alt (m) | Time | Data to record |
|---|---|---|---|---|---|
| 1 | Loiter | Take-off and hover check | 5 | 0:30 | Vibration, attitude |
| 2 | Auto | Survey legs 1–2 at 6 m/s | 20 | 1:30 | Telemetry log, cross-track error |
| 3 | Auto | Survey legs 3–4 at 6 m/s | 20 | 1:30 | Telemetry log, cross-track error |
| 4 | Guided | Fly east towards inner fence until breach | 30 | 1:00 | Fence event, time to RTL |
| 5 | RTL | Return and land | 30 → 0 | 1:00 | Landing position |

**8 · Flight notes**

| | |
|----|------------|
| **Arm** | 10:41:10 |
| **Take-off** | 10:41:25 |
| **Land** | 10:47:50 |
| **Disarm** | 10:48:05 |
| **Flight time** | 6 min 25 s |
| **Maximum altitude** | 21 m |
| **Notes, by test point** | 1: nominal. 2–3: legs 1–4 flown, maximum cross-track error 2.1 m from the telemetry log. 4: gusts reached 11 m/s while setting up; abort called per card; RTL from Loiter, landed normally at 10:47. |
| **Anomalies or occurrences** | None. Abort per card criteria; not an occurrence. |

**9 · Post-flight checklist**

| Stage 1: Runway | Done | Initials |
|---|---|---|
| Aircraft disarmed and safe; flight battery disconnected | ☒ | AK |
| Battery voltage and temperature recorded | ☒ | AK |
| Visual inspection: airframe, propellers, payload; any damage recorded | ☒ | AK |
| Flight times and immediate observations recorded in flight notes | ☒ | JM |
| Take-off area cleared | ☒ | JM |

| Stage 2: Lab | Done | Initials |
|---|---|---|
| Flight controller logs offloaded; file names recorded below | ☒ | LT |
| Companion computer data offloaded; file names recorded below | ☒ | LT |
| Ground station telemetry logs saved | ☒ | NO |
| All data backed up to team storage and repository | ☒ | LT |
| Batteries set to storage charge | ☒ | AK |
| Aircraft returned and signed in; any defects reported | ☒ | AK |
| Personal flight logs updated by Student Pilot and crew | ☒ | AK |
| Test card completed, scanned, and uploaded | ☒ | JM |

Data files and locations: data/2027-03-03/HA-D1-03/00000012.BIN; HA-D1-03.tlog; no companion data (not running on this card)

**10 · Outcome**

| | |
|----|------------|
| **Outcome** | ☐ Success    ☒ Partial    ☐ Refly |
| **Pass criteria met** | Survey criteria met (2.1 m). Fence test not flown. |
| **Rung signed off** | ☐ Yes    ☒ No: L3 needs the fence test |
| **Lessons and actions** | Refly the fence test only, as HA-D1-04, if gusts drop below 10 m/s; otherwise as the first card on test day 2. Consider lower survey speed: cross-track error grew on the downwind legs. |
| **Next card** | HA-D1-04 |
| **Test Coordinator** | JM |
| **Supervising Pilot** | RP |

## Appendix B: Worked example flight log summary

The flight log summary for the same fictional Company at the end of test day 1. Card HA-D1-03 (Appendix A) appears as the third row. The same example is available as `examples/AENGM0074-flight-log-summary-example.docx`.

Company: Hedgerow Analytics (fictional) · Aircraft: X650 #2 · Prepared by: JM · Last updated: 3 Mar 2027

| Card ID | Date | Day | Rung | Objective | Pilot | Take-off – land | Flight time | Outcome | Requirements evidenced | Notes and actions |
|---|---|---|---|---|---|---|---|---|---|---|
| HA-D1-01 | 3 Mar | 1 | L2 | Manual shakedown: hover, circuit, RTH | AK | 09:58–10:06 | 8:10 | Success | CR06 | Vibration and power healthy in log. |
| HA-D1-02 | 3 Mar | 1 | L2 | Deputy pilot shakedown: hover, circuit, RTH | LT | 10:15–10:22 | 7:30 | Success | CR06 | Deputy pilot current. |
| HA-D1-03 | 3 Mar | 1 | L3 | Survey line in Auto; inner fence test | AK | 10:41–10:47 | 6:25 | Partial | PR03, CR01 | Fence test aborted: gusts. Refly as D1-04. |
| HA-D1-04 | 3 Mar | 1 | L3 | Inner fence test only | AK | 13:15–13:19 | 3:40 | Success | CR01 | RTL 0.8 s after breach. L3 signed off. |

**Totals:** 4 flights · 25 min 45 s total flight time · Success / Partial / Refly: 3 / 1 / 0 · Highest rung signed off: L3

## Release history

| Release | Date | Sections | Changes | Author |
|---|---|---|---|---|
| 0.1 | 2 Dec 2026 | All | Draft for discussion | S Bullock |
| 0.2 | 2 Dec 2026 | Title, §1, §4, §7, §9, appendices | Retitled as handbook; client framing; SSSI removed from common requirements; flight testing section, test card and flight log summary; worked examples | S Bullock |
| 0.3 | 2 Dec 2026 | §1, §3, §4, §5, §9 | Project resources move to a GitHub repository; Threshold demonstrated in flight, with SITL as the backup | S Bullock |
