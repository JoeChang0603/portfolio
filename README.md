# Joe Chang – Data & ML Engineering Portfolio

Hi, I'm Joe — a Data / ML Engineer focusing on
- Data Engineering (Spark, Airflow, ETL, Data Warehouse)
- ML Engineering (MLflow, MLOps, Xgboost, LightGBM, Regression, NLP/LLM)
- Real-time systems (async WebSocket, crypto trading infra)

# 🔥 Project


### 1. Kairos Airflow ETL System – Airflow + MongoDB (Crypto Portfolio Monitoring)
**📝 Description:**
A production-grade scheduling platform built with APScheduler and FastAPI to orchestrate real-time and batch ETL jobs for crypto exchange data. The system centralizes job management, exposes REST & WebSocket interfaces for observability, integrates structured logging, and provides Discord-based alerting for anomaly detection.

**🛠 Tech stack:** 
🔹 Python · FastAPI · APScheduler · WebSocket  
🔹 MongoDB (Motor) · PostgreSQL (Job Store)
🔹 Docker · Discord Alerts · System Metrics (Process + cgroup)

**🚀 What it does:**
- Asynchronous ETL execution behind APScheduler  
- Real-time job events via WebSocket streaming  
- REST API for job inspection, triggering, pausing & reloading  
- Discord alerting with throttling & dedup  
- Motor-based MongoDB snapshot ingestion  
- System metrics endpoint (CPU, memory)  
- Dockerized deployment with Postgres-backed job store

**💬 GitHub Repo:**  
👉 https://github.com/JoeChang0603/kairos-etl-airflow

---

### 2. Kairos Apscheduler ETL System
📝 Description:  
A production-grade asynchronous ETL system built with APScheduler, FastAPI, and MongoDB, designed to support real-time portfolio monitoring and quant data workflows.  
The platform orchestrates multiple ETL jobs (1-second to hourly intervals), exposes full scheduler telemetry via REST + WebSocket APIs, and integrates Discord webhooks for alerting, threshold detection, and system reliability monitoring.  
The system is deployed on AWS, running as a containerized service alongside PostgreSQL and MongoDB, and acts as a lightweight real-time Data Warehouse layer—ingesting exchange snapshots, transforming/aggregating time-series datasets, and exposing structured data to downstream analytics and monitoring services.

🛠 Tech stack:  
🔹 Python · FastAPI · APScheduler · MongoDB (Motor)  
🔹 Docker & Docker Compose · PostgreSQL (job store)  
🔹 WebSocket Streaming · Discord Alerting · Structured Logging  
🔹 AWS · Real-Time ETL · Quant Infra Utilities  

🚀 What it does:  
- Runs asynchronous ETL workflows under APScheduler within a FastAPI application hosted on AWS.  
- Exposes REST endpoints and WebSocket streams for health checks, scheduler/job control, and real-time telemetry.  
- Processes portfolio and exchange data via MongoDB, computing performance, PnL, and risk metrics.  
- Provides observability through structured logging, Discord notifications, and system-metrics endpoints.

**💬 GitHub Repo:**  
👉 https://github.com/JoeChang0603/kairos-etl-apscheduler

---

### 3. ddp_mi_cust_tag (Web Browsing Classification)
**📝 Description:**
ddp_mi_cust_tag is a large-scale data processing and NLP classification pipeline running on Databricks. It processes hundreds of millions to billions of telecom browsing records daily, assigns multi-domain content tags (media, OTT, shopping, travel, events), and powers downstream analytics and marketing systems. The project integrates Spark ETL and NLP model inference, enabling automated ingestion, preprocessing, model prediction, and multi-domain dictionary management. The system supports both traditional NLP models (jieba, XLM-R) and LLM-based classification (Llama3) with batch inference, rate limiting, and MLflow-based model management.
A Kubernetes-ready crawler system built with Selenium, requests, and BeautifulSoup for shopping and travel websites, featuring both real-time REST-triggered crawling and an SFTP-driven batch workflow. Designed for AKS CronJob orchestration, headless Chrome environments, SFTP workflows, and scalable batch scraping operations.

**🛠 Tech stack:** 
🔹 Spark · Delta · Python · Databricks · SQL
🔹 Web Crawler(BeautifulSoup) · Flask-RESTful API · Selenium + Xvfb
🔹 MLOps · MLFlow · NLP(xlmroberta) · LLM(LLAMA3)
🔹 Azure · Docker · AKS

**🚀 What it does:**
- Large-scale Spark ETL for telecom browsing logs (100M+ / day)
- Multi-domain dictionary processing (media / OTT / shopping / travel / entertainment)
- NLP & LLM pipelines (XLM-R baseline + Llama3 enhanced classification)
- MLflow model tracking + registry governance
- Full tagging pipeline: crawler → integration → NLP/LLM prediction → dispatch
- Config-driven orchestration using Databricks Bundles
- Hybrid crawler: Selenium + requests for dynamic/static pages

**💬 GitHub Repo:**  
👉 https://github.com/JoeChang0603/fet_ddp_mi_cust_tag
👉 https://github.com/JoeChang0603/fet-aks-crawler

---

### 4. dcb_new_capped_v3 (DCB Capped Risk & CL Insufficient Model)
**📝 Description:**
dcb_new_capped_v3 is a production-grade Machine Learning pipeline that powers DCB capped-risk prediction and credit-limit-insufficient (CL insuff) scoring on Databricks. The project covers the entire ML lifecycle: feature preparation, model training (Hyperopt + LightGBM/Sklearn), MLflow experiment management, model registry, batch inference, and MRMC aggregation for business consumption. The pipeline is fully integrated into Databricks and operates on large-scale telecom billing/usage datasets.
It provides reproducible training runs, model versioning, monthly inference workflows, and traceable output tables consumed by downstream DCB credit/risk systems.

**🛠 Tech stack:** 
🔹 Spark · Delta · Python · Databricks · SQL
🔹 MLflow · MLOps
🔹 Hyperparameter tuning · LightGBM  · Scikit-learn


**What it does:**
- End-to-end DCB capped-risk & CL insuff model development
- Hyperopt-based model tuning + MLflow tracking
- Model registry with version-controlled deployment
- Monthly batch inference pipelines
- Feature importance, lift charts, validation statistics
- MRMC aggregation for business reporting
- Integration with Databricks global init scripts & feature stores

**GitHub Repo:**  
👉 https://github.com/JoeChang0603/fet_dcb_new_capped_v3

---

### 5. Apple App DCB Prediction
**📝 Description:**
Text-based classifier predicting Apple/Google DCB transactions using TF-IDF + XGBoost, running on Databricks.
Includes training, validation, MLflow model registration, auto-inference scheduling, and periodic backfill across multiple date ranges.

**🛠 Tech stack:** 
🔹 Spark · Delta · Python · Databricks · SQL
🔹 MLflow · MLOps
🔹 XGBoost· TF-IDF


**What it does:**
- End-to-end Databricks ML pipeline (train → validate → infer)
- TF-IDF + XGBoost classifier with MLflow registration
- Auto-backfill logic covering 3rd/13th/23rd cycles
- Predicts for both Google (validation) & Apple (production)
- Writes predictions to Delta Tables for downstream BI/analytics

**GitHub Repo:**  
👉 https://github.com/JoeChang0603/fet_dcb_apple_app_predict

---
## 💬 Reach Me  
<img src="https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png" width="24">https://github.com/JoeChang0603
📧 Email: joe0977149910@gmail.com
🔗 LinkedIn: www.linkedin.com/in/i-yun-chang-821a66288
