# 🌾 Bhoomi AI

**AI-Powered Hyper-Personalized Agricultural Marketing Platform**

> Delivering 10,000+ personalized agricultural campaigns to India's 150 million farming households in their native languages with zero additional human effort.

[![Hackathon](https://img.shields.io/badge/Syngenta_×_IIT_Madras-2026-green?style=for-the-badge)](https://iitm.ac.in)
[![Track](https://img.shields.io/badge/Track-AI_Agricultural_Marketing-blue?style=for-the-badge)](https://syngenta.com)
[![Branding](https://img.shields.io/badge/Rebranded-Bhoomi_AI-orange?style=for-the-badge)](#-branding-rebrand)
[![Stack](https://img.shields.io/badge/Stack-React_FastAPI_ChromaDB-purple?style=for-the-badge)](https://github.com)

---

## 🎯 Problem Statement

* **150 Million** farming households in India speak dozens of languages, cultivate diverse crop combinations, and face highly localized weather and pest pressures.
* **Generic Mass Campaigns** achieve extremely low conversion rates (only **2-3%**) because generic SMS notifications fail to address local needs.
* **Language Barriers** limit engagement since most marketing and technical materials are available in only 3-5 major languages.
* **Manual Campaign Generation** is a heavy bottleneck, allowing marketing teams to produce only **5-10 campaign variants** per season, missing critical pest outbreak windows and harvesting peaks.

---

## 💡 The Solution: Bhoomi AI

**Bhoomi AI** bridges the gap between large-scale brand marketing and micro-local farming requirements. By leveraging **RAG-powered agronomic database retrieval** and a **multi-agent orchestration engine**, the platform dynamically generates and dispatches hyper-personalized product advisories and promotional offers.

* **10,000+ Hyper-Personalized Campaigns**: Mapped precisely to individual farmer profiles (location, crop, acreage, and language).
* **Multilingual Outbound Dispatch**: Full localization in **5 Indian languages** (Telugu, Tamil, Hindi, Marathi, Punjabi) across WhatsApp, SMS, and voice scripts.
* **Safe & Verified Recommendations**: Built-in hallucination guards query official agronomic PDFs and product specifications in real-time, reducing hallucinations to **<5%**.
* **Zero Marketing Effort**: The automated pipeline acts as a self-driving campaign builder, turning weather and pest feeds directly into marketing actions.

---

## 🏗️ Architecture Flow

```
                                  🌐 CUSTOMER ENGAGEMENT LAYER
                                  ┌────────────────────────┐
                                  │   Modern React Web UI  │
                                  │   (Vite + Tailwind)    │
                                  └───────────┬────────────┘
                                              │
                                              ▼ REST API
                                  ┌────────────────────────┐
                                  │    FastAPI Gateway     │
                                  └───────────┬────────────┘
                                              │
                     ┌────────────────────────┼────────────────────────┐
                     ▼                        ▼                        ▼
             ┌───────────────┐        ┌───────────────┐        ┌───────────────┐
             │ RAG Pipeline  │        │  Multi-Agent  │        │  ML Analytics │
             │  Chroma Vector│        │  Orchestration│        │  XGBoost      │
             │  Store + LLM  │        │  (LLM Prompt) │        │  Receptivity  │
             └───────────────┘        └───────────────┘        └───────────────┘
```

---

## 📸 Platform Tour & UI/UX Showcases

Bhoomi AI features a premium dark-themed, glassmorphic HUD designed to give marketing executives and agronomists an overview of active campaigns, farmer databases, and vector status.

### 1. Scroll-Linked Interactive Hero Page
A clean, completely black landing page that serves as a visual bridge. As you scroll, a custom pre-loaded image sequence (23 frames) plays a cinematic animation on screen. Near the bottom, a call-to-action button scales up smoothly to route you into the platform.

![Hero Page Scrolled Top](preview/hero_top.png)
*Figure 1: Landing page top state with animated scroll-down indicator.*

![Hero Page Scrolled Bottom](preview/hero_bottom.png)
*Figure 2: Landing page bottom state with "Go to Dashboard" CTA fading in.*

---

### 2. Executive Dashboard & Cinematic Hub
The primary HUD presents high-level KPIs, live system statuses, and an integrated cinematic background player playing high-fidelity agricultural footage.

![Dashboard Home](preview/dashboard_home.png)
*Figure 3: Dashboard HUD displaying core telemetry cards, DB sync status, and cinematic loop.*

---

### 3. Campaign Manager Wizard
A multi-step builder that lets marketers target farmers based on specific categories (e.g., Rice farmers in Tamil Nadu suffering from blast disease) and generate channel-tailored templates in seconds.

![Campaign Manager](preview/campaigns_page.png)
*Figure 4: Campaign wizard with multi-channel selection inputs.*

---

### 4. Farmers Directory
A comprehensive roster containing individual farmer profiles, crop history, size of holding, language preference, and a predictive receptivity score calculated via ML.

![Farmers Directory](preview/farmers_page.png)
*Figure 5: Farmers page with live list, filters, and profile metadata.*

---

### 5. Marketing Automation Center
Schedule and trigger automatic alerts linked directly to external conditions, such as pest outbreaks, temperature spikes, or local rain warnings.

![Automation Center](preview/automation_page.png)
*Figure 6: Campaign automation cards with automated crop health alerts.*

---

### 6. Interactive Analytics Dashboard
Visualize campaign conversions, channels performance, geographical distribution of responses, and total revenue uplift.

![Analytics Dashboard](preview/analytics_page.png)
*Figure 7: Recharts integration showing conversion funnels and platform metrics.*

---

### 7. Agronomic Knowledge Base (RAG)
Direct interface to query the vector store. The response is grounded using source citations and matches the specific crop guidelines.

![RAG Interface](preview/rag_page.png)
*Figure 8: Agronomic Search interface before submitting queries.*

![RAG Result](preview/rag_query_done.png)
*Figure 9: Search query completed, displaying retrieved database records and a multilingual remedy response.*

---

### 8. KrishiGarv Selfie Branding Tool
Allows farmers to upload selfies showing their healthy harvest and download them wrapped in a custom Syngenta-branded frame to share with their community.

![KrishiGarv Selfie Page](preview/selfie_page.png)
*Figure 10: Selfie tool layout with watermark frame generation.*

---

## 📁 Repository Structure

```
├── frontend/                     # React + Vite Client (rebranded UI)
│   ├── public/
│   │   ├── hero-frames/          # Preloaded frames for scroll animation (23 images)
│   │   ├── bhoomi.png            # Cropped high-resolution logo
│   │   └── frame-20-cinematic.mp4# Loop video for Dashboard HUD
│   ├── src/
│   │   ├── components/           # Sidebar.jsx, Header.jsx
│   │   ├── pages/                # DashboardPage, HeroPage, RAGDemoPage, SelfieToolPage, etc.
│   │   ├── services/             # api.js connection services
│   │   └── index.css             # Main styling system, utility styles
│   └── package.json
│
├── backend/                      # FastAPI Python Server
│   ├── app/
│   │   ├── api/                  # API routing and schema handlers
│   │   ├── rag/                  # ChromaDB connection and Llama3 pipelines
│   │   ├── agents/               # Multi-agent translation and generation scripts
│   │   └── data/                 # Synthetic generator for farmer profiles
│   ├── main.py                   # FastAPI server bootstrapper
│   └── requirements.txt          # Python dependencies
│
├── preview/                      # Platform screenshots and documentation media
└── README.md                     # Platform documentation
```

---

## 🚀 Installation & Running Locally

Follow these quick steps to launch the frontend and backend servers on your system.

### Prerequisites
* **Node.js** 18+ and `npm`
* **Python** 3.10+ and `pip`
* A **Groq API Key** (optional, fallback to local templates if not present)

### 1. Set Up Environment Variables
Create a `.env` file in the root directory (based on `.env.example`):
```bash
cp .env.example .env
```
Open `.env` and fill in your keys:
```env
GROQ_API_KEY=gsk_your_key_here
PORT=8000
```

### 2. Launch the Backend Server
1. Navigate to the backend directory:
   ```bash
   cd backend
   ```
2. Install Python dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Start the FastAPI server using Uvicorn:
   ```bash
   python -m uvicorn main:app --port 8000
   ```
The backend server will run at `http://localhost:8000`. You can visit `http://localhost:8000/docs` to test endpoints via Swagger UI.

### 3. Launch the Frontend Dev Server
1. Open a new terminal window and navigate to the frontend directory:
   ```bash
   cd frontend
   ```
2. Install Node packages:
   ```bash
   npm install
   ```
3. Boot the development server:
   ```bash
   npm run dev
   ```
Open your browser and navigate to `http://localhost:5173/` to view Bhoomi AI in action.

---

## 🎨 Branding & Rebranding Log
The platform was renamed from **KrishiMind AI** to **Bhoomi AI** to represent a native Indian context ("Bhoomi" translating to earth/land).
* **Logo Update**: The official logo `Bhoomi ai.png` was trimmed down from `1536x1024` to `960x343` to remove padding, and placed at `frontend/public/bhoomi.png`.
* **Video Refresh**: The dashboard cinematic loop was updated with the high-quality assets in `Frame-20-Cinematic (1).mp4`.
* **Style Overhaul**: Strict CSS constraints and scaling code were refactored for native fluid grid items, preventing text/logo cutoff on standard monitor resolutions.

---

Built with ❤️ for India's 150 million farming families 🌾
