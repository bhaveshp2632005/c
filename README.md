# 📈 SmartStockAnalyzer — AI-Powered Stock Market Intelligence Platform

> A full-stack, AI-driven stock market analysis platform that delivers real-time stock data, ML-based price predictions, sentiment analysis, portfolio optimization, and an interactive trading dashboard — built for both NSE (India) and global markets.

---

## 🗂️ Table of Contents

- [Project Overview](#-project-overview)
- [Technology Stack](#-technology-stack)
- [Features & Functionalities](#-features--functionalities)
- [Project Structure](#-project-structure)
- [Installation & Setup](#-installation--setup)
- [Team Members](#-team-members)

---

## 🔍 Project Overview

**SmartStockAnalyzer** is a three-tier application comprising:

| Layer | Folder | Purpose |
|---|---|---|
| Frontend | `smartStockAnalyzer/` | React + Vite SPA with interactive charts and dashboards |
| Backend | `backend/` | Node.js/Express REST API + Socket.IO for real-time data |
| AI Engine | `ai-prediction model/` | Python FastAPI service for ML predictions & analysis |

The platform integrates live NSE/Yahoo Finance data, Google Gemini & Groq LLMs, and ensemble machine learning models (XGBoost, LightGBM, scikit-learn) to give users actionable, data-driven investment insights.

---

## 🛠️ Technology Stack

### Frontend
| Technology | Purpose |
|---|---|
| React 19 + Vite 7 | UI framework and dev toolchain |
| Tailwind CSS 4 | Utility-first styling |
| React Router DOM v7 | Client-side routing |
| ApexCharts / Chart.js / Recharts / Lightweight Charts | Interactive stock charts |
| Framer Motion | Animations |
| Socket.IO Client | Real-time live price feed |
| Axios | HTTP requests to backend |

### Backend (Node.js)
| Technology | Purpose |
|---|---|
| Express.js 5 | REST API server |
| MongoDB + Mongoose | User data, favorites, analysis history |
| Socket.IO | Real-time stock price streaming |
| JSON Web Tokens (JWT) | Authentication |
| Bcrypt.js | Password hashing |
| Yahoo Finance 2 + stock-nse-india | Live market data sources |
| Google Generative AI (Gemini) | AI-powered analysis summaries |
| Groq SDK | LLM-based AI insights |
| Helmet + express-rate-limit | Security hardening |

### AI Prediction Engine (Python)
| Technology | Purpose |
|---|---|
| FastAPI + Uvicorn | High-performance ML API server |
| scikit-learn + XGBoost + LightGBM | Ensemble ML prediction models |
| pandas + NumPy + SciPy | Data processing |
| yfinance | Historical stock data |
| Matplotlib + Pillow | Chart generation |
| WebSockets | Real-time prediction streaming |
| Pydantic v2 | Request/response validation |

### Deployment
- **Frontend**: Netlify (`netlify.toml` configured)
- **AI Engine**: Render (`render.yaml` + `Procfile` configured)
- **Backend**: Node.js server (environment-based)

---

## ✨ Features & Functionalities

### 🔐 Authentication
- User registration and login with JWT-based session management
- Bcrypt password hashing for secure credential storage
- Protected routes via `PrivateRoute` component

### 📊 Dashboard & Live Data
- Real-time stock price ticker (live streaming via Socket.IO)
- Market movers — top gainers and losers
- NSE and global indices tracking
- Watchlist / Favorites management (add, remove, persist stocks)

### 🤖 AI Prediction Engine
The Python service exposes ML-powered endpoints:
- **`/predict`** — Price prediction for a given stock over a customizable horizon (1–30 days) using an ensemble of XGBoost, LightGBM, and gradient boosting models
- **`/analyze`** — Comprehensive stock analysis combining technical + fundamental signals
- **`/sentiment/{symbol}`** — News sentiment scoring for a stock
- **`/regime/{symbol}`** — Market regime detection (Trending / Sideways / Volatile)
- **`/risk/{symbol}`** — Risk metrics including volatility, drawdown, and Value-at-Risk
- **`/indicators/{symbol}`** — Technical indicators (RSI, MACD, moving averages, Bollinger Bands)
- **`/signal/{symbol}`** — Buy / Hold / Sell signal generation
- **`/macro`** — Macroeconomic data fetching

### 📁 Portfolio Tools
- **`/portfolio/optimize`** — Portfolio optimization via Sharpe ratio maximization
- **`/portfolio/eval`** — Portfolio evaluation and performance metrics
- **`/backtest`** — Backtesting engine with configurable stop-loss, take-profit, and signal thresholds

### 📰 News Feed
- Integrated real-time financial news aggregation per stock symbol
- News sentiment influences prediction confidence scores

### 📉 Charts & Visualization
- Candlestick and line price charts (via Lightweight Charts)
- RSI chart (`RSIChart.jsx`)
- MACD chart (`MACDChart.jsx`)
- AI Trading Dashboard with model outputs plotted over price history
- Stock comparison across multiple tickers

### 🔔 Alerts
- Alert notification system for price thresholds

---

## 📁 Project Structure

```
c/
├── smartStockAnalyzer/         # React Frontend
│   ├── src/
│   │   ├── pages/              # All UI pages (Dashboard, Analyze, Compare, News, etc.)
│   │   ├── context/            # React context (Auth, Theme)
│   │   ├── hooks/              # Custom hooks
│   │   ├── socket/             # Socket.IO client setup
│   │   └── utils/              # Helper utilities
│   ├── public/
│   ├── vite.config.js
│   └── netlify.toml
│
├── backend/                    # Node.js + Express API
│   ├── server.js               # App entry point
│   ├── routes/                 # auth, stock, analysis, news, AI, indices, favorites
│   ├── controllers/            # Business logic per route
│   ├── models/                 # Mongoose schemas (User, Analysis, Favorites, News)
│   ├── middleware/             # Auth middleware
│   ├── providers/              # External data providers
│   ├── socket/                 # Socket.IO event handlers
│   ├── utils/
│   └── config/db.js            # MongoDB connection
│
└── ai-prediction model/        # Python FastAPI AI Engine
    ├── main.py                 # FastAPI app & all endpoints
    ├── data_loader.py          # yfinance + macro data fetching
    ├── ensemble_model.py       # XGBoost + LightGBM ensemble
    ├── feature_engineering.py  # Technical indicator features
    ├── sentiment_analysis.py   # News sentiment scoring
    ├── backtesting_engine.py   # Strategy backtesting
    ├── portfolio_optimizer.py  # Sharpe ratio optimization
    ├── risk_manager.py         # Risk metrics (VaR, drawdown)
    ├── regime_detection.py     # Market regime classifier
    ├── visualization.py        # Chart generation
    ├── websocket_server.py     # WebSocket streaming
    ├── requirements.txt
    └── render.yaml
```

---

## ⚙️ Installation & Setup

### Prerequisites
- **Node.js** v18+ and npm
- **Python** 3.10
- **MongoDB** (local or MongoDB Atlas URI)

---

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/bhaveshp2632005/c.git
cd c
```

---

### 2️⃣ Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file in the `backend/` directory:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
FRONTEND_URL=http://localhost:5173
GEMINI_API_KEY=your_google_gemini_api_key
GROQ_API_KEY=your_groq_api_key
```

Start the backend server:

```bash
npm start
# or for development with hot-reload:
npx nodemon server.js
```

The backend will run at `http://localhost:5000`

---

### 3️⃣ AI Prediction Engine Setup

```bash
cd "ai-prediction model"
pip install -r requirements.txt
```

Create a `.env` file in the `ai-prediction model/` directory:

```env
LOG_LEVEL=INFO
```

Start the FastAPI server:

```bash
uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

The AI engine will run at `http://localhost:8000`

> API docs available at `http://localhost:8000/docs` (Swagger UI)

---

### 4️⃣ Frontend Setup

```bash
cd smartStockAnalyzer
npm install
```

Create a `.env` file in the `smartStockAnalyzer/` directory:

```env
VITE_BACKEND_URL=http://localhost:5000
VITE_AI_ENGINE_URL=http://localhost:8000
```

Start the development server:

```bash
npm run dev
```

The frontend will run at `http://localhost:5173`

---

### 5️⃣ Production Build (Frontend)

```bash
cd smartStockAnalyzer
npm run build
```

Output goes to `dist/` — ready for deployment on Netlify or any static host.

---

### Running All Three Services

Open three terminal windows and run:

```bash
# Terminal 1 — Backend
cd backend && npm start

# Terminal 2 — AI Engine
cd "ai-prediction model" && uvicorn main:app --port 8000

# Terminal 3 — Frontend
cd smartStockAnalyzer && npm run dev
```

Then visit **http://localhost:5173** in your browser.

---

## 👥 Team Members

| Name | Role |
|---|---|
| **Bhavesh Patel** | Full-Stack Developer |
| **Ayush Yadav** | Backend & API Integration |
| **Bharat Vishavkurma** | AI/ML Model Development |

---

## 📸 Project Screenshots / Output

### 🏠 Landing Page
![Landing Page](./screenshots/landing-page.png)

---

### 📊 Dashboard — Overview
![Dashboard Main](./screenshots/dashboard-main.png)

---

### 📈 Dashboard — Popular Stocks & Top Movers
![Popular Stocks and Top Movers](./screenshots/dashboard-popular-stocks.png)

---

### ⭐ Dashboard — Favorites & Recent Analyses
![Favorites and Recent Analyses](./screenshots/dashboard-favorites-history.png)

---

### 🔍 Analyze — Key Metrics, RSI & MACD Charts
![Analyze Key Metrics](./screenshots/analyze-key-metrics.png)

---

### 🤖 Analyze — AI Prediction Engine
![AI Prediction Engine](./screenshots/analyze-ai-prediction.png)

---

### ⚖️ Compare Stocks
![Compare Stocks](./screenshots/compare-stocks.png)

---

### 📋 Analysis History
![Analysis History](./screenshots/analysis-history.png)

---

### ⚡ Top Movers
![Top Movers](./screenshots/top-movers.png)

---

### 🌟 My Favorites
![My Favorites](./screenshots/favorites.png)

---

### 📰 Stock News & Sentiment
![Stock News](./screenshots/stock-news.png)

---

## 📄 License

This project was developed as an academic/team project. All rights reserved by the team members.
