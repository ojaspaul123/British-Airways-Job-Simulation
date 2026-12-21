# British Airways Data Science Job Simulation (Forage)

Customer demand modelling and predictive analytics completed as part of the **British Airways Data Science Job Simulation** on Forage.

> **Disclaimer:** This repository contains portfolio work from a simulated job experience on Forage, not proprietary work performed for British Airways. Raw datasets and Forage-provided templates are excluded in accordance with simulation usage terms. Built with AI assistance.

---

## Repository Structure (Sequential Workflow)

```text
British-Airways-Job-Simulation/
├── 01_Lounge_Eligibility/
│   └── README.md
├── 02_Data/
│   ├── README.md
│   └── .gitkeep                      # Local CSVs go here (ignored by .gitignore)
├── 03_Data_Preparation_and_EDA/
│   ├── README.md
│   └── 01_data_preparation_and_eda.ipynb
├── 04_Predictive_Modeling/
│   ├── README.md
│   ├── 02_booking_predictive_model.ipynb
│   └── images/
│       └── .gitkeep                  # Generated feature_importance.png goes here
├── .gitignore
├── README.md
└── requirements.txt
```

---

## Workflow Stages & Results

| Stage | Folder | What It Does | Key Output / Result |
|---|---|---|---|
| **01** | [01_Lounge_Eligibility](01_Lounge_Eligibility/) | Estimates Terminal 3 lounge demand by haul and region | Reusable Tier 1–3 lookup table & schedule capacity model |
| **02** | [02_Data](02_Data/) | Local storage for `customer_booking.csv` (excluded from Git) | Keeps raw & cleaned CSVs out of version control |
| **03** | [03_Data_Preparation_and_EDA](03_Data_Preparation_and_EDA/) | Removes 719 duplicates, explores conversion rates, engineers features | `customer_booking_cleaned.csv` |
| **04** | [04_Predictive_Modeling](04_Predictive_Modeling/) | Trains balanced Random Forest with 5-fold CV & permutation importance | **ROC AUC 0.78**, **Recall 73%**, **2.9x top-decile lift** |

---

## Quick Start

1. **Install dependencies:**
   ```bash
   python -m venv .venv
   .venv\Scripts\activate           # Windows (or source .venv/bin/activate on macOS/Linux)
   pip install -r requirements.txt
   ```
2. **Add the Task 2 dataset locally:**
   Place `customer_booking.csv` inside `02_Data/`.
3. **Run the notebooks in sequence:**
   - First run `03_Data_Preparation_and_EDA/01_data_preparation_and_eda.ipynb`
   - Then run `04_Predictive_Modeling/02_booking_predictive_model.ipynb` (saves `04_Predictive_Modeling/images/feature_importance.png`)
