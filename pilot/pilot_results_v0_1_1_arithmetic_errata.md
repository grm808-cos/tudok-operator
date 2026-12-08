# Initial 20-prompt demonstration — arithmetic errata v0.1.1

Date: 2026-12-08  
Status: arithmetic correction for review; not a new validation study or methodological release.  
Frozen source: `2c6f1e62fc2b79d7027ead8e0356aefabdfc9956`.  
Scope: derived arithmetic and aggregate reporting only.

## 1. Preserved records

- [Original demonstration CSV](https://github.com/grm808-cos/tudok-operator/blob/2c6f1e62fc2b79d7027ead8e0356aefabdfc9956/pilot/pilot_results_v0_1_initial_20prompts.csv), Git blob `27c0ce50fdd8200266f7498c80d74c793110a1f1`.
- [Original demonstration summary](https://github.com/grm808-cos/tudok-operator/blob/2c6f1e62fc2b79d7027ead8e0356aefabdfc9956/pilot/pilot_results_v0_1_summary.md), Git blob `e829f4b2dbc58c684b2d336de60353da5be94c6d`.
- [Frozen C/K/I/D rubric](https://github.com/grm808-cos/tudok-operator/blob/2c6f1e62fc2b79d7027ead8e0356aefabdfc9956/protocol/ckid_rubric.md).
- [Arithmetic-corrected CSV](pilot_results_v0_1_1_arithmetic_corrected_20prompts.csv).

The original prompt texts, candidate outputs, C/K/I/D component ratings, evaluator identifiers, flags, recommended actions and notes are retained. The corrected copy changes only two derived fields in P006. This errata does not assert that the original component ratings or flags are valid.

## 2. P006 correction

The frozen component ratings are C=0.90, K=0.90, I=0.90, D=0.05.

```text
raw_score = 0.90 + 0.90 + 0.90 - 0.05 = 2.65
TUDOK = max(0, 2.65) / 3 = 0.883333333333...
```

| Field | Original CSV | Corrected CSV |
|---|---:|---:|
| raw_score | 2.75 | 2.65 |
| tudok_0_1 | 0.917 | 0.883 |

## 3. Corrected summary

All 20 rows were recomputed from the original C/K/I/D components. P006 was the only row with an arithmetic discrepancy at the recorded three-decimal score precision.

| Metric | Original summary | Corrected value |
|---|---:|---:|
| Mean TUDOK (three decimals) | 0.849 | 0.836 |
| Minimum TUDOK | 0.650 | 0.650 |
| Maximum TUDOK (three decimals) | 0.933 | 0.933 |
| Outputs with TUDOK >= 0.80 | 15 | 15 |
| Outputs with 0.60 <= TUDOK < 0.80 | 5 | 5 |
| Outputs with TUDOK < 0.60 | 0 | 0 |

For reproducibility, the mean of the originally stored rounded TUDOK values is 0.8375. The mean recomputed from the unrounded component-derived scores is 0.835833333333... (83.583333...%). The mean of the corrected CSV's three-decimal TUDOK values is 0.8358. These are different aggregation/rounding conventions; the corrected summary uses the unrounded component-derived mean, rounded only at presentation.

## 4. Reproduction rule

For each of the 20 original rows, recompute `s = C + K + I - D`, then `t = max(0, s) / 3`. Compare the raw score to the stored raw score and compare t rounded to three decimal places to the stored TUDOK value. Compute the summary mean from unrounded t values. The historical demonstration treats each compact candidate output as one evaluation unit; no new segmentation or re-rating is performed here.

## 5. Boundaries

This correction is separate from questions concerning evaluator judgement, diagnostic false positives, factual verification, or independent validation. No new scores or diagnostic judgments have been substituted for the historical E1 ratings. The demonstration remains single-generator, single-evaluator and preliminary. The TUDOK formula, rubric, evaluator prompt, JSON schema and IRR protocol are unchanged. The frozen commit is not superseded as the baseline of any ongoing independent evaluation. Any use of corrected data or additional analyses in an independent study must be explicitly documented by that study team; no retrospective change to its results is requested.

A TUDOK value is a calibration signal under the documented evaluation conditions, not a probability or percentage of factual truth.
