# Explainable Financial Fraud Detection (ML + RAG)

Hybrid fraud detection pipeline combining unsupervised anomaly detection (**Isolation Forest**) and supervised classification (**Random Forest**) with a Retrieval-Augmented Generation (**FAISS + LLM**) explanation engine for financial compliance auditing.

### Architecture Overview
1. **Anomaly & Fraud Scoring:** Tabular transaction preprocessing, feature engineering, and risk scoring using Scikit-learn (`IsolationForest` & `RandomForestClassifier`).
2. **Explainable Audit Layer:** Vector retrieval over financial compliance guidelines (`FAISS`) paired with an LLM to generate human-readable audit justifications for flagged transactions.

### Tech Stack
* **ML & Data:** Python, Scikit-learn, Pandas, NumPy
* **GenAI & Retrieval:** FAISS, LangChain, OpenAI / Hugging Face LLMs
* **Interface:** Streamlit

---
*Repository structure and evaluation notebooks currently being finalized for release.*
