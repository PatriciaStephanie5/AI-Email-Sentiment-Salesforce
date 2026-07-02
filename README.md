# AI Email Sentiment → Salesforce CRM Workflow

An end-to-end n8n automation pipeline that reads incoming emails, analyzes their sentiment using OpenAI GPT-4o-mini, and automatically updates Salesforce CRM contact records with structured sentiment data — eliminating manual email review and enabling data-driven sales follow-up.

---

## The Problem

Sales and GTM teams receive dozens of inbound emails daily from prospects, leads, and existing customers. Reps have no systematic way to:

- Know the **emotional tone** of an email before responding
- **Prioritize follow-ups** based on urgency or dissatisfaction signals
- Keep **CRM records updated** with real-time communication sentiment
- **Scale email intelligence** across a growing pipeline without adding headcount

The result: negative emails go unnoticed, opportunities are missed, and CRM data stays stale — all costing revenue.

---

##  The Solution

This workflow automates the entire process end-to-end:

1. **Triggers** automatically when a new email arrives in Gmail
2. **Extracts** the email body and sender information
3. **Analyzes sentiment** using OpenAI GPT-4o-mini — classifying as positive, negative, or neutral with a confidence score and one-line summary
4. **Parses** the structured AI response using a JavaScript code node
5. **Upserts** the sentiment data directly to the matching Salesforce Contact record — creating or updating automatically

Sales reps open Salesforce and instantly see the sentiment context of every inbound email — no manual work required.

---

## Workflow Architecture

```
Gmail Trigger
     │
     ▼
Edit Fields (Set Node)
  - Extracts: email_body, sender
     │
     ▼
OpenAI — GPT-4o-mini
  - Prompt: Classify sentiment, return JSON
  - Output: { sentiment, score, summary }
     │
     ▼
Code Node (JavaScript)
  - Parses OpenAI JSON response
  - Extracts sender email from From field
  - Maps to Salesforce field naming convention
     │
     ▼
Salesforce — Create or Update Contact
  - Matches contact by Email
  - Writes: Sentiment__c, Sentiment_Score__c, Sentiment_Summary__c
```

---

## Tech Stack

| Tool | Purpose |
|---|---|
| **n8n** | Workflow orchestration |
| **Gmail API** | Email trigger and body extraction |
| **OpenAI GPT-4o-mini** | Sentiment classification via prompt engineering |
| **JavaScript (Code Node)** | JSON parsing and data transformation |
| **Salesforce CRM** | Contact record upsert via OAuth2 |

---

## Salesforce Custom Fields

The following custom fields are required on the Salesforce Contact object:

| Field API Name | Type | Description |
|---|---|---|
| `Sentiment__c` | Text | positive / negative / neutral |
| `Sentiment_Score__c` | Number | Confidence score 0.0 – 1.0 |
| `Sentiment_Summary__c` | Text Area | One-sentence AI summary of the email |

---

## OpenAI Prompt

```
Analyze the sentiment of this email. Return ONLY a raw JSON object,
no markdown, no backticks, no explanation:

{"sentiment": "positive|negative|neutral", "score": 0.0-1.0, "summary": "one sentence"}

Email: {{ email_body }}
```

---

## Business Impact

- **Eliminates manual email triage** — reps no longer read emails just to gauge tone
- **Enables priority-based follow-up** — negative sentiment emails surface automatically for urgent action
- **Enriches CRM data** in real time — every contact record reflects the latest communication sentiment
- **Scales infinitely** — handles 1 or 1,000 emails with zero additional effort
- **Reduces response time** to high-risk signals (negative sentiment from key accounts)

---

## Setup Instructions

### Prerequisites
- n8n instance (cloud or self-hosted)
- Gmail account with API access enabled
- OpenAI API key
- Salesforce Developer or Production org with a Connected App configured

### Steps

**1. Clone this repository**
```bash
git clone https://github.com/PatriciaStephanie5/ai-email-sentiment-salesforce.git
```

**2. Import the workflow into n8n**
- Open your n8n instance
- Go to Workflows → Import
- Upload `workflow.json` from this repository

**3. Configure credentials in n8n**
- Gmail: Connect via OAuth2
- OpenAI: Add your API key under Credentials
- Salesforce: Create a Connected App in Salesforce Setup → App Manager, then connect via OAuth2 using your Consumer Key and Consumer Secret

**4. Create Salesforce Custom Fields**
- Go to Setup → Object Manager → Contact → Fields & Relationships
- Create the three custom fields listed in the table above

**5. Activate the workflow**
- Click Publish in n8n
- The workflow will now trigger automatically on every new Gmail message

---

## Repository Structure

```
ai-email-sentiment-salesforce/
├── workflow.json          # n8n workflow export (import directly into n8n)
├── README.md              # This file
```

---

## Author

**Patricia Stephanie**
GTM Data & Workflow Automation Specialist
- GitHub: [@PatriciaStephanie5](https://github.com/PatriciaStephanie5)
- Stack: Clay · n8n · Make · OpenAI · Salesforce · Python · SQL · Tableau

---

## Related Projects

- [GTM Lead Scoring + Clay Export Pipeline](https://github.com/PatriciaStephanie5) — GrowthForge
- [Jobber-flow — AI Job Search Agent](https://github.com/PatriciaStephanie5/Jobber-flow) — CrewAI multi-agent pipeline
- Market Expansion Intelligence Pipeline
- Business Intelligence & Social Media Analytics Pipeline
