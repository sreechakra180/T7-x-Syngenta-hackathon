# 🌾 Bhoomi AI

**AI-Powered Hyper-Personalized Agricultural Marketing Platform**

> Delivering 10,000+ personalized agricultural campaigns to India's 150 million farming households with zero additional human effort.

[![Hackathon](https://img.shields.io/badge/Syngenta_×_IIT_Madras-2026-green)](https://iitm.ac.in)
[![Track](https://img.shields.io/badge/Track-AI_Agricultural_Marketing-blue)](https://syngenta.com)
[![Stack](https://img.shields.io/badge/Stack-React_FastAPI_ChromaDB-purple)](https://github.com)

---

## 🎯 Problem

- **150 million** farming households in India
- Generic mass campaigns with **2-3% conversion** rate
- Only **3-5 languages** supported
- Missed pest outbreak windows = **lost harvest**
- Manual campaign creation: **5-10 variants per season**

## 💡 Solution

Bhoomi AI uses **RAG-powered agronomic intelligence** + **multi-agent orchestration** to deliver:

- **10,000+** hyper-personalized campaign variants
- **5 Indian languages** (Telugu, Tamil, Hindi, Marathi, Punjabi)
- **<5% hallucination** rate with grounded recommendations
- **3 channels**: WhatsApp, SMS, Voice
- **Real-time** pest alert integration

## 🏗️ Architecture

```
┌──────────────────────────────────────────────────────┐
│                    Frontend (React)                   │
│  Dashboard │ Campaigns │ Analytics │ KrishiGarv │ RAG │
└──────────────────────┬───────────────────────────────┘
                       │ REST API
┌──────────────────────┴───────────────────────────────┐
│                   Backend (FastAPI)                    │
│  ┌─────────────┐  ┌──────────────┐  ┌─────────────┐ │
│  │ RAG Pipeline │  │ Multi-Agent  │  │  ML Models  │ │
│  │ ChromaDB +   │  │ Orchestrator │  │  XGBoost    │ │
│  │ Groq LLama3  │  │ Context+     │  │  Receptivity│ │
│  │ 13 Agro Docs │  │ Content+     │  │  Prediction │ │
│  └─────────────┘  │ Channel      │  └─────────────┘ │
│                    └──────────────┘                    │
└──────────────────────────────────────────────────────┘
```

## 🚀 Quick Start

### Prerequisites
- Node.js 18+
- Python 3.10+
- (Optional) Groq API Key for live LLM

### Frontend
```bash
cd frontend
npm install
npm run dev
```

### Backend
```bash
cd backend
pip install -r requirements.txt
python -m uvicorn main:app --reload --port 8000
```

### Environment Variables
```bash
cp .env.example .env
# Add your API keys
```

## 🎨 Features

| Feature | Status | Description |
|---------|--------|-------------|
| 📊 Dashboard | ✅ | KPI cards, performance summary, system status |
| 📢 Campaign Manager | ✅ | 6-step wizard with WhatsApp preview |
| 👥 Farmer Profiles | ✅ | 1000 farmers, filtering, detail view |
| 📈 Analytics | ✅ | Charts, funnel, channel performance |
| 📸 KrishiGarv Selfie | ✅ | AI crop detection, branded frames |
| 🤖 RAG Demo | ✅ | Interactive query, retrieved docs, grounded response |
| 🌍 Multilingual | ✅ | Telugu, Tamil, Hindi, Marathi, Punjabi |
| 📱 WhatsApp/SMS/Voice | ✅ | Multi-channel message generation |

## 🎥 Previews & Demos

### Dashboard & Analytics Flow
![Dashboard Demo](preview/dashboard_demo_1779253198598.webp)
![Dashboard Home](preview/dashboard_home_1779252508093.png)

### Campaign Manager & Generation
![Campaign Demo](preview/campaign_demo_1779253250722.webp)
![Campaigns Page](preview/campaigns_page_1779252554430.png)
![Campaigns Generated](preview/campaigns_generated_1779252601199.png)

### RAG Knowledge Base
![RAG Demo Page](preview/rag_demo_page_1779252745840.png)
![RAG Query Done](preview/rag_query_done_1779252765063.png)

### Farmers Directory
![Farmers Page](preview/farmers_page_loaded_1779253227375.png)

### KrishiGarv Selfie Tool
![KrishiGarv Page](preview/krishigarv_page_1779252692520.png)
![KrishiGarv Generated](preview/krishigarv_generated_1779252727606.png)

### Full Website Walkthrough
![Full Demo](preview/website_test_1779252487952.webp)

## 📁 Project Structure

```
├── frontend/          # React + Vite + Tailwind CSS
│   ├── src/
│   │   ├── pages/     # Dashboard, Campaign, Farmers, Analytics, Selfie, RAG
│   │   ├── components/# Sidebar, Header
│   │   └── services/  # API client
│   └── package.json
├── backend/           # FastAPI + Python
│   ├── app/
│   │   ├── api/       # REST endpoints
│   │   ├── rag/       # ChromaDB + Groq pipeline
│   │   ├── agents/    # Multi-agent orchestrator
│   │   ├── data/      # Synthetic data generator
│   │   └── services/  # Twilio, Translation, TTS
│   └── main.py
├── docs/              # 10-page documentation
└── README.md
```

## 🛠️ Tech Stack

| Layer | Technology | Free Tier |
|-------|-----------|-----------|
| Frontend | React + Vite + Tailwind CSS | Open source |
| Backend | FastAPI + Uvicorn | Open source |
| Vector DB | ChromaDB | Open source |
| LLM | Groq LLama3-70b | 6000 tokens/min |
| Embeddings | ChromaDB Default | Built-in |
| Charts | Recharts | Open source |

## 👥 Team

- **AI Architect**: RAG pipeline, LLM prompt engineering, agentic AI
- **Backend Developer**: FastAPI, database, API integrations
- **Frontend Developer**: React dashboard, PWA, analytics

---

**Total Cost: $0 (100% Free Tier)**

Built with ❤️ for India's 150 million farming families 🌾
