# Data Preparation & Feature Engineering for Qlik Predict

## Table of Contents
1. Dataset Structure Requirements
2. Aggregation to the Correct Grain
3. Feature Engineering Patterns with Qlik Load Script
4. Feature Engineering with Data Flows
5. Avoiding Target Leakage
6. Handling Data Quality Issues (Nulls, Outliers, High Cardinality, Class Imbalance)
7. Date Feature Engineering
8. Qlik Predict Auto-Engineered Features

---

## 1. Dataset Structure Requirements

Qlik Predict requires a **flat, tabular dataset** where:

- **One row = one observation** at the defined grain (e.g., one customer, one transaction, one month-region).
- **One column = the target** containing the value to predict.
- **Remaining columns = features** that describe the observation.
- Supported formats: CSV, QVD, XLSX, Parquet.
- Target constraints: binary (2 unique values), multiclass (3–10 unique categorical), regression (numeric, >10 unique), time series (numeric target + date index).
- The target column must have known historical values in the training dataset. Rows where the target is null are automatically separated.

**Tip:** For Qlik Predict, simpler and fewer features generally outperform "kitchen sink" approaches. Focus on 10–30 high-quality features.

---

## 2. Aggregation to the Correct Grain

Most source data is transactional (one row per event). Qlik Predict needs it aggregated to the prediction grain.

### Example: Customer churn (one row per customer)

**Qlik Load Script:**
```qlik
// Step 1: Load raw transactions
Transactions:
LOAD
    CustomerID,
    TransactionDate,
    Amount,
    ProductCategory
FROM [lib://DataFiles/transactions.qvd] (qvd);

// Step 2: Aggregate to customer grain
CustomerFeatures:
LOAD
    CustomerID,
    Count(DISTINCT TransactionDate) as TotalTransactions,
    Sum(Amount) as TotalSpend,
    Avg(Amount) as AvgSpend,
    Max(Amount) as MaxSpend,
    Min(TransactionDate) as FirstPurchaseDate,
    Max(TransactionDate) as LastPurchaseDate,
    Count(DISTINCT ProductCategory) as UniqueCategories
RESIDENT Transactions
GROUP BY CustomerID;

DROP TABLE Transactions;
```

### Example: Monthly sales forecast (one row per month-region)

**Qlik Load Script:**
```qlik
MonthlySales:
LOAD
    MonthStart(OrderDate) as YearMonth,
    Region,
    Sum(SalesAmount) as TotalSales,
    Count(OrderID) as OrderCount,
    Count(DISTINCT CustomerID) as UniqueCustomers,
    Avg(SalesAmount) as AvgOrderValue
RESIDENT RawOrders
GROUP BY MonthStart(OrderDate), Region;
```

### Data Flow equivalent
Use the **Aggregate** processor:
1. Add an Aggregate processor after your source.
2. Set **Group by** fields (e.g., CustomerID).
3. Add aggregation functions: SUM, AVG, COUNT, MIN, MAX on the relevant fields.
4. The output is a table at the desired grain.

---

## 3. Feature Engineering Patterns with Qlik Load Script

### 3a. Lag Features Using Window Functions

Lag features capture historical context (e.g., "last month's sales") and are critical for time-aware models. Use the `Window()` function to avoid target leakage.

**Syntax:** `Window(expression, [partition], [sort_type, sort_expr], [filter_expr], [start_expr, end_expr])`

**Example: Previous period sales (lag-1)**
```qlik
SalesWithLag:
LOAD
    *,
    Window(Sum(TotalSales), Region, 'ASC', YearMonth, , -1, -1) as Sales_Lag1,
    Window(Sum(TotalSales), Region, 'ASC', YearMonth, , -2, -2) as Sales_Lag2,
    Window(Avg(TotalSales), Region, 'ASC', YearMonth, , -3, -1) as Sales_RollingAvg3
RESIDENT MonthlySales;

DROP TABLE MonthlySales;
```

> **Key point:** The sliding window `start_expr` and `end_expr` define the offset. `-1, -1` gives the previous row. `-3, -1` gives a 3-period rolling window. This prevents leakage because the current row's target value is excluded.

### 3b. Rolling Averages and Trends

```qlik
WithRolling:
LOAD
    *,
    Window(Avg(Amount), CustomerID, 'ASC', TransactionDate, , -6, -1) as RollingAvg6,
    Window(Avg(Amount), CustomerID, 'ASC', TransactionDate, , -3, -1) as RollingAvg3
RESIDENT CustomerTransactions;
```

**Trend feature (difference between recent and older average):**
```qlik
// After computing RollingAvg3 and RollingAvg6:
WithTrend:
LOAD
    *,
    RollingAvg3 - RollingAvg6 as Trend_3v6
RESIDENT WithRolling;
```

### 3c. Recency, Frequency, Monetary (RFM)

```qlik
RFM:
LOAD
    CustomerID,
    Today() - Max(TransactionDate) as DaysSinceLastPurchase,
    Count(TransactionID) as PurchaseFrequency,
    Sum(Amount) as TotalMonetary,
    Avg(Amount) as AvgMonetary
RESIDENT Transactions
GROUP BY CustomerID;
```

### 3d. Ratios and Proportions

```qlik
// Proportion of returns
ReturnRate:
LOAD
    CustomerID,
    Sum(If(IsReturn = 'Yes', 1, 0)) / Count(TransactionID) as ReturnRate,
    Sum(If(ProductCategory = 'Electronics', Amount, 0)) / Sum(Amount) as ElectronicsShare
RESIDENT Transactions
GROUP BY CustomerID;
```

### 3e. Binary Flags from Conditions

```qlik
Flags:
LOAD
    *,
    If(DaysSinceLastPurchase > 90, 1, 0) as IsInactive,
    If(TotalTransactions >= 10, 1, 0) as IsFrequentBuyer,
    If(AvgSpend > 500, 1, 0) as IsHighSpender
RESIDENT CustomerFeatures;
```

### 3f. Binning / Bucketing Numeric Values

```qlik
Binned:
LOAD
    *,
    If(Age < 25, 'Under25',
       If(Age < 40, '25-39',
          If(Age < 55, '40-54', '55+'))) as AgeBucket,
    Class(TotalSpend, 100) as SpendBucket
RESIDENT CustomerFeatures;
```

### 3g. Joining Enrichment Data

```qlik
// Enrich customer features with external data
Enriched:
LOAD * RESIDENT CustomerFeatures;

LEFT JOIN (Enriched)
LOAD
    CustomerID,
    Region,
    AccountType,
    SignupDate
FROM [lib://DataFiles/customer_master.qvd] (qvd);
```

---

## 4. Feature Engineering with Data Flows

Data Flows provide a visual, no-code approach to the same transformations.

### Available Processors for Feature Engineering

| Processor | Use For |
|---|---|
| **Aggregate** | Group by + SUM/AVG/COUNT/MIN/MAX to change grain |
| **Window** | Lag features, rolling averages, rankings (uses `Window()` under the hood) |
| **Calculate fields** | Create new columns with expressions (ratios, flags, bins) |
| **Filter** | Remove irrelevant rows (e.g., test data, outliers) |
| **Join** | Combine datasets (LEFT JOIN for enrichment) |
| **Date** | Extract date components, add durations |
| **Cleanse** | Trim, replace, standardize text values |
| **Unpivot** | Reshape wide tables to long format |
| **Script** | Write custom Qlik load script for anything the processors cannot do |

### Window Processor for Lag Features

1. Add a **Window** processor after your source/aggregate.
2. Set **Partition by**: the entity column (e.g., Region, CustomerID).
3. Set **Order by**: the time column (e.g., YearMonth).
4. Add function: choose the aggregation (e.g., SUM of Sales).
5. Define the **window frame** offset to look only at prior rows (e.g., offset -1 for lag-1).

> The Window processor in Data Flows relies on the same `Window()` script function and has the same limitations. It does not support nesting or use inside aggregations.

### Script Processor for Advanced Logic

When built-in processors are insufficient, use the **Script** processor:

```qlik
// Inside Script processor: compute lag features
NoConcatenate
SalesLag:
LOAD
    *,
    Window(Sum(TotalSales), Region, 'ASC', YearMonth, , -1, -1) as Sales_Lag1,
    Window(Avg(TotalSales), Region, 'ASC', YearMonth, , -3, -1) as Sales_RollingAvg3
RESIDENT [input_table];

DROP TABLE [input_table];
```

Requirements for the Script processor:
- Must use `RESIDENT` to load from the input table.
- Must include `NoConcatenate`.
- Must `DROP TABLE` the input table at the end.

---

## 5. Avoiding Target Leakage

Target leakage is the most common and damaging mistake. It occurs when the training data includes information that would not be available at prediction time.

### Common Leakage Patterns

| Scenario | Leaky Feature | Why |
|---|---|---|
| Predicting churn | `Cancellation_Date` | Directly derived from the target |
| Predicting sales close | `Contract_Signed_Date` | Known only after the event |
| Predicting fraud | `Fraud_Investigation_Outcome` | Consequence of the target |
| Predicting next-month sales | Current month's actual sales in a lag-0 position | Uses the value being predicted |

### How to Detect Leakage
- A single feature with very high permutation importance (>80%) is a strong leakage signal.
- Suspiciously high model scores (F1 > 0.95, R² > 0.98) on v1 often indicate leakage.
- Ask: "Would I know this feature's value at the moment I need to make the prediction?"

### How to Prevent Leakage
- When creating lag features, ensure the window excludes the current row (offset starts at -1 or earlier).
- Remove columns that are consequences of the target.
- Remove columns that are only populated after the event you are predicting.
- Use Qlik Predict's intelligent model optimization, which detects and drops suspected leakage features.

---

## 6. Handling Data Quality Issues

### Nulls and Missing Values
Qlik Predict imputes nulls automatically (mean for numeric, mode for categorical). However, high null rates (>50%) may warrant:
- Excluding the feature entirely.
- Creating a binary flag: `If(IsNull(Feature), 1, 0) as Feature_IsMissing`.
- Imputing manually in the load script before training.

### Outliers
```qlik
// Remove extreme outliers (beyond 3 standard deviations)
Filtered:
LOAD *
RESIDENT CustomerFeatures
WHERE Amount < ($(vAmountMean) + 3 * $(vAmountStd))
  AND Amount > ($(vAmountMean) - 3 * $(vAmountStd));
```
Alternatively, cap/floor outliers:
```qlik
Capped:
LOAD *,
    RangeMin(Amount, $(vP99)) as Amount_Capped,
    RangeMax(Amount, $(vP01)) as Amount_Floored
RESIDENT CustomerFeatures;
```

### High Cardinality Categoricals
Features with many unique values (>100) get impact-encoded automatically. Consider grouping:
```qlik
Grouped:
LOAD *,
    If(Match(City, 'New York', 'Los Angeles', 'Chicago', 'Houston', 'Phoenix'),
       City, 'Other') as City_Grouped
RESIDENT CustomerFeatures;
```

### Class Imbalance (Binary Classification)

Class imbalance occurs when one target value is far more common than the other. For example, fraud may appear in only 1–2% of transactions, or machine failure in <5% of records. A model can appear 98% accurate by always predicting the majority class while completely missing the minority class — the one you actually care about. F1, precision, and recall are more informative metrics than accuracy for imbalanced data.

**Imbalance severity levels:**

| Minority Class % | Severity | Recommended Action |
|---|---|---|
| 20–40% | Mild | Often fine with no intervention. Monitor F1 on the minority class. |
| 5–20% | Moderate | Intelligent optimization auto-balancing usually helps. Also consider manual strategies below. |
| 1–5% | Severe | Intelligent optimization is often insufficient. Combine multiple strategies. |
| <1% | Extreme | Requires aggressive data-level intervention before training. |

**Strategy 1 — Redefine the target (data-level, always try first)**

Broaden the minority class definition to capture more positive examples:
- Widen the time window: instead of "churned within 30 days" use "churned within 90 days."
- Expand the event definition: instead of "fully defaulted" use "missed any payment."
- Aggregate to a coarser grain where the event rate is higher.

**Strategy 2 — Undersample the majority class (data-level)**

Randomly remove rows from the majority class to bring the ratio closer to balance. This is simple and effective when you have large volumes of majority class data.

```qlik
// Undersample: keep all minority + random sample of majority
MinorityRows:
LOAD * RESIDENT TrainingData WHERE Target = 'Yes';

MajoritySample:
LOAD * RESIDENT TrainingData WHERE Target = 'No' AND Rand() <= 0.2;
// Adjust 0.2 to control the ratio — e.g., 0.2 keeps ~20% of majority rows

BalancedDataset:
LOAD * RESIDENT MinorityRows;
CONCATENATE (BalancedDataset)
LOAD * RESIDENT MajoritySample;

DROP TABLES MinorityRows, MajoritySample, TrainingData;
```

> Undersampling discards data. Only use when the majority class is large enough that losing 60–80% of it still leaves a robust training set (thousands of rows).

**Strategy 3 — Oversample the minority class (data-level)**

Duplicate minority class rows to increase their representation. Qlik Predict's intelligent optimization does this automatically, but for extreme imbalance the automatic ratio may not go far enough.

```qlik
// Oversample: duplicate minority class rows N times
MajorityRows:
LOAD * RESIDENT TrainingData WHERE Target = 'No';

MinorityRows:
LOAD * RESIDENT TrainingData WHERE Target = 'Yes';

// Duplicate minority rows 4 times (adjust multiplier to target ratio)
OversampledMinority:
LOAD * RESIDENT MinorityRows;
CONCATENATE (OversampledMinority) LOAD * RESIDENT MinorityRows;
CONCATENATE (OversampledMinority) LOAD * RESIDENT MinorityRows;
CONCATENATE (OversampledMinority) LOAD * RESIDENT MinorityRows;

BalancedDataset:
LOAD * RESIDENT MajorityRows;
CONCATENATE (BalancedDataset)
LOAD * RESIDENT OversampledMinority;

DROP TABLES MajorityRows, MinorityRows, OversampledMinority, TrainingData;
```

> Oversampling can lead to overfitting since the model sees identical rows. It works best combined with robust algorithms (e.g., gradient boosting) and cross-validation.

**Strategy 4 — Combine undersampling + oversampling (hybrid)**

For severe imbalance, combine both: moderately undersample the majority while moderately oversampling the minority to meet in the middle. This avoids the extremes of discarding too much data or duplicating too many rows.

```qlik
// Hybrid: undersample majority to ~40% and oversample minority 3x
MajoritySample:
LOAD * RESIDENT TrainingData WHERE Target = 'No' AND Rand() <= 0.4;

MinorityRows:
LOAD * RESIDENT TrainingData WHERE Target = 'Yes';

OversampledMinority:
LOAD * RESIDENT MinorityRows;
CONCATENATE (OversampledMinority) LOAD * RESIDENT MinorityRows;
CONCATENATE (OversampledMinority) LOAD * RESIDENT MinorityRows;

BalancedDataset:
LOAD * RESIDENT MajoritySample;
CONCATENATE (BalancedDataset)
LOAD * RESIDENT OversampledMinority;

DROP TABLES MajoritySample, MinorityRows, OversampledMinority, TrainingData;
```

**Strategy 5 — Intelligent model optimization auto-balancing**

When enabled, Qlik Predict detects class imbalance and iteratively oversamples the minority class at different ratios to find the optimal balance for model performance. This is convenient but may be insufficient for extreme imbalance (<5% minority). Use it as a complement to manual data-level strategies, not as a replacement for severe cases.

**Strategy 6 — Segment and train separate models**

If the population is heterogeneous, segment the data by a dominant feature (e.g., product type, region) and train separate binary classification experiments. Subgroups may have better class balance, and specialized models often outperform a single general model.

**Recommended approach for severe imbalance:**
1. Redefine the target if possible (Strategy 1).
2. Apply a hybrid resampling in the load script (Strategy 4).
3. Train v1 with manual optimization to inspect raw feature importances.
4. Train v2 with intelligent optimization on the resampled data to compare.
5. Evaluate F1, precision, recall, and the confusion matrix — not accuracy.

---

## 7. Date Feature Engineering

### Manual Date Engineering in Load Script
```qlik
DateFeatures:
LOAD *,
    Year(TransactionDate) as Year,
    Month(TransactionDate) as Month,
    Day(TransactionDate) as DayOfMonth,
    WeekDay(TransactionDate) as DayOfWeek,
    Week(TransactionDate) as WeekNumber,
    Ceil(Month(TransactionDate) / 3) as Quarter,
    If(WeekDay(TransactionDate) >= 5, 1, 0) as IsWeekend,
    Today() - TransactionDate as DaysSinceEvent
RESIDENT RawData;
```

### Data Flow: Use the Date Processor
The **Date** processor can extract components (year, month, day, quarter) and calculate durations.

---

## 8. Qlik Predict Auto-Engineered Features

When a column is profiled as a date type, Qlik Predict automatically generates derived features:
- Year, Month, Day, DayOfWeek, Hour, Minute, Quarter, WeekOfYear, and more.
- These auto-engineered features do not count toward dataset size limits.
- You can disable individual auto-engineered features in the experiment configuration.
- Auto-engineered date features are **not available** for time series experiments.

**When to rely on auto-engineering vs. manual:**
- Use auto-engineering for standard date decomposition.
- Manually engineer features for: date differences (e.g., days since last purchase), custom periods, domain-specific seasons, and interaction features.
