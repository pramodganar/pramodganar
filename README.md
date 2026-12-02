# Pramod Ganar

**Data Scientist (entry-level) · ML · GenAI / RAG**, coming from Business Intelligence

I spent my first years in BI building Power BI dashboards, SQL pipelines and DAX models for business teams. Now I build machine learning models. The BI years taught me to start from the business question, to distrust a metric until I know how it was computed, and to put results in front of people who will actually use them. Every project below ships with a live demo for the same reason.

**Open to entry-level Data Scientist / ML roles in India.**

[LinkedIn](https://www.linkedin.com/in/pramodganar) · pramodrganar@gmail.com

---

## Featured projects

### [Financial Fraud Detection](https://github.com/pramodganar/financial-fraud-detection) · [Live demo](https://financial-fraud-detection-xqmssgyqc8vs3wpviqwkqx.streamlit.app/)
XGBoost classifier trained on 6.36M PaySim mobile-money transactions, where fraud is a tiny fraction of the data.
- **PR-AUC 0.963, precision 0.998.** Only **8 false alarms in 1.36M** held-out transactions.
- I picked PR-AUC over accuracy because the classes are so imbalanced that predicting "never fraud" already scores almost 100% accuracy.
- Stack: Python, pandas, scikit-learn, XGBoost, Flask, Streamlit

### [Pharma-GPT: RAG over the WHO/PPRI glossary](https://github.com/pramodganar/Pharma-GPT-RAG) · [Live demo](https://pharma-gpt-rag-dpstrt54vjs64peusbfvzm.streamlit.app/)
Question-answering chatbot over the WHO/PPRI pharmaceutical pricing glossary. Every answer cites the term and page it came from, and the bot declines questions the glossary doesn't cover rather than making something up.
- **hit@3 0.87** across the evaluation set (0.70 on paraphrased questions, the harder case, reported separately in the repo). Hybrid BM25 + dense retrieval raises **hit@1 from 0.70 to 0.77**.
- **47 ms** retrieval latency.
- Stack: LangChain, ChromaDB, sentence-transformers, rank-bm25, Gemini / Ollama, Streamlit, pytest

### [PMSM Motor Temperature Prediction](https://github.com/pramodganar/pmsm-temperature-prediction) · [Live demo](https://pmsm-temperature-prediction-dmtwdmtp9stfq6kyg84vh8.streamlit.app/)
Predicts the permanent-magnet temperature of a PMSM electric motor from voltage, current, speed and coolant readings. That temperature can't be measured reliably in a deployed motor.
- **RMSE 10.8 °C on motor test runs the model never saw** (baseline 19.6 °C).
- Used grouped cross-validation by run. Random splits would leak neighbouring time steps from the same run into the test set and overstate accuracy.
- Served via a Flask REST API and a CLI as well as the Streamlit app.
- Stack: scikit-learn (gradient boosting), pandas, Flask, Streamlit, pytest

---

## Skills

| Area | Tools |
|---|---|
| Machine learning | scikit-learn, XGBoost, gradient boosting, imbalanced classification, cross-validation design |
| GenAI / NLP | RAG, LangChain, ChromaDB, sentence-transformers, BM25 hybrid search, retrieval evaluation |
| Data & analysis | Python, pandas, NumPy, SQL (SQL Server, MySQL, PostgreSQL), Excel |
| Deployment | Streamlit, Flask APIs, Git, pytest |
| BI | Power BI, DAX, data modelling, ETL, dashboard design |
