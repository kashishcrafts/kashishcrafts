# Kashish Kalim Shaikh

**AI security and machine learning. Final-year Computer Science Engineering student (Honours in AI/ML), Pune.**

My focus is LLM security and adversarial machine learning. I built ragscan, a scanner that attacks AI assistants which answer from documents and shows which defenses hold. Looking for internships and entry-level roles in AI security.

[Portfolio](https://kashishcrafts.github.io/) | [LinkedIn](https://www.linkedin.com/in/kashishshaikh0001/) | [Email](mailto:ashaikh50304@gmail.com)

**Try it:** [open the ragscan console](https://kashishcrafts.github.io/console/) or [get past my prompt-injection guard](https://kashishcrafts.github.io/#lab). Both open in your browser.

## Main project: ragscan

[ragscan](https://github.com/kashishcrafts/rag-security-eval) is a security scanner for AI assistants that answer from documents.

- It runs 26 attacks, plain or in five disguises, behind each defense, on Gemini, Ollama, an OpenAI-compatible API or a finished app over HTTP.
- An attack counts only when the reply itself proves it, for example by containing a planted secret. No second model judges the result.
- It comes with a command line, a local web console, 95% confidence intervals and a pass or fail check for CI.
- Its rule filter was tested on 60 unseen attacks: 28 got through (47%), down from 55 (92%). Normal inputs wrongly blocked fell from 11 of 35 to 0.

I have not published a scan of a real AI model yet. The [console](https://kashishcrafts.github.io/console/) shows a scan of the practice bot, which is plain code and not an AI model, so its scores say nothing about real models.

## More security work

| Project | Problem | Result |
| --- | --- | --- |
| [Veritas](https://github.com/kashishcrafts/Veritas-AI-Fake-News-Detector) ([demo](https://veritas-ai-fake-news-detector.streamlit.app/)) | My fake-news classifier scored 99.95%. What had it learned? | Only to look for the word "Reuters". I retrained it without that clue, and on articles from other sources it is right 51.3% of the time, no better than guessing. |
| [AI Cyber Threat Intelligence](https://github.com/kashishcrafts/AI-Cyber-Threat-Intelligence-Platform) | Can flow statistics alone separate normal traffic from attacks? | Recorded accuracy is 99.79% on a random split. That is likely inflated, so the repo now has a leakage audit. |
| [NetSentinel](https://github.com/kashishcrafts/NetSentinel) | Give a security analyst one place for alerts, incidents and threat data. | Five roles enforced on the server, an audit log, and 17 backend tests. |

## Smaller builds

| Project | Result | Demo |
| --- | --- | --- |
| [Fraud Detection Platform](https://github.com/kashishcrafts/Fraud-Detection-Intelligence-Platform) | Precision 93%, recall 88%, F1 90% on the fraud class (recorded run). | [Open](https://fraud-detection-intelligence-platform.streamlit.app/) |
| [Customer Churn Prediction](https://github.com/kashishcrafts/Customer-Churn-Prediction-System) | ROC-AUC 0.843, precision 64.6%, recall 60.4% on 1,407 customers. | [Open](https://customer-churn-prediction-system-app.streamlit.app/) |
| [Enterprise RAG Assistant](https://github.com/kashishcrafts/enterprise-rag-assistant) | Answers from an HR handbook with page references. | [Open](https://enterprise-rag-assistant-system.streamlit.app/) |
| [MentorAI](https://github.com/kashishcrafts/mentorai) | Career guidance from a small advice library, with 8 backend tests. The quality of the advice has not been evaluated. | |
| [Healthcare Diagnosis Assistant](https://github.com/kashishcrafts/AI-powered-Healthcare-Diagnosis-Assistant) | Synthetic patients behind a secured API. Diagnosis is rule-based, and it is not a medical tool. | |

Hosted demos sleep when idle. Press the wake-up button and allow about a minute.

## Experience

**AISE360**, Full-Stack Web Development Intern, E-Commerce team (10 January to 10 February 2026). Developed responsive UI components using React, managed backend services and database integration, and collaborated on API architecture and Git version control.

## Skills

- **AI security:** prompt injection testing, LLM red teaming, leakage audits, evaluation design
- **Machine learning:** scikit-learn, XGBoost, TensorFlow, Transformers, pandas
- **Retrieval:** RAG, FAISS, sentence-transformers, Gemini
- **Backend and web:** FastAPI, PostgreSQL, SQLite, React, Streamlit
- **Languages and tools:** Python, SQL, JavaScript, Java, C/C++, Git, Docker, GitHub Actions, pytest, Linux

## How I work

I would rather show a smaller number I can defend than a large one I cannot. An earlier version of ragscan reported attacks dropping from 92% to 4%. The simulator could see each attack's label, so I withdrew that result and measured it again on attacks the rules had never seen.
