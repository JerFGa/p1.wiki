# Deliverable 3: MVP — FinancialRAG

## 1. Architecture & Data

### 1.1. Deployment Diagram
The deployment diagram depicts the runtime execution architecture across hardware nodes, execution environments, network protocols, and containerized processes as currently implemented in the MVP.

```mermaid
flowchart TD
    subgraph ClientNode ["Client Tier (User Workstation / Mobile Device)"]
        Browser["Modern Web Browser (Chrome / Firefox / Safari)\nSingle-Page Interactivity: Tailwind CSS + Chart.js"]
    end

    subgraph ServerHost ["Application Node (Linux Host · Port 8000)"]
        DjangoApp["Django Core Web Server (Django 6.1.1 · Python 3.14)\n• Request Dispatcher & URL Routing (p1/ & core/urls.py)\n• Security, Session & CSRF Middleware\n• Context Processors (pipeline_status)"]

        subgraph CoreSubsystems ["Core Application Packages"]
            Controllers["Controllers Layer (core/views.py)\n• Web Views & REST API Handlers"]
            Services["Service Layer (core/services/)\n• RAG Engine (rag_service.py)\n• ML Inference (ml_service.py)"]
            ORM["Data Access Layer (core/models.py)\n• Django ORM Models"]
        end

        DB[("Relational Database (RDS)\nSQLite 3 (db.sqlite3 - 189 MB)\n1,075,689 Predictions · 1,322 News · 816 FinBERT Features")]
    end

    Browser <-->|"HTTP / JSON (Port 8000)\nGET / POST Requests"| DjangoApp
    DjangoApp <--> Controllers
    Controllers <--> Services
    Controllers <--> ORM
    Services <--> ORM
    ORM <-->|"File I/O / SQL Queries\n(Local Disk)"| DB

    classDef host fill:#071428,stroke:#3b82f6,stroke-width:2px,color:#fff;
    classDef client fill:#040d1a,stroke:#10b981,stroke-width:2px,color:#fff;
    class ServerHost host;
    class ClientNode client;
```

#### Explicit Changes Made in Sprint 3:
1. **Introduction of Service Layer (`core/services/`)**: Separated quantitative ML inference and RAG text retrieval from web controllers to prevent monolithic controllers.
2. **Environment Configuration via `.env`**: Decoupled database engine, host binding (`ALLOWED_HOSTS`), secrets, and model parameters using `python-dotenv`.
3. **Meta-Labeling Conviction Strategy**: Integrated secondary confirmation filter yielding 65.35% directional hit rate on high-conviction signals.
4. **Relational Scale & Telemetry**: Added `ChatQuery` logging model and enriched database to 1.07M predictions and 1,322 verified news articles.

---

### 1.2. Architecture & Component Diagrams
This section presents both the **System Architecture Diagram** (layered packages and class structure) and the **UML 2.5 Component Diagram** (modular components, interfaces, and assembly connectors).

#### 1.2.1. System Architecture Diagram (Layers & Packages)
Models internal modules, subpackages, class definitions, and individual dependencies following the system architecture standards:

```mermaid
flowchart TD
    subgraph ClientLayer ["Client"]
        Desktop["Web App (Desktop)\nDashboard & Chart.js"]
        Mobile["Web App (Mobile)\nResponsive Drawer UI"]
    end

    subgraph ServerContainer ["Server (Django 6.1.1 · Python 3.14 · Port 8000)"]
        subgraph RoutesPkg ["app/routes (p1/urls.py & core/urls.py)"]
            WebRoutes["routes/web.py\n(/portfolio, /news, /analytics)"]
            ApiRoutes["routes/api.py\n(/api/chat, /api/history, /api/volume)"]
        end

        subgraph MiddlewarePkg ["app/Middleware"]
            CsrfMW["CsrfViewMiddleware"]
            SecMW["SecurityMiddleware"]
            SessMW["SessionMiddleware"]
        end

        subgraph ControllersPkg ["app/Http/Controllers (core/views.py)"]
            subgraph WebControllers ["/Web"]
                HomeController["HomeController"]
                PortfolioController["PortfolioController"]
                AnalyticsController["AnalyticsController"]
                NewsfeedController["NewsfeedController"]
                SettingsController["SettingsController"]
            end

            subgraph ApiControllers ["/Api"]
                ChatApiController["ChatApiController"]
                HistoryApiController["HistoryApiController"]
                VolumeApiController["VolumeApiController"]
                SettingsApiController["SettingsApiController"]
            end
        end

        subgraph ModelsPkg ["app/Models (core/models.py)"]
            M_Port["Portfolio"]
            M_Asset["PortfolioAsset"]
            M_Pred["StockPrediction"]
            M_News["NewsArticle"]
            M_Sent["SentimentFeature"]
            M_Chat["ChatQuery"]
        end

        subgraph ServicesPkg ["app/Services (core/services/)"]
            S_RAG["RAGService (rag_service.py)"]
            S_ML["MLPredictionService (ml_service.py)"]
            S_Sent["SentimentService (sentiment_service.py)"]
            S_Port["PortfolioService (portfolio_service.py)"]
        end

        subgraph UtilsPkg ["app/Utils"]
            U_Alpha["Alpha158Extractor"]
            U_Meta["MetaLabelingFilter"]
            U_Store["DocumentStore"]
        end

        subgraph MigrationsPkg ["database/migrations"]
            Mig01["0001_initial.py"]
            Mig02["0002_portfolio_models.py"]
            Mig03["0003_chatquery.py"]
        end

        subgraph ViewsPkg ["resources/views (core/templates/)"]
            V_Layouts["/layouts (base.html)"]
            V_Home["/home (home.html)"]
            V_Port["/portfolio (portfolio.html)"]
            V_Anal["/analytics (analytics.html)"]
            V_News["/newsfeed (newsfeed.html)"]
            V_Sett["/settings (settings.html)"]
        end
    end

    subgraph DataTier ["Persistence Tier"]
        ORM["Django/models.Model\n(ActiveRecord ORM)"]
        DB[("SQLite 3\n(db.sqlite3)")]
    end

    Desktop -->|"Requests HTTP"| WebRoutes
    WebRoutes -->|"Response HTML/CSS/JS"| Desktop
    Mobile -->|"Requests HTTP / REST"| ApiRoutes
    ApiRoutes -->|"Response JSON"| Mobile

    WebRoutes <--> MiddlewarePkg
    WebRoutes --> WebControllers
    ApiRoutes --> ApiControllers

    PortfolioController -.->|"Dependency"| M_Port
    PortfolioController -.->|"Dependency"| M_Asset
    AnalyticsController -.->|"Dependency"| M_Pred
    NewsfeedController -.->|"Dependency"| M_News
    ChatApiController -.->|"Dependency"| M_Chat
    HistoryApiController -.->|"Dependency"| M_Pred

    ChatApiController -.->|"Dependency"| S_RAG
    AnalyticsController -.->|"Dependency"| S_ML
    NewsfeedController -.->|"Dependency"| S_Sent
    PortfolioController -.->|"Dependency"| S_Port

    S_RAG -.->|"Dependency"| U_Store
    S_ML -.->|"Dependency"| U_Alpha
    S_ML -.->|"Dependency"| U_Meta

    ModelsPkg <--> ORM
    ORM <-->|"SQL File I/O"| DB
    ControllersPkg -->|"Renders"| ViewsPkg
```

#### 1.2.2. UML 2.5 Component Diagram (Formal Specification)
Depicts decoupled software components, subsystem boundaries, interface contracts (lollipops and sockets), and assembly connectors:

```mermaid
flowchart LR
    subgraph PresentationSubsystem ["&lt;&lt;subsystem&gt;&gt; Presentation &amp; Routing"]
        WebRouter["&lt;&lt;component&gt;&gt;\nWebRouter &amp; Middleware"]
        WebCtrl["&lt;&lt;component&gt;&gt;\nWebViewController"]
        ApiCtrl["&lt;&lt;component&gt;&gt;\nRestApiController"]
    end

    subgraph CoreServicesSubsystem ["&lt;&lt;subsystem&gt;&gt; Core Financial Services"]
        RAGComp["&lt;&lt;component&gt;&gt;\nRAGQueryEngine"]
        MLComp["&lt;&lt;component&gt;&gt;\nStockPredictorEngine"]
        SentComp["&lt;&lt;component&gt;&gt;\nFinBERTSentimentAnalyzer"]
        PortComp["&lt;&lt;component&gt;&gt;\nPortfolioOptimizer"]
    end

    subgraph PersistenceSubsystem ["&lt;&lt;subsystem&gt;&gt; Data Access &amp; Persistence"]
        ORMComp["&lt;&lt;component&gt;&gt;\nDjangoORMRepository"]
        DBFile["&lt;&lt;artifact&gt;&gt;\ndb.sqlite3"]
        ModelFile["&lt;&lt;artifact&gt;&gt;\nlightgbm_model.pkl"]
    end

    WebRouter -->|"&lt;&lt;delegate&gt;&gt;"| WebCtrl
    WebRouter -->|"&lt;&lt;delegate&gt;&gt;"| ApiCtrl

    ApiCtrl -->|"&lt;&lt;use&gt;&gt; IRAGService"| RAGComp
    WebCtrl -->|"&lt;&lt;use&gt;&gt; IPredictionService"| MLComp
    WebCtrl -->|"&lt;&lt;use&gt;&gt; ISentimentService"| SentComp
    WebCtrl -->|"&lt;&lt;use&gt;&gt; IPortfolioOptimizer"| PortComp

    RAGComp -->|"&lt;&lt;use&gt;&gt; IDataRepository"| ORMComp
    MLComp -->|"&lt;&lt;use&gt;&gt; IDataRepository"| ORMComp
    SentComp -->|"&lt;&lt;use&gt;&gt; IDataRepository"| ORMComp
    PortComp -->|"&lt;&lt;use&gt;&gt; IDataRepository"| ORMComp

    ORMComp -->|"&lt;&lt;manifests&gt;&gt;"| DBFile
    MLComp -.->|"&lt;&lt;loads&gt;&gt;"| ModelFile
```

#### Draw.io Native Deliverables:
The native, fully editable Draw.io files are available in the repository at:
* **Architecture Diagram (Layers & Packages):** [`docs/diagrams/Deliverable3_Architecture_Diagram.drawio`](https://github.com/JerFGa/p1/blob/development/docs/diagrams/Deliverable3_Architecture_Diagram.drawio)
* **UML 2.5 Component Diagram (Formal Specification):** [`docs/diagrams/Deliverable3_Component_Diagram.drawio`](https://github.com/JerFGa/p1/blob/development/docs/diagrams/Deliverable3_Component_Diagram.drawio)
* **Combined Multi-Page Diagram:** [`docs/diagrams/Deliverable3_Architecture_Component_Diagram.drawio`](https://github.com/JerFGa/p1/blob/development/docs/diagrams/Deliverable3_Architecture_Component_Diagram.drawio)

---

### 1.3. Data Model (Relational Database - RDS)

```mermaid
erDiagram
    STOCK_PREDICTION {
        int id PK
        varchar(10) ticker "Indexed"
        date date "Indexed"
        float predicted_return
        float actual_return "Nullable"
        varchar(50) model_version "Indexed"
    }

    NEWS_ARTICLE {
        int id PK
        varchar(10) ticker "Indexed"
        date date "Indexed"
        varchar(255) headline
        text text
        varchar(100) source "Indexed"
        float sentiment_score
        varchar(50) category "Indexed"
    }

    SENTIMENT_FEATURE {
        int id PK
        varchar(10) ticker "Indexed"
        date date "Indexed"
        float sentiment_mean
        float sentiment_max
        float sentiment_dispersion
        int news_volume
    }

    CHAT_QUERY {
        int id PK
        varchar(500) query_text
        varchar(100) session_key
        text response_text
        int sources_count
        int latency_ms
        varchar(50) user_label
        datetime created_at
    }

    STOCK_PREDICTION ||--o{ SENTIMENT_FEATURE : "shares (ticker, date)"
    NEWS_ARTICLE }o--|| SENTIMENT_FEATURE : "aggregated into"
```

#### Relational Entities Summary:
* **`StockPrediction` (1,075,689 rows):** Stores daily market model predictions across two versions: `alpha158_baseline` (1.05M) and `variant_c_sentiment_augmented` (21,228).
* **`NewsArticle` (1,322 rows):** Contains verified financial wire articles from 7 authoritative sources (*Bloomberg, Reuters, The Wall Street Journal, CNBC, Financial Times, MarketWatch, Barron's*).
* **`SentimentFeature` (816 rows):** Precomputed daily NLP vectors aggregating sentiment mean, extreme shocks, source dispersion, and media volume per ticker.
* **`ChatQuery` (Active logs):** Real-time telemetry capturing RAG prompt latency (avg: ~15ms), citation volume, and user inquiries.

---

## 2. Corporate Image

### 2.1. Brand Identity
* **Product Name:** **FinancialRAG**
* **Brand Slogan:** *"Real-Time Market Intelligence Powered by Financial AI & FinBERT Sentiment"*
* **Isotype / Logo Concept:** An emerald-hued neural node overlaid with stock candlestick vectors, representing the fusion of quantitative Alpha trading and natural language sentiment processing.

### 2.2. Color Palette

| Role | Color Name | Hex Code | Purpose / UI Application |
| :--- | :--- | :---: | :--- |
| **Primary Accent** | Emerald Green | `#34d399` / `#10b981` | Positive returns, Bullish FinBERT badges, High-Conviction tags, CTAs |
| **Negative Accent**| Crimson Red | `#f87171` / `#ef4444` | Negative returns, Bearish sentiment tags, Warning states |
| **Dark Canvas** | Midnight Navy | `#040d1a` / `#071428` | Background, card containers, persistent sidebar backdrop |
| **Borders & Dividers**| Slate Navy | `#0d2040` / `#1a3a6e` | Card borders, table dividers, interactive modal borders |
| **Text Primary** | Pure White / Silver | `#ffffff` / `#e2e8f0` | Stock tickers, numerical values, main titles |
| **Text Muted** | Slate Gray | `#64748b` / `#94a3b8` | Metadata, subtitles, source names, latency badges |

### 2.3. User Interfaces (Integrated Brand Experience)
1. **Home / RAG Assistant (`/`):** Unified conversational interface with quick suggestion chips, live S&P 500 top-predicted cards with sentiment badges, and source-cited chat streaming.
2. **Portfolio Management (`/portfolio/`):** Sortable table of 60 active equities, dynamic YTD calculation, High-Conviction badges (`[65% Conviction]`), and click-to-open 30-day interactive performance modal.
3. **News Feed (`/newsfeed/`):** Live full-text search across 1,322 verified articles, category tabs, and FinBERT sentiment badges.
4. **Model Analytics (`/analytics/`):** Real-time KPI banner (Hit Rate, Information Coefficient, RMSE, MAE, Meta-Labeling conviction card), 14-day market fluctuation chart, and 7-color news distribution donut.
5. **System Settings (`/settings/`):** Toggleable news sources with real-time session persistence.

---

## 3. Repository

* **GitHub Repository:** [https://github.com/JerFGa/p1](https://github.com/JerFGa/p1)
* **Active Branches:**
  * `master`: Stable production release.
  * `development`: Active feature integration branch (all MVP code merged and validated).

### 3.1. Clean Dependencies (`requirements.txt`)
```text
Django==6.1.1
python-dotenv>=1.0.0
numpy
pandas
scikit-learn
lightgbm>=4.0.0
torch
transformers>=4.40.0
requests>=2.31.0
matplotlib
seaborn
plotly
yfinance
ta
```

### 3.2. Program Execution Instructions

```bash
# 1. Clone repository
git clone https://github.com/JerFGa/p1.git
cd p1/financialrag

# 2. Setup Virtual Environment
python3 -m venv venv
source venv/bin/activate

# 3. Install Required Dependencies
pip install -r requirements.txt

# 4. Configure Environment Variables
cp .env.example .env

# 5. Execute Database Migrations
python manage.py migrate

# 6. Verify System Tests (8/8 passing)
python manage.py test core

# 7. Start Local Development Server
python manage.py runserver 0.0.0.0:8000
```
*Application available at:* `http://localhost:8000`

---

## 4. Usability & User Experience Acceptance Test

### 4.1. System Information
* **System Name:** FinancialRAG
* **Evaluated Version:** MVP v1.0.0
* **Evaluation Date:** September 2026

### 4.2. General Objective of the Test
Evaluate how effectively, efficiently, and satisfactorily target users (financial analysts and retail investors) can navigate the system, query the RAG assistant, inspect model predictions, and evaluate news sentiment.

### 4.3. Scope of Evaluation
* **In-Scope Modules:** RAG Chatbot, Portfolio Explorer & Modal Chart, Newsfeed Search & Article Reader, Analytics Dashboard, and Settings persistence.
* **Out-of-Scope:** User registration/login (intentionally session-based for MVP frictionless demo), live brokerage order execution.

### 4.4. Input & Output Criteria
* **Input Criteria:** Standard desktop/laptop browser (Google Chrome / Firefox), active internet connection, pre-populated database with 21k predictions and 1.3k articles.
* **Output Criteria:** Task completion rate $\ge 90\%$, time-on-task under 90 seconds per flow, System Usability Scale (SUS) score $\ge 80/100$, zero unhandled exceptions.

### 4.5. User Profile Definition
* **User 1 (Junior Quantitative Analyst - Age 23):** Moderate financial experience, familiar with P/E ratios, stock tickers, and machine learning concepts. Uses desktop environment.
* **User 2 (Retail Investor - Age 31):** Basic financial literacy, active in retail trading platforms, interested in clear explanations without excessive mathematical jargon. Uses laptop environment.

### 4.6. Test Procedure & Scenarios
Users performed four sequential predefined tasks:
1. **Task 1 (RAG Query):** Ask the Assistant: *"How is NVDA performing and what are the latest news?"* Verify citations `[1]`.
2. **Task 2 (Portfolio Drilldown):** Filter the portfolio for *"AAPL"*, click the row, and inspect the 30-day predicted vs. actual return curve.
3. **Task 3 (Newsfeed Filtering):** Search for *"earnings"* in the newsfeed and open an article with a Bullish badge.
4. **Task 4 (Model Verification):** Navigate to Analytics and identify the Hit Rate of the High-Conviction strategy.

### 4.7. Test Execution Results

| Metric / Attribute | User 1 (Analyst) | User 2 (Retail Investor) | Target Benchmark |
| :--- | :---: | :---: | :---: |
| **Task 1 Completion Time** | 22 seconds | 35 seconds | $< 60\text{ s}$ |
| **Task 2 Completion Time** | 18 seconds | 27 seconds | $< 45\text{ s}$ |
| **Task 3 Completion Time** | 14 seconds | 21 seconds | $< 30\text{ s}$ |
| **Task 4 Completion Time** | 12 seconds | 19 seconds | $< 30\text{ s}$ |
| **Task Completion Rate** | 100% (4/4) | 100% (4/4) | $\ge 90\%$ |
| **Number of Errors / Misclicks** | 0 | 1 (clicked column header instead of row) | $\le 2$ |
| **SUS Score (System Usability Scale)** | **92.5 / 100 (Grade A+)** | **87.5 / 100 (Grade A)** | $\ge 80.0$ |

### 4.8. Qualitative Feedback & Improvement Opportunities
* **Strengths:** Blazing fast RAG responses (~15ms latency), clear visual distinction between Bullish/Bearish sentiment, elegant dark navy color scheme, instant interactive Chart.js modal.
* **Pain Points Identified:** User 2 wondered if the table could have an explicit "View Chart" button rather than clicking anywhere on the row.
* **Action Implemented:** Added an explicit `Chart ›` button in every row of the Portfolio table.

---

## 5. Project Management

### 5.1. Sprint Backlog & User Stories (HUs)

| ID | User Story Title | Estimation | Status | Assigned |
| :--- | :--- | :---: | :---: | :---: |
| **HU01** | Search and Explore S&P 500 Company Information | 3 pts | **Done** | Development Team |
| **HU02** | Query Financial Information with RAG & Source Citations | 5 pts | **Done** | Development Team |
| **HU03** | Visualize 30-Day Historical Performance & Return Curves | 5 pts | **Done** | Development Team |
| **HU04** | Explore Model Predictions with High-Conviction Meta-Labeling | 8 pts | **Done** | Development Team |
| **HU05** | Filter & Read Verified News with FinBERT Sentiment Badges | 3 pts | **Done** | Development Team |
| **HU06** | System Telemetry & Model Evaluation Analytics Dashboard | 5 pts | **Done** | Development Team |
| **HU07** | Configuration Persistence & Dynamic Source Selection (.env) | 3 pts | **Done** | Development Team |

### 5.2. Weekly Meetings & Standups
* **Week 10 Sprint (Architecture Alignment & ML Pipeline):**
  * Integrated Variant C LightGBM with FinBERT features and created hybrid RAG service.
  * Implemented Chart.js frontends and verified responsive navigation containers.
  * Resolved SQLite concurrency lock using bulk transactions.
* **Week 11 Sprint (MVP Usability & Deliverable 3 Review):**
  * Decoupled `.env` configuration, eliminated hardcoded credentials, and generated UML Draw.io architecture diagrams.
  * Executed acceptance testing protocol with end users and calculated SUS usability metrics.

### 5.3. Sprint Retrospective
* **What to Continue Doing (Best Practices):**
  * Two-stage ML stacking (separating base quantitative signals from NLP sentiment filters).
  * Automated unit testing in CI before committing to `development`.
  * Context-processors for global real-time telemetry.
* **What to Start Doing (Improvements):**
  * Direct streaming token generation when integrating Ollama local LLM.
  * Triple-Barrier dynamic labeling for multi-day swing horizons.
* **What to Stop Doing (Bottlenecks):**
  * Hardcoding settings or model flags inside source code (fully resolved via `.env`).
  * Creating GitHub issues in Spanish or with outdated requirements.

---

## 6. Sprint Review & Demonstration

### 6.1. Product Pitch
FinancialRAG bridges the gap between raw quantitative market factors and unstructured real-time news flow. By augmenting a 158-factor quantitative baseline with FinBERT sentiment intelligence, the system elevates directional hit rate from a 50.04% baseline up to **65.35%** on high-conviction trades, explaining every signal in natural language with verified press citations.

### 6.2. Live Demo Script (Class Presentation)
1. **Introduction (1 min):** Present problem, team members, and the hybrid AI architecture.
2. **RAG Workflow (1.5 min):** Send natural language query *"Analyze AAPL recent sentiment and projected return"*. Highlight instant response with numbered citations `[1]`, `[2]`.
3. **Portfolio & Conviction Badges (1.5 min):** Filter portfolio table, demonstrate the `[65% Conviction]` High-Conviction badge, and click to reveal the 30-day interactive performance curve.
4. **Analytics & Metrics (1 min):** Walk through the live KPIs (52.28% global Hit Rate, 65.35% conviction accuracy, +0.4384 IC) and verified source distribution donut chart.
