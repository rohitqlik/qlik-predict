# Model Evaluation & Iterative Improvement

## Table of Contents
1. Understanding Model Scores by Experiment Type
2. Interpreting Permutation Importance
3. Interpreting SHAP Importance
4. Iterative Refinement Workflow
5. Intelligent Model Optimization
6. Deployment & Monitoring

---

## 1. Understanding Model Scores by Experiment Type

### Binary Classification
| Metric | What It Measures | Good Range | Notes |
|---|---|---|---|
| **F1** | Harmonic mean of precision and recall | >0.70 good, >0.85 excellent | Primary metric. Balances false positives and negatives. |
| **Accuracy** | Correct predictions / total predictions | Depends on class balance | Misleading with imbalanced targets; F1 is preferred. |
| **ROC-AUC** | Discrimination ability across thresholds | >0.80 good, >0.90 excellent | Useful for comparing models; 0.5 = random. |
| **Precision** | True positives / predicted positives | Context-dependent | Prioritize when false positives are costly (e.g., fraud alerts). |
| **Recall** | True positives / actual positives | Context-dependent | Prioritize when false negatives are costly (e.g., disease screening). |

**Interpreting the confusion matrix:** Rows = actual class, columns = predicted class. Off-diagonal cells reveal where the model struggles.

**Interpreting the ROC curve:** The further the curve bows toward the top-left corner, the better. A flat diagonal = random classifier.

### Regression
| Metric | What It Measures | Good Range | Notes |
|---|---|---|---|
| **R²** | Proportion of variance explained | >0.60 good, >0.80 excellent | 1.0 = perfect; can be negative if model is worse than mean. |
| **MAE** | Average absolute prediction error | Domain-dependent | In the same units as the target. Lower = better. |
| **RMSE** | Root mean squared error | Domain-dependent | Penalizes large errors more than MAE. |

**Tip:** Always evaluate MAE in business terms. An MAE of $50 on a $10,000 deal is excellent; on a $100 order it is poor.

### Multiclass Classification
| Metric | What It Measures | Notes |
|---|---|---|
| **F1 Macro** | Average F1 across all classes (unweighted) | Treats each class equally regardless of size. |
| **F1 Weighted** | Weighted average F1 by class size | Equivalent to binary F1 extended to multiclass. |
| **Micro F1** | Global F1 across the full confusion matrix | Same as global accuracy for multiclass. |
| **Accuracy** | Fraction of correct predictions | Can be misleading with imbalanced classes. |

### Time Series
| Metric | What It Measures | Notes |
|---|---|---|
| **MASE** | Mean absolute scaled error vs. naive forecast | <1 means model beats naive; primary metric. |
| **MAE** | Mean absolute error | In target units. |
| **MAPE** | Mean absolute percentage error | Useful for relative comparison. |
| **WMAPE** | Weighted MAPE | Less sensitive to small-value outliers than MAPE. |

---

## 2. Interpreting Permutation Importance

Permutation importance measures how much model performance decreases when a feature's values are randomly shuffled. Available in the Models tab after training.

### What to look for

**One feature dominates (>80% importance):**
- Very likely target leakage. Investigate whether the feature is derived from or a consequence of the target.
- Remove it, retrain, and compare scores. If scores drop dramatically, the feature was providing illegitimate information.

**Several features with moderate importance (5–30% each):**
- Healthy distribution. The model is learning from multiple signals.
- Consider if any can be improved through better engineering.

**Features with near-zero importance:**
- These add noise. Exclude them in the next version to reduce overfitting.
- Fewer features often improve generalization.

**Tip:** Permutation importance is computed on the entire holdout set. It tells you which features matter globally but not *how* they matter (direction, magnitude). For that, use SHAP.

---

## 3. Interpreting SHAP Importance

SHAP (SHapley Additive exPlanations) values show how each feature contributes to individual predictions relative to the average prediction.

### Key differences from permutation importance

| Aspect | Permutation Importance | SHAP Importance |
|---|---|---|
| Level | Global (dataset-wide) | Row-level (aggregated for display) |
| Direction | No direction | Positive or negative influence |
| Value insight | Which features matter | How feature *values* influence predictions |
| Use | Feature selection | Explanation, storytelling, debugging |

### How to use SHAP in refinement

- **Bar chart (Models tab):** Shows average absolute SHAP per feature. Identify top drivers and noise features.
- **Analyze tab - SHAP scatter plots:** Show how individual feature values map to SHAP values. Look for:
  - Clear monotonic trends (higher feature value → higher/lower prediction) = strong signal.
  - Random scatter = feature may not be useful despite appearing important on average.
  - Clusters or segments = potential opportunity to split models by group.

### SHAP in predictions

When generating predictions from a deployed model, optionally output:
- **SHAP dataset:** One row per prediction with `<feature>_SHAP` columns showing each feature's contribution.
- **Coordinate SHAP dataset:** Long format with columns `index`, `automl_feature`, `SHAP_value`. Useful for visualization in Qlik Sense.

---

## 4. Iterative Refinement Workflow

After running v1, follow this cycle to improve models:

### Step 1: Assess baseline scores
- Check the recommended model (Best, Most Accurate, Fastest).
- Compare holdout metrics to cross-validation metrics. Large gaps suggest overfitting.
- Note the F1 / R² / MASE values as the baseline.

### Step 2: Diagnose issues

| Symptom | Likely Cause | Action |
|---|---|---|
| Very high scores (F1 >0.97, R² >0.98) | Target leakage | Check top permutation importance features. Remove suspects and retrain. |
| Low scores across all models | Insufficient signal in features | Return to feature engineering (Phase 3). Add domain features, lag features, or richer data. |
| Overfitting (train score >> holdout score) | Too many features or too little data | Remove low-importance features. Consider enabling hyperparameter optimization. |
| One class poorly predicted (confusion matrix) | Class imbalance or feature gaps | Apply manual resampling in load script (see data-prep-feature-engineering.md, Class Imbalance section). Run v2 with intelligent optimization. Engineer features specific to the underperforming class. |
| High MAE in regression | Outliers or heterogeneous population | Consider capping outliers. Try segmenting data and training separate models (e.g., by region). |

### Step 3: Create a new version

In the experiment:
1. Select the model to base the new version on.
2. Click **View configuration** → **New version**.
3. Apply changes:
   - **Exclude features:** Remove leaky, low-importance, or redundant features.
   - **Add features:** If you've engineered new features and refreshed the dataset.
   - **Change feature types:** E.g., numeric day-of-week → categorical.
   - **Toggle algorithms:** Exclude underperforming algorithms to speed up training.
   - **Enable hyperparameter optimization:** Tune model parameters automatically.
   - **Toggle intelligent model optimization:** Turn off for manual control, or on for automatic refinement.
4. Click **Run training**.

### Step 4: Compare versions

- Use the Compare tab to view metrics side by side across versions.
- Check if changes improved holdout metrics without degrading cross-validation stability.
- Look at the Model training summary (if intelligent optimization was used) to understand what Qlik Predict did automatically.

### Step 5: Repeat

Iterate until:
- Scores plateau (diminishing returns from additional feature engineering).
- The model meets the business threshold for acceptable accuracy.
- A clean, explainable model with reasonable SHAP distributions is achieved.

---

## 5. Intelligent Model Optimization

Enabled by default for binary classification, multiclass classification, and regression. Not available for time series.

### What it does automatically
- **Feature selection:** Drops features with suspected leakage, low permutation importance, or high noise.
- **Class balancing:** For binary classification, iteratively oversamples the minority class to find the optimal ratio.
- **Advanced transformations:** Applies additional data preprocessing beyond the default pipeline.
- **Multiple sampling ratios:** For large datasets, trains models on various data subsets.
- **Per-model feature sets:** Each algorithm may use a different feature combination.

### Recommended versioning workflow

**v1 — Run with manual optimization (intelligent optimization OFF).**
This gives a clean baseline where all configured features are included in every model. Use v1 to:
- Inspect permutation importance across all features and spot target leakage yourself.
- Review SHAP distributions to understand how each feature influences predictions.
- Establish a baseline score (F1, R², etc.) before any automatic refinement.
- Identify which features to keep, exclude, or re-engineer.

**v2 — Run with intelligent optimization ON.**
Now let Qlik Predict automatically drop suspected leakage, low-importance features, and apply advanced transformations. Use v2 to:
- Compare which features intelligent optimization chose to drop vs. your own assessment.
- Check whether automatic class balancing improved minority class recall.
- Compare v2 scores against the v1 baseline.

**v3+ — Return to manual optimization for fine-tuning.**
Base subsequent manual versions on v1 (or another manual version), not on the intelligent optimization version. This avoids a known UI issue: creating a new manual version after intelligent optimization triggers a warning popup every time you try to re-include a feature that was auto-excluded. By basing new versions on a prior manual version, all features remain freely selectable.

> **Why manual first?** Running intelligent optimization on v1 is convenient, but it obscures the raw feature landscape. You lose visibility into overall feature importances before any features are dropped. Starting manual lets you form your own assessment, then use intelligent optimization as a second opinion rather than a black box.

### Interpreting the Model Training Summary
After intelligent optimization, each model includes a summary explaining:
- Which features were dropped and why (leakage, low importance).
- Whether class balancing was applied and at what ratio.
- Whether the model is a baseline (full feature set) or optimized.
- Compare the optimized model to the baseline to verify improvement.

---

## 6. Deployment & Monitoring

### Deploying a model
1. From the Analyze tab, select the best model.
2. Click **Deploy** to create an ML deployment.
3. The default alias points to this model. You can add up to 10 aliases for A/B testing.

### Model aliases
- An alias is a dynamic pointer within a deployment. Predictions reference an alias, not a specific model.
- Swap models behind an alias without breaking downstream prediction pipelines.
- Use aliases for: champion/challenger testing, gradual rollout, seasonal model rotation.

### Generating predictions
- **Batch predictions:** Upload an apply dataset (same schema as training, minus the target). Qlik Predict generates predicted values, confidence scores, and optionally SHAP datasets.
- **Real-time predictions:** Use the Machine Learning API endpoint for individual or small-batch scoring.
- **Apply dataset requirements:** Same feature columns and data types as training. Target column is optional. Extra columns are ignored.

### Data drift monitoring
After running predictions, check the **Data drift monitoring** pane in the ML deployment:
- Shows how feature distributions in the apply data differ from training data.
- Significant drift may indicate that the model needs retraining.
- Complement with **Operations monitoring** to track prediction volume and latency.

### When to retrain
- Feature distributions have drifted significantly (data drift alerts).
- Business conditions have changed (e.g., new products, market shifts).
- Model accuracy on recent data has degraded (compare predictions to actual outcomes when available).
- New data or features have become available.

**Retraining workflow:**
1. Refresh or replace the training dataset in the experiment.
2. Run a new experiment version.
3. Compare new models to the currently deployed model.
4. If improved, deploy the new model to the existing ML deployment using alias swap.
