# KURA: veterinary SaaS (Challenge FIAP × Clyvo Vet)

**Role:** tech lead of a 5-person team · **Period:** 2026 · **Status:** challenge concluded; the team chose not to continue it as a company.
**Result:** 1st place, AWS Pet Journey Cup (Clyvo), NEXT FIAP 2026. [Official results](https://www.fiap.com.br/2026/11/03/vencedores-next-2026-anunciados-no-palco-principal-lista-completa/)

> The core repositories are private, so this document covers architecture and decisions only. It contains no code, data or credentials.
> The AI service is public: [kura-luna-ai](https://github.com/KURA-Clyvo/kura-luna-ai).

## Problem
Veterinary clinics juggle scheduling, patient records and follow-up across fragmented tools. Pet owners ("tutors") forget vaccines and don't know when a symptom is urgent.
KURA gives the clinic a management system, gives the tutor an app, and puts an AI layer between them.

## Architecture (high level)

```mermaid
graph LR
  Tutor["Tutor<br/>WhatsApp / app"] --> Luna["Luna<br/>Python · FastAPI"]
  AppT["Tutor app<br/>React Native"] --> Java["Tutor API<br/>Spring Boot · B2C"]
  AppC["Clinic app<br/>React Native"] --> NET["Clinic API<br/>.NET 10 · B2B"]
  Luna --> NET
  NET --> DB[("Oracle")]
  Java --> DB
  Luna --> DB
```

- **Two business APIs, split by context.** The clinic (B2B) and the tutor (B2C) are on different stacks, with different rules and different release pace. Keeping them apart stops tutor-facing changes from touching clinical and financial rules.
- **The AI is a separate service (Luna).** Triage, reminders and image classification change faster than the core and carry heavier dependencies. The vision model is opt-in at build time (`WITH_VISION=true`) so the default image stays small.
- **WhatsApp first for tutors.** A tutor can get reminders and triage without installing anything or signing up.
- **Multi-tenancy per clinic in the ORM**, with a test that fails if a new entity is not scoped to a clinic. Role-based restrictions (for example, financial routes) are locked by automated tests.
- **Delivery:** Docker Compose for the full environment, GitHub Actions CI per repository, containers deployed on Azure (Container Registry + Container Instances) during the challenge.

## Stack
.NET 10 · Java / Spring Boot · Python / FastAPI · React Native (Expo) · Oracle · MongoDB · Azure · Docker · GitHub Actions · Twilio · YOLOv8n / MobileNetV3

## What I did vs. what the team did
- **Me:** technical lead: service boundaries, cross-team integration contracts, delivery pace. I also built Luna, the AI service (91 of 95 commits in the public repo).
- **Team (Guilherme Sola, Gustavo Bosak, Clayton Alves, Nikolas Brisola):** mobile apps, database and infrastructure, QA, IoT, and parts of the APIs.

## Trade-offs and limits
- The triage is **rule-based** on purpose. In a health context it has to be explainable and predictable, and there was no labeled clinical data to train a model.
- Breed identification uses pre-trained models. It is a demo feature, not a clinical tool.
- It was not run with paying clinics, so there are no usage or revenue metrics.
