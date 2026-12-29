# Changelog — AI-Native PDLC Maturity Model

## v1.5.1 — 2026-12-29

**Three tests put right, and one step with them.** Each test asked for something that its own level doesn't describe, or that a higher level does. D9's step from A to B, and its test, now say that Product Marketing may own the messaging brief. The words were approved by David Facer on 12/29/2026 ("Yes, I approve everything on this page"), and drafted by DT2 after a fresh reading of all 36 tests against their levels, by a reader who had not seen earlier ones.

| Dimension | A score taken against v1.5.0 may move |
|---|---|
| D5 | An A may read B where the method, its tie to strategy and who decides are plain to see, and the backlog's whole order couldn't be reconstructed. A B may read A where its tie to strategy or who decides can't be seen without asking, or where a contested decision of the current cycle, or the last one where the cycle had none, has no rationale on record. |
| D7 | A C may read D where every audience's rendering is kept current and a person still checks or sends it. A D may read C where changes go out automatically, but on a schedule that leaves renderings behind the direction. |
| D9 | An A may read B where Product Marketing owns a messaging brief drawn from Product Management's positioning and pricing, or where market-facing functions work from the artifacts that bear on their work, shape the message for their audience and write their own renderings. A B may read A where a function can't show that it worked from those that bear on its work, or has changed a core idea without Product Management's agreement. The core ideas are who the product is for, the problem it solves, the advantage it claims, and the basis of its price. |

A change at one level can move a score at any level above it. No level, sustainment, definition or note changed, and no other transition.

Changed: the three tests, D9's step from A to B and the version line in `ai_native_pdlc_maturity_model.md`; the same step as D9's essay tells it, in `deep_dives/d9.md`; and the version and commit that `short_form.yml` cites. Work Item OKF-TOGAF#306.

## v1.5.0 — 2026-12-29

**The model brought up to how AI-native product work is done now.** The words were approved by David Facer on 12/28/2026 ("Yes, I approve the PDLC words. I've reviewed them.", and for what two trials then changed, "Yes, I approve the SDLC page and both PDLC choices" and "Yes, I approve the changed PDLC words"). DTOG and DT2 drafted them, and DT2 made the last changes.

**D1–D3 now cite the shared intelligence layer at v1.5, in SDLC `v1.6.1`,** where they cited v1.3, at `v1.5.0`. This model writes no D1–D3 text of its own. The SDLC model's changelog says what changed in the layer, and how a D1–D3 score can move.

**Every way a score can move in this model's own text:**

| Dimension | A score taken against v1.4.0 may move |
|---|---|
| The note on people and agents | Either way, in any dimension that names a function. Up, where a test couldn't be applied to one person with several agents. Down, where a function's people have what the level asks and its agents don't. |
| Any dimension | A level scored from its description or its test alone may move, if the other didn't hold. A level lost only because the practice had gone past what it describes may be regained. |
| D4, D6, D10, D11 and D12 | A score above the level that first asks for it may fall below that level where the builder's decisions, the decisions delegated to agents, what an experiment would change and cost, a measure that can be read, or waiting counted apart is not kept up. |
| D4, D5, D8 and D11 | An E may read D where an agent ratifies or decides on its own recommendations, or does so with no delegation by name and limits. A D may read E where it was held there only because an agent, and not a person, ratifies or decides, on another's recommendations and within such a delegation. |
| D4 | A C may read B where a tool can consume a specification that does not say what the builder may decide or what it does at a gap. |
| D5 | A C may read B where prioritization keeps no cadence more frequent than release, or set of its own where releases are on demand or at least weekly, or where a decision doesn't show how commitments, technical debt and market goals were weighed, or who decided. A B may read C where releases are on demand or at least weekly and prioritization keeps a set cadence of its own. |
| D6 | A C may read B where agents take decisions the authority document does not name. A D may read C where ratification was dropped without the record to support it, or is still kept for some other class of decision that isn't a fiduciary exception, can be undone, and has no record of ratification changing the outcome. A C may read D where it was held there only because it kept ratification for what can't be undone, or for a class where the record shows it still changes the outcome. |
| D7 | An E may read D where an agent's inconsistency with the direction goes unflagged. |
| D8 | A practice held at B by a test meant for D may read C. One held at C by a test meant for E may read D. |
| D8 | A C may read B where no scenario was modeled across the options, or earlier bets' returns aren't tracked. A D may read C where a recommendation needs only ratification and a change in a bet's return isn't shown without a review. An E may read D where decisions are triggered by signal and a recommendation still needs its case assembled by hand. |
| D9 | A practice held at B by a test meant for D may read C. |
| D9 | A C may read B where a function keeps its own version of the battlecards, briefs or pricing rationale. A D may read C where the last material competitive move, or the last market signal that bore on pricing, was not answered or waited for a release, or where a price was held with no reason recorded. A C may read D where it was held there only because a pricing review held the price, with the reason recorded, or because no market signal had come since the last release. |
| D10 | A B may read A where an experiment's record does not state what its result would change and what it costs beside building and watching. |
| D11 | A practice held at A for not covering every item may read B. A B whose measures can't be read by the time of the review may read A. |
| D12 | A C may read B where the cycle is tracked by stage and waiting is not separated. |

Where a level's rule builds on the level below it, a change at one level can move a score at any level above. A practice scored against this version reads each changed dimension from its lowest changed level up.

The five levels, their names and the nine definitions stand.

Changed:
- `ai_native_pdlc_maturity_model.md`: three reading notes; D4, D5, D6, D10, D11 and D12 at their levels, steps and tests, with the notes on D4, D6, D10, D11 and D12; D9 at Level D and in two tests; three tests of D8; the version line and the D1–D3 basis line.
- `deep_dives/`: ten of the twelve essays; D7's and D8's stand.
- `short_form.yml`: 17 of its 45 cells.
- `README.md`: its link to the layer.

Work Item OKF-TOGAF#306.

## v1.4.0 — 2026-11-18

**D1–D3 now cite the shared intelligence layer at v1.3, in SDLC `v1.5.0`.** This model writes no D1–D3 text of its own. Its basis line moves from STD-SHARED-INTELLIGENCE v1.2, at SDLC `v1.4.3`, to v1.3, at `v1.5.0`, ratified by David Facer on 2026-10-18 and released in SDLC `v1.5.0`. What D1–D3 measure changes with it: how current the intelligence is when a question arrives, not how often it is updated. SDLC's `v1.5.0` changelog says what changed in the layer.

**How a score can move:** D1–D3 against this tag are scored with SPEC-D6-SCORE v1.6, by the PDLC instrument's rule 10; against v1.3.0 and earlier they stay v1.5's, and the two are not comparable, in the three ways SDLC's `v1.5.0` changelog names. D4–D12 are unchanged.

Changed: the matrix's version line and its D1–D3 basis line, and the README's link to the layer. Work Item OKF-TOGAF#213.

## v1.3.0 — 2026-11-14

**Two clauses for a product that contains AI, in D4 and D11.** Where a product the PM function manages contains AI, D4 asks at Level C that the specification of each feature whose output comes from AI states what a wrong output looks like and how a user can check the output before acting on it, and D11 asks at Level C that the tracked measures include how often its AI's outputs are wrong in use and how often users check, correct or discard them before acting. Each clause is added to the step from B to C, its verification and Level C, and each dimension's note carries it to D and E. D11's note gains two sentences, on model error and on engineering's evaluation of the product's AI. No existing word changed, and no dimension was added.

**How a score can move:** a function whose products contain no AI moves nowhere. A function managing a product with AI that was scored C, D or E on D4 or D11 against v1.2.5 or an earlier version keeps that score at the version it was taken against; against this version it holds C or above on either dimension only once it meets that dimension's clause. No saved assessment's shape changes. Work Item OKF-TOGAF#221.

## v1.2.5 — 2026-10-17

**Layout only: text-neutral under STD-MODEL-PARTS v1.1.** Each of D4–D12's tables is written in the model family's common form (§5.1, §5.2): the dimension under its own second-level heading, each level under `### A — Nascent`, its step onward as `**Transition from A to B**` with its `**Verification:**` line, and the sustainment at E as `**Sustainment:**`. Every cell is kept word for word; row E's verification cell, a dash, has no text to keep. The reading rules take the common title, *How to read this model*. No word of any level, transition, verification, sustainment, definition, note or reading rule changed, as the release check's text-neutral test shows against v1.2.4; scores against v1.2.4 are unaffected. Work Item OKF-TOGAF#205.

## v1.2.4 — 2026-10-17

A wording release under the model family's parts standard (STD-MODEL-PARTS v1.1). No level, transition or verification changed, and no score against v1.2.3 is affected.

- The level-names section is the five names and a pointer to the family's one home for them, `family_maturity_levels.md` in the SDLC repository at v1.4.2, in its own section before the reading rules. Its table, its list of the family's models and its closing sentence go.
- D1–D3 stand under their own range heading, `## D1–D3. Shared Intelligence Layer`, with a basis line naming the layer at SDLC v1.4.3, its common-form tag; their text there is the same as at v1.4.0. PDLC's own deltas on D1 and D3 stay.
- The model no longer describes the family's other models: the three group headings go; the opening and the family-position line keep what they say of PDLC, the latter corrected, since D4 is this model's own; D4's, D5's, D11's and D12's notes cite the other models by standard ID (`STD-SDLC-MM`, `STD-PRIORITIZATION-MM`).
- Pre-AI and Exempt are named by their source, the EA model's text at v1.1.2.
- The README links the family's models page, says D1–D3 come from the shared layer at v1.4.3, and states the version rule.
- `tools/release-check.js` and `tools/model-parser.js` are the practice's template's current copies; `short_form.yml` cites this release's text commit.

## v1.2.3 — 2026-10-08

**One line, and nothing else.** The level names line said the names are identical across "(SDLC, PDLC, and Prioritization)": it now names all four models, Enterprise Architecture included, by their current names, as the Portfolio Prioritization model's v1.4.1 does. No level, transition or verification changed. Found by CC in aimaturitymodels.com's full digest while fixing the same line in the Portfolio Prioritization model (OKF-TOGAF#169).

## v1.2.2 — 2026-10-08

**The matrix's own version line, corrected.** v1.2.1 changed two notes in the matrix and left its version line reading 1.2.0. It now names this release, and says what v1.2.1 did. Nothing else changed. Found by an outside reading of aimaturitymodels.com's full digest (OKF-TOGAF#169).

## v1.2.1 — 2026-10-07

**A name, four times, and nothing else.** The standalone model that D5's note and D11's note point to was renamed the AI-Native Portfolio Prioritization Maturity Model at its own v1.4.0 (formerly the AI-Native Product Prioritization Maturity Model). This model's D5 and D11 notes, and the D5 and D11 deep-dives, now use the new name. No level, transition or verification clause changed; scores against v1.2.0 are unaffected.

## v1.2.0 — 2026-07-28

Added `deep_dives/` — narrative-style Per-Dimension Deep-Dive essays for all 12 dimensions, for aimaturitymodels.com's Deep-Dive pages (matching the SDLC model's own precedent). D1–D3 reuse the SDLC repo's ratified Shared Intelligence Layer essays directly, each with one added paragraph naming this model's own delta (D1's portfolio-investment feed into D8; D3's absorption of strategic synthesis; D2 carries no delta and is reused verbatim). D4–D12 are authored fresh, grounded in this matrix's own v1.1.0 locked content including the per-transition verification clauses. No change to any dimension's underlying maturity-state content — this adds narrative essay content, it does not revise the matrix itself.

## v1.1.0 — 2026-07-28

Added a **Verification** clause to every A→B, B→C, and C→D transition across D4–D12 (36 new clauses), matching the family's own precedent — SDLC's D4–D13 each carry an explicit, practical test of whether the destination state was actually reached, not just claimed. Where a transition already carried an informal "The test: ..." sentence (present in some but not all of D5–D11), it's reformatted as an explicit **Verification:** clause with the same substance, not rewritten. Level E's own row is unchanged — its existing "Sustain: ..." text already serves this purpose at the top of the ladder, per the same convention SDLC uses (a sustainment note instead of a further transition).

No change to any dimension's underlying maturity-state content — the Level descriptions and existing transition guidance are unchanged; this adds a missing verification layer, it does not revise what "good" looks like at any level.

## v1.0.0 — 2026-07-27

First locked baseline, repo created. Content originates from David Facer's own working draft (section 5 of the family's original brief, filed verbatim 2026-07-21), held pending two conditions:

1. **Family-wide level vocabulary lock** (resolved 2026-07-24): the draft's placeholder names (Initial / Emerging / Structured / Integrated / Adaptive) are replaced throughout with the locked family vocabulary (Nascent / Modeled / Continuous / Integral / Telemetric), identical to the SDLC and Prioritization models.
2. **Sequencing gate** on this practice's own AI-native SDLC maturity reaching a stated threshold (resolved 2026-07-27): both halves of the gate condition — the SDLC model's own D6 dimension closing, and its D4 dimension incrementing off its floor level — are now met.

Also at lock: D1–D3 (Market discovery & definition, Buyer/user persona development, Positioning & competitive intelligence) are extracted to `shared_intelligence_layer.md` in the SDLC repo — the same canonical, shared source that model's own v1.2.0 already inherits from — rather than carrying a locally-maintained copy. That local copy had drifted from the ratified canonical text (different structure and wording) since the draft predated the Shared Intelligence Layer's own ratification by two days; this lock replaces it with a reference plus this model's own PDLC-specific deltas, rather than reconciling a divergent copy.

D4 (Requirements management) is *not* extracted alongside D1–D3 — it carries its own full ladder, diverging from the SDLC model by design (traceability extends upstream to market/user signal and downstream to portfolio investment; the PM function owns that bridge). D5–D11 are PM-native, with no SDLC equivalent. D12 is this model's own feedback-loop-velocity dimension.

No content changes beyond the two corrections above — the underlying maturity-state definitions are unchanged from the original draft.
