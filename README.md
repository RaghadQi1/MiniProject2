<div align="center">

# 🧠 Mental Health Treatment Prediction

### Can workplace and personal factors predict who seeks mental health treatment?

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=flat)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)

</div>

---

## Overview

This project uses the **Mental Health in Tech Survey (2014)** — 1,259 responses from people working in tech — to explore which personal and workplace factors are linked to seeking mental health treatment, and to build a classifier that predicts the `treatment` answer (**Yes / No**).

The core model is **Naive Bayes**, compared against Logistic Regression and Random Forest.

**Guiding question:** *Which personal and workplace factors are associated with seeking mental health treatment?*

## Workflow

```mermaid
flowchart LR
    A[survey.csv<br/>1,259 responses] --> B[Cleaning]
    B --> C[EDA & visualization]
    C --> D[Encoding]
    D --> E[Train / test split 80/20]
    E --> F[Categorical Naive Bayes]
    E --> G[Logistic Regression]
    E --> H[Random Forest]
    F & G & H --> I[Evaluation & comparison]
```

**Data preparation**
- Removed columns with heavy missing data or no predictive value (`comments`, `Timestamp`, `state`).
- Removed impossible ages and kept working-age respondents (18+).
- Standardized dozens of free-text gender answers into consistent categories.
- Filled missing `work_interfere` values using the proportions of the existing categories.
- Encoded all categorical features for modeling.

**Exploration** covered the treatment balance, age distribution and groups, and how family history, anonymity and gender relate to treatment.

## Results

Test set: 246 responses.

| Model | Accuracy | Precision | Recall | F1 |
|---|---:|---:|---:|---:|
| **Categorical Naive Bayes** | 0.711 | 0.725 | 0.696 | 0.710 |
| Logistic Regression | **0.732** | **0.744** | **0.720** | **0.732** |
| Random Forest | 0.687 | 0.694 | 0.688 | 0.691 |

Naive Bayes performs close to Logistic Regression while staying simple and fast to train, and both beat the Random Forest on this small, mostly categorical dataset.

## Why Naive Bayes?

Naive Bayes applies Bayes' theorem to estimate the probability of each class from the input features, assuming the features are independent of each other. **Categorical Naive Bayes** suits this dataset because almost every survey answer is a category (Yes / No / Don't know, company size, and so on).

## Run it

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook MiniProject2-2.ipynb
```

Place `survey.csv` (Mental Health in Tech Survey 2014, available on Kaggle) next to the notebook.

## Limitations

- Answers are self-reported and may not always be accurate.
- Missing `work_interfere` values were filled by proportion, which adds some uncertainty.
- Naive Bayes assumes independent features, which is rarely fully true.
- Results show associations in this survey, not causes.

---

<div align="center">
By <a href="https://github.com/RaghadQi1">Raghad Alqahtani</a>
</div>
