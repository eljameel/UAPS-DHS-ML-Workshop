# UAPS-DHS-ML-Workshop

Hands-on machine learning practicals with Demographic and Health Surveys (DHS) data for the **Union for African Population Studies (UAPS) — Data & AI Scientific Thematic Panel Capacity-Building Workshop**.

- **Facilitator:** Jamilu Sani (*Department of Demography and Social Statistics, Federal University Birnin Kebbi, Nigeria*)
- **Contact:** [jamilu.sani@fubk.edu.ng](mailto:jamilu.sani@fubk.edu.ng) | [LinkedIn](https://www.linkedin.com/in/jamilu-sani-4021b766)

---

## Workshop Notebooks, Datasets & Recordings

| Session & Practical | Outcome Type | Notebook & Colab Link | Dataset | Video Walkthrough |
| :--- | :--- | :--- | :--- | :--- |
| **Day 2 — Practical 1:** Antenatal Care Visits (`<8` vs. `8+` visits) | Balanced (`57.5%` vs. `42.5%`) | [Day2_UAPS_Balanced_ANC8_Revised_Clean_Data_and_Survey_Weights.ipynb](Day2_UAPS_Balanced_ANC8_Revised_Clean_Data_and_Survey_Weights.ipynb)<br>[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/eljameel/UAPS-DHS-ML-Workshop/blob/main/Day2_UAPS_Balanced_ANC8_Revised_Clean_Data_and_Survey_Weights.ipynb) | [ZZIR62FL_Clean_ANC8_ANC4_Workshop.dta](ZZIR62FL_Clean_ANC8_ANC4_Workshop.dta) | [Watch Day 2 Recording on YouTube](https://youtu.be/rwbjeNBP-N8?si=Uem7xccQLgYSZABs) |
| **Day 3 — Practical 2:** Optimal Antenatal Care (`<4` vs. `4+` visits) | Imbalanced (`13.0%` vs. `87.0%`) | [Day3_UAPS_Imbalanced_ANC4_Revised_Clean_Data_and_Survey_Weights_ClassWeight_git.ipynb](Day3_UAPS_Imbalanced_ANC4_Revised_Clean_Data_and_Survey_Weights_ClassWeight_git.ipynb)<br>[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/eljameel/UAPS-DHS-ML-Workshop/blob/main/Day3_UAPS_Imbalanced_ANC4_Revised_Clean_Data_and_Survey_Weights_ClassWeight_git.ipynb) | [ZZIR62FL_Clean_ANC8_ANC4_Workshop.dta](ZZIR62FL_Clean_ANC8_ANC4_Workshop.dta) | *Coming soon* |

---

## How to Run in Google Colab

1. Click the **Open in Colab** badge for either **Day 2** or **Day 3** in the table above.
2. Download the shared dataset ([ZZIR62FL_Clean_ANC8_ANC4_Workshop.dta](ZZIR62FL_Clean_ANC8_ANC4_Workshop.dta)) from this repository (click the file name, then click the **Download raw file** icon).
3. Run the notebook cells in order (`Shift + Enter`) and upload the `.dta` file when prompted in **Step 1.2**.

---

## What the Practicals Cover

1. **Upload & Explore Prepared DHS Data:** Inspect structure, Stata value labels, missingness, and predictor associations (Cramér's V).
2. **Cluster-Aware Splitting & Preprocessing:** Split training and test sets by DHS primary sampling unit (`cluster_id`) without PSU leakage and one-hot encode categorical predictors.
3. **5-Fold Cluster Cross-Validation & Imbalance Handling:**
   - **Day 2 (Balanced Outcome):** Compare a Majority-Class Baseline against Logistic Regression, Decision Tree, Random Forest, and XGBoost.
   - **Day 3 (Imbalanced Outcome):** Compare baseline models against **Class Weighting** (`class_weight='balanced'` / `scale_pos_weight`) and **SMOTEN** resampling inside leakage-free folds.
4. **Survey-Weighted Independent Test Evaluation:** Evaluate population-weighted Accuracy, Balanced Accuracy, Sensitivity, Specificity, AUROC, PR-AUC, and confusion matrices.
5. **Explainable AI (SHAP):** Interpret global predictor importance, category-level beeswarm distributions, individual local waterfalls, and an interactive "What-If" DHS profile simulator.

---

## Additional Resources
### Day 2
- **Presentation Slides:** [Download Day 2 Workshop Slides (PDF)](<Day2 Visual Guide to Machine Learning with DHS Data  The Balanced ANC8 Practical _git.pdf>)
- **Dataset:** [ZZIR62FL_Clean_ANC8_ANC4_Workshop.dta](ZZIR62FL_Clean_ANC8_ANC4_Workshop.dta)
- **Video Presentation:** [Watch Day 2 Presentation on YouTube](https://youtu.be/rwbjeNBP-N8)

### Day 3
- **Presentation Slides:** [Download Day 3 Workshop Slides (PDF)](<Day3 Visual Guide to Imbalanced Classification with DHS Data  The ANC4 Practical _git.pdf>)
- **Dataset:** [ZZIR62FL_Clean_ANC8_ANC4_Workshop.dta](ZZIR62FL_Clean_ANC8_ANC4_Workshop.dta)
- **Video Presentation:** [Watch Day 3 Presentation on YouTube](https://dub.sh/MnUpuGp)



  
