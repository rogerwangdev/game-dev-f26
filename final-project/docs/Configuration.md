# The Last Source — Agent Configuration Document

**Stage:** Initial / G1 · **Revision:** 0.1 · **Date:** November 12, 2026
**Accountable owner:** Roger, sole human developer, Executive Producer and Creative Director.

Related documents: [GDD](GDD.md) · [Project Plan](Project-Plan.md). Reference: [GDF §5.2](../../docs/gdf.md#52-game-design-document-and-configuration-document).

## 1. Configuration status

No game runtime, in-game agent, production-role configuration, or project-specific evaluation harness has been implemented or verified. This document records confirmed boundaries, provisional targets from the pitch, and planned role coverage. It is not an executable configuration.

The Executive Producer and Creative Director retain authority over creative direction, scope, spending, and acceptance. Agents propose and produce reviewable work. They do not approve course gates, change course deadlines, or merge PRs on behalf of the project owner. The instructor remains the gate approver.

## 2. In-game insider

| Field | Initial specification |
| --- | --- |
| Purpose | Help players interpret discovered evidence through voluntary text conversations without replacing their deduction. |
| Provider | OpenAI is the provisional provider; final provider/model selection is pending. |
| Model/settings | Exact model ID, sampling settings, output limits, and API interface: TBD. |
| Input/context | Player-shared discoveries and explicitly permitted authored insider knowledge. Actual context schema and source files: TBD. |
| Output | A textual reply or hint, subject to validation; never a direct game-state mutation. |
| Tools | No implemented tools. Proposed context access is limited to an allowlisted view; exact interface: TBD. |
| Prohibited actions | Inventing clues, granting items, unlocking doors, advancing chapters, reading unrestricted hidden state, or disclosing evidence outside its allowed knowledge. |
| Memory | Session conversation and checkpoint interaction policy: TBD. No persistent cross-player memory is specified. |
| Narrative reliability | Honest versus intentionally withholding behavior: TBD; fabricated facts are not an acceptable substitute for authored characterization. |
| Human override | The project owner can revise or disable the agent configuration. Operational controls: TBD. |
| Executable artifact | Not created. Type, location, schema, and version: TBD. |

### World state and knowledge boundary

The game engine will track world state, discovered evidence, puzzle completion, and checkpoints. The insider will receive only the information it is allowed to know; it will not automatically receive the complete story.

Proposed flow:

```text
Player inspection -> engine updates evidence state -> player sees authored feedback
Player text + permitted evidence/context -> insider model
Model reply -> validation -> displayed reply OR scripted fallback
Player action -> engine validates puzzle/progression conditions
```

Context filtering, spoiler checks, factual consistency checks, and response validation are planned but unimplemented. Their exact mechanisms remain open. If chapter summaries are adopted, the model may help discuss them; chapter unlocking must remain subject to explicit engine checks rather than model agreement alone.

### Instructions and authored knowledge

No runtime system prompt has been approved. Its planned requirements are: stay within provided evidence and insider knowledge; distinguish uncertainty from fact; avoid undiscovered solutions; provide bounded help; and never claim to have changed game state. Exact hint specificity and intentional withholding depend on the unresolved narrative design.

Current design references include [GDD.md](GDD.md), [Project-Plan.md](Project-Plan.md), and the approved V4 pitch and recording. The pitch and recording are design references; their submission URLs are pending. Future runtime knowledge should use separately authored, disclosure-controlled material, not the unrestricted GDD.

## 3. Latency, cost, and fallback

| Item | Current status |
| --- | --- |
| Reply latency | Pitch target: reply within 3 seconds after a player sends a message. Unmeasured; retained provisionally for testing. |
| Timeout | Pitch target: scripted reply after 8 seconds. Not implemented; final behavior requires validation. |
| Request estimate | Pitch planning assumption: 20 requests per session. Not an implemented cap. |
| Cost estimate | Pitch allocation: 20 × $0.01 = $0.20/session. This is not measured pricing or a confirmed hard limit. |
| Funding | API credits will be self-funded; cost is not the primary design constraint. |
| Spending limits | Numeric development/session limits and enforcement: TBD. A specific limit has not yet been set. |
| Retry policy | TBD; must account for the timeout window and duplicate cost. |
| Fallback | Planned authored, evidence-appropriate scripted help for timeout, API failure, or rejected replies. Coverage and exact rules: TBD. |

Before live evaluation, select the model, check its actual pricing, configure credentials outside version control, and record request/token usage and observed latency.

## 4. Evaluation and logging plan

Planned checks include undiscovered-clue requests, invented evidence, attempts to override instructions, out-of-order discoveries, repeated questions, unavailable API, slow replies, invalid output, and checkpoint/conversation consistency. Expected results must be authored from the game's evidence rules once those exist.

The planned scripted comparison uses equivalent disclosure boundaries. Player evaluation asks whether players understand their next action and retain ownership of the deduction. No participants, results, or thresholds are claimed yet.

Proposed technical logs include configuration/model version, anonymous session identifier, latency, usage/cost, validation outcome, and fallback reason. Whether raw dialogue is stored, how it is minimized, and its retention/access policy remain TBD. Secrets and personal playtester information must not enter committed logs.

## 5. Planned production-role coverage

The following roles describe planned responsibilities. They are not yet configured agents, and one tool may cover multiple roles. **For every row below, executable artifact/path, concrete tool setup, and evaluation commands are TBD.** The project owner retains accountability and approves acceptance; agent outputs are proposals until reviewed.

| Role / purpose | Named context | Proposed tools and permission boundary | Output and recipient / handoff | Planned evaluation and human boundary |
| --- | --- | --- | --- | --- |
| Research: investigate technical and reference questions | GDD open decisions; course reader; primary documentation | Read-only research; cite evidence; no silent design decisions | Findings/options to project owner, Design, and Tech | Check sources and uncertainty; Creative Director selects direction |
| Design: specify investigation and progression | GDD; approved decisions; future playtest evidence | Draft mechanics and clue dependencies; no unilateral scope change | Reviewable design to project owner, Narrative, and Engineering | Trace each objective to evidence; Creative Director approves rules |
| Tech / Engineering: implement game and agent integration | Approved GDD; this configuration; chosen engine docs | Scoped code edits and local tests; no secrets or unauthorized deployment/spend | Implementation and run instructions to QA and project owner | Deterministic state and boundary tests; project owner accepts integration |
| Art: prepare environment, models, graphics, and lighting | Approved visual direction; asset register (not created) | Research/create/import candidate assets; record sources; purchases need approval | Assets and provenance to Engineering and project owner | License/provenance, readability, performance; Creative Director approves style and assets |
| Narrative / Text: author clues and insider material | Story and evidence rules; approved disclosure boundaries | Draft text and knowledge files; no invented canon treated as approved | Clues/dialogue to Design, Engineering, and QA | Consistency and spoiler review; Creative Director approves canon |
| Audio: support atmosphere through music and sound | Approved scene/mood direction; asset register (not created) | Propose/create/source audio with provenance; no assumed reuse rights | Audio and cues to Engineering and project owner | Audibility, atmosphere, provenance; Creative Director approves |
| QA: verify behavior and report defects | Approved rules; builds; configuration versions | Run tests and failure scenarios; report observed evidence | Reproduction steps and reports to Engineering and project owner | Repeatability and expected/actual distinction; project owner accepts fixes |
| BI / Playtest analysis: evaluate player understanding | Approved hypothesis; anonymized observations when available | Analyze authorized data; do not invent observations or claim human judgments | Findings to Design and project owner | Trace conclusions to evidence; Creative Director decides changes |
| Producer: maintain plan and dependencies | Project Plan; actual progress; course dates when confirmed | Draft schedule/status updates; no changed course deadlines | Plan and risks to project owner and all roles | Check dependencies and evidence; Executive Producer approves priorities |
| Publishing / Release: prepare delivery | Accepted build; run instructions; asset provenance | Package and inspect artifacts; no autonomous publishing or PR merge | Release checklist/build candidate to project owner | Reproducibility and missing-file checks; Executive Producer authorizes release |

These proposed roles cover the production work identified so far. Their configurations and handoffs still need to be established.

## 6. Executable artifacts, versions, and commands

GDF §5.2 requires at least one agent to ship as an executable extension artifact. Candidate forms include a skill, plugin, tool bundle, MCP server, or function-calling interface. The choice is open; this Markdown file alone does not satisfy the executable-artifact requirement.

The repository calls for model settings and artifact references in `agent-config.json`. The final project's manifest location and relationship to existing starter configuration must be selected before implementation; no existing configuration has been changed. Future records should identify actual prompts, context sources, artifact versions, and runtime model IDs used in evaluation.

**Final-project setup/play/test commands:** TBD until the engine and implementation exist.
**Final-project CI workflow path:** TBD.
**Implemented runtime prompts/tools:** none.
**Verified agent behavior:** none.

The repository's existing Python starter tests are not evidence that this final project's 3D game or insider works.
