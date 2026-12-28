<h1 align="center">Sabhari Sriram</h1>

<p align="center">
  <b>AI Engineer at Neural Defend, working on deepfake detection</b><br/>
  I build LLM platforms, RAG applications and streaming pipelines with the tests, observability and rollback they need to run in production.
</p>

<p align="center">
  <a href="https://sabhari-sriram.vercel.app/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-sabhari--sriram.vercel.app-ff7a59?style=flat-square"/></a>
  <a href="https://www.linkedin.com/in/sabhari-sriram"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square"/></a>
  <a href="https://leetcode.com/u/sabhari_sriram/"><img alt="LeetCode" src="https://img.shields.io/badge/LeetCode-Profile-FFA116?style=flat-square"/></a>
  <a href="mailto:sabharisriram@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-sabharisriram%40gmail.com-7dd6ff?style=flat-square"/></a>
</p>

---

## About

- **Now:** AI Engineer Trainee at [Neural Defend](https://neuraldefend.com), building the datasets and evaluation pipelines used to test deepfake-detection models.
- **Before:** Machine Learning Intern at DataReveal (2025). B.Tech in Artificial Intelligence and Data Science, Karpagam College of Engineering (2026).
- **What I care about:** the part of ML that starts after the model works once. Async boundaries, fallbacks, audit trails, and test suites that run without the network.
- **Exploring:** agentic AI systems and multi-modal LLMs.
- **Based in:** Bengaluru, India.

## Featured projects

Each one has a full case study, with architecture diagrams and live demos, on my [portfolio](https://sabhari-sriram.vercel.app/#work).

### [Shadow LLM Platform](https://github.com/Sabharisriram/shadow-llm-platform)

Test a new LLM on real traffic before a single user sees its output.

- Mirrors sampled requests to a candidate model in `asyncio` background tasks; users only ever receive the primary model's response.
- Scores each response pair with MiniLM cosine similarity and BLEU-4 in a thread pool, off the event loop.
- A pluggable promotion engine (Conservative, Aggressive, Rollback) reads a rolling 1-hour window every 5 minutes and moves traffic from 0% to 100% with no restart. Every decision is written to an audit log.
- structlog with per-request IDs, 5 Prometheus metric families, OpenTelemetry tracing and a Grafana dashboard.
- 68 tests pass in under 2 seconds on in-memory SQLite, with 96% coverage on the promotion strategies.

`FastAPI` `PostgreSQL` `Redis` `Prometheus` `Grafana` `OpenTelemetry` `Docker Compose`

### [Payanam](https://github.com/Sabharisriram/payanam)

An AI road-trip planner that re-plans for where you'll be, not where you were.

- Gemini generates multi-day itineraries of real, geocoded places, with a 3-model fallback chain for overloaded models.
- Dead-reckoning re-planning: when a stop is delayed, the backend projects the car's GPS position along the route bearing and searches for places near that future point.
- Hands-free voice editing with a wake word, using the browser speech API inside a hidden WebView.
- Maps and routing on OpenStreetMap and OSRM, with no paid map APIs.

`React Native` `Node.js` `Supabase` `Gemini` `OpenStreetMap`

### [AI Study Assistant](https://github.com/Sabharisriram/AI_Study_Assistant) · [live demo](https://aistudyassistant-opuddcrkhctsyg87tnpupu.streamlit.app)

Ask questions across your own PDFs and photos, with answers that cite them.

- Multi-user RAG with per-user isolation enforced inside the vector search, through a payload-indexed `user_id` filter in Qdrant.
- Retrieval always runs first; a web search is used only when retrieval returns nothing.
- ONNX-based FastEmbed embeddings keep the backend small enough for a free HuggingFace Space.

`FastAPI` `Groq LLaMA 3.1` `Qdrant` `FastEmbed` `Streamlit` `Supabase`

### [Real-Time Financial Sentiment](https://github.com/Sabharisriram/realtime-sentiment-analyzer)

Live financial headlines in, labelled and explained sentiment out.

- A 6-container pipeline: Kafka topics on both sides of the model decouple slow local inference from ingestion and the dashboard.
- Each headline is classified by Llama 3 (via Ollama) alongside its 3 most similar earlier headlines from a FAISS index.
- Returns bullish, bearish or neutral with a confidence score and a written justification.

`Apache Kafka` `Ollama` `Llama 3` `FAISS` `FastAPI` `Docker Compose`

## Stack

| Area | Tools |
|---|---|
| LLMs and retrieval | RAG, Groq, Gemini, Ollama, Qdrant, FAISS, FastEmbed, Sentence Transformers |
| ML and vision | Scikit-learn, TensorFlow, Hugging Face Transformers, OpenCV, Pandas, NumPy |
| Backend and data | FastAPI, SQLAlchemy (async), PostgreSQL, Redis, Apache Kafka, Supabase, Node.js |
| MLOps and observability | Docker, Docker Compose, Prometheus, Grafana, OpenTelemetry, structlog, pytest |
| Languages | Python, SQL, JavaScript |

## Certifications

[Python for Data Science](https://www.credly.com/badges/1551bdef-967f-4fa4-8614-63540b0ac43e/public_url) (IBM) ·
[Artificial Intelligence Fundamentals](https://www.credly.com/badges/fc519bab-f5a5-4afd-bc0d-cf375408da9f/public_url) (IBM) ·
[Qlik Sense Business Analyst](https://www.credly.com/badges/5e85b538-6be7-420d-ab04-32d62f69d14f/public_url) (Qlik)

---

<p align="center">
  <i>Ship it, measure it, improve it.</i>
</p>
