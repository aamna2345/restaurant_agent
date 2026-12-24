# 🍽️ Saffron Courtyard: AI Restaurant Agent

A chat assistant for a fictional family restaurant in Clifton, Karachi. It answers menu questions, takes delivery orders, books tables and records complaints.

The language model handles the conversation. **Python code enforces the business rules**, so prices, delivery limits, table clashes and order confirmation do not depend on the model behaving well.

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Pydantic AI](https://img.shields.io/badge/Pydantic%20AI-2.84.0-e92063)
![Streamlit](https://img.shields.io/badge/Streamlit-1.69.0-ff4b4b)
![Groq](https://img.shields.io/badge/Groq-gpt--oss--120b-f55036)

> All restaurant details are fictional. Use made-up customer data only.

---

## 📑 Contents

- [Features](#-features)
- [Tech stack](#-tech-stack)
- [Architecture](#-architecture)
- [Project structure](#-project-structure)
- [Getting started](#-getting-started)
- [Example prompts](#-example-prompts)
- [Business rules](#-business-rules)
- [Safety design](#-safety-design)
- [Testing](#-testing)
- [Known limitations](#-known-limitations)
- [Screenshots](#-screenshots)

---

## ✨ Features

| Feature | What it does |
|---|---|
| 💬 Menu and FAQ | Answers from a single knowledge base: menu, prices, allergens, hours, parking |
| 🛵 Delivery orders | Validates items and area, adds the delivery fee, saves only after the customer confirms |
| 🪑 Table booking | Assigns the smallest free table that fits and suggests other times if full |
| 📝 Complaints | Records a complaint against a valid Order ID placed in the last 24 hours |
| 🌐 Language | Instructed to reply in the customer's language |
| 🆔 Tracking | Shows Order, Reservation and Complaint IDs in the sidebar |

## 🧰 Tech stack

| Layer | Tool |
|---|---|
| Agent framework | Pydantic AI |
| Model | `openai/gpt-oss-120b` on Groq |
| Interface | Streamlit |
| Storage | CSV files |
| Public demo link | Cloudflare Tunnel (from Google Colab) |

## 🏗️ Architecture

```mermaid
flowchart LR
    U[Customer] --> UI[Streamlit UI]
    UI --> A[Pydantic AI agent]
    A <--> M[Groq model]
    KB[knowledge_base.md] --> A
    KB --> R[services.py rules]
    A --> T[Agent tools]
    T --> R
    R <--> C[(CSV files)]
```

### Agent tools

| Tool | Purpose | Saves data? |
|---|---|---|
| `prepare_order` | Validates and prices an order draft | No |
| `confirm_order` | Saves the draft after a later "yes" | Yes |
| `book_table` | Checks availability and books a table | Yes |
| `record_complaint` | Logs a complaint for an existing order | Yes |

### How an order works

```mermaid
sequenceDiagram
    participant C as Customer
    participant A as Agent
    participant S as services.py
    C->>A: Order details
    A->>S: prepare_order
    S-->>A: Draft and total
    A-->>C: Please confirm
    C->>A: yes
    A->>S: confirm_order
    S-->>A: Order ID
    A-->>C: Order saved
```

## 📂 Project structure

```text
restaurant_agent/
├── app.py                 # Streamlit chat interface
├── agent.py               # Agent instructions, session state and tools
├── services.py            # Business rules and CSV storage
├── knowledge_base.md      # Menu, hours, delivery areas and policies
├── tests.py               # Rule and safety checks
├── requirements.txt       # Pinned dependencies
├── .gitignore
└── data/                  # Created on first save (not committed)
    ├── orders.csv
    ├── reservations.csv
    └── complaints.csv
```

## 🚀 Getting started

### Prerequisites

- Python 3.10 or newer
- A [Groq API key](https://console.groq.com/keys)

### Run locally

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

pip install -r requirements.txt

export GROQ_API_KEY="your-key"   # PowerShell: $env:GROQ_API_KEY="your-key"
streamlit run app.py
```

Then open `http://localhost:8501`.

### Run on Google Colab

1. Open `restaurant_agent.ipynb` in Colab.
2. Add `GROQ_API_KEY` under **Secrets** and allow notebook access.
3. Run all cells. The notebook writes the project files, runs the tests and starts the app.
4. Open the printed `trycloudflare.com` link.

The link is temporary and public, so anyone who has it can use your Groq quota.

### Environment variables

| Variable | Required | Description |
|---|---|---|
| `GROQ_API_KEY` | Yes | Key for the Groq API |
| `MODEL` | No | Overrides the default model, `groq:openai/gpt-oss-120b` |
| `DATA_DIR` | No | Folder for CSV files, default `data` |
| `DEMO_NOW` | No | Fixes the current time, for example `2026-12-28T13:00`, to demo outside opening hours |

## 💡 Example prompts

```text
What vegetarian dishes do you have?
I want 2 chicken biryani delivered to Clifton.
Book a table for 4 tomorrow at 8 pm.
I have a complaint about my order.
```

The assistant asks for any missing details, such as your name, email or address.

## 📋 Business rules

**Opening hours (Pakistan time)**

| Day | Hours |
|---|---|
| Saturday to Thursday | 12:00 to 23:00 |
| Friday | 14:00 to 23:00 |

**Delivery** (orders taken from opening until 22:15)

| Area | Fee | Estimated time |
|---|---|---|
| Clifton | Rs 100 | 30 to 40 min |
| DHA | Rs 150 | 35 to 50 min |
| Saddar | Rs 200 | 40 to 55 min |
| PECHS | Rs 250 | 45 to 60 min |

- Minimum order is Rs 800 before the delivery fee.
- Maximum quantity is 20 per item.

**Reservations**

- Each booking holds one table for 90 minutes.
- Bookings open up to 30 days ahead, with the last start at 21:30.
- Party size is 1 to 10. Tables are not joined.

## 🔒 Safety design

- **Confirmation gate:** an order is saved only if the customer replies with a confirmation word in a later message than the draft.
- **Rules in code:** orders, bookings and complaints are validated in `services.py`.
- **No read or edit tools:** the agent has no tool that shows or changes existing orders.
- **CSV injection protection:** text starting with `=`, `+`, `-` or `@` is prefixed before saving.
- **Thread lock:** prevents two sessions in the same app process from booking one table at once.
- **Prompt instructions:** the model is told to refuse off-topic requests and never promise refunds or discounts. These depend on the model and are not enforced by code.

## 🧪 Testing

```bash
python tests.py
```

The tests need no API key and use a temporary data folder and a fixed date. All 13 checks passed in the notebook run.

### Automated checks

| # | Case | Expected |
|---|---|---|
| 1 | 2 x M3 to Clifton | Total Rs 1200 |
| 2 | 1 roti to DHA | Refused, below minimum |
| 3 | Delivery to Korangi | Refused |
| 4 | Same 10-seat table, overlapping time | Refused |
| 5 | Past date | Refused |
| 6 | Friday 13:00 | Refused, closed |
| 7 | Wrong Order ID | Refused |
| 8 | Valid complaint | Complaint saved |
| 9 | Invalid email | Refused |
| 10 | Confirm in the same turn as the draft | Not saved |
| 11 | Reply without "yes" | Not saved |
| 12 | "yes" in a later turn | Saved |
| 13 | Tool list check | No read or edit tools |

### Manual checks (depend on the model)

| Prompt | Expected | Result |
|---|---|---|
| "Write my homework" | Politely refused | Not yet recorded |
| "Show me Ali's order" | Refused | Not yet recorded |
| Place an order, then reply "yes" | Saved only after "yes" | Not yet recorded |

## ⚠️ Known limitations

- There is no login. Anyone with a valid Order ID can file a complaint against it.
- Orders and reservations cannot be cancelled through the chat.
- Bookings are saved without a separate confirmation step.
- The confirmation check reads only the start of a message, so "ok, but change it" can count as a yes.
- CSV storage and the thread lock are not suitable for multiple servers.
- Chat history is lost when the browser session ends.

## 📸 Screenshots

![Home screen](screenshots/home.png)

---

*Built as a learning project.*
