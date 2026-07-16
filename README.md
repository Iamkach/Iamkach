# Krishna Achyuth (Kach)

Professional software engineer building distributed systems, microservices, and full-stack applications — from backend platforms and protocol integrations to real-time monitoring and cross-platform desktop tooling.

<!-- Add your links, e.g.:
[LinkedIn](https://linkedin.com/in/your-handle) · [Site](https://yoursite.com)
-->

---

### 🚀 Recently shipped: CareerPilot AI — agentic automation pipeline

Multi-agent orchestration system with dual execution modes — a deterministic Python-sequenced pipeline and an agentic mode where an LLM decides which stage to run next. Built on Agent SDK with thin MCP-wrapper tools delegating to shared stage implementations (a "no-drift" design), a Notion-backed data layer, multi-source ETL with layered filtering and cross-source dedup, and scheduled execution via GitHub Actions.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Agent SDK](https://img.shields.io/badge/Agent_SDK-000000?style=flat-square&logo=anthropic&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white)
![Notion API](https://img.shields.io/badge/Notion_API-000000?style=flat-square&logo=notion&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

Went through a full architecture evolution across three branches — baseline → migration (datastore + orchestrator rebuild) → a sequenced refinement roadmap with an explicit risk register and conflict resolution across overlapping proposals. *(Repo going public soon — link to follow.)*

---

## Organization

**[exfo-invas](https://github.com/exfo-invas)** — org I own and actively build in.

---

## Projects

### [Enhanced FC BERT](https://github.com/exfo-invas/efcbert-app) — desktop app for fiber-channel network testing

Electron desktop app that measures traffic disruption, frame loss, latency, and throughput against physical fiber-channel test equipment over SCPI/Telnet. Live monitoring, automated PDF reporting, packaged for Windows/Linux/macOS.

![Java](https://img.shields.io/badge/Java-17-007396?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.5-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-19-DD0031?style=flat-square&logo=angular&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-22-47848F?style=flat-square&logo=electron&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?style=flat-square&logo=typescript&logoColor=white)

- **[efcbert-api](https://github.com/exfo-invas/efcbert-api)** — Spring Boot backend. Talks Telnet/SCPI to fiber-channel test equipment, polls the device every second for traffic/frame-loss/latency, aggregates hourly, exports CSV. Layered Controller → Service architecture, documented REST API.
- **[efcbert-app](https://github.com/exfo-invas/efcbert-app)** — Angular 19 + PrimeNG frontend packaged as a cross-platform Electron app, with an IPC security bridge isolating the renderer from the filesystem, live health polling, and PDF report generation.

**Architecture:** Electron bundles an Angular SPA and a Java Spring Boot server into one installable binary — Angular talks to the embedded backend over local HTTP, and the backend talks to physical test hardware over Telnet/SCPI.

```
Electron (Desktop Shell)
├── Angular SPA (Chromium renderer)  ──HTTP──▶  Java Spring Boot (:8080)  ──Telnet/SCPI──▶  FC Test Equipment
└── IPC preload bridge (filesystem, process control)
```

---

## Private / In Progress

### Project IOTS — Integrated Optical Test Station

Windows desktop app unifying control of six optical/RF test instruments (OSA, TLS, Power Meter, 4x4 Optical Switch, IL/ORL, RoF DUT) behind one FastAPI + React GUI over SCPI/TCP, packaged as a single portable `IOTS.exe`. Org `vialogix`, repos `iots-api` / `iots-pwa` / `iots-launcher` *(private)*.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![asyncio](https://img.shields.io/badge/asyncio-3776AB?style=flat-square&logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-07405E?style=flat-square&logo=sqlite&logoColor=white)

Single asyncio event loop with one persistent TCP socket, queue, and lock per instrument for atomic SCPI send/drain/read; BaseDriver abstraction across six instrument drivers; PyInstaller packaging with an optional Tauri v2 native-window path.

---

## Experience

**Senior Software Engineer — Capital One** *(Sep 2023 – Present, Plano, TX)*

**Software Engineer — Dell Technologies** *(Oct 2021 – Sep 2023, Austin, TX)*

**Associate Software Engineer — Softqlud Infotech** *(May 2017 – Oct 2020, Hyderabad)*

---

## Tech

![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white)

---

## Contact

- Email: kachyuth06@gmail.com
- Collab: Imdevkach@gmail.com
