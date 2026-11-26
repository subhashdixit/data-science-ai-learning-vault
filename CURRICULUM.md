# Data Science and AI Curriculum

Read the numbered folders and notes in the order below. Nested topics belong inside their linked notes. Each linked subject uses one main Markdown note. Its numbered sections contain the detailed explanations. Folder numbers give the reading order; the lists below preserve the granular curriculum.

## Folder reading order

```text
data-science-ai-learning-vault/
    01-Foundations/
        01-Python/
            Python.md
        02-NumPy/
            NumPy.md
        03-Pandas/
            Pandas.md
        04-SQL/
            SQL.md
        05-Math/
            Math.md
        06-Computer-Science/
            Computer-Science.md
        07-Software-Engineering/
            Software-Engineering.md
    02-Statistics-and-Data/
        01-Data-Engineering/
            Data-Engineering.md
        02-Statistics/
            Statistics.md
        03-EDA/
            Data.md
        04-Product-Analytics/
            Product-Analytics.md
        05-Time-Series/
            Time-Series.md
    03-Machine-Learning/
        Machine-Learning.md
    04-Deep-Learning/
        Deep-Learning.md
    05-NLP/
        NLP.md
    06-AI-Systems/
        AI-Systems.md
    07-MLOps-Deployment/
        MLOps.md
    08-Projects/
        Projects.md
    09-Interview-Prep/
        Interview-Prep.md
    10-Resources/
        01-Learning-Reference.md
        02-Learning-Roadmap.md
```

## 01-Foundations

### [01 Python](01-Foundations/01-Python/Python.md)

- From raw records to reliable results
- Syntax and Variables
  - Running Python code
  - Built-in types, truthiness, and None
  - Identity, equality, mutability, and copies
  - Operators and short-circuiting
- Control Flow
  - If Else Statements
  - For Loops
  - While Loops
  - List Comprehensions
  - Loop control and structural pattern matching
- Functions and Scope
  - Function Definition
  - Arguments and Parameters
  - Lambda Functions
  - Closures
  - Scope Rules
  - Positional-only, keyword-only, and variadic arguments
  - Recursion and the base case
- Data Structures
  - Lists and Tuples
  - Dictionaries and Sets
  - Strings
  - Collections Module
  - Slicing, unpacking, sorting, and enumerate
  - Hashability and container costs
  - String formatting, normalization, and regular expressions
- Object Oriented Programming
  - Classes and Objects
  - Inheritance
  - Polymorphism
  - Encapsulation
  - Magic Methods
  - Design Patterns
  - Dataclasses and default factories
  - Properties and descriptors
  - Method resolution order and super
  - Instance, class, and static methods
- Functional Programming
  - Pure functions, composition, and controlled side effects
- Decorators and Generators
  - Iterables, iterators, and lazy pipelines
  - Generator functions and expressions
  - Decorators and preserving function metadata
- Context Managers
  - Custom context managers and resource stacks
- Error Handling
  - Exception types, chaining, else, and finally
- File IO
  - Path handling, CSV, JSON, and serialization
  - Buffered I/O and bounded memory
- Modules, packages, and project structure
  - Imports, module namespaces, and the main guard
  - Virtual environments and dependencies
  - pyproject.toml, wheels, and distributions
- Type hints and API contracts
  - Unions, optional values, and narrowing
  - Generics, structural protocols, and interfaces
- Testing, debugging, and logging
  - Unit, integration, and boundary tests
  - Test doubles, fixtures, and deterministic tests
  - Tracebacks, debugger, and structured logging
- Concurrency and parallelism
  - Threads, the GIL, and free-threaded CPython
  - Processes, worker pools, and serialization
  - Asyncio, await, and the event loop
  - Race conditions, queues, and cancellation
- Performance and runtime internals
  - Timing, profiling, and Big O
  - Object lifetime, garbage collection, and weak references
  - Bytecode, introspection, and dynamic dispatch
  - Caching, memory profiling, and invalidation
  - Metaclasses and class creation
- Standard-library tools for data work
  - Dates, time zones, and aware datetimes
  - Decimals, random generators, and reproducibility
  - Itertools and grouping sorted streams
  - Command-line tools and local databases
- Worked walkthrough: clean and summarize listings

### [01 NumPy](01-Foundations/02-NumPy/NumPy.md)

- Array-Fundamentals
- Indexing-and-Slicing
- Broadcasting
- Universal-Functions
- Linear-Algebra-Operations
- Random-Number-Generation
- Performance-Optimization

### [01 Pandas](01-Foundations/03-Pandas/Pandas.md)

- Series-and-DataFrames
- Data-Loading
- Data-Cleaning
  - Missing-Values
  - Duplicates
  - Outliers
  - Data-Types
- Data-Transformation
  - Filtering-and-Selection
  - Sorting
  - GroupBy-Operations
  - Aggregations
  - Merging-and-Joining
  - Reshaping
- Time-Series-in-Pandas
- Performance-Tips

### [01 SQL](01-Foundations/04-SQL/SQL.md)

- Database-Basics
- SELECT-Queries
- WHERE-and-Filtering
- JOINs
  - INNER-JOIN
  - LEFT-RIGHT-JOIN
  - FULL-OUTER-JOIN
  - CROSS-JOIN
- Aggregations-GROUP-BY
- Subqueries
- Window-Functions
- CTEs-Common-Table-Expressions
- Data-Manipulation
- Query-Optimization

### [01 Mathematics for Data and AI](01-Foundations/05-Math/Math.md)

- Linear Algebra
  - Vectors
    - Vector-Basics
    - Vector-Operations
    - Dot-Product
    - Cross-Product
    - Vector-Spaces
  - Matrices
    - Matrix-Basics
    - Matrix-Operations
    - Matrix-Multiplication
    - Transpose-and-Inverse
    - Determinants
    - Special-Matrices
  - Eigenvalues-and-Eigenvectors
  - Matrix-Decompositions
    - LU-Decomposition
    - QR-Decomposition
    - SVD-Singular-Value-Decomposition
    - Eigendecomposition
    - Cholesky-Decomposition
  - Norms-and-Distances
- Calculus
  - Derivatives
    - Single-Variable
    - Partial-Derivatives
    - Chain-Rule
    - Product-and-Quotient-Rules
    - Gradient-Vector
  - Integrals
  - Multivariable-Calculus
    - Gradients
    - Jacobians
    - Hessians
    - Directional-Derivatives
  - Optimization
    - Finding-Extrema
    - Lagrange-Multipliers
    - Constrained-Optimization
- Probability
  - Probability-Basics
    - Sample-Spaces-and-Events
    - Probability-Rules
    - Conditional-Probability
    - Bayes-Theorem
    - Independence
  - Random-Variables
    - Discrete-Random-Variables
    - Continuous-Random-Variables
    - Expected-Value
    - Variance-and-Standard-Deviation
    - Moments
  - Probability-Distributions
    - Discrete-Distributions
      - Bernoulli
      - Binomial
      - Poisson
      - Geometric
      - Negative-Binomial
    - Continuous-Distributions
      - Uniform
      - Normal-Gaussian
      - Exponential
      - Gamma-and-Beta
      - Chi-Squared
      - T-Distribution
      - F-Distribution
    - Multivariate-Distributions
  - Joint-and-Marginal-Distributions
  - Covariance-and-Correlation
  - Law-of-Large-Numbers-and-CLT
- Optimization Theory
  - Gradient-Descent
    - Batch-Gradient-Descent
    - Stochastic-Gradient-Descent
    - Mini-Batch-Gradient-Descent
    - Learning-Rate-Strategies
  - Advanced-Optimizers
    - Momentum
    - AdaGrad
    - RMSprop
    - Adam
    - AdamW
  - Convex-Optimization
  - Non-Convex-Optimization
- Additional Mathematical Foundations
  - Rank-Conditioning-and-Numerical-Stability
  - Projections-Orthogonality-and-Least-Squares
  - Likelihood-Log-Likelihood-MLE-and-MAP
  - Entropy-Cross-Entropy-and-KL-Divergence
  - Numerical-Gradient-Checking
  - Monte-Carlo-Simulation-and-Rejection-Sampling

### [01 Computer Science Fundamentals](01-Foundations/06-Computer-Science/Computer-Science.md)

- Data-Structures
  - Arrays-and-Lists
  - Stacks-and-Queues
  - Linked-Lists
  - Trees
    - Binary-Trees
    - Binary-Search-Trees
    - Heaps
    - Tries
  - Graphs
    - Graph-Representations
    - Graph-Traversal
    - Graph-Algorithms
  - Hash-Tables
- Algorithms
  - Searching
  - Sorting
  - Recursion
  - Dynamic-Programming
  - Greedy-Algorithms
  - Divide-and-Conquer
  - Backtracking
- Complexity-Analysis
  - Time-Complexity
  - Space-Complexity
  - Big-O-Notation

### [01 Software Engineering for Data and AI](01-Foundations/07-Software-Engineering/Software-Engineering.md)

  - Linux-Shell-and-CLI
    - Files-Processes-Permissions-and-Pipes
  - Python-Engineering
    - Modules-Package-Layouts-and-Dependency-Locking
    - Type-Hints-and-Data-Contracts
    - Unit-Integration-and-Regression-Tests
    - Debugging-Profiling-and-Structured-Logging
  - HTTP-APIs-JSON-and-Authentication-Basics
  - Reproducible-Environments-and-Random-Seeds
  - Concurrency-Parallelism-and-Memory
- Data Engineering and Analytics Engineering — Model, transform, validate, and operate data pipelines

### [02 Development Tools](01-Foundations/07-Software-Engineering/Software-Engineering.md)

- Git-and-GitHub
- Jupyter-Notebooks
- VS-Code
- Virtual-Environments
- Package-Management

## 02-Statistics-and-Data

### [01 Data Engineering and Analytics Engineering](02-Statistics-and-Data/01-Data-Engineering/Data-Engineering.md)

    - Data Engineering for ML
      - Data-Pipelines
      - ETL-Processes
      - Data-Validation
      - Data-Versioning
        - DVC
        - Git-LFS
      - Workflow-Orchestration
        - Apache-Airflow
        - Prefect
        - Kubeflow-Pipelines
    - Data Modeling and Storage
      - Table-Grain-Keys-Cardinality-and-Join-Fanout
      - Transactions-Isolation-and-Indexes
      - Normalization-and-Dimensional-Modeling
      - Fact-and-Dimension-Tables
      - Slowly-Changing-Dimensions
      - Columnar-Formats-Partitioning-and-File-Sizing
      - Warehouses-Lakes-and-Lakehouses
    - Ingestion and Transformation
      - Batch-Streaming-and-Change-Data-Capture
      - Event-Time-Watermarks-and-Late-Arrivals
      - Idempotency-Deduplication-and-Delivery-Semantics
      - Incremental-Models-Backfills-and-Reprocessing
      - Distributed-Execution-Shuffles-and-Query-Plans
      - Data-Contracts-Schema-Evolution-and-Lineage
      - Quality-Tests-Freshness-and-Reconciliation
    - Analytics Engineering
      - Staging-Intermediate-and-Mart-Layers
      - Metric-Definitions-and-Semantic-Layers
      - BI-Dashboards-and-Data-Documentation
      - Orchestration-Dependencies-Retries-and-SLAs
      - Cost-Performance-and-Ownership
    - Pipeline Lab
      - Ingest-Raw-Events-Validate-Build-a-Mart-and-Backfill
      - Demonstrate-Reruns-Schema-Changes-and-Duplicate-Events
- Statistics and Experimentation — Inference, EDA, product metrics, and causal experiments

### [01 Statistics](02-Statistics-and-Data/02-Statistics/Statistics.md)

  - What statistics is and what questions it answers
  - Types of statistics: descriptive and inferential
  - Populations, samples, parameters, and statistics
  - Variables, data types, and measurement scales
  - How probability supports statistical inference
  - What EDA is and how it fits with statistics
  - From exploring data to inference, experiments, and decisions
  - Chapter map and suggested reading order
  - Descriptive Statistics
    - Central-Tendency
      - Mean-Median-Mode
      - Weighted-Averages
      - When-to-Use-What
    - Dispersion
      - Range-and-IQR
      - Variance-and-Standard-Deviation
      - Coefficient-of-Variation
      - MAD-Mean-Absolute-Deviation
    - Distribution-Shape
      - Skewness
      - Kurtosis
      - Symmetry
    - Summary-Statistics
  - Inferential Statistics
    - Sampling
      - Sampling-Methods
      - Sampling-Distributions
      - Central-Limit-Theorem
      - Bootstrapping
    - Confidence-Intervals
    - Hypothesis-Testing
      - Fundamentals
        - Null-and-Alternative
        - Type-I-and-II-Errors
        - p-values
        - Significance-Levels
        - Power-Analysis
      - Parametric-Tests
        - Z-Test
        - T-Test
        - ANOVA
        - F-Test
      - Non-Parametric-Tests
        - Chi-Square-Test
        - Mann-Whitney-U-Test
        - Wilcoxon-Signed-Rank
        - Kruskal-Wallis
        - Kolmogorov-Smirnov
      - Multiple-Testing-Correction
    - Correlation-and-Association
      - Pearson-Correlation
      - Spearman-Correlation
      - Kendall-Tau
      - Partial-Correlation
    - Bayesian-Statistics
      - Bayesian-vs-Frequentist
      - Prior-and-Posterior
      - Bayesian-Inference
      - MCMC-Methods
  - Experimental Design
    - A-B-Testing
      - Design-Principles
      - Sample-Size-Calculation
      - Running-Experiments
      - Analysis-and-Interpretation
      - Common-Pitfalls
      - Randomization-Units-and-Interference
      - Sample-Ratio-Mismatch-and-Instrumentation-Checks
      - Primary-Metrics-and-Guardrails
      - Variance-Reduction-and-CUPED
      - Sequential-Monitoring-and-Peeking
      - Novelty-Effects-and-Long-Term-Impact
      - Experiment-Readout-and-Launch-Decision-Lab
    - Multivariate-Testing
    - Randomized-Controlled-Trials
    - Causal-Inference
      - Causation-vs-Correlation
      - Confounding-Variables
      - Propensity-Score-Matching
      - Difference-in-Differences
      - Potential-Outcomes-and-Estimands
      - Causal-Graphs-Confounders-Mediators-and-Colliders
      - Overlap-and-Identification-Assumptions
      - Weighting-and-Doubly-Robust-Estimation
      - Parallel-Trends-Event-Studies-and-Placebo-Tests
      - Instrumental-Variables-and-Regression-Discontinuity
      - Synthetic-Control-and-Sensitivity-Analysis
  - Robust Inference and Applied Modeling
    - Effect-Sizes-and-Practical-Significance
    - Permutation-Tests-and-Robust-Summaries
    - Generalized-Linear-Models-and-Link-Functions
    - Mixed-Effects-and-Hierarchical-Models
    - Bayesian-Prior-and-Posterior-Predictive-Checks
    - Survival-Analysis
      - Right-Censoring-and-Kaplan-Meier
      - Cox-Models-and-Proportional-Hazards
- EDA and visualization

### [01 Data Understanding and Preparation](02-Statistics-and-Data/03-EDA/Data.md)

- Explore — → prepare → engineer → select features
- Exploratory Data Analysis — One document for exploratory data analysis, data diagnosis, and visualization.
  - EDA-Process
  - Univariate-Analysis
  - Bivariate-Analysis
  - Multivariate-Analysis
  - Missing-Data-Analysis
    - Types-of-Missingness
      - MCAR-Missing-Completely-at-Random
      - MAR-Missing-at-Random
      - MNAR-Missing-Not-at-Random
    - Missing-Data-Visualization
    - Impact-Assessment
  - Outlier-Detection
    - Statistical-Methods
      - Z-Score-Method
      - IQR-Method
      - Modified-Z-Score
      - Grubbs-Test
    - Visualization-Methods
      - Box-Plots
      - Scatter-Plots
      - Distribution-Plots
    - Machine-Learning-Methods
      - Isolation-Forest — → Anomaly Detection (ML)
      - Local-Outlier-Factor — → Anomaly Detection (ML)
      - One-Class-SVM — → Anomaly Detection (ML)
    - Domain-Specific-Outliers
  - Data-Quality-Assessment
  - Data Visualization
    - Visualization-Principles
      - Chart-Selection-Guide
      - Color-Theory
      - Storytelling-with-Data
      - Common-Mistakes
    - Matplotlib
      - Basic-Plots
      - Customization
      - Subplots
      - Advanced-Plots
    - Seaborn
      - Statistical-Plots
      - Categorical-Plots
      - Regression-Plots
      - Matrix-Plots
    - Plotly
      - Interactive-Plots
      - Dashboards
      - 3D-Plots
    - Advanced-Visualization
      - Geographical-Maps
      - Network-Graphs
      - Hierarchical-Plots
      - Animation
- Data Preparation and Feature Engineering
  - Data Preprocessing
    - Data-Cleaning
    - Missing-Value-Handling
      - Deletion-Methods
      - Imputation-Methods
        - Mean-Median-Mode
        - Forward-Backward-Fill
        - KNN-Imputation
        - Iterative-Imputation
      - Model-Based-Imputation
    - Encoding-Categorical-Variables
      - Label-Encoding
      - One-Hot-Encoding
      - Ordinal-Encoding
      - Target-Encoding
      - Frequency-Encoding
      - Hash-Encoding
    - Feature-Scaling
      - Standardization-Z-Score
      - Min-Max-Normalization
      - Robust-Scaling
      - Max-Abs-Scaling
      - Unit-Vector-Scaling
    - Handling-Imbalanced-Data
      - Resampling-Methods
        - Random-Oversampling
        - Random-Undersampling
        - SMOTE
        - ADASYN
        - Tomek-Links
      - Class-Weights
      - Ensemble-Methods
  - Feature Engineering
    - Feature-Creation
      - Mathematical-Transformations
      - Polynomial-Features
      - Interaction-Features
      - Domain-Specific-Features
      - Aggregation-Features
    - Feature-Transformation
      - Log-Transform
      - Square-Root-Transform
      - Box-Cox-Transform
      - Yeo-Johnson-Transform
      - Binning-Discretization
    - Text-Features
      - Bag-of-Words
      - TF-IDF
      - N-grams
    - Automated-Feature-Engineering
  - Feature Selection
    - Filter-Methods
      - Correlation-Based
      - Chi-Square-Test
      - Information-Gain
      - ANOVA-F-Test
      - Mutual-Information
    - Wrapper-Methods
      - Forward-Selection
      - Backward-Elimination
      - Recursive-Feature-Elimination
    - Embedded-Methods
      - Lasso-L1
      - Tree-Based-Importance

### [01 Product Analytics and Decision Making](02-Statistics-and-Data/04-Product-Analytics/Product-Analytics.md)

- KPI-Trees-Guardrails-and-Metric-Definitions
- Funnels-Cohorts-Retention-and-Churn
- Segmentation-and-Metric-Decomposition
- Event-Instrumentation-and-Measurement-Bias
- Dashboard-Design-and-Executive-Readouts
- Product-Case-Lab-From-SQL-to-Recommendation

### [01 Time Series Analysis](02-Statistics-and-Data/05-Time-Series/Time-Series.md)

        - Time Series Fundamentals
          - What-is-Time-Series
          - Time-Series-vs-Cross-Sectional
          - Types-of-Time-Series
          - Time-Series-Components
            - Trend
            - Seasonality
            - Cyclical-Patterns
            - Irregular-Noise
          - Decomposition-Methods
            - Classical-Decomposition
            - STL-Seasonal-Trend-Loess
            - X-13-ARIMA-SEATS
          - Time-Series-Visualization
        - Stationarity
          - Concept-of-Stationarity
          - Testing-for-Stationarity
            - ADF-Test
            - KPSS-Test
            - PP-Test
            - Zivot-Andrews-Test
          - Making-Time-Series-Stationary
            - Differencing
            - Detrending
            - Log-Transformation
            - Box-Cox-Transformation
          - Unit-Root-Tests
        - Autocorrelation
          - ACF-Autocorrelation-Function
          - PACF-Partial-Autocorrelation
          - Cross-Correlation-Function
          - Ljung-Box-Test
          - Durbin-Watson-Test
        - Classical Models
          - Moving-Average-Models
          - Exponential-Smoothing
            - Simple-Exponential-Smoothing
            - Holts-Linear-Trend
            - Holts-Winters-Seasonal
            - ETS-Framework
          - ARIMA-Family
            - AR-Autoregressive
            - MA-Moving-Average
            - ARMA-Models
            - ARIMA-Models
            - SARIMA-Seasonal
            - SARIMAX-with-Exogenous
            - Auto-ARIMA
          - Information-Criteria
        - Multivariate Time Series
          - VAR-Vector-Autoregression
          - VARMA-Models
          - Cointegration
            - Engle-Granger-Test
            - Johansen-Test
            - VECM-Vector-Error-Correction
          - Dynamic-Factor-Models
        - State Space Models
          - State-Space-Representation
          - Kalman-Filter
          - Particle-Filters
          - Hidden-Markov-Models
          - BSTS-Bayesian-Structural-TS
        - Modern Forecasting
          - Facebook-Prophet
            - Prophet-Components
            - Trend-Models
            - Seasonality-Models
            - Holiday-Effects
            - External-Regressors
            - Prophet-Hyperparameters
            - Prophet-Diagnostics
            - Prophet-Advanced-Features
            - Prophet-in-Production
          - NeuralProphet
          - AutoML-for-Time-Series
          - Ensemble-Forecasting
        - Deep Learning for TS
          - RNN-Based forecasting — → 02-Recurrent-Neural-Networks.md#regression-example
          - CNN-Based
            - 1D-CNN
            - TCN-Temporal-Convolutional
            - WaveNet
          - Transformer-Based
            - Temporal-Fusion-Transformer
            - Informer
            - Autoformer
            - PatchTST
          - N-BEATS
          - DeepAR
          - TimesNet
        - Specialized Topics
          - Anomaly-Detection-in-TS
          - Change-Point-Detection
          - Intermittent-Demand
          - Hierarchical-Time-Series
          - Probabilistic-Forecasting
          - High-Frequency-Data
        - Cross Validation for TS
          - Why-Regular-CV-Fails
          - Time-Series-Split
            - Forward-Chaining
            - Rolling-Window
            - Expanding-Window
          - Walk-Forward-Validation
          - Prophet-Cross-Validation
          - Backtesting-Strategies
        - Evaluation Metrics
          - Point-Forecast-Metrics
            - MAE-MSE-RMSE
            - MAPE-sMAPE
            - MASE-RMSSE
          - Interval-Forecast-Metrics
          - Probabilistic-Metrics
            - CRPS
            - Quantile-Loss
          - Business-Metrics
        - Feature Engineering for TS
          - Lag-Features
          - Rolling-Window-Features
          - Date-Time-Features
          - Domain-Specific-Features
          - Fourier-Features
        - Real World Applications
          - Demand-Forecasting
          - Financial-Time-Series
          - Energy-Forecasting
          - Web-Traffic
          - IoT-Sensors
        - Advanced Concepts
          - Multi-Horizon-Forecasting
          - Transfer-Learning-in-TS
          - Online-Learning
          - Missing-Data-Handling
          - Causal-Time-Series
        - Production Best Practices
          - Model-Selection-Strategy
          - Retraining-Strategies
          - Monitoring-and-Alerting
          - Scalability
        - Demand Forecasting — Application theory covering promotions, stockouts, backtesting, and inventory decisions.
          - Stockouts-Promotions-and-Missing-Demand
          - Rolling-Backtest-and-Baseline-Comparison
          - Inventory-Costs-and-Forecast-Monitoring
- Applied AI
  - Natural Language Processing — Represent, model, and evaluate text

## 03-Machine-Learning

Machine Learning has one notes file: [Machine-Learning.md](03-Machine-Learning/Machine-Learning.md). Main topics, subtopics and detailed algorithms are sections inside that file. The topic hierarchy and saved folder outline below are references; they do not require separate note files.

### Current physical layout

```text
03-Machine-Learning/
    01-Machine-Learning.md
```

### Topic hierarchy inside the single Markdown

- [01 · What is machine learning?](03-Machine-Learning/Machine-Learning.md#ml-01)
- [02 · Where ML fits](03-Machine-Learning/Machine-Learning.md#ml-02)
- [03 · The words we use](03-Machine-Learning/Machine-Learning.md#ml-03)
- [04 · Types of machine learning](03-Machine-Learning/Machine-Learning.md#ml-04)
    - [4.1 · Supervised learning](03-Machine-Learning/Machine-Learning.md#ml-05)
        - [4.1.1 · Regression](03-Machine-Learning/Machine-Learning.md#ml-05-1)
            - [4.1.1.1 · Linear models](03-Machine-Learning/Machine-Learning.md#ml-05-2)
                - [4.1.1.1.1 · Simple linear regression](03-Machine-Learning/Machine-Learning.md#ml-slr)
                - [4.1.1.1.2 · Multiple linear regression](03-Machine-Learning/Machine-Learning.md#ml-mlr)
                - [4.1.1.1.3 · Polynomial regression](03-Machine-Learning/Machine-Learning.md#ml-polynomial)
                - [4.1.1.1.4 · Ridge regression](03-Machine-Learning/Machine-Learning.md#ml-ridge)
                - [4.1.1.1.5 · Lasso regression](03-Machine-Learning/Machine-Learning.md#ml-lasso)
                - [4.1.1.1.6 · Elastic Net](03-Machine-Learning/Machine-Learning.md#ml-elastic-net)
                - [4.1.1.1.7 · Bayesian linear regression](03-Machine-Learning/Machine-Learning.md#ml-bayesian)
                - [4.1.1.1.8 · Quantile regression](03-Machine-Learning/Machine-Learning.md#ml-quantile)
                - [4.1.1.1.9 · Poisson regression](03-Machine-Learning/Machine-Learning.md#ml-poisson)
                - [4.1.1.1.10 · Huber regression](03-Machine-Learning/Machine-Learning.md#ml-huber)
                - [4.1.1.1.11 · Compare the models and read model output](03-Machine-Learning/Machine-Learning.md#ml-linear-comparison)
            - [4.1.1.2 · Tree-based regression models](03-Machine-Learning/Machine-Learning.md#ml-tree-models)
                - [4.1.1.2.1 · Decision Tree Regressor](03-Machine-Learning/Machine-Learning.md#ml-decision-tree)
                    - [Regression criteria, Gini, entropy, and information gain](03-Machine-Learning/Machine-Learning.md#tree-split-criteria)
                    - [Worked split calculations](03-Machine-Learning/Machine-Learning.md#tree-rent-data)
                - [4.1.1.2.2 · Random Forest Regressor](03-Machine-Learning/Machine-Learning.md#ml-random-forest)
                - [4.1.1.2.3 · Extra Trees Regressor](03-Machine-Learning/Machine-Learning.md#ml-extra-trees)
                - [4.1.1.2.4 · Gradient Boosting Regressor](03-Machine-Learning/Machine-Learning.md#ml-gradient-boosting)
                - [4.1.1.2.5 · XGBoost Regressor](03-Machine-Learning/Machine-Learning.md#ml-xgboost)
                - [4.1.1.2.6 · LightGBM Regressor](03-Machine-Learning/Machine-Learning.md#ml-lightgbm)
                - [4.1.1.2.7 · CatBoost Regressor](03-Machine-Learning/Machine-Learning.md#ml-catboost)
                - [4.1.1.2.8 · Histogram Gradient Boosting Regressor](03-Machine-Learning/Machine-Learning.md#ml-hist-gradient-boosting)
                - [4.1.1.2.9 · Compare tree models and check real-world behavior](03-Machine-Learning/Machine-Learning.md#ml-tree-comparison)
            - [4.1.1.3 · Support Vector Regression](03-Machine-Learning/Machine-Learning.md#ml-svr)
                - [4.1.1.3.1 · Linear SVR](03-Machine-Learning/Machine-Learning.md#ml-linear-svr)
                - [4.1.1.3.2 · Polynomial SVR](03-Machine-Learning/Machine-Learning.md#ml-polynomial-svr)
                - [4.1.1.3.3 · RBF SVR](03-Machine-Learning/Machine-Learning.md#ml-rbf-svr)
                - [4.1.1.3.4 · Nu-SVR](03-Machine-Learning/Machine-Learning.md#ml-nu-svr)
                - [4.1.1.3.5 · Compare SVR variants and check the fit](03-Machine-Learning/Machine-Learning.md#ml-svr-comparison)
            - [4.1.1.4 · Nearest-neighbor regression models](03-Machine-Learning/Machine-Learning.md#ml-neighbors)
                - [4.1.1.4.1 · K-Nearest Neighbors Regressor](03-Machine-Learning/Machine-Learning.md#ml-knn-regressor)
                - [4.1.1.4.2 · Locally Weighted Regression](03-Machine-Learning/Machine-Learning.md#ml-local-regression)
                - [4.1.1.4.3 · Compare local methods](03-Machine-Learning/Machine-Learning.md#ml-neighbor-comparison)
            - [4.1.1.5 · Ensemble regression methods](03-Machine-Learning/Machine-Learning.md#ml-ensembles)
                - [4.1.1.5.1 · Voting Regressor](03-Machine-Learning/Machine-Learning.md#ml-voting)
                - [4.1.1.5.2 · Bagging Regressor](03-Machine-Learning/Machine-Learning.md#ml-bagging)
                - [4.1.1.5.3 · Stacking Regressor](03-Machine-Learning/Machine-Learning.md#ml-stacking)
                - [4.1.1.5.4 · Blending](03-Machine-Learning/Machine-Learning.md#ml-blending)
                - [4.1.1.5.5 · Choose and evaluate an ensemble](03-Machine-Learning/Machine-Learning.md#ml-ensemble-comparison)
            - [4.1.1.6 · Specialized regression models](03-Machine-Learning/Machine-Learning.md#ml-specialized)
                - [4.1.1.6.1 · Gaussian Process Regression](03-Machine-Learning/Machine-Learning.md#ml-gaussian-process)
                - [4.1.1.6.2 · Isotonic Regression](03-Machine-Learning/Machine-Learning.md#ml-isotonic)
                - [4.1.1.6.3 · Match the model to the requirement](03-Machine-Learning/Machine-Learning.md#ml-specialized-comparison)
            - [4.1.1.7 · Neural networks for regression](03-Machine-Learning/Machine-Learning.md#ml-neural-regression)
                - [4.1.1.7.1 · MLP Regressor — forward pass, loss, and learning](03-Machine-Learning/Machine-Learning.md#ml-mlp-regressor)
                - [4.1.1.7.2 · Match the regression output and loss to the target](03-Machine-Learning/Machine-Learning.md#ml-regression-heads)
                - [4.1.1.7.3 · Sequence and spatial regression networks](03-Machine-Learning/Machine-Learning.md#ml-sequence-regression)
                - [4.1.1.7.4 · Compare regression families on the real problem](03-Machine-Learning/Machine-Learning.md#ml-regression-family-comparison)
        - [4.1.2 · Classification](03-Machine-Learning/Machine-Learning.md#ml-classification)
            - [4.1.2.1 · Linear classifiers and discriminant analysis](03-Machine-Learning/Machine-Learning.md#ml-class-linear)
                - [4.1.2.1.1 · Binary Logistic Regression](03-Machine-Learning/Machine-Learning.md#ml-class-logistic)
                - [4.1.2.1.2 · Multiclass / Multinomial Logistic Regression](03-Machine-Learning/Machine-Learning.md#ml-class-multinomial)
                - [4.1.2.1.3 · Linear Discriminant Analysis (LDA)](03-Machine-Learning/Machine-Learning.md#ml-class-lda)
                - [4.1.2.1.4 · Quadratic Discriminant Analysis (QDA)](03-Machine-Learning/Machine-Learning.md#ml-class-qda)
                - [4.1.2.1.5 · Perceptron](03-Machine-Learning/Machine-Learning.md#ml-class-perceptron)
                - [4.1.2.1.6 · Compare these classifiers](03-Machine-Learning/Machine-Learning.md#ml-class-linear-comparison)
            - [4.1.2.2 · Tree-based classification models](03-Machine-Learning/Machine-Learning.md#ml-class-trees)
                - [4.1.2.2.1 · Decision Tree Classifier](03-Machine-Learning/Machine-Learning.md#ml-class-decision-tree)
                - [4.1.2.2.2 · Random Forest Classifier](03-Machine-Learning/Machine-Learning.md#ml-class-random-forest)
                - [4.1.2.2.3 · Extra Trees Classifier](03-Machine-Learning/Machine-Learning.md#ml-class-extra-trees)
                - [4.1.2.2.4 · Gradient Boosting Classifier](03-Machine-Learning/Machine-Learning.md#ml-class-gradient-boosting)
                - [4.1.2.2.5 · XGBoost Classifier](03-Machine-Learning/Machine-Learning.md#ml-class-xgboost)
                - [4.1.2.2.6 · LightGBM Classifier](03-Machine-Learning/Machine-Learning.md#ml-class-lightgbm)
                - [4.1.2.2.7 · CatBoost Classifier](03-Machine-Learning/Machine-Learning.md#ml-class-catboost)
                - [4.1.2.2.8 · Histogram Gradient Boosting Classifier](03-Machine-Learning/Machine-Learning.md#ml-class-hist-gradient)
                - [4.1.2.2.9 · Compare tree classifiers](03-Machine-Learning/Machine-Learning.md#ml-class-tree-comparison)
            - [4.1.2.3 · Support vector classifiers](03-Machine-Learning/Machine-Learning.md#ml-class-svm)
                - [4.1.2.3.1 · Linear SVM Classifier](03-Machine-Learning/Machine-Learning.md#ml-class-linear-svc)
                - [4.1.2.3.2 · Polynomial SVM Classifier](03-Machine-Learning/Machine-Learning.md#ml-class-polynomial-svc)
                - [4.1.2.3.3 · RBF SVM Classifier](03-Machine-Learning/Machine-Learning.md#ml-class-rbf-svc)
                - [4.1.2.3.4 · Nu-SVM Classifier](03-Machine-Learning/Machine-Learning.md#ml-class-nu-svc)
                - [4.1.2.3.5 · One-vs-Rest and One-vs-One](03-Machine-Learning/Machine-Learning.md#ml-class-ovr-ovo)
            - [4.1.2.4 · Nearest-neighbor classifiers](03-Machine-Learning/Machine-Learning.md#ml-class-neighbors)
                - [4.1.2.4.1 · K-Nearest Neighbors Classifier](03-Machine-Learning/Machine-Learning.md#ml-class-knn)
            - [4.1.2.5 · Ensemble classification methods](03-Machine-Learning/Machine-Learning.md#ml-class-ensembles)
                - [4.1.2.5.1 · Voting Classifier](03-Machine-Learning/Machine-Learning.md#ml-class-voting)
                - [4.1.2.5.2 · Bagging Classifier](03-Machine-Learning/Machine-Learning.md#ml-class-bagging)
                - [4.1.2.5.3 · AdaBoost Classifier](03-Machine-Learning/Machine-Learning.md#ml-class-adaboost)
                - [4.1.2.5.4 · Stacking Classifier](03-Machine-Learning/Machine-Learning.md#ml-class-stacking)
                - [4.1.2.5.5 · Blending](03-Machine-Learning/Machine-Learning.md#ml-class-blending)
                - [4.1.2.5.6 · Compare ensemble methods](03-Machine-Learning/Machine-Learning.md#ml-class-ensemble-comparison)
            - [4.1.2.6 · Probabilistic classification models](03-Machine-Learning/Machine-Learning.md#ml-class-probabilistic)
                - [4.1.2.6.1 · Gaussian Naive Bayes](03-Machine-Learning/Machine-Learning.md#ml-class-gaussian-nb)
                - [4.1.2.6.2 · Multinomial Naive Bayes](03-Machine-Learning/Machine-Learning.md#ml-class-multinomial-nb)
                - [4.1.2.6.3 · Bernoulli Naive Bayes](03-Machine-Learning/Machine-Learning.md#ml-class-bernoulli-nb)
                - [4.1.2.6.4 · Bayesian Networks](03-Machine-Learning/Machine-Learning.md#ml-class-bayesian-network)
            - [4.1.2.7 · Specialized classification settings](03-Machine-Learning/Machine-Learning.md#ml-class-specialized)
                - [4.1.2.7.1 · Multi-Label Classification](03-Machine-Learning/Machine-Learning.md#ml-class-multilabel)
                - [4.1.2.7.2 · Multi-Output Classification](03-Machine-Learning/Machine-Learning.md#ml-class-multioutput)
                - [4.1.2.7.3 · Ordinal Classification](03-Machine-Learning/Machine-Learning.md#ml-class-ordinal)
                - [4.1.2.7.4 · One-Class Classification / Novelty Detection](03-Machine-Learning/Machine-Learning.md#ml-class-one-class)
            - [4.1.2.8 · Neural networks for classification](03-Machine-Learning/Machine-Learning.md#ml-class-neural)
                - [4.1.2.8.1 · MLP / Feed-Forward Classifier](03-Machine-Learning/Machine-Learning.md#ml-class-mlp)
                - [4.1.2.8.2 · Recurrent Classifier](03-Machine-Learning/Machine-Learning.md#ml-class-recurrent)
                - [4.1.2.8.3 · Match architecture to data](03-Machine-Learning/Machine-Learning.md#ml-class-neural-architectures)
            - [4.1.2.9 · Classification evaluation and model choice](03-Machine-Learning/Machine-Learning.md#ml-class-evaluation)
    - [4.2 · Unsupervised learning](03-Machine-Learning/Machine-Learning.md#ml-unsupervised)
        - [4.2.1 · Clustering](03-Machine-Learning/Machine-Learning.md#ml-unsup-clustering)
            - [4.2.1.1 · K-Means](03-Machine-Learning/Machine-Learning.md#ml-unsup-kmeans)
                - [Distances, scaling and compatible methods](03-Machine-Learning/Machine-Learning.md#ml-unsup-distance-choices)
                - [K-Means++ initialization](03-Machine-Learning/Machine-Learning.md#ml-unsup-kmeans-plusplus)
                - [Choosing K: elbow, silhouette and stability](03-Machine-Learning/Machine-Learning.md#ml-unsup-select-k)
            - [4.2.1.2 · K-Medoids](03-Machine-Learning/Machine-Learning.md#ml-unsup-kmedoids)
            - [4.2.1.3 · K-Modes and mixed-feature grouping](03-Machine-Learning/Machine-Learning.md#ml-unsup-kmodes)
            - [4.2.1.4 · Agglomerative clustering and dendrograms](03-Machine-Learning/Machine-Learning.md#ml-unsup-agglomerative)
            - [4.2.1.5 · Divisive clustering](03-Machine-Learning/Machine-Learning.md#ml-unsup-divisive)
            - [4.2.1.6 · DBSCAN](03-Machine-Learning/Machine-Learning.md#ml-unsup-dbscan)
            - [4.2.1.7 · OPTICS](03-Machine-Learning/Machine-Learning.md#ml-unsup-optics)
            - [4.2.1.8 · HDBSCAN](03-Machine-Learning/Machine-Learning.md#ml-unsup-hdbscan)
            - [4.2.1.9 · Gaussian Mixture Models and Expectation-Maximization](03-Machine-Learning/Machine-Learning.md#ml-unsup-gmm)
            - [4.2.1.10 · Spectral clustering](03-Machine-Learning/Machine-Learning.md#ml-unsup-spectral)
            - [4.2.1.11 · Mean Shift](03-Machine-Learning/Machine-Learning.md#ml-unsup-mean-shift)
            - [4.2.1.12 · Mini-Batch K-Means, BIRCH and Affinity Propagation](03-Machine-Learning/Machine-Learning.md#ml-unsup-scalable-clustering)
            - [4.2.1.13 · Clustering evaluation and choosing a method](03-Machine-Learning/Machine-Learning.md#ml-unsup-cluster-evaluation)
                - [Silhouette: full calculation and interpretation](03-Machine-Learning/Machine-Learning.md#ml-unsup-silhouette-worked)
        - [4.2.2 · Anomaly detection](03-Machine-Learning/Machine-Learning.md#ml-unsup-anomalies)
            - [4.2.2.1 · Statistical methods: Z-score, IQR and MAD](03-Machine-Learning/Machine-Learning.md#ml-unsup-statistical-anomalies)
            - [4.2.2.2 · Distance-based anomaly detection](03-Machine-Learning/Machine-Learning.md#ml-unsup-distance-anomalies)
            - [4.2.2.3 · Local Outlier Factor (LOF)](03-Machine-Learning/Machine-Learning.md#ml-unsup-lof)
            - [4.2.2.4 · Isolation Forest](03-Machine-Learning/Machine-Learning.md#ml-unsup-isolation)
            - [4.2.2.5 · One-Class SVM](03-Machine-Learning/Machine-Learning.md#ml-unsup-one-class-svm)
            - [4.2.2.6 · Autoencoders for anomaly detection](03-Machine-Learning/Machine-Learning.md#ml-unsup-autoencoder-anomalies)
            - [4.2.2.7 · Evaluate and compare anomaly detectors](03-Machine-Learning/Machine-Learning.md#ml-unsup-anomaly-evaluation)
        - [4.2.3 · Association rules and market-basket analysis](03-Machine-Learning/Machine-Learning.md#ml-unsup-association)
            - [4.2.3.1 · Read transactions and count itemsets](03-Machine-Learning/Machine-Learning.md#ml-unsup-itemsets)
            - [4.2.3.2 · Apriori](03-Machine-Learning/Machine-Learning.md#ml-unsup-apriori)
            - [4.2.3.3 · FP-Growth](03-Machine-Learning/Machine-Learning.md#ml-unsup-fp-growth)
            - [4.2.3.4 · Support, confidence, lift and rule evaluation](03-Machine-Learning/Machine-Learning.md#ml-unsup-rule-metrics)
        - [4.2.4 · Dimensionality reduction](03-Machine-Learning/Machine-Learning.md#ml-unsup-dimensions)
            - [4.2.4.1 · Principal Component Analysis (PCA)](03-Machine-Learning/Machine-Learning.md#ml-unsup-pca)
            - [4.2.4.2 · Truncated SVD and latent semantic analysis](03-Machine-Learning/Machine-Learning.md#ml-unsup-svd)
            - [4.2.4.3 · Nonnegative Matrix Factorization (NMF)](03-Machine-Learning/Machine-Learning.md#ml-unsup-nmf)
            - [4.2.4.4 · Independent Component Analysis (ICA)](03-Machine-Learning/Machine-Learning.md#ml-unsup-ica)
            - [4.2.4.5 · t-SNE](03-Machine-Learning/Machine-Learning.md#ml-unsup-tsne)
            - [4.2.4.6 · UMAP](03-Machine-Learning/Machine-Learning.md#ml-unsup-umap)
            - [4.2.4.7 · Where LDA belongs](03-Machine-Learning/Machine-Learning.md#ml-unsup-lda-boundary)
            - [4.2.4.8 · Autoencoder embeddings and reduction evaluation](03-Machine-Learning/Machine-Learning.md#ml-unsup-dimension-evaluation)
        - [4.2.5 · Put an unsupervised method into a useful workflow](03-Machine-Learning/Machine-Learning.md#ml-unsup-full-flow)
    - [4.3 · Self-supervised learning](03-Machine-Learning/Machine-Learning.md#ml-self-supervised)
        - [4.3.1 · Create a learning task from the available data](03-Machine-Learning/Machine-Learning.md#ml-self-supervised-objectives)
        - [4.3.2 · Main objectives and model examples](03-Machine-Learning/Machine-Learning.md#ml-self-supervised-models)
        - [4.3.3 · One contrastive example and how to evaluate it](03-Machine-Learning/Machine-Learning.md#ml-self-supervised-contrastive-example)
    - [4.4 · Semi-supervised learning](03-Machine-Learning/Machine-Learning.md#ml-semi-supervised)
        - [4.4.1 · Keep labeled, unlabeled and evaluation data separate](03-Machine-Learning/Machine-Learning.md#ml-semi-supervised-setup)
        - [4.4.2 · Main methods](03-Machine-Learning/Machine-Learning.md#ml-semi-supervised-methods)
        - [4.4.3 · One self-training round](03-Machine-Learning/Machine-Learning.md#ml-semi-supervised-example)
        - [4.4.4 · Weak supervision and a limited-label check](03-Machine-Learning/Machine-Learning.md#ml-semi-supervised-weak)
    - [4.5 · Reinforcement learning](03-Machine-Learning/Machine-Learning.md#ml-reinforcement)
        - [4.5.1 · Agent, environment, policy, rewards and returns](03-Machine-Learning/Machine-Learning.md#ml-rl-fundamentals)
        - [4.5.2 · Model-free methods](03-Machine-Learning/Machine-Learning.md#ml-rl-model-free)
        - [4.5.3 · Model-based and multi-agent learning](03-Machine-Learning/Machine-Learning.md#ml-rl-model-based)
        - [4.5.4 · Exploration, bandits and off-policy evaluation](03-Machine-Learning/Machine-Learning.md#ml-rl-bandits)
        - [4.5.5 · RLHF, preference methods and policy evaluation](03-Machine-Learning/Machine-Learning.md#ml-rl-human-feedback)

- [05 · End-to-end machine learning workflow](03-Machine-Learning/Machine-Learning.md#ml-workflow)
    - [5.1 · Define the problem before choosing a model](03-Machine-Learning/Machine-Learning.md#ml-workflow-problem)
    - [5.2 · Separate learning, choosing and checking](03-Machine-Learning/Machine-Learning.md#ml-workflow-data-split)
    - [5.3 · Build a baseline](03-Machine-Learning/Machine-Learning.md#ml-workflow-baseline)
    - [5.4 · Train and improve in a controlled way](03-Machine-Learning/Machine-Learning.md#ml-workflow-build)
    - [5.5 · Look at where the errors happen](03-Machine-Learning/Machine-Learning.md#ml-workflow-errors)
    - [5.6 · Save the complete prediction process](03-Machine-Learning/Machine-Learning.md#ml-workflow-reproduce)
- [06 · Data preparation and feature engineering](03-Machine-Learning/Machine-Learning.md#ml-data-preparation)
    - [6.1 · Check the raw data](03-Machine-Learning/Machine-Learning.md#ml-data-quality)
    - [6.2 · Handle missing values](03-Machine-Learning/Machine-Learning.md#ml-data-missing)
    - [6.3 · Convert categories into usable features](03-Machine-Learning/Machine-Learning.md#ml-data-encoding)
    - [6.4 · Transform numeric features](03-Machine-Learning/Machine-Learning.md#ml-data-transforms)
    - [6.5 · Create useful features](03-Machine-Learning/Machine-Learning.md#ml-data-create-features)
    - [6.6 · Build date, lag and rolling features safely](03-Machine-Learning/Machine-Learning.md#ml-data-time-features)
    - [6.7 · Feature selection and feature extraction](03-Machine-Learning/Machine-Learning.md#ml-data-selection)
    - [6.8 · Put preparation steps in a safe order](03-Machine-Learning/Machine-Learning.md#ml-data-preparation-order)
- [07 · Feature scaling](03-Machine-Learning/Machine-Learning.md#ml-feature-scaling)
    - [7.1 · Scaling, normalization and transformation](03-Machine-Learning/Machine-Learning.md#ml-scaling-terms)
    - [7.2 · Compare column scalers using one example](03-Machine-Learning/Machine-Learning.md#ml-scaling-worked)
    - [7.3 · Choose a scaler](03-Machine-Learning/Machine-Learning.md#ml-scaling-choose)
    - [7.4 · Normalize each row to unit length](03-Machine-Learning/Machine-Learning.md#ml-scaling-row-normalization)
    - [7.5 · See how scaling changes a distance decision](03-Machine-Learning/Machine-Learning.md#ml-scaling-distance)
    - [7.6 · Which models need attention to scale?](03-Machine-Learning/Machine-Learning.md#ml-scaling-models)
    - [7.7 · Fit once on training; reuse correctly](03-Machine-Learning/Machine-Learning.md#ml-scaling-safe-use)
- [08 · Generalization, bias–variance and model complexity](03-Machine-Learning/Machine-Learning.md#ml-generalization)
    - [8.1 · Underfitting and overfitting](03-Machine-Learning/Machine-Learning.md#ml-generalization-fit)
    - [8.2 · Bias and variance](03-Machine-Learning/Machine-Learning.md#ml-generalization-bias-variance)
    - [8.3 · How the bias–variance trade-off affects error](03-Machine-Learning/Machine-Learning.md#ml-generalization-noise)
    - [8.4 · Learning curves: would more data help?](03-Machine-Learning/Machine-Learning.md#ml-generalization-learning-curves)
    - [8.5 · Validation curves: how much complexity?](03-Machine-Learning/Machine-Learning.md#ml-generalization-validation-curves)
    - [8.6 · Control model complexity](03-Machine-Learning/Machine-Learning.md#ml-generalization-controls)
    - [8.7 · Early stopping](03-Machine-Learning/Machine-Learning.md#ml-generalization-early-stopping)
    - [8.8 · Decide what to change next](03-Machine-Learning/Machine-Learning.md#ml-generalization-diagnosis)
- [09 · Model training and optimization](03-Machine-Learning/Machine-Learning.md#ml-training)
    - [9.1 · Parameters, hyperparameters, loss and cost](03-Machine-Learning/Machine-Learning.md#ml-training-terms)
    - [9.2 · Choose a loss for the target](03-Machine-Learning/Machine-Learning.md#ml-training-losses)
    - [9.3 · Gradient descent: change parameters in a useful direction](03-Machine-Learning/Machine-Learning.md#ml-training-gradient)
    - [9.4 · OLS, solvers and gradient descent](03-Machine-Learning/Machine-Learning.md#ml-training-solvers)
    - [9.5 · Batches, epochs, convergence and debugging](03-Machine-Learning/Machine-Learning.md#ml-training-checks)
- [10 · Data splitting and cross-validation](03-Machine-Learning/Machine-Learning.md#ml-validation)
    - [10.1 · Choose the right split](03-Machine-Learning/Machine-Learning.md#ml-validation-choose)
    - [10.2 · K-fold cross-validation](03-Machine-Learning/Machine-Learning.md#ml-validation-kfold)
    - [10.3 · Other cross-validation methods](03-Machine-Learning/Machine-Learning.md#ml-validation-variants)
    - [10.4 · Time-based validation](03-Machine-Learning/Machine-Learning.md#ml-validation-time)
    - [10.5 · Nested cross-validation and final fitting](03-Machine-Learning/Machine-Learning.md#ml-validation-nested)
- [11 · Data leakage and safe pipelines](03-Machine-Learning/Machine-Learning.md#ml-leakage-pipelines)
    - [11.1 · Common leakage paths](03-Machine-Learning/Machine-Learning.md#ml-leakage-types)
    - [11.2 · Fit and transform are different](03-Machine-Learning/Machine-Learning.md#ml-pipeline-process)
    - [11.3 · Label quality and selection bias](03-Machine-Learning/Machine-Learning.md#ml-leakage-labels)
    - [11.4 · Check the whole pipeline](03-Machine-Learning/Machine-Learning.md#ml-pipeline-checks)
- [12 · Model selection and hyperparameter tuning](03-Machine-Learning/Machine-Learning.md#ml-tuning)
    - [12.1 · Start with a fair comparison](03-Machine-Learning/Machine-Learning.md#ml-tuning-start)
    - [12.2 · Search methods](03-Machine-Learning/Machine-Learning.md#ml-tuning-methods)
    - [12.3 · Read a tuning result](03-Machine-Learning/Machine-Learning.md#ml-tuning-worked)
    - [12.4 · Avoid tuning to noise](03-Machine-Learning/Machine-Learning.md#ml-tuning-limits)
- [13 · Imbalanced data and decision costs](03-Machine-Learning/Machine-Learning.md#ml-imbalance)
    - [13.1 · Accuracy can hide complete failure](03-Machine-Learning/Machine-Learning.md#ml-imbalance-problem)
    - [13.2 · Methods and their limits](03-Machine-Learning/Machine-Learning.md#ml-imbalance-methods)
    - [13.3 · Choose a threshold using the cost of mistakes](03-Machine-Learning/Machine-Learning.md#ml-imbalance-threshold)
    - [13.4 · Review capacity, ranking and probability shifts](03-Machine-Learning/Machine-Learning.md#ml-imbalance-capacity)
- [14 · Model evaluation: metrics and diagnostics](03-Machine-Learning/Machine-Learning.md#ml-evaluation)
    - [14.1 · Match the measure to the decision](03-Machine-Learning/Machine-Learning.md#ml-evaluation-choose)
    - [14.2 · Regression: use one worked table](03-Machine-Learning/Machine-Learning.md#ml-evaluation-regression)
    - [14.3 · R², adjusted R² and explained variance](03-Machine-Learning/Machine-Learning.md#ml-evaluation-r2)
    - [14.4 · Residual and Q–Q plots](03-Machine-Learning/Machine-Learning.md#ml-evaluation-residuals)
    - [14.5 · Classification: one dataset, several questions](03-Machine-Learning/Machine-Learning.md#ml-evaluation-classification)
    - [14.6 · ROC-AUC, PR curves and review budgets](03-Machine-Learning/Machine-Learning.md#ml-evaluation-ranking)
    - [14.7 · Log loss, Brier score and calibration](03-Machine-Learning/Machine-Learning.md#ml-evaluation-probabilities)
    - [14.8 · Kappa, MCC, multiclass and multilabel evaluation](03-Machine-Learning/Machine-Learning.md#ml-evaluation-class-variants)
    - [14.9 · Clustering, anomaly and association evaluation](03-Machine-Learning/Machine-Learning.md#ml-evaluation-unsupervised)
    - [14.10 · Forecasting, ranking and several outputs](03-Machine-Learning/Machine-Learning.md#ml-evaluation-forecast-ranking)
- [15 · Uncertainty and fair model comparisons](03-Machine-Learning/Machine-Learning.md#ml-uncertainty)
    - [15.1 · Different kinds of uncertainty](03-Machine-Learning/Machine-Learning.md#ml-uncertainty-kinds)
    - [15.2 · Compare models on the same cases](03-Machine-Learning/Machine-Learning.md#ml-uncertainty-compare)
    - [15.3 · Bootstrap and paired testing](03-Machine-Learning/Machine-Learning.md#ml-uncertainty-bootstrap)
    - [15.4 · Split conformal prediction](03-Machine-Learning/Machine-Learning.md#ml-uncertainty-conformal)
    - [15.5 · Report coverage and useful precision together](03-Machine-Learning/Machine-Learning.md#ml-uncertainty-report)
- [16 · Model interpretation and explanations](03-Machine-Learning/Machine-Learning.md#ml-interpretability)
    - [16.1 · Global and local explanations](03-Machine-Learning/Machine-Learning.md#ml-interpretability-levels)
    - [16.2 · Coefficients and built-in feature importance](03-Machine-Learning/Machine-Learning.md#ml-interpretability-simple)
    - [16.3 · Permutation importance](03-Machine-Learning/Machine-Learning.md#ml-interpretability-permutation)
    - [16.4 · PDP, ICE and ALE](03-Machine-Learning/Machine-Learning.md#ml-interpretability-curves)
    - [16.5 · SHAP, LIME and counterfactual explanations](03-Machine-Learning/Machine-Learning.md#ml-interpretability-local)
- [17 · Real-world reliability and monitoring](03-Machine-Learning/Machine-Learning.md#ml-reliability)
    - [17.1 · Error slices and subgroup checks](03-Machine-Learning/Machine-Learning.md#ml-reliability-slices)
    - [17.2 · Data drift, concept drift and out-of-distribution inputs](03-Machine-Learning/Machine-Learning.md#ml-reliability-shift)
    - [17.3 · Monitoring, abstention and feedback](03-Machine-Learning/Machine-Learning.md#ml-reliability-actions)
    - [17.4 · Fairness, privacy and robustness](03-Machine-Learning/Machine-Learning.md#ml-reliability-fairness)
    - [17.5 · Offline-to-online evaluation](03-Machine-Learning/Machine-Learning.md#ml-reliability-online)
- [18 · Related learning settings, forecasting and advanced topics](03-Machine-Learning/Machine-Learning.md#ml-related-advanced)
    - [18.1 · Batch, online and active learning](03-Machine-Learning/Machine-Learning.md#ml-related-settings)
    - [18.2 · Transfer, multi-task, few-shot and meta-learning](03-Machine-Learning/Machine-Learning.md#ml-related-transfer)
    - [18.3 · Continual and federated learning](03-Machine-Learning/Machine-Learning.md#ml-related-continual-federated)
    - [18.4 · Forecasting and temporal ML](03-Machine-Learning/Machine-Learning.md#ml-forecast-workflow)
    - [18.5 · Multi-step, grouped and irregular forecasts](03-Machine-Learning/Machine-Learning.md#ml-forecast-strategies)
    - [18.6 · Graph learning and structured data](03-Machine-Learning/Machine-Learning.md#ml-advanced-graph)
    - [18.7 · Prediction, causal inference and decision-making](03-Machine-Learning/Machine-Learning.md#ml-advanced-causal)
    - [18.8 · Other important model settings and mathematical ideas](03-Machine-Learning/Machine-Learning.md#ml-advanced-other-models)
    - [18.9 · AutoML, quantum ML and research replication](03-Machine-Learning/Machine-Learning.md#ml-advanced-automl-quantum)
    - [18.10 · Use this chapter for learning and revision](03-Machine-Learning/Machine-Learning.md#ml-chapter-reading-map)

### Granular curriculum checklist

The existing topic checklist is retained below. Its links now open sections of the single Machine Learning note.

### [01 Linear Models](03-Machine-Learning/Machine-Learning.md#ml-05-2)

- Linear Models
  - Shared mechanics and worked comparison
  - Simple-Linear-Regression
  - Multiple-Linear-Regression
  - Polynomial-Regression
  - Ridge-Regression
  - Lasso-Regression
  - Elastic-Net
  - Bayesian-Linear-Regression
  - Quantile-Regression
- Linear Models Fundamentals
  - Linear-Models-and-Regularization
    - Objectives-Closed-Form-Fits-and-Gradient-Methods
    - Loss-Choice-Scaling-Collinearity-and-Coefficient-Diagnostics
  - Worked comparison and failure modes

### [02 Tree Based Models](03-Machine-Learning/Machine-Learning.md#ml-tree-models)

- Tree Based Models
  - Shared mechanics and worked comparison
  - Decision-Tree-Regressor
    - Classification variant
  - Random-Forest-Regressor
  - Extra-Trees-Regressor
  - Gradient-Boosting-Regressor
  - XGBoost-Regressor
  - LightGBM-Regressor
  - CatBoost-Regressor
  - HistGradient-Boosting
- Tree Based Models Fundamentals
  - Tree-Based-Models
    - Decision-Tree-Splits-Pruning-and-Missing-Values
    - Random-Forests-and-Extra-Trees
    - Gradient-Boosting-and-Boosted-Tree-Libraries
    - Shared-Tree-Mechanics-Regression-vs-Classification
    - Compare regression and classification objectives at each step
    - Decision-Tree variants
      - Decision-Tree-Classifier
    - Random-Forest variants
      - Random-Forest-Classifier
    - Extra-Trees variants
      - Extra-Trees-Classifier
    - Gradient-Boosting variants
      - Gradient-Boosting-Classifier
    - XGBoost variants
      - XGBoost-Classifier
    - LightGBM variants
      - LightGBM-Classifier
    - CatBoost variants
      - CatBoost-Classifier
    - HistGradient-Boosting variants
  - Worked comparison and failure modes

### [03 Support Vector Machines](03-Machine-Learning/Machine-Learning.md#ml-svr)

- Support Vector Machines
  - Shared mechanics and worked comparison
  - Linear-SVR
  - Polynomial-SVR
  - RBF-SVR
  - Nu-SVR
- Support Vector Machines Fundamentals
  - Support-Vector-Machines
    - Margins-Kernels-and-Scaling
    - Classification-Margins-vs-Regression-Epsilon-Tubes
  - Worked comparison and failure modes

### [04 Nearest Neighbor Models](03-Machine-Learning/Machine-Learning.md#ml-neighbors)

- Nearest Neighbor Methods
  - Shared mechanics and worked comparison
  - K-Nearest-Neighbors-Regressor
  - Locally-Weighted-Regression
- Nearest Neighbor Methods Fundamentals
  - Nearest-Neighbor-Methods
    - Distance-Metrics-Feature-Scaling-and-High-Dimensions
  - Worked comparison and failure modes

### [05 Ensemble Methods](03-Machine-Learning/Machine-Learning.md#ml-ensembles)

      - Ensemble Methods
        - Shared mechanics and worked comparison
        - Voting-Regressor
        - Bagging-Regressor
        - Stacking-Regressor
        - Blending
      - Ensemble Methods Fundamentals
        - Ensemble-Methods
          - Bagging-Boosting-Voting-and-Stacking
          - Out-of-Fold-Predictions-for-Stacking
        - Worked comparison and failure modes
    - Types of Supervised Learning
    - Shared algorithm explanations and comparisons
- Unsupervised-Learning

### [06 Specialized Models](03-Machine-Learning/Machine-Learning.md#ml-specialized)

- Specialized Methods
  - Gaussian-Process-Regression
  - Isotonic-Regression
  - Poisson-Regression
  - Huber-Regression

### [07 Neural Networks for Regression](03-Machine-Learning/Machine-Learning.md#ml-neural-regression)

- Neural Networks
  - Task-specific output heads
  - Worked recurrent model example

### [01 Linear Models](03-Machine-Learning/Machine-Learning.md#ml-class-linear)

- Linear Models
  - Shared mechanics and worked comparison
  - Logistic-Regression
    - Binary-Classification
    - Multiclass-Classification
    - Multinomial-Logistic
  - Linear-Discriminant-Analysis
  - Quadratic-Discriminant-Analysis
  - Perceptron
- Linear Models Fundamentals
  - Linear-Models-and-Regularization
    - Objectives-Closed-Form-Fits-and-Gradient-Methods
    - Loss-Choice-Scaling-Collinearity-and-Coefficient-Diagnostics
  - Worked comparison and failure modes

### [02 Tree Based Models](03-Machine-Learning/Machine-Learning.md#ml-class-trees)

- Tree Based Models
  - Shared mechanics and worked comparison
  - Decision-Tree-Classifier
    - Regression variant
  - Random-Forest-Classifier
  - Extra-Trees-Classifier
  - Gradient-Boosting-Classifier
  - XGBoost-Classifier
  - LightGBM-Classifier
  - CatBoost-Classifier
- Tree Based Models Fundamentals
  - Tree-Based-Models
    - Decision-Tree-Splits-Pruning-and-Missing-Values
    - Random-Forests-and-Extra-Trees
    - Gradient-Boosting-and-Boosted-Tree-Libraries
    - Shared-Tree-Mechanics-Regression-vs-Classification
    - Compare regression and classification objectives at each step
    - Decision-Tree variants
      - Decision-Tree-Regressor
    - Random-Forest variants
      - Random-Forest-Regressor
    - Extra-Trees variants
      - Extra-Trees-Regressor
    - Gradient-Boosting variants
      - Gradient-Boosting-Regressor
    - XGBoost variants
      - XGBoost-Regressor
    - LightGBM variants
      - LightGBM-Regressor
    - CatBoost variants
      - CatBoost-Regressor
    - HistGradient-Boosting variants
      - HistGradient-Boosting
  - Worked comparison and failure modes

### [03 Support Vector Machines](03-Machine-Learning/Machine-Learning.md#ml-class-svm)

- Support Vector Machines
  - Shared mechanics and worked comparison
  - Linear-SVC
  - Polynomial-SVC
  - RBF-SVC
  - One-vs-Rest-One-vs-One
- Support Vector Machines Fundamentals
  - Support-Vector-Machines
    - Margins-Kernels-and-Scaling
    - Classification-Margins-vs-Regression-Epsilon-Tubes
  - Worked comparison and failure modes

### [04 Nearest Neighbor Models](03-Machine-Learning/Machine-Learning.md#ml-class-neighbors)

- Nearest Neighbor Methods
  - Shared mechanics and worked comparison
  - K-Nearest-Neighbors-Classifier
- Nearest Neighbor Methods Fundamentals
  - Nearest-Neighbor-Methods
    - Distance-Metrics-Feature-Scaling-and-High-Dimensions
  - Worked comparison and failure modes

### [05 Ensemble Methods](03-Machine-Learning/Machine-Learning.md#ml-class-ensembles)

      - Ensemble Methods
        - Shared mechanics and worked comparison
        - Voting-Classifier
        - Bagging-Classifier
        - Boosting
          - AdaBoost
          - Gradient-Boosting
        - Stacking-Classifier
        - Blending
      - Ensemble Methods Fundamentals
        - Ensemble-Methods
          - Bagging-Boosting-Voting-and-Stacking
          - Out-of-Fold-Predictions-for-Stacking
        - Worked comparison and failure modes
    - Types of Supervised Learning
    - Shared algorithm explanations and comparisons
- Unsupervised-Learning

### [06 Probabilistic Models](03-Machine-Learning/Machine-Learning.md#ml-class-probabilistic)

- Probabilistic Models
  - Naive-Bayes
    - Gaussian-Naive-Bayes
    - Multinomial-Naive-Bayes
    - Bernoulli-Naive-Bayes
  - Bayesian-Networks

### [07 Specialized Classification](03-Machine-Learning/Machine-Learning.md#ml-class-specialized)

- Specialized Classification
  - Multi-Label-Classification
  - Multi-Output-Classification
  - Ordinal-Classification
  - One-Class-Classification

### [08 Neural Networks for Classification](03-Machine-Learning/Machine-Learning.md#ml-class-neural)

- Neural Networks
  - Task-specific output heads
  - Worked recurrent model example

### [01 Unsupervised Methods](03-Machine-Learning/Machine-Learning.md#ml-unsupervised)

    - Clustering
      - Overview-and-Comparison
      - Partitioning-Methods
        - K-Means
        - K-Medoids
        - K-Modes
      - Hierarchical-Clustering
        - Agglomerative
        - Divisive
        - Dendrograms
      - Density-Based-Clustering
        - DBSCAN
        - OPTICS
        - HDBSCAN
      - Distribution-Based
        - Gaussian-Mixture-Models
        - Expectation-Maximization
      - Spectral-Clustering
      - Mean-Shift
      - Clustering-Evaluation
        - Silhouette-Score
        - Davies-Bouldin-Index
        - Calinski-Harabasz-Index
    - Anomaly Detection
      - Statistical-Methods
      - Distance-Based-Methods
      - Density-Based-Methods
        - Local-Outlier-Factor
      - Isolation-Forest
      - One-Class-SVM
      - Autoencoders — → Generative Models (Deep Learning), with task-specific guidance here
    - Association Rules
      - Market-Basket-Analysis
      - Apriori-Algorithm
      - FP-Growth
      - Metrics
    - Dimensionality Reduction
      - PCA-Principal-Component-Analysis
      - LDA-Linear-Discriminant-Analysis
      - t-SNE
      - UMAP
- Semi-Supervised-Learning

### [01 Self Supervised Methods](03-Machine-Learning/Machine-Learning.md#ml-self-supervised)

    - Self-Supervised-Objectives
    - Contrastive-Learning-and-Negative-Sampling
    - Masked-Prediction
    - Next-token prediction
    - Language model training
- Reinforcement-Learning

### [01 Semi Supervised Methods](03-Machine-Learning/Machine-Learning.md#ml-semi-supervised)

    - Label-Propagation
    - Pseudo-Labeling-and-Self-Training
    - Consistency-Regularization
    - Weak-Supervision-and-Labeling-Functions
    - Limited-Labels-Lab
- Self-Supervised Learning

### [01 Reinforcement Learning Methods](03-Machine-Learning/Machine-Learning.md#ml-reinforcement)

    - RL-Fundamentals
      - Markov-Decision-Processes
      - Rewards-and-Returns
      - Policies
      - Value-Functions
    - Model-Free-RL
      - Q-Learning
      - SARSA
      - DQN
      - Policy-Gradient-Methods
      - Actor-Critic
      - PPO
    - Model-Based-RL
    - Multi-Agent-RL
    - RLHF-for-LLMs
  - Bandits and off-policy evaluation
- Related Learning Settings

### [01 Machine Learning](03-Machine-Learning/Machine-Learning.md)

- Supervised Learning
- Choose a family from the prediction problem
- Select a family with the same split, objective, and budget
- 🎯 SUPERVISED LEARNING
- 🗺️ SUPERVISED LEARNING ROADMAP
- 🎓 WHAT IS SUPERVISED LEARNING?
- 🔵 REGRESSION vs 🔴 CLASSIFICATION
  - 🔵 REGRESSION - Predicting Continuous Values
  - 🔴 CLASSIFICATION - Predicting Categories
  - 🔵🔴 KEY DIFFERENCES: Regression vs Classification
  - 🎯 WHEN TO USE EACH?
  - 🔄 SOME ALGORITHMS DO BOTH!
- 📚 TABLE OF CONTENTS
- 🎯 SUPERVISED LEARNING - Complete Guide
- 🌟 What is Supervised Learning?
  - 🎓 The "Supervised" Part
- 🔑 Key Components
  - 1️⃣ Training Data (X, y)
  - 2️⃣ Learning Algorithm
  - 3️⃣ Model (Hypothesis)
  - 4️⃣ Predictions
- 🎯 Two Main Types of Supervised Learning
  - 🔵 REGRESSION - Predicting Numbers
- 🎨 Complete Taxonomy of Supervised Learning
- 🔄 The Supervised Learning Workflow
  - Step 1: Problem Definition
  - Step 2: Data Collection
  - Step 3: Data Exploration (EDA)
  - Step 4: Data Preprocessing
  - Step 5: Train-Test Split
  - Step 6: Model Training
  - Step 7: Model Evaluation
  - Step 8: Hyperparameter Tuning & Deployment
- 📊 Key Differences: Regression vs Classification
- 🎯 When to Use Supervised Learning?
  - 🏢 Business
  - 🏥 Healthcare
  - 💰 Finance
  - 🚗 Technology
  - 🏭 Manufacturing
- ⚠️ Challenges in Supervised Learning
  - 1️⃣ Overfitting
  - 2️⃣ Underfitting
  - 3️⃣ Imbalanced Data
  - 4️⃣ Missing Data
  - 5️⃣ Feature Engineering
- 🎓 Interview Preparation
  - Conceptual Questions:
  - Practical Questions:
- 📚 Learning Path
  - Level 1: Beginner (Weeks 1-2)
  - Level 2: Intermediate (Weeks 3-4)
  - Level 3: Advanced (Weeks 5-8)
  - Level 4: Expert (Ongoing)
- 🔗 Navigation
  - 📁 Detailed Topics:
- 🎯 Quick Reference
  - Choosing an Algorithm
  - Performance Checklist
- 💡 Pro Tips
- 🎓 Supervised Learning — An In-Depth Guide
- 🗺️ The big picture
  - Words you will see often
- 🎯 Two main kinds of problems
  - 1. Regression — “How much?”
  - 2. Classification — “Which category?”
- 🧭 How training works
- ⚙️ How does a model learn?
- 🧰 Which algorithm solves which problem?
- 📚 Main algorithms, assumptions, advantages, and disadvantages
  - 1. Linear regression
  - 📖 Linear regression in depth
    - 1. What are we trying to learn?
    - 2. Let's fit a line by hand
    - 3. What exactly is being minimized?
    - 4. More than one input
    - 5. What does “linear” mean?
    - 6. When should I use linear regression?
    - 7. Assumptions — what do they mean and why do they matter?
    - 8. Variants of linear regression
    - 9. A practical linear-regression checklist
  - 2. Logistic regression
  - 3. Decision tree
  - 4. Random forest
  - 5. Gradient-boosted trees
  - 6. k-nearest neighbors (k-NN)
  - 7. Support vector machines (SVM / SVR)
  - 8. Naive Bayes
  - 9. Neural networks
- 🗂️ Supervised learning model families
  - A. Linear models
  - B. Decision-tree-based models
  - C. Support vector machines
  - D. Nearest-neighbor methods
  - E. Ensemble methods
  - F. Neural networks
  - G. Probabilistic models
  - H. Specialized regression
  - I. Specialized classification settings
- ⚖️ Advantages and disadvantages of supervised learning
- ⚠️ Common problems and how to handle them
  - Underfitting vs. overfitting
- 💡 Best practices
- 🔮 Going deeper
- 📝 Quick revision
- 🔗 Related topics
- 📚 Resources

- Regression — One document for all regression topics below, from fundamentals through every model family. Expand the headings to review its contents.
  - Linear-Models
  - Tree-Based-Models
  - Support-Vector-Machines
  - Nearest-Neighbor-Methods
  - Ensemble-Methods
  - Neural networks for regression
  - Recurrent models for regression
  - Evaluation metrics and diagnostics

- Classification — One document for all classification topics below, from fundamentals through every model family. Expand the headings to review its contents.
  - Linear-Models
  - Tree-Based-Models
  - Support-Vector-Machines
  - Nearest-Neighbor-Methods
  - Ensemble-Methods
  - Neural networks for classification
  - Recurrent models for classification
  - Evaluation metrics and diagnostics

  - ML Fundamentals
    - What-is-Machine-Learning
    - AI-vs-ML-vs-DL-vs-DS
      - (Clear hierarchy: AI ⊃ ML ⊃ DL)
    - ML-Workflow
      - Problem-Definition
      - Data-Collection
      - EDA-Exploration
      - Preprocessing
      - Model-Selection
      - Training
      - Evaluation
      - Deployment
    - Train-Validation-Test-Split
    - Overfitting-and-Underfitting
      - What-is-Overfitting
      - What-is-Underfitting
      - Detecting-Overfitting
      - Learning-Curves
      - Prevention-Strategies
    - Bias-Variance-Tradeoff
      - Bias-Concept
      - Variance-Concept
      - Tradeoff-Visualization
      - Finding-Sweet-Spot
    - Cross-Validation
      - K-Fold-CV
      - Stratified-K-Fold
      - Leave-One-Out
      - Group-K-Fold
      - Nested-Cross-Validation
    - Regularization
      - L1-Regularization-Lasso
      - L2-Regularization-Ridge
      - Elastic-Net
      - Ridge-L2 — # Coefficient shrinkage
    - Model-Selection-Strategies
    - What machine learning is and when to use it
    - Types of learning and the problems they solve
    - How workflow, task pages, and shared model families fit together
    - Chapter map and suggested reading order
  - Types of Machine Learning — Overview of the learning types below and how to choose among them.
    - Supervised Learning — Models learn from labeled examples. Regression predicts numeric outcomes and classification predicts classes or class probabilities.
      - Labeled examples — → regression and classification
    - Unsupervised Learning — Models look for structure in unlabeled data. The main topics here are clustering, anomaly detection, association rules, and dimensionality reduction.
    - Semi Supervised Learning
    - Self Supervised Learning
    - Reinforcement Learning
    - Related Learning Settings
  - Model Building — One workflow from problem framing and validation through hyperparameter tuning.
    - Applied ML Workflow
      - Problem-Framing-and-Decision-Cost
      - Dummy-and-Rule-Based-Baselines
      - Data-Leakage-Checks
        - Target-Proxy-and-Post-Outcome-Features
        - Group-and-Temporal-Split-Leakage
        - Fit-Preprocessing-and-Resampling-Inside-Folds
      - Reproducible-Pipelines-and-Column-Transformers
      - Label-Quality-and-Selection-Bias
      - Offline-to-Online-Evaluation
      - Tabular-ML-Lab-From-Baseline-to-Error-Analysis
    - Hyperparameter Tuning
      - Grid-Search
      - Random-Search
      - Bayesian-Optimization
      - Optuna
      - Hyperopt
      - Genetic-Algorithms
  - Model Evaluation — One reference for evaluating different problem types. Model chapters link to the relevant measures.
    - Regression-Metrics
      - Mean-Absolute-Error
      - Mean-Squared-Error
      - Root-Mean-Squared-Error
      - R-Squared
      - Adjusted-R-Squared
      - Mean-Absolute-Percentage-Error
      - Explained-Variance-Score
    - Classification-Metrics
      - Confusion-Matrix
      - Accuracy
      - Precision-Recall-F1
      - ROC-AUC
        - ROC-Curve
        - AUC-Score
        - Multiclass-ROC-AUC
      - Precision-Recall-Curve
      - Log-Loss
      - Cohen-Kappa
      - Matthews-Correlation-Coefficient
    - Clustering-Metrics
      - Silhouette-Score
      - Davies-Bouldin-Index
      - Calinski-Harabasz-Index
      - Adjusted-Rand-Index
    - Model-Diagnostics
      - Validation-Curves
      - Residual-Plots
      - QQ-Plots
      - Calibration-Plots
    - Model-Interpretability
      - Feature-Importance
      - Permutation-Importance
      - Partial-Dependence-Plots
      - SHAP-Values
      - LIME
      - Counterfactual-Explanations
    - Evaluation-Protocols
      - Metric-Choice-by-Decision-and-Cost
      - Thresholds-Precision-at-K-and-Review-Capacity
      - Reliability-Diagrams-Brier-Score-and-Calibration-Error
      - Platt-Scaling-and-Isotonic-Calibration
      - Confidence-Intervals-and-Paired-Model-Comparisons
      - Error-Slices-and-Subgroup-Performance
      - Prediction-Intervals-and-Conformal-Prediction
      - Out-of-Distribution-Evaluation-and-Abstention
- 01 Learning Types
  - Supervised-Learning

### [01 Model Building and Validation](03-Machine-Learning/Machine-Learning.md#ml-workflow)

- Applied ML workflow
- Problem framing and decision cost
- Dummy and rule-based baselines
- Data leakage checks
- Target proxies and post-outcome features
- Group and temporal split leakage
- Preprocessing and resampling inside folds
- Reproducible pipelines and column transformers
- Label quality and selection bias
- Offline-to-online evaluation
- Hyperparameter tuning: grid, random, Bayesian, Optuna, Hyperopt, genetic algorithms

### [01 Model Evaluation](03-Machine-Learning/Machine-Learning.md#ml-evaluation)

- Model Evaluation
  - Regression Metrics
    - Mean Absolute Error
    - Mean Squared Error
    - Root Mean Squared Error
    - R Squared
    - Adjusted R Squared
    - Mean Absolute Percentage Error
    - Explained Variance Score
  - Classification Metrics
    - Confusion Matrix
    - Accuracy
    - Precision Recall F1
    - ROC AUC
    - Precision Recall Curve
    - Log Loss
    - Cohen Kappa
    - Matthews Correlation Coefficient
  - Clustering Metrics
    - Silhouette Score
    - Davies Bouldin Index
    - Calinski Harabasz Index
    - Adjusted Rand Index
  - Model Diagnostics
    - Learning Curves
    - Validation Curves
    - Residual Plots
    - QQ Plots
    - Calibration Plots
  - Model Interpretability
    - Feature Importance
    - Permutation Importance
    - Partial Dependence Plots
    - SHAP Values
    - LIME
    - Counterfactual Explanations
  - Evaluation Protocols
    - Metric Choice by Decision and Cost
    - Thresholds Precision at K and Review Capacity
    - Reliability Diagrams Brier Score and Calibration Error
    - Platt Scaling and Isotonic Calibration
    - Confidence Intervals and Paired Model Comparisons
    - Error Slices and Subgroup Performance
    - Prediction Intervals and Conformal Prediction
    - Out of Distribution Evaluation and Abstention
- Choose a threshold with a finite manual-review budget
- 📊 MODEL EVALUATION & METRICS
- 🗺️ MODEL EVALUATION ROADMAP
- 📚 TABLE OF CONTENTS
- 1. CLASSIFICATION METRICS
  - Precision vs Recall
  - The Precision-Recall Tradeoff
  - F1-Score
  - Macro vs Micro vs Weighted
- 2. REGRESSION METRICS
  - Mean Squared Error (MSE)
  - Root Mean Squared Error (RMSE)
  - Mean Absolute Error (MAE)
  - Comparing MSE vs MAE
  - R² (R-Squared) Score
- 3. CONFUSION MATRIX
  - Binary Classification
  - Visual Example: Disease Detection
  - Multi-Class Confusion Matrix
- 4. ROC CURVE AND AUC
  - What is ROC?
  - Visual Understanding
  - Interpreting AUC
  - Precision-Recall Curve
- 5. CROSS-VALIDATION
  - Why Cross-Validation?
  - K-Fold Cross-Validation
  - Visual Representation
  - Types of Cross-Validation
  - Stratified K-Fold
  - Time Series Cross-Validation
- 6. BIAS-VARIANCE TRADEOFF
  - The Core Concept
  - The Learning Curve
- 📊 How do we measure performance?
  - Regression metrics
  - Classification: the confusion matrix

### [01 Related Learning Methods](03-Machine-Learning/Machine-Learning.md#ml-related-settings)

      - Online-Learning
      - Active-Learning
      - Transfer-Learning
      - Multi-Task-Learning
      - Meta-Learning
      - Few-Shot-Learning
      - Continual-Learning
- 02 Neural Networks

### [01 Forecasting and Temporal ML](03-Machine-Learning/Machine-Learning.md#ml-forecast-workflow)

- What forecasting and temporal ML predict
- Forecast targets, horizons, and time-aware validation
- Chapter map and suggested reading order
- Forecasting Workflow
  - Decision-Target-Horizon-Granularity-and-Lead-Time
  - Naive-Seasonal-Naive-and-Drift-Baselines
  - As-Of-Features-and-Exogenous-Knowability
  - Backtesting-Window-Gaps-and-Horizon-Specific-Metrics
  - Direct-Recursive-and-Multi-Output-Strategies
  - Tree-Based-Lag-Feature-Baseline
  - Prediction-Intervals-Coverage-and-Sharpness
  - Hierarchical-Reconciliation

### [01 Advanced Topics](03-Machine-Learning/Machine-Learning.md#ml-related-advanced)

- How to choose a specialization
- Prerequisites and entry points for the research tracks
- Chapter map and suggested reading order
- Graph Learning — GNNs and applied graph learning in one document.
  - Graph-Fundamentals
  - Graph-Convolutional-Networks
  - Graph-Attention-Networks
  - GraphSAGE
  - Applications
  - Graph ML and Structured Data
    - Link-Prediction-and-Graph-Splits
    - Graph-Sampling-and-Temporal-Leakage
    - Graph-Embeddings-and-Knowledge-Graphs
- Meta Learning
  - Learning-to-Learn
  - MAML
  - Few-Shot-Learning
  - Zero-Shot-Learning
- AutoML
  - Neural-Architecture-Search
  - Hyperparameter-Optimization
  - AutoML-Frameworks
    - Auto-sklearn
    - TPOT
    - H2O-AutoML
- Federated Learning
  - Federated-Averaging
  - Privacy-Preserving-ML
  - Differential-Privacy
- Continual Learning
  - Catastrophic-Forgetting
  - Elastic-Weight-Consolidation
  - Memory-Replay
- Quantum Machine Learning
  - Quantum-Computing-Basics
  - Quantum-Neural-Networks
- Decision Making and Optimization
  - Contextual-Bandits-and-Exploration
  - Off-Policy-Evaluation
  - Constraint-Programming-and-Operations-Research
  - Simulation-and-Decision-Cost
- Research and Replication
  - Paper-Reading-Ablations-and-Replication
  - Benchmark-Comparability-and-Reproducibility

### Saved ML folder and file outline — reference only

These former folders and separate notes have been removed from `03-Machine-Learning/`. Their names remain here to preserve the earlier hierarchy.

```text
03-Machine-Learning/
    01-Learning-Types/
        01-Supervised-Learning/
            01-Regression/
                01-Linear-Models.md
                02-Tree-Based-Models.md
                03-Support-Vector-Machines.md
                04-Nearest-Neighbor-Models.md
                05-Ensemble-Methods.md
                06-Specialized-Models.md
                07-Neural-Networks-for-Regression.md
            02-Classification/
                01-Linear-Models.md
                02-Tree-Based-Models.md
                03-Support-Vector-Machines.md
                04-Nearest-Neighbor-Models.md
                05-Ensemble-Methods.md
                06-Probabilistic-Models.md
                07-Specialized-Classification.md
                08-Neural-Networks-for-Classification.md
        02-Unsupervised-Learning/
            01-Unsupervised-Methods.md
        03-Self-Supervised-Learning/
            01-Self-Supervised-Methods.md
        04-Semi-Supervised-Learning/
            01-Semi-Supervised-Methods.md
        05-Reinforcement-Learning/
            01-Reinforcement-Learning-Methods.md
    01-Machine-Learning.md
    02-ML-Concepts-and-Workflow/
        01-Model-Building-and-Validation/
            01-Model-Building-and-Validation.md
        02-Model-Evaluation/
            01-Model-Evaluation.md
        03-Related-Learning-Settings/
            01-Related-Learning-Methods.md
        04-Forecasting-and-Temporal-ML/
            01-Forecasting-and-Temporal-ML.md
        05-Advanced-ML/
            01-Advanced-Topics.md
```

## 04-Deep-Learning

Complete study notes: [Deep-Learning.md](04-Deep-Learning/Deep-Learning.md). Read the numbered sections in this single note for foundations, architecture mechanisms, training, workflow and applications. The detailed topics below are sections of this one note; the previous folder layout is saved at the end of this curriculum section.

### Main note reading order

- [01 · Deep learning and its types](04-Deep-Learning/Deep-Learning.md#dl-start)
    - [1.1 · Learning type and architecture are different choices](04-Deep-Learning/Deep-Learning.md#dl-types)
    - [1.2 · When deep learning helps](04-Deep-Learning/Deep-Learning.md#dl-when)
    - [1.3 · The words used throughout this note](04-Deep-Learning/Deep-Learning.md#dl-prerequisites)
- [02 · ANN, neurons and forward propagation](04-Deep-Learning/Deep-Learning.md#dl-ann)
    - [2.1 · Tensors and shapes](04-Deep-Learning/Deep-Learning.md#dl-tensors)
    - [2.2 · One neuron and a dense layer](04-Deep-Learning/Deep-Learning.md#dl-neuron)
    - [2.3 · Perceptron, shallow network and deep MLP](04-Deep-Learning/Deep-Learning.md#dl-mlp)
    - [2.4 · Activation functions](04-Deep-Learning/Deep-Learning.md#dl-activations)
    - [2.5 · Match the output head to the task](04-Deep-Learning/Deep-Learning.md#dl-heads)
    - [2.6 · One forward pass, using delivery data](04-Deep-Learning/Deep-Learning.md#dl-forward-worked)
- [03 · Loss, backpropagation and the weight update](04-Deep-Learning/Deep-Learning.md#dl-backprop)
    - [3.1 · Loss for one example; cost for a batch](04-Deep-Learning/Deep-Learning.md#dl-loss)
    - [3.2 · The chain rule and computational graph](04-Deep-Learning/Deep-Learning.md#dl-chain-rule)
    - [3.3 · Backward pass through the same delivery example](04-Deep-Learning/Deep-Learning.md#dl-gradient-worked)
    - [3.4 · Update, predict again, repeat](04-Deep-Learning/Deep-Learning.md#dl-update-worked)
    - [3.5 · Autograd, gradient checks and inference](04-Deep-Learning/Deep-Learning.md#dl-autograd)
- [04 · Stable training: optimization, initialization and common problems](04-Deep-Learning/Deep-Learning.md#dl-training)
    - [4.1 · Optimizers, batches and learning rates](04-Deep-Learning/Deep-Learning.md#dl-optimizers)
    - [4.2 · Initialize weights without breaking learning](04-Deep-Learning/Deep-Learning.md#dl-initialization)
    - [4.3 · Vanishing and exploding gradients](04-Deep-Learning/Deep-Learning.md#dl-gradient-problems)
    - [4.4 · BatchNorm, LayerNorm and related methods](04-Deep-Learning/Deep-Learning.md#dl-normalization)
    - [4.5 · Regularization and generalization](04-Deep-Learning/Deep-Learning.md#dl-regularization)
- [05 · RNN, LSTM, GRU and sequence models](04-Deep-Learning/Deep-Learning.md#dl-rnn)
    - [5.1 · Read the unrolled RNN](04-Deep-Learning/Deep-Learning.md#dl-rnn-process)
    - [5.2 · Backpropagation Through Time (BPTT)](04-Deep-Learning/Deep-Learning.md#dl-bptt)
    - [5.3 · LSTM: a controlled memory path](04-Deep-Learning/Deep-Learning.md#dl-lstm)
    - [5.4 · GRU: gated state with fewer parts](04-Deep-Learning/Deep-Learning.md#dl-gru)
    - [5.5 · Bidirectional and deep recurrent networks](04-Deep-Learning/Deep-Learning.md#dl-bidirectional)
    - [5.6 · Seq2seq and attention](04-Deep-Learning/Deep-Learning.md#dl-seq2seq)
    - [5.7 · Match the sequence output and evaluation](04-Deep-Learning/Deep-Learning.md#dl-rnn-applications)
- [06 · CNNs: filters, feature maps and image architectures](04-Deep-Learning/Deep-Learning.md#dl-cnn)
    - [6.1 · How one filter creates a feature map](04-Deep-Learning/Deep-Learning.md#dl-convolution)
    - [6.2 · Stride, padding, dilation and receptive field](04-Deep-Learning/Deep-Learning.md#dl-cnn-shapes)
    - [6.3 · Follow a complete CNN prediction](04-Deep-Learning/Deep-Learning.md#dl-cnn-architecture)
    - [6.4 · Pooling and efficient convolutions](04-Deep-Learning/Deep-Learning.md#dl-pooling)
    - [6.5 · CNN architecture families](04-Deep-Learning/Deep-Learning.md#dl-classic-cnns)
    - [6.6 · Residual connections and gradient flow](04-Deep-Learning/Deep-Learning.md#dl-residual)
- [07 · Attention and Transformers](04-Deep-Learning/Deep-Learning.md#dl-transformers)
    - [7.1 · Queries, keys and values](04-Deep-Learning/Deep-Learning.md#dl-attention)
    - [7.2 · Self-attention, cross-attention and masks](04-Deep-Learning/Deep-Learning.md#dl-masks)
    - [7.3 · Inside a Transformer block](04-Deep-Learning/Deep-Learning.md#dl-transformer-block)
    - [7.4 · Encoder, decoder and encoder–decoder](04-Deep-Learning/Deep-Learning.md#dl-transformer-variants)
    - [7.5 · Context length, memory and efficient attention](04-Deep-Learning/Deep-Learning.md#dl-transformer-cost)
- [08 · Generative models](04-Deep-Learning/Deep-Learning.md#dl-generative)
    - [8.1 · Autoencoders: learn a useful code](04-Deep-Learning/Deep-Learning.md#dl-autoencoders)
    - [8.2 · VAE: distribution, sampling and loss](04-Deep-Learning/Deep-Learning.md#dl-vae)
    - [8.3 · GANs: generator and discriminator](04-Deep-Learning/Deep-Learning.md#dl-gans)
    - [8.4 · Diffusion: learn to remove added noise](04-Deep-Learning/Deep-Learning.md#dl-diffusion)
    - [8.5 · Flows, autoregressive models and comparison](04-Deep-Learning/Deep-Learning.md#dl-flows)
- [09 · End-to-end deep learning workflow](04-Deep-Learning/Deep-Learning.md#dl-workflow)
    - [9.1 · Data, labels and split design](04-Deep-Learning/Deep-Learning.md#dl-data)
    - [9.2 · Build an experiment in a useful order](04-Deep-Learning/Deep-Learning.md#dl-experiment)
    - [9.3 · Reproducibility and checkpointing](04-Deep-Learning/Deep-Learning.md#dl-checkpoints)
- [10 · Frameworks, training loops and debugging](04-Deep-Learning/Deep-Learning.md#dl-practical)
    - [10.1 · PyTorch, TensorFlow/Keras and JAX](04-Deep-Learning/Deep-Learning.md#dl-frameworks)
    - [10.2 · The training loop](04-Deep-Learning/Deep-Learning.md#dl-loop)
    - [10.3 · Debug before adding complexity](04-Deep-Learning/Deep-Learning.md#dl-debugging)
    - [10.4 · Profile the real bottleneck](04-Deep-Learning/Deep-Learning.md#dl-profile)
- [11 · Transfer and representation learning](04-Deep-Learning/Deep-Learning.md#dl-transfer)
    - [11.1 · Feature extraction and fine-tuning](04-Deep-Learning/Deep-Learning.md#dl-transfer-process)
    - [11.2 · Self-supervised and contrastive learning](04-Deep-Learning/Deep-Learning.md#dl-representation)
    - [11.3 · Multi-task, few-shot, continual and federated training](04-Deep-Learning/Deep-Learning.md#dl-adaptation)
- [12 · Memory, distributed training and deployment](04-Deep-Learning/Deep-Learning.md#dl-efficiency)
    - [12.1 · Mixed precision and memory](04-Deep-Learning/Deep-Learning.md#dl-precision)
    - [12.2 · Data, tensor and pipeline parallelism](04-Deep-Learning/Deep-Learning.md#dl-distributed)
    - [12.3 · Quantization, pruning and distillation](04-Deep-Learning/Deep-Learning.md#dl-compression)
    - [12.4 · Export, inference and monitoring](04-Deep-Learning/Deep-Learning.md#dl-serving)
- [13 · Language models: data, training and generation](04-Deep-Learning/Deep-Learning.md#dl-language-models)
    - [13.1 · Text data and tokenization](04-Deep-Learning/Deep-Learning.md#dl-lm-data)
    - [13.2 · Causal and masked language modeling](04-Deep-Learning/Deep-Learning.md#dl-lm-objectives)
    - [13.3 · Full fine-tuning and PEFT](04-Deep-Learning/Deep-Learning.md#dl-lm-adaptation)
    - [13.4 · Preference training, RLHF and DPO](04-Deep-Learning/Deep-Learning.md#dl-lm-preferences)
    - [13.5 · Decoding and generation](04-Deep-Learning/Deep-Learning.md#dl-lm-decoding)
    - [13.6 · Scaling and evaluation](04-Deep-Learning/Deep-Learning.md#dl-lm-evaluation)
- [14 · Computer vision: representation, tasks and evaluation](04-Deep-Learning/Deep-Learning.md#dl-vision)
    - [14.1 · Image representation and classical vision](04-Deep-Learning/Deep-Learning.md#dl-vision-foundations)
    - [14.2 · Classification, detection and segmentation](04-Deep-Learning/Deep-Learning.md#dl-vision-tasks)
    - [14.3 · Detection architectures and prediction process](04-Deep-Learning/Deep-Learning.md#dl-detection)
    - [14.4 · Segmentation architectures](04-Deep-Learning/Deep-Learning.md#dl-segmentation)
    - [14.5 · IoU, detection AP and mask metrics](04-Deep-Learning/Deep-Learning.md#dl-vision-metrics)
    - [14.6 · Faces, video, 3D and image generation tasks](04-Deep-Learning/Deep-Learning.md#dl-vision-more)
- [15 · Multimodal learning and document understanding](04-Deep-Learning/Deep-Learning.md#dl-multimodal)
    - [15.1 · CLIP and dual encoders](04-Deep-Learning/Deep-Learning.md#dl-clip)
    - [15.2 · Fusion and vision–language models](04-Deep-Learning/Deep-Learning.md#dl-fusion)
    - [15.3 · OCR, document QA and visual grounding](04-Deep-Learning/Deep-Learning.md#dl-documents)
- [16 · Speech and audio](04-Deep-Learning/Deep-Learning.md#dl-audio)
    - [16.1 · Sampling, waveform, STFT and mel features](04-Deep-Learning/Deep-Learning.md#dl-audio-features)
    - [16.2 · Speech recognition and alignment](04-Deep-Learning/Deep-Learning.md#dl-asr)
    - [16.3 · Speaker tasks and timestamps](04-Deep-Learning/Deep-Learning.md#dl-speakers)
    - [16.4 · Text-to-speech and generated audio](04-Deep-Learning/Deep-Learning.md#dl-tts)
    - [16.5 · Streaming and noisy-input evaluation](04-Deep-Learning/Deep-Learning.md#dl-streaming-audio)
- [17 · Evaluation, explanations and reliability](04-Deep-Learning/Deep-Learning.md#dl-evaluation)
    - [17.1 · Match the metric to the output](04-Deep-Learning/Deep-Learning.md#dl-task-metrics)
    - [17.2 · Saliency, integrated gradients and Grad-CAM](04-Deep-Learning/Deep-Learning.md#dl-explanations)
    - [17.3 · Calibration, uncertainty and unfamiliar inputs](04-Deep-Learning/Deep-Learning.md#dl-confidence)
    - [17.4 · Robustness, fairness and monitoring](04-Deep-Learning/Deep-Learning.md#dl-robustness)
- [18 · Additional architectures, comparisons and revision](04-Deep-Learning/Deep-Learning.md#dl-advanced)
    - [18.1 · Other neural architecture patterns](04-Deep-Learning/Deep-Learning.md#dl-other-architectures)
    - [18.2 · Choose a model from the data structure](04-Deep-Learning/Deep-Learning.md#dl-compare)
    - [18.3 · Capacity, learning behavior and research checks](04-Deep-Learning/Deep-Learning.md#dl-advanced-concepts)
    - [18.4 · Revision map](04-Deep-Learning/Deep-Learning.md#dl-reading-map)

### Detailed topic checklist

### [01 ANN](04-Deep-Learning/Deep-Learning.md#dl-ann)

- [Neural Networks](04-Deep-Learning/Deep-Learning.md#dl-ann)
  - [Neural Network Fundamentals](04-Deep-Learning/Deep-Learning.md#dl-ann)
  - [Neural Networks Fundamentals](04-Deep-Learning/Deep-Learning.md#dl-ann)
  - [Debug the smallest neural fit](04-Deep-Learning/Deep-Learning.md#dl-ann)
  - [Perceptron](04-Deep-Learning/Deep-Learning.md#dl-mlp)
  - [Multi Layer Perceptron](04-Deep-Learning/Deep-Learning.md#dl-mlp)
  - [Activation Functions](04-Deep-Learning/Deep-Learning.md#dl-activations)
    - [Sigmoid](04-Deep-Learning/Deep-Learning.md#dl-activations)
    - [Tanh](04-Deep-Learning/Deep-Learning.md#dl-activations)
    - [ReLU](04-Deep-Learning/Deep-Learning.md#dl-activations)
    - [Leaky ReLU](04-Deep-Learning/Deep-Learning.md#dl-activations)
    - [ELU SELU GELU](04-Deep-Learning/Deep-Learning.md#dl-activations)
    - [Swish](04-Deep-Learning/Deep-Learning.md#dl-activations)
    - [Softmax](04-Deep-Learning/Deep-Learning.md#dl-activations)
  - [Loss Functions](04-Deep-Learning/Deep-Learning.md#dl-loss)
    - [MSE MAE Huber](04-Deep-Learning/Deep-Learning.md#dl-loss)
    - [Binary Cross Entropy](04-Deep-Learning/Deep-Learning.md#dl-loss)
    - [Categorical Cross Entropy](04-Deep-Learning/Deep-Learning.md#dl-loss)
    - [Focal Loss](04-Deep-Learning/Deep-Learning.md#dl-loss)
    - [Contrastive Loss](04-Deep-Learning/Deep-Learning.md#dl-loss)
  - [Backpropagation](04-Deep-Learning/Deep-Learning.md#dl-backprop)
    - [Chain Rule](04-Deep-Learning/Deep-Learning.md#dl-backprop)
    - [Gradient Calculation](04-Deep-Learning/Deep-Learning.md#dl-backprop)
    - [Computational Graphs](04-Deep-Learning/Deep-Learning.md#dl-backprop)
  - [Optimization](04-Deep-Learning/Deep-Learning.md#dl-optimizers)
    - [SGD](04-Deep-Learning/Deep-Learning.md#dl-optimizers)
    - [Momentum](04-Deep-Learning/Deep-Learning.md#dl-optimizers)
    - [AdaGrad](04-Deep-Learning/Deep-Learning.md#dl-optimizers)
    - [RMSprop](04-Deep-Learning/Deep-Learning.md#dl-optimizers)
    - [Adam AdamW](04-Deep-Learning/Deep-Learning.md#dl-optimizers)
    - [Learning Rate Scheduling](04-Deep-Learning/Deep-Learning.md#dl-optimizers)
  - [Initialization](04-Deep-Learning/Deep-Learning.md#dl-initialization)
    - [Zero Random Initialization](04-Deep-Learning/Deep-Learning.md#dl-initialization)
    - [Xavier Glorot](04-Deep-Learning/Deep-Learning.md#dl-initialization)
    - [He Initialization](04-Deep-Learning/Deep-Learning.md#dl-initialization)
    - [LeCun Initialization](04-Deep-Learning/Deep-Learning.md#dl-initialization)
  - [Regularization](04-Deep-Learning/Deep-Learning.md#dl-regularization)
    - [L1 L2 Regularization](04-Deep-Learning/Deep-Learning.md#dl-regularization)
    - [Dropout](04-Deep-Learning/Deep-Learning.md#dl-regularization)
    - [Early Stopping](04-Deep-Learning/Deep-Learning.md#dl-regularization)
    - [Data Augmentation](04-Deep-Learning/Deep-Learning.md#dl-regularization)
    - [Dropout for Neural Nets](04-Deep-Learning/Deep-Learning.md#dl-regularization)
  - [See Dropout in this module](04-Deep-Learning/Deep-Learning.md#dl-regularization)
  - [Training Techniques](04-Deep-Learning/Deep-Learning.md#dl-ann)
    - [Batch Mini Batch Training](04-Deep-Learning/Deep-Learning.md#dl-ann)
    - [Gradient Clipping](04-Deep-Learning/Deep-Learning.md#dl-gradient-problems)
    - [Mixed Precision Training](04-Deep-Learning/Deep-Learning.md#dl-efficiency)
    - [Distributed Training](04-Deep-Learning/Deep-Learning.md#dl-efficiency)
  - [Normalization](04-Deep-Learning/Deep-Learning.md#dl-normalization)
    - [Batch Normalization](04-Deep-Learning/Deep-Learning.md#dl-normalization)
    - [Layer Normalization](04-Deep-Learning/Deep-Learning.md#dl-normalization)
  - [Neural networks for regression](04-Deep-Learning/Deep-Learning.md#dl-heads)
    - [Deep Neural Networks](04-Deep-Learning/Deep-Learning.md#dl-ann)
    - [Output head, target, loss, and metrics](04-Deep-Learning/Deep-Learning.md#dl-loss)
  - [Neural networks for classification](04-Deep-Learning/Deep-Learning.md#dl-heads)
  - [Train one neuron and inspect its gradients](04-Deep-Learning/Deep-Learning.md#dl-ann)
  - [🧠 Neural Networks](04-Deep-Learning/Deep-Learning.md#dl-ann)
  - [📚 Topics Covered](04-Deep-Learning/Deep-Learning.md#dl-ann)
    - [Core Concepts](04-Deep-Learning/Deep-Learning.md#dl-ann)
  - [🎯 Learning Objectives](04-Deep-Learning/Deep-Learning.md#dl-ann)
  - [📝 Key Notes](04-Deep-Learning/Deep-Learning.md#dl-ann)
    - [Neural Network Basics](04-Deep-Learning/Deep-Learning.md#dl-ann)
    - [Backpropagation](04-Deep-Learning/Deep-Learning.md#dl-backprop)
    - [Activation Functions](04-Deep-Learning/Deep-Learning.md#dl-activations)
    - [Optimization](04-Deep-Learning/Deep-Learning.md#dl-optimizers)
    - [Regularization](04-Deep-Learning/Deep-Learning.md#dl-regularization)
  - [💻 Code Examples](04-Deep-Learning/Deep-Learning.md#dl-ann)
  - [⚠️ Common Pitfalls](04-Deep-Learning/Deep-Learning.md#dl-ann)
  - [💡 Best Practices](04-Deep-Learning/Deep-Learning.md#dl-ann)
  - [🔬 Advanced Topics](04-Deep-Learning/Deep-Learning.md#dl-ann)
  - [🔗 Related Topics](04-Deep-Learning/Deep-Learning.md#dl-ann)
  - [📚 Resources](04-Deep-Learning/Deep-Learning.md#dl-ann)
- [Shallow Networks](04-Deep-Learning/Deep-Learning.md#dl-mlp)
  - [Shallow Neural Networks](04-Deep-Learning/Deep-Learning.md#dl-mlp)
  - [Test whether a small nonlinear layer helps](04-Deep-Learning/Deep-Learning.md#dl-mlp)
  - [Perceptron and single-hidden-layer MLP](04-Deep-Learning/Deep-Learning.md#dl-mlp)
  - [Learn a two-feature interaction](04-Deep-Learning/Deep-Learning.md#dl-mlp)

### [02 RNN](04-Deep-Learning/Deep-Learning.md#dl-rnn)

- [Recurrent Neural Networks](04-Deep-Learning/Deep-Learning.md#dl-rnn)
- [RNN Fundamentals](04-Deep-Learning/Deep-Learning.md#dl-rnn)
  - [Vanilla RNN](04-Deep-Learning/Deep-Learning.md#dl-rnn)
  - [Backpropagation Through Time](04-Deep-Learning/Deep-Learning.md#dl-bptt)
  - [Vanishing Exploding Gradients](04-Deep-Learning/Deep-Learning.md#dl-gradient-problems)
  - [Sequence to Sequence](04-Deep-Learning/Deep-Learning.md#dl-seq2seq)
- [LSTM Long Short Term Memory](04-Deep-Learning/Deep-Learning.md#dl-lstm)
  - [LSTM Architecture](04-Deep-Learning/Deep-Learning.md#dl-lstm)
  - [Gates Mechanism](04-Deep-Learning/Deep-Learning.md#dl-rnn)
  - [LSTM Variants](04-Deep-Learning/Deep-Learning.md#dl-lstm)
- [GRU Gated Recurrent Unit](04-Deep-Learning/Deep-Learning.md#dl-gru)
- [Bidirectional RNN](04-Deep-Learning/Deep-Learning.md#dl-bidirectional)
  - [Bidirectional LSTM BiLSTM](04-Deep-Learning/Deep-Learning.md#dl-bidirectional)
  - [Bidirectional GRU BiGRU](04-Deep-Learning/Deep-Learning.md#dl-bidirectional)
  - [When bidirectional context is available](04-Deep-Learning/Deep-Learning.md#dl-bidirectional)
- [Deep RNNs](04-Deep-Learning/Deep-Learning.md#dl-rnn)
- [Attention Mechanisms](04-Deep-Learning/Deep-Learning.md#dl-seq2seq)
  - [Bahdanau Attention](04-Deep-Learning/Deep-Learning.md#dl-seq2seq)
  - [Luong Attention](04-Deep-Learning/Deep-Learning.md#dl-seq2seq)
  - [Self Attention](04-Deep-Learning/Deep-Learning.md#dl-seq2seq)
- [Regression example](04-Deep-Learning/Deep-Learning.md#dl-rnn-applications)
  - [Next sensor reading from a time window](04-Deep-Learning/Deep-Learning.md#dl-rnn)
  - [RNN Based](04-Deep-Learning/Deep-Learning.md#dl-rnn)
    - [LSTM for Time Series](04-Deep-Learning/Deep-Learning.md#dl-lstm)
    - [GRU for Time Series](04-Deep-Learning/Deep-Learning.md#dl-gru)
    - [Attention LSTM](04-Deep-Learning/Deep-Learning.md#dl-lstm)
  - [Forecast horizon and rolling backtests](04-Deep-Learning/Deep-Learning.md#dl-rnn-applications)
- [Classification example](04-Deep-Learning/Deep-Learning.md#dl-rnn-applications)
  - [Fault detection from the same sensor window](04-Deep-Learning/Deep-Learning.md#dl-rnn)
  - [Compare output head, target, loss, and metrics](04-Deep-Learning/Deep-Learning.md#dl-rnn)
- [Text applications](04-Deep-Learning/Deep-Learning.md#dl-rnn-applications)
  - [RNN for Text](04-Deep-Learning/Deep-Learning.md#dl-rnn-applications)
  - [LSTM for Text](04-Deep-Learning/Deep-Learning.md#dl-lstm)
  - [GRU for Text](04-Deep-Learning/Deep-Learning.md#dl-gru)
  - [Bidirectional LSTMs](04-Deep-Learning/Deep-Learning.md#dl-bidirectional)
  - [Encoder Decoder Models](04-Deep-Learning/Deep-Learning.md#dl-seq2seq)
- [Worked comparison and failure modes](04-Deep-Learning/Deep-Learning.md#dl-rnn)
- [🔄 Recurrent Neural Networks (RNNs) & LSTMs](04-Deep-Learning/Deep-Learning.md#dl-lstm)
- [📚 Topics Covered](04-Deep-Learning/Deep-Learning.md#dl-rnn)
- [Core Concepts](04-Deep-Learning/Deep-Learning.md#dl-rnn)
- [🎯 Learning Objectives](04-Deep-Learning/Deep-Learning.md#dl-rnn)
- [📝 Key Notes](04-Deep-Learning/Deep-Learning.md#dl-rnn)
- [RNN Basics](04-Deep-Learning/Deep-Learning.md#dl-rnn)
- [LSTM Architecture](04-Deep-Learning/Deep-Learning.md#dl-lstm)
- [GRU (Gated Recurrent Unit)](04-Deep-Learning/Deep-Learning.md#dl-gru)
- [Sequence-to-Sequence](04-Deep-Learning/Deep-Learning.md#dl-seq2seq)
- [Attention Mechanism](04-Deep-Learning/Deep-Learning.md#dl-seq2seq)
- [💻 Code Examples](04-Deep-Learning/Deep-Learning.md#dl-rnn)
- [⚠️ Common Pitfalls](04-Deep-Learning/Deep-Learning.md#dl-rnn)
- [💡 Best Practices](04-Deep-Learning/Deep-Learning.md#dl-rnn)
- [🔬 Advanced Topics](04-Deep-Learning/Deep-Learning.md#dl-rnn)
- [🔗 Related Topics](04-Deep-Learning/Deep-Learning.md#dl-rnn)
- [📚 Resources](04-Deep-Learning/Deep-Learning.md#dl-rnn)
- [📊 RNN vs Transformer](04-Deep-Learning/Deep-Learning.md#dl-rnn)

### [03 CNN](04-Deep-Learning/Deep-Learning.md#dl-cnn)

- [Convolutional Neural Networks](04-Deep-Learning/Deep-Learning.md#dl-cnn)
- [CNN Fundamentals](04-Deep-Learning/Deep-Learning.md#dl-cnn)
  - [Convolution Operation](04-Deep-Learning/Deep-Learning.md#dl-convolution)
  - [Pooling Layers](04-Deep-Learning/Deep-Learning.md#dl-pooling)
  - [Stride and Padding](04-Deep-Learning/Deep-Learning.md#dl-cnn-shapes)
  - [Receptive Field](04-Deep-Learning/Deep-Learning.md#dl-cnn-shapes)
  - [Feature Maps](04-Deep-Learning/Deep-Learning.md#dl-convolution)
- [Classic Architectures](04-Deep-Learning/Deep-Learning.md#dl-classic-cnns)
  - [LeNet](04-Deep-Learning/Deep-Learning.md#dl-classic-cnns)
  - [AlexNet](04-Deep-Learning/Deep-Learning.md#dl-classic-cnns)
  - [VGGNet](04-Deep-Learning/Deep-Learning.md#dl-classic-cnns)
  - [GoogLeNet Inception](04-Deep-Learning/Deep-Learning.md#dl-classic-cnns)
  - [ResNet](04-Deep-Learning/Deep-Learning.md#dl-residual)
  - [DenseNet](04-Deep-Learning/Deep-Learning.md#dl-classic-cnns)
  - [MobileNet](04-Deep-Learning/Deep-Learning.md#dl-classic-cnns)
  - [EfficientNet](04-Deep-Learning/Deep-Learning.md#dl-classic-cnns)
- [🖼️ Convolutional Neural Networks (CNNs)](04-Deep-Learning/Deep-Learning.md#dl-cnn)
- [📚 Topics Covered](04-Deep-Learning/Deep-Learning.md#dl-cnn)
- [Core Concepts](04-Deep-Learning/Deep-Learning.md#dl-cnn)
- [🎯 Learning Objectives](04-Deep-Learning/Deep-Learning.md#dl-cnn)
- [📝 Key Notes](04-Deep-Learning/Deep-Learning.md#dl-cnn)
- [Convolutional Layers](04-Deep-Learning/Deep-Learning.md#dl-cnn)
- [Pooling](04-Deep-Learning/Deep-Learning.md#dl-pooling)
- [CNN Architectures](04-Deep-Learning/Deep-Learning.md#dl-cnn)
- [Transfer Learning](04-Deep-Learning/Deep-Learning.md#dl-cnn)
- [💻 Code Examples](04-Deep-Learning/Deep-Learning.md#dl-cnn)
- [⚠️ Common Pitfalls](04-Deep-Learning/Deep-Learning.md#dl-cnn)
- [💡 Best Practices](04-Deep-Learning/Deep-Learning.md#dl-cnn)
- [🔬 Advanced Topics](04-Deep-Learning/Deep-Learning.md#dl-cnn)
- [🔗 Related Topics](04-Deep-Learning/Deep-Learning.md#dl-cnn)
- [📚 Resources](04-Deep-Learning/Deep-Learning.md#dl-cnn)

### [04 Transformers](04-Deep-Learning/Deep-Learning.md#dl-transformers)

  - [Transformers](04-Deep-Learning/Deep-Learning.md#dl-transformers)
    - [Transformer Architecture](04-Deep-Learning/Deep-Learning.md#dl-transformer-block)
      - [Self Attention Mechanism](04-Deep-Learning/Deep-Learning.md#dl-attention)
      - [Multi Head Attention](04-Deep-Learning/Deep-Learning.md#dl-transformer-block)
      - [Positional Encoding](04-Deep-Learning/Deep-Learning.md#dl-transformer-block)
      - [Feed Forward Networks](04-Deep-Learning/Deep-Learning.md#dl-transformer-block)
      - [Layer Normalization](04-Deep-Learning/Deep-Learning.md#dl-transformer-block)
      - [Encoder Decoder Structure](04-Deep-Learning/Deep-Learning.md#dl-transformers)
      - [Attention Masks Causal Masking and Padding](04-Deep-Learning/Deep-Learning.md#dl-masks)
      - [Cross Attention](04-Deep-Learning/Deep-Learning.md#dl-masks)
      - [Residual Connections and Pre vs Post Norm](04-Deep-Learning/Deep-Learning.md#dl-transformer-block)
      - [Rotary Position Embeddings](04-Deep-Learning/Deep-Learning.md#dl-transformer-block)
      - [Attention Complexity and Memory](04-Deep-Learning/Deep-Learning.md#dl-transformer-cost)
    - [Transformer Variants](04-Deep-Learning/Deep-Learning.md#dl-transformer-variants)
      - [BERT and Variants](04-Deep-Learning/Deep-Learning.md#dl-transformer-variants)
      - [GPT Family](04-Deep-Learning/Deep-Learning.md#dl-transformer-variants)
      - [T5](04-Deep-Learning/Deep-Learning.md#dl-transformer-variants)
      - [Vision Transformer](04-Deep-Learning/Deep-Learning.md#dl-transformer-variants)
- [🔮 Transformers](04-Deep-Learning/Deep-Learning.md#dl-transformers)
- [📚 Topics Covered](04-Deep-Learning/Deep-Learning.md#dl-transformers)
  - [Core Concepts](04-Deep-Learning/Deep-Learning.md#dl-transformers)
- [🎯 Learning Objectives](04-Deep-Learning/Deep-Learning.md#dl-transformers)
- [📝 Key Notes](04-Deep-Learning/Deep-Learning.md#dl-transformers)
  - [Self-Attention Mechanism](04-Deep-Learning/Deep-Learning.md#dl-attention)
  - [Multi-Head Attention](04-Deep-Learning/Deep-Learning.md#dl-transformer-block)
  - [Positional Encoding](04-Deep-Learning/Deep-Learning.md#dl-transformer-block)
  - [Transformer Architecture](04-Deep-Learning/Deep-Learning.md#dl-transformer-block)
- [💻 Code Examples](04-Deep-Learning/Deep-Learning.md#dl-transformers)
- [⚠️ Common Pitfalls](04-Deep-Learning/Deep-Learning.md#dl-transformers)
- [💡 Best Practices](04-Deep-Learning/Deep-Learning.md#dl-transformers)
- [🔬 Advanced Topics](04-Deep-Learning/Deep-Learning.md#dl-transformers)
- [🔗 Related Topics](04-Deep-Learning/Deep-Learning.md#dl-transformers)
- [📚 Resources](04-Deep-Learning/Deep-Learning.md#dl-transformers)
- [📊 Transformer Variants Comparison](04-Deep-Learning/Deep-Learning.md#dl-transformer-variants)

### [05 Generative Models](04-Deep-Learning/Deep-Learning.md#dl-generative)

  - [Generative Models](04-Deep-Learning/Deep-Learning.md#dl-generative)
    - [Autoencoders](04-Deep-Learning/Deep-Learning.md#dl-autoencoders)
      - [Vanilla Autoencoder](04-Deep-Learning/Deep-Learning.md#dl-autoencoders)
      - [Sparse Autoencoder](04-Deep-Learning/Deep-Learning.md#dl-autoencoders)
      - [Denoising Autoencoder](04-Deep-Learning/Deep-Learning.md#dl-autoencoders)
      - [Variational Autoencoder VAE](04-Deep-Learning/Deep-Learning.md#dl-vae)
      - [Vector Quantized VAE](04-Deep-Learning/Deep-Learning.md#dl-vae)
    - [GANs Generative Adversarial Networks](04-Deep-Learning/Deep-Learning.md#dl-gans)
      - [GAN Fundamentals](04-Deep-Learning/Deep-Learning.md#dl-gans)
      - [GAN Variants](04-Deep-Learning/Deep-Learning.md#dl-gans)
        - [DCGAN](04-Deep-Learning/Deep-Learning.md#dl-gans)
        - [WGAN](04-Deep-Learning/Deep-Learning.md#dl-gans)
        - [StyleGAN](04-Deep-Learning/Deep-Learning.md#dl-gans)
        - [CycleGAN](04-Deep-Learning/Deep-Learning.md#dl-gans)
        - [Conditional GAN](04-Deep-Learning/Deep-Learning.md#dl-gans)
      - [Applications](04-Deep-Learning/Deep-Learning.md#dl-generative)
    - [Diffusion Models](04-Deep-Learning/Deep-Learning.md#dl-diffusion)
      - [DDPM](04-Deep-Learning/Deep-Learning.md#dl-diffusion)
      - [Score Based Models](04-Deep-Learning/Deep-Learning.md#dl-diffusion)
      - [Stable Diffusion](04-Deep-Learning/Deep-Learning.md#dl-diffusion)
      - [DALL E](04-Deep-Learning/Deep-Learning.md#dl-diffusion)
    - [Flow Based Models](04-Deep-Learning/Deep-Learning.md#dl-flows)

### [01 Deep Learning](04-Deep-Learning/Deep-Learning.md)

- [Where to start and what to read next](04-Deep-Learning/Deep-Learning.md#dl-start)
- [Neural networks and architecture types](04-Deep-Learning/Deep-Learning.md#dl-types)
- [Deep Learning](04-Deep-Learning/Deep-Learning.md#dl-start)
- [Match the architecture to the structure of the data](04-Deep-Learning/Deep-Learning.md#dl-compare)
- [What deep learning is and how a neural model learns](04-Deep-Learning/Deep-Learning.md#dl-ann)
- [Architecture map: dense networks, CNNs, RNNs, transformers, and generative models](04-Deep-Learning/Deep-Learning.md#dl-types)
- [Chapter map and suggested reading order](04-Deep-Learning/Deep-Learning.md#dl-reading-map)
- [Training, Optimization, and Debugging](04-Deep-Learning/Deep-Learning.md#dl-debugging)
  - [Deep Learning Training](04-Deep-Learning/Deep-Learning.md#dl-training)
    - [Transfer Learning](04-Deep-Learning/Deep-Learning.md#dl-transfer)
      - [Pre Trained Models](04-Deep-Learning/Deep-Learning.md#dl-transfer)
      - [Fine Tuning](04-Deep-Learning/Deep-Learning.md#dl-transfer)
      - [Feature Extraction](04-Deep-Learning/Deep-Learning.md#dl-transfer)
      - [Domain Adaptation](04-Deep-Learning/Deep-Learning.md#dl-transfer)
    - [Deep Learning Frameworks](04-Deep-Learning/Deep-Learning.md#dl-frameworks)
      - [TensorFlow Keras](04-Deep-Learning/Deep-Learning.md#dl-frameworks)
        - [Keras API](04-Deep-Learning/Deep-Learning.md#dl-frameworks)
        - [TensorFlow Core](04-Deep-Learning/Deep-Learning.md#dl-frameworks)
        - [TensorFlow Lite](04-Deep-Learning/Deep-Learning.md#dl-frameworks)
      - [PyTorch](04-Deep-Learning/Deep-Learning.md#dl-frameworks)
        - [PyTorch Basics](04-Deep-Learning/Deep-Learning.md#dl-frameworks)
        - [Autograd](04-Deep-Learning/Deep-Learning.md#dl-training)
        - [torch nn](04-Deep-Learning/Deep-Learning.md#dl-training)
        - [TorchScript](04-Deep-Learning/Deep-Learning.md#dl-training)
      - [JAX](04-Deep-Learning/Deep-Learning.md#dl-frameworks)
    - [Hands On Training and Debugging](04-Deep-Learning/Deep-Learning.md#dl-debugging)
      - [Tensors Shapes Broadcasting and Device Placement](04-Deep-Learning/Deep-Learning.md#dl-training)
      - [Datasets DataLoaders and Train Eval Modes](04-Deep-Learning/Deep-Learning.md#dl-training)
      - [From Scratch MLP with Gradient Checks](04-Deep-Learning/Deep-Learning.md#dl-debugging)
      - [Overfit One Batch and Inspect Activations](04-Deep-Learning/Deep-Learning.md#dl-debugging)
      - [Reproducible Checkpoints and Resuming Training](04-Deep-Learning/Deep-Learning.md#dl-checkpoints)
      - [Profiling Memory Compute and Input Bottlenecks](04-Deep-Learning/Deep-Learning.md#dl-profile)
      - [Data Tensor and Pipeline Parallelism](04-Deep-Learning/Deep-Learning.md#dl-distributed)
- [Debug a fine-tuned model on unseen camera images](04-Deep-Learning/Deep-Learning.md#dl-debugging)
- [🧠 04 - Deep Learning](04-Deep-Learning/Deep-Learning.md#dl-start)
- [📂 Section Structure](04-Deep-Learning/Deep-Learning.md#dl-reading-map)
  - [Neural Networks](04-Deep-Learning/Deep-Learning.md#dl-ann)
  - [CNNs](04-Deep-Learning/Deep-Learning.md#dl-cnn)
  - [RNN](04-Deep-Learning/Deep-Learning.md#dl-rnn)
  - [Transformers](04-Deep-Learning/Deep-Learning.md#dl-transformers)
  - [LLMs](04-Deep-Learning/Deep-Learning.md#dl-language-models)
- [🎯 Learning Path](04-Deep-Learning/Deep-Learning.md#dl-reading-map)
- [🔗 Prerequisites](04-Deep-Learning/Deep-Learning.md#dl-prerequisites)
- [💡 Key Concepts Covered](04-Deep-Learning/Deep-Learning.md#dl-types)
- [📊 Progress Tracking](04-Deep-Learning/Deep-Learning.md#dl-reading-map)
- [🛠️ Tools & Frameworks](04-Deep-Learning/Deep-Learning.md#dl-frameworks)
- [📚 Recommended Resources](04-Deep-Learning/Deep-Learning.md#dl-frameworks)
- [🔄 Related Sections](04-Deep-Learning/Deep-Learning.md#dl-reading-map)
- [What computer vision does and how images are represented](04-Deep-Learning/Deep-Learning.md#dl-vision-foundations)
- [Classification, detection, segmentation, tracking, and 3D tasks](04-Deep-Learning/Deep-Learning.md#dl-vision-tasks)
- [What multimodal, speech, and audio models do](04-Deep-Learning/Deep-Learning.md#dl-multimodal)
- [Modalities, representations, and common tasks](04-Deep-Learning/Deep-Learning.md#dl-fusion)

### [01 Training Optimization and Debugging](04-Deep-Learning/Deep-Learning.md#dl-training)

- [Training, Optimization, and Debugging](04-Deep-Learning/Deep-Learning.md#dl-debugging)
  - [Deep Learning Training](04-Deep-Learning/Deep-Learning.md#dl-training)
    - [Transfer Learning](04-Deep-Learning/Deep-Learning.md#dl-transfer)
      - [Pre Trained Models](04-Deep-Learning/Deep-Learning.md#dl-transfer)
      - [Fine Tuning](04-Deep-Learning/Deep-Learning.md#dl-transfer)
      - [Feature Extraction](04-Deep-Learning/Deep-Learning.md#dl-transfer)
      - [Domain Adaptation](04-Deep-Learning/Deep-Learning.md#dl-transfer)
    - [Deep Learning Frameworks](04-Deep-Learning/Deep-Learning.md#dl-frameworks)
      - [TensorFlow Keras](04-Deep-Learning/Deep-Learning.md#dl-frameworks)
        - [Keras API](04-Deep-Learning/Deep-Learning.md#dl-frameworks)
        - [TensorFlow Core](04-Deep-Learning/Deep-Learning.md#dl-frameworks)
        - [TensorFlow Lite](04-Deep-Learning/Deep-Learning.md#dl-frameworks)
      - [PyTorch](04-Deep-Learning/Deep-Learning.md#dl-frameworks)
        - [PyTorch Basics](04-Deep-Learning/Deep-Learning.md#dl-frameworks)
        - [Autograd](04-Deep-Learning/Deep-Learning.md#dl-training)
        - [torch nn](04-Deep-Learning/Deep-Learning.md#dl-training)
        - [TorchScript](04-Deep-Learning/Deep-Learning.md#dl-training)
      - [JAX](04-Deep-Learning/Deep-Learning.md#dl-frameworks)
    - [Hands On Training and Debugging](04-Deep-Learning/Deep-Learning.md#dl-debugging)
      - [Tensors Shapes Broadcasting and Device Placement](04-Deep-Learning/Deep-Learning.md#dl-training)
      - [Datasets DataLoaders and Train Eval Modes](04-Deep-Learning/Deep-Learning.md#dl-training)
      - [From Scratch MLP with Gradient Checks](04-Deep-Learning/Deep-Learning.md#dl-debugging)
      - [Overfit One Batch and Inspect Activations](04-Deep-Learning/Deep-Learning.md#dl-debugging)
      - [Reproducible Checkpoints and Resuming Training](04-Deep-Learning/Deep-Learning.md#dl-checkpoints)
      - [Profiling Memory Compute and Input Bottlenecks](04-Deep-Learning/Deep-Learning.md#dl-profile)
      - [Data Tensor and Pipeline Parallelism](04-Deep-Learning/Deep-Learning.md#dl-distributed)
- [Debug a fine-tuned model on unseen camera images](04-Deep-Learning/Deep-Learning.md#dl-debugging)

### [06 Language Models](04-Deep-Learning/Deep-Learning.md#dl-language-models)

  - [Language Models](04-Deep-Learning/Deep-Learning.md#dl-language-models)
    - [Language Model Fundamentals and Lifecycle](04-Deep-Learning/Deep-Learning.md#dl-language-models)
      - [What language models learn and generate](04-Deep-Learning/Deep-Learning.md#dl-lm-decoding)
      - [Model architectures and the path from training to decoding and evaluation](04-Deep-Learning/Deep-Learning.md#dl-lm-decoding)
      - [Chapter map and suggested reading order](04-Deep-Learning/Deep-Learning.md#dl-language-models)
      - [Large Language Models](04-Deep-Learning/Deep-Learning.md#dl-language-models)
        - [LLM Fundamentals](04-Deep-Learning/Deep-Learning.md#dl-language-models)
        - [Scaling Laws](04-Deep-Learning/Deep-Learning.md#dl-lm-evaluation)
        - [Emergent Abilities](04-Deep-Learning/Deep-Learning.md#dl-lm-evaluation)
        - [In Context Learning](04-Deep-Learning/Deep-Learning.md#dl-language-models)
        - [LLM Architectures](04-Deep-Learning/Deep-Learning.md#dl-language-models)
        - [Decoder Only GPT](04-Deep-Learning/Deep-Learning.md#dl-lm-decoding)
        - [Encoder Decoder T5](04-Deep-Learning/Deep-Learning.md#dl-lm-decoding)
        - [Encoder Only BERT](04-Deep-Learning/Deep-Learning.md#dl-language-models)
        - [Pre Training](04-Deep-Learning/Deep-Learning.md#dl-lm-objectives)
        - [Self Supervised Learning](04-Deep-Learning/Deep-Learning.md#dl-lm-objectives)
        - [Masked Language Modeling](04-Deep-Learning/Deep-Learning.md#dl-lm-objectives)
        - [Causal Language Modeling](04-Deep-Learning/Deep-Learning.md#dl-lm-objectives)
        - [Fine Tuning LLMs](04-Deep-Learning/Deep-Learning.md#dl-lm-adaptation)
        - [Full Fine Tuning](04-Deep-Learning/Deep-Learning.md#dl-lm-adaptation)
        - [PEFT Parameter Efficient](04-Deep-Learning/Deep-Learning.md#dl-lm-adaptation)
        - [LoRA](04-Deep-Learning/Deep-Learning.md#dl-lm-adaptation)
        - [QLoRA](04-Deep-Learning/Deep-Learning.md#dl-lm-adaptation)
        - [Prefix Tuning](04-Deep-Learning/Deep-Learning.md#dl-lm-adaptation)
        - [Adapter Layers](04-Deep-Learning/Deep-Learning.md#dl-lm-adaptation)
        - [Instruction Tuning](04-Deep-Learning/Deep-Learning.md#dl-lm-adaptation)
        - [RLHF](04-Deep-Learning/Deep-Learning.md#dl-lm-preferences)
        - [LLM Optimization](04-Deep-Learning/Deep-Learning.md#dl-language-models)
        - [Quantization](04-Deep-Learning/Deep-Learning.md#dl-compression)
        - [Pruning](04-Deep-Learning/Deep-Learning.md#dl-compression)
        - [Knowledge Distillation](04-Deep-Learning/Deep-Learning.md#dl-compression)
        - [Model Compression](04-Deep-Learning/Deep-Learning.md#dl-compression)
        - [Popular LLMs](04-Deep-Learning/Deep-Learning.md#dl-language-models)
        - [OpenAI GPT Family](04-Deep-Learning/Deep-Learning.md#dl-language-models)
        - [Google PaLM Gemini](04-Deep-Learning/Deep-Learning.md#dl-language-models)
        - [Meta LLaMA Family](04-Deep-Learning/Deep-Learning.md#dl-language-models)
        - [Anthropic Claude](04-Deep-Learning/Deep-Learning.md#dl-language-models)
        - [Mistral Mixtral](04-Deep-Learning/Deep-Learning.md#dl-language-models)
      - [Language Model Data and Objectives](04-Deep-Learning/Deep-Learning.md#dl-lm-data)
        - [Dataset Mixtures Deduplication and Contamination](04-Deep-Learning/Deep-Learning.md#dl-lm-data)
        - [Token Budgets Sequence Packing and Data Quality](04-Deep-Learning/Deep-Learning.md#dl-lm-data)
        - [Pretraining vs Instruction Tuning vs Preference Training](04-Deep-Learning/Deep-Learning.md#dl-lm-adaptation)
      - [Decoding and Generation](04-Deep-Learning/Deep-Learning.md#dl-lm-decoding)
        - [Greedy Beam Search Temperature Top K and Top P](04-Deep-Learning/Deep-Learning.md#dl-lm-decoding)
        - [Structured Outputs and Constrained Decoding](04-Deep-Learning/Deep-Learning.md#dl-lm-decoding)
        - [Stop Conditions and Length Tradeoffs](04-Deep-Learning/Deep-Learning.md#dl-lm-decoding)
      - [Post Training and Evaluation](04-Deep-Learning/Deep-Learning.md#dl-lm-preferences)
        - [Preference Data and Direct Preference Optimization](04-Deep-Learning/Deep-Learning.md#dl-lm-data)
        - [Base vs Tuned Model Comparison](04-Deep-Learning/Deep-Learning.md#dl-lm-evaluation)
        - [Held Out Tasks Human Rubrics and Judge Calibration](04-Deep-Learning/Deep-Learning.md#dl-language-models)
        - [Capability Robustness and Safety Regression Suites](04-Deep-Learning/Deep-Learning.md#dl-language-models)
        - [Small Model Fine Tuning Lab](04-Deep-Learning/Deep-Learning.md#dl-lm-adaptation)
- [🤖 Large Language Models (LLMs)](04-Deep-Learning/Deep-Learning.md#dl-language-models)
- [📚 Topics Covered](04-Deep-Learning/Deep-Learning.md#dl-language-models)
  - [Core Concepts](04-Deep-Learning/Deep-Learning.md#dl-language-models)
- [🎯 Learning Objectives](04-Deep-Learning/Deep-Learning.md#dl-language-models)
- [📝 Key Notes](04-Deep-Learning/Deep-Learning.md#dl-language-models)
  - [LLM Architectures](04-Deep-Learning/Deep-Learning.md#dl-language-models)
  - [Pre-Training](04-Deep-Learning/Deep-Learning.md#dl-lm-objectives)
  - [Fine-Tuning Methods](04-Deep-Learning/Deep-Learning.md#dl-lm-adaptation)
  - [Alignment & RLHF](04-Deep-Learning/Deep-Learning.md#dl-lm-preferences)
  - [Prompting Strategies](04-Deep-Learning/Deep-Learning.md#dl-language-models)
- [💻 Code Examples](04-Deep-Learning/Deep-Learning.md#dl-language-models)
- [⚠️ Common Pitfalls](04-Deep-Learning/Deep-Learning.md#dl-language-models)
- [💡 Best Practices](04-Deep-Learning/Deep-Learning.md#dl-language-models)
- [🔬 Advanced Topics](04-Deep-Learning/Deep-Learning.md#dl-language-models)
- [🔗 Related Topics](04-Deep-Learning/Deep-Learning.md#dl-language-models)
- [📚 Resources](04-Deep-Learning/Deep-Learning.md#dl-language-models)
- [📊 Model Comparison](04-Deep-Learning/Deep-Learning.md#dl-lm-evaluation)

### [07 Computer Vision](04-Deep-Learning/Deep-Learning.md#dl-vision)

- [Computer Vision](04-Deep-Learning/Deep-Learning.md#dl-vision)
- [Choose output shape before choosing a model](04-Deep-Learning/Deep-Learning.md#dl-vision)
- [Image Processing and Classical Vision](04-Deep-Learning/Deep-Learning.md#dl-vision-foundations)
  - [Image Processing Basics](04-Deep-Learning/Deep-Learning.md#dl-vision-foundations)
    - [Image Representation](04-Deep-Learning/Deep-Learning.md#dl-vision)
    - [Color Spaces](04-Deep-Learning/Deep-Learning.md#dl-vision-foundations)
    - [Image Filtering](04-Deep-Learning/Deep-Learning.md#dl-vision-foundations)
    - [Edge Detection](04-Deep-Learning/Deep-Learning.md#dl-vision-foundations)
    - [Morphological Operations](04-Deep-Learning/Deep-Learning.md#dl-vision-foundations)
  - [Classical Computer Vision](04-Deep-Learning/Deep-Learning.md#dl-vision-foundations)
    - [Feature Detection](04-Deep-Learning/Deep-Learning.md#dl-vision-foundations)
      - [Harris Corner](04-Deep-Learning/Deep-Learning.md#dl-vision)
      - [SIFT](04-Deep-Learning/Deep-Learning.md#dl-vision)
      - [SURF](04-Deep-Learning/Deep-Learning.md#dl-vision)
      - [ORB](04-Deep-Learning/Deep-Learning.md#dl-vision)
    - [Feature Matching](04-Deep-Learning/Deep-Learning.md#dl-vision-foundations)
    - [Image Stitching](04-Deep-Learning/Deep-Learning.md#dl-vision-foundations)
    - [Optical Flow](04-Deep-Learning/Deep-Learning.md#dl-vision-foundations)
- [Detection and Segmentation](04-Deep-Learning/Deep-Learning.md#dl-segmentation)
  - [Object Detection and Recognition](04-Deep-Learning/Deep-Learning.md#dl-detection)
    - [Classical Methods](04-Deep-Learning/Deep-Learning.md#dl-vision-foundations)
      - [Haar Cascades](04-Deep-Learning/Deep-Learning.md#dl-vision)
      - [HOG](04-Deep-Learning/Deep-Learning.md#dl-vision)
      - [Template Matching](04-Deep-Learning/Deep-Learning.md#dl-vision)
    - [Deep Learning Methods](04-Deep-Learning/Deep-Learning.md#dl-vision)
      - [R CNN Family](04-Deep-Learning/Deep-Learning.md#dl-vision)
- [See 08-Computer-Vision/C-Object-Detection-and-Recognition/Object-Detection/R-CNN-Family](04-Deep-Learning/Deep-Learning.md#dl-detection)
      - [YOLO Family](04-Deep-Learning/Deep-Learning.md#dl-vision)
- [See 08-Computer-Vision/C-Object-Detection-and-Recognition/Object-Detection/YOLO-Family](04-Deep-Learning/Deep-Learning.md#dl-detection)
      - [SSD](04-Deep-Learning/Deep-Learning.md#dl-vision)
- [See 08-Computer-Vision/C-Object-Detection-and-Recognition/Object-Detection/SSD](04-Deep-Learning/Deep-Learning.md#dl-detection)
      - [RetinaNet](04-Deep-Learning/Deep-Learning.md#dl-vision)
- [See 08-Computer-Vision/C-Object-Detection-and-Recognition/Object-Detection/RetinaNet](04-Deep-Learning/Deep-Learning.md#dl-detection)
    - [3D Object Detection](04-Deep-Learning/Deep-Learning.md#dl-detection)
    - [Object Detection](04-Deep-Learning/Deep-Learning.md#dl-detection)
  - [Image Segmentation](04-Deep-Learning/Deep-Learning.md#dl-segmentation)
    - [Semantic Segmentation](04-Deep-Learning/Deep-Learning.md#dl-segmentation)
    - [Instance Segmentation](04-Deep-Learning/Deep-Learning.md#dl-segmentation)
    - [Panoptic Segmentation](04-Deep-Learning/Deep-Learning.md#dl-segmentation)
    - [Interactive Segmentation](04-Deep-Learning/Deep-Learning.md#dl-segmentation)
        - [FCN](04-Deep-Learning/Deep-Learning.md#dl-vision)
        - [U Net](04-Deep-Learning/Deep-Learning.md#dl-vision)
        - [SegNet](04-Deep-Learning/Deep-Learning.md#dl-vision)
        - [DeepLab](04-Deep-Learning/Deep-Learning.md#dl-vision)
        - [Mask R CNN](04-Deep-Learning/Deep-Learning.md#dl-vision)
- [Face Analysis](04-Deep-Learning/Deep-Learning.md#dl-vision-more)
  - [Face Detection](04-Deep-Learning/Deep-Learning.md#dl-detection)
  - [Face Alignment](04-Deep-Learning/Deep-Learning.md#dl-vision-more)
  - [Face Recognition](04-Deep-Learning/Deep-Learning.md#dl-vision-more)
  - [Face Verification](04-Deep-Learning/Deep-Learning.md#dl-vision-more)
  - [Facial Expression Recognition](04-Deep-Learning/Deep-Learning.md#dl-vision)
- [Video Analysis](04-Deep-Learning/Deep-Learning.md#dl-vision-more)
  - [Video Classification](04-Deep-Learning/Deep-Learning.md#dl-vision-more)
  - [Action Recognition](04-Deep-Learning/Deep-Learning.md#dl-vision)
  - [Object Tracking](04-Deep-Learning/Deep-Learning.md#dl-vision)
  - [Video Summarization](04-Deep-Learning/Deep-Learning.md#dl-vision-more)
- [3D Vision](04-Deep-Learning/Deep-Learning.md#dl-vision-more)
  - [Stereo Vision](04-Deep-Learning/Deep-Learning.md#dl-vision-more)
  - [Depth Estimation](04-Deep-Learning/Deep-Learning.md#dl-vision-more)
  - [3D Reconstruction](04-Deep-Learning/Deep-Learning.md#dl-vision-more)
  - [SLAM](04-Deep-Learning/Deep-Learning.md#dl-vision-more)
- [Advanced Applications](04-Deep-Learning/Deep-Learning.md#dl-vision)
  - [Style Transfer](04-Deep-Learning/Deep-Learning.md#dl-vision-more)
  - [Super Resolution](04-Deep-Learning/Deep-Learning.md#dl-vision-more)
  - [Image Captioning](04-Deep-Learning/Deep-Learning.md#dl-vision-more)
- [Dataset Design and Evaluation](04-Deep-Learning/Deep-Learning.md#dl-vision-metrics)
  - [Annotation Formats and Quality Control](04-Deep-Learning/Deep-Learning.md#dl-vision-metrics)
  - [Source Identity and Video Split Leakage](04-Deep-Learning/Deep-Learning.md#dl-vision-more)
  - [Augmentation and Class Imbalance](04-Deep-Learning/Deep-Learning.md#dl-vision-metrics)
  - [IoU Detection AP and Segmentation Metrics](04-Deep-Learning/Deep-Learning.md#dl-vision-metrics)
  - [Error Slices by Size Occlusion and Lighting](04-Deep-Learning/Deep-Learning.md#dl-vision)
  - [Latency Resolution and Edge Constraints](04-Deep-Learning/Deep-Learning.md#dl-vision-foundations)
  - [Inspection Lab Train and Audit a Detector](04-Deep-Learning/Deep-Learning.md#dl-vision)
- [Detect small defects on a production line](04-Deep-Learning/Deep-Learning.md#dl-vision-metrics)

### [08 Multimodal Speech and Audio](04-Deep-Learning/Deep-Learning.md#dl-multimodal)

- [Multimodal Speech and Audio](04-Deep-Learning/Deep-Learning.md#dl-tts)
- [Measure what each modality adds](04-Deep-Learning/Deep-Learning.md#dl-multimodal)
- [Multimodal Models](04-Deep-Learning/Deep-Learning.md#dl-multimodal)
  - [CLIP](04-Deep-Learning/Deep-Learning.md#dl-clip)
- [Multimodal Fundamentals](04-Deep-Learning/Deep-Learning.md#dl-multimodal)
  - [Modality Encoders Alignment and Fusion](04-Deep-Learning/Deep-Learning.md#dl-fusion)
  - [Image Text Contrastive Training](04-Deep-Learning/Deep-Learning.md#dl-clip)
  - [Visual Question Answering Document Understanding and OCR](04-Deep-Learning/Deep-Learning.md#dl-documents)
  - [Visual Grounding and Hallucination Evaluation](04-Deep-Learning/Deep-Learning.md#dl-documents)
- [Speech and Audio](04-Deep-Learning/Deep-Learning.md#dl-tts)
  - [Sampling Waveforms Spectrograms and Mel Features](04-Deep-Learning/Deep-Learning.md#dl-audio-features)
  - [Speech Recognition and Word Error Rate](04-Deep-Learning/Deep-Learning.md#dl-asr)
  - [Speaker Diarization and Timestamping](04-Deep-Learning/Deep-Learning.md#dl-speakers)
  - [Text to Speech and Audio Generation](04-Deep-Learning/Deep-Learning.md#dl-tts)
  - [Streaming Latency and Noisy Input Evaluation](04-Deep-Learning/Deep-Learning.md#dl-streaming-audio)
- [Multimodal Lab](04-Deep-Learning/Deep-Learning.md#dl-multimodal)
  - [Evaluate Document QA on Tables Images and Scanned Pages](04-Deep-Learning/Deep-Learning.md#dl-documents)
- [Generative multimodal models](04-Deep-Learning/Deep-Learning.md#dl-fusion)
- [Align subtitles and images before judging a video model](04-Deep-Learning/Deep-Learning.md#dl-multimodal)
  - [Generative Multimodal Models](04-Deep-Learning/Deep-Learning.md#dl-fusion)
    - [Vision Language Models](04-Deep-Learning/Deep-Learning.md#dl-fusion)
    - [DALL E](04-Deep-Learning/Deep-Learning.md#dl-multimodal)

#### Additional planned details inside the notes above

- Multi-Layer-Perceptron — → this chapter’s MLP foundations
- Deep Learning — Train, debug, and scale neural networks
- Deep Learning Training — Training, debugging, transfer learning, and frameworks in one document.
- Forecast horizon and rolling backtests — → Forecasting Workflow
- Vision-Transformer-ViT
- Efficiency-Improvements
- Modern Generative AI
- Language Models — Pretraining, post-training, decoding, and evaluation
- Language Model Fundamentals and Lifecycle — One document from language model fundamentals and data through training, decoding, and evaluation.
- Quantization — → Production → Model Deployment → Model Optimization
- Pruning — → Production → Model Deployment → Model Optimization
- Knowledge-Distillation — → Production → Model Deployment → Model Optimization
- Image Processing and Classical Vision — Image processing fundamentals and classical vision techniques.
- Detection and Segmentation — Detection and segmentation together, with headings for the different tasks and models.
- Multimodal Speech and Audio — Image–text, documents, speech, and audio
- 03 Forecasting and Temporal ML — Evaluate temporal models and connect predictions to decisions
- Search Ranking and Recommendations — Find, score, and rank items

### Saved DL folder and file outline — reference only

These former subfolders and separate notes have been removed. Their topic lists remain above and link to sections of the single Deep Learning note.

```text
04-Deep-Learning/
    01-Architecture-and-Model-Types/
        01-ANN/
            01-ANN.md
        02-RNN/
            02-RNN.md
        03-CNN/
            03-CNN.md
        04-Transformers/
            04-Transformers.md
        05-Generative-Models/
            05-Generative-Models.md
    02-DL-Concepts-and-Workflow/
        01-Training-Optimization-and-Debugging.md
    03-Applied-Deep-Learning/
        01-LLMs/
            06-Language-Models.md
        02-Computer-Vision/
            07-Computer-Vision.md
        03-Multimodal-Speech-and-Audio/
            08-Multimodal-Speech-and-Audio.md
```

## 05-NLP

Complete notes: [NLP.md](05-NLP/NLP.md). Text preparation, representations, models, tasks, evaluation and practical use are sections inside this one file.

### Main note reading order

- [01 · What NLP is and what it does](05-NLP/NLP.md#nlp-start)
    - [1.1 · Main task groups](05-NLP/NLP.md#nlp-task-types)
    - [1.2 · Levels of language](05-NLP/NLP.md#nlp-language-levels)
    - [1.3 · Why language is difficult](05-NLP/NLP.md#nlp-challenges)
- [02 · Corpus, labels and workflow](05-NLP/NLP.md#nlp-data-workflow)
    - [2.1 · Design the dataset](05-NLP/NLP.md#nlp-corpus)
    - [2.2 · Annotation and agreement](05-NLP/NLP.md#nlp-annotation)
    - [2.3 · Split before learning text features](05-NLP/NLP.md#nlp-splits)
    - [2.4 · Build in this order](05-NLP/NLP.md#nlp-workflow)
- [03 · Text cleaning and normalization](05-NLP/NLP.md#nlp-preprocessing)
    - [3.1 · Decide what to preserve](05-NLP/NLP.md#nlp-cleaning)
    - [3.2 · Unicode, language and spelling](05-NLP/NLP.md#nlp-unicode)
    - [3.3 · Stemming and lemmatization](05-NLP/NLP.md#nlp-stem-lemma)
- [04 · Tokenization and input encoding](05-NLP/NLP.md#nlp-tokenization)
    - [4.1 · Sentence, word, subword, character and byte units](05-NLP/NLP.md#nlp-token-types)
    - [4.2 · Byte-Pair Encoding (BPE)](05-NLP/NLP.md#nlp-bpe)
    - [4.3 · WordPiece and SentencePiece](05-NLP/NLP.md#nlp-wordpiece)
    - [4.4 · Special tokens, masks, padding and truncation](05-NLP/NLP.md#nlp-input-batches)
- [05 · Sparse text representations](05-NLP/NLP.md#nlp-sparse)
    - [5.1 · Bag-of-words (BoW)](05-NLP/NLP.md#nlp-bow)
    - [5.2 · TF-IDF: emphasize informative terms](05-NLP/NLP.md#nlp-tfidf)
    - [5.3 · Word and character n-grams](05-NLP/NLP.md#nlp-ngrams)
    - [5.4 · Hashing and vocabulary choices](05-NLP/NLP.md#nlp-hashing)
    - [5.5 · BM25 for lexical ranking](05-NLP/NLP.md#nlp-bm25)
- [06 · Dense and contextual embeddings](05-NLP/NLP.md#nlp-embeddings)
    - [6.1 · Word2Vec: CBOW and Skip-Gram](05-NLP/NLP.md#nlp-word2vec)
    - [6.2 · GloVe and FastText](05-NLP/NLP.md#nlp-glove-fasttext)
    - [6.3 · ELMo and contextual representations](05-NLP/NLP.md#nlp-contextual)
    - [6.4 · Sentence and document embeddings](05-NLP/NLP.md#nlp-sentence-vectors)
    - [6.5 · Cosine similarity and vector limitations](05-NLP/NLP.md#nlp-cosine)
- [07 · Topic modeling: LSA, LDA and NMF](05-NLP/NLP.md#nlp-topics)
    - [7.1 · Three different mechanisms](05-NLP/NLP.md#nlp-topic-methods)
    - [7.2 · How LDA represents a document](05-NLP/NLP.md#nlp-lda-process)
    - [7.3 · Inspect a fitted example](05-NLP/NLP.md#nlp-topic-worked)
    - [7.4 · Choose K and check usefulness](05-NLP/NLP.md#nlp-topic-evaluation)
- [08 · Classical and neural NLP models](05-NLP/NLP.md#nlp-models)
    - [8.1 · Classical baselines](05-NLP/NLP.md#nlp-classical-models)
    - [8.2 · Neural sequence models for text](05-NLP/NLP.md#nlp-neural-models)
    - [8.3 · BERT and encoder variants](05-NLP/NLP.md#nlp-bert)
    - [8.4 · GPT, T5 and BART](05-NLP/NLP.md#nlp-generation-models)
    - [8.5 · Pretraining, fine-tuning and prompting](05-NLP/NLP.md#nlp-adaptation)
- [09 · Text classification: a complete baseline](05-NLP/NLP.md#nlp-classification)
    - [9.1 · Choose the target and label structure](05-NLP/NLP.md#nlp-classification-target)
    - [9.2 · Start with dummy training data](05-NLP/NLP.md#nlp-classification-data)
    - [9.3 · Fit the pipeline and make predictions](05-NLP/NLP.md#nlp-classification-fit)
    - [9.4 · Inspect actual held-out predictions](05-NLP/NLP.md#nlp-classification-results)
    - [9.5 · Evaluate, then improve the actual weakness](05-NLP/NLP.md#nlp-classification-evaluate)
- [10 · Tagging, parsing and information extraction](05-NLP/NLP.md#nlp-extraction)
    - [10.1 · POS tagging, morphology and syntax](05-NLP/NLP.md#nlp-pos)
    - [10.2 · Named Entity Recognition (NER)](05-NLP/NLP.md#nlp-ner)
    - [10.3 · Evaluate the span, not only individual tokens](05-NLP/NLP.md#nlp-span-eval)
    - [10.4 · Linking, coreference, relations and events](05-NLP/NLP.md#nlp-relations)
- [11 · Similarity, retrieval and language inference](05-NLP/NLP.md#nlp-similarity-retrieval)
    - [11.1 · Keep the target distinction clear](05-NLP/NLP.md#nlp-pair-tasks)
    - [11.2 · Sparse, bi-encoder and cross-encoder retrieval](05-NLP/NLP.md#nlp-retrieval-models)
    - [11.3 · Evaluate the actual search problem](05-NLP/NLP.md#nlp-retrieval-evaluation)
- [12 · Question answering](05-NLP/NLP.md#nlp-qa)
    - [12.1 · Extractive, generative and open-domain QA](05-NLP/NLP.md#nlp-qa-types)
    - [12.2 · How an extractive reader works](05-NLP/NLP.md#nlp-extractive-qa)
    - [12.3 · Grounded generative answers](05-NLP/NLP.md#nlp-grounded-qa)
- [13 · Text summarization](05-NLP/NLP.md#nlp-summary)
    - [13.1 · Extractive and abstractive summaries](05-NLP/NLP.md#nlp-summary-types)
    - [13.2 · Work from source facts to a summary](05-NLP/NLP.md#nlp-summary-process)
    - [13.3 · Evaluate beyond overlap](05-NLP/NLP.md#nlp-summary-evaluation)
- [14 · Translation, multilingual and low-resource NLP](05-NLP/NLP.md#nlp-translation)
    - [14.1 · Statistical and neural translation](05-NLP/NLP.md#nlp-mt-methods)
    - [14.2 · Cross-lingual representations and code-switching](05-NLP/NLP.md#nlp-multilingual)
    - [14.3 · Low-resource strategies](05-NLP/NLP.md#nlp-low-resource)
    - [14.4 · Translation quality](05-NLP/NLP.md#nlp-mt-evaluate)
- [15 · Text generation and controlled outputs](05-NLP/NLP.md#nlp-generation)
    - [15.1 · From context to a next token](05-NLP/NLP.md#nlp-generation-process)
    - [15.2 · Temperature, top-k and top-p](05-NLP/NLP.md#nlp-generation-sampling)
    - [15.3 · Controlled, story and code generation](05-NLP/NLP.md#nlp-controlled-generation)
    - [15.4 · Training and adaptation connections](05-NLP/NLP.md#nlp-generation-training)
- [16 · Conversational AI and dialogue](05-NLP/NLP.md#nlp-dialogue)
    - [16.1 · Task-oriented and open-domain dialogue](05-NLP/NLP.md#nlp-dialogue-types)
    - [16.2 · Intent, slots, state and policy](05-NLP/NLP.md#nlp-dialogue-state)
    - [16.3 · Evaluate complete conversations](05-NLP/NLP.md#nlp-dialogue-evaluation)
- [17 · NLP evaluation and error analysis](05-NLP/NLP.md#nlp-evaluation)
    - [17.1 · Match the measure to the task](05-NLP/NLP.md#nlp-task-metrics)
    - [17.2 · BLEU, ROUGE and related metrics](05-NLP/NLP.md#nlp-overlap-metrics)
    - [17.3 · Human rubrics, learned judges and uncertainty](05-NLP/NLP.md#nlp-human-evaluation)
    - [17.4 · Language-aware error slices](05-NLP/NLP.md#nlp-error-slices)
- [18 · Practical tools, deployment and responsible NLP](05-NLP/NLP.md#nlp-production)
    - [18.1 · Tools and reproducible artifacts](05-NLP/NLP.md#nlp-tools)
    - [18.2 · Monitor the full input-to-output path](05-NLP/NLP.md#nlp-monitoring)
    - [18.3 · Ethics, privacy and harmful shortcuts](05-NLP/NLP.md#nlp-ethics)
    - [18.4 · Advanced connections and sensible next steps](05-NLP/NLP.md#nlp-advanced-connections)
    - [18.5 · Revision map](05-NLP/NLP.md#nlp-reading-map)

### Granular topic checklist

### [01 Natural Language Processing](05-NLP/NLP.md)

    - What NLP does and how text becomes model input
    - Classical and neural approaches, common tasks, and evaluation
    - Chapter map and suggested reading order
    - Text Representation
      - Text Preprocessing
        - Tokenization
          - Word-Tokenization
          - Sentence-Tokenization
          - Subword-Tokenization
            - Byte-Pair-Encoding-BPE
            - WordPiece
            - SentencePiece
          - Character-Tokenization
        - Text-Cleaning
          - Lowercasing
          - Removing-Punctuation
          - Removing-Stop-Words
          - Handling-Emojis
        - Text-Normalization
          - Stemming
          - Lemmatization
          - Spelling-Correction
      - Sparse Text Features
        - Bag-of-Words
        - TF-IDF
        - N-grams
      - Dense Word Embeddings
        - Word2Vec
          - CBOW
          - Skip-Gram
          - Negative-Sampling
        - GloVe
        - FastText
        - ELMo
        - Contextualized-Embeddings
      - Topic-Modeling
        - LSA
        - LDA
        - NMF
    - Transformers for NLP
      - BERT-Family
        - BERT-Architecture
        - Pre-Training-Tasks
        - Fine-Tuning
        - BERT-Variants
          - RoBERTa
          - ALBERT
          - DistilBERT
          - DeBERTa
      - GPT-Family
        - GPT-1-2-3
        - GPT-3-5-ChatGPT
        - GPT-4
      - T5-Text-to-Text
      - BART
    - NLP Tasks
      - Sequence models for text — → 02-Recurrent-Neural-Networks.md#text-applications
      - Text-Classification
        - Sentiment-Analysis
        - Topic-Classification
        - Intent-Detection
      - Named-Entity-Recognition
      - Question-Answering
        - Extractive-QA
        - Generative-QA
        - Open-Domain-QA
      - Text-Summarization
        - Extractive-Summarization
        - Abstractive-Summarization
      - Machine-Translation
        - Statistical-MT
        - Neural-MT
        - Multilingual-Models
      - Text-Generation
        - Controlled-Generation
        - Story-Generation
        - Code-Generation
      - Conversational-AI
        - Chatbots
        - Task-Oriented-Dialogue
        - Open-Domain-Dialogue
    - Advanced NLP Topics
      - Cross-Lingual-NLP
      - Low-Resource-NLP
      - NLP-Ethics
    - NLP Datasets and Evaluation
      - Corpus-Design-Annotation-and-Agreement
      - Dataset-Splits-Document-Leakage-and-Domain-Shift
      - Span-Level-Precision-Recall-and-F1
      - Translation-and-Summarization-Evaluation
      - Multilingual-Error-Analysis
      - Text-Classification-Lab-TFIDF-to-Encoder
- Computer Vision — Image, video, and 3D tasks

## 06-AI-Systems

### [01 AI Systems and Applications](06-AI-Systems/AI-Systems.md)

- RAG-Fundamentals
- Agent-Fundamentals
- How search, ranking, and recommendations relate
- Candidate retrieval, scoring, and evaluation
- Chapter map and suggested reading order

- Artificial intelligence — → machine learning → neural networks → modern generative AI
  - Classical AI
    - Search
    - Planning
    - Reasoning
- Machine Learning — Build and evaluate models on structured data


- What AI applications do and how their components fit together
- When to use prompting, retrieval, or a tool workflow
- Chapter map and suggested reading order

### [01 Prompt Engineering](06-AI-Systems/AI-Systems.md)

- Prompt-Design-Principles
- Few-Shot-Prompting
- Chain-of-Thought-Prompting
- Zero-Shot-Prompting
- Self-Consistency
- Tree-of-Thoughts
- ReAct-Prompting
- Prompt-Optimization

### [01 Retrieval Augmented Generation](06-AI-Systems/AI-Systems.md)

- Vector-Databases
  - Pinecone
  - Weaviate
  - Milvus
  - Chroma
  - FAISS
- Embedding-Models
- Retrieval-Strategies
  - Dense-Retrieval
  - Sparse-Retrieval
  - Hybrid-Retrieval
  - Re-Ranking
- Chunking-Strategies
- Evaluation-of-RAG
- Document-Ingestion-Parsing-and-Metadata
- Corpus-Freshness-Deletes-and-Access-Control
- Query-Rewriting-and-Metadata-Filtering
- Context-Budget-Citation-and-Abstention
- Evaluation-Sets-and-Hard-Negatives
  - Retrieval-Recall-vs-Answer-Groundedness
  - Citation-Correctness-and-Unanswerable-Questions
  - Regression-Tests-and-Human-Rubrics
- Knowledge-Base-RAG-Lab

### [01 AI Agents](06-AI-Systems/AI-Systems.md)

- Single-Agent-Systems
  - ReAct-Agents
  - Tool-Use
  - Planning-Agents
- Multi-Agent-Systems
  - Agent-Communication
  - Coordination
  - AutoGen
- Agent-Memory
- Agent-Frameworks
  - LangChain
  - LangGraph — Stateful workflows: state, routing, checkpointing, and human review.
  - LlamaIndex
  - AutoGPT
  - BabyAGI
- Agent-Evaluation
- Workflows-vs-Dynamic-Planning
- Tool-Schemas-Arguments-and-Result-Validation
- State-Checkpointing-and-Idempotent-Actions
- Retry-Timeout-and-Recovery-Policies
- Permissions-and-Human-Approval
- Trace-Based-Evaluation
  - Task-Success-Tool-Correctness-and-Cost
  - Failure-Replay-and-Regression-Cases
- Bounded-Tool-Workflow-Lab

### [01 LLM Applications](06-AI-Systems/AI-Systems.md)

    - Code-Generation
    - Content-Generation
    - Data-Analysis
    - Customer-Support
    - Research-Assistance
- MLOps, LLMOps, and Production — Operate ML and LLM systems through releases and incidents

### [01 Search Ranking and Recommendations](06-AI-Systems/AI-Systems.md)

      - Search and Ranking
        - Information-Retrieval
        - Search-Engines
        - Learning-to-Rank
        - Neural-Ranking-Models
        - Indexing-Inverted-Indexes-and-BM25
        - Vector-Similarity-and-Approximate-Nearest-Neighbors
        - Candidate-Generation-Reranking-and-Rank-Fusion
        - Relevance-Judgments-Recall-at-K-MRR-and-NDCG
        - Query-Understanding-and-Search-Error-Analysis
      - Recommendation Systems
        - Collaborative-Filtering
          - User-Based
          - Item-Based
          - Matrix-Factorization
        - Content-Based-Filtering
        - Hybrid-Methods
        - Deep-Learning-for-RecSys
          - Neural-Collaborative-Filtering
          - Graph-Neural-Networks
        - Evaluation-Metrics
        - Popularity-Baselines-and-Cold-Start
        - Implicit-Feedback-Negative-Sampling-and-Exposure-Bias
        - Candidate-Generation-and-Multi-Stage-Ranking
        - Diversity-Coverage-and-Long-Term-Utility
        - Time-Based-Offline-Evaluation-and-Online-Experiments
        - Recommendation-System-Lab
- AI Systems and Applications — Prompting, retrieval-augmented generation, agents, and applications

### [01 System Design and Evaluation](06-AI-Systems/AI-Systems.md)

- [When to use prompting, retrieval, or a tool workflow](06-AI-Systems/AI-Systems.md#when-to-use-prompting-retrieval-or-a-tool-workflow)
- [Route a document assistant through evidence and actions](06-AI-Systems/AI-Systems.md#ai-route-a-document-assistant-through-evidence-and-actions)

## 07-MLOps-Deployment

### [01 MLOps LLMOps and Production](07-MLOps-Deployment/MLOps.md)

    - What MLOps and LLMOps cover
    - The release lifecycle from experiments through serving and monitoring
    - Chapter map and suggested reading order
    - MLOps Fundamentals
      - What-is-MLOps
      - ML-Lifecycle
      - MLOps-Maturity-Model
    - Experiment Tracking
      - MLflow
      - Weights-and-Biases
      - Neptune
      - TensorBoard
    - Model Registry
      - Model-Versioning
      - Model-Lineage
      - Model-Metadata
    - Model Deployment
      - Deployment-Strategies
        - Batch-Prediction
        - Real-Time-Serving
        - Streaming-Prediction
        - Edge-Deployment
      - Model-Serving
        - REST-APIs
        - gRPC
        - TensorFlow-Serving
        - TorchServe
        - Triton-Inference-Server
      - Containerization
        - Docker
        - Kubernetes
      - Cloud-Deployment
        - AWS-SageMaker
        - Google-Vertex-AI
        - Azure-ML
      - Model-Optimization
        - Quantization
        - Pruning
        - Knowledge-Distillation
      - Serving-Reliability
        - Shadow-Canary-and-Progressive-Rollouts
        - Rollback-and-Model-Data-Compatibility
        - Load-Tests-SLOs-and-Capacity-Planning
        - Timeouts-Backpressure-and-Degraded-Mode
    - Model Monitoring
      - Performance-Monitoring
      - Data-Drift-Detection
      - Model-Drift-Detection
      - Alerting
      - A-B-Testing
      - Training-Serving-Skew
      - Delayed-Labels-and-Feedback-Loops
      - Data-vs-Concept-Drift-and-Action-Thresholds
      - Incident-Triage-Runbooks-and-Postmortems
      - Retraining-Triggers-and-Promotion-Gates
    - CI CD for ML
      - Continuous-Integration
      - Continuous-Training
      - Continuous-Deployment
      - GitHub-Actions
      - Data-Model-and-API-Contract-Tests
      - Model-Quality-and-Latency-Release-Gates
      - Infrastructure-as-Code-and-Secrets-Management
      - Reproduce-a-Training-Run-from-Tracked-Artifacts
    - Feature Stores
      - What-is-Feature-Store
      - Feast
      - Tecton
      - Point-in-Time-Correctness-and-As-Of-Joins
      - Offline-Online-Consistency-and-Feature-Freshness
    - LLMOps
      - LLMOps Fundamentals
        - What-is-LLMOps
        - LLMOps-vs-MLOps
        - LLM-Lifecycle-Management
        - Challenges-in-LLM-Production
      - LLM Deployment
          - API-Based-Deployment
          - Self-Hosted-LLMs
          - Hybrid-Deployment
        - Serving-Infrastructure
          - vLLM
          - Text-Generation-Inference
          - Ray-Serve
          - Triton-for-LLMs
        - Load-Balancing
        - Auto-Scaling
      - Prompt Management
        - Prompt-Versioning
        - Prompt-Templates
        - Prompt-Registry
        - A-B-Testing-Prompts
        - Prompt-Monitoring
      - Context Management
        - Context-Window-Management
        - Context-Compression
        - Long-Context-Strategies
        - Context-Caching
      - LLM Monitoring
        - Performance-Metrics
          - Latency-P50-P95-P99
          - Throughput
          - Time-to-First-Token
          - Tokens-per-Second
        - Cost-Tracking
          - Token-Usage-Monitoring
          - API-Cost-Analysis
          - Cost-per-Request
          - Budget-Alerting
        - Quality-Monitoring
          - Response-Quality-Metrics
          - Hallucination-Detection
          - Toxicity-Detection
          - Factuality-Checking
          - User-Feedback-Tracking
        - Usage-Analytics
          - Request-Patterns
          - User-Behavior
          - Feature-Usage
        - Observability
          - Logging
          - Tracing
          - Dashboards
      - LLM Optimization
        - Inference-Optimization
          - Quantization — → Model Deployment for the basics
            - INT8-Quantization
            - INT4-Quantization
            - GPTQ
            - AWQ
          - Pruning — → Model Deployment → Model Optimization
          - Knowledge-Distillation — → Model Deployment → Model Optimization
          - Speculative-Decoding
        - Caching-Strategies
          - KV-Cache
          - Response-Caching
          - Semantic-Caching
          - Cache-Invalidation
        - Batching
          - Static-Batching
          - Dynamic-Batching
          - Continuous-Batching
        - Hardware-Optimization
          - GPU-Optimization
          - Multi-GPU-Strategies
          - Flash-Attention — → Transformers → Efficiency Improvements
      - LLM Evaluation in Production
        - Online-Evaluation
        - Shadow-Deployment
        - Human-in-the-Loop
        - Automated-Evaluation
      - LLM Security
        - Prompt-Injection-Defense
        - Data-Privacy
        - PII-Detection-and-Removal
        - Access-Control
        - Rate-Limiting
      - LLM Fine Tuning in Production
        - Continuous-Fine-Tuning
        - RLHF-Pipeline
        - Data-Collection-Loop
        - Model-Update-Strategy
      - RAG in Production
        - RAG-Pipeline-Deployment
        - Vector-DB-Management
        - Embedding-Updates
        - Retrieval-Monitoring
        - RAG-Evaluation
      - LLM Guardrails
        - Input-Validation
        - Output-Filtering
        - Content-Moderation
        - Fallback-Strategies
        - Safety-Layers
      - LLM Frameworks and Tools
        - LangChain-in-Production
        - LlamaIndex-in-Production
        - LangSmith
        - Weights-and-Biases-for-LLMs
        - Phoenix-Arize
        - MLflow-for-LLMs
- Responsible AI and Governance — Privacy, fairness, interpretability, and oversight

### [01 Responsible AI and Governance](07-MLOps-Deployment/MLOps.md)

- What responsible AI and governance cover
- Privacy, fairness, explainability, and oversight
- Chapter map and suggested reading order
- Ethics and Fairness
  - Bias-in-AI
  - Fairness-Metrics
  - Explainability
  - Privacy-Preserving-ML
  - Responsible-AI
- Explainable AI
  - Model-Interpretability — → Model Evaluation → Model Interpretability
  - Feature-Importance
  - SHAP-Values
  - LIME
  - Attention-Visualization
- Data Governance
  - Dataset-Provenance-Consent-and-Licensing
  - Retention-Deletion-and-Access-Controls
  - Dataset-Documentation-and-Audit-Trails
- Model Governance
  - Model-Cards-and-Intended-Use
  - Subgroup-Evaluation-and-Fairness-Tradeoffs
  - Risk-Assessment-and-Human-Oversight
  - Feedback-Appeals-and-Incident-Review
- Interpretability Lab
  - Explain-a-Model-and-Test-Explanation-Stability

## 08-Projects

### [01 Projects](08-Projects/Projects.md)

- How to choose a project by level and objective
- From project brief to reproducible deliverable and review
- Chapter map and suggested reading order
- Beginner Projects
  - EDA-Projects
  - Regression-Projects
  - Classification-Projects
  - Data-Visualization-Projects
- Intermediate Projects
  - End-to-End-ML-Projects
  - NLP-Projects
  - Computer-Vision-Projects
  - Time-Series-Projects
  - Recommendation-Systems
- Advanced Projects
  - Deep-Learning-Projects
  - LLM-Applications
  - RAG-Systems
  - Multi-Modal-Projects
  - Production-Grade-Systems
- Kaggle Competitions
  - Completed-Competitions
  - Ongoing-Competitions
  - Competition-Strategies
- Portfolio Capstones
  - Product Retention and Experiment Readout
    - SQL-Mart-Metric-Definitions-and-Decision-Memo
  - Fraud Detection with Delayed Labels
    - Time-Split-Review-Capacity-and-Monitoring
  - Retail Demand Forecasting
    - Seasonal-Baseline-Backtests-and-Inventory-Tradeoffs
  - Search and Recommendations
    - Candidate-Retrieval-Ranking-and-Offline-Evaluation
  - Grounded Document Assistant
    - Ingestion-Labeled-Evaluation-Citations-and-Abstention
  - Production ML Service
    - Reproducible-Training-Canary-Rollout-and-Rollback
- Project Review Criteria
  - Problem-Framing-Dataset-License-and-Reproducible-Setup
  - Baseline-Validation-Error-Analysis-and-Tradeoffs
  - Demo-or-Deployment-Cost-and-Operational-Plan
  - Architecture-Decision-Record

## 09-Interview-Prep

### [01 Interview Preparation](09-Interview-Prep/Interview-Prep.md)

- What the interview formats assess
- How to choose and follow a practice path by role
- Chapter map and suggested reading order
- Coding Interviews
  - Data-Structures
    - Arrays-and-Strings
    - Linked-Lists
    - Stacks-and-Queues
    - Trees-and-Graphs
    - Hash-Tables
  - Algorithms
    - Sorting-and-Searching
    - Dynamic-Programming
    - Recursion-and-Backtracking
    - Greedy-Algorithms
  - Problem-Solving-Patterns
    - Two-Pointers
    - Sliding-Window
    - Fast-and-Slow-Pointers
  - Practice-Problems
    - Easy
    - Medium
    - Hard
- ML Theory Interviews
  - ML-Fundamentals-Questions
  - Supervised-Learning-Questions
    - Shared-Model-Families-and-Regression-vs-Classification
  - Unsupervised-Learning-Questions
  - Deep-Learning-Questions
    - Recurrent-Neural-Networks-and-Sequence-Tasks
  - NLP-Questions
  - Computer-Vision-Questions
  - Statistics-Questions
  - Model-Evaluation-Questions
- System Design Interviews
  - ML-System-Design-Fundamentals
  - Case-Studies
    - Recommendation-System
    - Search-Ranking
    - Fraud-Detection
    - News-Feed-Ranking
    - Chatbot-System
  - Scalability-and-Performance
  - Monitoring-and-Maintenance
- SQL Interviews
  - Basic-SQL-Questions
  - Advanced-SQL-Questions
  - Window-Functions
  - Query-Optimization
- Behavioral Interviews
  - STAR-Method
  - Common-Questions
  - Project-Discussion
  - Communication-Skills
- Case Studies
  - Business-Cases
  - Technical-Cases
  - Metrics-Design
- Interview Strategy
  - Company-Research
  - Resume-Optimization
  - Portfolio-Projects
  - Negotiation
- Role Based Mock Loops
  - Data-Analyst-SQL-Dashboards-and-Metric-Diagnosis
  - Data-Scientist-Experiment-Design-and-Model-Diagnostics
  - Data-Engineer-Data-Modeling-Pipeline-Design-and-Backfills
  - ML-Engineer-Model-Serving-Monitoring-and-System-Design
  - AI-Engineer-RAG-Evaluation-and-Tool-Workflow-Design
- Practical Assessments
  - Timed-SQL-and-Python-Data-Manipulation
  - Applied-Statistics-and-Experiment-Readout
  - Take-Home-Modeling-and-Code-Review
  - Data-Leakage-and-Production-Incident-Debugging
  - Project-Deep-Dive-and-Tradeoff-Defense
    - Defend-Architecture-Decisions
  - Scoring-Rubrics-Hints-and-Follow-Up-Questions

## 10-Resources

### [01 Learning Reference](10-Resources/01-Learning-Reference.md)

- How to use the hub and the syllabus
- Study paths, progress, and note conventions
- Chapter map and suggested reading order
- Resources Master List
- Glossary
- Note and Lab Standards

### [02 Learning Roadmap](10-Resources/02-Learning-Roadmap.md)

- Foundations
- Data Science
- Artificial Intelligence
- Machine Learning
- Neural Networks
- Modern Generative AI
- Learning Roadmap
- Study Schedule
- Progress Tracker
- Role Based Learning Paths
- Curriculum and Prerequisite Map



## Consolidated AI Systems and MLOps topic groups

The following former file groups now live as sections inside AI-Systems.md and MLOps.md. They are a topic map, not extra files to create.

### AI topic grouping

```text
06-AI-Systems/01-AI-Systems-and-Applications.md
06-AI-Systems/01-Methods-and-System-Types/01-Prompt-Engineering/01-Prompt-Engineering.md
06-AI-Systems/01-Methods-and-System-Types/02-RAG/01-Retrieval-Augmented-Generation.md
06-AI-Systems/01-Methods-and-System-Types/03-Agents/01-AI-Agents.md
06-AI-Systems/01-Methods-and-System-Types/04-LLM-Applications/01-LLM-Applications.md
06-AI-Systems/01-Methods-and-System-Types/05-Search-Ranking-and-Recommendations/01-Search-Ranking-and-Recommendations.md
06-AI-Systems/02-System-Concepts-and-Workflow/01-System-Design-and-Evaluation.md
```

### MLOPS topic grouping

```text
07-MLOps-Deployment/01-MLOps-LLMOps-and-Production.md
07-MLOps-Deployment/01-Responsible-AI-and-Governance/01-Responsible-AI-and-Governance.md
```
