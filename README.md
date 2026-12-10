# SentinelPE: A Local-First Browser-Based System for Static PE Malware Detection

A Final Year Project (FYP) at Asia Pacific University of Technology & Innovation (APU), Malaysia.

> **Project status (10 December 2026):** the investigation stage (FYP Part 1) is complete. The Investigation Report was submitted on Moodle on 9 December 2026, after three supervision meetings (5 November, 2 December and 8 December 2026). On 8 December 2026 the supervisor approved the design decisions listed in Section 10. The implementation stage (FYP Part 2) begins with the Chrome download test (E5) and the EMBER2024 data audit (E1).
>
> The repository also contains an **initial implementation** of the extension, server, research pipeline and automated tests. It is tested only with synthetic development models and benign files, in headless Chromium on Linux. It was written before Objective 4 was reduced ([ADR 0005](docs/decisions/0005-reduced-objective-4.md)), so the evaluation code in `ml/` still contains options that are no longer part of the design. No model has been trained on EMBER2024, and **no experimental result is claimed**. The exploratory **feasibility kit** ([`feasibility/`](feasibility/)) and its cloud measurements ([`docs/feasibility-audit.md`](docs/feasibility-audit.md)) are feasibility evidence, not project results, and none was taken on the development laptop. Status must be updated only when code and reproducible evidence exist.

## 1. Project overview

SentinelPE investigates whether a browser-compatible classifier can decide most Windows Portable Executable (PE) files locally and escalate only uncertain files to a stronger server-side classifier, with explicit user consent before any file leaves the device.

The proposed workflow:

1. The user selects a PE file (`.exe` or `.dll`) in a Chrome Manifest V3 extension page.
2. The extension validates the PE structure, computes the file's SHA-256 digest and extracts static features in JavaScript.
3. A compact LightGBM model produces a raw score *z*.
4. If *z* lies outside an escalation band defined by two thresholds, the verdict is returned locally.
5. If *z* lies inside the band, the user is asked whether that file may be sent to the server.
6. With consent, the FastAPI server classifies the file with a full-feature LightGBM model and returns a verdict, model version, SHAP attributions and the digest of the bytes it analysed.
7. If the user declines, or any step fails, the file is reported as **UNSCANNED** and is never presented as safe.

## 2. Problem statement

Users who download Windows executables lack an evaluated way to obtain a content-based static assessment that is computed mainly on their own device, that uploads a file only when the local result is uncertain and the user agrees, and that never presents a failed or skipped analysis as safe. Deployed browser and operating-system protections rely largely on reputation or vendor-side scanning. Research on escalation from cheap to expensive analysis has measured computational cost rather than file disclosure, and the reviewed PE classifiers operate on pre-extracted features without demonstrating that those features can be recomputed in a browser.

## 3. Aim

To design and evaluate a local-first browser-based prototype that detects malicious Windows PE files through static analysis, using browser-verified features and a compact local classifier, escalates uncertain files to a server classifier only with explicit user consent, and measures the resulting trade-off between server uploads and malware detection.

## 4. Objectives

| ID | Objective | Completion criterion |
|---|---|---|
| O1 | To build a feature extractor that runs in the browser and test which EMBER2024 feature groups give exactly the same values as the official Python extractor (thrember), using benign and deliberately damaged Windows programs. | Every feature group classed as pass or fail under pre-declared rules, with mismatches documented. |
| O2 | To train two models on EMBER2024 data in date order, a full model for the server and a smaller model for the browser, and to measure their malware detection rate, false-alarm rate, size and speed. | Recall and realised false-positive rate reported for both models on the test weeks; local model size and browser inference latency measured. |
| O3 | To build a Chrome extension and a server prototype that check files locally, ask the user before sending an uncertain file to the server, show a simple explanation of the result, and report "not scanned" if a check fails, and to measure its response time. | Every defined failure state ends in UNSCANNED; no upload occurs without consent; latency components measured. |
| O4 | To compare, on the EMBER2024 test data, how much malware is detected when 10%, 20% or 30% of files are sent to the server, choosing the least-certain files compared with random files, with local-only and server-only checking as reference points. | Recall and realised false-positive rate reported for the four strategies at the three upload rates, and the comparison with random routing decided by the rule in Section 7, positively or negatively. |

The smaller browser model of O2 uses only the feature groups that pass O1. Detection rates are measured as malware recall at the fixed false-positive operating point (Section 7). The explanation in O3 is the SHAP attribution returned by the server, and "not scanned" is the UNSCANNED outcome. Model size, latency and upload rate are measured and reported, not set as targets.

### Mapping to the approved proposal

The approved proposal has five objectives; the APU Investigation Report guidelines allow at most four. The supervisor reviewed the four objectives on 2 December 2026. She found Objectives 1 to 3 feasible and advised that Objective 4 be toned down to reduce the execution risk for a single undergraduate project. Objective 4 was therefore limited to three fixed upload rates and four strategies, and the latency measurement was moved to Objective 3 ([ADR 0005](docs/decisions/0005-reduced-objective-4.md)).

| Approved proposal objective | Addressed by |
|---|---|
| 1. Investigate static PE detection techniques, browser-based security approaches and their limitations | Chapter 2 of the Investigation Report |
| 2. Lightweight local model using browser-computable static features | O1, O2 |
| 3. Confidence-based routing between local and server classification | O3 (implementation), O4 (evaluation) |
| 4. Server-side analysis component with SHAP explanations | O2 (server model), O3 (FastAPI and SHAP) |
| 5. Evaluation of detection, false-positive rate, upload reduction, latency, temporal robustness and routing effectiveness | O2 and O4 (week-by-week evaluation and routing baselines), O3 (latency in the prototype) |

## 5. Research questions

**Main question:** At a fixed false-positive rate, how does malware recall vary with the proportion of files uploaded when a browser-compatible local PE classifier escalates its least-confident predictions to a server classifier, and does confidence-based escalation achieve higher recall than random escalation at the same upload rate?

- **SQ1 (O1):** Which EMBER2024 feature groups can be reproduced from raw PE bytes in browser JavaScript with exact agreement with the reference Python extractor?

The question can be answered whatever the outcome. If confidence-based escalation is no better than random escalation at the three upload rates of O4, that is a finding, and the recall of every strategy is still reported. "A fixed false-positive rate" means a fixed operating point: the decision threshold is chosen on the calibration weeks so that the false-positive rate on those weeks does not exceed 1% (0.1% as a secondary point). The thresholds then stay fixed, so the false-positive rate on the test weeks is measured and reported with its confidence interval, and it may be above or below 1%.

## 6. Scope

**Included:** static analysis of Windows PE files; feature-parity testing on benign and deliberately malformed files; server and local LightGBM models on EMBER2024; routing evaluation against Always Local, Always Server and matched random routing at three upload rates; user-selected file analysis in a Chrome extension; per-file consent before upload; UNSCANNED on any failure; server-side SHAP attributions; technical experiments, document analysis and an anonymous online survey run under the approved ethics application (approved on 2 December 2026). Survey data are not kept in this repository.

**Excluded:** executing or detonating files; handling live malware binaries; dynamic or behavioural sandboxing; URL, archive and non-PE formats; automatic uploads; claims of zero-day or guaranteed detection; a claim of pre-release quarantine unless the feasibility test demonstrates it; explanations computed in the browser; model variants beyond the server and local models; interviews, observation or other research with human participants beyond the survey.

**Workflow boundary (supervisor-approved):** the deliverable workflow analyses a file that the user selects after it has been downloaded. Interception of downloads before release is investigated as a feasibility question and adopted only if demonstrated. The Chrome downloads API provides no method that returns a downloaded file's contents.

## 7. Evaluation design (summary)

Full detail is in [`docs/testing-plan.md`](docs/testing-plan.md).

- **Dataset:** EMBER2024 PE subsets (Win32, Win64, .NET): 2,340,000 training and 540,000 test records, 2,568 features in 12 groups. EMBER2024 provides feature records and labels, not binaries. The PE zips total about 23.1 GB.
- **Training size:** the development laptop has 8 GB RAM, and whether all training weeks fit is open until it is measured on real data (E4). The supervisor approved this order on 8 December 2026: the complete 40-week training partition on the laptop; otherwise an approved higher-memory computer; otherwise a documented sample stratified by week and class ([ADR 0004](docs/decisions/0004-training-size-and-memory.md)). Validation, calibration and test weeks stay complete.
- **Proposed split** (weeks numbered from 1; official weeks are 0–63): training 1–40, validation 41–46, calibration 47–52, test 53–64. Used only if a planned data audit confirms the per-week counts. The official `train_model` function's random 10% validation split is not used.
- **Operating points:** 1% false-positive rate (primary) and 0.1% (secondary). Thresholds are fixed on calibration weeks; the realised test false-positive rate is reported with Wilson intervals.
- **Upload rates:** 10%, 20% and 30%. Each escalation band is fitted on the calibration weeks to contain that share of files; the upload rate reached on the test weeks is reported beside each target.
- **Strategies:** Always Local, Always Server, Confidence Routing, and Random Routing (the same number of escalated files as Confidence Routing, from the same test population, repeated 1,000 times at each upload rate with recorded seeds).
- **Decision rule:** at a given upload rate, Confidence Routing is considered better than Random Routing only if its recall is above the 97.5th percentile of the Random Routing repetitions and its realised false-positive rate is no higher than their mean ([ADR 0005](docs/decisions/0005-reduced-objective-4.md)). Recall and false-positive rate are also reported for every strategy in every test week.

## 8. Technology

| Area | Choice | Status |
|---|---|---|
| Browser | Chrome, Manifest V3; File API for user-selected files | Proposed |
| Local features | JavaScript extractor, checked against thrember | Exploratory extractor in use; 768 features pass parity on the feasibility corpus (byteentropy fails; several groups missing) |
| Local inference | LightGBM model exported with `dump_model()` (JSON) and evaluated in JavaScript; equivalence with Python predictions must be validated | Implemented; bit-identical on synthetic models; not yet validated on the project model |
| Server | Python, FastAPI, LightGBM, SHAP via LightGBM feature contributions | Initial implementation (`backend/`); synthetic model only |
| Reference pipeline | Python, thrember, LightGBM (streamed training) | Initial implementation (`ml/`); not yet run on EMBER2024 |

## 9. Repository structure

- `extension/` — Manifest V3 extension: user-selected file analysis, local model, consent, upload, UNSCANNED on failure (initial implementation).
- `backend/` — FastAPI analysis server with thrember extraction in an isolated worker and TreeSHAP attributions (initial implementation).
- `ml/` — `sentinelpe_ml` pipeline: audit, sampling, streamed training, scoring, thresholds, routing evaluation, browser export (initial implementation).
- `tests/` — Python, JavaScript and end-to-end (Chromium) tests on synthetic models; run in CI (`.github/workflows/tests.yml`).
- `docs/architecture.md` — proposed architecture, data flow and failure states.
- `docs/roadmap.md` — December 2026–May 2027 plan.
- `docs/testing-plan.md` — test and evaluation protocol.
- `docs/research/` — research gap and verified literature notes.
- `docs/decisions/` — decision records.
- `results/` — sanitised experiment outputs only.
- `feasibility/` — exploratory feasibility kit (AI-assisted, not the deliverable) with Windows instructions in `RUN_ON_LAPTOP.md`.
- `docs/feasibility-audit.md` — feasibility findings, each labelled with its evidence class.

## 10. Decisions

**Approved by the supervisor on 8 December 2026** ([ADR 0004](docs/decisions/0004-training-size-and-memory.md), [ADR 0006](docs/decisions/0006-decisions-approved-8-december-2026.md)):

- Training size: the complete 40-week training partition on the laptop; otherwise an approved higher-memory computer; otherwise a documented sample stratified by week and class. Validation, calibration and test weeks stay complete.
- Boosting rounds: the fixed 500 rounds of the reference configuration for the server model (Model A); the local model (Model E) is reduced separately, on validation weeks only.
- Parity corpus: the proposed minimum counts per category are engineering coverage targets, not statistical standards.
- Server access logs: persistent access logging that records IP addresses is disabled and only non-identifying operational data are kept; any upstream proxy or hosting logs that cannot be disabled are documented and brought to the supervisor for approval.

The supervisor also advised that any reduction made during the project must be shown and justified in the FYP Part 2 report.

**Also settled:** Objective 4 reduced to three upload rates and four strategies (supervisor's advice, 2 December 2026; [ADR 0005](docs/decisions/0005-reduced-objective-4.md)); a file that either extractor rejects is reported as UNSCANNED (Investigation Report, Section 2.3.2).

**Still open** (decided when they arise):

- Truncated files whose headers parse: analyse them, or report them as UNSCANNED (before E6).
- Prevalence sensitivity analysis: report the fixed-rate results only, or add an analysis at lower malware prevalence (before the E7 results are reported).
- Workflow if pre-release analysis is not possible: keep the user-selected workflow as the only workflow and describe the boundary that was tested (after E5).
- Upload size limit: the server enforces a size limit before reading a request body; the value is not yet fixed (50 MB was used in the feasibility benchmark).
- Any other change to the approved design is recorded with its reason and approved before it is applied.

## 11. Safe research practice

- Do not commit malware samples, credentials, tokens or personal data.
- Never execute submitted or test files.
- Use datasets only within their licence terms; record each dataset's licence before use.
- Keep uploads off by default and require explicit per-file consent.
- Do not log file contents.
- Treat every classifier output as uncertain evidence, not proof.
- Record failed experiments and limitations as well as successes.

## Licence

MIT License. Review university ownership requirements and third-party licences before redistribution.
