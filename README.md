# Survival Prediction Model for Breast Cancer Recurrence

This repository contains code, data processing workflows, and results for a
survival analysis project that predicts breast cancer recurrence using
Random Survival Forests (RSF) on TCGA breast cancer clinical data.

The project compares RSF with Cox proportional hazards and standard random
forest models under a heavily right-censored setting.

## Authors
- Qianyi Wang  
- Haochen Tan  
- Zhiqian He  

Advisor: Anarina Murillo  
January 2026

---

## Background
Breast cancer recurrence risk is heterogeneous across patients and evolves
over time, making long-term follow-up costly and logistically challenging.
Estimating patient-specific recurrence-free probabilities can provide
valuable information for clinical decision-making and follow-up planning.

Survival prediction in this setting must explicitly account for right
censoring and complex, potentially nonlinear relationships between patient
characteristics and recurrence risk.

---

## Research Goal
The primary goal of this study is to build a survival prediction model that
estimates the probability that a patient’s breast cancer has not recurred by
time t. Model comparisons are conducted to demonstrate the advantages of Random Survival 
Forests for this prediction task under heavy right-censoring.

---

## Data

### Source
- TCGA Breast Cancer dataset (via cBioPortal)
- Publicly available

### Sample
- Original cohort: 3,879 patients
- Final analysis cohort: 1,581 patients
- Censoring rate: ~77%

### Outcome
- **Recurrence-Free Survival (RFS)**
  - Time variable: `RFS_MONTHS`
  - Event indicator: `RFS_STATUS`
  - Patients without recurrence were right-censored

### Raw Data Files
- `Data_clinical_patient.txt:`
- `Data_clinical_sample.txt`
- `Data_methylation_promoters_rrbs.txt`
- `Data_mrna_illumina_microarray.txt`
- `Data_mutations.txt`

Processed datasets are stored in:
- `data/BreastCancerData_processed/`

---

## Methods

### Data Cleaning
- Clinical variables: Multiple Imputation by Chained Equations (MICE)
- Mutation-derived variables: Median imputation
- Omics-derived variables: Missing treated as `"Unknown"`

### Survival Modeling
- Primary model: Random Survival Forest (RSF)
- Outcome: Recurrence-Free Survival (RFS)
- Prediction target: Patient-specific survival function Ŝ(t | X)

### Supporting Comparisons
- Cox proportional hazards model
- Standard random forest (fixed-horizon classification)

These models are included to contextualize predictive performance and to
highlight the importance of censoring-aware survival methods.
---

## Results
The Random Survival Forest model demonstrated consistent discriminative
ability in estimating recurrence-free survival probabilities under heavy
censoring.

Comparative analyses showed that:
- Cox PH was limited by linearity and proportional hazards assumptions
- Standard random forest failed to account for censoring

These findings support the use of RSF as an appropriate framework for
survival prediction in this setting.

---

## Repository Structure
.
├── data/
│ ├── BreastCancerData_raw/
│ └── BreastCancerData_processed/
├── notebook/
│ ├── EDA/
│ ├── Prediction and Comparison/
│ ├── cleaning/
│ └── model fitting/
├── reports/
│ └── Survival_Prediction_Model_for_Recurrence_in_Breast_Cancer.pdf
├── results/
│ ├── figures/
│ └── tables/
├── video/
│ └── video_scripts.rtf
└── README.md


---

## Report
The full project report is available here:

📄 `reports/Survival_Prediction_Model_for_Recurrence_in_Breast_Cancer.pdf`

---

## References
This project builds primarily on the following methodological frameworks:
- Ishwaran et al. (2008): Random Survival Forests
- Harrell et al. (1982): Concordance index for survival prediction
- Liu et al. (2018): TCGA survival endpoint construction

---

## License
This project is for ENAR 2026 DataFest event use.

