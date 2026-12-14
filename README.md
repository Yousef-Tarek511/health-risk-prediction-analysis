# 🫀 Health Risk Prediction — Cardiovascular Disease Data Analysis

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Wrangling-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-013243?logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-Hypothesis%20Testing-8CAAE6?logo=scipy&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-PCA%20%26%20RF-F7931E?logo=scikitlearn&logoColor=white)
![Tkinter](https://img.shields.io/badge/Bonus%20GUI-Tkinter%20Desktop%20App-0891B2)
![Dataset](https://img.shields.io/badge/Cleaned%20Cohort-68%2C574%20Patients-2ECC71)

An end-to-end **Data Analysis, Statistical Validation, Dimensionality Reduction (PCA), and Interactive Risk Assessment** project developed for **CS307 — Data Analysis and Algorithms (Fall 2025)** at **Helwan National University (HNU), Faculty of Computer Science & Information Technology** *(Project Idea #4: Health Risk Prediction)*.

---

## 📌 Executive Overview

Cardiovascular diseases (CVDs) are the leading cause of global mortality (~17.9M deaths/year). Using `70,000` routine clinical examination records (`data/cardio_train.csv`), this project executes a reproducible five-notebook workflow—from clinical outlier auditing to formal statistical hypothesis testing and full-rank Principal Component Analysis—culminating in an offline **Tkinter Desktop GUI** for real-time cardiovascular risk estimation.

### Key Analytical Highlights
| Analytical Dimension | Key Result |
| :--- | :--- |
| **Cleaned Cohort** | **`68,574` validated adult records** (ages `30–65`) after removing `24` duplicates & `1,402` impossible clinical outliers (`2.00%`) |
| **Class Balance** | Nearly even split: **`34,644` Healthy (`50.5%`)** vs. **`33,930` At-Risk (`49.5%`)** |
| **Strongest Linear Drivers** | Systolic BP (`r = 0.43`, `+14.29 mmHg` shift), Diastolic BP (`r = 0.34`), Age (`r = 0.24`), Cholesterol (`r = 0.22`), Weight (`r = 0.18`) |
| **Peak Compound Risk** | **Obese BMI + Well Above Cholesterol → `80.7%`** CVD probability (Cholesterol `RR = 1.75`; Obese BMI `RR = 1.57` vs. Normal) |
| **Statistical Validation** | All 5 continuous clinical metrics reject $H_0$ in Welch's *t*-tests (`p < 1e-300`); all 7 categorical factors reject independence in Chi-Square (`p < 0.05`) |
| **Smoking Paradox Verified** | Unadjusted `P(Cardio=1 | Smoker) = 46.84%` vs. `49.73%` is explained by demographic confounding (smokers are younger `52.25 vs. 53.39` yrs, `86.86%` male, lower mean BMI) |
| **Full-Rank PCA (9 Features)** | 6 components retain **`83.82%`** variance; `PC1` (`24.0%` cardiometabolic load) separates Healthy (`-0.648`) vs. At-Risk (`+0.662`) centroids by **`+1.31`** units |
| **Bonus Desktop GUI Model** | Regularized Random Forest (`73.3%` Holdout Accuracy, `76.0%` Precision, `0.714` F1) powering offline inference in `app/gui_app.py` |

---

## 🗺️ End-to-End Analytical Workflow

![End-to-End Data Analysis Workflow](docs/workflow_flowchart.png)

---

## 📓 Pipeline Breakdown (Notebooks 01–05)

| Stage | Notebook | Core Methods & Key Outputs |
| :---: | :--- | :--- |
| **01** | [`notebooks/01_data_wrangling.ipynb`](notebooks/01_data_wrangling.ipynb) | Verifies `0` missing values & valid categorical domains; drops `id` and `24` duplicates; converts `age` (days → `age_years`); filters `1,402` physiologically impossible BP/height/weight outliers → exports `data/cleaned_data.csv` (`68,574 × 12`). |
| **02** | [`notebooks/02_eda.ipynb`](notebooks/02_eda.ipynb) | Target balance bar chart, univariate histograms + KDE curves, Healthy vs. At-Risk boxplots, categorical CVD prevalence grids, systolic BP-by-age trajectory, and lower-triangle Pearson correlation matrix. |
| **03** | [`notebooks/03_feature_engineering.ipynb`](notebooks/03_feature_engineering.ipynb) | Engineers `bmi`, WHO `bmi_category` bins (`Underweight` → `Obese`), `pulse_pressure` (`ap_hi - ap_lo`), and `age_group`; applies ordinal encoding, `StandardScaler`, **ANOVA F-Test** (Filter) + **Lasso L1** (Embedded) → exports `data/featured_data.csv` (`68,574 × 18`). |
| **04** | [`notebooks/04_probability_hypothesis.ipynb`](notebooks/04_probability_hypothesis.ipynb) | Computes `P(Cardio=1 | X)` and Relative Risk against clinically healthy baselines, verifies smoking confounding, plots BMI × Cholesterol compound risk heatmap, fits theoretical Normal PDFs (`bmi`, `ap_hi`), and runs **Welch's *t*-tests** & **Chi-Square + Cramér's V**. |
| **05** | [`notebooks/05_pca_and_modeling.ipynb`](notebooks/05_pca_and_modeling.ipynb) | Runs **full-rank 9-feature PCA** (excluding linearly dependent `pulse_pressure` to avoid `PC10 = 0%`), plots Scree/Loadings & 2D Healthy vs. At-Risk cluster centroids, validates the Bonus GUI Random Forest classifier, and serializes `models/health_risk_model.pkl`. |

---

## 📈 Visual Highlights

<p align="center">
  <img src="docs/joint_compound_risk_matrix.png" width="48%" alt="Compound Risk Matrix" />
  <img src="docs/pca_clusters.png" width="48%" alt="2D PCA Cluster Projection" />
</p>

<p align="center">
  <img src="docs/pca_variance_loadings.png" width="96%" alt="PCA Variance and Feature Loadings" />
</p>

---

## 🖥️ Bonus Desktop GUI Application (`app/gui_app.py`)

To earn the **Bonus GUI** requirement with genuine real-time risk estimation, `app/gui_app.py` provides a clean, offline **Tkinter** desktop application powered by `models/health_risk_model.pkl`:
- **Instant Clinical Calculations:** Automatically computes and displays **BMI**, **WHO BMI Category**, and **Pulse Pressure (`mmHg`)** from patient inputs.
- **Clinical Input Validation:** Enforces realistic adult ranges and verifies `Systolic BP (ap_hi) > Diastolic BP (ap_lo)`.
- **Offline Reliability:** Loads the pre-trained `RandomForestClassifier` immediately (with automatic fallback training from `data/cardio_train.csv` if the `.pkl` file is missing).
- **Color-Coded Risk Output:** Clear Low-Risk (green) vs. High-Risk (red) percentage probability display, with cohort age-range notice (`30–65` years; educational use only).

---

## 📁 Repository Structure

```text
Data Analysis/
├── app/
│   └── gui_app.py                                    # Bonus Tkinter Desktop Risk Predictor
├── data/
│   ├── cardio_train.csv                              # Raw dataset (70,000 × 13, semicolon-delimited)
│   ├── cleaned_data.csv                              # Cleaned dataset (68,574 × 12)
│   └── featured_data.csv                             # Engineered dataset (68,574 × 18)
├── docs/
│   ├── workflow_flowchart.png                        # End-to-end analytical workflow diagram
│   ├── target_distribution.png                       # Class balance bar chart
│   ├── univariate_distributions.png                  # Continuous feature histograms & KDEs
│   ├── continuous_metrics_boxplots.png               # Healthy vs. At-Risk boxplots
│   ├── categorical_prevalence.png                    # CVD prevalence across categorical factors
│   ├── bp_age_trajectory.png                         # Systolic BP progression across age
│   ├── correlation_matrix.png                        # Lower-triangle Pearson correlation heatmap
│   ├── validation_of_engineered_features.png         # BMI categories & Pulse Pressure validation
│   ├── feature_selection.png                         # ANOVA F-Score & Lasso L1 ranking
│   ├── joint_compound_risk_matrix.png                # P(Cardio=1 | BMI, Cholesterol) heatmap
│   ├── probability_distributions.png                 # Empirical vs. Normal PDF distribution fit
│   ├── pca_variance_loadings.png                     # PCA Scree plot & PC1/PC2 loadings heatmap
│   ├── pca_clusters.png                              # 2D PCA Healthy vs. At-Risk cluster projection
│   └── model_evaluation.png                          # Holdout Confusion Matrix & Gini Importance
├── models/
│   └── health_risk_model.pkl                         # Serialized Random Forest model for GUI
├── notebooks/
│   ├── 01_data_wrangling.ipynb                       # Stage 1: Cleaning & outlier audit
│   ├── 02_eda.ipynb                                  # Stage 2: Univariate & multivariate EDA
│   ├── 03_feature_engineering.ipynb                  # Stage 3: Feature creation & ANOVA/Lasso selection
│   ├── 04_probability_hypothesis.ipynb               # Stage 4: Probabilities, distributions & tests
│   └── 05_pca_and_modeling.ipynb                     # Stage 5: Full-rank PCA & GUI model export
├── CS307_Health_Risk_Prediction_Report.docx          # Editable 15-page academic project report
├── CS307_Health_Risk_Prediction_Report.pdf           # Print-ready PDF project report
├── CS307-Group-Project-Cover-Sheets-(HNU---Fall2025).pdf
├── Final_Project_Ideas_Detailed.pdf
└── README.md
```

---

## 🚀 Quickstart & Usage

### 1. Install Dependencies
```bash
pip install numpy pandas matplotlib seaborn scipy scikit-learn joblib jupyter
```

### 2. Run the Analysis Notebooks (Optional — All Outputs Pre-Executed)
Launch Jupyter and execute notebooks `01` through `05` sequentially inside `notebooks/`:
```bash
jupyter notebook notebooks/
```

### 3. Launch the Bonus Desktop GUI
From the project root directory:
```bash
python app/gui_app.py
```

---

## 👥 Team Members & Roles

| Student ID | Full Name | Assigned Role | Primary Deliverable |
| :---: | :--- | :--- | :--- |
| `931240179` | يوسف طارق السيد سليمان | Data Acquisition & Cleaning | `01_data_wrangling.ipynb` |
| `931260050` | عبدالرحمن محمد محمد لبيب | Exploratory Data Analysis & Visualization | `02_eda.ipynb` |
| `931260199` | عبدالرحمن خالد فايز | Feature Engineering & Selection | `03_feature_engineering.ipynb` |
| `931251010` | عبدالرحمن محمود حمدي | Probability & Hypothesis Testing | `04_probability_hypothesis.ipynb` |
| `931260087` | زياد محمد صفوت | PCA & Insight Visualization | `05_pca_and_modeling.ipynb` |

---

## 📚 Key References
- **WHO (2000).** *Obesity: Preventing and Managing the Global Epidemic* (WHO Technical Report Series 894) & WHO CVD Fact Sheet.
- **D'Agostino et al. (2008).** *General Cardiovascular Risk Profile for Use in Primary Care: The Framingham Heart Study.* Circulation, 117(6), 743–753.
- **Franklin et al. (1999).** *Is Pulse Pressure Useful in Predicting Risk for Coronary Heart Disease?* Circulation, 100(4), 354–360.
- **Tibshirani (1996).** *Regression Shrinkage and Selection via the Lasso.* JRSS-B, 58(1), 267–288.
- **Welch (1947).** *The Generalization of 'Student's' Problem when Several Different Population Variances are Involved.* Biometrika, 34(1–2), 28–35.
- **Jolliffe & Cadima (2016).** *Principal Component Analysis: A Review and Recent Developments.* Phil. Trans. R. Soc. A, 374(2065).
- **Breiman (2001).** *Random Forests.* Machine Learning, 45(1), 5–32.
- **Ulianova (2019).** *Cardiovascular Disease Dataset (`cardio_train.csv`).* Kaggle.
