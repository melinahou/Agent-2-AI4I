# Agent 2 — Revision 11 development record

Mode: DEVELOPMENT MODELS
Protocol SHA-256: 073d2142a6f3b15e25f86b0eb50ef8dcdd0bbad9d224cf382b72a354705f1b27
Rows: 7996 eligible development observations across 96 Systems.
Official held-out test: LOCKED. No test predictions or performance were computed.

## Data audit
- Unique matched UDIs: 10000
- Original concurrent known-fault rows: 23
- Original concurrent rows including RNF: 24
- Legacy-excluded rows: 19
- Known-fault rows removed by legacy exclusion: 1
- RNF flag/legacy mask disagreements: 0
- Review notes: Legacy RNF exclusion removes 1 row(s) with known-fault positives.

## Development baseline and performance
| Method | Macro-F1 | Macro AP | Exact match | Uncertain fraction |
|---|---:|---:|---:|---:|
| baseline_fixed_mask | 0.0434 | 0.0226 | 0.0278 | 0.0000 |
| baseline_PMDI_mask_probability | 0.0498 | 0.0241 | 0.0248 | 1.0000 |
| baseline_complete_prevalence | 0.0180 | 0.0088 | 0.0000 | 1.0000 |
| PMDI_raw | 0.6903 | 0.7273 | 0.9766 | 0.0220 |
| PMDI_engineered | 0.7724 | 0.7717 | 0.9836 | 0.0171 |
| complete_raw | 0.6252 | 0.6448 | 0.9505 | 0.0448 |
| complete_engineered | 0.7009 | 0.7401 | 0.9490 | 0.0395 |

All scores use the development population, not just fault-positive cases.
See development_metrics_95CI.csv for per-label metrics and System-bootstrap intervals.
The fixed mask's 0/1 score is not a calibrated probability.

## Paired improvements and explanations
See paired_baseline_differences.csv; positive intervals are flagged without an automatic superiority claim.
See SHAP_rule_agreement.csv for separately reported correct and incorrect predictions (TP/FP/FN/TN).
Calibration and abstention are development-only; the odds margin is a heuristic.
No final model has been frozen or selected automatically.

Agent 3 owns maintenance costs, scheduling and prioritisation. No such decision is implemented here.
