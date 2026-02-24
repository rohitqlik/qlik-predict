# Use-Case Patterns & Ideation Framework

## Table of Contents
1. Structured Framework for ML Questions
2. Industry Use-Case Library
3. Column-to-Question Heuristics
4. Workshop Facilitation Guide
5. Forecasting Dual-Approach Pattern

---

## 1. Structured Framework for ML Questions

Every Qlik Predict question follows this template:

> **Predict** [target] **given** [features] **at the** [grain] **level, using** [experiment type].

**Checklist for a well-defined question:**
- Target column is clearly identified and meets type constraints.
- Grain is explicit (one row = one customer, one transaction, one month-region, etc.).
- Features are available at prediction time (no future leakage).
- Business action is clear: what will the organization *do* with the prediction?
- Experiment type is chosen (binary, regression, multiclass, or time series).

### Mapping business questions to experiment types

| Question Pattern | Experiment Type | Example Target |
|---|---|---|
| Will X happen? (yes/no) | Binary classification | `Churned` (Yes/No) |
| How much / how many? | Regression | `Revenue`, `Days_to_Close` |
| Which category? (3–10 options) | Multiclass classification | `Risk_Tier` (Low/Med/High) |
| What will the value be on date Y? | Time series + Regression | `Weekly_Sales` |

### Simplification strategies (prefer simpler experiment types)

- Instead of predicting exact revenue (regression), consider predicting revenue bracket (binary: above/below target).
- Instead of multiclass with 5 segments, consider binary: "Is this customer high-value?" (Yes/No).
- Instead of time series only, also frame as regression: "Given last 3 months' metrics, predict next month's total."

---

## 2. Industry Use-Case Library

### Retail & E-Commerce
| Use Case | Target | Type | Business Value |
|---|---|---|---|
| Customer churn prediction | `Churned` (Yes/No) | Binary | Proactive retention campaigns |
| Next purchase amount | `Order_Value` | Regression | Personalized offers, inventory planning |
| Product return prediction | `Returned` (Yes/No) | Binary | Reduce return costs, improve quality |
| Customer lifetime value tier | `CLV_Tier` (High/Med/Low) | Multiclass | Tiered marketing investment |
| Demand forecasting | `Units_Sold` | Time series + Regression | Inventory optimization |

### Financial Services
| Use Case | Target | Type | Business Value |
|---|---|---|---|
| Loan default prediction | `Defaulted` (Yes/No) | Binary | Risk management, pricing |
| Fraud detection | `Is_Fraud` (Yes/No) | Binary | Loss prevention |
| Claim amount estimation | `Claim_Amount` | Regression | Reserve allocation |
| Credit risk tier | `Risk_Category` (A/B/C/D) | Multiclass | Portfolio management |
| Revenue forecasting | `Monthly_Revenue` | Time series + Regression | Budgeting |

### Healthcare
| Use Case | Target | Type | Business Value |
|---|---|---|---|
| Patient readmission | `Readmitted_30d` (Yes/No) | Binary | Care quality, cost reduction |
| Appointment no-show | `No_Show` (Yes/No) | Binary | Scheduling optimization |
| Length of stay | `Days_In_Hospital` | Regression | Resource planning |
| Treatment outcome | `Outcome` (Improved/Stable/Declined) | Multiclass | Treatment planning |

### Manufacturing & Supply Chain
| Use Case | Target | Type | Business Value |
|---|---|---|---|
| Equipment failure prediction | `Failed_Within_30d` (Yes/No) | Binary | Preventive maintenance |
| Quality defect prediction | `Defective` (Yes/No) | Binary | Quality control |
| Lead time estimation | `Days_to_Deliver` | Regression | Planning accuracy |
| Demand forecasting by SKU | `Quantity_Ordered` | Time series + Regression | Production planning |

### HR & People Analytics
| Use Case | Target | Type | Business Value |
|---|---|---|---|
| Employee attrition | `Left_Company` (Yes/No) | Binary | Retention programs |
| Time to fill position | `Days_to_Fill` | Regression | Recruiting efficiency |
| Performance tier | `Rating` (Exceeds/Meets/Below) | Multiclass | Talent development |

### B2B / SaaS
| Use Case | Target | Type | Business Value |
|---|---|---|---|
| Opportunity close prediction | `Won` (Yes/No) | Binary | Pipeline management |
| Deal value estimation | `Deal_Amount` | Regression | Revenue forecasting |
| Customer health score (will renew?) | `Renewed` (Yes/No) | Binary | Customer success prioritization |
| MRR forecasting | `Monthly_Recurring_Revenue` | Time series + Regression | Financial planning |

---

## 3. Column-to-Question Heuristics

When given column names or sample data, apply these heuristics to discover ML questions:

**Identify potential targets:**
- Boolean / binary columns (`is_`, `has_`, `did_`, Yes/No, True/False, 0/1) → Binary classification
- Status columns with few values (`status`, `tier`, `category`, `segment`) → Multiclass or binarize
- Numeric measures (`amount`, `revenue`, `cost`, `duration`, `score`, `count`) → Regression
- Numeric + date column present → Consider time series

**Identify potential features:**
- Customer attributes (demographics, tenure, location, plan type)
- Behavioral metrics (frequency, recency, monetary, usage counts)
- Transaction history (averages, totals, trends, last N periods)
- Time-based features (day of week, month, seasonality indicators)

**Red flags to call out:**
- Columns that are consequences of the target (e.g., `cancellation_date` when predicting churn) → leakage
- Unique identifiers (customer ID, transaction ID) → exclude from features
- Free text with >10 unique values → may need encoding or removal
- Columns with >50% nulls → discuss imputation strategy or exclusion

---

## 4. Workshop Facilitation Guide

When assisting an interactive workshop to brainstorm ML use cases:

**Step 1 — Context Gathering (5 min)**
Ask: What industry? What data sources are available? What business problems keep stakeholders up at night?

**Step 2 — Divergent Brainstorm (15 min)**
- Generate 8–12 candidate questions across the organization.
- Use the industry library above as prompts.
- Frame each as: "Predict [target] given [features] at the [grain]."
- Do not filter yet — quantity over quality.

**Step 3 — Scoring & Prioritization (10 min)**
Score each candidate on a 1–3 scale across three dimensions:
- **Data availability**: Is the data accessible? Is the target column available historically?
- **Business impact**: Would acting on predictions create measurable value?
- **Feasibility**: Is the grain achievable? Are there enough rows? Is the target well-defined?

**Step 4 — Convergence (10 min)**
- Select top 1–3 candidates.
- For each, define the exact target column, grain, and key features.
- Identify the experiment type.
- Outline next steps (data sourcing, preparation timeline).

---

## 5. Forecasting Dual-Approach Pattern

When the use case involves forecasting a numeric value over time, always recommend two parallel experiments:

### Approach A: Regression Experiment
- Aggregate data to the forecast grain (e.g., one row per month per region).
- Create lag features, rolling averages, and seasonal indicators as features.
- Target is the value to forecast (e.g., `Sales_Next_Month`).
- Benefits: More control over feature engineering, explainable via SHAP, well-supported in Qlik Predict.

### Approach B: Time Series Experiment
- Structure data with a date index column and consistent time intervals.
- Optionally add group columns (e.g., Region, Product) for multivariate forecasting.
- Configure forecast window and gap.
- Benefits: Captures temporal patterns automatically, supports multi-step forecasting.

### When to prefer which
- Regression is preferred when: strong domain features exist, explainability is critical, or the forecast horizon is short (1–2 periods).
- Time series is preferred when: long multi-step forecasts are needed, multiple related series exist, or temporal autocorrelation is the dominant pattern.
- Running both and comparing provides the most robust outcome.
