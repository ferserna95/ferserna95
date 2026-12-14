# Hi, I'm Fernando Serna ⚡

### Data Engineer (AWS) · Electrical Engineer

📍 Bogotá, Colombia

[![LinkedIn](https://img.shields.io/badge/LinkedIn-ferserna95-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ferserna95/)

**I build cloud data platforms for the energy sector.** Licensed Electrical Engineer (Universidad Tecnológica de Pereira, Colombia): I combine data engineering on AWS with a working knowledge of how power systems and electricity markets actually behave.

- 🏗️ **What I do:** serverless lakehouses on AWS (S3, Glue/PySpark, Apache Iceberg, Athena), real-time pipelines with Kafka and Spark Structured Streaming, data modeling and testing with SQL and dbt, orchestration with Step Functions
- ☁️ **How I ship it:** infrastructure as code with Terraform, CI/CD with GitHub Actions + OIDC, Docker
- 🤖 **Also in my toolkit:** machine learning with scikit-learn and time series forecasting (ARIMA/SARIMA)
- 🔌 **My edge:** power systems background: load flow, fault and stability studies, power quality, DIgSILENT PowerFactory, MATLAB/Simulink

---

## 🧰 Tech stack

**Cloud & IaC**
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat&logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)

**Data Engineering**
![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=flat&logo=apachekafka&logoColor=white)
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

## ⚡ Featured projects

### [Grid Telemetry Streaming: real-time events on Colombia's power grid](https://github.com/ferserna95/grid-telemetry-streaming)

Streaming pipeline that detects grid events as they happen: a physics-based simulator of 10 substations (demand and inertia from XM data, limits from CREG regulation) publishes one reading per second to **Kafka**, and **Spark Structured Streaming** turns it into alerts and **Apache Iceberg** tables.

- **Detection measured against labels:** 221/221 injected events caught with **no false alarm** over 24 simulated hours; 77% on a scenario built to break the rules, still with no false alarm.
- **Delivery guarantees tested against a real broker:** idempotent producer, data contracts, dead-letter topic, and a consumer killed mid-batch that still ends with exactly the published readings.
- **On AWS with Terraform:** the pipeline writes Iceberg tables to **S3 + Glue**, **Athena** checks every count, and everything is destroyed in the same run (GitHub Actions + OIDC, manual approval).
- **Runs every week in public:** a GitHub Actions workflow runs the whole pipeline and fails if one event is missed or one alert is false. Live view in **Grafana** (Postgres serving layer) when run locally.

📊 [Live dashboard](https://ferserna95.github.io/grid-telemetry-streaming/)

### [XM Lakehouse: Colombian electricity market on AWS](https://github.com/ferserna95/xm-lakehouse)

Serverless lakehouse with public data from XM, the operator of the Colombian wholesale electricity market. It ran **daily in AWS** with history since January 2024 (paused since December 2026 to stay within the AWS free plan).

- **Medallion architecture** (Bronze → Silver → Gold) on S3 with **AWS Glue (PySpark)** and **Apache Iceberg**, queried with **Athena (SQL)**.
- **Orchestration** with Step Functions and EventBridge, with email alerts on failure.
- **Infrastructure as code** in **Terraform**, deployed from **GitHub Actions** with OIDC (no stored keys).
- **Gold layer also in dbt:** 10 models and 19 data tests, including a test that checks dbt and Glue produce the same numbers.
- **Validated against official XM figures** (622.0 vs. 622.31 COP/kWh for March 2024).
- **Findings:** in 2025, 47% more hydro inflows came with a 64% lower spot price; hydro share of generation tracks price best (r = −0.81); solar grew from 3.3% to 8.2% of generation.

📊 [Live dashboard](https://ferserna95.github.io/xm-lakehouse/) · 🔗 [dbt docs & lineage](https://ferserna95.github.io/xm-lakehouse/dbt/)

---

## 🗂️ More projects

| Focus | Project | What it does | Stack |
|---|---|---|---|
| 📈 Analytics | [Ridgeline Infrastructure Analytics](https://github.com/ferserna95/ridgeline-infrastructure-analytics) | Cost and schedule analytics for 38 construction projects (synthetic case study): 6-table data model, earned-value KPIs, early alerts | Python, pandas, Jupyter |
| 🔌 Power systems | [Power System Stability](https://github.com/ferserna95/power-system-stability) | Transient stability library validated on the WSCC 9-bus grid (critical clearing time for 12 contingencies), plus Colombia's real grid inertia hour by hour from 25,560 hours of XM data: as solar doubled at midday, inertia fell 10.5% and the weakest hour moved from 03:00 to 09:00 | Python, NumPy, SciPy, pandas, pytest |

---

## 🎯 What I'm looking for

**Data Engineering** roles on AWS, ideally in **energy, utilities or electricity markets**, where knowing how the grid works makes the data better.

📫 Let's talk: [LinkedIn](https://www.linkedin.com/in/ferserna95/)
