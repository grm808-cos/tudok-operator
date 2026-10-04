# Inter-Rater Agreement Protocol

Version: v2.0 public pre-validation protocol  
Status: pilot-ready / pre-validation / open-evaluation

## Purpose

This protocol defines how agreement between independent TUDOK evaluators should be measured and reported. Inter-rater agreement is evidence about the reproducibility of applying the C/K/I/D rubric; it is not evidence that the evaluated output is empirically true.

## Evaluation unit

Primary agreement analysis is performed on matched meaning-bearing segments identified by the same:

- `prompt_id`;
- response or candidate-output identifier;
- `segment_id`;
- segmentation rule.

Output-level TUDOK scores and review-routing decisions may be analysed as secondary agreement targets.

## Independence and blinding

1. Evaluators must receive the same frozen candidate output, segmentation rule, rubric, and allowed reference material.
2. Evaluators should score independently and should not see the other evaluator's scores, rationales, diagnostic flags, or recommended action before the primary agreement calculation is frozen.
3. If evaluator calibration is used, the calibration items must be identified in advance. Calibration items should be excluded from the primary blind IRR result or reported separately.
4. Evaluator identity and configuration must be documented. For model evaluators, record the model/version and fixed evaluator prompt or protocol.

## Required primary metric

For each continuous component `C`, `K`, `I`, and `D`, compute Mean Absolute Disagreement (MAD) over matched segments:

```text
MAD_X = (1/N) * sum(|X_A,j - X_B,j|)
```

where `X` is one component and `N` is the number of valid matched segments.

At output level, compute the absolute TUDOK difference:

```text
TUDOK_abs_diff = |TUDOK_A - TUDOK_B|
```

The pilot report should provide the mean or median output-level TUDOK absolute difference across evaluated outputs.

## Optional secondary metrics

Where appropriate and statistically justified, a validation team may additionally report:

- Intraclass Correlation Coefficient (ICC) for continuous C/K/I/D or TUDOK values;
- Krippendorff's alpha for multi-rater or incomplete designs;
- Cohen's kappa for categorical `recommended_action` agreement;
- Jaccard similarity or another declared set-agreement measure for diagnostic flags.

The exact metric variant, software/package, missing-data handling, and interpretation rule must be stated. Optional metrics do not replace the required component-level MAD report.

## Pre-registration and thresholds

The public v2.0 protocol does not claim a universal empirically validated IRR cutoff. A pilot that intends to use a pass/fail or acceptable/unacceptable threshold should pre-register that operational threshold before blind scoring begins and report it in the IRR template.

Failure to meet a pre-registered threshold should trigger evaluator calibration, rubric clarification, sensitivity analysis, or protocol review. It must not be silently corrected by changing the original independent scores.

## Missing data and segment mismatch

- Do not impute missing evaluator scores by default.
- Report the number of matched and unmatched segments.
- A segment pair is valid for pairwise MAD only when both evaluators scored the same frozen segment under the same segmentation rule.
- If segmentation differs, reconcile the segmentation map first and document the change before recomputing agreement.

## Disagreement resolution

Primary IRR must be calculated from the original independent scores.

If adjudication or consensus review is later performed:

1. preserve the original evaluator scores;
2. record the adjudicated value separately;
3. report pre-adjudication IRR as the primary reproducibility result;
4. report post-adjudication values only as a secondary operational result.

## More than two evaluators

For three or more evaluators, either:

- report all evaluator-pair MAD values and their aggregate; or
- use a declared multi-rater statistic such as Krippendorff's alpha or an appropriate ICC model.

The chosen method must be fixed before interpreting the result.

## Required IRR report

At minimum, report:

- evaluator identifiers/configurations;
- number of matched segments or outputs;
- C MAD;
- K MAD;
- I MAD;
- D MAD;
- output-level TUDOK disagreement;
- recommended-action agreement;
- pre-registered threshold, if any;
- missing/unmatched item count;
- whether calibration items were excluded;
- whether adjudication occurred;
- interpretation and limitations.

Use `pilot/irr_report_template.csv` for the summary report and retain the underlying evaluator-level records in `pilot/scoring_template.csv`.

## Interpretive boundary

High agreement supports reproducibility of rubric application under the tested conditions. It does not validate the empirical truth of the candidate outputs, prove construct validity by itself, or establish a universal TUDOK certification threshold.
