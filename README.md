# Pramod Ganar

Data Scientist FDE · ML · GenAI / RAG, coming from Business Intelligence

I started out in BI, building Power BI dashboards, SQL pipelines and DAX models for business teams. These days I build machine learning models. BI taught me a few habits I've kept: start from the business question, don't trust a metric until you know how it was computed, and get the result in front of the people who'll use it. That last one is why every project below has a live demo.

[LinkedIn](https://www.linkedin.com/in/pramodganar) · pramod.ganar.ai@gmail.com

---

## Projects

### [Financial Fraud Detection](https://github.com/pramodganar/financial-fraud-detection) · [Live demo](https://financial-fraud-detection-xqmssgyqc8vs3wpviqwkqx.streamlit.app/)
An XGBoost classifier on 6.36M PaySim mobile-money transactions, where fraud is a tiny fraction of the data. On the held-out set it reaches PR-AUC 0.963 and precision 0.998, with 8 false alarms in 1.36M transactions.

I used PR-AUC rather than accuracy because the classes are so imbalanced that a model predicting "never fraud" already scores almost 100% accuracy.

Stack: Python, pandas, scikit-learn, XGBoost, Flask, Streamlit

### [Permission-Aware Enterprise Knowledge System](https://github.com/pramodganar/permission-aware-enterprise-knowledge-system) · [Live demo](https://permission-aware-enterprise-knowledge-system-ij67laxbihrkmrqfw.streamlit.app/)
Question answering over internal company documents, where each person only gets answers built from documents they're allowed to read. Permissions are checked in code, from the database, before retrieval, so the LLM never sees anything the user can't read and has nothing to leak.

Across 4,437 permission-filtered retrievals and 18 forbidden-access and prompt-injection probes, it leaked nothing, and it wrongly refused only 1 of 34 answerable questions. The right chunk was in the top 5 for 33 of 34 questions. Retrieval takes 7.4 ms at p95, and the permission filter adds 2.6 ms of that.

Once it worked, I tried to break it with non-interference tests and fuzzing. That turned up four real flaws, including a privilege escalation and a timing side channel, and I fixed all four.

Stack: FastAPI, FAISS, sentence-transformers, SQLAlchemy, Ollama / Groq, Docker, Streamlit, pytest

### [Pharma-GPT: RAG over the WHO/PPRI glossary](https://github.com/pramodganar/Pharma-GPT-RAG) · [Live demo](https://pharma-gpt-rag-dpstrt54vjs64peusbfvzm.streamlit.app/)
A chatbot over the WHO/PPRI pharmaceutical pricing glossary. Every answer cites the term and page it came from, and if the glossary doesn't cover a question, it says so instead of making something up.

Retrieval gets hit@3 0.87 across the eval set. On paraphrased questions, the harder case, it's 0.70, and I report that separately in the repo. Adding BM25 to the dense retriever raised hit@1 from 0.70 to 0.77. Retrieval takes 47 ms.

Stack: LangChain, ChromaDB, sentence-transformers, rank-bm25, Gemini / Ollama, Streamlit, pytest

### [PMSM Motor Temperature Prediction](https://github.com/pramodganar/pmsm-temperature-prediction) · [Live demo](https://pmsm-temperature-prediction-dmtwdmtp9stfq6kyg84vh8.streamlit.app/)
Predicts the permanent-magnet temperature of a PMSM electric motor from voltage, current, speed and coolant readings, since that temperature can't be measured reliably in a deployed motor. On motor runs the model never saw, RMSE is 10.8 °C against a 19.6 °C baseline.

I cross-validated by run. A random split would put neighbouring time steps from the same run on both sides and make the model look better than it is. The model is served through a Flask API, a CLI and the Streamlit app.

Stack: scikit-learn (gradient boosting), pandas, Flask, Streamlit, pytest

### [Amazon Book Reviews: Reviewer Segmentation](https://github.com/pramodganar/amazon_book_reviews) · [Live demo](https://amazonbookreviews-iskdx2dws2x2txevtrle7e.streamlit.app/)
Clusters ~300k Amazon book reviews into six reviewer segments, such as how-to reviewers, enthusiastic reactors, plot-summarizers and argumentative deep-divers. The data has no ratings or labels to go on.

The features combine TF-IDF + SVD topics with writing-style, reviewer-activity and time signals. DBSCAN fell apart in high dimensions, so I went with MiniBatchKMeans at k=6, picked from an elbow/silhouette sweep. The split is time-ordered (train/eval/live) with drift checks, and training and prediction share one pipeline, tested in CI.

Stack: scikit-learn, pandas, NumPy, Plotly, Streamlit, GitHub Actions

---

## Skills

| Area | Tools |
|---|---|
| Machine learning | scikit-learn, XGBoost, gradient boosting, imbalanced classification, clustering (KMeans, DBSCAN), cross-validation design |
| GenAI / NLP | RAG, LangChain, FAISS, ChromaDB, sentence-transformers, BM25 hybrid search, TF-IDF, retrieval evaluation, prompt-injection testing |
| Data & analysis | Python, pandas, NumPy, SQL (SQL Server, MySQL, PostgreSQL, SQLite), Excel, Plotly |
| Deployment | FastAPI, Flask, Streamlit, Docker, GitHub Actions, Git, pytest |
| BI | Power BI, DAX, data modelling, ETL, dashboard design |
