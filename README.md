# Kashish Kalim Shaikh

**AI security and machine learning. Final-year Computer Science Engineering student (Honours in AI/ML), Pune.**

My focus is LLM security and adversarial machine learning. I test AI systems for prompt injection and data leakage, and I build the machine learning behind them. Looking for internships and entry-level roles in AI security.

[Portfolio](https://kashishcrafts.github.io/) | [LinkedIn](https://www.linkedin.com/in/kashishshaikh0001/) | [Email](mailto:ashaikh50304@gmail.com)

**Try it:** [get past my prompt-injection guard](https://kashishcrafts.github.io/#lab). It runs in your browser.

## Security work

| Project | Problem | Result |
| --- | --- | --- |
| [rag-security-eval](https://github.com/kashishcrafts/rag-security-eval) ([demo](https://kashishcrafts.github.io/#lab)) | How many prompt-injection attacks does a rule-based guard stop, and what does it block by mistake? | On 60 unseen attacks, 28 got through (47%), down from 55 (92%). Normal inputs wrongly blocked fell from 11 of 35 to 0. |
| [AI Cyber Threat Intelligence](https://github.com/kashishcrafts/AI-Cyber-Threat-Intelligence-Platform) | Can flow statistics alone separate normal traffic from attacks? | Recorded accuracy is 99.79% on a random split. That is likely inflated, so the repo now has a leakage audit. |
| [NetSentinel](https://github.com/kashishcrafts/NetSentinel) | Give a security analyst one place for alerts, incidents and threat data. | Five roles enforced on the server, an audit log, and 17 backend tests. |

## Machine learning and full-stack work

| Project | Result | Demo |
| --- | --- | --- |
| [Veritas AI Fake News Detector](https://github.com/kashishcrafts/Veritas-AI-Fake-News-Detector) | 99.94% accuracy on 1,583 articles with no copy in training. A TF-IDF baseline gets 99.18%. My leak check found that 21% of the original test rows were copies. | |
| [Fraud Detection Platform](https://github.com/kashishcrafts/Fraud-Detection-Intelligence-Platform) | Precision 93%, recall 88%, F1 90% on the fraud class (recorded run). | [Open](https://fraud-detection-intelligence-platform.streamlit.app/) |
| [Customer Churn Prediction](https://github.com/kashishcrafts/Customer-Churn-Prediction-System) | ROC-AUC 0.843, precision 64.6%, recall 60.4% on 1,407 customers. | [Open](https://customer-churn-prediction-system-app.streamlit.app/) |
| [Enterprise RAG Assistant](https://github.com/kashishcrafts/enterprise-rag-assistant) | Answers from an HR handbook with page references. | [Open](https://enterprise-rag-assistant-system.streamlit.app/) |

Hosted demos sleep when idle. Press the wake-up button and allow about a minute.

## Skills

- **AI security:** prompt injection testing, LLM red teaming, leakage audits, evaluation design
- **Machine learning:** scikit-learn, XGBoost, TensorFlow, Transformers, pandas
- **Retrieval:** RAG, FAISS, sentence-transformers, Gemini
- **Backend and web:** FastAPI, PostgreSQL, SQLite, React, Streamlit
- **Languages and tools:** Python, SQL, JavaScript, Java, C/C++, Git, Docker, GitHub Actions, pytest, Linux

## How I work

I would rather show a smaller number I can defend than a large one I cannot. An earlier version of rag-security-eval reported attacks dropping from 92% to 4%. The simulator could see each attack's label, so I withdrew that result and measured it again on attacks the rules had never seen.
