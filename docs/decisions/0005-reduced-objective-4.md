# 0005 — Reduced Objective 4: three upload rates and four strategies

- **Date:** 2026-12-02 (recorded 2026-12-10)
- **Status:** Accepted (supervisor's advice at the second supervision meeting, 2 December 2026). Supersedes [ADR 0003](0003-routing-comparison-criterion.md) and amends [ADR 0001](0001-objective-mapping.md).

**Context.** The supervisor reviewed the four objectives on 2 December 2026. She found Objectives 1 to 3 feasible and advised that Objective 4 be toned down to reduce the execution risk for a single undergraduate project.

**Decision.** As set out in Sections 1.4, 2.3.4 and 3.2.3 of the submitted Investigation Report:

1. Objective 4 compares four strategies on the same test population at three target upload rates: 10%, 20% and 30%. The targets apply to the calibration weeks, where each escalation band is fitted to contain that share of files; the upload rate reached on the test weeks is reported beside each target.
2. The four strategies are Always Local, Always Server, Confidence Routing and Random Routing. Oracle Routing and the recall–upload curves in 5% steps are no longer part of the design.
3. Random Routing escalates exactly the number of test files that Confidence Routing escalated, from the same test population, and is repeated 1,000 times at each upload rate with recorded seeds. The mean and the 2.5th and 97.5th percentiles of its recall and false-positive rate are reported. The repetition stability test of ADR 0003 is no longer needed.
4. At a given upload rate, Confidence Routing is considered better than Random Routing only if its recall is above the 97.5th percentile of the Random Routing repetitions and its realised false-positive rate is no higher than their mean. Recall and false-positive rate are also reported for every strategy in every test week.
5. Sub-question SQ2 and its margin δ are removed. The main research question is unchanged.
6. Latency is measured in the prototype as part of Objective 3 (experiment E6), not Objective 4.

**Consequences.**
- The percentiles describe only the variation caused by random selection. They do not describe differences between weeks, so per-week results are reported beside them. The results are evidence about the EMBER2024 test period, not a general significance test.
- The evaluation code in `ml/` was written for the earlier design and must be updated in FYP Part 2 before the routing evaluation (E7) is run.
