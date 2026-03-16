# 🔗 n8n Webhook to Google Sheets Pipeline

A webhook automation pipeline built with **n8n** — any webhook fires → data logs instantly to Google Sheets. Free, no-code, fully exportable workflow JSON included.

Built by **Harwinder Singh** — Operations Architect & AI Automation Engineer

---

## 🚀 What It Does
```
Any Webhook Source (form, API, app)
              ↓
     n8n catches the payload
              ↓
  Google Sheets — row appended
```

---

## 🛠️ Tech Stack

![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-orange)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-Free-green)
![Webhook](https://img.shields.io/badge/Webhook-REST-blue)
![No Code](https://img.shields.io/badge/No--Code-Automation-purple)

---

## 📸 Workflow Screenshot

![n8n Workflow](screenshots/n8n_workflow.png)

---

## ⚡ Quick Start — Import the Workflow

1. Go to **n8n.io** → sign up free
2. Click **New Workflow** → **Import from File**
3. Upload `n8n_workflow.json` from this repo
4. Connect your Google Sheets account
5. Select your spreadsheet
6. Turn workflow **Active**
7. Copy your webhook URL and start sending data!

---

## ⚙️ Setup Guide

### Step 1 — Create your Google Sheet

1. Go to **sheets.google.com** → New spreadsheet
2. Name it `Webhook Pipeline Log`
3. Add these headers in Row 1:

| A | B | C | D | E | F | G | H |
|---|---|---|---|---|---|---|---|
| Timestamp | Event Type | Source | Name | Email | Phone | Status | Notes |

---

### Step 2 — Set up n8n Workflow

**Trigger — Webhook node**
1. Create new workflow in n8n
2. Add **Webhook** node → HTTP Method: `POST`
3. Copy the webhook URL

**Action — Google Sheets node**
1. Add **Google Sheets** node
2. Operation: **Append Row**
3. Connect your Google account
4. Select spreadsheet: `Webhook Pipeline Log`
5. Map the fields:

| Sheet Column | n8n Expression |
|---|---|
| Timestamp | `{{ $json.body.timestamp }}` |
| Event Type | `{{ $json.body.event_type }}` |
| Source | `{{ $json.body.source }}` |
| Name | `{{ $json.body.data.name }}` |
| Email | `{{ $json.body.data.email }}` |
| Phone | `{{ $json.body.data.phone }}` |
| Status | `{{ $json.body.data.status }}` |
| Notes | `{{ $json.body.data.notes }}` |

---

### Step 3 — Test the Pipeline
```bash
curl -X POST YOUR_N8N_WEBHOOK_URL \
  -H "Content-Type: application/json" \
  -d '{
    "event_type": "new_lead",
    "timestamp": "2026-03-16T06:10:00Z",
    "source": "Website Form",
    "data": {
      "name": "John Smith",
      "email": "john@example.com",
      "phone": "+91-98765-43210",
      "status": "New",
      "notes": "Test lead from website"
    }
  }'
```

---

## 💡 Real World Use Cases

| Use Case | event_type | Fields |
|----------|-----------|--------|
| Website contact form | `contact_form` | name, email, message |
| Job application | `new_application` | name, position, email |
| Payment received | `payment` | name, amount, status |
| New signup | `new_signup` | name, email, plan |
| Support ticket | `support_ticket` | name, issue, priority |

> Just change the field names in the Google Sheet and re-map in n8n — the webhook structure stays the same!

---

## 📁 Project Structure
```
n8n-webhook-sheets-pipeline/
├── webhook_payload_examples/
│   └── sample_payload.json    # Example webhook payload
├── screenshots/
│   └── n8n_workflow.png       # Workflow screenshot
├── n8n_workflow.json          # Importable n8n workflow
├── schema.json                # Payload schema + Sheets mapping
├── .env.example               # Config template
└── README.md
```

---

## 👤 Author

**Harwinder Singh**
Operations Architect • Automation Engineer • AI Systems
📍 Hoshiarpur, Punjab, India
🔗 [LinkedIn](https://linkedin.com/in/harwinder-singh-16a6572a6)
📧 harwindersingh2482@gmail.com