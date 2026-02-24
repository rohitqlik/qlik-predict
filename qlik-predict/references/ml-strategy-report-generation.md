# ML Strategy Report Generation

## Overview

This guide provides a framework for generating comprehensive ML Enhancement Strategy reports that analyze Qlik apps or datasets and propose specific, actionable machine learning use cases. Reports must be data-driven, specific to the actual fields and patterns in the source data, and formatted as professional HTML documents using Qlik brand colors.

## When to Generate Strategy Reports

Trigger report generation when:
- User asks to "review the app for ML opportunities"
- User requests an "ML enhancement strategy" or "ML roadmap"
- User says "what ML can we do with this data" and wants a comprehensive report (not just a list)
- User asks for a "presentation" or "report" on ML possibilities
- After discussing multiple use cases, user wants them documented formally

## Report Generation Workflow

### Step 1: Data Discovery & Analysis (CRITICAL)

Before writing ANY content, you MUST analyze the actual data if available. If the conversation involves MCP tool calls to Qlik — reference the app / data product. If a dataset is attached, reference the file. 

For MCP:

**A. App/Dataset Metadata**
```
1. Use qlik_describe_app() or qlik_get_dataset() to get field list
2. Use qlik_list_measures() and qlik_list_dimensions() to see existing metrics
3. Use qlik_list_sheets() to understand current analysis capabilities
```

**B. Sample the Data**
```
1. Use qlik_create_data_object() to query actual data patterns
2. Check transaction volumes, date ranges, distinct values
3. Identify target candidates (binary fields, numeric measures, time series)
4. Verify data quality (nulls, cardinality, distributions)
```

**C. Map Fields to ML Patterns**
- Identify potential target variables (outcomes to predict)
- Identify feature candidates (predictors)
- Note temporal patterns (date fields, time series structure)
- Identify categorical vs numeric fields
- Spot data relationships (driver-vehicle, customer-transaction, etc.)

**Don't make assumptions about fields and use the actual field names from the app/data. When data is poor or unavailable, suggest fields that would help train a good model but clearly note if these are hypothetical.**

### Step 2: Use Case Ideation (Data-Driven)

For each potential ML use case:

**A. Validate Feasibility**
- Does the target field exist? Check distinct values (2 for binary, >10 for regression)
- Are features available at prediction time? (No future leakage)
- Is there enough historical data? (Need sufficient rows for training)
- Can you define a clear grain? (one row = one what?)

**B. Estimate Business Value**
- Use actual transaction amounts from the data
- Calculate current costs (query the data for maintenance/accident/violation totals)
- Project realistic improvement percentages
- Show the math: "20% reduction of $2.68M = $536K savings"

**C. Feature Engineering Specificity**
- List ACTUAL field names from the app as features
- Show real Qlik expressions using those exact fields
- Provide working code examples that reference the data model

### Step 3: Report Structure

Use this structure for all ML Strategy Reports. Each section below includes formatting guidance that must be followed.

---

#### Section 1: Executive Summary
- Brief overview of the opportunity
- Key statistics from ACTUAL data (transaction counts, cost totals, entity counts)
- Projected business impact with specific dollar amounts
- Display 3–4 stat cards in a row showing headline metrics (e.g., total records, annual costs, entity counts, projected savings)

---

#### Section 2: Data Model Overview

This section must present the data model as a structured visual summary, not a wall of text. Use a card-based grid layout.

**Layout:** Display each data context as a card with:
- A bold heading (context/table name) with record count
- Fields grouped into logical categories within the card (e.g., "Identifiers", "Dates", "Financials", "Categorical")
- Each field name displayed as an inline tag/chip (light background, rounded, compact) rather than bullet lists
- Key statistics called out inline where known (e.g., "342 unique assets", "$4.2M total cost")

**Data Quality Assessment Callout:** Immediately after the data context cards, include a prominent callout box that summarizes ML readiness. This should be styled as a highlighted info box (use Qlik Ocean background with white text, or a bordered callout with an icon) and cover:
- Strengths: e.g., "Rich temporal data with 3+ years of history", "Strong categorical variety for feature engineering"
- Gaps: e.g., "No pre-built binary target — will need to engineer from transaction data"
- Volume assessment: e.g., "47,000+ records provide strong training foundation"

**Template:**
```
┌─────────────────────────────────┐  ┌─────────────────────────────────┐
│ 🔧 [Context Name]              │  │ 📊 [Context Name]              │
│ [X,XXX records]                 │  │ [X,XXX records]                │
│                                 │  │                                 │
│ Identifiers:                    │  │ Identifiers:                    │
│ [Field1] [Field2] [Field3]      │  │ [Field1] [Field2]              │
│                                 │  │                                 │
│ Dates & Temporal:               │  │ Financial:                      │
│ [DateField1] [DateField2]       │  │ [CostField] [AmountField]      │
│                                 │  │                                 │
│ Metrics:                        │  │ Categorical:                    │
│ [NumericField1] [NumericField2] │  │ [CatField1] [CatField2]        │
└─────────────────────────────────┘  └─────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│ 📋 Data Quality Assessment for ML                                      │
│                                                                         │
│ ✅ Strengths: [specific strengths observed in the data]                 │
│ ⚠️ Gaps: [specific gaps or fields that need engineering]                │
│ 📊 Volume: [record count assessment and training viability]             │
└─────────────────────────────────────────────────────────────────────────┘
```

**Styling for data context cards:**
```css
.data-context-card {
    background: white;
    border-radius: 12px;
    border-top: 4px solid #006580; /* Qlik Ocean */
    padding: 24px;
    box-shadow: 0 2px 8px rgba(0,0,0,0.08);
}
.field-tag {
    display: inline-block;
    background: #f0f4f8;
    border: 1px solid #d1dce6;
    border-radius: 20px;
    padding: 4px 12px;
    margin: 3px;
    font-family: 'Courier New', monospace;
    font-size: 0.85em;
    color: #19426C;
}
.data-quality-callout {
    background: linear-gradient(135deg, #19426C 0%, #006580 100%);
    color: white;
    border-radius: 12px;
    padding: 24px;
    margin-top: 24px;
}
```

---

#### Section 3: Current Analytical Capabilities
- List actual sheets from the app with descriptions
- Note existing measures (by name)
- Identify gaps that ML could fill
- Reference specific KPIs already being tracked

---

#### Section 4: ML Enhancement Opportunities (3–5 prioritized)

Each use case is displayed as a card with a colored left border indicating priority. For EACH use case, include ALL of these subsections:

**A. Use Case Title & Type**
- Clear descriptive title as the card heading
- Experiment type badge (Binary Classification, Regression, Time Series, Multiclass) — styled with Dusty Plum background
- Priority badge in top-right corner (Highest / High / Medium)

**B. ML Question (Structured Callout Box)**

The ML question must be displayed in a prominent, visually distinct callout box — not inline text. Use a highlighted container with a left border or background color to make it scannable.

```html
<div class="ml-question-box">
    <div class="ml-question-label">ML Question</div>
    <div class="ml-question-text">
        <strong>Predict</strong> [TARGET with actual field name] <em>(Yes/No or numeric value)</em><br>
        <strong>Given</strong> [list of actual feature field names]<br>
        <strong>At the</strong> [grain: e.g., asset-quarter, driver-month] level
    </div>
</div>
```

Style the ML question box:
```css
.ml-question-box {
    background: #f0f7fa;
    border-left: 4px solid #006580;
    padding: 16px 20px;
    border-radius: 0 8px 8px 0;
    margin: 16px 0;
}
.ml-question-label {
    font-weight: 700;
    color: #006580;
    text-transform: uppercase;
    font-size: 0.8em;
    letter-spacing: 0.5px;
    margin-bottom: 8px;
}
```

**C. Why Start Here (Bulleted Rationale)**

Present the rationale as a concise bulleted list — not prose paragraphs. Each bullet should be one clear reason. Aim for 3–5 bullets.

```html
<h4>Why Start Here</h4>
<ul class="why-start-list">
    <li><strong>[Data signal]:</strong> [specific observation from actual data, e.g., "1,942 accidents costing $2.68M annually"]</li>
    <li><strong>[Experiment strength]:</strong> [e.g., "Binary classification has highest accuracy in Qlik Predict"]</li>
    <li><strong>[Business immediacy]:</strong> [e.g., "Results directly drive driver intervention programs"]</li>
    <li><strong>[Data readiness]:</strong> [e.g., "All required features already exist in the data model"]</li>
</ul>
```

**D. Feature Engineering (Concise Table or Grouped Tags)**

Feature engineering must be concise — not verbose paragraphs. Present features as a compact grouped layout with 3–4 categories. For each category, list the actual field names as tags or a brief comma-separated list, plus any engineered features with short Qlik expressions.

Aim for this density — enough detail to be actionable, not so much that it overwhelms:

```html
<div class="feature-grid">
    <div class="feature-category">
        <h5>📋 [Category Name, e.g., "Entity Attributes"]</h5>
        <span class="field-tag">[Field Name 1]</span>
        <span class="field-tag">[Field Name 2]</span>
        <span class="field-tag">[Field Name 3]</span>
    </div>
    <div class="feature-category">
        <h5>📊 [Category Name, e.g., "Behavioral Metrics"]</h5>
        <span class="field-tag">[Field Name 4]</span>
        <span class="field-tag">Avg([Numeric Field]) — rolling 6mo</span>
    </div>
    <div class="feature-category">
        <h5>🕐 [Category Name, e.g., "Temporal Features"]</h5>
        <span class="field-tag">Months_Since_Last_[Event]</span>
        <span class="field-tag">[Event]_Count_Last_12Mo</span>
    </div>
</div>
```

Style:
```css
.feature-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 16px;
    margin: 16px 0;
}
.feature-category {
    background: #f8f9fa;
    border-left: 3px solid #94579C; /* Dusty Plum */
    border-radius: 0 8px 8px 0;
    padding: 16px;
}
.feature-category h5 {
    margin: 0 0 10px 0;
    color: #19426C;
    font-size: 0.9em;
}
```

**E. Target Creation (Qlik Load Script)**

Provide WORKING Qlik code using real field names. **Critical: use proper line breaks and indentation to make code readable.** Each logical clause should be on its own line. Comments should explain the logic.

```html
<div class="code-block">
<pre>
// =============================================
// Target: [Description of what we're predicting]
// Grain: One row per [entity] per [time period]
// =============================================

[TargetTable]:
LOAD DISTINCT
    [Entity ID Field],
    [Date/Period Field],

    // Target variable
    If(
        Count({&lt;[Filter Field]={'Value'}&gt;}
            [ID Field]) > 0,
        'Yes',
        'No'
    ) as [Target_Variable_Name]

RESIDENT [Source Table]
GROUP BY
    [Entity ID Field],
    [Date/Period Field];
</pre>
</div>
```

**Code formatting rules:**
- Every `If(`, `Count(`, `Sum(` etc. that contains set analysis should break after the opening parenthesis
- Set analysis expressions `{<...>}` go on their own line, indented
- `GROUP BY` fields each on their own line
- Add a header comment block stating the target description and grain
- Use 4-space indentation consistently

**F. Expected Outcomes & Business Impact**

Present in a structured two-part layout:

1. **Expected Model Performance** — realistic accuracy/R² projections with brief context
2. **Business Impact Calculation** — show the math transparently, using a visual metric or stat-card style for the headline number

```html
<div class="outcomes-grid">
    <div class="outcome-card">
        <h5>Expected Model Performance</h5>
        <p>Accuracy: 75–85% | F1 Score: 0.70–0.80</p>
        <p class="outcome-note">Binary classification typically achieves the highest accuracy in Qlik Predict.</p>
    </div>
    <div class="outcome-card impact-card">
        <h5>Business Impact Calculation</h5>
        <p>Current annual [cost type]: <strong>$X.XM</strong> (from data)</p>
        <p>Conservative 15–25% reduction: <strong>$XXK – $XXK savings</strong></p>
        <p class="calculation">= $X.XM × 0.20 = $XXK annually</p>
    </div>
</div>
```

**G. Business Actions Enabled**

Business actions must be prominent and visually distinct — not buried in a low-contrast tile. Use a card with a strong left border (Qlik Green) and clear action items. Each action should be specific and role-addressable.

```html
<div class="business-actions">
    <h5>🎯 Business Actions Enabled</h5>
    <ul>
        <li><strong>[Action verb] [specific action]</strong> — [who takes this action and when]</li>
        <li><strong>[Action verb] [specific action]</strong> — [expected trigger or threshold]</li>
        <li><strong>[Action verb] [specific action]</strong> — [integration point or workflow]</li>
    </ul>
</div>
```

Style — use Qlik Green border and a white/light background for strong contrast:
```css
.business-actions {
    background: white;
    border-left: 4px solid #009845; /* Qlik Green */
    border-radius: 0 8px 8px 0;
    padding: 16px 20px;
    margin: 16px 0;
    box-shadow: 0 2px 6px rgba(0,0,0,0.06);
}
.business-actions h5 {
    color: #009845;
    margin: 0 0 12px 0;
}
```

---

#### Section 5: Implementation Roadmap

Present as a visual timeline with phased milestones. Use realistic timeframes:

- **Phase 1 (Weeks 1–4):** Quick Win — highest priority use case through data prep, training, evaluation
- **Phase 2 (Weeks 5–8):** Second use case + refine Phase 1 model based on initial results
- **Phase 3 (Weeks 9–14):** Remaining use cases + deployment integration
- **Phase 4 (Weeks 15–20):** Production monitoring, drift detection, model refresh cadence

**Timeframe guidance:** Don't compress all phases into 6–8 weeks. Real-world ML projects need time for data validation, stakeholder review, and iteration. A 16–20 week total roadmap is realistic for 3–5 use cases. Individual phases can be shorter for simple binary classification (the quick win) and longer for complex time series or multi-model deployments.

Use the visual timeline format with the Qlik Green → Ocean gradient line.

---

#### Section 6: Data Preparation Requirements

Provide specific prep steps for the ACTUAL data structure. Include:
- Aggregation requirements (transaction-level → entity-period level)
- Lag feature examples using real fields
- Missing data handling (cite actual null patterns if found)
- Date engineering needs

**Code line break rules (same as Target Creation):** All Qlik load script examples in this section must use proper line breaks. Every nested function, set analysis expression, and GROUP BY field goes on its own line.

**Data Flow vs. Load Script:** If both approaches are mentioned, describe each briefly without recommending one over the other:

```html
<div class="approach-cards">
    <div class="approach-card">
        <h5>Qlik Load Script</h5>
        <p>Write transformations directly in the app's data load editor.
           Full control over aggregation logic, set analysis, and field naming.
           Best when the data model is well understood and transformations are complex.</p>
    </div>
    <div class="approach-card">
        <h5>Qlik Cloud Data Flows</h5>
        <p>Visual, node-based pipeline for data transformations.
           Reusable across apps, with scheduling and monitoring built in.
           Best for repeatable pipelines and team collaboration.</p>
    </div>
</div>
```

Do NOT include language like "we recommend" or "prefer" — let the user choose based on their context.

---

#### Section 7: Expected Business Value Summary
- Total projected savings/impact as a large headline stat card
- Breakdown by use case in a summary table or card row, with math shown
- Timeline to value realization (e.g., "Phase 1 value within 4 weeks")

---

#### Section 8: Next Steps / Call to Action
- 2–4 immediate action options as clear, numbered steps
- Each step should be specific and actionable (e.g., "Start with Use Case 1: prepare the driver-quarter dataset using the load script provided above")
- Use the CTA section styling (Deep Blue → Green gradient, white text)

---

### Step 4: HTML Report Styling

**A. Use Qlik Brand Colors (from qlik-brand-colors-reference.md)**

All color choices must come from the official Qlik palette. Reference `qlik-brand-colors-reference.md` for the full palette and accessibility guidelines.

```
Key color assignments:
- Header gradient: #19426C → #006580 (Deep Blue → Ocean)
- Stat cards: #009845 → #4DB494 (Green → Mint), white text
- Priority badges: #009845 (Highest), #006580 (High), #54565A (Medium)
- Use case card borders: match priority color
- Code blocks: #54565A background, #e2e8f0 text, #4DB494 comments
- Experiment type badges: #94579C (Dusty Plum)
- Section headers (h2): #19426C with #009845 underline
- Sub-headers (h3): #006580
- ML Question boxes: #f0f7fa background, #006580 left border
- Feature categories: #f8f9fa background, #94579C left border
- Business Actions: white background, #009845 left border
- Data quality callout: #19426C → #006580 gradient, white text
- CTA section: #19426C → #009845 gradient, white text
- Value metrics / ROI highlights: #009845 → #10CFC9 gradient, white text
- Timeline: #009845 → #006580 vertical gradient line, #009845 markers
```

**Contrast rules:**
- Always use white text on Deep Blue, Ocean, Green, and Gray backgrounds
- Always use dark text (#19426C) on Sky (#10CFC9) and Mint (#4DB494) backgrounds
- Avoid light-blue-on-white tiles for important action items — use strong borders or dark backgrounds instead
- For "Business Actions Enabled" specifically: use white background with Qlik Green left border — not a pale blue tile

**B. Visual Hierarchy**
- Large, clear section headers
- Use case cards with colored left borders and hover lift effect
- ML Question in a distinct callout box (not inline)
- Feature grids using compact tags, not verbose bullet lists
- Data model fields as rounded chip/tag elements
- Prominent data quality assessment callout
- Timeline visualization for implementation roadmap
- Stat cards for headline metrics throughout

**C. Content Density**
- Balance detail with readability
- Use white space effectively between sections
- Break up text with visuals and structured layouts
- Include code examples in styled blocks with proper line breaks
- Feature engineering should be concise: grouped tags, not paragraphs
- "Why Start Here" as bullets, not prose
- Make it print-friendly (test at ~8–15 pages)

### Step 5: Quality Checklist

Before delivering the report, verify:

- [ ] All field names reference ACTUAL fields from the app (no generic placeholders unless necessary due to poor/unavailable data)
- [ ] All dollar amounts calculated from REAL data in the app
- [ ] All transaction counts match actual data
- [ ] Qlik code examples use real field names and will execute
- [ ] All code blocks have proper line breaks using br tags — without html break tags the code does not render correctly in the browser
- [ ] Feature engineering references actual available fields
- [ ] Use cases are feasible given the data structure
- [ ] Business value calculations show the math
- [ ] No assumptions about fields that weren't verified
- [ ] Target variables exist and have appropriate cardinality
- [ ] Grain is clearly defined for each use case
- [ ] Data Model Overview uses card layout with field tags (not bullet lists)
- [ ] Data Quality Assessment callout is present after data model cards
- [ ] ML Question is in a styled callout box (not inline text)
- [ ] "Why Start Here" uses bullets (not paragraphs)
- [ ] Feature Engineering is concise (grouped tags, not verbose)
- [ ] Business Actions uses strong visual treatment (not pale tile)
- [ ] Implementation Roadmap has realistic timeframes (16–20 weeks for 3–5 use cases)
- [ ] Data prep code has proper line breaks and indentation
- [ ] Colors are exclusively from qlik-brand-colors-reference.md
- [ ] All text contrast ratios meet WCAG AA standards
- [ ] HTML renders properly with all sections
- [ ] Report is 8–15 pages when printed
- [ ] Professional appearance suitable for executive presentation

## Example Use Case (Properly Data-Driven)

**WRONG (Generic, not data-driven):**
```
Predict customer churn given demographics and purchase history at the customer level.
Features: age, gender, purchase frequency, last purchase date
```

**RIGHT (Specific to actual data):**
```
Predict Driver_Accident_Risk_Next_Quarter (Yes/No) 
given Safety Training Complete, Training Score, Violation count, 
Vehicle Model, and CO2 Emissions at the driver-quarter level.

Features (actual fields from app):
- Safety Training Complete (binary: Yes/No)
- Safety Training Score (numeric, avg 88.0, 270 null values)
- Count({<[Transaction Type]={'Violation'}>} [Transaction ID]) from last 6 months
- Model (categorical: Light, Medium, Heavy Truck)
- Avg([CO2 Emissions (g/mi)]) as proxy for driving aggressiveness

Current accident cost: $2.68M annually (1,942 accidents in data)
20-30% reduction = $536K-$804K annual savings

Target creation:
Accident_Flag:
LOAD DISTINCT
    [Driver ID],
    TransactionQuarter,
    TransactionYear,

    If(
        Count({<[Transaction Type]={'Accident'}>}
            [Transaction ID]) > 0,
        'Yes',
        'No'
    ) as Had_Accident_This_Quarter

RESIDENT Transactions
GROUP BY
    [Driver ID],
    TransactionQuarter,
    TransactionYear;
```

## Common Patterns by Industry

### Fleet Management / Transportation
**Typical fields to look for:**
- Driver ID, Vehicle/Unit ID, Transaction Type
- Maintenance transactions, Fuel transactions, Accidents, Violations
- MPG, CO2 Emissions, Days of Use
- Safety Training fields

**Common use cases:**
1. Accident prediction (binary classification) - HIGHEST PRIORITY
2. Maintenance cost forecasting (regression + time series dual)
3. High-cost vehicle identification (binary classification)
4. Driver safety scoring (regression)
5. Fuel efficiency optimization (regression)

### Sales / CRM
**Typical fields to look for:**
- Customer ID, Opportunity ID, Deal Amount, Close Date
- Lead Source, Stage, Sales Rep
- Product Category, Region

**Common use cases:**
1. Opportunity win prediction (binary classification)
2. Deal value estimation (regression)
3. Customer churn prediction (binary classification)
4. Lead scoring (regression)
5. Sales forecasting (time series + regression)

### Financial Services
**Typical fields to look for:**
- Account ID, Transaction Amount, Account Age
- Payment History, Credit Score, Loan Type
- Default Flag, Delinquency Days

**Common use cases:**
1. Default prediction (binary classification)
2. Fraud detection (binary classification)
3. Claim amount estimation (regression)
4. Credit risk scoring (multiclass or regression)
5. Customer lifetime value (regression)

### Manufacturing
**Typical fields to look for:**
- Equipment ID, Sensor readings, Maintenance History
- Defect indicators, Production metrics
- Failure events, Downtime hours

**Common use cases:**
1. Equipment failure prediction (binary classification)
2. Quality defect prediction (binary classification)
3. Remaining useful life (regression)
4. Production output forecasting (time series)
5. Optimal maintenance scheduling (regression)

## Dual Approach Pattern for Forecasting

When the use case involves forecasting numeric values over time, ALWAYS recommend both:

**Approach A: Regression**
- Create lag features, rolling aggregates, seasonality indicators
- Target is "next period value"
- More feature engineering control
- Better for explainability

**Approach B: Time Series**
- Date index with consistent intervals
- Optional grouping columns
- Automated temporal pattern detection
- Better for multi-step forecasts

Structure in report:
```markdown
### 2. [Metric] Forecasting (Dual Approach: Regression + Time Series)

**Why Dual Approach?**
Qlik Predict recommends running both experiments for forecasting:
- Regression: More control, explainable, good for short horizons
- Time Series: Captures patterns automatically, multi-step forecasting

**Approach A: Regression**
[features and methodology]

**Approach B: Time Series**
[configuration and benefits]

Compare both models and deploy the best performer.
```

## HTML Template Structure

```html
<!DOCTYPE html>
<html>
<head>
    <style>
        /* ============================================
           Qlik Brand Colors (from qlik-brand-colors-reference.md)
           ============================================ */
        :root {
            --qlik-green: #009845;
            --qlik-deep-blue: #19426C;
            --qlik-ocean: #006580;
            --qlik-sky: #10CFC9;
            --qlik-gray: #54565A;
            --qlik-dusty-plum: #94579C;
            --qlik-mint: #4DB494;
        }

        body {
            font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
            max-width: 1100px;
            margin: 0 auto;
            background: #f5f7fa;
            color: #2d3748;
            line-height: 1.6;
        }

        /* Header */
        .header {
            background: linear-gradient(135deg, var(--qlik-deep-blue) 0%, var(--qlik-ocean) 100%);
            color: white;
            padding: 48px 40px;
            border-radius: 0 0 16px 16px;
        }

        /* Stat cards row */
        .stat-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin: -30px 40px 30px;
            position: relative;
            z-index: 1;
        }
        .stat-card {
            background: linear-gradient(135deg, var(--qlik-green) 0%, var(--qlik-mint) 100%);
            color: white;
            border-radius: 12px;
            padding: 24px;
            text-align: center;
            box-shadow: 0 4px 15px rgba(0, 152, 69, 0.3);
            transition: transform 0.2s;
        }
        .stat-card:hover { transform: translateY(-5px); }

        /* Section styling */
        .section { background: white; border-radius: 12px; padding: 32px 40px; margin: 24px 40px; box-shadow: 0 2px 8px rgba(0,0,0,0.06); }
        h2 { color: var(--qlik-deep-blue); border-bottom: 3px solid var(--qlik-green); padding-bottom: 8px; }
        h3 { color: var(--qlik-ocean); }

        /* Data model: field tags */
        .data-context-card {
            background: white;
            border-radius: 12px;
            border-top: 4px solid var(--qlik-ocean);
            padding: 24px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.08);
        }
        .field-tag {
            display: inline-block;
            background: #f0f4f8;
            border: 1px solid #d1dce6;
            border-radius: 20px;
            padding: 4px 12px;
            margin: 3px;
            font-family: 'Courier New', monospace;
            font-size: 0.85em;
            color: var(--qlik-deep-blue);
        }

        /* Data quality callout */
        .data-quality-callout {
            background: linear-gradient(135deg, var(--qlik-deep-blue) 0%, var(--qlik-ocean) 100%);
            color: white;
            border-radius: 12px;
            padding: 24px 28px;
            margin-top: 24px;
        }

        /* Use case cards */
        .use-case { position: relative; border-radius: 12px; padding: 32px; margin: 24px 0; background: white; box-shadow: 0 2px 8px rgba(0,0,0,0.06); }
        .use-case.priority-1 { border-left: 5px solid var(--qlik-green); }
        .use-case.priority-2 { border-left: 5px solid var(--qlik-ocean); }
        .use-case.priority-3 { border-left: 5px solid var(--qlik-gray); }

        .priority-badge { position: absolute; top: 20px; right: 20px; padding: 6px 16px; border-radius: 20px; color: white; font-weight: 600; font-size: 0.85em; }
        .priority-1 .priority-badge { background: var(--qlik-green); }
        .priority-2 .priority-badge { background: var(--qlik-ocean); }
        .priority-3 .priority-badge { background: var(--qlik-gray); }

        .experiment-type { background: var(--qlik-dusty-plum); color: white; padding: 4px 12px; border-radius: 12px; font-size: 0.8em; font-weight: 600; }

        /* ML Question callout */
        .ml-question-box {
            background: #f0f7fa;
            border-left: 4px solid var(--qlik-ocean);
            padding: 16px 20px;
            border-radius: 0 8px 8px 0;
            margin: 16px 0;
        }
        .ml-question-label {
            font-weight: 700;
            color: var(--qlik-ocean);
            text-transform: uppercase;
            font-size: 0.8em;
            letter-spacing: 0.5px;
            margin-bottom: 8px;
        }

        /* Feature engineering grid */
        .feature-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 16px;
            margin: 16px 0;
        }
        .feature-category {
            background: #f8f9fa;
            border-left: 3px solid var(--qlik-dusty-plum);
            border-radius: 0 8px 8px 0;
            padding: 16px;
        }
        .feature-category h5 { margin: 0 0 10px 0; color: var(--qlik-deep-blue); font-size: 0.9em; }

        /* Business actions */
        .business-actions {
            background: white;
            border-left: 4px solid var(--qlik-green);
            border-radius: 0 8px 8px 0;
            padding: 16px 20px;
            margin: 16px 0;
            box-shadow: 0 2px 6px rgba(0,0,0,0.06);
        }
        .business-actions h5 { color: var(--qlik-green); margin: 0 0 12px 0; }

        /* Code blocks */
        .code-block {
            background: var(--qlik-gray);
            color: #e2e8f0;
            border-radius: 8px;
            padding: 20px 24px;
            font-family: 'Courier New', monospace;
            font-size: 0.9em;
            overflow-x: auto;
            line-height: 1.5;
        }
        .code-block .comment { color: var(--qlik-mint); }

        /* Timeline */
        .timeline { position: relative; padding-left: 40px; }
        .timeline::before {
            content: '';
            position: absolute;
            left: 15px;
            top: 0;
            bottom: 0;
            width: 3px;
            background: linear-gradient(180deg, var(--qlik-green) 0%, var(--qlik-ocean) 100%);
        }
        .timeline-item { position: relative; margin-bottom: 30px; }
        .timeline-item::before {
            content: '';
            position: absolute;
            left: -33px;
            top: 4px;
            width: 14px;
            height: 14px;
            border-radius: 50%;
            background: var(--qlik-green);
            border: 3px solid white;
            box-shadow: 0 0 0 2px var(--qlik-green);
        }

        /* Outcomes grid */
        .outcomes-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; margin: 16px 0; }
        .outcome-card { background: #f8f9fa; border-radius: 8px; padding: 20px; }
        .impact-card { background: linear-gradient(135deg, var(--qlik-green) 0%, var(--qlik-sky) 100%); color: white; }

        /* Approach cards (Data Flow vs Load Script) */
        .approach-cards { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; margin: 16px 0; }
        .approach-card { background: #f8f9fa; border-radius: 8px; padding: 20px; border-top: 3px solid var(--qlik-ocean); }

        /* CTA section */
        .cta-section {
            background: linear-gradient(135deg, var(--qlik-deep-blue) 0%, var(--qlik-green) 100%);
            color: white;
            border-radius: 12px;
            padding: 40px;
            margin: 24px 40px;
            text-align: center;
        }

        /* Value summary */
        .value-metric {
            background: linear-gradient(135deg, var(--qlik-green) 0%, var(--qlik-sky) 100%);
            color: white;
            border-radius: 12px;
            padding: 24px;
            text-align: center;
        }

        /* Print styles */
        @media print {
            body { background: white; }
            .section { box-shadow: none; border: 1px solid #e2e8f0; }
            .stat-card, .use-case { break-inside: avoid; }
        }
    </style>
</head>
<body>
    <!-- Header with title, subtitle, date, app name -->
    <!-- Stat cards row (overlapping header bottom) -->
    <!-- Data Model Overview: context cards with field tags + data quality callout -->
    <!-- Current Analytical Capabilities -->
    <!-- ML Enhancement Opportunities (3-5 use cases, each with:
         - Title + experiment badge + priority badge
         - ML Question callout box
         - Why Start Here (bullets)
         - Feature Engineering (compact grid with tags)
         - Target Creation (code with proper line breaks)
         - Expected Outcomes & Business Impact (grid)
         - Business Actions Enabled (green-bordered card)
    ) -->
    <!-- Implementation Roadmap (timeline, 16-20 weeks) -->
    <!-- Data Preparation Requirements (code with line breaks, approach cards) -->
    <!-- Expected Business Value Summary (stat cards + breakdown) -->
    <!-- Next Steps / Call to Action -->
</body>
</html>
```

## Critical Reminders

1. **ALWAYS query the actual data first** — Don't write a single use case until you've seen the real fields and data patterns
2. **Use exact field names** — Copy them directly from the app metadata
3. **Show your work** — Display calculations for business value
4. **Make code runnable** — Qlik scripts should work as-written with the actual fields
5. **Proper code line breaks** — Every nested expression, set analysis, and GROUP BY field on its own line
6. **Be specific, not generic** — "Predict [Driver ID] accident risk" not "Predict customer outcome"
7. **Validate targets** — Check that target fields have appropriate cardinality
8. **Check for leakage** — Ensure features are available at prediction time
9. **Reference actual measures** — If the app has a "YTD Maintenance Cost" measure, cite it
10. **Match the domain** — Use industry terminology that matches the app
11. **Professional polish** — Report should be executive-ready
12. **Realistic timelines** — Don't compress implementation into unrealistic weeks
13. **Neutral on tooling** — Describe Load Script and Data Flows without recommending one

## Example Workflow in Practice

```
User: "Review the Fleet Management app and suggest ML opportunities"

Assistant Actions:
1. qlik_describe_app() → get all fields, measures, dimensions
2. qlik_list_sheets() → understand current analysis
3. qlik_create_data_object() for Transaction Types → get counts and amounts
4. qlik_create_data_object() for top maintenance cost vehicles → see patterns
5. qlik_create_data_object() for training vs accidents → validate hypothesis

Now write report using:
- Real field names: "Safety Training Complete", "Transaction Type", "MPG"
- Real amounts: "$6.55M maintenance", "1,942 accidents at $2.68M"
- Real patterns: "730 trained drivers vs 270 untrained"
- Real code: Uses [Driver ID], [Transaction ID], [Transaction Type]

Report is data-driven, specific, actionable, and professional.
```

## Skill Integration

When generating reports:
- Reference use-case-patterns.md for ML question templates
- Reference data-prep-feature-engineering.md for Qlik code examples
- Reference model-evaluation-improvement.md for outcome expectations
- Reference qlik-brand-colors-reference.md for all color decisions
- Combine all guidance into one comprehensive HTML report
- Focus on Phase 1 (Ideation) + Phase 2 (Problem Definition) insights
- Provide enough detail to enable Phase 3 (Data Prep) immediately after

The report is a bridge from "What could we do?" to "Here's exactly how to start."
