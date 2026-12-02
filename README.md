# Hi, I'm Stanley 👋

I build the plumbing that gets machine learning out of notebooks and into
production: APIs, pipelines, autoscaling, and the Kubernetes underneath.

My title has said "Machine Learning Engineer", but most of my days were
engineering and operations. I like making systems faster, cheaper, and simpler,
and I learn new technology best by building something with it.

- 📍 Melbourne, Australia
- 🎓 Finishing a Master of Computer Science at the University of Melbourne (Dec 2026)
- 🔭 Interested in ML platforms, infrastructure, data, and backend engineering
- 🌐 [stanleyyoga.com](https://stanleyyoga.com): my work as an explorable pixel town
- 💼 [LinkedIn](https://linkedin.com/in/stanley-yoga) ·
  ✍️ [TensorRT for computer vision at scale](https://medium.com/tiket-com/tensorrt-the-missing-piece-for-computer-vision-models-at-scale-f60987ea1b4d)

---

## 🛠️ Things I've built

### [IncidentBench](https://github.com/stanleyyoga123/IncidentBench): LLM agents for Kubernetes incidents

My master's thesis. At my last job I kept chasing microservice errors that were
hard to trace and harder to fix, so I wanted to see how far AI agents could go.

When Prometheus flags an anomaly, three agents take over. One investigates the
root cause through MCP tools, one applies a guarded fix, and one records what it
learned for next time.

- Remediation is fenced in: separate permissions, current-state checks, Ansible
  check mode, and verification after every action
- Durable orchestration, with workflows, lessons, and tool audits kept in PostgreSQL
- 69 configured fault scenarios across three microservice apps for evaluation

`Python` `FastAPI` `Kubernetes` `vLLM` `Qwen` `MCP` `Prometheus` `Jaeger` `Loki` `Istio` `Ansible` `PostgreSQL`

### [Simple Triton Showcase](https://github.com/stanleyyoga123/simple-triton-showcase): model serving, end to end

What does it take to go from a notebook model to a real search API? Elasticsearch
pulls BM25 candidates and a MiniLM cross-encoder reranks them on NVIDIA Triton.
The model is exported to int8 ONNX, with tokenization inside Triton so clients
send plain text. The focus is serving, not ranking quality.

`Triton` `ONNX Runtime` `FastAPI` `Elasticsearch` `React` `Docker`

### [Jev Resume Screening](https://github.com/stanleyyoga123/jev-screening): resume feedback, not a match score

Built to try out the Jev structured decision model while it was getting
attention. An LLM turns a job description into editable screening questions, and
Jev checks a resume against each one, separating "not met" from "not enough
evidence".
Tests and deploys run through GitHub Actions to Vercel.
[Live demo](https://resume-screening-web.vercel.app/) (runs on my own API credits,
so it may be offline).

`FastAPI` `React` `TypeScript` `OpenRouter` `GitHub Actions` `Vercel`

### [TikTekTo](https://github.com/stanleyyoga123/TikTekTo): 🥉 FEIT Hackathon 2025, 3rd of 60+ teams

A micro-learning platform that builds learning paths, flashcards, and interview
practice from your background and goals. I built the backend.

`Milvus` `Gemini` `RAG`

### [Lexical Complexity Prediction](https://github.com/stanleyyoga123/Complexity-Prediction-SemEval2021): published at IEEE ICAICTA 2022

Research from my undergraduate studies on predicting how hard words and phrases are to read,
combining contextual embeddings with word and sentence features.
[Paper](https://doi.org/10.1109/ICAICTA56449.2022.9932964)

`BERT` `RoBERTa` `XLNet` `FastText`

---

## 🏭 From production

A few things I'm proud of from my time at tiket.com and AI-Levate:

- ⚡ Led the first move of computer-vision inference to **TensorRT**, reaching **17x faster** inference
- 💸 Backlog-based autoscaling with **KEDA + Pub/Sub** that cut batch processing cost by **90%**
- 🚀 Technical owner of eight ML projects at once, whose FastAPI backends served **6,000+ requests/min** combined
- 🔁 Turned manual Docker builds and Kubeflow uploads into a **single Jenkins action**
- 🔎 Search and geo-aware recommendation services on Elasticsearch, Redis, and gradient-boosted models
- 📨 Email automation that reads PDFs with a vision-language model and routes mail to the right supervisor

---

## 🧰 Toolbox

**Languages & backend** · Python, SQL, FastAPI, React

**ML & AI** · PyTorch, TensorFlow, XGBoost, CatBoost, vLLM, TensorRT, Triton, RAG, MCP

**Infra & MLOps** · Kubernetes, Docker, Terraform, Ansible, KEDA, Kubeflow, Jenkins, GitHub Actions

**Data** · Elasticsearch, Redis, PostgreSQL, MongoDB, BigQuery, Milvus, Databricks

**Cloud & observability** · AWS, GCP, Pub/Sub, Prometheus, Jaeger, Loki

---

<sub>Always happy to chat about ML platforms, Kubernetes, or making slow things fast.</sub>
