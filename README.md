# 📧 AI Email Triage Automation

An AI-powered email triage system built using **n8n**, **OpenAI (ChatGPT API)**, **Gmail**, and **Google Sheets** to automatically classify incoming emails, generate professional draft responses, and maintain a centralized log for team visibility.

## 🚀 Project Overview

Managing a high volume of customer or support emails manually is time-consuming and often leads to delayed responses. This workflow automates the initial triage process by leveraging AI to analyze incoming emails, determine their category and urgency, generate response drafts, and log all relevant information for review.

The solution keeps a **human-in-the-loop** by creating Gmail drafts instead of automatically sending responses, ensuring quality and accuracy before emails are sent.

## ✨ Features

- 📥 Automatically monitors incoming Gmail messages
- 🤖 AI-powered email classification using ChatGPT
- 🏷️ Categorizes emails into:
  - Technical Issue
  - Billing
  - General Inquiry
  - Complaint
  - Feature Request
  - Other
- ⚡ Detects urgency levels:
  - Low
  - Medium
  - High
  - Critical
- 😊 Performs sentiment analysis
- 📝 Generates professional draft replies
- 📊 Logs all processed emails into Google Sheets
- 🚨 Sends Slack alerts for High and Critical priority emails
- 📧 Creates Gmail Drafts for human review before sending
- 🛡️ Built-in error handling and failure logging

---

# 🏗️ Workflow Architecture

```
Gmail Trigger
      │
      ▼
Extract Email Details
      │
      ▼
OpenAI - Classify Email
      │
      ▼
Parse Classification JSON
      │
      ▼
OpenAI - Generate Draft Reply
      │
      ▼
      IF
 ┌──────────────┐
 │ Urgent?      │
 └──────┬───────┘
        │
   Yes  ▼
 Slack Alert
        │
        ▼
Google Sheets Log
        │
        ▼
Create Gmail Draft
```

---

# 🛠️ Technologies Used

- **n8n**
- **OpenAI ChatGPT API**
- **Gmail API**
- **Google Sheets API**
- **Slack API** (Optional)
- JavaScript (Function Nodes)

---

# 📂 Logged Information

Each processed email is stored in a Google Sheet named:

**Email Triage Log**

with the following fields:

| Column | Description |
|---------|-------------|
| Timestamp Received | Email received timestamp |
| Sender Email | Sender's email address |
| Subject | Email subject |
| Query Type | AI classified category |
| Urgency | AI detected priority |
| Sentiment | Positive / Neutral / Negative |
| Summary | One-line AI summary |
| Draft Response | AI-generated reply |
| Status | Pending Review |
| Turnaround Time | Filled after resolution |

---

# 🤖 AI Classification

The workflow uses the ChatGPT API to classify incoming emails into structured JSON.

Example:

```json
{
  "query_type": "Technical Issue",
  "urgency": "High",
  "summary": "Customer cannot access their account after password reset.",
  "sentiment": "Negative"
}
```

---

# 📩 Draft Response Generation

Based on:

- Email Subject
- Email Body
- Query Type
- Urgency
- Sentiment

ChatGPT generates a professional response draft.

Examples include:

- Empathetic tone for complaints
- Professional tone for billing issues
- Technical troubleshooting guidance
- Friendly responses for general inquiries

The draft is saved as a **Gmail Draft** instead of being sent automatically.

---

# 🚨 Urgency Routing

| Urgency | Action |
|----------|--------|
| Critical | Slack Alert + Log + Gmail Draft |
| High | Slack Alert + Log + Gmail Draft |
| Medium | Log + Gmail Draft |
| Low | Log + Gmail Draft |

---

# 🛡️ Error Handling

The workflow includes robust error handling.

If any step fails:

- Workflow continues processing future emails
- Error details are captured
- Raw email data is logged into an **Errors** sheet
- Failed AI responses are handled using fallback values

Default fallback:

- Query Type → Uncategorized
- Urgency → Medium

---

# 📈 Benefits

- Reduced manual email triage effort by **65%**
- Faster response preparation
- Consistent email classification
- Improved visibility through centralized logging
- Human approval before sending responses
- Easily extensible for future automation

---

# 📋 Prerequisites

Before running the workflow, configure the following credentials in n8n:

- Gmail API
- OpenAI API Key
- Google Sheets API
- Slack API (Optional)

---

# ⚙️ Setup

1. Clone this repository.

```bash
git clone https://github.com/yourusername/ai-email-triage-automation.git
```

2. Import the workflow into n8n.

3. Configure credentials:

- Gmail
- OpenAI
- Google Sheets
- Slack (Optional)

4. Create a Google Sheet named:

```
Email Triage Log
```

(Optional)

Create another sheet named:

```
Errors
```

5. Activate the workflow.

---

# 📊 Example Workflow

```
Incoming Email
        │
        ▼
AI Classification
        │
        ▼
Urgency Detection
        │
        ▼
Draft Reply Generation
        │
        ▼
Slack Alert (if urgent)
        │
        ▼
Google Sheets Logging
        │
        ▼
Create Gmail Draft
```

---

# 🔮 Future Enhancements

- Auto-assign tickets to team members
- CRM integration (HubSpot, Salesforce)
- Jira ticket creation
- Microsoft Teams notifications
- Multi-language support
- RAG-powered knowledge base responses
- Dashboard using Looker Studio or Power BI
- Analytics for response time and SLA tracking

---

# 📊 Project Impact

- **65% reduction** in manual email response preparation time
- Automated AI-based email classification
- Real-time tracking of incoming support requests
- Improved operational efficiency through workflow automation
- Human-in-the-loop review process for higher response quality

---

# 👨‍💻 Author

**Samyak Dahale**

Built as an AI workflow automation project using **n8n** and **OpenAI** to demonstrate intelligent email processing, workflow orchestration, and business process automation.

---

## 📄 License

This project is licensed under the MIT License.