# UAPS-DHS-ML-Workshop

Hands-on machine learning practicals with Demographic and Health Surveys (DHS) data for the **Union for African Population Studies (UAPS) — Data & AI Scientific Thematic Panel Capacity-Building Workshop**.

* **Facilitator:** Jamilu Sani (*Department of Demography and Social Statistics, Federal University Birnin Kebbi, Nigeria*)
* **Contact:** jamilu.sani@fubk.edu.ng | [LinkedIn](https://www.linkedin.com/in/jamilu-sani-4021b766)

---

## Workshop Notebooks & Datasets

| Practical | Outcome Type | Notebook | Dataset |
| :--- | :--- | :--- | :--- |
| **Day 2 — Practical 1:** Antenatal Care Visits (`<8` vs. `8+` visits) | Balanced (`57.5%` vs. `42.5%`) | [Day2_UAPS_Balanced_ANC8_Revised_Clean_Data_and_Survey_Weights.ipynb](Day2_UAPS_Balanced_ANC8_Revised_Clean_Data_and_Survey_Weights.ipynb) | [ZZIR62FL_Clean_ANC8_ANC4_Workshop.dta](ZZIR62FL_Clean_ANC8_ANC4_Workshop.dta) |
| **Day 2 — Practical 2:** *(Coming Soon)* | Imbalanced Outcome | *Coming soon* | *Coming soon* |

---

## How to Run in Google Colab

1. Click the **Open in Colab** badge at the top of the notebook (or open the `.ipynb` file above and click **Open in Colab**).
2. Download the matching `.dta` dataset from this repository (click the file name, then click the **Download raw file** icon).
3. Run the notebook cells in order (`Shift + Enter`) and upload the `.dta` file when prompted in **Step 1.2**.

## What the Practical Covers

1. **Upload & Explore Prepared DHS Data:** Inspect structure, Stata value labels, missingness, and predictor associations (Cramér's V).
2. **Cluster-Aware Splitting & Preprocessing:** Split training and test sets by DHS primary sampling unit (`cluster_id`) without PSU leakage and one-hot encode categorical predictors.
3. **5-Fold Cluster Cross-Validation:** Compare a Majority-Class Baseline against Logistic Regression, Decision Tree, Random Forest, and XGBoost.
4. **Survey-Weighted Independent Test Evaluation:** Evaluate population-weighted Accuracy, Balanced Accuracy, Sensitivity, Specificity, AUROC, PR-AUC, and confusion matrices.
5. **Explainable AI (SHAP):** Interpret global predictor importance, category-level beeswarm distributions, individual local waterfalls, and an interactive "What-If" DHS profile simulator.
