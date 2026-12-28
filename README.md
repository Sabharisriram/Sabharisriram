<a href="https://sabhari-sriram.vercel.app/">
  <img src="assets/banner.svg" width="100%" alt="Sabhari Sriram, AI Engineer at Neural Defend. AI systems that survive contact with production."/>
</a>

<p align="center">
  <a href="https://sabhari-sriram.vercel.app/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-live%20demos%20and%20case%20studies-ff7a59?style=for-the-badge"/></a>
  <a href="https://sabhari-sriram.vercel.app/resume.pdf"><img alt="Resume" src="https://img.shields.io/badge/Resume-PDF-13203a?style=for-the-badge"/></a>
  <a href="https://www.linkedin.com/in/sabhari-sriram"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-13203a?style=for-the-badge"/></a>
  <a href="https://leetcode.com/u/sabhari_sriram/"><img alt="LeetCode" src="https://img.shields.io/badge/LeetCode-13203a?style=for-the-badge&logo=leetcode&logoColor=7dd6ff"/></a>
  <a href="mailto:sabharisriram@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-13203a?style=for-the-badge&logo=gmail&logoColor=7dd6ff"/></a>
</p>

## About

I'm an AI engineer at [Neural Defend](https://neuraldefend.com) in Bengaluru, where I build the datasets and evaluation pipelines used to test deepfake-detection models.

I like the part of machine learning that starts after the model works once: the async boundary around it, the fallback when it fails, the audit trail for every automated decision, and the test suite that runs without the network.

| | |
|---|---|
| **Now** | AI Engineer Trainee, Neural Defend |
| **Before** | Machine Learning Intern, DataReveal (2025) |
| **Education** | B.Tech, Artificial Intelligence and Data Science, Karpagam College of Engineering (2026) |
| **Exploring** | Agentic AI systems and multi-modal LLMs |

## Featured work

<p>
  <a href="https://github.com/Sabharisriram/shadow-llm-platform"><img src="assets/card-shadow-llm.svg" width="49%" alt="Shadow LLM Platform: test a new model on real traffic before a single user sees its output. 68 tests in 1.3 seconds, 96% strategy coverage, 7 services."/></a>
  <a href="https://github.com/Sabharisriram/payanam"><img src="assets/card-payanam.svg" width="49%" alt="Payanam: a road-trip planner that re-plans for where you'll be, not where you were. 3 planning modes, 3-model fallback chain, 0 paid map APIs."/></a>
</p>
<p>
  <a href="https://github.com/Sabharisriram/AI_Study_Assistant"><img src="assets/card-rag-assistant.svg" width="49%" alt="AI Study Assistant: ask questions across your own PDFs and photos, with answers that cite them. 384-dimension embeddings, 8 chunks per question, per-user isolation."/></a>
  <a href="https://github.com/Sabharisriram/realtime-sentiment-analyzer"><img src="assets/card-sentiment.svg" width="49%" alt="Real-Time Financial Sentiment: live financial headlines in, labelled and explained sentiment out. 6 containers, 3 retrieved neighbours, 100 headlines in the recorded run."/></a>
</p>

| Project | Code | Case study | Try it |
|---|---|---|---|
| Shadow LLM Platform | [repo](https://github.com/Sabharisriram/shadow-llm-platform) | [read](https://sabhari-sriram.vercel.app/#shadow-llm) | [promotion-engine simulator](https://sabhari-sriram.vercel.app/) |
| Payanam | [repo](https://github.com/Sabharisriram/payanam) | [read](https://sabhari-sriram.vercel.app/#payanam) | [dead-reckoning demo](https://sabhari-sriram.vercel.app/#payanam) |
| AI Study Assistant | [repo](https://github.com/Sabharisriram/AI_Study_Assistant) | [read](https://sabhari-sriram.vercel.app/#rag-assistant) | [live app](https://aistudyassistant-opuddcrkhctsyg87tnpupu.streamlit.app) |
| Real-Time Financial Sentiment | [repo](https://github.com/Sabharisriram/realtime-sentiment-analyzer) | [read](https://sabhari-sriram.vercel.app/#sentiment) | |

## Inside the flagship: Shadow LLM Platform

Every request is answered by the primary model. A sampled share is mirrored to the candidate in the background, scored, and fed to a promotion engine that moves traffic up or rolls it back to zero.

```mermaid
flowchart LR
    C([Client]) --> R[ShadowRouter]
    R --> P[Primary LLM]
    P --> O([Response to user])
    R -. sampled % .-> S[Candidate LLM]
    S -.-> M[Comparator<br/>MiniLM cosine + BLEU-4]
    M -.-> D[(PostgreSQL<br/>runs + audit log)]
    D -.-> E[Promotion engine<br/>every 5 min, 1 h window]
    E -. traffic % .-> R
```

<details>
<summary><b>Four decisions I'd defend in a design review</b></summary>
<br/>

- **Thread pool for scoring, not a worker process.** Sentence-transformers and BLEU are CPU-bound and would stall every in-flight request on the event loop. A two-worker `ThreadPoolExecutor` runs both scorers concurrently; a separate process would add IPC and deployment weight that sampled shadow traffic doesn't justify.
- **Strong references to in-flight shadow tasks.** `asyncio` only holds weak references to tasks, so a fire-and-forget `create_task` can be garbage-collected mid-flight. Each task lives in a set until its done-callback removes it, and the same set is drained on shutdown.
- **Frozen dataclasses through the result pipeline.** One comparison result is read by the database repository, the Prometheus recorder and the OpenTelemetry span writer in the same task, so it is immutable.
- **Rollback guards live outside the strategies.** Every strategy calls the same module-level guard (semantic floor 0.60, divergence ceiling 15%) first, so a new strategy can't forget the emergency brake.

</details>

## Stack

<table>
  <tr>
    <td><b>LLMs and retrieval</b></td>
    <td><img alt="RAG" src="https://img.shields.io/badge/RAG-0b1222?style=flat-square"/> <img alt="Groq" src="https://img.shields.io/badge/Groq-0b1222?style=flat-square"/> <img alt="Gemini" src="https://img.shields.io/badge/Gemini-0b1222?style=flat-square&logo=googlegemini&logoColor=7dd6ff"/> <img alt="Ollama" src="https://img.shields.io/badge/Ollama-0b1222?style=flat-square&logo=ollama&logoColor=7dd6ff"/> <img alt="Qdrant" src="https://img.shields.io/badge/Qdrant-0b1222?style=flat-square"/> <img alt="FAISS" src="https://img.shields.io/badge/FAISS-0b1222?style=flat-square&logo=meta&logoColor=7dd6ff"/> <img alt="FastEmbed" src="https://img.shields.io/badge/FastEmbed-0b1222?style=flat-square"/> <img alt="Sentence Transformers" src="https://img.shields.io/badge/Sentence%20Transformers-0b1222?style=flat-square&logo=huggingface&logoColor=7dd6ff"/></td>
  </tr>
  <tr>
    <td><b>ML and vision</b></td>
    <td><img alt="Scikit-learn" src="https://img.shields.io/badge/Scikit--learn-0b1222?style=flat-square&logo=scikitlearn&logoColor=7dd6ff"/> <img alt="TensorFlow" src="https://img.shields.io/badge/TensorFlow-0b1222?style=flat-square&logo=tensorflow&logoColor=7dd6ff"/> <img alt="Hugging Face" src="https://img.shields.io/badge/Hugging%20Face-0b1222?style=flat-square&logo=huggingface&logoColor=7dd6ff"/> <img alt="OpenCV" src="https://img.shields.io/badge/OpenCV-0b1222?style=flat-square&logo=opencv&logoColor=7dd6ff"/> <img alt="Pandas" src="https://img.shields.io/badge/Pandas-0b1222?style=flat-square&logo=pandas&logoColor=7dd6ff"/> <img alt="NumPy" src="https://img.shields.io/badge/NumPy-0b1222?style=flat-square&logo=numpy&logoColor=7dd6ff"/></td>
  </tr>
  <tr>
    <td><b>Backend and data</b></td>
    <td><img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-0b1222?style=flat-square&logo=fastapi&logoColor=7dd6ff"/> <img alt="SQLAlchemy" src="https://img.shields.io/badge/SQLAlchemy-0b1222?style=flat-square&logo=sqlalchemy&logoColor=7dd6ff"/> <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-0b1222?style=flat-square&logo=postgresql&logoColor=7dd6ff"/> <img alt="Redis" src="https://img.shields.io/badge/Redis-0b1222?style=flat-square&logo=redis&logoColor=7dd6ff"/> <img alt="Apache Kafka" src="https://img.shields.io/badge/Apache%20Kafka-0b1222?style=flat-square&logo=apachekafka&logoColor=7dd6ff"/> <img alt="Supabase" src="https://img.shields.io/badge/Supabase-0b1222?style=flat-square&logo=supabase&logoColor=7dd6ff"/> <img alt="Node.js" src="https://img.shields.io/badge/Node.js-0b1222?style=flat-square&logo=nodedotjs&logoColor=7dd6ff"/></td>
  </tr>
  <tr>
    <td><b>MLOps and observability</b></td>
    <td><img alt="Docker" src="https://img.shields.io/badge/Docker-0b1222?style=flat-square&logo=docker&logoColor=7dd6ff"/> <img alt="Prometheus" src="https://img.shields.io/badge/Prometheus-0b1222?style=flat-square&logo=prometheus&logoColor=7dd6ff"/> <img alt="Grafana" src="https://img.shields.io/badge/Grafana-0b1222?style=flat-square&logo=grafana&logoColor=7dd6ff"/> <img alt="OpenTelemetry" src="https://img.shields.io/badge/OpenTelemetry-0b1222?style=flat-square&logo=opentelemetry&logoColor=7dd6ff"/> <img alt="structlog" src="https://img.shields.io/badge/structlog-0b1222?style=flat-square"/> <img alt="pytest" src="https://img.shields.io/badge/pytest-0b1222?style=flat-square&logo=pytest&logoColor=7dd6ff"/> <img alt="Git" src="https://img.shields.io/badge/Git-0b1222?style=flat-square&logo=git&logoColor=7dd6ff"/></td>
  </tr>
  <tr>
    <td><b>Languages</b></td>
    <td><img alt="Python" src="https://img.shields.io/badge/Python-0b1222?style=flat-square&logo=python&logoColor=7dd6ff"/> <img alt="SQL" src="https://img.shields.io/badge/SQL-0b1222?style=flat-square"/> <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-0b1222?style=flat-square&logo=javascript&logoColor=7dd6ff"/></td>
  </tr>
</table>

## Certifications

[Python for Data Science](https://www.credly.com/badges/1551bdef-967f-4fa4-8614-63540b0ac43e/public_url) (IBM) ·
[Artificial Intelligence Fundamentals](https://www.credly.com/badges/fc519bab-f5a5-4afd-bc0d-cf375408da9f/public_url) (IBM) ·
[Qlik Sense Business Analyst](https://www.credly.com/badges/5e85b538-6be7-420d-ab04-32d62f69d14f/public_url) (Qlik)

<img src="assets/footer.svg" width="100%" alt=""/>
