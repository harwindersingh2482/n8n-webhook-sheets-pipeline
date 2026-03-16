# 🔗 Zapier to Google Sheets Pipeline

A webhook-driven automation pipeline that captures incoming data, normalises it, logs it to Google Sheets, and sends a Slack or email alert — built entirely with free tools.

Built by **Harwinder Singh** — Operations Architect & AI Automation Engineer

---

## 🚀 What It Does
```
Webhook Trigger (any source)
        ↓
Zapier catches the payload
        ↓
Formatter normalises the data
        ↓
Google Sheets logs the row
        ↓
Slack / Gmail sends alert
```

---

## 🛠️ Tech Stack

![Zapier](https://img.shields.io/badge/Zapier-Free-orange)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-Free-green)
![Slack](https://img.shields.io/badge/Slack-Free-purple)
![No Code](https://img.shields.io/badge/No--Code-Automation-blue)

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

### Step 2 — Create the Zap in Zapier

**Trigger — Webhooks by Zapier (Catch Hook)**
1. Go to **zapier.com** → Create Zap
2. Search **Webhooks by Zapier** → Select **Catch Hook**
3. Copy the webhook URL — this is your endpoint
4. Click **Continue**

---

**Action 1 — Formatter by Zapier (normalise timestamp)**
1. Add action → search **Formatter by Zapier**
2. Select **Date / Time**
3. Transform: **Format**
4. Input: `{{1. Query String Parameters. timestamp}}`
5. To Format: `DD/MM/YYYY HH:mm:ss`

---

**Action 2 — Google Sheets (Append Row)**
1. Add action → search **Google Sheets**
2. Event: **Create Spreadsheet Row**
3. Connect your Google account
4. Select your spreadsheet: `Webhook Pipeline Log`
5. Map the fields:

| Sheet Column | Zapier Field |
|---|---|
| Timestamp | Formatter output |
| Event Type | `{{1. event_type}}` |
| Source | `{{1. source}}` |
| Name | `{{1. data__name}}` |
| Email | `{{1. data__email}}` |
| Phone | `{{1. data__phone}}` |
| Status | `{{1. data__status}}` |
| Notes | `{{1. data__notes}}` |

---

**Action 3 — Gmail (Send Alert)**
1. Add action → search **Gmail**
2. Event: **Send Email**
3. To: your email
4. Subject: `New Webhook Event: {{1. event_type}}`
5. Body:
```
New event received!

Name: {{1. data__name}}
Email: {{1. data__email}}
Status: {{1. data__status}}
Time: {{Formatter output}}
```

---

### Step 3 — Test the Pipeline

Send a test webhook using this curl command:
```bash
curl -X POST YOUR_ZAPIER_WEBHOOK_URL \
  -H "Content-Type: application/json" \
  -d '{
    "event_type": "new_lead",
    "timestamp": "2026-03-16T06:10:00Z",
    "source": "Website Contact Form",
    "data": {
      "name": "John Smith",
      "email": "john.smith@example.com",
      "phone": "+91-98765-43210",
      "status": "New",
      "notes": "Interested in automation services"
    }
  }'
```

---

## 📁 Project Structure
```
zapier-to-sheets-pipeline/
├── webhook_payload_examples/
│   └── sample_payload.json    # Example webhook payload
├── screenshots/               # Zap setup screenshots
├── schema.json                # Payload schema + Sheets mapping
├── .env.example               # Config template
└── README.md
```

---

## 💡 Use Cases

- Lead capture from website forms
- Job application tracking
- Customer support ticket logging
- E-commerce order notifications
- Any webhook-firing service → Google Sheets

---

## 👤 Author

**Harwinder Singh**
Operations Architect • Automation Engineer • AI Systems
📍 Hoshiarpur, Punjab, India
🔗 [LinkedIn](https://linkedin.com/in/harwinder-singh-16a6572a6)
📧 harwindersingh2482@gmail.com