# Kashish Kalim Shaikh

Computer Engineering student in Pune, focused on AI security and applied machine learning. I build projects end to end: data pipelines, models, APIs, and the interface on top. I am looking for work where I can test AI systems, break them carefully, and write down what actually holds.

[![Portfolio](https://img.shields.io/badge/Portfolio-kashishcrafts.github.io-10c790?style=for-the-badge&logo=googlechrome&logoColor=white)](https://kashishcrafts.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kashishshaikh0001/)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/kashhiisshhhh_)

Live portfolio: **[kashishcrafts.github.io](https://kashishcrafts.github.io/)**

## Featured projects

Every result below comes from the repository README, where the setup and limitations are written out. Numbers I could not reproduce yet are marked as recorded runs.

| Project | What it does | One result | Live demo |
| --- | --- | --- | --- |
| [Veritas AI Fake News Detector](https://github.com/kashishcrafts/Veritas-AI-Fake-News-Detector) | DistilBERT fake news classifier with explanations, a TF-IDF baseline, confusion matrices, and a data leak check. | Leak check found 21% of test rows had an exact text copy in training. Saved DistilBERT scored 99.95% on 2,000 sampled rows vs 98.85% for the TF-IDF baseline. | [Live](https://veritas-ai-fake-news-detector.streamlit.app/) |
| [Enterprise RAG Assistant](https://github.com/kashishcrafts/enterprise-rag-assistant) | RAG over an HR policy handbook with FAISS, local embeddings, page-level citations, and Gemini answers. | Retrieval hit the expected source 3 of 3 times on the in-repo eval (answer checks need a Gemini key) | [Live](https://enterprise-rag-assistant-system.streamlit.app/) |
| [Fraud Detection Intelligence Platform](https://github.com/kashishcrafts/Fraud-Detection-Intelligence-Platform) | Random Forest fraud scoring with a FastAPI backend, Streamlit dashboard, PostgreSQL history, and Docker Compose. | 99.95% accuracy and 90% F1 on the Kaggle credit card data (heavily imbalanced, so watch precision and recall) | [Live (demo)](https://fraud-detection-intelligence-platform.streamlit.app/) |
| [Customer Churn Prediction System](https://github.com/kashishcrafts/Customer-Churn-Prediction-System) | Logistic Regression churn model in a Streamlit app with feature importance, batch scoring, and prediction history. | ROC-AUC 84.29%, accuracy 80.67%, F1 62% | [Live](https://customer-churn-prediction-system-app.streamlit.app/) |
| [AI Cyber Threat Intelligence Platform](https://github.com/kashishcrafts/AI-Cyber-Threat-Intelligence-Platform) | Intrusion detection on CICIDS2017 with Random Forest and XGBoost. Research paper PDF and notebook are in the repo. | Random Forest 99.79% vs XGBoost 99.70% accuracy on a 200k-flow sample (internal comparison) | — |
| [rag-security-eval](https://github.com/kashishcrafts/rag-security-eval) | Offline harness that runs 23 prompt injection and jailbreak attacks across six categories against a RAG assistant, then measures four rule-based mitigations. | Compromise rate dropped from 92% to 4% on 25 cases (23 attacks, 2 benign controls), with one documented blind spot | — |
| [NetSentinel](https://github.com/kashishcrafts/NetSentinel) | Security Operations Center platform: FastAPI, React, PostgreSQL, WebSocket alerts, RBAC, audit log, and an Isolation Forest detection API. | 17 backend tests, with five roles enforced server side | — |
| [Object Detection Project](https://github.com/kashishcrafts/Object-Detection-Project) | MobileNetV2 transfer learning with TensorFlow and OpenCV, built on a FiftyOne dataset. | Annotated detection outputs and the project report are in the repo | — |

More work: [MentorAI](https://github.com/kashishcrafts/mentorai) (FastAPI + React career mentor with a keyword retrieval library and optional LLM answers), [Healthcare Diagnosis Assistant](https://github.com/kashishcrafts/AI-powered-Healthcare-Diagnosis-Assistant) (synthetic patient pipeline with a FastAPI backend and React frontend), and [all repositories](https://github.com/kashishcrafts?tab=repositories).

## Focus

- AI security: prompt injection, jailbreak testing, LLM red teaming, adversarial machine learning
- Applied ML: baselines, leak checks, class imbalance, honest reporting
- Shipping: FastAPI, Streamlit, React, Docker, PostgreSQL

## Skills

- Languages: Python, SQL, JavaScript, C/C++, Java
- ML and data: pandas, scikit-learn, TensorFlow, XGBoost, Jupyter, Plotly
- Apps and APIs: FastAPI, Streamlit, React, Tailwind CSS, Docker, PostgreSQL, SQLite
- LLM and retrieval: RAG, FAISS, sentence-transformers, Gemini, prompt injection testing
- Tools: Git, GitHub Actions, pytest, Linux

## Currently learning

- Adversarial machine learning: evasion and poisoning attacks, and how to measure them
- LLM red teaming: attack catalogs, scoring, and defenses that are more than string matching
- Threat detection: from benchmark datasets to messier real traffic

## How I work

I would rather show a smaller number I can defend than a large one I cannot. On Veritas I found that a fifth of the test set was duplicated in training, so the README now reports the leak, a baseline, and the original run side by side. On rag-security-eval one attack still gets through the hardened setup, and that case stays in the results.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kashishcrafts/kashishcrafts/output/github-contribution-grid-butterfly-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/kashishcrafts/kashishcrafts/output/github-contribution-grid-butterfly.svg">
  <img alt="GitHub contribution grid with butterfly animation" src="https://raw.githubusercontent.com/kashishcrafts/kashishcrafts/output/github-contribution-grid-butterfly.svg">
</picture>

## Connect

[Portfolio](https://kashishcrafts.github.io/) | [LinkedIn](https://www.linkedin.com/in/kashishshaikh0001/) | [Instagram](https://www.instagram.com/kashhiisshhhh_)
