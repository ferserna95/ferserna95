# Fernando Serna
## Electrical Engineer · Data Engineering on AWS · Energy Data

"The only way to do great work is to love what you do." – *F. Faggin*

"Talk is cheap. Show me the code." – *L. Torvalds*

---

## Engineering Profile
Licensed Electrical Engineer from Universidad Tecnológica de Pereira (Colombia). I combine power systems engineering with data engineering: I build data pipelines on AWS, model data with SQL and dbt, and analyze the electricity sector.

## ⚡ Featured project

### [XM Lakehouse: Colombian electricity market on AWS](https://github.com/ferserna95/xm-lakehouse)

Serverless lakehouse with public data from XM, the operator of the Colombian wholesale electricity market. It runs **daily in AWS** with history since January 2024.

- **Medallion architecture** (Bronze → Silver → Gold) on S3 with **AWS Glue (PySpark)** and **Apache Iceberg**, queried with **Athena (SQL)**.
- **Orchestration** with Step Functions and EventBridge, with email alerts on failure.
- **Infrastructure as code** in **Terraform**, deployed from **GitHub Actions** with OIDC (no stored keys).
- **Gold layer also in dbt:** 10 models and 19 data tests, including a test that checks dbt and Glue produce the same numbers.
- **Validated against official XM figures** (622.0 vs. 622.31 COP/kWh for March 2024).
- **Findings:** in 2025, 47% more hydro inflows came with a 64% lower spot price; hydro share of generation tracks price best (r = −0.81); solar grew from 3.3% to 8.2% of generation.

📊 [Live dashboard](https://ferserna95.github.io/xm-lakehouse/) · 🔗 [dbt docs and lineage](https://ferserna95.github.io/xm-lakehouse/dbt/)

---

## 🔧 Other projects

| Project | What it does | Stack |
|---|---|---|
| [Power System Stability](https://github.com/ferserna95/power-system-stability) | Synchronous machine and power system simulations: three-phase fault, transient and small-signal stability of a 9-bus network, harmonics. 7 documented studies. | Python, NumPy, SciPy |
| [Ridgeline Infrastructure Analytics](https://github.com/ferserna95/ridgeline-infrastructure-analytics) | Cost and schedule analytics for 38 construction projects (synthetic data case study): 6-table data model, earned value KPIs and early alerts. | Python, pandas |
| [Fraud Detection on AWS](https://github.com/ferserna95/portafolio-fraude-aws-) | Random Forest on highly imbalanced data (0.17% fraud): 82% recall, 88% precision, with an inference handler for AWS Lambda. | scikit-learn, imbalanced-learn, AWS |
| [GovTech Document Engine](https://github.com/ferserna95/govtech-document-engine) | Bulk document generation from data and templates, replacing a manual process. | Python, LaTeX, Docker |
| [Customer Personality Analysis](https://github.com/ferserna95/analysis-of-different-databases-) | Customer segmentation with clustering and an exploratory classification model. | Python, scikit-learn |

---

## 🧰 Skills

- **Data engineering:** AWS (S3, Glue, Athena, Lambda, Step Functions, EventBridge), PySpark, Apache Iceberg, dbt, SQL, Terraform, GitHub Actions
- **Data analysis and ML:** Python (pandas, NumPy, SciPy, scikit-learn), time series forecasting (ARIMA/SARIMA), data validation and testing
- **Electrical engineering:** load flow (DIgSILENT PowerFactory), fault and stability analysis, power factor correction, demand calculations, MATLAB/Simulink
- **Tools:** Git, Docker, pytest, Jupyter

---

*Open to roles in data engineering, energy data analysis and electrical engineering.*
