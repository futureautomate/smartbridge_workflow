# SmartBridge 🧠🔗  
AI-Powered Multi-Channel Support → Jira Automation (n8n Workflow)

SmartBridge is an **AI-powered n8n workflow** that converts support requests coming from **Gmail, Telegram, and ElevenLabs Voice Agents** into **structured Jira Service Requests**, with strict validation, intelligent follow-ups, and automated confirmations.

This workflow is designed to keep Jira clean, reduce human triage, and make **voice, chat, and email** first-class support channels.

> This is **Workflow #1** in the **“50 n8n Workflows”** series.

---

## ✨ Features

- 📧 Gmail support intake (unread emails)
- 💬 Telegram chat support
- 🎙️ ElevenLabs Voice Agent → n8n integration
- 🤖 LLM-based input validation (JSON-only, no hallucinations)
- 🧾 Automatic Jira Service Request creation
- 🔁 Intelligent follow-ups for missing information
- 📬 Channel-aware confirmations (email / Telegram / voice agent)
- ✅ Auto mark Gmail threads as read
- 🏗️ Fully self-hostable using n8n

---

## 🔄 Supported Input Channels

| Channel | Purpose |
|------|-------|
| Gmail | Email-based support requests |
| Telegram | Chat-based user support |
| ElevenLabs Voice Agent | Voice → structured ticket intake |
| Webhook | Entry point for ElevenLabs agent server |

---

## 🧠 AI Validation Logic

The workflow uses an LLM **strictly as a validator**, not a decision maker.

For every incoming request, the LLM:
- Extracts:
  - `name`
  - `issue_description`
  - `email` (mandatory)
- Returns **JSON only**
- Marks input as:
  - `valid: true` → ticket creation
  - `valid: false` → request missing fields in one concise message

This prevents:
- Partial tickets
- Free-text hallucinations
- Manual back-and-forth

---

## 🛠️ Workflow Architecture

### 1️⃣ Trigger Layer
- Gmail Trigger (polls unread emails)
- Telegram Trigger
- Webhook Trigger (ElevenLabs agent server)

### 2️⃣ AI Processing Layer
- Gemini LLM nodes for:
  - Email validation
  - Telegram validation
- JSON parsing via Code nodes

### 3️⃣ Conditional Logic
- If input is valid → create Jira ticket
- If input is invalid → respond via same channel

### 4️⃣ Ticket Creation
- Jira Service Request creation
- Structured summary and description
- Reporter details included

### 5️⃣ Final Responses
- Gmail reply (success / missing info)
- Telegram message (success / missing info)
- Webhook response for voice agents
- Gmail threads auto-marked as read

---

## 🧩 Tech Stack

- **n8n** (self-hosted)
- **ElevenLabs Voice Agents**
- **Google Gemini (LLM validation)**
- **Gmail API**
- **Telegram Bot API**
- **Jira Cloud**
- JavaScript (n8n Code nodes)

---

## 🚀 Use Cases

- Internal IT / DevOps support
- Voice-first helpdesk systems
- AI voice agents → ticket pipelines
- Startup or SMB customer support
- Unified intake without heavy helpdesk tools

---

## 📦 Installation & Usage

1. Import the workflow JSON into n8n
2. Configure credentials:
   - Gmail OAuth
   - Telegram Bot
   - Google Gemini API
   - Jira Cloud
3. Connect ElevenLabs agent server to the webhook URL
4. Activate the workflow
5. Start receiving tickets automatically 🎉

---

## 🔐 Security Notes

- No credentials are hardcoded
- LLM responses are parsed and validated before use
- Email format is validated in post-processing
- Designed for self-hosted environments

---

## 📈 Roadmap (Workflow Series)

This is **Workflow 1 / 50**.

Upcoming workflows include:
- Voice-only AI agents
- RAG-based support systems
- Multi-agent orchestration
- Alerting & monitoring automations
- CRM and SaaS workflows

---

## 🤝 Contributing

Ideas, improvements, and feedback are welcome.  
Feel free to fork, adapt, or build on top of SmartBridge.

---

## 🙌 Author

Built as part of the **50 n8n Workflows** series by Future Automation.  
If you’re interested in AI automation, voice agents, or production-ready workflows — stay tuned 🚀
