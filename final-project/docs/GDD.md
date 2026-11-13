# The Last Source — Game Design Document

**Stage:** Initial / G1 · **Revision:** 0.1 · **Date:** November 12, 2026
**Owner:** Roger (`rogerwangdev`), sole human developer, Executive Producer and Creative Director.

Related documents: [Agent Configuration](Configuration.md) · [Project Plan](Project-Plan.md). Structure follows [GDF §5.2](../../docs/gdf.md#52-game-design-document-and-configuration-document).

## 1. Status and intent

The pitch deck and recording are complete. No game implementation exists yet. None of the gameplay, agent behavior, performance, or player-experience claims below has been verified in a playable build.

**Confirmed direction** identifies an established design intention, not an implemented feature. **Candidate** means an option for investigation. **Open** means a decision is still needed.

**The X:** Follow a mysterious invitation into unfamiliar places, investigate connected evidence, and experience curiosity gradually turning into fear.

The Last Source is a first-person 3D investigative horror game for players who enjoy exploring, interpreting clues, and questioning what they are told. Single-player is the current working assumption. In a successful playtest, players would compare records, form their own explanations, and choose where to investigate next.

Engine and delivery platform are **open**. The project is not committed to browser-only delivery. Visual atmosphere, lighting, environmental detail, and appropriate music and sound are important requirements; graphical targets and hardware requirements remain open.

## 2. Design pillars

- **Evidence guides exploration.** Discoveries should give the player a reason to investigate somewhere else.
- **Help does not replace judgment.** Conversations support interpretation; the player still checks claims against evidence.
- **Understanding changes the atmosphere.** A place becomes more disturbing as the player understands what happened there.

Combat was considered and rejected because it gives the player too much power. The intended survival actions are running and hiding. A more confined escape-room concept was also considered; the selected direction leaves more room for exploration and uncertainty.

## 3. Story and intended experience

**Internal design spoilers:** The central theme is the continued exploitation of people as resources after death, expressed by the Chinese term “人矿.” The fictional story involves bodies diverted through a hospital and a black-market supply chain, enabled by systemic corruption involving government, judicial, and oversight institutions.

The intended ending exposes part of the operation, but official action is inadequate. The player gradually realizes that the hospital is part of a protected system rather than an isolated offender. The realization should come gradually: the player makes real progress, only to discover that the problem reaches further than expected.

Specific characters, documents, methods, and the order of revelations still need to be developed. The opening centers on a mysterious invitation; it does not reveal a missing-relative story at the outset.

An anonymous insider / whistleblower communicates by text. Whether this person is fully honest, selectively withholding information, or otherwise unreliable is **open**. Accidental model fabrication must not be treated as intentional narrative deception.

## 4. Core loop and player actions

1. **Act:** Explore a 3D location and inspect an object or record.
2. **Respond:** The game reveals authored evidence and records the discovery.
3. **Interpret:** Compare evidence, form a hypothesis, and optionally text the insider.
4. **Next action:** Test the explanation by investigating another object, room, or lead.

Planned actions include exploration, inspection, voluntary text conversation, running, and hiding. Interaction controls, inventory structure, notebook UI, movement speed, hiding rules, and input bindings are **open**. No combat or generated mystery is planned.

The engine owns evidence, puzzle, location, and checkpoint state. The insider cannot create objects, invent clues, or unlock progress. Feedback should distinguish a discovered fact from an interpretation; the exact presentation is **open**.

## 5. Locations and progression

The intended overall scope is three compact, explorable locations: a crematorium, a hospital, and a transfer center, with one source, one connected clue chain, and one ending.

**Candidate progression:** Free exploration within each location, with evidence-based chapter transitions between locations. Whether players can return freely between locations remains undecided.

| Location | Candidate investigation question | Candidate chapter endpoint |
| --- | --- | --- |
| Crematorium | Were the bodies actually processed as recorded? | Connect contradictory records to a specific hospital destination. |
| Hospital | Why were the bodies brought here? | Establish the hospital's role and find a supported lead to the transfer center. |
| Transfer center | Who maintains the chain, and what can the evidence expose? | Assemble evidence supporting the final exposure action. |

The questions and endpoints above are design candidates, not implemented objectives. Required evidence IDs, transition conditions, backtracking, and the final action remain open.

A short message to the insider or an evidence-linking notebook could let the player summarize a conclusion. A mandatory written report has not been chosen. If a summary mechanic is adopted, the proposed boundary is that explicit game-state requirements govern progression; an LLM's subjective agreement alone must not unlock a chapter. Whether players must explicitly submit a conclusion remains open.

## 6. First playable milestone: hospital

The first milestone is a complete hospital investigation. Its exact room count, duration, and authored clue chain remain open. Building it first does not establish the hospital as the story's opening location.

**Pitch example, to develop into a puzzle:** The player discovers an access code, locates a computer, notices that it has no power, restores power, and queries records. The player can text the source for contextual help, such as where a computer might be or what to check when its screen is blank. The actual records, power interaction, and conclusion still need authoring.

Enemy presence and the exact threat design for this milestone need confirmation. The enemy type, behavior, and patrol design remain open. Running/hiding remains part of the overall direction, but the hospital enemy requirement is not yet settled.

## 7. Recovery, completion, and edge cases

**Confirmed direction:** Reaching designated map locations triggers automatic checkpoints. Which evidence, puzzle, enemy, and conversation states are saved, and precisely how failure resumes play, are open.

Overall investigative completion is intended to lead to one ending; exact win/completion conditions are open. Scoring, health, resource economy, and difficulty settings have not been selected.

Design and test cases to resolve include: clues discovered out of order; repeated interactions; guessing a destination without evidence; asking for undiscovered information; dialogue unavailable during a puzzle; checkpoint restoration after new evidence; and whether conversations are possible during a threat. Balance should preserve both readable deduction and vulnerability, but no balance values have been set.

## 8. Agent hypothesis and comparison

**Hypothesis:** Contextual follow-up conversations with a bounded insider will help players understand their next investigative action while preserving the feeling that they solved the problem themselves.

The planned comparison is authored, scripted hints using equivalent evidence and disclosure boundaries. The scripted condition must provide useful help rather than an intentionally weak comparison. Its exact hint structure is open. The expected difference is the loss of personalized follow-up dialogue when the agent is replaced.

Planned playtest questions: Can the player explain the next action and its evidence? Do they feel ownership of the deduction? Did the source reveal anything prematurely or give misleading help? Test procedure, participant count, and success thresholds remain open. There are no test results yet.

## 9. References, assets, and scope cuts

- **Outlast:** Reference for vulnerability, running, and hiding rather than combat. [Official game page](https://redbarrelsgames.com/games/outlast/). Its screenshot appears in the pitch as a credited reference; no game asset is planned for reuse in the build.
- **Dr. Stanley's House:** Reference for connected environmental clues and item-based puzzles, adapted here to first-person 3D investigation and conversation. [Reference and screenshot source](https://www.jayisgames.com/review/dr-stanleys-house.php). No open reuse license is claimed.
- The pitch's hospital illustration is an AI-generated concept image, not gameplay or evidence of an implemented scene.

Production models, textures, sound, music, and their licenses have not been selected. Asset provenance and permitted use must be recorded when assets are chosen. Visuals and sound are planned production responsibilities, not completed assets.

Excluded scope: combat, open world, and procedurally generated mysteries. The pitch's first cuts are extra rooms, voice, and extra enemy types. Any reduction of the three-location scope requires a Creative Director decision.

## 10. Open decisions

- Engine, platform, target hardware, controls, and visual/audio targets.
- Hospital rooms, exact puzzle chain, threat implementation, and completion criteria.
- Chapter order, backtracking, evidence gates, and optional summary interaction.
- Insider's identity, honesty, knowledge, and disclosure progression.
- Checkpoint snapshot contents and failure/recovery rules.
- Ending action, scoring if any, and session length.
- Playtest procedure and measurable acceptance thresholds.

These questions will guide the next design iteration.
