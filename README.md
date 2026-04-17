# Causal Impact of GST on Inflation (CPI)

### Difference-in-Differences + Event Study + Semantic Mapping

## Overview

This project evaluates whether **GST rate changes causally impacted inflation** in India using CPI microdata (2021–2023).

Unlike standard analyses, this project tackles two major challenges:

* Mapping **GST micro-level items → CPI macro categories**
* Ensuring **valid causal inference under real-world data instability**

We combine **NLP-based semantic mapping** with **econometric causal inference** to build a robust policy evaluation pipeline.

---

## Key Contributions

### 🔹 1. Semantic Micro-to-Macro Assignment (SMMA)

* Uses **Sentence Transformers** to map GST items → CPI groups
* Achieves:

  * 67.7% Top-1 accuracy
  * 70.9% Top-3 semantic accuracy 

---

### 🔹 2. Automated CPI–GST Panel Construction

* Cleans and merges CPI + GST datasets
* Automatically generates:

  * Treatment indicators
  * Post-period flags
  * DiD variables

---

### 🔹 3. Causal Inference Framework

* Difference-in-Differences (DiD)
* Event-study design (dynamic effects)
* Cluster-robust standard errors

---

### 🔹 4. Diagnostic & Validation Pipeline

* **Placebo tests** → detect false positives
* **Pre-trend analysis** → test parallel trends
* **Synthetic data experiments** → validate estimator behavior
* **Semi-synthetic shock injection** → recover known causal effects

---

## Key Findings

* Estimated GST impact:

  * **+4.86 percentage point increase in inflation** for treated groups 

* However:

  * Significant **pre-trends detected** → violates strict DiD assumptions
  * Real-world CPI data shows **structural differences across categories**

* Synthetic validation confirms:

  * Model works correctly when assumptions hold
  * Observed instability comes from **data, not model flaws**

---

## Methodology Pipeline

```id="t7pd7h"
GST Data → Cleaning → Semantic Mapping (SMMA)
        ↓
CPI Data → Cleaning → Merge Panel Dataset
        ↓
Treatment Assignment (GST Shock)
        ↓
DiD + Event Study Models
        ↓
Diagnostics + Synthetic Validation
```

---

## Project Structure

```id="azj3h7"
.
├── notebooks/
│   ├── 01_mapping_and_cleaning.ipynb
│   ├── 02_event_study_analysis.ipynb
│
├── data/
│   ├── gstonly_18july22.csv
│   ├── CPI_2021_2022_2023_AllIndia_Urban_cleaned.csv
│
└── README.md
```

---

## Tech Stack

* Python
* pandas, numpy
* statsmodels (econometrics)
* sentence-transformers (NLP)
* matplotlib, seaborn

---

## Important Insight

> Significant placebo effects in real data are not model failures —
> they arise from **structural heterogeneity and non-parallel trends** in CPI categories.

---

## Future Work

* Modern DiD estimators
* Household-level GST incidence
* Better semantic mapping with domain-tuned embeddings

---

## Authored by Team DietCode
