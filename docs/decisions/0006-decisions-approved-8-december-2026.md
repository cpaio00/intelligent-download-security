# 0006 — Decisions approved at the third supervision meeting

- **Date:** 2026-12-08 (recorded 2026-12-10)
- **Status:** Accepted (approved by the supervisor on 8 December 2026)

**Context.** Table 4.4 of the Investigation Report lists the decisions that depend on results not yet available. At the third supervision meeting, on 8 December 2026, the supervisor approved four of them. The other decisions are taken when they arise (README, Section 10).

**Decisions.**

| Decision | When it applies | Approved option | Requirement |
|---|---|---|---|
| Size of the training data | After E4, if not all training weeks fit within the memory margin | The complete 40-week partition on the laptop; otherwise an approved higher-memory computer; otherwise a documented sample stratified by week and class. Validation, calibration and test weeks stay complete ([ADR 0004](0004-training-size-and-memory.md)) | N4 |
| Number of boosting rounds | Before the models are trained | The fixed 500 rounds of the reference configuration for the server model (Model A). The local model (Model E) is reduced separately, on validation weeks only. The test weeks are never used to choose rounds | N6 |
| Minimum coverage of the parity corpus | Before the formal parity test (E2) | The proposed minimum counts per corpus category (Table 2.16 of the report) are engineering coverage targets, not statistical standards. A category below its minimum is reported as insufficiently covered, and no claim of comprehensive parity is made for files of that kind | F2 |
| Retention of server access logs | Before the prototype server is tested (E6) | Disable persistent access logging that records IP addresses and keep only non-identifying operational data; any upstream proxy or hosting logs that cannot be disabled are documented and brought to the supervisor for approval | N2 |

The supervisor also advised that any reduction made during the project must be shown and justified in the FYP Part 2 report.

**Consequences.**
- The number of rounds for the server model is fixed before training.
- Point 4 of the original proposal in ADR 0004 (choosing the number of rounds by batch-scoring validation) is replaced for the server model.
- Any change to these decisions is recorded with its reason and approved before it is applied.
