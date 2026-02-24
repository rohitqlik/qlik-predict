---
name: qlik-predict
description: "Guide ML experiments using Qlik Predict (AutoML) on Qlik Cloud. Covers ideation, problem definition, data preparation, feature engineering, model evaluation, and iterative improvement. Can generate comprehensive ML Enhancement Strategy reports (HTML) for apps and datasets. Trigger when user mentions Qlik Predict, Qlik AutoML, ML experiments on Qlik Cloud, or predictive analytics on Qlik. Also trigger when: (1) user provides columns or data and asks what ML could do, (2) MCP returns a Qlik app or Data Product and user asks about predictions, (3) user describes an industry wanting ML use cases, (4) user is workshopping predictive/prescriptive analytics, (5) user needs help preparing data, engineering features, or improving a Qlik Predict model, (6) user requests an ML strategy report, roadmap, or presentation. Default to Qlik load script or Data Flows for data prep unless user requests Python/SQL."
---

# Qlik Predict ML Advisor

## Overview

Qlik Predict is the automated machine learning capability within Qlik Cloud. It trains ML models, deploys
them, and generates predictions without code. This skill guides users through the full experiment lifecycle.

**Experiment types (ranked by maturity and preference):**

1. **Binary classification** (strongest) — Target has exactly 2 unique values. E.g., Churn Yes/No. Scored by F1, accuracy, ROC-AUC.
2. **Regression** (strong) — Target is numeric with >10 unique values. E.g., predict revenue. Scored by R², MAE.
3. **Multiclass classification** (niche) — Target has 3–10 categorical values. E.g., customer segment. Scored by F1 Macro.
4. **Multivariate time series** (niche) — Predict future numeric values at specific dates. Scored by MASE, MAE.

> **Forecasting rule:** Always recommend **two experiments** — one as a **regression** problem (aggregated features predicting a numeric outcome) and one as a **time series** experiment.

## Workflow

Determine which phase the user is in, then follow the corresponding guidance.

**Phase 1 — Ideation & Use-Case Discovery**
Read [references/use-case-patterns.md](references/use-case-patterns.md) for industry templates and ideation frameworks.

- User provides columns, sample data, industry description, or asks "what can ML do?"
- Suggest 3–5 concrete ML questions with specific targets, experiment types, and business value.
- Frame using the Qlik Predict structured framework: *"Predict [target] given [features] at the [grain] level."*
- For workshops: facilitate structured brainstorming, score candidates on data availability, business impact, and feasibility, then converge.

**Phase 2 — Problem Definition & Refinement**

- Narrow from multiple candidates to one well-defined ML question.
- Define the dataset grain (one row = one what?).
- Confirm target column meets Qlik Predict requirements (2 values → binary, 3–10 → multiclass, numeric >10 unique → regression).
- Verify features will be available at prediction time (no future leakage).
- For forecasting, discuss both regression and time series approaches side by side.

**Phase 3 — Data Preparation & Feature Engineering**
Read [references/data-prep-feature-engineering.md](references/data-prep-feature-engineering.md) for detailed guidance, Qlik script examples, and Data Flow patterns.

- Guide dataset structuring: each row = one observation at the defined grain.
- Provide Qlik load script or Data Flow examples for transformations.
- Covers: aggregation, lag/window features, date engineering, encoding, leakage prevention, outlier handling, class imbalance strategies.

**Phase 4 — Model Evaluation & Iterative Improvement**
Read [references/model-evaluation-improvement.md](references/model-evaluation-improvement.md) for scoring interpretation, refinement strategies, and deployment guidance.

- Interpret scores, permutation importance, and SHAP values.
- Guide version refinement: exclude leaky/noisy features, adjust feature types, toggle optimization settings.
- Advise on deployment, alias management, and data drift monitoring.

**ML Strategy Report Generation**
Read [references/ml-strategy-report-generation.md](references/ml-strategy-report-generation.md) for comprehensive guidance on creating executive-ready ML enhancement strategy reports.

- Generate when user requests formal ML strategy, roadmap, or presentation
- ALWAYS analyze actual app/dataset data first before writing any content
- Use real field names, actual transaction volumes, and verified data patterns
- Create professional HTML reports with: Executive Summary, Data Model Overview, 3-5 Prioritized Use Cases (with full feature engineering details), Implementation Roadmap, Business Value projections
- Each use case must include: ML question, experiment type, feature engineering with REAL field names, Qlik code examples, expected outcomes with calculated ROI
- Reports should be data-driven, specific, actionable, and executive-ready for presentation

## Entry-Point Routing

| User Signal | Phase / Action |
|---|---|
| Provides columns/data, asks "what can ML predict?" | 1 |
| MCP returns Qlik app/data product, user asks about ML | 1 |
| Describes industry, wants ML brainstorm | 1 |
| Workshop / brainstorm session | 1 → 2 |
| Requests "ML strategy report", "ML roadmap", "presentation" | **Report Generation** |
| Says "review app for ML opportunities" + wants formal output | **Report Generation** |
| Has defined question, needs data prep help | 3 |
| Has trained model, wants to improve scores | 4 |
| Asks about forecasting | 1/2 (dual approach) |

## Key Constraints

- Qlik Predict requires **structured, tabular data** (CSV, QVD, XLSX, Parquet).
- Classification targets: 2 values (binary) or 3–10 (multiclass). Numeric >10 unique → regression.
- Time series needs consistent intervals, date index, supports ≤2 group columns, ≤180 forecast steps.
- Intelligent model optimization is default for classification/regression (not time series).
- Default to **Qlik load script** or **Data Flows** for data prep. Use Python/SQL only if user requests.
- Prefer binary classification and regression. Flag multiclass and time series as more specialized alternatives.
