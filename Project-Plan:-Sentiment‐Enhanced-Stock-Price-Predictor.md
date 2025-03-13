# Project Plan: Sentiment-Enhanced Stock Price Predictor

## Project Overview
- **Objective:** Create a prototype that analyzes sentiment from text (news/Twitter) and voice (mock earnings calls), predicts stock prices, and displays results in a dashboard.
- **Team:** 3 members (FED, BED, DME)
- **Scope:** Focus on 2-3 stocks with pre-collected data.

---

## Timeline: 48 Hours (Saturday 9 AM - Sunday 9 AM )

### **Saturday 9 AM - 12 PM: Planning & Setup (3 hrs)**
- **All:** Define scope, set up GitHub repo, assign tasks.
- **FED:** Install Streamlit/React, start dashboard layout with Copilot.
- **BED:** Set up FastAPI, scaffold Azure Functions with Copilot.
- **DME:** Gather mock data (news, tweets, audio, stock prices), prep Pandas.

### **Saturday 12 PM - 6 PM: Core Development (6 hrs)**
- **FED:** Build dashboard skeleton (sentiment graphs, prediction plots) with Copilot.
- **BED:** Code API endpoints (`/sentiment`, `/predict`) with Copilot, integrate Azure Functions.
- **DME:** Add text sentiment with Azure Cognitive Services (Copilot for API calls), start ML model (Scikit-learn).

### **Saturday 6 PM - 10 PM: Multi-Modal Integration (4 hrs)**
- **FED:** Add voice sentiment section to dashboard with Copilot styling.
- **BED:** Connect Azure Functions to Cognitive Services and Speech Services with Copilot.
- **DME:** Add voice sentiment (Azure Speech Services) with Copilot, combine text + voice for ML.

### **Saturday 10 PM - Sunday 2 AM: Prediction & Testing (4 hrs)**
- **FED:** Test dashboard with mock data, refine UI.
- **BED:** Deploy API to Azure App Service with Copilot, test updates.
- **DME:** Deploy ML model to Azure Machine Learning with Copilot, test predictions.

### **Sunday 2 AM - 6 AM: Refinement & Integration (4 hrs)**
- **All:** Integrate API → ML → Dashboard, debug with Copilot.
- **FED:** Finalize dashboard functionality.
- **BED:** Set up Azure Logic Apps automation with Copilot, secure with Azure AD.
- **DME:** Validate prediction accuracy, tweak model.

### **Sunday 6 AM - 9 AM: Documentation & Submission (3 hrs)**
- **All:** Record demo video, document Copilot/Azure usage.
- **FED:** Screenshot dashboard, prep UI slides.
- **BED:** Diagram Azure workflow, list services.
- **DME:** Explain multi-modal AI, show accuracy metrics.

---

## Task Breakdown by Role

### **Frontend Developer (FED)**
- **Tasks:** Dashboard setup (Streamlit/React), sentiment/prediction visuals, UI polish.
- **Copilot Use:** UI layouts, graph plotting.
- **Hours:** 14 (setup: 3, dev: 6, integration: 5).

### **Backend Developer (BED)**
- **Tasks:** API (FastAPI), Azure Functions, App Service deploy, Logic Apps, Azure AD.
- **Copilot Use:** API endpoints, Function triggers, security.
- **Hours:** 14 (setup: 3, dev: 6, integration: 5).

### **Data/ML Engineer (DME)**
- **Tasks:** Data prep, text sentiment (Cognitive Services), voice sentiment (Speech Services), ML model (Azure ML).
- **Copilot Use:** API calls, ML pipeline.
- **Hours:** 14 (setup: 3, dev: 6, integration: 5).

---

## Key Considerations
- **Scope:** Limit to 2-3 stocks (e.g., AAPL, TSLA) with pre-downloaded data.
- **Copilot:** Use for 70-80% of code, document efficiency gains.
- **Azure AI:** Highlight text + voice sentiment for maximum impact.
- **Fallback:** Prioritize text sentiment + ML if voice integration delays.

---

## Deliverable
- **Prototype:** Dashboard with sentiment (text + voice) and predictions for 2-3 stocks.
- **Submission:** Video demo, code repo, docs showcasing Copilot and Azure.