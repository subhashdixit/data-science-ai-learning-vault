# Time Series

*Last updated: 27 November 2026 · Simple explanations, editable processes and detailed topic notes.*

**Contents**

- [01 · Start here](#time-start)
- [02 · Follow one complete process](#time-worked-process)
- [03 · Time Series Analysis](#time-time-series-analysis)
- [04 · Compare a forecast across several cutoffs](#practice-compare-a-forecast-across-several-cutoffs)
- [05 · Time Series Fundamentals](#time-series-fundamentals)
    - [5.1 · What is Time Series](#what-is-time-series)
    - [5.2 · Time Series vs Cross Sectional](#time-series-vs-cross-sectional)
    - [5.3 · Types of Time Series](#types-of-time-series)
    - [5.4 · Time Series Components](#time-series-components)
        - [5.4.1 · Trend](#trend)
        - [5.4.2 · Seasonality](#seasonality)
        - [5.4.3 · Cyclical Patterns](#cyclical-patterns)
        - [5.4.4 · Irregular Noise](#irregular-noise)
    - [5.5 · Decomposition Methods](#decomposition-methods)
        - [5.5.1 · Classical Decomposition](#classical-decomposition)
        - [5.5.2 · STL Seasonal Trend Loess](#stl-seasonal-trend-loess)
        - [5.5.3 · X 13 ARIMA SEATS](#x-13-arima-seats)
    - [5.6 · Time Series Visualization](#time-series-visualization)
- [06 · Stationarity](#stationarity)
    - [6.1 · Concept of Stationarity](#concept-of-stationarity)
    - [6.2 · Testing for Stationarity](#testing-for-stationarity)
        - [6.2.1 · ADF Test](#adf-test)
        - [6.2.2 · KPSS Test](#kpss-test)
        - [6.2.3 · PP Test](#pp-test)
        - [6.2.4 · Zivot Andrews Test](#zivot-andrews-test)
    - [6.3 · Making Time Series Stationary](#making-time-series-stationary)
        - [6.3.1 · Differencing](#differencing)
        - [6.3.2 · Detrending](#detrending)
        - [6.3.3 · Log Transformation](#log-transformation)
        - [6.3.4 · Box Cox Transformation](#box-cox-transformation)
    - [6.4 · Unit Root Tests](#unit-root-tests)
- [07 · Autocorrelation](#autocorrelation)
    - [7.1 · ACF Autocorrelation Function](#acf-autocorrelation-function)
    - [7.2 · PACF Partial Autocorrelation](#pacf-partial-autocorrelation)
    - [7.3 · Cross Correlation Function](#cross-correlation-function)
    - [7.4 · Ljung Box Test](#ljung-box-test)
    - [7.5 · Durbin Watson Test](#durbin-watson-test)
- [08 · Classical Models](#classical-models)
    - [8.1 · Moving Average Models](#moving-average-models)
    - [8.2 · Exponential Smoothing](#exponential-smoothing)
        - [8.2.1 · Simple Exponential Smoothing](#simple-exponential-smoothing)
        - [8.2.2 · Holts Linear Trend](#holts-linear-trend)
        - [8.2.3 · Holts Winters Seasonal](#holts-winters-seasonal)
        - [8.2.4 · ETS Framework](#ets-framework)
    - [8.3 · ARIMA Family](#arima-family)
        - [8.3.1 · AR Autoregressive](#ar-autoregressive)
        - [8.3.2 · MA Moving Average](#ma-moving-average)
        - [8.3.3 · ARMA Models](#arma-models)
        - [8.3.4 · ARIMA Models](#arima-models)
        - [8.3.5 · SARIMA Seasonal](#sarima-seasonal)
        - [8.3.6 · SARIMAX with Exogenous](#sarimax-with-exogenous)
        - [8.3.7 · Auto ARIMA](#auto-arima)
    - [8.4 · Information Criteria](#information-criteria)
- [09 · Multivariate Time Series](#multivariate-time-series)
    - [9.1 · VAR Vector Autoregression](#var-vector-autoregression)
    - [9.2 · VARMA Models](#varma-models)
    - [9.3 · Cointegration](#cointegration)
        - [9.3.1 · Engle Granger Test](#engle-granger-test)
        - [9.3.2 · Johansen Test](#johansen-test)
        - [9.3.3 · VECM Vector Error Correction](#vecm-vector-error-correction)
    - [9.4 · Dynamic Factor Models](#dynamic-factor-models)
- [10 · State Space Models](#state-space-models)
    - [10.1 · State Space Representation](#state-space-representation)
    - [10.2 · Kalman Filter](#kalman-filter)
    - [10.3 · Particle Filters](#particle-filters)
    - [10.4 · Hidden Markov Models](#hidden-markov-models)
    - [10.5 · BSTS Bayesian Structural TS](#bsts-bayesian-structural-ts)
- [11 · Modern Forecasting](#modern-forecasting)
    - [11.1 · Facebook Prophet](#facebook-prophet)
        - [11.1.1 · Prophet Components](#prophet-components)
            - [11.1.1.1 · Trend Models](#trend-models)
            - [11.1.1.2 · Seasonality Models](#seasonality-models)
            - [11.1.1.3 · Holiday Effects](#holiday-effects)
            - [11.1.1.4 · External Regressors](#external-regressors)
        - [11.1.2 · Prophet Hyperparameters](#prophet-hyperparameters)
        - [11.1.3 · Prophet Diagnostics](#prophet-diagnostics)
        - [11.1.4 · Prophet Advanced Features](#prophet-advanced-features)
        - [11.1.5 · Prophet in Production](#prophet-in-production)
    - [11.2 · NeuralProphet](#neuralprophet)
    - [11.3 · AutoML for Time Series](#automl-for-time-series)
    - [11.4 · Ensemble Forecasting](#ensemble-forecasting)
- [12 · Deep Learning for TS](#deep-learning-for-ts)
    - [12.1 · RNN-Based forecasting](#rnn-based-forecasting)
    - [12.2 · CNN Based](#cnn-based)
        - [12.2.1 · 1D CNN](#1d-cnn)
        - [12.2.2 · TCN Temporal Convolutional](#tcn-temporal-convolutional)
        - [12.2.3 · WaveNet](#wavenet)
    - [12.3 · Transformer Based](#transformer-based)
        - [12.3.1 · Temporal Fusion Transformer](#temporal-fusion-transformer)
        - [12.3.2 · Informer](#informer)
        - [12.3.3 · Autoformer](#autoformer)
        - [12.3.4 · PatchTST](#patchtst)
    - [12.4 · N BEATS](#n-beats)
    - [12.5 · DeepAR](#deepar)
    - [12.6 · TimesNet](#timesnet)
- [13 · Specialized Topics](#specialized-topics)
    - [13.1 · Anomaly Detection in TS](#anomaly-detection-in-ts)
    - [13.2 · Change Point Detection](#change-point-detection)
    - [13.3 · Intermittent Demand](#intermittent-demand)
    - [13.4 · Hierarchical Time Series](#hierarchical-time-series)
    - [13.5 · Probabilistic Forecasting](#probabilistic-forecasting)
    - [13.6 · High Frequency Data](#high-frequency-data)
- [14 · Cross Validation for TS](#cross-validation-for-ts)
    - [14.1 · Why Regular CV Fails](#why-regular-cv-fails)
    - [14.2 · Time Series Split](#time-series-split)
        - [14.2.1 · Forward Chaining](#forward-chaining)
        - [14.2.2 · Rolling Window](#rolling-window)
        - [14.2.3 · Expanding Window](#expanding-window)
    - [14.3 · Walk Forward Validation](#walk-forward-validation)
    - [14.4 · Prophet Cross Validation](#prophet-cross-validation)
    - [14.5 · Backtesting Strategies](#backtesting-strategies)
- [15 · Evaluation Metrics](#evaluation-metrics)
    - [15.1 · Point Forecast Metrics](#point-forecast-metrics)
        - [15.1.1 · MAE MSE RMSE](#mae-mse-rmse)
        - [15.1.2 · MAPE sMAPE](#mape-smape)
        - [15.1.3 · MASE RMSSE](#mase-rmsse)
    - [15.2 · Interval Forecast Metrics](#interval-forecast-metrics)
    - [15.3 · Probabilistic Metrics](#probabilistic-metrics)
        - [15.3.1 · CRPS](#crps)
        - [15.3.2 · Quantile Loss](#quantile-loss)
    - [15.4 · Business Metrics](#business-metrics)
- [16 · Feature Engineering for TS](#feature-engineering-for-ts)
    - [16.1 · Lag Features](#lag-features)
    - [16.2 · Rolling Window Features](#rolling-window-features)
    - [16.3 · Date Time Features](#date-time-features)
    - [16.4 · Domain Specific Features](#domain-specific-features)
    - [16.5 · Fourier Features](#fourier-features)
- [17 · Real World Applications](#real-world-applications)
    - [17.1 · Demand Forecasting](#demand-forecasting)
    - [17.2 · Financial Time Series](#financial-time-series)
    - [17.3 · Energy Forecasting](#energy-forecasting)
    - [17.4 · Web Traffic](#web-traffic)
    - [17.5 · IoT Sensors](#iot-sensors)
- [18 · Advanced Concepts](#advanced-concepts)
    - [18.1 · Multi Horizon Forecasting](#multi-horizon-forecasting)
    - [18.2 · Transfer Learning in TS](#transfer-learning-in-ts)
    - [18.3 · Online Learning](#online-learning)
    - [18.4 · Missing Data Handling](#missing-data-handling)
    - [18.5 · Causal Time Series](#causal-time-series)
- [19 · Production Best Practices](#production-best-practices)
    - [19.1 · Model Selection Strategy](#model-selection-strategy)
    - [19.2 · Retraining Strategies](#retraining-strategies)
    - [19.3 · Monitoring and Alerting](#monitoring-and-alerting)
    - [19.4 · Scalability](#scalability)
- [20 · Demand Forecasting](#demand-forecasting-2)
    - [20.1 · Stockouts Promotions and Missing Demand](#stockouts-promotions-and-missing-demand)
    - [20.2 · Rolling Backtest and Baseline Comparison](#rolling-backtest-and-baseline-comparison)
    - [20.3 · Inventory Costs and Forecast Monitoring](#inventory-costs-and-forecast-monitoring)
- [21 · Evaluate a three-step forecast through multiple origins](#practical-case)
- [22 · TIME SERIES BASICS](#time-time-series-basics)
    - [22.1 · Key Characteristics](#time-key-characteristics)
- [23 · TIME SERIES COMPONENTS](#time-time-series-components)
    - [23.1 · Decomposition](#time-decomposition)
- [24 · MOVING AVERAGES](#time-moving-averages)
- [25 · ARIMA MODELS](#time-arima-models)
- [26 · SEASONAL MODELS](#time-seasonal-models)
- [27 · PROPHET AND MODERN METHODS](#time-prophet-and-modern-methods)
    - [27.1 · LSTM for Time Series](#time-lstm-for-time-series)
- [28 · COMPLETE TIME SERIES WORKFLOW](#time-complete-time-series-workflow)

<a id="time-start"></a>
## 01 · Start here

**A time series records values in time order.** Forecasting predicts future values; temporal ML also includes classification, anomaly detection and other tasks where time order matters.

| Decide | Example | Reason |
|---|---|---|
| Target and frequency | Daily orders | Missing dates and zero orders differ |
| Forecast origin | End of Monday | Defines which facts are available |
| Horizon | Next 7 days | One-step and seven-step problems differ |
| Available features | Past sales; known future holidays | Actual future weather is unavailable at forecast time |
| Evaluation window | Repeated future blocks | Random splitting may expose future patterns |

![A dummy series combines trend, weekly seasonality and noise](../../images/curriculum/02-Statistics-and-Data/05-Time-Series/001-time-components.png)

Trend is a long-term movement. Seasonality repeats at a defined period. Residual variation remains after fitted structure. The figure uses deliberately constructed components; real decomposition estimates them and may be uncertain.


<a id="time-worked-process"></a>
## 02 · Follow one complete process

**Forecast next Monday's orders.** Last week's Monday–Sunday orders were [10,12,11,14,18,20,16]. Actual next Monday orders are 13.

| Step | Action | Result |
|---:|---|---|
| 1 | Use seasonal-naive baseline: same weekday last week | Forecast 10 |
| 2 | Wait until the target is observed | Actual 13 |
| 3 | Compute signed residual, actual − forecast | 3 orders |
| 4 | Compute absolute error | 3 orders |
| 5 | Repeat over multiple origins and horizons | One day's error cannot establish model quality |

![Expanding backtests always train on earlier periods and validate on later periods](../../images/curriculum/02-Statistics-and-Data/05-Time-Series/002-time-backtesting.png)

**Backtesting:** fit on earlier periods, forecast the next block, score it, then move forward. Match retraining frequency and feature availability to the intended use. Fit imputation, scaling and model selection inside the training window.

| Concept | What it means | Common mistake |
|---|---|---|
| Weak stationarity | Mean and covariance structure are time-invariant under the definition | Assuming every forecasting model requires it |
| Differencing | Subtract an earlier value to reduce certain nonstationary patterns | Assuming one difference always makes a series stationary |
| ADF / KPSS | Tests with different null hypotheses: unit root / stationarity | Treating non-rejection as proof |
| ACF / PACF | Correlation across lags / after accounting for intervening lags | Selecting ARIMA orders by one visual rule alone |
| Forecast interval | Uncertainty for a future observation under a model | Confusing it with uncertainty only in the mean |
| Intermittent demand | Many zero periods with occasional demand | Using percentage errors with zero denominators |

A centered moving average can use future observations. For forecasting features use trailing windows and correct lags. Recorded sales can be below demand during stockouts; a forecasting model cannot recover unconstrained demand without additional information/assumptions.

Compare MAE/RMSE with a seasonal baseline; use suitable scaled errors for cross-series comparisons. Aggregate errors by horizon and important business segments. Reconcile hierarchical forecasts when totals and components must agree.


<a id="time-time-series-analysis"></a>
## 03 · Time Series Analysis

Time-series foundations, classical and modern models, and forecasting practice in one document.

**⭐ PREDICT THE FUTURE WITH DATA!**
"The best way to predict the future is to create it." - Peter Drucker

**Time to Complete:** 2-3 weeks  
**Difficulty:** ⭐⭐⭐ Medium  
**Interview Weight:** ⭐⭐⭐⭐ VERY HIGH for many DS roles!

---


<a id="practice-compare-a-forecast-across-several-cutoffs"></a>
## 04 · Compare a forecast across several cutoffs

A single test period is one weather day. Rolling cutoffs check whether the same approach works in other conditions.


**Inspect the time axis** → **Choose a baseline and model** → **Read backtests**

Weekly demand has a repeating seven-day pattern in daily observations. Compare the value from seven days ago against a candidate over multiple cutoffs. Score each horizon and inspect promotions and stockouts separately.


| Situation | What to try |
| --- | --- |
| Strong stable seasonal cycle | Start with seasonal naive or smoothing. |
| Residual temporal signal remains | Try a time-series model and check its assumptions. |
| Known future drivers explain demand | Test covariates that are genuinely available. |


<a id="time-series-fundamentals"></a>
## 05 · Time Series Fundamentals

Time-series analysis treats observation order as evidence. Begin by defining a clock, decision horizon, and baseline. The same plot can support explanation, anomaly detection, or forecasting, but each task requires different labels and checks.


<a id="what-is-time-series"></a>
### 5.1 · What is Time Series

![A time series is an ordered sequence of measurements indexed by time. Daily bakery orders, hourly power load, and irregular sensor readings are examples. Decide whether timestamps refer to the event, its recording, or its availability for prediction.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/004-what-is-time-series.png)

A time series is an ordered sequence of measurements indexed by time. Daily bakery orders, hourly power load, and irregular sensor readings are examples. Decide whether timestamps refer to the event, its recording, or its availability for prediction.


<a id="time-series-vs-cross-sectional"></a>
### 5.2 · Time Series vs Cross Sectional

![Cross-sectional data compare units at one period, while a time series tracks values across periods. In a panel, compare many units across time. Nearby observations may be dependent, so treating them as independent can distort both evaluation and inference.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/005-time-series-vs-cross-sectional.png)

Cross-sectional data compare units at one period, while a time series tracks values across periods. In a panel, compare many units across time. Nearby observations may be dependent, so treating them as independent can distort both evaluation and inference.


<a id="types-of-time-series"></a>
### 5.3 · Types of Time Series

![Distinguish regular versus irregular sampling, univariate versus multivariate observations, and one series versus a panel. For example, demand at one shop is univariate, while demand plus prices and weather is multivariate. Irregular sampling may require a model that represents elapsed time.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/006-types-of-time-series.png)

Distinguish regular versus irregular sampling, univariate versus multivariate observations, and one series versus a panel. For example, demand at one shop is univariate, while demand plus prices and weather is multivariate. Irregular sampling may require a model that represents elapsed time.


<a id="time-series-components"></a>
### 5.4 · Time Series Components

A series may contain a trend, repeating seasonal behavior, longer irregular cycles, and a remainder. These components are a useful explanation chosen under assumptions, not separately observed truth. Start by plotting several complete periods.


<a id="trend"></a>
#### 5.4.1 · Trend

![A trend is a sustained change in level. A moving smoother can show gradual growth through noisy daily sales. Abrupt policy changes call for break-aware modeling rather than extending the old slope indefinitely.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/008-trend.png)

A trend is a sustained change in level. A moving smoother can show gradual growth through noisy daily sales. Abrupt policy changes call for break-aware modeling rather than extending the old slope indefinitely.


<a id="seasonality"></a>
#### 5.4.2 · Seasonality

![Seasonality repeats at a known period, such as daily demand within a week. Compare seasonal positions across multiple periods and inspect changes in amplitude. If the effect grows with the series level, consider a multiplicative or transformed representation.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/009-seasonality.png)

Seasonality repeats at a known period, such as daily demand within a week. Compare seasonal positions across multiple periods and inspect changes in amplitude. If the effect grows with the series level, consider a multiplicative or transformed representation.


<a id="cyclical-patterns"></a>
#### 5.4.3 · Cyclical Patterns

![Cyclical behavior rises and falls without a fixed interval, as in some economic conditions. Do not force it into a fixed seasonal period. It can be difficult to estimate from a short history with only one visible cycle.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/010-cyclical-patterns.png)

Cyclical behavior rises and falls without a fixed interval, as in some economic conditions. Do not force it into a fixed seasonal period. It can be difficult to estimate from a short history with only one visible cycle.


<a id="irregular-noise"></a>
#### 5.4.4 · Irregular Noise

![The remainder captures variation left after modeled components. Some of it is noise and some can contain events, measurement errors, or unmodeled dependence. Inspect autocorrelation and outliers before treating residuals as pure randomness.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/011-irregular-noise.png)

The remainder captures variation left after modeled components. Some of it is noise and some can contain events, measurement errors, or unmodeled dependence. Inspect autocorrelation and outliers before treating residuals as pure randomness.


<a id="decomposition-methods"></a>
### 5.5 · Decomposition Methods

Additive decomposition represents an observed series as components that sum. A multiplicative representation may fit seasonal effects that grow with the level. Fit decompositions inside training windows if using components as predictors.


<a id="classical-decomposition"></a>
#### 5.5.1 · Classical Decomposition

![Classical decomposition estimates trend with moving averages and seasonal effects with averages by seasonal position. It is a transparent baseline. Endpoints, outliers, and evolving seasonality can limit its reliability.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/013-classical-decomposition.png)

Classical decomposition estimates trend with moving averages and seasonal effects with averages by seasonal position. It is a transparent baseline. Endpoints, outliers, and evolving seasonality can limit its reliability.


<a id="stl-seasonal-trend-loess"></a>
#### 5.5.2 · STL Seasonal Trend Loess

![STL uses locally weighted smoothing to separate seasonal, trend, and remainder components. Robust fitting can reduce sensitivity to outliers. Choose seasonal and trend smoothness deliberately, and remember that full-series smooths can use future values.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/014-stl-seasonal-trend-loess.png)

STL uses locally weighted smoothing to separate seasonal, trend, and remainder components. Robust fitting can reduce sensitivity to outliers. Choose seasonal and trend smoothness deliberately, and remember that full-series smooths can use future values.


<a id="x-13-arima-seats"></a>
#### 5.5.3 · X 13 ARIMA SEATS

![X-13ARIMA-SEATS supports seasonal adjustment workflows for official statistics using regARIMA preprocessing and alternative adjustment methods. Calendar effects and revisions are important. Verify the adjustment diagnostics and vintage before using the published series. U.S.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/015-x-13-arima-seats.png)

X-13ARIMA-SEATS supports seasonal adjustment workflows for official statistics using regARIMA preprocessing and alternative adjustment methods. Calendar effects and revisions are important. Verify the adjustment diagnostics and vintage before using the published series. [U.S. Census X-13ARIMA-SEATS](https://www.census.gov/data/software/x13as.html)


<a id="time-series-visualization"></a>
### 5.6 · Time Series Visualization

![Plot levels, seasonal subseries, missing intervals, outliers, and relevant events. Use a consistent scale when comparing units, and distinguish missing data from real zeros. Overlay forecast origins and intervals so the time boundary remains visible.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/016-time-series-visualization.png)

Plot levels, seasonal subseries, missing intervals, outliers, and relevant events. Use a consistent scale when comparing units, and distinguish missing data from real zeros. Overlay forecast origins and intervals so the time boundary remains visible.


<a id="stationarity"></a>
## 06 · Stationarity

![A simulated trend makes a series mean rise over time. Taking first differences changes the vertical scale and removes this example’s linear trend.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/017-stationarity.png)

Stable dependence patterns can make modeling easier. Inspect the series before deciding what must be transformed. Stationarity is a property of the assumed process, not a label that a p-value can verify conclusively.

Independent white-noise shocks can have stable mean zero and variance σ². If you add those shocks cumulatively, the random walk has variance tσ² after t steps, so its level is not weakly stationary. First differences recover the shocks in this idealized example.

$$
y_t=y_{t-1}+\varepsilon_t,\qquad \Delta y_t=y_t-y_{t-1}=\varepsilon_t.
$$

Check the forecasting objective before differencing. Fit on historical cutoffs, convert predictions back to level, and measure forecast errors in the original units.

A weekly series grows from about 100 to 200 orders while maintaining a seven-day cycle. The raw mean changes over time. A first difference removes a roughly linear trend, while a seasonal difference compares each weekday to the same weekday one week earlier. Check the transformed series and its autocorrelation, then reconstruct predictions in original units.

**⚠️ CRITICAL CONCEPT FOR TIME SERIES MODELING!**

**💙 What is Stationarity?**
A time series is stationary if its statistical properties don't change over time.

```
Stationary means:
1. Constant mean over time
2. Constant variance over time
3. Constant autocorrelation structure

Why it matters:
Most time series models assume stationarity!
```

**✅ Testing for Stationarity**
```python
from statsmodels.tsa.stattools import adfuller
import matplotlib.pyplot as plt

def test_stationarity(timeseries, title=''):
    """
    Test stationarity using:
    1. Visual inspection (rolling statistics)
    2. Augmented Dickey-Fuller test
    """
    
    print("="*60)
    print(f"STATIONARITY TEST: {title}")
    print("="*60)
    
    # Rolling statistics
    rolling_mean = timeseries.rolling(window=12).mean()
    rolling_std = timeseries.rolling(window=12).std()
    
    # Plot
    fig, ax = plt.subplots(figsize=(14, 6))
    ax.plot(timeseries, label='Original', linewidth=1, alpha=0.7)
    ax.plot(rolling_mean, label='Rolling Mean', linewidth=2, color='red')
    ax.plot(rolling_std, label='Rolling Std', linewidth=2, color='black')
    ax.set_xlabel('Date')
    ax.set_ylabel('Value')
    ax.set_title(f'Rolling Mean & Standard Deviation - {title}')
    ax.legend()
    ax.grid(True, alpha=0.3)
    plt.show()
    
    # Augmented Dickey-Fuller test
    print("\nAugmented Dickey-Fuller Test:")
    result = adfuller(timeseries.dropna())
    
    print(f"ADF Statistic: {result[0]:.6f}")
    print(f"p-value: {result[1]:.6f}")
    print(f"Critical Values:")
    for key, value in result[4].items():
        print(f"  {key}: {value:.3f}")
    
    # Interpretation
    if result[1] <= 0.05:
        print("\n✅ STATIONARY (reject null hypothesis)")
        print("   Series has NO unit root (good for modeling)")
    else:
        print("\n❌ NON-STATIONARY (fail to reject null hypothesis)")
        print("   Series has unit root (needs transformation)")
    
    return result

## Test original series
test_stationarity(df['value'], 'Original Series')
```

**Making Series Stationary**


**✅ Methods to Achieve Stationarity**
```python
import numpy as np
import pandas as pd
from statsmodels.tsa.stattools import adfuller

## 1. DIFFERENCING - Remove trend
## First difference: y_t - y_{t-1}
df['diff_1'] = df['value'].diff()

## Second difference if needed
df['diff_2'] = df['diff_1'].diff()

## Seasonal differencing (period=12 for monthly with yearly seasonality)
df['seasonal_diff'] = df['value'].diff(periods=12)

## Test differenced series
print("First Difference:")
result = adfuller(df['diff_1'].dropna())
print(f"p-value: {result[1]:.6f}")

## 2. LOG TRANSFORMATION - Stabilize variance
df['log_value'] = np.log(df['value'])
df['log_diff'] = df['log_value'].diff()

## 3. DETRENDING - Remove trend
from scipy import signal
detrended = signal.detrend(df['value'])
df['detrended'] = detrended

## 4. MOVING AVERAGE - Smooth out fluctuations
df['ma_7'] = df['value'].rolling(window=7).mean()
df['ma_diff'] = df['value'] - df['ma_7']

## Visualize transformations
fig, axes = plt.subplots(3, 2, figsize=(14, 12))

## Original
axes[0, 0].plot(df.index, df['value'])
axes[0, 0].set_title('Original')
axes[0, 0].grid(True, alpha=0.3)

## First difference
axes[0, 1].plot(df.index, df['diff_1'])
axes[0, 1].set_title('First Difference')
axes[0, 1].grid(True, alpha=0.3)

## Log transform
axes[1, 0].plot(df.index, df['log_value'])
axes[1, 0].set_title('Log Transform')
axes[1, 0].grid(True, alpha=0.3)

## Log difference
axes[1, 1].plot(df.index, df['log_diff'])
axes[1, 1].set_title('Log Difference')
axes[1, 1].grid(True, alpha=0.3)

## Detrended
axes[2, 0].plot(df.index, df['detrended'])
axes[2, 0].set_title('Detrended')
axes[2, 0].grid(True, alpha=0.3)

## MA subtraction
axes[2, 1].plot(df.index, df['ma_diff'])
axes[2, 1].set_title('MA Subtraction')
axes[2, 1].grid(True, alpha=0.3)

plt.tight_layout()
plt.show()
```

---


<a id="concept-of-stationarity"></a>
### 6.1 · Concept of Stationarity

![Weak stationarity means a finite constant mean and variance, and covariance that depends on lag rather than calendar time. A repeating weekly mean usually violates this condition in the raw series. Modeling predictable seasonal structure can leave a more stable residual.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/018-concept-of-stationarity.png)

Weak stationarity means a finite constant mean and variance, and covariance that depends on lag rather than calendar time. A repeating weekly mean usually violates this condition in the raw series. Modeling predictable seasonal structure can leave a more stable residual.


<a id="testing-for-stationarity"></a>
### 6.2 · Testing for Stationarity

Use visual evidence and complementary tests, and choose whether to include a constant or deterministic trend. Small samples and structural breaks can make results ambiguous. Check whether the resulting specification actually forecasts better.


<a id="adf-test"></a>
#### 6.2.1 · ADF Test

![The augmented Dickey–Fuller test uses a unit root as its null and includes lagged differences to account for serial dependence. Rejection supports the selected alternative under the model specification. Failure to reject does not establish a unit root.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/020-adf-test.png)

The augmented Dickey–Fuller test uses a unit root as its null and includes lagged differences to account for serial dependence. Rejection supports the selected alternative under the model specification. Failure to reject does not establish a unit root.


<a id="kpss-test"></a>
#### 6.2.2 · KPSS Test

![KPSS uses level or trend stationarity as the null, depending on specification. A rejection suggests departures from that kind of stationarity. Its null differs from ADF, so reviewing both can expose uncertainty rather than forcing agreement.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/021-kpss-test.png)

KPSS uses level or trend stationarity as the null, depending on specification. A rejection suggests departures from that kind of stationarity. Its null differs from ADF, so reviewing both can expose uncertainty rather than forcing agreement.


<a id="pp-test"></a>
#### 6.2.3 · PP Test

![Phillips–Perron tests a unit-root null while adjusting test statistics for serial correlation and heteroskedasticity. It offers another diagnostic when dependent errors are plausible. Results still depend on deterministic terms and bandwidth choices.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/022-pp-test.png)

Phillips–Perron tests a unit-root null while adjusting test statistics for serial correlation and heteroskedasticity. It offers another diagnostic when dependent errors are plausible. Results still depend on deterministic terms and bandwidth choices.


<a id="zivot-andrews-test"></a>
#### 6.2.4 · Zivot Andrews Test

![Zivot–Andrews tests a unit-root null against an alternative allowing a single break in the deterministic part. It helps when changes in level or trend threaten standard test interpretation. Several breaks or changing variance need a broader diagnostic.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/023-zivot-andrews-test.png)

Zivot–Andrews tests a unit-root null against an alternative allowing a single break in the deterministic part. It helps when changes in level or trend threaten standard test interpretation. Several breaks or changing variance need a broader diagnostic.


<a id="making-time-series-stationary"></a>
### 6.3 · Making Time Series Stationary

Identify the departure first: deterministic trend, seasonal variation, changing spread, breaks, or stochastic persistence. Transform only what the model needs and preserve information needed to reconstruct forecasts. Check the residuals after each change.


<a id="differencing"></a>
#### 6.3.1 · Differencing

![First difference subtracts the previous value, and seasonal differencing subtracts the previous cycle's value. This can remove persistent stochastic level movements or seasonal behavior. Too many differences add noise and can induce negative lag-one autocorrelation.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/025-differencing.png)

First difference subtracts the previous value, and seasonal differencing subtracts the previous cycle's value. This can remove persistent stochastic level movements or seasonal behavior. Too many differences add noise and can induce negative lag-one autocorrelation.


<a id="detrending"></a>
#### 6.3.2 · Detrending

![Detrending subtracts an estimated deterministic component such as a linear slope. It is more natural when deviations revert around a trend rather than when changes accumulate as a random walk. Refit the trend separately in each validation window.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/026-detrending.png)

Detrending subtracts an estimated deterministic component such as a linear slope. It is more natural when deviations revert around a trend rather than when changes accumulate as a random walk. Refit the trend separately in each validation window.


<a id="log-transformation"></a>
#### 6.3.3 · Log Transformation

![A log transform can make multiplicative changes additive and reduce level-dependent spread for positive values. Forecasts transformed back to original units require care because the exponent of a mean log forecast need not be the mean on the original scale.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/027-log-transformation.png)

A log transform can make multiplicative changes additive and reduce level-dependent spread for positive values. Forecasts transformed back to original units require care because the exponent of a mean log forecast need not be the mean on the original scale.


<a id="box-cox-transformation"></a>
#### 6.3.4 · Box Cox Transformation

![Box–Cox is a family of power transforms that includes log as a limiting case. It is commonly used with positive data to stabilize variance. Choose its parameter within training, handle zeros explicitly, and assess performance after back-transformation.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/028-box-cox-transformation.png)

Box–Cox is a family of power transforms that includes log as a limiting case. It is commonly used with positive data to stabilize variance. Choose its parameter within training, handle zeros explicitly, and assess performance after back-transformation.


<a id="unit-root-tests"></a>
### 6.4 · Unit Root Tests

![Unit-root tests help distinguish a persistent stochastic component from a reverting process under specified assumptions. Compare ADF or PP with KPSS and document deterministic terms and breaks. Combine test results with out-of-sample performance before deciding to difference.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/029-unit-root-tests.png)

Unit-root tests help distinguish a persistent stochastic component from a reverting process under specified assumptions. Compare ADF or PP with KPSS and document deterministic terms and breaks. Combine test results with out-of-sample performance before deciding to difference.


<a id="autocorrelation"></a>
## 07 · Autocorrelation

Autocorrelation describes how an observation relates to earlier values in the same series. It helps identify lags, seasonality, and residual dependence. Nonstationary trends can create large correlations without a useful lag model.


<a id="acf-autocorrelation-function"></a>
### 7.1 · ACF Autocorrelation Function

![Autocorrelation of a simulated stationary 7-day cycle shows peaks again at lags 7, 14, and 21.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/031-acf-autocorrelation-function.png)

The autocorrelation function estimates correlation between values separated by a lag. Peaks at lag seven and fourteen can suggest weekly effects in daily data. Inspect ACF on appropriately transformed data or model residuals so trend does not dominate.

For daily orders, ACF peaks at lags 7 and 14 can indicate a weekly relationship. A drifting trend can also create large positive correlations across many nearby lags. Compare the raw and detrended series, inspect multiple candidate lags with domain knowledge, and validate with a later-time seasonal-naive baseline.


<a id="pacf-partial-autocorrelation"></a>
### 7.2 · PACF Partial Autocorrelation

![Partial autocorrelation estimates an association at a lag after controlling for intervening lags. It can guide autoregressive order when textbook assumptions approximately apply. Sampling variation and mixed ARMA dynamics make visual cutoffs imperfect.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/032-pacf-partial-autocorrelation.png)

Partial autocorrelation estimates an association at a lag after controlling for intervening lags. It can guide autoregressive order when textbook assumptions approximately apply. Sampling variation and mixed ARMA dynamics make visual cutoffs imperfect.


<a id="cross-correlation-function"></a>
### 7.3 · Cross Correlation Function

![Cross-correlation compares shifted versions of two series, such as temperature and power load. Verify your sign convention and consider detrending or prewhitening. Shared seasonality or common causes do not establish forecasting causality.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/033-cross-correlation-function.png)

Cross-correlation compares shifted versions of two series, such as temperature and power load. Verify your sign convention and consider detrending or prewhitening. Shared seasonality or common causes do not establish forecasting causality.


<a id="ljung-box-test"></a>
### 7.4 · Ljung Box Test

![The Ljung–Box test asks whether a set of residual autocorrelations is jointly consistent with zero under its approximation. Choose lags related to the sampling period and allow for fitted model degrees of freedom. A non-rejection is only one diagnostic.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/034-ljung-box-test.png)

The Ljung–Box test asks whether a set of residual autocorrelations is jointly consistent with zero under its approximation. Choose lags related to the sampling period and allow for fitted model degrees of freedom. A non-rejection is only one diagnostic.


<a id="durbin-watson-test"></a>
### 7.5 · Durbin Watson Test

![Durbin–Watson approximately detects lag-one serial correlation in certain regression residuals. A value around two corresponds to little first-order correlation in the sample. Lagged dependent variables and more complex structures can violate standard assumptions.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/035-durbin-watson-test.png)

Durbin–Watson approximately detects lag-one serial correlation in certain regression residuals. A value around two corresponds to little first-order correlation in the sample. Lagged dependent variables and more complex structures can violate standard assumptions.


<a id="classical-models"></a>
## 08 · Classical Models

Classical methods provide cheap baselines and directly model level, seasonality, or autocorrelation. Start simple and justify complexity with rolling-origin errors. Fit equivalent horizons and data boundaries for every candidate.


<a id="moving-average-models"></a>
### 8.1 · Moving Average Models

![A rolling mean smooths recent observations and can forecast a slowly changing local level. A long window reduces noise but reacts slowly after jumps. Distinguish this smoothing baseline from a moving-average error model.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/037-moving-average-models.png)

A rolling mean smooths recent observations and can forecast a slowly changing local level. A long window reduces noise but reacts slowly after jumps. Distinguish this smoothing baseline from a moving-average error model.


<a id="exponential-smoothing"></a>
### 8.2 · Exponential Smoothing

Exponential smoothing gives progressively less weight to older observations. Different variants update level, trend, or seasonal state. It is useful when interpretable evolving components match the series and external signals are limited.


<a id="simple-exponential-smoothing"></a>
#### 8.2.1 · Simple Exponential Smoothing

![Simple exponential smoothing updates the current level as a weighted blend of the latest observation and the previous estimate. It forecasts a flat level and is suitable for no systematic trend or seasonality. Compare with a repeat-last baseline.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/039-simple-exponential-smoothing.png)

Simple exponential smoothing updates the current level as a weighted blend of the latest observation and the previous estimate. It forecasts a flat level and is suitable for no systematic trend or seasonality. Compare with a repeat-last baseline.

**Worked process — Exponential smoothing updates a level with the latest error**

![Exponential smoothing updates a level with the latest error. Previous level=100; observation=120; alpha=.3. New level=.3×120+.7×100=106. Equivalently old level 100 plus .3×error 20=106. Without trend or seasonality, the next forecast is 106 until another observation updates the state.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/150-simple-exponential-smoothing-worked-calculation.png)

Previous level=100; observation=120; alpha=.3.

The displayed state or coefficients are specified to expose one forecast/update calculation. Training or parameter estimation uses earlier observations under the model’s fitting procedure.

New level=.3×120+.7×100=106. Equivalently old level 100 plus .3×error 20=106.

Without trend or seasonality, the next forecast is 106 until another observation updates the state.

**When this helps.** Fit and compare using rolling origins and the actual forecast horizon. Inspect residual behavior against the model assumptions.

**Check before applying.** One correctly computed update does not establish that the model fits the series. Record transformation, initialization, and information cutoff.


<a id="holts-linear-trend"></a>
#### 8.2.2 · Holts Linear Trend

![Holt's method separately updates level and slope. A damped trend can prevent a short-lived slope from extrapolating indefinitely. Check long horizons for unrealistic growth or decline.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/040-holts-linear-trend.png)

Holt's method separately updates level and slope. A damped trend can prevent a short-lived slope from extrapolating indefinitely. Check long horizons for unrealistic growth or decline.

**Worked process — Holt’s method updates level and trend separately**

![Holt’s method updates level and trend separately. Level=100, trend=2, new y=110; alpha=.3, beta=.2. New level=.3×110+.7×(100+2)=104.4. New trend=.2×(104.4−100)+.8×2=2.48. One-step forecast=104.4+2.48=106.88; two-step forecast=104.4+2×2.48=109.36.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/151-holts-linear-trend-worked-calculation.png)

Level=100, trend=2, new y=110; alpha=.3, beta=.2.

The displayed state or coefficients are specified to expose one forecast/update calculation. Training or parameter estimation uses earlier observations under the model’s fitting procedure.

New level=.3×110+.7×(100+2)=104.4. New trend=.2×(104.4−100)+.8×2=2.48.

One-step forecast=104.4+2.48=106.88; two-step forecast=104.4+2×2.48=109.36.

**When this helps.** Fit and compare using rolling origins and the actual forecast horizon. Inspect residual behavior against the model assumptions.

**Check before applying.** One correctly computed update does not establish that the model fits the series. Record transformation, initialization, and information cutoff.


<a id="holts-winters-seasonal"></a>
#### 8.2.3 · Holts Winters Seasonal

![Holt–Winters adds a seasonal component to level and trend. Use additive seasonality when swings have similar size across levels, and consider multiplicative seasonality for positive values with level-dependent amplitude. Fit complete cycles when possible.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/041-holts-winters-seasonal.png)

Holt–Winters adds a seasonal component to level and trend. Use additive seasonality when swings have similar size across levels, and consider multiplicative seasonality for positive values with level-dependent amplitude. Fit complete cycles when possible.


<a id="ets-framework"></a>
#### 8.2.4 · ETS Framework

![ETS names error, trend, and seasonal choices in a state-space model family. It supports probabilistic forecasts from a specified observation process. Compare candidate forms on the same transformed data and evaluate interval coverage.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/042-ets-framework.png)

ETS names error, trend, and seasonal choices in a state-space model family. It supports probabilistic forecasts from a specified observation process. Compare candidate forms on the same transformed data and evaluate interval coverage.


<a id="arima-family"></a>
### 8.3 · ARIMA Family

ARIMA models dependence after possible differencing using past values and past innovations. Choose seasonal orders when appropriate and inspect residual autocorrelation. Benchmark against simple seasonal and smoothing methods.


<a id="ar-autoregressive"></a>
#### 8.3.1 · AR Autoregressive

![An autoregression predicts from previous observations. An AR(1) model expresses the current deviation as a multiple of the previous deviation plus an innovation. Stable reversion requires magnitude of the coefficient below one in the simple AR(1) case.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/044-ar-autoregressive.png)

An autoregression predicts from previous observations. An AR(1) model expresses the current deviation as a multiple of the previous deviation plus an innovation. Stable reversion requires magnitude of the coefficient below one in the simple AR(1) case.

**Worked process — An AR model predicts from its observed lags**

![An AR model predicts from its observed lags. Declared AR(1): y_next=2+.8*y_current; current=10. First forecast=2+.8×10=10. Recursive second forecast=2+.8×10=10. The process stays at the fixed point 2/(1−.8)=10 in this specific zero-shock forecast.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/152-ar-autoregressive-worked-calculation.png)

Declared AR(1): y_next=2+.8*y_current; current=10.

The displayed state or coefficients are specified to expose one forecast/update calculation. Training or parameter estimation uses earlier observations under the model’s fitting procedure.

First forecast=2+.8×10=10. Recursive second forecast=2+.8×10=10.

The process stays at the fixed point 2/(1−.8)=10 in this specific zero-shock forecast.

**When this helps.** Fit and compare using rolling origins and the actual forecast horizon. Inspect residual behavior against the model assumptions.

**Check before applying.** One correctly computed update does not establish that the model fits the series. Record transformation, initialization, and information cutoff.


<a id="ma-moving-average"></a>
#### 8.3.2 · MA Moving Average

![An MA(q) model combines current and earlier innovations. Here moving average refers to an error structure rather than averaging observed values. It can represent shocks that affect several successive observations before fading.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/045-ma-moving-average.png)

An MA(q) model combines current and earlier innovations. Here moving average refers to an error structure rather than averaging observed values. It can represent shocks that affect several successive observations before fading.

**Worked process — A moving-average model uses past innovations**

![A moving-average model uses past innovations. Declared MA(1): y_t=10+e_t+.5e_prev; latest e=2. For the next step, expected fresh innovation is zero. Forecast=10+.5×2=11. At horizon 2, both future innovations have expected zero, giving forecast 10 under the stated model.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/153-ma-moving-average-worked-calculation.png)

Declared MA(1): y_t=10+e_t+.5e_prev; latest e=2.

The displayed state or coefficients are specified to expose one forecast/update calculation. Training or parameter estimation uses earlier observations under the model’s fitting procedure.

For the next step, expected fresh innovation is zero. Forecast=10+.5×2=11.

At horizon 2, both future innovations have expected zero, giving forecast 10 under the stated model.

**When this helps.** Fit and compare using rolling origins and the actual forecast horizon. Inspect residual behavior against the model assumptions.

**Check before applying.** One correctly computed update does not establish that the model fits the series. Record transformation, initialization, and information cutoff.


<a id="arma-models"></a>
#### 8.3.3 · ARMA Models

![ARMA combines autoregressive and moving-average terms for an approximately stationary series. It can describe a richer autocorrelation pattern with fewer terms than a long pure AR model. Check parameter identifiability and residuals.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/046-arma-models.png)

ARMA combines autoregressive and moving-average terms for an approximately stationary series. It can describe a richer autocorrelation pattern with fewer terms than a long pure AR model. Check parameter identifiability and residuals.


<a id="arima-models"></a>
#### 8.3.4 · ARIMA Models

![ARIMA(p,d,q) combines autoregression and moving-average innovations with d differences. Fit on the transformed process and reconstruct levels when forecasting. Avoid adding differences merely to force a test result.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/047-arima-models.png)

ARIMA(p,d,q) combines autoregression and moving-average innovations with d differences. Fit on the transformed process and reconstruct levels when forecasting. Avoid adding differences merely to force a test result.

**Worked process — ARIMA forecasts a transformed series then reconstructs levels**

![ARIMA forecasts a transformed series then reconstructs levels. Last level=100; forecast first difference=3 for the next two steps. First level=100+3=103. Next level=103+3=106. The integrated path sums forecast changes. Forecast levels=(103,106). Uncertainty also accumulates through the integration step.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/154-arima-models-worked-calculation.png)

Last level=100; forecast first difference=3 for the next two steps.

The displayed state or coefficients are specified to expose one forecast/update calculation. Training or parameter estimation uses earlier observations under the model’s fitting procedure.

First level=100+3=103. Next level=103+3=106. The integrated path sums forecast changes.

Forecast levels=[103,106]. Uncertainty also accumulates through the integration step.

**When this helps.** Fit and compare using rolling origins and the actual forecast horizon. Inspect residual behavior against the model assumptions.

**Check before applying.** One correctly computed update does not establish that the model fits the series. Record transformation, initialization, and information cutoff.


<a id="sarima-seasonal"></a>
#### 8.3.5 · SARIMA Seasonal

![SARIMA adds seasonal orders and a period to ARIMA. For monthly data, seasonal differencing can compare the same month across years. Validate that enough seasonal cycles exist and that seasonality remains stable.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/048-sarima-seasonal.png)

SARIMA adds seasonal orders and a period to ARIMA. For monthly data, seasonal differencing can compare the same month across years. Validate that enough seasonal cycles exist and that seasonality remains stable.


<a id="sarimax-with-exogenous"></a>
#### 8.3.6 · SARIMAX with Exogenous

![SARIMAX combines regression inputs with autocorrelated disturbances and optional seasonal structure. Regressors for future horizons must be known, scenario-based, or forecast separately. Compare gains from the extra signal using realistic input vintages.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/049-sarimax-with-exogenous.png)

SARIMAX combines regression inputs with autocorrelated disturbances and optional seasonal structure. Regressors for future horizons must be known, scenario-based, or forecast separately. Compare gains from the extra signal using realistic input vintages.


<a id="auto-arima"></a>
#### 8.3.7 · Auto ARIMA

![Auto ARIMA searches candidate orders under chosen constraints and a score such as AICc. Check whether residuals and the selected specification make sense. Automatic search saves iteration time but does not define a realistic backtest.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/050-auto-arima.png)

Auto ARIMA searches candidate orders under chosen constraints and a score such as AICc. Check whether residuals and the selected specification make sense. Automatic search saves iteration time but does not define a realistic backtest.


<a id="information-criteria"></a>
### 8.4 · Information Criteria

![AIC balances model fit against parameter count. AICc adds a small-sample correction, and BIC penalizes parameters more strongly as sample size grows. Compare comparable likelihoods on the same data, then confirm predictive suitability with held-out origins.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/051-information-criteria.png)

AIC balances model fit against parameter count. AICc adds a small-sample correction, and BIC penalizes parameters more strongly as sample size grows. Compare comparable likelihoods on the same data, then confirm predictive suitability with held-out origins.


<a id="multivariate-time-series"></a>
## 09 · Multivariate Time Series

Multivariate models forecast related series together or use other series as inputs. Joint models can capture delayed interactions but require more data and are harder to constrain. Test whether an extra signal would actually be available at forecast time.


<a id="var-vector-autoregression"></a>
### 9.1 · VAR Vector Autoregression

![VAR regresses each stationary series on past values of all series. It can represent interactions such as sales followed by inventory changes. Parameters grow rapidly with the number of variables and lags, so regularize or reduce dimension when necessary.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/053-var-vector-autoregression.png)

VAR regresses each stationary series on past values of all series. It can represent interactions such as sales followed by inventory changes. Parameters grow rapidly with the number of variables and lags, so regularize or reduce dimension when necessary.


<a id="varma-models"></a>
### 9.2 · VARMA Models

![VARMA adds moving-average innovations to a vector autoregression. It can capture joint transient effects with fewer lags, but identification and fitting can be difficult. Compare with VAR or state-space baselines before adopting it.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/054-varma-models.png)

VARMA adds moving-average innovations to a vector autoregression. It can capture joint transient effects with fewer lags, but identification and fitting can be difficult. Compare with VAR or state-space baselines before adopting it.


<a id="cointegration"></a>
### 9.3 · Cointegration

Cointegration means a linear combination of nonstationary series can remain stationary under a suitable integration structure. It suggests an equilibrium relation with short-term deviations. High correlation between trends alone is not evidence of cointegration.


<a id="engle-granger-test"></a>
#### 9.3.1 · Engle Granger Test

![Engle–Granger estimates a long-run relation and checks whether its residual is stationary using appropriate critical values. It is a useful simple diagnostic for one relation. The normalization and treatment of deterministic terms can affect the result.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/056-engle-granger-test.png)

Engle–Granger estimates a long-run relation and checks whether its residual is stationary using appropriate critical values. It is a useful simple diagnostic for one relation. The normalization and treatment of deterministic terms can affect the result.


<a id="johansen-test"></a>
#### 9.3.2 · Johansen Test

![Johansen procedures estimate the cointegration rank in a multivariate system. They can distinguish several equilibrium relations rather than testing one prespecified combination. Results are sensitive to lag order, deterministic terms, and sample size.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/057-johansen-test.png)

Johansen procedures estimate the cointegration rank in a multivariate system. They can distinguish several equilibrium relations rather than testing one prespecified combination. Results are sensitive to lag order, deterministic terms, and sample size.


<a id="vecm-vector-error-correction"></a>
#### 9.3.3 · VECM Vector Error Correction

![A VECM combines changes and lagged deviations from equilibrium. The error-correction term describes adjustment after a disequilibrium. Use it after establishing a plausible cointegration structure, and validate forecast gains against differenced and univariate baselines.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/058-vecm-vector-error-correction.png)

A VECM combines changes and lagged deviations from equilibrium. The error-correction term describes adjustment after a disequilibrium. Use it after establishing a plausible cointegration structure, and validate forecast gains against differenced and univariate baselines.


<a id="dynamic-factor-models"></a>
### 9.4 · Dynamic Factor Models

![A dynamic factor model uses a few evolving latent factors to summarize shared variation across many series. It can forecast high-dimensional panels without a separate lag coefficient for every pair. Interpret factor orientation cautiously and inspect series-specific departures.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/059-dynamic-factor-models.png)

A dynamic factor model uses a few evolving latent factors to summarize shared variation across many series. It can forecast high-dimensional panels without a separate lag coefficient for every pair. Interpret factor orientation cautiously and inspect series-specific departures.


<a id="state-space-models"></a>
## 10 · State Space Models

State-space models describe an unobserved state that evolves and emits noisy measurements. This separates underlying movement from observation errors. They can update forecasts as data arrive and can handle some missing observations explicitly.


<a id="state-space-representation"></a>
### 10.1 · State Space Representation

![Specify a transition for the latent state and an observation model given that state. An inventory-demand example might use an evolving level observed through noisy daily counts. Distinguish process noise from observation noise when explaining uncertainty.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/061-state-space-representation.png)

Specify a transition for the latent state and an observation model given that state. An inventory-demand example might use an evolving level observed through noisy daily counts. Distinguish process noise from observation noise when explaining uncertainty.


<a id="kalman-filter"></a>
### 10.2 · Kalman Filter

![The Kalman filter recursively predicts and updates a state in a linear Gaussian model. When a new sensor value arrives, the update balances its uncertainty with that of the prior state. Nonlinear or non-Gaussian cases may require approximate filters.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/062-kalman-filter.png)

The Kalman filter recursively predicts and updates a state in a linear Gaussian model. When a new sensor value arrives, the update balances its uncertainty with that of the prior state. Nonlinear or non-Gaussian cases may require approximate filters.

**Worked process — A Kalman update blends a prediction with a noisy observation**

![A Kalman update blends a prediction with a noisy observation. Predicted state=10; predicted variance=4; measurement=13; measurement variance=9. Gain K=4/(4+9)=.307692. New state=10+K×(13−10)=10.923077. Posterior variance=(1−K)×4=2.769231 for this scalar identity-observation update.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/155-kalman-filter-worked-calculation.png)

Predicted state=10; predicted variance=4; measurement=13; measurement variance=9.

The displayed state or coefficients are specified to expose one forecast/update calculation. Training or parameter estimation uses earlier observations under the model’s fitting procedure.

Gain K=4/(4+9)=.307692. New state=10+K×(13−10)=10.923077.

Posterior variance=(1−K)×4=2.769231 for this scalar identity-observation update.

**When this helps.** Fit and compare using rolling origins and the actual forecast horizon. Inspect residual behavior against the model assumptions.

**Check before applying.** One correctly computed update does not establish that the model fits the series. Record transformation, initialization, and information cutoff.


<a id="particle-filters"></a>
### 10.3 · Particle Filters

![Particle filters approximate state uncertainty with weighted samples. They can handle nonlinear and non-Gaussian dynamics at higher compute cost. Watch for weight degeneracy and verify that resampling preserves enough diversity.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/063-particle-filters.png)

Particle filters approximate state uncertainty with weighted samples. They can handle nonlinear and non-Gaussian dynamics at higher compute cost. Watch for weight degeneracy and verify that resampling preserves enough diversity.


<a id="hidden-markov-models"></a>
### 10.4 · Hidden Markov Models

![Hidden Markov models assume discrete latent states with Markov transitions and state-dependent emissions. They can describe regimes such as quiet and busy periods. A decoded regime is a model interpretation, so validate it against external events and future prediction.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/064-hidden-markov-models.png)

Hidden Markov models assume discrete latent states with Markov transitions and state-dependent emissions. They can describe regimes such as quiet and busy periods. A decoded regime is a model interpretation, so validate it against external events and future prediction.


<a id="bsts-bayesian-structural-ts"></a>
### 10.5 · BSTS Bayesian Structural TS

![Bayesian structural time-series models represent components such as local trend and seasonality with uncertainty. They can combine prior knowledge and observed evidence. Counterfactual analyses require stable relationships and comparison series unaffected by the intervention.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/065-bsts-bayesian-structural-ts.png)

Bayesian structural time-series models represent components such as local trend and seasonality with uncertainty. They can combine prior knowledge and observed evidence. Counterfactual analyses require stable relationships and comparison series unaffected by the intervention.


<a id="modern-forecasting"></a>
## 11 · Modern Forecasting

Modern models expand the menu beyond manually selected smoothing and ARIMA. Compare their gains against simple baselines with the same feature availability and horizon. Strong in-sample flexibility does not establish forecast value.


<a id="facebook-prophet"></a>
### 11.1 · Facebook Prophet

Prophet models trends, seasonalities, holidays, and optional regressors in an additive or partly multiplicative setup. It can be easy to inspect for business series with a calendar. Test it against seasonal naive and check performance when patterns shift. [Prophet documentation](https://github.com/meta/prophet)


<a id="prophet-components"></a>
#### 11.1.1 · Prophet Components

Separate the trend, repeating effects, and special events so each can be diagnosed. Multiple explanations can overlap, for instance a promotion recurring around the same holiday. Assess component stability across forecast origins.


<a id="trend-models"></a>
##### 11.1.1.1 · Trend Models

![Prophet can represent changes in trend using candidate changepoints. Flexibility allows it to react to sustained shifts but may also chase recent noise. Evaluate future-looking segments and inspect assumptions about whether the last growth rate continues.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/069-trend-models.png)

Prophet can represent changes in trend using candidate changepoints. Flexibility allows it to react to sustained shifts but may also chase recent noise. Evaluate future-looking segments and inspect assumptions about whether the last growth rate continues.


<a id="seasonality-models"></a>
##### 11.1.1.2 · Seasonality Models

![Fourier terms can represent repeating patterns for plausible periods. Higher order allows more complex shapes at greater risk of overfit. Use multiple observed cycles and compare the seasonal curve with actual data.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/070-seasonality-models.png)

Fourier terms can represent repeating patterns for plausible periods. Higher order allows more complex shapes at greater risk of overfit. Use multiple observed cycles and compare the seasonal curve with actual data.


<a id="holiday-effects"></a>
##### 11.1.1.3 · Holiday Effects

![Named holiday features allow event-specific adjustments around known dates. Encode relevant regions and special trading calendars. If an event occurs very few times, its estimated effect may be unstable.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/071-holiday-effects.png)

Named holiday features allow event-specific adjustments around known dates. Encode relevant regions and special trading calendars. If an event occurs very few times, its estimated effect may be unstable.


<a id="external-regressors"></a>
##### 11.1.1.4 · External Regressors

![Additional regressors can represent prices or planned promotions. Values for future predictions must be known, scenario-based, or forecasted. A test using realized future regressors can overstate accuracy. Prophet seasonality, holidays, and regressors](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/072-external-regressors.png)

Additional regressors can represent prices or planned promotions. Values for future predictions must be known, scenario-based, or forecasted. A test using realized future regressors can overstate accuracy. [Prophet seasonality, holidays, and regressors](https://facebook.github.io/prophet/docs/seasonality%2C_holiday_effects%2C_and_regressors.html)


<a id="prophet-hyperparameters"></a>
#### 11.1.2 · Prophet Hyperparameters

![Tune trend flexibility, seasonality flexibility, and related model choices inside historical cutoffs. A setting that looks good on the complete past can generalize poorly. Keep extra regressors and future-data availability consistent across candidates.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/073-prophet-hyperparameters.png)

Tune trend flexibility, seasonality flexibility, and related model choices inside historical cutoffs. A setting that looks good on the complete past can generalize poorly. Keep extra regressors and future-data availability consistent across candidates.


<a id="prophet-diagnostics"></a>
#### 11.1.3 · Prophet Diagnostics

![Review errors by forecast horizon, time period, and business slice. Inspect component plots and compare interval coverage to the nominal level. Rolling cutoffs test how a model would have performed when later data were still unknown.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/074-prophet-diagnostics.png)

Review errors by forecast horizon, time period, and business slice. Inspect component plots and compare interval coverage to the nominal level. Rolling cutoffs test how a model would have performed when later data were still unknown.


<a id="prophet-advanced-features"></a>
#### 11.1.4 · Prophet Advanced Features

![Multiplicative seasonality represents effects proportional to trend level, while conditional seasonality can model patterns active in specific situations. Use them when supported by the decision and observations, then verify that the condition can be known beforehand.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/075-prophet-advanced-features.png)

Multiplicative seasonality represents effects proportional to trend level, while conditional seasonality can model patterns active in specific situations. Use them when supported by the decision and observations, then verify that the condition can be known beforehand.


<a id="prophet-in-production"></a>
#### 11.1.5 · Prophet in Production

![Version holiday calendars, regressor scenarios, and observability alongside the fitted model. Monitor data freshness, missing regressor values, and errors by horizon. A clear baseline and rollback help when a scheduled forecast becomes unreliable.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/076-prophet-in-production.png)

Version holiday calendars, regressor scenarios, and observability alongside the fitted model. Monitor data freshness, missing regressor values, and errors by horizon. A clear baseline and rollback help when a scheduled forecast becomes unreliable.


<a id="neuralprophet"></a>
### 11.2 · NeuralProphet

![NeuralProphet extends decomposable forecasting ideas with trainable components such as autoregression. It may help when lag effects matter but components should remain inspectable. Evaluate training stability and compare with simpler regression and Prophet baselines.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/077-neuralprophet.png)

NeuralProphet extends decomposable forecasting ideas with trainable components such as autoregression. It may help when lag effects matter but components should remain inspectable. Evaluate training stability and compare with simpler regression and Prophet baselines.


<a id="automl-for-time-series"></a>
### 11.3 · AutoML for Time Series

![Forecasting AutoML runs model and parameter search under an evaluation budget. Specify cutoffs, known future features, hierarchy, and loss before the search. An automated winner is only as meaningful as those constraints.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/078-automl-for-time-series.png)

Forecasting AutoML runs model and parameter search under an evaluation budget. Specify cutoffs, known future features, hierarchy, and loss before the search. An automated winner is only as meaningful as those constraints.


<a id="ensemble-forecasting"></a>
### 11.4 · Ensemble Forecasting

![A forecast ensemble averages or combines different predictions. It can reduce variance when members make partly independent errors. Fit combination weights on earlier forecast cases and compare with equal weights to avoid overfitting a small validation set.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/079-ensemble-forecasting.png)

A forecast ensemble averages or combines different predictions. It can reduce variance when members make partly independent errors. Fit combination weights on earlier forecast cases and compare with equal weights to avoid overfitting a small validation set.


<a id="deep-learning-for-ts"></a>
## 12 · Deep Learning for TS

Deep forecasting can share representations across large panels and use nonlinear covariate interactions. It generally requires stronger data and compute support than classical baselines. Compare horizons, calibration, and runtime, and check short or sparsely observed series explicitly.


<a id="rnn-based-forecasting"></a>
### 12.1 · RNN-Based forecasting

![An RNN represents sequence history in an evolving hidden state. It can model ordered patterns without manually choosing every lag. Use a simple lag-based model as a control and check whether useful context survives long sequences.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/081-rnn-based-forecasting.png)

An RNN represents sequence history in an evolving hidden state. It can model ordered patterns without manually choosing every lag. Use a simple lag-based model as a control and check whether useful context survives long sequences.

→ 02-Recurrent-Neural-Networks.md#regression-example


<a id="cnn-based"></a>
### 12.2 · CNN Based

Convolutions capture local sequence patterns with shared filters. Dilation or deeper stacks extend the receptive field. They are efficient when local shape matters, but the architecture must let the needed history reach the prediction.


<a id="1d-cnn"></a>
#### 12.2.1 · 1D CNN

![A one-dimensional CNN slides filters over ordered values. For forecasting, ensure each output only sees inputs available at that forecast origin. Compare short filters for local spikes with wider or dilated filters for slower patterns.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/083-1d-cnn.png)

A one-dimensional CNN slides filters over ordered values. For forecasting, ensure each output only sees inputs available at that forecast origin. Compare short filters for local spikes with wider or dilated filters for slower patterns.


<a id="tcn-temporal-convolutional"></a>
#### 12.2.2 · TCN Temporal Convolutional

![A temporal convolutional network often uses causal and dilated convolutions with residual blocks. This yields a long receptive field without recurrence. Verify the actual accessible history and make padding and forecast alignment explicit.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/084-tcn-temporal-convolutional.png)

A temporal convolutional network often uses causal and dilated convolutions with residual blocks. This yields a long receptive field without recurrence. Verify the actual accessible history and make padding and forecast alignment explicit.


<a id="wavenet"></a>
#### 12.2.3 · WaveNet

![WaveNet uses stacked dilated causal convolutions to model sequential dependencies. The principle can support temporal prediction beyond audio. Autoregressive generation can be slower for long output horizons than parallel multi-horizon estimates.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/085-wavenet.png)

WaveNet uses stacked dilated causal convolutions to model sequential dependencies. The principle can support temporal prediction beyond audio. Autoregressive generation can be slower for long output horizons than parallel multi-horizon estimates.


<a id="transformer-based"></a>
### 12.3 · Transformer Based

Attention-based models combine information across distant positions and can distinguish seasonal or event dependencies. Memory and training requirements may grow with context length. Causal masking, feature availability, and validation design still decide whether the result is real.


<a id="temporal-fusion-transformer"></a>
#### 12.3.1 · Temporal Fusion Transformer

![Temporal Fusion Transformer targets interpretable multi-horizon forecasts using distinct kinds of inputs, including static features and known future variables. Distinguish those from future observed signals. Attention and variable selection are diagnostic aids rather than causal explanations.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/087-temporal-fusion-transformer.png)

Temporal Fusion Transformer targets interpretable multi-horizon forecasts using distinct kinds of inputs, including static features and known future variables. Distinguish those from future observed signals. Attention and variable selection are diagnostic aids rather than causal explanations.


<a id="informer"></a>
#### 12.3.2 · Informer

![Informer was designed to reduce attention cost for long sequence forecasting. This matters when full attention over a large context is expensive. Compare against smaller windows and simpler models, because long context is worthwhile only when usable signal exists.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/088-informer.png)

Informer was designed to reduce attention cost for long sequence forecasting. This matters when full attention over a large context is expensive. Compare against smaller windows and simpler models, because long context is worthwhile only when usable signal exists.


<a id="autoformer"></a>
#### 12.3.3 · Autoformer

![Autoformer incorporates decomposition and an autocorrelation-based mechanism for long-term forecasting. It can suit structured trend and periodic effects. Irregular regime changes and weak seasonality may favor simpler approaches.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/089-autoformer.png)

Autoformer incorporates decomposition and an autocorrelation-based mechanism for long-term forecasting. It can suit structured trend and periodic effects. Irregular regime changes and weak seasonality may favor simpler approaches.


<a id="patchtst"></a>
#### 12.3.4 · PatchTST

![PatchTST groups nearby time points into patches before transformer processing. Patching reduces token count and preserves local segments. Compare patch sizes and context to identify whether short-lived events are lost.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/090-patchtst.png)

PatchTST groups nearby time points into patches before transformer processing. Patching reduces token count and preserves local segments. Compare patch sizes and context to identify whether short-lived events are lost.


<a id="n-beats"></a>
### 12.4 · N BEATS

![N-BEATS uses stacked fully connected blocks to iteratively model history and emit forecasts. It is a strong univariate neural baseline in suitable settings. Validate on representative series and compare to direct linear and seasonal baselines.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/091-n-beats.png)

N-BEATS uses stacked fully connected blocks to iteratively model history and emit forecasts. It is a strong univariate neural baseline in suitable settings. Validate on representative series and compare to direct linear and seasonal baselines.


<a id="deepar"></a>
### 12.5 · DeepAR

![DeepAR learns an autoregressive predictive distribution across related series. Shared training can help sparse individual series. Validate distribution calibration and stability over a horizon where generated values are fed back.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/092-deepar.png)

DeepAR learns an autoregressive predictive distribution across related series. Shared training can help sparse individual series. Validate distribution calibration and stability over a horizon where generated values are fed back.


<a id="timesnet"></a>
### 12.6 · TimesNet

![TimesNet models temporal variations by reshaping signals associated with candidate periods. It can express within-period and between-period changes. Compare with simple seasonal decomposition when periodic structure is uncertain or context is short.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/093-timesnet.png)

TimesNet models temporal variations by reshaping signals associated with candidate periods. It can express within-period and between-period changes. Compare with simple seasonal decomposition when periodic structure is uncertain or context is short.


<a id="specialized-topics"></a>
## 13 · Specialized Topics

Specialized evaluation follows the failure mode: a one-off sensor fault, a persistent level shift, sparse purchases, or incoherent forecasts. Avoid applying a single average metric to all cases.


<a id="anomaly-detection-in-ts"></a>
### 13.1 · Anomaly Detection in TS

![Detect unusual observations relative to a recent context, season, or forecast interval. Evaluate precision, recall, and detection delay with event labels or reviewed alerts. Thresholds that flag time-of-day patterns can create excessive false alerts.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/095-anomaly-detection-in-ts.png)

Detect unusual observations relative to a recent context, season, or forecast interval. Evaluate precision, recall, and detection delay with event labels or reviewed alerts. Thresholds that flag time-of-day patterns can create excessive false alerts.


<a id="change-point-detection"></a>
### 13.2 · Change Point Detection

![Change-point methods look for lasting changes in mean, variance, or other behavior. Online methods prioritize rapid detection, while offline methods can use both sides of a candidate boundary. Separate a persistent shift from one large residual.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/096-change-point-detection.png)

Change-point methods look for lasting changes in mean, variance, or other behavior. Online methods prioritize rapid detection, while offline methods can use both sides of a candidate boundary. Separate a persistent shift from one large residual.


<a id="intermittent-demand"></a>
### 13.3 · Intermittent Demand

![Many zeros followed by occasional nonzero demand require attention to occurrence and size. Croston-style methods estimate those separately, and simple empirical baselines remain important. Percentage metrics can be undefined at zero, so use scaled or inventory-focused measures.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/097-intermittent-demand.png)

Many zeros followed by occasional nonzero demand require attention to occurrence and size. Croston-style methods estimate those separately, and simple empirical baselines remain important. Percentage metrics can be undefined at zero, so use scaled or inventory-focused measures.

**Worked process — Croston separates nonzero demand size and interarrival interval**

![Croston separates nonzero demand size and interarrival interval. Previous smoothed size z=4 and interval p=2; new nonzero size=8 after 3 periods; alpha=.2. New z=.2×8+.8×4=4.8. New p=.2×3+.8×2=2.2. Classic rate forecast=z/p=4.8/2.2=2.181818 units per period.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/156-intermittent-demand-worked-calculation.png)

Previous smoothed size z=4 and interval p=2; new nonzero size=8 after 3 periods; alpha=.2.

At a nonzero demand event, smooth its size and the elapsed interval separately. Between such events, the stored estimates remain unchanged under classic Croston.

New z=.2×8+.8×4=4.8. New p=.2×3+.8×2=2.2.

Classic rate forecast=z/p=4.8/2.2=2.181818 units per period.

**When this helps.** Useful as a reference for intermittent demand when zeros and arrival intervals matter.

**Check before applying.** Classic Croston has known bias and variants change the final correction. Stockouts can make observed sales lower than actual demand.


<a id="hierarchical-time-series"></a>
### 13.4 · Hierarchical Time Series

![A hierarchy groups series across levels such as item, category, and total. Forecasts are coherent if lower levels sum to the corresponding aggregate. Check performance and uncertainty at decision-relevant levels rather than only at the total.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/098-hierarchical-time-series.png)

A hierarchy groups series across levels such as item, category, and total. Forecasts are coherent if lower levels sum to the corresponding aggregate. Check performance and uncertainty at decision-relevant levels rather than only at the total.


<a id="probabilistic-forecasting"></a>
### 13.5 · Probabilistic Forecasting

![Probabilistic forecasts provide quantiles, intervals, or predictive distributions. Use them when decisions depend on asymmetric tail costs. Verify calibration and sharpness across horizons, because one wide interval can appear accurate without being useful.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/099-probabilistic-forecasting.png)

Probabilistic forecasts provide quantiles, intervals, or predictive distributions. Use them when decisions depend on asymmetric tail costs. Verify calibration and sharpness across horizons, because one wide interval can appear accurate without being useful.


<a id="high-frequency-data"></a>
### 13.6 · High Frequency Data

![High-frequency observations require attention to timestamp precision, irregular arrival, dependence, and noise. Aggregation can improve signal but obscure brief events. Confirm market, network, or device clocks before comparing series.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/100-high-frequency-data.png)

High-frequency observations require attention to timestamp precision, irregular arrival, dependence, and noise. Aggregation can improve signal but obscure brief events. Confirm market, network, or device clocks before comparing series.


<a id="cross-validation-for-ts"></a>
## 14 · Cross Validation for TS

For each cutoff, recreate the data vintage, fit on values known then, forecast the intended horizon, and compare with observations later. This estimates operational behavior better than an arbitrary shuffle.


<a id="why-regular-cv-fails"></a>
### 14.1 · Why Regular CV Fails

![Random splits can let future observations influence feature statistics, model parameters, or the nearest training examples. Temporal dependence also makes adjacent training and test rows artificially similar. Align the split with the deployable information boundary.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/102-why-regular-cv-fails.png)

Random splits can let future observations influence feature statistics, model parameters, or the nearest training examples. Temporal dependence also makes adjacent training and test rows artificially similar. Align the split with the deployable information boundary.


<a id="time-series-split"></a>
### 14.2 · Time Series Split

Choose ordered train and test windows with a gap when feature windows or delayed labels overlap the boundary. Preserve the appropriate grouping if forecasts must generalize to new stores or devices as well as future dates.


<a id="forward-chaining"></a>
#### 14.2.1 · Forward Chaining

![Forward chaining moves cutoffs forward so every test window occurs after its training window. It works when you can replay historical origins. Record forecast lead and label timing to avoid rewarding a closer-than-real prediction.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/104-forward-chaining.png)

Forward chaining moves cutoffs forward so every test window occurs after its training window. It works when you can replay historical origins. Record forecast lead and label timing to avoid rewarding a closer-than-real prediction.


<a id="rolling-window"></a>
#### 14.2.2 · Rolling Window

A rolling window drops old observations as the cutoff advances. Use it when stale history hurts adaptation or memory is constrained. Tune length across multiple shifts so the window does not accidentally ignore rare useful patterns.

![Three sliding windows show six training periods, a one-period gap, and three forecast periods at each origin.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/105-rolling-backtest.png)

*The test window always occurs after training. The example uses a one-period delay to represent outcome availability.*


<a id="expanding-window"></a>
#### 14.2.3 · Expanding Window

![An expanding window keeps all observations up to each cutoff. It is useful when older patterns remain informative, but can under-adapt if conditions change. Compare it with a rolling alternative using a recent test span.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/106-expanding-window.png)

An expanding window keeps all observations up to each cutoff. It is useful when older patterns remain informative, but can under-adapt if conditions change. Compare it with a rolling alternative using a recent test span.


<a id="walk-forward-validation"></a>
### 14.3 · Walk Forward Validation

![Walk-forward validation predicts, observes actuals when they would become available, and updates according to a chosen schedule. Match production refitting frequency. Refitting with an outcome that was delayed in reality makes the simulation optimistic.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/107-walk-forward-validation.png)

Walk-forward validation predicts, observes actuals when they would become available, and updates according to a chosen schedule. Match production refitting frequency. Refitting with an outcome that was delayed in reality makes the simulation optimistic.


<a id="prophet-cross-validation"></a>
### 14.4 · Prophet Cross Validation

![Prophet diagnostics builds predictions at historical cutoffs. Choose early history long enough for the intended seasonalities, and set the horizon and cutoff spacing to the real decision. Inspect errors by horizon rather than just one aggregate. Prophet diagnostics](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/108-prophet-cross-validation.png)

Prophet diagnostics builds predictions at historical cutoffs. Choose early history long enough for the intended seasonalities, and set the horizon and cutoff spacing to the real decision. Inspect errors by horizon rather than just one aggregate. [Prophet diagnostics](https://github.com/meta/prophet/blob/main/docs/_docs/diagnostics.md)


<a id="backtesting-strategies"></a>
### 14.5 · Backtesting Strategies

![Use several origins, include representative seasons, and score a common baseline. Decide in advance how overlapping predictions or horizons are weighted. Reserve a sufficiently recent span when you need a final estimate after repeated tuning.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/109-backtesting-strategies.png)

Use several origins, include representative seasons, and score a common baseline. Decide in advance how overlapping predictions or horizons are weighted. Reserve a sufficiently recent span when you need a final estimate after repeated tuning.

**Worked process — A seasonal baseline reuses the matching past season**

![A seasonal baseline reuses the matching past season. Last Monday demand=100; Tuesday=120; Wednesday=110; weekly seasonal period=7. Next Monday, Tuesday, Wednesday predictions=(100,120,110). If actuals later become (105,115,130), absolute errors=(5,5,20). Three-horizon MAE=(5+5+20)/3=10. Compare each horizon separately before averaging.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/149-backtesting-strategies-worked-calculation.png)

Last Monday demand=100; Tuesday=120; Wednesday=110; weekly seasonal period=7.

At each forecast origin, identify the latest observed value at the matching seasonal position. Reuse it for each required future horizon without reading future outcomes.

Next Monday, Tuesday, Wednesday predictions=[100,120,110]. If actuals later become [105,115,130], absolute errors=[5,5,20].

Three-horizon MAE=(5+5+20)/3=10. Compare each horizon separately before averaging.

**When this helps.** Use this baseline to test whether a more complex model adds value over the obvious seasonal signal.

**Check before applying.** Promotions, stockouts, and changing calendars can break a repeated-season pattern. Keep the issue time and input availability explicit.


<a id="evaluation-metrics"></a>
## 15 · Evaluation Metrics

Define a metric in the units and decision context the team uses. A loss sensitive to large misses, a relative baseline, and a business cost answer different questions. Report sample counts and horizon breakdown.


<a id="point-forecast-metrics"></a>
### 15.1 · Point Forecast Metrics

Point metrics score single-value forecasts. Mean absolute error reflects typical size in original units, while squared errors emphasize large misses. Choose a target summary consistent with the evaluation loss.


<a id="mae-mse-rmse"></a>
#### 15.1.1 · MAE MSE RMSE

![MAE averages absolute deviations, MSE averages squared deviations, and RMSE puts the squared criterion back into target units. Two misses of one unit give RMSE one, while one zero and one two-unit miss give RMSE about 1.41 with the same MAE.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/112-mae-mse-rmse.png)

MAE averages absolute deviations, MSE averages squared deviations, and RMSE puts the squared criterion back into target units. Two misses of one unit give RMSE one, while one zero and one two-unit miss give RMSE about 1.41 with the same MAE.


<a id="mape-smape"></a>
#### 15.1.2 · MAPE sMAPE

![MAPE divides error by actual magnitude and is undefined at actual zero. sMAPE uses a combined forecast-and-actual denominator under several conventions and still needs zero handling. Prefer scaled errors when small actuals dominate relative scores.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/113-mape-smape.png)

MAPE divides error by actual magnitude and is undefined at actual zero. sMAPE uses a combined forecast-and-actual denominator under several conventions and still needs zero handling. Prefer scaled errors when small actuals dominate relative scores.


<a id="mase-rmsse"></a>
#### 15.1.3 · MASE RMSSE

![MASE scales absolute errors using a naive reference error from training. RMSSE similarly uses squared scaling and a square root. Use a consistent seasonal lag and define what happens when the reference scale is zero.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/114-mase-rmsse.png)

MASE scales absolute errors using a naive reference error from training. RMSSE similarly uses squared scaling and a square root. Use a consistent seasonal lag and define what happens when the reference scale is zero.


<a id="interval-forecast-metrics"></a>
### 15.2 · Interval Forecast Metrics

![Report empirical coverage, average width, and coverage by group or horizon. A narrow 90% interval that covers only half of outcomes is miscalibrated, while an almost unlimited interval may be irrelevant to the decision.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/115-interval-forecast-metrics.png)

Report empirical coverage, average width, and coverage by group or horizon. A narrow 90% interval that covers only half of outcomes is miscalibrated, while an almost unlimited interval may be irrelevant to the decision.


<a id="probabilistic-metrics"></a>
### 15.3 · Probabilistic Metrics

Compare predictions that express uncertainty using a proper scoring rule for the output type. Quantile loss scores chosen quantiles, and CRPS scores full distributions. Check calibration and subgroup performance separately.


<a id="crps"></a>
#### 15.3.1 · CRPS

![CRPS compares the predictive cumulative distribution with the step function at the actual outcome across thresholds. Lower values are better and in target units. It rewards a balance between calibration and concentration across repeated cases.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/117-crps.png)

CRPS compares the predictive cumulative distribution with the step function at the actual outcome across thresholds. Lower values are better and in target units. It rewards a balance between calibration and concentration across repeated cases.


<a id="quantile-loss"></a>
#### 15.3.2 · Quantile Loss

![Quantile loss penalizes errors asymmetrically. For a 90th percentile forecast it penalizes underestimation nine times as much as equal-size overestimation. Inspect observed exceedance rates and ensure forecast quantiles are ordered.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/118-quantile-loss.png)

Quantile loss penalizes errors asymmetrically. For a 90th percentile forecast it penalizes underestimation nine times as much as equal-size overestimation. Inspect observed exceedance rates and ensure forecast quantiles are ordered.


<a id="business-metrics"></a>
### 15.4 · Business Metrics

![Express errors as actions and costs, such as waste, stockouts, or missed capacity. An unbiased forecast may still be unsuitable when shortage costs exceed excess costs. Evaluate a realistic policy with held-out demand rather than inferring benefit from MAE alone.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/119-business-metrics.png)

Express errors as actions and costs, such as waste, stockouts, or missed capacity. An unbiased forecast may still be unsuitable when shortage costs exceed excess costs. Evaluate a realistic policy with held-out demand rather than inferring benefit from MAE alone.


<a id="feature-engineering-for-ts"></a>
## 16 · Feature Engineering for TS

Build features as of each origin. Store feature availability and calculate rolling statistics only from eligible observations. Investigate performance with and without a feature to see whether added complexity helps.


<a id="lag-features"></a>
### 16.1 · Lag Features

![Lag features copy earlier values, such as sales yesterday or a week ago. Ensure the observation was available at the origin and that values are correctly aligned after resampling. Missing periods can otherwise make a row lag differ from a clock lag.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/121-lag-features.png)

Lag features copy earlier values, such as sales yesterday or a week ago. Ensure the observation was available at the origin and that values are correctly aligned after resampling. Missing periods can otherwise make a row lag differ from a clock lag.


<a id="rolling-window-features"></a>
### 16.2 · Rolling Window Features

![Rolling mean, spread, and extremes summarize recent context. Shift the window before the target to prevent current-value leakage. Choose windows based on domain timescales and compare against simple lag-only features.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/122-rolling-window-features.png)

Rolling mean, spread, and extremes summarize recent context. Shift the window before the target to prevent current-value leakage. Choose windows based on domain timescales and compare against simple lag-only features.


<a id="date-time-features"></a>
### 16.3 · Date Time Features

![Extract weekday, month, hour, or holiday flags from timestamps. Handle local time, daylight saving, and unusual business schedules consistently. Calendar variables are valuable when known in advance.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/123-date-time-features.png)

Extract weekday, month, hour, or holiday flags from timestamps. Handle local time, daylight saving, and unusual business schedules consistently. Calendar variables are valuable when known in advance.


<a id="domain-specific-features"></a>
### 16.4 · Domain Specific Features

![Domain features may include planned promotions, known stock levels, store opening hours, or weather forecasts. Record which values were settled at origin and which are assumptions. Check that future-known plans really matched the data used in validation.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/124-domain-specific-features.png)

Domain features may include planned promotions, known stock levels, store opening hours, or weather forecasts. Record which values were settled at origin and which are assumptions. Check that future-known plans really matched the data used in validation.


<a id="fourier-features"></a>
### 16.5 · Fourier Features

![Sine and cosine terms encode a periodic phase continuously. Use paired terms for each harmonic and select order within training folds. More harmonics describe sharper patterns but can overfit sparse periods.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/125-fourier-features.png)

Sine and cosine terms encode a periodic phase continuously. Use paired terms for each harmonic and select order within training folds. More harmonics describe sharper patterns but can overfit sparse periods.


<a id="real-world-applications"></a>
## 17 · Real World Applications

The same methods support several domains, but the decision horizon and usable information differ. Define the forecast target and who acts on it before picking a model or metric.


<a id="demand-forecasting"></a>
### 17.1 · Demand Forecasting

![Retail demand planning estimates required units by item and date. Observed sales are capped by stock during outages. Use availability records and compare actions such as ordering, price changes, and staffing on the time scale where each is decided.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/127-demand-forecasting.png)

Retail demand planning estimates required units by item and date. Observed sales are capped by stock during outages. Use availability records and compare actions such as ordering, price changes, and staffing on the time scale where each is decided.


<a id="financial-time-series"></a>
### 17.2 · Financial Time Series

![Financial series often exhibit changing volatility and low signal relative to noise. A time-aware baseline and clear transaction-cost assumptions matter more than an attractive in-sample fit. Distinguish forecasting a level, return, volatility, or exposure.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/128-financial-time-series.png)

Financial series often exhibit changing volatility and low signal relative to noise. A time-aware baseline and clear transaction-cost assumptions matter more than an attractive in-sample fit. Distinguish forecasting a level, return, volatility, or exposure.


<a id="energy-forecasting"></a>
### 17.3 · Energy Forecasting

![Energy load depends on time of day, weather, and operational schedules. Use weather forecasts available at each historical origin. Evaluate demand peaks and unusual conditions separately from average periods.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/129-energy-forecasting.png)

Energy load depends on time of day, weather, and operational schedules. Use weather forecasts available at each historical origin. Evaluate demand peaks and unusual conditions separately from average periods.


<a id="web-traffic"></a>
### 17.4 · Web Traffic

![Traffic has weekday effects, release spikes, bots, and outages. Define whether the target counts requests, visitors, or expected capacity. Avoid letting a few anomaly days determine every planning decision.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/130-web-traffic.png)

Traffic has weekday effects, release spikes, bots, and outages. Define whether the target counts requests, visitors, or expected capacity. Avoid letting a few anomaly days determine every planning decision.


<a id="iot-sensors"></a>
### 17.5 · IoT Sensors

![Sensor data can be irregular, noisy, and interrupted by device changes. Calibrate units and check battery, firmware, and sampling conditions. A baseline per device may detect failures more usefully than a pooled threshold.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/131-iot-sensors.png)

Sensor data can be irregular, noisy, and interrupted by device changes. Calibrate units and check battery, firmware, and sampling conditions. A baseline per device may detect failures more usefully than a pooled threshold.


<a id="advanced-concepts"></a>
## 18 · Advanced Concepts

Treat advanced methods as responses to observed needs rather than automatic upgrades. Compare them with simple time-aware baselines and document how forecast-time information is constrained.


<a id="multi-horizon-forecasting"></a>
### 18.1 · Multi Horizon Forecasting

![Direct forecasts train separately per horizon, recursive forecasts reuse previous predictions, and multi-output models emit several steps jointly. Compare errors by horizon and check whether downstream decisions need a coherent trajectory rather than independent points.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/133-multi-horizon-forecasting.png)

Direct forecasts train separately per horizon, recursive forecasts reuse previous predictions, and multi-output models emit several steps jointly. Compare errors by horizon and check whether downstream decisions need a coherent trajectory rather than independent points.


<a id="transfer-learning-in-ts"></a>
### 18.2 · Transfer Learning in TS

![Transfer reuses representations learned across related series or domains. It can help where individual histories are short, but source patterns may not transfer after a change in units or behavior. Compare with training on the target data alone.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/134-transfer-learning-in-ts.png)

Transfer reuses representations learned across related series or domains. It can help where individual histories are short, but source patterns may not transfer after a change in units or behavior. Compare with training on the target data alone.


<a id="online-learning"></a>
### 18.3 · Online Learning

![Online learning updates with each new batch or observation. Track delayed labels, learning rate, and drift. To approximate deployment during evaluation, score each prediction before using its outcome for a subsequent update.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/135-online-learning.png)

Online learning updates with each new batch or observation. Track delayed labels, learning rate, and drift. To approximate deployment during evaluation, score each prediction before using its outcome for a subsequent update.


<a id="missing-data-handling"></a>
### 18.4 · Missing Data Handling

![Distinguish a missing measurement, a true zero, and a delayed reading. Forward filling, interpolation, and explicit missingness indicators imply different assumptions. Use only information available at origin when imputing backtest features.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/136-missing-data-handling.png)

Distinguish a missing measurement, a true zero, and a delayed reading. Forward filling, interpolation, and explicit missingness indicators imply different assumptions. Use only information available at origin when imputing backtest features.


<a id="causal-time-series"></a>
### 18.5 · Causal Time Series

![A causal time-series analysis asks what would have happened without an intervention. It depends on a credible comparison, no unmodeled concurrent changes, and stable pre-intervention relationships. A predictive model can help estimate a counterfactual but does not establish these assumptions.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/137-causal-time-series.png)

A causal time-series analysis asks what would have happened without an intervention. It depends on a credible comparison, no unmodeled concurrent changes, and stable pre-intervention relationships. A predictive model can help estimate a counterfactual but does not establish these assumptions.


<a id="production-best-practices"></a>
## 19 · Production Best Practices

Production forecasting needs stable features, deterministic evaluation, measurable constraints, and ownership. Keep a simple fallback and log both the forecast origin and version so failures can be traced to data or model changes.


<a id="model-selection-strategy"></a>
### 19.1 · Model Selection Strategy

![Start with naive baselines, compare realistic backtests, then choose by horizon performance, business impact, latency, and maintenance. If scores are similar within noise, a simpler and more stable model may be easier to operate.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/139-model-selection-strategy.png)

Start with naive baselines, compare realistic backtests, then choose by horizon performance, business impact, latency, and maintenance. If scores are similar within noise, a simpler and more stable model may be easier to operate.


<a id="retraining-strategies"></a>
### 19.2 · Retraining Strategies

![Retraining can be periodic, drift-triggered, or event-driven. Evaluate frequency, data latency, and operating cost, and use validation before distribution. Triggering retraining alone does not fix missing features or stale source records.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/140-retraining-strategies.png)

Retraining can be periodic, drift-triggered, or event-driven. Evaluate frequency, data latency, and operating cost, and use validation before distribution. Triggering retraining alone does not fix missing features or stale source records.


<a id="monitoring-and-alerting"></a>
### 19.3 · Monitoring and Alerting

![Monitor data freshness, missing values, forecast errors after outcomes arrive, and interval coverage. Alert on meaningful segments and sustained changes. Connect alerts to concrete actions such as fallback, source repair, or review.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/141-monitoring-and-alerting.png)

Monitor data freshness, missing values, forecast errors after outcomes arrive, and interval coverage. Alert on meaningful segments and sustained changes. Connect alerts to concrete actions such as fallback, source repair, or review.


<a id="scalability"></a>
### 19.4 · Scalability

![Batch forecasts by shared data and version, parallelize independent groups, and measure end-to-end runtime. For large panels, compare global shared models against separate models per series. Maintain reproducibility even when failures are retried.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/142-scalability.png)

Batch forecasts by shared data and version, parallelize independent groups, and measure end-to-end runtime. For large panels, compare global shared models against separate models per series. Maintain reproducibility even when failures are retried.


<a id="demand-forecasting-2"></a>
## 20 · Demand Forecasting

Forecast daily demand for an item with a weekly cycle and occasional stockouts. Compare last week's same weekday with one richer model. Score only against clearly defined demand evidence and translate forecast uncertainty into inventory decisions.

Application theory covering promotions, stockouts, backtesting, and inventory decisions.


<a id="stockouts-promotions-and-missing-demand"></a>
### 20.1 · Stockouts Promotions and Missing Demand

![Sales show fulfilled demand, and a stockout can hide how many customers wanted the item. Promotions affect demand and may be confounded by many planning choices. Preserve availability and planned promotion fields, and label uncertain demand explicitly.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/144-stockouts-promotions-and-missing-demand.png)

Sales show fulfilled demand, and a stockout can hide how many customers wanted the item. Promotions affect demand and may be confounded by many planning choices. Preserve availability and planned promotion fields, and label uncertain demand explicitly.


<a id="rolling-backtest-and-baseline-comparison"></a>
### 20.2 · Rolling Backtest and Baseline Comparison

![Origin 10. Fit from weeks 1–10. Forecast weeks 11, 12, and 13. Origin 11. Fit from weeks 1–11. Forecast weeks 12, 13, and 14. Compare by horizon. Compare every model against the same baseline separately for one, two, and three weeks ahead.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/145-rolling-backtest-and-baseline-comparison.png)

<details class="note-animation">

![Animated progression. Origin 10. Train on weeks 1–10. Test weeks 11, 12, and 13. Origin 11. Train on weeks 1–11. Test weeks 12, 13, and 14. Report by horizon. Group errors by one, two, or three weeks ahead before comparing model and baseline.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/146-rolling-backtest-and-baseline-comparison-animation.gif)


Choose historical ordering dates, reconstruct available inputs, and compare the same future days with a seasonal baseline. Examine performance for holidays, promotions, and sparse products, rather than letting common items hide fragile forecasts.

If the forecast is issued at the end of week 10 for weeks 11–13, fit only observations through week 10. At the next origin, move the cutoff to week 11. Store error by weeks ahead, not just calendar date. Overlapping forecast windows produce correlated errors, so treat naive uncertainty based on independent errors with caution.


<a id="inventory-costs-and-forecast-monitoring"></a>
### 20.3 · Inventory Costs and Forecast Monitoring

![Underforecasting can create stockouts and overforecasting can create waste. Choose a quantile or decision policy based on relative costs and validate it with lead times and realistic inventory rules. Monitor availability, coverage, and repeated errors after rollout.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/147-inventory-costs-and-forecast-monitoring.png)

Underforecasting can create stockouts and overforecasting can create waste. Choose a quantile or decision policy based on relative costs and validate it with lead times and realistic inventory rules. Monitor availability, coverage, and repeated errors after rollout.


<a id="practical-case"></a>
## 21 · Evaluate a three-step forecast through multiple origins

![Situation. Weekly demand follows a seasonal pattern. For a forecast issued after week 20, fit using weeks 1–20 and predict weeks 21–23. Slide the origin to week 21 and repeat. Fit scalers and imputers independently within each training window. Reason through it. For each predicted horizon, compare mean absolute errors to a seasonal-naive baseline. Average the horizon-specific metrics separately. A model can improve week 1 while falling behind the baseline by week 3. Verify. If promotion plans can change, store the plan version available at issue time. Backtesting with corrected final promotion data leaks future information. Keep bias and interval coverage by horizon and product segment.](../../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/03-Forecasting-and-Temporal-ML/01-Time-Series-Analysis/148-practical-case.png)

Weekly demand follows a seasonal pattern. For a forecast issued after week 20, fit using weeks 1–20 and predict weeks 21–23. Slide the origin to week 21 and repeat. Fit scalers and imputers independently within each training window.

For each predicted horizon, compare mean absolute errors to a seasonal-naive baseline. Average the horizon-specific metrics separately. A model can improve week 1 while falling behind the baseline by week 3.

If promotion plans can change, store the plan version available at issue time. Backtesting with corrected final promotion data leaks future information. Keep bias and interval coverage by horizon and product segment.


<a id="time-time-series-basics"></a>
## 22 · TIME SERIES BASICS

**💙 What is Time Series?**
Data points indexed in time order. Each observation is associated with a specific timestamp.

```
Examples:
- Stock prices over days
- Temperature readings hourly
- Sales figures monthly
- Website traffic per minute
- COVID cases daily
```


<a id="time-key-characteristics"></a>
### 22.1 · Key Characteristics

**💡 What Makes Time Series Special?**
```
1. TEMPORAL ORDERING
   - Order matters! Can't shuffle data
   - Past influences future

2. TEMPORAL DEPENDENCE
   - Today's value depends on yesterday
   - Autocorrelation

3. TIME-BASED PATTERNS
   - Trends (long-term direction)
   - Seasonality (repeating patterns)
   - Cycles (irregular fluctuations)
```

**✅ Loading and Exploring Time Series**
```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from datetime import datetime, timedelta

## Create sample time series
dates = pd.date_range(start='2020-01-01', end='2024-12-31', freq='D')
np.random.seed(42)

## Trend + Seasonality + Noise
trend = np.linspace(100, 200, len(dates))
seasonality = 20 * np.sin(2 * np.pi * np.arange(len(dates)) / 365)
noise = np.random.normal(0, 5, len(dates))
values = trend + seasonality + noise

## Create DataFrame
df = pd.DataFrame({
    'date': dates,
    'value': values
})
df.set_index('date', inplace=True)

## 1. BASIC INFO
print("="*60)
print("TIME SERIES INFO")
print("="*60)
print(f"Start Date: {df.index.min()}")
print(f"End Date: {df.index.max()}")
print(f"Total Days: {len(df)}")
print(f"Frequency: {df.index.freq}")
print(f"\n{df.head()}")

## 2. PLOT
plt.figure(figsize=(14, 6))
plt.plot(df.index, df['value'], linewidth=1, alpha=0.8)
plt.xlabel('Date')
plt.ylabel('Value')
plt.title('Time Series Data')
plt.grid(True, alpha=0.3)
plt.show()

## 3. SUMMARY STATISTICS
print("\n" + "="*60)
print("STATISTICS")
print("="*60)
print(df.describe())

## 4. RESAMPLING (change frequency)
## Daily to monthly
monthly = df.resample('M').mean()
print("\n" + "="*60)
print("MONTHLY AVERAGE")
print("="*60)
print(monthly.head())

## Daily to weekly
weekly = df.resample('W').sum()
print("\n" + "="*60)
print("WEEKLY SUM")
print("="*60)
print(weekly.head())
```

---


<a id="time-time-series-components"></a>
## 23 · TIME SERIES COMPONENTS

**💙 Four Main Components**

```mermaid
graph TD
    A[Time Series] --> B[Trend]
    A --> C[Seasonality]
    A --> D[Cyclical]
    A --> E[Noise/Residual]
    
    B --> F[Long-term<br/>direction]
    C --> G[Regular<br/>repeating patterns]
    D --> H[Irregular<br/>fluctuations]
    E --> I[Random<br/>variation]
    
    style A fill:#bbdefb
    style B fill:#c8e6c9
    style C fill:#fff9c4
    style D fill:#ffcdd2
    style E fill:#e1bee7
```


<a id="time-decomposition"></a>
### 23.1 · Decomposition

**✅ Decompose Time Series**
```python
from statsmodels.tsa.seasonal import seasonal_decompose
import matplotlib.pyplot as plt

## Decompose time series
## Model: Additive (value = trend + seasonal + residual)
## Or: Multiplicative (value = trend × seasonal × residual)

decomposition = seasonal_decompose(df['value'], 
                                   model='additive', 
                                   period=365)  # Annual seasonality

## Plot components
fig, axes = plt.subplots(4, 1, figsize=(14, 10))

## Original
axes[0].plot(df.index, df['value'])
axes[0].set_ylabel('Original')
axes[0].set_title('Time Series Decomposition')

## Trend
axes[1].plot(df.index, decomposition.trend)
axes[1].set_ylabel('Trend')

## Seasonality
axes[2].plot(df.index, decomposition.seasonal)
axes[2].set_ylabel('Seasonal')

## Residual/Noise
axes[3].plot(df.index, decomposition.resid)
axes[3].set_ylabel('Residual')
axes[3].set_xlabel('Date')

plt.tight_layout()
plt.show()

## Extract components
trend = decomposition.trend
seasonal = decomposition.seasonal
residual = decomposition.resid

print("Component Statistics:")
print(f"Trend strength: {1 - (residual.var() / (trend + residual).var()):.4f}")
print(f"Seasonal strength: {1 - (residual.var() / (seasonal + residual).var()):.4f}")
```

**💡 Additive vs Multiplicative**
```python
## ADDITIVE MODEL: Y = Trend + Seasonal + Residual
## Use when seasonal variation is constant
## Example: Temperature (seasonal swing is always ±10°C)

## MULTIPLICATIVE MODEL: Y = Trend × Seasonal × Residual
## Use when seasonal variation increases with level
## Example: Sales (holiday boost is 50% of base, not fixed amount)

## Visual check:
plt.figure(figsize=(14, 6))

## Additive (constant seasonal amplitude)
plt.subplot(1, 2, 1)
t = np.arange(100)
additive = 10 + 0.5*t + 5*np.sin(2*np.pi*t/12)
plt.plot(t, additive)
plt.title('Additive: Constant Seasonal Swing')
plt.ylabel('Value')

## Multiplicative (growing seasonal amplitude)
plt.subplot(1, 2, 2)
multiplicative = (10 + 0.5*t) * (1 + 0.3*np.sin(2*np.pi*t/12))
plt.plot(t, multiplicative)
plt.title('Multiplicative: Growing Seasonal Swing')
plt.ylabel('Value')

plt.tight_layout()
plt.show()
```

---


<a id="time-moving-averages"></a>
## 24 · MOVING AVERAGES

**💙 What are Moving Averages?**
Smooth out short-term fluctuations to reveal longer-term trends.

**✅ Types of Moving Averages**
```python
## 1. SIMPLE MOVING AVERAGE (SMA)
df['sma_7'] = df['value'].rolling(window=7).mean()
df['sma_30'] = df['value'].rolling(window=30).mean()

## 2. EXPONENTIAL MOVING AVERAGE (EMA)
## Recent values have more weight
df['ema_7'] = df['value'].ewm(span=7, adjust=False).mean()
df['ema_30'] = df['value'].ewm(span=30, adjust=False).mean()

## 3. WEIGHTED MOVING AVERAGE (WMA)
def weighted_moving_average(series, weights):
    return series.rolling(len(weights)).apply(
        lambda x: np.sum(weights * x) / np.sum(weights), raw=True
    )

weights = np.array([1, 2, 3, 4, 5, 6, 7])  # More weight to recent
df['wma_7'] = weighted_moving_average(df['value'], weights)

## Plot comparison
plt.figure(figsize=(14, 8))

plt.plot(df.index, df['value'], label='Original', alpha=0.5, linewidth=1)
plt.plot(df.index, df['sma_7'], label='SMA 7', linewidth=2)
plt.plot(df.index, df['sma_30'], label='SMA 30', linewidth=2)
plt.plot(df.index, df['ema_7'], label='EMA 7', linewidth=2, linestyle='--')
plt.plot(df.index, df['ema_30'], label='EMA 30', linewidth=2, linestyle='--')

plt.xlabel('Date')
plt.ylabel('Value')
plt.title('Moving Averages Comparison')
plt.legend()
plt.grid(True, alpha=0.3)
plt.show()
```

---


<a id="time-arima-models"></a>
## 25 · ARIMA MODELS

**⚠️ MOST IMPORTANT CLASSICAL TIME SERIES MODEL!**

**💙 What is ARIMA?**
AutoRegressive Integrated Moving Average

**ARIMA(p, d, q)**
- **p**: AutoRegressive order (how many past values to use)
- **d**: Differencing order (how many times to difference)
- **q**: Moving Average order (how many past errors to use)

```
AR (AutoRegressive): y_t = c + φ₁y_{t-1} + φ₂y_{t-2} + ... + ε_t
  "Today's value depends on past values"

I (Integrated): Differencing to make series stationary
  "Remove trend by subtracting previous value"

MA (Moving Average): y_t = c + ε_t + θ₁ε_{t-1} + θ₂ε_{t-2} + ...
  "Today's value depends on past errors"
```

**✅ Building ARIMA Model**
```python
from statsmodels.tsa.arima.model import ARIMA
from statsmodels.graphics.tsaplots import plot_acf, plot_pacf
import matplotlib.pyplot as plt

## Step 1: Check if data is stationary
## (Already covered in Section 3)

## Step 2: Determine parameters using ACF and PACF plots
fig, axes = plt.subplots(1, 2, figsize=(14, 5))

## ACF (AutoCorrelation Function) - helps determine q
plot_acf(df['value'].dropna(), lags=40, ax=axes[0])
axes[0].set_title('ACF Plot')

## PACF (Partial AutoCorrelation Function) - helps determine p
plot_pacf(df['value'].dropna(), lags=40, ax=axes[1])
axes[1].set_title('PACF Plot')

plt.tight_layout()
plt.show()

## Step 3: Fit ARIMA model
## Let's try ARIMA(1, 1, 1)
model = ARIMA(df['value'], order=(1, 1, 1))
fitted_model = model.fit()

## Model summary
print(fitted_model.summary())

## Step 4: Diagnose model
fig = fitted_model.plot_diagnostics(figsize=(14, 10))
plt.show()

## Step 5: Forecast
forecast_steps = 30
forecast = fitted_model.forecast(steps=forecast_steps)
forecast_index = pd.date_range(start=df.index[-1] + timedelta(days=1), 
                                periods=forecast_steps, freq='D')

## Plot forecast
plt.figure(figsize=(14, 6))
plt.plot(df.index[-100:], df['value'][-100:], label='Historical', linewidth=2)
plt.plot(forecast_index, forecast, label='Forecast', 
         linewidth=2, color='red', linestyle='--')
plt.fill_between(forecast_index, 
                 forecast - 1.96*fitted_model.resid.std(),
                 forecast + 1.96*fitted_model.resid.std(),
                 alpha=0.3, color='red', label='95% CI')
plt.xlabel('Date')
plt.ylabel('Value')
plt.title('ARIMA Forecast')
plt.legend()
plt.grid(True, alpha=0.3)
plt.show()
```

**💡 Auto ARIMA - Automatic Parameter Selection**
```python
from pmdarima import auto_arima

## Automatically find best (p, d, q)
auto_model = auto_arima(df['value'],
                        start_p=0, start_q=0,
                        max_p=5, max_q=5,
                        seasonal=False,
                        stepwise=True,
                        suppress_warnings=True,
                        error_action='ignore')

print(auto_model.summary())
print(f"\nBest model: ARIMA{auto_model.order}")

## Forecast
forecast, conf_int = auto_model.predict(n_periods=30, return_conf_int=True)
```

---


<a id="time-seasonal-models"></a>
## 26 · SEASONAL MODELS

**💙 SARIMA - Seasonal ARIMA**
Extension of ARIMA for seasonal data

**SARIMA(p, d, q)(P, D, Q)m**
- **(p, d, q)**: Non-seasonal parameters
- **(P, D, Q)**: Seasonal parameters
- **m**: Number of periods in season (12 for monthly with yearly seasonality)

**✅ SARIMA Model**
```python
from statsmodels.tsa.statespace.sarimax import SARIMAX

## SARIMA(1,1,1)(1,1,1,12) for monthly data with yearly seasonality
sarima_model = SARIMAX(df['value'],
                       order=(1, 1, 1),
                       seasonal_order=(1, 1, 1, 12))

fitted_sarima = sarima_model.fit(disp=False)
print(fitted_sarima.summary())

## Forecast
forecast = fitted_sarima.forecast(steps=30)

plt.figure(figsize=(14, 6))
plt.plot(df.index[-100:], df['value'][-100:], label='Historical')
plt.plot(forecast_index, forecast, label='SARIMA Forecast', 
         color='red', linestyle='--')
plt.xlabel('Date')
plt.ylabel('Value')
plt.title('SARIMA Forecast')
plt.legend()
plt.grid(True, alpha=0.3)
plt.show()
```

---


<a id="time-prophet-and-modern-methods"></a>
## 27 · PROPHET AND MODERN METHODS

**💙 Facebook Prophet**
Modern time series forecasting tool designed for business use cases.

```
Advantages:
✅ Handles missing data
✅ Handles outliers
✅ Easy to use
✅ Works with daily/weekly/yearly seasonality
✅ Holiday effects
✅ Handles changepoints (trend changes)
```

**✅ Using Prophet**
```python
from prophet import Prophet
import pandas as pd

## Prepare data (Prophet needs 'ds' and 'y' columns)
prophet_df = pd.DataFrame({
    'ds': df.index,
    'y': df['value'].values
})

## Create and fit model
model = Prophet(
    yearly_seasonality=True,
    weekly_seasonality=True,
    daily_seasonality=False,
    changepoint_prior_scale=0.05  # Controls trend flexibility
)

model.fit(prophet_df)

## Make future dataframe
future = model.make_future_dataframe(periods=90, freq='D')

## Forecast
forecast = model.predict(future)

## Plot
fig1 = model.plot(forecast)
plt.title('Prophet Forecast')
plt.show()

## Plot components
fig2 = model.plot_components(forecast)
plt.show()

## Access forecast details
print(forecast[['ds', 'yhat', 'yhat_lower', 'yhat_upper']].tail())
```

**⭐ Advanced Prophet Features**
```python
## 1. ADD HOLIDAYS
holidays = pd.DataFrame({
    'holiday': 'christmas',
    'ds': pd.to_datetime(['2020-12-25', '2021-12-25', 
                          '2022-12-25', '2023-12-25']),
    'lower_window': 0,
    'upper_window': 1,
})

model = Prophet(holidays=holidays)
model.fit(prophet_df)

## 2. ADD CUSTOM SEASONALITY
model = Prophet()
model.add_seasonality(name='monthly', period=30.5, fourier_order=5)
model.fit(prophet_df)

## 3. ADD REGRESSORS (external variables)
prophet_df['extra_regressor'] = external_data
model = Prophet()
model.add_regressor('extra_regressor')
model.fit(prophet_df)

## 4. CHANGEPOINT DETECTION
from prophet.plot import add_changepoints_to_plot
fig = model.plot(forecast)
add_changepoints_to_plot(fig.gca(), model, forecast)
plt.show()
```


<a id="time-lstm-for-time-series"></a>
### 27.1 · LSTM for Time Series

**🔮 Deep Learning Approach**
```python
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import LSTM, Dense
import numpy as np

## Prepare data for LSTM
def create_sequences(data, seq_length):
    X, y = [], []
    for i in range(len(data) - seq_length):
        X.append(data[i:i+seq_length])
        y.append(data[i+seq_length])
    return np.array(X), np.array(y)

## Normalize data
from sklearn.preprocessing import MinMaxScaler
scaler = MinMaxScaler()
scaled_data = scaler.fit_transform(df[['value']])

## Create sequences
seq_length = 30
X, y = create_sequences(scaled_data, seq_length)

## Reshape for LSTM [samples, time steps, features]
X = X.reshape((X.shape[0], X.shape[1], 1))

## Split train/test
train_size = int(len(X) * 0.8)
X_train, X_test = X[:train_size], X[train_size:]
y_train, y_test = y[:train_size], y[train_size:]

## Build LSTM model
model = Sequential([
    LSTM(50, activation='relu', return_sequences=True, 
         input_shape=(seq_length, 1)),
    LSTM(50, activation='relu'),
    Dense(1)
])

model.compile(optimizer='adam', loss='mse')

## Train
history = model.fit(X_train, y_train, 
                    epochs=50, 
                    validation_data=(X_test, y_test),
                    batch_size=32,
                    verbose=0)

## Forecast
predictions = model.predict(X_test)
predictions = scaler.inverse_transform(predictions)

## Plot
plt.figure(figsize=(14, 6))
plt.plot(y_test[:100], label='Actual')
plt.plot(predictions[:100], label='LSTM Forecast')
plt.xlabel('Time')
plt.ylabel('Value')
plt.title('LSTM Time Series Forecast')
plt.legend()
plt.show()
```

---


<a id="time-complete-time-series-workflow"></a>
## 28 · COMPLETE TIME SERIES WORKFLOW

**✅ End-to-End Pipeline**
```python
## 1. LOAD & EXPLORE
df = pd.read_csv('data.csv', parse_dates=['date'], index_col='date')
df.plot(figsize=(14, 6))

## 2. CHECK STATIONARITY
test_stationarity(df['value'])

## 3. DECOMPOSE
decomposition = seasonal_decompose(df['value'], model='additive', period=12)
decomposition.plot()

## 4. MAKE STATIONARY (if needed)
df['stationary'] = df['value'].diff().dropna()

## 5. SPLIT TRAIN/TEST (temporal split!)
train_size = int(len(df) * 0.8)
train = df.iloc[:train_size]
test = df.iloc[train_size:]

## 6. FIT MODEL
model = Prophet()
model.fit(train.reset_index().rename(columns={'date': 'ds', 'value': 'y'}))

## 7. FORECAST
future = model.make_future_dataframe(periods=len(test), freq='D')
forecast = model.predict(future)

## 8. EVALUATE
predictions = forecast.iloc[-len(test):]['yhat'].values
actual = test['value'].values

mae = np.mean(np.abs(actual - predictions))
rmse = np.sqrt(np.mean((actual - predictions)**2))
mape = np.mean(np.abs((actual - predictions) / actual)) * 100

print(f"MAE: {mae:.2f}")
print(f"RMSE: {rmse:.2f}")
print(f"MAPE: {mape:.2f}%")

## 9. VISUALIZE
plt.figure(figsize=(14, 6))
plt.plot(train.index, train['value'], label='Train')
plt.plot(test.index, test['value'], label='Actual')
plt.plot(test.index, predictions, label='Forecast', linestyle='--')
plt.legend()
plt.show()
```

---

**Tags:** #time-series #forecasting #arima #prophet #lstm #seasonality  
**Difficulty:** ⭐⭐⭐ Medium  
**Time to Master:** 2-3 weeks  
**Last Updated:** 2026-11-11
