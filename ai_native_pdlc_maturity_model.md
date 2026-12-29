# AI-Native PDLC Maturity Model — Matrix

**Version 1.5.1 — 2026-12-29** (three tests ask for the level they guard and no more: D5 and D9 at Level B, and D7 at Level D. D9's step into Level B says that Product Marketing may own the messaging brief. No level's description changed, and `CHANGELOG.md` says how a score can move.) Previously: **Version 1.5.0 — 2026-12-29** (the model brought up to how AI-native product work is done now: what a builder may decide is written into the specification, an agent's authority is written down beside the PM's, ratification is released as the record earns it, an experiment says what its result would change and what it costs, and waiting is counted apart from working. D4–D6 and D9–D12 change at their levels, and D8 in its tests; D7 stands. "How to read this model" says when a level is reached. **A score in any dimension may move;** `CHANGELOG.md` says how. D1–D3 cite the shared intelligence layer at STD-SHARED-INTELLIGENCE v1.5, in SDLC `v1.6.1`.) Previously: **Version 1.4.0 — 2026-11-18** (D1–D3 cite the shared intelligence layer at STD-SHARED-INTELLIGENCE v1.3, in SDLC `v1.5.0`, where they cited v1.2 at SDLC `v1.4.3`. No text of this model's own changed; what D1–D3 measure changes with the layer. Earlier: v1.3.0, 2026-11-14, two clauses for a product that contains AI, in D4 and D11.)

This is the full A–E maturity matrix for the AI-Native PDLC Maturity Model — 12 dimensions (D1–D3 by reference, D4–D12 in full below), readable in-browser and directly usable as input to AI tools. **This markdown document is the source of truth for D4–D12.** D1–D3 are sourced from `shared_intelligence_layer.md`, not this file; D4 is this model's own (see D4's own note below).

For the design principles and provenance behind this matrix, see `README.md`.

---

## Family maturity names

A — Nascent · B — Modeled · C — Continuous · D — Integral · E — Telemetric

Names, descriptions and the general shape: family_maturity_levels.md in github.com/superdtf-0882/ai-native-sdlc-maturity-model at v1.4.2.

---

## How to read this model

Each dimension below has a definition followed by a five-level maturity ladder (A through E). Levels describe **realistically adjacent states** — each step up implies a roughly costable set of changes, not "more AI, more thoroughly." A given level is not inherently good or bad; it is appropriate or inappropriate for an organization's size, regulatory context, and risk tolerance.

Dimensions are independently scored — an organization can be advanced in one dimension and nascent in another.

Each level is followed by the transition required to reach the next level, and a verification clause — a practical test of whether the destination state was actually reached, not just claimed. Level E is followed by a sustainment note instead of a further transition, since there is no Level F: at the top of the ladder, the work shifts from climbing to keeping the capability from quietly regressing.

Wherever this model names a function or a team, it means the people and the agents who work in it. Where one person and several agents hold the functions between them, a level's test is read across those roles. Where a level says that the PM ratifies or decides, a person does it, or an agent does it for a class of decision delegated to it by name and with limits (D6), and never on a recommendation that agent made itself.

Every control this model describes is read by the family's guardrail rule, and every claim it asks an agent to make by the family's no-guessing rule. Each is stated once, in the SDLC model's repository, as `guardrail_rule.md` and `no_guessing_rule.md`: https://github.com/superdtf-0882/ai-native-sdlc-maturity-model/tree/v1.6.1

A level is reached when its description and the test of the step into it both hold. Level A has no step into it, and is reached on its description. A practice that has gone past what a level describes meets that description. Where a level calls something manual, or done by hand, that says what the level allows: a practice that has automated it still meets the description. Where a level keeps a decision for a person, it still needs the person.

**Pre-AI and Exempt:** STD-EA-MM's text at v1.1.2, github.com/superdtf-0882/ai-native-ea-maturity-model.

**Family position:** PDLC measures the Product Management function. D1–D3 are inherited by reference from `STD-SHARED-INTELLIGENCE`; D4–D12 are this model's own, D4 diverging from `STD-SDLC-MM` D4 and D12 echoing `STD-SDLC-MM` D13.


## D1–D3. Shared Intelligence Layer

**Basis:** STD-SHARED-INTELLIGENCE v1.5, github.com/superdtf-0882/ai-native-sdlc-maturity-model/shared_intelligence_layer.md at v1.6.1; referenced.

D1 (Market discovery & definition), D2 (Buyer/user persona development), and D3 (Positioning & competitive intelligence) are inherited by reference from `shared_intelligence_layer.md` — the canonical source, ratified 2026-07-23. This matrix does not maintain its own copy of D1–D3; see that document for the full A–E ladder text for all three.

PDLC-specific deltas on top of the shared text:

- **D1 (Market discovery & definition):** PDLC extends the shared definition to include the portfolio-investment feed — market discovery output directly informs D8 (portfolio & investment management) as well as requirements work.
- **D2 (Buyer/user persona development):** no PDLC-specific delta beyond the shared text.
- **D3 (Positioning & competitive intelligence):** PDLC explicitly absorbs strategic synthesis — the organization's live claim about what it will specifically be better at than competitors (cheaper, faster, higher quality) is PM-owned territory in this model.

---

## D4. Requirements management

**Type:** Shared origin, diverged content | **Note:** PDLC delta: traceability extends upstream to market/user signal (D1–D3) and downstream to portfolio investment (D8). The PM function owns this bridge. D4 diverges from `STD-SDLC-MM` D4 in kind, not degree: PDLC's D4 gates portfolio investment and upstream/downstream traceability. Per that reasoning, D4 carries its own full ladder here rather than a shared-source reference. Where a product the function manages contains AI, Level C's sentence on wrong outputs holds at D and E as well. So does its sentence on the builder's decisions.

**Definition:** The capability to author precise, testable, machine-actionable specifications with full traceability from market/user signal through delivery, such that specification quality directly gates AI generation quality, verification coverage, and portfolio investment decisions.

### A — Nascent

Specifications are written informally with no consistent structure or format. Traceability from source signal to delivery is manual or absent. AI assistance is individual and unsystematic.

**Transition from A to B**

Adopt a consistent specification format and require AI assistance in drafting. Define the minimum fields (intent, acceptance criteria, source signal) and apply them uniformly. Establish a shared system of record with cross-functional access.

**Verification:** A teammate outside the original author can locate the current specification, its source signal, and its acceptance criteria without asking that author.

### B — Modeled

A consistent specification format is adopted and AI assists with drafting. The system of record is shared with cross-functional access (Product, Engineering, QA, Release Management), with UX designs and wireframes linked. Specifications are not yet machine-actionable — they require human interpretation before AI generation can act on them directly.

**Transition from B to C**

Make specifications machine-actionable. Define what machine-actionable means for your engineering context such that an AI generation tool can consume a specification without human reformulation. State which decisions the specification leaves to the builder, person or agent, and what the builder does on meeting one it was not given: stop and ask, or proceed and record the choice. A specification a tool can consume, and must still guess from, is not yet machine-actionable. Begin building systematic traceability from market/user signal to specification. Where a product the function manages contains AI, add to the specification of each feature whose output comes from AI what a wrong output looks like and how a user can check the output before acting on it.

**Verification:** An AI generation tool consumes a specification as written and produces a usable draft artifact without a person first restructuring or reformulating it, and where the builder decided something the specification left open, or stopped to ask, the draft artifact's record shows which. Where a product the function manages contains AI, a reviewer can find both in the specification of any feature whose output comes from AI, without asking its author.

### C — Continuous

Specifications are structured and machine-actionable. AI generation tools can consume them without human reformulation. Each specification states, or points to where it is stated, which decisions are the builder's to make and what the builder does where it is silent. Traceability from market/user signal to specification is maintained systematically. Where a product the function manages contains AI, the specification of each feature whose output comes from AI states what a wrong output looks like and how a user can check the output before acting on it.

**Transition from C to D**

Close bidirectional traceability from market/user signal through specification to delivered artifact. Automate flagging: when an upstream signal changes, affected specifications should surface without manual audit. Connect requirements to prioritization and portfolio investment as a live input.

**Verification:** When an upstream market/user signal changes, the specifications it affects are flagged automatically, without a person auditing the backlog to find them.

### D — Integral

Full bidirectional traceability from market/user signal through specification to delivered artifact is maintained automatically. When an upstream signal changes, affected specifications are flagged without manual audit. Specifications are a live asset consumed directly by prioritization, portfolio investment, and engineering.

**Transition from D to E**

Make the requirements layer self-maintaining. The system should continuously reconcile specifications against upstream intelligence and downstream delivery signal, surfacing gaps and conflicts without manual review cycles.

**Verification:** Specifications reconcile against upstream and downstream signal on their own cadence, and a genuine conflict surfaces without a scheduled review triggering the check.

### E — Telemetric

Specification quality and traceability are self-maintaining — the requirements layer continuously reconciles against upstream intelligence and downstream delivery signal, surfacing gaps and conflicts without manual audit. PM work shifts from authoring to reviewing AI-surfaced conflicts and ratifying resolutions.

**Sustainment:** Sustain: verify that the self-maintaining requirements layer is surfacing genuine conflicts rather than generating noise, and that ratification is meaningfully improving on AI-surfaced recommendations.

---

## D5. Prioritization & tradeoffs

**Type:** Model-native | **Note:** See also `STD-PRIORITIZATION-MM`.

**Definition:** The capability to make and maintain explicit, AI-assisted investment decisions across a contested backlog, with documented tradeoff rationale continuously reconciled against market intelligence, portfolio thresholds, and outcome signals.

### A — Nascent

Prioritization is an informal, recurring negotiation — no consistent framework, no documented tradeoff rationale, and no stable authority over who decides. The backlog reflects whoever argued most recently rather than deliberate investment logic.

**Transition from A to B**

Name a consistent prioritization method and require documented tradeoff rationale for every contested priority decision.

**Verification:** A stakeholder can see, without asking the PM, the method the backlog is ordered by, how it ties to strategy and who decides, and can read the rationale for each contested decision of the current cycle, or for the last one where the cycle had none.

### B — Modeled

Prioritization is a formalized, recurring activity with the elements of a framework and explicit ties to strategy. Formal decision roles exist, but financial expedience is the clear arbiter in contested priorities.

**Transition from B to C**

Put prioritization on a cadence more frequent than release, or on a set cadence of its own where releases are on demand or at least weekly. Extend the framework so that it weighs current commitments, technical debt, and aspirational market goals together, and state who decides.

**Verification:** Over the last three releases there were more prioritization events than releases, or, where releases are on demand or at least weekly, the last three events took place on the set cadence; and a decision from the current cycle shows how commitments, technical debt and market goals were weighed, and who decided.

### C — Continuous

Prioritization is a formalized event occurring on a cadence more frequent than release, or on a set cadence of its own where releases are on demand or at least weekly. A strategic prioritization framework accounts for current commitments, technical debt, and aspirational market goals. Decision authority is defined, but not yet tightly linked to budget authority.

**Transition from C to D**

Tie decision authority explicitly to budget authority. Require the prioritization framework to account for current D1-D3 market intelligence and D4 requirements state at each cadence.

**Verification:** A prioritization cycle can be shown to have used current D1-D3 intelligence and D4 requirements state, not a stale snapshot from an earlier cycle.

### D — Integral

Prioritization is a continuous or automatically intervalic activity governed by a constituted framework ratified by key business stakeholders. Current business, market, and customer intelligence actively informs prioritization. Decision authority is explicit and linked to budget authority.

**Transition from D to E**

Connect prioritization to D8 (portfolio investment) and D11 (outcome signals) as live inputs. AI should surface prioritization recommendations; the PM function ratifies or overrides with documented reasoning.

**Verification:** An AI-surfaced prioritization recommendation exists for a real decision, with the PM's ratification or override reasoning recorded alongside it.

### E — Telemetric

Prioritization decisions are AI-assisted, continuously maintained, and fully traceable — every item in the portfolio carries documented tradeoff rationale tied to D1-D3 intelligence, D8 investment thresholds, and D11 outcome signals. PM work shifts from arguing for priorities to ratifying AI-surfaced recommendations and deciding on genuinely novel tradeoffs the model cannot resolve.

**Sustainment:** Sustain: verify that AI-surfaced prioritization recommendations are improving decision quality, not merely accelerating existing biases. Audit tradeoff rationale periodically for systematic patterns that may indicate model drift or authority creep.

## D6. Executive engagement & authority

**Type:** Model-native | **Note:** The progression describes consolidation of structural authority. Authority is maintained structurally, not won through ongoing conflict. Level C's sentence on decisions delegated to agents holds at D and E as well.

**Definition:** The capability to maintain structural authority over portfolio, roadmap, pricing, and release scope decisions through a governed executive interface cadence — where authority is maintained, not negotiated.

### A — Nascent

Authority over portfolio, roadmap, pricing, and release scope is diffuse — held informally by whoever has organizational leverage at a given moment (Sales, Finance, Engineering, individual executives). Product Management coordinates rather than decides.

**Transition from A to B**

Establish a recurring executive interface cadence with defined agenda, documented decisions, and named PM authority for roadmap and prioritization.

**Verification:** Every roadmap or prioritization decision from the current cadence can be traced to a named owner without asking who made it.

### B — Modeled

Authority over portfolio, roadmap, pricing, and release scope is guided by Product Management, but ultimate authority continues to be held by senior leadership. The function is no longer whipsawed by peer organizations — Sales, Finance, and Engineering are no longer contesting day-to-day product decisions — but PM operates under ratification rather than independent mandate.

**Transition from B to C**

Formalize the scope of PM authority explicitly — document which decisions PM makes independently, which require ratification, and which require approval. Where the function delegates a decision to an agent, name the decision and its limits in the same document; the authority remains the function's.

**Verification:** A contested decision can be resolved by referencing the authority document, not by convening a stakeholder meeting, and an agent's authority for a decision it took can be found in the same document.

### C — Continuous

Authority over portfolio, roadmap, pricing, and release scope is held by Product Management and ratified by senior leadership. PM defines the terms of decisions; leadership approves rather than initiates. The scope of unilateral PM authority is explicit and documented, even where it remains narrow. Decisions delegated to agents are named there with their limits.

**Transition from C to D**

Remove ratification from day-to-day portfolio, roadmap, and pricing decisions, class by class, as the record shows that ratification no longer changes the outcome. Keep it for fiduciary exceptions, for what cannot be undone, and for any class where it still does. Reserve senior leadership engagement for portfolio-level strategic conflicts and those exceptions.

**Verification:** PM can make and execute a significant roadmap or pricing decision without waiting for an approval cycle, and each class of decision released from ratification can be shown from the record to have earned it.

### D — Integral

Product Management holds portfolio, roadmap, pricing, and release scope authority on its own terms. Decisions are transparent, documented, and supportable without requiring executive defense. The executive interface cadence governs strategic alignment and exception handling — it is the arena for surfacing conflicts PM cannot resolve unilaterally, not the mechanism by which authority is granted or withheld. Ratification remains only for fiduciary exceptions, for what cannot be undone, and for any class where the record shows it still changes the outcome, and keeping it there does not count against this level. That holds at E as well.

**Transition from D to E**

Instrument decision transparency so that the basis for every major PM decision is visible and auditable to executive stakeholders without a dedicated briefing.

**Verification:** The basis for a major PM decision is visible to an executive stakeholder without that stakeholder requesting a dedicated briefing.

### E — Telemetric

Authority is structurally maintained by the PM function, with AI-assisted transparency making the basis for every major decision visible and auditable to executive stakeholders in real time — executive engagement is no longer about securing permission or defending decisions, but about surfacing strategic conflicts PM cannot resolve unilaterally and ensuring fiduciary alignment at the portfolio level.

**Sustainment:** Sustain: verify that AI-assisted transparency is genuinely informing executive judgment rather than creating audit theatre. Test periodically whether the executive interface cadence is surfacing real strategic conflicts or smoothing them over.

## D7. Organizational evangelism & alignment

**Type:** Model-native | **Note:** AI-assisted, not AI-defined. Not every level transition is defined by AI depth — this dimension tracks organizational reach and coherence.

**Definition:** The capability to propagate product direction continuously and at appropriate fidelity across organizational functions — Engineering, GTM, Leadership — and to surface misalignment signals proactively.

### A — Nascent

Product direction is communicated reactively and inconsistently — teams learn about roadmap decisions when they affect their work, not in advance. Alignment is achieved through repeated one-on-one conversations rather than any systematic mechanism.

**Transition from A to B**

Establish a recurring product direction communication cadence with a consistent format. Define the minimum information Engineering, GTM, and Leadership each need.

**Verification:** Engineering, GTM, and Leadership can each name the current product direction without checking with the PM directly.

### B — Modeled

Product direction is communicated on a defined cadence using consistent artifacts (e.g., roadmap reviews, all-hands updates, written strategy documents). AI assists in drafting and formatting these artifacts but delivery remains manual and audience-undifferentiated.

**Transition from B to C**

Differentiate communication by audience. Engineering, GTM, and Leadership should each receive a rendering of product direction at the fidelity appropriate to their function.

**Verification:** Each audience can act on what they receive without requesting clarification.

### C — Continuous

Product direction is communicated in audience-differentiated form — Engineering receives specification-level context, GTM receives positioning-level context, Leadership receives portfolio-level context. AI assists in producing these differentiated renderings from shared source artifacts, but the propagation cadence remains event-driven rather than continuous.

**Transition from C to D**

Move from event-driven to continuous propagation. Product direction artifacts should update as PM artifacts update.

**Verification:** The last material roadmap change was in every audience's rendering without waiting for the next scheduled communication or event. A person may still check it or send it.

### D — Integral

Product direction propagation becomes continuous rather than event-driven. AI produces audience-differentiated renderings from the current PM artifact set on an ongoing basis. Misalignment detection remains reactive — teams flag inconsistencies when they surface rather than the system surfacing them proactively.

**Transition from D to E**

Add proactive misalignment detection. The system should surface when a team is acting inconsistently with current product direction before that inconsistency becomes a costly handoff failure.

**Verification:** A team's inconsistency with current product direction is flagged by the system before it becomes a costly handoff failure, not after.

### E — Telemetric

Product direction is continuously and automatically propagated across the organization at appropriate fidelity for each audience — all renderings derived from the same underlying PM artifacts without manual reformulation. Misalignment signals are surfaced proactively rather than discovered at handoff.

**Sustainment:** Sustain: verify that automated propagation is accurately representing current product direction and that misalignment detection is surfacing genuine signals rather than noise.

## D8. Portfolio & investment management

**Type:** Model-native | **Note:** Applies in this model because the PM function owns the P&L.

**Definition:** The capability to make start/stop/scale decisions across the product portfolio with explicit AI-assisted investment modeling, continuously reconciled against market intelligence and outcome data.

### A — Nascent

Portfolio decisions (start, stop, scale) are made episodically at planning cycles, based on subjective assessment rather than explicit investment models, with no systematic tracking of whether prior portfolio bets produced expected returns.

**Transition from A to B**

Establish a consistent investment framework for portfolio decisions. Define what information is required to make a start/stop/scale decision and require that information for every portfolio decision. Begin recording the expected return basis for every portfolio bet.

**Verification:** A portfolio decision from the current planning cycle records the expected return basis it was made against, not just the decision itself.

### B — Modeled

Portfolio decisions are made at defined planning cycles using a consistent investment framework. AI assists in assembling investment cases and summarizing portfolio state, but decisions are based primarily on qualitative judgment — no systematic tracking of prior portfolio bet outcomes.

**Transition from B to C**

Connect the portfolio framework to D1-D3 market intelligence and D4 requirements state as explicit inputs. AI should support scenario modeling across portfolio options. Begin tracking whether prior portfolio bets are producing expected returns.

**Verification:** A portfolio decision from the current cycle can be shown to have used current D1-D3 intelligence and D4 requirements state, a scenario was modeled across the options, and the expected returns of earlier bets are being tracked against what has happened since.

### C — Continuous

Portfolio decisions are made using a framework that explicitly incorporates current market intelligence (D1-D3) and requirements state (D4). AI supports scenario modeling across portfolio options. Tracking of prior portfolio bet outcomes begins, but feedback from outcomes into future investment decisions is manual and episodic.

**Transition from C to D**

Close the feedback loop from D11 (outcome measurement) into portfolio investment modeling.

**Verification:** When an outcome signal materially changes the expected return of a portfolio bet, the model shows the change without a manual review being triggered.

### D — Integral

Portfolio investment decisions are continuously modeled against D1-D3 market intelligence and D5 prioritization signals. Prior outcome data (D11) begins feeding into investment modeling automatically, though investment recommendations are AI-surfaced but require significant human assembly before they are decision-ready. Start/stop/scale triggers are defined but remain calendar-driven rather than signal-driven.

**Transition from D to E**

Move start/stop/scale triggers from calendar-driven to signal-driven. AI-surfaced investment recommendations should be decision-ready — the PM function's work shifts from assembling the investment case to ratifying or overriding with documented reasoning.

**Verification:** A start/stop/scale decision can be shown to have been triggered by a signal, not by a calendar date, and an AI-surfaced recommendation required only ratification or override, not manual assembly of the case.

### E — Telemetric

Portfolio investment decisions are continuously modeled against D1-D3 market intelligence, D11 outcome data, and D5 prioritization signals — start/stop/scale decisions are triggered by signal rather than calendar, with AI-surfaced investment recommendations that PM ratifies or overrides with documented reasoning. Portfolio health is a standing metric visible to executive stakeholders (D6) without manual assembly.

**Sustainment:** Sustain: verify that signal-triggered portfolio decisions are preserving strategic coherence and that AI-surfaced recommendations are improving investment quality, not merely accelerating decisions.

## D9. GTM cadence & market activation

**Type:** Model-native | **Note:** Includes pricing maturity arc.

**Definition:** The capability to continuously move product positioning, pricing, messaging, and provisioning decisions from the PM function to market-facing execution — as a continuously maintained model rather than a launch event.

### A — Nascent

GTM execution is episodic and launch-driven — positioning, pricing, and messaging are set at launch, revisited only for major releases, and produced by separate functions (Marketing, Sales, Finance) without a shared PM-owned model driving them.

**Transition from A to B**

Establish a GTM cadence tied to release milestones. Define the minimum artifacts that drive GTM activation, and require them for every release: a positioning statement and a pricing rationale, both PM-owned, and a messaging brief drawn from them, which Product Marketing may own.

**Verification:** The positioning statement and pricing rationale behind the current release are owned by Product Management. The messaging brief is drawn from them, and Product Marketing may own it. Each market-facing function can show that it worked from those of the three that bear on its work. A function may shape the message for its audience and write its own renderings, while the core ideas stay Product Management's.

### B — Modeled

GTM execution runs on a defined cadence tied to release milestones. Positioning, pricing, and messaging are updated at each release using a consistent AI-assisted process. Market-facing functions are briefed from PM-owned artifacts, but produce their own renderings independently.

**Transition from B to C**

Build a shared PM-owned model that drives positioning, pricing, and messaging across all market-facing functions from the same source.

**Verification:** The battlecards, messaging briefs and pricing rationale for the current release are all rendered from the one shared model, and no market-facing function maintains a version of its own.

### C — Continuous

A shared PM-owned model drives positioning, pricing, and messaging across market-facing functions. AI assists in producing function-specific renderings (Sales battlecards, Marketing messaging briefs, pricing rationale) from the shared model. GTM updates remain milestone-triggered rather than continuous.

**Transition from C to D**

Move from milestone-triggered to signal-responsive GTM. The shared model should begin updating in response to D1-D3 intelligence signals rather than only at release boundaries.

**Verification:** The last material competitive move led to a GTM model update, or to a recorded decision against one, without waiting for a new release; and the last market signal that bore on pricing led to a pricing review, with the price changed or held and the reason recorded, without waiting for one either.

### D — Integral

GTM activation becomes push/pull rather than milestone-triggered. Pricing intelligence is continuously available and informs GTM positioning on a formalized but ongoing basis — pricing is no longer set once per release but reviewed and, where the review calls for it, updated in response to market signals on a defined cadence. Market-facing functions can pull current positioning, pricing, and messaging from the shared model on demand, or receive pushed updates when material signals trigger a GTM review.

**Transition from D to E**

Move from formalized continuous pricing review to near-real-time pricing response. Eliminate the remaining dependency on a defined cadence — GTM model updates should be triggered by D1-D3 signals and D11 outcome data directly, without a human scheduling a review.

**Verification:** A GTM model update can be shown to have been triggered directly by a D1-D3 signal or D11 outcome data, without a human scheduling the review that produced it.

### E — Telemetric

Positioning, pricing, messaging, and provisioning are continuously maintained by a shared AI-driven model fed by D1-D3 intelligence and D11 outcome data — market-facing functions consume function-specific renderings from the same underlying model rather than commissioning separate work. Pricing responds to competitive signals and willingness-to-pay data in near-real-time. GTM activation for a new capability is not a launch event but a continuous adjustment.

**Sustainment:** Sustain: verify that continuous GTM activation is preserving positioning coherence across all market-facing functions and that near-real-time pricing is improving revenue outcomes without eroding market trust.

## D10. Experimentation & validation

**Type:** Model-native | **Note:** Subsumption principle — at Level E, this activity is subsumed into the main delivery and feedback cycle. Level E is not better prototyping — it is the disappearance of the prototype track as a distinct practice. Level B's sentence on what an experiment would change and cost holds at C and D as well.

**Definition:** The capability to define hypotheses, design MVPs/increments, validate against market signals, and close the learning loop back to requirements and portfolio decisions.

### A — Nascent

Prototyping and market validation are ad hoc — initiated informally when someone decides they are needed, not connected to a systematic hypothesis framework, and producing findings that are rarely captured in a form that feeds back into requirements or portfolio decisions.

**Transition from A to B**

Establish a hypothesis documentation standard for all prototyping and market validation work. Every experiment should state its hypothesis, success criteria, and intended destination (which D4 requirement or D8 portfolio decision it is intended to inform) before it begins. Before an experiment begins, state also the question the decision needs answered and the question the experiment can answer; what its result would change: the decision, the amount committed up front, or the risk the project is judged at; what it costs, in money and in delay to launch, beside the cost of building the smallest increment that answers the same question and watching it; and who runs it. Where building and watching is cheaper, build and watch. An experiment whose result would change nothing is not run.

**Verification:** A prototyping or validation effort in flight has a stated hypothesis, success criteria, and intended destination on record before it concludes, not reconstructed after the fact, and its record states what its result would change and what it costs beside building and watching.

### B — Modeled

Prototyping and market validation run on a defined process with explicit hypothesis documentation. AI assists in synthesizing validation findings and comparing outcomes against hypotheses. The parallel track remains clearly separate from production delivery — findings must be manually reformulated into D4 requirements before engineering can act on them. Each experiment is bought like any other investment: its record states what its result would change and what it costs beside building and watching.

**Transition from B to C**

Connect validation findings directly to D4 (requirements) without manual reformulation. AI should assist in translating validated hypotheses into specification-ready form.

**Verification:** A validated hypothesis can move into engineering without a separate requirements-authoring step.

### C — Continuous

The parallel prototype track is formally integrated with the main delivery cycle — validated hypotheses flow directly into D4 (requirements) without manual reformulation, and the prioritization framework (D5) treats validation findings as first-class inputs. AI assists in accelerating prototype construction and synthesizing market signals. The parallel track remains distinct but its output latency is visibly shorter than at Level B.

**Transition from C to D**

Reduce the cycle time of the parallel track until it approaches the cadence of the main delivery cycle.

**Verification:** The elapsed time from hypothesis to validated finding is measured and trending toward the main delivery cycle time.

### D — Integral

The velocity of the parallel prototype track matches or approaches the main delivery cycle — at this level the distinction between prototype and production-ready begins to dissolve as a practical matter. When a hypothesis is validated, the prototype artifact is often production-worthy by the time validation is complete, and the decision of whether to promote it or discard it is a product decision, not a technical one. The parallel track still exists as a named practice, but its output is indistinguishable in quality and cadence from the main track.

**Transition from D to E**

Remove the named distinction between the prototype track and the main delivery cycle. At Level E, hypotheses enter D4 (requirements) directly — there is no separate prototype intake path.

**Verification:** The organization cannot point to a prototype environment or a validation sprint as distinct from its normal delivery motion.

### E — Telemetric

The experimentation and validation activity has been subsumed into the main delivery and feedback cycle — there is no separate prototype track. A well-formed hypothesis enters D4 (requirements), moves through D5 (prioritization), ships, and is validated by D11 (outcome measurement) within the same cycle time D12 measures.

**Sustainment:** Sustain: verify that the subsumption of the parallel track is a consequence of cycle time maturity and not a result of abandoning validation discipline. Hypotheses are still being formally stated and evaluated — they are simply moving through the main track rather than a parallel one.

## D11. Analytics & outcome measurement

**Type:** Model-native | **Note:** This is the PM-function view of instrumentation — product outcome measurement, not delivery-system observability (`STD-SDLC-MM` D12). Failure classification vocabulary at Level D is borrowed from `STD-PRIORITIZATION-MM`. Where a product the function manages contains AI, Level C's sentence on wrong outputs and users' checks holds at D and E as well. A wrong output from AI in a product is a product outcome measured from Level C; it is not the "model error" of the four failure classes at D and E, which is the prioritization model's error. The rate of wrong outputs may come from engineering's evaluation of the product's AI, which `STD-SDLC-MM` D12 asks for at its Level D; the two models are scored apart. Level B's words on a measure the function can read hold at C, D and E as well.

**Definition:** The capability to continuously measure whether PM decisions are producing intended results — revenue impact, adoption, retention, customer satisfaction — and feed those signals back into upstream dimensions as a closed loop.

### A — Nascent

Outcome measurement is retrospective and anecdotal — success is assessed informally after the fact, based on revenue reports or customer complaints rather than instrumented product signals. The PM function has no standing view of whether its decisions are producing intended results.

**Transition from A to B**

For every major initiative, record the expected outcome, measure, owner, and review date before commitment. Name a measure the function can read today, or make building the means to read it part of the commitment.

**Verification:** The PM function can state what success looks like for each major initiative in flight, before delivery and not after, and can read the named measure or show the work that will let it by the time of the review.

### B — Modeled

Major initiatives receive scheduled outcome reviews, each against a measure the function can read by the time of the review. AI assists in assembling outcome data and comparing realized results against original hypotheses. Outcome measurement is initiative-scoped — there is no standing view of portfolio-level outcome performance, and findings do not automatically feed back into D1 or D5.

**Transition from B to C**

Extend outcome tracking to all material decisions, not only major initiatives. Establish a benefits register and require scheduled outcome reviews for every tracked decision. Where a product the function manages contains AI, add to the tracked measures how often its AI's outputs are wrong in use, and how often users check, correct or discard them before acting.

**Verification:** A benefits register entry exists for a material decision outside the initiative-scoped set that previously would have gone untracked. Where a product the function manages contains AI, the PM function can state both rates, current, for a feature whose output comes from AI.

### C — Continuous

Outcome measurement is systematic and covers all material prioritization decisions, not only major initiatives. A benefits register links each decision to its expected outcome, measure, owner, and review date. AI assembles outcome evidence packages at scheduled review points. Findings are manually surfaced to D5 and D8 — the feedback is present but not automatic. Where a product the function manages contains AI, the tracked measures include how often its AI's outputs are wrong in use and how often users check, correct or discard them before acting.

**Transition from C to D**

Automate outcome anomaly detection. AI should surface results diverging materially from expectations without waiting for a scheduled review.

**Verification:** An outcome anomaly is surfaced by the system before a scheduled review would have caught it.

### D — Integral

Outcome measurement operates continuously rather than at scheduled review points. AI surfaces outcome anomalies without waiting for a scheduled review. Findings begin feeding automatically into D5 and D8, though the connection to D1 (market discovery model recalibration) remains manual. The PM function can distinguish execution failure from forecast error at this level, but cannot yet systematically distinguish model error or intent failure.

**Transition from D to E**

Close the full outcome feedback loop to D1 (market discovery). The PM function should be able to distinguish all four failure classes (execution failure, forecast error, model error, possible intent failure) and route each to its correct correction path.

**Verification:** The PM function's own account of a miss names one of the four specific failure classes, not a generic "execution" catch-all.

### E — Telemetric

Outcome measurement is a continuously operating, AI-assisted feedback layer — revenue impact, adoption, retention, customer satisfaction, and competitive response are instrumented and visible in real time, feeding back automatically into D1, D5, D8, and D9. The PM function can distinguish all four failure classes and routes each to its correct correction path. PM analytical work shifts from assembling outcome data to interpreting AI-surfaced anomalies and deciding on responses the model cannot resolve.

**Sustainment:** Sustain: verify that the continuous outcome measurement layer is surfacing genuine anomalies rather than generating noise, and that the four-way failure classification is being applied rigorously rather than defaulting to execution failure as the catch-all explanation.

---

## D12. Feedback loop velocity

**Type:** Model-native (compare `STD-SDLC-MM` D13) | **Note:** PDLC's measurement frame is the full PDLC chain (D1–D11) rather than the engineering delivery chain. Slow feedback is an existential threat; fast feedback is a going-concern advantage. Level C's sentence on waiting holds at D and E as well.

**Definition:** The end-to-end cycle time from signal — market, user, outcome, competitive — to shipped and validated response, as a property of the whole PM system rather than any individual stage.

### A — Nascent

End-to-end cycle time from signal to shipped response is unmeasured and dominated by handoffs between disconnected stages and teams. The organization cannot say how long it takes to respond to a market shift, a competitive move, or a customer outcome signal.

**Transition from A to B**

Instrument end-to-end cycle time across the D1-D11 chain. Define what counts as a signal (market shift, competitive move, outcome data point, customer feedback escalation), what counts as a shipped response, and begin measuring elapsed time between them.

**Verification:** The organization can state, in a specific unit of time, how long it took to respond to the most recent market shift or competitive move.

### B — Modeled

Cycle time is measured retrospectively for major releases or strategic pivots, but is not tracked continuously and is not used to identify which handoff in the PM chain is the current bottleneck.

**Transition from B to C**

Move from retrospective measurement to continuous tracking. Cycle time should be a standing metric, broken down by stage and handoff across the D1-D11 chain, so the organization can identify which handoff currently dominates total cycle time. Separate the time work is being done from the time it waits, and count the waits by kind: on a ratification or decision, on an answer, on a review, on a scheduled cycle. Where generation takes minutes, the cycle is mostly waiting, and a view by stage alone will look for the constraint in the wrong place.

**Verification:** Cycle time is reported as a standing metric broken down by stage and handoff, not recomputed specially when someone asks, and it states how much of the cycle was work and how much was waiting, with the waits counted by kind.

### C — Continuous

Cycle time is tracked continuously as a standing metric, broken down by stage and handoff across the D1-D11 chain — the organization can identify which handoff currently dominates total cycle time, though addressing it requires separate prioritization and planning work. Working time is separated from waiting time, and waits are counted by kind.

**Transition from C to D**

Make bottleneck resolution a routine prioritization input. When D12's measurement identifies a dominant handoff bottleneck, closing it via the relevant dimension's next maturity step should be treated as comparable in priority to feature work.

**Verification:** A bottleneck D12 identified has a corresponding prioritized work item addressing it, not just a measurement sitting unacted on.

### D — Integral

Improving cycle time is a routine input to prioritization across D1-D11 — when D12's measurement identifies a dominant bottleneck, closing it via the relevant dimension's next maturity step is treated as comparable in priority to feature work.

**Transition from D to E**

Compress cycle time to days-not-months on the dominant signal types. Verify that D10's experimentation and validation activity is beginning to merge with the main delivery cycle — the parallel prototype track should be visibly shrinking as a distinct practice.

**Verification:** A dominant bottleneck closes within a days-not-months window, not the months-long cadence the organization operated on previously.

### E — Telemetric

End-to-end cycle time is short enough to be a competitive differentiator, operating on a days-not-months cadence. At this level, D10's experimentation and validation activity has been subsumed: a validated idea is no longer a parallel-track activity but a property of the cycle itself.

**Sustainment:** Sustain: verify that cycle time compression is preserving strategic coherence and human authority rather than amplifying speed at the cost of governance. Audit whether the D10 subsumption is complete — its disappearance should be a consequence of cycle time maturity, not a result of abandoning validation discipline.
