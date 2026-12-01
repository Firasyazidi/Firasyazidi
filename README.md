# Hi, I'm Mohamed Firas Yazidi 👋

**Applied AI, ML, MLOps & LLMOps Engineer** · Final-year Engineering Student at **CY Tech (EISTI)** · Fullstack AI & Data Platform Intern @ **Hiboo** *(Paris, France)*

Available for a full-time role (**CDI**) starting **December 2026** (Paris · Luxembourg · Ireland · Netherlands).

[![Portfolio](https://img.shields.io/badge/Portfolio-firasyazidi.github.io-10B981?style=for-the-badge&logo=githubpages&logoColor=white)](https://firasyazidi.github.io/#projects)
[![Live 3D Demo](https://img.shields.io/badge/Live_3D_Demo-AI_Grocery_Lab-0EA5E9?style=for-the-badge&logo=threedotjs&logoColor=white)](https://firasyazidi.github.io/demos/ai-grocery-lab/index.html)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Mohamed_Firas_Yazidi-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mohamed-firas-yazidi-644274287/)
[![CV EN](https://img.shields.io/badge/CV-English_PDF-1E293B?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](https://firasyazidi.github.io/assets/CV_Firas_Yazidi_EN.pdf)
[![CV FR](https://img.shields.io/badge/CV-French_PDF-1E293B?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](https://firasyazidi.github.io/assets/CV_Firas_Yazidi_FR.pdf)
[![Email](https://img.shields.io/badge/Email-firasyazidi03%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:firasyazidi03@gmail.com)

---

## 🚀 Featured Project — [AI Grocery Lab](https://github.com/Firasyazidi/ai-grocery-lab)

[![AI Grocery Lab 3D Supermarket Preview](https://firasyazidi.github.io/assets/og-ai-grocery-lab.png)](https://firasyazidi.github.io/demos/ai-grocery-lab/index.html)

**Question:** *Does suggesting a suitable in-stock replacement during a stockout help more shoppers complete checkout?*

- **System:** Interactive **Three.js 3D supermarket** hosting 12 matched A/B shoppers with isolated per-trip inventory on **FastAPI + SQLite**, local **Ollama (`qwen2.5:1.5b`)**, deterministic shopping tools, and an independent checkout validator (budget, stock, and missing dietary metadata).
- **Prompt Eval (`n = 100`, local `qwen2.5:1.5b`):** Structured schema constraints lifted exact full match from **2/100 → 21/100** (**0/100** budget/quantity errors) while exposing dietary synonym drift that proves why deterministic Python guardrails are essential.
- **Simulated A/B Test (`n = 300` matched pairs, SQL failure tracing):** Lifted simulated valid checkouts from **42.3% → 59.0%** (**+16.7 pp**, 95% CI `[+11.5, +21.8] pp`, holding at **+7.0 pp** under high brand loyalty and **+19.3 pp** under high impatience).
- **Links:** [**Code**](https://github.com/Firasyazidi/ai-grocery-lab) · [**Interactive 3D Replay**](https://firasyazidi.github.io/demos/ai-grocery-lab/index.html) · [**Watch 20s Video**](https://firasyazidi.github.io/demos/ai-grocery-lab/video.html)

---

## 📊 Verified Production Impact

- **Hiboo, Fullstack AI & Data Platform Intern (2026).** Built Fault Code Insights in React, TypeScript and FastAPI to explore **67.6 million fault-code occurrences**. Benchmarked three logistic regression models using TF-IDF, BERT and both combined. Then evaluated **Jev**, Hiboo’s existing classifier, on **185 test codes**. At 95% precision, Jev classified **65.4%** of codes automatically compared with **47%** for the TF-IDF baseline. Alert Score rose from **0.699 to 0.847**. The Databricks pilot routed uncertain cases for human review.
- **Tunisie Telecom, MLOps & AI Engineer Intern (2025).** Compared **logistic regression, random forest and XGBoost** to predict next-month mobile top-ups. Selected XGBoost (85% accuracy, 87% recall, 0.86 F1). Built a language-model assistant to recommend a top-up offer that fit each customer’s usage. It checked the promotions catalog, customer eligibility and discount limits before sending a recommendation. **No invalid offers in 500 test cases.** A separate live A/B test measured a **12% conversion lift** over the previous model.
- **YSSM Tech (Fullstack Software & ML Engineer Intern, 2024 — *Consulting & e-commerce solutions*):** Built a Django + PostgreSQL e-commerce CRM backend with Dockerized real-time XGBoost REST scoring (**90% accuracy, 0.85 F1**), driving a **+10% A/B conversion lift**.

---

## 🎯 Focus Areas
- **Applied AI & LLMOps** — Local LLM serving, structured tool calling, prompt & agent evaluation, validation guardrails
- **Machine Learning & NLP** — Tabular modeling (XGBoost, LightGBM), text classification (TF-IDF, BERT), threshold calibration
- **MLOps & Experimentation** — Databricks, MLflow, Docker, CI/CD, paired A/B testing, statistical sensitivity analysis

---

## 💻 Tech Stack

### Languages & Data
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-025E8C?style=flat&logo=postgresql&logoColor=white)
![Polars](https://img.shields.io/badge/Polars-CD792C?style=flat&logo=polars&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white)

### Machine Learning, NLP & LLMOps
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat&logo=huggingface&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-189FDD?style=flat&logo=xgboost&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-02569B?style=flat&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat&logo=ollama&logoColor=white)

### Fullstack, MLOps & Visualization
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat&logo=django&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat&logo=databricks&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat&logo=mlflow&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat&logo=threedotjs&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat&logo=pytest&logoColor=white)
