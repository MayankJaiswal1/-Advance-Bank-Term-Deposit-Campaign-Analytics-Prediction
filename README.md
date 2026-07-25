# 🏦 Advance Bank Term Deposit — Campaign Analytics & Prediction

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-006400?style=flat&logo=xgboost&logoColor=white)
![imbalanced-learn](https://img.shields.io/badge/imbalanced--learn-4B8BBE?style=flat)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat&logo=plotly&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-3776AB?style=flat)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=flat&logo=chartdotjs&logoColor=white)
![Word](https://img.shields.io/badge/Word-2B579A?style=flat&logo=microsoftword&logoColor=white)

Predicting term deposit subscriptions from a Portuguese bank's phone marketing campaign, with a full EDA, model comparison, class-imbalance handling, and a business ROI layer that turns predictions into a call-targeting strategy.

---

## 📊 Dataset

- **Source:** [UCI Bank Marketing Dataset](https://archive.ics.uci.edu/dataset/222/bank+marketing) (`bank-additional-full`)
- **Size:** 41,188 client contacts × 21 features
- **Target:** `y` — did the client subscribe to a term deposit? (`yes` / `no`)
- **Class balance:** 11.27% `yes` — imbalanced, handled explicitly (see below)
- **Features:** demographics (age, job, marital status, education), campaign details (contact method, month, number of contacts, days since last contact), and 5 macroeconomic indicators (`emp.var.rate`, `cons.price.idx`, `cons.conf.idx`, `euribor3m`, `nr.employed`)

> ⚠️ **No missing values.** No `balance` field — `duration` and the macro indicators are used as the closest available proxies where the analysis calls for them.

---

## 🎯 Project Goals

1. 🔍 Explore what drives subscription — demographics, contact method, campaign frequency
2. 🤖 Build and compare predictive models (Logistic Regression, Random Forest, XGBoost)
3. ⚖️ Handle severe class imbalance properly (SMOTE, precision-recall, threshold tuning)
4. 💰 Translate the model into a real business decision — who to call, and what it's worth

---

## 🗂️ Repo Contents

| File | Description |
|---|---|
| `Advance_Bank_Term_Deposit.ipynb` | Full analysis notebook — EDA → modeling → imbalance handling → ROI |
| `Bank_Term_Deposit_Report.docx` | Business-facing Word report with findings & recommendations |
| `Bank_Term_Deposit_Dashboard.html` | Interactive HTML dashboard (open directly in any browser) |
| `data.csv` | Raw dataset |

---

## 🔑 Key Findings

- 🎓 **Students (31.4%)** and 👵 **retirees (25.2%)** subscribe at 2–3x the average rate — far above 💼 blue-collar (6.9%) and services (8.1%) roles, despite those being contacted the most
- 📱 **Cellular contact nearly triples conversion** vs. ☎️ telephone (14.7% vs. 5.2%)
- 📉 **More contacts ≠ more conversions** — subscription rate declines as campaign contact count rises; the first attempt carries the most value
- 🌐 **Macroeconomic conditions matter** — `nr.employed` and `euribor3m` are among the strongest predictors, alongside prior campaign outcome (`poutcome`)

---

## 🤖 Model Comparison

`duration` is **excluded** from every model — it's only known *after* a call ends, so using it would leak the outcome.

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 0.815 | 0.336 | 0.657 | 0.444 | 0.799 |
| Random Forest | **0.858** | **0.414** | 0.638 | **0.502** | **0.816** |
| XGBoost | 0.847 | 0.393 | **0.653** | 0.491 | 0.810 |

🏆 **Random Forest** leads on accuracy/F1/ROC-AUC; XGBoost is carried forward into the imbalance and ROI sections for its stronger generalization as features scale.

---

## ⚖️ Handling Class Imbalance

With only ~11% positive class, accuracy is a misleading scorecard. This project instead:

- ✅ Applies **SMOTE** oversampling to the *training data only* (never the test set)
- ✅ Evaluates with the **precision-recall curve**, not just ROC-AUC
- ✅ **Tunes the decision threshold** (≈0.30–0.50) to maximize F1 instead of defaulting to 0.5

---

## 💰 Business ROI: Call Targeting

Using illustrative unit economics of **$8/call** and **$120/subscription**:

| Threshold | 📞 Calls Made | ✅ Subscriptions Won | 💵 Net Profit |
|---|---|---|---|
| 0.00 (call everyone) | 10,297 | 1,160 | $56,824 |
| **0.30** | **2,713** | **781** | **$72,016** 🏆 |
| 0.50 | 1,359 | 621 | $63,648 |
| 0.70 | 736 | 426 | $45,232 |

📈 **Targeting calls at the 0.30 threshold lifts net profit by ~27% while making 74% fewer calls** — the model isn't just accurate, it's a direct cost-saving lever.

> 💡 The $8/$120 figures are placeholders — swap in real cost-per-call and margin-per-subscription for an exact (not illustrative) target.

---

## 🛠️ Tech Stack

`Python` · `pandas` · `scikit-learn` · `XGBoost` · `imbalanced-learn` · `matplotlib` · `seaborn` · `Jupyter Notebook`

---

## 🚀 How to Run

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost imbalanced-learn
jupyter notebook Advance_Bank_Term_Deposit.ipynb
```

Or just open `Bank_Term_Deposit_Dashboard.html` directly in a browser — no setup required. 🎉

---

## ✅ Key Takeaways

- 📱 Prioritize cellular outreach over telephone
- 🎯 Target students, retirees, and unemployed clients first
- ⏱️ Cap follow-up contacts — value drops off fast after the first attempt
- 🌐 Re-validate the model periodically as macroeconomic indicators shift
- 💰 Deploy at a ~0.30 probability threshold for the best cost/conversion tradeoff

---
# Author
# Mayank

📌 *Part of a Data Science & Analyst portfolio project.*
