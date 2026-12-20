## Hi, I'm Dev Dalal 👋

**AI/ML Engineer** · MS, Computer & Information Sciences @ UT Arlington · Arlington, TX

I build ML systems that hold up under production load — LLM inference, retrieval, evaluation, and the infrastructure around them. Previously at **Meta**, **NVIDIA**, and **IBM**.

- 🔭 Currently: retrieval systems with honest evals, and agents that hand off to deterministic code
- 💼 Open to full-time **AI/ML Engineer** roles — remote or relocation
- 🌐 [devdalal.vercel.app](https://devdalal.vercel.app)
- 📫 [dalaldh2002@gmail.com](mailto:dalaldh2002@gmail.com) · [LinkedIn](https://linkedin.com/in/dev-dalal)

---

### Experience

| Role | Company | What I worked on |
|---|---|---|
| AI Engineer Intern | **Meta** · 2025 | Llama-based LLM inference with dynamic batching (−31% p95 latency, +34% throughput); RAG reranking; eval framework over 25K+ responses |
| ML Engineer | **NVIDIA** · 2023–24 | GPU inference on TensorRT + Triton (+42% throughput); mixed-precision distributed training (−38% turnaround) |
| ML Engineer | **IBM** · 2022–23 | Predictive pipelines with scikit-learn + XGBoost (+28% precision); NLP classification; Watson ML deployment |

---

### Featured projects

| Project | What it is | Stack |
|---|---|---|
| [**staypilot-ai**](https://github.com/devdalal2002/staypilot-ai) | A hotel front desk run by a local LLM. It reads guest messages (several requests at once), routes them to agents and plans their tool calls; a gateway validates every call, fees wait for a manager, and booking changes are made in a legacy PMS by a Playwright agent that reads them back before the guest is told "confirmed". **93% intent accuracy** on a held-out benchmark, up from 77% for the rule-based version. | Python · FastAPI · Ollama · Playwright · React |
| [**sec-10k-rag**](https://github.com/devdalal2002/sec-10k-rag) | RAG over 30 SEC 10-K filings, evaluated on a hand-verified 65-question benchmark across 8 retrieval configs. **94.9% recall@5**, 95.7% numerical exact-match. | Python · ChromaDB · Ollama · Streamlit |
| [**computer-use-automation-system**](https://github.com/devdalal2002/computer-use-automation-system) | An LLM agent figures out a task in a UI with no API, records it as a typed capability, then replays it deterministically with no model in the loop. Includes guardrails and human escalation. | TypeScript · Playwright · Gemini |
| [**masa-member-assistant**](https://github.com/devdalal2002/masa-member-assistant) | A grounded QA assistant that retrieves, cites its sources, and refuses when it doesn't know. [Live demo →](https://devdalal2002.github.io/masa-member-assistant/) | Retrieval · Extractive QA |
| [**distributed-auction-system**](https://github.com/devdalal2002/distributed-auction-system) | An auction platform built twice (gRPC microservices and layered HTTP) across 5+ nodes, benchmarked for throughput, latency, and scalability. | Go · Python · NATS · Redis · Postgres · Docker |
| [**Raft-and-2pc**](https://github.com/devdalal2002/Raft-and-2pc) | Raft and Two-Phase Commit implemented from scratch, containerized, with benchmarks. | Python · gRPC · Docker |
| [**AlphaZJobs**](https://github.com/devdalal2002/AlphaZJobs) | A career platform where you earn credibility by completing real challenges, not by writing a résumé. [Live demo →](https://alphazjobs.vercel.app) | TypeScript · React · Vite |
| [**Customer-Churn-Prediction**](https://github.com/devdalal2002/Customer-Churn-Prediction) | An end-to-end churn pipeline with SHAP explainability, a Streamlit dashboard, and Power BI export. | scikit-learn · XGBoost · SHAP |

---

### Toolkit

**Languages** — Python · SQL · C++ · Java · TypeScript · Go · R
**ML / LLMs** — PyTorch · TensorFlow · HuggingFace Transformers · LangChain · scikit-learn · XGBoost · spaCy · OpenCV
**Inference & MLOps** — TensorRT · Triton · CUDA · MLflow · Airflow · Docker · Kubernetes
**Cloud & Data** — AWS (SageMaker, EC2, S3) · GCP · Azure ML · Databricks · Spark · Terraform · Power BI
