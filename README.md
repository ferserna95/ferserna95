# Hi, I'm Fernando Serna ⚡

### Data Engineer (AWS) · Electrical Engineer

**I build cloud data platforms for the energy sector.** Licensed Electrical Engineer (Universidad Tecnológica de Pereira, Colombia): I combine data engineering on AWS with a working knowledge of how power systems and electricity markets actually behave.

- 🏗️ **What I do:** serverless lakehouses on AWS (S3, Glue/PySpark, Apache Iceberg, Athena), data modeling and testing with SQL and dbt, orchestration with Step Functions
- ☁️ **How I ship it:** infrastructure as code with Terraform and AWS CDK, CI/CD with GitHub Actions + OIDC, Docker
- 🤖 **Also in my toolkit:** machine learning with scikit-learn (imbalanced classification, clustering) and time series forecasting (ARIMA/SARIMA)
- 🔌 **My edge:** power systems background: load flow, fault and stability studies, power quality, DIgSILENT PowerFactory, MATLAB/Simulink

---

## 🧰 Tech stack

**Cloud & IaC**
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat&logo=terraform&logoColor=white)
![AWS CDK](https://img.shields.io/badge/AWS_CDK-FF9900?style=flat&logo=amazonwebservices&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)

**Data Engineering**
![Apache Spark](https://img.shields.io/badge/PySpark-E25A1C?style=flat&logo=apachespark&logoColor=white)
![Apache Iceberg](https://img.shields.io/badge/Apache_Iceberg-4E8EE9?style=flat&logo=apache&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat&logo=dbt&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white)
![Athena](https://img.shields.io/badge/Amazon_Athena-8C4FFF?style=flat&logo=amazonwebservices&logoColor=white)

**Python, Analytics & ML**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat&logo=scipy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)

**Electrical Engineering**
![DIgSILENT PowerFactory](https://img.shields.io/badge/DIgSILENT_PowerFactory-005A9C?style=flat)
![MATLAB/Simulink](https://img.shields.io/badge/MATLAB%2FSimulink-0076A8?style=flat)

---

## ⚡ Featured project: [XM Lakehouse](https://github.com/ferserna95/xm-lakehouse)

**Serverless lakehouse on AWS for the Colombian wholesale electricity market (XM).** Runs daily, with history since January 2024.

```
XM API ──▶ S3 Bronze ──▶ Glue/PySpark ──▶ Silver (Iceberg) ──▶ Gold (Glue + dbt) ──▶ Athena ──▶ Dashboard
                    └──────────── Step Functions + EventBridge · Terraform · GitHub Actions (OIDC) ────────────┘
```

- **Medallion architecture** (Bronze → Silver → Gold) with Apache Iceberg tables queried through Athena
- **Infrastructure as code** in Terraform, deployed from GitHub Actions with OIDC (no stored keys); email alerts on failure
- **Gold layer in dbt:** 10 models and 19 data tests, including one that checks dbt and Glue produce the same numbers
- **Validated against official XM figures:** 622.0 vs. 622.31 COP/kWh (March 2024)
- **Findings:** in 2025, 47% more hydro inflows came with a 64% lower spot price; hydro share tracks price best (r = −0.81); solar grew from 3.3% to 8.2% of generation

📊 [Live dashboard](https://ferserna95.github.io/xm-lakehouse/) · 🔗 [dbt docs & lineage](https://ferserna95.github.io/xm-lakehouse/dbt/)

---

## 🗂️ More projects

| Focus | Project | What it does | Stack |
|---|---|---|---|
| 🤖 ML on AWS | [Fraud Detection on AWS](https://github.com/ferserna95/portafolio-fraude-aws-) | Random Forest on highly imbalanced data (0.17% fraud) with SMOTE: 82% recall, 88% precision; serverless inference handler for AWS Lambda | scikit-learn, imbalanced-learn, AWS Lambda |
| ⚙️ Automation | [GovTech Document Engine](https://github.com/ferserna95/govtech-document-engine) | Bulk legal-document generation from data and templates, replacing a manual process | Python, LaTeX, Docker, AWS CDK |
| 📈 Analytics | [Ridgeline Infrastructure Analytics](https://github.com/ferserna95/ridgeline-infrastructure-analytics) | Cost and schedule analytics for 38 construction projects (synthetic case study): 6-table data model, earned-value KPIs, early alerts | Python, pandas, Jupyter |
| 🔌 Power systems | [Power System Stability](https://github.com/ferserna95/power-system-stability) | Three-phase fault, transient and small-signal stability of a 9-bus network, harmonics: 7 documented studies | Python, NumPy, SciPy |
| 🤖 ML | [Customer Personality Analysis](https://github.com/ferserna95/analysis-of-different-databases-) | Customer segmentation with clustering and an exploratory classification model | Python, scikit-learn |

---

## 🎯 What I'm looking for

**Data Engineering** roles on AWS, ideally in **energy, utilities or electricity markets**, where knowing how the grid works makes the data better.

<!-- Add your links here:
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/YOUR-PROFILE)
-->

> *"Talk is cheap. Show me the code."* – Linus Torvalds
