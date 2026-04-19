# 🤖 ML Classification Projects

A portfolio of machine learning classification projects built with Python, scikit-learn, and Jupyter Notebooks.
Each project follows a full end-to-end ML workflow — from raw data exploration to model evaluation and visualization.

---

## 📁 Repository Structure

```
ml-classification-projects/
│
├── spam-email-classifier/
│   ├── spam_classification_assignment.ipynb
│   ├── spam_ham_dataset.csv
│   └── spam_classifier_dashboard.png
│
├── titanic-survival-prediction/
│   ├── titanic_classification.ipynb
│   └── Titanic.csv
│
└── README.md
```

---

## 📂 Projects

### 1. 📧 Spam Email Classifier
**Folder:** [`spam-email-classifier/`](./spam-email-classifier/)

A binary text classification model that detects whether an email is **spam or ham (not spam)**.

| Detail | Info |
|---|---|
| **Dataset** | 5,171 labelled emails (ham/spam) |
| **Features** | TF-IDF vectorization (unigrams + bigrams) |
| **Models** | Logistic Regression, Multinomial Naive Bayes |
| **Best Model** | Logistic Regression |
| **Accuracy** | 99.2% |
| **ROC-AUC** | 99.96% |

**Key steps:**
- Text cleaning and TF-IDF feature extraction (10,000 features)
- Trained and compared two classifiers
- Evaluated with confusion matrix, classification report, and ROC curves
- Identified top spam/ham indicator words via model coefficients

---

### 2. 🚢 Titanic Survival Prediction
**Folder:** [`titanic-survival-prediction/`](./titanic-survival-prediction/)

A multi-model classification project predicting whether a Titanic passenger **survived or perished**, based on demographic and ticket features.

| Detail | Info |
|---|---|
| **Dataset** | 891 passengers (Kaggle Titanic dataset) |
| **Features** | Sex, Age, Fare, Class, Embarked, Family size, etc. |
| **Models** | Logistic Regression, Random Forest, Gradient Boosting |
| **Best Model** | Logistic Regression (by ROC-AUC) |
| **Accuracy** | 82.12% |
| **ROC-AUC** | 87.31% |

**Key steps:**
- Exploratory data analysis with survival breakdowns by gender, class, and age
- Feature engineering and encoding of categorical variables
- Cross-validation and comparison of three classifiers
- Feature importance analysis from Random Forest

---

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)
![Scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange?logo=scikit-learn)
![Pandas](https://img.shields.io/badge/Pandas-Data-green?logo=pandas)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Viz-blue)
![Seaborn](https://img.shields.io/badge/Seaborn-Viz-teal)

- **Language:** Python 3.10
- **Libraries:** scikit-learn, pandas, numpy, matplotlib, seaborn
- **Environment:** Jupyter Notebook
- **Version Control:** GitHub Desktop

---

## 🚀 How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/Oluwatobi-abu/ml-classification-projects.git
   ```

2. Navigate into a project folder:
   ```bash
   cd spam-email-classifier
   # or
   cd titanic-survival-prediction
   ```

3. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```

4. Open the `.ipynb` file and run all cells (`Kernel → Restart & Run All`)

> **Note:** Make sure the dataset CSV file is in the **same folder** as the notebook before running.

---

## 👤 Author

**Tobi** — Junior Developer & Data Science Student  
📍 Nigeria | 🎓 Bincom Academy & DSN ML Program  
🔗 [GitHub: Oluwatobi-abu](https://github.com/Oluwatobi-abu)
