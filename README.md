# AI-101 Machine Learning Assignment

**Student:** Syed Abdul Haseeb  
**SAP ID:** 70175650  
**Institution:** The University of Lahore  
**Repository:** https://github.com/abdulhaseeb5650/AI-assignment

This repository is intended to contain the three separate task submissions for the AI-101 machine-learning assignment.

## Project structure

```text
AI-assignment/
├── README.md
├── requirements.txt
├── .gitignore
├── A1/
│   ├── notebook/
│   ├── report/
│   └── results/
├── B3/
│   ├── notebook/
│   ├── report/
│   ├── results/
│   └── figures/
└── C2/
    ├── notebook/
    ├── report/
    ├── results/
    └── figures/
```

## Tasks

- **A1:** Breast-cancer diagnosis / binary classification.
- **B3:** E-commerce clothing-review star-rating prediction.
- **C2:** Abstractive summarisation of BBC news articles using the XSum dataset.

Each task has its own notebook, report, and supporting outputs. The reports are separate PDFs.

## Reproducibility

- Run each notebook from top to bottom in its own environment.
- Use the random seeds and data-splitting procedure documented in the corresponding notebook.
- Install dependencies from `requirements.txt`.
- Do not commit private credentials, API tokens, local caches, or large downloaded datasets.
- Large model checkpoints should be distributed separately (for example, through an approved cloud-storage link) rather than committed to ordinary Git history.

## Submission note

Only files that have actually been generated and checked should be added to the task folders. Keep notebook outputs and reported metrics consistent with the final executed notebooks.
