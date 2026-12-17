# 📈 StockWise AI

### AI-Powered Indian Stock Market Intelligence Agent That Learns Using Hindsight

StockWise AI is an AI-powered investment intelligence assistant designed to help Indian retail investors understand, track, and analyse their long-term investments.

Unlike traditional AI chatbots, StockWise AI uses **Hindsight persistent memory** to retain user preferences, recall previous interactions, and deliver personalised responses that improve with context over time.

Built using Groq AI, Python, FastAPI, React and Hindsight, StockWise AI demonstrates how persistent memory can transform a traditional chatbot into a context-aware AI agent.

---

## 🚀 Key Features

- 🧠 **Persistent AI Memory:** Retains and recalls relevant user preferences across conversations using Hindsight.
- 🤖 **AI Investment Assistant:** Provides conversational investment education and Indian stock-market insights using Groq.
- 🔄 **Personalised Responses:** Uses previously remembered information to provide context-aware answers.
- 📊 **Investment Dashboard:** Includes portfolio, transaction and market insights interfaces.
- 💭 **Memory Timeline:** Visualises the RETAIN, RECALL and REFLECT memory workflow.
- 🇮🇳 **Indian Stock Market Focus:** Designed specifically around Indian retail investors and long-term investing.

---

## 🧠 Hindsight Memory Integration

Hindsight is the central memory layer of StockWise AI. It enables the agent to remember useful information beyond individual conversations.

### Memory Workflow

| Operation | Description |
|---|---|
| RETAIN | Stores relevant information shared by the user. |
| RECALL | Retrieves relevant memories for future interactions. |
| REFLECT | Generates insights from accumulated memories. |
| PERSONALISE | Uses recalled context to improve responses. |

### Example of Memory-Based Learning

**First Interaction**

User: "I am interested in long-term investing in the Indian stock market."

StockWise AI retains this preference using Hindsight.

**Later Interaction**

User: "What should I understand before investing?"

StockWise AI recalls the user's previous preference and provides a more relevant, personalised explanation.

This demonstrates how persistent memory helps an AI agent become more context-aware over repeated interactions.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| Vite | Frontend development environment |
| Python | Backend development |
| FastAPI | Backend REST API |
| Groq | LLM inference |
| GPT-OSS-120B | AI language model |
| Hindsight | Persistent memory system |
| CSS | User interface styling |

---

## 🏗️ System Architecture

```text
                 USER
                   |
                   v
            REACT FRONTEND
                   |
                   v
             FASTAPI BACKEND
                   |
                   v
           STOCKWISE AI AGENT
                   |
             +-----+-----+
             |           |
             v           v
           GROQ       HINDSIGHT
             |        RETAIN
             |        RECALL
             |        REFLECT
             |           |
             +-----+-----+
                   |
                   v
          PERSONALISED RESPONSE
                   |
                   v
              USER INTERFACE
```

---

## 📂 Project Structure

```text
MasterMinds/
│
├── backend/
│   ├── main.py
│   ├── agent.py
│   ├── memory_test.py
│   ├── requirements.txt
│   └── .env
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── data/
│   │   ├── pages/
│   │   ├── utils/
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── package.json
│   └── index.html
│
└── README.md
```

---

## ⚙️ Installation and Setup

### Prerequisites

- Python 3.10 or above
- Node.js and npm
- Groq API key
- Hindsight API credentials

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd MasterMinds
```

### 2. Backend Setup

```bash
cd backend
python -m venv venv
```

Activate the virtual environment on Windows:

```powershell
.\venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create a `.env` file inside the `backend` directory.

```env
GROQ_API_KEY=your_groq_api_key
HINDSIGHT_API_KEY=your_hindsight_api_key
HINDSIGHT_BASE_URL=your_hindsight_base_url
HINDSIGHT_BANK_ID=your_hindsight_bank_id
```

**Important:** Never upload your `.env` file or expose your API credentials publicly.

### 4. Start the Backend

```bash
uvicorn main:app --reload
```

Backend URL:

`http://127.0.0.1:8000`

API documentation:

`http://127.0.0.1:8000/docs`

### 5. Frontend Setup

Open a new terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the local URL displayed by Vite in your browser.

---

## 🎯 Project Objective

The objective of StockWise AI is to demonstrate how persistent AI memory can improve the intelligence and personalisation of financial assistance applications.

By combining conversational AI with long-term contextual memory, StockWise AI aims to provide Indian retail investors with a more personalised and context-aware investment learning experience.

---

## 🔐 Security and Responsible AI

- API credentials are stored in environment variables.
- Sensitive credentials must never be committed to GitHub.
- Financial projections are estimates based on assumptions.
- Market information should be independently verified.
- StockWise AI is designed for educational and informational purposes.

---

## ⚠️ Disclaimer

StockWise AI is an educational investment-information prototype. It does not guarantee investment returns or provide personalised financial advice. All financial calculations are illustrative and actual market performance may differ.

---

## 👥 Team

**Team Name:** MasterMinds

**Project Name:** StockWise AI

**Hackathon:** HackWithHyderabad 4.0

---

⭐ **StockWise AI — Building smarter AI agents through persistent memory and personalised investment intelligence.**
