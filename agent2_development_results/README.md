# Agent 2 — Development Results

This folder contains the results of the Agent 2 development
experiments conducted according to the Revision 11 protocol.

## 1. Dataset Integrity and Label Analysis

- `data_audit_summary.json` — Summary of dataset integrity and RNF exclusion checks.
- `data_provenance.json` — Dataset sources and checksums.
- `sensor_integrity.csv` — Verification of matching sensor measurements.
- `label_counts.csv` — Distribution of individual fault labels.
- `label_combinations.csv` — Distribution of single and simultaneous faults.
- `development_multiple_fault_rows.csv` — Development observations containing multiple faults.
- `revision11_label_count_reconciliation.csv` — Comparison with the expected Revision 11 label counts.
- `TWF_wear_risk_audit.csv` — Tool wear risk-region analysis.

## 2. Missingness-Only Baseline

- `missingness_by_label.csv` — Sensor availability patterns per fault type.
- `historical_missingness_reference.csv` — Reproduction of the historical missingness-only reference.
- `fixed_mask_baseline_development.csv` — Performance metrics of the deterministic missingness-only baseline.

## 3. Features and Cross-Validation

- `feature_audit.csv` — Validation of raw and engineered feature sets.
- `development_fold_manifest.json` — Frozen System assignments for outer and inner grouped cross-validation.
- `fold_label_support.csv` — Positive and negative label counts within each fold.

## 4. Model Performance and Statistical Evaluation

- `development_OOF_predictions.csv` — Out-of-fold predictions, probabilities, thresholds and diagnostic statuses for all evaluated methods.
- `development_metrics_95CI.csv` — Performance metrics with 95% System-bootstrap confidence intervals.
- `overall_comparison.csv` — Comparison of overall performance across experimental configurations and baselines.
- `per_label_comparison.csv` — Precision, recall, F1-score, Average Precision and reliability metrics per fault label.
- `paired_baseline_differences.csv` — Paired performance differences against the corresponding baselines, with bootstrap confidence intervals.

## 5. Probability Reliability and Diagnostic Uncertainty

- `reliability_bins.csv` — Reliability statistics for raw and calibrated probability estimates.
- `ECE_diagnostic.csv` — Expected Calibration Error diagnostics.
- `diagnostic_status_counts.csv` — Distribution of diagnosis, no-known-fault and uncertain statuses.

## 6. TreeSHAP and Physical Rule Agreement

- `development_TreeSHAP_top3.csv` — Three most influential SHAP features per observation and fault classifier, including signed contributions.
- `SHAP_rule_agreement.csv` — Feature relevance and physical-rule agreement analysis, separated by diagnostic outcome.
- `development_agent2_JSON_examples.json` — Examples of the Agent 2 diagnostic output interface using development predictions.

## 7. Scientific Figures

The `figures/` directory contains the following visualizations,
each exported in PNG, PDF and SVG formats:

| Figure | Description |
|---|---|
| `macro_F1_development` | Macro-F1 comparison with 95% confidence intervals |
| `macro_AP_development` | Macro Average Precision comparison |
| `exact_match_development` | Exact match comparison |
| `reliability_TWF` | Tool Wear Failure reliability diagram |
| `reliability_HDF` | Heat Dissipation Failure reliability diagram |
| `reliability_PWF` | Power Failure reliability diagram |
| `reliability_OSF` | Overstrain Failure reliability diagram |

## 8. Reproducibility and Documentation

- `agent2_protocol.json` — Pre-registered experimental protocol.
- `protocol_commit_verification.json` — Verification of protocol publication before model training and documentation of the RNF eligibility decision.
- `environment.json` — Software versions and random seed.
- `integrity_hashes.json` — SHA-256 checksums of the exported files.
- `development_record.md` — Summary of the experimental results and development status.

---

All model evaluations and SHAP analyses were performed
exclusively on the development set.

The official Agent 2 test evaluation remains locked.
No final deployment model has been frozen at this stage.
