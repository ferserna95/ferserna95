# Hi, I'm Fernando Serna

### Data Engineer (AWS · Databricks) · Electrical Engineer

📍 Bogotá, Colombia

[![LinkedIn](https://img.shields.io/badge/LinkedIn-ferserna95-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ferserna95/)
[![DEV](https://img.shields.io/badge/DEV-ferserna95-0A0A0A?style=flat&logo=devdotto&logoColor=white)](https://dev.to/ferserna95)
[![Zenodo](https://img.shields.io/badge/Preprint-10.5281%2Fzenodo.25108714-1682D4?style=flat&logo=zenodo&logoColor=white)](https://doi.org/10.5281/zenodo.25108714)

**I build data platforms for the energy sector, batch, streaming and ML, on AWS and Databricks.** Licensed Electrical Engineer (Universidad Tecnológica de Pereira, Colombia): I check the data against the physics and the regulation, not just against the schema.

- 🏗️ **Lakehouses in production** on AWS and Databricks, with real public data from Colombia and Brazil, running every day
- ✅ **Tested and reproducible:** dbt and pytest tests, data contracts, Terraform, CI/CD with GitHub Actions and OIDC
- 🔌 **Power systems background:** stability studies, grid inertia and electricity markets, with a published preprint

---

## ⚡ Projects at a glance

| Project | What it answers | Stack | Live |
|---|---|---|---|
| [Colombia Hydro Risk](https://github.com/ferserna95/colombia-hydro-risk) | How close is Colombia to running short of water for electricity? | AWS Lambda, Databricks, dbt, MLflow | [Dashboard](https://ferserna95.github.io/colombia-hydro-risk/) |
| [Brazil Curtailment Lakehouse](https://github.com/ferserna95/brazil-curtailment-lakehouse) | How much wind and solar energy does Brazil leave unused, where and why? | AWS Glue, Iceberg, dbt on Athena, Step Functions | [Dashboard](https://ferserna95.github.io/brazil-curtailment-lakehouse/) |
| [Grid Telemetry Streaming](https://github.com/ferserna95/grid-telemetry-streaming) | Can grid events be caught as they happen, with no false alarms? | Kafka, Spark Structured Streaming, Iceberg | [Dashboard](https://ferserna95.github.io/grid-telemetry-streaming/) |
| [XM Lakehouse](https://github.com/ferserna95/xm-lakehouse) | What drives Colombia's wholesale electricity price? | AWS Glue, Iceberg, Athena, dbt | [Dashboard](https://ferserna95.github.io/xm-lakehouse/) |
| [Power System Stability](https://github.com/ferserna95/power-system-stability) | How much inertia has Colombia's grid lost to solar? | Python, NumPy, SciPy | [Preprint](https://doi.org/10.5281/zenodo.25108714) |

---

## Featured projects

### [Colombia Hydro Risk](https://github.com/ferserna95/colombia-hydro-risk): daily hydrological risk of Colombia's power system

About two thirds of Colombia's electricity is hydro. This lakehouse measures the risk of a shortage every day from public data (XM, SIMEM, NOAA): about **3.6 million records since 2000**.

- **AWS + Databricks:** a **Lambda** archives raw data in **S3**; **Lakeflow** (Auto Loader, AUTO CDC, expectations) builds Bronze and Silver in **Unity Catalog**, and **dbt** builds Gold with 46 tests, deployed with **Asset Bundles**.
- **ML in production:** storage forecast 1–8 weeks ahead that beats both baselines at every horizon, tracked in **MLflow**, promoted only when it wins, monitored for drift and explained with **SHAP**.
- **Finding:** on 18 April 2024 national storage fell to **28.6%**, the lowest since at least 2000; in December 2026 the Oceanic Niño Index reached **+2.73**, the highest since 1950.

### [Brazil Curtailment Lakehouse](https://github.com/ferserna95/brazil-curtailment-lakehouse): wind and solar curtailment in Brazil

Turns the open data of Brazil's grid operator (ONS) into a tested, versioned model that runs every day on AWS within **USD 4 a month**.

- **Pipeline:** Lambda → **Glue (PySpark)** → **Iceberg** (123.7 million rows, with quarantine and load audit) → **dbt on Athena** star schema, orchestrated by **Step Functions**, all in **Terraform** with its own tests.
- **History that moves:** every source file is kept by version, so when ONS rewrote all its files on 23 December 2026 (2025 total from 37.2 to 28.5 TWh) the change could be measured by plant and month.
- **Finding:** Brazil cut **32.4 TWh** of wind and solar energy in 2026, **18.8%** of what those plants could have produced; energy surplus explains 72% of it.

### [Grid Telemetry Streaming](https://github.com/ferserna95/grid-telemetry-streaming): real-time events on Colombia's power grid

A physics-based simulator of 10 substations (demand and inertia from XM, limits from CREG regulation) publishes one reading per second to **Kafka**; **Spark Structured Streaming** turns it into alerts and **Iceberg** tables.

- **Detection measured against labels:** 221/221 injected events caught with **no false alarm** over 24 simulated hours.
- **Delivery guarantees** tested against a real broker: idempotent producer, data contracts, dead-letter topic, and a consumer killed mid-batch that loses nothing.
- **Runs every week in public** on GitHub Actions, and on AWS with Terraform (S3, Glue, Athena), destroyed in the same run.

### [XM Lakehouse](https://github.com/ferserna95/xm-lakehouse): Colombian electricity market on AWS

Serverless lakehouse on XM's public data, with history since January 2024 (daily run paused in December 2026 to stay within the AWS free plan).

- **Medallion architecture** on S3 with **Glue (PySpark)**, **Iceberg** and **Athena**, orchestrated with Step Functions, all in Terraform.
- **Validated:** dbt and Glue produce the same numbers, and both match XM's official figures (622.0 vs. 622.31 COP/kWh for March 2024).
- **Finding:** in 2025, 47% more hydro inflows came with a 64% lower spot price; hydro share tracks price best (r = −0.81).

### [Power System Stability](https://github.com/ferserna95/power-system-stability): Colombia's grid inertia and transient stability

Transient stability library built from first principles and validated against the WSCC 9-bus benchmark, applied to 25,560 hours of XM data.

- **Finding:** as solar generation doubled at midday, Colombia's synchronous inertia fell **10.5%**, and the weakest hour moved from 03:00 to 09:00.
- **Published:** preprint *Losing Spin* ([10.5281/zenodo.25108714](https://doi.org/10.5281/zenodo.25108714)) and a [DEV post](https://dev.to/ferserna95/colombias-grid-lost-10-of-its-midday-inertia-as-solar-doubled-i-measured-it-with-python-1bd1) for a general audience.
- **Tested** against the benchmark's published values and against exact theory (CCT ∝ √H).

---

## 🤝 Open source

- **[pandapower](https://github.com/e2nIEE/pandapower)**, the reference Python library for power system analysis: [PR #3415](https://github.com/e2nIEE/pandapower/pull/3415) documents the protection utility functions and renders the overcurrent relay in the docs.
- **[Electricity Maps](https://github.com/electricitymaps/electricitymaps-contrib)**: [issue #9045](https://github.com/electricitymaps/electricitymaps-contrib/issues/9045) proposes splitting Brazil's thermal generation by fuel using ONS per-plant data.

---

## 🧰 Tech stack

**Cloud & IaC**
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat&logo=databricks&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat&logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)

**Data Engineering**
![Apache Spark](https://img.shields.io/badge/PySpark-E25A1C?style=flat&logo=apachespark&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=flat&logo=apachekafka&logoColor=white)
![Apache Iceberg](https://img.shields.io/badge/Apache_Iceberg-4E8EE9?style=flat&logo=apache&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat&logo=dbt&logoColor=white)
![Athena](https://img.shields.io/badge/Amazon_Athena-8C4FFF?style=flat&logo=amazonwebservices&logoColor=white)
![Apache Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat&logo=apacheairflow&logoColor=white)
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

## 🎯 What I'm looking for

**Data Engineering** roles on AWS or Databricks, ideally in **energy, utilities or electricity markets**, where knowing how the grid works makes the data better.

📫 Let's talk: [LinkedIn](https://www.linkedin.com/in/ferserna95/)
