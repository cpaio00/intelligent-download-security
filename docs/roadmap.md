# SentinelPE Development Roadmap

> Working plan, not evidence of progress. A task is complete only when its exit evidence exists. Dates follow Table 1.10 of the Investigation Report (submitted on 9 December 2026). Module dates: FYP Part 2 classes begin on 15 February 2027, the FYP document and source code are due on 12 May 2027, and the presentation is on 17 May 2027.

## Scope guardrails

Local-first static detection of Windows PE files with consent-based escalation to a server classifier (core, per the approved proposal). Out of scope: execution or detonation, live malware binaries, behavioural sandboxing, URL/archive/non-PE formats, automatic uploads, model variants beyond the server and local models, research with human participants beyond the anonymous survey run under the approved ethics application, and any pre-release quarantine claim not demonstrated by the feasibility gate.

## Phase 1 — Investigation (October–December 2026) — complete

- [x] Literature and document analysis; research gap (Investigation Report Chapter 2).
- [x] Scope, requirements, data and evaluation design.
- [x] Ethics application with the survey documents approved (2 December 2026).
- [x] Objective 4 reduced on the supervisor's advice (2 December 2026; [ADR 0005](decisions/0005-reduced-objective-4.md)).
- [x] Supervisor approval of the decisions in [ADR 0006](decisions/0006-decisions-approved-8-december-2026.md) (8 December 2026).

**Exit evidence:** Investigation Report, submitted on Moodle on 9 December 2026. Supervision meetings on 5 November, 2 December and 8 December 2026.

## Phase 2 — Feasibility and data (December 2026, from 10 December)

- [ ] Chrome download-lifecycle test (E5), time-boxed to two weeks; workflow decision (architecture Section 5).
- [ ] Download the EMBER2024 PE subsets one at a time, measuring the disk space used; vectorise to memory-mapped files; run the data audit (E1): weeks from metadata, labelled counts per week and class, unlabelled records. Gate G1.
- [ ] Run the feasibility kit on the laptop (`feasibility/RUN_ON_LAPTOP.md`).
- [ ] Memory sweep on real data (E4); training size chosen in the approved order ([ADR 0004](decisions/0004-training-size-and-memory.md)).
- [ ] Build the parity corpus manifest (benign and malformed files, with SHA-256, source and licence) against the approved minimum counts ([ADR 0006](decisions/0006-decisions-approved-8-december-2026.md)).
- [ ] Start the JavaScript feature extractor.

**Exit evidence:** E5 record and workflow decision; audit tables confirming or revising the split; memory CSVs and the recorded training size.

## Phase 3 — Parity and server model (January 2027)

- [ ] Complete parity testing for all twelve feature groups (E2, O1). Gate G2.
- [ ] Train the full-feature server model on the training weeks with the fixed 500 rounds of the reference configuration.

**Exit evidence:** per-group pass/fail table with mismatch analysis; server model with validation results.

## Phase 4 — Local model and calibration (February 2027)

- [ ] Train the compact local model on passing groups (O2); reduce it on validation weeks only.
- [ ] Export with `dump_model()`; validate the JavaScript evaluator against Python on identical vectors (E3); measure file size and browser inference latency.
- [ ] Fit the operating-point thresholds and the escalation bands for the 10%, 20% and 30% upload rates on calibration weeks 47–52; freeze all settings. Gate G3.
- [ ] Update the evaluation code in `ml/` to the reduced Objective 4 ([ADR 0005](decisions/0005-reduced-objective-4.md)) before any test week is scored.

**Exit evidence:** local model, equivalence results and measurements; frozen evaluation configuration.

## Phase 5 — Routing evaluation and prototype (March 2027)

- [ ] Run the offline routing evaluation on test weeks 53–64 once (E7, O4).
- [ ] Build the extension and FastAPI server.

**Exit evidence:** recall and realised false-positive rate for the four strategies at the three upload rates; Random Routing percentiles over 1,000 repetitions; the decision rule applied once; per-week results.

## Phase 6 — Integration and testing (April 2027)

- [ ] Consent flow, SHAP output and failure-injection tests (E6, O3).
- [ ] Measure the latency components in the prototype (O3).

**Exit evidence:** failure-injection record (every state → UNSCANNED); latency measurements.

## Phase 7 — Report and submission (May 2027)

- [ ] Final report, limitations and demonstration. Any reduction made during the project is shown and justified in the report.

## Critical path

1. Data audit confirms the split, and the laptop memory sweep fixes the training size.
2. Parity testing decides the local feature set.
3. Models and frozen thresholds.
4. Offline routing evaluation (independent of the extension).
5. Prototype and failure-injection tests.
