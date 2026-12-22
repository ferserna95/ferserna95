# Hi, I'm Fernando Serna

### Data Engineer (AWS · Databricks) · Electrical Engineer

📍 Bogotá, Colombia

[![LinkedIn](https://img.shields.io/badge/LinkedIn-ferserna95-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ferserna95/)
[![DEV](https://img.shields.io/badge/DEV-ferserna95-0A0A0A?style=flat&logo=devdotto&logoColor=white)](https://dev.to/ferserna95)
[![Zenodo](https://img.shields.io/badge/Preprint-10.5281%2Fzenodo.25108714-1682D4?style=flat&logo=zenodo&logoColor=white)](https://doi.org/10.5281/zenodo.25108714)

**I build data platforms for the energy sector, batch, streaming and ML, on AWS and Databricks.** Licensed Electrical Engineer (Universidad Tecnológica de Pereira, Colombia): I know how power systems and electricity markets behave, so I can check the data against the physics and the regulation, not just against the schema.

- 🏗️ **Batch:** serverless lakehouses on AWS (S3, Glue/PySpark, Apache Iceberg, Athena), modeled and tested with SQL and dbt, orchestrated with Step Functions
- 🧱 **Lakehouse on Databricks:** Lakeflow (Auto Loader, AUTO CDC, expectations), Unity Catalog, Asset Bundles, dbt Gold layer, AI/BI dashboards and Genie
- 🤖 **ML in production:** forecasts tracked in MLflow and registered in Unity Catalog, promoted only when they beat baselines, monitored for drift and explained with SHAP
- 🔄 **Streaming:** Kafka and Spark Structured Streaming with event-time windows, data contracts, delivery guarantees and detection quality measured against labels
- ☁️ **Shipping:** Terraform, GitHub Actions with OIDC (no stored keys), Docker, automated tests on every change
- 🔌 **Power systems:** load flow, fault and stability studies, grid inertia, power quality, DIgSILENT PowerFactory, MATLAB/Simulink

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
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat&logo=databricks&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat&logo=dbt&logoColor=white)
![Athena](https://img.shields.io/badge/Amazon_Athena-8C4FFF?style=flat&logo=amazonwebservices&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white)

**Python, Analytics & ML**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat&logo=scipy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat&logo=mlflow&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat&logo=pytest&logoColor=white)

**Electrical Engineering**
![DIgSILENT PowerFactory](https://img.shields.io/badge/DIgSILENT_PowerFactory-005A9C?style=flat)
![MATLAB/Simulink](https://img.shields.io/badge/MATLAB%2FSimulink-0076A8?style=flat)

---

## Featured projects

### [Colombia Hydro Risk: daily hydrological risk of Colombia's power system](https://github.com/ferserna95/colombia-hydro-risk)

About two thirds of Colombia's electricity is hydro, so when reservoirs run low during El Niño, prices spike and rationing becomes possible. This lakehouse measures that risk every day from public data (XM, SIMEM, NOAA): about **3.6 million records since 2000**.

- **AWS ingestion** (Terraform, about $0.02/month): EventBridge Scheduler runs a **Lambda** every morning that archives raw data in **S3** and queries it in **Athena**; CloudWatch alarm, least-privilege IAM, OIDC deploys.
- **Databricks lakehouse:** **Lakeflow** (Auto Loader, AUTO CDC, expectations) for Bronze and Silver, **dbt** Gold with 45 tests (including an XM vs. SIMEM reconciliation), **Unity Catalog**, deployed with **Asset Bundles**.
- **Storage forecast 1–8 weeks ahead:** quantile gradient boosting with conformal bands, backtested 2010–2025, beats both baselines at every horizon (4.3 vs. 4.9 and 9.4 points at 56 days). Tracked in **MLflow**, promoted only when it wins, **monitored** live vs. backtest with input drift checks, and **explained with SHAP**.
- **Used by people:** [public dashboard](https://ferserna95.github.io/colombia-hydro-risk/) rebuilt every morning, with an interactive reservoir map; AI/BI dashboard with the daily risk level and a **Genie** space for questions in plain language.
- **Data quality you can see:** every expectation result and each source's freshness kept in Gold, on a dashboard page, with a daily **SQL alert** when a source is late or a check fails.
- **Engineering:** data contracts, 89 pytest tests, CI on every push, continuous deployment from `main`, and 19 [architecture decision records](https://github.com/ferserna95/colombia-hydro-risk/tree/main/docs/adr).

**Finding:** on 18 April 2024 national storage fell to **28.6%**, the lowest since at least 2000; in December 2026 the Oceanic Niño Index reached **+2.73**, the highest since 1950.

📊 [Live dashboard](https://ferserna95.github.io/colombia-hydro-risk/)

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

### [Power System Stability: Colombia's grid inertia and transient stability](https://github.com/ferserna95/power-system-stability)

Transient stability library built from first principles (power flow, Kron reduction, swing equation, critical clearing time) and validated against the WSCC 9-bus benchmark, applied to Colombia's real grid with 25,560 hours of XM data.

- **Finding:** as solar generation doubled at midday, Colombia's synchronous inertia fell 10.5%, and the weakest hour of the day moved from 03:00 to 09:00.
- **Published:** preprint *Losing Spin* with DOI ([10.5281/zenodo.25108714](https://doi.org/10.5281/zenodo.25108714)) and a [DEV post](https://dev.to/ferserna95/colombias-grid-lost-10-of-its-midday-inertia-as-solar-doubled-i-measured-it-with-python-1bd1) for a general audience.
- **Tested** against the published values of the benchmark and against exact theory (CCT ∝ √H).

---

## 🗂️ More projects

| Focus | Project | What it does | Stack |
|---|---|---|---|
| 📈 Analytics | [Ridgeline Infrastructure Analytics](https://github.com/ferserna95/ridgeline-infrastructure-analytics) | Cost and schedule analytics for 38 construction projects (synthetic case study): 6-table data model, earned-value KPIs, early alerts | Python, pandas, Jupyter |

---

## 🎯 What I'm looking for

**Data Engineering** roles on AWS or Databricks, ideally in **energy, utilities or electricity markets**, where knowing how the grid works makes the data better.

📫 Let's talk: [LinkedIn](https://www.linkedin.com/in/ferserna95/)
