# 📧 Gmail AI Lead Manager — n8n + Gemini + Google Sheets

An AI-powered email automation built with **n8n** that reads every incoming email, classifies it with **Google Gemini**, logs leads and support requests to **Google Sheets**, writes a professional reply draft, and sends an instant alert for new leads.

> **Human-in-the-loop:** the AI drafts every reply — you just review and hit **Send**. No embarrassing auto-replies.

![Workflow](screenshots/workflow.png)

🎥 **Demo video:** [Watch on Loom](ADD-YOUR-LOOM-LINK-HERE)

---

## 🚀 The Problem

Small businesses, agencies and clinics receive dozens of emails every day. Leads get buried under newsletters and spam, replies are delayed, and nothing is tracked.

## ✅ The Solution

This workflow turns a messy inbox into an organized system — automatically:

| Step | What happens |
|---|---|
| 1. **Gmail Trigger** | Checks the inbox for new emails every minute |
| 2. **AI Classification** | Gemini sorts each email into **Lead**, **Support** or **Billing** |
| 3. **Gmail Labels** | The matching label is applied in the inbox |
| 4. **Google Sheets** | Leads and support tickets are logged (date, sender, subject, summary) |
| 5. **AI Reply Draft** | Gemini writes a polite reply asking about budget and timeline, saved as a Gmail draft in the same thread |
| 6. **Lead Alert** | An instant 🔥 email notification for every new lead |
| 7. **Error Alert** | A separate workflow emails you if any step fails |

---

## ✨ Features

- 🤖 AI email classification with Google Gemini (Flash-Lite)
- 🏷️ Automatic Gmail labels
- 📊 Leads and support tickets logged to separate Google Sheets tabs
- ✍️ AI-written reply drafts in the original email thread
- 🔔 Instant lead alerts by email
- ⚠️ Error monitoring workflow with failed node and error details
- 🔁 Loop protection (ignores the workflow's own emails with `-from:me`)

---

## 🛠️ Tech Stack

- **n8n** (self-hosted with Docker)
- **Google Gemini API** — Text Classifier + Basic LLM Chain
- **Gmail API** — trigger, labels, drafts, alerts
- **Google Sheets API** — lead and support logging

---

## 📁 Files

| File | Description |
|---|---|
| `gmail-ai-lead-manager.json` | Main workflow |
| `error-alert.json` | Error monitoring workflow |
| `screenshots/` | Workflow, Google Sheet and email screenshots |

---

## ⚙️ Setup

1. **Run n8n with Docker**
   ```bash
   docker volume create n8n_data
   docker run -d --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n -e GENERIC_TIMEZONE=Asia/Karachi --restart unless-stopped docker.n8n.io/n8nio/n8n:latest
   ```
2. Open `http://localhost:5678` and import both JSON files (**⋯ → Import JSON**).
3. **Add credentials**
   - **Gmail OAuth2** and **Google Sheets OAuth2** (Google Cloud Console → enable Gmail, Sheets and Drive APIs → OAuth client → redirect URI `http://localhost:5678/rest/oauth2-credential/callback`)
   - **Google Gemini API key** from [Google AI Studio](https://aistudio.google.com)
4. **Create a Google Sheet** with two tabs, `Leads` and `Support`, each with these headers:
   `Date | From | Subject | Category | Summary`
5. **Create Gmail labels:** `Lead`, `Support`, `Billing`
6. Select your sheet and labels in the nodes, set the alert email address, and link **Error Alert** in the main workflow's **Settings → Error Workflow**.
7. Click **Publish** — done!

---

## 📸 Screenshots

| Google Sheet (Leads) | AI Reply Draft | Lead Alert |
|---|---|---|
| ![Sheet](screenshots/sheet.png) | ![Draft](screenshots/draft.png) | ![Alert](screenshots/alert.png) |

---

## 🔮 Future Improvements

- WhatsApp / Slack alerts
- CRM integration (HubSpot / Airtable)
- Extract data from attachments (invoices, CVs)
- Priority scoring for leads

---

## 👨‍💻 Author

**Sohail Naveed** — AI Automation & ML Developer
n8n · Python · Machine Learning · FastAPI · React

🔗 [GitHub](https://github.com/neosuhail) · [Contra](https://contra.com/sohail_naveed_djyzlnr4) · [LinkedIn](https://www.linkedin.com/in/sohail-naveed-19b7b225)
or email me at sohailnaveed76@gmail.com
💼 *Need this automation for your business? Feel free to reach out.*
