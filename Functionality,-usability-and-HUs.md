# System Requirements

## User Stories

### HU01 — Repeat Queries

**As a** user,  
**I want to** perform new queries after receiving a response,  
**so that** I can continue exploring financial information.

---

### HU02 — Search for a Company

**As a** user,  
**I want to** search for a company by name or stock ticker,  
**so that** I can view its financial information.

#### Acceptance Criteria

- The user can enter the name or stock ticker of a company.
- The system displays the matching results.
- The user can select a company from the results.
- The system displays the financial profile of the selected company.

---

### HU03 — View Financial Information

**As a** user,  
**I want to** view financial information about a company,  
**so that** I can understand its historical performance.

#### Acceptance Criteria

- Available financial data is displayed.
- Historical charts are displayed when sufficient data is available.
- The information corresponds to the selected company.
- The data is accompanied by its respective units and periods.

---

### HU04 — Ask a Question in Natural Language

**As a** user,  
**I want to** ask questions about a company using natural language,  
**so that** I can obtain information without having to manually search through multiple indicators.

#### Example

> How has Apple performed over the last six months?

---

### HU05 — Get an AI-Powered Explanation

**As a** user,  
**I want to** receive a simple explanation of financial information,  
**so that** I can better understand the data presented.

---

### HU06 — Query a Prediction

**As a** user,  
**I want to** view the model's prediction for a company,  
**so that** I can see the system's estimate of its future performance.

---

### HU07 — View the Ranking

**As a** user,  
**I want to** view a ranking of companies based on the model's predictions,  
**so that** I can identify which companies have the most favorable predictions.

---

### HU08 — Understand a Prediction

**As a** user,  
**I want to** know the main factors used to contextualize a prediction,  
**so that** I can better understand the model's result.

---

### HU09 — View Query History

**As a** registered user,  
**I want to** view my previous questions,  
**so that** I can retrieve analyses performed previously.

---

### HU10 — Visualize Information Graphically

**As a** user,  
**I want to** visualize data through charts,  
**so that** I can identify trends and patterns more easily than by using tables alone.

---

### HU11 — Receive Prediction Warnings

**As a** user,  
**I want to** know the limitations of predictions,  
**so that** I do not interpret the model's results as a guarantee of financial performance.

---

## 2. Usability Requirements

### RU01 — Intuitive Interface

The interface shall allow users to perform a financial query without requiring technical knowledge.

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

### RU10 — Prediction Transparency

The system shall clearly indicate when information corresponds to:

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

The system shall store basic information about the companies being queried.

### DBR02 — Stock Tickers

The system shall store the stock ticker associated with each company.

### DBR03 — Updates

The system shall store the date on which company information was last updated.

### DBR04 — Queries Performed

The system shall record queries performed by users.

### DBR05 — Query–Company Relationship

The system shall associate each query with the company being queried.

---

## 4. Functional Requirements

### FR01 — Company Search

The system shall allow users to search for a company by its name or stock ticker.

### FR02 — Display Search Results

The system shall display a list of results matching the user's search.

### FR03 — Company Selection

The system shall allow users to select a company from the list of search results.

### FR04 — Basic Company Information

The system shall display basic information about the selected company.

### FR05 — Current Stock Price

The system shall display the current stock price of the selected company.

### FR06 — Recent Financial Information

The system shall display recent financial information about the selected company.

### FR07 — Historical Query

The system shall allow users to query historical information about a company.

### FR08 — Natural Language Query

The system shall allow users to make queries using natural language.

### FR09 — Intelligent Assistant Response

The system shall generate a response from the artificial intelligence assistant based on the user's query.

### FR10 — Response Presentation

The system shall display the response generated by the artificial intelligence assistant to the user.

### FR11 — Query Multiple Companies

The system shall allow users to query information about different companies during the same session.

### FR12 — Stock Ticker Display

The system shall display the stock ticker of the selected company.

### FR13 — Economic Sector Display

The system shall display the economic sector of the selected company.

### FR14 — Information Update Date

The system shall display the date on which the queried financial information was last updated.

### FR15 — Web Access

The system shall be accessible through a web browser.

### FR16 — Information Organization

The system shall present financial information organized by category.

### FR17 — New Query

The system shall allow users to perform a new query after displaying a response.

### FR18 — Direct Query to the Assistant

The system shall allow users to query a company directly through the intelligent assistant.

### FR19 — No Results Message

The system shall display a message when a search produces no results.

### FR20 — Financial Terms Query

The system shall allow users to request basic explanations of financial terms.
