# Hi, I'm Amirreza Izadyar 👋

### 🚀 Full-Stack & Backend Engineer | PHP/Laravel, Python/FastAPI, React & AI Infrastructure

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Laravel](https://img.shields.io/badge/Laravel-11.x-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)](https://laravel.com)
[![React](https://img.shields.io/badge/React-18.x-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://reactjs.org/)
[![Inertia.js](https://img.shields.io/badge/Inertia.js-9553E9?style=for-the-badge&logo=inertia&logoColor=white)](https://inertiajs.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![PHP](https://img.shields.io/badge/PHP-8.3-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://php.net/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io/)
[![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)](https://prometheus.io/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Groq AI](https://img.shields.io/badge/Groq_AI-Llama_3.1-F55036?style=for-the-badge&logo=openai&logoColor=white)](https://groq.com/)

I am a results-driven Full-Stack & Backend Engineer specializing in building resilient **AI Gateways**, enterprise-grade SaaS platforms, and modern monolith SPAs with real-time **Large Language Models (LLMs)**. Passionate about clean backend architecture, GDPR-compliant systems, asynchronous processing, and production observability.

---

## 🔥 Featured Projects

### 🔐 1. [AegisGate — Enterprise AI Proxy Gateway (GDPR/DSGVO & FinOps)](https://github.com/izadyar-amirreza/aegisgate)
An asynchronous, OpenAI-compatible AI Proxy Gateway built with Python, FastAPI, Redis, and PostgreSQL for GDPR/DSGVO compliance, multi-tenant traffic governance, upstream resilience, and tamper-evident FinOps auditing.
- **📦 Repository & ADRs:** [https://github.com/izadyar-amirreza/aegisgate](https://github.com/izadyar-amirreza/aegisgate)
- **✨ Highlights:**
  - **GDPR/DSGVO PII Shield & Live SSE Rehydration:** Mathematically validates German IBANs (Mod-97), Steuer-IDs (ISO 7064), and Luhn card numbers, stores encrypted mappings in a short-TTL Redis Fernet vault, and restores split tokens in real time during streaming.
  - **Atomic Multi-Tenant Resilience:** Enforces per-tenant sliding-window quotas via a single Redis Lua script and isolates upstream `5xx`/network outages with a 3-state Circuit Breaker (`CLOSED`/`OPEN`/`HALF_OPEN`).
  - **FinOps & Tamper-Evident Audit Chain:** Tracks exact token spend using `Decimal` (`NUMERIC(18,8)`) and maintains a SHA-256 hash-chained PostgreSQL ledger serialized via `pg_advisory_xact_lock`.
  - **Production Observability & CI:** Zero-PII structured JSON logs, Prometheus `/metrics`, Docker Compose orchestration, and automated GitHub Actions CI (`Ruff`, strict `Mypy`, `Pytest`).

---

### 🤖 2. [agenticflow-ai — Autonomous AI Support Agent & Ticketing Platform](https://github.com/izadyar-amirreza/agenticflow-ai)
A modern customer support ticketing SaaS powered by Laravel 11, React (Inertia.js), and Groq LLM with real-time broadcasting, Base64 storage, and human takeover capabilities.
- **🌐 Live Demo:** [https://agentflow-ai-px0s.onrender.com](https://agentflow-ai-px0s.onrender.com) *(Customer: `user@demo.com` / `password123` · Admin: `admin@demo.com` / `password123`)*
- **✨ Highlights:**
  - **Autonomous AI Response:** Integrates Groq API for immediate context-aware support replies.
  - **Human Takeover & Real-Time:** Automatically stops AI responses once an admin replies; handles live WebSocket events.
  - **Resilient Media Storage:** Encodes image attachments to Base64 within PostgreSQL to prevent storage volatility on cloud platforms.
  - **Modern SPA UI:** Built using Inertia.js, React 18, and Tailwind CSS with full dark-mode interface.

---

### 🛡️ 3. [SupportFlow AI — Enterprise AI Helpdesk & RAG Platform](https://github.com/izadyar-amirreza/supportflow-ai)
A modern, multi-tenant customer support ticketing SaaS designed to supercharge support teams using LLMs (Llama 3.1 via Groq Cloud API).
- **🌐 Live Demo:** [https://supportflow-ai-vfqy.onrender.com](https://supportflow-ai-vfqy.onrender.com) *(Demo Account: `demo@supportflow.ai` / `demo123456`)*
- **✨ Highlights:**
  - **Autonomous AI Triage:** Real-time customer sentiment detection (`ANGRY`/`URGENT`), automatic priority escalation, and smart tagging.
  - **RAG Co-Pilot:** Dynamically injects internal Knowledge Base documents into LLM context to draft accurate, policy-compliant replies.
  - **Resilient Architecture:** Built with Laravel Service Containers, custom interface bindings (`AiProvider`), background Queues, and defensive exception handling.
  - **Modern SPA UI:** Built with React 18, Inertia.js, and Tailwind CSS featuring full Role-Based Access Control (RBAC).

---

### 💼 4. [Simple CRM — Customer Relationship Management Web App](https://github.com/izadyar-amirreza/simple-crm)
A full-stack, responsive CRM web application built for managing customers, sales leads, tasks, and granular user permissions.
- **🌐 Live Demo:** [https://simple-crm-9uup.onrender.com](https://simple-crm-9uup.onrender.com) *(Admin: `admin@example.com` / `Admin@123456` · Sales: `sales@example.com` / `Sales@123456`)*
- **✨ Highlights:**
  - Implemented secure authentication, Admin/Sales role views, and ownership-based authorization rules.
  - Features dynamic search/filtering interfaces, activity audit logging, and soft delete (trash/restore) data management pipelines.
  - Automated frontend asset bundling with Vite & Tailwind CSS, containerized and deployed smoothly via Docker on Render Cloud.

---

## 🛠️ Technical Skills & Architecture

| Category | Technologies & Tools |
| :--- | :--- |
| **Backend Engineering** | Python 3.12, FastAPI, Asyncio, HTTPX, Pydantic, PHP 8.3, Laravel 11, Service Containers, Dependency Injection, Async Queues/Jobs, RESTful APIs, RBAC |
| **Frontend UI/UX** | React 18, Inertia.js, Tailwind CSS, Vite, HTML5, CSS3, JavaScript (ES6+), Monolith SPA Architecture |
| **AI Infrastructure & APIs** | AI Proxy Gateways, GDPR/DSGVO PII Redaction (Fernet), OpenAI-Compatible SSE Streaming, Groq Cloud API, Llama 3.1, Prompt Engineering (Structured JSON), RAG |
| **Databases, Caching & DevOps** | PostgreSQL (`psycopg 3`), Redis (Lua Scripting), MySQL, SQLite, Eloquent ORM, Prometheus, Structured JSON Logging, Docker & Docker Compose, Render Cloud, Git, GitHub Actions CI (`Ruff`, `Mypy`, `Pytest`, `Pest PHP`) |

---

## 🎯 Career Goals & What I'm Looking For

I am actively seeking **Full-Stack (Laravel/React)**, **Backend (Python/FastAPI or PHP/Laravel)**, or **AI Infrastructure / API Engineer** opportunities.
- 🌍 **Location:** Based in Iran — Available for **Remote roles worldwide** and open to **Relocation within Europe** (requiring visa sponsorship for on-site roles).
- 💬 **Communication:** Comfortable collaborating in asynchronous, text-driven remote team environments with strong technical documentation skills.

---

## 📫 Let's Connect!

- **📧 Email:** `izadyaramirreza0@gmail.com`
- **💼 LinkedIn:** [linkedin.com/in/amirreza-izadyar-413625266](https://linkedin.com/in/amirreza-izadyar-413625266)
- **💻 GitHub:** [github.com/izadyar-amirreza](https://github.com/izadyar-amirreza)
- **🌐 Portfolio:** [amirreza-izadyar.onrender.com](https://amirreza-izadyar.onrender.com)
