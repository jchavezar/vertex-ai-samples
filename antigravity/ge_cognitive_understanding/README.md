<div align="center">
  <img src="../assets/header_hub.svg" width="100%" alt="HEADER" />
</div>

<div align="center">
  <h1>GE COGNITIVE UNDERSTANDING</h1>
  <h3>SYSTEM STATUS: <strong>ONLINE</strong> // SECURITY_LEVEL: <strong>SIGMA</strong></h3>
  <p>
    <em>Deep analysis and insight extraction engine.</em>
  </p>
</div>

<br/>

## 🪐 ARCHITECTURE & SPECS

> **Core Engine:** FastAPI (Backend) | React, Vite, TS (Frontend)

A processing module designed to comprehend and structure massive sets of unstructured domain data, identifying complex patterns.

```mermaid
graph TD
    User([User]) -->|Interacts| UI[Frontend: React/Vite]
    UI -->|API Requests| API[Backend: FastAPI]
    API -->|LLM Reasoning| Model[Google Gemini Pro]
    Model -->|Structured Insights| API
    API -->|Aggregated Data| UI
```

## 📂 PROJECT STRUCTURE

```text
ge_cognitive_understanding/
├── backend/            # FastAPI Backend & LLM Routing (Python, uv)
├── frontend/           # Modern React/Vite User Interface
├── docs/               # Architecture diagrams and documentation
└── README.md           # This file
```

## 🚀 QUICK START GUIDE

### 1. Backend Ignition

The backend leverages `uv` for ultra-fast dependency management. Make sure you configure your `.env` properly.

```bash
cd ge_cognitive_understanding/backend
uv sync
uv run main.py
```

### 2. Frontend Launch

The frontend operates on Vite for HMR and rapid development.

```bash
cd ge_cognitive_understanding/frontend
npm install
npm run dev
```

## 🛡️ SECURITY PROTOCOLS

- **Zero-Leak Compliant:** `.env` structures are sealed and isolated.
- **Identity:** Authenticated operations only.

<br/>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0f172a&height=100&section=footer" width="100%" />
  <p>POWERED_BY: <strong>GEMINI_2.5_PRO</strong> // ARCHITECTURE: <strong>NEO_MONOLITH</strong></p>
</div>
