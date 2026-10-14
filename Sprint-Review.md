# Sprint Review & Demonstration — FinSight IA

---

## 6. Sprint Review

### 6.1. Product Pitch
> *"In today's fast-moving equity markets, retail investors and financial analysts drown in conflicting market noise while hedge funds dominate with quantitative models. FinSight IA bridges this gap with hybrid intelligence: a real-time conversational RAG assistant backed by S&P 500 machine learning models (1.07M predictions, +0.4384 IC) and verified FinBERT news sentiment. Users can query any asset, inspect mathematical conviction, and verify every answer with direct wire citations in under 20 milliseconds. See More. Trade Smarter."*

---

### 6.2. Live Demo Script (Class Presentation)
1. **Introduction & Architecture Overview (1 min):**
   * Problem statement: financial noise vs. quantitative conviction.
   * Highlight the hybrid AI architecture (LightGBM Alpha158 + FinBERT sentiment stacking + local RAG vector retrieval).
2. **RAG Workflow & Instant Ingestion (1.5 min):**
   * Send natural language prompt: *"Analyze NVDA recent sentiment and projected return"*.
   * Demonstrate instantaneous sub-20ms response time with source citations `[1]`, `[2]` linked to Bloomberg and Reuters.
3. **Portfolio Explorer & High-Conviction Badges (1.5 min):**
   * Filter portfolio table for top liquid equities.
   * Explain the `[65% Conviction]` badge and open the 30-day interactive return modal comparing predicted vs. actual curves.
4. **Telemetry & Model KPIs (1 min):**
   * Navigate to the Analytics tab: verify 65.35% High-Conviction hit rate, live latency logs, and verified source distribution donut chart.
