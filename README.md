# AI-Assisted Predictive Maintenance — Technical Manual & Service Specification v1.0

**Author:** gridhound GmbH
**Version:** 1.0
**Last updated:** 12 Feb 2026

---

## 1. Business Context & Definitions

The AI-Assisted Predictive Maintenance Service transforms asset management from a reactive or time-based approach to a condition-based strategy. By analysing a fusion of historical operating data, chemical diagnostics and high-frequency sensor streams, the service calculates the Asset Health Index (AHI) and predicts the Remaining Useful Life (RUL) of critical grid infrastructure.

The primary focus is on capital-intensive assets such as Power Transformers and Switchgear. Failures in these components result in significant outage costs (SAIDI impact), safety risks and emergency replacement expenses. This service utilises Artificial Intelligence to detect subtle degradation patterns—such as early-stage insulation breakdown, cooling inefficiencies or mechanical loosening—that are undetectable by conventional threshold-based monitoring.

### Key Terms

- **Remaining Useful Life (RUL):** An estimate of the time duration from the current moment until the asset can no longer perform its intended function.
- **Dissolved Gas Analysis (DGA):** The study of dissolved gases in transformer oil (e.g. hydrogen, acetylene) used to diagnose internal faults like arcing, overheating or partial discharge.
- **Condition-Based Maintenance (CBM):** Maintenance performed only when objective indicators show signs of decreasing performance or upcoming failure.
- **Asset Health Index (AHI):** A normalised score (e.g. 0–100) representing the overall condition of an asset derived from multiple sub-indicators.

### 1.1 Distribution System Operator (DSO) Context

Grid operators face the challenge of an ageing asset base and increasing load stress due to electrification and renewable integration. Relying on fixed maintenance intervals (e.g. "service every 5 years") is inefficient; it leads to unnecessary maintenance on healthy assets while potentially missing rapidly degrading ones.

To reduce Operational Expenditure (OPEX) and minimise unplanned outages, the DSO requires a system that provides early warnings of failure. This service integrates diverse data silos—SCADA history, chemical lab reports and IoT sensor feeds—to prioritise maintenance activities based on actual asset risk.

---

## 2. Problem Statement

The objective is to deliver a predictive analytics service that continuously monitors the health of critical substations and transformers. The service must ingest heterogeneous data types (timeseries, lab reports, logs) and output actionable health assessments.

The service serves two functions:

1. **Anomaly Detection:** Identify deviations in vibration, acoustics or thermal behaviour that indicate immediate developing faults.
2. **Long-term Prognostics:** Trend the degradation of insulation and mechanical components to forecast when an asset will reach its end of life.

The solution must be capable of distinguishing between normal operational stress (e.g. high load during peak hours) and genuine pathological degradation.

---

## 3. Data Description

### 3.1 Data Dictionaries

The service relies on a fusion of electrical, chemical, mechanical and environmental data.

#### Table 1: Operational & Electrical Data

*Source: SCADA / PQM / Historian.*

| Variable | Description | Role in Analysis |
|---|---|---|
| Load / Current | Amps per phase. | Determines thermal stress and aging rate of insulation. |
| Harmonics (THD) | Total Harmonic Distortion. | High harmonics cause localised heating and stress. |
| Oil Temperature | Top/Bottom oil temp. | Critical input for thermal modelling. |
| Tap Changer Position | OLTC position count. | Correlated with mechanical wear of the tap changer. |

#### Table 2: Chemical & Diagnostic Data

*Source: Laboratory Reports / Online DGA Sensors.*

| Variable | Description | Role in Analysis |
|---|---|---|
| DGA Gases | H2, CH4, C2H2, C2H4, etc. (ppm). | The "blood test" of the transformer. Indicates specific fault types (thermal vs. electrical). |
| Moisture in Oil | ppm water content. | Accelerates paper insulation degradation. |
| Breakdown Voltage | kV. | Dielectric strength of the oil. |
| Furan Analysis | 2-FAL content. | Direct indicator of solid insulation (paper) polymerisation. |

#### Table 3: High-Frequency Sensor Data

*Source: IoT Retrofit Sensors (Vibration/Acoustic).*

| Variable | Description | Role in Analysis |
|---|---|---|
| Vibration | Accelerometer data (g). | Detects loose windings, core resonance or fan bearings failure. |
| Acoustics | Ultrasonic/Audio spectrum. | Detects Partial Discharge (PD) or mechanical anomalies. |

#### Table 4: Contextual & Maintenance Data

*Source: CMMS / Weather Service.*

| Variable | Description | Role in Analysis |
|---|---|---|
| Maintenance Logs | Dates of last service, oil filtering. | Resets the baseline for the AI model. |
| Ambient Temp | Local weather. | Used to normalise cooling performance calculations. |
| Asset Age | Installation date. | Base factor for statistical life expectancy curves. |

---

## 4. Analytics, Scope & Update Frequency

- **Scope:** High-value assets including Power Transformers (HV/MV) and critical Switchgear identified in the Asset Database.
- **Update Frequency:**
  - **Health Score (AHI):** Daily (aggregating slow-moving variables like DGA).
  - **Anomaly Alerts:** Near Real-time (for high-frequency vibration/SCADA violations).
- **Output Format:**
  - **Asset ID:** Unique identifier.
  - **Health Score:** 0 (Critical) to 100 (New).
  - **Predicted RUL:** Estimated days remaining until critical threshold.
  - **Risk Class:** Low / Medium / High.
  - **Diagnostic Flags:** Specific issue identification (e.g. "Cooling System Efficiency Low" or "Partial Discharge Detected").

---

## 5. Evaluation Protocols & Metrics

The purpose of evaluation is to demonstrate that the AI can correctly identify degrading assets before they fail and avoid false alarms.

### 5.1 Data Usage & Validation Strategy

- **Historical Backtesting:** The model shall be run on historical data containing known failure events or major maintenance interventions to verify if the AI would have predicted them in advance.
- **Trend Consistency:** For stable assets, the RUL should decrease monotonically and not fluctuate wildly unless a maintenance event occurs.

### 5.2 Service Evaluation Metrics & KPIs

The service shall be evaluated using the following quantitative metrics:

- **True Positive Rate (Precision):** The percentage of "High Risk" alerts that are confirmed by subsequent physical inspection or diagnostic testing.
  - **Goal:** Minimise false dispatches of maintenance crews.
- **Warning Lead Time:** The average time difference between the initial AI alert and the potential functional failure.
  - **Goal:** Provide sufficient time (weeks/months) for planned intervention.
- **KPI Alignment:** (Qualitative/Long-term)
  - **SAIDI Reduction:** Correlation between service deployment and unplanned outage reduction.
  - **OPEX Savings:** Reduction in routine "time-based" inspections replaced by "condition-based" interventions.
