# SentinelPE Testing and Evaluation Plan

> **Status: proposed protocol.** No test here has been run on the project's implementation or on the development laptop. Exploratory feasibility checks run in a cloud workspace are recorded separately in [`feasibility-audit.md`](feasibility-audit.md) and do not complete any test below. Automated tests of the initial implementation exist ([`tests/README.md`](../tests/README.md)). They run on synthetic development models in headless Chromium, so they show that the workflow and failure handling behave as designed. They do not complete any test that requires the project's real models or Google Chrome on Windows. Record environment, outputs, failures and evidence before marking a test complete.

## 1. Evidence types

Each objective produces a different kind of evidence, and each supports only its own claim.

| Objective | Evidence | Cannot show |
|---|---|---|
| O1 | Extraction parity between JavaScript and thrember | Anything about detection |
| O2 | Detection on labelled EMBER2024 records | Browser correctness, except for groups that passed O1 |
| O3 | Correct workflow, consent and failure handling, and its response time | Detection performance |
| O4 | Recall at upload rates of 10%, 20% and 30%, compared with random escalation of the same number of files | Performance outside the EMBER2024 test period or under real-world prevalence |

## 2. Chrome feasibility (benign files, disposable profile)

| ID | Test | Acceptance |
|---|---|---|
| CH-01 | Event sequence with timestamps | Recorded and repeatable |
| CH-02 | Delaying filename determination | Outcome recorded |
| CH-03 | Pause, resume, cancel | State and filesystem observations recorded |
| CH-04 | When the file becomes readable in Downloads | Established for each state |
| CH-05 | Analysed bytes vs delivered bytes | Digests compared |
| CH-06 | Service-worker restart; concurrent downloads | Behaviour recorded |

Pre-release analysis is adopted only if the file is inaccessible until a decision and the analysed bytes equal the delivered bytes, repeatably. Otherwise the user-selected workflow is the only workflow.

## 3. Input validation

| ID | Input | Expected |
|---|---|---|
| PE-01 | Valid benign PE | Features extracted |
| PE-02 | Non-PE renamed `.exe` | UNSCANNED |
| PE-03 | Truncated PE | UNSCANNED, no crash (feasibility finding: truncated files with intact headers are accepted by the exploratory parser and by thrember; policy to be decided) |
| PE-04 | Invalid offsets or headers | UNSCANNED, bounded memory |
| PE-05 | Empty file | UNSCANNED |
| PE-06 | Above size limit | UNSCANNED before parsing |
| PE-07 | Same file twice | Identical features and result |

No file is ever executed.

## 4. Feature parity (O1)

**Corpus:** benign files from clean Windows installations and licensed open-source builds; files built for the purpose (32-bit, 64-bit, .NET, signed, packed); systematically truncated and corrupted variants. Each recorded with SHA-256, source and licence. No malware binaries, so parity on unusual malicious structures is covered only indirectly (stated limitation).

**Rules (fixed before testing):**

| Feature type | Rule |
|---|---|
| Integer | Exact equality |
| Categorical | Exact equality of the encoded value |
| Floating point | Compared as 32-bit floats (the reference casts its final vector to float32). Differences reported in ULP; a group whose only differences are 1 ULP passes only if local-model predictions on the corpus are unchanged |
| Array / hashed | Length and order first, then element-wise; same hash function and sign convention as scikit-learn `FeatureHasher` |

A group that fails is excluded from the local model by design; an extraction failure on a particular file produces UNSCANNED.

**Expected difficulty (planning expectation, not a result):** byte-level groups (general, byte histogram, byte-entropy) most straightforward; strings depend on Python regex behaviour; header, section, data-directory, import, export and rich-header groups depend on pefile behaviour; Authenticode (signify) and PE-format warnings (pefile messages) expected to be impractical.

**Evidence:** corpus manifest (hashes, not binaries), machine-readable comparison output, mismatch analysis, automated tests.

**Tooling (feasibility kit):**
- `feasibility/corpus_tools/` rebuilds a 106-file benign corpus from pinned, licensed wheels and verifies each file by SHA-256.
- `feasibility/parity/run_parity.py` applies the rules above group by group.
- Packed and malware-like structures are still not covered.

## 5. Model-inference equivalence

| ID | Test | Acceptance |
|---|---|---|
| ML-01 | JavaScript evaluator vs Python on identical EMBER2024 vectors of both classes | Raw scores equal; any probability difference reported |
| ML-02 | Categorical splits and missing values | Covered by ML-01 vectors |
| ML-03 | Exported model size and browser load/inference time | Measured and reported |
| ML-04 | Wrong feature count or schema version | Rejected → UNSCANNED |

**Synthetic stage (method check, not ML-01):** `feasibility/equivalence/` generates six models covering numeric, categorical, NaN, zero-as-missing, `use_missing=false` and boundary inputs, from 50 to 500 trees. It requires bit-identical raw scores in Node and in Chrome, and an empty test set counts as a failure. ML-01 itself still needs EMBER2024 vectors and the project's local model.

## 5a. Training memory (laptop)

| ID | Test | Acceptance |
|---|---|---|
| TR-01 | Synthetic sweep (`feasibility/memory/memory_sweep.py`), increasing row counts, other programs closed | CSV with peak private memory, minimum available memory, page-file growth, build and training time, parameters and exit status for each size |
| TR-02 | Same sweep on real `X_train.dat` with a labelled training-week index and the reference categorical features | Training size *n* chosen by the rule in ADR 0004 and recorded before training |
| TR-03 | Confirmation run at *n* with normal background programs | Completes without Windows instability; outcome recorded |

Any freeze, forced close or monitor stop is recorded as a result, not discarded.

## 6. Data audit and split

- Week of each record = whole days between its first-submission timestamp and 2023-09-24, divided by seven (official weeks 0–63). This project numbers weeks from 1 (week *n* = official week *n* − 1).
- Confirm training-file records fall in weeks 0–51 and test-file records in 52–63; count labelled records per week and class, and unlabelled records (label −1).
- Proposed split: training 1–40, validation 41–46, calibration 47–52, test 53–64; used only if the audit confirms it.
- Test weeks are never used for training, feature selection, early stopping, calibration or thresholds. The reference `train_model` random 10% validation split is not used. The challenge set is reported separately.

## 7. Routing evaluation (O4)

**Definitions:** upload rate = escalated test files / test files; recall = malicious files classed malicious by the system / malicious files; realised false-positive rate = benign files classed malicious / benign files. The offline evaluation assumes consent for every escalation (the largest possible upload count).

**Operating points:** 1% false-positive rate (primary), 0.1% (secondary; weekly reporting at 0.1% only if the audited benign counts make it meaningful). Thresholds meet the operating point on calibration weeks; the realised test false-positive rate is reported with Wilson intervals.

**Upload rates:** 10%, 20% and 30% ([ADR 0005](decisions/0005-reduced-objective-4.md)). Each escalation band is fitted on the calibration weeks to contain that share of files; the upload rate reached on the test weeks is reported beside each target. An upload rate for which no band meets the false-positive limit on the calibration weeks is reported as infeasible, and the limit is not relaxed.

**Strategies:**

1. Always Local — local model at its operating-point threshold *t\**.
2. Always Server — server model at its operating-point threshold.
3. Confidence Routing — for each upload rate, a band from *t<sub>L</sub>* to *t<sub>U</sub>* containing *t\** is fitted on the calibration weeks; the division of the band that maximises recall with the overall false-positive rate at or below the operating point is chosen. Files outside the band receive the Always Local verdict.
4. Random Routing — escalates exactly the same number of test files as Confidence Routing, uniformly at random from the same test population; other files decided locally at *t\**. Repeated 1,000 times at each upload rate with recorded seeds; mean and 2.5th/97.5th percentiles of recall and false-positive rate reported.

**Decision rule:** at a given upload rate, Confidence Routing is considered better than Random Routing only if its recall is above the 97.5th percentile of the Random Routing repetitions and its realised false-positive rate is no higher than their mean. The rule is applied once, after Gate G3.

**Also reported:** offer rate, upload rate and byte share for each strategy and upload rate; per-week recall and false-positive rate for every strategy; for description only, the number of malicious test files whose local score lies below *t<sub>L</sub>* by no more than a margin fixed at Gate G3.

The percentiles describe only the variation caused by random selection, not differences between weeks, so the results are evidence about the EMBER2024 test period, not a general significance test.

## 8. Server and failure injection (O3)

| ID | Test | Expected |
|---|---|---|
| SRV-01 | User declines | No file content transmitted (network capture); UNSCANNED |
| SRV-02 | User consents | Only the selected file and its digest sent; filename not sent |
| SRV-03 | Server unavailable | UNSCANNED |
| SRV-04 | Timeout | UNSCANNED; cleanup |
| SRV-05 | Malformed or schema-invalid reply | UNSCANNED |
| SRV-06 | Digest mismatch | UNSCANNED |
| SRV-07 | Unauthorised or oversized request | Rejected by server (oversized may surface as a connection reset; the client must show UNSCANNED) |
| SRV-08 | Temporary-file cleanup | Files deleted after analysis |
| SRV-09 | Service-worker termination mid-analysis | UNSCANNED or resumed; never benign |

Completion: every defined failure state ends in UNSCANNED.

## 9. Latency (O3)

Measured in the prototype as part of experiment E6, on the development laptop with benign files: local extraction, local inference, server processing, network (round trip minus server processing time) and end-to-end time, reported separately for files decided locally and for escalated files. For escalated files the test harness gives consent automatically, so the user's decision time is not measured. The configuration of every measurement is recorded. Reported as measurements, not targets.

## 10. Reproducibility and hygiene

Record software versions, hardware, seeds and configuration; freeze the protocol before using the test weeks; record negative results and deviations; never commit malware, credentials or file contents.
