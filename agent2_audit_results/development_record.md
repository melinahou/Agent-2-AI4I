# Agent 2 — Revision 11 development record

Mode: AUDIT ONLY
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

All scores use the development population, not just fault-positive cases.
See development_metrics_95CI.csv for per-label metrics and System-bootstrap intervals.
The fixed mask's 0/1 score is not a calibrated probability.

Training was not requested. Review the label audit, historical baseline, fold support and pre-registration before training.

Agent 3 owns maintenance costs, scheduling and prioritisation. No such decision is implemented here.
