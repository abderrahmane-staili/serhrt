# 🤖 AI Customer Support Agent

An AI-powered Customer Support Agent built with **n8n** to automate customer communication, answer product questions, collect customer information, and notify the business owner whenever a new order is confirmed.

The agent interacts with customers through Telegram, responds in the customer's language, retrieves product information, and manages the entire conversation automatically. Once a customer is ready to place an order, the agent collects their contact details, stores them in Google Sheets, and sends an email notification to the store owner.

---

# 🚀 Features

- 💬 Answers customer questions in multiple languages.
- 📦 Provides product information and pricing.
- 🤖 Responds naturally like a human assistant.
- 📝 Collects customer information:
  - Full Name
  - Phone Number
  - Email Address
  - Location
- 📊 Automatically stores customer data in Google Sheets.
- 📧 Sends a **"You got a new order"** email notification after an order is confirmed.
- 🧠 Uses conversation memory for a better customer experience.
- ⚡ Fully automated workflow with no manual intervention.

---

# 🛠️ Tech Stack

- n8n
- OpenAI
- Telegram Bot API
- Google Sheets
- Gmail
- AI Agent
- Memory

---

# ⚙️ Workflow

```text
Customer
    │
    ▼
Telegram Bot
    │
    ▼
AI Agent
    │
    ├── Answer product questions
    ├── Collect customer information
    ├── Use Memory
    │
    ▼
Google Sheets
    │
    ▼
Gmail
    │
    ▼
"You got a new order"
```

---

# 📌 Example Conversation

### Customer

> Hi

### AI Agent

> Hello! 👋 How can I help you today?

---

### Customer

> How much is the iPhone 16?

### AI Agent

> The iPhone 16 costs $1200. Would you like to place an order?

---

### Customer

> Yes.

### AI Agent

> Great! Please send me your:
>
> - Full Name
> - Phone Number
> - Email Address
> - Location

---

### AI Agent

- Saves the customer information to Google Sheets.
- Sends a **"You got a new order"** email notification automatically.

---

# 🎯 Use Cases

- AI Customer Support
- AI Sales Assistant
- Lead Collection
- Product Information
- Order Management
- Business Automation
- AI Automation
- Telegram Automation

---<img width="1600" height="900" alt="test" src="https://github.com/user-attachments/assets/a13b0552-444a-49c4-b5ad-3064b48a1d51" />


# 📸 Workflow Preview


---

# 📚 What I Learned

During this project, I practiced:

- Building AI Agents with n8n.
- Connecting AI with external tools.
- Prompt Engineering.
- Workflow Automation.
- Google Sheets integration.
- Gmail integration.
- Memory management.
- Telegram Bot automation.

---

# 🔮 Future Improvements

- Product recommendations based on customer needs.
- CRM integration.
- Airtable or PostgreSQL support.
- Human approval before confirming orders.
- Voice support.
- RAG for answering questions from company documents.
- Multi-Agent architecture.

---

# 📄 License

This project was created for learning, portfolio, and demonstration purposes.
```
