# Agent 2 Results

## agent2_audit_results.zip

Contains the results of the initial dataset audit and baseline evaluation.

### Dataset Integrity and Label Analysis

- `data_audit_summary.json` — Summary of dataset integrity checks.
- `data_provenance.json` — Dataset sources and checksums.
- `sensor_integrity.csv` — Verification of matching sensor measurements.
- `label_counts.csv` — Fault counts per label.
- `label_combinations.csv` — Distribution of single and simultaneous faults.
- `development_multiple_fault_rows.csv` — Development observations containing multiple faults.
- `revision11_label_count_reconciliation.csv` — Comparison with the expected Revision 11 label counts.
- `TWF_wear_risk_audit.csv` — Tool wear risk-region analysis.

### Missingness-Only Baseline

- `missingness_by_label.csv` — Sensor availability patterns per fault type.
- `historical_missingness_reference.csv` — Reproduction of the historical missingness-only reference.
- `fixed_mask_baseline_development.csv` — Fixed baseline performance metrics.

### Features and Cross-Validation

- `feature_audit.csv` — Validation of raw and engineered feature sets.
- `development_fold_manifest.json` — System assignments for grouped cross-validation.
- `fold_label_support.csv` — Positive and negative label counts within each fold.

### Performance and Calibration Metrics

- `development_metrics_95CI.csv` — Baseline metrics with 95% System-bootstrap confidence intervals.
- `overall_comparison.csv` — Overall performance metrics.
- `per_label_comparison.csv` — Performance metrics per fault type.
- `development_OOF_predictions.csv` — Development predictions from the fixed baseline.
- `diagnostic_status_counts.csv` — Distribution of diagnostic statuses.
- `reliability_bins.csv` — Score reliability statistics.
- `ECE_diagnostic.csv` — Expected Calibration Error diagnostics.

### Reproducibility and Documentation

- `agent2_protocol.json` — Pre-registered experimental protocol.
- `environment.json` — Software versions and random seed.
- `integrity_hashes.json` — SHA-256 checksums of the exported files.
- `development_record.md` — Summary of the audit and baseline results.

No XGBoost models have been trained at this stage.
The official held-out test remains locked.
