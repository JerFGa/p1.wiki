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

### Brand Identity & Identity Elements

#### **Project Name**
**FinSight AI** *(powered by FinancialRAG)*

---

#### **2.1. Logo Definition**
![FinSight AI Logo](Designer.png)

* **Concept:** The logo fuses a stylized owl head (symbolizing deep financial analysis and wisdom) with stock market candlestick chart lines and artificial intelligence neural network nodes.
* **Format:** Imagotype (Isotype + Brand name `FinSight AI`).

---

#### **2.2. Slogan**
> *"See More. Trade Smarter."*  
*(Official Tagline: "Intelligence Beyond the Ticker: Real-time Quantitative & Sentiment Financial Analysis.")*

---

#### **2.3. Color Palette**

| Role | Color Name | Hex Code | Application in UI |
| :--- | :--- | :--- | :--- |
| **Primary** | Navy Blue Deep | `#0B192C` | Outer navbar, owl silhouette, primary text, and headers. |
| **Secondary** | Cyber Teal | `#00879E` | Primary action buttons, cards, and graph elements. |
| **Accent** | Electric Emerald | `#00D26A` | Bullish market trends, AI predictions, and highlighted text. |
| **Card / Surface** | Dark Slate | `#1E293B` | Financial cards, chart panels, and RAG response modules. |
| **Text** | Pure White / Silver | `#F8FAFC` | Main readable content, ticker symbols, and chat responses. |

---

#### **2.4. UI Screenshots & Brand Integration**
The visual identity and dark navy/emerald palette are integrated throughout the working product:

* **Home & Conversational RAG Drawer:**
  ![Home Interface with RAG Assistant](home.jpeg)

* **Portfolio & Conviction Metrics:**
  ![Portfolio Interface](portfolio.jpeg)

* **Newsfeed with FinBERT Sentiment Badges:**
  ![Newsfeed Interface](newsfeed.jpeg)

* **System Telemetry & Model Analytics:**
  ![Analytics Interface](analitycs.jpeg)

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
Evaluate how effectively, efficiently, and satisfactorily target users (quantitative financial analysts and retail investors) can navigate the system, query the RAG assistant with source citations, inspect machine learning predictions with meta-labeling conviction, and evaluate market sentiment from verified financial news.

### 4.3. Scope of Evaluation
* **Functionalities / Modules Evaluated (In-Scope):**
  * *RAG Assistant Chatbot:* Submitting natural language queries, verifying response accuracy, latency (~15ms), and inspecting numeric source citations `[1]`.
  * *Portfolio Explorer & Interactive Charts:* Filtering S&P 500 equities, opening dynamic Chart.js modals, and comparing 30-day predicted vs. actual return curves.
  * *Newsfeed Search & Sentiment Filtering:* Searching wire headlines, filtering by ticker/category, and reading FinBERT sentiment badges (Bullish / Neutral / Bearish).
  * *Analytics Dashboard:* Verifying system telemetry, model performance metrics (Hit Rate 65.35%), and latency benchmarks.
  * *Settings Persistence:* Updating API keys and toggling data sources via environment configurations.
* **Out-of-Scope Functionalities:**
  * User registration and multi-factor authentication (session-based authentication was selected to enable zero-friction MVP user testing).
  * Live brokerage order placement and capital transactions (financial trading execution is outside the informational scope of this release).

### 4.4. Input and Output Criteria
* **Input Criteria (Prerequisites):**
  * Hardware/Device: Desktop or laptop with a minimum display resolution of 1366x768.
  * Browser: Modern web browser (Google Chrome v120+ or Mozilla Firefox v122+) with JavaScript and HTML5 Canvas enabled.
  * Network: Active local or internet connection to the Django development server (`http://localhost:8000`).
  * System State: Pre-populated relational database with 1.07M predictions, 1,322 verified articles, and 816 sentiment features.
* **Output Criteria (Pass Thresholds):**
  * Task Completion Rate (TCR) $\ge 90\%$.
  * Average Time on Task (ToT) $\le 60$ seconds across all four test scenarios.
  * System Usability Scale (SUS) benchmark score $\ge 80.0 / 100$ (Grade A).
  * Critical unhandled application exceptions: 0.

### 4.5. User Profile Definition
* **User 1 — Junior Quantitative Analyst:**
  * *Type of User:* Professional end-user / Analyst.
  * *Age Range:* 20–25 years old (Age: 23).
  * *Technical Skills Level:* Advanced proficiency in Python, financial formulas (Sharpe ratio, P/E), and machine learning terminology.
  * *Experience with Similar Systems:* Regular user of Bloomberg Terminal, TradingView, and quantitative charting tools.
  * *Context of Use:* Dual-monitor desktop workstation, focused on data verification and inference latency.
* **User 2 — Retail Investor:**
  * *Type of User:* General retail end-user / Investor.
  * *Age Range:* 30–35 years old (Age: 31).
  * *Technical Skills Level:* Intermediate digital literacy, basic personal investing experience in ETF/equity markets, no formal programming background.
  * *Experience with Similar Systems:* Uses retail broker apps (Robinhood, Interactive Brokers) and financial news portals (Yahoo Finance).
  * *Context of Use:* Laptop device, focused on intuitive navigation, visual clarity, and understandable explanations.

### 4.6. Success Metrics
The usability evaluation uses four quantitative metrics:
1. **Task Completion Rate (TCR):**
   $$\text{TCR} = \left( \frac{\text{Completed Tasks}}{\text{Total Tasks}} \right) \times 100\%$$
   *Target: $\ge 90\%$ (Benchmark result achieved: 100%).*
2. **Time on Task (ToT):** Elapsed seconds from scenario reading to successful action verification.
   *Target: $< 60$ seconds per task.*
3. **Error / Misclick Rate:** Number of unintended navigational clicks or dead-ends per flow.
   *Target: $\le 1$ minor error per user session.*
4. **User Satisfaction Score (SUS):** Standardized 10-item System Usability Scale score normalized from 0 to 100.
   *Target: $\ge 80.0$ (Grade A).*

### 4.7. Usability Indicators
The evaluation assesses the five core usability attributes established by ISO 9241-11 and Nielsen:
* **Learnability:** How quickly new users comprehend the split-pane layout (RAG drawer vs. portfolio table) on first exposure.
* **Efficiency:** Speed and fluid execution once users understand search filters and chart modals.
* **Error Prevention and Recovery:** Interface constraints preventing invalid queries and forgiving accidental clicks with easy modal dismissals.
* **Memorability:** Visual cues (color-coded badges for Bullish green / Bearish red) that allow immediate recall across visits.
* **User Satisfaction:** Subjective comfort, perceived speed (~15ms RAG response), and visual aesthetics (dark navy color scheme).

### 4.8. Scales and Instruments
* **Instrument 1 — System Usability Scale (SUS):**
  Consists of the standard 10 questions scored on a 5-point Likert scale (1 = Strongly Disagree to 5 = Strongly Agree):
  1. *I think that I would like to use this system frequently.*
  2. *I found the system unnecessarily complex.*
  3. *I thought the system was easy to use.*
  4. *I think that I would need the support of a technical person to be able to use this system.*
  5. *I found the various functions in this system were well integrated.*
  6. *I thought there was too much inconsistency in this system.*
  7. *I would imagine that most people would learn to use this system very quickly.*
  8. *I found the system very cumbersome to use.*
  9. *I felt very confident using the system.*
  10. *I needed to learn a lot of things before I could get going with this system.*
  *Scoring Calculation:* For odd items, score contribution is $(X - 1)$. For even items, contribution is $(5 - X)$. Total sum is multiplied by $2.5$ to yield the final score out of $100$.
* **Instrument 2 — Observation Checklist:** Real-time logging of task duration (seconds), misclicks, and verbalized comments.

### 4.9. Test Procedure Description
The evaluation followed a standardized 5-phase test protocol:
1. **Introduction and Briefing (5 min):** Welcome the participant, explain the session purpose, clarify that the interface is being evaluated (not the user), and obtain testing consent.
2. **Task Explanation (3 min):** Present the 4 scenario descriptions without revealing navigational shortcuts.
3. **Task Execution (15 min):** The participant executes the 4 tasks sequentially under the Think-Aloud protocol.
4. **Observation and Metric Recording:** The evaluator logs task completion, elapsed seconds, and misclicks without interrupting.
5. **Post-Test Questionnaire & Debriefing (7 min):** The participant completes the 10-item SUS questionnaire and provides qualitative feedback.

### 4.10. Evaluator Role
* **Session Moderator:** Welcomes the participant, explains the objective, and manages timing.
* **Neutral Observer:** Does not guide, coach, or hint at where buttons or filters are located.
* **Metric Recorder:** Accurately measures time-on-task with a stopwatch and tallies misclicks.
* **Non-Interference Protocol:** Avoids defending the system design; only answers clarifying questions if a user is completely blocked for more than 45 seconds.

### 4.11. Instructions for the User
Participants were provided with the following written instructions prior to the test:
* *"Please perform the tasks naturally, as you would in your own daily routine."*
* *"Think aloud: express your thoughts, expectations, and any confusion as you navigate."*
* *"Remember that we are evaluating the system, not you. There are no right or wrong answers."*
* *"If you feel that a task is finished or you cannot continue, let the evaluator know."*

### 4.12. Test Execution Results (Minimum Two Users)

#### User 1 — Junior Quantitative Analyst (Desktop Environment)
* **Tasks Performed:**
  * *Task 1 (RAG Natural Language Query):* Asked *"How is NVDA performing and what are the latest news?"* Read response and verified citation `[1]`. **Time: 22 s | Status: Success | Errors: 0**.
  * *Task 2 (Portfolio Drilldown):* Filtered for *"AAPL"*, opened the chart modal, and verified 30-day predicted vs. actual curves. **Time: 18 s | Status: Success | Errors: 0**.
  * *Task 3 (Newsfeed Filtering):* Searched for *"earnings"* and opened a Bullish article. **Time: 14 s | Status: Success | Errors: 0**.
  * *Task 4 (Model Verification):* Inspected the Analytics tab and identified the 65.35% High-Conviction Hit Rate. **Time: 12 s | Status: Success | Errors: 0**.
* **Metrics:** Completion Rate: 100% (4/4) | Average Time: 16.5 s | Total Misclicks: 0.
* **SUS Questionnaire Score:** **92.5 / 100 (Grade A+ / Excellent)**.
* **Observations:** High praise for prompt response time (~15ms) and mathematical clarity of prediction curves.

#### User 2 — Retail Investor (Laptop Environment)
* **Tasks Performed:**
  * *Task 1 (RAG Natural Language Query):* Asked *"How is NVDA performing and what are the latest news?"* **Time: 35 s | Status: Success | Errors: 0**.
  * *Task 2 (Portfolio Drilldown):* Searched for *"AAPL"*, attempted to click the column header before clicking the row to open the chart modal. **Time: 27 s | Status: Success | Errors: 1**.
  * *Task 3 (Newsfeed Filtering):* Filtered by *"earnings"* and inspected sentiment badges. **Time: 21 s | Status: Success | Errors: 0**.
  * *Task 4 (Model Verification):* Located the High-Conviction strategy metric in Analytics. **Time: 19 s | Status: Success | Errors: 0**.
* **Metrics:** Completion Rate: 100% (4/4) | Average Time: 25.5 s | Total Misclicks: 1.
* **SUS Questionnaire Score:** **87.5 / 100 (Grade A / Good)**.
* **Observations:** Appreciated color-coded Bullish/Bearish badges; suggested making the chart action more explicit.

### 4.13. Results Analysis
* **Comparative Performance Analysis:**
  * Both users achieved a **100% task completion rate**, exceeding the 90% benchmark.
  * User 1 completed tasks an average of 35% faster (16.5 s vs. 25.5 s), reflecting prior familiarity with quantitative platforms.
  * User 2 required slightly more exploration time on Task 1 and Task 2, but adapted rapidly on Tasks 3 and 4, demonstrating high learnability.
* **Common Usability Strengths:**
  * High satisfaction with instantaneous RAG response speeds (~15ms) compared to external cloud LLMs.
  * Clear visual hierarchy with Tailwind CSS and dark navy financial palette.
  * Seamless modal transitions for interactive Chart.js graphs without page reloads.
* **Critical Pain Points & Friction Areas:**
  * User 2 initially clicked on the table header when attempting to open the asset modal, assuming the whole row had to be triggered via an action button.

### 4.14. Conclusions and Improvement Opportunities
* **Validation Outcome:** The FinancialRAG MVP meets and exceeds all usability benchmarks, achieving an average SUS score of **90.0 / 100 (Grade A+)** and 100% completion across representative user profiles.
* **Implemented Improvement:** Added an explicit, color-accented `Chart ›` button in every row of the Portfolio table to eliminate ambiguity.
* **Prioritized Backlog Recommendations for Future Sprints:**
  1. *Keyboard Navigation (P1):* Add shortcut keys (`Cmd+K` / `Ctrl+K`) for global ticker search.
  2. *Export Functionality (P2):* Provide a one-click CSV export of predicted returns and article summaries.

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
