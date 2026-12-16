# WhatsApp lead-triage agent for a real-estate firm

**Client:** a real-estate consultancy (I also delivered its landing page) · **Role:** independent consultant, sole developer
**Status:** built, in commercial validation for deployment. **Not in production.**

## Problem
Leads arrive on WhatsApp at any hour, often as voice notes, and most are incomplete ("is it still available?").
The broker loses time qualifying them by hand, and hot leads cool off waiting.

## Flow

```mermaid
graph LR
  W["WhatsApp<br/>Evolution API"] --> F{"valid?<br/>audio?"}
  F -->|audio| T["Whisper<br/>(Groq)"]
  F -->|text| A
  T --> A["LLM agent<br/>per-session memory"]
  A --> C{"lead<br/>complete?"}
  C -->|no| R["Reply and<br/>keep asking"]
  C -->|yes| S["Log lead"] --> N["Notify broker"]
```

## Decisions
- **n8n instead of a custom backend.** The open question is commercial ("does this bring better leads?"), not technical. A visual flow is faster to validate and change, and code can come later if it does.
- **Voice notes are first-class.** Many leads only send audio. Transcription happens before the agent, so the agent always reasons over text.
- **Memory per WhatsApp session,** so the agent asks only for what is missing and doesn't repeat questions.
- **Explicit "lead complete" rule.** The broker is notified only when the minimum data exists, not on every message.
- **Secrets in environment variables,** never in the workflow file.

## Stack
n8n · Evolution API · Groq (LLM + Whisper) · Google Sheets as the lead log

## Limits
- Not deployed. There is no conversion or response-time data.
- Google Sheets is a lightweight lead log for validation, not a database.
