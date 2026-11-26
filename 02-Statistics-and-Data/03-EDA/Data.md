# Data Understanding and Preparation

*Last updated: 27 November 2026 · Simple explanations, editable processes and detailed topic notes.*

**Contents**

- [01 · Start here](#data-start)
- [02 · Follow one complete process](#data-worked-process)
- [03 · Data Understanding and Preparation](#data-data-understanding-and-preparation)
- [04 · Turn data problems into pipeline choices](#practice-turn-data-problems-into-pipeline-choices)
- [05 · Explore](#explore)
- [06 · Exploratory Data Analysis](#exploratory-data-analysis)
    - [6.1 · EDA Process](#eda-process)
    - [6.2 · Univariate Analysis](#univariate-analysis)
    - [6.3 · Bivariate Analysis](#bivariate-analysis)
    - [6.4 · Multivariate Analysis](#multivariate-analysis)
    - [6.5 · Missing Data Analysis](#missing-data-analysis)
        - [6.5.1 · Types of Missingness](#types-of-missingness)
            - [6.5.1.1 · MCAR Missing Completely at Random](#mcar-missing-completely-at-random)
            - [6.5.1.2 · MAR Missing at Random](#mar-missing-at-random)
            - [6.5.1.3 · MNAR Missing Not at Random](#mnar-missing-not-at-random)
        - [6.5.2 · Missing Data Visualization](#missing-data-visualization)
        - [6.5.3 · Impact Assessment](#impact-assessment)
    - [6.6 · Outlier Detection](#outlier-detection)
        - [6.6.1 · Statistical Methods](#statistical-methods)
            - [6.6.1.1 · Z Score Method](#z-score-method)
            - [6.6.1.2 · IQR Method](#iqr-method)
            - [6.6.1.3 · Modified Z Score](#modified-z-score)
            - [6.6.1.4 · Grubbs Test](#grubbs-test)
        - [6.6.2 · Visualization Methods](#visualization-methods)
            - [6.6.2.1 · Box Plots](#box-plots)
            - [6.6.2.2 · Scatter Plots](#scatter-plots)
            - [6.6.2.3 · Distribution Plots](#distribution-plots)
        - [6.6.3 · Machine Learning Methods](#machine-learning-methods)
            - [6.6.3.1 · Isolation Forest](#isolation-forest)
            - [6.6.3.2 · Local Outlier Factor](#local-outlier-factor)
            - [6.6.3.3 · One Class SVM](#one-class-svm)
        - [6.6.4 · Domain Specific Outliers](#domain-specific-outliers)
    - [6.7 · Data Quality Assessment](#data-quality-assessment)
    - [6.8 · Data Visualization](#data-visualization)
        - [6.8.1 · Visualization Principles](#visualization-principles)
            - [6.8.1.1 · Chart Selection Guide](#chart-selection-guide)
            - [6.8.1.2 · Color Theory](#color-theory)
            - [6.8.1.3 · Storytelling with Data](#storytelling-with-data)
            - [6.8.1.4 · Common Mistakes](#common-mistakes)
        - [6.8.2 · Matplotlib](#matplotlib)
            - [6.8.2.1 · Basic Plots](#basic-plots)
            - [6.8.2.2 · Customization](#customization)
            - [6.8.2.3 · Subplots](#subplots)
            - [6.8.2.4 · Advanced Plots](#advanced-plots)
        - [6.8.3 · Seaborn](#seaborn)
            - [6.8.3.1 · Statistical Plots](#statistical-plots)
            - [6.8.3.2 · Distribution Plots](#distribution-plots-2)
            - [6.8.3.3 · Categorical Plots](#categorical-plots)
            - [6.8.3.4 · Regression Plots](#regression-plots)
            - [6.8.3.5 · Matrix Plots](#matrix-plots)
        - [6.8.4 · Plotly](#plotly)
            - [6.8.4.1 · Interactive Plots](#interactive-plots)
            - [6.8.4.2 · Dashboards](#dashboards)
            - [6.8.4.3 · 3D Plots](#3d-plots)
        - [6.8.5 · Advanced Visualization](#advanced-visualization)
            - [6.8.5.1 · Geographical Maps](#geographical-maps)
            - [6.8.5.2 · Network Graphs](#network-graphs)
            - [6.8.5.3 · Hierarchical Plots](#hierarchical-plots)
            - [6.8.5.4 · Animation](#animation)
- [07 · Data Preparation and Feature Engineering](#data-preparation-and-feature-engineering)
    - [7.1 · Data Preprocessing](#data-preprocessing)
        - [7.1.1 · Data Cleaning](#data-cleaning)
        - [7.1.2 · Missing Value Handling](#missing-value-handling)
            - [7.1.2.1 · Deletion Methods](#deletion-methods)
            - [7.1.2.2 · Imputation Methods](#imputation-methods)
                - [7.1.2.2.1 · Mean Median Mode](#mean-median-mode)
                - [7.1.2.2.2 · Forward Backward Fill](#forward-backward-fill)
                - [7.1.2.2.3 · KNN Imputation](#knn-imputation)
                - [7.1.2.2.4 · Iterative Imputation](#iterative-imputation)
            - [7.1.2.3 · Model Based Imputation](#model-based-imputation)
        - [7.1.3 · Encoding Categorical Variables](#encoding-categorical-variables)
            - [7.1.3.1 · Label Encoding](#label-encoding)
            - [7.1.3.2 · One Hot Encoding](#one-hot-encoding)
            - [7.1.3.3 · Ordinal Encoding](#ordinal-encoding)
            - [7.1.3.4 · Target Encoding](#target-encoding)
            - [7.1.3.5 · Frequency Encoding](#frequency-encoding)
            - [7.1.3.6 · Hash Encoding](#hash-encoding)
        - [7.1.4 · Feature Scaling](#feature-scaling)
            - [7.1.4.1 · Standardization Z Score](#standardization-z-score)
            - [7.1.4.2 · Min Max Normalization](#min-max-normalization)
            - [7.1.4.3 · Robust Scaling](#robust-scaling)
            - [7.1.4.4 · Max Abs Scaling](#max-abs-scaling)
            - [7.1.4.5 · Unit Vector Scaling](#unit-vector-scaling)
        - [7.1.5 · Handling Imbalanced Data](#handling-imbalanced-data)
            - [7.1.5.1 · Resampling Methods](#resampling-methods)
                - [7.1.5.1.1 · Random Oversampling](#random-oversampling)
                - [7.1.5.1.2 · Random Undersampling](#random-undersampling)
                - [7.1.5.1.3 · SMOTE](#smote)
                - [7.1.5.1.4 · ADASYN](#adasyn)
                - [7.1.5.1.5 · Tomek Links](#tomek-links)
            - [7.1.5.2 · Class Weights](#class-weights)
            - [7.1.5.3 · Ensemble Methods](#ensemble-methods)
    - [7.2 · Feature Engineering](#feature-engineering)
        - [7.2.1 · Feature Creation](#feature-creation)
            - [7.2.1.1 · Mathematical Transformations](#mathematical-transformations)
            - [7.2.1.2 · Polynomial Features](#polynomial-features)
            - [7.2.1.3 · Interaction Features](#interaction-features)
            - [7.2.1.4 · Domain Specific Features](#domain-specific-features)
            - [7.2.1.5 · Aggregation Features](#aggregation-features)
        - [7.2.2 · Feature Transformation](#feature-transformation)
            - [7.2.2.1 · Log Transform](#log-transform)
            - [7.2.2.2 · Square Root Transform](#square-root-transform)
            - [7.2.2.3 · Box Cox Transform](#box-cox-transform)
            - [7.2.2.4 · Yeo Johnson Transform](#yeo-johnson-transform)
            - [7.2.2.5 · Binning Discretization](#binning-discretization)
        - [7.2.3 · Text Features](#text-features)
        - [7.2.4 · Automated Feature Engineering](#automated-feature-engineering)
    - [7.3 · Feature Selection](#feature-selection)
        - [7.3.1 · Filter Methods](#filter-methods)
            - [7.3.1.1 · Correlation Based](#correlation-based)
            - [7.3.1.2 · Chi Square Test](#chi-square-test)
            - [7.3.1.3 · Information Gain](#information-gain)
            - [7.3.1.4 · ANOVA F Test](#anova-f-test)
            - [7.3.1.5 · Mutual Information](#mutual-information)
        - [7.3.2 · Wrapper Methods](#wrapper-methods)
            - [7.3.2.1 · Forward Selection](#forward-selection)
            - [7.3.2.2 · Backward Elimination](#backward-elimination)
            - [7.3.2.3 · Recursive Feature Elimination](#recursive-feature-elimination)
        - [7.3.3 · Embedded Methods](#embedded-methods)
            - [7.3.3.1 · Lasso L1](#lasso-l1)
            - [7.3.3.2 · Tree Based Importance](#tree-based-importance)
- [08 · Build features that could have existed at score time](#practical-case)
- [09 · EXPLORATORY DATA ANALYSIS (EDA)](#data-exploratory-data-analysis-eda)
- [10 · FIRST LOOK AT DATA](#data-first-look-at-data)
- [11 · DATA QUALITY CHECK](#data-data-quality-check)
    - [11.1 · Missing Values](#data-missing-values)
    - [11.2 · Duplicates](#data-duplicates)
- [12 · UNIVARIATE ANALYSIS](#data-univariate-analysis)
    - [12.1 · Numeric Variables](#data-numeric-variables)
    - [12.2 · Categorical Variables](#data-categorical-variables)
- [13 · BIVARIATE ANALYSIS](#data-bivariate-analysis)
    - [13.1 · Numeric vs Numeric](#data-numeric-vs-numeric)
    - [13.2 · Numeric vs Categorical](#data-numeric-vs-categorical)
- [14 · MULTIVARIATE ANALYSIS](#data-multivariate-analysis)
- [15 · OUTLIER DETECTION](#data-outlier-detection)
- [16 · FEATURE ENGINEERING](#data-feature-engineering)
- [17 · COMPLETE EDA PIPELINE](#data-complete-eda-pipeline)
- [18 · DATA VISUALIZATION](#data-data-visualization)
- [19 · MATPLOTLIB BASICS](#data-matplotlib-basics)
    - [19.1 · Basic Structure](#data-basic-structure)
    - [19.2 · Customization Options](#data-customization-options)
    - [19.3 · Subplots](#data-subplots)
- [20 · CHART TYPES](#data-chart-types)
    - [20.1 · Line Plot](#data-line-plot)
    - [20.2 · Scatter Plot](#data-scatter-plot)
    - [20.3 · Bar Chart](#data-bar-chart)
    - [20.4 · Histogram](#data-histogram)
    - [20.5 · Box Plot](#data-box-plot)
    - [20.6 · Heatmap](#data-heatmap)
- [21 · SEABORN](#data-seaborn)
    - [21.1 · Distribution Plots](#data-distribution-plots)
    - [21.2 · Relationship Plots](#data-relationship-plots)
    - [21.3 · Categorical Plots](#data-categorical-plots)
- [22 · PLOTLY INTERACTIVE](#data-plotly-interactive)
- [23 · BEST PRACTICES](#data-best-practices)
    - [23.1 · Choose Right Chart Type](#data-choose-right-chart-type)
    - [23.2 · Professional Styling](#data-professional-styling)
- [24 · DASHBOARD CREATION](#data-dashboard-creation)
- [25 · FEATURE ENGINEERING ROADMAP](#data-feature-engineering-roadmap)
- [26 · HANDLING MISSING DATA](#data-handling-missing-data)
    - [26.1 · Decision Framework](#data-decision-framework)
    - [26.2 · Imputation Strategies](#data-imputation-strategies)
    - [26.3 · The Missing Indicator](#data-the-missing-indicator)
- [27 · ENCODING CATEGORICAL FEATURES](#data-encoding-categorical-features)
    - [27.1 · Encoding Methods Comparison](#data-encoding-methods-comparison)
    - [27.2 · Label Encoding](#data-label-encoding)
    - [27.3 · One-Hot Encoding](#data-one-hot-encoding)
    - [27.4 · Target Encoding](#data-target-encoding)
    - [27.5 · Frequency Encoding](#data-frequency-encoding)
    - [27.6 · Encoding Decision Tree](#data-encoding-decision-tree)
- [28 · FEATURE SCALING](#data-feature-scaling)
    - [28.1 · Scaling Methods](#data-scaling-methods)
    - [28.2 · Standardization (Z-Score)](#data-standardization-z-score)
    - [28.3 · Min-Max Normalization](#data-min-max-normalization)
    - [28.4 · Robust Scaler](#data-robust-scaler)
    - [28.5 · Which Scaler to Use?](#data-which-scaler-to-use)
- [29 · FEATURE CREATION](#data-feature-creation)
    - [29.1 · Domain-Specific Features](#data-domain-specific-features)
    - [29.2 · Common Feature Engineering Techniques](#data-common-feature-engineering-techniques)
    - [29.3 · Feature Interaction Example](#data-feature-interaction-example)
- [30 · FEATURE SELECTION](#data-feature-selection)
    - [30.1 · Feature Selection Methods](#data-feature-selection-methods)
    - [30.2 · Filter Methods (Fast)](#data-filter-methods-fast)
    - [30.3 · Wrapper Methods (Slow but Good)](#data-wrapper-methods-slow-but-good)
    - [30.4 · Embedded Methods (Best)](#data-embedded-methods-best)
    - [30.5 · Feature Selection Decision Guide](#data-feature-selection-decision-guide)
- [31 · ADVANCED TECHNIQUES](#data-advanced-techniques)
    - [31.1 · Polynomial Features](#data-polynomial-features)
    - [31.2 · Binning (Discretization)](#data-binning-discretization)
    - [31.3 · Feature Crosses](#data-feature-crosses)
    - [31.4 · Target Statistics](#data-target-statistics)

<a id="data-start"></a>
## 01 · Start here

**Data understanding and preparation turn raw records into useful, trustworthy data for analysis or modeling.** EDA, cleaning, feature engineering and feature selection belong to this same process.

| Order | Work | Decision it supports |
|---:|---|---|
| 1 | Define outcome, row grain and prediction time | What may a feature contain? |
| 2 | Profile types, missingness, keys and ranges | Can the fields be trusted? |
| 3 | Plot distributions and relationships | Which patterns or problems need investigation? |
| 4 | Split by time, group or random sampling as appropriate | What does an unseen case mean? |
| 5 | Fit cleaning, encoding, scaling and selection on training data | How do we avoid leakage? |
| 6 | Apply the fitted preparation to held-out data | Does the process generalize? |
| 7 | Record schema and transformation versions | Can training and serving agree? |

Use business knowledge to separate an impossible value from an unusual but real value. Do not delete a valid large transaction merely because it lies far from the mean.

![Missing values occur in different fields and records](../../images/curriculum/02-Statistics-and-Data/03-EDA/001-data-missing-pattern.png)

A blank is not automatically zero. Missingness may itself carry information; investigate how the value becomes missing before imputing it.


<a id="data-worked-process"></a>
## 02 · Follow one complete process

**Prepare parcel weights for a delivery-cost model.** The three training weights are 1 kg, missing and 5 kg. A held-out parcel weighs 100 kg.

| Step | Training calculation | Held-out handling |
|---|---|---|
| Validate | Reject impossible negative weights | Apply the same rule |
| Impute | Training median = 3 kg | Reuse 3; do not recompute with held-out values |
| Add indicator if useful | Record which rows were originally missing | Apply the same definition |
| Scale if needed | Fit scaling on the imputed training values | Reuse fitted parameters |
| Check extreme values | Investigate 100 kg using business limits | Do not silently cap based on the test result |

```python
import numpy as np
from sklearn.impute import SimpleImputer
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler

train_weight = np.array([[1.0], [np.nan], [5.0]])
held_out_weight = np.array([[100.0]])
preparation = make_pipeline(SimpleImputer(strategy="median"), StandardScaler())
train_ready = preparation.fit_transform(train_weight)
held_out_ready = preparation.transform(held_out_weight)
assert preparation[0].statistics_[0] == 3.0
```

![Prepare features using only information available before the prediction cutoff](../../images/curriculum/02-Statistics-and-Data/03-EDA/002-data-leakage-boundary.png)

| Feature operation | Useful when | Main risk |
|---|---|---|
| One-hot encoding | Categories have no numerical order | Unseen categories and very wide output |
| Ordinal encoding | A meaningful order exists | Inventing distances between labels |
| Scaling | Distance or optimization depends on feature magnitude | Fitting on the full dataset |
| Log transform | Positive values span a wide range and a multiplicative scale helps | Zeros/negatives and changed interpretation |
| Lag / rolling feature | Past behavior helps a future prediction | Including the current/future outcome |
| Filter selection | Simple training-only statistical screening | Ignoring interactions or repeated testing |
| Wrapper / embedded selection | Selection should depend on model behavior | Selection outside cross-validation leaks information |

**Target encoding requires extra care:** a training row must not receive an encoding that uses its own target. Use suitable out-of-fold/time-aware encoding. Evaluate the entire preparation-and-model pipeline inside each validation fold.


<a id="data-data-understanding-and-preparation"></a>
## 03 · Data Understanding and Preparation

One document for exploratory data analysis, visualization, preprocessing, feature engineering, and feature selection.


<a id="practice-turn-data-problems-into-pipeline-choices"></a>
## 04 · Turn data problems into pipeline choices

A missing field is a clue about how data entered the system. Repairing it without investigating can hide the original problem.


**Diagnose** → **Transform** → **Validate**

A new form requires area, while an older version left it blank. Compare missingness by form version and fit an imputer inside validation folds. Check whether a missing-area flag is both useful and available at prediction time.


| Situation | What to try |
| --- | --- |
| Mixed units | Normalize from source metadata before modelling. |
| Missingness follows a known workflow | Impute and test a flag with realistic splits. |
| A field is recorded after the target | Exclude it from inputs regardless of offline lift. |


<a id="explore"></a>
## 05 · Explore

![Start with a question and the observation unit. For stale listings, inspect one row per eligible listing and count how many have completed the observation window. A persuasive plot is useless if rows describe events while the denominator describes listings.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/003-explore.png)

Start with a question and the observation unit. For stale listings, inspect one row per eligible listing and count how many have completed the observation window. A persuasive plot is useless if rows describe events while the denominator describes listings.

→ prepare → engineer → select features


<a id="exploratory-data-analysis"></a>
## 06 · Exploratory Data Analysis

EDA tests what the dataset can support through inspection, visualization, and data-quality checks. Keep observations separate from causal claims and reserve confirmatory data before choosing what to test.

One document for exploratory data analysis, data diagnosis, and visualization.


<a id="eda-process"></a>
### 6.1 · EDA Process

![Define the decision and grain → inspect schema and duplicates → summarize distributions and missingness → inspect relationships → verify likely errors → record data limits. Keep a raw snapshot and a log of every exclusion.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/005-eda-process.png)

Define the decision and grain → inspect schema and duplicates → summarize distributions and missingness → inspect relationships → verify likely errors → record data limits. Keep a raw snapshot and a log of every exclusion.


<a id="univariate-analysis"></a>
### 6.2 · Univariate Analysis

![Use a distribution plot and robust quantiles for a numeric variable, or a frequency table for a category. Check impossible values and missing counts alongside the center. One variable at a time simplifies diagnosis but can conceal subgroup structure.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/006-univariate-analysis.png)

Use a distribution plot and robust quantiles for a numeric variable, or a frequency table for a category. Check impossible values and missing counts alongside the center. One variable at a time simplifies diagnosis but can conceal subgroup structure.


<a id="bivariate-analysis"></a>
### 6.3 · Bivariate Analysis

![Choose by pair type. Plot two numeric variables in a scatterplot, compare numeric distributions by category, and use a contingency table for two categories. Inspect sample count and confounding groups before interpreting a trend.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/007-bivariate-analysis.png)

Choose by pair type. Plot two numeric variables in a scatterplot, compare numeric distributions by category, and use a contingency table for two categories. Inspect sample count and confounding groups before interpreting a trend.


<a id="multivariate-analysis"></a>
### 6.4 · Multivariate Analysis

![Use facets, conditional summaries, or a small model to inspect several variables. For example, plot price versus staleness separately by neighbourhood and property type. Relationships can reverse when combining groups with different composition.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/008-multivariate-analysis.png)

Use facets, conditional summaries, or a small model to inspect several variables. For example, plot price versus staleness separately by neighbourhood and property type. Relationships can reverse when combining groups with different composition.


<a id="missing-data-analysis"></a>
### 6.5 · Missing Data Analysis

Measure which values are missing, which rows share gaps, and what process produced them. Distinguish unavailable, unknown, and not applicable. The treatment must reflect what will be known at prediction time.


<a id="types-of-missingness"></a>
#### 6.5.1 · Types of Missingness

![Three possible missingness mechanisms: random upload error, form-version effect, and unobserved apartment area.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/010-missingness-mechanisms.png)

MCAR, MAR, and MNAR are assumptions about how missingness arises. Observed data can discredit some simple explanations but usually cannot determine whether an unobserved value affects its own absence. Use source knowledge and sensitivity analyses.


<a id="mcar-missing-completely-at-random"></a>
##### 6.5.1.1 · MCAR Missing Completely at Random

![Missingness is independent of measured and unmeasured values under MCAR. A random hardware loss can approximate it. Complete-case estimates can be valid for many targets under MCAR, but discarding records still reduces precision.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/011-mcar-missing-completely-at-random.png)

Missingness is independent of measured and unmeasured values under MCAR. A random hardware loss can approximate it. Complete-case estimates can be valid for many targets under MCAR, but discarding records still reduces precision.


<a id="mar-missing-at-random"></a>
##### 6.5.1.2 · MAR Missing at Random

![Under MAR, missingness may depend on observed variables but is independent of the missing values given those variables. If an older app makes location optional, device version may explain missingness. An imputer or model should account for the observed drivers under this assumption.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/012-mar-missing-at-random.png)

Under MAR, missingness may depend on observed variables but is independent of the missing values given those variables. If an older app makes location optional, device version may explain missingness. An imputer or model should account for the observed drivers under this assumption.


<a id="mnar-missing-not-at-random"></a>
##### 6.5.1.3 · MNAR Missing Not at Random

![Under MNAR, a value's absence still depends on unseen information after conditioning on observed data. Expensive listings may suppress price even within known listing types. Report sensitivity to plausible missing prices or improve measurement rather than claiming an imputer recovered the distribution.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/013-mnar-missing-not-at-random.png)

Under MNAR, a value's absence still depends on unseen information after conditioning on observed data. Expensive listings may suppress price even within known listing types. Report sensitivity to plausible missing prices or improve measurement rather than claiming an imputer recovered the distribution.


<a id="missing-data-visualization"></a>
#### 6.5.2 · Missing Data Visualization

![Plot null rates by column, source, and time. A missingness matrix or overlap heatmap can locate jointly affected fields. A spike after a release points to instrumentation, while broad averages can conceal it.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/014-missing-data-visualization.png)

Plot null rates by column, source, and time. A missingness matrix or overlap heatmap can locate jointly affected fields. A spike after a release points to instrumentation, while broad averages can conceal it.


<a id="impact-assessment"></a>
#### 6.5.3 · Impact Assessment

![Compare retained and excluded rows, especially across target, time, and subgroups. Test multiple plausible treatments and quantify their impact on the metric or model. Check whether missingness at serving time differs from training.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/015-impact-assessment.png)

Compare retained and excluded rows, especially across target, time, and subgroups. Test multiple plausible treatments and quantify their impact on the metric or model. Check whether missingness at serving time differs from training.


<a id="outlier-detection"></a>
### 6.6 · Outlier Detection

An outlier is unusual relative to a defined reference, while an error violates a known rule. An expensive listing can be valid and valuable. Flag possible cases, verify their source, then choose retention, correction, quarantine, or a robust model.


<a id="statistical-methods"></a>
#### 6.6.1 · Statistical Methods

Start with a clear reference distribution and a rule such as a standardized score or an IQR fence. Per-segment rules can improve comparability. A global threshold can flag whole legitimate subgroups.


<a id="z-score-method"></a>
##### 6.6.1.1 · Z Score Method

![A z-score measures distance from mean in standard deviations. A cutoff can suggest investigation for a roughly stable symmetric distribution. Outliers influence the mean and standard deviation, and a Gaussian interpretation is unsafe for skewed or clustered data.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/018-z-score-method.png)

A z-score measures distance from mean in standard deviations. A cutoff can suggest investigation for a roughly stable symmetric distribution. Outliers influence the mean and standard deviation, and a Gaussian interpretation is unsafe for skewed or clustered data.


<a id="iqr-method"></a>
##### 6.6.1.2 · IQR Method

![The observations 4, 5, 6, 7, 8, 9, 10, 11, and 22 give quartiles 6 and 10 using linear percentile interpolation. The upper fence is 16, so 22 is flagged.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/019-iqr-method.png)

Flag values outside Q1 − 1.5 IQR and Q3 + 1.5 IQR as candidates. This rule is robust to some extremes but does not estimate the probability of fraud or error. Asymmetry, discrete values, and tiny samples often call for a domain-specific rule.

For delivery times [4, 5, 6, 7, 8, 9, 10, 11, 22], linear sample percentiles give Q1 = 6 and Q3 = 10. The IQR is 4 and the upper fence is 16, so a 22-day delivery deserves inspection. The upper whisker ends at 11, the largest observation within the fence. The dashed line marks a rule, while the whisker marks an observed value. Document the quartile convention for small samples.


<a id="modified-z-score"></a>
##### 6.6.1.3 · Modified Z Score

![Scale the distance from the median using median absolute deviation, often 0.6745 × (x − median)/MAD. The method is robust to extremes under useful conditions. If MAD is zero, use an alternate rule or investigate why most values coincide.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/020-modified-z-score.png)

Scale the distance from the median using median absolute deviation, often 0.6745 × (x − median)/MAD. The method is robust to extremes under useful conditions. If MAD is zero, use an alternate rule or investigate why most values coincide.


<a id="grubbs-test"></a>
##### 6.6.1.4 · Grubbs Test

![Grubbs' test uses the largest standardized deviation to test a single extreme under an approximately normal independent sample. Repeated removal and retesting changes error rates and multiple outliers can mask one another. Prefer robust summaries when the reference distribution is unclear.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/021-grubbs-test.png)

Grubbs' test uses the largest standardized deviation to test a single extreme under an approximately normal independent sample. Repeated removal and retesting changes error rates and multiple outliers can mask one another. Prefer robust summaries when the reference distribution is unclear.


<a id="visualization-methods"></a>
#### 6.6.2 · Visualization Methods

Use plots to determine what makes a case unusual: one extreme coordinate, an unusual combination, or an abrupt change over time. Add group boundaries and meaningful units before applying a uniform threshold.


<a id="box-plots"></a>
##### 6.6.2.1 · Box Plots

![A box shows quartiles and usually a median, with whiskers set by a stated convention. Use side-by-side boxes to compare groups. A point beyond a whisker is a flag, and a box can hide multimodality or small sample size.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/023-box-plots.png)

A box shows quartiles and usually a median, with whiskers set by a stated convention. Use side-by-side boxes to compare groups. A point beyond a whisker is a flag, and a box can hide multimodality or small sample size.


<a id="scatter-plots"></a>
##### 6.6.2.2 · Scatter Plots

![Plot two numeric variables to spot nonlinear structure, clusters, and isolated pairs. Use opacity, hexbin, or samples for heavy overlap. Inspect axis scaling and whether point size adds information or distracts.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/024-scatter-plots.png)

Plot two numeric variables to spot nonlinear structure, clusters, and isolated pairs. Use opacity, hexbin, or samples for heavy overlap. Inspect axis scaling and whether point size adds information or distracts.


<a id="distribution-plots"></a>
##### 6.6.2.3 · Distribution Plots

![Histograms show counts or density over bins and ECDFs show the fraction below each value. Choose comparable bins and clearly label normalization. A kernel density estimate can oversmooth a small sample or spill beyond a variable's natural bounds.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/025-distribution-plots.png)

Histograms show counts or density over bins and ECDFs show the fraction below each value. Choose comparable bins and clearly label normalization. A kernel density estimate can oversmooth a small sample or spill beyond a variable's natural bounds.


<a id="machine-learning-methods"></a>
#### 6.6.3 · Machine Learning Methods

Fit a model-based detector when unusual combinations matter more than a single field. Validate ranked alerts with known issues or manual review, and track how many valid observations it flags. Detector thresholds define workload as well as statistical rarity.


<a id="isolation-forest"></a>
##### 6.6.3.1 · Isolation Forest

![Random splits usually isolate unusual points in fewer steps than dense points. Try it for tabular mixtures with many dimensions. Threshold and feature representation affect the review queue, and a rare valid segment can also isolate quickly.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/027-isolation-forest.png)

Random splits usually isolate unusual points in fewer steps than dense points. Try it for tabular mixtures with many dimensions. Threshold and feature representation affect the review queue, and a rare valid segment can also isolate quickly.

→ Anomaly Detection (ML)


<a id="local-outlier-factor"></a>
##### 6.6.3.2 · Local Outlier Factor

![LOF compares local density with that of neighbouring points. It suits groups at different densities, provided the distance and number of neighbours make sense. For unseen-row novelty detection, fit and score according to your estimator's separate novelty mode. scikit-learn outlier detection](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/028-local-outlier-factor.png)

LOF compares local density with that of neighbouring points. It suits groups at different densities, provided the distance and number of neighbours make sense. For unseen-row novelty detection, fit and score according to your estimator's separate novelty mode. [scikit-learn outlier detection](https://scikit-learn.org/stable/modules/outlier_detection.html)

→ Anomaly Detection (ML)


<a id="one-class-svm"></a>
##### 6.6.3.3 · One Class SVM

![A one-class SVM estimates a support boundary around typical training points. It can help when normal examples are available and anomalies are rare. Scale features and tune kernel and contamination-related settings, since dense large training sets can be expensive.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/029-one-class-svm.png)

A one-class SVM estimates a support boundary around typical training points. It can help when normal examples are available and anomalies are rare. Scale features and tune kernel and contamination-related settings, since dense large training sets can be expensive.

→ Anomaly Detection (ML)


<a id="domain-specific-outliers"></a>
#### 6.6.4 · Domain Specific Outliers

![Separate violations such as negative elapsed time from possible but unusual behavior such as a large order. Encode hard validity rules before using statistical flags. Have a domain owner judge uncertain cases and record the ruling for future tuning.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/030-domain-specific-outliers.png)

Separate violations such as negative elapsed time from possible but unusual behavior such as a large order. Encode hard validity rules before using statistical flags. Have a domain owner judge uncertain cases and record the ruling for future tuning.


<a id="data-quality-assessment"></a>
### 6.7 · Data Quality Assessment

![Check completeness, uniqueness, validity, consistency, and timeliness at the declared grain. Compare totals with a trusted source when available. Assign failure severity so a malformed key blocks publishing even when a small expected freshness delay does not.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/031-data-quality-assessment.png)

Check completeness, uniqueness, validity, consistency, and timeliness at the declared grain. Compare totals with a trusted source when available. Assign failure severity so a malformed key blocks publishing even when a small expected freshness delay does not.


<a id="data-visualization"></a>
### 6.8 · Data Visualization

Pick a chart by the question and declare units, time, denominator, and sample. Show uncertainty when it changes a decision. A chart of rate should retain access to numerator and denominator because small groups can look volatile.


<a id="visualization-principles"></a>
#### 6.8.1 · Visualization Principles

Put the main comparison on a common spatial scale, label units, and remove visual elements that do not convey data. Bar lengths usually warrant a zero baseline. For line charts, a focused range can be appropriate when clearly labeled.


<a id="chart-selection-guide"></a>
##### 6.8.1.1 · Chart Selection Guide

![Change over time. Line or small multiples · Time gaps and consistent units Category comparison. Sorted bars or dots · Baseline and denominator Distribution. Histogram or ECDF · Bins, range, and sample size Numeric relationship. Scatter or hexbin · Overlap, subgroup, and scale](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/034-chart-selection-guide.png)

| Question | Start with | Check |
| --- | --- | --- |
| Change over time | Line or small multiples | Time gaps and consistent units |
| Category comparison | Sorted bars or dots | Baseline and denominator |
| Distribution | Histogram or ECDF | Bins, range, and sample size |
| Numeric relationship | Scatter or hexbin | Overlap, subgroup, and scale |


<a id="color-theory"></a>
##### 6.8.1.2 · Color Theory

![Use sequential colors for ordered magnitude, diverging colors around a meaningful midpoint, and distinct hues for categories. Provide labels or patterns for color-dependent distinctions and check contrast. A rainbow palette tends to introduce artificial boundaries.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/035-color-theory.png)

Use sequential colors for ordered magnitude, diverging colors around a meaningful midpoint, and distinct hues for categories. Provide labels or patterns for color-dependent distinctions and check contrast. A rainbow palette tends to introduce artificial boundaries.


<a id="storytelling-with-data"></a>
##### 6.8.1.3 · Storytelling with Data

![State the question in the title, show the evidence that changes the decision, and annotate exceptions. A headline such as “mobile checkout drives the decline” should be supported by a defensible decomposition and evidence for the displayed interval.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/036-storytelling-with-data.png)

State the question in the title, show the evidence that changes the decision, and annotate exceptions. A headline such as “mobile checkout drives the decline” should be supported by a defensible decomposition and evidence for the displayed interval.


<a id="common-mistakes"></a>
##### 6.8.1.4 · Common Mistakes

![Watch for truncated bars, dual axes with arbitrary scale, missing denominators, changing bins, and colors that imply order unintentionally. Test the chart by asking another person what changed, by how much, and which data were omitted.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/037-common-mistakes.png)

Watch for truncated bars, dual axes with arbitrary scale, missing denominators, changing bins, and colors that imply order unintentionally. Test the chart by asking another person what changed, by how much, and which data were omitted.


<a id="matplotlib"></a>
#### 6.8.2 · Matplotlib

Matplotlib provides explicit figure and axes control for reproducible static graphics. Use it when layout, export, or specialized artists matter. Keep styling in reusable functions and save a figure at the target dimensions.


<a id="basic-plots"></a>
##### 6.8.2.1 · Basic Plots

![Use line plots for ordered series, bar plots for discrete categories, and scatter plots for paired observations. Keep any connecting line meaningful. Joining points from unordered categories invents a visual trend.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/039-basic-plots.png)

Use line plots for ordered series, bar plots for discrete categories, and scatter plots for paired observations. Keep any connecting line meaningful. Joining points from unordered categories invents a visual trend.


<a id="customization"></a>
##### 6.8.2.2 · Customization

![Set axis labels, limits, date formats, and legend after checking the data. Use meaningful ticks and export a small version to inspect readability. Prefer sensible defaults and modify only elements that affect interpretation.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/040-customization.png)

Set axis labels, limits, date formats, and legend after checking the data. Use meaningful ticks and export a small version to inspect readability. Prefer sensible defaults and modify only elements that affect interpretation.


<a id="subplots"></a>
##### 6.8.2.3 · Subplots

![Use separate axes for related group plots. Shared limits make absolute comparisons fair, and independent limits highlight shape when clearly indicated. Limit the number of panels or group them so the comparison remains readable.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/041-subplots.png)

Use separate axes for related group plots. Shared limits make absolute comparisons fair, and independent limits highlight shape when clearly indicated. Limit the number of panels or group them so the comparison remains readable.


<a id="advanced-plots"></a>
##### 6.8.2.4 · Advanced Plots

![Error bars, bands, log scales, and twin axes can express detailed structure. State whether a band shows variability, uncertainty, or a prediction range. Avoid comparing many encodings at once unless the audience can decode them.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/042-advanced-plots.png)

Error bars, bands, log scales, and twin axes can express detailed structure. State whether a band shows variability, uncertainty, or a prediction range. Avoid comparing many encodings at once unless the audience can decode them.


<a id="seaborn"></a>
#### 6.8.3 · Seaborn

Seaborn offers high-level statistical graphics for tidy tables. Inspect whether a plotting function aggregates observations automatically and how it constructs intervals. Switch to explicit plotting when the sampling design or weighting demands it.


<a id="statistical-plots"></a>
##### 6.8.3.1 · Statistical Plots

![Use a visualization to state which estimator summarized the points and which interval is shown. If repeated measures are correlated, calculate uncertainty with the correct unit instead of treating plotted rows as independent.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/044-statistical-plots.png)

Use a visualization to state which estimator summarized the points and which interval is shown. If repeated measures are correlated, calculate uncertainty with the correct unit instead of treating plotted rows as independent.


<a id="distribution-plots-2"></a>
##### 6.8.3.2 · Distribution Plots

![Group histograms or ECDFs can compare spread and tails, but overlapping densities can obscure differences. Use common bins or aligned facets and decide whether to compare relative or absolute counts.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/045-distribution-plots-2.png)

Group histograms or ECDFs can compare spread and tails, but overlapping densities can obscure differences. Use common bins or aligned facets and decide whether to compare relative or absolute counts.


<a id="categorical-plots"></a>
##### 6.8.3.3 · Categorical Plots

![Box, violin, and strip plots compare numeric values across categories. A strip plot reveals small sample sizes, while a violin uses smoothed density. Sort categories by an explicit rule rather than the accidental order of ingestion.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/046-categorical-plots.png)

Box, violin, and strip plots compare numeric values across categories. A strip plot reveals small sample sizes, while a violin uses smoothed density. Sort categories by an explicit rule rather than the accidental order of ingestion.


<a id="regression-plots"></a>
##### 6.8.3.4 · Regression Plots

![A trend line summarizes the fitted relationship over the observed predictor range. Plot residuals and use separate views for obvious groups. A confidence band for the mean is narrower than a prediction band for a new observation.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/047-regression-plots.png)

A trend line summarizes the fitted relationship over the observed predictor range. Plot residuals and use separate views for obvious groups. A confidence band for the mean is narrower than a prediction band for a new observation.


<a id="matrix-plots"></a>
##### 6.8.3.5 · Matrix Plots

![Heatmaps encode a matrix such as a correlation table or confusion matrix. Set color limits explicitly and annotate cells when practical. For confusion matrices, label whether cells are counts or rates and which dimension was normalized.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/048-matrix-plots.png)

Heatmaps encode a matrix such as a correlation table or confusion matrix. Set color limits explicitly and annotate cells when practical. For confusion matrices, label whether cells are counts or rates and which dimension was normalized.


<a id="plotly"></a>
#### 6.8.4 · Plotly

Plotly makes browser-based exploration practical when hovering, filtering, or zooming helps a question. Keep the number of points manageable and provide a static summary for sharing. Essential explanations should not exist only inside tooltips.


<a id="interactive-plots"></a>
##### 6.8.4.1 · Interactive Plots

![Add interaction when it lets readers test a hypothesis, such as filtering a trend by region. Keep default ranges and filters visible. Align linked views by keys rather than by row position.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/050-interactive-plots.png)

Add interaction when it lets readers test a hypothesis, such as filtering a trend by region. Keep default ranges and filters visible. Align linked views by keys rather than by row position.


<a id="dashboards"></a>
##### 6.8.4.2 · Dashboards

![Build around a recurring decision, with few headline metrics and linked diagnostic views. Expose filters, freshness, and ownership. A dashboard with no response plan for a detected problem merely displays it.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/051-dashboards.png)

Build around a recurring decision, with few headline metrics and linked diagnostic views. Expose filters, freshness, and ownership. A dashboard with no response plan for a detected problem merely displays it.


<a id="3d-plots"></a>
##### 6.8.4.3 · 3D Plots

![Use 3D when depth or geometric structure is intrinsic and the reader can rotate the view. Occlusion and perspective make quantitative comparisons harder. A pair of 2D projections often reveals the pattern more clearly.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/052-3d-plots.png)

Use 3D when depth or geometric structure is intrinsic and the reader can rotate the view. Occlusion and perspective make quantitative comparisons harder. A pair of 2D projections often reveals the pattern more clearly.


<a id="advanced-visualization"></a>
#### 6.8.5 · Advanced Visualization

Maps, networks, nested structures, and animation require extra checks beyond axes. Pick them only when their encodings match the problem, and offer a simpler view for key quantitative comparisons.


<a id="geographical-maps"></a>
##### 6.8.5.1 · Geographical Maps

![Use maps when relative location matters. For area shading often calculate rates with a comparable denominator rather than coloring raw counts, which overemphasize populous areas. Protect precise locations when individual records should not be identifiable.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/054-geographical-maps.png)

Use maps when relative location matters. For area shading often calculate rates with a comparable denominator rather than coloring raw counts, which overemphasize populous areas. Protect precise locations when individual records should not be identifiable.


<a id="network-graphs"></a>
##### 6.8.5.2 · Network Graphs

![Nodes and edges represent entities and relationships. Layout may reveal clusters but can also make large diagrams unreadable or imply distances with no real meaning. Filter to a relevant subgraph or show aggregate connectivity.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/055-network-graphs.png)

Nodes and edges represent entities and relationships. Layout may reveal clusters but can also make large diagrams unreadable or imply distances with no real meaning. Filter to a relevant subgraph or show aggregate connectivity.


<a id="hierarchical-plots"></a>
##### 6.8.5.3 · Hierarchical Plots

![Use a treemap for approximate shares within grouped categories or a dendrogram for nested merges. A bar chart is better for close comparisons. State which quantity controls area or branch height.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/056-hierarchical-plots.png)

Use a treemap for approximate shares within grouped categories or a dendrogram for nested merges. A bar chart is better for close comparisons. State which quantity controls area or branch height.


<a id="animation"></a>
##### 6.8.5.4 · Animation

![Animation can reveal movement or progression, with stable axes and a meaningful frame order. Provide pause control or a static summary. Changing colors, scale, or position conventions across frames can make changes impossible to compare.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/057-animation.png)

Animation can reveal movement or progression, with stable axes and a meaningful frame order. Provide pause control or a static summary. Changing colors, scale, or position conventions across frames can make changes impossible to compare.


<a id="data-preparation-and-feature-engineering"></a>
## 07 · Data Preparation and Feature Engineering

Prepare data by creating a deterministic path from raw records to model inputs. Split before learning transformations and make every feature available at prediction time. Version the fitted preprocessing together with the model.


<a id="data-preprocessing"></a>
### 7.1 · Data Preprocessing

Map inconsistent or incomplete raw fields into a predictable schema. Learn column statistics and vocabularies from training only. Use a column-aware pipeline for mixed types. [scikit-learn preprocessing reference](https://scikit-learn.org/stable/modules/preprocessing.html)


<a id="data-cleaning"></a>
#### 7.1.1 · Data Cleaning

![Fix units, precedence, and validity rules before fitting models. Check counts and metrics at each step so dropping duplicates or coercing types cannot silently alter the target population. Retain raw values separately when auditability matters.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/060-data-cleaning.png)

Fix units, precedence, and validity rules before fitting models. Check counts and metrics at each step so dropping duplicates or coercing types cannot silently alter the target population. Retain raw values separately when auditability matters.


<a id="missing-value-handling"></a>
#### 7.1.2 · Missing Value Handling

First ask whether values are invalid, inapplicable, or unknown. Consider a missingness indicator alongside a fitted imputer when absence may carry information and will be observable at deployment. Verify that training and serving apply the same policy.


<a id="deletion-methods"></a>
##### 7.1.2.1 · Deletion Methods

![Complete-case analysis is simple when missingness is rare and ignorable for the target. Dropping rows shrinks the sample and can skew it. Drop a column only after checking coverage, predictive value, and subgroup impact.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/062-deletion-methods.png)

Complete-case analysis is simple when missingness is rare and ignorable for the target. Dropping rows shrinks the sample and can skew it. Drop a column only after checking coverage, predictive value, and subgroup impact.


<a id="imputation-methods"></a>
##### 7.1.2.2 · Imputation Methods

Choose a method by missingness mechanism, dataset size, and downstream purpose. Compare a simple baseline with richer methods on realistic missingness patterns. Single imputation can understate uncertainty for inference even when predictive performance looks adequate.


<a id="mean-median-mode"></a>
###### 7.1.2.2.1 · Mean Median Mode

![Mean filling suits a roughly symmetric variable, median is more robust to large values, and mode works for nominal labels. Constant fills reduce apparent spread and can create artificial clusters. Fit the fill value on each training fold.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/064-mean-median-mode.png)

Mean filling suits a roughly symmetric variable, median is more robust to large values, and mode works for nominal labels. Constant fills reduce apparent spread and can create artificial clusters. Fit the fill value on each training fold.


<a id="forward-backward-fill"></a>
###### 7.1.2.2.2 · Forward Backward Fill

![Forward fill propagates a known past observation and can suit a slowly changing reading. Backward fill uses future information and is unsafe when features must exist at prediction time. Group by entity, sort timestamps, and limit distance across long gaps.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/065-forward-backward-fill.png)

Forward fill propagates a known past observation and can suit a slowly changing reading. Backward fill uses future information and is unsafe when features must exist at prediction time. Group by entity, sort timestamps, and limit distance across long gaps.


<a id="knn-imputation"></a>
###### 7.1.2.2.3 · KNN Imputation

![Average relevant observed values from nearby records. Scale features, check neighbour coverage, and avoid relying on distance in sparse high-dimensional spaces. The method can be expensive on large training sets.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/066-knn-imputation.png)

Average relevant observed values from nearby records. Scale features, check neighbour coverage, and avoid relying on distance in sparse high-dimensional spaces. The method can be expensive on large training sets.


<a id="iterative-imputation"></a>
###### 7.1.2.2.4 · Iterative Imputation

![Cycle through incomplete columns, predicting each from the current values of the others. This uses multivariate patterns but can be costly or unstable with many weak predictors. For inference, multiple imputation and proper pooling address uncertainty that a single completed table hides.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/067-iterative-imputation.png)

Cycle through incomplete columns, predicting each from the current values of the others. This uses multivariate patterns but can be costly or unstable with many weak predictors. For inference, multiple imputation and proper pooling address uncertainty that a single completed table hides.


<a id="model-based-imputation"></a>
##### 7.1.2.3 · Model Based Imputation

![Train a predictor of a missing field using rows where it was measured. It can recover structured patterns when observed predictors are informative. Validate on simulated or naturally held-out gaps and avoid using information unavailable when the imputed feature is needed.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/068-model-based-imputation.png)

Train a predictor of a missing field using rows where it was measured. It can recover structured patterns when observed predictors are informative. Validate on simulated or naturally held-out gaps and avoid using information unavailable when the imputed feature is needed.


<a id="encoding-categorical-variables"></a>
#### 7.1.3 · Encoding Categorical Variables

Select by cardinality, ordinality, and model family. Declare a strategy for missing and previously unseen categories. Fit the vocabulary on training and persist the resulting column order for serving.


<a id="label-encoding"></a>
##### 7.1.3.1 · Label Encoding

![Mapping class names to integer IDs is convenient for target labels. For unordered input features, a numeric code may imply fake distances and order. Use one-hot, hashing, or a model that knows the field is categorical.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/070-label-encoding.png)

Mapping class names to integer IDs is convenient for target labels. For unordered input features, a numeric code may imply fake distances and order. Use one-hot, hashing, or a model that knows the field is categorical.


<a id="one-hot-encoding"></a>
##### 7.1.3.2 · One Hot Encoding

![Create binary columns for categories. It suits small, unordered vocabularies and many linear models. Large vocabularies increase dimensions, so handle rare values and unseen categories in a controlled way.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/071-one-hot-encoding.png)

Create binary columns for categories. It suits small, unordered vocabularies and many linear models. Large vocabularies increase dimensions, so handle rare values and unseen categories in a controlled way.


<a id="ordinal-encoding"></a>
##### 7.1.3.3 · Ordinal Encoding

![Assign integers in a meaningful order such as low, medium, high. An encoded difference of one doesn't automatically mean equal real-world distance. Use one-hot or an appropriate model if that implicit spacing would distort predictions.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/072-ordinal-encoding.png)

Assign integers in a meaningful order such as low, medium, high. An encoded difference of one doesn't automatically mean equal real-world distance. Use one-hot or an appropriate model if that implicit spacing would distort predictions.


<a id="target-encoding"></a>
##### 7.1.3.4 · Target Encoding

![Replace categories with a smoothed outcome statistic. It can help when categories are numerous, but the training transformation must use out-of-fold statistics to avoid exposing each row's own target. Time-based use may require past-only estimates.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/073-target-encoding.png)

Replace categories with a smoothed outcome statistic. It can help when categories are numerous, but the training transformation must use out-of-fold statistics to avoid exposing each row's own target. Time-based use may require past-only estimates.

Suppose category A appears once and that row has target 1. Computing the category mean on all data and feeding 1 back to that training row leaks its target. For an out-of-fold encoding, compute per-category values on the other folds with smoothing toward the training global mean. At validation or serving, use mappings built from the designated training set and a defined fallback for unseen categories.

**Worked process — Target encoding needs an exclusion rule for the row’s own label**

![Target encoding needs an exclusion rule for the row’s own label. Category A has earlier targets (1,0); global prior=.4; prior weight=2. Prefix count=2 and sum=1. Smoothed statistic=(1+2×.4)/(2+2)=.45. A new A row can receive .45 from this training mapping. If the current row’s own target 1 were included, the value would become (2+.8)/5=.56.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/122-target-encoding-worked-calculation.png)

Category A has earlier targets [1,0]; global prior=.4; prior weight=2.

For each training row, create the mapping from an allowed fold or historical prefix. Shrink sparse category sums toward the training global mean.

Prefix count=2 and sum=1. Smoothed statistic=(1+2×.4)/(2+2)=.45.

A new A row can receive .45 from this training mapping. If the current row’s own target 1 were included, the value would become (2+.8)/5=.56.

**When this helps.** Use out-of-fold encoding for ordinary training and time-valid encoding for temporal prediction.

**Check before applying.** Category encodings leak when their fitted targets include held-out rows. Unseen categories need a defined training-prior fallback.


<a id="frequency-encoding"></a>
##### 7.1.3.5 · Frequency Encoding

![Map categories to their training frequency. This represents rarity without using labels, but different categories with the same frequency become indistinguishable. Production drift can change how informative the stored frequencies are.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/074-frequency-encoding.png)

Map categories to their training frequency. This represents rarity without using labels, but different categories with the same frequency become indistinguishable. Production drift can change how informative the stored frequencies are.


<a id="hash-encoding"></a>
##### 7.1.3.6 · Hash Encoding

![Hash tokens into a fixed number of buckets. This bounds memory and supports unseen categories without a learned vocabulary. Collisions blend categories, so tune the bucket count and prefer a stable hash across processes.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/075-hash-encoding.png)

Hash tokens into a fixed number of buckets. This bounds memory and supports unseen categories without a learned vocabulary. Collisions blend categories, so tune the bucket count and prefer a stable hash across processes.


<a id="feature-scaling"></a>
#### 7.1.4 · Feature Scaling

Scale when distance, regularization, or gradient conditioning changes with units. A split-based tree generally does not need a monotone feature scaling. Fit each transformation on training and test handling of zero-range features.


<a id="standardization-z-score"></a>
##### 7.1.4.1 · Standardization Z Score

![Subtract the training mean and divide by training standard deviation. This makes standard deviations comparable and helps regularized linear and distance-based methods. Extreme values distort both estimates. Centering sparse arrays can also destroy sparsity.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/077-standardization-z-score.png)

Subtract the training mean and divide by training standard deviation. This makes standard deviations comparable and helps regularized linear and distance-based methods. Extreme values distort both estimates. Centering sparse arrays can also destroy sparsity.

**Worked process — A feature transform must reuse its training statistics**

![A feature transform must reuse its training statistics. Training x=(10,20,30); query x=40; population-SD convention. Mean=20; variance=(100+0+100)/3=66.6667; SD≈8.16497. Query z=(40−20)/8.16497≈2.44949. The query is 2.45 training standard deviations above the mean. Recomputing the mean after seeing it would change the transformation.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/121-standardization-z-score-worked-calculation.png)

Training x=[10,20,30]; query x=40; population-SD convention.

Fit the transformation only on training rows, store its mean and scale, and apply those exact numbers to validation and new rows.

Mean=20; variance=(100+0+100)/3=66.6667; SD≈8.16497. Query z=(40−20)/8.16497≈2.44949.

The query is 2.45 training standard deviations above the mean. Recomputing the mean after seeing it would change the transformation.

**When this helps.** Use scaling when distance, gradient geometry, or penalty strength depends on feature units.

**Check before applying.** State sample versus population variance convention and a zero-scale policy. Fit preprocessing separately inside each training fold.


<a id="min-max-normalization"></a>
##### 7.1.4.2 · Min Max Normalization

![Fitting on minimum 20 and maximum 60 maps training values between 0 and 1. A later reading of 80 maps to 1.5.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/078-min-max-normalization.png)

Map the fitted range to a chosen interval, often [0, 1]. It suits bounded transformations, but future values can lie outside that interval and one extreme training value can compress everything else. Clip only when it matches the intended policy.

With a training minimum of 20 and maximum of 60, use (x − 20)/40. A later reading of 80 maps to 1.5. Fitting again on the later readings would change the scale and leak evaluation data. Clipping is a separate modeling choice that would hide how far the new input extends beyond the known range.


<a id="robust-scaling"></a>
##### 7.1.4.3 · Robust Scaling

![Center by median and scale by an interquantile range, typically the IQR. Useful for heavy-tailed numeric columns, it reduces the influence of outliers on the scale but does not remove or cap extreme observations. Check for zero spread.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/079-robust-scaling.png)

Center by median and scale by an interquantile range, typically the IQR. Useful for heavy-tailed numeric columns, it reduces the influence of outliers on the scale but does not remove or cap extreme observations. Check for zero spread.


<a id="max-abs-scaling"></a>
##### 7.1.4.4 · Max Abs Scaling

![Divide by the largest absolute training magnitude per column without centering. Zeros stay zero, which makes it useful for sparse inputs. An extreme point can still define nearly the entire scale.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/080-max-abs-scaling.png)

Divide by the largest absolute training magnitude per column without centering. Zeros stay zero, which makes it useful for sparse inputs. An extreme point can still define nearly the entire scale.


<a id="unit-vector-scaling"></a>
##### 7.1.4.5 · Unit Vector Scaling

![Normalize each row to length one when direction matters more than scale, such as cosine comparisons of text vectors. This removes magnitude information. Handle zero vectors and test whether document length or count itself predicts the outcome.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/081-unit-vector-scaling.png)

Normalize each row to length one when direction matters more than scale, such as cosine comparisons of text vectors. This removes magnitude information. Handle zero vectors and test whether document length or count itself predicts the outcome.


<a id="handling-imbalanced-data"></a>
#### 7.1.5 · Handling Imbalanced Data

First measure class prevalence, label quality, per-class recall, thresholds, and operating costs. When rare events matter, compare a baseline using precision–recall or a decision metric instead of accuracy alone. Preserve the deployment-like class balance in validation and test. [imbalanced-learn pitfalls](https://imbalanced-learn.org/stable/common_pitfalls.html)


<a id="resampling-methods"></a>
##### 7.1.5.1 · Resampling Methods

Resample training folds only. Oversampling emphasizes scarce classes, undersampling reduces a large majority, and synthetic techniques modify feature-space geometry. Compare against class weights and threshold tuning before adopting an elaborate resampling scheme.


<a id="random-oversampling"></a>
###### 7.1.5.1.1 · Random Oversampling

![Repeat minority rows to increase their effect during fitting. It is easy to audit and cheap on small datasets. It can overfit exact duplicates, especially for flexible models. By splitting before resampling you keep duplicates from leaking into holdouts.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/084-random-oversampling.png)

Repeat minority rows to increase their effect during fitting. It is easy to audit and cheap on small datasets. It can overfit exact duplicates, especially for flexible models. By splitting before resampling you keep duplicates from leaking into holdouts.


<a id="random-undersampling"></a>
###### 7.1.5.1.2 · Random Undersampling

![Remove a sample of majority rows to reduce compute or imbalance. It can discard rare negative patterns and destabilize calibration. Repeat across seeds or try a weighting scheme when majority diversity matters.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/085-random-undersampling.png)

Remove a sample of majority rows to reduce compute or imbalance. It can discard rare negative patterns and destabilize calibration. Repeat across seeds or try a weighting scheme when majority diversity matters.


<a id="smote"></a>
###### 7.1.5.1.3 · SMOTE

![Generate a synthetic minority vector between nearby minority examples. Use only when interpolation is meaningful in the feature space and validate within training folds. Ordinary interpolation of integer-coded or one-hot categories can produce implausible records.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/086-smote.png)

Generate a synthetic minority vector between nearby minority examples. Use only when interpolation is meaningful in the feature space and validate within training folds. Ordinary interpolation of integer-coded or one-hot categories can produce implausible records.

Consider the same patient appearing in two rows. Split by patient before any resampling, and generate synthetic points only inside a training fold. Otherwise near-copies may appear in evaluation. Interpolation across two categories or incompatible regimes can yield impossible rows. Compare with class weights and an operating-threshold change, then use untouched evaluation with real class prevalence.


<a id="adasyn"></a>
###### 7.1.5.1.4 · ADASYN

![ADASYN allocates more synthetic minority samples to minority neighbourhoods with more majority neighbours. This targets difficult regions but can amplify mislabeled cases or overlap. Inspect synthetic data and compare with uniform sampling or weights.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/087-adasyn.png)

ADASYN allocates more synthetic minority samples to minority neighbourhoods with more majority neighbours. This targets difficult regions but can amplify mislabeled cases or overlap. Inspect synthetic data and compare with uniform sampling or weights.


<a id="tomek-links"></a>
###### 7.1.5.1.5 · Tomek Links

![A Tomek link is an opposite-class pair of mutual nearest neighbours. Removing one or both linked examples under a declared policy can clean ambiguous boundaries. It can also remove exactly the difficult cases the deployed model needs to distinguish.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/088-tomek-links.png)

A Tomek link is an opposite-class pair of mutual nearest neighbours. Removing one or both linked examples under a declared policy can clean ambiguous boundaries. It can also remove exactly the difficult cases the deployed model needs to distinguish.


<a id="class-weights"></a>
##### 7.1.5.2 · Class Weights

![Increase the loss contribution of costly or underrepresented classes. Weights keep unique records and often offer a good baseline. Tune them by the operational metric and assess probability calibration on unweighted, deployment-like data when probabilities matter.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/089-class-weights.png)

Increase the loss contribution of costly or underrepresented classes. Weights keep unique records and often offer a good baseline. Tune them by the operational metric and assess probability calibration on unweighted, deployment-like data when probabilities matter.


<a id="ensemble-methods"></a>
##### 7.1.5.3 · Ensemble Methods

![Balanced ensembles can train multiple models with different majority samples, restoring some coverage lost by undersampling a single model. Evaluate prediction cost, probability calibration, and rare subgroup performance. Prefer a simpler weighted fit when it meets the goal.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/090-ensemble-methods.png)

Balanced ensembles can train multiple models with different majority samples, restoring some coverage lost by undersampling a single model. Evaluate prediction cost, probability calibration, and rare subgroup performance. Prefer a simpler weighted fit when it meets the goal.


<a id="feature-engineering"></a>
### 7.2 · Feature Engineering

Engineer a feature when it captures useful information in a form the algorithm can exploit. Compare against an unchanged pipeline through validation and document prediction-time availability. Complexity without stable gain increases future maintenance.


<a id="feature-creation"></a>
#### 7.2.1 · Feature Creation

Derive observations from existing inputs, such as a utilization ratio or count over a known recent window. Include units and cutoff time in the definition. Verify division by zero and missing inputs before using the derived feature.


<a id="mathematical-transformations"></a>
##### 7.2.1.1 · Mathematical Transformations

![Transforms such as square roots, absolute values, ratios, and logarithms can expose structure or stabilize spread. Verify domain and units. A log of a negative number, or a ratio with a zero denominator, needs a deliberate decision.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/093-mathematical-transformations.png)

Transforms such as square roots, absolute values, ratios, and logarithms can expose structure or stabilize spread. Verify domain and units. A log of a negative number, or a ratio with a zero denominator, needs a deliberate decision.


<a id="polynomial-features"></a>
##### 7.2.1.2 · Polynomial Features

![Powers and products let a linear model express curved relationships. Feature count grows rapidly with both degree and input dimension. Limit degree, scale the inputs appropriately, and compare regularized validation results against a simpler baseline.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/094-polynomial-features.png)

Powers and products let a linear model express curved relationships. Feature count grows rapidly with both degree and input dimension. Limit degree, scale the inputs appropriately, and compare regularized validation results against a simpler baseline.


<a id="interaction-features"></a>
##### 7.2.1.3 · Interaction Features

![An interaction lets the effect of one input depend on another, such as the effect of floor area varying by neighbourhood. Include related main effects when interpretability calls for it. Sparse combinations can be unstable, so evaluate across plausible serving strata.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/095-interaction-features.png)

An interaction lets the effect of one input depend on another, such as the effect of floor area varying by neighbourhood. Include related main effects when interpretability calls for it. Sparse combinations can be unstable, so evaluate across plausible serving strata.


<a id="domain-specific-features"></a>
##### 7.2.1.4 · Domain Specific Features

![Use domain knowledge to turn raw inputs into decision-relevant quantities, such as days since listing activation. Encode the rule in a tested function and check whether the concept is stable across markets. Avoid baking decisions made after the prediction into the feature.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/096-domain-specific-features.png)

Use domain knowledge to turn raw inputs into decision-relevant quantities, such as days since listing activation. Encode the rule in a tested function and check whether the concept is stable across markets. Avoid baking decisions made after the prediction into the feature.


<a id="aggregation-features"></a>
##### 7.2.1.5 · Aggregation Features

![Counts, averages, and trends over histories can capture entity behaviour. Set the time horizon and compute each value from information available before the prediction cutoff. Avoid joining a future total back to a past event.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/097-aggregation-features.png)

Counts, averages, and trends over histories can capture entity behaviour. Set the time horizon and compute each value from information available before the prediction cutoff. Avoid joining a future total back to a past event.


<a id="feature-transformation"></a>
#### 7.2.2 · Feature Transformation

Transform values to improve geometry, distributions, or modelling assumptions while preserving useful order when appropriate. Evaluate both predictive effect and ease of interpretation. Fit parameterized transforms in each training fold.


<a id="log-transform"></a>
##### 7.2.2.1 · Log Transform

![A log can compress a positive heavy right tail and make multiplicative relationships additive. Use a stated transform such as log1p for nonnegative values when appropriate. A model trained on transformed targets may need bias-aware back-transformation for mean predictions on the original scale.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/099-log-transform.png)

A log can compress a positive heavy right tail and make multiplicative relationships additive. Use a stated transform such as log1p for nonnegative values when appropriate. A model trained on transformed targets may need bias-aware back-transformation for mean predictions on the original scale.


<a id="square-root-transform"></a>
##### 7.2.2.2 · Square Root Transform

![The square root softens skew for nonnegative counts and can approximately stabilize variance for moderately large Poisson means. It is undefined for negative numbers in real arithmetic. It changes coefficient interpretation.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/100-square-root-transform.png)

The square root softens skew for nonnegative counts and can approximately stabilize variance for moderately large Poisson means. It is undefined for negative numbers in real arithmetic. It changes coefficient interpretation.


<a id="box-cox-transform"></a>
##### 7.2.2.3 · Box Cox Transform

![Box–Cox estimates a power transformation for strictly positive data. It can make a feature more symmetric, but the fit should be learned on training only. Use a method supporting zero or negative values when a meaningful positive shift is unavailable.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/101-box-cox-transform.png)

Box–Cox estimates a power transformation for strictly positive data. It can make a feature more symmetric, but the fit should be learned on training only. Use a method supporting zero or negative values when a meaningful positive shift is unavailable.


<a id="yeo-johnson-transform"></a>
##### 7.2.2.4 · Yeo Johnson Transform

![Yeo–Johnson is a related power transformation that accepts positive, zero, and negative values. Estimate its parameter on training data and check whether the transformation improves the actual model. It does not guarantee normal outputs.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/102-yeo-johnson-transform.png)

Yeo–Johnson is a related power transformation that accepts positive, zero, and negative values. Estimate its parameter on training data and check whether the transformation improves the actual model. It does not guarantee normal outputs.


<a id="binning-discretization"></a>
##### 7.2.2.5 · Binning Discretization

![Group numeric values by fixed thresholds, quantiles, or learned cut points. Binning can aid interpretation or reduce noise but discards within-bin variation and can make predictions jump at arbitrary boundaries. Preserve the cut points for serving.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/103-binning-discretization.png)

Group numeric values by fixed thresholds, quantiles, or learned cut points. Binning can aid interpretation or reduce noise but discards within-bin variation and can make predictions jump at arbitrary boundaries. Preserve the cut points for serving.


<a id="text-features"></a>
#### 7.2.3 · Text Features

![Choose lexical counts when word occurrences matter, TF-IDF when corpus-wide frequency should temper common terms, and n-grams when short phrases carry signal. Fit text vocabulary and weighting on training to keep held-out documents out of its statistics.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/104-text-features.png)

Choose lexical counts when word occurrences matter, TF-IDF when corpus-wide frequency should temper common terms, and n-grams when short phrases carry signal. Fit text vocabulary and weighting on training to keep held-out documents out of its statistics.

- [Bag of Words](../../05-NLP/NLP.md#nlp-bow)
- [TF IDF](../../05-NLP/NLP.md#nlp-tfidf)
- [N grams](../../05-NLP/NLP.md#nlp-ngrams)


<a id="automated-feature-engineering"></a>
#### 7.2.4 · Automated Feature Engineering

![Generate transformations or aggregates from declared entities and relationships. Restrict the search to computable, allowed features as of each cutoff. Compare the candidate generation procedure through validation and check serving cost and lineage before adopting any gain.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/105-automated-feature-engineering.png)

Generate transformations or aggregates from declared entities and relationships. Restrict the search to computable, allowed features as of each cutoff. Compare the candidate generation procedure through validation and check serving cost and lineage before adopting any gain.


<a id="feature-selection"></a>
### 7.3 · Feature Selection

Select features to reduce overfitting, serving cost, or model complexity. Never use held-out performance to pick columns during training. In correlated data several equivalent subsets may exist, so check stability and compare predictive gain against the full model.


<a id="filter-methods"></a>
#### 7.3.1 · Filter Methods

Rank or reject features using a data statistic before fitting the final predictor. Filters are fast for wide datasets. Univariate rankings can miss interactions, so test the selected set against a model-aware method if interactions are plausible.


<a id="correlation-based"></a>
##### 7.3.1.1 · Correlation Based

![Use correlation to screen linear associations or redundant features. Spearman may help with monotone nonlinear patterns. High correlation does not establish causality, and low marginal correlation can hide conditional utility.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/108-correlation-based.png)

Use correlation to screen linear associations or redundant features. Spearman may help with monotone nonlinear patterns. High correlation does not establish causality, and low marginal correlation can hide conditional utility.


<a id="chi-square-test"></a>
##### 7.3.1.2 · Chi Square Test

![Compare observed and expected class-by-feature counts to screen categorical or nonnegative count features under suitable assumptions. Avoid treating arbitrary scaled continuous values as counts. Check sparse cells and selection bias from many tests.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/109-chi-square-test.png)

Compare observed and expected class-by-feature counts to screen categorical or nonnegative count features under suitable assumptions. Avoid treating arbitrary scaled continuous values as counts. Check sparse cells and selection bias from many tests.


<a id="information-gain"></a>
##### 7.3.1.3 · Information Gain

![Information gain measures the decrease in uncertainty after knowing or splitting a feature. It captures categorical predictive value beyond linear correlation, but high-cardinality categories can look informative when each training group is tiny. Compare on independent data.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/110-information-gain.png)

Information gain measures the decrease in uncertainty after knowing or splitting a feature. It captures categorical predictive value beyond linear correlation, but high-cardinality categories can look informative when each training group is tiny. Compare on independent data.


<a id="anova-f-test"></a>
##### 7.3.1.4 · ANOVA F Test

![A univariate ANOVA F screen compares between-class mean differences to within-class spread. It is fast for numeric features and categorical outcomes, but it can miss differences in distribution shape and interactions. Check the sampling assumptions if interpreting p-values.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/111-anova-f-test.png)

A univariate ANOVA F screen compares between-class mean differences to within-class spread. It is fast for numeric features and categorical outcomes, but it can miss differences in distribution shape and interactions. Check the sampling assumptions if interpreting p-values.


<a id="mutual-information"></a>
##### 7.3.1.5 · Mutual Information

![Mutual information quantifies general dependence and is zero under independence in the population. Estimating it from finite continuous samples requires choices about neighbourhoods or discretization. Treat small rank differences cautiously and validate the reduced feature set.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/112-mutual-information.png)

Mutual information quantifies general dependence and is zero under independence in the population. Estimating it from finite continuous samples requires choices about neighbourhoods or discretization. Treat small rank differences cautiously and validate the reduced feature set.


<a id="wrapper-methods"></a>
#### 7.3.2 · Wrapper Methods

Evaluate candidate feature subsets by fitting the intended estimator and scoring its validation predictions. This accounts for interactions better than many filters but can be costly. Repeat the feature search inside the training portion of any outer evaluation split.


<a id="forward-selection"></a>
##### 7.3.2.1 · Forward Selection

![Begin with an empty or required set and add the feature bringing the best estimated improvement at each step. It is useful for a small final model, but two features useful only together can be missed. Predefine stopping and compare against the baseline.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/114-forward-selection.png)

Begin with an empty or required set and add the feature bringing the best estimated improvement at each step. It is useful for a small final model, but two features useful only together can be missed. Predefine stopping and compare against the baseline.


<a id="backward-elimination"></a>
##### 7.3.2.2 · Backward Elimination

![Start with all features and repeatedly remove the least helpful according to the chosen criterion. It can preserve interacting features better than forward selection, but initial full fits can be unstable or expensive when columns outnumber rows.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/115-backward-elimination.png)

Start with all features and repeatedly remove the least helpful according to the chosen criterion. It can preserve interacting features better than forward selection, but initial full fits can be unstable or expensive when columns outnumber rows.


<a id="recursive-feature-elimination"></a>
##### 7.3.2.3 · Recursive Feature Elimination

![Fit the model, rank features by a model-derived score, remove the lowest-ranked ones, and repeat. The remaining set depends on the estimator and importance definition. Evaluate candidate counts using fold-safe validation.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/116-recursive-feature-elimination.png)

Fit the model, rank features by a model-derived score, remove the lowest-ranked ones, and repeat. The remaining set depends on the estimator and importance definition. Evaluate candidate counts using fold-safe validation.


<a id="embedded-methods"></a>
#### 7.3.3 · Embedded Methods

Embedded selection occurs as part of fitting, as with sparse linear models or a tree choosing a few splits. It avoids some refits but is specific to the model and its regularization. Check stability across folds.


<a id="lasso-l1"></a>
##### 7.3.3.1 · Lasso L1

![L1 regularization can shrink coefficients exactly to zero. Use it when a sparse linear predictor is desirable and scale features first. Correlated columns can trade places across runs, so examine grouped stability or compare elastic net.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/118-lasso-l1.png)

L1 regularization can shrink coefficients exactly to zero. Use it when a sparse linear predictor is desirable and scale features first. Correlated columns can trade places across runs, so examine grouped stability or compare elastic net.


<a id="tree-based-importance"></a>
##### 7.3.3.2 · Tree Based Importance

![Split-gain importance reflects how the fitted tree model used a feature, but can favor high-cardinality or continuous inputs. Use held-out permutation or ablations to check predictive utility. Correlated features can share or mask importance, and neither measure establishes causation.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/119-tree-based-importance.png)

Split-gain importance reflects how the fitted tree model used a feature, but can favor high-cardinality or continuous inputs. Use held-out permutation or ablations to check predictive utility. Correlated features can share or mask importance, and neither measure establishes causation.


<a id="practical-case"></a>
## 08 · Build features that could have existed at score time

![Situation. To predict whether a rental application will be accepted, use the submission timestamp as the cutoff. A rejection_reason field created after the decision is direct leakage. A supposedly harmless timestamp updated by a later workflow can be indirect leakage. Reason through it. Create a point-in-time join to the latest income verification available by submission. Fit missing-value handling and categorical encoding on training data alone. A verified zero and a missing verification record represent different business states. Verify. Compare a minimal baseline to the expanded pipeline using a forward split. Inspect missingness by source and date, and manually trace one raw record into the actual feature vector. Add a test that rejects a source timestamp after the prediction cutoff.](../../images/curriculum/02-Data-Science/Data-Understanding-and-Preparation/120-practical-case.png)

To predict whether a rental application will be accepted, use the submission timestamp as the cutoff. A rejection_reason field created after the decision is direct leakage. A supposedly harmless timestamp updated by a later workflow can be indirect leakage.

Create a point-in-time join to the latest income verification available by submission. Fit missing-value handling and categorical encoding on training data alone. A verified zero and a missing verification record represent different business states.

Compare a minimal baseline to the expanded pipeline using a forward split. Inspect missingness by source and date, and manually trace one raw record into the actual feature vector. Add a test that rejects a source timestamp after the prediction cutoff.


<a id="data-exploratory-data-analysis-eda"></a>
## 09 · EXPLORATORY DATA ANALYSIS (EDA)

**⭐ THE FIRST STEP IN EVERY DATA PROJECT!**
"Torture the data, and it will confess to anything." - Ronald Coase

EDA is about understanding your data BEFORE building models!

**Time to Complete:** 1-2 weeks  
**Difficulty:** ⭐⭐ Easy-Medium  
**Interview Weight:** ⭐⭐⭐⭐ VERY HIGH! Always asked!

---


<a id="data-first-look-at-data"></a>
## 10 · FIRST LOOK AT DATA

**💙 What is First Look?**
Quick inspection to understand data structure, size, and types.

```mermaid
graph TD
    A[Load Data] --> B[Shape & Size]
    B --> C[Column Names & Types]
    C --> D[Sample Rows]
    D --> E[Basic Statistics]
    
    style A fill:#bbdefb
    style E fill:#c8e6c9
```

**✅ Essential First Commands**
```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

## Load data
df = pd.read_csv('data.csv')

## 1. SHAPE - How much data?
print(f"Rows: {df.shape[0]:,}")
print(f"Columns: {df.shape[1]}")

## 2. INFO - Data types and memory
print("\n" + "="*50)
print("DATA TYPES & MEMORY")
print("="*50)
df.info()

## 3. COLUMNS - What features do we have?
print("\n" + "="*50)
print("COLUMN NAMES")
print("="*50)
print(df.columns.tolist())

## 4. HEAD - First few rows
print("\n" + "="*50)
print("FIRST 5 ROWS")
print("="*50)
print(df.head())

## 5. TAIL - Last few rows
print("\n" + "="*50)
print("LAST 5 ROWS")
print("="*50)
print(df.tail())

## 6. SAMPLE - Random rows
print("\n" + "="*50)
print("RANDOM SAMPLE")
print("="*50)
print(df.sample(5))

## 7. DESCRIBE - Statistical summary
print("\n" + "="*50)
print("STATISTICAL SUMMARY")
print("="*50)
print(df.describe())

## For categorical columns
print("\n" + "="*50)
print("CATEGORICAL SUMMARY")
print("="*50)
print(df.describe(include='object'))
```

**💡 Quick Data Understanding**
```python
## Create comprehensive overview function
def quick_overview(df):
    """Quick EDA overview"""
    print("="*60)
    print("DATASET OVERVIEW")
    print("="*60)
    
    # Basic info
    print(f"\n📊 Shape: {df.shape[0]:,} rows × {df.shape[1]} columns")
    print(f"💾 Memory: {df.memory_usage(deep=True).sum() / 1024**2:.2f} MB")
    
    # Data types
    print(f"\n📋 Data Types:")
    print(df.dtypes.value_counts())
    
    # Missing values
    missing = df.isnull().sum()
    if missing.sum() > 0:
        print(f"\n❌ Missing Values:")
        print(missing[missing > 0].sort_values(ascending=False))
    else:
        print("\n✅ No missing values!")
    
    # Duplicates
    dupes = df.duplicated().sum()
    print(f"\n🔄 Duplicate Rows: {dupes:,}")
    
    # Numeric columns
    numeric_cols = df.select_dtypes(include=[np.number]).columns
    print(f"\n🔢 Numeric Columns: {len(numeric_cols)}")
    print(f"   {list(numeric_cols)}")
    
    # Categorical columns
    cat_cols = df.select_dtypes(include=['object', 'category']).columns
    print(f"\n📝 Categorical Columns: {len(cat_cols)}")
    print(f"   {list(cat_cols)}")
    
    # Cardinality for categorical
    if len(cat_cols) > 0:
        print(f"\n🎯 Categorical Cardinality:")
        for col in cat_cols:
            n_unique = df[col].nunique()
            print(f"   {col}: {n_unique} unique values")
    
    print("\n" + "="*60)

## Use it
quick_overview(df)
```

---


<a id="data-data-quality-check"></a>
## 11 · DATA QUALITY CHECK

**⚠️ CRITICAL! BAD DATA = BAD MODELS!**

**💙 What to Check**
Missing values, duplicates, data types, inconsistencies, outliers


<a id="data-missing-values"></a>
### 11.1 · Missing Values

**✅ Comprehensive Missing Value Analysis**
```python
def missing_value_analysis(df):
    """Detailed missing value report"""
    
    # Calculate missing stats
    missing_count = df.isnull().sum()
    missing_percent = (missing_count / len(df)) * 100
    
    # Create summary
    missing_df = pd.DataFrame({
        'Column': df.columns,
        'Missing_Count': missing_count.values,
        'Missing_Percent': missing_percent.values,
        'Dtype': df.dtypes.values
    })
    
    # Filter columns with missing values
    missing_df = missing_df[missing_df['Missing_Count'] > 0]
    missing_df = missing_df.sort_values('Missing_Percent', ascending=False)
    
    if len(missing_df) == 0:
        print("✅ No missing values found!")
        return None
    
    print("❌ MISSING VALUES REPORT")
    print("="*60)
    print(missing_df.to_string(index=False))
    print("="*60)
    
    # Visualize
    plt.figure(figsize=(10, 6))
    plt.barh(missing_df['Column'], missing_df['Missing_Percent'])
    plt.xlabel('Missing Percentage (%)')
    plt.title('Missing Values by Column')
    plt.tight_layout()
    plt.show()
    
    return missing_df

## Use it
missing_report = missing_value_analysis(df)
```

**💡 Handling Missing Values - Decision Tree**
```python
## Decision tree for handling missing values

def handle_missing(df, column):
    """Strategy for handling missing values"""
    
    missing_pct = (df[column].isnull().sum() / len(df)) * 100
    
    print(f"\n🔍 Analyzing: {column}")
    print(f"Missing: {missing_pct:.2f}%")
    
    # Strategy based on percentage
    if missing_pct > 50:
        print("❌ DROP COLUMN - Too many missing (>50%)")
        return 'drop_column'
    
    elif missing_pct == 0:
        print("✅ No action needed")
        return 'none'
    
    else:
        if df[column].dtype in ['float64', 'int64']:
            # Numeric column
            print("🔢 Numeric column strategies:")
            print("  1. Mean imputation (normal distribution)")
            print("  2. Median imputation (skewed or outliers)")
            print("  3. Forward fill (time series)")
            print("  4. Interpolation (time series)")
            print("  5. Model-based imputation (KNN, etc)")
            return 'numeric_impute'
        else:
            # Categorical column
            print("📝 Categorical column strategies:")
            print("  1. Mode imputation (most frequent)")
            print("  2. 'Missing' as category")
            print("  3. Forward fill (time series)")
            return 'categorical_impute'

## Example: Imputation strategies
## Numeric - Mean
df['age_filled'] = df['age'].fillna(df['age'].mean())

## Numeric - Median (better for skewed data)
df['salary_filled'] = df['salary'].fillna(df['salary'].median())

## Categorical - Mode
df['city_filled'] = df['city'].fillna(df['city'].mode()[0])

## Categorical - New category
df['category_filled'] = df['category'].fillna('Unknown')

## Forward fill (time series)
df['value_filled'] = df['value'].fillna(method='ffill')

## Backward fill
df['value_filled'] = df['value'].fillna(method='bfill')
```


<a id="data-duplicates"></a>
### 11.2 · Duplicates

**✅ Finding and Handling Duplicates**
```python
## Check duplicates
print(f"Total rows: {len(df):,}")
print(f"Duplicate rows: {df.duplicated().sum():,}")

## Show duplicates
duplicates = df[df.duplicated(keep=False)]
print(f"\nDuplicate samples:")
print(duplicates.head(10))

## Check duplicates on specific columns
key_columns = ['user_id', 'date']
dupes_on_key = df.duplicated(subset=key_columns).sum()
print(f"\nDuplicates on {key_columns}: {dupes_on_key:,}")

## Remove duplicates
df_clean = df.drop_duplicates()
print(f"\nAfter removal: {len(df_clean):,} rows")

## Keep first occurrence
df_clean = df.drop_duplicates(keep='first')

## Keep last occurrence
df_clean = df.drop_duplicates(keep='last')

## Keep none (remove all duplicates)
df_clean = df.drop_duplicates(keep=False)
```

---


<a id="data-univariate-analysis"></a>
## 12 · UNIVARIATE ANALYSIS

**💙 What is Univariate Analysis?**
Analyzing one variable at a time to understand its distribution, central tendency, and spread.

```mermaid
graph LR
    A[Univariate] --> B[Numeric]
    A --> C[Categorical]
    
    B --> D[Histogram<br/>Boxplot<br/>KDE]
    C --> E[Bar Chart<br/>Frequency Table]
    
    style A fill:#bbdefb
    style B fill:#c8e6c9
    style C fill:#fff9c4
```


<a id="data-numeric-variables"></a>
### 12.1 · Numeric Variables

**✅ Analyzing Numeric Columns**
```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

def analyze_numeric(df, column):
    """Comprehensive numeric column analysis"""
    
    print("="*60)
    print(f"ANALYZING: {column}")
    print("="*60)
    
    # 1. Basic statistics
    print("\n📊 STATISTICS")
    print(f"Count: {df[column].count():,}")
    print(f"Mean: {df[column].mean():.2f}")
    print(f"Median: {df[column].median():.2f}")
    print(f"Std Dev: {df[column].std():.2f}")
    print(f"Min: {df[column].min():.2f}")
    print(f"25%: {df[column].quantile(0.25):.2f}")
    print(f"50%: {df[column].quantile(0.50):.2f}")
    print(f"75%: {df[column].quantile(0.75):.2f}")
    print(f"Max: {df[column].max():.2f}")
    
    # 2. Distribution shape
    print("\n📐 DISTRIBUTION")
    skewness = df[column].skew()
    kurtosis = df[column].kurtosis()
    print(f"Skewness: {skewness:.2f}")
    if abs(skewness) < 0.5:
        print("  → Fairly symmetric")
    elif skewness > 0:
        print("  → Right-skewed (long tail on right)")
    else:
        print("  → Left-skewed (long tail on left)")
    
    print(f"Kurtosis: {kurtosis:.2f}")
    if abs(kurtosis) < 3:
        print("  → Normal-like tails")
    elif kurtosis > 3:
        print("  → Heavy tails (outliers likely)")
    else:
        print("  → Light tails")
    
    # 3. Visualizations
    fig, axes = plt.subplots(2, 2, figsize=(12, 10))
    
    # Histogram
    axes[0, 0].hist(df[column].dropna(), bins=30, edgecolor='black', alpha=0.7)
    axes[0, 0].axvline(df[column].mean(), color='r', linestyle='--', label='Mean')
    axes[0, 0].axvline(df[column].median(), color='g', linestyle='--', label='Median')
    axes[0, 0].set_title(f'{column} - Histogram')
    axes[0, 0].set_xlabel(column)
    axes[0, 0].set_ylabel('Frequency')
    axes[0, 0].legend()
    
    # Boxplot
    axes[0, 1].boxplot(df[column].dropna())
    axes[0, 1].set_title(f'{column} - Boxplot')
    axes[0, 1].set_ylabel(column)
    
    # KDE (Kernel Density Estimation)
    df[column].dropna().plot(kind='kde', ax=axes[1, 0])
    axes[1, 0].set_title(f'{column} - KDE')
    axes[1, 0].set_xlabel(column)
    
    # Q-Q Plot (Normal distribution check)
    from scipy import stats as scipy_stats
    scipy_stats.probplot(df[column].dropna(), dist="norm", plot=axes[1, 1])
    axes[1, 1].set_title(f'{column} - Q-Q Plot')
    
    plt.tight_layout()
    plt.show()

## Example usage
analyze_numeric(df, 'price')
```


<a id="data-categorical-variables"></a>
### 12.2 · Categorical Variables

**✅ Analyzing Categorical Columns**
```python
def analyze_categorical(df, column, top_n=10):
    """Comprehensive categorical column analysis"""
    
    print("="*60)
    print(f"ANALYZING: {column}")
    print("="*60)
    
    # 1. Basic info
    print("\n📊 STATISTICS")
    print(f"Total values: {df[column].count():,}")
    print(f"Unique values: {df[column].nunique():,}")
    print(f"Most common: {df[column].mode()[0]}")
    print(f"Missing: {df[column].isnull().sum():,}")
    
    # 2. Frequency table
    print(f"\n📋 TOP {top_n} VALUES")
    value_counts = df[column].value_counts()
    top_values = value_counts.head(top_n)
    
    freq_df = pd.DataFrame({
        'Value': top_values.index,
        'Count': top_values.values,
        'Percentage': (top_values.values / len(df) * 100).round(2)
    })
    print(freq_df.to_string(index=False))
    
    # 3. Visualizations
    fig, axes = plt.subplots(1, 2, figsize=(14, 5))
    
    # Bar chart
    top_values.plot(kind='bar', ax=axes[0], color='skyblue', edgecolor='black')
    axes[0].set_title(f'{column} - Top {top_n} Values')
    axes[0].set_xlabel(column)
    axes[0].set_ylabel('Count')
    axes[0].tick_params(axis='x', rotation=45)
    
    # Pie chart (top 5)
    top_5 = value_counts.head(5)
    axes[1].pie(top_5, labels=top_5.index, autopct='%1.1f%%', startangle=90)
    axes[1].set_title(f'{column} - Top 5 Distribution')
    
    plt.tight_layout()
    plt.show()
    
    # 4. Check for high cardinality
    cardinality_ratio = df[column].nunique() / len(df)
    print(f"\n🎯 CARDINALITY")
    print(f"Ratio: {cardinality_ratio:.4f}")
    if cardinality_ratio > 0.5:
        print("⚠️  High cardinality! Consider:")
        print("   - Grouping rare categories")
        print("   - Target encoding")
        print("   - Dropping if too unique")
    elif cardinality_ratio < 0.01:
        print("✅ Low cardinality - good for modeling")
    else:
        print("✅ Moderate cardinality")

## Example usage
analyze_categorical(df, 'category')
```

---


<a id="data-bivariate-analysis"></a>
## 13 · BIVARIATE ANALYSIS

**💙 What is Bivariate Analysis?**
Analyzing relationships between two variables.

```mermaid
graph TD
    A[Bivariate] --> B[Numeric vs Numeric]
    A --> C[Numeric vs Categorical]
    A --> D[Categorical vs Categorical]
    
    B --> E[Scatter Plot<br/>Correlation]
    C --> F[Box Plot<br/>Group Statistics]
    D --> G[Crosstab<br/>Stacked Bar]
    
    style A fill:#bbdefb
    style B fill:#c8e6c9
    style C fill:#fff9c4
    style D fill:#ffcdd2
```


<a id="data-numeric-vs-numeric"></a>
### 13.1 · Numeric vs Numeric

**✅ Analyzing Two Numeric Variables**
```python
def analyze_numeric_pair(df, col1, col2):
    """Analyze relationship between two numeric columns"""
    
    print("="*60)
    print(f"ANALYZING: {col1} vs {col2}")
    print("="*60)
    
    # 1. Correlation
    correlation = df[[col1, col2]].corr().iloc[0, 1]
    print(f"\n📊 CORRELATION: {correlation:.4f}")
    
    if abs(correlation) > 0.7:
        print("  → Strong relationship")
    elif abs(correlation) > 0.4:
        print("  → Moderate relationship")
    else:
        print("  → Weak relationship")
    
    if correlation > 0:
        print("  → Positive (both increase together)")
    elif correlation < 0:
        print("  → Negative (one increases, other decreases)")
    
    # 2. Visualizations
    fig, axes = plt.subplots(1, 2, figsize=(14, 5))
    
    # Scatter plot
    axes[0].scatter(df[col1], df[col2], alpha=0.5)
    axes[0].set_xlabel(col1)
    axes[0].set_ylabel(col2)
    axes[0].set_title(f'{col1} vs {col2}')
    
    # Add regression line
    from scipy.stats import linregress
    slope, intercept, r_value, p_value, std_err = linregress(
        df[col1].dropna(), df[col2].dropna()
    )
    line = slope * df[col1] + intercept
    axes[0].plot(df[col1], line, 'r--', label=f'R² = {r_value**2:.4f}')
    axes[0].legend()
    
    # Hexbin plot (for large datasets)
    axes[1].hexbin(df[col1], df[col2], gridsize=30, cmap='Blues')
    axes[1].set_xlabel(col1)
    axes[1].set_ylabel(col2)
    axes[1].set_title(f'{col1} vs {col2} - Density')
    plt.colorbar(axes[1].collections[0], ax=axes[1], label='Count')
    
    plt.tight_layout()
    plt.show()

## Example
analyze_numeric_pair(df, 'price', 'square_feet')
```

**⭐ Correlation Matrix - See All Relationships**
```python
## Calculate correlation matrix
numeric_cols = df.select_dtypes(include=[np.number]).columns
corr_matrix = df[numeric_cols].corr()

## Visualize with heatmap
plt.figure(figsize=(12, 10))
sns.heatmap(corr_matrix, annot=True, fmt='.2f', cmap='coolwarm', 
            center=0, square=True, linewidths=1)
plt.title('Correlation Matrix')
plt.tight_layout()
plt.show()

## Find strong correlations
def find_strong_correlations(corr_matrix, threshold=0.7):
    """Find pairs with high correlation"""
    strong_pairs = []
    
    for i in range(len(corr_matrix.columns)):
        for j in range(i+1, len(corr_matrix.columns)):
            if abs(corr_matrix.iloc[i, j]) > threshold:
                strong_pairs.append({
                    'var1': corr_matrix.columns[i],
                    'var2': corr_matrix.columns[j],
                    'correlation': corr_matrix.iloc[i, j]
                })
    
    return pd.DataFrame(strong_pairs).sort_values('correlation', 
                                                   ascending=False,
                                                   key=abs)

print("Strong Correlations (|r| > 0.7):")
print(find_strong_correlations(corr_matrix))
```


<a id="data-numeric-vs-categorical"></a>
### 13.2 · Numeric vs Categorical

**✅ Numeric by Category**
```python
def analyze_numeric_by_category(df, numeric_col, category_col):
    """Analyze numeric variable across categories"""
    
    print("="*60)
    print(f"ANALYZING: {numeric_col} by {category_col}")
    print("="*60)
    
    # 1. Group statistics
    print("\n📊 STATISTICS BY GROUP")
    stats = df.groupby(category_col)[numeric_col].agg([
        'count', 'mean', 'median', 'std', 'min', 'max'
    ]).round(2)
    print(stats)
    
    # 2. Visualizations
    fig, axes = plt.subplots(2, 2, figsize=(14, 10))
    
    # Box plot
    df.boxplot(column=numeric_col, by=category_col, ax=axes[0, 0])
    axes[0, 0].set_title(f'{numeric_col} by {category_col}')
    axes[0, 0].set_xlabel(category_col)
    axes[0, 0].set_ylabel(numeric_col)
    plt.sca(axes[0, 0])
    plt.xticks(rotation=45)
    
    # Violin plot
    top_categories = df[category_col].value_counts().head(10).index
    df_filtered = df[df[category_col].isin(top_categories)]
    sns.violinplot(data=df_filtered, x=category_col, y=numeric_col, 
                   ax=axes[0, 1])
    axes[0, 1].set_title(f'{numeric_col} by {category_col} - Violin')
    axes[0, 1].tick_params(axis='x', rotation=45)
    
    # Bar plot (mean)
    means = df.groupby(category_col)[numeric_col].mean().sort_values(ascending=False)
    means.head(10).plot(kind='bar', ax=axes[1, 0], color='skyblue', 
                        edgecolor='black')
    axes[1, 0].set_title(f'Average {numeric_col} by {category_col}')
    axes[1, 0].set_ylabel(f'Mean {numeric_col}')
    axes[1, 0].tick_params(axis='x', rotation=45)
    
    # Histogram by category (stacked)
    for category in top_categories[:5]:  # Top 5 categories
        subset = df[df[category_col] == category][numeric_col]
        axes[1, 1].hist(subset, bins=20, alpha=0.5, label=category)
    axes[1, 1].set_title(f'{numeric_col} Distribution by {category_col}')
    axes[1, 1].set_xlabel(numeric_col)
    axes[1, 1].legend()
    
    plt.tight_layout()
    plt.show()

## Example
analyze_numeric_by_category(df, 'salary', 'department')
```

---


<a id="data-multivariate-analysis"></a>
## 14 · MULTIVARIATE ANALYSIS

**💙 What is Multivariate Analysis?**
Analyzing three or more variables simultaneously.

**✅ Pair Plot - See Everything**
```python
## Pair plot for all numeric variables
numeric_cols = df.select_dtypes(include=[np.number]).columns[:5]  # First 5

sns.pairplot(df[numeric_cols], diag_kind='kde', plot_kws={'alpha':0.5})
plt.suptitle('Pair Plot - Multivariate Analysis', y=1.02)
plt.show()

## With categorical hue
sns.pairplot(df, vars=numeric_cols, hue='category', diag_kind='kde')
plt.show()
```

**✅ 3D Scatter Plot**
```python
from mpl_toolkits.mplot3d import Axes3D

fig = plt.figure(figsize=(10, 8))
ax = fig.add_subplot(111, projection='3d')

scatter = ax.scatter(df['x'], df['y'], df['z'], 
                     c=df['target'], cmap='viridis', alpha=0.6)
ax.set_xlabel('X Variable')
ax.set_ylabel('Y Variable')
ax.set_zlabel('Z Variable')
ax.set_title('3D Scatter Plot')
plt.colorbar(scatter, label='Target')
plt.show()
```

---


<a id="data-outlier-detection"></a>
## 15 · OUTLIER DETECTION

**⚠️ OUTLIERS CAN BREAK YOUR MODEL!**

**💙 Methods to Detect Outliers**

```
1. IQR Method (Interquartile Range)
2. Z-score Method
3. Visualization (Box plots)
4. Isolation Forest (ML-based)
```

**✅ IQR Method**
```python
def detect_outliers_iqr(df, column):
    """Detect outliers using IQR method"""
    
    Q1 = df[column].quantile(0.25)
    Q3 = df[column].quantile(0.75)
    IQR = Q3 - Q1
    
    # Outlier boundaries
    lower_bound = Q1 - 1.5 * IQR
    upper_bound = Q3 + 1.5 * IQR
    
    # Find outliers
    outliers = df[(df[column] < lower_bound) | (df[column] > upper_bound)]
    
    print(f"Column: {column}")
    print(f"Q1: {Q1:.2f}")
    print(f"Q3: {Q3:.2f}")
    print(f"IQR: {IQR:.2f}")
    print(f"Lower Bound: {lower_bound:.2f}")
    print(f"Upper Bound: {upper_bound:.2f}")
    print(f"Outliers: {len(outliers)} ({len(outliers)/len(df)*100:.2f}%)")
    
    # Visualize
    plt.figure(figsize=(12, 5))
    
    plt.subplot(1, 2, 1)
    plt.boxplot(df[column].dropna())
    plt.title(f'{column} - Boxplot')
    plt.ylabel(column)
    
    plt.subplot(1, 2, 2)
    plt.hist(df[column].dropna(), bins=50, edgecolor='black', alpha=0.7)
    plt.axvline(lower_bound, color='r', linestyle='--', label='Lower Bound')
    plt.axvline(upper_bound, color='r', linestyle='--', label='Upper Bound')
    plt.title(f'{column} - Histogram with Outlier Bounds')
    plt.legend()
    
    plt.tight_layout()
    plt.show()
    
    return outliers

## Example
outliers = detect_outliers_iqr(df, 'price')
```

**✅ Z-Score Method**
```python
from scipy import stats

def detect_outliers_zscore(df, column, threshold=3):
    """Detect outliers using Z-score"""
    
    z_scores = np.abs(stats.zscore(df[column].dropna()))
    outliers = df[z_scores > threshold]
    
    print(f"Column: {column}")
    print(f"Threshold: {threshold} standard deviations")
    print(f"Outliers: {len(outliers)} ({len(outliers)/len(df)*100:.2f}%)")
    
    return outliers

## Example
outliers = detect_outliers_zscore(df, 'price', threshold=3)
```

---


<a id="data-feature-engineering"></a>
## 16 · FEATURE ENGINEERING

**💙 What is Feature Engineering?**
Creating new features from existing data to improve model performance.

**✅ Common Techniques**
```python
## 1. BINNING - Convert continuous to categorical
df['age_group'] = pd.cut(df['age'], 
                         bins=[0, 18, 35, 50, 100],
                         labels=['Teen', 'Young', 'Middle', 'Senior'])

## 2. LOG TRANSFORMATION - Handle skewed data
df['price_log'] = np.log1p(df['price'])  # log(1+x) to handle zeros

## 3. POLYNOMIAL FEATURES - Capture non-linear relationships
df['area_squared'] = df['area'] ** 2
df['area_cubed'] = df['area'] ** 3

## 4. INTERACTION FEATURES - Combine features
df['price_per_sqft'] = df['price'] / df['square_feet']
df['bedroom_bathroom_ratio'] = df['bedrooms'] / df['bathrooms']

## 5. DATE FEATURES - Extract from datetime
df['date'] = pd.to_datetime(df['date'])
df['year'] = df['date'].dt.year
df['month'] = df['date'].dt.month
df['day_of_week'] = df['date'].dt.dayofweek
df['is_weekend'] = df['day_of_week'].isin([5, 6]).astype(int)
df['quarter'] = df['date'].dt.quarter

## 6. AGGREGATION FEATURES - Group statistics
df['avg_price_by_category'] = df.groupby('category')['price'].transform('mean')
df['count_by_user'] = df.groupby('user_id')['user_id'].transform('count')

## 7. TEXT FEATURES - From text columns
df['text_length'] = df['description'].str.len()
df['word_count'] = df['description'].str.split().str.len()
df['has_special_char'] = df['description'].str.contains('[!@#$]').astype(int)

## 8. ENCODING CATEGORICAL - One-hot encoding
df_encoded = pd.get_dummies(df, columns=['category'], prefix='cat')

## 9. TARGET ENCODING - Mean of target by category
category_means = df.groupby('category')['target'].mean()
df['category_target_enc'] = df['category'].map(category_means)

## 10. SCALING - Normalize numeric features
from sklearn.preprocessing import StandardScaler, MinMaxScaler

scaler = StandardScaler()
df[['price_scaled', 'area_scaled']] = scaler.fit_transform(df[['price', 'area']])

## Min-Max scaling (0-1)
minmax = MinMaxScaler()
df['price_normalized'] = minmax.fit_transform(df[['price']])
```

---

**⭐ THE SECRET SAUCE OF ML!**
"Coming up with features is difficult, time-consuming, requires expert knowledge. 'Applied machine learning' is basically feature engineering." - Andrew Ng

**Time to Complete:** 2-3 weeks  
**Difficulty:** ⭐⭐⭐⭐ Medium-Hard  
**Interview Weight:** ⭐⭐⭐⭐⭐ EXTREMELY HIGH!

---


<a id="data-complete-eda-pipeline"></a>
## 17 · COMPLETE EDA PIPELINE

**⭐ End-to-End EDA Function**
```python
def complete_eda(df):
    """Complete EDA pipeline"""
    
    print("="*70)
    print(" " * 20 + "COMPLETE EDA REPORT")
    print("="*70)
    
    # 1. Dataset Overview
    print("\n1️⃣ DATASET OVERVIEW")
    print("-" * 70)
    quick_overview(df)
    
    # 2. Missing Values
    print("\n2️⃣ MISSING VALUES")
    print("-" * 70)
    missing_value_analysis(df)
    
    # 3. Duplicates
    print("\n3️⃣ DUPLICATE CHECK")
    print("-" * 70)
    dupes = df.duplicated().sum()
    print(f"Duplicate rows: {dupes:,} ({dupes/len(df)*100:.2f}%)")
    
    # 4. Numeric Analysis
    print("\n4️⃣ NUMERIC VARIABLES")
    print("-" * 70)
    numeric_cols = df.select_dtypes(include=[np.number]).columns
    for col in numeric_cols:
        analyze_numeric(df, col)
    
    # 5. Categorical Analysis
    print("\n5️⃣ CATEGORICAL VARIABLES")
    print("-" * 70)
    cat_cols = df.select_dtypes(include=['object', 'category']).columns
    for col in cat_cols:
        analyze_categorical(df, col)
    
    # 6. Correlation
    print("\n6️⃣ CORRELATION ANALYSIS")
    print("-" * 70)
    if len(numeric_cols) > 1:
        corr_matrix = df[numeric_cols].corr()
        plt.figure(figsize=(10, 8))
        sns.heatmap(corr_matrix, annot=True, fmt='.2f', cmap='coolwarm', center=0)
        plt.title('Correlation Matrix')
        plt.show()
    
    # 7. Outliers
    print("\n7️⃣ OUTLIER DETECTION")
    print("-" * 70)
    for col in numeric_cols:
        detect_outliers_iqr(df, col)
    
    print("\n" + "="*70)
    print(" " * 25 + "EDA COMPLETE!")
    print("="*70)

## Run complete EDA
complete_eda(df)
```

---


<a id="data-data-visualization"></a>
## 18 · DATA VISUALIZATION

**⭐ A PICTURE IS WORTH A THOUSAND DATA POINTS!**
"The greatest value of a picture is when it forces us to notice what we never expected to see." - John Tukey

**Time to Complete:** 1-2 weeks  
**Difficulty:** ⭐⭐ Easy-Medium  
**Interview Weight:** ⭐⭐⭐⭐ Very Important!

---


<a id="data-matplotlib-basics"></a>
## 19 · MATPLOTLIB BASICS

**💙 What is Matplotlib?**
The foundational plotting library in Python. All other libraries are built on top of it!


<a id="data-basic-structure"></a>
### 19.1 · Basic Structure

```python
import matplotlib.pyplot as plt
import numpy as np

## The pattern:
plt.figure()      # Create figure
plt.plot(x, y)    # Add plot
plt.xlabel('X')   # Label x-axis
plt.ylabel('Y')   # Label y-axis
plt.title('Title') # Add title
plt.show()        # Display
```

**✅ Your First Plot**
```python
import matplotlib.pyplot as plt
import numpy as np

## Data
x = np.linspace(0, 10, 100)
y = np.sin(x)

## Create plot
plt.figure(figsize=(10, 6))  # Size in inches
plt.plot(x, y, color='blue', linewidth=2, label='sin(x)')
plt.xlabel('X axis', fontsize=12)
plt.ylabel('Y axis', fontsize=12)
plt.title('My First Plot', fontsize=14, fontweight='bold')
plt.grid(True, alpha=0.3)
plt.legend()
plt.show()
```


<a id="data-customization-options"></a>
### 19.2 · Customization Options

**✅ Styling Your Plots**
```python
## Line styles
plt.plot(x, y, linestyle='-')   # solid
plt.plot(x, y, linestyle='--')  # dashed
plt.plot(x, y, linestyle='-.')  # dash-dot
plt.plot(x, y, linestyle=':')   # dotted

## Colors
plt.plot(x, y, color='red')
plt.plot(x, y, color='#FF5733')  # Hex code
plt.plot(x, y, color=(0.1, 0.2, 0.5))  # RGB tuple
plt.plot(x, y, c='r')  # Short form

## Markers
plt.plot(x, y, marker='o')   # circle
plt.plot(x, y, marker='s')   # square
plt.plot(x, y, marker='^')   # triangle
plt.plot(x, y, marker='*')   # star

## Combined
plt.plot(x, y, 'r--o', linewidth=2, markersize=8, label='Data')
##           └─┴─└─ color, line, marker
```


<a id="data-subplots"></a>
### 19.3 · Subplots

**✅ Multiple Plots in One Figure**
```python
## Method 1: Simple grid
fig, axes = plt.subplots(2, 2, figsize=(12, 10))

axes[0, 0].plot(x, np.sin(x))
axes[0, 0].set_title('Sin')

axes[0, 1].plot(x, np.cos(x))
axes[0, 1].set_title('Cos')

axes[1, 0].plot(x, np.tan(x))
axes[1, 0].set_title('Tan')

axes[1, 1].plot(x, x**2)
axes[1, 1].set_title('Quadratic')

plt.tight_layout()  # Adjust spacing
plt.show()

## Method 2: Flexible layout
fig = plt.figure(figsize=(12, 8))

ax1 = plt.subplot(2, 2, 1)  # 2 rows, 2 cols, position 1
ax2 = plt.subplot(2, 2, 2)
ax3 = plt.subplot(2, 1, 2)  # Takes bottom half

ax1.plot(x, y1)
ax2.plot(x, y2)
ax3.plot(x, y3)

plt.show()
```

---


<a id="data-chart-types"></a>
## 20 · CHART TYPES

**💙 Choosing the Right Chart**

```mermaid
graph TD
    A[What to show?] --> B[Distribution]
    A --> C[Relationship]
    A --> D[Comparison]
    A --> E[Composition]
    A --> F[Trend over time]
    
    B --> G[Histogram<br/>Box Plot<br/>Violin Plot]
    C --> H[Scatter Plot<br/>Heatmap]
    D --> I[Bar Chart<br/>Box Plot]
    E --> J[Pie Chart<br/>Stacked Bar]
    F --> K[Line Plot<br/>Area Chart]
    
    style A fill:#bbdefb
    style B fill:#c8e6c9
    style C fill:#fff9c4
    style D fill:#ffcdd2
    style E fill:#e1bee7
    style F fill:#b2dfdb
```


<a id="data-line-plot"></a>
### 20.1 · Line Plot

> 💙 **When to Use:** Time series, trends, continuous data

**✅ Line Plot**
```python
import matplotlib.pyplot as plt
import numpy as np

## Time series data
dates = pd.date_range('2024-01-01', periods=100)
values = np.cumsum(np.random.randn(100)) + 100

plt.figure(figsize=(12, 6))
plt.plot(dates, values, linewidth=2, color='#2E86AB')
plt.fill_between(dates, values, alpha=0.3, color='#2E86AB')
plt.xlabel('Date', fontsize=12)
plt.ylabel('Value', fontsize=12)
plt.title('Time Series with Confidence Band', fontsize=14, fontweight='bold')
plt.grid(True, alpha=0.3)
plt.xticks(rotation=45)
plt.tight_layout()
plt.show()

## Multiple lines
plt.figure(figsize=(12, 6))
plt.plot(dates, values, label='Series 1', linewidth=2)
plt.plot(dates, values * 1.1, label='Series 2', linewidth=2)
plt.plot(dates, values * 0.9, label='Series 3', linewidth=2)
plt.legend(loc='best')
plt.title('Multiple Time Series')
plt.show()
```


<a id="data-scatter-plot"></a>
### 20.2 · Scatter Plot

> 💙 **When to Use:** Correlation, relationships between variables

**✅ Scatter Plot**
```python
## Simple scatter
x = np.random.randn(100)
y = 2*x + np.random.randn(100)

plt.figure(figsize=(10, 6))
plt.scatter(x, y, alpha=0.6, s=100, c='blue', edgecolors='black')
plt.xlabel('X Variable')
plt.ylabel('Y Variable')
plt.title('Scatter Plot')
plt.grid(True, alpha=0.3)
plt.show()

## With color mapping (3rd dimension)
colors = x + y  # Color based on sum
plt.figure(figsize=(10, 6))
scatter = plt.scatter(x, y, c=colors, s=100, cmap='viridis', 
                      alpha=0.6, edgecolors='black')
plt.colorbar(scatter, label='X + Y')
plt.xlabel('X Variable')
plt.ylabel('Y Variable')
plt.title('Scatter Plot with Color Mapping')
plt.show()

## With size mapping (4th dimension!)
sizes = (x**2 + y**2) * 50  # Size based on distance from origin
plt.figure(figsize=(10, 6))
plt.scatter(x, y, c=colors, s=sizes, cmap='plasma', 
            alpha=0.5, edgecolors='black')
plt.xlabel('X Variable')
plt.ylabel('Y Variable')
plt.title('Scatter: Color & Size Encoding')
plt.show()
```


<a id="data-bar-chart"></a>
### 20.3 · Bar Chart

> 💙 **When to Use:** Comparing categories, discrete data

**✅ Bar Chart**
```python
## Simple bar chart
categories = ['A', 'B', 'C', 'D', 'E']
values = [23, 45, 56, 78, 32]

plt.figure(figsize=(10, 6))
bars = plt.bar(categories, values, color='skyblue', edgecolor='black')

## Highlight maximum
max_idx = values.index(max(values))
bars[max_idx].set_color('orange')

plt.xlabel('Category')
plt.ylabel('Value')
plt.title('Bar Chart')
plt.show()

## Horizontal bar (better for long labels)
plt.figure(figsize=(10, 6))
plt.barh(categories, values, color='lightgreen', edgecolor='black')
plt.xlabel('Value')
plt.ylabel('Category')
plt.title('Horizontal Bar Chart')
plt.show()

## Grouped bar chart
categories = ['Q1', 'Q2', 'Q3', 'Q4']
product_a = [23, 34, 45, 56]
product_b = [35, 45, 32, 48]

x = np.arange(len(categories))
width = 0.35

plt.figure(figsize=(10, 6))
plt.bar(x - width/2, product_a, width, label='Product A', color='#2E86AB')
plt.bar(x + width/2, product_b, width, label='Product B', color='#A23B72')

plt.xlabel('Quarter')
plt.ylabel('Sales')
plt.title('Sales Comparison')
plt.xticks(x, categories)
plt.legend()
plt.show()

## Stacked bar
plt.figure(figsize=(10, 6))
plt.bar(categories, product_a, label='Product A', color='#2E86AB')
plt.bar(categories, product_b, bottom=product_a, 
        label='Product B', color='#A23B72')
plt.xlabel('Quarter')
plt.ylabel('Total Sales')
plt.title('Stacked Bar Chart')
plt.legend()
plt.show()
```


<a id="data-histogram"></a>
### 20.4 · Histogram

> 💙 **When to Use:** Distribution of continuous data

**✅ Histogram**
```python
## Generate data
data = np.random.normal(100, 15, 1000)

## Basic histogram
plt.figure(figsize=(10, 6))
plt.hist(data, bins=30, color='skyblue', edgecolor='black', alpha=0.7)
plt.xlabel('Value')
plt.ylabel('Frequency')
plt.title('Histogram')
plt.axvline(data.mean(), color='red', linestyle='--', 
            linewidth=2, label=f'Mean: {data.mean():.2f}')
plt.legend()
plt.show()

## Multiple histograms
data1 = np.random.normal(100, 15, 1000)
data2 = np.random.normal(110, 20, 1000)

plt.figure(figsize=(10, 6))
plt.hist(data1, bins=30, alpha=0.5, label='Group 1', color='blue')
plt.hist(data2, bins=30, alpha=0.5, label='Group 2', color='orange')
plt.xlabel('Value')
plt.ylabel('Frequency')
plt.title('Overlapping Histograms')
plt.legend()
plt.show()
```


<a id="data-box-plot"></a>
### 20.5 · Box Plot

> 💙 **When to Use:** Compare distributions, show outliers

**✅ Box Plot**
```python
## Generate data
data1 = np.random.normal(100, 10, 100)
data2 = np.random.normal(110, 15, 100)
data3 = np.random.normal(105, 12, 100)

plt.figure(figsize=(10, 6))
plt.boxplot([data1, data2, data3], 
            labels=['Group A', 'Group B', 'Group C'],
            patch_artist=True,
            boxprops=dict(facecolor='lightblue', color='black'),
            medianprops=dict(color='red', linewidth=2),
            whiskerprops=dict(color='black'),
            capprops=dict(color='black'))
plt.ylabel('Value')
plt.title('Box Plot Comparison')
plt.grid(True, alpha=0.3, axis='y')
plt.show()
```


<a id="data-heatmap"></a>
### 20.6 · Heatmap

> 💙 **When to Use:** Matrix data, correlation, patterns

**✅ Heatmap**
```python
## Correlation matrix
data = np.random.rand(10, 10)

plt.figure(figsize=(10, 8))
im = plt.imshow(data, cmap='YlOrRd', aspect='auto')
plt.colorbar(im, label='Value')
plt.xlabel('X Variable')
plt.ylabel('Y Variable')
plt.title('Heatmap')

## Add values in cells
for i in range(10):
    for j in range(10):
        plt.text(j, i, f'{data[i, j]:.2f}', 
                 ha='center', va='center', color='black', fontsize=8)

plt.tight_layout()
plt.show()
```

---


<a id="data-seaborn"></a>
## 21 · SEABORN

**💙 What is Seaborn?**
High-level interface to Matplotlib. Makes beautiful statistical plots with less code!

```python
import seaborn as sns
sns.set_style('whitegrid')  # Set style globally
```


<a id="data-distribution-plots"></a>
### 21.1 · Distribution Plots

**✅ Seaborn Distribution Plots**
```python
import seaborn as sns
import matplotlib.pyplot as plt

## Sample data
tips = sns.load_dataset('tips')

## 1. HISTOGRAM with KDE
plt.figure(figsize=(10, 6))
sns.histplot(data=tips, x='total_bill', bins=30, kde=True, color='skyblue')
plt.title('Total Bill Distribution')
plt.show()

## 2. KDE PLOT (smooth histogram)
plt.figure(figsize=(10, 6))
sns.kdeplot(data=tips, x='total_bill', fill=True, color='purple')
plt.title('Kernel Density Estimation')
plt.show()

## 3. VIOLIN PLOT
plt.figure(figsize=(10, 6))
sns.violinplot(data=tips, x='day', y='total_bill', palette='Set2')
plt.title('Total Bill by Day')
plt.show()

## 4. BOX PLOT (Seaborn style)
plt.figure(figsize=(10, 6))
sns.boxplot(data=tips, x='day', y='total_bill', palette='Set3')
plt.title('Box Plot - Total Bill by Day')
plt.show()

## 5. STRIP PLOT (individual points)
plt.figure(figsize=(10, 6))
sns.stripplot(data=tips, x='day', y='total_bill', alpha=0.6)
plt.title('Strip Plot')
plt.show()

## 6. SWARM PLOT (non-overlapping points)
plt.figure(figsize=(10, 6))
sns.swarmplot(data=tips, x='day', y='total_bill', palette='husl')
plt.title('Swarm Plot')
plt.show()
```


<a id="data-relationship-plots"></a>
### 21.2 · Relationship Plots

**✅ Seaborn Relationship Plots**
```python
## 1. SCATTER PLOT with regression line
plt.figure(figsize=(10, 6))
sns.regplot(data=tips, x='total_bill', y='tip', 
            scatter_kws={'alpha':0.5}, color='blue')
plt.title('Total Bill vs Tip')
plt.show()

## 2. SCATTER with HUE (color by category)
plt.figure(figsize=(10, 6))
sns.scatterplot(data=tips, x='total_bill', y='tip', 
                hue='time', style='smoker', s=100)
plt.title('Scatter with Multiple Dimensions')
plt.legend(bbox_to_anchor=(1.05, 1), loc='upper left')
plt.show()

## 3. JOINT PLOT (scatter + histograms)
sns.jointplot(data=tips, x='total_bill', y='tip', 
              kind='reg', height=8)
plt.show()

## 4. PAIR PLOT (all vs all)
sns.pairplot(tips, hue='time', diag_kind='kde', height=2.5)
plt.show()

## 5. HEATMAP (correlation matrix)
numeric_cols = tips.select_dtypes(include=['float64', 'int64']).columns
corr_matrix = tips[numeric_cols].corr()

plt.figure(figsize=(8, 6))
sns.heatmap(corr_matrix, annot=True, fmt='.2f', cmap='coolwarm', 
            center=0, square=True, linewidths=1)
plt.title('Correlation Matrix')
plt.show()
```


<a id="data-categorical-plots"></a>
### 21.3 · Categorical Plots

**✅ Seaborn Categorical Plots**
```python
## 1. BAR PLOT (with error bars)
plt.figure(figsize=(10, 6))
sns.barplot(data=tips, x='day', y='total_bill', 
            estimator=np.mean, ci=95, palette='muted')
plt.title('Average Total Bill by Day')
plt.show()

## 2. COUNT PLOT (frequency)
plt.figure(figsize=(10, 6))
sns.countplot(data=tips, x='day', hue='sex', palette='Set2')
plt.title('Count of Visits')
plt.show()

## 3. CAT PLOT (categorical plot - flexible)
sns.catplot(data=tips, x='day', y='total_bill', hue='sex',
            kind='violin', height=6, aspect=1.5)
plt.show()

## Different kinds: 'strip', 'swarm', 'box', 'violin', 'boxen', 'point', 'bar', 'count'
```

---


<a id="data-plotly-interactive"></a>
## 22 · PLOTLY INTERACTIVE

**💙 What is Plotly?**
Create interactive plots that you can zoom, pan, and hover over!

**✅ Basic Plotly Plots**
```python
import plotly.express as px
import plotly.graph_objects as go

## Sample data
tips = px.data.tips()

## 1. INTERACTIVE SCATTER
fig = px.scatter(tips, x='total_bill', y='tip', 
                 color='day', size='size',
                 hover_data=['sex', 'smoker', 'time'],
                 title='Interactive Scatter Plot')
fig.show()

## 2. INTERACTIVE LINE
fig = px.line(tips.groupby('day')['total_bill'].mean().reset_index(),
              x='day', y='total_bill',
              title='Average Bill by Day')
fig.show()

## 3. INTERACTIVE BAR
fig = px.bar(tips, x='day', y='total_bill', color='sex',
             title='Total Bill by Day and Gender')
fig.show()

## 4. INTERACTIVE BOX
fig = px.box(tips, x='day', y='total_bill', color='smoker',
             title='Box Plot - Interactive')
fig.show()

## 5. INTERACTIVE HISTOGRAM
fig = px.histogram(tips, x='total_bill', nbins=30,
                   title='Distribution of Total Bill')
fig.show()

## 6. 3D SCATTER
fig = px.scatter_3d(tips, x='total_bill', y='tip', z='size',
                    color='day', size='tip',
                    title='3D Scatter Plot')
fig.show()

## 7. ANIMATED SCATTER (with time dimension)
## gapminder = px.data.gapminder()
## fig = px.scatter(gapminder, x='gdpPercap', y='lifeExp', 
##                  animation_frame='year', animation_group='country',
##                  size='pop', color='continent', hover_name='country',
##                  log_x=True, size_max=60)
## fig.show()
```

---


<a id="data-best-practices"></a>
## 23 · BEST PRACTICES

**⭐ VISUALIZATION DESIGN PRINCIPLES**


<a id="data-choose-right-chart-type"></a>
### 23.1 · Choose Right Chart Type

```mermaid
graph TD
    A[Your Goal?] --> B[Show Distribution]
    A --> C[Compare Values]
    A --> D[Show Relationship]
    A --> E[Show Composition]
    A --> F[Show Trend]
    
    B --> G[Histogram<br/>Box Plot<br/>Violin Plot]
    C --> H[Bar Chart<br/>Lollipop Chart]
    D --> I[Scatter Plot<br/>Bubble Chart]
    E --> J[Pie Chart<br/>Treemap<br/>Stacked Bar]
    F --> K[Line Chart<br/>Area Chart]
    
    style A fill:#ffd700
```

**⚠️ Common Mistakes to AVOID**
```python
## ❌ DON'T: Truncated Y-axis (misleading)
plt.ylim(95, 105)  # Makes small differences look huge

## ✅ DO: Start from 0 for bar charts
plt.ylim(0, 110)

## ❌ DON'T: Too many colors
colors = ['red', 'blue', 'green', 'yellow', 'purple', 'orange', ...]

## ✅ DO: Use color palette
colors = sns.color_palette('Set2', n_colors=5)

## ❌ DON'T: 3D pie charts (impossible to read)
## Just don't. Ever.

## ✅ DO: Simple bar chart or treemap instead

## ❌ DON'T: Too much information
for i in range(50):  # 50 lines on one plot!
    plt.plot(x, data[i])

## ✅ DO: Show trends or key lines only
plt.plot(x, data.mean(axis=0), linewidth=2, label='Average')
plt.fill_between(x, data.min(axis=0), data.max(axis=0), 
                 alpha=0.2, label='Range')
```

**💡 Good Visualization Checklist**
```
✅ Clear title describing what's shown
✅ Labeled axes with units
✅ Legend if multiple series
✅ Readable font sizes
✅ Appropriate colors (colorblind-friendly)
✅ Grid for easier reading
✅ Annotations for key points
✅ Correct chart type for data
✅ No chart junk (unnecessary decorations)
✅ Tells a clear story
```


<a id="data-professional-styling"></a>
### 23.2 · Professional Styling

**✅ Publication-Ready Plots**
```python
import matplotlib.pyplot as plt
import numpy as np

## Set style
plt.style.use('seaborn-v0_8-darkgrid')

## Custom colors (colorblind-friendly)
COLORS = {
    'blue': '#0173B2',
    'orange': '#DE8F05',
    'green': '#029E73',
    'red': '#CC78BC',
    'gray': '#949494'
}

## Create professional plot
fig, ax = plt.subplots(figsize=(10, 6), dpi=300)  # High DPI for publications

x = np.linspace(0, 10, 100)

## Plot with custom styling
ax.plot(x, np.sin(x), color=COLORS['blue'], linewidth=2.5, 
        label='sin(x)', zorder=3)
ax.plot(x, np.cos(x), color=COLORS['orange'], linewidth=2.5,
        label='cos(x)', zorder=3)

## Styling
ax.set_xlabel('X Values', fontsize=14, fontweight='bold')
ax.set_ylabel('Y Values', fontsize=14, fontweight='bold')
ax.set_title('Professional Plot Example', fontsize=16, 
             fontweight='bold', pad=20)

## Grid
ax.grid(True, alpha=0.3, linestyle='--', linewidth=0.5)
ax.set_axisbelow(True)  # Grid behind data

## Legend
ax.legend(frameon=True, fancybox=True, shadow=True, 
          loc='best', fontsize=12)

## Spine styling
ax.spines['top'].set_visible(False)
ax.spines['right'].set_visible(False)

## Tick styling
ax.tick_params(labelsize=11)

plt.tight_layout()
plt.savefig('professional_plot.png', dpi=300, bbox_inches='tight')
plt.show()
```

---


<a id="data-dashboard-creation"></a>
## 24 · DASHBOARD CREATION

**💙 Create Complete Dashboards**

**✅ Multi-Panel Dashboard**
```python
import matplotlib.pyplot as plt
import numpy as np
import seaborn as sns

## Generate sample data
np.random.seed(42)
dates = pd.date_range('2024-01-01', periods=100)
revenue = np.cumsum(np.random.randn(100)) + 1000
customers = np.random.poisson(50, 100)
categories = ['A', 'B', 'C', 'D']
category_values = [450, 380, 520, 290]

## Create dashboard
fig = plt.figure(figsize=(16, 10))
fig.suptitle('Sales Dashboard - Q1 2024', fontsize=20, fontweight='bold', y=0.995)

## Define grid
gs = fig.add_gridspec(3, 3, hspace=0.3, wspace=0.3)

## 1. Revenue over time (spanning 2 columns)
ax1 = fig.add_subplot(gs[0, :2])
ax1.plot(dates, revenue, linewidth=2.5, color='#2E86AB')
ax1.fill_between(dates, revenue, alpha=0.3, color='#2E86AB')
ax1.set_title('Revenue Trend', fontsize=14, fontweight='bold')
ax1.set_ylabel('Revenue ($)')
ax1.grid(True, alpha=0.3)

## 2. KPI box
ax2 = fig.add_subplot(gs[0, 2])
ax2.axis('off')
total_revenue = revenue.sum()
avg_revenue = revenue.mean()
growth = ((revenue[-1] - revenue[0]) / revenue[0] * 100)

kpi_text = f"""
METRICS
{'='*20}

Total Revenue
${total_revenue:,.0f}

Average
${avg_revenue:,.0f}

Growth
{growth:+.1f}%
"""
ax2.text(0.1, 0.5, kpi_text, fontsize=12, family='monospace',
         verticalalignment='center')

## 3. Customer count
ax3 = fig.add_subplot(gs[1, :])
ax3.bar(dates[::10], customers[::10], width=2, color='#A23B72', alpha=0.7)
ax3.set_title('Customer Count', fontsize=14, fontweight='bold')
ax3.set_ylabel('Customers')
ax3.grid(True, alpha=0.3, axis='y')

## 4. Category breakdown (pie)
ax4 = fig.add_subplot(gs[2, 0])
colors_pie = ['#2E86AB', '#A23B72', '#F18F01', '#C73E1D']
ax4.pie(category_values, labels=categories, autopct='%1.1f%%',
        colors=colors_pie, startangle=90)
ax4.set_title('Sales by Category', fontsize=14, fontweight='bold')

## 5. Category comparison (bar)
ax5 = fig.add_subplot(gs[2, 1:])
bars = ax5.barh(categories, category_values, color=colors_pie, 
                edgecolor='black', linewidth=1.5)
ax5.set_title('Category Performance', fontsize=14, fontweight='bold')
ax5.set_xlabel('Sales ($)')
ax5.grid(True, alpha=0.3, axis='x')

## Add value labels on bars
for i, (cat, val) in enumerate(zip(categories, category_values)):
    ax5.text(val, i, f'  ${val}', va='center', fontsize=10, fontweight='bold')

plt.savefig('dashboard.png', dpi=300, bbox_inches='tight')
plt.show()
```

---


<a id="data-feature-engineering-roadmap"></a>
## 25 · FEATURE ENGINEERING ROADMAP

```mermaid
graph TD
    A[📊 Raw Data] --> B[Handle Missing]
    B --> C[Encoding Categorical]
    C --> D[Feature Scaling]
    D --> E[Create New Features]
    E --> F[Feature Selection]
    F --> G[🎯 Better Model!]
    
    style A fill:#e1f5fe
    style E fill:#fff9c4
    style G fill:#ffd700
```

---


<a id="data-handling-missing-data"></a>
## 26 · HANDLING MISSING DATA

**💙 Types of Missing Data**

```mermaid
graph TD
    A[Missing Data<br/>Types] --> B[MCAR:<br/>Missing Completely<br/>At Random]
    A --> C[MAR:<br/>Missing<br/>At Random]
    A --> D[MNAR:<br/>Missing Not<br/>At Random]
    
    B --> E[Random chance<br/>No pattern<br/>Safe to drop/impute]
    C --> F[Depends on<br/>observed data<br/>Can handle]
    D --> G[Depends on<br/>missing values<br/>Tricky!]
    
    style B fill:#c8e6c9
    style C fill:#fff9c4
    style D fill:#ffcdd2
```


<a id="data-decision-framework"></a>
### 26.1 · Decision Framework

```mermaid
graph TD
    A[Missing Data?] --> B{How much missing?}
    B -->|>50%| C[❌ Drop Column]
    B -->|<5%| D[Maybe Drop Rows]
    B -->|5-50%| E{Why missing?}
    
    E -->|Important Info| F[Create 'is_missing' flag]
    E -->|Just missing| G{Data Type?}
    
    G -->|Numeric| H[Impute:<br/>Mean/Median/Model]
    G -->|Categorical| I[Impute:<br/>Mode/'Missing']
    
    style C fill:#ffcdd2
    style F fill:#c8e6c9
    style H fill:#fff9c4
    style I fill:#fff9c4
```


<a id="data-imputation-strategies"></a>
### 26.2 · Imputation Strategies

**💡 Choosing Imputation Method**

| Method | When to Use | Pros | Cons |
|--------|-------------|------|------|
| **Drop Rows** | <5% missing, plenty of data | Simple, no bias | Loses information |
| **Drop Column** | >50% missing | Remove noise | May lose important feature |
| **Mean** | Normal distribution | Simple | Ignores relationships |
| **Median** | Skewed or outliers | Robust | Ignores relationships |
| **Mode** | Categorical | Simple | May not be best |
| **Forward Fill** | Time series | Logical | Propagates errors |
| **KNN Imputation** | Pattern exists | Uses relationships | Slow, needs scaling |
| **Iterative** | MCAR/MAR | Best accuracy | Complex, slow |


<a id="data-the-missing-indicator"></a>
### 26.3 · The Missing Indicator

**✅ Missing as Information**
```
Sometimes "missing" IS the signal!

Example: Income in job application
- Present: Maybe honest or high income
- Missing: Maybe hiding low income or privacy concern

Solution: Create binary indicator
Feature: 'income_missing' = 1 if missing, 0 otherwise

Now model can learn:
- Income amount (when present)
- Missing pattern (always)
```

---


<a id="data-encoding-categorical-features"></a>
## 27 · ENCODING CATEGORICAL FEATURES

**💙 Why Encode?**
Models need numbers, not text!
"Male/Female" → 0/1
"Red/Green/Blue" → ?


<a id="data-encoding-methods-comparison"></a>
### 27.1 · Encoding Methods Comparison

```mermaid
graph TD
    A[Categorical<br/>Encoding] --> B[Nominal<br/>No Order]
    A --> C[Ordinal<br/>Has Order]
    
    B --> D[One-Hot<br/>Encoding]
    B --> E[Target<br/>Encoding]
    B --> F[Frequency<br/>Encoding]
    
    C --> G[Label<br/>Encoding]
    C --> H[Ordinal<br/>Encoding]
    
    style D fill:#c8e6c9
    style G fill:#fff9c4
    style E fill:#bbdefb
```


<a id="data-label-encoding"></a>
### 27.2 · Label Encoding

```
For ORDINAL data only!

Education:
Low → 0
Medium → 1
High → 2

✅ Good: Preserves order
❌ Bad: Assumes equal spacing
❌ Bad: Don't use for nominal data!

Example BAD usage:
Color: Red→0, Green→1, Blue→2
Model thinks Blue > Green > Red (wrong!)
```


<a id="data-one-hot-encoding"></a>
### 27.3 · One-Hot Encoding

```
For NOMINAL data (no order)

Color:        Red  Green  Blue
Red       →   1    0      0
Green     →   0    1      0
Blue      →   0    0      1

✅ Good: No false ordering
✅ Good: Works with all models
❌ Bad: High dimensionality (k features for k categories)
❌ Bad: Sparse matrix
❌ Bad: Multicollinearity
```

**⚠️ One-Hot Encoding Trap!**
```
High Cardinality Problem:

Country: 195 countries
One-hot → 195 new features!

Zip Code: 43,000 zip codes
One-hot → 43,000 new features! ← Disaster!

Solutions:
1. Group rare categories → "Other"
2. Use Target Encoding
3. Use Embedding (deep learning)
4. Use Frequency Encoding
```


<a id="data-target-encoding"></a>
### 27.4 · Target Encoding

```
Encode based on target mean

City        Average_Price
New York    $500,000    → Encode as 500000
Chicago     $300,000    → Encode as 300000
Houston     $250,000    → Encode as 250000

✅ Good: Handles high cardinality
✅ Good: Captures relationship with target
❌ Bad: Can cause overfitting
❌ Bad: Needs cross-validation encoding
```


<a id="data-frequency-encoding"></a>
### 27.5 · Frequency Encoding

```
Encode by occurrence frequency

Color       Count    Frequency
Red         50       0.50
Blue        30       0.30
Green       20       0.20

Red   → 0.50
Blue  → 0.30
Green → 0.20

✅ Good: Single column
✅ Good: Handles high cardinality
❌ Bad: Different categories can have same frequency
```


<a id="data-encoding-decision-tree"></a>
### 27.6 · Encoding Decision Tree

```mermaid
graph TD
    A[Categorical<br/>Variable] --> B{Has order?}
    B -->|Yes| C[Use Label/Ordinal<br/>Encoding]
    B -->|No| D{How many<br/>categories?}
    
    D -->|<10| E[Use One-Hot<br/>Encoding]
    D -->|10-50| F{Important<br/>feature?}
    D -->|>50| G[Target/Frequency<br/>Encoding]
    
    F -->|Yes| H[Target Encoding<br/>with CV]
    F -->|No| I[Frequency or<br/>group rare]
    
    style C fill:#fff9c4
    style E fill:#c8e6c9
    style H fill:#bbdefb
    style G fill:#bbdefb
```

---


<a id="data-feature-scaling"></a>
## 28 · FEATURE SCALING

**💙 Why Scale Features?**
Different scales = unfair influence!

```
Without Scaling:
Age: 20-80       (range: 60)
Income: 20K-200K (range: 180,000)

Model thinks: Income is 3000x more important!
But actually: Both might be equally important
```


<a id="data-scaling-methods"></a>
### 28.1 · Scaling Methods

```mermaid
graph TD
    A[Feature<br/>Scaling] --> B[Standardization<br/>Z-score]
    A --> C[Normalization<br/>Min-Max]
    A --> D[Robust Scaler]
    A --> E[Log Transform]
    
    B --> F[Mean=0, Std=1<br/>No fixed range<br/>For linear models]
    C --> G[Range: 0 to 1<br/>Fixed bounds<br/>For neural nets]
    D --> H[Uses median, IQR<br/>Robust to outliers<br/>For outlier data]
    E --> I[Handle skewness<br/>For skewed data<br/>For multiplicative]
    
    style B fill:#c8e6c9
    style C fill:#fff9c4
    style D fill:#bbdefb
```


<a id="data-standardization-z-score"></a>
### 28.2 · Standardization (Z-Score)

```
Formula: z = (x - mean) / std

Before:  [10, 20, 30, 40, 50]
Mean: 30, Std: 14.14

After:   [-1.41, -0.71, 0, 0.71, 1.41]
Mean: 0, Std: 1

✅ Good: No fixed range (handles outliers better)
✅ Good: For normal-ish distributions
❌ Bad: Affected by outliers
```


<a id="data-min-max-normalization"></a>
### 28.3 · Min-Max Normalization

```
Formula: x_norm = (x - min) / (max - min)

Before:  [10, 20, 30, 40, 50]
Min: 10, Max: 50

After:   [0, 0.25, 0.50, 0.75, 1.0]
Range: [0, 1]

✅ Good: Fixed range [0,1]
✅ Good: For neural networks
❌ Bad: Very sensitive to outliers!
```


<a id="data-robust-scaler"></a>
### 28.4 · Robust Scaler

```
Formula: x_scaled = (x - median) / IQR

Uses median and IQR instead of mean and std

✅ Good: Robust to outliers
✅ Good: For data with many outliers
❌ Bad: Doesn't bound range
```


<a id="data-which-scaler-to-use"></a>
### 28.5 · Which Scaler to Use?

```mermaid
graph TD
    A[Choose Scaler] --> B{Outliers present?}
    B -->|Yes| C[Robust Scaler]
    B -->|No| D{What algorithm?}
    
    D -->|Neural Network| E[Min-Max<br/>Normalization]
    D -->|Linear/SVM| F[Standardization]
    D -->|Tree-based| G[No Scaling<br/>Needed!]
    
    style C fill:#c8e6c9
    style E fill:#fff9c4
    style F fill:#bbdefb
    style G fill:#ffd700
```

**⚠️ Important Rules**
```
1. FIT on training data, TRANSFORM on train AND test
   ❌ scaler.fit(test_data)  # Wrong! Causes data leakage
   ✅ scaler.fit(train_data)
      scaler.transform(train_data)
      scaler.transform(test_data)

2. Tree-based models DON'T need scaling
   - Decision Trees
   - Random Forest
   - XGBoost
   - LightGBM

3. Distance-based models NEED scaling
   - KNN
   - SVM
   - Neural Networks
   - Linear/Logistic Regression
   - K-Means
```

---


<a id="data-feature-creation"></a>
## 29 · FEATURE CREATION

**💙 The Art of Feature Engineering**


<a id="data-domain-specific-features"></a>
### 29.1 · Domain-Specific Features

```mermaid
graph TD
    A[Domain] --> B[E-commerce]
    A --> C[Finance]
    A --> D[Healthcare]
    A --> E[Social Media]
    
    B --> F[Cart abandonment rate<br/>Time since last purchase<br/>Product view count]
    C --> G[Debt-to-income ratio<br/>Credit utilization<br/>Payment history]
    D --> H[BMI from height/weight<br/>Age-risk interaction<br/>Symptom combinations]
    E --> I[Engagement rate<br/>Follower growth<br/>Peak activity hours]
```


<a id="data-common-feature-engineering-techniques"></a>
### 29.2 · Common Feature Engineering Techniques

**⭐ 1. Mathematical Transformations**
```
Original Features: X, Y

Polynomial:
- X², X³
- Y², Y³
- X×Y (interaction)

Ratios:
- X/Y
- (X-Y)/(X+Y)

Aggregations:
- X + Y
- max(X, Y)
- √(X² + Y²)  # Distance

Example: House price
- sqft_living × sqft_lot = total_space_potential
- price / sqft_living = price_per_sqft
- bedrooms / bathrooms = bed_bath_ratio
```

**⭐ 2. Datetime Features**
```
From: '2024-03-15 14:30:00'

Extract:
✅ Year: 2024
✅ Month: 3 (or 'March')
✅ Day: 15
✅ Day of week: 4 (Friday)
✅ Hour: 14
✅ Minute: 30
✅ Is weekend: 0
✅ Is business hours: 1
✅ Quarter: 1
✅ Week of year: 11
✅ Days since event: calculated
✅ Season: Spring

Cyclical encoding:
Hour 23 and Hour 0 are close!
Use: sin(2π × hour/24), cos(2π × hour/24)
```

**⭐ 3. Text Features**
```
From text: "Machine Learning is Amazing!!!"

Simple:
✅ Character count: 31
✅ Word count: 4
✅ Avg word length: 6.5
✅ Uppercase count: 3
✅ Punctuation count: 3
✅ Has numbers: 0
✅ Special char ratio: 0.097

Advanced:
✅ Sentiment score: 0.8 (positive)
✅ Readability score
✅ TF-IDF vectors
✅ Word embeddings
✅ Named entity count
```

**⭐ 4. Aggregation Features**
```
Group by user, calculate:

Count features:
- Total purchases
- Total logins
- Total clicks

Statistical features:
- Avg purchase amount
- Max transaction
- Std dev of amounts
- Median session time

Time features:
- Days since first purchase
- Days since last activity
- Purchase frequency

Ratio features:
- Conversion rate
- Click-through rate
- Cancellation rate
```


<a id="data-feature-interaction-example"></a>
### 29.3 · Feature Interaction Example

```
Linear model thinks:
Effect of X + Effect of Y = Total Effect

But often:
Effect depends on BOTH X and Y together!

Example: Plant Growth
X = Sunlight hours
Y = Water amount

Wrong: growth = 2×sunlight + 3×water

Right: growth = sunlight × water (interaction!)
- Much sun + much water = Great!
- Much sun + no water = Dead!
- No sun + much water = Dead!
```

---


<a id="data-feature-selection"></a>
## 30 · FEATURE SELECTION

**💙 Why Remove Features?**

```
More features ≠ Better model!

Problems with too many features:
❌ Overfitting
❌ Slow training
❌ Curse of dimensionality
❌ Noisy predictions
❌ Hard to interpret

Goal: Keep signal, remove noise
```


<a id="data-feature-selection-methods"></a>
### 30.1 · Feature Selection Methods

```mermaid
graph TD
    A[Feature<br/>Selection] --> B[Filter Methods]
    A --> C[Wrapper Methods]
    A --> D[Embedded Methods]
    
    B --> E[Correlation<br/>Chi-square<br/>Variance<br/>Fast but naive]
    C --> F[Forward/Backward<br/>RFE<br/>Slow but thorough]
    D --> G[L1 Lasso<br/>Tree importance<br/>Best tradeoff]
    
    style B fill:#fff9c4
    style C fill:#ffcdd2
    style D fill:#c8e6c9
```


<a id="data-filter-methods-fast"></a>
### 30.2 · Filter Methods (Fast)

**✅ Remove Before Training**
```
Low Variance Filter:
Feature hardly changes → Not useful
Example: [1, 1, 1, 1, 1, 2, 1, 1]
Variance ≈ 0 → Remove!

Correlation Filter:
Two features highly correlated → Keep one
Feature A: [1, 2, 3, 4, 5]
Feature B: [2, 4, 6, 8, 10]  # B = 2×A
Correlation = 1.0 → Remove B!

Chi-Square Test:
Feature independent of target → Remove
Use for categorical features

Mutual Information:
Measures dependency with target
Keep high MI features
```


<a id="data-wrapper-methods-slow-but-good"></a>
### 30.3 · Wrapper Methods (Slow but Good)

**💡 Search Through Combinations**
```
Forward Selection:
1. Start with 0 features
2. Add feature that improves model most
3. Repeat until no improvement

Backward Elimination:
1. Start with all features
2. Remove feature that hurts model least
3. Repeat until performance drops

Recursive Feature Elimination (RFE):
1. Train model with all features
2. Remove least important feature
3. Repeat until desired number

⚠️ Warning: Computationally expensive!
1000 features → 2^1000 combinations!
```


<a id="data-embedded-methods-best"></a>
### 30.4 · Embedded Methods (Best)

**✅ Selection During Training**
```
L1 Regularization (Lasso):
Penalty forces some coefficients to exactly 0
Non-zero features = selected features
Fast and effective!

Tree-Based Importance:
Random Forest, XGBoost compute feature importance
Keep top N most important features

Example importance:
Feature A: 0.35  ← Very important
Feature B: 0.28  ← Important
Feature C: 0.18
Feature D: 0.12
Feature E: 0.05  ← Remove these
Feature F: 0.02  ← Remove these
```


<a id="data-feature-selection-decision-guide"></a>
### 30.5 · Feature Selection Decision Guide

```mermaid
graph TD
    A[Choose Method] --> B{Dataset size?}
    B -->|Small<br/><10K rows| C[Wrapper Methods<br/>RFE]
    B -->|Medium<br/>10K-100K| D[Embedded Methods<br/>Tree importance]
    B -->|Large<br/>>100K| E[Filter Methods<br/>Quick selection]
    
    D --> F[Then fine-tune<br/>with wrapper]
    
    style D fill:#c8e6c9
```

---


<a id="data-advanced-techniques"></a>
## 31 · ADVANCED TECHNIQUES

**🔮 Advanced Feature Engineering**


<a id="data-polynomial-features"></a>
### 31.1 · Polynomial Features

```
Create combinations and powers

Original: [x1, x2]

Degree 2: [x1, x2, x1², x1×x2, x2²]

Degree 3: [x1, x2, x1², x1×x2, x2², x1³, x1²×x2, x1×x2², x2³]

✅ Captures non-linear relationships
❌ Exponential feature growth!
```


<a id="data-binning-discretization"></a>
### 31.2 · Binning (Discretization)

```
Convert continuous → categorical

Age: 25 → "Young Adult" (18-35)
Income: $75K → "Middle" ($50K-$100K)

Why?
✅ Handle outliers
✅ Make non-linear relationships linear
✅ Reduce noise
✅ Sometimes better for tree models

Methods:
- Equal width bins
- Equal frequency bins  
- Custom domain bins
```


<a id="data-feature-crosses"></a>
### 31.3 · Feature Crosses

```
Combine categorical features

Location: [Downtown, Suburb, Rural]
Time: [Morning, Afternoon, Evening]

Cross: Location × Time
- Downtown_Morning
- Downtown_Afternoon
- Downtown_Evening
- Suburb_Morning
- ...

Captures interaction patterns!
"Downtown during evening" different from parts
```


<a id="data-target-statistics"></a>
### 31.4 · Target Statistics

```
For each category, calculate:
- Mean of target
- Std of target
- Count of samples
- Percentiles

Example: City → Average house price
City_mean_price
City_std_price
City_count

⚠️ Use cross-validation to avoid overfitting!
```

---
