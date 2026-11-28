# 🍱 Omni Food Service – Student AI Agent

An AI-powered Telegram food ordering assistant built using **n8n, Google Gemini, PostgreSQL, and REST APIs**.

The agent allows students to interact with Omni Food Service through Telegram, explore the daily menu, check live shop status, place Cash on Delivery (COD) orders, and submit feedback.

## ✨ Features

- **AI-Powered Chat:** Understands and responds to student messages using Google Gemini.
- **Live Menu:** Retrieves actual food items, prices, and availability from the backend.
- **Shop Status Check:** Verifies whether the shop is OPEN or CLOSED before handling shop-related requests.
- **Food Ordering:** Supports conversational ordering and Cash on Delivery.
- **Order Verification:** Confirms orders only after successful backend responses.
- **Student Registration:** Stores Telegram student IDs in PostgreSQL.
- **Conversation Memory:** Maintains individual student conversation context.
- **Owner Notifications:** Forwards important complaints and suggestions to the shop owner.

## 🛠️ Tech Stack

- n8n – Workflow automation
- Google Gemini – AI language model
- Telegram Bot API – Student interface
- PostgreSQL – Student registration
- REST API – Menu, shop status and order management
- JavaScript – Workflow logic

## 🏗️ Workflow Architecture

```mermaid
flowchart TD
    A[Student Telegram Bot] --> B[Telegram Trigger]
    B --> C[Prepare Student Input]
    C --> D[PostgreSQL Registration]
    D --> E[Student AI Agent]

    F[Google Gemini] --> E
    G[Session Memory] --> E

    E --> H[Shop Status API]
    E --> I[Today's Menu API]
    E --> J[COD Order API]
    E --> K[Owner Notification]

    E --> L[Telegram Reply]
    L --> A
```

## 🔄 AI Agent Tools

| Tool | Purpose |
|---|---|
| `Check_Shop_Status` | Checks the current shop status |
| `Get_Todays_Menu` | Retrieves today's food menu |
| `Create COD Order` | Creates confirmed COD orders |
| `Notify_Owner` | Sends important student feedback to the owner |

## 🔒 Shop Status & Order Safety

- The agent checks live shop status before responding to shop-related queries.
- If the shop is CLOSED, students are informed that new orders are unavailable.
- If shop status cannot be verified, order creation is blocked.
- Shop status is checked again immediately before order submission.
- Orders are confirmed only after successful backend verification.

## ⚙️ Setup

### Prerequisites

- Running n8n instance
- Telegram Bot
- Google Gemini API key
- PostgreSQL database
- Omni Food Service backend API

### Installation

1. Clone this repository:

   ```bash
   git clone https://github.com/YOUR_USERNAME/Omni-Food-Student-AI-Agent.git
   ```

2. Open your n8n instance.
3. Import `workflows/student-agent.json`.
4. Configure Telegram, Google Gemini and PostgreSQL credentials.
5. Configure the owner notification bot token and chat ID securely in n8n.
6. Set up the PostgreSQL student registration table.
7. Verify backend API URLs and test the workflow.
8. Activate the workflow.

## 🔌 Backend API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/shop/status` | Live shop status |
| GET | `/api/menu/today` | Today's menu |
| POST | `/api/orders` | Create COD order |

## 🔐 Security

- Never upload API keys, bot tokens or database passwords.
- Do not expose private Telegram Chat IDs.
- Use n8n credentials to manage sensitive information.
- Keep private configuration outside the GitHub repository.

## 📌 Project Scope

This repository contains only the **Student AI Agent** component of Omni Food Service. The Owner AI Agent and other automation workflows are maintained separately.

## 📄 License

MIT License
