# 🎙️ Voice AI Inbound Receptionist

**Project 9 of 20 — BrainTech AI Automation Portfolio**

An autonomous voice AI receptionist that answers inbound phone calls, collects appointment details from callers in natural conversation, checks real-time calendar availability, books appointments automatically when possible, and alerts the team for manual follow-up when a slot is unavailable.

---

## 📌 What This System Does

1. A caller dials a business phone number connected to a Vapi.ai voice assistant.
2. The AI assistant has a natural conversation with the caller — greeting them, asking what they need, and collecting: full name, callback phone number, appointment type/reason, and preferred date & time.
3. The collected details are sent to an n8n workflow via webhook.
4. n8n checks Google Calendar to see if the requested time slot is free.
5. **If available:** the appointment is booked automatically on the calendar, logged to Google Sheets with status `Booked`, and a confirmation message is sent back to the caller through the voice assistant.
6. **If unavailable:** the request is logged to Google Sheets with status `Slot Unavailable - Needs Follow-up`, a Telegram alert is sent to the team for manual scheduling, and the caller is informed that someone will follow up shortly.

No human intervention is required for the initial call — only for edge cases the system flags.

---

## 🛠️ Tech Stack

| Component | Tool |
|---|---|
| Voice AI / Telephony | [Vapi.ai](https://vapi.ai) |
| Workflow Orchestration | [n8n](https://n8n.io) (cloud or self-hosted) |
| Calendar & Booking | Google Calendar API |
| Data Logging | Google Sheets |
| Team Alerts | Telegram Bot API |
| LLM (Voice Assistant Brain) | Google Gemini (via Vapi's model integration) |

---

## 🧩 Workflow Architecture

```
Incoming Call (Vapi.ai)
        │
        ▼
Incoming Call Webhook (n8n)
        │
        ▼
Extract Call Data (Code node — parses Vapi payload)
        │
        ▼
Check Calendar Availability (Google Calendar)
        │
        ▼
   Is Slot Available? (IF node)
     ┌──────┴──────┐
   TRUE           FALSE
     │               │
     ▼               ▼
Book Appointment   Log Missed Booking (Sheets)
     │               │
     ▼               ▼
Log Booked         Alert - Manual Follow-up
Appointment           (Telegram)
(Sheets)              │
     │                 │
     ▼               ▼
Send Response to Voice AI (Respond to Webhook)
```

---

## 📁 Repository Structure

```
voice-ai-inbound-receptionist/
├── README.md                          ← you are here
├── LICENSE
├── .gitignore
├── workflow/
│   └── voice-ai-receptionist.json     ← credential-free n8n workflow export
└── docs/
    ├── CREDENTIALS_SETUP.md           ← step-by-step credentials guide
    ├── vapi_system_prompt.txt         ← Vapi assistant system prompt
    └── google_sheet_schema.md         ← Google Sheets column structure
```

---

## 🚀 Quick Start

1. **Import the workflow** — In n8n, go to *Workflows → Import from File* and select `workflow/voice-ai-receptionist.json`.
2. **Add your credentials** — Follow `docs/CREDENTIALS_SETUP.md` for exact steps (Google Calendar, Google Sheets, Telegram).
3. **Set up your Google Sheet** — Use the column structure in `docs/google_sheet_schema.md`.
4. **Create your Vapi.ai assistant** — Use the system prompt in `docs/vapi_system_prompt.txt` and set the assistant's Server URL to your n8n webhook's **Production URL**.
5. **Activate the n8n workflow** and **Publish** the Vapi assistant.
6. **Test end-to-end** by calling the assigned phone number.

---

## ⚠️ Important Notes

- This workflow uses `+05:00` (Asia/Karachi / PKT) as the fixed timezone offset for calendar checks. If deploying for a client in a different timezone, update the offset in the **Check Calendar Availability** and **Book Appointment** nodes.
- `Row_Number` is used as a stable unique key (generated via `$now.toMillis()`) for every logged row — this is a consistent pattern across all BrainTech AI automation projects.
- No API keys or credentials are included in this repository. See `docs/CREDENTIALS_SETUP.md` to configure your own.

---

## 💼 About This Project

This is Project 9 of a 20-project AI automation portfolio built by **BrainTech AI**, showcasing practical, deployable automation systems for real businesses — not demos. Ideal use cases: real estate offices, clinics, salons, and any service business where missed calls mean missed revenue.

---

## 📄 License

MIT License — see [LICENSE](./LICENSE) for details.
