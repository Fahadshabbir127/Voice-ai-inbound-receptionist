# Credentials Setup Guide

This document explains every credential/account needed to run this workflow, and exactly where to get each one. No credentials are included in this repository — you create and own all your own accounts and API access.

---

## 1. Google Calendar (OAuth2)

**Used in:** `Check Calendar Availability`, `Book Appointment`

**Steps:**
1. In n8n, open the **Check Calendar Availability** or **Book Appointment** node.
2. Under Credential, click **Create New Credential**.
3. Select **Sign in with Google (OAuth2)**.
4. Log in with the Google account whose calendar you want to check/book against.
5. Grant calendar read/write permissions.
6. Once connected, this same credential can be reused across both nodes.

---

## 2. Google Sheets (OAuth2)

**Used in:** `Log Booked Appointment`, `Log Missed Booking`

**Steps:**
1. Create a new Google Sheet (see `google_sheet_schema.md` for the exact column structure).
2. In n8n, open either Sheets node → Credential → **Create New Credential** → **Sign in with Google (OAuth2)**.
3. Select the same Google account (or a different one — your choice).
4. In the node's **Document** field, select your sheet from the list.
5. In the **Sheet** field, select the correct tab (default: `Sheet1`).

---

## 3. Telegram Bot

**Used in:** `Alert - Manual Follow-up Needed`

**Steps:**
1. Open Telegram and search for **@BotFather**.
2. Send `/newbot` and follow the prompts to name your bot.
3. BotFather will give you a **Bot Token** — copy it.
4. In n8n, open the Telegram node → Credential → **Create New Credential** → paste the Bot Token.
5. To get your **Chat ID**:
   - Send any message to your new bot.
   - Visit: `https://api.telegram.org/bot<YOUR_BOT_TOKEN>/getUpdates`
   - Find the `"chat":{"id": ...}` value in the response — that's your Chat ID.
6. Paste the Chat ID into the node's **Chat ID** field.

---

## 4. Vapi.ai Account

**Used for:** the voice AI assistant that calls your n8n webhook

**Steps:**
1. Sign up at [vapi.ai](https://vapi.ai) using your business email.
2. Set a monthly spend cap under Account Settings before testing (recommended: $20).
3. Go to **Assistants → Create Assistant**.
4. Configure:
   - **First Message** — the greeting the assistant speaks
   - **System Prompt** — use `vapi_system_prompt.txt` from this repo
   - **Model** — select Google Gemini (or your preferred LLM)
   - **Voice** — any natural-sounding voice
5. Go to the **Advanced** tab → **Webhook Server** → **Server URL** → paste your n8n **Production Webhook URL** (copied from the `Incoming Call Webhook` node).
6. Go to **Phone Numbers** → create or import a number → assign it to this assistant.
7. Click **Publish**.

---

## 5. n8n Webhook URL

**Used for:** connecting Vapi to your workflow

**Steps:**
1. Open the `Incoming Call Webhook` node in your imported workflow.
2. Copy the **Production URL** (not the Test URL — Test URLs only work for a single manual call).
3. Paste this URL into the Vapi assistant's **Server URL** field (see step 4 above).
4. Make sure the n8n workflow is **Active/Published** — the Production URL will not respond otherwise.

---

## ⚠️ Security Notes

- Never commit real API keys, tokens, or OAuth credentials to this repository.
- The exported workflow JSON in `workflow/voice-ai-receptionist.json` is credential-free by design — you must reconnect all credentials after importing.
- Consider adding authentication (e.g. a header secret) to the Vapi Server URL in production to prevent unauthorized calls to your webhook.
