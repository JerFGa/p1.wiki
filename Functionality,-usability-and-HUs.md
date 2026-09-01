# System Requirements

## 1. User Stories

The following user stories describe the main capabilities of the system from the user's perspective. Each story focuses on a specific user need and the value provided by the system.

---

### HU01 — Search and Explore Company Information

**As a** user,  
**I want to** search for and select a company by its name or stock ticker,  
**so that** I can access its financial information in one place.

#### Acceptance Criteria

- The user can search for a company using its name or stock ticker.
- The system displays matching companies.
- The user can select a company from the search results.
- The system displays the selected company's financial profile.
- The financial profile identifies the company and its stock ticker.
- The system displays the company's economic sector when available.
- The system displays the date on which the financial information was last updated.
- If no matching company is found, the system displays an understandable message.
- The user can select a different company and continue exploring information within the same session.

---

### HU02 — Query Financial Information Using Natural Language

**As a** user,  
**I want to** ask questions about a company using natural language,  
**so that** I can obtain relevant financial information without manually searching through multiple indicators.

#### Example

> How has Apple performed over the last six months?

#### Acceptance Criteria

- The user can enter a question using natural language.
- The system identifies the company and financial information relevant to the query when possible.
- The system generates a response based on the available financial data.
- The response corresponds to the company selected or identified in the query.
- The system can answer questions about both recent and historical financial information when the required data is available.
- The user can submit another query after receiving a response.
- The system clearly indicates when a requested piece of information is unavailable.
- The system provides understandable error messages when the query cannot be processed.

---

### HU03 — Visualize and Understand Financial Information

**As a** user,  
**I want to** visualize and receive simple explanations of financial information,  
**so that** I can identify trends and understand financial data more easily.

#### Acceptance Criteria

- The system displays available financial information for the selected company.
- Historical data is presented when sufficient data is available.
- Relevant information can be represented through charts when appropriate.
- Charts include identifiable scales, labels, units, and time periods.
- Financial information corresponds to the selected company.
- The system identifies whether information represents historical data, calculated indicators, or other types of information.
- The user can request an explanation of financial concepts or indicators in natural language.
- The system explains financial information using language appropriate for users with different levels of financial knowledge.
- Technical financial terms are accompanied by contextual explanations when necessary.

---

### HU04 — Explore and Interpret Model Predictions

**As a** user,  
**I want to** view and understand the model's predictions for companies,  
**so that** I can explore potential future performance while understanding the limitations of the prediction.

#### Acceptance Criteria

- The system can display a prediction for a company when a prediction is available.
- The system clearly identifies the result as a **model prediction** rather than historical or guaranteed information.
- The system provides the relevant prediction period.
- The system provides the main factors or indicators used to contextualize the prediction when available.
- The user can view a ranking of companies based on the model's predictions when ranking data is available.
- The ranking clearly indicates that companies are ordered according to model predictions.
- The system explains prediction-related information in understandable language.
- The system displays a clear warning that predictions are estimates and do not guarantee future financial performance.
- The system does not present predictions as direct investment recommendations.
- The system indicates when a prediction cannot be generated because the required data is unavailable.

---

### HU05 — Access Previous Queries

**As a** registered user,  
**I want to** view my previous queries and analyses,  
**so that** I can retrieve information I have previously explored.

#### Acceptance Criteria

- The system allows registered users to access their query history.
- The system stores the user's previous queries.
- Each stored query is associated with the relevant company when applicable.
- The history displays enough information to identify each previous query.
- The user can select a previous query to review its associated analysis or response when available.
- The system distinguishes between the current session and saved query history when necessary.
- If the user is not authenticated, the system clearly indicates that registration or login is required to access query history.

---

### HU06 — Learn Financial Concepts

**As a** beginner user,  
**I want to** ask for explanations of financial concepts and terminology,  
**so that** I can better understand the information presented by the system.

#### Acceptance Criteria

- The user can ask the assistant to explain a financial term or concept.
- The system provides an explanation using accessible language.
- The system can provide examples when they help clarify the concept.
- The system avoids unnecessary technical terminology.
- The user can request additional clarification or ask follow-up questions.
- Explanations do not present educational information as personalized investment advice.
- The system can provide additional context when a financial concept appears in a company analysis or prediction.

---

## 2. Usability Requirements

### RU01 — Intuitive Interface

The interface shall allow users to perform financial queries without requiring technical knowledge.

### RU02 — Simple Navigation

The main functionalities shall be accessible from the dashboard or through clear navigation.

### RU03 — Understandable Language

The platform shall avoid excessively technical terminology when it is not necessary.

When financial or quantitative concepts are used, they shall be explainable through contextual information or through the AI assistant.

### RU04 — Response Time

Common queries shall produce a response within a reasonable amount of time, avoiding unnecessary waiting for the user.

### RU05 — System Feedback

When a query is being processed, the system shall clearly indicate that it is working on it.

### RU06 — Error Handling

Errors shall be presented through messages that are understandable to the user.

For example, instead of displaying `API_ERROR_502`, the system should display:

> It was not possible to retrieve information about this company at this time. Please try again later.

### RU07 — Visual Consistency

Buttons, colors, charts, tables, and navigation elements shall maintain a consistent design throughout the application.

### RU08 — Responsive Design

The platform shall adapt to different screen sizes, especially:

- Laptops.
- Tablets.
- Mobile devices.

### RU09 — Clear Visualization

Charts shall use clearly identifiable scales, labels, units, and time periods.

### RU10 — Information Transparency

The system shall clearly distinguish between:

- Historical data.
- Calculated indicators.
- Model predictions.
- AI-generated interpretations.

### RU11 — Error Prevention

The interface shall prevent invalid queries whenever possible.

For example, it should prevent users from requesting information about a company that is not part of the available data universe.

### RU12 — Accessibility

Visual elements shall maintain sufficient contrast, and text shall be readable.

Primary actions shall be clearly identifiable without relying exclusively on color.

---

## 3. Database Requirements

### DBR01 — Companies

The system shall store basic information about the companies available for querying.

### DBR02 — Stock Tickers

The system shall store the stock ticker associated with each company.

### DBR03 — Information Updates

The system shall store the date on which company information was last updated.

### DBR04 — User Queries

The system shall store queries performed by registered users.

### DBR05 — Query–Company Relationship

The system shall associate each query with the relevant company when applicable.

### DBR06 — User Accounts

The system shall store the information required to identify registered users and associate their query history with their account.

---

## 4. Functional Requirements

Functional requirements describe the specific system behavior required to support the user stories.

### FR01 — Company Search

The system shall allow users to search for a company by its name or stock ticker.

### FR02 — Display Search Results

The system shall display a list of companies matching the user's search.

### FR03 — Company Selection

The system shall allow users to select a company from the search results.

### FR04 — Company Profile

The system shall display basic information about the selected company.

### FR05 — Stock Price

The system shall display the current stock price when available.

### FR06 — Financial Information

The system shall display recent financial information about the selected company.

### FR07 — Historical Data

The system shall provide historical financial information when available.

### FR08 — Financial Charts

The system shall generate charts for financial data when sufficient data is available.

### FR09 — Natural Language Processing

The system shall allow users to submit financial questions using natural language.

### FR10 — AI Response Generation

The system shall generate responses based on the user's query and the financial information available to the system.

### FR11 — Follow-Up Queries

The system shall allow users to submit additional queries after receiving a response.

### FR12 — Financial Concept Explanations

The system shall provide explanations of financial terms and concepts when requested.

### FR13 — Prediction Generation

The system shall retrieve or generate a model prediction for a company when the required data is available.

### FR14 — Prediction Context

The system shall display the relevant factors or indicators used to contextualize a model prediction when available.

### FR15 — Prediction Ranking

The system shall generate and display a ranking of companies based on the model's predictions when ranking data is available.

### FR16 — Prediction Warnings

The system shall display warnings explaining that model predictions are estimates and do not guarantee future financial performance.

### FR17 — Query History

The system shall store and retrieve queries associated with registered users.

### FR18 — User Authentication

The system shall provide authentication mechanisms for users who want to access persistent query history.

### FR19 — Information Update Date

The system shall display the date on which the queried financial information was last updated.

### FR20 — Information Classification

The system shall identify whether displayed information corresponds to historical data, calculated indicators, model predictions, or AI-generated interpretations.

### FR21 — No Results Handling

The system shall display an understandable message when a search or query produces no results.

### FR22 — Web Access

The system shall be accessible through a web browser.

### FR23 — Information Organization

The system shall present financial information organized by relevant categories.

---

## 5. Relationship Between User Stories and Functional Requirements

User Stories and Functional Requirements serve different purposes:

- **User Stories (HU):** describe the user's goal and the value the system provides.
- **Functional Requirements (FR):** describe the specific system capabilities needed to satisfy those goals.

| User Story | Main Functional Requirements |
|---|---|
| HU01 — Search and Explore Company Information | FR01–FR06, FR19, FR21–FR23 |
| HU02 — Query Financial Information Using Natural Language | FR07, FR09–FR11, FR20–FR21 |
| HU03 — Visualize and Understand Financial Information | FR06–FR08, FR12, FR20 |
| HU04 — Explore and Interpret Model Predictions | FR13–FR16, FR20 |
| HU05 — Access Previous Queries | FR17–FR18 |
| HU06 — Learn Financial Concepts | FR12, FR20 |

This structure avoids repeating the same requirement at both levels: **the HU explains why the user needs the functionality, while the FR explains what the system must do to provide it.**
