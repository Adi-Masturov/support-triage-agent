# Architecture Overview

## Flow Diagram

```
                    ┌─────────────────────────────────────────────────────────────┐
                    │              SUPPORT TRIAGE AI AGENT                         │
                    │                    (n8n Workflow)                            │
                    └─────────────────────────────────────────────────────────────┘

  Incoming Ticket
  (HTTP POST)
       │
       ▼
┌─────────────┐    ┌─────────────┐    ┌──────────────────┐    ┌──────────────┐
│   Webhook   │───▶│   Enrich    │───▶│  Triage LLM      │───▶│ Parse JSON   │
│  Trigger    │    │   Ticket    │    │  Chain           │    │  Output      │
│             │    │             │    │                  │    │              │
│ POST /      │    │ + ticket_id │    │ gemma2:9b        │    │ Extract &    │
│ support-    │    │ + timestamp │    │ via Ollama       │    │ validate     │
│ triage      │    │ + source    │    │ (LOCAL AI 🔒)    │    │ JSON         │
└─────────────┘    └─────────────┘    └──────────────────┘    └──────┬───────┘
                                                                      │
                                                              ┌───────▼────────┐
                                                              │ Save to Google │
                                                              │ Sheets         │
                                                              │ (Audit Log)    │
                                                              └───────┬────────┘
                                                                      │
                                                              ┌───────▼────────┐
                                                              │ Route by       │
                                                              │ Urgency        │
                                                              │ (AI Decision)  │
                                                              └──┬──────┬──┬───┘
                                                                 │      │  │
                    ┌────────────────────────────────────────────┘      │  └────────────────┐
                    │                                                    │                   │
                    ▼                                                    ▼                   ▼
        ┌───────────────────┐                              ┌────────────────┐   ┌───────────────────┐
        │ 🔴 HIGH           │                              │ 🟡 MEDIUM      │   │ 🟢 LOW             │
        │ Escalate Now      │                              │ Standard Queue │   │ Backlog Queue      │
        │                   │                              │                │   │                   │
        │ SLA: 4 hours      │                              │ SLA: 24 hours  │   │ SLA: 72 hours      │
        │ escalate: true    │                              │ escalate: false│   │ escalate: false    │
        └────────┬──────────┘                              └───────┬────────┘   └─────────┬─────────┘
                 │                                                 │                       │
                 ▼                                                 │                       │
        ┌─────────────────┐                                        │                       │
        │ 📧 Gmail Alert  │                                        │                       │
        │ HIGH Priority   │                                        │                       │
        │ Email sent to   │                                        │                       │
        │ support lead    │                                        │                       │
        └────────┬────────┘                                        │                       │
                 │                                                 │                       │
                 └─────────────────────┬───────────────────────────┘                       │
                                       │                                                   │
                                       └───────────────────────┬───────────────────────────┘
                                                               │
                                                               ▼
                                                    ┌─────────────────────┐
                                                    │  Return Triage      │
                                                    │  Result (JSON)      │
                                                    │                     │
                                                    │  HTTP 200 Response  │
                                                    └─────────────────────┘
```

## AI Output Schema

```json
{
  "category": "bug | billing | feature_request | account_access | general_inquiry",
  "urgency": "high | medium | low",
  "summary": "1-2 sentence summary of the issue",
  "suggested_response": "Ready-to-send professional reply draft",
  "assigned_team": "engineering | billing | sales | support",
  "confidence_score": 0.97
}
```

## Urgency Rules

| Level  | SLA    | Triggers                                          | Action           |
|--------|--------|---------------------------------------------------|------------------|
| HIGH   | 4h     | Production down, data loss, security breach        | Escalate + Email |
| MEDIUM | 24h    | Feature broken with workaround, config issues      | Queue            |
| LOW    | 72h    | How-to questions, feature requests, cosmetic bugs  | Backlog          |

## Tech Stack

| Component      | Technology              | Why                              |
|----------------|-------------------------|----------------------------------|
| Orchestration  | n8n (self-hosted)       | Visual workflow, easy to demo    |
| AI Model       | gemma2:9b via Ollama    | Free, local, no API costs        |
| Logging        | Google Sheets           | Non-technical teams can view     |
| Alerting       | Gmail                   | Universal, no Slack setup needed |
| Trigger        | Webhook (HTTP POST)     | Integrates with any system       |
