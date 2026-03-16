# 🔗 Zapier to Google Sheets Pipeline

A clean 2-step webhook automation pipeline — any webhook fires → data logs instantly to Google Sheets. Built entirely with free tools, zero code.

Built by **Harwinder Singh** — Operations Architect & AI Automation Engineer

---

## 🚀 What It Does
```
Webhook Trigger (any source)
        ↓
Zapier catches the payload (Step 1)
        ↓
Google Sheets logs the row (Step 2)
```

---

## 🛠️ Tech Stack

![Zapier](https://img.shields.io/badge/Zapier-Free-orange)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-Free-green)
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

### Step 2 — Create the 2-Step Zap

**Trigger — Webhooks by Zapier (Catch Hook)**
1. Go to **zapier.com** → Create Zap
2. Search **Webhooks by Zapier** → Select **Catch Hook**
3. Copy the webhook URL — this is your endpoint
4. Click **Test Trigger** — send a test payload first

**Action — Google Sheets (Create Spreadsheet Row)**
1. Add action → search **Google Sheets**
2. Event: **Create Spreadsheet Row**
3. Connect your Google account
4. Select spreadsheet: `Webhook Pipeline Log`
5. Map the fields:

| Sheet Column | Zapier Field |
|---|---|
| Timestamp | `{{zap_meta_human_now}}` |
| Event Type | `{{event_type}}` |
| Source | `{{source}}` |
| Name | `{{data__name}}` |
| Email | `{{data__email}}` |
| Phone | `{{data__phone}}` |
| Status | `{{data__status}}` |
| Notes | `{{data__notes}}` |

6. Click **Test Action** → check your Google Sheet
7. Turn Zap **ON**

---

## 🧪 Test the Pipeline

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
- Any webhook source → Google Sheets instantly

---

## 👤 Author

**Harwinder Singh**
Operations Architect • Automation Engineer • AI Systems
📍 Hoshiarpur, Punjab, India
🔗 [LinkedIn](https://linkedin.com/in/harwinder-singh-16a6572a6)
📧 harwindersingh2482@gmail.com