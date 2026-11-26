# Statistics

*Last updated: 27 November 2026 · Simple explanations, editable processes and detailed topic notes.*

**Contents**

- [01 · Start here](#statistics-start)
- [02 · Follow one complete process](#statistics-worked-process)
- [03 · Statistics](#statistics-statistics)
- [04 · Separate signal, variation, and bias](#practice-separate-signal-variation-and-bias)
- [05 · What statistics is and what questions it answers](#what-statistics-is-and-what-questions-it-answers)
- [06 · Types of statistics: descriptive and inferential](#types-of-statistics-descriptive-and-inferential)
- [07 · Populations, samples, parameters, and statistics](#populations-samples-parameters-and-statistics)
- [08 · Variables, data types, and measurement scales](#variables-data-types-and-measurement-scales)
- [09 · How probability supports statistical inference](#how-probability-supports-statistical-inference)
- [10 · From exploring data to inference, experiments, and decisions](#from-exploring-data-to-inference-experiments-and-decisions)
- [11 · Descriptive Statistics](#descriptive-statistics)
    - [11.1 · Central Tendency](#central-tendency)
        - [11.1.1 · Mean Median Mode](#mean-median-mode)
        - [11.1.2 · Weighted Averages](#weighted-averages)
        - [11.1.3 · When to Use What](#when-to-use-what)
    - [11.2 · Dispersion](#dispersion)
        - [11.2.1 · Range and IQR](#range-and-iqr)
        - [11.2.2 · Variance and Standard Deviation](#variance-and-standard-deviation)
        - [11.2.3 · Coefficient of Variation](#coefficient-of-variation)
        - [11.2.4 · MAD Mean Absolute Deviation](#mad-mean-absolute-deviation)
    - [11.3 · Distribution Shape](#distribution-shape)
        - [11.3.1 · Skewness](#skewness)
        - [11.3.2 · Kurtosis](#kurtosis)
        - [11.3.3 · Symmetry](#symmetry)
    - [11.4 · Summary Statistics](#summary-statistics)
- [12 · Inferential Statistics](#inferential-statistics)
    - [12.1 · Sampling](#sampling)
        - [12.1.1 · Sampling Methods](#sampling-methods)
        - [12.1.2 · Sampling Distributions](#sampling-distributions)
        - [12.1.3 · Central Limit Theorem](#central-limit-theorem)
        - [12.1.4 · Bootstrapping](#bootstrapping)
    - [12.2 · Confidence Intervals](#confidence-intervals)
    - [12.3 · Hypothesis Testing](#hypothesis-testing)
        - [12.3.1 · Fundamentals](#fundamentals)
            - [12.3.1.1 · Null and Alternative](#null-and-alternative)
            - [12.3.1.2 · Type I and II Errors](#type-i-and-ii-errors)
            - [12.3.1.3 · p values](#p-values)
            - [12.3.1.4 · Significance Levels](#significance-levels)
            - [12.3.1.5 · Power Analysis](#power-analysis)
        - [12.3.2 · Parametric Tests](#parametric-tests)
            - [12.3.2.1 · Z Test](#z-test)
            - [12.3.2.2 · T Test](#t-test)
            - [12.3.2.3 · ANOVA](#anova)
            - [12.3.2.4 · F Test](#f-test)
        - [12.3.3 · Non Parametric Tests](#non-parametric-tests)
            - [12.3.3.1 · Chi Square Test](#chi-square-test)
            - [12.3.3.2 · Mann Whitney U Test](#mann-whitney-u-test)
            - [12.3.3.3 · Wilcoxon Signed Rank](#wilcoxon-signed-rank)
            - [12.3.3.4 · Kruskal Wallis](#kruskal-wallis)
            - [12.3.3.5 · Kolmogorov Smirnov](#kolmogorov-smirnov)
        - [12.3.4 · Multiple Testing Correction](#multiple-testing-correction)
    - [12.4 · Correlation and Association](#correlation-and-association)
        - [12.4.1 · Pearson Correlation](#pearson-correlation)
        - [12.4.2 · Spearman Correlation](#spearman-correlation)
        - [12.4.3 · Kendall Tau](#kendall-tau)
        - [12.4.4 · Partial Correlation](#partial-correlation)
    - [12.5 · Bayesian Statistics](#bayesian-statistics)
        - [12.5.1 · Bayesian vs Frequentist](#bayesian-vs-frequentist)
        - [12.5.2 · Prior and Posterior](#prior-and-posterior)
        - [12.5.3 · Bayesian Inference](#bayesian-inference)
        - [12.5.4 · MCMC Methods](#mcmc-methods)
- [13 · Experimental Design](#experimental-design)
    - [13.1 · A B Testing](#a-b-testing)
        - [13.1.1 · Design Principles](#design-principles)
        - [13.1.2 · Sample Size Calculation](#sample-size-calculation)
        - [13.1.3 · Running Experiments](#running-experiments)
        - [13.1.4 · Analysis and Interpretation](#analysis-and-interpretation)
        - [13.1.5 · Common Pitfalls](#common-pitfalls)
        - [13.1.6 · Randomization Units and Interference](#randomization-units-and-interference)
        - [13.1.7 · Sample Ratio Mismatch and Instrumentation Checks](#sample-ratio-mismatch-and-instrumentation-checks)
        - [13.1.8 · Primary Metrics and Guardrails](#primary-metrics-and-guardrails)
        - [13.1.9 · Variance Reduction and CUPED](#variance-reduction-and-cuped)
        - [13.1.10 · Sequential Monitoring and Peeking](#sequential-monitoring-and-peeking)
        - [13.1.11 · Novelty Effects and Long Term Impact](#novelty-effects-and-long-term-impact)
        - [13.1.12 · Experiment Readout and Launch Decision Lab](#experiment-readout-and-launch-decision-lab)
    - [13.2 · Multivariate Testing](#multivariate-testing)
    - [13.3 · Randomized Controlled Trials](#randomized-controlled-trials)
    - [13.4 · Causal Inference](#causal-inference)
        - [13.4.1 · Causation vs Correlation](#causation-vs-correlation)
        - [13.4.2 · Confounding Variables](#confounding-variables)
        - [13.4.3 · Propensity Score Matching](#propensity-score-matching)
        - [13.4.4 · Difference in Differences](#difference-in-differences)
        - [13.4.5 · Potential Outcomes and Estimands](#potential-outcomes-and-estimands)
        - [13.4.6 · Causal Graphs Confounders Mediators and Colliders](#causal-graphs-confounders-mediators-and-colliders)
        - [13.4.7 · Overlap and Identification Assumptions](#overlap-and-identification-assumptions)
        - [13.4.8 · Weighting and Doubly Robust Estimation](#weighting-and-doubly-robust-estimation)
        - [13.4.9 · Parallel Trends Event Studies and Placebo Tests](#parallel-trends-event-studies-and-placebo-tests)
        - [13.4.10 · Instrumental Variables and Regression Discontinuity](#instrumental-variables-and-regression-discontinuity)
        - [13.4.11 · Synthetic Control and Sensitivity Analysis](#synthetic-control-and-sensitivity-analysis)
- [14 · Robust Inference and Applied Modeling](#robust-inference-and-applied-modeling)
    - [14.1 · Effect Sizes and Practical Significance](#effect-sizes-and-practical-significance)
    - [14.2 · Permutation Tests and Robust Summaries](#permutation-tests-and-robust-summaries)
    - [14.3 · Generalized Linear Models and Link Functions](#generalized-linear-models-and-link-functions)
    - [14.4 · Mixed Effects and Hierarchical Models](#mixed-effects-and-hierarchical-models)
    - [14.5 · Bayesian Prior and Posterior Predictive Checks](#bayesian-prior-and-posterior-predictive-checks)
    - [14.6 · Survival Analysis](#survival-analysis)
        - [14.6.1 · Right Censoring and Kaplan Meier](#right-censoring-and-kaplan-meier)
        - [14.6.2 · Cox Models and Proportional Hazards](#cox-models-and-proportional-hazards)
- [15 · Decide whether an apparent conversion lift is actionable](#practical-case)
- [16 · The Language of Data Science](#statistics-the-language-of-data-science)
- [17 · PROBABILITY DISTRIBUTIONS](#statistics-probability-distributions)
    - [17.1 · Normal Distribution (Gaussian)](#statistics-normal-distribution-gaussian)
    - [17.2 · Other Important Distributions](#statistics-other-important-distributions)
- [18 · CENTRAL LIMIT THEOREM](#statistics-central-limit-theorem)
- [19 · HYPOTHESIS TESTING](#statistics-hypothesis-testing)
    - [19.1 · The Process](#statistics-the-process)
- [20 · P-VALUES](#statistics-p-values)
- [21 · CONFIDENCE INTERVALS](#statistics-confidence-intervals)
- [22 · CORRELATION](#statistics-correlation)
- [23 · A/B TESTING](#statistics-ab-testing)
- [24 · OUTLIER DETECTION](#statistics-outlier-detection)
    - [24.1 · Methods to Detect Outliers](#statistics-methods-to-detect-outliers)
- [25 · COMMON STATISTICAL MISTAKES](#statistics-common-statistical-mistakes)
    - [25.1 · Mistake 1: Correlation = Causation](#statistics-mistake-1-correlation--causation)
    - [25.2 · Mistake 2: Confusing p-value](#statistics-mistake-2-confusing-p-value)
    - [25.3 · Mistake 3: Using Mean for Skewed Data](#statistics-mistake-3-using-mean-for-skewed-data)
    - [25.4 · Mistake 4: Cherry-Picking Data](#statistics-mistake-4-cherry-picking-data)
    - [25.5 · Mistake 5: Ignoring Sample Size](#statistics-mistake-5-ignoring-sample-size)
- [26 · STATISTICS INTERVIEW CHECKLIST](#statistics-statistics-interview-checklist)
    - [26.1 · Core Concepts:](#statistics-core-concepts)

<a id="statistics-start"></a>
## 01 · Start here

**Statistics helps us describe data and learn about a population from a sample.** First ask how the data was collected. A large biased sample can still give a misleading result.

![Statistics branches into descriptive and inferential statistics](../../images/curriculum/02-Statistics-and-Data/02-Statistics/001-statistics-vertical-types.png)

| Concept | Simple meaning | Important difference |
|---|---|---|
| Population / sample | Whole group / observed part | A sample may not represent the population |
| Parameter / statistic | Population quantity / sample estimate | An estimate changes across samples |
| Descriptive statistics | Summarize observed data | Does not alone justify population claims |
| Inferential statistics | Estimate or test beyond the observed sample | Needs a sampling/model argument |
| Variance / standard deviation | Average squared spread / spread in original units | State population or sample formula |
| Standard error | Sampling uncertainty of an estimate | Different from spread among individual values |

Mean uses every value and is sensitive to extremes. Median is the middle ordered value. Mode is the most frequent value/category. Report spread and shape with the center; the same mean can hide very different distributions.


<a id="statistics-worked-process"></a>
## 02 · Follow one complete process

**Estimate a support team's average handling time.** Suppose 25 independent observations give a sample mean of 20 minutes and sample standard deviation of 5 minutes. The population standard deviation is unknown.

$$
SE(\bar{x})=\frac{s}{\sqrt{n}}=\frac{5}{\sqrt{25}}=1\text{ minute}
$$

$$
95\%\text{ confidence interval}=\bar{x}\pm t_{0.975,24}SE=20\pm2.064=[17.936,22.064]
$$

**n** = sample size; **x̄** = sample mean; **s** = sample standard deviation; **SE** = standard error; **t** = Student-t critical value with n−1 = 24 degrees of freedom. This exact t procedure assumes an independent normal sample; other sampling designs/distributions need appropriate methods or approximations.

| Question | Interpretation |
|---|---|
| Why an interval? | Another sample could give another mean |
| What does 95% mean? | Over repeated sampling, this procedure covers the fixed population mean 95% of the time under its assumptions |
| Is it where 95% of individual calls fall? | No. That is a different interval |
| Does it fix biased sampling? | No. More precision does not remove bias |
| What if calls are repeated for the same agent? | Account for dependence/clustering rather than treating all calls as independent |

![Skewed observations can produce much less skewed sample means](../../images/curriculum/02-Statistics-and-Data/02-Statistics/002-statistics-clt-sample-means.png)

**The central limit theorem concerns sample averages, not normality of the raw values.** The usual version needs independent, identically distributed observations with finite variance. Required sample size depends on the distribution; “30 always works” is not a rule.

| Decision | Meaning | Check before using it |
|---|---|---|
| p-value | Under the null model, chance of a result at least as extreme by the chosen test statistic | Not the probability that the null is true |
| Type I error | Reject a true null | Choose significance level α before looking at results |
| Type II error | Fail to reject a false null | Power = 1−β depends on effect, variability, design and sample size |
| Effect size | How large the difference/association is | Compare with a practical decision threshold |
| Multiple testing | More opportunities for false discoveries | Plan a suitable correction/error-control method |

**Choosing a test starts with the question and design:** numerical or categorical outcome; paired or independent observations; two or several groups; distribution and dependence. A normality-test result alone cannot choose the right test. Failure to reject is not proof of equality.

Reference: [NIST statistical methods handbook](https://www.itl.nist.gov/div898/handbook/).


<a id="statistics-statistics"></a>
## 03 · Statistics

One document for statistics fundamentals, descriptive statistics, inference, experimentation, and applied models.


<a id="practice-separate-signal-variation-and-bias"></a>
## 04 · Separate signal, variation, and bias

An estimate is like a weather reading from a few stations. More readings help with noise, while poor placement can still skew the answer.


**Describe** → **Estimate** → **Decide**

If conversion rises from 10% to 12%, the change is 2 percentage points or 20% relative. To decide whether it is credible, inspect sample size, assignment unit, interval, and practical effect.


| Situation | What to try |
| --- | --- |
| Skewed distribution with outliers | Report median and IQR beside representative counts. |
| Need an effect of a change | Prefer a valid design over a cosmetic p-value. |
| Many metrics were checked | Adjust the inference or label the results exploratory. |


<a id="what-statistics-is-and-what-questions-it-answers"></a>
## 05 · What statistics is and what questions it answers

![Three different questions from the same orders. Describe: What was the median order yesterday?; Infer: What is the likely population rate?; Decide: Would a checkout change help?.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/003-what-statistics-is-and-what-questions-it-answers.png)

Statistics describes variation, estimates quantities beyond the observed table, and evaluates decisions under uncertainty. Before calculating a conversion rate, specify whose behavior it represents and whether the goal is to describe, predict, or estimate an effect of changing the product.


<a id="types-of-statistics-descriptive-and-inferential"></a>
## 06 · Types of statistics: descriptive and inferential

Descriptive statistics summarize observed values such as the median order size. Inferential statistics use a design and assumptions to estimate uncertainty about a larger population or process. A complete count of yesterday's orders can still be an uncertain forecast of tomorrow's.

![Vertical tree. Descriptive statistics summarize observed records. Inferential statistics branch into estimation and hypothesis testing.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/004-types-of-statistics.png)

Descriptive is a photograph of the orders you have. Inference is an estimate of what the wider market looks like from the part captured in the photograph. Asking for yesterday's observed median is descriptive. Estimating this month's typical price from sampled listings is inferential and requires a credible sampling design.


<a id="populations-samples-parameters-and-statistics"></a>
## 07 · Populations, samples, parameters, and statistics

![Population, observed sample, and the inference each supports.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/005-population-sample-inference.png)

A population defines the target cases, a sample contains measured cases, a parameter is a population quantity, and a statistic is calculated from data. The sample average estimates a population mean only under an appropriate design or model. Convenience sampling may miss the population even with many observations.


<a id="variables-data-types-and-measurement-scales"></a>
## 08 · Variables, data types, and measurement scales

Nominal labels support counts, ordinal levels support order, and quantitative measurements support differences when equal differences have meaning. A ratio scale has a meaningful zero, such as elapsed time. Averaging a category code usually does not describe a real quantity.

![Vertical tree of categorical and quantitative variables, with examples for nominal, ordinal, discrete, continuous, interval, and ratio.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/006-variable-types.png)

**Read the two quantitative distinctions separately.** Discrete versus continuous describes the possible values. Interval versus ratio describes what arithmetic means. Room count is both discrete and ratio-scale. Temperature in °C is usually treated as continuous and interval-scale. A room count of zero means no rooms, while 0 °C is a reference point. Coding cities as 1, 2, and 3 leaves them nominal even though the stored values are integers.


<a id="how-probability-supports-statistical-inference"></a>
## 09 · How probability supports statistical inference

![Binomial probabilities for eight visits at a fixed 25% conversion rate. Different observed counts arise under the same underlying rate.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/007-how-probability-supports-statistical-inference.png)

A probability model describes how the estimator would vary under repeated sampling. This makes standard errors and test reference distributions possible. Dependence, missingness, or unequal selection can change the sampling distribution and invalidate an otherwise correct calculation.

- [What EDA is and how it fits with statistics](../03-EDA/Data.md)


<a id="from-exploring-data-to-inference-experiments-and-decisions"></a>
## 10 · From exploring data to inference, experiments, and decisions

![Keep exploration and confirmation distinct. Explore: Find missing units and suspicious patterns.; Specify: Fix the estimand and plan the comparison.; Decide: Compare uncertainty and practical cost..](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/008-from-exploring-data-to-inference-experiments-and-decisions.png)

Explore missingness, units, and patterns first. Then state the target estimand, design a comparison, quantify uncertainty, and compare the result with a practical threshold. Keep exploratory findings separate from confirmatory tests so searching many patterns does not inflate apparent evidence.


<a id="descriptive-statistics"></a>
## 11 · Descriptive Statistics

![A useful summary has four parts. Count: How many records are represented?; Center: What is typical in these data?; Spread and shape: How variable, skewed, or mixed are they?.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/010-descriptive-statistics.png)

Describe location, spread, shape, and sample size together. Use a plot to check for multiple groups before collapsing them into one average. A dashboard summary works best when a reader knows the unit and population it covers.

**💙 What is Descriptive Statistics?**
Descriptive statistics **summarize** and **describe** your data. The first step in ANY data analysis!

**Measures of Central Tendency**


**✅ Where is the "center" of your data?**

```mermaid
graph TD
    A[Central Tendency] --> B[Mean]
    A --> C[Median]
    A --> D[Mode]
    
    B --> E[Average<br/>Sum/Count<br/>Sensitive to outliers]
    C --> F[Middle value<br/>50th percentile<br/>Robust to outliers]
    D --> G[Most frequent<br/>For categorical<br/>Can have multiple]
    
    style B fill:#c8e6c9
    style C fill:#bbdefb
    style D fill:#fff9c4
```

**✅ Mean (Average)**
```python
import numpy as np
import pandas as pd

data = [10, 20, 30, 40, 50]

## Calculate mean
mean = np.mean(data)  # 30
mean = pd.Series(data).mean()  # 30

## Formula: Sum / Count
mean = sum(data) / len(data)  # 30
```

**✅ Median (Middle Value)**
```python
data = [10, 20, 30, 40, 50]

## Calculate median
median = np.median(data)  # 30 (middle value)
median = pd.Series(data).median()  # 30

## For even number of values, average of middle two
data_even = [10, 20, 30, 40]
median = np.median(data_even)  # 25 (average of 20 and 30)
```

**✅ Mode (Most Frequent)**
```python
from scipy import stats

data = [1, 2, 2, 3, 3, 3, 4]

## Calculate mode
mode = stats.mode(data)  # 3 (appears most often)
mode = pd.Series(data).mode()[0]  # 3
```

**💡 When to Use Which?**

**Use MEAN when:**
- ✅ Data is roughly symmetric (bell-shaped)
- ✅ No extreme outliers
- ✅ Example: Heights, test scores

**Use MEDIAN when:**
- ✅ Data is skewed (not symmetric)
- ✅ Has outliers
- ✅ Example: Income (billionaires skew mean), house prices

**Use MODE when:**
- ✅ Categorical data
- ✅ Want most common value
- ✅ Example: Most popular product, common shoe size

**⚠️ The Outlier Problem**
```python
## Salaries: 4 employees + 1 CEO
salaries = [50000, 55000, 52000, 58000, 10000000]

mean_salary = np.mean(salaries)      # $2,043,000 😱
median_salary = np.median(salaries)  # $55,000 ✓

## Mean is MISLEADING due to CEO's salary!
## Median gives better "typical" salary
```

**Measures of Spread (Variability)**


**💙 How "spread out" is your data?**

```mermaid
graph TD
    A[Measures of Spread] --> B[Range]
    A --> C[IQR]
    A --> D[Variance]
    A --> E[Std Dev]
    
    B --> F[Max - Min<br/>Very sensitive]
    C --> G[Q3 - Q1<br/>Robust]
    D --> H[Avg squared<br/>deviation]
    E --> I[√Variance<br/>Same units as data]
    
    style B fill:#ffccbc
    style C fill:#c8e6c9
    style D fill:#bbdefb
    style E fill:#fff9c4
```

**✅ Range**
```python
data = [10, 20, 30, 40, 50]

data_range = max(data) - min(data)  # 50 - 10 = 40
data_range = np.ptp(data)  # 40 (peak-to-peak)
```

**✅ Variance**
```python
data = [10, 20, 30, 40, 50]

## Variance: Average of squared differences from mean
variance = np.var(data)  # 200
variance = pd.Series(data).var()  # 250 (sample variance)

## Formula:
## 1. Calculate mean: 30
## 2. Subtract mean from each: [-20, -10, 0, 10, 20]
## 3. Square each: [400, 100, 0, 100, 400]
## 4. Average: 200
```

**✅ Standard Deviation (Most Important!)**
```python
data = [10, 20, 30, 40, 50]

## Standard deviation: Square root of variance
std = np.std(data)  # 14.14
std = pd.Series(data).std()  # 15.81 (sample std)

## Interpretation: 
## "On average, values are 14.14 units away from the mean"
```

**💡 The 68-95-99.7 Rule (Normal Distribution)**
```
For normal distributions:

68% of data within 1 standard deviation of mean
95% within 2 standard deviations
99.7% within 3 standard deviations

Example: Mean = 100, Std = 15
68% of data between 85-115
95% between 70-130
99.7% between 55-145
```

**✅ Interquartile Range (IQR)**
```python
data = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

## Quartiles divide data into 4 equal parts
Q1 = np.percentile(data, 25)  # 3.25 (25th percentile)
Q2 = np.percentile(data, 50)  # 5.5 (median)
Q3 = np.percentile(data, 75)  # 7.75 (75th percentile)

## IQR = Q3 - Q1
IQR = Q3 - Q1  # 7.75 - 3.25 = 4.5

## IQR is robust to outliers!
```

**💎 Interview Question: Variance vs Standard Deviation**

**Q: Why use standard deviation instead of variance?**

**Perfect Answer:**
"Standard deviation is preferred because it's in the **same units** as the original data, making it easier to interpret.

For example:
- Heights: Mean = 170 cm, Variance = 100 cm², Std = 10 cm
- Std (10 cm) is interpretable: 'heights vary by about 10 cm'
- Variance (100 cm²) is harder to understand

However, variance is useful in:
- Mathematical formulas (easier to work with)
- Sum of variances (can add them)
- Theoretical statistics"

---


<a id="central-tendency"></a>
### 11.1 · Central Tendency

![Select a center based on the question. Mean: Best constant for squared loss.; Median: Best constant for absolute loss.; Mode: Most frequent observed value or category..](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/011-central-tendency.png)

A center is a representative value for a purpose. The mean minimizes summed squared errors and the median minimizes summed absolute errors. If the operational question is the most common product category, the mode gives a more direct answer than either.

If someone needs a total, the mean links directly to it. If they need a typical observation in skewed data, start with the median and a spread measure. If they need the most frequent category, show the mode or the frequency table.


<a id="mean-median-mode"></a>
#### 11.1.1 · Mean Median Mode

For 10, 11, 12, 12, 100, the mean is 29 and the median and mode are 12. The mean responds to a large value and is useful in total-cost arithmetic. The median better represents a typical order when purchases are skewed, and a mode can be nonunique.

![Stacked dots contrast samples with and without a large observation. The mean moves from 12 to 29 while the median and mode stay at 12.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/012-mean-median-mode-outlier.png)

With 10, 11, 12, 12, and 15, the mean, median, and mode are all 12. Swap 15 for 100 and the mean becomes (10 + 11 + 12 + 12 + 100)/5 = 29. The middle ordered observation is still 12, and 12 still occurs twice. For budgeting, 29 × 5 gives the actual total. For the typical observation, 12 better represents where most points are.


<a id="weighted-averages"></a>
#### 11.1.2 · Weighted Averages

Multiply each value by its weight and divide the sum by total weight. Suppose one campaign gets 10 conversions in 100 visits and another gets 3 in 10. Pool successes and exposures for the per-visit rate, 13/110 ≈ 11.8%. Give each campaign equal weight to answer a different question: the average of 10% and 30% is 20%.

![Bar chart comparing individual conversion rates of 10% and 30%, the pooled visitor rate of 11.8%, and the equal-campaign average of 20%.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/013-weighted-average.png)

**Pick the unit before the weight.** If the question is what share of visitors converted, each visit gets equal weight and larger campaigns contribute more. If the question is the average campaign rate, each campaign gets equal weight. Both calculations can be correct for different questions.


<a id="when-to-use-what"></a>
#### 11.1.3 · When to Use What

![Pick the summary that serves the decision. Budget total costs: Use a mean and sample size.; Describe typical skewed orders: Use a median and IQR.; Stock the most popular size: Use category frequencies or mode..](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/014-when-to-use-what.png)

Report the mean when total or expected cost is important, median and IQR when describing a skewed typical case, and a mode or frequency table for categories. Add the sample size. Changing a summary changes which patterns the business sees.


<a id="dispersion"></a>
### 11.2 · Dispersion

Dispersion measures differences around a center. Compare two services with the same average latency using a standard deviation and high quantiles. An average can stay stable when a small share of users experience much slower responses.

![Two rows of response times centered on 50 ms, one tightly packed and one widely dispersed.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/015-dispersion-same-center.png)

Two buses can have the same average wait. One arrives close to schedule, while the other often arrives very early or very late. The average tells you the center. Spread tells you how much to expect each trip to differ.


<a id="range-and-iqr"></a>
#### 11.2.1 · Range and IQR

The range is maximum minus minimum and responds to every extreme. The IQR, Q3 − Q1, measures the width of the middle half. Use the IQR for robust summaries and the range when extremes are meaningful, with quantile conventions and sample size documented.

![Five-number summary showing a 20-unit IQR from Q1 to Q3 and a 55-unit full range from the minimum to maximum.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/016-range-and-iqr.png)

Use the **IQR** when one unusual value would make the full range unstable. Use the **range** when the minimum or maximum matters directly, such as a capacity ceiling. This diagram uses min-to-max lines to illustrate the full range. Conventional Tukey boxplots often place whiskers at the last values inside the 1.5 × IQR fences and plot values beyond them separately.


<a id="variance-and-standard-deviation"></a>
#### 11.2.2 · Variance and Standard Deviation

Variance averages squared deviations and standard deviation is the square root in original units. The familiar sample variance divides by n−1 to estimate the population variance without bias under independent identically distributed sampling. Use the correct convention for the target quantity.

![Signed deviations for observations 2, 4, and 6 around a mean of 4, with squared deviations written beside the bars.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/017-standard-deviation-from-deviations.png)

> **Math.** For sample values 2, 4, and 6, deviations from 4 are −2, 0, and 2. They cancel when added, so square them to measure dispersion. The sample variance is (4 + 0 + 4)/(3 − 1) = 4. The sample standard deviation is √4 = 2, back in the original units.


<a id="coefficient-of-variation"></a>
#### 11.2.3 · Coefficient of Variation

![Service B has larger SD, 15 versus 10 ms, but lower relative spread, 5% versus 10%.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/018-coefficient-of-variation.png)

The coefficient of variation divides standard deviation by the mean. Use it to compare relative spread for positive ratio-scale quantities with means safely above zero. Small or negative means can turn the ratio into a difficult-to-interpret statistic.

A service with mean 100 ms and SD 10 ms has CV = 10%. Another with mean 300 ms and SD 15 ms has CV = 5%. The second has more absolute variation but less relative variation. Use the first comparison for a fixed millisecond budget and the second for variability relative to typical speed.


<a id="mad-mean-absolute-deviation"></a>
#### 11.2.4 · MAD Mean Absolute Deviation

![Absolute distances from median 12 are 2, 1, 0, 0, and 88. The mean distance is 18.2 and median distance is 1.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/019-mad-mean-absolute-deviation.png)

Specify center and aggregation when using the abbreviation MAD. Mean absolute deviation averages absolute distances from a center, while median absolute deviation from the median is a different robust statistic. For an outlier-resistant scale use the median version explicitly.

**Compare the effect of one extreme.** For 10, 11, 12, 12, and 100, the median is 12. Absolute distances from the median are 2, 1, 0, 0, and 88. Their mean is 18.2, while their median is 1. The spread summary changes when you choose how to aggregate the distances.


<a id="distribution-shape"></a>
### 11.3 · Distribution Shape

Shape describes asymmetry, tails, gaps, and the number of modes. A bimodal latency histogram can reveal two serving paths. Confirm that a histogram's bins or a density estimate's bandwidth did not create the apparent pattern.

![Six density panels: symmetric bell, right-skewed, left-skewed, uniform, bimodal, and heavy-tailed.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/020-distribution-shape-gallery.png)

Read the plot in this order: **center → number of peaks → side with the long tail → extreme observations**. A uniform density is symmetric without being bell-shaped. A bimodal density can also be symmetric. Check shape before comparing averages or picking a test.


<a id="skewness"></a>
#### 11.3.1 · Skewness

![Mirrored skewed density curves. The long tail determines whether skew is left or right.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/021-skewness.png)

Positive skew usually signals a long right tail, as with large but infrequent orders. A moment-based skewness estimate can be unstable in a small sample. Pair it with quantiles and a histogram rather than interpreting the sign in isolation.

The shape gallery names skew by the **direction of the long tail**. Many small orders plus a few very large ones skew right. Many scores close to 100 plus a few very low scores skew left. Mean and median can help describe a common pattern, but their ordering alone is insufficient to diagnose skew.


<a id="kurtosis"></a>
#### 11.3.2 · Kurtosis

Kurtosis is the standardized fourth moment and responds strongly to tails and extreme observations. Excess kurtosis subtracts 3 for the normal reference. Avoid treating it as a universal measure of how pointed the central peak appears.

![Log-density comparison of a unit standard deviation normal curve and a rescaled t distribution with heavier far tails.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/022-tail-weight-kurtosis.png)

The log scale makes rare far-tail differences visible. Both curves are scaled to the same SD, but the red curve puts more density far from the center. The t distribution with three degrees of freedom has finite variance but no finite fourth moment. This is a tail illustration, so the plot does not assign it a finite kurtosis.


<a id="symmetry"></a>
#### 11.3.3 · Symmetry

![A bell curve and a two-peaked density can both be symmetric about zero.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/023-symmetry.png)

A symmetric distribution has matching behavior around its center in opposite directions. Mean and median may coincide in some asymmetric samples, so equality alone does not establish symmetry. Reflect the histogram or inspect matched quantiles.


<a id="summary-statistics"></a>
### 11.4 · Summary Statistics

![A summary distinguishes observed and missing. Segment A: 100 rows • 8 missing • 92 measured; Center and spread: Median 24 • IQR 18–31; Check before comparing: Use the same units and eligibility rules..](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/024-summary-statistics.png)

Create a summary for each relevant segment with row count, missing count, center, spread, and extreme quantiles. Reconcile totals across groups. Use raw values and a plot alongside a table so coding errors cannot hide behind plausible aggregates.


<a id="inferential-statistics"></a>
## 12 · Inferential Statistics

![How evidence supports a population claim. Choose a target: Name the population and quantity.; Use a credible design: Model how the sample came to be.; Quantify uncertainty: Report an estimate and its limitations..](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/025-inferential-statistics.png)

Inferential methods estimate a population quantity or compare explanations while accounting for sampling variation. Identify which observations could have been sampled and what would change over repeated draws. Reliable inference needs design assumptions beyond a calculation.


<a id="sampling"></a>
### 12.1 · Sampling

![A useful sampling frame covers the target. Target population: All visitors to the store.; Available frame: Visitors who reach checkout.; What is missed?: Those who leave before checkout..](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/026-sampling.png)

Sample from a frame that represents the target population. For instance, a checkout survey excludes users who left before checkout. Keep sampling design separate from resampling techniques used to approximate statistical uncertainty after observing data.


<a id="sampling-methods"></a>
#### 12.1.1 · Sampling Methods

Simple random sampling gives units equal inclusion chances, stratified sampling deliberately covers defined groups, and cluster sampling selects groups to reduce collection costs. Analyse using appropriate weights and dependence. Cluster samples often contain fewer independent units than the total row count suggests.

![Vertical tree comparing simple random, stratified, cluster, and convenience sampling.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/027-sampling-designs.png)

Sample across each neighbourhood if you need a usable comparison for small neighbourhoods. Sample whole buildings if it costs less to collect several listings at one site, but account for similarities within a building. Increasing the count in one convenient area does little for coverage elsewhere.


<a id="sampling-distributions"></a>
#### 12.1.2 · Sampling Distributions

![Same horizontal scale for individual observations and the averages of 16, showing much narrower spread for the averages.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/028-sampling-distributions.png)

The sampling distribution describes an estimator over repeated samples. It is different from the distribution of observations. An order amount can be widely dispersed while the average of thousands of independent orders is much more stable.


<a id="central-limit-theorem"></a>
#### 12.1.3 · Central Limit Theorem

For independent identically distributed observations with finite variance, the standardized sample mean approaches normal as n grows. The standard error is approximately s/√n. Strong clustering or heavy tails can make a nominally large sample insufficient.

![Simulated distributions of standardized means from a skewed population for sample sizes 1, 5, and 40, with a dashed normal reference.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/029-central-limit-theorem.png)

One customer's order can be unusually expensive. An average of 40 orders blends many independent deviations. Across repeated samples those averages behave more predictably. The original orders stay skewed.

If the population SD is 10, the standard error of the mean is 10/√25 = 2 for 25 independent observations, and 10/√100 = 1 for 100. Four times as many independent observations halves the standard error. The figure standardizes each mean by its own standard error to show the change in **shape** rather than width.


<a id="bootstrapping"></a>
#### 12.1.4 · Bootstrapping

Resample observed units with replacement and recalculate the estimator to approximate its sampling variability. Resample pairs, clusters, or time blocks when the design requires that structure. A tiny sample or an estimator driven by extreme tails can give unreliable bootstrap intervals. [NIST bootstrap reference](https://www.itl.nist.gov/div898/handbook/eda/section3/bootplot.htm)

![Histogram of 5,000 bootstrap means from one small sample, with the observed mean and the two percentile cutoffs.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/030-bootstrap-distribution.png)

For a sample of ten rows, draw ten rows **with replacement**, compute a mean, and repeat. One row can appear several times in a draw and another may be absent. If observations share properties or follow time order, use a resampling scheme that respects that design. A bootstrap describes uncertainty under the observed sample and design. It cannot recover groups that were never sampled.


<a id="confidence-intervals"></a>
### 12.2 · Confidence Intervals

A 95% confidence procedure covers the fixed target in 95% of repeated samples under its assumptions. Report the point estimate, interval, design, and units. A wide interval requires caution even if the point estimate looks large. A probability statement about a particular parameter value requires a different interpretation.

With 25 independent observations, a sample mean of 24 and sample standard deviation of 5 give a standard error of 1. Under the usual one-sample t assumptions, the 95% critical value with 24 degrees of freedom is about 2.064. The interval is about [21.94, 26.06]. The coverage statement belongs to the interval-building procedure under its assumptions.

$$
\bar x \;\pm\;t_{0.975,24}\frac{s}{\sqrt{n}}
=24\;\pm\;2.064\frac{5}{\sqrt{25}}.
$$

If these observations are repeated rentals from a few buildings, the independence assumption is questionable. Use a design or uncertainty calculation that respects the building-level dependence.

![Repeated confidence intervals around sample estimates. Green spans contain the same fixed reference mean, and red spans miss it.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/031-repeated-confidence-intervals.png)

Each horizontal line comes from a separate sample. The marked mean stays fixed. One illustrative miss is included so the distinction is visible. The figure demonstrates **what coverage looks like**, not a re-estimate of the procedure's 95% coverage rate.

**Worked process — A confidence interval combines sample variation and a reference distribution**

![A confidence interval combines sample variation and a reference distribution. Sample=(1,2,3); n=3; mean=2; sample SD=1. SE=1/√3=.577350. t(.975,2)=4.302653. Margin=2.484138. Interval=(-0.484138,4.484138). The small sample creates a wide interval despite simple observed values.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/099-confidence-intervals-worked-calculation.png)

Sample=[1,2,3]; n=3; mean=2; sample SD=1.

Specify a sampling model and estimate the mean’s standard error. With unknown variance and a normal iid sample, use a Student t reference with n−1 degrees of freedom.

SE=1/√3=.577350. t(.975,2)=4.302653. Margin=2.484138.

Interval=[-0.484138,4.484138]. The small sample creates a wide interval despite simple observed values.

**When this helps.** Interpret the interval through the sampling procedure and check independence and model assumptions.

**Check before applying.** The interval does not assign a frequentist probability to the fixed parameter. Dependent rows need a different uncertainty calculation.


<a id="hypothesis-testing"></a>
### 12.3 · Hypothesis Testing

State a null model, statistic, alternative, and significance rule before comparing the data. Tests assess compatibility with a specified null. Report the estimated difference and uncertainty so a statistically detectable change can be compared with the decision threshold.

![Vertical decision tree for Z, t, ANOVA, F, chi-square, Mann Whitney, Wilcoxon, Kruskal Wallis, and Kolmogorov Smirnov, grouped by outcome and design.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/032-hypothesis-test-selector.png)

**Choose the design before the test.** Write down the outcome type, which cases are independent or paired, how many groups there are, and the effect you want to detect. A skewed histogram does not automatically mean you should replace a mean comparison with a rank test. Ranks generally answer a different question about ordering or distributions.

| Question | Candidate test | Pause if |
| --- | --- | --- |
| One mean, or two independent group means, with uncertainty estimated from the sample? | One-sample t or Welch t | Rows repeat by user or have another dependence structure |
| Did the same people change on average? | Paired t on each person's difference | The pair matching is unreliable, or a few differences dominate a very small sample |
| Do several independent group means differ? | One-way ANOVA, or a variance-robust version when warranted | You need to identify exactly which groups differ without planned follow-ups |
| Do two categorical variables appear associated? | Chi-square independence | Expected counts are sparse, or several rows come from the same unit |
| Are independent observations in one group typically ranked above another? | Mann–Whitney U | Your question is a difference in means or the rows are paired |
| Did paired outcomes shift by a roughly symmetric distribution of differences? | Wilcoxon signed-rank | Differences are very asymmetric, many are zero, or signs alone are the relevant evidence |
| Do three or more independent groups differ in pooled ranks? | Kruskal–Wallis | Samples are repeated on the same people, or you want a specific mean contrast |
| Do independent groups differ anywhere in their continuous distributions? | Two-sample Kolmogorov–Smirnov | Ties or discrete data invalidate the usual continuous reference |


<a id="fundamentals"></a>
#### 12.3.1 · Fundamentals

![Build the test before reading the outcome. Specify H₀ and H₁: Define the claim and direction.; Select a statistic: Match the unit, pairing, and outcome.; Report evidence: Give effect, uncertainty, and test result..](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/033-fundamentals.png)

Choose a comparison matching your design, such as paired changes for repeated measurements on the same people. Rejecting a null can indicate a signal under the model, while failure to reject can reflect noisy or insufficient data. An equivalence test is designed for claims of practical similarity.


<a id="null-and-alternative"></a>
##### 12.3.1.1 · Null and Alternative

![Prespecify what a departure means. Reference H₀: New and old mean times are equal.; Two-sided H₁: Times differ in either direction.; One-sided H₁: New time is lower; commit before data..](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/034-null-and-alternative.png)

The null sets the reference condition, such as no mean difference. The alternative describes a direction or any meaningful deviation the test is designed to catch. Choose one-sided testing in advance when only one direction can support the claim.


<a id="type-i-and-ii-errors"></a>
##### 12.3.1.2 · Type I and II Errors

Type I is rejecting a true null, with probability controlled by α under the procedure. Type II is failing to reject under a specified alternative, with probability β. Power is 1 − β. Both errors matter when planning sample size and practical thresholds.

![Smoke alarm decision matrix. False alert is Type I. A real fire with no alert is Type II.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/035-type-i-and-ii-errors.png)

Set H₀ to **no fire**. Burnt toast makes a sensitive detector sound even though there is no fire. That's **Type I**, a false alarm. A real fire starts and a less sensitive detector stays quiet. That's **Type II**, a missed signal. When there is a particular real fire, the chance of catching it is power.

Moving the alarm threshold affects both errors. With the same data and test design, a stricter threshold generally reduces false alarms and can increase misses for a fixed real effect. Collecting more informative evidence can improve detection while holding the false-alarm rate fixed.


<a id="p-values"></a>
##### 12.3.1.3 · p values

A p-value is the probability under the null and assumptions of a statistic as extreme as or more extreme than observed in the specified direction or directions. It cannot give the probability that the null is true. Multiple unreported analyses and selective stopping break the usual interpretation.

![Fair-coin probability bars for ten flips, with the equally or more extreme outcomes 0, 1, 9, and 10 heads shaded.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/036-p-value-coin-tails.png)

A friend says their coin is fair. You decide in advance to test for bias in **either direction**, flip it ten times, and get nine heads. If the coin really is fair, outcomes at least as far from five heads are 0, 1, 9, or 10. Those tails add to 22/1,024 ≈ **0.0215**. If your preset α is 0.05, reject the fair-coin null under the test. This does not make the chance the coin is fair 2.15%.

For scale, 9/10 is the observed estimate of the head rate. The p-value measures compatibility with a specified null and design. Neither the effect estimate nor its practical importance can be recovered from the p-value alone. [American Statistical Association guidance](https://www.amstat.org/asa/files/pdfs/P-ValueStatement.pdf)

**Worked process — A p-value compares the observed statistic with a null reference**

![A p-value compares the observed statistic with a null reference. Under a fair coin null, observe 16 heads in 20 independent flips. P(X≥16)=0.00590897. Symmetry gives two-sided p=2×that=0.01181793. At a prechosen .05 level this result falls in the rejection region. Report the actual observed proportion .8 and the sample size as well.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/100-p-values-worked-calculation.png)

Under a fair coin null, observe 16 heads in 20 independent flips.

Choose the tail definition before reading the result. For this symmetric two-sided binomial test, include outcomes at least as imbalanced as 16 heads.

P(X≥16)=0.00590897. Symmetry gives two-sided p=2×that=0.01181793.

At a prechosen .05 level this result falls in the rejection region. Report the actual observed proportion .8 and the sample size as well.

**When this helps.** Use the null reference matched to the design, then separate statistical compatibility from effect size and decision cost.

**Check before applying.** This calculation assumes independent fair flips under the null and a specified two-sided tail rule. The p-value is not a probability that the null is true.


<a id="significance-levels"></a>
##### 12.3.1.4 · Significance Levels

![Nested two-sided normal rejection regions for alpha 0.05 and 0.01.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/037-significance-levels.png)

Choose α before seeing results to bound false rejection for a valid test. More stringent levels can require larger samples at the same power. For a family of comparisons, decide whether the target is familywise error, false discovery rate, or another guarantee.


<a id="power-analysis"></a>
##### 12.3.1.5 · Power Analysis

Start with baseline variation or conversion, minimum effect worth detecting, target power, significance level, and independent sample units. Smaller meaningful effects need more observations, and clustering can increase the required count. Planning with a range of plausible inputs is more useful than post-hoc power calculated from the observed effect.

![A one-sided example with overlapping null and alternative distributions. The false-alarm tail is alpha, and the alternative area below the cutoff is beta.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/038-significance-and-power.png)

The chart assumes one specified effect. **Power = 1 − β** is conditional on that effect and the design. The same study can have high power for a large change and low power for a small one. Choose the smallest effect that would change your decision, then plan sample size around it.


<a id="parametric-tests"></a>
#### 12.3.2 · Parametric Tests

![Parametric tests rely on a reference model. Mean with suitable SE: z or t reference, selected by design.; Several group means: ANOVA compares explained and residual variation.; Variability or model comparison: F statistic with appropriate degrees of freedom..](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/039-parametric-tests.png)

Parametric tests use a distributional model or model-based approximation for statistics and standard errors. Pair the method with the quantity of interest and verify assumptions about independence, sampling, and spread. Small-sample conditions usually require more care than large-sample comparisons.


<a id="z-test"></a>
##### 12.3.2.1 · Z Test

A z-test standardizes an estimate using a known or reliably approximated standard error and uses a standard normal reference. A one-sample mean uses known population standard deviation in the textbook setting. Large-sample proportion tests need suitable counts and a valid variance estimate.

![Standard normal and t with five degrees of freedom, showing the heavier t tails in small samples.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/040-z-and-t-reference-curves.png)

For a textbook mean example, if H₀ sets the mean to 20, the population SD is known to be 6, n = 36, and the sample mean is 22, then z = (22 − 20)/(6/√36) = 2. Use a suitable normal approximation for large-sample proportions. If population SD is unknown and must be estimated from a small sample, use the appropriate t procedure instead. The t curve approaches the normal curve as degrees of freedom increase.


<a id="t-test"></a>
##### 12.3.2.2 · T Test

Use a t-test for a mean under appropriate small-sample conditions or large-sample approximation. Welch's version allows unequal variances for independent groups. A paired t-test applies to within-pair differences. Repeated rows from each user do not become independent because the software accepts them.

![Spaghetti plot connects before and after measurements on the same five people.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/041-paired-t-test.png)

In the paired illustration the after-minus-before changes are −1, −2, 0, −3, and −1, so the mean change is −1.4 minutes. A paired t-test analyzes those five changes. Comparing the two columns as if they came from unrelated people discards the pairing. For independent groups with unknown and potentially unequal spreads, use Welch's variant when its sampling assumptions fit. [NIST t-test reference](https://www.itl.nist.gov/div898/software/dataplot/refman1/auxillar/t_test.htm)


<a id="anova"></a>
##### 12.3.2.3 · ANOVA

One-way ANOVA compares variation between group means to residual variation. A significant omnibus test says some means differ under the model and does not locate the groups. Use planned contrasts or adjusted follow-up comparisons. Classical assumptions and example calculations appear in the [NIST ANOVA reference](https://itl.nist.gov/div898/handbook/prc/section4/prc43.htm).

![Three groups of observations with short lines for group means and a dashed line marking the grand mean.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/042-anova-between-and-within.png)

Compare the separation of the group means with their within-group variation. Designs A and B partly overlap in the illustration, while C has higher scores. An omnibus ANOVA tests the all-means-equal null. A reported difference between A and C still needs a planned contrast or an adjusted follow-up.


<a id="f-test"></a>
##### 12.3.2.4 · F Test

The F statistic compares a ratio of scaled variability estimates or nested-model fit improvements. Its reference distribution relies on degrees of freedom and assumptions. A classical test comparing two variances is sensitive to nonnormal data, so use a more robust design when tails are a concern.

![Example F distribution with nine numerator and denominator degrees of freedom and a shaded upper 5 percent rejection tail.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/043-f-test-reference.png)

For two independent normal samples with ten observations each, a sample variance ratio of 4 is compared with F(9,9) for a prespecified upper-tail test. An ANOVA F statistic also compares scaled variation, but its numerator and denominator are defined by the model. The right reference depends on the tested question and degrees of freedom.


<a id="non-parametric-tests"></a>
#### 12.3.3 · Non Parametric Tests

![Rank and distribution tests answer different questions. Independent ranks: Mann–Whitney U or Kruskal–Wallis.; Paired ranks: Wilcoxon signed-rank uses paired differences.; Distribution gap: KS compares empirical CDFs..](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/044-non-parametric-tests.png)

Rank, sign, count, and permutation methods avoid some parametric distribution assumptions. They still require conditions such as exchangeability or independence. Their estimands can differ from a difference in mean, so avoid treating every alternative as a drop-in substitute.


<a id="chi-square-test"></a>
##### 12.3.3.1 · Chi Square Test

Chi-square tests compare observed counts with expected counts, such as whether device and conversion are associated. Adequate expected counts support the asymptotic reference. Use an appropriate exact or permutation method for sparse tables and handle clustered observations separately.

![Side-by-side observed and expected conversion counts for desktop and mobile users under independence.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/045-chi-square-observed-expected.png)

With 100 desktop and 100 mobile visits and 40 total conversions, independence gives 20 expected conversions per device. The observed counts are 30 and 10. Each cell contributes (observed − expected)²/expected, giving a total statistic of 12.5 in the example. Check expected counts before relying on the approximation. [NIST independence-test reference](https://www.itl.nist.gov/div898/software/dataplot/refman1/auxillar/chistest.htm)


<a id="mann-whitney-u-test"></a>
##### 12.3.3.2 · Mann Whitney U Test

Mann–Whitney compares ranks between independent groups and can measure the tendency for a random value from one group to exceed a value from the other. Calling it a median test requires additional shape or shift assumptions.

![Eight ordered pooled ranks labeled by group to show how observations are interleaved.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/046-mann-whitney-ranks.png)

If high ranks consistently belong to one group, the data show a directional ordering. In the evenly interleaved illustration the U value is 8 for either group, the center of its possible range for four versus four. Use it for independent observations and a rank-based question. A difference in spread can matter to the result even when medians coincide.


<a id="wilcoxon-signed-rank"></a>
##### 12.3.3.3 · Wilcoxon Signed Rank

Rank absolute nonzero paired differences and examine their signs. It is useful for paired shifts under suitable symmetry assumptions about the differences. Use a sign test or a design-specific method when those assumptions are unreasonable.

![Bars show negative and positive signed ranks of five paired differences.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/047-wilcoxon-signed-ranks.png)

For differences −1, +2, −3, +4, and +5, the positive ranks sum to 2 + 4 + 5 = 11 and the negative rank magnitudes sum to 1 + 3 = 4. This illustrates the calculation, not a claim of a significant change. Match pairs correctly and decide how to handle ties or zero differences.


<a id="kruskal-wallis"></a>
##### 12.3.3.4 · Kruskal Wallis

Rank observations jointly and test for distributional differences among independent groups. Under comparable shapes it can reflect shifts in location. A significant result needs follow-up comparisons or descriptive plots to determine which groups differ.

![Pooled ranks displayed by three groups, with Group C holding many of the highest ranks.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/048-kruskal-wallis-pooled-ranks.png)

Pooling ranks leaves group A near the lower end and group C near the upper end in this example. The overall test asks whether the group rank patterns are compatible. Use descriptive plots and adjusted pairwise comparisons to locate a difference. If observations are repeated on each person, select a repeated-measures method instead.


<a id="kolmogorov-smirnov"></a>
##### 12.3.3.5 · Kolmogorov Smirnov

The KS statistic is the largest vertical difference between cumulative distributions. Use it to detect location or shape differences between independent samples with appropriate reference calculations. Tied or discrete observations and parameters estimated from data change the usual null treatment.

![Two empirical cumulative step functions with a double arrow marking their largest vertical separation.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/049-ks-empirical-cdf-gap.png)

At one value, 4 of 8 observations in A and 1 of 8 in B have reached or fallen below that value. The vertical gap there is 3/8. KS finds the maximum such gap. Use the plot to see where the difference occurs, and check whether the standard test reference applies to the data.


<a id="multiple-testing-correction"></a>
#### 12.3.4 · Multiple Testing Correction

Bonferroni or Holm control the chance of any false rejection in a defined family. Benjamini–Hochberg controls false discovery rate under suitable dependence conditions. Decide the family before inspecting results and keep exploratory discoveries clearly labeled.

![Curve of the probability of at least one false rejection as the number of independent true-null tests increases.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/050-multiple-testing-false-alarms.png)

With 20 independent true-null tests at α = 0.05, the chance of at least one false rejection is 1 − 0.95²⁰ ≈ 64%. Dependence changes that exact number. A Bonferroni per-test cutoff of 0.05/20 = 0.0025 controls the familywise probability at no more than 5%, even without independence, for valid individual tests.


<a id="correlation-and-association"></a>
### 12.4 · Correlation and Association

Association summarizes how variables move together. Choose the measure according to the expected relationship, plot the data, and check subgroups. Aggregating across groups or relying on one extreme row can create a misleading association.

![Three scatterplots show a linear pattern, a monotone curve, and a U-shaped relationship, with guidance on the useful correlation summaries.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/051-correlation-shapes.png)

Try Pearson when a linear relation is the question and use ranks when ordering along a monotone curve matters. Neither coefficient alone describes a U-shape. Start with a scatterplot and compare relevant subgroups before publishing a single number.


<a id="pearson-correlation"></a>
#### 12.4.1 · Pearson Correlation

![Strong linear association has high Pearson correlation, but a perfect U-shaped relation can have zero Pearson correlation.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/052-pearson-correlation.png)

Pearson correlation standardizes linear covariance. A strongly curved relationship can have near-zero Pearson correlation. Check both variable scales and outliers before comparing groups.


<a id="spearman-correlation"></a>
#### 12.4.2 · Spearman Correlation

![A strongly curved increasing relation converts to a straight line when both variables become ranks.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/053-spearman-correlation.png)

Spearman correlates ranks and is useful for monotone relationships where doubling a value is not meaningful. Ties reduce ranking resolution. A monotone association can still arise from a shared cause and should not be read as an effect.


<a id="kendall-tau"></a>
#### 12.4.3 · Kendall Tau

![Kendall compares the ordering of pairs. Concordant: The higher-ranked item on x is also higher on y.; Discordant: Order on x is reversed on y.; Ties: Use a variant that accounts for tied ranks..](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/054-kendall-tau.png)

Kendall's tau compares concordant and discordant ordered pairs, with common variants adjusting for ties. It provides a pair-order interpretation and suits ordinal data. State the variant when reporting data with many equal values.


<a id="partial-correlation"></a>
#### 12.4.4 · Partial Correlation

![A common linear driver creates a strong raw correlation. The residual correlation after removing it is far smaller.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/055-partial-correlation.png)

A linear partial correlation measures association after linearly removing selected variables from both measurements. It can conceal nonlinear dependence and does not automatically adjust for a causal confounder correctly. Conditioning on a collider can create association.


<a id="bayesian-statistics"></a>
### 12.5 · Bayesian Statistics

![Bayesian updating combines model and evidence. Prior: Plausible parameter values before observing data.; Likelihood: How well each value explains the evidence.; Posterior: Updated uncertainty, conditional on the model..](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/056-bayesian-statistics.png)

Bayesian analysis represents uncertainty with a prior and updates it through a likelihood. Check sensitivity to the prior and the likelihood. A detailed posterior cannot compensate for an observation model that misses important variation.


<a id="bayesian-vs-frequentist"></a>
#### 12.5.1 · Bayesian vs Frequentist

![Two interval statements answer different questions. Frequentist confidence: Coverage refers to repeated intervals from the procedure.; Bayesian credibility: Probability refers to values under the posterior.; Shared check: Both rely on the design and model used..](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/057-bayesian-vs-frequentist.png)

A Bayesian credible interval states posterior probability under the specified model. Frequentist coverage describes the long-run behavior of an interval procedure under fixed parameters and assumptions. Both require a clear estimand and methods consistent with the data-generating process.


<a id="prior-and-posterior"></a>
#### 12.5.2 · Prior and Posterior

The prior captures information or structure before the data and the likelihood reweights it using the observations. The posterior combines both. With little data the prior can materially affect the result, so reveal choices and compare plausible alternatives.

![Beta prior and updated posterior density for a success probability after six successes in eight trials.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/058-bayesian-update.png)

A Beta(2,2) prior updated by six successes and two failures becomes Beta(8,4). Its mean moves from 0.5 to 8/12 ≈ 0.667. Compare that with the raw observed rate of 6/8 = 0.75. A relatively small sample leaves room for prior influence.


<a id="bayesian-inference"></a>
#### 12.5.3 · Bayesian Inference

![From a posterior to a quantity worth reporting. Fit: Update plausible parameters using observed outcomes.; Predict: Average predictions over posterior draws.; Decide: Compare outcomes or actions under the uncertainty..](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/059-bayesian-inference.png)

Estimate a posterior, summarize its uncertainty, and draw posterior predictive outcomes when the decision concerns future observations. For beta–Bernoulli data, a Beta(a, b) prior becomes Beta(a+s, b+f) after s successes and f failures. Use a richer model when outcomes are dependent or probabilities vary systematically.


<a id="mcmc-methods"></a>
#### 12.5.4 · MCMC Methods

![Illustrative autocorrelated chains and their running averages. Trace inspection can reveal mixing problems but does not prove convergence.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/060-mcmc-methods.png)

MCMC samples from complicated posteriors using a Markov chain. Check multiple chains, effective sample size, convergence diagnostics, and algorithm warnings. More iterations cannot solve every mixing problem; rescaling or reparameterizing may be necessary.


<a id="experimental-design"></a>
## 13 · Experimental Design

![Design around the unit that receives the change. Estimand: What effect should the study estimate?; Assignment: Who receives which version, and when?; Analysis: How do outcomes, uncertainty, and guardrails guide action?.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/061-experimental-design.png)

Separate the effect you want from uncontrolled differences. The assignment mechanism creates a comparison, outcome definitions specify what is measured, and monitoring checks whether implementation follows design. Predefine an analysis and decision rule before exposure.


<a id="a-b-testing"></a>
### 13.1 · A B Testing

Randomly assign eligible units to two variants and measure outcomes on comparable windows. Intent-to-treat compares by assignment even if exposure fails, which preserves randomization. If spillovers cross the assignment unit, use a design or estimand that accounts for them.

![Vertical experiment map from the decision through design, randomization, integrity checks, and interpretation.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/062-experiment-design-flow.png)

Pick a unit that matches exposure. If a person can visit several times, randomizing each visit may mix variants within one experience. Randomize people where appropriate, report results at a compatible analysis unit, and check logs and assignment balance before interpreting the effect.


<a id="design-principles"></a>
#### 13.1.1 · Design Principles

![Reduce bias before trying to reduce variance. Randomize: Balance expected differences before treatment.; Block if helpful: Randomize within known groups.; Measure consistently: Use the same outcome definitions for both arms..](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/063-design-principles.png)

Write the hypothesis, population, randomization unit, primary metric, guardrails, minimum effect, and stopping rules. Sanity-check tracking and request an A/A or small rollout when measurement or safety is uncertain. Design for the result that will change a decision.


<a id="sample-size-calculation"></a>
#### 13.1.2 · Sample Size Calculation

![Approximate per-group size for two independent equal-size means at 5% two-sided alpha and 80% power, showing inverse-square growth.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/064-sample-size-calculation.png)

Sample size depends on desired precision or power, baseline variance, plausible effect, and assignment design. Set the minimum effect by business value, not by what the current traffic can conveniently detect. Account for clustering, missing outcomes, and multiple primary comparisons when relevant.


<a id="running-experiments"></a>
#### 13.1.3 · Running Experiments

![Three checks during an experiment. Exposure: Confirm users see their assigned version.; Integrity: Monitor assignment counts and event logging.; Decision: Use the planned duration or stopping rule..](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/065-running-experiments.png)

Record assignment deterministically and verify eligibility, exposure timing, and consistent outcome windows. Keep assignment stable across sessions unless the design specifies otherwise. Monitor instrumentation and guardrails using a planned procedure.


<a id="analysis-and-interpretation"></a>
#### 13.1.4 · Analysis and Interpretation

![Read effect, uncertainty, and action together. Estimate: Report difference in practical units.; Uncertainty: Add interval, counts, and design caveats.; Action: Compare with the minimum worthwhile effect..](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/066-analysis-and-interpretation.png)

Report absolute and relative effects, interval estimates, sample counts, and guardrail results. For conversion from 10% to 11%, the difference is 1 percentage point and the relative increase is 10%. State whether the interval supports the minimum useful effect.


<a id="common-pitfalls"></a>
#### 13.1.5 · Common Pitfalls

![Failures that can survive a polished dashboard. Bad exposure: Users switch variants or receive both.; Bad measurement: Logging or eligibility differs by arm.; Bad inference: Repeated looks or hidden metric choices..](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/067-common-pitfalls.png)

Avoid post-treatment exclusions, repeated fixed-horizon significance checks, changing the primary metric, and untracked concurrent treatments. Compare the observed assignment proportions and outcome logging before interpreting the product impact.


<a id="randomization-units-and-interference"></a>
#### 13.1.6 · Randomization Units and Interference

![Choose a unit that contains spillovers. User-level: Use when users act independently.; Group-level: Randomize teams where members influence one another.; Analysis: Address dependence and the number of groups..](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/068-randomization-units-and-interference.png)

Randomize at the unit that can plausibly avoid affecting other assigned units. A marketplace intervention can cause interference between buyers and sellers, so a user-level design may not estimate the rollout effect. Cluster randomization reduces some spillovers but can lower precision.


<a id="sample-ratio-mismatch-and-instrumentation-checks"></a>
#### 13.1.7 · Sample Ratio Mismatch and Instrumentation Checks

![Expected assignment counts of 500 per arm compared with observed counts of 570 and 430. Investigate assignment and logging before interpreting outcomes.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/069-sample-ratio-mismatch-and-instrumentation-checks.png)

A sample ratio mismatch means observed assignment counts diverge from the planned proportions more than expected. Investigate assignment, eligibility, deduplication, and filtering before reading effects. Check client and server event counts independently when logging is suspect.


<a id="primary-metrics-and-guardrails"></a>
#### 13.1.8 · Primary Metrics and Guardrails

![A win needs an objective and boundaries. Primary: Checkout conversion is the main outcome.; Guardrail: Error rate or latency must stay acceptable.; Decision: A conversion gain cannot override a failed guardrail..](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/070-primary-metrics-and-guardrails.png)

Pick a primary outcome that directly supports the decision. Guardrails limit harm elsewhere, such as degraded latency or more refunds. Set action thresholds before release. A proxy metric should have evidence that it relates to the intended outcome.


<a id="variance-reduction-and-cuped"></a>
#### 13.1.9 · Variance Reduction and CUPED

![A predictive pre-treatment covariate is associated with the outcome. Removing its effect in this simulation lowers variability.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/071-variance-reduction-and-cuped.png)

CUPED adjusts an outcome by a centered, predictive pre-treatment covariate. Subtract θ times the covariate's deviation from its mean to reduce noise when it predicts the outcome. Avoid treatment-affected covariates. [Original CUPED study](https://ai.stanford.edu/~ronnyk/2013-02CUPEDImprovingSensitivityOfControlledExperiments.pdf)


<a id="sequential-monitoring-and-peeking"></a>
#### 13.1.10 · Sequential Monitoring and Peeking

![Under simulated true nulls, the chance of crossing an unadjusted threshold rises as more interim looks are allowed.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/072-sequential-monitoring-and-peeking.png)

Repeatedly stopping a fixed-horizon test at the first small p-value raises false positives. Use prespecified interim looks with an error-spending rule or an appropriate always-valid method. Separate urgent safety monitoring from the planned efficacy claim.


<a id="novelty-effects-and-long-term-impact"></a>
#### 13.1.11 · Novelty Effects and Long Term Impact

![Illustrative curves show a large early effect fading below a smaller sustained effect.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/073-novelty-effects-and-long-term-impact.png)

Initial curiosity or disruption can fade. Plot effects by time since assignment as well as calendar date, and define the intended follow-up period in advance. Correct for changing eligibility and avoid retaining only users who engaged after treatment.


<a id="experiment-readout-and-launch-decision-lab"></a>
#### 13.1.12 · Experiment Readout and Launch Decision Lab

![Turn a result into a launch recommendation. Result: Conversion lift +0.8 pp; interval −0.2 to +1.8 pp.; Decision bar: Require at least +0.5 pp and safe latency.; Readout: Evidence is inconclusive; inspect guardrails and uncertainty..](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/074-experiment-readout-and-launch-decision-lab.png)

A checkout change lifts conversion by 0.6 points with a 95% interval from 0.1 to 1.1. The minimum useful lift is 0.5 points and refunds are unchanged. The test supports a positive effect but not a confidently useful one at that threshold. State whether you need more data, staged rollout evidence, or a different decision rule.


<a id="multivariate-testing"></a>
### 13.2 · Multivariate Testing

![A two-by-two factorial comparison. The conversion change from message 1 to message 2 differs by layout, indicating an illustrative interaction.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/075-multivariate-testing.png)

A factorial design varies several factors systematically, such as copy and layout, and can estimate their interaction. Testing every combination increases interpretive and sample demands. Plan which main effects and interactions matter before allocating traffic.


<a id="randomized-controlled-trials"></a>
### 13.3 · Randomized Controlled Trials

![Separate assignment from observed participation. Eligible units: Recruit from a defined population.; Random assignment: Compare treatment and control under a known procedure.; Follow-up: Track assigned groups and account for missing outcomes..](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/076-randomized-controlled-trials.png)

An RCT assigns units randomly to intervention and control to balance causes in expectation. Blinding, outcome capture, and attrition handling still matter. Report the target population and treatment versions so the result can be transported cautiously.


<a id="causal-inference"></a>
### 13.4 · Causal Inference

![A causal claim needs a counterfactual design. Define exposure: Specify exactly what intervention changes.; Find a comparison: Explain why it approximates the missing outcome.; Challenge it: Check confounding, timing, and alternative explanations..](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/077-causal-inference.png)

Causal inference asks how the outcome would change under a specified intervention. Use a design or assumptions that connect observed outcomes to missing counterfactuals. Compare empirical overlap, measurement, and timing before fitting an estimator. [Hernán and Robins, Causal Inference: What If](https://miguelhernan.org/whatifbook)


<a id="causation-vs-correlation"></a>
#### 13.4.1 · Causation vs Correlation

![Ice-cream sales and pool visits are correlated because both respond to temperature in the simulation.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/078-causation-vs-correlation.png)

Ice-cream purchases and outdoor activity can both rise in warm weather without one causing the other. Associations aid prediction, while effects depend on the intervention. Draw a timeline and hypothesized causes before deciding that covariate adjustment will answer the question.


<a id="confounding-variables"></a>
#### 13.4.2 · Confounding Variables

![Education can influence both training participation and earnings. This common cause creates a backdoor path when estimating the training effect.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/079-confounding-variables.png)

A confounder is a cause of or predictor related to treatment and outcome in a way that opens a noncausal path. For instance, season can influence both marketing intensity and sales. Refine the design using causal assumptions rather than selecting adjustment columns only by predictive value.


<a id="propensity-score-matching"></a>
#### 13.4.3 · Propensity Score Matching

![Treated and comparison units are connected when their propensities are similar. A treated case near 0.91 has no close comparison.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/080-propensity-score-matching.png)

Estimate each unit's probability of treatment given pre-treatment covariates and match across groups within overlap. Assess balance on each covariate after matching, use inference appropriate to the matched design, and state the resulting target population. It does not remove unmeasured confounding.


<a id="difference-in-differences"></a>
#### 13.4.4 · Difference in Differences

Compare treated units' pre-to-post change with the comparison units' change. Identification relies on a parallel untreated-change assumption and is sensitive to anticipation and composition. With staggered adoption, select an estimator suited to varying treatment effects across groups and time.

![Two group trends before and after treatment, with a dashed counterfactual and a marked gap of three outcome units.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/081-difference-in-differences.png)

From the final pre-period to post, the comparison group increases by 1 and the treated group increases by 4. The estimated difference-in-differences is 4 − 1 = 3. The dashed line is the assumed trajectory without treatment. Similar pre-period movements are informative, but they cannot prove parallel trends would have continued.


<a id="potential-outcomes-and-estimands"></a>
#### 13.4.5 · Potential Outcomes and Estimands

![Only one potential outcome is observed per unit. If treated: Potential outcome Y(1) under the intervention.; If untreated: Potential outcome Y(0) without the intervention.; Target effect: Average Y(1) minus Y(0) over the target population..](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/082-potential-outcomes-and-estimands.png)

Write Y(1) and Y(0) for outcomes for one unit under two interventions. Only the assigned outcome is observed for that unit. ATE averages the difference in the target population, while ATT averages it among treated units. Specify which population matters before choosing weights.


<a id="causal-graphs-confounders-mediators-and-colliders"></a>
#### 13.4.6 · Causal Graphs Confounders Mediators and Colliders

![Three causal graphs distinguish a common cause, intermediate mediator, and common effect called a collider.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/083-causal-graphs-confounders-mediators-and-colliders.png)

A confounder opens a backdoor path worth blocking, a mediator carries part of an effect, and a collider receives arrows from different causes. Conditioning on a collider can create an association, and adjusting for a mediator changes the causal question. Use an explicit graph to justify adjustment.


<a id="overlap-and-identification-assumptions"></a>
#### 13.4.7 · Overlap and Identification Assumptions

![Treatment and comparison propensity distributions overlap in the middle but provide little support for comparisons near opposite extremes.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/084-overlap-and-identification-assumptions.png)

Common assumptions include consistency of interventions, no unmeasured confounding conditional on chosen covariates, and positivity in the target population. A region with no untreated examples cannot support a direct comparison without extrapolation. Consider a narrower target rather than hiding the gap.


<a id="weighting-and-doubly-robust-estimation"></a>
#### 13.4.8 · Weighting and Doubly Robust Estimation

![Combine two ways to adjust an observational comparison. Weighting model: Estimate probability of receiving the observed exposure.; Outcome model: Estimate expected outcomes conditional on covariates.; Doubly robust estimator: Combine both under identification and overlap assumptions..](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/085-weighting-and-doubly-robust-estimation.png)

Inverse probability weights rebalance measured covariates but can explode where treatment probabilities are near 0 or 1. Doubly robust estimators combine models of treatment and outcome and can remain consistent if one is correct under their other assumptions. Check effective sample size and overlap, and use appropriate inference.


<a id="parallel-trends-event-studies-and-placebo-tests"></a>
#### 13.4.9 · Parallel Trends Event Studies and Placebo Tests

![Illustrative event-time estimates and intervals, with zero as the reference before treatment. A flat pre-period provides a check, not proof of the assumption.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/086-parallel-trends-event-studies-and-placebo-tests.png)

An event study plots effects by time relative to adoption. Large pre-treatment differences can challenge a parallel trends story; quiet pre-trends are weak reassurance if estimates are noisy. Test placebo dates or outcomes to probe alternative explanations.


<a id="instrumental-variables-and-regression-discontinuity"></a>
#### 13.4.10 · Instrumental Variables and Regression Discontinuity

![An instrumental-variable diagram shows the intended instrument-to-exposure-to-outcome path. A regression-discontinuity plot shows a jump at the assignment cutoff.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/087-instrumental-variables-and-regression-discontinuity.png)

An instrument must shift treatment and satisfy a defensible exclusion restriction under the design. Under monotonicity an IV can identify a local effect for compliers. Regression discontinuity exploits a cutoff with continuity and limited manipulation near it; its conclusions are local to the threshold.


<a id="synthetic-control-and-sensitivity-analysis"></a>
#### 13.4.11 · Synthetic Control and Sensitivity Analysis

![A weighted donor series follows the treated series closely before an intervention, then the two paths diverge.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/088-synthetic-control-and-sensitivity-analysis.png)

Synthetic control combines untreated units to approximate the treated unit's pre-intervention path. Check pre-period fit and use placebos to judge how unusual the divergence is. Sensitivity analysis asks how much a plausible violation or unmeasured cause would change the conclusion.


<a id="robust-inference-and-applied-modeling"></a>
## 14 · Robust Inference and Applied Modeling

![Match the method to design and outcome. Robust comparison: Check sensitivity to outliers and assumptions.; Model outcome: Choose a distribution, structure, and link.; Assess fit: Compare with domain evidence and held-out checks..](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/089-robust-inference-and-applied-modeling.png)

Robust methods reduce dependence on fragile assumptions or unusually influential data. Choose whether robustness concerns measurement error, distribution tails, clustered standard errors, or causal identification. These problems need different safeguards.


<a id="effect-sizes-and-practical-significance"></a>
### 14.1 · Effect Sizes and Practical Significance

![Three intervals show a detectable but practically small effect, an uncertain decision, and a difference clearly above a worthwhile threshold.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/090-effect-sizes-and-practical-significance.png)

An effect size quantifies magnitude in natural or standardized units. A tiny detectable improvement may not justify cost, and a large imprecise estimate may justify collecting evidence. Interpret interval endpoints against practical thresholds.


<a id="permutation-tests-and-robust-summaries"></a>
### 14.2 · Permutation Tests and Robust Summaries

![A null histogram from randomly reassigning group labels and recalculating the median difference, with the observed contrast marked.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/091-permutation-tests-and-robust-summaries.png)

Permutation tests recompute the statistic under exchanges permitted by the null or randomization design. For paired or clustered assignment, keep that structure intact. Median and trimmed summaries reduce sensitivity to extremes, but the chosen statistic changes the target being tested.


<a id="generalized-linear-models-and-link-functions"></a>
### 14.3 · Generalized Linear Models and Link Functions

![Choose the response model by the outcome. Continuous response: Gaussian with identity link is a common starting point.; Binary response: Binomial with logit link models probability.; Count response: Poisson with log link; check dispersion and exposure..](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/092-generalized-linear-models-and-link-functions.png)

A GLM specifies a conditional mean, variance family, and link. Logistic models use log odds for binary responses, while Poisson models commonly use a log link for counts. Check overdispersion, offsets for exposure, and whether coefficients on the link scale answer the question.


<a id="mixed-effects-and-hierarchical-models"></a>
### 14.4 · Mixed Effects and Hierarchical Models

![Five group estimates move toward a common center under illustrative shrinkage, with greater movement for groups with fewer observations.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/093-mixed-effects-and-hierarchical-models.png)

Hierarchical models account for variation between clusters and can partially pool estimates. A small store's estimate shrinks more toward the overall pattern than that of a heavily observed store. Fit the grouping structure and check whether the assumed distribution of effects fits.


<a id="bayesian-prior-and-posterior-predictive-checks"></a>
### 14.5 · Bayesian Prior and Posterior Predictive Checks

![Prior and posterior predictive counts in hypothetical replicated samples. The observed six successes are marked for comparison.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/094-bayesian-prior-and-posterior-predictive-checks.png)

Simulate outcomes before fitting to see what the prior and likelihood imply. Then simulate replicated data from the posterior and compare relevant summaries, such as extreme counts or group means. A good check targets a possible failure that would affect the decision.


<a id="survival-analysis"></a>
### 14.6 · Survival Analysis

![Follow time to an event while keeping partial records. Time origin: Declare when each unit enters the risk set.; Event: Record churn, failure, or another defined outcome.; Right censoring: Use follow-up time without inventing an event..](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/095-survival-analysis.png)

Survival analysis models time until an event while accounting for incomplete observation. Examples include customer churn and device failure. Define time zero, event, follow-up, and censoring, then determine whether competing events change the question.


<a id="right-censoring-and-kaplan-meier"></a>
#### 14.6.1 · Right Censoring and Kaplan Meier

A censored case is known to have survived until its last observation but may fail later. Kaplan–Meier multiplies estimated survival probabilities across event times using risk sets. It relies on an appropriate censoring assumption and can become imprecise when few cases remain at risk.

![Kaplan–Meier step curve drops at observed events; plus signs mark censored observations without a drop at those times.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/096-survival-and-censoring.png)

A customer still subscribed when observation ends has an unknown future churn date. Keep their observed time in the risk set up to censoring. A drop records an observed event. This is a schematic curve. Whether it gives a credible survival estimate depends on the censoring design and assumptions.


<a id="cox-models-and-proportional-hazards"></a>
#### 14.6.2 · Cox Models and Proportional Hazards

![Two panels contrast a constant hazard ratio with crossing hazards, which violate proportional hazards for this comparison.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/097-cox-models-and-proportional-hazards.png)

The Cox model associates covariates with a multiplicative change in instantaneous hazard, using an unspecified baseline hazard. Check proportionality over time and report the hazard ratio with uncertainty. A hazard ratio is not a difference in survival probability, which also depends on the baseline and horizon.


<a id="practical-case"></a>
## 15 · Decide whether an apparent conversion lift is actionable

![Treatment minus control is +2 percentage points, with a simple approximate 95% interval from −0.74 to 4.74.](../../images/curriculum/02-Data-Science/02-Statistics-and-Experimentation/Statistics/098-practical-case.png)

Control has 100 conversions in 1,000 users and treatment has 120 in 1,000. The raw effect is +2 percentage points. Under independent Bernoulli outcomes, the unpooled standard error is about 1.40 points.

An approximate 95% interval is about −0.74 to +4.74 points. Define the smallest worthwhile lift with product and check guardrails such as cancellations. The experiment is compatible with a small decrease as well as a meaningful increase.

Use user-level assignments and an analysis that matches the randomization. For repeated contacts by the same user, treating each contact as independent gives misleading uncertainty. Inspect exposure, assignment balance, and outcome delay before interpreting results.


<a id="statistics-the-language-of-data-science"></a>
## 16 · The Language of Data Science

**⭐ FOUNDATION OF ALL DATA SCIENCE!**
You CANNOT do ML/AI without understanding statistics! This is where data science truly begins.

**Time to Complete:** 3-4 weeks  
**Difficulty:** ⭐⭐⭐ Medium  
**Interview Weight:** ⭐⭐⭐ CRITICAL - Asked in 100% of interviews!

---


<a id="statistics-probability-distributions"></a>
## 17 · PROBABILITY DISTRIBUTIONS

**💙 What is a Distribution?**
A distribution shows how likely different values are to occur. The **shape** of your data!


<a id="statistics-normal-distribution-gaussian"></a>
### 17.1 · Normal Distribution (Gaussian)

**⭐ THE MOST IMPORTANT DISTRIBUTION!**

```
        The Bell Curve
        
          /\
         /  \
        /    \
       /      \
      /        \
     /          \
    /            \
   /______________\
  
  μ-3σ  μ-2σ  μ-σ  μ  μ+σ  μ+2σ  μ+3σ
  
  68% within μ ± 1σ
  95% within μ ± 2σ
  99.7% within μ ± 3σ
```

**✅ Normal Distribution Properties**
```python
import scipy.stats as stats
import matplotlib.pyplot as plt

## Create normal distribution
## Mean (μ) = 0, Standard Deviation (σ) = 1
x = np.linspace(-4, 4, 100)
y = stats.norm.pdf(x, loc=0, scale=1)

## Plot
plt.plot(x, y)
plt.title('Standard Normal Distribution (μ=0, σ=1)')
plt.xlabel('Value')
plt.ylabel('Probability Density')
plt.show()

## Generate random normal data
data = np.random.normal(loc=100, scale=15, size=1000)
## Mean = 100, Std = 15, 1000 samples

## Check if data is normally distributed
stats.shapiro(data)  # Shapiro-Wilk test
```

**💡 Properties of Normal Distribution:**
- ✅ Symmetric around mean
- ✅ Mean = Median = Mode (all at center)
- ✅ 68-95-99.7 rule applies
- ✅ Shape defined by mean (μ) and std (σ)
- ✅ Many natural phenomena follow this (heights, test scores)


<a id="statistics-other-important-distributions"></a>
### 17.2 · Other Important Distributions

**✅ Binomial Distribution**
```python
## Coin flip example: 10 flips, probability of heads = 0.5
## "How many heads in 10 flips?"

n = 10  # number of trials
p = 0.5  # probability of success

## Probability of exactly 5 heads
prob = stats.binom.pmf(5, n, p)  # 0.246

## Generate random data
data = np.random.binomial(n=10, p=0.5, size=1000)
```

> 💙 **Use Case:** Count of successes (pass/fail, yes/no)
> - Example: Number of heads in 10 coin flips
> - Example: Number of customers who buy (out of 100)

**✅ Poisson Distribution**
```python
## Number of events in a fixed time period
## Example: "How many customers arrive per hour?"

lambda_param = 5  # average events per period

## Probability of exactly 3 customers
prob = stats.poisson.pmf(3, lambda_param)

## Generate random data
data = np.random.poisson(lam=5, size=1000)
```

> 💙 **Use Case:** Count of rare events
> - Example: Number of calls to support per hour
> - Example: Number of website crashes per day
> - Example: Number of typos per page

**✅ Uniform Distribution**
```python
## All values equally likely
data = np.random.uniform(low=0, high=10, size=1000)

## Every number between 0-10 has same probability
```

> 💙 **Use Case:** Random selection
> - Example: Random number generator
> - Example: Shuffling deck of cards

---


<a id="statistics-central-limit-theorem"></a>
## 18 · CENTRAL LIMIT THEOREM

**⚠️ THE MOST IMPORTANT THEOREM IN STATISTICS!**

**💙 What is CLT?**
"If you take many samples from ANY distribution and calculate their means, those means will follow a NORMAL distribution!"

```mermaid
graph TD
    A[Population<br/>ANY distribution] --> B[Take Sample 1<br/>Calculate mean]
    A --> C[Take Sample 2<br/>Calculate mean]
    A --> D[Take Sample 3<br/>Calculate mean]
    A --> E[Take 1000s of samples...]
    
    B --> F[Distribution of<br/>Sample Means]
    C --> F
    D --> F
    E --> F
    
    F --> G[NORMAL!<br/>Even if population<br/>wasn't normal!]
    
    style G fill:#ffd700
```

**⭐ Why CLT is MAGICAL:**
1. Works for **ANY** population distribution (doesn't have to be normal!)
2. Sample means become normal as sample size increases
3. Allows us to make inferences about population from samples
4. Foundation of hypothesis testing!

**✅ CLT in Action**
```python
## Population: VERY SKEWED (not normal at all!)
population = np.concatenate([
    np.random.exponential(2, 10000),  # Exponential distribution
    [100] * 100  # Some outliers
])

## Take 1000 samples, each of size 30
sample_means = []
for i in range(1000):
    sample = np.random.choice(population, size=30)
    sample_means.append(sample.mean())

## Plot distribution of sample means
plt.hist(sample_means, bins=50)
plt.title('Distribution of Sample Means (NORMAL!)')

## Even though population was skewed,
## sample means are normally distributed!
```

**💎 Interview Question: CLT**

**Q: Explain the Central Limit Theorem in simple terms**

**Perfect Answer:**
"The Central Limit Theorem states that when you take multiple random samples from a population and calculate their means, those sample means will be normally distributed, REGARDLESS of the original population's distribution.

The practical importance is:
1. We can use normal distribution tools even when our data isn't normal
2. Larger samples give better approximations (n ≥ 30 is common rule)
3. This is why we can calculate confidence intervals and do hypothesis testing

Real example: Individual incomes are highly skewed (few billionaires), but if we take samples of 100 people and calculate average income per sample, those averages will be normally distributed!"

---


<a id="statistics-hypothesis-testing"></a>
## 19 · HYPOTHESIS TESTING

**⭐ THE CORE OF STATISTICAL INFERENCE!**

**💙 What is Hypothesis Testing?**
A formal way to use data to test a claim. Is an observed effect real or just random chance?


<a id="statistics-the-process"></a>
### 19.1 · The Process

```mermaid
graph TD
    A[1. State Hypotheses] --> B[2. Choose Significance Level α]
    B --> C[3. Collect Data]
    C --> D[4. Calculate Test Statistic]
    D --> E[5. Calculate p-value]
    E --> F{p-value < α?}
    F -->|Yes| G[Reject H₀<br/>Result is Significant!]
    F -->|No| H[Fail to Reject H₀<br/>Not Significant]
    
    style A fill:#e1f5fe
    style E fill:#fff9c4
    style G fill:#c8e6c9
    style H fill:#ffccbc
```

**✅ Step 1: State Hypotheses**
```
H₀ (Null Hypothesis): "Nothing interesting happening"
H₁ (Alternative): "Something is happening!"

Example: Testing a new drug
H₀: Drug has NO effect (mean change = 0)
H₁: Drug HAS an effect (mean change ≠ 0)

Example: A/B Testing a website
H₀: No difference between versions A and B
H₁: Version B is better than A
```

**⭐ Types of Tests:**
- **Two-tailed**: H₁: μ ≠ value (different in either direction)
- **Right-tailed**: H₁: μ > value (greater than)
- **Left-tailed**: H₁: μ < value (less than)

**✅ Step 2: Choose Significance Level (α)**
```
α = 0.05 (most common) → 5% chance of false positive
α = 0.01 (more strict) → 1% chance of false positive
α = 0.10 (less strict) → 10% chance of false positive

Interpretation of α = 0.05:
"If null hypothesis is true, we'll incorrectly reject it 5% of the time"
```

**✅ Common Statistical Tests**
```python
from scipy import stats

## 1. One-sample t-test
## "Is this sample's mean different from a known value?"
data = [23, 25, 27, 22, 24, 26, 28]
known_mean = 20

t_stat, p_value = stats.ttest_1samp(data, known_mean)
print(f"p-value: {p_value}")

if p_value < 0.05:
    print("Significantly different from 20!")
else:
    print("Not significantly different")

## 2. Two-sample t-test (Independent)
## "Are these two groups different?"
group_a = [23, 25, 27, 22, 24]
group_b = [30, 32, 35, 33, 31]

t_stat, p_value = stats.ttest_ind(group_a, group_b)
print(f"p-value: {p_value}")

## 3. Paired t-test
## "Before vs After comparison"
before = [120, 135, 128, 140, 132]
after = [110, 125, 118, 130, 125]

t_stat, p_value = stats.ttest_rel(before, after)
print(f"p-value: {p_value}")

## 4. Chi-square test
## "Are these categorical variables related?"
## Example: Gender vs Product Preference
observed = [[30, 10],  # Men: Product A, Product B
            [25, 35]]  # Women: Product A, Product B

chi2, p_value, dof, expected = stats.chi2_contingency(observed)
print(f"p-value: {p_value}")
```

**⚠️ Type I and Type II Errors**

```
                    Reality
               H₀ True    H₀ False
Decision   
Reject H₀   Type I Error   ✓ Correct
            (False Positive)
            
Fail to     ✓ Correct    Type II Error
Reject H₀                (False Negative)

Type I Error (α): Rejecting true null hypothesis
    - "False Alarm" - Said there's an effect when there isn't
    - Example: "Drug works!" but it doesn't

Type II Error (β): Failing to reject false null hypothesis
    - "Miss" - Said no effect when there really is one
    - Example: "Drug doesn't work" but it does
```

---


<a id="statistics-p-values"></a>
## 20 · P-VALUES

**⚠️ MOST MISUNDERSTOOD CONCEPT IN STATISTICS!**

**💙 What is a p-value?**
"The probability of seeing data this extreme (or more) IF the null hypothesis is true"

**💡 Simple Explanation:**
```
p-value = 0.03

❌ WRONG: "97% chance hypothesis is true"
❌ WRONG: "3% chance result is due to chance"

✅ CORRECT: "If null hypothesis is true, we'd see data 
             this extreme 3% of the time by random chance"

Decision: Since 3% < 5% (our α), we reject the null hypothesis
```

**✅ Interpreting p-values**
```python
p_value = 0.001  # Very strong evidence against H₀
p_value = 0.04   # Weak evidence against H₀ (barely significant)
p_value = 0.06   # Not significant (cannot reject H₀)
p_value = 0.50   # No evidence against H₀
```

**💎 Interview Question: p-value**

**Q: Explain p-value in simple terms**

**Perfect Answer:**
"A p-value is the probability of observing results as extreme as we did, assuming the null hypothesis is true.

Think of it as: 'How surprising is our data if nothing interesting is happening?'

- Small p-value (< 0.05): Data is very surprising under H₀ → Reject H₀
- Large p-value (≥ 0.05): Data is not that surprising → Can't reject H₀

Common misconception: p-value is NOT the probability that the null hypothesis is true. It's the probability of seeing this data IF the null is true.

Example: p = 0.03 means 'If the drug has no effect (H₀), we'd only see results this good 3% of the time by chance.' Since that's unlikely, we conclude the drug probably does work."

**⚠️ p-value Pitfalls**
```
❌ DON'T:
- Treat p = 0.049 as "significant" but p = 0.051 as "not significant"
- Use p-value as measure of effect size
- "p-hack" by testing until you get p < 0.05
- Equate "not significant" with "no effect"

✅ DO:
- Report exact p-value, not just "< 0.05"
- Consider effect size along with p-value
- Pre-specify your analysis plan
- Remember: Lack of evidence ≠ Evidence of lack
```

---


<a id="statistics-confidence-intervals"></a>
## 21 · CONFIDENCE INTERVALS

**💙 What is a Confidence Interval?**
A range of values that likely contains the true population parameter.

**✅ Calculating Confidence Intervals**
```python
import scipy.stats as stats

data = [23, 25, 27, 22, 24, 26, 28, 25, 23, 24]

## Calculate 95% confidence interval for mean
confidence_level = 0.95
mean = np.mean(data)
std_error = stats.sem(data)  # Standard error of mean

margin_of_error = std_error * stats.t.ppf((1 + confidence_level) / 2, len(data) - 1)

ci_lower = mean - margin_of_error
ci_upper = mean + margin_of_error

print(f"Mean: {mean:.2f}")
print(f"95% CI: [{ci_lower:.2f}, {ci_upper:.2f}]")
## Output: Mean: 24.70, 95% CI: [23.58, 25.82]

## Interpretation:
## "We are 95% confident that the true population mean 
##  lies between 23.58 and 25.82"
```

**⚠️ Common Misinterpretation**
```
Given 95% CI: [23.58, 25.82]

❌ WRONG: "95% chance true mean is in this interval"

✅ CORRECT: "If we repeated this experiment 100 times,
             95 of the intervals would contain the true mean"

The true mean either IS or ISN'T in this specific interval.
The 95% refers to the process, not this particular interval!
```

---


<a id="statistics-correlation"></a>
## 22 · CORRELATION

**💙 What is Correlation?**
Measures the **linear relationship** between two variables. Does X move with Y?

```mermaid
graph LR
    A[Correlation] --> B[Positive<br/>r > 0]
    A --> C[None<br/>r ≈ 0]
    A --> D[Negative<br/>r < 0]
    
    B --> E[As X ↑, Y ↑]
    C --> F[No pattern]
    D --> G[As X ↑, Y ↓]
    
    style B fill:#c8e6c9
    style C fill:#fff9c4
    style D fill:#ffccbc
```

**✅ Correlation Coefficient (r)**
```python
x = [1, 2, 3, 4, 5]
y = [2, 4, 5, 4, 5]

## Pearson correlation
correlation, p_value = stats.pearsonr(x, y)
print(f"Correlation: {correlation:.3f}")  # 0.775
print(f"p-value: {p_value:.3f}")

## Interpretation:
## r = +1: Perfect positive correlation
## r = 0: No correlation
## r = -1: Perfect negative correlation
```

**💡 Correlation Strength:**
```
|r| = 0.0 - 0.3  →  Weak correlation
|r| = 0.3 - 0.7  →  Moderate correlation
|r| = 0.7 - 1.0  →  Strong correlation
```

**⚠️ CORRELATION ≠ CAUSATION!**
```
Classic Example:

Ice cream sales ↑  ⟷  Shark attacks ↑
r = 0.95 (strong correlation!)

Does ice cream cause shark attacks? NO!

Hidden variable: TEMPERATURE
- Hot weather → More ice cream sales
- Hot weather → More beach visitors → More shark attacks

⚠️ Correlation tells you variables move together,
   NOT that one causes the other!
```

**💎 Interview Question: Correlation**

**Q: What's the difference between correlation and causation?**

**Perfect Answer:**
"Correlation means two variables move together. Causation means one variable CAUSES changes in the other.

Key points:
1. Correlation does NOT imply causation
2. To establish causation, you need:
   - Temporal order (cause before effect)
   - Controlled experiments (randomized trials)
   - Eliminate confounding variables
   - Theoretical mechanism

Example: Height and vocabulary are correlated in children, but height doesn't cause better vocabulary. The confounding variable is AGE - older kids are both taller and have larger vocabularies.

In data science, we often only have correlation (observational data). For causation, we need experiments like A/B tests."

---


<a id="statistics-ab-testing"></a>
## 23 · A/B TESTING

**⭐ THE MOST COMMON STATS APPLICATION IN TECH!**

**💙 What is A/B Testing?**
Comparing two versions (A vs B) to see which performs better. Used everywhere in tech!

```mermaid
graph TD
    A[Users] --> B[50% see Version A<br/>Control]
    A --> C[50% see Version B<br/>Treatment]
    
    B --> D[Measure Conversion Rate]
    C --> E[Measure Conversion Rate]
    
    D --> F[Statistical Test]
    E --> F
    
    F --> G{p < 0.05?}
    G -->|Yes| H[B is Better!<br/>Ship it!]
    G -->|No| I[No Clear Winner<br/>Keep A]
    
    style H fill:#c8e6c9
    style I fill:#fff9c4
```

**✅ A/B Test Example**
```python
## Website button color test: Blue vs Green

## Version A (Blue button): 1000 visitors, 100 clicks
n_a = 1000
conversions_a = 100
rate_a = conversions_a / n_a  # 10%

## Version B (Green button): 1000 visitors, 120 clicks
n_b = 1000
conversions_b = 120
rate_b = conversions_b / n_b  # 12%

## Is 12% significantly better than 10%?
from statsmodels.stats.proportion import proportions_ztest

counts = np.array([conversions_a, conversions_b])
nobs = np.array([n_a, n_b])

z_stat, p_value = proportions_ztest(counts, nobs)

print(f"Version A: {rate_a:.1%}")
print(f"Version B: {rate_b:.1%}")
print(f"Improvement: {(rate_b - rate_a) / rate_a:.1%}")
print(f"p-value: {p_value:.4f}")

if p_value < 0.05:
    print("✓ Green button is significantly better!")
else:
    print("✗ No significant difference")
```

**💡 A/B Test Best Practices:**
```
1. Sample Size
   - Calculate BEFORE running test
   - Use power analysis
   - Don't stop early if p < 0.05 (peeking problem!)

2. Duration
   - Run for full weeks (capture weekday/weekend patterns)
   - Run long enough for stable results
   - Typical: 1-4 weeks

3. Statistical Power
   - Power = 0.80 (standard)
   - 80% chance of detecting real effect

4. Multiple Testing
   - Testing 20 things? Adjust α (Bonferroni correction)
   - α_adjusted = 0.05 / 20 = 0.0025
```

---


<a id="statistics-outlier-detection"></a>
## 24 · OUTLIER DETECTION

**💙 What is an Outlier?**
A data point that is **significantly different** from other observations. Could be an error or genuine extreme value!


<a id="statistics-methods-to-detect-outliers"></a>
### 24.1 · Methods to Detect Outliers

**✅ Method 1: IQR Method (Most Common!)**
```python
data = [10, 12, 13, 14, 15, 16, 17, 18, 19, 100]

## Calculate quartiles
Q1 = np.percentile(data, 25)  # 13.25
Q3 = np.percentile(data, 75)  # 17.75
IQR = Q3 - Q1  # 4.5

## Define outlier boundaries
lower_bound = Q1 - 1.5 * IQR  # 13.25 - 6.75 = 6.5
upper_bound = Q3 + 1.5 * IQR  # 17.75 + 6.75 = 24.5

## Find outliers
outliers = [x for x in data if x < lower_bound or x > upper_bound]
print(outliers)  # [100]

## Visualize with boxplot
import matplotlib.pyplot as plt
plt.boxplot(data)
plt.title('Boxplot showing outlier at 100')
plt.show()
```

**✅ Method 2: Z-Score Method**
```python
from scipy import stats

data = [10, 12, 13, 14, 15, 16, 17, 18, 19, 100]

## Calculate z-scores
z_scores = np.abs(stats.zscore(data))

## Points with |z| > 3 are outliers
outliers = data[z_scores > 3]
print(outliers)  # [100]

## Interpretation: 
## 100 is more than 3 standard deviations from mean
```

**💡 What to Do with Outliers?**
```
1. Investigate First!
   - Is it a data entry error? → Fix it
   - Is it a valid extreme value? → Keep it
   - Is it from wrong population? → Remove it

2. Options:
   ✅ Remove (if data error)
   ✅ Cap/Winsorize (replace with percentile values)
   ✅ Transform (log transform reduces outlier impact)
   ✅ Use robust methods (median instead of mean)
   ✅ Keep but flag (add indicator variable)
   ❌ Never remove just to get "better" results!
```

---


<a id="statistics-common-statistical-mistakes"></a>
## 25 · COMMON STATISTICAL MISTAKES

**⚠️ DON'T MAKE THESE MISTAKES IN INTERVIEWS!**


<a id="statistics-mistake-1-correlation--causation"></a>
### 25.1 · Mistake 1: Correlation = Causation

**❌ WRONG**
"Ice cream sales and drowning deaths are correlated, so ice cream causes drowning!"

**✅ CORRECT**
"They're correlated due to a confounding variable (summer temperature)"


<a id="statistics-mistake-2-confusing-p-value"></a>
### 25.2 · Mistake 2: Confusing p-value

**❌ WRONG**
"p = 0.03 means there's 3% chance the null hypothesis is true"

**✅ CORRECT**
"p = 0.03 means if H₀ is true, we'd see data this extreme 3% of the time"


<a id="statistics-mistake-3-using-mean-for-skewed-data"></a>
### 25.3 · Mistake 3: Using Mean for Skewed Data

**❌ WRONG**
"Average income is $2M" (when 99% earn $50K and 1% earn $200M)

**✅ CORRECT**
"Median income is $52K" (robust to outliers)


<a id="statistics-mistake-4-cherry-picking-data"></a>
### 25.4 · Mistake 4: Cherry-Picking Data

**❌ WRONG**
Test 20 things, only report the 1 that's significant (p-hacking!)

**✅ CORRECT**
Pre-specify tests, adjust α for multiple testing


<a id="statistics-mistake-5-ignoring-sample-size"></a>
### 25.5 · Mistake 5: Ignoring Sample Size

**❌ WRONG**
"Treatment A: 5/5 success (100%), Treatment B: 95/100 success (95%)"
"A is better!"

**✅ CORRECT**
"Sample sizes too different. Need proper statistical test."

---


<a id="statistics-statistics-interview-checklist"></a>
## 26 · STATISTICS INTERVIEW CHECKLIST

**⚠️ MUST KNOW**


<a id="statistics-core-concepts"></a>
### 26.1 · Core Concepts:

- [ ] Mean vs Median vs Mode
- [ ] Standard Deviation
- [ ] Normal Distribution & 68-95-99.7 rule
- [ ] Central Limit Theorem
- [ ] Hypothesis Testing process
- [ ] p-values (proper interpretation!)
- [ ] Type I vs Type II errors
- [ ] Confidence Intervals
- [ ] Correlation vs Causation
- [ ] A/B Testing
