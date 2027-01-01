# Agent 2 — Multi-label Fault Diagnosis (AI4I)

### AI Agents for Predictive Maintenance and Cost Optimization

---

## 1. Project Overview

This repository presents the development of Agent 2,
a multi-label fault diagnosis component within an agentic
predictive maintenance framework.

The project is developed as part of a Diploma Thesis in
Mechanical Engineering at the University of Patras.

Agent 2 aims to identify the specific fault types associated
with industrial machine failures, provide diagnostic
explanations and communicate diagnostic uncertainty.

The framework combines:

- Multi-label fault classification.
- XGBoost-based diagnostic models.
- Missingness-only baseline evaluation.
- Group-aware cross-validation.
- TreeSHAP explainability.
- Physical fault-rule agreement analysis.

Maintenance cost optimization, prioritization and scheduling
are reserved for Agent 3.

**Current development stage:** Revision 11 — Data audit,
development experiments and TreeSHAP evaluation completed.
Official test evaluation remains pending supervisor approval.
---

## 2. Multi-Agent Architecture

| Component | Responsibility | Status |
|---|---|---|
| Agent 1 | Failure prediction and uncertainty quantification | Implemented |
| Agent 2 | Multi-label fault diagnosis and explainability | Under development |
| Agent 3 | Maintenance decision-making and cost optimization | Planned |

Agent 2 operates on AI4I data, where explicit fault labels
are available.

The integration of the agents represents the proposed
multi-agent architecture and has not yet been completed.

### Related Repositories

- [Agent 1 — AI4I Predictive Maintenance](https://github.com/melinahou/Agent_1)
- [Agent 1 — NASA C-MAPSS RUL Prediction](https://github.com/melinahou/Agent_1_C-MAPSS)

---

## 3. Dataset

The experimental framework combines two datasets:

| Dataset | Observations | Description |
|---|---:|---|
| AI4I-PMDI | 10,000 | Operational measurements with missing values |
| Original AI4I 2020 | 10,000 | Complete measurements and original fault labels |

The datasets are matched using the unique observation
identifier (UDI), with verified one-to-one correspondence.

### 3.1 Target Fault Labels

| Label | Fault Type |
|---|---|
| TWF | Tool Wear Failure |
| HDF | Heat Dissipation Failure |
| PWF | Power Failure |
| OSF | Overstrain Failure |

Multiple fault labels may occur simultaneously within
the same observation.

Random Failures (RNF) are excluded according to the
original Agent 1 data eligibility policy.

### 3.2 Input Features

| Feature | Description | Unit |
|---|---|---|
| Type | Machine type (L, M, H) | Categorical |
| Air_temperature_K | Air temperature | K |
| Process_temperature_K | Process temperature | K |
| Rotational_speed_rpm | Rotational speed | rpm |
| Torque_Nm | Applied torque | Nm |
| Tool_wear_min | Tool wear | min |

### 3.3 Engineered Features

- Power_W = 2π × Rotational_speed_rpm × Torque_Nm / 60
- Temp_diff_K = Process_temperature_K − Air_temperature_K
- Torque_x_Wear = Torque_Nm × Tool_wear_min

Missing source measurements are preserved in the
corresponding engineered features.

---

## 4. Methodology

### 4.1 Group-Aware Data Splitting

The original Agent 1 System-level split is preserved.

| Dataset | Systems | Observations |
|---|---:|---:|
| Development | 96 | 7,996 |
| Official Test | 24 | 1,985 |
| Total | 120 | 9,981 |

There is no System overlap between development and
official test subsets.

Three-fold outer grouped cross-validation is used in
the development protocol, with grouped inner validation
for calibration and threshold selection.

All generated training and validation folds contain
positive and negative samples for all four fault labels.

The official Agent 2 test evaluation remains locked.

### 4.2 Experimental Configuration

The pre-registered protocol is available in
[agent2_protocol.json](agent2_protocol.json).

Four experimental configurations are defined:

| Experiment | Measurements | Features |
|---|---|---|
| PMDI raw | Partial | Raw |
| PMDI engineered | Partial | Raw + engineered |
| Complete raw | Complete | Raw |
| Complete engineered | Complete | Raw + engineered |

All configurations use identical eligible observations,
fault labels and group assignments.

### 4.3 Missingness-Only Baseline

A deterministic baseline predicts fault labels using
only sensor availability patterns.

The baseline is used to investigate whether the
diagnostic models learn physical fault characteristics
rather than the measurement acquisition pattern.

A learned mask-only probability baseline and a
complete-data prevalence baseline are also defined
in the development protocol.

### 4.4 Evaluation Metrics

Diagnostic performance is evaluated using:

- Precision.
- Recall.
- F1-score.
- Average Precision (PR-AUC).
- Macro-F1.
- Exact match.
- Brier Score and reliability diagnostics.

Statistical uncertainty is estimated using 2,000
System-level bootstrap repetitions with seed 42.

---

## 5. Predictive Models & Explainability

The diagnostic architecture uses four independent binary
XGBoost classifiers per experimental configuration,
one for each fault type.

This architecture allows simultaneous fault predictions
without restricting observations to a single fault class.

### 5.1 Physical Fault Rules

| Fault | Physical Rule |
|---|---|
| HDF | Temperature difference < 8.6 K and rotational speed < 1380 rpm |
| PWF | Power < 3500 W or power > 9000 W |
| OSF | Torque × tool wear > 11000, 12000 or 13000 Nm·min for L, M or H types |
| TWF | Tool wear risk region between 200 and 240 minutes |

The TWF wear-risk region is not a deterministic
failure rule.

### 5.2 TreeSHAP Analysis

TreeSHAP analysis was performed on the outer-validation
predictions of all four experimental configurations.

The most influential features were compared against the
corresponding physical fault rules, separately for
correct and incorrect diagnostic decisions.

A total of 127,936 fault-specific explanations were exported.

SHAP feature relevance and physical-rule satisfaction
are evaluated separately.

No causal interpretation of SHAP contributions is assumed.
---

## 6. Diagnostic Output & Uncertainty

The development-stage Agent 2 diagnostic interface supports:

- Per-label fault probabilities.
- Independent fault decisions.
- Diagnostic uncertainty status.
- Three most influential SHAP features.
- Physical fault-rule agreement.

Three overall diagnostic statuses are defined:

| Status | Description |
|---|---|
| diagnosis | At least one confidently positive fault label and no uncertain labels |
| no_known_fault | All four fault labels are classified as negative |
| uncertain | At least one fault label requires further review |

The proposed uncertainty mechanism is a decision-margin
heuristic, not a conformal prediction guarantee.

No maintenance action or cost-based optimization is
performed by Agent 2.

---

## 7. Experimental Results

### 7.1 Dataset Integrity Audit

| Verification | Result |
|---|---:|
| Matched UDI observations | 10,000 / 10,000 |
| Sensor measurement mismatches | 0 |
| Multiple known-fault observations | 23 |
| Excluded RNF observations | 19 |
| System overlap | 0 |
| Grouped fold validation | PASSED |
| Exported file integrity checks | 24/24 PASSED |

One excluded RNF observation also contains a TWF label.
This accounts for the difference between the original
46 TWF observations and the 45 eligible TWF observations.

### 7.2 Development Label Distribution

| Fault | Positive Observations |
|---|---:|
| TWF | 35 |
| HDF | 98 |
| PWF | 77 |
| OSF | 80 |

All development label counts match the expected
Revision 11 counts.

### 7.3 Missingness-Only Baseline Results

The historical missingness-only reference is reproduced
successfully.

| Scope | Matching Fault Cases | Hit Rate |
|---|---:|---:|
| Original dataset — aggregate reference | 287 / 330 | 86.97% |
| Eligible development fault cases | 239 / 272 | 87.87% |

These conditional hit rates refer exclusively to observations
containing known faults.

The fixed baseline performance across all eligible
development observations is:

| Metric | Estimate | 95% CI |
|---|---:|---:|
| Macro-F1 | 0.0434 | 0.0326–0.0543 |
| Macro Average Precision | 0.0226 | 0.0172–0.0282 |
| Exact Match | 0.0278 | 0.0207–0.0352 |

These results establish the initial baseline for the
subsequent XGBoost development experiments.

### 7.4 Development Model Comparison

Four experimental configurations were evaluated using
identical development observations and grouped folds.

| Method | Macro-F1 | Macro AP | Exact Match |
|---|---:|---:|---:|
| Fixed missingness-only baseline | 0.0434 | 0.0226 | 0.0278 |
| Learned PMDI mask baseline | 0.0498 | 0.0241 | 0.0248 |
| Complete-data prevalence baseline | 0.0180 | 0.0088 | 0.0000 |
| PMDI raw | 0.6903 | 0.7273 | 0.9766 |
| PMDI engineered | 0.7724 | 0.7717 | 0.9836 |
| Complete raw | 0.6252 | 0.6448 | 0.9505 |
| Complete engineered | 0.7009 | 0.7401 | 0.9490 |

The PMDI engineered configuration achieves the highest
observed Macro-F1 and Macro Average Precision.

All four XGBoost configurations outperform the evaluated
missingness-only baselines in Macro-F1 and Macro AP,
with positive paired 95% confidence intervals.

The engineered features improve Macro-F1 in both
measurement configurations.

However, the higher PMDI performance may still be
partially influenced by informative sensor missingness.

No final deployment configuration has been frozen.

#### Statistical Evaluation

| Configuration | Macro-F1 95% CI |
|---|---:|
| Fixed missingness-only baseline | 0.0326–0.0543 |
| Learned PMDI mask baseline | 0.0390–0.0607 |
| Complete-data prevalence baseline | 0.0138–0.0225 |
| PMDI raw | 0.6298–0.7314 |
| PMDI engineered | 0.7430–0.7999 |
| Complete raw | 0.5768–0.6597 |
| Complete engineered | 0.6736–0.7225 |

Confidence intervals are estimated using 2,000
System-level bootstrap repetitions with seed 42.

As an additional descriptive check, predicting no known
fault for every observation would achieve an exact match
of 96.60%, but would fail to identify positive fault labels.

Consequently, exact match must be interpreted alongside
fault-specific metrics and Macro-F1.

### 7.5 Fault-Specific Diagnostic Performance

The following table summarizes the F1-score of each
fault type across all experimental configurations.

| Method | TWF | HDF | PWF | OSF |
|---|---:|---:|---:|---:|
| Fixed missingness-only baseline | 0.0000 | 0.0629 | 0.0515 | 0.0590 |
| Learned PMDI mask baseline | 0.0258 | 0.0629 | 0.0515 | 0.0590 |
| Complete-data prevalence baseline | 0.0088 | 0.0242 | 0.0191 | 0.0198 |
| PMDI raw | 0.2933 | 0.7039 | 0.8447 | 0.9193 |
| PMDI engineered | 0.2667 | 0.9412 | 0.9241 | 0.9576 |
| Complete raw | 0.0973 | 0.7619 | 0.7931 | 0.8485 |
| Complete engineered | 0.0837 | 0.9436 | 0.8659 | 0.9103 |

HDF, PWF and OSF achieve substantially higher diagnostic
performance than TWF.

TWF remains difficult to predict due to its stochastic
failure mechanism and limited positive observations.

Detailed precision, recall, F1-score and PR-AUC results
for all methods are available in
`agent2_development_results/per_label_comparison.csv`.

### 7.6 TreeSHAP and Physical Rule Agreement

TreeSHAP explanations were generated exclusively for
outer-validation observations.

A total of 127,936 fault-specific explanations were exported.

The following table presents the mean proportion of the
three highest-ranked SHAP features associated with the
corresponding physical fault rule, for the complete
engineered configuration.

| Fault | True Positives | Feature Relevance (TP) | False Positives | Feature Relevance (FP) |
|---|---:|---:|---:|---:|
| TWF | 17 | 33.3% | 354 | 32.9% |
| HDF | 92 | 92.4% | 5 | 100.0% |
| PWF | 71 | 57.7% | 16 | 70.8% |
| OSF | 71 | 82.2% | 5 | 80.0% |

For the complete engineered configuration, the physical
fault predicates are satisfied in all correctly detected
HDF, PWF and OSF cases.

The TWF wear-risk region is not a deterministic fault rule.

Feature relevance alone does not establish a correct
diagnosis or causal interpretation. Relevant SHAP features
may also appear in false-positive predictions.

Full results, including true negatives, false negatives
and missing-measurement explanations, are available in
`agent2_development_results/SHAP_rule_agreement.csv`.

### 7.7 Diagnostic Uncertainty

The diagnostic status distribution for the PMDI engineered
configuration is:

| Diagnostic Status | Observations | True Known-Fault Cases |
|---|---:|---:|
| diagnosis | 265 | 214 |
| no_known_fault | 7,594 | 8 |
| uncertain | 137 | 50 |
| Total | 7,996 | 272 |

The uncertainty rate is 1.71%.

The diagnostic status mechanism does not guarantee
error-free diagnosis or absence of known faults.

The official Agent 2 test remains locked.

### 7.8 Relation to Previous Research

Lebbie et al. (2026) identified a relationship between
sensor acquisition patterns and recorded fault types
in the AI4I-PMDI benchmark.

Their binary fault detection experiments reported
higher PR-AUC on the published PMDI dataset (0.878)
than on the complete dataset (0.778).

The present multi-label experiments exhibit a similar
trend, with PMDI engineered achieving a Macro AP of
0.7717 compared with 0.7401 for complete engineered.

However, these numerical results are not directly
comparable because the classification objectives
and evaluation protocols differ.

Unlike the single diagnostic label used in the published
PMDI audit, the present work reconstructs simultaneous
fault labels from the original AI4I dataset.

Evaluation under alternative inspection schedules
and the incorporation of historical sensor readings
remain potential directions for future research.

Reference: [Lebbie et al. (2026)](https://doi.org/10.58970/JSR.1258).

---

## 8. Exported Results & Artifacts

### 8.1 Data Audit Results

**Directory:** `agent2_audit_results/`

The folder contains:

- Dataset integrity and provenance records.
- Multi-label fault distribution analysis.
- Simultaneous fault observations.
- Missingness-only baseline results.
- Feature validation records.
- Grouped cross-validation manifests.
- Baseline metrics and bootstrap confidence intervals.
- SHA-256 integrity verification records.

Detailed file descriptions are available in the
[Audit Results Documentation](agent2_audit_results/README.md).

### 8.2 Development Results

**Directory:** `agent2_development_results/`

The folder contains:

- Development out-of-fold predictions.
- XGBoost model comparison results.
- Per-label diagnostic performance metrics.
- System-level bootstrap confidence intervals.
- Paired baseline comparisons.
- Probability reliability diagnostics.
- Diagnostic uncertainty analysis.
- TreeSHAP explanations and physical-rule agreement.
- Development JSON output examples.
- Scientific figures in PNG, PDF and SVG formats.
- Protocol commit verification and SHA-256 integrity records.

A total of 51 exported files are included, with
50/50 recorded SHA-256 integrity checks successfully verified.

Detailed file descriptions are available in the
[Development Results Documentation](agent2_development_results/README.md).

---

## 9. Repository Structure & Usage

### 9.1 Repository Structure

```text
Agent-2-AI4I/
|
|-- Agent_2_AI4I.ipynb
|-- agent2_protocol.json
|-- agent2_audit_results/
|   |-- README.md
|   |-- Audit results and verification files
|-- agent2_development_results/
|   |-- figures/
|   |-- README.md
|   |-- Development results and verification files
|-- RESPONSE_TO_PROFESSOR.md
|-- README.md
```

| Component | Description |
|---|---|
| `Agent_2_AI4I.ipynb` | Experimental development notebook |
| `agent2_protocol.json` | Pre-registered experimental protocol |
| `agent2_audit_results/` | Dataset audit and baseline results |
| `agent2_development_results/` | Model development results, statistical evaluation, SHAP analysis and scientific figures |
| `RESPONSE_TO_PROFESSOR.md` | Supervisor feedback and methodological revisions |
| `README.md` | Project documentation |

### 9.2 Notebook Execution

The notebook runs in Google Colab.

1. Open `Agent_2_AI4I.ipynb`.
2. Upload `agent2_protocol.json` to the Colab Files directory.
3. Select the required execution mode.
4. Execute the notebook sequentially.
5. Download the automatically generated results archive.

The datasets are downloaded automatically.

Two execution modes are supported:

- Audit-only mode.
- Development model training and evaluation mode.

The development experiments have been completed.
The notebook does not implement official test evaluation.
---

## 10. Scientific Limitations & Future Work

### 10.1 Scientific Limitations

- The fault labels are highly imbalanced.
- Sensor missingness is associated with fault types.
- TWF has limited predictability due to its stochastic nature.
- Bootstrap intervals may be affected by the limited
  number of Systems containing rare faults.
- The Agent 1 partition has been examined previously;
  it is not a pristine independent validation dataset.
- Agent 2 official test performance has not yet been evaluated.
- Real-world industrial deployment has not been validated.

### 10.2 Future Work

- Supervisor review of the development results.
- Final diagnostic configuration selection and freezing.
- Official test evaluation after supervisor approval.
- Standalone Agent 2 deployment package.
- Integration with Agents 1 and 3.
- Validation under real-world industrial conditions.

---

## 11. References

- AI4I 2020 Predictive Maintenance Dataset.
  [UCI Machine Learning Repository](https://doi.org/10.24432/C5HS5C).
- Lebbie, C., Langa Júnior, J. da C. E., Mkaliainga, M. S.,
  & Jalloh, C. I. (2026). Hidden Faults Under Partial Sensor
  Acquisition: Revisiting the AI4I-PMDI Benchmark and the
  Value of Machine History. *Journal of Scientific Reports,
  15*(1), 415–434.
  https://doi.org/10.58970/JSR.1258
