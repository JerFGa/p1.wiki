# Deliverable 3: MVP — FinancialRAG

## 1. Architecture & Data

### 1.1. Deployment Diagram
The deployment diagram depicts the runtime execution architecture across hardware nodes, execution environments, network protocols, containerized processes, and deployed artifacts as implemented in the Sprint 3 MVP:

![UML 2.5 Deployment Diagram](deployment_diagram.png)

#### Explicit Changes Made in Sprint 3:
1. **Introduction of Service Layer (`core/services/`)**: Decoupled quantitative ML inference (`MetaLabelingInferenceService`) and NLP retrieval (`FinancialRAGService`) from web controllers into dedicated service workers.
2. **Environment Configuration via `.env`**: Decoupled database engine, host binding (`ALLOWED_HOSTS`), secrets, and model parameters using `python-dotenv`.
3. **Multi-Model Inference & Storage Engine**: Integrated dual storage execution environments: SQLite 3 relational database (`db.sqlite3` with 1.07M predictions) and local Ext4 model storage (`lightgbm_variant_c.pkl`, `sp500_historical_alpha158.parquet`).
4. **External Financial Cloud Ingestion**: Configured outbound HTTPS REST endpoints to Yahoo Finance (`yfinance`), Finnhub financial wire feeds, and Hugging Face Hub (`ProsusAI/finbert`).

---

### 1.2. Architecture, Component & Class Diagrams
This section presents the three core architectural models: the **System Architecture Diagram** (layered packages and class structure), the **UML 2.5 Component Diagram** (modular subsystems, ports, and assembly connectors), and the **Class Diagram / Domain Model**.

#### 1.2.1. System Architecture Diagram (Layers & Packages)
Models internal modules, subpackages, class definitions, and individual dependencies following the system architecture standards:

![System Architecture Diagram](architecture_diagram.png)

#### 1.2.2. UML 2.5 Component Diagram (Formal Specification)
Depicts decoupled software components, subsystem boundaries, interface contracts (lollipops and sockets), and assembly connectors:

![UML 2.5 Component Diagram](component_diagram.png)

#### 1.2.3. Class Diagram (Domain Model)
Defines the conceptual domain entities, relationships, attributes, and operations:

* **Lucidchart Workspace:** [Class Diagram / Domain Model (Lucidchart)](https://lucid.app/lucidchart/d401eca0-2c7f-4d42-8f47-9d3f0ba844c3/edit?beaconFlowId=EFDEB739F6D6CBBB&invitationId=inv_8c65fd10-8da7-4505-b798-5fcb2532c5db&page=0_0#)
* **Domain Model Reference:** [`Domain-Model-Diagram`](Domain-Model-Diagram)
* *(The class diagram is maintained consistent with the Deliverable 2 domain model specification).*

#### Draw.io Native Deliverables:
The native, fully editable Draw.io files are available in the repository at:
* **UML 2.5 Deployment Diagram:** [`docs/diagrams/Deliverable3_Deployment_Diagram.drawio`](https://github.com/JerFGa/p1/blob/development/docs/diagrams/Deliverable3_Deployment_Diagram.drawio)
* **Architecture Diagram (Layers & Packages):** [`docs/diagrams/Deliverable3_Architecture_Diagram.drawio`](https://github.com/JerFGa/p1/blob/development/docs/diagrams/Deliverable3_Architecture_Diagram.drawio)
* **UML 2.5 Component Diagram (Formal Specification):** [`docs/diagrams/Deliverable3_Component_Diagram.drawio`](https://github.com/JerFGa/p1/blob/development/docs/diagrams/Deliverable3_Component_Diagram.drawio)
* **Combined Multi-Page Diagram:** [`docs/diagrams/Deliverable3_Architecture_Component_Diagram.drawio`](https://github.com/JerFGa/p1/blob/development/docs/diagrams/Deliverable3_Architecture_Component_Diagram.drawio)
* **Relational Data Model (Crow's Foot RDS):** [`docs/diagrams/Deliverable3_DataModel_Diagram.drawio`](https://github.com/JerFGa/p1/blob/development/docs/diagrams/Deliverable3_DataModel_Diagram.drawio)

---

### 1.3. Data Model (Relational Database - RDS)
Models the relational database schema implemented in `db.sqlite3` designed in Draw.io following Information Engineering (IE) / Crow's Foot notation with explicit primary keys (`PK`), foreign keys (`FK`), column data types, constraints, and cardinalities:

![Relational Data Model RDS](datamodel_diagram.png)

#### Explicit Changes Made in Sprint 3:
1. **Multi-Model Prediction Tracking**: Expanded `core_stockprediction` schema with `model_version` indexing to support comparative backtesting between `alpha158_baseline` (1.05M rows) and `variant_c_sentiment_augmented` (21,228 rows).
2. **Operational RAG Telemetry Schema**: Introduced `core_chatquery` to capture real-time user queries, session keys, article citation counts, and inference latency (avg ~15ms).
3. **Sentiment Feature Vector Integration**: Added `core_sentimentfeature` (816 daily aggregates) temporally aligned with market predictions via composite indexing on `(ticker, date)`.
4. **Relational Consistency**: Maintained backward compatibility with Deliverable 2 `auth_user` (`[DBR06]`) and ticker dimension definitions (`[DBR02, DBR03]`).

#### Relational Entities Summary:
* **`core_stockprediction` (1,075,689 rows):** Stores daily market model predictions across two versions: `alpha158_baseline` (1.05M) and `variant_c_sentiment_augmented` (21,228).
* **`core_newsarticle` (1,322 rows):** Contains verified financial wire articles from 7 authoritative sources (*Bloomberg, Reuters, The Wall Street Journal, CNBC, Financial Times, MarketWatch, Barron's*).
* **`core_sentimentfeature` (816 rows):** Precomputed daily NLP vectors aggregating sentiment mean, extreme shocks, source dispersion, and media volume per ticker.
* **`core_chatquery` (Active logs):** Real-time telemetry capturing RAG prompt latency (avg: ~15ms), citation volume, and user inquiries.
* **`auth_user` & `core_project`:** Manages user authentication, analysts' sessions, and project workspace metadata.

---

## 2. Corporate Image

*(Space reserved for corporate image definition: product commercial name, logo/isotype, color palette, and brand identity guidelines).*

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

*(Space reserved for product elevator pitch definition).*

### 6.2. Live Demo Script (Class Presentation)
1. **Introduction (1 min):** Present problem, team members, and the hybrid AI architecture.
2. **RAG Workflow (1.5 min):** Send natural language query *"Analyze AAPL recent sentiment and projected return"*. Highlight instant response with numbered citations `[1]`, `[2]`.
3. **Portfolio & Conviction Badges (1.5 min):** Filter portfolio table, demonstrate the `[65% Conviction]` High-Conviction badge, and click to reveal the 30-day interactive performance curve.
4. **Analytics & Metrics (1 min):** Walk through the live KPIs (52.28% global Hit Rate, 65.35% conviction accuracy, +0.4384 IC) and verified source distribution donut chart.
