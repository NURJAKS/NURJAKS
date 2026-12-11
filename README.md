# Nurbek Abildaev

### Backend & Distributed Systems Engineer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nurbek-abildaev-b1b277345)
[![Telegram](https://img.shields.io/badge/Telegram-2CA5E0?style=flat-square&logo=telegram&logoColor=white)](https://t.me/nurjaks_89)
[![Email](https://img.shields.io/badge/Gmail-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:nurbekabildaev89@gmail.com)

> Backend engineer specializing in **event-driven distributed systems**, **high-concurrency APIs**, and **production data pipelines**. Focused on database performance optimization, resilient worker topologies, and measurable business impact.

---

### 🏛 Architectural Blueprint & System Topology

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/architecture-light.svg">
    <img src="assets/architecture-dark.svg" alt="Production Event-Driven Distributed Systems Topology" width="100%">
  </picture>
</p>

<p align="center">
  <em>Standard event-driven microservices architecture I design and implement for high-load systems (Go/NestJS, PostgreSQL, Redis, BullMQ/RabbitMQ).</em>
</p>

---

### 🛠 Core Technical Stack

| Domain | Technologies & Frameworks |
| :--- | :--- |
| **Languages** | ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-CC292B?style=flat-square&logo=sqlite&logoColor=white) |
| **Backend & Runtimes** | ![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) |
| **Frontend** | ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white) |
| **Databases, ORM & Storage** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) ![MinIO](https://img.shields.io/badge/MinIO-C72E49?style=flat-square&logo=minio&logoColor=white) ![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white) ![TypeORM](https://img.shields.io/badge/TypeORM-FE0803?style=flat-square&logo=typeorm&logoColor=white) ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white) |
| **Queues & Asynchronous** | ![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white) |
| **Testing, Security & AI** | ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square) ![PyTest](https://img.shields.io/badge/PyTest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![Web Security](https://img.shields.io/badge/Web_Security-1E293B?style=flat-square&logo=owasp&logoColor=white) ![RAG](https://img.shields.io/badge/RAG-6366F1?style=flat-square) ![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white) |
| **Infrastructure & DevOps** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) |

---

### 🚀 Production & Engineering Highlights

* **Voice-Driven Engineering Agent ([jarvis-dev-agent](https://github.com/NURJAKS/jarvis-dev-agent)):**
  Built a terminal-native AI agent that routes multilingual voice commands (RU/KZ/EN/KO) through a Whisper STT pipeline into real workflows: pre-flight diff review with PR generation, GitHub Actions failure triage, git pickaxe archaeology and **autonomous tasks in isolated git worktrees**, backed by a **Gemini → Groq → Ollama** failover chain.

* **Distributed Media Generation Pipeline ([ai-video-generator-saas](https://github.com/NURJAKS/ai-video-generator-saas)):**
  Architected an asynchronous video composition engine using **NestJS**, **BullMQ**, and **FFmpeg**. Quarantined compute-heavy AI rendering workflows into isolated worker queues, maintaining **sub-50ms API response latencies** while streaming bidirectional progress updates over WebSockets.

* **Database Optimization & Inventory State Machines (B2B SaaS WMS):**
  Engineered atomic FIFO/FEFO inventory allocation logic in PostgreSQL. Optimized complex relational queries and implemented **Redis pipelining** for high-load transaction paths, reducing P95 API response times from **2.5s down to 0.5s** (80% latency reduction).

* **Edge-Native Serverless Architecture ([edge-serverless-crm](https://github.com/NURJAKS/edge-serverless-crm)):**
  Engineered an edge-native CRM portal deployed across **Cloudflare Workers** and **Cloudflare D1** distributed SQL storage, leveraging Web Crypto JWT authentication for sub-10ms global edge execution.

* **Microservices Task Orchestration ([distributed-kanban-microservices](https://github.com/NURJAKS/distributed-kanban-microservices)):**
  Implemented a cloud-native Kanban platform enforcing the **Database-per-Service** pattern across decoupled PostgreSQL instances, orchestrated via **Kong API Gateway** (centralized JWT validation, rate limiting) with **Celery & Redis** asynchronous workers.

* **Real-Time Fleet Routing Engine ([smart-logistics-engine](https://github.com/NURJAKS/smart-logistics-engine)):**
  Developed a containerized routing backend composing OpenStreetMap road networks (**OSRM**), vehicle routing problem solvers (**VROOM**), and ML-based delay estimation with live WebSocket dispatch telemetry.

* **Threat Intelligence & LLM Security ([phishguard-threat-intelligence](https://github.com/NURJAKS/phishguard-threat-intelligence)):**
  Built a real-time anti-phishing engine combining lexical parsing, WHOIS/SSL telemetry, and multi-LLM security triage streaming live detections via Server-Sent Events (SSE).

* **AI Tooling & Codebase Intelligence ([zod-mcp-server](https://github.com/NURJAKS/zod-mcp-server)):**
  Created an extensible **Model Context Protocol (MCP)** server providing AST-based code transforms, hybrid semantic vector search, and persistent agent memory.

---

### 📂 Featured Architectural Repositories

| Repository | Architecture & Focus | Core Stack |
| :--- | :--- | :--- |
| [jarvis-dev-agent](https://github.com/NURJAKS/jarvis-dev-agent) | Voice-first AI agent, intent routing, multi-provider LLM failover | Python, Whisper, Gemini, Groq, Ollama, FFmpeg |
| [ai-video-generator-saas](https://github.com/NURJAKS/ai-video-generator-saas) | Event-driven media pipeline, worker pools, real-time telemetry | NestJS, BullMQ, Redis, FFmpeg, Angular |
| [distributed-kanban-microservices](https://github.com/NURJAKS/distributed-kanban-microservices) | Database-per-Service isolation, API Gateway pattern | Python, Flask, Kong, PostgreSQL, Celery |
| [smart-logistics-engine](https://github.com/NURJAKS/smart-logistics-engine) | Real-time vehicle routing solver & fleet dispatch engine | FastAPI, OSRM, VROOM, WebSockets, Docker |
| [zod-mcp-server](https://github.com/NURJAKS/zod-mcp-server) | Context protocol server for LLM agents & semantic search | TypeScript, MCP Protocol, Vector Search |
| [edge-serverless-crm](https://github.com/NURJAKS/edge-serverless-crm) | Edge-native distributed serverless CRM & client portal | Cloudflare Workers, D1 SQL, React 18 |
| [phishguard-threat-intelligence](https://github.com/NURJAKS/phishguard-threat-intelligence) | Threat intelligence & anti-phishing heuristic analysis engine | PHP, Python, LLM Security, SSE |
| [freelance-aggregator-pipeline](https://github.com/NURJAKS/freelance-aggregator-pipeline) | Resilient ingestion pipeline with deduplication & alert queues | Python, Asyncio, Telegram API, SQLite |
| [omnichannel-lead-router](https://github.com/NURJAKS/omnichannel-lead-router) | Omnichannel CRM & lead routing service with webhook pipelines | FastAPI, Aiogram 3, WhatsApp API, Sheets |

---

<!-- DYNAMIC_PROFILE:START -->
<div align="center">
  <sub>💭 Architectural Principle: <i>"Data dominates. If you've chosen the right data structures and organized things well, the algorithms will almost always be self-evident. (Linus Torvalds)"</i></sub>
</div>
<!-- DYNAMIC_PROFILE:END -->
