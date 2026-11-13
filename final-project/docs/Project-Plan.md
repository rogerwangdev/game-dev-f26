# The Last Source — Initial Project Plan

**Stage:** Initial / G1 · **Revision:** 0.1 · **Date:** November 12, 2026
**Accountable owner:** Roger, sole human developer, Executive Producer and Creative Director.

Related documents: [GDD](GDD.md) · [Agent Configuration](Configuration.md) · [Course GDF](../../docs/gdf.md).

## 1. Starting point and dates

The V4 pitch deck and recording are complete. No game implementation exists. This plan outlines the work toward a first playable hospital scenario. The prototype has not been built, and the G1 decision is still pending.

| Gate / planning point | Date and status |
| --- | --- |
| G1 post | November 15, 2026, 11:59 p.m., according to the assignment. Review in class November 16. |
| G1 peer replies | November 19, 2026, 11:59 p.m., according to the assignment. |
| Working-session checkpoint | November 23: demonstrate a deployed model call, isolated session state, and a forced-timeout fallback, in class or by recording. |
| G2 Prototype / G3 Production | Combined review November 30; first-playable recording due Saturday November 28. G2 reviews the core loop and its agent; G3 locks scope. |
| Alpha / Beta | December 2 / December 4. |
| G4 Final / Pre-Launch | Review December 7; Gold build recording due Saturday December 5. |
| G5 Retrospective / Closure | December 14: final game, AAR, and Playtest Log. |
| Finals presentations | Assigned slot December 17–23, date and time TBD: retrospective, recorded walkthrough, and live presentation. |

These dates come from the supplied syllabus. Unless a separate time is stated, work is due at the start of the listed session; the syllabus gives the recording dates above without a specific time. Confirm assignment-specific instructions in CourseWorks.

Weekly availability and task estimates are still to be determined. The milestones below are ordered by dependency until dates can be confirmed. This document is the initial G1 plan. After G1, the plan moves to Asana for G2 onward; task owners, acceptance criteria, dependencies, and the full Risk Register will be developed there. GitHub will continue to hold code and linked evidence.

## 2. Milestones and first tasks through G2

**Owner for M0–M4:** Roger, the sole human developer. Planned production agents may assist in the roles described in Configuration.md; no agent team is yet implemented. The completion criteria below are initial proposals to refine as the work is defined.

| Step | Work and dependencies | Proposed acceptance criteria / evidence |
| --- | --- | --- |
| M0 — Initial documentation | Review these three documents against the approved pitch; resolve or explicitly retain open questions. | Reviewable GDD, configuration, and plan; working links to deck/recording when provided. |
| M1 — Hospital design and technical choice | After M0: define the hospital investigation question, clue dependencies, room scope, threat decision, and checkpoint behavior. Compare engine/platform candidates against atmosphere and feasibility requirements. | Approved hospital flow and technology decision; documented unresolved questions. |
| M2 — Hospital investigation without model dependency | After M1: implement explorable space, inspection, authored clues, computer/power example if approved, progress tracking, checkpoint behavior, and useful scripted hints. | A reproducible hospital investigation with an explicit completion condition; state/recovery tests. Threat requirements depend on M1. |
| M3 — Bounded insider integration | After the relevant evidence interfaces in M2: confirm the provider and select a model/configuration, author allowed knowledge, implement validation and fallback, then run authorized live checks. | Working dialogue plus failure-case evidence; no engine mutation by model; measured latency and usage. |
| M4 — Hospital first playable and playtest | After M2/M3: integrate atmosphere, chosen threat scope, and UI; observe an external player and compare contextual help with the scripted baseline. | Playable hospital milestone, observation log, defects, hypothesis findings, updated GDD/configuration. Exact test protocol and thresholds require approval. |

Research and asset exploration may proceed alongside design, but implementation should follow approved evidence and state rules. The hospital is the first production milestone, not a settled decision about chapter order.

### G2/G3 delivery checkpoints

- **November 23:** Demonstrate a deployed model call, isolated session state, and a forced-timeout fallback. This is a technical checkpoint, not a claim that the full hospital scenario is already complete.
- **November 28:** Submit the 3–5 minute first-playable recording. Prepare the hospital slice in time to show the actual core loop and agent, and arrange an external playtest early enough to document it.
- **November 30:** Bring the first playable and Initial Playtest Log, including at least one observed external player using the core loop. Submit the scope-lock plan with exclusions, updated Risk Register, and updated GDD and Configuration Document. Prepare three assigned Braintrust responses before class. G3's scope-lock decision will determine what fits the remaining production week.
- **Working agent roles:** G2/G3 should show the roles that are working and identify coverage gaps; planned roles alone are not implementation evidence.

## 3. Plan for all three locations

The hospital is the first development milestone, but the intended game spans a crematorium, a hospital, and a transfer center. The table below describes the work needed for each. The investigation questions and transitions are candidates to develop, not final story decisions.

| Location | Design and production work | Evidence to aim for |
| --- | --- | --- |
| Crematorium | Define the opening investigation, the records and environmental clues, and how the player might discover a connection to the hospital. Design the space, atmosphere, interactions, and any checkpoints or threats. | A playable investigation in which players can recognize a discrepancy and explain the lead they found. The exact objective and completion condition remain open. |
| Hospital | Develop the first complete playable investigation, including an authored clue chain, computer interaction, insider support, atmosphere, and checkpoints. Decide the scope of threats during design. | A playable hospital scenario with a clear completion condition, tested evidence flow, and documented agent and fallback behavior. |
| Transfer center | Define what evidence this location reveals about the wider operation, how the player gathers or verifies it, and how it connects to the ending. Design its space, interactions, atmosphere, and recovery points. | A playable investigation leading to an ending or ending prototype. The final action, evidence requirements, and exact ending remain open. |

The candidate story order is crematorium → hospital → transfer center. Whether that order is enforced, whether players may revisit locations, and how each transition is triggered remain open. Building the hospital first does not decide those questions.

## 4. After the hospital milestone

1. Review the hospital playtest: identify confusing clues, disclosure failures, and recovery problems before expanding the same systems to other locations.
2. Design and build the crematorium and transfer center using the tested investigation and interaction systems where appropriate. Define and test each location's own evidence, objectives, and atmosphere.
3. Connect the locations once the progression design is approved. Test continuity of evidence, checkpoints, insider knowledge, and story revelations across transitions.
4. Play through the complete experience and revise the pacing and ending using observations. At scope lock, assess whether all three locations fit the remaining time. Extra rooms, voice, and extra enemy types are the first cuts from the pitch; any reduction of the three-location structure requires a Creative Director decision.
5. Prepare the runnable delivery, setup/play/test instructions, asset credits, executable agent artifact, evaluation evidence, and updated documents. Confirm course deadlines before scheduling release work.

Between G2/G3 and G4, test a revised encounter with an external player and connect a finding to a change. Complete the external release playtest after Alpha and before the December 5 Gold recording, triage findings, and verify fixes. Use at least two distinct external players across G2–G4. By G4, provide the Gold build, evaluation harness, Final GDD and Configuration Document, updated Playtest Log, and evidence of full development-role coverage. The scope and content of the Gold build will depend on the G3 decision.

## 5. Initial six-dimension risk profile

These are qualitative planning judgments from the pitch, not measured outcomes. The three High risks are related: 3D investigation, dialogue, threats, and multiple locations all need to work together, but there is not yet a playable slice.

| Dimension | Rating | Current evidence / uncertainty | Mitigation / next evidence |
| --- | --- | --- | --- |
| IP / Concept | Medium | Concept and delayed revelation are untested; production asset sources are not selected. | Test whether players understand the intended experience; record asset provenance and permissions. |
| Business / Audience | Medium | Intended mystery audience is identified, but no external player evidence exists. Commercial plans are unspecified. | Observe target players and collect evidence of understanding and engagement. |
| Technology | High | No engine, runtime, agent integration, or checkpoint implementation exists. | Choose technology through a small hospital spike; implement engine-owned state and scripted fallback; measure live performance. |
| Team | Medium | One human developer; agent role handoffs and configurations are unverified. | Keep artifacts and acceptance boundaries explicit; validate handoffs on the hospital milestone. |
| Genre / Mechanics | High | Pursuit could interrupt deduction; no playable test has checked the balance. | Validate the investigation flow, then evaluate threats against it; settle the first milestone's enemy requirement. |
| Timeline | High | Three locations are planned, availability is unknown, and gate dates are incomplete. | Hospital first; reuse systems; confirm dates and estimates; cut extras before expanding scope. |

## 6. Budget and feasibility tracking

API credits will be self-funded, so cost is not the primary scope constraint. The pitch's $0.20/session calculation is an unverified allocation, not a hard spending authorization. Model pricing, actual usage, and numeric spending limits remain open; see Configuration.md for the provisional latency and fallback targets.

Track actual work time, model usage, reply latency, fallback frequency, and major unresolved defects once implementation begins. Do not substitute estimated costs or planned tests for observed evidence.

## 7. Decision requested and Hold response

The G1 request is approval to develop and evaluate one complete investigative loop, beginning with the hospital. Only the instructor can approve the gate; no approval is assumed here.

If the loop is unclear, revise evidence and feedback and retest. If the insider leaks or fabricates information, fix the knowledge boundary and validation or use the authored fallback. If integration or scope exceeds available time, the Creative Director determines scope cuts before further expansion. Record the gate decision and corrective work rather than silently treating a Hold as approval.

## 8. Outstanding decisions and submission links

Before implementation, choose an engine and platform; define the hospital objective, enemy scope, checkpoint behavior, evidence chain, and insider knowledge; and select a model, configuration, and spending limits. Confirm weekly availability and assignment-specific submission times. Before submission, supply accessible recording and deck links.

- Recording: complete; URL not yet supplied in these documents.
- Deck: approved V4; accessible submission URL pending.
- Initial GDD: [GDD.md](GDD.md).
- Initial Configuration Document: [Configuration.md](Configuration.md).
- Initial Project Plan: this file.

No recording files should be committed to the repository. Use external recording links as required by repository instructions.
