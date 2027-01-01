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

**Current development stage:** Revision 11 — Data audit
completed. Model training and official test evaluation
remain pending.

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

Diagnostic performance will be evaluated using:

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

The proposed diagnostic architecture consists of four
independent binary XGBoost classifiers, one for each
fault type.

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

The development notebook implements TreeSHAP analysis
for the four diagnostic classifiers.

The planned evaluation compares the most influential
features against the corresponding physical fault rules,
separately for correct and incorrect predictions.

Model training and SHAP evaluation remain pending.

---

## 6. Diagnostic Output & Uncertainty

The proposed Agent 2 diagnostic interface supports:

- Per-label fault probabilities.
- Independent fault decisions.
- Diagnostic uncertainty status.
- Three most influential SHAP features.
- Physical fault-rule agreement.

Three overall diagnostic statuses are defined:

| Status | Description |
|---|---|
| diagnosis | At least one confidently identified known fault |
| no_known_fault | No known fault is confidently identified, with all labels classified as negative |
| uncertain | At least one fault decision requires further review |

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

These results establish the initial baseline.
No trained XGBoost results or official test metrics
are reported at this stage.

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
|-- RESPONSE_TO_PROFESSOR.md
|-- README.md
```

| Component | Description |
|---|---|
| `Agent_2_AI4I.ipynb` | Experimental development notebook |
| `agent2_protocol.json` | Pre-registered experimental protocol |
| `agent2_audit_results/` | Dataset audit and baseline results |
| `RESPONSE_TO_PROFESSOR.md` | Supervisor feedback and methodological revisions |
| `README.md` | Project documentation |

### 9.2 Notebook Execution

The notebook runs in Google Colab.

1. Open `Agent_2_AI4I.ipynb`.
2. Upload `agent2_protocol.json` to the Colab Files directory.
3. Execute the notebook sequentially.
4. Download the generated audit results archive.

The datasets are downloaded automatically.

Model training remains disabled by default until the
pre-registration and data audit have been verified
and any audit issues have been resolved.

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

- Development-only training of the four XGBoost classifiers.
- Comparison of partial and complete measurement configurations.
- Diagnostic probability and uncertainty assessment.
- TreeSHAP and physical rule agreement evaluation.
- Official test evaluation after supervisor approval.
- Standalone Agent 2 deployment package.
- Integration with Agents 1 and 3.

---

## 11. References

- AI4I 2020 Predictive Maintenance Dataset.
  [UCI Machine Learning Repository](https://doi.org/10.24432/C5HS5C).
- Lebbie et al. (2026). Hidden Faults Under Partial Sensor
  Acquisition: Revisiting the AI4I-PMDI Benchmark and the
  Value of Machine History.
  [DOI: 10.58970/JSR.1258](https://doi.org/10.58970/JSR.1258).
