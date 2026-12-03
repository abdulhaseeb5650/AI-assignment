# AI-101 Machine Learning Assignment

**Student:** Syed Abdul Haseeb  
**SAP ID:** 70175650  
**Section:** A  
**Institution:** The University of Lahore

## Project Overview

This repository contains my AI-101 Machine Learning assignment. It covers three practical tasks involving different data modalities: structured medical data, customer-review text with structured features, and natural-language text summarization.

The work focuses on preparing datasets, implementing suitable machine-learning or deep-learning models, comparing their performance, and interpreting evaluation results.

## Assignment Tasks

### A1 — Breast Cancer Classification

**Data modality:** Structured / tabular data

The objective was to classify breast-cancer cases as **benign** or **malignant** using the Breast Cancer Wisconsin dataset.

Work completed:
- Explored and prepared the dataset for binary classification.
- Trained and compared Logistic Regression, Support Vector Machine (SVM), and Random Forest models.
- Evaluated models using accuracy, precision, recall, F1-score, and ROC-AUC.
- Performed hyperparameter tuning and examined the effect of the classification threshold.
- Conducted feature-correlation analysis to study the impact of reducing correlated features.

### B3 — Clothing Review Rating Prediction

**Data modality:** Text + structured data

The objective was to predict customer star ratings from clothing-product reviews by using review text and structured information.

Work completed:
- Prepared review text and structured input features.
- Trained and compared Logistic Regression, Linear SVM, and Random Forest models.
- Evaluated text-only, structured-only, and combined-feature approaches.
- Investigated class imbalance and the effect of class weighting.
- Extended the evaluation to a three-class rating prediction setup.

### C2 — Abstractive Text Summarization

**Data modality:** Natural Language Processing (NLP)

The objective was to generate concise summaries of news articles while retaining their main information.

Work completed:
- Prepared article and summary text for model input.
- Established a Lead-1 baseline for comparison.
- Implemented a GRU-based sequence-to-sequence model with attention.
- Evaluated a pretrained T5-small summarization model.
- Compared generated summaries using ROUGE evaluation scores.
- Manually reviewed generated summaries for possible hallucinations.

## Tools and Technologies

- Python and Jupyter Notebook
- Pandas and NumPy
- Scikit-learn
- TensorFlow / Keras
- Hugging Face Transformers
- Matplotlib and Seaborn
- ROUGE metrics

## Repository Contents

The repository is organized by assignment task:

- `A1/` — breast-cancer classification notebook, report, and supporting results.
- `B3/` — clothing-review rating prediction notebook, report, and supporting results.
- `C2/` — text-summarization materials and supporting results.

Each task's folder contains the relevant files available for that task. Refer to the notebooks for implementation details and the PDF reports for a concise account of the methodology and findings.

## Overall Learning Outcomes

This assignment provided practical experience in:
- Data cleaning and preprocessing.
- Feature engineering and representation.
- Training and comparing machine-learning and deep-learning models.
- Hyperparameter tuning and handling class imbalance.
- Evaluating classification and text-generation systems.
- Interpreting quantitative metrics and reviewing model outputs.

---

**Submitted by:** Syed Abdul Haseeb  
**SAP ID:** 70175650 | **Section:** A  
**The University of Lahore**
