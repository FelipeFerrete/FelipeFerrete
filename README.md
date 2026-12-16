# Felipe Ferrete

**AI Product Engineer** · Backend Engineering & AI Automation · São Paulo, BR

I build backend systems and wire AI into products that people use: APIs, multi-tenant SaaS, WhatsApp agents.
I work as a tech lead on team projects and as an independent consultant on client automation.

**1st place, AWS Pet Journey Cup (Clyvo), NEXT FIAP 2026**, as tech lead of a 5-person team.
[Official FIAP results →](https://www.fiap.com.br/2026/11/03/vencedores-next-2026-anunciados-no-palco-principal-lista-completa/)

---

## Selected work

**KURA: veterinary SaaS** · Challenge FIAP × Clyvo Vet · Tech lead, team of 5
Clinic management (B2B), a tutor app (B2C) and an AI service, as separate services: .NET 10 clinic API, Spring Boot tutor API, Python AI service, React Native apps, Oracle, MongoDB, Azure.
Won the AWS Pet Journey Cup. The core repos are private, so I wrote a [case study](case-studies/kura.md). The AI service is public: Luna, below.

**[Luna](https://github.com/KURA-Clyvo/kura-luna-ai): KURA's AI service** · Python · FastAPI · 91 of 95 commits are mine
WhatsApp webhook (Twilio), rule-based symptom triage that flags urgent cases to the vet team, vaccine reminders read from Oracle, optional breed identification (YOLOv8n + MobileNetV3).
CI on GitHub Actions; architecture, API contracts and a runbook are in `luna/docs`.

**Case-management CRM for a visa & passport agency** · RC Assessoria · Tech lead · *Pilot*
Multi-tenant SaaS built on React, TypeScript and Supabase/Postgres. Tenant isolation is enforced by row-level security, with an audit trail.
CPF and passport numbers cannot be read directly. They are only reachable through an audited function.
In pilot; business impact not measured yet. [Case study](case-studies/rc-crm.md)

**[Multi-agent maintenance system](https://github.com/FelipeFerrete/cp5-agentes)** · FIAP, IoT & AI Agents
A supervisor agent consults three specialist agents (maintenance, production, energy) that pull machine history through an MCP server.
MQTT telemetry comes in; in ALERT state, n8n posts to Telegram, sends an e-mail report and opens a Trello work order.

**Pulso Urbano: satellite data to street-level risk** · FIAP Global Solution 2026 · Tech lead · [.NET API](https://github.com/Pulso-Urbano-Global-Solutions-2026/backend-dotnet) · [Java API](https://github.com/Pulso-Urbano-Global-Solutions-2026/backend-java)
A Spring Boot API turns Sentinel-5P NO₂ and ECOSTRESS surface temperature into a 0–100 environmental score for São Paulo.
I designed and built the ASP.NET Core API for the alert lifecycle and contributed to the Java API. Two APIs share one Oracle database with no cross-domain foreign keys.

**WhatsApp lead-triage agent for a real-estate firm** · *Built, in commercial validation, not in production*
n8n + Evolution API: voice notes are transcribed with Whisper (Groq), an LLM agent with per-session memory qualifies the lead, and complete leads are logged and sent to the broker. [Case study](case-studies/lead-triage-agent.md)

Also: [GeoObras](https://github.com/GeoObras-Hackathon/GeoObras-Backend), an ingestion pipeline (raw → clean → analytics) for public-works data, built with FastAPI and Postgres · [Traevo](https://github.com/gestaoFinanceria/backend_traevo), a personal-finance API built with FastAPI, Oracle and JWT.

---

## Stack

| | |
|---|---|
| **Backend** | .NET (ASP.NET Core) · Java (Spring Boot) · Python (FastAPI) |
| **Data** | Oracle · PostgreSQL / Supabase (RLS) · MongoDB |
| **AI & automation** | LLM APIs (Groq, Gemini) · Whisper · YOLO / MobileNet · scikit-learn · MCP · n8n · Twilio / Evolution API |
| **Front & mobile** | TypeScript · React · React Native |
| **Delivery** | Azure · Docker · GitHub Actions |

---

Systems Analysis & Development (ADS) at FIAP, graduating 2026 · MBA in AI Leadership at FIAP from 2027 · English C1

[LinkedIn](https://www.linkedin.com/in/felipe-ferrete-ab63a318a/) · [felipeferretelemes@gmail.com](mailto:felipeferretelemes@gmail.com)
