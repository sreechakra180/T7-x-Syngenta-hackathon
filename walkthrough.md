# Walkthrough - Rename to Bhoomi AI

This document details the completed changes to rename the platform from "KrishiMind AI" to "Bhoomi AI", including the updated files, rebranding asset swaps, and application verification results.

## Changes Made

### 1. Logo Rebranding Assets & Layout Adjustment
- Logo copied from root `Bhoomi ai.png` to `frontend/public/bhoomi.png` and deleted the outdated logo `image.png`.
- **Cropped logo**: Trimming the wide margins around the actual logo content in [bhoomi.png](frontend/public/bhoomi.png) (trimmed dimensions from `1536x1024` down to `960x343`), which resolved the layout compression and padding issues.
- **Removed CSS Hacks**: Simplified logo styling by removing the legacy `transform: scale(1.8)` zoom effect and strict `overflow: hidden` containers, which cut off the brand text.
- **Updated layouts**:
  - [DashboardPage.jsx](frontend/src/pages/DashboardPage.jsx) (Logo styled cleanly with `height: 70px`, `width: auto`, no overflow clipping, ensuring the full "Bhoomi AI" text is visible and perfectly proportioned)
  - [Sidebar.jsx](frontend/src/components/Sidebar.jsx) (Clean layout displaying the cropped logo at `height: 45px`, centered perfectly)
  - [HeroPage.jsx](frontend/src/pages/HeroPage.jsx) (Cropped logo displayed at `height: 75px`, centered perfectly)

### 2. Frontend Configuration
- Updated [index.html](frontend/index.html) to change title to `Bhoomi AI` and update description metadata.
- Updated [Header.jsx](frontend/src/components/Header.jsx) to set fallback header title to `Bhoomi AI`.

### 3. Backend Logic & Config
- Updated [main.py](backend/main.py) to rename metadata, logging tags, and root API response `name` to `Bhoomi AI`.
- Updated [__init__.py](backend/app/__init__.py) and [synthetic.py](backend/app/data/synthetic.py) comments.
- Updated SMS template signatures in [knowledge_base.py](backend/app/rag/knowledge_base.py) to `-Bhoomi`.
- Updated ChromaDB collection name to `bhoomi_knowledge` and prompt instructions to use `Bhoomi AI` in [pipeline.py](backend/app/rag/pipeline.py) and [automation.py](backend/app/services/automation.py).

### 4. Vector Store Reset
- Removed the old sqlite database collection cache directory `backend/chroma_db` to force automated rebuild & seeding of vector data using the updated collection details.

### 5. Environments & Docs
- Changed header comments in [.env](.env) and [.env.example](.env.example).
- Renamed title references in [README.md](README.md) and [walkthrough.md](walkthrough.md).

### 6. Cinematic Video & Scroll-Linked Landing Page Animation
- **Dashboard Video**: Copied `Frame-20-Cinematic (1).mp4` to `frontend/public/frame-20-cinematic.mp4` and updated [DashboardPage.jsx](frontend/src/pages/DashboardPage.jsx) video `src` attribute.
- **Scroll-Linked Frames Extraction**: Unzipped `ezgif-6c810036bb9957c0-jpg.zip` containing 23 frames (`ezgif-frame-001.jpg` to `ezgif-frame-023.jpg`) into `frontend/public/hero-frames/`.
- **Hero Page Redesign**: Re-wrote [HeroPage.jsx](frontend/src/pages/HeroPage.jsx) with a completely black background, scroll progress calculations mapping height scrolled to one of the 23 video frames, a pre-loader for seamless, flicker-free rendering, an animated "Go to Dashboard" button fading in and scaling up near the bottom, and scroll indicators. No logo name text is overlayed, since the video frames themselves already render the logo.

### 7. Submission Subfolder Replication & Relative Paths Conversion
- **Subfolder replication**: Created the subfolder `T7 x sygneta hackathon` and transferred all necessary project resources, documentation, configuration files, and code. Excluded large temporary directories such as `node_modules`, `.env`, python virtual environments (`venv`, `.venv`), and `__pycache__` to make the repository ready for clean GitHub distribution.
- **Relative Markdown links conversion**: Replaced all absolute local file URLs (``) inside the copied `walkthrough.md` and `README.md` in the subfolder with relative file links, and pointed all visual screenshot embeds to files inside the project's own `preview/` folder, ensuring they render correctly on GitHub.

---

## Verification & Testing

### 1. Build Compilation
- Executed `npm run build` inside the `frontend/` directory. All components successfully compiled and generated distribution assets without issues.

### 2. Backend Startup & Endpoint Verification
- Started backend server process: `python -m uvicorn main:app --port 8000`.
- Checked health checks and root `/` API responses.
- Output from curl on backend root endpoint returned correct branded info:
  ```json
  {
    "name": "Bhoomi AI",
    "version": "1.0.0",
    "status": "running",
    "description": "AI-Powered Hyper-Personalized Agricultural Marketing Platform"
  }
  ```

### 3. Frontend Dev Server Check
- Started dev server: `npm run dev` at `http://localhost:5173/`.
- Queried local page content to verify correct title/description tags served:
  ```html
  <meta name="description" content="Bhoomi AI - AI-Powered Hyper-Personalized Agricultural Marketing Platform for India's 150M farming households" />
  <meta name="theme-color" content="#0A0F1C" />
  <title>Bhoomi AI | Agricultural Marketing Platform</title>
  ```
