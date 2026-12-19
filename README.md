# Arindam Giri
**Agentic AI & Platform Architect** · Multi-Cloud AI Systems · Distributed RAG & Inference Infra

[![LinkedIn](https://img.shields.io/badge/LinkedIn-arindam--giri-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/arindam-giri)
[![Tech Blog](https://img.shields.io/badge/Blog-debugpoint.com-111827?style=flat-square&logo=rss)](https://www.debugpoint.com)
[![Email](https://img.shields.io/badge/Email-dpicube%40gmail.com-EA4335?style=flat-square&logo=gmail)](mailto:dpicube@gmail.com)

---

### What I Architect & Build

I design and ship production-grade **Agentic AI platforms, multi-cloud AI runtimes, and high-throughput RAG/vector systems** (20 years in enterprise software engineering, last 4 years focused hands-on on GenAI & Agentic AI systems).

- **Multi-Agent Orchestration & Control Planes:** Hierarchical orchestrator topologies, hybrid ReAct + deterministic state-machine workflows, Model Context Protocol (MCP) gateways, HITL approval interrupts, and policy guardrails.
- **Multi-Cloud Platform Engineering:** Cloud-agnostic runtime registries (Ports & Adapters across Azure, GCP, and AWS), AST-driven dependency isolation (`uv`), IP-protected Cython binary containerization, and keyless OIDC/WIF CI/CD.
- **High-Throughput Data & Vector Infrastructure:** Memory-bounded serverless ingestion (Cloud Run Jobs, GCS chunked streaming, PyArrow/Parquet), token-aware concurrent embedding pipelines, and zero-downtime HA Vertex AI Vector Search.
- **Inference FinOps & Full-Stack Observability:** Hybrid on-premise `vLLM` + commercial LLM routing, Redis-backed tool/session caching, versioned prompt registries, and OpenTelemetry per-conversation distributed tracing.

---

### Featured Architecture & Open-Source Projects
<!-- Update links as you publish each repository -->

| Project | Focus Area | Key Stack | Status |
| :--- | :--- | :--- | :--- |
| **[agent-control-plane](#)** | Multi-tenant MCP policy gateway, tool RBAC, semantic caching & FinOps router | `Python` `FastAPI` `MCP` `Redis` `OpenTelemetry` `K8s` | 🚧 Building |
| **[agent-eval-ci](#)** | Automated trajectory/tool-call grading, chaos injection & PR regression gates | `Pytest` `GitHub Actions` `LangGraph` `vLLM` | 🚧 Planned |
| **[hybrid-llm-router](#)** | Latency/cost-aware router with circuit breakers across local vLLM & cloud LLMs | `vLLM` `FastAPI` `Prometheus` `Grafana` | 🚧 Planned |

---

### Core Technical Stack

| Domain | Technologies |
| :--- | :--- |
| **Agentic & LLM** | LangGraph, LangChain (Middleware & Skills), Microsoft Agent Framework, Claude Code SDK, Google ADK, MCP, On-Prem vLLM |
| **Backend & Data** | Python 3.12, FastAPI, Pydantic, PyArrow / Parquet, PostgreSQL (`asyncpg`, `pgvector`), Redis, SSE / WebSockets, NetworkX, AST |
| **Cloud & Infra** | GCP (Cloud Run Jobs, Workflows, Vertex AI Vector Search, GCS, WIF/OIDC), Azure (ACI/ACR, Service Bus, OpenAI, Key Vault, App Insights), AWS (Bedrock, Lambda) |
| **DevSecOps & O11y** | OpenTelemetry, Grafana, Multi-Stage Docker, Cython Packaging, `uv`, GitHub Actions, Azure DevOps, Pytest |

---

### Technical Writing & Recognition

- **Author & Maintainer @ [debugpoint.com](https://www.debugpoint.com)** — Writing technical deep-dives on Linux, Open Source, and AI Systems Architecture.
- **Senior Architect Recognition (2026)** — Capgemini
- **Distinguished GenAI Architect (2024)** — Cognizant
