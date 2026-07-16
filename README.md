# AI-Powered-Business-Lead-to-CRM-Automation-n8n-
An end-to-end business process automation that captures a new sales lead, classifies it using AI, logs it into a real CRM, and triggers a personalized follow-up — all built using 100% free tools.

🎥 Demo : https://youtu.be/DfQWAq24VAg?si=iLmvXnnbC6l56Vl8

## ⚙️ What This Workflow Does

1. **Lead Intake** — A prospect fills out a Google Form with their name, email, business type, business name, budget, timeline, and a short description of their need.
2. **Data Cleaning** — An Edit Fields node normalizes and renames raw form field names into clean, usable keys.
3. **AI Classification** — A Google Gemini-powered AI Agent reads the budget, timeline, and description together to classify the lead as **Hot 🔥** or **Cold ❄️**, and drafts a personalized follow-up email.
4. **Safe Parsing** — A Code node parses the AI's JSON response safely, with a fallback in case of malformed output.
5. **CRM Logging** — The lead is automatically created as a **Contact** in HubSpot, and a linked **Deal** is created in the sales pipeline.
6. **Instant Notification** — A Telegram message alerts the team the moment a new lead comes in, including its classification and reasoning.
7. **Conditional Follow-Up**:
   - **Hot leads** → get an immediate, AI-personalized follow-up email via Gmail.
   - **Cold leads** → are routed through a Wait node for a delayed, lower-pressure nurture email.

---

## 🧱 Architecture

```
Google Form (Trigger)
      │
      ▼
Edit Fields (clean + normalize data)
      │
      ▼
AI Agent (Gemini) → classifies hot/cold + drafts follow-up email
      │
      ▼
Code Node (safely parses AI's JSON output)
      │
      ▼
Merge Node (recombines AI output with original lead data)
      │
      ▼
HubSpot — Create/Update Contact
      │
      ▼
HubSpot — Create Deal (linked to Contact)
      │
      ▼
Telegram Notification
      │
      ▼
IF Node (category == "hot"?)
      │
   ┌──┴───┐
   ▼      ▼
 Gmail   Wait Node → Gmail
(hot,   (cold, delayed
immediate)  nurture email)
```

---

## 🛠️ Tech Stack (100% Free Tier)

| Layer | Tool | Notes |
|---|---|---|
| Automation engine | [n8n](https://n8n.io) | Self-hosted, free forever |
| Lead intake | Google Forms | Free, no submission limits |
| AI classification | Google Gemini | Free-tier API |
| CRM | HubSpot | Free CRM, free API access via Private App |
| Notifications | Telegram Bot API | Fully free, no rate-limit friction |
| Email | Gmail (OAuth2) | Free, no per-email cost |

---

## 🧠 Why AI Classification Instead of Simple Rules?

Rather than a rigid if/else on budget or timeline alone, the AI Agent weighs **three signals together** — budget, timeline, and the free-text description — and explains its reasoning for every lead. This mirrors how a real sales rep triages incoming leads, and produces a `reason` field for every classification, making the system's decisions auditable rather than a black box.

---

## 📋 Sample AI Output

```json
{
  "category": "hot",
  "lead_type": "CRM and sales automation",
  "reason": "The lead has a strong budget (20k to 50k), an urgent timeline of 1 to 3 months, and a high-urgency description seeking specific AI solutions for sales and customer management.",
  "follow_up_email": "Hi Dhruv, I saw that Anruv Enterprises is looking for urgent AI assistance..."
}
```

---

## 🚧 Planned Enhancements

- **Error handling layer** — a dedicated error-trigger workflow that logs any node failure to a Google Sheet and sends an instant Telegram alert, with retry-on-fail enabled on all API-calling nodes. *(Coming soon — not yet implemented in this version.)*
- Custom HubSpot deal stages mapped directly to hot/cold classification.
- A lightweight dashboard (Looker Studio) summarizing lead volume and classification breakdown.

---

## 📌 Key Takeaways / Skills Demonstrated

- Multi-system API orchestration (Forms → AI → CRM → Messaging → Email)
- Prompting an LLM for structured, parseable JSON output
- Defensive coding (safe JSON parsing with fallbacks)
- Conditional workflow branching based on AI-driven decisions
- Building with zero-cost tools without sacrificing real-world CRM integration

---

## 🙋 About This Project

Built as a portfolio project to demonstrate practical automation/workflow engineering skills using n8n — showing that production-style business automation doesn't require paid infrastructure to build or demo.
