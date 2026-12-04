# Mouza AlDarmaki | Applied AI

My work spans computer vision, aviation operations, and AI evaluation.

## Selected Open-Source Work

- **IBM AssetOpsBench** — Designed a benchmark scenario that tests whether an AI agent uses only sensor readings available at the time of a maintenance decision. [Pull request #741](https://github.com/IBM/AssetOpsBench/pull/741)
- **AWS Labs GluonTS** — Wrote a regression test that checks whether saving and reloading a TiDE forecasting model preserves its quantile predictions. [Pull request #3376](https://github.com/awslabs/gluonts/pull/3376)
- **Microsoft VS Code Python** — Proposed a fix that preserves test IDs when the Python extension rediscovers nested tests. [Pull request #26330](https://github.com/microsoft/vscode-python/pull/26330)

### Case study: what did the planner know at the time?

When a maintenance planner filed a work order about a suspected chiller fault, were there any recent sensor readings they could have checked? I traced the order to the sensor named in its description. Its previous 24 hours contained **zero readings** when the report was filed and **96** at a later review.

I checked the scoring rule with an intentionally wrong answer that reused those 96 readings at the earlier date. The evaluator rejected it. The scenario tests whether an agent respects the evidence available at the time of a decision. [Scenario and regression test](https://github.com/IBM/AssetOpsBench/pull/741/files)

## 🚀 Featured Projects

### ✈️ Airport AI Operations Agent
🔗 Link: https://github.com/oj9o/airport-ai-operations-agent

- AI-powered airport operations assistant built using Generative AI and Agentic AI concepts
- Demonstrates Retrieval-Augmented Generation (RAG) workflows for aviation operations support
- Integrates operational knowledge retrieval and intelligent response generation
- Supports airport-related decision-making and operational awareness use cases
- Built using Python, Streamlit, LangChain concepts, vector databases, and LLM technologies
- Showcases practical application of AI agents in aviation and enterprise environments
- Combines Generative AI, retrieval systems, operational intelligence, and intelligent automation

---

### 🚨 Airport Operations Intelligence Platform
🔗 Link: https://github.com/oj9o/airport-operations-intelligence-platform

- AI-powered airport incident analysis and operational decision-support platform
- Classifies airport incidents and assesses operational risk levels
- Generates executive briefings and passenger communication drafts automatically
- Visualizes operational impact across airport departments through interactive dashboards
- Supports aircraft accidents, security incidents, airspace closures, weather events, medical emergencies, and flight delays
- Includes risk scoring, priority assignment (P1–P4), and operational KPI monitoring
- Built using Python, Streamlit, OpenAI API, Pandas, and Plotly
- Combines Generative AI, operational intelligence, risk assessment, and decision-support workflows

---

### 🛫 AI-Powered Runway Risk Detection System
🔗 Link: https://github.com/oj9o/runway-ai-system

- Real-time object detection using YOLOv8
- Risk scoring and decision-making system (LOW / MEDIUM / CRITICAL)
- Detects runway conflicts and uncertain objects
- Visual heatmap for risk zones
- Includes decision intelligence layer for real-world risk simulation
- Combines computer vision with decision intelligence for safety-critical environments
- Designed for aviation safety monitoring and runway risk awareness

---

### 🔐 Smart Data Protection & Risk Analysis System
🔗 Link: https://github.com/oj9o/smart-data-protection-risk-analysis-pro

- Built a system to detect suspicious login behavior and reduce security risk exposure
- Implements anomaly detection and operational security monitoring
- Generates real-time alerts for faster incident response
- Supports cybersecurity analytics and risk assessment workflows
- Demonstrates practical AI applications in security operations

---
### 📊 Insurance Cost Prediction using Machine Learning
🔗 Link: https://github.com/oj9o/insurance-cost-prediction-ml-comparison 

* Developed an end-to-end machine learning workflow to predict individual medical insurance charges.
* Performed exploratory data analysis (EDA), data preparation, and feature engineering on a real-world insurance dataset.
* Built and compared Linear Regression and Random Forest Regression models to evaluate predictive performance.
* Assessed model accuracy using MAE, RMSE, and R² performance metrics.
* Identified smoking, age, and BMI as the most influential factors affecting insurance charges through statistical analysis and feature importance.
* Demonstrated that Random Forest outperformed Linear Regression, achieving higher prediction accuracy and better overall model performance.
* Implemented using R, statistical modeling, data visualization, and machine learning techniques.

---

### 📊 AI Data Analysis Project
🔗 Link: https://github.com/oj9o/ai-data-analysis-project

- Developed Python-based data analysis and visualization workflows
- Performed data cleaning, transformation, and exploratory data analysis
- Built analytical dashboards and visual reporting tools
- Generated insights to support data-driven decision-making
- Demonstrates practical analytics and business intelligence skills

## Tools I Use

Python · OpenAI API · Streamlit · LangChain · ChromaDB · YOLOv8 · OpenCV · Pandas · NumPy · Plotly · Git & GitHub
