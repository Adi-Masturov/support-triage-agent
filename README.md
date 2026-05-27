# 🤖 Support Triage AI Agent

> An intelligent support ticket triage system built with **n8n** + **local AI (Ollama/gemma2:9b)** that automatically classifies, prioritizes, and routes incoming support tickets — with zero AI API costs.

![n8n](https://img.shields.io/badge/n8n-workflow-orange?logo=n8n)
![Ollama](https://img.shields.io/badge/AI-Ollama%20gemma2:9b-blueviolet)
![Google Sheets](https://img.shields.io/badge/log-Google%20Sheets-green?logo=googlesheets)
![Gmail](https://img.shields.io/badge/alert-Gmail-red?logo=gmail)
![License](https://img.shields.io/badge/license-MIT-blue)

---

## 🎯 What It Does

When a support ticket arrives via webhook, the AI agent:

1. **Enriches** the ticket with a unique ID and timestamp
2. **Analyzes** the content using a local LLM (no API key, no cost)
3. **Classifies** into category, urgency, and assigns to the right team
4. **Drafts** a professional suggested response
5. **Logs** everything to Google Sheets for audit trail
6. **Routes** by urgency — HIGH tickets trigger an immediate Gmail alert
7. **Responds** with structured JSON in real-time

All of this happens in **under 10 seconds**, fully automated, 24/7.

---

## 🏗️ Architecture

```
  HTTP POST /webhook/support-triage
           │
           ▼
  ┌─────────────────┐
  │  Enrich Ticket  │  ← Adds ticket_id (TKT-{timestamp}), received_at
  └────────┬────────┘
           │
           ▼
  ┌─────────────────┐
  │ Triage LLM Chain│  ← gemma2:9b via Ollama (runs 100% locally 🔒)
  └────────┬────────┘
           │
           ▼
  ┌─────────────────┐
  │ Parse JSON      │  ← Extracts structured AI output
  └────────┬────────┘
           │
           ├──▶ 📊 Google Sheets (audit log)
           │
           ▼
  ┌─────────────────┐
  │ Route by Urgency│
  └──┬─────┬─────┬──┘
     │     │     │
     ▼     ▼     ▼
  🔴 HIGH  🟡 MED  🟢 LOW
  4h SLA   24h    72h
     │
     ▼
  📧 Gmail Alert → Support Lead
```

---

## 🧠 AI Output Schema

Each ticket is analyzed and returns:

```json
{
  "category": "bug | billing | feature_request | account_access | general_inquiry",
  "urgency": "high | medium | low",
  "summary": "Production database is down, affecting all users.",
  "suggested_response": "We are treating this as our highest priority...",
  "assigned_team": "engineering | billing | sales | support",
  "confidence_score": 0.97
}
```

---

## 🚀 Demo

### Input (HTTP POST)
```bash
curl -X POST http://localhost:5678/webhook/support-triage \
  -H "Content-Type: application/json" \
  -d '{
    "from_email": "john@acmecorp.com",
    "subject": "Production database is down",
    "message": "Our entire production database has been unreachable for 30 minutes. All users affected. Losing revenue."
  }'
```

### Output
```json
{
  "ticket_id": "TKT-1748389200000",
  "output": {
    "category": "bug",
    "urgency": "high",
    "summary": "Production database is down, affecting all users and causing revenue loss.",
    "suggested_response": "We are aware of the production database outage and treating this as our highest priority. Our engineering team has been paged and is actively investigating. Updates every 30 minutes.",
    "assigned_team": "engineering",
    "confidence_score": 0.97
  },
  "sla_hours": 4,
  "escalate": true,
  "priority_label": "HIGH PRIORITY",
  "triage_status": "escalated"
}
```

> 🔴 **HIGH tickets also trigger an immediate Gmail alert** to the support lead with the full context and suggested response.

---

## 📊 Triage Logic

| Urgency | SLA    | Condition                                        | Action              |
|---------|--------|--------------------------------------------------|---------------------|
| 🔴 HIGH  | 4h     | Production down, data loss, security breach      | Escalate + Email    |
| 🟡 MEDIUM| 24h    | Feature broken (workaround exists), config issue | Standard queue      |
| 🟢 LOW   | 72h    | How-to questions, feature requests               | Backlog             |

---

## 🛠️ Tech Stack

| Layer         | Technology           | Notes                          |
|---------------|----------------------|--------------------------------|
| Orchestration | **n8n** (self-hosted)| Visual, no-code workflow       |
| AI Engine     | **Ollama + gemma2:9b**| Runs locally — $0 AI costs    |
| Storage       | **Google Sheets**    | Live audit log, shareable      |
| Alerting      | **Gmail**            | Instant high-priority alerts   |
| Trigger       | **Webhook**          | Integrates with any helpdesk   |

---

## ⚡ Quick Start

### Prerequisites

- [n8n](https://docs.n8n.io/getting-started/installation/) (self-hosted)
- [Ollama](https://ollama.ai/) with `gemma2:9b` model
- Google account (for Sheets + Gmail)

### 1. Install Ollama model

```bash
ollama pull gemma2:9b
```

### 2. Import the workflow

In n8n: **Workflows → Import** → upload `workflow.json`

### 3. Configure credentials

| Node                  | Credential Type         |
|-----------------------|------------------------|
| Ollama Chat Model     | Ollama API (localhost) |
| Save Ticket to Triage Log | Google Sheets OAuth2 |
| Gmail - HIGH Priority Alert | Gmail OAuth2      |

### 4. Set up Google Sheet

Create a Google Sheet with a tab named **"Triage Log"** and these headers:

```
Ticket ID | Received At | From Email | Subject | Category | Urgency | Summary | Assigned Team | Confidence
```

> 📎 A pre-formatted template is included: [`triage-log-template.xlsx`](./triage-log-template.xlsx)

### 5. Update the workflow

- Replace `YOUR_GOOGLE_SHEET_ID` in the Google Sheets node
- Replace `YOUR_EMAIL@gmail.com` in the Gmail node

### 6. Activate and test

```bash
curl -X POST http://localhost:5678/webhook/support-triage \
  -H "Content-Type: application/json" \
  -d @examples/high-priority.json
```

---

## 📁 Project Structure

```
support-triage-agent/
├── workflow.json              # n8n workflow (import this)
├── triage-log-template.xlsx   # Google Sheets template
├── .env.example               # Environment configuration reference
├── examples/
│   ├── high-priority.json     # Sample HIGH urgency ticket + expected output
│   ├── medium-priority.json   # Sample MEDIUM urgency ticket + expected output
│   └── low-priority.json      # Sample LOW urgency ticket + expected output
└── docs/
    └── architecture.md        # Detailed architecture diagram
```

---

## 🔧 Customization

### Add more urgency tiers
Edit the **Route by Urgency** switch node expression and add new Set nodes for each tier.

### Connect to a real helpdesk
Replace the webhook trigger with a **Zendesk**, **Freshdesk**, or **Intercom** trigger node — same AI logic applies.

### Swap the AI model
Change `gemma2:9b` to any Ollama model. Larger models = better accuracy.
```
ollama pull llama3.1:8b   # Better instruction following
ollama pull mistral:7b    # Faster responses
```

### Add Slack notifications
Replace the Gmail node with a Slack node pointing to `#support-urgent`.

---

## 💡 How This Was Built

This project was built as part of an AI automation portfolio, demonstrating skills from the **Complete n8n Course**:

- **Section 4** — Webhook triggers and HTTP response nodes
- **Section 7** — LangChain LLM chains with local Ollama models
- **Section 9** — Google Sheets integration for audit logging
- **Section 11** — Switch nodes for conditional routing
- **Section 13** — Gmail integration for real-time alerting

The key insight: combining **n8n's visual workflow engine** with a **local LLM** creates a production-grade automation that costs $0 in AI API fees and keeps all data private.

---

## 📄 License

MIT — feel free to use, modify, and extend.

---

*Built with ❤️ using n8n + Ollama | Part of the AI Automation Portfolio*
