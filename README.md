<p align="center">
  <img src="assets/banner.svg" alt="End-to-End Data Governance Pipeline — Credit Application Audit" width="100%">
</p>

# End-to-End Data Governance Pipeline — Credit Application Audit

A reusable, MongoDB-connected governance pipeline that audits a fictional financial institution's credit application data (496 records) across three dimensions: **data quality**, **algorithmic fairness**, and **GDPR / EU AI Act compliance**. It shows how raw, messy decision data can be turned into evidence for a regulator-ready governance roadmap. Point it at a new collection and the same audit runs again.

<p>
  <img src="https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Jupyter-Notebooks-F37626?logo=jupyter&logoColor=white" alt="Jupyter">
  <img src="https://img.shields.io/badge/MongoDB-pymongo-47A248?logo=mongodb&logoColor=white" alt="MongoDB">
  <img src="https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/SciPy-8CAAE6?logo=scipy&logoColor=white" alt="SciPy">
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/Fairlearn-2C6EBE" alt="Fairlearn">
  <img src="https://img.shields.io/badge/Matplotlib-11557C" alt="Matplotlib">
  <img src="https://img.shields.io/badge/seaborn-4C72B0" alt="seaborn">
  <img src="https://img.shields.io/badge/cryptography-HMAC--SHA256%20%7C%20Fernet-555555" alt="cryptography">
</p>

## Features

- **Data quality audit (MongoDB):** six audit queries covering consistency, completeness, validity and uniqueness clean 502 raw records into 496 analysis-ready ones. Fixes include mixed income types, 7 date-of-birth formats, M/F encoding, duplicates and impossible values.
- **Algorithmic bias analysis:** Disparate Impact ratios (Four-Fifths Rule), Chi-square, Mann-Whitney U, Spearman correlations, logistic-regression interaction tests and K-Means ZIP clustering. Findings are framed through a five-part bias taxonomy.
- **Proxy discrimination detection:** tests ZIP code, income, credit history, savings, DTI, spending and loan purpose as proxies for protected attributes.
- **Privacy and re-identification risk:** PII inventory, k-anonymity across quasi-identifier combinations, and l-diversity checks that reveal homogeneity attacks.
- **Pseudonymisation demo:** tokenization, salted HMAC-SHA256 and Fernet encryption compared on SSN and email, including cryptographic erasure for GDPR Art. 17.
- **Regulatory mapping:** 9 GDPR violations mapped to articles, plus an EU AI Act High-Risk scorecard (Annex III, 5(b)).
- **Governance roadmap:** 10 prioritised technical and process controls over 180 days.

**Headline results:** gender DI = **0.773**, age DI = **0.769**, females under 30 DI = **0.667** (all below 0.8). **85.8 %** of ZIP + gender + age-band groups are uniquely identifiable. The system meets **0 of 6** EU AI Act high-risk requirements.
→ Full metrics and tables: [docs/audit-findings.md](docs/audit-findings.md)

## Screenshots / Visualization

### Pipeline architecture

```mermaid
flowchart TD
    A([Raw JSON data]) -->|Load into MongoDB| B[(credit_governance DB)]
    B -->|pymongo query pipeline| C[Stage 1: Data Quality Audit]
    C -->|6 audit queries| D[Cleaned & standardised dataset]
    D -->|Export data_cleaned.json| E[Stage 2: Bias Analysis]
    D --> F[Stage 3: Privacy & Compliance]
    E -->|DI ratios, Chi-square, K-Means| G[Fairness report]
    F -->|k-Anonymity, HMAC-SHA256, GDPR mapping| H[Compliance report]
    G --> I([10-control governance roadmap])
    H --> I
```

### Notebook output

The charts below are taken from the executed notebooks. The dataset is fictional.

| Data quality: date-of-birth formats | Bias: approval rates by gender and age |
|:---:|:---:|
| ![Date of birth format distribution](assets/screenshots/01-data-quality-dob-formats.png) | ![Loan approval rates by gender and age](assets/screenshots/02-bias-approval-rates.png) |
| **Privacy: k-anonymity by quasi-identifier** | **Compliance: GDPR violations by article** |
| ![k-anonymity by quasi-identifier combination](assets/screenshots/03-privacy-k-anonymity.png) | ![GDPR violations by article](assets/screenshots/04-gdpr-violations.png) |
| **Bias: gender × age interaction** | **Proxy discrimination: ZIP code clustering** |
| ![Approval rate trends and heatmap by gender and age group](assets/screenshots/05-bias-gender-age-interaction.png) | ![ZIP code approval rates and K-Means clustering](assets/screenshots/06-bias-zip-code-proxy.png) |
| **Privacy: l-diversity and homogeneity attack** | **Compliance: EU AI Act scorecard** |
| ![l-diversity distribution and homogeneous groups](assets/screenshots/07-privacy-l-diversity.png) | ![EU AI Act compliance status and disparate impact ratios](assets/screenshots/08-eu-ai-act-scorecard.png) |

## Getting Started

**Prerequisites:** Python 3.12+, a local MongoDB server on `mongodb://localhost:27017/`, and JupyterLab or VS Code.

```bash
git clone <repository-url>
cd End-to-End-Data-Governance-Pipeline-Credit-Application-Audit

python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install pymongo pandas numpy scipy scikit-learn fairlearn matplotlib seaborn cryptography jupyterlab
```

**Data:** the credit application dataset is not included in this repository (it is git-ignored). Place a credit application JSON file at `data/raw_credit_applications.json`.

**Run** the notebooks in order from the `notebooks/` folder:

1. `01 - data - quality.ipynb` loads the raw JSON into MongoDB (`credit_governance.credit_applications`), runs the audit, and writes `data/data_cleaned.json`.
2. `02 - bias - analysis.ipynb` reads `data_cleaned.json` and runs the fairness analysis.
3. `03 - privacy - demo.ipynb` reads `data_cleaned.json` and runs the privacy and compliance audit.

```bash
jupyter lab notebooks/
```

## Project Structure

```
.
├── assets/
│   ├── banner.svg                     # README banner
│   └── screenshots/                   # Charts exported from the notebooks
├── data/                              # (git-ignored) raw & cleaned JSON datasets
├── docs/
│   └── audit-findings.md              # Detailed metrics and tables for all three stages
├── notebooks/
│   ├── 01 - data - quality.ipynb      # Stage 1: MongoDB data quality pipeline
│   ├── 02 - bias - analysis.ipynb     # Stage 2: algorithmic bias & proxy analysis
│   └── 03 - privacy - demo.ipynb      # Stage 3: privacy, GDPR & EU AI Act audit
├── .gitignore                         # Ignores data, envs, caches, secrets
├── LICENSE                            # Proprietary license, all rights reserved
└── README.md
```

## License

Copyright (c) 2026. All rights reserved. This project is proprietary: you may not use, copy, modify or distribute it without written permission. See [LICENSE](LICENSE).
