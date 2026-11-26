# Machine Learning

*Last updated: 27 November 2026 · Learning types, worked algorithms and shared ML concepts through section 18. Short explanations, editable calculations and small diagrams.*

All examples use dummy teaching data. Calculations stay in editable text and tables. Small diagrams show a shape, relationship or architecture. When an example gives starting parameters or forecasts, they explain a step; they do not claim to be a fully trained model.

**Contents**

- [01 · What is machine learning?](#ml-01)
- [02 · Where ML fits](#ml-02)
- [03 · The words we use](#ml-03)
- [04 · Types of machine learning](#ml-04)
    - [4.1 · Supervised learning](#ml-05)
        - [4.1.1 · Regression](#ml-05-1)
            - [4.1.1.1 · Linear models](#ml-05-2)
                - [4.1.1.1.1 · Simple linear regression](#ml-slr)
                - [4.1.1.1.2 · Multiple linear regression](#ml-mlr)
                - [4.1.1.1.3 · Polynomial regression](#ml-polynomial)
                - [4.1.1.1.4 · Ridge regression](#ml-ridge)
                - [4.1.1.1.5 · Lasso regression](#ml-lasso)
                - [4.1.1.1.6 · Elastic Net](#ml-elastic-net)
                - [4.1.1.1.7 · Bayesian linear regression](#ml-bayesian)
                - [4.1.1.1.8 · Quantile regression](#ml-quantile)
                - [4.1.1.1.9 · Poisson regression](#ml-poisson)
                - [4.1.1.1.10 · Huber regression](#ml-huber)
                - [4.1.1.1.11 · Compare the models and read model output](#ml-linear-comparison)
            - [4.1.1.2 · Tree-based regression models](#ml-tree-models)
                - [4.1.1.2.1 · Decision Tree Regressor](#ml-decision-tree)
                    - [Regression criteria, Gini, entropy, and information gain](#tree-split-criteria)
                    - [Worked split calculations](#tree-rent-data)
                - [4.1.1.2.2 · Random Forest Regressor](#ml-random-forest)
                - [4.1.1.2.3 · Extra Trees Regressor](#ml-extra-trees)
                - [4.1.1.2.4 · Gradient Boosting Regressor](#ml-gradient-boosting)
                - [4.1.1.2.5 · XGBoost Regressor](#ml-xgboost)
                - [4.1.1.2.6 · LightGBM Regressor](#ml-lightgbm)
                - [4.1.1.2.7 · CatBoost Regressor](#ml-catboost)
                - [4.1.1.2.8 · Histogram Gradient Boosting Regressor](#ml-hist-gradient-boosting)
                - [4.1.1.2.9 · Compare tree models and check real-world behavior](#ml-tree-comparison)
            - [4.1.1.3 · Support Vector Regression](#ml-svr)
                - [4.1.1.3.1 · Linear SVR](#ml-linear-svr)
                - [4.1.1.3.2 · Polynomial SVR](#ml-polynomial-svr)
                - [4.1.1.3.3 · RBF SVR](#ml-rbf-svr)
                - [4.1.1.3.4 · Nu-SVR](#ml-nu-svr)
                - [4.1.1.3.5 · Compare SVR variants and check the fit](#ml-svr-comparison)
            - [4.1.1.4 · Nearest-neighbor regression models](#ml-neighbors)
                - [4.1.1.4.1 · K-Nearest Neighbors Regressor](#ml-knn-regressor)
                - [4.1.1.4.2 · Locally Weighted Regression](#ml-local-regression)
                - [4.1.1.4.3 · Compare local methods](#ml-neighbor-comparison)
            - [4.1.1.5 · Ensemble regression methods](#ml-ensembles)
                - [4.1.1.5.1 · Voting Regressor](#ml-voting)
                - [4.1.1.5.2 · Bagging Regressor](#ml-bagging)
                - [4.1.1.5.3 · Stacking Regressor](#ml-stacking)
                - [4.1.1.5.4 · Blending](#ml-blending)
                - [4.1.1.5.5 · Choose and evaluate an ensemble](#ml-ensemble-comparison)
            - [4.1.1.6 · Specialized regression models](#ml-specialized)
                - [4.1.1.6.1 · Gaussian Process Regression](#ml-gaussian-process)
                - [4.1.1.6.2 · Isotonic Regression](#ml-isotonic)
                - [4.1.1.6.3 · Match the model to the requirement](#ml-specialized-comparison)
            - [4.1.1.7 · Neural networks for regression](#ml-neural-regression)
                - [4.1.1.7.1 · MLP Regressor — forward pass, loss, and learning](#ml-mlp-regressor)
                - [4.1.1.7.2 · Match the regression output and loss to the target](#ml-regression-heads)
                - [4.1.1.7.3 · Sequence and spatial regression networks](#ml-sequence-regression)
                - [4.1.1.7.4 · Compare regression families on the real problem](#ml-regression-family-comparison)
        - [4.1.2 · Classification](#ml-classification)
            - [4.1.2.1 · Linear classifiers and discriminant analysis](#ml-class-linear)
                - [4.1.2.1.1 · Binary Logistic Regression](#ml-class-logistic)
                - [4.1.2.1.2 · Multiclass / Multinomial Logistic Regression](#ml-class-multinomial)
                - [4.1.2.1.3 · Linear Discriminant Analysis (LDA)](#ml-class-lda)
                - [4.1.2.1.4 · Quadratic Discriminant Analysis (QDA)](#ml-class-qda)
                - [4.1.2.1.5 · Perceptron](#ml-class-perceptron)
                - [4.1.2.1.6 · Compare these classifiers](#ml-class-linear-comparison)
            - [4.1.2.2 · Tree-based classification models](#ml-class-trees)
                - [4.1.2.2.1 · Decision Tree Classifier](#ml-class-decision-tree)
                - [4.1.2.2.2 · Random Forest Classifier](#ml-class-random-forest)
                - [4.1.2.2.3 · Extra Trees Classifier](#ml-class-extra-trees)
                - [4.1.2.2.4 · Gradient Boosting Classifier](#ml-class-gradient-boosting)
                - [4.1.2.2.5 · XGBoost Classifier](#ml-class-xgboost)
                - [4.1.2.2.6 · LightGBM Classifier](#ml-class-lightgbm)
                - [4.1.2.2.7 · CatBoost Classifier](#ml-class-catboost)
                - [4.1.2.2.8 · Histogram Gradient Boosting Classifier](#ml-class-hist-gradient)
                - [4.1.2.2.9 · Compare tree classifiers](#ml-class-tree-comparison)
            - [4.1.2.3 · Support vector classifiers](#ml-class-svm)
                - [4.1.2.3.1 · Linear SVM Classifier](#ml-class-linear-svc)
                - [4.1.2.3.2 · Polynomial SVM Classifier](#ml-class-polynomial-svc)
                - [4.1.2.3.3 · RBF SVM Classifier](#ml-class-rbf-svc)
                - [4.1.2.3.4 · Nu-SVM Classifier](#ml-class-nu-svc)
                - [4.1.2.3.5 · One-vs-Rest and One-vs-One](#ml-class-ovr-ovo)
            - [4.1.2.4 · Nearest-neighbor classifiers](#ml-class-neighbors)
                - [4.1.2.4.1 · K-Nearest Neighbors Classifier](#ml-class-knn)
            - [4.1.2.5 · Ensemble classification methods](#ml-class-ensembles)
                - [4.1.2.5.1 · Voting Classifier](#ml-class-voting)
                - [4.1.2.5.2 · Bagging Classifier](#ml-class-bagging)
                - [4.1.2.5.3 · AdaBoost Classifier](#ml-class-adaboost)
                - [4.1.2.5.4 · Stacking Classifier](#ml-class-stacking)
                - [4.1.2.5.5 · Blending](#ml-class-blending)
                - [4.1.2.5.6 · Compare ensemble methods](#ml-class-ensemble-comparison)
            - [4.1.2.6 · Probabilistic classification models](#ml-class-probabilistic)
                - [4.1.2.6.1 · Gaussian Naive Bayes](#ml-class-gaussian-nb)
                - [4.1.2.6.2 · Multinomial Naive Bayes](#ml-class-multinomial-nb)
                - [4.1.2.6.3 · Bernoulli Naive Bayes](#ml-class-bernoulli-nb)
                - [4.1.2.6.4 · Bayesian Networks](#ml-class-bayesian-network)
            - [4.1.2.7 · Specialized classification settings](#ml-class-specialized)
                - [4.1.2.7.1 · Multi-Label Classification](#ml-class-multilabel)
                - [4.1.2.7.2 · Multi-Output Classification](#ml-class-multioutput)
                - [4.1.2.7.3 · Ordinal Classification](#ml-class-ordinal)
                - [4.1.2.7.4 · One-Class Classification / Novelty Detection](#ml-class-one-class)
            - [4.1.2.8 · Neural networks for classification](#ml-class-neural)
                - [4.1.2.8.1 · MLP / Feed-Forward Classifier](#ml-class-mlp)
                - [4.1.2.8.2 · Recurrent Classifier](#ml-class-recurrent)
                - [4.1.2.8.3 · Match architecture to data](#ml-class-neural-architectures)
            - [4.1.2.9 · Classification evaluation and model choice](#ml-class-evaluation)
    - [4.2 · Unsupervised learning](#ml-unsupervised)
        - [4.2.1 · Clustering](#ml-unsup-clustering)
            - [4.2.1.1 · K-Means](#ml-unsup-kmeans)
                - [Distances, scaling and compatible methods](#ml-unsup-distance-choices)
                - [K-Means++ initialization](#ml-unsup-kmeans-plusplus)
                - [Choosing K: elbow, silhouette and stability](#ml-unsup-select-k)
            - [4.2.1.2 · K-Medoids](#ml-unsup-kmedoids)
            - [4.2.1.3 · K-Modes and mixed-feature grouping](#ml-unsup-kmodes)
            - [4.2.1.4 · Agglomerative clustering and dendrograms](#ml-unsup-agglomerative)
            - [4.2.1.5 · Divisive clustering](#ml-unsup-divisive)
            - [4.2.1.6 · DBSCAN](#ml-unsup-dbscan)
            - [4.2.1.7 · OPTICS](#ml-unsup-optics)
            - [4.2.1.8 · HDBSCAN](#ml-unsup-hdbscan)
            - [4.2.1.9 · Gaussian Mixture Models and Expectation-Maximization](#ml-unsup-gmm)
            - [4.2.1.10 · Spectral clustering](#ml-unsup-spectral)
            - [4.2.1.11 · Mean Shift](#ml-unsup-mean-shift)
            - [4.2.1.12 · Mini-Batch K-Means, BIRCH and Affinity Propagation](#ml-unsup-scalable-clustering)
            - [4.2.1.13 · Clustering evaluation and choosing a method](#ml-unsup-cluster-evaluation)
                - [Silhouette: full calculation and interpretation](#ml-unsup-silhouette-worked)
        - [4.2.2 · Anomaly detection](#ml-unsup-anomalies)
            - [4.2.2.1 · Statistical methods: Z-score, IQR and MAD](#ml-unsup-statistical-anomalies)
            - [4.2.2.2 · Distance-based anomaly detection](#ml-unsup-distance-anomalies)
            - [4.2.2.3 · Local Outlier Factor (LOF)](#ml-unsup-lof)
            - [4.2.2.4 · Isolation Forest](#ml-unsup-isolation)
            - [4.2.2.5 · One-Class SVM](#ml-unsup-one-class-svm)
            - [4.2.2.6 · Autoencoders for anomaly detection](#ml-unsup-autoencoder-anomalies)
            - [4.2.2.7 · Evaluate and compare anomaly detectors](#ml-unsup-anomaly-evaluation)
        - [4.2.3 · Association rules and market-basket analysis](#ml-unsup-association)
            - [4.2.3.1 · Read transactions and count itemsets](#ml-unsup-itemsets)
            - [4.2.3.2 · Apriori](#ml-unsup-apriori)
            - [4.2.3.3 · FP-Growth](#ml-unsup-fp-growth)
            - [4.2.3.4 · Support, confidence, lift and rule evaluation](#ml-unsup-rule-metrics)
        - [4.2.4 · Dimensionality reduction](#ml-unsup-dimensions)
            - [4.2.4.1 · Principal Component Analysis (PCA)](#ml-unsup-pca)
            - [4.2.4.2 · Truncated SVD and latent semantic analysis](#ml-unsup-svd)
            - [4.2.4.3 · Nonnegative Matrix Factorization (NMF)](#ml-unsup-nmf)
            - [4.2.4.4 · Independent Component Analysis (ICA)](#ml-unsup-ica)
            - [4.2.4.5 · t-SNE](#ml-unsup-tsne)
            - [4.2.4.6 · UMAP](#ml-unsup-umap)
            - [4.2.4.7 · Where LDA belongs](#ml-unsup-lda-boundary)
            - [4.2.4.8 · Autoencoder embeddings and reduction evaluation](#ml-unsup-dimension-evaluation)
        - [4.2.5 · Put an unsupervised method into a useful workflow](#ml-unsup-full-flow)
    - [4.3 · Self-supervised learning](#ml-self-supervised)
        - [4.3.1 · Create a learning task from the available data](#ml-self-supervised-objectives)
        - [4.3.2 · Main objectives and model examples](#ml-self-supervised-models)
        - [4.3.3 · One contrastive example and how to evaluate it](#ml-self-supervised-contrastive-example)
    - [4.4 · Semi-supervised learning](#ml-semi-supervised)
        - [4.4.1 · Keep labeled, unlabeled and evaluation data separate](#ml-semi-supervised-setup)
        - [4.4.2 · Main methods](#ml-semi-supervised-methods)
        - [4.4.3 · One self-training round](#ml-semi-supervised-example)
        - [4.4.4 · Weak supervision and a limited-label check](#ml-semi-supervised-weak)
    - [4.5 · Reinforcement learning](#ml-reinforcement)
        - [4.5.1 · Agent, environment, policy, rewards and returns](#ml-rl-fundamentals)
        - [4.5.2 · Model-free methods](#ml-rl-model-free)
        - [4.5.3 · Model-based and multi-agent learning](#ml-rl-model-based)
        - [4.5.4 · Exploration, bandits and off-policy evaluation](#ml-rl-bandits)
        - [4.5.5 · RLHF, preference methods and policy evaluation](#ml-rl-human-feedback)

- [05 · End-to-end machine learning workflow](#ml-workflow)
    - [5.1 · Define the problem before choosing a model](#ml-workflow-problem)
    - [5.2 · Separate learning, choosing and checking](#ml-workflow-data-split)
    - [5.3 · Build a baseline](#ml-workflow-baseline)
    - [5.4 · Train and improve in a controlled way](#ml-workflow-build)
    - [5.5 · Look at where the errors happen](#ml-workflow-errors)
    - [5.6 · Save the complete prediction process](#ml-workflow-reproduce)
- [06 · Data preparation and feature engineering](#ml-data-preparation)
    - [6.1 · Check the raw data](#ml-data-quality)
    - [6.2 · Handle missing values](#ml-data-missing)
    - [6.3 · Convert categories into usable features](#ml-data-encoding)
    - [6.4 · Transform numeric features](#ml-data-transforms)
    - [6.5 · Create useful features](#ml-data-create-features)
    - [6.6 · Build date, lag and rolling features safely](#ml-data-time-features)
    - [6.7 · Feature selection and feature extraction](#ml-data-selection)
    - [6.8 · Put preparation steps in a safe order](#ml-data-preparation-order)
- [07 · Feature scaling](#ml-feature-scaling)
    - [7.1 · Scaling, normalization and transformation](#ml-scaling-terms)
    - [7.2 · Compare column scalers using one example](#ml-scaling-worked)
    - [7.3 · Choose a scaler](#ml-scaling-choose)
    - [7.4 · Normalize each row to unit length](#ml-scaling-row-normalization)
    - [7.5 · See how scaling changes a distance decision](#ml-scaling-distance)
    - [7.6 · Which models need attention to scale?](#ml-scaling-models)
    - [7.7 · Fit once on training; reuse correctly](#ml-scaling-safe-use)
- [08 · Generalization, bias–variance and model complexity](#ml-generalization)
    - [8.1 · Underfitting and overfitting](#ml-generalization-fit)
    - [8.2 · Bias and variance](#ml-generalization-bias-variance)
    - [8.3 · How the bias–variance trade-off affects error](#ml-generalization-noise)
    - [8.4 · Learning curves: would more data help?](#ml-generalization-learning-curves)
    - [8.5 · Validation curves: how much complexity?](#ml-generalization-validation-curves)
    - [8.6 · Control model complexity](#ml-generalization-controls)
    - [8.7 · Early stopping](#ml-generalization-early-stopping)
    - [8.8 · Decide what to change next](#ml-generalization-diagnosis)
- [09 · Model training and optimization](#ml-training)
    - [9.1 · Parameters, hyperparameters, loss and cost](#ml-training-terms)
    - [9.2 · Choose a loss for the target](#ml-training-losses)
    - [9.3 · Gradient descent: change parameters in a useful direction](#ml-training-gradient)
    - [9.4 · OLS, solvers and gradient descent](#ml-training-solvers)
    - [9.5 · Batches, epochs, convergence and debugging](#ml-training-checks)
- [10 · Data splitting and cross-validation](#ml-validation)
    - [10.1 · Choose the right split](#ml-validation-choose)
    - [10.2 · K-fold cross-validation](#ml-validation-kfold)
    - [10.3 · Other cross-validation methods](#ml-validation-variants)
    - [10.4 · Time-based validation](#ml-validation-time)
    - [10.5 · Nested cross-validation and final fitting](#ml-validation-nested)
- [11 · Data leakage and safe pipelines](#ml-leakage-pipelines)
    - [11.1 · Common leakage paths](#ml-leakage-types)
    - [11.2 · Fit and transform are different](#ml-pipeline-process)
    - [11.3 · Label quality and selection bias](#ml-leakage-labels)
    - [11.4 · Check the whole pipeline](#ml-pipeline-checks)
- [12 · Model selection and hyperparameter tuning](#ml-tuning)
    - [12.1 · Start with a fair comparison](#ml-tuning-start)
    - [12.2 · Search methods](#ml-tuning-methods)
    - [12.3 · Read a tuning result](#ml-tuning-worked)
    - [12.4 · Avoid tuning to noise](#ml-tuning-limits)
- [13 · Imbalanced data and decision costs](#ml-imbalance)
    - [13.1 · Accuracy can hide complete failure](#ml-imbalance-problem)
    - [13.2 · Methods and their limits](#ml-imbalance-methods)
    - [13.3 · Choose a threshold using the cost of mistakes](#ml-imbalance-threshold)
    - [13.4 · Review capacity, ranking and probability shifts](#ml-imbalance-capacity)
- [14 · Model evaluation: metrics and diagnostics](#ml-evaluation)
    - [14.1 · Match the measure to the decision](#ml-evaluation-choose)
    - [14.2 · Regression: use one worked table](#ml-evaluation-regression)
    - [14.3 · R², adjusted R² and explained variance](#ml-evaluation-r2)
    - [14.4 · Residual and Q–Q plots](#ml-evaluation-residuals)
    - [14.5 · Classification: one dataset, several questions](#ml-evaluation-classification)
    - [14.6 · ROC-AUC, PR curves and review budgets](#ml-evaluation-ranking)
    - [14.7 · Log loss, Brier score and calibration](#ml-evaluation-probabilities)
    - [14.8 · Kappa, MCC, multiclass and multilabel evaluation](#ml-evaluation-class-variants)
    - [14.9 · Clustering, anomaly and association evaluation](#ml-evaluation-unsupervised)
    - [14.10 · Forecasting, ranking and several outputs](#ml-evaluation-forecast-ranking)
- [15 · Uncertainty and fair model comparisons](#ml-uncertainty)
    - [15.1 · Different kinds of uncertainty](#ml-uncertainty-kinds)
    - [15.2 · Compare models on the same cases](#ml-uncertainty-compare)
    - [15.3 · Bootstrap and paired testing](#ml-uncertainty-bootstrap)
    - [15.4 · Split conformal prediction](#ml-uncertainty-conformal)
    - [15.5 · Report coverage and useful precision together](#ml-uncertainty-report)
- [16 · Model interpretation and explanations](#ml-interpretability)
    - [16.1 · Global and local explanations](#ml-interpretability-levels)
    - [16.2 · Coefficients and built-in feature importance](#ml-interpretability-simple)
    - [16.3 · Permutation importance](#ml-interpretability-permutation)
    - [16.4 · PDP, ICE and ALE](#ml-interpretability-curves)
    - [16.5 · SHAP, LIME and counterfactual explanations](#ml-interpretability-local)
- [17 · Real-world reliability and monitoring](#ml-reliability)
    - [17.1 · Error slices and subgroup checks](#ml-reliability-slices)
    - [17.2 · Data drift, concept drift and out-of-distribution inputs](#ml-reliability-shift)
    - [17.3 · Monitoring, abstention and feedback](#ml-reliability-actions)
    - [17.4 · Fairness, privacy and robustness](#ml-reliability-fairness)
    - [17.5 · Offline-to-online evaluation](#ml-reliability-online)
- [18 · Related learning settings, forecasting and advanced topics](#ml-related-advanced)
    - [18.1 · Batch, online and active learning](#ml-related-settings)
    - [18.2 · Transfer, multi-task, few-shot and meta-learning](#ml-related-transfer)
    - [18.3 · Continual and federated learning](#ml-related-continual-federated)
    - [18.4 · Forecasting and temporal ML](#ml-forecast-workflow)
    - [18.5 · Multi-step, grouped and irregular forecasts](#ml-forecast-strategies)
    - [18.6 · Graph learning and structured data](#ml-advanced-graph)
    - [18.7 · Prediction, causal inference and decision-making](#ml-advanced-causal)
    - [18.8 · Other important model settings and mathematical ideas](#ml-advanced-other-models)
    - [18.9 · AutoML, quantum ML and research replication](#ml-advanced-automl-quantum)
    - [18.10 · Use this chapter for learning and revision](#ml-chapter-reading-map)

<a id="ml-01"></a>
## 01 · What is machine learning?

**Machine learning learns patterns from data and uses them to make predictions or decisions on new examples.**

A rental website records floor area and actual rent. A model learns their relationship, then estimates rent for a new listing.

**Algorithm** = learning method. **Model** = the fitted rule used after training.

<span style="color:#c77828">A useful prediction does not prove cause and effect. A location may predict rent without showing what would happen if we changed that location.</span>

<a id="ml-02"></a>
## 02 · Where ML fits

![AI contains machine learning, which contains deep learning; data science overlaps through statistics, experiments, data analysis, and communication.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/004-ai-ml-dl-and-data-science.png)

| Field | What it does |
| --- | --- |
| **Artificial intelligence** | Builds systems that reason, plan, predict, or act. |
| **Machine learning** | Learns patterns or decisions from data and experience. |
| **Deep learning** | Uses deep neural networks to learn representations and predictions. |
| **Data science** | Uses data to answer questions and support decisions; includes statistics, exploration, experiments, and communication. |

**AI ⊃ ML ⊃ DL.** Data science overlaps with these fields. Use a fixed rule when a clear rule solves the problem; use ML when examples can teach a useful rule.

<a id="ml-03"></a>
## 03 · The words we use

| Term | In a rental prediction problem |
| --- | --- |
| **Observation** | One rental listing. |
| **Feature / independent variable** | A measured characteristic used for prediction: area, bedrooms, location. |
| **Target / dependent variable** | The outcome we estimate: actual monthly rent. In supervised training, its recorded value is the label. |
| **Prediction** | The model's estimated rent. |
| **Parameter** | A value learned during training, such as a slope. |
| **Hyperparameter** | A setting chosen using validation, such as maximum tree depth. |

$$
\hat y=f_{\theta}(\mathbf{x})
$$

$\mathbf{x}$ = feature values; $\theta$ = learned parameters; $f$ = model function; $\hat y$ = predicted target. A hat marks a prediction.

**“Independent variable” does not mean the features must be statistically independent.** Before training, decide the target, what one row represents, when the prediction is made and what decision it supports.

<a id="ml-04"></a>
## 04 · Types of machine learning

The learning type tells us **what feedback the model gets during training**.

![Handwritten learning-types tree: supervised uses known answers; unsupervised finds structure without supplied labels; self-supervised creates targets from data; semi-supervised combines few labels with many unlabeled examples; reinforcement learning uses actions and rewards over time.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/123-ml-learning-types-handwritten.png)

<span style="color:#987328">These approaches can overlap. Self-supervised learning is often grouped under unsupervised learning; a single system can combine several approaches.</span>

The architecture is a different choice: the same CNN can learn from labeled photos or from a self-supervised task.

**Learning-type index:** [4.1 Supervised](#ml-05) → [4.2 Unsupervised](#ml-unsupervised) → [4.3 Self-supervised](#ml-self-supervised) → [4.4 Semi-supervised](#ml-semi-supervised) → [4.5 Reinforcement learning](#ml-reinforcement).

<a id="ml-05"></a>
### 4.1 · Supervised learning

**Supervised learning uses examples with known answers to learn a relationship between features and a target. After training, the model uses new feature values to predict an answer.**

Training uses **features + observed targets**. For prediction, give **new features to the fitted model**.

| Target | Learning problem | Courier example |
| --- | --- | --- |
| Numerical amount | **Regression** | How many minutes will delivery take? |
| Category | **Classification** | Will delivery be late or on time? |

<a id="ml-05-1"></a>
#### 4.1.1 · Regression

**Regression predicts a numerical target, such as rent, sales or delivery time, from one or more features.** Start with linear models, then move to trees and the other regression families.

<a id="ml-05-2"></a>
##### 4.1.1.1 · Linear models

A linear model combines features using learned coefficients. In ordinary linear regression, this predicts the mean of the dependent variable:

$$
\hat y=b+w_1x_1+\cdots+w_px_p
$$

$b$ = intercept; $x_j$ = feature $j$; $w_j$ = its coefficient; $p$ = feature terms.

**Linear means linear in the coefficients we learn.** Adding polynomial features can make the graph curve. Other variants change the penalty, the target being estimated or the link function. Their training costs and assumptions can therefore differ. [Linear-model reference](https://scikit-learn.org/stable/modules/linear_model.html).

<a id="ml-slr"></a>
###### 4.1.1.1.1 · Simple linear regression

**Simple linear regression uses one independent variable (feature) to predict the mean of a numerical dependent variable (target). It fits a straight line to show how the predicted target changes with that feature.**

<a id="slr-line"></a>
**1 · Read the data and decide what to predict**

| Completed ride | Distance $x$ (km) | Actual delivery time $y$ (min) |
| --- | --- | --- |
| A | 2 | 15 |
| B | 4 | 19 |
| C | 6 | 26 |

Predict time for a **new 5 km delivery**. Fit the line using only A–C; the new delivery's outcome is unknown during fitting.

**The line and its symbols**

$$
\hat y_i=b+mx_i
$$

| Symbol | Meaning | Unit |
| --- | --- | --- |
| $x_i$ | Distance for delivery $i$; independent variable | km |
| $y_i$, $\hat y_i$ | Actual time, predicted time; dependent variable and its estimate | minutes |
| $b$ | Fitted intercept: prediction at zero distance | minutes |
| $m$ | Fitted slope: prediction change per extra kilometre | minutes/km |

![Changing the intercept shifts a line; changing the slope tilts it.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/01-Learning-Types/01-Supervised-Learning/284-linear-regression-slope-and-intercept.png)

<details>
<summary>Population relationship, error, and fitted residual</summary>

$$
y_i=\beta_0+\beta_1x_i+\varepsilon_i
$$

$\beta_0,\beta_1$: population coefficients. $\varepsilon_i$: unobserved error. Fitted $b,m$ estimate the coefficients. An observed residual estimates the error; it is not the true error itself.

</details>

<a id="slr-training"></a>
**2 · Choose how to measure prediction error**

**Residual → one-row loss → total or average cost.**

$$
e_i=y_i-\hat y_i,\qquad L_i=e_i^2,
\qquad \mathrm{SSE}=\sum_i e_i^2,
\qquad \mathrm{MSE}=\frac{\mathrm{SSE}}n
$$

Squaring stops positive and negative residuals from cancelling each other. It also gives larger errors more weight. $n$ is the number of training rows. **Ordinary least squares (OLS) finds the coefficients with the smallest SSE.** With the same $n$, minimizing MSE gives the same line.

**3 · Find the OLS slope and intercept**

$$
m=\frac{\sum_i(x_i-\bar x)(y_i-\bar y)}{\sum_i(x_i-\bar x)^2},
\qquad b=\bar y-m\bar x
$$

A bar marks a mean. Here, $\bar x=4$ km and $\bar y=20$ min.

| Ride | $x-\bar x$ | $y-\bar y$ | Paired product | Squared distance deviation | Squared time deviation |
| --- | --- | --- | --- | --- | --- |
| A | −2 | −5 | 10 | 4 | 25 |
| B | 0 | −1 | 0 | 0 | 1 |
| C | 2 | 6 | 12 | 4 | 36 |
| **Sum** | 0 | 0 | **22** | **8** | **62** |

$$
m=22/8=2.75\text{ min/km},\qquad b=20-2.75(4)=9\text{ min}
$$

**Final line: predicted time = 9 + 2.75 × distance.** The fitted slope comes from joint distance–time variation divided by distance variation.

**4 · Calculate predictions and errors for the training rows**

| Distance | Actual time | Predicted time | Residual: actual − predicted | Squared loss |
| --- | --- | --- | --- | --- |
| 2 km | 15 min | 9 + 2.75(2) = 14.5 | +0.5 | 0.25 |
| 4 km | 19 min | 20 | −1 | 1 |
| 6 km | 26 min | 25.5 | +0.5 | 0.25 |
| **Total / cost** | | | | **SSE = 1.5; MSE = 1.5/3 = 0.5 min²** |

<img src="../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/221-simple-linear-regression-fit-small.png" alt="Delivery observations, fitted OLS line, vertical residuals and the new five kilometre prediction." width="100%" style="display:block; width:100%; height:auto; max-height:none; --vditor-image-max-height:none;">


<a id="slr-interpretation"></a>
**5 · Predict a new ride and interpret the equation**

| New feature | Use the fixed fitted line | Prediction |
| --- | --- | --- |
| Distance = 5 km | 9 + 2.75(5) | **22.75 min** |
| Distance 4 → 5 km | 20 → 22.75 min | **+2.75 min**; same model |
| Distance = 0 km | 9 + 2.75(0) | 9 min; outside the 2–6 km training range |

Prediction substitutes the new distance into the learned line. It does not refit the slope.

| Change | Effect on prediction |
| --- | --- |
| Feature changes; model fixed | $\Delta\hat y=m\Delta x$ |
| Slope changes; feature fixed | $\Delta\hat y=x\Delta m$ |
| Intercept changes | $\Delta\hat y=\Delta b$; shift every prediction equally |
| Feature equals zero | Prediction equals $b$; meaningful only if that reference value is sensible |

$\Delta$ means change. **Interpolation** means predicting within the observed feature range. **Extrapolation** means predicting outside it, where the same trend may not hold. Changing a feature gives another case; changing a coefficient changes the model. A predicted relationship alone does not show cause and effect.

<a id="slr-optimization"></a>
**6 · Find the same fit using gradient descent**

**OLS is the objective; a solver is how we reach its minimum.**

| Route | Process | Useful when |
| --- | --- | --- |
| Direct least squares | Stable matrix calculations, commonly QR/SVD | Small or moderate problems |
| Gradient descent | Repeat prediction → gradient → parameter update | Large datasets or iterative/streaming fitting |

<details>
<summary>Gradient equations and learning-rate checks</summary>

The general equations below use the original distance $x$ and intercept $b$. The numerical trace afterwards centers distance to simplify the updates.

$$
J=\frac1{2n}\sum_i(\hat y_i-y_i)^2
$$

$$
\frac{\partial J}{\partial b}=\frac1n\sum_i(\hat y_i-y_i),
\qquad
\frac{\partial J}{\partial m}=\frac1n\sum_i(\hat y_i-y_i)x_i
$$

$$
b_{\mathrm{new}}=b_{\mathrm{old}}-\alpha\frac{\partial J}{\partial b},
\qquad
m_{\mathrm{new}}=m_{\mathrm{old}}-\alpha\frac{\partial J}{\partial m}
$$

$\alpha$ is the learning rate. Calculate both gradients using the **old coefficients**, then update both coefficients. A very large step can overshoot the minimum. Half-MSE makes the derivatives simpler; it changes their scale, but not the best-fit line. Choose the learning rate for the cost and feature scale used.

</details>

**One complete update, then repeat**

Center distance: $u=x-4=(-2,0,2)$; write $\hat y=a+mu$. Here $a$ predicts time at **4 km**; recover the original intercept using $b=a-4m$.

| Operation | Calculation from starting $a=0,m=0$ | Result |
| --- | --- | --- |
| Predictions | $a+mu$ for three rides | (0, 0, 0) |
| Prediction − actual errors | (0−15, 0−19, 0−26) | (−15, −19, −26) |
| Intercept gradient | Mean error = (−15−19−26)/3 | −20 |
| Slope gradient | Mean error × centered distance = [30+0−52]/3 | −22/3 |
| Update $a$, learning rate 0.2 | 0 − 0.2(−20) | **4** |
| Update $m$, same old gradients | 0 − 0.2(−22/3) | **1.466667** |
| Repeat | Recompute predictions and both gradients | Move toward smaller half-MSE |

| Updates | Centered intercept $a$ | Slope $m$ | Original intercept $b$ | Half-MSE $J$ |
| --- | --- | --- | --- | --- |
| 0 | 0.000000 | 0.000000 | 0.000000 | 210.333333 |
| 1 | 4.000000 | 1.466667 | -1.866667 | 130.445926 |
| 2 | 7.200000 | 2.151111 | -1.404444 | 82.648224 |
| 5 | 13.446400 | 2.689135 | 2.689859 | 21.729776 |
| 20 | 19.769416 | 2.749999 | 8.769418 | 0.276585 |
| 100 | 20.000000 | 2.750000 | 9.000000 | 0.250000 |

Stop at a small gradient/cost change or the iteration limit. Here the updates converge to **$b=9,m=2.75$**, matching direct OLS. Half-MSE = 0.25 and MSE = 0.5 describe the same minimum. With this centered setup, rate 0.8 diverges; a larger rate is not automatically faster.

Use stable library solvers; explicitly inverting a matrix is unnecessary and can be fragile.

<a id="slr-assumptions"></a>
**7 · Check the relationship and the assumptions**

| Assumption | Meaning | Check / possible response |
| --- | --- | --- |
| **Linearity** | The conditional mean follows the modeled straight-line relationship. | Residual curve → investigate missing structure or transformations. |
| **Independence of errors** | Different observations have independent errors under the usual analysis. | Collection design, residuals over time, autocorrelation; repeated people/sites may need grouped methods. |
| **Exogeneity** | Mean error is zero at each feature value. | Investigate omitted causes, measurement issues, and collection design. A residual plot cannot prove it. |
| **Homoscedasticity** | Error variance is constant. | Residual funnel → consider suitable transformations, weighting, or robust standard errors. |
| **Normality of errors** | Normal errors support exact small-sample OLS tests and intervals. | Residual Q–Q plot. Features and target need not themselves be normal. |
| **Full rank / no perfect multicollinearity** | No feature column is an exact combination of others. | Check rank and redundant columns. With one feature and an intercept, distance must vary. |

![Illustrative residual plots: a centered cloud, a missed curve, and a widening funnel; axes show predicted delivery time and actual-minus-predicted time.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/128-slr-residual-diagnostics.png)

*These larger simulated datasets illustrate patterns; they are not diagnostics established from the three teaching rides.*

**We can calculate the OLS line without normal errors or equal error variance.** These assumptions matter for particular statistical tests, intervals and claims about OLS being optimal. A tidy residual plot alone cannot confirm all assumptions.

<a id="slr-evaluation"></a>
**8 · Measure errors and describe uncertainty**

| Measure | What it tells us |
| --- | --- |
| **MAE** | Average absolute error; target units |
| **RMSE** | Root mean squared error; target units; more weight on large errors |
| **R²** | Squared-error improvement over the observed-mean baseline |
| **Adjusted R²** | Adjusts for predictor count; extra predictors must reduce error enough |

$$
\mathrm{SST}=\sum_i(y_i-\bar y)^2,\qquad
R^2=1-\frac{\mathrm{SSE}}{\mathrm{SST}},\qquad
\bar R^2=1-(1-R^2)\frac{n-1}{n-p-1}
$$

SST: total squared target variation. $p$: predictor count excluding the intercept; adjusted R² requires $n>p+1$.

| Training-fit measure | Calculation | Result |
| --- | --- | --- |
| MAE | (0.5 + 1 + 0.5)/3 | 0.666667 min |
| RMSE | $\sqrt{1.5/3}$ | 0.707107 min |
| R² | 1 − 1.5/62 | 0.975806: about 97.6% of training target variation explained |
| Adjusted R² | 1 − (1 − R²)(3−1)/(3−1−1) | 0.951613 |

**These are training scores, not unseen-data performance.** After freezing the line, suppose a separate 5 km test ride actually takes 24 min: prediction = 22.75; residual = 1.25; absolute error = 1.25 min. One case cannot establish performance on new data; aggregate errors over a representative test set.

For unpenalized OLS with an intercept, adding predictors cannot lower training R² when the rows stay the same. **R² describes explained variation; it is not accuracy or a promise of good predictions on new data.** Adjusted R² accounts for predictor count, but neither measure replaces validation.

- **Mean-response confidence interval:** uncertainty in the average response at a feature value.
- **Individual prediction interval:** also includes a new observation's noise; usually wider.

Use representative held-out data and check errors across relevant groups.

<a id="slr-practical"></a>
**9 · Decide whether this simple model is suitable**

| Useful properties | Limits and checks |
| --- | --- |
| Fast fitting, readable coefficients, useful baseline | A plain line misses curves and interactions; extrapolation may fail. |
| Easy to inspect predictions and residuals | Unusual observations can pull the fit. With several features, correlation can destabilize coefficients. |

**Leverage** describes a row with unusual feature values. **Influence** describes how much a row changes the fitted model. Check residuals and **Cook’s distance** to find rows worth investigating. A flagged row is not automatically wrong and should not be deleted without a reason.


<a id="ml-mlr"></a>
###### 4.1.1.1.2 · Multiple linear regression

**Multiple linear regression uses two or more independent variables (features) to predict the mean of a numerical dependent variable (target). Each coefficient shows how the prediction changes when one feature increases by one unit and the other included features stay fixed.**

**1 · Read the features and the target**

estimate monthly rent from area and bedroom count.

| Area $A$ (m²) | Bedrooms $B$ | Monthly rent $y$ (₹ thousands) |
| ---: | ---: | ---: |
| 50 | 1 | 23.5 |
| 70 | 1 | 28.5 |
| 50 | 3 | 29.5 |
| 70 | 3 | 34.5 |

$$
\hat y=b+w_AA+w_BB
\qquad
\boxed{\hat y=8+0.25A+3B}
$$

$b$ = intercept; $w_A$ = area coefficient; $w_B$ = bedroom coefficient. Rent is in ₹ thousands/month. These constructed rows fit exactly; real observations usually contain noise.

![The four homes lie on a fitted rent plane. Separate slices show the area slope at fixed bedrooms and the bedroom difference at fixed area.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/129-multiple-regression-plane-and-slopes.png)

**2 · Learn all coefficients together by reducing squared error**

Learn all coefficients by reducing **one cost across all homes**. Fitting a separate simple regression for each feature and adding the results does not generally give the multiple-regression fit.

$$
J=\frac1{2n}\sum_i\left[y_i-(b+w_AA_i+w_BB_i)\right]^2
$$

$n$ = training homes; $i$ = home index. Predictions, residuals, and squared-error fitting follow [simple regression](#slr-training); the feature matrix now has several columns.

<details>
<summary>Trace this fit and connect it to matrix notation</summary>

Means: $\bar A=60$, $\bar B=2$, $\bar y=29$. The centered area and bedroom columns have zero dot product in this specially balanced dataset, so their slopes simplify:

$$
w_A=\frac{55-5-5+55}{100+100+100+100}
=\frac{100}{400}=0.25
$$

$$
w_B=\frac{5.5+0.5+0.5+5.5}{1+1+1+1}
=\frac{12}{4}=3
$$

$$
b=29-0.25(60)-3(2)=8
$$

These separate ratios work here because the centered feature columns are orthogonal: their dot product is zero. With correlated features, we must solve for the coefficients together.

$$
\hat{\mathbf y}=Z\mathbf w,\qquad
J=\frac1{2n}\|\mathbf y-Z\mathbf w\|_2^2
$$

$$
\nabla J=\frac1nZ^\top(Z\mathbf w-\mathbf y)
\qquad
Z^\top Z\hat{\mathbf w}=Z^\top\mathbf y
$$

$Z$ has one row per home, an intercept column of ones, and feature columns; $\mathbf w=(b,w_A,w_B)^\top$; $\mathbf y$ is observed rent. Transpose is $\top$; $\|\cdot\|_2^2$ sums squared entries. The final expression is the normal equation. Use QR/SVD or another suitable solver, not a manually computed inverse.

</details>

**3 · Predict rent and change one feature at a time**

Start at **60 m², 2 bedrooms → ₹29,000/month**.

| Change | Calculation in ₹ thousands | Predicted monthly effect |
| --- | --- | --- |
| Area +1 m²; bedrooms fixed | $0.25(1)=0.25$ | **+₹250**; new rent ₹29,250. |
| Bedrooms +1; area fixed | $3(1)=3$ | **+₹3,000**; new rent ₹32,000. |
| Area +10 m² and bedrooms +1 | $0.25(10)+3(1)=5.5$ | **+₹5,500**; new rent ₹34,500. |
| Change only $w_A$: 0.25 → 1.25 | $60(1)=60$ | **+₹60,000**; new rent ₹89,000. |
| Change only $w_B$: 3 → 4 | $2(1)=2$ | **+₹2,000**; new rent ₹31,000. |
| Change only $b$: 8 → 9 | $\Delta b=1$ | **+₹1,000** for every home. |

With coefficients fixed:

$$
\Delta\hat y=w_A\Delta A+w_B\Delta B
$$

With features fixed:

$$
\Delta\hat y=A\Delta w_A+B\Delta w_B+\Delta b
$$

**A feature change describes another home; a coefficient change changes the model.** A one-unit coefficient change can be large because its meaning depends on units. At zero area and zero bedrooms, the intercept gives ₹8,000; that is not a realistic minimum rent.

Each slope describes an association while the other included features stay fixed. Adding a feature can change another coefficient, even its sign. Check that feature combinations are realistic and consider missing causes before interpreting a coefficient as an effect.

**4 · Check whether features carry the same information**

**Multicollinearity** means features carry overlapping information. Area in m² and ft² is perfectly redundant; area and bedroom count may only be strongly related.

![Across bootstrap refits, correlated features exchange coefficient weight while predictions at a familiar feature combination remain steadier.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/126-collinearity-coefficients-and-predictions.png)

*This is a separate simulated example of correlated features, not the four-home dataset.*

| What to check | Why / response |
| --- | --- |
| Redundant columns and matrix rank | Perfect redundancy prevents unique OLS coefficients. A library can still return one numerical solution. |
| Correlations, VIF, conditioning | Strong overlap inflates coefficient uncertainty. Pairwise correlations alone can miss a dependency involving several columns. |
| Coefficients across resamples | Unstable signs or sizes weaken individual-effect claims, even with acceptable predictions. |
| Domain meaning | Remove an exact duplicate, combine related measurements, or compare Ridge/Elastic Net. Scaling helps numerical conditioning; it does not remove collinearity. |

$$
\mathrm{VIF}_j=\frac1{1-R_j^2}
$$

$R_j^2$ is found by regressing feature $j$ on the other features, with an intercept. VIF shows how much this overlap increases the coefficient’s variance. Perfect dependence gives an unbounded VIF. Treat common cutoffs as clues to investigate, not fixed rules.

**5 · Check added features and the model assumptions**

| Addition | How to interpret it |
| --- | --- |
| Furnished indicator: 0 = no, 1 = yes | Its coefficient is the difference from an unfurnished home, other features fixed. With an intercept, leave one category as the reference. |
| Area × bedrooms interaction | The area slope can depend on bedrooms, and the bedroom difference can depend on area. |
| More predictors | More opportunities for leakage, overfitting, collinearity, and unsupported feature combinations; inspect residuals against relevant features. |

$$
\hat y=b+w_AA+w_BB+cAB
$$

$$
\text{Change per extra m²}=w_A+cB
\qquad
\text{Change per extra bedroom}=w_B+cA
$$

$c$ = interaction coefficient. Each change holds the other feature fixed. Add the interaction only when the problem and validation support it.

Use the same [OLS assumptions and checks](#slr-assumptions), now for the full feature set. Transformations and interactions are allowed when the equation stays linear in its coefficients. Normality concerns the errors, not every feature. Check new-data errors and [adjusted R²](#slr-evaluation), rather than training R² alone.

$$
\text{Residual degrees of freedom}=n-p-1
$$

$p$ is the number of predictor columns, excluding the intercept. This degrees-of-freedom formula assumes full rank and an intercept. With few degrees of freedom left, tests and intervals can be unreliable. Adding features does not fix missing causes or dependent observations.

**6 · Check predictions on data not used for training**

Keep the fitted preprocessing and model fixed. Predict cases not used for training and compare the predictions with actual targets. Check **MAE/RMSE in target units**, a mean/median baseline and costly mistakes. Use validation to choose settings; do not use test labels for fitting.

<a id="ml-polynomial"></a>
###### 4.1.1.1.3 · Polynomial regression

**Polynomial regression adds powers of features, such as distance², to fit a curved relationship. The graph can curve, but the equation is still linear in the coefficients we learn.**

**1 · Read the data and add powers of the feature**

Juice-stall training data:

| Daily spend (₹) | 100 | 200 | 300 | 400 | 500 |
| --- | --- | --- | --- | --- | --- |
| Sales (litres) | 4 | 9 | 16 | 25 | 36 |

Query: ₹600 spend; polynomial degree 2.

$$
\hat y=b+w_1s+w_2s^2
=1+0.02s+0.0001s^2
$$

$s$ = rupees spent per day; $\hat y$ = litres sold per day. **Degree** is the highest power: this is degree 2.

**2 · Fit the coefficients; predict a new spend**

Build the columns $[1,s,s^2]$ → fit coefficients together by least squares → validate the degree. At ₹600:

$$
\hat y=1+0.02(600)+0.0001(600^2)
=1+12+36=49\text{ litres/day}
$$

![A fitted quadratic follows the five observed juice-sales values; the ₹600 prediction extends beyond the observed spend range.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/01-Learning-Types/01-Supervised-Learning/204-lesson-juice-polynomial-sales.png)

**3 · Read how the predicted rate changes**

$$
\frac{d\hat y}{ds}=w_1+2w_2s
=0.02+0.0002s
$$

| Interpretation | Result |
| --- | --- |
| Local rate at ₹600 | $0.14$ litres per extra rupee, instantaneously. |
| Exact change from ₹600 to ₹601 | $0.02+0.0001(2\times600+1)=0.1401$ litres. |
| Increase only $w_1$ by $\Delta w_1$ | Prediction changes by $s\Delta w_1$, with other terms fixed. |
| Increase only $w_2$ by $\Delta w_2$ | Prediction changes by $s^2\Delta w_2$; its units differ from $w_1$. |

The derivative is the instantaneous rate, not always the exact change over a full unit. The intercept is predicted sales at zero spend, if that setting is supported.

**4 · Choose the degree and check the observed feature range**

| Choice / check | Practical consequence |
| --- | --- |
| Low-degree curve when residuals bend | Adds structure that a plain line misses. |
| Degree selected using validation | Higher degree can fit noise; lower training error is insufficient. |
| Training-fitted feature creation and scaling | Keep preprocessing inside each training fold; compare identical feature definitions. |
| Correlated powers / poor conditioning | Center or scale sensibly and consider regularization. |
| Predictions beyond observed spend | ₹600 is extrapolation; high-degree polynomials may grow sharply. |

The OLS inference assumptions concern the chosen polynomial mean function and its errors. A curved graph alone does not violate linearity in coefficients.

**5 · Check predictions on data not used for training**

Keep the fitted preprocessing and model fixed. Predict cases not used for training and compare the predictions with actual targets. Check **MAE/RMSE in target units**, a mean/median baseline and costly mistakes. Use validation to choose settings; do not use test labels for fitting.

<a id="ml-ridge"></a>
###### 4.1.1.1.4 · Ridge regression

**Ridge regression adds an L2 penalty—the sum of squared feature coefficients—to the squared-error cost. This makes the coefficients smaller and can reduce unstable predictions when features carry similar information. Coefficients usually stay nonzero.**

**1 · Read the shared data and choose a penalty**

<a id="ml-regularization"></a>
**Regularization: shared setup for Ridge, Lasso, and Elastic Net**

**Regularization adds a coefficient penalty to the training cost.** We allow some extra training error to keep coefficients from changing too much. This can make the model more stable and improve predictions on new data.

**Shared deliveries for Ridge, Lasso and Elastic Net**

| Training delivery | Distance $x$ (km) | Actual time $y$ (min) | Centered $u=x-3$ | Centered $v=y-15$ |
| --- | --- | --- | --- | --- |
| A | 2 | 12 | −1 | −3 |
| B | 3 | 15 | 0 | 0 |
| C | 4 | 18 | 1 | 3 |

Means: $\bar x=3$, $\bar y=15$. Query: **5 km**. Unpenalized OLS gives slope 3 and predicts **21 min**. These rows are distinct from the earlier three-ride example.

Center the values: $u_i=x_i-3$, $v_i=y_i-15$. Then:

$$
S_{uv}=\sum_i u_iv_i=6,\qquad
S_{uu}=\sum_i u_i^2=2
$$

Use this explicitly stated cost for all three calculations:

$$
J(m)=\frac12\sum_i(v_i-mu_i)^2
+\lambda_1|m|+\frac{\lambda_2}{2}m^2
$$

$\lambda_1,\lambda_2\ge0$ control L1 and L2 penalties; $|m|$ is absolute slope. The intercept is unpenalized and recovered using $b=15-3m$. This cost uses **half-SSE**, not half-MSE.

![The same delivery data give different fitted slopes and 5 km predictions under Ridge, Lasso, and Elastic Net.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/130-regularization-fits-and-predictions.png)

**The graph's penalty settings are defined below.** The 5 km query is outside the observed 2–4 km range; it illustrates shrinkage, not validated future performance.

**2 · Calculate the smaller slope and make a prediction**

$$
\lambda_1=0,\quad \lambda_2=2
\qquad
m_{\mathrm{Ridge}}=\frac{S_{uv}}{S_{uu}+\lambda_2}
=\frac6{2+2}=1.5
$$

$$
b=15-3(1.5)=10.5
\qquad
\hat y(5)=10.5+1.5(5)=18\text{ min}
$$

One extra kilometre now adds **1.5 predicted minutes**, compared with 3 under OLS. Ridge has reduced the slope. This can improve stability, but too much shrinkage can miss a real relationship and cause underfitting.

**One L2 fit**

| Operation | Calculation / result |
| --- | --- |
| Choose penalties | L1 = 0; L2 = 2 |
| Shrink the slope | 6/(2+2) = 1.5 min/km |
| Recover intercept | 15 − 3(1.5) = 10.5 min |
| Predict 5 km | 10.5 + 1.5(5) = **18 min** |

**3 · Check predictions on data not used for training**

Keep the fitted preprocessing and model fixed. Predict cases not used for training and compare the predictions with actual targets. Check **MAE/RMSE in target units**, a mean/median baseline and costly mistakes. Use validation to choose settings; do not use test labels for fitting. Check coefficient stability against OLS; too much L2 shrinkage can underfit.

<a id="ml-lasso"></a>
###### 4.1.1.1.5 · Lasso regression

**Lasso regression adds an L1 penalty—the sum of absolute feature coefficients—to the squared-error cost. It can make some coefficients exactly zero, so those features no longer contribute to the prediction.**

**1 · Reuse the data and select the L1 penalty**

Use the [shared centered deliveries and penalty convention](#ml-regularization).

**2 · Apply the L1 threshold and calculate the intercept**

$$
\lambda_1=2,\quad \lambda_2=0
\qquad
m_{\mathrm{Lasso}}=\frac{\max(6-2,0)}2=2
$$

$$
b=15-3(2)=9
\qquad
\hat y(5)=9+2(5)=19\text{ min}
$$

**One L1 fit**

| Operation | Calculation / result |
| --- | --- |
| Choose penalties | L1 = 2; L2 = 0 |
| Soft-threshold slope | max(6−2, 0)/2 = 2 min/km |
| Recover intercept | 15 − 3(2) = 9 min |
| Predict 5 km | 9 + 2(5) = **19 min** |
| A larger L1 threshold | L1 ≥ 6 → slope 0 → predict 15 min everywhere |

**3 · Read the prediction and what a zero coefficient means**

One extra kilometre adds **2 predicted minutes**. If $\lambda_1\ge6$ in this one-feature example, the slope becomes zero and all predictions become 15 min.

**Soft-thresholding** subtracts the L1 threshold from the coefficient’s magnitude and stops at zero. A zero coefficient removes that feature’s contribution. When features are correlated, Lasso may keep one and remove another. Check whether it makes the same choice on different training samples.

**4 · Check predictions on data not used for training**

Keep the fitted preprocessing and model fixed. Predict cases not used for training and compare the predictions with actual targets. Check **MAE/RMSE in target units**, a mean/median baseline and costly mistakes. Use validation to choose settings; do not use test labels for fitting. Check whether selected features change across resamples; correlated features can exchange places.

<a id="ml-elastic-net"></a>
###### 4.1.1.1.6 · Elastic Net

**Elastic Net combines the L1 and L2 penalties. L1 can remove features by setting their coefficients to zero; L2 can make the coefficients more stable when useful features are closely related.**

**1 · Reuse the data and choose both penalties**

Reuse the [same centered deliveries](#ml-regularization) so only the penalties change.

**2 · Fit the slope and make the prediction**

$$
\lambda_1=1,\quad \lambda_2=1
\qquad
m_{\mathrm{EN}}=\frac{\max(6-1,0)}{2+1}
=\frac53
$$

$$
b=15-3(5/3)=10
\qquad
\hat y(5)=10+\frac53(5)\approx18.33\text{ min}
$$

**One combined fit**

| Operation | Calculation / result |
| --- | --- |
| Choose penalties | L1 = 1; L2 = 1 |
| Threshold and shrink slope | max(6−1, 0)/(2+1) = 5/3 min/km |
| Recover intercept | 15 − 3(5/3) = 10 min |
| Predict 5 km | 10 + (5/3)(5) = **18.333333 min** |

**3 · Read how L1 and L2 change the coefficients**

The predicted rate is **5/3 minutes per extra kilometre**. L1 can remove features; L2 helps control the weights of related features. Neither guarantees the correct feature set.

**4 · Extend the calculation to several features**

<details>
<summary>One-feature solution, several-feature fitting, and library conventions</summary>

For the cost above:

$$
\hat m=\frac{\operatorname{sign}(S_{uv})
\max(|S_{uv}|-\lambda_1,0)}
{S_{uu}+\lambda_2}
$$

$\operatorname{sign}$ gives the sign of the cross-product. This exact shortcut is for one centered feature. With several correlated features, fit all coefficients together.

Common several-feature objectives use half-MSE:

$$
J_{\mathrm{Ridge}}=\frac{\mathrm{SSE}}{2n}
+\frac{\lambda}{2}\sum_jw_j^2
$$

$$
J_{\mathrm{Lasso}}=\frac{\mathrm{SSE}}{2n}
+\lambda\sum_j|w_j|
$$

$$
J_{\mathrm{EN}}=\frac{\mathrm{SSE}}{2n}
+\lambda\left[\rho\sum_j|w_j|
+\frac{1-\rho}{2}\sum_jw_j^2\right]
$$

$\lambda$ = overall strength; $\rho$ = L1 mixture. Under these conventions, $\rho=0$ gives Ridge and $\rho=1$ gives Lasso. To match our half-SSE example, $\lambda_1=n\lambda\rho$ and $\lambda_2=n\lambda(1-\rho)$.

Libraries can scale the training cost differently. For example, scikit-learn Ridge uses SSE plus alpha times squared weights, while Lasso and ElasticNet use half-MSE. The same numerical alpha therefore does not give the same penalty across these estimators. [Ridge objective](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.Ridge.html), [ElasticNet objective](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.ElasticNet.html).

L2 is smooth: its derivative pulls coefficients toward zero. L1 has a corner at zero, which allows a coefficient to become exactly zero. Ridge can use a linear-system solver; Lasso and Elastic Net often use coordinate descent, which updates one coefficient at a time. The penalty is what we minimize; the solver is how we minimize it.

</details>

![Coefficient paths for the stated one-feature cost: Ridge shrinks continuously; Lasso and Elastic Net can reach zero as their L1 penalty grows.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/131-regularization-coefficient-paths.png)

*The sweep parameter $t$ changes the penalties exactly as listed in the legend. Its numerical value is not a universal comparable strength across algorithms.*

| Shared decision | Why it matters |
| --- | --- |
| Fit scaling on training rows inside each fold | Penalties depend on feature units. Scale new rows using those saved training statistics. |
| Tune strength; also tune the Elastic Net mixture | More shrinkage is not always better. Compare held-out error, stability, and model size. |
| Keep a suitable mean relationship | A penalty does not repair missing nonlinear structure, leakage, or confounding. |
| Interpret shrunken weights cautiously | Ordinary OLS standard errors and p-values cannot simply be reused after shrinkage or feature selection. |

Normal errors are not needed just to calculate these regularized fits. A small or zero coefficient does not prove that a feature is causally unimportant.

**5 · Check predictions on data not used for training**

Keep the fitted preprocessing and model fixed. Predict cases not used for training and compare the predictions with actual targets. Check **MAE/RMSE in target units**, a mean/median baseline and costly mistakes. Use validation to choose settings; do not use test labels for fitting. Tune strength and L1/L2 mixture together; fit scaling inside training folds.

<a id="ml-bayesian"></a>
###### 4.1.1.1.7 · Bayesian linear regression

**Bayesian linear regression starts with a probability distribution for the coefficients and updates it using the observed data. We get a prediction and a way to describe how uncertain the coefficients and predictions are under the model.**

**1 · Read the bills and state the prior and noise assumptions**

$$
p(\mathbf w\mid D)\propto p(D\mid\mathbf w)\,p(\mathbf w)
$$

$D$ = observed data; $\mathbf w$ = coefficients. **Prior** $p(\mathbf w)$ is the starting distribution; **likelihood** $p(D\mid\mathbf w)$ describes observations given coefficients; **posterior** is the updated distribution. $\propto$ means proportional to.

**Milk shop:** bills are ₹52 for 1 litre and ₹98 for 2 litres. Estimate price $w$ per litre, assuming no fixed fee.

$$
y_i=wx_i+\varepsilon_i,\quad
w\sim\mathcal N(50,25),\quad
\varepsilon_i\sim\mathcal N(0,4)
$$

$x_i$ = litres; $y_i$ = rupees; $\mathcal N(\text{mean},\text{variance})$ is a normal distribution. Assume independent bill errors. Prior variance is in (₹/litre)²; noise variance is in ₹². These are declared assumptions, not quantities learned from two bills.

**2 · Use the bills to update the coefficient distribution**

| Update | Calculation | Meaning |
| --- | --- | --- |
| Posterior precision | $1/25+(1^2+2^2)/4=1.29$ | Precision is inverse variance. |
| Posterior variance $v$ | $1/1.29=0.775194$ | Uncertainty about price decreases. |
| Posterior mean $m$ | $[50/25+(1\times52+2\times98)/4]/1.29=49.6124$ | Updated price estimate, ₹/litre. |

![Two milk bills turn a broad prior price distribution into a narrower posterior distribution.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/01-Learning-Types/01-Supervised-Learning/208-lesson-milk-price-posterior.png)

**3 · Predict the next bill and its uncertainty**

For a new quantity $x_*=3$ litres:

$$
E[y_*\mid D]=x_*m=3(49.6124)\approx₹148.84
$$

$$
\operatorname{Var}(y_*\mid D)=4+x_*^2v
\approx10.9767,\qquad
\operatorname{SD}(y_*\mid D)\approx₹3.31
$$

$*$ marks the new case; $E$ is expectation, Var is variance, SD is standard deviation. An extra litre adds **₹49.6124 to the posterior mean bill** in this no-fixed-fee model. A future bill has both coefficient uncertainty and its own noise.

**4 · Check how the prior and assumptions affect the result**

| Decision / check | Practical meaning |
| --- | --- |
| Limited data; uncertainty affects a decision | Use the predictive distribution, not just the mean. Check sensitivity to plausible priors. |
| Credible interval for price | Describes posterior uncertainty about $w$, conditional on the model. |
| Predictive interval for a new bill | Also includes bill noise; wider than uncertainty in its mean. Check predictive coverage on new bills. |
| Wrong prior, likelihood, or missing structure | Can produce confident but misleading predictions. Inspect residuals and posterior predictive behavior. |

**How this differs from Ridge:** with normal noise and a zero-mean normal prior, the most probable coefficient values can match Ridge under the right scaling. Our milk-price prior instead pulls the estimate toward ₹50/litre. Bayesian regression also keeps the coefficient distribution and uses it to describe prediction uncertainty.

This is a conjugate calculation: the chosen prior and likelihood give a direct posterior formula. It assumes one coefficient and a known noise variance. Other priors or noise models may need other inference methods. Ordinary OLS intervals do not automatically describe a Bayesian posterior. [Bayesian linear-model implementation](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.BayesianRidge.html).

**5 · Check predictions on data not used for training**

Keep the fitted preprocessing and model fixed. Predict cases not used for training and compare the predictions with actual targets. Check **MAE/RMSE in target units**, a mean/median baseline and costly mistakes. Use validation to choose settings; do not use test labels for fitting. Also check predictive interval coverage; posterior certainty depends on the prior and noise model.

<a id="ml-quantile"></a>
###### 4.1.1.1.8 · Quantile regression

**Quantile regression predicts a chosen quantile, such as the median or the 80th percentile, for given feature values. A higher quantile can help when predicting too little costs more than predicting too much.**

**1 · Read demand and compare shortage and excess costs**

five daily demands are 1, 2, 3, 8, 10 trays. A shortage costs four times as much per tray as an excess tray.

$$
\tau=\frac{\text{shortage cost}}{\text{shortage cost}+\text{excess cost}}
=\frac4{4+1}=0.8
$$

$\tau$ is the desired quantile. This cost rule assumes constant per-unit shortage and excess costs and no additional inventory constraints.

**2 · Calculate the cost of predicting too much or too little**

$$
r_i=y_i-\hat q_\tau(\mathbf x_i)
$$

$$
L_\tau(r)=
\begin{cases}
\tau r,&r\ge0\\
(1-\tau)(-r),&r<0
\end{cases}
\qquad
J=\frac1n\sum_iL_\tau(r_i)
$$

$y_i$ = actual demand; $\hat q_\tau$ = predicted conditional quantile; $r_i$ = residual. Positive residuals are shortages; negative residuals are excess. At $\tau=0.8$, normalized charges are **0.8 per tray short** and **0.2 per tray extra**.

**3 · Compare the plans and choose one with the lowest loss**

| Actual demand | Plan 8 trays: situation | Weighted loss |
| ---: | --- | ---: |
| 1 | 7 extra | 1.4 |
| 2 | 6 extra | 1.2 |
| 3 | 5 extra | 1.0 |
| 8 | Exact | 0 |
| 10 | 2 short | 1.6 |
| **Total** | | **5.2** |

Planning 3 trays gives loss **10.2**. Every plan from **8 through 10** minimizes this small sample's loss; 8 is one valid choice. These are total losses; divide by five for the mean cost.

![The pinball-loss curve is flat at its minimum between plans of 8 and 10 trays.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/01-Learning-Types/01-Supervised-Learning/209-lesson-quantile-loss-search.png)

**4 · Use features to predict the chosen quantile**

$$
\hat q_\tau(\mathbf x)=b_\tau+\sum_jw_{\tau,j}x_j
$$

Use weekday, weather or bookings as features, then fit coefficients by reducing pinball loss. A coefficient changes the **chosen quantile** while other features stay fixed. It does not describe the mean. The slopes can differ between quantiles.

| Check / choice | Why |
| --- | --- |
| $\tau=0.5$ | Median regression; pinball loss is half absolute error. |
| Suitable conditional-quantile relationship | No normal-error or constant-variance assumption is needed, but a wrong linear quantile relationship can still fail. |
| Pinball loss, coverage, and actual decision cost on new days | Training loss alone does not establish useful inventory decisions. Allow for ties when assessing coverage. |
| Several quantiles fitted separately | They can cross; inspect ordering or use a method that enforces it. |

**An 80th-percentile forecast is not an 80% chance of an exact prediction.** The calculation above has no regularization; some library estimators add an L1 penalty, which must be set deliberately. [QuantileRegressor objective](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.QuantileRegressor.html).

**5 · Check predictions on data not used for training**

Predict unused days → compute **pinball loss at the chosen quantile** and actual shortage/excess costs. Check quantile coverage and crossing; a mean-RMSE winner need not be the best inventory plan.

<a id="ml-poisson"></a>
###### 4.1.1.1.9 · Poisson regression

**Poisson regression predicts an expected count, such as daily bookings. It is a generalized linear model that usually uses a log link to keep the predicted mean positive. A feature change then multiplies the expected count instead of adding a fixed amount.**

**1 · Read the counts and define the expected count**

Daily booking data:

| Daily ad spend (₹) | 0 | 100 | 200 | 300 |
| --- | --- | --- | --- | --- |
| Observed bookings | 1 | 2 | 4 | 8 |

Query: expected bookings at ₹250 spend.

$$
\log\mu_i=b+ws_i
\qquad
\mu_i=\exp(b+ws_i)
$$

$s_i$ = spend in rupees/day; $\mu_i$ = expected bookings/day; $b,w$ = coefficients. Log is the natural logarithm; exp is its inverse.

These particular data follow an exact exponential mean curve:

$$
b=0,\qquad w=\frac{\log 2}{100}\approx0.00693147
$$

$$
\mu(250)=\exp(0.00693147\times250)\approx5.6569
$$

![The expected booking count rises multiplicatively with spend; at ₹250 the fitted mean is about 5.6569 bookings per day.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/01-Learning-Types/01-Supervised-Learning/230-lesson-poisson-count-mean.png)

**Observed counts are whole numbers; their expected value can be fractional.**

**2 · Update coefficients to reduce the Poisson cost**

An unpenalized Poisson fit maximizes Poisson likelihood, equivalently minimizes mean Poisson deviance:

$$
D_i=2\left[y_i\log\left(\frac{y_i}{\mu_i}\right)-(y_i-\mu_i)\right],
\qquad
J=\frac1{2n}\sum_iD_i
$$

$y_i$ = observed count; $D_i$ = one observation's deviance. At $y_i=0$, define the $y_i\log(y_i/\mu_i)$ term as zero. Iterative solvers learn coefficients through the log link; optional regularization adds a penalty.

The coefficient shortcut works because these dummy counts follow one exponential curve. **Do not usually take log(count) and fit OLS.** Zero counts cannot be logged, and OLS does not use the Poisson count likelihood.

<details>
<summary>How the count objective guides coefficient updates</summary>

For the unpenalized cost above:

$$
\frac{\partial J}{\partial b}=\frac1n\sum_i(\mu_i-y_i),
\qquad
\frac{\partial J}{\partial w}=\frac1n\sum_i(\mu_i-y_i)s_i
$$

First calculate the expected counts $\mu_i$ using the exponential link. Compare them with the observed counts and calculate the derivatives. Gradient descent subtracts learning rate × gradient; Newton-type solvers and L-BFGS use different update rules for the same cost. Recalculate the expected counts after each update.

</details>

**3 · Read how a feature change multiplies the expected count**

$$
\frac{\mu_{\mathrm{new}}}{\mu_{\mathrm{old}}}
=\exp(w\Delta s)
$$

| Change | Predicted effect |
| --- | --- |
| Spend +₹1; model fixed | Multiply expected count by $e^w\approx1.00696$: about **+0.696%**. |
| Spend +₹100; model fixed | Multiply by 2: **double** expected bookings. |
| Increase $w$ by 0.001; spend fixed at ₹100 | Multiply by $e^{100(0.001)}\approx1.1052$: about **+10.52%**. |
| Increase intercept by $\Delta b$ | Multiply every expected count by $e^{\Delta b}$. At zero spend, the mean is $e^b=1$. |

**4 · Check exposure periods, related rows and count variation**

| Assumption / check | Response if unsuitable |
| --- | --- |
| Count target at or above zero and suitable log-mean relationship | Inspect count errors, residual patterns, and held-out deviance. |
| Meaningful exposure periods | Model exposure explicitly. With exposure $t_i>0$, use $\log\mu_i=\log t_i+\text{linear score}$; $\log t_i$ is an offset with fixed coefficient 1. |
| Independent observations under the usual likelihood | Account for clusters or time dependence when present. |
| Full Poisson distribution: variance equals the mean for a fixed feature combination | Overdispersion may call for negative binomial modeling or appropriate robust inference. A good mean fit alone does not establish the distribution. |
| More zeros than the model predicts | Investigate the data process; consider hurdle or zero-inflated models when justified. |

Use count-model checks here, rather than OLS normal-error assumptions or R² alone. Compare deviance and count errors on unused periods. Some libraries add a penalty by default; the teaching fit above has no penalty. [PoissonRegressor reference](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.PoissonRegressor.html).

**5 · Check predictions on data not used for training**

Predict unseen exposure-matched periods → compare observed counts with expected counts. Use **held-out Poisson deviance**, count-unit errors and a count/rate baseline; inspect excess zeros and subgroup errors. A fractional prediction is an expected count, not an impossible observation.

<a id="ml-huber"></a>
###### 4.1.1.1.10 · Huber regression

**Huber regression fits a linear relationship while reducing the pull of large target errors. Its loss is squared for small errors and grows linearly for large errors, so one unusual observation has less influence than under ordinary squared loss.**

**1 · Read the unusual order and choose Huber loss**

Kitchen preparation data:

| Meals | 0 | 10 | 20 | 30 | 40 | 50 |
| --- | --- | --- | --- | --- | --- | --- |
| Preparation time (min) | 0 | 5 | 10 | 15 | 20 | 100 |

The last order is unusually slow.

$$
L_\delta(e)=
\begin{cases}
\frac12e^2,& |e|\le\delta\\
\delta\left(|e|-\frac12\delta\right),& |e|>\delta
\end{cases}
\qquad
J=\frac1n\sum_i L_\delta(e_i)
$$

$e_i=y_i-\hat y_i$ = residual; $|e|$ = its absolute value; $\delta>0$ = transition threshold. The equation is the fixed-threshold, unpenalized version.

**2 · Calculate small-error and large-error losses**

| Residual with $\delta=1$ min | Calculation | Loss (min²) |
| --- | --- | ---: |
| 0.5 min | $0.5^2/2$ | 0.125 |
| 3 min | $1(3-0.5)$ | 2.5 |
| 3 min under squared loss | $3^2/2$ | 4.5 |

![Huber loss grows more slowly for large residuals; a robust fitted kitchen line stays closer to ordinary orders than the OLS line.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/132-huber-loss-and-robust-fit.png)

*Left: fixed $\delta=1$. Right: a full Huber estimator with a learned residual scale, epsilon 1.35, and no coefficient penalty. Its epsilon is not the same as the one-minute scalar threshold.*

**3 · Limit the pull of large residuals while fitting**

For a small residual, the loss derivative grows with the error. Beyond the threshold, its magnitude stays at $\delta$. A very large target error therefore has less pull on a coefficient update than under squared loss. We still learn all coefficients together; the unusual row is not deleted.

The coefficients still have an additive interpretation: increasing feature $j$ by one unit changes the prediction by $w_j$, with other features fixed. If errors are asymmetric, the robust fitted value may differ from the conditional mean.

**Trace the robust fit into a prediction**

| Operation | Calculation / result |
| --- | --- |
| Small-error gradient, fixed threshold | For prediction-minus-actual error $r$, use $r$ when its absolute value ≤ δ |
| Large-error gradient | Otherwise cap the residual derivative at $+\delta$ or $-\delta$; multiply by features for coefficient gradients |
| Fit this kitchen dataset | Jointly optimize coefficients and residual scale; scikit-learn HuberRegressor, epsilon 1.35, alpha 0 |
| Fitted line | Slope ≈ 0.500000 min/meal; intercept ≈ -0.000005 min |
| New 25-meal order | Intercept + slope × 25 ≈ **12.500004 min** |
| Interpretation | The unusually slow 50-meal order has less pull than under OLS; it is not deleted |

The first five constructed orders lie exactly on a line. Their learned residual scale is nearly zero here (about 0.00000986 min); this is a deliberately clean teaching dataset, not an expected real kitchen noise estimate. The library's scale-adaptive objective differs from the earlier fixed-δ loss illustration.

**4 · Check unusual feature values and choose the loss threshold**

| Use / check | Consequence |
| --- | --- |
| Mostly linear relationship with a few unusual target errors | Compare Huber against OLS using relevant held-out metrics. |
| Smaller threshold | More residuals enter the linear-loss region; tune rather than assuming smaller is better. |
| Very large threshold | For fixed data, the scalar loss approaches squared-error fitting. |
| Extreme feature values / high leverage | Bounded residual pull does not bound feature size in the coefficient gradient. Huber is not protection against every influential point. |
| Unusual but valid subgroup | Investigate before downweighting; it may indicate missing features or a different process. |

Check the main relationship, the residual scale and errors on new cases. Ordinary OLS uncertainty formulas do not automatically apply to this robust fit. [HuberRegressor reference](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.HuberRegressor.html).

**5 · Check predictions on data not used for training**

Keep the fitted preprocessing and model fixed. Predict cases not used for training and compare the predictions with actual targets. Check **MAE/RMSE in target units**, a mean/median baseline and costly mistakes. Use validation to choose settings; do not use test labels for fitting. Compare ordinary orders and the unusual subgroup separately; downweighting valid rare cases may hide an important pattern.

<a id="ml-linear-comparison"></a>
###### 4.1.1.1.11 · Compare the models and read model output

Choose **what must be predicted** before choosing an algorithm. Different objectives can answer different questions about the same data.

| Model | What it fits | Useful when | Main limitation / check |
| --- | --- | --- | --- |
| **Simple linear** | One-feature mean; squared error | Straight average trend, readable baseline | Residual assumptions; influence; extrapolation |
| **Multiple linear** | Several-feature mean; squared error | Several features add information | Conditional interpretation; rank; multicollinearity |
| **Polynomial** | Mean curve; powers of features | A smooth curved relationship | Validate degree; conditioning; extrapolation |
| **Ridge** | Squared error + L2 penalty | Many signals or unstable related weights | Scaling; penalty tuning; shrinkage bias |
| **Lasso** | Squared error + L1 penalty | A smaller active feature set | Unstable selection among related features |
| **Elastic Net** | Squared error + L1/L2 penalties | Selection plus related useful groups | Tune both strength and mixture |
| **Bayesian linear** | Coefficient and predictive distributions | Uncertainty affects decisions | Prior, likelihood, predictive calibration |
| **Quantile** | Conditional quantile; pinball loss | Unequal under/overprediction costs | Quantile coverage; actual decision cost |
| **Poisson** | Log expected count; Poisson likelihood/deviance | Event counts and rates | Exposure; dispersion; zeros; dependence |
| **Huber** | Robust linear location; Huber loss | A few unusually large target errors | Threshold, scale, high leverage |

**Compare models on the same realistic data split and useful error measures.** Start with an ordinary squared-error baseline, then compare the method suited to the problem. Different training objectives are not directly comparable model scores.

<details>
<summary>Read an OLS summary: coefficient estimates, uncertainty, and overall fit</summary>

| Output | Meaning | How to read it |
| --- | --- | --- |
| **Coefficient estimate** | Fitted intercept or feature slope | Interpret units and hold other included features fixed; check interactions. |
| **Standard error (SE)** | Estimated sampling uncertainty of a coefficient | Large SE can signal little information, noise, or collinearity. It is not prediction error. |
| **t statistic** | Estimate divided by its SE for a zero-coefficient test | Tests the coefficient under the model's inference assumptions. |
| **Coefficient p-value** | Probability, under the zero-coefficient null and test assumptions, of a statistic at least as extreme | Small does not establish practical importance, causation, or good predictions; large does not prove no relationship. |
| **Coefficient confidence interval** | Interval constructed by a repeated-sampling procedure | Check range, units, and whether it includes zero. It is not an individual prediction interval. |
| **Residual summary** | Distribution of observed residuals | Look for large errors and asymmetry; also inspect residual plots. |
| **Residual standard error (RSE)** | Estimated error standard deviation | Uses residual degrees of freedom, unlike training RMSE. |
| **R² / adjusted R²** | Explained training variation / predictor-count adjustment | Read with held-out performance and the caveats in simple regression. |
| **F statistic and model p-value** | Joint test that all non-intercept OLS slopes are zero | Compares against an intercept-only model under the usual assumptions; significance is not a usefulness guarantee. |
| **Degrees of freedom** | Information remaining after estimating coefficients | For full-rank OLS with an intercept: $n-p-1$. |

$$
\mathrm{RSE}=\sqrt{\frac{\mathrm{SSE}}{n-p-1}},
\qquad
\mathrm{RMSE}_{\mathrm{train}}=\sqrt{\frac{\mathrm{SSE}}n}
$$

$$
F=\frac{(\mathrm{SST}-\mathrm{SSE})/p}
{\mathrm{SSE}/(n-p-1)}
$$

Here $p$ excludes the intercept. These formulas assume an intercept and full rank; the usual tests also require their error assumptions. Our three-ride example has high training R² but only **one residual degree of freedom**, so it is weak evidence for real-world reliability.

**For prediction**, check errors on new data, interval coverage and the cost of mistakes. **For coefficient interpretation**, also check study design, standard errors, assumptions and coefficient stability. Robust standard errors can handle some unequal-variance problems. They do not remove confounding or fix a wrong mean relationship.

</details>

<a id="ml-tree-models"></a>
##### 4.1.1.2 · Tree-based regression models

**Tree-based regression predicts a number by asking feature-based questions and reaching a leaf. This helps with thresholds and interactions that a single straight line may miss. A single tree uses a leaf value; a forest averages trees; boosting adds tree corrections one after another.**

The examples reuse one dummy rental dataset and query. All observed values and worked arithmetic are collected in each algorithm's calculation table. Rent is in ₹ thousands/month.

These squared-error fits do not require normal errors or a straight-line mean. Representative data and appropriate validation still matter.

<a id="ml-decision-tree"></a>
###### 4.1.1.2.1 · Decision Tree Regressor

**A Decision Tree Regressor splits the training data into groups with similar target values. For squared-error fitting, each final group, called a leaf, predicts its mean target. The tree can learn different rules for smaller and larger flats without us writing those rules first.**

**1 · Read the rows and the parts of a tree**

The **root** starts with all training rows. A **split** asks a feature question, and a **branch** follows the answer. A **leaf** stores the final prediction. **Depth** counts the questions along a path.

**Compare permitted cuts → choose the largest error reduction → repeat inside each child → stop or prune → route a new flat to a leaf.**

For a continuous feature, try cuts between its sorted distinct training values. With several features, compare feature-and-cut pairs. The search is **greedy**: choose the best split at the current node. It does not search every complete tree, so that choice may not produce the best possible final tree.

**Training flats: one feature, one numerical target**

| Flat | Area (m²) | Monthly rent (₹ thousands) |
| --- | --- | --- |
| A | 30 | 20 |
| B | 40 | 22 |
| C | 50 | 24 |
| D | 60 | 30 |
| E | 70 | 32 |
| F | 80 | 34 |

Query: **68 m²**. Fit only on these six flats. Root depth is 0; limit this illustrative tree to depth 2.

**2 · Choose how to score a split**

<a id="tree-split-criteria"></a>
**The target determines how a split is scored**

- **Squared-error regression:** prefer groups with less numerical target spread. Each leaf predicts its mean. Weighted child MSE is equivalent to comparing total child SSE at a fixed parent.
- **Gini impurity, for classification:** measures how mixed the class proportions are. A pure node has only one class and zero impurity; a mixed node has higher impurity.
- **Entropy, for classification:** measures uncertainty about the class label. Pure nodes have no class uncertainty. **Information gain** is the entropy removed by a split.

A classification leaf stores class proportions or a class label. Our regression leaf stores the mean rent. Choose the split criterion for the target, then check the fitted model on validation data. A large impurity reduction alone does not prove useful predictions.

$$
\mathrm{MSE}(t)=\frac1{n_t}\sum_{i\in t}(y_i-\bar y_t)^2,
\qquad
\hat y_{\mathrm{leaf}}=\bar y_t
$$

$$
\mathrm{Gini}(t)=1-\sum_{k=1}^{K}p_k^2,
\qquad
\mathrm{Entropy}(t)=-\sum_{k=1}^{K}p_k\log_2p_k
$$

$t$ = node; $n_t$ = its observations; $\bar y_t$ = mean target; $K$ = number of classes; $p_k$ = proportion of class $k$ in that node. Treat the entropy contribution of an absent class as zero. Base-two entropy is measured in bits.

For any chosen impurity measure $I$:

$$
\mathrm{Decrease}
=I(\mathrm{parent})
-\frac{n_L}{n}I(L)
-\frac{n_R}{n}I(R)
$$

$L,R$ = children; $n=n_L+n_R$. Weighting by child size prevents a tiny pure child from hiding a large mixed child. **Entropy decrease is information gain; Gini decrease is Gini impurity reduction.** Both guide classification splits and can rank candidates differently. Neither replaces squared-error scoring for our numerical-rent problem.

![The same routing idea reduces numerical rent spread in regression and class mixing in a separate low-versus-high rent illustration.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/140-tree-regression-and-classification-criteria.png)

**3 · Compare root splits and choose the biggest error reduction**

<a id="tree-rent-data"></a>

The root mean is 162/6 = **27**. Root SSE = 49+25+9+9+25+49 = **166**.

Sorted distinct areas give midpoint candidates **35, 45, 55, 65, 75 m²**. For every cut: calculate both child means → calculate squared residuals within each child → add child SSE. Compare candidates at this same node.

| Cut (m²) | Left mean | Right mean | Left SSE | Right SSE | Total child SSE | Reduction from 166 |
| --- | --- | --- | --- | --- | --- | --- |
| 35 | 20 | 28.4 | 0 | 107.2 | 107.2 | 58.8 |
| 45 | 21 | 30 | 2 | 56 | 58 | 108 |
| 55 | 22 | 32 | 8 | 8 | 16 | 150 **best** |
| 65 | 24 | 33 | 56 | 2 | 58 | 108 |
| 75 | 25.6 | 34 | 107.2 | 0 | 107.2 | 58.8 |

Cut **55** has the lowest child SSE, **16**. Left rents (20,22,24), mean 22 → SSE = 4+0+4 = 8. Right rents (30,32,34), mean 32 → SSE = 4+0+4 = 8. Reduction = 166−16 = **150**.

**4 · Repeat inside each child and stop at depth 2**

| Stage | Observations / setting | Calculation | Result / interpretation |
| --- | --- | --- | --- |
| Split left child | Areas 30, 40, 50 | Cuts 35 and 45 each give child SSE 2; choose 35 | Leaves predict **20, 23** |
| Split right child | Areas 60, 70, 80 | Cuts 65 and 75 each give child SSE 2; choose 65 | Leaves predict **30, 33** |
| Stop at depth 2 | Root depth 0; four terminal leaves | Leaf SSE $=0+2+0+2$ | Final training SSE **4** |

The two cuts tie within each child. This manual example selects the smaller cut; library tie-breaking can choose a different equally good tree. Recalculate candidates and target means from the **current child's rows**, not all six flats.

**5 · Follow the learned rules for a new flat**

| Stage | Observations / setting | Calculation | Result / interpretation |
| --- | --- | --- | --- |
| Predict query | 68 ≤ 55? No; 68 ≤ 65? No | Reached leaf rents 32, 34; mean $(32+34)/2$ | **33 → ₹33,000/month** |
| Feature change within a leaf | Area 68 → 69 | Same route and mean | Prediction stays **33** |
| Feature change across a boundary | Area 65 → 66 | Leaf prediction 30 → 33 | Model jumps by **₹3,000**; not proof of a causal effect |

![The learned regression tree shows the root, both child splits, leaf means, remaining errors, and stopping depth.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/01-Learning-Types/01-Supervised-Learning/197-lesson-tree-05-final-tree.png)

![A curve compares candidate split errors, while a step function shows the final tree's prediction regions.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/133-tree-split-error-and-prediction.png)

**6 · Limit the tree size and read its predictions**

**Pruning trade-off, using a declared SSE-scale penalty**

| Stage | Observations / setting | Calculation | Result / interpretation |
| --- | --- | --- | --- |
| Pruning illustration | Cost = SSE + $\alpha$ × leaves; $\alpha=3$ | Root split: $16+3(2)=22$; depth-2: $4+3(4)=16$; six single-row leaves: $0+3(6)=18$ | Among these candidates, the penalized cost prefers depth 2 despite its remaining training error |

**The same routing idea with a different target**

For comparison only, define high rent as ≥30. These labels illustrate Gini/entropy; they are **not** the target used to train this rent regressor.

| Stage | Observations / setting | Calculation | Result / interpretation |
| --- | --- | --- | --- |
| Classification labels | High if rent ≥ 30; otherwise low | Parent: 3 low, 3 high; cut 55 gives pure children | Separate categorical-target illustration |
| Gini at parent / after split | Parent class proportions $1/2,1/2$ | $1-(1/2)^2-(1/2)^2=0.5$; weighted child Gini $=0$ | Gini decrease **0.5** |
| Entropy at parent / after split | Same class proportions | $-2(1/2)\log_2(1/2)=1$ bit; weighted child entropy $=0$ | Information gain **1 bit** |



- **Depth and minimum leaf size:** limit how much the tree can divide the rows. Tiny leaves can memorize unusual examples.
- **Pruning:** remove a branch when its error reduction is too small for the extra leaves. Choose the penalty using validation. Libraries may scale the error differently from this example.
- **Missing and categorical features:** check what the estimator supports. If needed, fit imputation or encoding on training rows. These axis-aligned tree splits usually do not need standardization.
- **Prediction behavior:** an ordinary leaf gives the same prediction to every row that reaches it. The prediction can jump when a rule sends a row to a different leaf. The path explains the fitted prediction, not cause and effect.
- **Limits:** a small training-data change can alter the first split and the branches below it. Mean-leaf trees do not reliably extend a rising trend beyond the observed feature range.

The mean-leaf calculations belong to squared-error fitting. Absolute-error trees use leaf medians; changing the criterion can change the splits. Library tie-breaking may choose a different equally good tree. [Splitting and criterion reference](https://scikit-learn.org/stable/modules/tree.html#mathematical-formulation).

**7 · Check predictions on data not used for training**

Keep the fitted preprocessing and model fixed. Predict cases not used for training and compare the predictions with actual targets. Check **MAE/RMSE in target units**, a mean/median baseline and costly mistakes. Use validation to choose settings; do not use test labels for fitting. Compare training and validation errors as depth grows; tiny leaves can memorize observations.

<a id="ml-random-forest"></a>
###### 4.1.1.2.2 · Random Forest Regressor

**Random Forest Regressor trains multiple decision trees using different training samples and feature choices, then averages their predictions. This reduces the instability of a single tree, whose predictions may change greatly when the training data changes slightly.**

**1 · Give each tree different rows and feature choices**

Training copies of the same tree on the same data would give little new information. **Bootstrap sampling** gives each tree a different sample of rows. **Feature subsampling** changes which features a split may consider. These choices make the trees less similar, so averaging can reduce variation. The trees can usually be trained independently.

A bootstrap draw samples rows **with replacement**, so a row may appear more than once. Repeated flats count repeatedly when calculating leaf means. This example has only area as a feature, so feature subsampling cannot change which feature is available.

**2 · Train the trees and average their predictions**

$$
\hat y(\mathbf x)=\frac1T\sum_{t=1}^{T}h_t(\mathbf x)
$$

$T$ = tree count; $h_t$ = tree $t$'s numeric prediction. The forest averages numbers, rather than selecting the most common numeric result.

| Stage | Input / setting | Calculation | Result |
| --- | --- | --- | --- |
| Setup | Reuse the six rental rows; three depth-1 trees | Query area 68 m² | Different bootstrap draws below |
| Tree 1 | Areas 40, 30, 80, 40, 50, 30; cut 65 | Query leaf contains rent 34 | **34** |
| Tree 2 | Areas 80, 60, 40, 60, 30, 60; cut 50 | Query leaf mean $(34+30+30+30)/4$ | **31** |
| Tree 3 | Areas 70, 40, 50, 70, 40, 40; cut 60 | Query leaf mean $(32+32)/2$ | **32** |
| Forest prediction | Average component predictions | $(34+31+32)/3=32.3333$ | **About ₹32,333/month** |
| OOB illustration | Chance a row is absent from a size-$n$ bootstrap draw | For six rows: $(5/6)^6\approx0.3349$; for large $n$, approaches $e^{-1}\approx0.368$ | An excluded row can be evaluated using trees that did not train on it |
| Variance illustration | $T=100$, pairwise correlation $\rho=0.2$, equal tree variance $\sigma^2$ | $[0.2+0.8/100]\sigma^2=0.208\sigma^2$ | More trees reduce the independent component, not the shared correlated component |

<a id="forest-comparison-plot"></a>
![Bootstrapped trees and random-threshold trees make different component predictions before averaging.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/134-forest-and-extra-trees-averaging.png)

**3 · Check a row using trees that did not train on it**

**Out-of-bag (OOB) prediction** checks a training row using only trees whose bootstrap samples left it out. With suitable independent-row data, this can estimate performance on new rows. Related people, routes or time periods may need a different validation split.

<details>
<summary>Averaging, diversity, and variance</summary>

For trees with equal prediction variance $\sigma^2$ and common pairwise correlation $\rho$:

$$
\operatorname{Var}(\text{average})
=\rho\sigma^2+\frac{1-\rho}{T}\sigma^2
$$

This simplified formula explains the variance example in the table. It is not an exact uncertainty estimate for the fitted forest. More trees cannot remove an error pattern that all trees share.

</details>

**4 · Choose tree count, feature sampling and tree size**

More trees can make the average steadier, but need more computation. Too much feature randomness can weaken individual trees. There is no single forest slope: a feature change affects the average of the tree predictions. Mean-leaf forests normally stay within the observed target range. They do not fix leakage, biased data or unreliable extrapolation.

**5 · Check predictions on data not used for training**

Keep the fitted preprocessing and model fixed. Predict cases not used for training and compare the predictions with actual targets. Check **MAE/RMSE in target units**, a mean/median baseline and costly mistakes. Use validation to choose settings; do not use test labels for fitting.

<a id="ml-extra-trees"></a>
###### 4.1.1.2.3 · Extra Trees Regressor

**Extra Trees Regressor builds many trees using randomly chosen candidate split thresholds, then averages their predictions. This adds variation between trees and reduces split-search work. The algorithm still scores the proposed splits; it does not ignore the targets.**

**1 · Draw random candidate splits and score them**

Draw random candidate thresholds, then score them using the targets and choose among valid candidates. **Random thresholds and bootstrap sampling are separate choices.** In this example, each tree uses all rental rows without bootstrap sampling.

**2 · Train the trees and average their outputs for the new case**

| Stage | Supplied threshold | Leaf reached by the same query | Calculation / result |
| --- | ---: | --- | --- |
| Setup | Query: 68 m² | All trees use all six flats | Each illustrated tree has one split |
| Tree 1 | 52.2862 m² | Rents 30, 32, 34 | Mean **32** |
| Tree 2 | 35.3205 m² | Rents 22, 24, 30, 32, 34 | Mean **28.4** |
| Tree 3 | 49.4571 m² | Rents 24, 30, 32, 34 | Mean **30** |
| Ensemble | Average the three outputs | $(32+28.4+30)/3=30.1333$ | **About ₹30,133/month** |

**3 · Check what the extra randomness changes**

The right panel of the [forest comparison](#forest-comparison-plot) shows the resulting prediction regions. Extra randomness can reduce variance, but can also choose weaker splits and increase bias. It does not guarantee better accuracy.

Compare validation error, training cost, feature sampling, and number or weight of rows in a leaf. Record seeds and bootstrap settings. OOB evaluation is unavailable without bootstrap sampling. Interpretation remains an average of leaf predictions. [Forest and Extra Trees reference](https://scikit-learn.org/stable/modules/ensemble.html#forest).

**4 · Check predictions on data not used for training**

Keep the fitted preprocessing and model fixed. Predict cases not used for training and compare the predictions with actual targets. Check **MAE/RMSE in target units**, a mean/median baseline and costly mistakes. Use validation to choose settings; do not use test labels for fitting.

<a id="ml-gradient-boosting"></a>
###### 4.1.1.2.4 · Gradient Boosting Regressor

**Gradient Boosting Regressor builds trees one after another. Each new tree learns a correction for the current model, and we add a small part of that correction to the prediction. This helps when the current model still makes errors with a useful pattern.**

**1 · Choose the loss and a starting prediction**

The **loss** measures a prediction error. Its **negative gradient** gives a direction for reducing that error. With half-squared-error loss, this direction is the residual. A shallow tree learns which rows need similar corrections.

$$
r_{im}=-\frac{\partial L(y_i,F)}{\partial F}
=y_i-F_{m-1}(\mathbf x_i),
\qquad F_0=\bar y
$$

$$
F_m(\mathbf x)=F_{m-1}(\mathbf x)+\eta h_m(\mathbf x)
$$

$F_m$ = prediction after round $m$; $h_m$ = correction tree; $\eta$ = learning rate. Each new tree is fitted after updating the preceding model, rather than independently.

**2 · Fit a tree to current residuals and add its correction**

| Stage | Correction targets / setting | Update for the query | Training SSE |
| --- | --- | --- | ---: |
| Setup | Same rental data; query 68 m²; learning rate 0.3; one-split trees | Cut 55 separates the two correction groups | — |
| Start | Mean target 27 | Initial prediction **27** | **166** |
| Round 1 | Residuals −7, −5, −3, +3, +5, +7; leaf means −5, +5 | $27+0.3(5)=\mathbf{28.5}$ | **89.5** |
| Round 2 | New residuals −5.5, −3.5, −1.5, +1.5, +3.5, +5.5; leaf means −3.5, +3.5 | $28.5+0.3(3.5)=\mathbf{29.55}$ | **52.015** |

![Small residual corrections reshape the fitted rent function and change the query prediction over boosting rounds.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/135-boosting-residual-corrections.png)

**3 · Recalculate errors before fitting the next tree**

A different loss needs its own gradients and leaf-value calculation. The starting prediction is not always the mean, and a correction is not always a raw residual. Choose **learning rate, number of rounds and tree size** together. A smaller learning rate adds less of each correction and often needs more rounds.

Use validation error or early stopping to choose the number of rounds. Boosting can learn noise and unusual targets as well as useful patterns. A feature’s effect comes from changes in the sum of tree corrections, rather than one coefficient. [Gradient boosting reference](https://scikit-learn.org/stable/modules/ensemble.html#gradient-boosting).

**4 · Check predictions on data not used for training**

Keep the fitted preprocessing and model fixed. Predict cases not used for training and compare the predictions with actual targets. Check **MAE/RMSE in target units**, a mean/median baseline and costly mistakes. Use validation to choose settings; do not use test labels for fitting. Select the number of rounds with validation/early stopping; lower training SSE alone is not the stopping rule.

<a id="ml-xgboost"></a>
###### 4.1.1.2.5 · XGBoost Regressor

**XGBoost Regressor builds trees one after another using loss gradients and Hessians, which describe the error direction and curvature. It also penalizes complex trees and large leaf values, so a correction must improve the fit enough to justify its complexity.**

**1 · Calculate the error direction and curvature**

For half-squared loss, the gradient describes the current error direction and the Hessian describes curvature:

$$
g_i=F(\mathbf x_i)-y_i,\qquad h_i=1
$$

**2 · Calculate scores for candidate leaves and splits**

Aggregate them within a proposed leaf:

$$
G_j=\sum_{i\in j}g_i,\quad
H_j=\sum_{i\in j}h_i,\quad
v_j=-\frac{G_j}{H_j+\lambda}
$$

$v_j$ = leaf correction; $\lambda$ = L2 leaf penalty. Curvature and regularization help determine the correction's size.

**3 · Add the penalized tree correction to the prediction**

| Stage | Input / setting | Calculation | Result |
| --- | --- | --- | --- |
| Setup | Same rents; initial prediction 27; cut 55; $\eta=0.3$, $\lambda=1$, $\gamma=0$ | Half-squared loss has $h_i=1$ | One hand-worked round |
| Left leaf | Gradients 7, 5, 3 | $G=15$, $H=3$; $v=-15/(3+1)$ | **−3.75** |
| Right leaf | Gradients −3, −5, −7 | $G=-15$, $H=3$; $v=15/(3+1)$ | **+3.75** |
| Split score | Parent $G=0$ | $\tfrac12(225/4+225/4)-0$ | Gain **56.25**, before shrinkage |
| Query prediction | The 68 m² flat goes right | $27+0.3(3.75)=28.125$ | **₹28,125/month** |

![Row gradients are aggregated into leaves to calculate regularized corrections.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/136-newton-tree-gradient-and-leaf-values.png)

**4 · Compare gains and apply the tree-size rules**

<details>
<summary>Split gain, curvature, and complexity</summary>

For L2 leaf penalties and split charge $\gamma$:

$$
\mathrm{Gain}=\frac12\left[
\frac{G_L^2}{H_L+\lambda}
+\frac{G_R^2}{H_R+\lambda}
-\frac{(G_L+G_R)^2}{H_L+H_R+\lambda}
\right]-\gamma
$$

The parent term measures the improvement available without splitting. Subtract it so we do not credit a split for improvement the unsplit leaf could already make. $\gamma$ charges for adding a leaf. Compare the allowed cuts and enforce the minimum support and Hessian rules. Then scale the chosen correction by the learning rate.

</details>

With the same gradient and Hessian sums, a larger leaf penalty makes the correction smaller. A smaller learning rate adds less of that correction. Depth, number or weight of rows in a leaf, sampling, rounds and early stopping also affect the fit. Changing the loss changes its derivatives and updates.

Check whether the model uses exact or histogram split search and how it routes missing values. A large training split gain does not guarantee lower error on new data. [XGBoost objective and split derivation](https://xgboost.readthedocs.io/en/stable/tutorials/model.html).

**5 · Check predictions on data not used for training**

Keep the fitted preprocessing and model fixed. Predict cases not used for training and compare the predictions with actual targets. Check **MAE/RMSE in target units**, a mean/median baseline and costly mistakes. Use validation to choose settings; do not use test labels for fitting.

<a id="ml-lightgbm"></a>
###### 4.1.1.2.6 · LightGBM Regressor

**LightGBM Regressor groups feature values into bins to make split search faster. It builds boosted trees and usually splits the eligible leaf with the largest gain next. Binning saves work; leaf-wise growth focuses new splits where they can reduce the loss most.**

**1 · Group values into bins and add their gradients and Hessians**

Each bin stores sums of gradients and Hessians. Cumulative bin sums score candidate boundaries using the [same derivative-based logic](#ml-xgboost).

**2 · Compare bin boundaries and use the chosen leaf correction**

| Stage | Inputs / setting | Computation | Result |
| --- | --- | --- | --- |
| Setup | Same rents; current prediction 27; $\lambda=1$, $\eta=0.3$ | Use half-squared-loss derivatives | Same supplied root-cut comparison as XGBoost |
| Bin 30–40 | Rents 20, 22 | $G=7+5=12$, $H=2$ | Bin summary (12, 2) |
| Bin 50 | Rent 24 | $G=3$, $H=1$ | (3, 1) |
| Bin 60 | Rent 30 | $G=-3$, $H=1$ | (−3, 1) |
| Bin 70–80 | Rents 32, 34 | $G=-5-7=-12$, $H=2$ | (−12, 2) |
| Cut 55 | Sum bins on each side | Left (15, 3), right (−15, 3) | Leaf corrections **−3.75, +3.75** |
| Query prediction | 68 m² goes right | $27+0.3(3.75)$ | **28.125 → ₹28,125/month** |
| Separate leaf-growth illustration | Best eligible left gain 0.5; right gain 4.5 | Compare available improvements | Expand the right leaf first |

![Bin summaries reduce split-search work; a separate pair of supplied gains explains the next leaf-wise growth decision.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/137-lightgbm-bins-and-leaf-wise-choice.png)

These examples give the same root prediction because they use the same derivatives, cut, penalty and learning rate. Complete LightGBM and XGBoost fits can differ. The last row is a separate example of choosing which leaf grows next; those gains were not calculated from the earlier bins.

**3 · Choose the next leaf to split and limit tree size**

Choose **bin count, maximum leaves, depth and minimum rows per leaf**. Wide bins can hide useful cuts; leaf-wise growth can create very deep branches. When enabled, **GOSS** samples rows using gradient information, and **EFB** bundles sparse features that are suitably exclusive. These are optional efficiency methods, not steps every fit uses.

Tell the estimator which features are categorical and check its missing-value rules. Choose settings and stopping rounds using validation data that match the future use. [LightGBM histogram and growth mechanisms](https://lightgbm.readthedocs.io/en/stable/Features.html).

**4 · Check predictions on data not used for training**

Keep the fitted preprocessing and model fixed. Predict cases not used for training and compare the predictions with actual targets. Check **MAE/RMSE in target units**, a mean/median baseline and costly mistakes. Use validation to choose settings; do not use test labels for fitting.

<a id="ml-catboost"></a>
###### 4.1.1.2.7 · CatBoost Regressor

**CatBoost Regressor builds boosted trees and has methods for categorical features, such as neighborhood. Its ordered target statistics avoid using a training row’s own target in that row’s category statistic. Under its common symmetric-tree policy, every node at the same depth asks the same question.**

**1 · Build category statistics without using the row’s own target**

restrict which earlier training labels contribute to a row's category feature. Smoothing provides a starting value when little history exists:

$$
z_i=\frac{\text{sum of permitted earlier flags}+a p_0}
{\text{number of permitted earlier category rows}+a}
$$

$z_i$ = category input statistic; $p_0$ = prior mean; $a$ = prior weight. The illustration turns rental targets into premium-rent flags, as a simplified example of a target-derived category statistic.

**2 · Calculate the category feature and follow the example tree**

| Stage | Input / setting | Calculation | Result |
| --- | --- | --- | --- |
| Category setup | One neighborhood; ordered rents 30, 22, 34; premium if rent > 27 | Flags 1, 0, 1; prior mean 0.5, weight 2 | Exclude the current row's flag from its own statistic |
| First training row | No earlier category rows | $(0+2(0.5))/(0+2)$ | **0.5** |
| Second training row | Earlier flag sum 1; earlier row count 1 | $(1+2(0.5))/(1+2)$ | **0.6667** |
| Third training row | Earlier flag sum 1; earlier row count 2 | $(1+2(0.5))/(2+2)$ | **0.5** |
| Supplied symmetric tree | Depth 0: area > 55? Depth 1 in both branches: bedrooms > 2? | Query: area 68, bedrooms 1 → answers Yes, No | Bits **1, 0** |
| Leaf lookup | Supplied corrections [−2, 0, 3, 5] | Index $=2(1)+0=2$ | Correction **+3** |
| Add tree correction | Initial rent 27, learning rate 0.1 | $27+0.1(3)=27.3$ | **₹27,300/month** |

![Earlier-row category statistics exclude the current target; a symmetric tree routes the query to its supplied correction leaf.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/138-catboost-ordered-statistics-and-symmetric-tree.png)

**3 · Keep category preparation, training and prediction separate**

The category statistic is an **input feature**, not predicted rent. The table first calculates this feature, then follows a supplied tree. A full fit learns the transformations, splits and leaf values. Real CatBoost transformations may put regression targets into bins and build several statistics.

**Ordered boosting**, when enabled, addresses prediction shift between training and new data. It is different from ordered category statistics. Symmetric trees ask the same question across a level; CatBoost also has other growth policies.

Build category statistics without validation or test labels. Check rare and unseen categories, subgroup errors, depth, regularization and early stopping. Category handling does not remove every source of leakage or overfitting. Feature changes still act through the paths and corrections of the fitted trees. [Training stages](https://catboost.ai/docs/en/concepts/algorithm-main-stages), [category transformations](https://catboost.ai/docs/en/concepts/algorithm-main-stages_cat-to-numberic).

**4 · Check predictions on data not used for training**

Keep the fitted preprocessing and model fixed. Predict cases not used for training and compare the predictions with actual targets. Check **MAE/RMSE in target units**, a mean/median baseline and costly mistakes. Use validation to choose settings; do not use test labels for fitting. Keep validation/test labels out of category statistics; inspect rare and unseen category behavior.

<a id="ml-hist-gradient-boosting"></a>
###### 4.1.1.2.8 · Histogram Gradient Boosting Regressor

**Histogram Gradient Boosting Regressor groups feature values into bins, then learns tree corrections from the loss gradients and Hessians. Bins make training faster but can hide a useful split inside a bin. Here we use the name for scikit-learn’s estimator; LightGBM and histogram XGBoost use related ideas.**

**1 · Build bins from training data and list the allowed cuts**

Binning reduces repeated comparisons across distinct feature values. It also limits which cuts we can try: faster search can lose detail. The next table uses the [same rows and derivative convention](#ml-xgboost) to show this trade-off. [same count of rows and derivative convention](#ml-xgboost).

**2 · Score the available cuts and add a correction**

| Stage | Input / allowed boundary | Calculation | Result |
| --- | --- | --- | --- |
| Coarse bin setup | Area bins [30, 40], [50, 60], [70, 80] | Boundaries 45 and 65 are allowed | Best raw-data cut 55 is unavailable |
| Shared fitting setup | Current rent 27; $\lambda=1$, $\gamma=0$, $\eta=0.3$ | Half-squared-loss gradients and curvature | Compare regularized split gains |
| Cut 45 | Left $(G,H)=(12,2)$; right (−12,4) | $\tfrac12(144/3+144/5)$ | Gain **38.4** |
| Cut 55, excluded | Left (15,3); right (−15,3) | $\tfrac12(225/4+225/4)$ | Gain **56.25** |
| Cut 65 | Left (12,4); right (−12,2) | $\tfrac12(144/5+144/3)$ | Gain **38.4** |
| Query with coarse cut 45 | Choose smaller cut in the tie; 68 m² goes right | Correction $=12/(4+1)=2.4$; rent $=27+0.3(2.4)$ | **27.72 → ₹27,720/month** |
| Query with fine cut 55 | For comparison, permit the exact candidate | Correction $=15/(3+1)=3.75$; rent $=27+0.3(3.75)$ | **28.125 → ₹28,125/month** |

![Coarse bins exclude a useful exact threshold and change the one-round fitted prediction.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/139-histogram-candidate-cuts-and-predictions.png)

**3 · Check the bin size and the settings used in the example**

The example gives the bins and states how to break a tie. These are not library defaults. A real fit may use different bins, minimum number or weight of rows in a leaf or stopping rules, so it can produce a different tree.

Build the bin mapping from training data and reuse it for validation and prediction. Tune **maximum bins, rows per leaf, leaves/depth, L2 penalty and rounds**. More bins allow finer cuts but need more work. Binning does not itself prevent overfitting. Native missing/category support still needs the right feature types and settings.

The output remains the initial prediction plus scaled tree corrections. Choose the loss for the target and decision; histogram training need not be the best choice for every tiny dataset. [Estimator reference](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.HistGradientBoostingRegressor.html).

**4 · Check predictions on data not used for training**

Keep the fitted preprocessing and model fixed. Predict cases not used for training and compare the predictions with actual targets. Check **MAE/RMSE in target units**, a mean/median baseline and costly mistakes. Use validation to choose settings; do not use test labels for fitting.

<a id="ml-tree-comparison"></a>
###### 4.1.1.2.9 · Compare tree models and check real-world behavior

| Model | Problem it addresses | Main mechanism | Remaining limitation |
| --- | --- | --- | --- |
| **Decision tree** | Thresholds, interactions, and local behavior | Route feature questions to a leaf | Greedy splits; instability; tiny-leaf overfitting |
| **Random forest** | High variance of a single tree | Average varied bootstrap/feature-sampled trees | Correlated errors, computation, limited extrapolation |
| **Extra Trees** | Similar tree choices and expensive threshold search | Random candidate thresholds plus averaging | Extra randomness can increase bias |
| **Gradient boosting** | Predictable errors left by the current model | Sequential loss-reducing corrections | Can learn noise; rate/rounds need tuning |
| **XGBoost** | Correction fitting with complexity and computational controls | Derivative-based leaf/split scores and penalties | Local gain is not a validation guarantee |
| **LightGBM** | Large split searches and targeted tree growth | Histograms and commonly leaf-wise expansion | Coarse bins or deep weakly supported branches |
| **CatBoost** | Useful categories with target-leakage/prediction-shift concerns | Category-aware transformations and configured boosting/grow policies | Rare-category errors and leakage still require checks |
| **Histogram GB** | Cost of repeatedly searching continuous values | Binned derivative summaries | Search resolution versus cost |

The worked examples explain mechanisms. Their predictions are not a ranking of model quality: tree counts, constraints, and supplied settings differ.

| Shared check | What to do |
| --- | --- |
| Validation | Respect time, person, or group structure; fit preprocessing and category statistics using permitted training information. |
| Errors | Compare held-out MAE/RMSE and decision costs; inspect expensive errors and subgroup support. |
| Feature importance | Impurity importance can favor features with many candidate splits. Held-out permutation importance can help, but correlation complicates both. Importance is not causation. |
| Uncertainty | Tree-to-tree spread is not automatically a calibrated prediction interval. Validate interval coverage separately. |
| Extrapolation | Mean-leaf trees/forests use known target averages. Boosted sums may exceed the training target range without reliably extending a feature trend. |
| Deployment | Monitor feature ranges, missing values, category changes, and errors. |


<a id="ml-svr"></a>
##### 4.1.1.3 · Support Vector Regression

**Support Vector Regression (SVR) predicts a numerical target while allowing small errors within a chosen tolerance. It penalizes errors beyond that tolerance and also controls model complexity. This can help when we do not need the prediction to follow every small timing change.**

**Training:** choose a kernel → set the tolerance and penalty → learn the function → predict unseen deliveries. The kernel controls the available shapes; it does not choose the correct settings for us.

**The epsilon tube and loss function**

$$
e_i=y_i-f(\mathbf{x}_i),\qquad
L_\epsilon(e_i)=\max(0,|e_i|-\epsilon)
$$

Here, $\mathbf{x}_i$ is a training feature vector, $y_i$ its actual target, $f(\mathbf{x}_i)$ its prediction, and $e_i$ its residual. $\epsilon$ is the tolerated error in target units. The tube extends $\epsilon$ above and below the prediction.

![Epsilon-insensitive loss is zero inside the tolerance and grows linearly outside it; a wider tolerance ignores more small residuals.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/141-svr-epsilon-insensitive-loss.png)

**Loss** measures the excess error for one row. The **training objective** combines all row losses with a complexity penalty:

$$
\min_{\mathbf{w},b}\;J
=\frac12\|\mathbf{w}\|^2
+C\sum_{i=1}^{n} L_\epsilon\!\left(y_i-[\mathbf{w}^{\mathsf T}\phi(\mathbf{x}_i)+b]\right)
$$

$\mathbf{w}$ contains fitted coefficients in the feature space defined by $\phi$; $b$ is the intercept; $n$ is the training-row count; $C>0$ sets the penalty for excess errors. This uses a **sum-loss convention**; an average-loss formula needs a corresponding change in the penalty scale.

| Choice | What changes | What it does not promise |
| --- | --- | --- |
| Larger $C$ | More pressure to reduce training violations relative to the norm penalty | Better unseen predictions or zero error |
| Larger $\epsilon$ | A wider zero-loss region; often fewer support vectors | A fixed support count or a more accurate model |
| Kernel | Straight or nonlinear relationships in the original features | A sensible shape outside the observed range |
| Feature scaling | Distances, dot products, and the meaning of kernel settings | Removal of irrelevant features or data leakage |

**Support vectors and prediction**

$$
\widehat y=f(\mathbf{x})
=b+\sum_{i\in\mathcal S} a_i K(\mathbf{z}_i,\mathbf{x}),
\qquad a_i=\alpha_i-\alpha_i^*
$$

$\mathbf{x}$ is the new case; $\mathcal S$ indexes support vectors; $\mathbf{z}_i$ is a support vector; $K$ is the kernel; $a_i$ is its learned **signed coefficient**. The optimizer learns these coefficients together. They are not probabilities or averages of target values.

The tables round fitted values for reading. Final predictions use the unrounded values. These small datasets show the calculation; they do not tell us how well the model predicts future cases.

Rows strictly inside the tube usually have zero prediction coefficient. Boundary or outside rows can affect the fit. Ties and numerical tolerance can change the exact support set. Support vectors are **training rows**, not selected features.

For these standard kernels, the training problem is convex, so a local optimum is also a global optimum of that problem. Kernel SVR commonly uses a quadratic-programming solver such as LIBSVM. It does not fit by OLS. A low training cost still needs a validation check. [official SVR explanation](https://scikit-learn.org/stable/modules/svm.html#regression).

**The tube is an allowed error range, not a confidence or prediction interval.** SVR does not need normal residuals or constant error variance just to calculate a fit. It still needs useful features, data that represent future cases and a suitable validation split.

<a id="ml-linear-svr"></a>
###### 4.1.1.3.1 · Linear SVR

**Linear SVR fits a straight prediction function. It ignores errors inside the epsilon tolerance and penalizes larger errors, along with a coefficient penalty. Use it when a roughly linear relationship makes sense but small errors do not need correction.**

**1 · Prepare the features and choose a linear kernel**

For one delivery-distance feature:

$$
K(z,x)=zx,\qquad f(x)=wx+b,
\qquad w=\sum_{i\in\mathcal S}a_i z_i
$$

$x$ is the new distance, $z_i$ a support delivery's distance, and $w$ the resulting slope. A one-unit increase in distance changes the prediction by $w$ target units. The intercept is the prediction at zero distance; it may have little practical meaning outside the training range.

**2 · Learn the support coefficients and calculate the new prediction**

| Step | Data or calculation | Result |
| --- | --- | --- |
| Completed rides | Distance km → actual minutes | $1\to2;\;2\to3;\;3\to5$ |
| Settings and new ride | Linear kernel; $C=10$; $\epsilon=0.2$ min; query $x=2.5$ km | Raw km retained to make the arithmetic readable |
| Candidate A | $f(x)=x+1$; training predictions $(2,3,4)$; excess losses $(0,0,0.8)$ | $J=\tfrac12(1)^2+10(0.8)=8.5$ |
| Fitted candidate B | $f(x)=1.5x+0.3$; predictions $(1.8,3.3,4.8)$; excess losses $(0,0.1,0)$ | $J=\tfrac12(1.5)^2+10(0.1)=2.125$ |
| Support at $z=1$ | Learned $a=4.25$; $K=1(2.5)=2.5$ | Contribution $=10.625$ |
| Support at $z=2$ | Learned $a=-10$; $K=2(2.5)=5$ | Contribution $=-50$ |
| Support at $z=3$ | Learned $a=5.75$; $K=3(2.5)=7.5$ | Contribution $=43.125$ |
| New prediction | Add support contributions and fitted intercept | $10.625-50+43.125+0.3=\mathbf{4.05\text{ min}}$ |
| Interpret the line | $w=4.25(1)-10(2)+5.75(3)=1.5$ | An additional km adds $1.5$ predicted minutes; the zero-distance prediction is $0.3$ min |

The candidate lines show how the training cost is compared. The solver does not try every possible line. It learns support coefficients through optimization; delivery times are targets, not the weights in the prediction sum.

![Linear SVR fitted to courier rides, showing the straight function, epsilon tube, support deliveries, and the new prediction.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/142-linear-svr-fit-and-tube.png)

**OLS and linear SVR can both fit a straight line.** OLS minimizes squared residuals. SVR ignores errors inside its tube, penalizes excess absolute error and controls the coefficient norm. Large residuals have less pull than with squared loss, but outliers and unusual feature values can still affect SVR.

Choose $C$ and $\epsilon$ using validation errors. With several features, fit scaling inside the training folds. If the observed relationship bends, a straight prediction function may underfit.

This example uses `SVR(kernel="linear")`. `LinearSVR` is a different implementation with its own loss and intercept settings, so the two need not return the same fit.

**3 · Check predictions on data not used for training**

Keep the fitted preprocessing and model fixed. Predict cases not used for training and compare the predictions with actual targets. Check **MAE/RMSE in target units**, a mean/median baseline and costly mistakes. Use validation to choose settings; do not use test labels for fitting. Tune the kernel/penalty settings using target-unit validation errors. A tube or support-vector count is not an uncertainty interval.

<a id="ml-polynomial-svr"></a>
###### 4.1.1.3.2 · Polynomial SVR

**Polynomial SVR uses a polynomial kernel to fit curved relationships. It keeps the SVR tolerance and penalty, but can let delivery time rise faster as distance grows instead of using one fixed rate.**

**1 · Prepare the features and choose a polynomial kernel**

$$
K(\mathbf{z},\mathbf{x})
=(\gamma\mathbf{z}^{\mathsf T}\mathbf{x}+r)^d
$$

$d$ is the polynomial degree, $\gamma$ scales the dot product, and $r$ is the kernel offset (`coef0`). The kernel represents polynomial features and, for multiple features, interactions without requiring their explicit expansion. It remains linear in the mapped feature-space coefficients.

**2 · Learn the support coefficients and calculate the new prediction**

| Step | Data or calculation | Result |
| --- | --- | --- |
| Data and query | Distance km → minutes: $1\to2;\;2\to3;\;3\to5$; query $2.5$ km | Same teaching problem as linear SVR |
| Settings | $C=10$; $\epsilon=0.2$ min; $d=2$; $\gamma=0.5$; $r=1$ | $K(z,x)=(0.5zx+1)^2$ |
| Support at $z=2$ | Learned $a\approx-0.220690$; $K=(0.5(2)(2.5)+1)^2=12.25$ | Contribution $\approx-2.703448$ |
| Support at $z=3$ | Learned $a\approx0.220690$; $K=(0.5(3)(2.5)+1)^2=22.5625$ | Contribution $\approx4.979310$ |
| New prediction | Add contributions and intercept $b\approx1.655172$ | $-2.703448+4.979310+1.655172\approx\mathbf{3.931034\text{ min}}$ |
| Expanded fitted curve | $f(x)\approx1.655172+0.220690x+0.275862x^2$ | No single constant slope in the original distance feature |
| Local interpretation | $f'(x)\approx0.220690+0.551724x$; evaluate at $x=2.5$ | Local rate $\approx1.6$ min/km; this is not the exact change over a whole additional km |

Coefficients are rounded for display; the prediction uses their unrounded values. A non-support row was still part of training even though its final term in the support sum is zero.

![Polynomial SVR fits a curve; a second plot shows how signed support contributions plus the intercept form the query prediction.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/143-polynomial-svr-and-contributions.png)

**Polynomial OLS and polynomial SVR can both fit curves.** Their costs differ: OLS uses squared residuals; SVR uses its tolerance and norm penalty. Degree, scaling, gamma and the kernel offset affect the fit. A high degree can make sharp bends or extreme predictions outside the training range. Start with a modest degree and validate.

**3 · Check predictions on data not used for training**

Keep the fitted preprocessing and model fixed. Predict cases not used for training and compare the predictions with actual targets. Check **MAE/RMSE in target units**, a mean/median baseline and costly mistakes. Use validation to choose settings; do not use test labels for fitting. Tune the kernel/penalty settings using target-unit validation errors. A tube or support-vector count is not an uncertainty interval.

<a id="ml-rbf-svr"></a>
###### 4.1.1.3.3 · RBF SVR

**RBF SVR uses distance-based similarities to fit a nonlinear prediction function. Nearby training cases have stronger kernel similarity. This can capture changing patterns without choosing a polynomial degree.**

**1 · Prepare the features and choose an RBF kernel**

$$
K(\mathbf{z},\mathbf{x})
=\exp\!\left(-\gamma\|\mathbf{z}-\mathbf{x}\|^2\right)
$$

$\gamma>0$ controls how quickly similarity falls with squared feature distance. Larger $\gamma$ makes each support example's influence more local. Smaller $\gamma$ spreads influence more broadly. The effect depends strongly on feature scaling.

**2 · Learn the support coefficients and calculate the new prediction**

| Step | Data or calculation | Result |
| --- | --- | --- |
| Data and query | Distance km → minutes: $1\to2;\;2\to3;\;3\to5$; query $2.5$ km | Predict delivery minutes |
| Settings | $C=10$; $\epsilon=0.2$ min; $\gamma=0.5$ | $K(z,x)=\exp[-0.5(z-x)^2]$ |
| Support at $z=1$ | $a\approx-1.080469$; $K=\exp[-0.5(1-2.5)^2]\approx0.324652$ | Contribution $\approx-0.350777$ |
| Support at $z=2$ | $a\approx-0.846009$; $K\approx0.882497$ | Contribution $\approx-0.746600$ |
| Support at $z=3$ | $a\approx1.926477$; $K\approx0.882497$ | Contribution $\approx1.700110$ |
| New prediction | Add contributions and fitted intercept $b\approx3.532878$ | $-0.350777-0.746600+1.700110+3.532878\approx\mathbf{4.135612\text{ min}}$ |
| Read the influence | The supports at $2$ and $3$ km have equal similarity to the query | Different signed coefficients give different contributions; this is not a neighbor average |

![RBF SVR courier curve and epsilon tube; the adjacent plot shows that larger gamma makes support similarity decay faster with distance.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/144-rbf-svr-and-gamma.png)

There is no one global feature slope. For a single feature, the local rate of change is:

$$
f'(x)=\sum_{i\in\mathcal S}
a_i[-2\gamma(x-z_i)]K(z_i,x)
$$

This derivative describes a small change near the current feature value. It does not show a causal effect. With several features, change one while holding the rest fixed, and check that the resulting feature combination is realistic.

Tune $C$, $\gamma$ and $\epsilon$ together. A very local kernel can follow noise; a broad kernel can miss useful detail. Far from all support vectors, kernel terms approach zero and predictions approach $b$. This does not extend a reliable trend. Many support vectors increase storage and prediction time, and standard kernel SVR can be costly on large datasets.

**3 · Check predictions on data not used for training**

Keep the fitted preprocessing and model fixed. Predict cases not used for training and compare the predictions with actual targets. Check **MAE/RMSE in target units**, a mean/median baseline and costly mistakes. Use validation to choose settings; do not use test labels for fitting. Tune the kernel/penalty settings using target-unit validation errors. A tube or support-vector count is not an uncertainty interval.

<a id="ml-nu-svr"></a>
###### 4.1.1.3.4 · Nu-SVR

**Nu-SVR uses a parameter called $\nu$ to help determine the tube width during training, instead of asking us to choose $\epsilon$ directly. This helps when a tolerance in target units is hard to choose. We still choose a kernel and penalty $C$.**

**1 · Prepare the features and choose nu and the kernel**

$\nu$ lies in $(0,1]$. Under the standard nondegenerate conditions, it gives an upper bound on the fraction of training errors outside the tube and a lower bound on the support-vector fraction. Numerical tolerance and degenerate solutions need care. **It is not an accuracy percentage or an exact support-vector count.** See the [NuSVR documentation](https://scikit-learn.org/stable/modules/generated/sklearn.svm.NuSVR.html).

Prediction still uses the support-vector sum. $\nu$ changes the training formulation; it is not another kernel. Linear, polynomial, or RBF kernels can be used.

**2 · Learn the support coefficients and calculate the new prediction**

| Step | Data or calculation | Result |
| --- | --- | --- |
| Data and query | Distance km → minutes: $1\to2;\;2\to3;\;3\to5$; query $2.5$ km | Same observed rides |
| Settings | RBF; $\gamma=0.5$; $C=1$; $\nu=0.5$ | $C$ intentionally differs from the previous examples; this is not a ranking of model quality |
| Support at $z=1$ | Learned $a=-0.75$; $K\approx0.324652$ | Contribution $\approx-0.243489$ |
| Support at $z=3$ | Learned $a=0.75$; $K\approx0.882497$ | Contribution $\approx0.661873$ |
| New prediction | Add contributions and $b=3.5$ | $-0.243489+0.661873+3.5\approx\mathbf{3.918383\text{ min}}$ |
| Training predictions | At distances $(1,2,3)$ km | $(2.851501,\;3.5,\;4.148499)$ minutes |
| Learned tolerance | Boundary residual magnitudes on the two free support vectors | $\epsilon\approx0.851501$ min; the middle row's absolute residual is $0.5$ min, inside the tube |
| Check the fractions | Support fraction $2/3\ge0.5$; outside-tube fraction $0\le0.5$ | Bounds hold here, allowing numerical tolerance at the boundaries |

Here we infer the tube width from residuals of free support vectors to show the calculation. A **free support vector** has a nonzero coefficient below its penalty bound in magnitude. Not every library exposes a fitted epsilon attribute.

![Nu-SVR learns a wider tube for the declared settings; two boundary deliveries are support vectors and the middle delivery lies inside.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/145-nu-svr-learned-tube.png)

Choose $\nu$, $C$ and kernel parameters using validation data. Choosing nu does not remove problems caused by scaling, noise or gaps in training coverage. Compare errors in target units, not only the number of support vectors.

**3 · Check predictions on data not used for training**

Keep the fitted preprocessing and model fixed. Predict cases not used for training and compare the predictions with actual targets. Check **MAE/RMSE in target units**, a mean/median baseline and costly mistakes. Use validation to choose settings; do not use test labels for fitting. Tune the kernel/penalty settings using target-unit validation errors. A tube or support-vector count is not an uncertainty interval.

<a id="ml-svr-comparison"></a>
###### 4.1.1.3.5 · Compare SVR variants and check the fit

| Variant | What changes from shared SVR | Suitable starting situation | Main caution |
| --- | --- | --- | --- |
| **Linear** | Dot-product kernel; straight function | Broadly linear pattern; a simpler baseline | Curved relationships can underfit |
| **Polynomial** | Polynomial degree and feature interactions | A modest polynomial shape is plausible | High-degree instability and extrapolation |
| **RBF** | Distance-based nonlinear kernel | Smooth patterns without a chosen polynomial degree | Scaling, joint tuning, and weak extrapolation |
| **Nu-SVR** | Learns tolerance through $\nu$; kernel still chosen separately | Directly choosing an epsilon is inconvenient | $\nu$ bounds are not performance on new data guarantees |

**Fit preprocessing on training rows → tune within suitable validation folds → refit the chosen pipeline → evaluate once on untouched test data.** Use time or group splits when deliveries share time periods, riders, or routes. Epsilon is in target units; changing target scale requires reconsidering penalty and tolerance settings.

Compare held-out MAE/RMSE and a simple baseline; inspect residuals against predictions, feature range, and important groups. A narrow tube or more support vectors does not prove a better model. For large datasets, compare scalable linear methods or kernel approximations rather than assuming a full kernel solver will be practical.

<a id="ml-neighbors"></a>
##### 4.1.1.4 · Nearest-neighbor regression models

**Neighbor methods predict from training cases with similar feature values. Similar deliveries may have similar times even when one global line does not fit well. The result depends on how we measure similarity.**

KNN averages local targets. Locally weighted regression fits a local relationship. Both keep training information for use at prediction time; fitting may also build a search index.

**Distance and preparation**

$$
d_{\text{Euclidean}}(\mathbf{x},\mathbf{z})
=\sqrt{\sum_{j=1}^{p}(x_j-z_j)^2},\qquad
d_{\text{Manhattan}}(\mathbf{x},\mathbf{z})
=\sum_{j=1}^{p}|x_j-z_j|
$$

$\mathbf{x}$ is the new feature vector, $\mathbf{z}$ a stored row, $j$ a feature, and $p$ the feature count. Minkowski distance generalizes these choices with a distance exponent. Here “distance” means difference between feature values; it is not necessarily road travel distance.

Fit imputation and scaling inside training folds. Otherwise, a large-unit feature can dominate similarity or preprocessing can leak validation information. Encode categories using a suitable representation and distance. With many irrelevant dimensions, neighbors can stop being meaningfully close: feature selection or dimension reduction must also be validated within training.

Neither method needs normal residuals just to produce a prediction. Both need enough relevant nearby training examples and a distance rule that reflects the problem.

<a id="ml-knn-regressor"></a>
###### 4.1.1.4.1 · K-Nearest Neighbors Regressor

**KNN Regressor finds the $k$ nearest training cases and averages their target values. It uses nearby examples to predict a number, so it can follow local patterns without fitting one global equation.**

**1 · Store the rides and choose a distance and weighting rule**

**Measure feature distances → select the nearest $k$ rows → combine their actual targets.** Neighbor selection uses features, not the unknown target of the new case.

$$
\widehat y(\mathbf{x})
=\frac{1}{k}\sum_{i\in N_k(\mathbf{x})}y_i
\quad\text{or}\quad
\widehat y(\mathbf{x})
=\frac{\sum_{i\in N_k(\mathbf{x})}\omega_i y_i}
{\sum_{i\in N_k(\mathbf{x})}\omega_i},
\qquad \omega_i=\frac{1}{d_i}
$$

$N_k(\mathbf{x})$ is the chosen neighbor set; $y_i$ its observed targets; $d_i$ the positive distance to the query; $\omega_i$ a nonnegative influence weight. The first formula gives equal weights; the second illustrates inverse-distance weighting.

**2 · Find nearest rides and combine their observed times**

| Step or stored ride | Data and calculation | Decision or result |
| --- | --- | --- |
| Query and settings | New ride $2.8$ km; $k=3$; absolute distance on this single feature | Predict minutes from nearby ride lengths |
| Old ride: $1$ km | Actual $10$ min; distance $\lvert1-2.8\rvert=1.8$ | Third nearest; select |
| Old ride: $2$ km | Actual $14$ min; distance $0.8$ | Nearest; select |
| Old ride: $4$ km | Actual $22$ min; distance $1.2$ | Second nearest; select |
| Old ride: $6$ km | Actual $34$ min; distance $3.2$ | Fourth nearest; exclude |
| Equal-weight prediction | $(14+22+10)/3$ | $\mathbf{15.333333\text{ min}}$ |
| Inverse-distance weights | For the selected rides $(2,4,1)$ km: $(1/0.8,1/1.2,1/1.8)$ | $(1.25,\;0.833333,\;0.555556)$ |
| Distance-weighted prediction | $(1.25(14)+0.833333(22)+0.555556(10))/(1.25+0.833333+0.555556)$ | $\mathbf{15.684211\text{ min}}$ using unrounded weights |
| Change only $k$, equal weights | $k=1\to14;\;k=2\to18;\;k=3\to15.333333;\;k=4\to20$ min | Neighbor count can materially change the answer; validate it |

![Selected neighbors determine the new delivery-time estimate; a second plot shows how changing k changes the prediction at the same query.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/146-knn-neighbors-and-k-choice.png)

**3 · Choose k without using test outcomes**

A small $k$ follows nearby detail but is sensitive to noise. A large $k$ smooths noise but can mix different local patterns. Choose $k$, the distance rule and weights together using validation folds. Regression does not require an odd $k$.

**4 · Check which neighbors support the prediction**

Show the chosen neighbors, their feature distances and their target contributions. KNN has no single global coefficient. With equal weights, a prediction can stay fixed until the neighbor set changes. With nonnegative weights, the average stays within the selected neighbors’ target range. It does not reliably extend a rising trend beyond the data.

Outlying targets can pull the average, and irrelevant features can distort distance. For inverse-distance weighting, zero distance needs a rule: scikit-learn uses only coincident neighbors when any exist. Neighbor ties may depend on row order or the chosen rule. A training row finding itself is not evidence of future accuracy.

Brute-force search, KD trees and Ball trees trade memory against search speed. Search trees often help less in high dimensions. Prediction can be costly because we keep the training rows. Variation between neighbors is not automatically a calibrated prediction interval. [KNN regression](https://scikit-learn.org/stable/modules/neighbors.html#nearest-neighbors-regression), [implementation details](https://scikit-learn.org/stable/modules/generated/sklearn.neighbors.KNeighborsRegressor.html).

**5 · Check predictions on data not used for training**

Keep the fitted preprocessing and model fixed. Predict cases not used for training and compare the predictions with actual targets. Check **MAE/RMSE in target units**, a mean/median baseline and costly mistakes. Use validation to choose settings; do not use test labels for fitting.

<a id="ml-local-regression"></a>
###### 4.1.1.4.2 · Locally Weighted Regression

**Locally Weighted Regression fits a weighted regression around each new case. Nearby training rows get more weight. We fit a new local line when the query changes, which helps when the relationship changes across the feature range.**

**1 · Give nearby rows more weight and choose the local fitting cost**

For a single-feature local linear fit with Gaussian weights:

$$
\omega_i(q)=\exp\!\left[-\frac{(x_i-q)^2}{2h^2}\right]
$$

$$
(a(q),b(q))
=\underset{a,b}{\operatorname{argmin}}
\sum_i\omega_i(q)[y_i-a-bx_i]^2,
\qquad \widehat y(q)=a(q)+b(q)q
$$

$q$ is the query feature value, $h>0$ the **bandwidth** in feature units, $x_i$ and $y_i$ the observed feature and target, and $\omega_i(q)$ the proximity weight. $a(q)$ and $b(q)$ are the intercept and slope fitted for this query. A smaller bandwidth concentrates weight more locally.

**Calculate weights → fit weighted least squares → predict at the query → refit when the query changes.** There is no single global line to reuse for every case.

**2 · Calculate weights, fit the local line and predict the fee**

| Step or parcel | Data and calculation | Result |
| --- | --- | --- |
| Query and settings | Added weight $q=1.5$ kg; $h=0.8$ kg; local straight-line fit | Zero added weight still has a packaging fee |
| Added weight $0$ kg | Fee ₹$10$; $\omega=\exp[-(0-1.5)^2/(2(0.8)^2)]$ | $\omega\approx0.172422$ |
| Added weight $1$ kg | Fee ₹$20$; same weighting rule | $\omega\approx0.822578$ |
| Added weight $2$ kg | Fee ₹$20$; same weighting rule | $\omega\approx0.822578$ |
| Added weight $3$ kg | Fee ₹$50$; same weighting rule | $\omega\approx0.172422$ |
| Weighted means | $\bar x_\omega=\sum\omega_i x_i/\sum\omega_i$; $\bar y_\omega=\sum\omega_i y_i/\sum\omega_i$ | $\bar x_\omega=1.5$ kg; $\bar y_\omega\approx₹21.732882$ |
| Local slope | $b=\sum\omega_i(x_i-\bar x_\omega)(y_i-\bar y_\omega)/\sum\omega_i(x_i-\bar x_\omega)^2$ | $10.345297/1.187186\approx8.714133$ ₹/kg |
| Local intercept | $a=\bar y_\omega-b\bar x_\omega$ | $a\approx₹8.661683$ |
| New prediction | $a+bq\approx8.661683+8.714133(1.5)$ | $\mathbf{₹21.732882}$ using unrounded values |
| Move the query | At $q=2.5$ kg with the same $h$, recompute all weights and refit | $a\approx-14.010599$; $b\approx20.226333$; prediction $\approx\mathbf{₹36.555234}$ |

![Local parcel-fee fit with marker sizes showing proximity weights; adjacent curves show that changing bandwidth changes the fitted smoothing function.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/147-local-regression-weights-and-bandwidth.png)

**3 · Read the local line and refit it for another query**

This slope describes the local line fitted around the current query. Moving the query changes the weights and coefficients. The slope is therefore not one global rate or necessarily the derivative of the complete smoothing curve. A negative local intercept outside the useful range does not mean a real negative packaging fee.

**4 · Choose the bandwidth and check nearby training data**

A narrow neighborhood may leave too few distinct feature values to fit a stable line. A broad neighborhood can hide local changes and resemble a global fit. Check nearby training data, especially at the edges. A local line can predict outside nearby target values, so extrapolation still needs care.

**LOESS and LOWESS** also fit low-degree local polynomials. They often choose a fraction of nearest rows and use distance weights that become zero beyond the neighborhood. Some versions add robust weights to reduce outlier influence. Our Gaussian-bandwidth example shows local weighted linear regression, not every LOESS implementation’s defaults. [NIST local regression guide](https://www.itl.nist.gov/div898/handbook/pmd/section1/pmd144.htm).

Use a stable weighted least-squares solver such as QR/SVD on square-root-weighted rows. Avoid forming a matrix inverse by hand. These weights describe closeness; they are not automatically inverse noise variances. Gaussian distance weights alone do not protect squared-error fitting from target outliers. Local fitting also takes prediction time and becomes harder with many features.

**5 · Check predictions on data not used for training**

Keep the fitted preprocessing and model fixed. Predict cases not used for training and compare the predictions with actual targets. Check **MAE/RMSE in target units**, a mean/median baseline and costly mistakes. Use validation to choose settings; do not use test labels for fitting.

<a id="ml-neighbor-comparison"></a>
###### 4.1.1.4.3 · Compare local methods

| Choice | KNN regression | Locally weighted regression |
| --- | --- | --- |
| Local information | Usually a selected neighbor count | A bandwidth or neighbor span with proximity weights |
| Prediction mechanism | Average the selected targets | Fit a local line or low-degree polynomial, then evaluate it |
| Learned slope | None | Query-specific local coefficients |
| Main tuning choices | $k$, metric, weights, and feature representation | Bandwidth/span, degree, metric, and feature representation |
| Main strength | Direct, inspectable case-based estimate | Adapts to local trends rather than only local averages |
| Main limitation | Abrupt changes, irrelevant dimensions, costly search | Sparse local fits, boundary behavior, costly repeated fitting |

The two worked examples use different data and target units; their predictions cannot be compared as scores. On the same real problem, use the same valid splits, compare held-out errors and a simple baseline, and inspect cases with weak neighborhood support. Tune preprocessing and neighborhood choices together. Neither similarity nor a local slope proves causation.


<a id="ml-ensembles"></a>
##### 4.1.1.5 · Ensemble regression methods

**An ensemble combines several models to make one prediction. One model may capture a pattern another misses. Combining them can help when their errors differ, but adding more models does not guarantee better predictions.**

| Method | How the models are combined | Main purpose |
| --- | --- | --- |
| **Voting / averaging** | Average independently fitted predictions with chosen weights | A simple combination of useful models |
| **Bagging** | Fit models on resampled training data, then average | Reduce instability of a high-variance learner |
| **Boosting** | Add learners sequentially to improve a loss | Correct patterns missed by the current ensemble |
| **Stacking** | Train another model on out-of-fold base predictions | Learn a useful combination |
| **Blending** | Train the combination on a separate holdout | A simpler holdout-based alternative to stacking |

The [tree-based section](#ml-tree-models) already explains random forests and gradient-boosting algorithms. Here we focus on combination methods that can also work beyond trees. No assumption of normally distributed residuals is needed to average predictions; data validity and error behavior still matter.

<a id="ml-voting"></a>
###### 4.1.1.5.1 · Voting Regressor

**Voting Regressor averages the numerical predictions of several fitted models. For example, we can combine a linear model’s broad trend with a tree’s local rules. Here “voting” means averaging numbers, not counting class labels.**

**1 · Train the base models and choose how to average them**

$$
\widehat y(\mathbf{x})
=\frac{\sum_{m=1}^{M}v_m f_m(\mathbf{x})}{\sum_{m=1}^{M}v_m}
$$

$M$ is the model count, $f_m(\mathbf{x})$ model $m$'s prediction for the same new case, and $v_m$ its chosen weight. With nonnegative weights and a positive weight sum, the result stays between the base predictions. Equal weights give a simple mean.

**Fit the base models on training data → predict the same case → average their outputs.** Each model can have its own preprocessing pipeline. Their predictions must refer to the same target and units; undo target transformations before averaging in the original units.

**2 · Combine example forecasts for the same case**


| Step | Calculation | Result |
| --- | --- | --- |
| Supplied base forecasts | Tree: $5$ rides; linear model: $7$ rides | Two forecasts for the same hour |
| Equal weighting | $(5+7)/2$ | $\mathbf{6\text{ expected rides}}$ |
| Chosen weights | Tree $v_1=1$; line $v_2=3$ | Normalized weights $0.25$ and $0.75$ |
| Weighted forecast | $(1(5)+3(7))/(1+3)$ | $\mathbf{6.5\text{ expected rides}}$ |
| Interpret the combination | Hold weights fixed; raise the line forecast by one ride | Combined forecast rises by $0.75$ ride |

Fractional expected demand is valid; it does not mean a fraction of a ride occurs. These are example forecasts, not evidence that one base model deserves more weight.

![Voting combines numerical forecasts; an illustrative residual plot shows how different model errors can partly cancel.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/148-voting-forecasts-and-errors.png)

**Use and limits:** try a simple average before a complex combiner. Models with nearly identical errors offer little diversity; a weak model can worsen the average. Choose any tuned weights on validation data, never on the final test labels. A disagreement between models is not automatically an uncertainty interval. See [VotingRegressor](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.VotingRegressor.html).

**3 · Check predictions on data not used for training**

Keep the fitted preprocessing and model fixed. Predict cases not used for training and compare the predictions with actual targets. Check **MAE/RMSE in target units**, a mean/median baseline and costly mistakes. Use validation to choose settings; do not use test labels for fitting. Tune any weights using validation; compare against the best individual learner, not just a weak baseline.

<a id="ml-bagging"></a>
###### 4.1.1.5.2 · Bagging Regressor

**Bagging Regressor trains several versions of a regressor on different samples drawn with replacement, then averages their predictions. This can reduce the instability of a model such as a decision tree, which may change a lot when a few training rows change.**

**1 · Draw training samples with replacement**

A **bootstrap sample** draws training rows with replacement: some appear repeatedly, while others are absent. The learners can train in parallel; they are not sequential error corrections.

**2 · Fit each learner and average its numerical output**

$$
\widehat y(\mathbf{x})=\frac1M\sum_{m=1}^{M}f_m(\mathbf{x})
$$

$f_m$ is fitted to bootstrap sample $m$, and $M$ is the number of fitted learners. We reuse [decision-tree splitting and leaf prediction](#ml-decision-tree) rather than change those mechanics.

**3 · Follow the sampled rows, leaf means and final average**


| Step or model | Sample and calculation | Result for a new $32\text{ m}^2$ flat |
| --- | --- | --- |
| Original area → rent data | $10\to20;\;20\to22;\;30\to24;\;40\to30;\;50\to32;\;60\to34$ | Six teaching flats |
| Settings | Three supplied bootstrap draws; each tree has maximum depth $1$ | A stump chooses one squared-error split |
| Tree 1 | Drawn areas $(20,10,60,20,30,10)$; fitted cut $45$ | Left-leaf mean $(22+20+22+24+20)/5=21.6$ |
| Tree 2 | Drawn areas $(60,40,20,40,10,40)$; fitted cut $30$ | Right-leaf mean $(34+30+30+30)/4=31$ |
| Tree 3 | Drawn areas $(50,20,30,50,20,20)$; fitted cut $40$ | Left-leaf mean $(22+24+22+22)/4=22.5$ |
| Bagged prediction | $(21.6+31+22.5)/3$ | $\mathbf{₹25.033333\text{ thousand/month}}$ |

![Bootstrap-trained rent stumps have different splits; averaging their predictions gives one rent estimate for the same flat.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/149-bagging-rent-predictions.png)

**4 · Check how the models differ and which rows were left out**

**Averaging helps more when the models do not make the same errors.** Under equal prediction variance and equal pairwise correlation at a fixed input:

$$
\operatorname{Var}(\overline f)
=\sigma_f^2\left[\rho+\frac{1-\rho}{M}\right]
$$

$\sigma_f^2$ is each learner's prediction variance across hypothetical training draws; $\rho$ is their pairwise correlation. Correlated variation remains even with many learners. Bagging does not automatically remove shared bias.

**Out-of-bag (OOB) evaluation** checks a row using only learners whose bootstrap samples left it out. With too few learners, some rows may have no useful OOB prediction. Related rows, time dependence or leaked preprocessing can make the estimate misleading.

**Bagging can wrap different regressors.** Random forests also choose random candidate features at tree splits. Bagging can sample features too, but that is a separate setting. More learners can steady the average but need memory and prediction time. Choose sample size, base-model complexity and model count. For time-series or related rows, use a suitable resampling method instead of blindly bootstrapping individual rows. [BaggingRegressor](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.BaggingRegressor.html).

**5 · Check predictions on data not used for training**

Keep the fitted preprocessing and model fixed. Predict cases not used for training and compare the predictions with actual targets. Check **MAE/RMSE in target units**, a mean/median baseline and costly mistakes. Use validation to choose settings; do not use test labels for fitting.

<a id="ml-stacking"></a>
###### 4.1.1.5.3 · Stacking Regressor

**Stacking Regressor trains a second model, called a meta-model, to combine predictions from the base models. The meta-model learns which predictions are useful together. Its training forecasts must come from base models that did not train on the same row’s target.**

**1 · Make out-of-fold predictions without using the row’s target**

1. Split the training rows into suitable folds.
2. Fit each base pipeline on the other folds; predict only the held-out fold.
3. Repeat until the eligible training rows have OOF forecasts from every base model.
4. Fit the meta-model on these forecast columns and the actual targets.
5. Refit base pipelines on all training rows. For a new case, pass their forecasts into the fitted meta-model.

**2 · Train the meta-model on the out-of-fold predictions**

$$
\widehat y(\mathbf{x})=g\!\left(f_1(\mathbf{x}),\ldots,f_M(\mathbf{x})\right)
$$

$f_m$ are the base models and $g$ is the meta-model. The worked example uses a ridge combiner:

$$
\min_{b,\mathbf{c}}\;
\sum_i(y_i-b-\mathbf{c}^{\mathsf T}\mathbf{p}^{\mathrm{OOF}}_i)^2
+\lambda\|\mathbf{c}\|^2
$$

$\mathbf{p}^{\mathrm{OOF}}_i$ is row $i$'s OOF forecast vector, $\mathbf{c}$ the learned combination coefficients, $b$ the intercept, and $\lambda$ the ridge penalty. Unlike convex averaging, these coefficients need not be nonnegative or sum to one.

![Stacking predicts each held-out fold using models fitted on the others; the plotted OOF forecasts become the meta-model's training features.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/150-stacking-oof-training.png)

**3 · Refit the base models and predict through the full stack**


| Area / step | Actual rent and fold | OOF tree forecast | OOF linear forecast |
| --- | --- | --- | --- |
| $10\text{ m}^2$ | $20$; held-out fold $1$ | $24$ | $18.8$ |
| $20\text{ m}^2$ | $22$; held-out fold $1$ | $24$ | $22$ |
| $30\text{ m}^2$ | $24$; held-out fold $2$ | $22$ | $26$ |
| $40\text{ m}^2$ | $30$; held-out fold $3$ | $23$ | $27.857143$ |
| $50\text{ m}^2$ | $32$; held-out fold $3$ | $34$ | $30.714286$ |
| $60\text{ m}^2$ | $34$; held-out fold $2$ | $32$ | $35.6$ |
| Fit settings | Three shuffled folds, seed $42$; tree depth $2$, seed $0$; OLS line | Meta-model ridge penalty $\lambda=1$ | Intercept unpenalized |
| Learned combiner | $g(p_T,p_L)\approx1.117301+0.132679p_T+0.833690p_L$ | Coefficients learned from OOF rows | Not chosen by hand |
| Refit base models; query $32\text{ m}^2$ | Base models now use all six training flats | New tree forecast $23$ | New line forecast $26.091429$ |
| New stacked prediction | $1.117301+0.132679(23)+0.833690(26.091429)$ | $\mathbf{25.921076}$ | Using unrounded fitted values |

This small fit shows the steps, not reliable model selection. Each combiner coefficient describes a change in one base forecast **with the others fixed**. If base forecasts are correlated, their individual coefficients may be unstable.

**The OOF prediction table trains the combiner; it does not evaluate the finished stack.** Use an outer validation split or an untouched final test set to check the whole process. Fit preprocessing within each base fold. Keep related groups together and preserve time order where needed. In a forward split, the first period may have no earlier data from which to make an OOF forecast.

A complex meta-model can overfit the forecast columns. Start with a simple regularized combiner. Refitting base models on more data can change the forecasts the combiner receives, so validate the full fitting and refitting process. [StackingRegressor](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.StackingRegressor.html).

**4 · Check predictions on data not used for training**

Keep the fitted preprocessing and model fixed. Predict cases not used for training and compare the predictions with actual targets. Check **MAE/RMSE in target units**, a mean/median baseline and costly mistakes. Use validation to choose settings; do not use test labels for fitting. Evaluate the entire stack in an outer split; the OOF table is training data for the combiner, not its final score.

<a id="ml-blending"></a>
###### 4.1.1.5.4 · Blending

**Blending trains a model to combine base-model predictions using a separate holdout set. The base models do not train on this set. It needs fewer fits than out-of-fold stacking, but leaves fewer rows for training the base models in this simple setup.**

**1 · Keep separate data for base models, the combiner and evaluation**

**A: fit base models → B: predict and fit the combiner → C: evaluate the whole system.** The blend set B is training data for the combiner; it is not the final test set.

![Blending separates base-model fitting, combiner fitting on a blend holdout, and evaluation on untouched test data.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/151-blending-data-roles.png)

**2 · Train the combiner using the blend-set predictions**

For a linear blend, prediction is $b+\sum_m c_m f_m(\mathbf{x})$: $c_m$ are learned coefficients and $b$ the fitted intercept. We use no intercept in this teaching calculation.

**3 · Pass a new case through base models and the combiner**


| Blend row or step | Tree forecast | Line forecast | Observed average / calculation |
| --- | --- | --- | --- |
| Holdout row A | $1$ | $2$ | $1.75$ rides |
| Holdout row B | $2$ | $1$ | $1.25$ rides |
| Holdout row C | $3$ | $4$ | $3.75$ rides |
| Holdout row D | $4$ | $3$ | $3.25$ rides |
| Fit the no-intercept OLS combiner | Learned coefficient $0.25$ | Learned coefficient $0.75$ | These supplied holdout forecasts recover the stated coefficients |
| Forecast a new hour | $5$ | $7$ | $0.25(5)+0.75(7)=\mathbf{6.5\text{ rides}}$ |

The table supplies dummy base forecasts; only the combiner is fitted here. In real blending, base models must produce the blend forecasts without training on the blend targets.

Use a blend holdout that represents future cases and is large enough to learn stable weights. Keep time order when it matters. In this simple setup, use the A-trained base models for prediction. Refitting on A+B changes what the combiner receives. Check that refitting strategy instead of silently changing the system.

**4 · Check predictions on data not used for training**

Keep the fitted preprocessing and model fixed. Predict cases not used for training and compare the predictions with actual targets. Check **MAE/RMSE in target units**, a mean/median baseline and costly mistakes. Use validation to choose settings; do not use test labels for fitting. The blend holdout trained the combiner; it cannot also serve as an untouched final test set.

<a id="ml-ensemble-comparison"></a>
###### 4.1.1.5.5 · Choose and evaluate an ensemble

| Choice | Combination learned from labels? | Additional data role | Main risk |
| --- | --- | --- | --- |
| Fixed voting | No; weights supplied | Validation if weights are tuned | Averaging shared mistakes |
| Bagging | Base learners are fitted; final average is fixed | Bootstrap draws; optional OOB estimates | Correlated learners or unsuitable resampling |
| Stacking | Yes, from OOF forecast columns | Inner OOF folds plus outer evaluation | Leakage or an overfit meta-model |
| Blending | Yes, from blend-set forecasts | Separate base-fit, blend-fit, and evaluation sets | Lost training data and holdout mismatch |

Compare the ensemble with the strongest single model on the same valid data split. Also check prediction time, memory, maintenance and errors in important groups. A small average-error improvement may not justify the extra work. These examples show how the methods work; they do not rank their accuracy.

<a id="ml-specialized"></a>
##### 4.1.1.6 · Specialized regression models

**Some regression models address a particular need, such as uncertain predictions, counts, a known direction of change or unusually large target errors.** Start with the target and the problem, then choose a suitable model.

<a id="ml-gaussian-process"></a>
###### 4.1.1.6.1 · Gaussian Process Regression

**Gaussian Process Regression (GPR) starts with a probability model for possible functions and updates it using observed data. It gives a predicted mean and model-based uncertainty. This can help when measurements are few or costly and uncertainty matters to the decision.**

**1 · Choose the prior mean, kernel and noise assumptions**

Choose a prior mean, covariance kernel and noise model. Use the observations to calculate the posterior mean and variance. For a **Gaussian process**, function values at any finite set of inputs follow a joint Gaussian distribution. The feature values themselves do not have to be normal.

**2 · Use the observed readings to update the function model**

For a Gaussian observation-noise model:

$$
f\sim\operatorname{GP}(m,k),\qquad
y_i=f(\mathbf{x}_i)+\varepsilon_i,\qquad
\varepsilon_i\sim\mathcal N(0,\sigma_n^2)
$$

$m$ is the prior mean function, $k$ a valid positive-semidefinite covariance kernel, and $\sigma_n^2$ the observation-noise variance. The example assumes independent, equal-variance Gaussian noise and fixed kernel settings.

$$
A=K+\sigma_n^2I,\qquad
A\boldsymbol\alpha=\mathbf y-\mathbf m
$$

$$
\mu_*=m(\mathbf{x}_*)+\mathbf{k}_*^{\mathsf T}\boldsymbol\alpha,
\qquad
s_f^2=k(\mathbf{x}_*,\mathbf{x}_*)-\mathbf{k}_*^{\mathsf T}A^{-1}\mathbf{k}_*
$$

$K_{ij}=k(\mathbf{x}_i,\mathbf{x}_j)$ is the training covariance matrix; $I$ is the identity matrix; $\mathbf m$ contains the prior mean at training inputs; $\mathbf{k}_*$ contains covariances between the query $\mathbf{x}_*$ and training inputs. $\mu_*$ is the posterior mean; $s_f^2$ is uncertainty about the underlying function. Solve linear systems in practice rather than explicitly form $A^{-1}$.

**3 · Calculate the new mean and the two kinds of uncertainty**


| Step | Settings or calculation | Result |
| --- | --- | --- |
| Observations | Outdoor temperature → energy: $20^\circ\mathrm C\to2$ kWh; $21^\circ\mathrm C\to3$ kWh | Query $20.5^\circ\mathrm C$ |
| Prior and kernel | $m(x)=2$ kWh; $k(x,z)=1\cdot\exp[-(x-z)^2/(2(1)^2)]$ | Signal variance $1\text{ kWh}^2$; length scale $1^\circ\mathrm C$ |
| Observation noise | $\sigma_n^2=0.1\text{ kWh}^2$ | Add noise only to the training diagonal |
| Covariance system | $A=\begin{bmatrix}1.1&0.606531\\0.606531&1.1\end{bmatrix}$; centered targets $[0,1]^{\mathsf T}$ | Solve $A\boldsymbol\alpha=[0,1]^{\mathsf T}$ |
| Learned contribution coefficients | $\boldsymbol\alpha\approx[-0.720242,\;1.306226]^{\mathsf T}$ | Signed coefficients are not probabilities |
| Query covariance | $\mathbf{k}_*\approx[0.882497,\;0.882497]^{\mathsf T}$ | Nearby readings inform the query |
| Posterior mean | $2+\mathbf{k}_*^{\mathsf T}\boldsymbol\alpha$ | $\mathbf{2.517129\text{ kWh}}$ |
| Latent uncertainty | $s_f^2\approx0.087270$; $s_f\approx0.295415$ kWh | Pointwise modeled $95\%$ interval $\mu_*\pm1.96s_f\approx[1.938116,3.096143]$ kWh |
| Future observed reading | $s_y^2=s_f^2+0.1\approx0.187270$ | Wider interval $\approx[1.668945,3.365314]$ kWh |

![Gaussian-process posterior mean and separate pointwise intervals for the underlying energy function and a future noisy meter reading.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/152-gp-mean-and-uncertainty.png)

**4 · Read what each interval describes**

Uncertainty about the underlying energy function differs from noise in a new meter reading. These intervals apply at one chosen feature value and depend on the model assumptions. They do not guarantee coverage of the entire curve or prove that real data will fall inside at the advertised rate.

**5 · Choose kernel settings and check where the model may fail**

**Length scale** controls how far influence extends across feature values. **Signal variance** controls prior function variation. **Noise variance** describes observation noise. We can fit these settings using log marginal likelihood, then check prediction errors and interval coverage on unused data. A wrong kernel, prior or noise model can give confident but wrong predictions.

With this RBF kernel, far from observations the mean returns toward the prior and uncertainty toward its prior level. The illustrated Gaussian model can assign negative energy values; physically constrained targets may need a suitable transformation or different likelihood. Dense exact GP fitting costs roughly $O(n^3)$ time and $O(n^2)$ memory; large datasets may need approximations. See the [Gaussian-process guide](https://scikit-learn.org/stable/modules/gaussian_process.html).

**GPR, SVR and Bayesian linear regression solve different problems.** GPR updates a probability model over functions. SVR minimizes a tolerance-based loss with regularization. Bayesian linear regression uses a chosen linear feature equation. Sharing a kernel name does not make their predictions or uncertainty equivalent.

**6 · Check predictions on data not used for training**

Keep the fitted preprocessing and model fixed. Predict cases not used for training and compare the predictions with actual targets. Check **MAE/RMSE in target units**, a mean/median baseline and costly mistakes. Use validation to choose settings; do not use test labels for fitting. Check interval coverage and width separately; a low point-error score does not establish reliable uncertainty.

<a id="ml-isotonic"></a>
###### 4.1.1.6.2 · Isotonic Regression

**Isotonic Regression fits a relationship that can only stay flat or move in a chosen direction as the feature increases. It helps when we know the response should be nondecreasing or nonincreasing but do not know its shape. It does not require a straight line.**

**1 · Sort the rows and choose the allowed direction**

For an increasing fit, first order the rows by the feature:

$$
\min_{\theta_1,\ldots,\theta_n}
\sum_{i=1}^{n}w_i(y_i-\theta_i)^2
\quad\text{subject to}\quad
\theta_1\le\theta_2\le\cdots\le\theta_n
$$

$y_i$ are observed targets, $\theta_i$ fitted values, and $w_i>0$ observation weights. Equal weights treat all rows equally. **Nondecreasing** permits flat regions; it does not require a strict increase at every point.

**2 · Merge neighboring blocks that break the chosen order**

**Sort by the feature, find neighboring blocks that break the chosen order, and merge them.** Give each merged block its weighted mean target. Repeat until all blocks follow the order. This is the **pool-adjacent-violators algorithm (PAVA)**. A merge can create another violation, so one pass is not always enough.

**3 · Calculate the merged means and predict between data points**


| Step or spend | Observed average bookings | Fitting action | Fitted value |
| --- | --- | --- | --- |
| ₹$100$ | $1$ | Start an ordered block | $1$ |
| ₹$200$ | $3$ | Conflicts with the next lower target | Pool with ₹$300$ |
| ₹$300$ | $2$ | Equal-weight pooled mean $(3+2)/2$ | $2.5$ at both ₹$200$ and ₹$300$ |
| ₹$400$ | $4$ | No remaining order violation | $4$ |
| Fitted sequence | $(1,3,2,4)\to(1,2.5,2.5,4)$ | Check all adjacent fitted blocks | Nondecreasing |
| Squared-error total | $(3-2.5)^2+(2-2.5)^2$ | The other fitted residuals are zero | $0.5$ |
| Query ₹$250$ | Interpolate between the fitted values at ₹$200$ and ₹$300$ | $2.5+(2.5-2.5)(250-200)/(300-200)$ | $\mathbf{2.5\text{ average bookings}}$ |

![Isotonic regression pools the decreasing booking pair into a flat block, then predicts from a nondecreasing fitted relationship.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/153-isotonic-pooling.png)

**4 · Check the chosen direction and the available data**

A flat block means the constrained fit does not support an increase inside that block. It does not prove advertising has no effect. Other factors may explain the pattern. The monotonic rule is a modeling choice, not evidence of cause and effect.

Check that the chosen direction makes sense before enforcing it. One increasing fit cannot represent a real rise-and-fall pattern. Standard one-dimensional isotonic regression uses one ordered predictor; it is not a general multifeature model. With sparse data, the fitted blocks can be unstable.

The fitted values follow the chosen order. To predict between observed feature values, we also need an interpolation rule. Scikit-learn uses linear interpolation and offers out-of-range choices such as clipping, returning missing values or raising an error. This example clips, so it does not extend a new trend beyond the observed spend. [IsotonicRegression](https://scikit-learn.org/stable/modules/generated/sklearn.isotonic.IsotonicRegression.html).

**5 · Check predictions on data not used for training**

Keep the fitted preprocessing and model fixed. Predict cases not used for training and compare the predictions with actual targets. Check **MAE/RMSE in target units**, a mean/median baseline and costly mistakes. Use validation to choose settings; do not use test labels for fitting.

<a id="ml-specialized-comparison"></a>
###### 4.1.1.6.3 · Match the model to the requirement

| Requirement | Model and existing notes | Check before choosing |
| --- | --- | --- |
| Smooth estimate with modeled uncertainty | [Gaussian Process Regression](#ml-gaussian-process) | Kernel, noise model, coverage, and dataset size |
| A justified direction of change | [Isotonic Regression](#ml-isotonic) | Monotonicity, local support, and out-of-range policy |
| Nonnegative event counts or rates | [Poisson regression](#ml-poisson) | Exposure, conditional mean structure, and overdispersion |
| Reduced influence of unusually large residuals | [Huber regression](#ml-huber) | Residual scale, threshold, and high-leverage feature outliers |

Poisson and Huber are already explained in the linear-model section, including their equations and worked examples. Their specialized uses are listed here without repeating those notes. The label “specialized” does not make these models better than simpler alternatives on every dataset.

<a id="ml-neural-regression"></a>
##### 4.1.1.7 · Neural networks for regression

**A regression neural network learns feature combinations through layers and produces a numerical prediction. Nonlinear hidden layers can learn patterns that a straight-line model misses. Choose the architecture, output layer and loss for the data and target.**

An **ANN** is an artificial neural network. An **MLP** is a feed-forward network with fully connected layers. A shallow MLP has one hidden layer; a deep network has multiple hidden layers. Depth alone does not guarantee better predictions.

<a id="ml-mlp-regressor"></a>
###### 4.1.1.7.1 · MLP Regressor — forward pass, loss, and learning

**MLP Regressor passes features through hidden layers with nonlinear activation functions, then combines the results into a numerical prediction. It can learn effects that depend on several features together, such as ad response changing between weekdays and weekends.**

**1 · Prepare the features, set starting weights and predict**

For one hidden layer:

$$
\mathbf z=W\mathbf x+\mathbf b,\qquad
\mathbf h=\operatorname{ReLU}(\mathbf z),\qquad
\widehat y=\mathbf v^{\mathsf T}\mathbf h+c
$$

$\mathbf x$ contains the prepared features, $W$ the input-to-hidden weights, $\mathbf b$ hidden biases, $\mathbf z$ hidden weighted sums, $\mathbf h$ activated values, $\mathbf v$ hidden-to-output weights, and $c$ the output bias. ReLU applies $\max(0,z)$ to each hidden sum. The displayed output uses the identity function: it returns the numerical sum directly.

![A two-feature neural network forms nonlinear hidden values and combines them into a booking estimate with an identity regression output.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/154-neural-regression-forward-architecture.png)

**Nonlinear activations let the network learn nonlinear relationships.** Stacking affine layers without a nonlinear activation still gives one affine function. More such layers alone do not add a curved relationship.

**2 · Compare prediction with target; compute gradients**

**Forward pass → loss → backpropagation → optimizer update → repeat over training batches.** For half squared-error loss and a gradient-descent update:

$$
L=\frac12(\widehat y-y)^2,\qquad
J=\frac1n\sum_{i=1}^{n}L_i+\lambda R(\Theta),\qquad
\Theta\leftarrow\Theta-\eta\nabla_\Theta J
$$

$y$ is the actual target; $L$ is one row's loss; $J$ averages row losses and optionally adds regularization $R$; $\lambda$ controls that penalty; $\Theta$ denotes trainable parameters; $\eta$ is the learning rate. **Backpropagation computes gradients using the chain rule; the optimizer uses them to change parameters.** They are different parts of training.

For the unregularized single-row example, write $e=\widehat y-y$:

$$
\frac{\partial L}{\partial\mathbf v}=e\mathbf h,\qquad
\frac{\partial L}{\partial c}=e,\qquad
\boldsymbol\delta=e\mathbf v\odot\mathbf 1_{\mathbf z>0}
$$

$$
\frac{\partial L}{\partial W}=\boldsymbol\delta\mathbf x^{\mathsf T},\qquad
\frac{\partial L}{\partial\mathbf b}=\boldsymbol\delta
$$

$\odot$ means elementwise multiplication; the indicator keeps the gradient for active ReLU units and sets it to zero for inactive units. $\boldsymbol\delta$ is the gradient with respect to hidden weighted sums. The example avoids the nondifferentiable zero point of ReLU.

**3 · Follow one prediction, loss calculation and weight update**


| Step | Parameters given for the example or calculation | Result |
| --- | --- | --- |
| Features and target | $200$ ad clicks; weekend flag $1$; actual bookings $y=3$ | Prepared features $\mathbf x=[2,1]^{\mathsf T}$; clicks expressed in hundreds |
| Initial parameters | $W=\begin{bmatrix}0.5&-0.2\\-0.3&0.8\end{bmatrix}$; $\mathbf b=[0.1,0]^{\mathsf T}$; $\mathbf v=[2,-1]^{\mathsf T}$; $c=0.5$ | Supplied to trace the mechanism, not claimed to be the final trained fit |
| Hidden weighted sums | $z_1=0.5(2)-0.2(1)+0.1$; $z_2=-0.3(2)+0.8(1)$ | $\mathbf z=[0.9,0.2]^{\mathsf T}$ |
| ReLU and prediction | $\mathbf h=[0.9,0.2]^{\mathsf T}$; $\widehat y=2(0.9)-1(0.2)+0.5$ | $\mathbf{2.1\text{ predicted bookings}}$ |
| One-row loss | $e=2.1-3=-0.9$; $L=\tfrac12(-0.9)^2$ | $L=0.405$ |
| Output gradients | $e\mathbf h=[-0.81,-0.18]^{\mathsf T}$; $\partial L/\partial c=-0.9$ | Compute using the initial parameters |
| Hidden gradients | $\boldsymbol\delta=[-1.8,0.9]^{\mathsf T}$; $\partial L/\partial W=\begin{bmatrix}-3.6&-1.8\\1.8&0.9\end{bmatrix}$ | $\partial L/\partial\mathbf b=[-1.8,0.9]^{\mathsf T}$ |
| Simultaneous update, $\eta=0.01$ | $W'=\begin{bmatrix}0.536&-0.182\\-0.318&0.791\end{bmatrix}$; $\mathbf b'=[0.118,-0.009]^{\mathsf T}$ | $\mathbf v'=[2.0081,-0.9982]^{\mathsf T}$; $c'=0.509$ |
| Recompute forward pass | Use all updated parameters | Prediction $\mathbf{2.387428}$; loss $\mathbf{0.187622}$; this row improves |
| A larger update from the same start | Use $\eta=0.1$ instead | Prediction $4.71038$; loss $1.462700$; overshooting makes this row worse |
| Interpret the initial model locally | While both ReLU units stay active: click effect $[2(0.5)+(-1)(-0.3)]/100$ | One extra click adds $0.013$ predicted booking locally, not everywhere |
| Interpret a binary feature | At the same $200$ clicks: weekday prediction $2.7$; weekend prediction $2.1$ | Exact weekend change $=-0.6$ booking; one unit switches off along the way |

The local feature gradient is $\mathbf v^{\mathsf T}\operatorname{diag}(\mathbf 1_{\mathbf z>0})W$. It can change when a hidden unit activates or switches off. Individual connection weights are therefore not global regression coefficients. These associations do not prove that buying another click causes the predicted booking increase.

![The booking loss changes after one gradient update; an adjacent diagram separates forward prediction, error comparison, and backward gradient calculation.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/155-neural-loss-and-backpropagation.png)

**4 · Train on more batches and use validation to choose when to stop**

Fit feature scaling using training data. If we transform the target, convert predictions back before reporting them. An **epoch** is one pass through the training data. A **batch** provides one gradient estimate. SGD or Adam uses these gradients to update parameters repeatedly. The loss is generally nonconvex, so different starting weights and learning rates can lead to different fits.

The network does not require a global straight-line relationship or normal residuals just to fit. It still needs useful features and training coverage of future cases. Compare new-data errors with a linear/tree baseline, check loss curves, try different seeds and inspect important groups. Use validation for early stopping. Penalties, smaller networks or suitable dropout can reduce overfitting; keep final test data out of these choices.

A ReLU unit that stays inactive can stop receiving gradients. Deep networks can also have gradients that become too small or too large. Tune the learning rate, starting weights, width, depth and regularization. Adding layers alone is not a fix. An identity output can predict negative bookings; choose a suitable output constraint if that is unacceptable. [supervised neural-network guide](https://scikit-learn.org/stable/modules/neural_networks_supervised.html).

**5 · Check predictions on data not used for training**

Keep the fitted preprocessing and model fixed. Predict cases not used for training and compare the predictions with actual targets. Check **MAE/RMSE in target units**, a mean/median baseline and costly mistakes. Use validation to choose settings; do not use test labels for fitting. Compare losses across epochs and seeds; undo target scaling before reporting errors or checking physical ranges.

<a id="ml-regression-heads"></a>
###### 4.1.1.7.2 · Match the regression output and loss to the target

**The output head is the last part of the network that turns hidden features into the prediction we need.** The head and loss together decide whether we estimate a mean, median, count, quantile or uncertainty.

**1 · Choose an output layer and loss for the target**

![Identity, softplus, and sigmoid output functions impose different numerical ranges on a regression prediction.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/156-regression-output-constraints.png)

| Target or output | Suitable head / loss | What to interpret and check |
| --- | --- | --- |
| Unrestricted continuous value | Identity output + squared error | Estimates a conditional mean under the squared-error objective; sensitive to large residuals |
| Median or less outlier-sensitive point estimate | Identity + absolute error, or a suitable robust loss | Absolute error targets a conditional median; Huber balances small and large errors |
| Positive value or count mean | Positive link such as exponential; Poisson loss when appropriate | Count means may be fractional; positivity does not establish a Poisson noise model or solve overdispersion |
| Bounded continuous fraction | Sigmoid, or a scaled sigmoid for known bounds, with a suitable regression loss | Keeps predictions in the chosen range; it is not automatically a classification probability |
| Conditional quantile | A quantile output trained with pinball loss | Specifies which part of the target distribution is predicted; check empirical quantile coverage and crossing |
| Mean and uncertainty scale | Mean head plus positive scale, trained with a specified distributional likelihood | Scale models that distribution's noise; check calibration and model assumptions |
| Several numerical targets | One output per target; suitable combined losses | Balance units/loss weights; sharing hidden layers can help or hurt different targets |

**2 · Turn the output score into the required prediction**

For a raw score $s$, identity returns $s$; softplus returns $\log(1+e^s)>0$; sigmoid returns $1/(1+e^{-s})\in(0,1)$. A positive scale head is useful for a distributional model, but a generic positive mean head can be used for other targets too.

The existing [Huber](#ml-huber), [Poisson](#ml-poisson), and [quantile](#ml-quantile) notes explain those loss ideas. Reuse the appropriate objective; the neural network changes how features are learned. Do not assume every library supports every head/loss combination. For example, [MLPRegressor](https://scikit-learn.org/stable/modules/generated/sklearn.neural_network.MLPRegressor.html) documents its supported loss-dependent outputs explicitly.

**A point prediction does not give an uncertainty interval.** A learned noise scale describes the chosen observation model, not all uncertainty about network parameters. Check interval coverage or use another justified uncertainty method.

**3 · Check predictions on data not used for training**

Keep the fitted preprocessing and model fixed. Predict cases not used for training and compare the predictions with actual targets. Check **MAE/RMSE in target units**, a mean/median baseline and costly mistakes. Use validation to choose settings; do not use test labels for fitting. For quantiles or intervals, evaluate their intended coverage/loss in addition to numerical point errors.

<a id="ml-sequence-regression"></a>
###### 4.1.1.7.3 · Sequence and spatial regression networks

**The architecture decides how a network reads the features; regression means that it predicts a number.** An MLP, CNN or RNN can all use a regression output head. They are architectures, not separate learning types alongside supervised learning.

**1 · Choose an architecture that fits the data structure**

![Architecture choices follow the feature structure: an MLP for tabular combinations, a recurrent or temporal network for ordered measurements, and a CNN for spatial patterns, each ending in a numerical head.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/158-neural-regression-data-architecture.png)

| Architecture | How information is used | Example and main check |
| --- | --- | --- |
| **MLP / deep feed-forward network** | Dense layers combine feature values | Rent from property features; compare with tabular tree baselines |
| **RNN** | Carries a hidden state through an ordered sequence | Next-hour demand; preserve sequence order and prevent future leakage |
| **LSTM / GRU** | Gated recurrent units control stored information | Longer time dependencies; gates can help without guaranteeing useful long-term memory |
| **Bidirectional recurrent network** | Reads a supplied sequence in both directions | Only use context available at prediction time; future target-period observations would leak information |
| **1D CNN / temporal CNN** | Shared filters learn local patterns in a sequence | Sensor-value prediction; use causal construction when future input is unavailable |
| **2D CNN** | Shared spatial filters extract image/grid features | Crop yield from images; avoid overlap between train/test locations or repeated subjects |

**2 · Read the history in order and update the hidden state**

A small demand model carries recent order history into its forecast:

$$
h_t=\tanh(w_x u_t+w_h h_{t-1}+b_h),
\qquad \widehat y=w_o h_T+b_o
$$

$u_t$ is the prepared order count at hour $t$; $h_t$ the hidden state; $h_0$ the initial state; $T$ the final observed hour; $w_x,w_h,w_o$ trainable weights; $b_h,b_o$ biases. The same recurrent weights are reused at every time step. $\tanh$ limits the hidden state to $(-1,1)$.

**3 · Calculate the forecast and convert it to the original units**


| Step | Supplied data or calculation | Result |
| --- | --- | --- |
| History and scaling | Recent hourly counts $(10,20,30)$ orders; divide counts by $10$ | Prepared inputs $(1,2,3)$ |
| Parameters given for the example | $h_0=0$; $w_x=0.5$; $w_h=0.4$; $b_h=0$; $w_o=2$; $b_o=0.5$ | Demonstrates a forward pass, not a fitted forecasting model |
| Hour 1 | $h_1=\tanh(0.5(1)+0.4(0))$ | $h_1\approx0.462117$ |
| Hour 2 | $h_2=\tanh(0.5(2)+0.4h_1)$ | $h_2\approx0.828974$ |
| Hour 3 | $h_3=\tanh(0.5(3)+0.4h_2)$ | $h_3\approx0.949981$ |
| Regression head | $\widehat y=2h_3+0.5$ in units of ten orders | $\widehat y\approx2.399963$ |
| Return to original units | Multiply by $10$ | $\mathbf{23.999627\text{ expected orders}}$ for the next hour |

![An unrolled recurrent model updates its hidden state across ordered demand observations, then uses the final state for a numerical forecast.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/157-recurrent-regression-unrolled.png)

**4 · Train shared weights without using unavailable future data**

Compare the forecast with the actual next-hour target. **Backpropagation through time** follows the error backward through the time steps and shared weights. Long chains can make gradients too small or too large. LSTM/GRU gates and gradient clipping can help. Hidden states are internal summaries, not order counts or causal effects.

Build each history window from information available before the forecast. Fit scaling on the training period and split by time and entity where needed. Overlapping windows can leak shared information across a careless split. A 2D CNN learns local spatial features through shared filters, summarizes them using pooling or flattening, and sends them to a numerical output head. The same filter weights are reused across locations.

The architecture diagrams show the regression paths. Full gate/filter derivations belong in the existing [RNN](../04-Deep-Learning/Deep-Learning.md#dl-rnn) and [CNN](../04-Deep-Learning/Deep-Learning.md#dl-cnn) chapters; the numerical target, loss, prediction flow, and regression-specific checks are captured here.

**5 · Check predictions on data not used for training**

Keep the fitted preprocessing and model fixed. Predict cases not used for training and compare the predictions with actual targets. Check **MAE/RMSE in target units**, a mean/median baseline and costly mistakes. Use validation to choose settings; do not use test labels for fitting. Use future periods kept out of training and appropriate entity splits; overlapping windows must not leak the forecast horizon.

<a id="ml-regression-family-comparison"></a>
###### 4.1.1.7.4 · Compare regression families on the real problem

| Family | Useful starting situation | Main tradeoff |
| --- | --- | --- |
| Linear / regularized models | A clear baseline with interpretable feature relationships | Feature design and limited raw-feature shape |
| Trees / tree ensembles | Thresholds and nonlinear tabular interactions | Instability, complexity, and limited extrapolation |
| SVR | Controlled tolerance and a suitable feature/kernel relationship | Scaling, tuning, and kernel computational cost |
| Neighbors / local regression | Local similarity is meaningful and well supported | Sparse coverage, high dimensions, and prediction cost |
| General ensembles | Strong base models make usefully different errors | Leakage control and extra operational cost |
| Specialized models | A target constraint or uncertainty requirement is central | Requirement-specific assumptions and limits |
| Neural networks | Learned feature combinations or sequence/spatial structure matter | Data, optimization, tuning, interpretability, and resource cost |

Choose a model using a realistic validation split, errors in target units, business costs and deployment needs. Record preprocessing, target transforms, settings and the baseline. Use a more complex model only when its measured benefit justifies the extra work.



<a id="ml-classification"></a>
#### 4.1.2 · Classification

**Classification uses features to predict a category, such as on time or late.** The model may first produce scores or probabilities, then use a decision rule to choose the class.

*Displayed values rounded; predictions use unrounded values.*

![Classification task types: binary, multiclass, multilabel, and ordinal; scores or probabilities feed a decision rule.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/159-classification-task-structure.png)

**Learn from labeled cases, score a new case, then choose a label.** A probability estimates how likely a class is; a threshold decides when to act. Some classifiers return scores without probabilities.

| Common choice | Short guide |
| --- | --- |
| Positive class | State it explicitly; here, late or follow-up needed. |
| Binary threshold | Lower → flag more cases. Higher → flag fewer. Choose using validation and error costs. |
| Multiclass | One label from several classes. Usually choose the largest class probability. |
| Multilabel | Several labels may apply. Separate label decisions; probabilities need not sum to one across labels. |
| Ordinal | Classes have an order. Ordinary multiclass fitting does not automatically use that order. |
| Evaluation | Imbalanced classes → accuracy alone can mislead. Check precision/recall, decision costs, probability quality, and suitable held-out data. |

<a id="ml-class-linear"></a>
##### 4.1.2.1 · Linear classifiers and discriminant analysis

**Linear classifiers use straight decision boundaries in the feature space they receive.** If we transform the features, the boundary can curve when shown against the original features. QDA is placed beside LDA for comparison; QDA can have a curved boundary.

<a id="ml-class-logistic"></a>
###### 4.1.2.1.1 · Binary Logistic Regression

**Binary Logistic Regression predicts the probability of one of two classes. It combines features into a linear score and uses the sigmoid function to turn that score into a probability. The log-odds are linear; the probability is not.**

**1 · Read the labeled data and define the probability model**

**Features → linear score → sigmoid → threshold.**

$$
z=b+\mathbf w^{\mathsf T}\mathbf x,\qquad
p=P(y=1\mid\mathbf x)=\sigma(z)=\frac1{1+e^{-z}},\qquad
\log\frac{p}{1-p}=z
$$

$\mathbf x$: features; $\mathbf w$: coefficients; $b$: intercept; $z$: logit; $p$: positive-class probability. Predict class $1$ when $p\ge\tau$, for a chosen threshold $\tau$.

![Fitted logistic probability for ticket follow-up, with two possible action thresholds.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/160-logistic-probability-threshold.png)

**2 · Update coefficients to reduce log loss**

$$
L_i=-[y_i\log p_i+(1-y_i)\log(1-p_i)],\qquad
J=\sum_i L_i+\frac\lambda2\|\mathbf w\|^2
$$

$$
\nabla_{\mathbf w}J=\sum_i(p_i-y_i)\mathbf x_i+\lambda\mathbf w,
\qquad \frac{\partial J}{\partial b}=\sum_i(p_i-y_i)
$$

$y_i$: actual binary label; $L_i$: binary cross-entropy / log loss; $\lambda$: L2 penalty. Optimizer updates coefficients using loss derivatives. This sum-loss convention leaves $b$ unpenalized.

**3 · Calculate the score, probability, decision and loss**

**One optimizer update before the final fitted coefficients**

Use the six training waits below, signed targets 0/1, and the stated sum-loss objective with $\lambda=1$. Start $b=0,w=0$; learning rate $\eta=0.1$.

| Operation | Calculation | Result |
| --- | --- | --- |
| Initial probabilities | sigmoid(0) for every ticket | All 0.5 |
| Intercept gradient | 0.5+0.5+0.5−0.5−0.5−0.5 | 0 |
| Slope gradient | 0(0.5)+1(0.5)+2(0.5)+3(−0.5)+4(−0.5)+5(−0.5) + 1(0) | −4.5 |
| Simultaneous update | $w'=0-0.1(-4.5)$; $b'=0-0.1(0)$ | $w'=0.45,b'=0$ |
| Next pass | Recompute logits, probabilities and gradients | Continue toward the minimum |

The final coefficients in the next table come from a converged library fit, not this one update. Production solvers such as L-BFGS choose updates differently while minimizing the specified objective.

| Worked step: ticket follow-up | Calculation / result |
| --- | --- |
| Training data: overdue hours → label | $0\to0;\;1\to0;\;2\to0;\;3\to1;\;4\to1;\;5\to1$ |
| Fitted model | L2 logistic fit, $C=1$; $w\approx1.120610$, $b\approx-2.801524$ |
| New ticket: $4$ hours | $z\approx-2.801524+1.120610(4)=1.680914$ |
| Probability | $p=\sigma(z)\approx\mathbf{0.843026}$ |
| Decision | At $\tau=0.5$: follow-up. At $\tau=0.9$: no flag. Same model; different action rule. |
| If actual label is $1$ | Loss $=-\log(0.843026)\approx0.170758$ |
| Coefficient interpretation | One more overdue hour multiplies odds by $e^w\approx3.066723$; **not** a constant probability increase. |
| Intercept / boundary | $b$: log-odds at zero hours. At $\tau=0.5$, boundary $-b/w\approx2.5$ hours. |

![Binary log loss penalizes confident mistakes; the log-odds remain linear even though probability is S-shaped.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/161-logistic-loss-and-log-odds.png)

Logistic regression is a useful, interpretable probability baseline. Check whether the log-odds relationship is roughly linear, whether features overlap strongly, and how the model handles rare classes. Check calibration if probabilities matter. Features and residuals need not be normal. If the classes separate perfectly, coefficients can grow without bound in an unpenalized fit; regularization helps.

Smaller $C$ → stronger regularization in [scikit-learn LogisticRegression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html). Scale within training folds. Class weighting changes the fit; it does not guarantee calibrated probabilities.

**4 · Check predictions on data not used for training**

Keep the model and decision rule fixed. Predict labeled cases not used for training, then count **TP, FP, FN and TN**. Check precision, recall and F1 against a majority-class baseline. Choose thresholds on validation data and inspect each class when counts are imbalanced. See [classification evaluation](#ml-class-evaluation).

<a id="ml-class-multinomial"></a>
###### 4.1.2.1.2 · Multiclass / Multinomial Logistic Regression

**Multinomial Logistic Regression predicts probabilities for classes where only one can be correct. It calculates a score for each class and uses softmax to make their probabilities sum to one.**

**1 · Calculate a score for each possible class**

**One linear score per class → softmax → largest probability.**

$$
s_k=b_k+\mathbf w_k^{\mathsf T}\mathbf x,\qquad
p_k=\frac{e^{s_k}}{\sum_{j=1}^{K}e^{s_j}},\qquad
L=-\log p_{\text{actual class}}
$$

$K$: class count; $s_k$: class $k$'s score; $p_k$: its probability. Training score gradient: $p_k-\mathbf1_{y=k}$. For numerical stability, subtract the largest score before exponentiating.

**2 · Convert scores to probabilities, choose a class and calculate loss**

| Worked step: route a support ticket | Score / calculation | Result |
| --- | --- | --- |
| Features | Waiting time $1$ hour; failed attempts $2$ | Supplied coefficients below; forward-pass illustration |
| Billing | $s_B=1(1)+0(2)=1$ | $p_B\approx0.244728$ |
| Technical | $s_T=0(1)+1(2)=2$ | $p_T\approx0.665241$ |
| Account | $s_A=0(1)+0(2)=0$ | $p_A\approx0.090031$ |
| Normalize and decide | Divide $(e^1,e^2,e^0)$ by their sum | Probabilities sum to $1$ → **technical** |
| Actual class: technical | $L=-\log(0.665241)$ | $0.407606$ |
| Interpret coefficients | $\log(p_k/p_r)=(b_k-b_r)+(\mathbf w_k-\mathbf w_r)^{\mathsf T}\mathbf x$ | Coefficient differences change log-odds relative to reference class $r$. |

For the supplied technical-ticket example, probability gradients for scores are $(0.244728,-0.334759,0.090031)$: subtract 1 from the actual class's probability. Multiply each score gradient by the feature vector to get that class's weight gradients; update all classes, then repeat across training rows. The table's coefficients illustrate a forward pass, not a claimed fitted dataset.

![Multinomial logistic regression converts class scores into jointly normalized probabilities.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/162-multiclass-softmax.png)

**3 · Compare softmax fitting with the other class strategies**

one joint multiclass objective. **One-vs-rest:** one binary model per class; different training scheme. Independent sigmoid outputs suit multilabel tasks; they are not a softmax substitute for classes where only one can be correct.

**4 · Check predictions on data not used for training**

Keep the model and decision rule fixed. Predict labeled cases not used for training, then count **TP, FP, FN and TN**. Check precision, recall and F1 against a majority-class baseline. Choose thresholds on validation data and inspect each class when counts are imbalanced. See [classification evaluation](#ml-class-evaluation).

<a id="ml-class-lda"></a>
###### 4.1.2.1.3 · Linear Discriminant Analysis (LDA)

**Linear Discriminant Analysis (LDA) models the features within each class using a Gaussian distribution. All classes share one covariance matrix. This shared spread needs fewer parameters and gives linear decision boundaries.**

**1 · Calculate class means, priors and one shared covariance**

**Class means + shared covariance + priors → class scores → normalized probabilities.**

$$
\delta_k(\mathbf x)=\mathbf x^{\mathsf T}\Sigma^{-1}\boldsymbol\mu_k
-\frac12\boldsymbol\mu_k^{\mathsf T}\Sigma^{-1}\boldsymbol\mu_k+\log\pi_k,
\qquad p_k=\frac{e^{\delta_k}}{\sum_j e^{\delta_j}}
$$

$\boldsymbol\mu_k$: class mean; $\Sigma$: shared covariance; $\pi_k$: prior class probability. Compare the class scores. Terms shared by every class cancel.

**2 · Score the new case and calculate its class probabilities**

| Worked step: ticket escalation | Routine class | Escalated class |
| --- | --- | --- |
| Waiting times, hours | $(0,1,2)$ | $(3,4,5)$ |
| Mean; declared pooled sample variance | $\mu_0=1$; $s^2=1$ | $\mu_1=4$; same $s^2=1$ |
| Priors | $\pi_0=0.5$ | $\pi_1=0.5$ |
| New wait: $3$ hours; equivalent Gaussian log score | $\log(0.5)-(3-1)^2/2=-2.693147$ | $\log(0.5)-(3-4)^2/2=-1.193147$ |
| Normalize exponentiated scores | $p_0\approx0.182426$ | $p_1\approx\mathbf{0.817574}$ → escalated |

![LDA class densities share a spread; an illustrative two-feature example shows the resulting straight decision boundary.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/163-lda-density-and-boundary.png)

LDA is a useful choice when features are roughly Gaussian within each class and class covariances are similar. **Covariance** describes how features vary together. Check the shape within each class, the estimated covariance and the class priors. Features need not be independent. Covariance shrinkage can make a noisy estimate more stable. Libraries may calculate variance differently.

**3 · Check predictions on data not used for training**

Keep the model and decision rule fixed. Predict labeled cases not used for training, then count **TP, FP, FN and TN**. Check precision, recall and F1 against a majority-class baseline. Choose thresholds on validation data and inspect each class when counts are imbalanced. See [classification evaluation](#ml-class-evaluation).

<a id="ml-class-qda"></a>
###### 4.1.2.1.4 · Quadratic Discriminant Analysis (QDA)

**Quadratic Discriminant Analysis (QDA) uses a Gaussian feature distribution for each class, but allows each class to have its own covariance matrix. This can give curved boundaries, though it needs more parameters and usually more data than LDA.**

**1 · Estimate a separate covariance for each class**

$$
\delta_k(\mathbf x)=\log\pi_k-\frac12\log|\Sigma_k|
-\frac12(\mathbf x-\boldsymbol\mu_k)^{\mathsf T}\Sigma_k^{-1}(\mathbf x-\boldsymbol\mu_k)
$$

$\Sigma_k$: covariance for class $k$; $|\Sigma_k|$: determinant. Normalize scores as for LDA. The determinant term accounts for class spread; distance from the mean alone is insufficient.

**2 · Include each class’s spread when calculating its score**

| Worked step: ticket escalation | Routine class | Escalated class |
| --- | --- | --- |
| Waiting times, hours | $(0,1,2)$ | $(2,4,6)$ |
| Mean; sample variance; prior | $1$; $1$; $0.5$ | $4$; $4$; $0.5$ |
| New wait: $3$ hours | $\log(0.5)-\tfrac12\log1-(3-1)^2/(2(1))$ | $\log(0.5)-\tfrac12\log4-(3-4)^2/(2(4))$ |
| Log score; common Gaussian constant omitted | $-2.693147$ | $-1.511294$ |
| Normalized probability | $0.234719$ | $\mathbf{0.765281}$ → escalated |

![QDA permits different class spreads; an illustrative two-feature example shows a curved decision boundary.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/164-qda-density-and-boundary.png)

QDA can help when classes have different covariances and each class has enough data. Check whether the estimated covariance is unstable or singular, meaning it cannot be inverted as required. Add suitable regularization or use a simpler model when needed. QDA generally needs more data than LDA. See the [LDA/QDA assumptions and formulas](https://scikit-learn.org/stable/modules/lda_qda.html).

**3 · Check predictions on data not used for training**

Keep the model and decision rule fixed. Predict labeled cases not used for training, then count **TP, FP, FN and TN**. Check precision, recall and F1 against a majority-class baseline. Choose thresholds on validation data and inspect each class when counts are imbalanced. See [classification evaluation](#ml-class-evaluation).

<a id="ml-class-perceptron"></a>
###### 4.1.2.1.5 · Perceptron

**A Perceptron is a linear classifier that adjusts its weights when a training example has a wrong prediction or a nonpositive signed margin. Repeating these updates can improve the boundary. Its score is not a probability.**

**1 · Set the signed labels, starting weights and prediction rule**

$$
s=\mathbf w^{\mathsf T}\mathbf x+b,\qquad
y\in\{-1,+1\},\qquad
\text{if }ys\le0:\quad
\mathbf w\leftarrow\mathbf w+\eta y\mathbf x,\quad b\leftarrow b+\eta y
$$

$s$: score; $y$: actual signed label; $\eta$: learning rate. Here, score $\ge0$ predicts accept; negative predicts reject. Zero-score handling is a rule used in this example.

**2 · Use a mistaken prediction to update weights and predict again**

| Worked step: parcel inspection | Calculation / result |
| --- | --- |
| Features; actual label | Damaged corners $2$; missing labels $1$; actual reject $y=-1$ |
| Initial parameters | $\mathbf w=[-0.1,-0.1]$; $b=0.5$; $\eta=0.1$ |
| Wrong prediction | $s=-0.1(2)-0.1(1)+0.5=0.2$ → accept |
| Mistake update | $\mathbf w'=[-0.1,-0.1]+0.1(-1)[2,1]=[-0.3,-0.2]$; $b'=0.4$ |
| Predict again | $s'=-0.3(2)-0.2(1)+0.4=-0.4$ → **reject** |
| Continue training | Repeat across labeled parcels; stop by a chosen rule. One corrected case does not prove a useful model. |

![One perceptron update moves the parcel decision boundary and changes the example parcel from accept to reject.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/165-perceptron-boundary-update.png)

A perceptron is useful for simple linear classification and learning one row at a time. Check feature scale and noisy or overlapping classes. The classical convergence result assumes a linearly separable dataset. Without that condition, mistakes may continue. The raw score does not give calibrated probabilities.

**3 · Check predictions on data not used for training**

Keep the model and decision rule fixed. Predict labeled cases not used for training, then count **TP, FP, FN and TN**. Check precision, recall and F1 against a majority-class baseline. Choose thresholds on validation data and inspect each class when counts are imbalanced. See [classification evaluation](#ml-class-evaluation).

<a id="ml-class-linear-comparison"></a>
###### 4.1.2.1.6 · Compare these classifiers

| Model | Learns | Boundary / main limitation |
| --- | --- | --- |
| Logistic | Conditional class probabilities | Linear log-odds; feature design matters |
| Multinomial logistic | Joint probabilities for exclusive classes | Linear pairwise score boundaries; not an ordinal model |
| LDA | Gaussian classes, shared covariance | Linear; shared-spread assumption |
| QDA | Gaussian classes, separate covariance | Quadratic; more covariance data needed |
| Perceptron | Mistake-driven class score | Linear; no probability model |

**Shared checks:** fit preprocessing on training folds; respect time/groups; check rare-class errors. Coefficients or Gaussian class differences show associations, not causes. Threshold selection and probability calibration need separate validation.

<a id="ml-class-trees"></a>
##### 4.1.2.2 · Tree-based classification models

**A classification tree splits feature space into groups, then predicts using the class distribution in the reached leaf.** Regression trees use numerical targets; classification trees use class counts and classification objectives.

**Try feature cuts → measure label mixing → choose a useful split → repeat → predict from a leaf.**

$$
I_{\mathrm{Gini}}=1-\sum_k p_k^2,\qquad
H=-\sum_k p_k\log_2p_k,\qquad
\Delta I=I_P-\frac{n_L}{n_P}I_L-\frac{n_R}{n_P}I_R
$$

$p_k$: class share in a node; $P,L,R$: parent/left/right; $n$: row count. Gini and entropy measure mixing; pure node → zero. Entropy reduction is **information gain**. Use $0\log0=0$; sample weights replace raw counts when configured.

<a id="ml-class-decision-tree"></a>
###### 4.1.2.2.1 · Decision Tree Classifier


**Data → training → prediction → evaluation**

**A Decision Tree Classifier predicts a class by learning a sequence of feature-based questions.** Each split separates the training rows into less-mixed groups; a final group is a **leaf**.

**1 · Set the problem and separate the data**

Predict whether a delivery will arrive **on time (0)** or **late (1)**. Features: distance and traffic. Target: actual delivery result.

These are the **eight training deliveries**. The six test deliveries in Step 11 stay separate until the tree is fixed.

| Delivery | Distance (km) | Traffic | Actual result |
| --- | --- | --- | --- |
| D1 | 10 | Low | On time · 0 |
| D2 | 20 | Low | On time · 0 |
| D3 | 30 | High | Late · 1 |
| D4 | 40 | Low | On time · 0 |
| D5 | 50 | High | Late · 1 |
| D6 | 60 | Low | Late · 1 |
| D7 | 70 | High | Late · 1 |
| D8 | 80 | Low | Late · 1 |

- Training rows → learn the questions. Validation rows or cross-validation → choose settings. Test rows → final evaluation only.
- For real deliveries, use a time-based split when predicting future deliveries; group related deliveries when needed. Keep information unavailable at prediction time out of the features.
- Here: Low = 0, High = 1. A cut at traffic ≤ 0.5 means **Low versus High**. This binary encoding does not give traffic a meaningful numerical distance. Feature scaling is unnecessary for these tree splits.

**2 · Start at the root: count the classes**

The root contains **all eight training rows**. No rule has been learned yet.

| Quantity | Calculation | Result |
| --- | --- | --- |
| On-time share | 3 / 8 | 0.375 |
| Late share | 5 / 8 | 0.625 |
| Root Gini | 1 − (3/8)² − (5/8)² | **0.468750** |

$$
G=1-\sum_k p_k^2
$$

$p_k$: share of class $k$ **inside the current node**. Gini measures class mixing: **0 = pure**; for two classes, **0.5 = maximum mixing**. It is not accuracy or the probability that a prediction is wrong.

**3 · Generate the candidate questions**

Sort each numerical feature's distinct values. Try the midpoint between neighboring values. Every cut within the same gap separates these training rows in the same way.

| Neighboring distances | Midpoint calculation | Candidate question |
| --- | --- | --- |
| 10, 20 | (10 + 20) / 2 = 15 | Distance ≤ 15 km? |
| 20, 30 | (20 + 30) / 2 = 25 | Distance ≤ 25 km? |
| 30, 40 | (30 + 40) / 2 = 35 | Distance ≤ 35 km? |
| 40, 50 | (40 + 50) / 2 = 45 | Distance ≤ 45 km? |
| 50, 60 | (50 + 60) / 2 = 55 | Distance ≤ 55 km? |
| 60, 70 | (60 + 70) / 2 = 65 | Distance ≤ 65 km? |
| 70, 80 | (70 + 80) / 2 = 75 | Distance ≤ 75 km? |
| Low, High | Binary encoding: (0 + 1) / 2 = 0.5 | Traffic = Low? |

A candidate is only a **possible question**. The algorithm has not selected it. With `splitter="best"`, it compares valid candidates across the considered features. Here, both features are considered.

**4 · Score each candidate split**

For each question: send matching rows left, other rows right → calculate each child's Gini → weight by child size → subtract from parent Gini.

$$
G_{\mathrm{children}}=\frac{n_L}{n_P}G_L+\frac{n_R}{n_P}G_R
\qquad
\Delta G=G_P-G_{\mathrm{children}}
$$

$P,L,R$: parent, left child, right child; $n$: number of rows. **Lower weighted Gini → cleaner children. Higher Gini reduction → better split at this node.** Unequal children need unequal weights.

| Candidate split | Left counts (on / late) | Right counts (on / late) | Left Gini | Right Gini | Weighted Gini | Gini reduction |
| --- | --- | --- | --- | --- | --- | --- |
| Distance ≤ 15 km | 1 / 0 | 2 / 5 | 0.000000 | 0.408163 | 0.357143 | 0.111607 |
| Distance ≤ 25 km | 2 / 0 | 1 / 5 | 0.000000 | 0.277778 | 0.208333 | 0.260417 |
| Distance ≤ 35 km | 2 / 1 | 1 / 4 | 0.444444 | 0.320000 | 0.366667 | 0.102083 |
| Distance ≤ 45 km | 3 / 1 | 0 / 4 | 0.375000 | 0.000000 | 0.187500 | **0.281250** |
| Distance ≤ 55 km | 3 / 2 | 0 / 3 | 0.480000 | 0.000000 | 0.300000 | 0.168750 |
| Distance ≤ 65 km | 3 / 3 | 0 / 2 | 0.500000 | 0.000000 | 0.375000 | 0.093750 |
| Distance ≤ 75 km | 3 / 4 | 0 / 1 | 0.489796 | 0.000000 | 0.428571 | 0.040179 |
| Traffic = Low | 3 / 2 | 0 / 3 | 0.480000 | 0.000000 | 0.300000 | 0.168750 |

**Distance ≤ 45 wins: largest reduction, 0.281250.** Its arithmetic:

| Part | Rows / calculation | Result |
| --- | --- | --- |
| Left child | D1–D4: 3 on time, 1 late; 1 − (3/4)² − (1/4)² | Gini = 0.375 |
| Right child | D5–D8: 0 on time, 4 late; 1 − 0² − 1² | Gini = 0 |
| Weighted children | (4/8) × 0.375 + (4/8) × 0 | **0.187500** |
| Reduction | 0.468750 − 0.187500 | **0.281250** |
| Traffic candidate, for comparison | (5/8) × [1 − (3/5)² − (2/5)²] + (3/8) × 0 | Weighted Gini = 0.300000 |
| Traffic reduction | 0.468750 − 0.300000 | **0.168750 ≈ 0.1688** |

No universal rule says “gain must exceed 0.2.” Select the largest **allowed** improvement; settings can reject a split. Equal best gains need tie handling; `random_state` helps reproduce the fitted tree.

This is a **greedy** choice: best split now, without searching every possible complete tree. There is no gradient descent or backpropagation.

**5 · If entropy is selected instead: use information gain**

Gini and entropy are **alternative criteria**. Do not add their gains or calculate both to train one ordinary tree.

$$
H=-\sum_k p_k\log_2p_k
\qquad
IG=H_P-\left(\frac{n_L}{n_P}H_L+\frac{n_R}{n_P}H_R\right)
$$

$H$: entropy, or label uncertainty, in bits. $IG$: information gain. Use $0\log_2 0=0$. Pure node → 0; equally mixed binary node → 1 bit.

Root entropy: $-(3/8)\log_2(3/8)-(5/8)\log_2(5/8)=0.954434$ bits.

| Same candidate | Left entropy | Right entropy | Weighted entropy | Information gain (bits) |
| --- | --- | --- | --- | --- |
| Distance ≤ 15 km | -0.000000 | 0.863121 | 0.755230 | 0.199204 |
| Distance ≤ 25 km | -0.000000 | 0.650022 | 0.487517 | 0.466917 |
| Distance ≤ 35 km | 0.918296 | 0.721928 | 0.795566 | 0.158868 |
| Distance ≤ 45 km | 0.811278 | -0.000000 | 0.405639 | 0.548795 |
| Distance ≤ 55 km | 0.970951 | -0.000000 | 0.606844 | 0.347590 |
| Distance ≤ 65 km | 1.000000 | -0.000000 | 0.750000 | 0.204434 |
| Distance ≤ 75 km | 0.985228 | -0.000000 | 0.862075 | 0.092359 |
| Traffic = Low | 0.970951 | -0.000000 | 0.606844 | 0.347590 |

For distance ≤ 45: left entropy = 0.811278, right entropy = 0. Weighted entropy = $(4/8)\times0.811278=0.405639$. **Information gain = 0.954434 − 0.405639 = 0.548795 bits.**

Both criteria choose distance ≤ 45 **on these rows**. They can choose different splits on other data. Higher information gain means a larger reduction in label uncertainty—not a larger prediction probability.

**6 · Split the mixed child again**

- Right child: D5–D8, all late → pure → leaf.
- Left child: D1–D4, labels 0, 0, 1, 0 → mixed → search again **using only these four rows**.

Recalculate the parent values: Gini = 0.375; entropy = 0.811278. Available distance cuts are now **15, 25, 35**, not all seven root cuts. Counts below remain **on time / late**.

| Candidate inside D1–D4 | Left counts | Right counts | Weighted Gini calculation | Gini reduction |
| --- | --- | --- | --- | --- |
| Distance ≤ 15 km | 1 / 0 | 2 / 1 | (1/4) × 0.000000 + (3/4) × 0.444444 = 0.333333 | 0.375 − 0.333333 = **0.041667** |
| Distance ≤ 25 km | 2 / 0 | 1 / 1 | (2/4) × 0.000000 + (2/4) × 0.500000 = 0.250000 | 0.375 − 0.250000 = **0.125000** |
| Distance ≤ 35 km | 2 / 1 | 1 / 0 | (3/4) × 0.444444 + (1/4) × 0.000000 = 0.333333 | 0.375 − 0.333333 = **0.041667** |
| Traffic = Low | 3 / 0 | 0 / 1 | (3/4) × 0.000000 + (1/4) × 0.000000 = 0.000000 | 0.375 − 0.000000 = **0.375000** |

**Traffic wins.** Low contains D1, D2, D4 → all on time. High contains D3 → late. Both new children are pure.

The entropy alternative reaches the same result:

| Same child candidate | Weighted entropy | Information gain |
| --- | --- | --- |
| Distance ≤ 15 km | 0.688722 | 0.811278 − 0.688722 = 0.122556 |
| Distance ≤ 25 km | 0.500000 | 0.811278 − 0.500000 = 0.311278 |
| Distance ≤ 35 km | 0.688722 | 0.811278 − 0.688722 = 0.122556 |
| Traffic = Low | -0.000000 | 0.811278 − -0.000000 = 0.811278 |

Class shares, candidate thresholds, and gains are recalculated separately at **every node**. The tree does not reuse the root's proportions.

**7 · Stop growing; control complexity**

| Condition / setting | What happens |
| --- | --- |
| All rows in a node have the same class | Pure leaf; no further class separation needed |
| No valid feature split remains | Keep a leaf; identical features may still have conflicting labels |
| `max_depth=2` | At most two question levels on a path; root depth is 0 |
| `min_samples_split=2` | A node needs at least two rows before considering a split |
| `min_samples_leaf=1` | Every child needs at least one training row; larger values prevent tiny leaves |
| `min_impurity_decrease` | Require sufficient weighted improvement before splitting |
| `max_leaf_nodes` | Cap the number of final groups |
| `ccp_alpha` | Cost-complexity pruning: trade fit against leaf count; larger values favor smaller trees |

For the exact tree here: Gini, best splitter, both features, depth 2, minimum split size 2, minimum leaf size 1, no sample/class weights, `ccp_alpha=0`, `random_state=0`.

For scikit-learn's `min_impurity_decrease`, compare **$(n_P/N)\Delta G$**, where $N$ is the total training size. At the root: $1\times0.281250$. At the left child: $(4/8)\times0.375=0.187500$. The node's local Gini reduction is still 0.375. With sample/class weights, use weighted counts and shares. [Parameter details](https://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeClassifier.html)

**8 · Read the completed tree**

<img src="../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/198-decision-tree-classifier-small-tree.png" alt="Small final delivery tree: distance at 45 km, then traffic in the left child, with leaf counts and late-class shares." width="100%" style="--vditor-image-max-width: 100%; --vditor-image-max-height: none; display: block; width: 100%; height: auto; max-height: none;">

| Leaf rule | Training rows | P(on time) | P(late) | Predicted class |
| --- | --- | --- | --- | --- |
| Distance ≤ 45 and traffic Low | D1, D2, D4 | 3/3 = 1 | 0/3 = 0 | On time |
| Distance ≤ 45 and traffic High | D3 | 0/1 = 0 | 1/1 = 1 | Late |
| Distance > 45 | D5–D8 | 0/4 = 0 | 4/4 = 1 | Late |

The class proportions in the reached leaf give `predict_proba`. `predict` returns the class with the largest proportion. In a tie, scikit-learn chooses the first class in `classes_`. A leaf can predict even when it contains mixed labels. [Tree predictions](https://scikit-learn.org/stable/modules/tree.html).

**9 · Predict a new delivery: follow rules, do not retrain**

New delivery: **35 km, High traffic**. Its actual outcome is not supplied to the model.

| Step | Check | Decision |
| --- | --- | --- |
| Root | Is 35 ≤ 45? | Yes → left child |
| Next question | Is traffic Low? | No → High-traffic leaf |
| Leaf probabilities | 0 on time, 1 late | P(late) = 1/1 = 1 |
| Output | Highest class share | **Predict Late** |

During prediction, follow the saved rules. Do not search thresholds or recalculate impurity. **P(late) = 1 here comes from the training leaf, not guaranteed certainty.** This leaf contains only one example.

**10 · Choose settings without using the test set**

Try depths, minimum leaf sizes or pruning strengths using validation splits or cross-validation. Compare the metric that matters, choose settings and refit on the available training data. Then check the untouched test set once.

For example, `min_samples_leaf=2` would reject the one-row D3 leaf, so the tree could differ. Do not assume the same rules survive every setting. Our hand-worked depth-2 tree stays fixed below; no test-driven tuning.

**11 · Evaluate on unseen deliveries**

These are **additional dummy test deliveries**, excluded from all split calculations. Actual outcomes are revealed only after predictions.

| Test delivery | Distance | Traffic | Reached rule | Predicted | Actual | Result |
| --- | --- | --- | --- | --- | --- | --- |
| T1 | 15 km | Low | ≤ 45, Low | On time | On time | True negative |
| T2 | 35 km | High | ≤ 45, High | Late | Late | True positive |
| T3 | 55 km | Low | > 45 | Late | Late | True positive |
| T4 | 25 km | High | ≤ 45, High | Late | On time | False positive |
| T5 | 25 km | Low | ≤ 45, Low | On time | Late | False negative |
| T6 | 40 km | Low | ≤ 45, Low | On time | On time | True negative |

Treat **Late as the positive class**. Rows = actual; columns = predicted.

| Actual ↓ / Predicted → | On time | Late |
| --- | --- | --- |
| On time | TN = 2 | FP = 1 |
| Late | FN = 1 | TP = 2 |

| Metric | Calculation | Reading |
| --- | --- | --- |
| Accuracy | (TP + TN) / 6 = 4/6 = **66.7%** | Four correct predictions |
| Precision | TP / (TP + FP) = 2/3 = **66.7%** | Of predicted late deliveries, two-thirds were late |
| Recall | TP / (TP + FN) = 2/3 = **66.7%** | Of actual late deliveries, two-thirds were detected |
| F1 | 2TP / (2TP + FP + FN) = 4/6 = **0.667** | Combined precision and recall |
| Majority-class baseline | 3/6 = **50%** | Always predicting either class gets three correct |

Training accuracy = **8/8 = 100%**; test accuracy = **4/6 = 66.7%**. Pure training leaves did not guarantee correct unseen predictions. Six test rows are only a teaching example, not reliable evidence of production quality.

Missed late deliveries cost more → focus on recall and false negatives. Unnecessary alerts cost more → focus on precision and false positives. For imbalanced data, check class counts, precision–recall and the confusion matrix; accuracy alone can mislead. Probability quality and threshold choice are covered in [classification evaluation](#ml-class-evaluation).

**The full process:** count labels → try valid questions → score child mixing → keep the best split → repeat within each child → stop / prune → predict from a leaf → compare unseen predictions with actual outcomes.

---


**Control:** depth, minimum leaf size, minimum gain, pruning (`ccp_alpha`). **Check:** small-leaf certainty, unstable splits, class imbalance. A pure training leaf is not proof of certain future outcomes. [DecisionTreeClassifier](https://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeClassifier.html) predicts from its leaf class probabilities.

<a id="ml-class-random-forest"></a>
###### 4.1.2.2.2 · Random Forest Classifier

**Random Forest Classifier trains multiple decision trees using different training samples and feature choices. It averages their class probabilities, then chooses a class. This reduces the instability of a single tree, whose decisions may change greatly when the training data changes slightly.**

**1 · Read the routes and draw a training sample for each tree**

**Shared tree-ensemble training routes**

| Route ID | R1 | R2 | R3 | R4 | R5 | R6 |
| --- | --- | --- | --- | --- | --- | --- |
| Distance (km) | 10 | 20 | 30 | 40 | 50 | 60 |
| Late label | 0 | 0 | 0 | 1 | 1 | 1 |

New route: **42 km**. These six rows belong to the ensemble examples, not the earlier eight-row decision tree.

**2 · Train the trees and average their leaf probabilities**

$$
\widehat p_k(\mathbf x)=\frac1M\sum_{m=1}^{M}p_{mk}(\mathbf x)
$$

$p_{mk}$: tree $m$'s probability for class $k$; $M$: tree count. Average probabilities, then choose the largest class probability or a binary threshold. This need not match majority voting on hard tree labels.

**3 · Follow each tree for the new route and choose the final class**

**Bootstrap rows → actual split candidates**

Each draw has six rows **with replacement**. Repeated route IDs count repeatedly when measuring class shares. With one feature, feature subsampling cannot add diversity.

| Tree | Drawn training IDs | Drawn late labels | Parent Gini |
| --- | --- | --- | --- |
| 1 | R2, R1, R6, R2, R3, R1 | 0, 0, 1, 0, 0, 0 | 0.277778 |
| 2 | R6, R4, R2, R4, R1, R4 | 1, 1, 0, 1, 0, 1 | 0.444444 |
| 3 | R5, R2, R3, R5, R2, R2 | 1, 0, 0, 1, 0, 0 | 0.444444 |

Sort the distinct distances **within that draw** → take adjacent midpoints → compare weighted child Gini. Counts = on time / late.

| Tree | Candidate cut (km) | Left counts | Right counts | Weighted Gini | Gini reduction |
| --- | --- | --- | --- | --- | --- |
| 1 | 15 | 2 / 0 | 3 / 1 | 0.250000 | 0.027778 |
| 1 | 25 | 4 / 0 | 1 / 1 | 0.166667 | 0.111111 |
| 1 | 45 | 5 / 0 | 0 / 1 | 0.000000 | 0.277778 **chosen** |
| 2 | 15 | 1 / 0 | 1 / 4 | 0.266667 | 0.177778 |
| 2 | 30 | 2 / 0 | 0 / 4 | 0.000000 | 0.444444 **chosen** |
| 2 | 50 | 2 / 3 | 0 / 1 | 0.400000 | 0.044444 |
| 3 | 25 | 3 / 0 | 1 / 2 | 0.222222 | 0.222222 |
| 3 | 40 | 4 / 0 | 0 / 2 | 0.000000 | 0.444444 **chosen** |

Choose the highest allowed gain **inside each tree's own sample**. All three chosen splits make pure children. Maximum depth 1 stops further growth. For more features, random feature subsets are considered at each split.

| Worked step: same six routes; new $42$ km route | Result |
| --- | --- |
| Fit settings | Three bootstrap trees; depth $1$; seed $7$; one available feature. Feature-subset diversity cannot be demonstrated with only one feature. |
| Tree 1 | Cut $45$ km; query goes left → $P(\text{late})=0$ |
| Tree 2 | Cut $30$ km; query goes right → $P(\text{late})=1$ |
| Tree 3 | Cut $40$ km; query goes right → $P(\text{late})=1$ |
| Average / decision | $(0+1+1)/3=\mathbf{0.666667}$ → late at threshold $0.5$ |

![Bootstrap trees produce different late-delivery forecasts; the forest averages their probabilities.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/167-class-random-forest.png)

Random forest is a useful baseline for nonlinear tabular patterns. Check how similar the trees are, how many rows support each leaf, probability calibration and memory use. OOB predictions use trees that left the row out of training. Related rows or time periods may still need a separate group/time split. See [RandomForestClassifier](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html).

**4 · Check predictions on data not used for training**

Keep the model and decision rule fixed. Predict labeled cases not used for training, then count **TP, FP, FN and TN**. Check precision, recall and F1 against a majority-class baseline. Choose thresholds on validation data and inspect each class when counts are imbalanced. See [classification evaluation](#ml-class-evaluation).

<a id="ml-class-extra-trees"></a>
###### 4.1.2.2.3 · Extra Trees Classifier

**Extra Trees Classifier builds trees using random candidate thresholds, then averages their class probabilities. The extra randomness can make the trees less similar and reduce split-search work, but it can also make individual trees less accurate.**

**1 · Draw candidate splits, compare impurity and grow the trees**

Draw candidate features and random cuts. Score their impurity reductions, use the chosen splits to grow the trees, then average the leaf probabilities. Random proposals are still scored; the target labels still matter.

**2 · Calculate leaf proportions, average them and choose a class**

**Score each drawn candidate before using it**

| Tree | Random candidate (km) | Left counts (on / late) | Right counts | Weighted Gini | Reduction from parent 0.5 |
| --- | --- | --- | --- | --- | --- |
| 1 | 32.286194 | 3 / 0 | 0 / 3 | 0 | 0.5 |
| 2 | 15.320518 | 1 / 0 | 2 / 3 | (5/6) × 0.48 = 0.4 | 0.1 |
| 3 | 29.457125 | 2 / 0 | 1 / 3 | (4/6) × 0.375 = 0.25 | 0.25 |

These thresholds come from seeded random proposals within the feature range, **not adjacent-value midpoints**. More candidate features can offer more random cuts to compare. This one-feature stump illustration scores one proposal per tree; the randomization is not a claim that every candidate is equally good.

| Worked step: same six routes; new $42$ km route | Calculation / result |
| --- | --- |
| Fit settings | Three depth-$1$ trees; no bootstrap; seed $7$; one available feature |
| Tree 1 random cut | $32.286194$ km → right leaf: three late / three rows → $1$ |
| Tree 2 random cut | $15.320518$ km → right leaf: three late / five rows → $0.6$ |
| Tree 3 random cut | $29.457125$ km → right leaf: three late / four rows → $0.75$ |
| Average / decision | $(1+0.6+0.75)/3=\mathbf{0.783333}$ → late at threshold $0.5$ |

![Random candidate cuts produce different leaf mixtures; Extra Trees averages their late-delivery probabilities.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/168-class-extra-trees.png)

The main change from random forest is the random candidate threshold. Bootstrap sampling is optional; [scikit-learn ExtraTreesClassifier](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.ExtraTreesClassifier.html) uses no bootstrap by default. Validate depth, leaf size, and feature sampling.

**3 · Check predictions on data not used for training**

Keep the model and decision rule fixed. Predict labeled cases not used for training, then count **TP, FP, FN and TN**. Check precision, recall and F1 against a majority-class baseline. Choose thresholds on validation data and inspect each class when counts are imbalanced. See [classification evaluation](#ml-class-evaluation).

<a id="ml-class-gradient-boosting"></a>
###### 4.1.2.2.4 · Gradient Boosting Classifier

**Gradient Boosting Classifier builds trees one after another to reduce classification loss. Each tree adds a correction to the current class scores. The model combines these corrections rather than taking an independent class vote from each tree.**

**1 · Set the starting class score and calculate loss gradients**

$$
F_m(\mathbf x)=F_{m-1}(\mathbf x)+\eta t_m(\mathbf x),\qquad
p_m=\sigma(F_m),\qquad r_i=y_i-p_i
$$

$F$: binary raw logit; $t_m$: new correction tree; $\eta$: learning rate; $r_i$: negative log-loss gradient. Fit a regression tree to gradient targets; choose leaf corrections for the loss. **Add raw scores, not probabilities.**

**2 · Fit correction leaves, add their scores and calculate probabilities**

| Worked step: same six route labels; new $42$ km route | Calculation / result |
| --- | --- |
| Initial model | Late share $0.5$ → $F_0=\log(0.5/0.5)=0$ |
| First gradient targets | $y-p=(-0.5,-0.5,-0.5,0.5,0.5,0.5)$ |
| First stump | Cut $35$ km; query goes right. Leaf correction $\sum(y-p)/\sum p(1-p)=1.5/0.75=2$ |
| Round 1; $\eta=0.3$ | $F_1=0+0.3(2)=0.6$ → $p_1=\mathbf{0.645656}$ |
| Round 2 | Recompute gradients; fitted right correction $1.548812$. $F_2=1.064643$ → $p_2=\mathbf{0.743577}$ |

![Gradient boosting changes late-delivery probabilities through sequential raw-score corrections.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/169-class-gradient-boosting.png)

Try gradient boosting when the current errors still contain a pattern we can learn. Choose learning rate, rounds, depth and minimum leaf size using validation. Early stopping can limit noise fitting. Check calibration when using probabilities. This is a binary example; multiclass fitting uses class scores and a multiclass loss. See [GradientBoostingClassifier](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.GradientBoostingClassifier.html).

**3 · Check predictions on data not used for training**

Keep the model and decision rule fixed. Predict labeled cases not used for training, then count **TP, FP, FN and TN**. Check precision, recall and F1 against a majority-class baseline. Choose thresholds on validation data and inspect each class when counts are imbalanced. See [classification evaluation](#ml-class-evaluation).

<a id="ml-class-xgboost"></a>
###### 4.1.2.2.5 · XGBoost Classifier

**XGBoost Classifier builds boosted trees using loss gradients and Hessians, along with penalties for complexity and leaf values. These calculations decide which split and correction improve the current model.** For binary logistic loss:

**1 · Calculate gradients, Hessians and gains for allowed splits**

$$
g_i=p_i-y_i,\qquad h_i=p_i(1-p_i),\qquad
G_L=\sum_{i\in L}g_i,\quad H_L=\sum_{i\in L}h_i,\quad
v_L=-\frac{G_L}{H_L+\lambda}
$$

$$
\operatorname{Gain}=\frac12\left[
\frac{G_L^2}{H_L+\lambda}+\frac{G_R^2}{H_R+\lambda}
-\frac{G_P^2}{H_P+\lambda}\right]-\gamma
$$

$g,h$: derivatives with respect to the raw logit; $G,H$: leaf sums; $v$: leaf value before learning-rate scaling; $\lambda$: L2 leaf penalty; $\gamma$: split penalty. Here L1 penalty is zero; constraints must also permit the split.

**2 · Calculate the penalized leaf correction, update the score and predict**

| Worked step: one illustrative logistic round | Calculation / result |
| --- | --- |
| Data / supplied setup | Same six routes; $F_0=0$, $p_0=0.5$; candidate cut $35$ km; $\lambda=1$, $\gamma=0$, $\eta=0.3$ |
| Left derivative sums | $G_L=1.5$; $H_L=0.75$ → $v_L=-1.5/(0.75+1)=-0.857143$ |
| Right derivative sums | $G_R=-1.5$; $H_R=0.75$ → $v_R=0.857143$ |
| Split gain | $\tfrac12[2.25/1.75+2.25/1.75-0]=1.285714$ |
| New route $42$ km | Right leaf → $F=0.3(0.857143)=0.257143$ → $P(\text{late})=\mathbf{0.563934}$ |

![Gradient and Hessian sums produce regularized score corrections; sigmoid converts the corrected score into probability.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/170-class-xgboost-newton.png)

Choose depth, minimum child Hessian, penalties, sampling, learning rate and rounds using validation. Check missing-value rules and categorical-feature settings. Keep validation labels out of training. These calculations use the stated settings; they are not results from a default library run. See the [XGBoost derivation](https://xgboost.readthedocs.io/en/stable/tutorials/model.html).

**3 · Check predictions on data not used for training**

Keep the model and decision rule fixed. Predict labeled cases not used for training, then count **TP, FP, FN and TN**. Check precision, recall and F1 against a majority-class baseline. Choose thresholds on validation data and inspect each class when counts are imbalanced. See [classification evaluation](#ml-class-evaluation).

<a id="ml-class-lightgbm"></a>
###### 4.1.2.2.6 · LightGBM Classifier

**LightGBM Classifier groups feature values into bins to make split search faster. It builds boosted trees and usually splits the eligible leaf with the largest gain next.**

**1 · Add the training gradients and Hessians within each bin**

**Bin features → sum gradients/Hessians → compare bin-boundary splits → add leaf corrections → sigmoid.** Reuse the binary derivative and leaf formulas above.

**2 · Compare the allowed bin cuts and update the new case’s logit**

| Worked step: deliberately coarse distance bins | Calculation / result |
| --- | --- |
| Same six routes; starting probabilities | All $p=0.5$; $g=p-y$, $h=0.25$ |
| Bin: routes $(10,20)$ | $G=1$; $H=0.5$ |
| Bin: routes $(30,40)$ | $G=0$; $H=0.5$ |
| Bin: routes $(50,60)$ | $G=-1$; $H=0.5$ |
| Allowed cuts; no penalties | $25$ and $45$ km; each quadratic gain $1.5$. Raw-value cut $35$ would give $3$, but is inside a bin. |
| Declared tie choice: cut $25$ | Right leaf $G=-1$, $H=1$ → correction before learning-rate scaling $1$ |
| Query $42$ km; $\eta=0.3$ | $F=0.3$ → $P(\text{late})=\mathbf{0.574443}$ |

![Binned derivative sums reduce the search; coarse bins can exclude the best raw-value split.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/171-class-lightgbm-histograms.png)

LightGBM can train efficiently on tabular data. Choose leaf count, depth, minimum rows/Hessian per leaf, bins, penalties, learning rate and rounds. Check deep branches with few rows and categories with little data. The example states its bins and tie rule; actual defaults can behave differently. See [LightGBM features](https://lightgbm.readthedocs.io/en/stable/Features.html).

**3 · Check predictions on data not used for training**

Keep the model and decision rule fixed. Predict labeled cases not used for training, then count **TP, FP, FN and TN**. Check precision, recall and F1 against a majority-class baseline. Choose thresholds on validation data and inspect each class when counts are imbalanced. See [classification evaluation](#ml-class-evaluation).

<a id="ml-class-catboost"></a>
###### 4.1.2.2.7 · CatBoost Classifier

**CatBoost Classifier builds boosted trees and has methods for categorical features. Its ordered target statistics can describe a category without using a training row’s own target in that row’s statistic.**

**1 · Build ordered category features without using the row’s own label**

For one simplified smoothed statistic:

$$
\mathrm{stat}_i=
\frac{\text{sum of earlier same-category labels}+a\pi}
{\text{count of earlier same-category rows}+a}
$$

$a$: prior strength; $\pi$: prior positive rate. “Earlier” refers to a training order. Actual CatBoost statistics/configurations vary. Ordered statistics and ordered boosting address related leakage/prediction-shift problems, but are different mechanisms.

**2 · Follow the example tree using distance and the category feature**

| Worked step: depot category, then a supplied tree | Calculation / result |
| --- | --- |
| Declared training order | Depot/late: $(A,0),(B,1),(A,1),(B,0),(A,1),(B,1)$; $a=1$, $\pi=0.5$ |
| Ordered row statistics | $(0.5,0.5,0.25,0.75,0.5,0.5)$; each excludes its own label |
| Trace third row, depot A | Earlier A has one label $0$ → $(0+0.5)/(1+1)=0.25$ |
| New depot A case | Training A labels $(0,1,1)$ → statistic $(2+0.5)/(3+1)=0.625$ |
| Supplied depth-$2$ symmetric tree | Level 1: route $>35$ km. Level 2: statistic $>0.6$, same question at both nodes. |
| Query: $42$ km, depot A | Both conditions true → supplied leaf value before learning-rate scaling $0.8$ |
| Raw score / probability | With $F_0=0$, $\eta=0.3$: $F=0.24$ → $P(\text{late})=\mathbf{0.559714}$ |

![Earlier-label category statistics exclude the current target; a supplied symmetric tree repeats one split question across each level.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/172-class-catboost-ordered-and-tree.png)

Check rare and new categories, the validation split, tree-growth policy and boosting mode. Native category handling does not prevent every kind of leakage. The leaf values above are given to show the prediction path; they are not claimed to come from a complete CatBoost fit. See [categorical statistics](https://catboost.ai/docs/en/concepts/algorithm-main-stages_cat-to-numberic) and [tree construction](https://catboost.ai/docs/en/concepts/algorithm-main-stages_choose-tree-structure).

**3 · Check predictions on data not used for training**

Keep the model and decision rule fixed. Predict labeled cases not used for training, then count **TP, FP, FN and TN**. Check precision, recall and F1 against a majority-class baseline. Choose thresholds on validation data and inspect each class when counts are imbalanced. See [classification evaluation](#ml-class-evaluation).

<a id="ml-class-hist-gradient"></a>
###### 4.1.2.2.8 · Histogram Gradient Boosting Classifier

**Histogram Gradient Boosting Classifier groups numerical feature values into bins, then adds tree corrections that reduce classification loss. Binning makes split search faster but limits which thresholds can be tried.** Here we use scikit-learn’s estimator.

**1 · Build bins, fit corrections and follow both rounds**

| Worked step: fitted binary histogram booster | Calculation / result |
| --- | --- |
| Data / settings | Same six routes; two rounds, two leaves per tree; minimum leaf size $1$; L2 $=1$; rate $0.3$; early stopping off; seed $0$ |
| Initial prediction | $F_0=0$; $p_0=0.5$ |
| First right-leaf correction | $-G/(H+\lambda)=1.5/(0.75+1)=0.857143$ |
| New route $42$ km; round 1 | $F_1=0.257143$ → $p_1=\mathbf{0.563934}$ |
| Round 2 | Updated derivatives → $F_2=0.482988$ → $p_2=\mathbf{0.618453}$ |

![A fitted histogram classifier accumulates regularized logit corrections across rounds before converting to class probabilities.](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/173-class-hist-gradient-boosting.png)

Choose bins, number of leaves, minimum rows per leaf, penalties, learning rate and iterations using validation. Check how the estimator handles missing and categorical values. The tiny leaves in this example make the arithmetic visible; they are not recommended production settings. See [HistGradientBoostingClassifier](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.HistGradientBoostingClassifier.html).

**2 · Check predictions on data not used for training**

Keep the model and decision rule fixed. Predict labeled cases not used for training, then count **TP, FP, FN and TN**. Check precision, recall and F1 against a majority-class baseline. Choose thresholds on validation data and inspect each class when counts are imbalanced. See [classification evaluation](#ml-class-evaluation).

<a id="ml-class-tree-comparison"></a>
###### 4.1.2.2.9 · Compare tree classifiers

| Model | Main change | Main caution |
| --- | --- | --- |
| Decision tree | Impurity-reducing feature rules | Unstable splits; small-leaf certainty |
| Random forest | Bootstrap / feature randomness; average probabilities | Correlated trees; memory; calibration |
| Extra Trees | Random candidate thresholds | More bias from extra randomness |
| Gradient boosting | Sequential loss corrections | Noise fitting; rate/rounds |
| XGBoost | Regularized gradient/Hessian tree scoring | Constraints and penalties alter usable splits |
| LightGBM | Histograms; commonly leaf-wise growth | Coarse bins; small, deep leaves |
| CatBoost | Category-aware processing; configured tree/boosting policies | Rare categories; leakage still possible |
| Histogram GB | Binned derivative-based trees in scikit-learn | Bin resolution and number or weight of rows in a leaf |

Check that the features contain useful class information, that the split respects time/groups, and that rare classes are handled well. Check probability calibration when probabilities affect decisions. Axis-aligned trees usually do not need numerical scaling. Missing-value and category handling depend on the estimator and its settings.

The examples use different settings to show how the methods work, so their outputs are not an accuracy ranking. Class weights change counts or loss contributions; they do not guarantee calibrated probabilities. Feature importance describes predictive use, not cause and effect.

<a id="ml-class-svm"></a>
##### 4.1.2.3 · Support vector classifiers

**A Support Vector Classifier learns a boundary that balances a wide margin with penalties for training violations. Support vectors are training rows that help determine the fitted boundary. Scaling and kernel choice affect that boundary.**

**How the fitted support coefficients are learned**

For the C-SVC examples, encode the training label as $t_i\in\{-1,+1\}$ and solve the convex dual problem:

$$
\max_{\boldsymbol\alpha}\;\sum_i\alpha_i-\frac12\sum_{i,j}\alpha_i\alpha_jt_it_jK(\mathbf u_i,\mathbf u_j)
\quad\text{subject to}\quad
0\le\alpha_i\le C,\quad\sum_i\alpha_it_i=0
$$

$\mathbf u_i$: prepared training features; $\alpha_i$: nonnegative dual coefficient; $K$: chosen kernel; $C$: violation penalty. The signed prediction coefficient is $a_i=\alpha_it_i$.

| Training operation | What happens |
| --- | --- |
| Build kernel similarities | Calculate $K(\mathbf u_i,\mathbf u_j)$ for training pairs; kernels use features, not the new ticket's unknown label |
| Optimize under constraints | A kernel solver updates feasible coefficients until its stopping tolerance; it does not compare tree thresholds or try every possible line |
| Recover support vectors | Nonzero coefficients identify rows that contribute to the final decision function |
| Recover the bias | Free support rows satisfy their margin equality; use these equations or the solver's equivalent bias rule |
| Save the model | Retain support rows, signed coefficients and bias; use them to score new cases |

Nu-SVC uses a different margin optimization problem. It still predicts from a signed support-vector sum. Do not apply the C-SVC coefficient bounds to Nu-SVC as though nu were C. Each example states its fitting settings.

<a id="ml-class-linear-svc"></a>
###### 4.1.2.3.1 · Linear SVM Classifier

**Linear SVM Classifier learns a straight decision boundary while balancing margin size and training violations. It scores a new case and uses the score’s side of the boundary to choose a class.**

**1 · Read the labeled tickets and scale the features**

| Ticket | Wait (hours) | Reopened count | Urgent label |
| --- | --- | --- | --- |
| 1 | 1 | 0 | 0 |
| 2 | 2 | 1 | 0 |
| 3 | 3 | 0 | 0 |
| 4 | 3 | 2 | 1 |
| 5 | 4 | 1 | 1 |
| 6 | 5 | 3 | 1 |

- u = [wait/5, reopens/3].
- Declared scales keep arithmetic visible.
- Real learned preprocessing belongs inside training folds.
- Label 0 = routine; 1 = urgent.

**2 · Fit a boundary that balances margin size and training violations**

- Signed labels y = −1 or +1.
- Hinge loss = max(0, 1−y f(u)).
- Objective: ½||w||² + C Σhinge loss; C=10.
- The optimizer learns the support coefficients and bias together.

- K(z,u) = z·u.
- Support vectors = training cases with nonzero fitted coefficients.
- Linear margins are measured in scaled feature space; nonlinear kernels use a mapped space.

**3 · Add the support-vector contributions for the new ticket**

New ticket: wait=3.5 h, reopens=1.5 → u=(0.7,0.5). f(u) = Σ aᵢ K(zᵢ,u) + b. Coefficients below were fitted, not chosen by hand.

For support ticket 2: $K=(2/5)(3.5/5)+(1/3)(1.5/3)=0.28+0.166667=0.446667$. Multiply by its fitted signed coefficient −10 → contribution −4.466667.

| Support ticket | Scaled support z | Signed coefficient a | Kernel K | Contribution aK |
| --- | --- | --- | --- | --- |
| 2 | (0.4000, 0.3333) | -10.000000 | 0.446667 | -4.466667 |
| 3 | (0.6000, 0.0000) | -4.500000 | 0.420000 | -1.890000 |
| 4 | (0.6000, 0.6667) | 4.500000 | 0.753333 | 3.390000 |
| 5 | (0.8000, 0.3333) | 10.000000 | 0.726667 | 7.266667 |

- Sum contributions = 4.300000; fitted bias b=-3.400000.
- Final score=0.900000.
- Score>0 → urgent; score<0 → routine.
- Predicted class: URGENT.

**4 · Look at the boundary and check its limits**

<img src="../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/199-linear-svc-small-diagram.png" alt="Linear Svm Classifier: compact model diagram; calculations are in the editable tables." width="100%" style="--vditor-image-max-height: none; display: block; width: 100%; height: auto; max-height: none;">

- A decision score is not a probability.
- Validate C/nu, kernel settings, scaling and class costs.
- A very flexible boundary can fit noise. A very rigid boundary can miss useful patterns.
- A support vector is a row, not a selected feature.

The example uses `SVC(kernel="linear")`. `LinearSVC` uses a different solver/formulation and is not guaranteed to give identical coefficients. See [SVM classification](https://scikit-learn.org/stable/modules/svm.html).

**5 · Check predictions on data not used for training**

Tune C and scaling on validation folds; test precision/recall and the confusion matrix. The decision score is not a probability. Use a validation-fitted calibration procedure if probabilities matter.

<a id="ml-class-polynomial-svc"></a>
###### 4.1.2.3.2 · Polynomial SVM Classifier

**Polynomial SVM Classifier uses a polynomial kernel to learn nonlinear feature combinations. The degree, kernel scale, offset and regularization affect the boundary it can learn.**

**1 · Read the labeled tickets and scale the features**

| Ticket | Wait (hours) | Reopened count | Urgent label |
| --- | --- | --- | --- |
| 1 | 1 | 0 | 0 |
| 2 | 2 | 1 | 0 |
| 3 | 3 | 0 | 0 |
| 4 | 3 | 2 | 1 |
| 5 | 4 | 1 | 1 |
| 6 | 5 | 3 | 1 |

- u = [wait/5, reopens/3].
- Declared scales keep arithmetic visible.
- Real learned preprocessing belongs inside training folds.
- Label 0 = routine; 1 = urgent.

**2 · Fit a boundary that balances margin size and training violations**

- Signed labels y = −1 or +1.
- Hinge loss = max(0, 1−y f(u)).
- Objective: ½||w||² + C Σhinge loss; C=10.
- The optimizer learns the support coefficients and bias together.

- K(z,u) = (z·u + 1)².
- Support vectors = training cases with nonzero fitted coefficients.
- Linear margins are measured in scaled feature space; nonlinear kernels use a mapped space.

**3 · Add the support-vector contributions for the new ticket**

New ticket: wait=3.5 h, reopens=1.5 → u=(0.7,0.5). f(u) = Σ aᵢ K(zᵢ,u) + b. Coefficients below were fitted, not chosen by hand.

For support ticket 2, the dot product is 0.446667. With degree 2, gamma 1 and offset 1: $K=(0.446667+1)^2\approx2.092844$. The signed coefficient weights this kernel value; it is not a class probability.

| Support ticket | Scaled support z | Signed coefficient a | Kernel K | Contribution aK |
| --- | --- | --- | --- | --- |
| 2 | (0.4000, 0.3333) | -3.349726 | 2.092844 | -7.010455 |
| 3 | (0.6000, 0.0000) | -1.028702 | 2.016400 | -2.074276 |
| 4 | (0.6000, 0.6667) | 1.308866 | 3.074178 | 4.023688 |
| 5 | (0.8000, 0.3333) | 3.069562 | 2.981378 | 9.151523 |

- Sum contributions = 4.090481; fitted bias b=-3.091221.
- Final score=0.999260.
- Score>0 → urgent; score<0 → routine.
- Predicted class: URGENT.

**4 · Look at the boundary and check its limits**

<img src="../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/200-polynomial-svc-small-diagram.png" alt="Polynomial Svm Classifier: compact model diagram; calculations are in the editable tables." width="100%" style="--vditor-image-max-height: none; display: block; width: 100%; height: auto; max-height: none;">

- A decision score is not a probability.
- Validate C/nu, kernel settings, scaling and class costs.
- A very flexible boundary can fit noise. A very rigid boundary can miss useful patterns.
- A support vector is a row, not a selected feature.

**5 · Check predictions on data not used for training**

Tune degree, C, gamma and offset together on validation data. Compare test class errors with a linear SVM; a more flexible boundary may only fit training noise.

<a id="ml-class-rbf-svc"></a>
###### 4.1.2.3.3 · RBF SVM Classifier

**RBF SVM Classifier uses distance-based kernel similarities to learn a nonlinear boundary. A larger gamma makes each support vector’s influence more local. Choose gamma and C together using validation data.**

**1 · Read the labeled tickets and scale the features**

| Ticket | Wait (hours) | Reopened count | Urgent label |
| --- | --- | --- | --- |
| 1 | 1 | 0 | 0 |
| 2 | 2 | 1 | 0 |
| 3 | 3 | 0 | 0 |
| 4 | 3 | 2 | 1 |
| 5 | 4 | 1 | 1 |
| 6 | 5 | 3 | 1 |

- u = [wait/5, reopens/3].
- Declared scales keep arithmetic visible.
- Real learned preprocessing belongs inside training folds.
- Label 0 = routine; 1 = urgent.

**2 · Fit a boundary that balances margin size and training violations**

- Signed labels y = −1 or +1.
- Hinge loss = max(0, 1−y f(u)).
- Objective: ½||w||² + C Σhinge loss; C=10.
- The optimizer learns the support coefficients and bias together.

- K(z,u) = exp(−2||z−u||²).
- Support vectors = training cases with nonzero fitted coefficients.
- Linear margins are measured in scaled feature space; nonlinear kernels use a mapped space.

**3 · Add the support-vector contributions for the new ticket**

New ticket: wait=3.5 h, reopens=1.5 → u=(0.7,0.5). f(u) = Σ aᵢ K(zᵢ,u) + b. Coefficients below were fitted, not chosen by hand.

For support ticket 2: squared scaled distance $=(0.4-0.7)^2+(1/3-0.5)^2=0.117778$. Thus $K=\exp[-2(0.117778)]\approx0.790132$. Nearby features give larger similarity.

| Support ticket | Scaled support z | Signed coefficient a | Kernel K | Contribution aK |
| --- | --- | --- | --- | --- |
| 2 | (0.4000, 0.3333) | -3.651621 | 0.790132 | -2.885262 |
| 3 | (0.6000, 0.0000) | -1.698117 | 0.594521 | -1.009565 |
| 4 | (0.6000, 0.6667) | 1.698117 | 0.927228 | 1.574542 |
| 5 | (0.8000, 0.3333) | 3.651621 | 0.927228 | 3.385886 |

- Sum contributions = 1.065601; fitted bias b=-0.000000.
- Final score=1.065601.
- Score>0 → urgent; score<0 → routine.
- Predicted class: URGENT.

**4 · Look at the boundary and check its limits**

<img src="../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/201-rbf-svc-small-diagram.png" alt="Rbf Svm Classifier: compact model diagram; calculations are in the editable tables." width="100%" style="--vditor-image-max-height: none; display: block; width: 100%; height: auto; max-height: none;">

- A decision score is not a probability.
- Validate C/nu, kernel settings, scaling and class costs.
- A very flexible boundary can fit noise. A very rigid boundary can miss useful patterns.
- A support vector is a row, not a selected feature.

**5 · Check predictions on data not used for training**

Tune gamma and C within training folds. Evaluate per-class recall/precision on unused cases; inspect errors far from training support and probability calibration if used.

<a id="ml-class-nu-svc"></a>
###### 4.1.2.3.4 · Nu-SVM Classifier

**Nu-SVM Classifier uses nu in a related margin formulation instead of setting C directly. We still choose a kernel and check performance on new data. Nu is not a promised accuracy or future error rate.**

**1 · Read the labeled tickets and scale the features**

| Ticket | Wait (hours) | Reopened count | Urgent label |
| --- | --- | --- | --- |
| 1 | 1 | 0 | 0 |
| 2 | 2 | 1 | 0 |
| 3 | 3 | 0 | 0 |
| 4 | 3 | 2 | 1 |
| 5 | 4 | 1 | 1 |
| 6 | 5 | 3 | 1 |

- u = [wait/5, reopens/3].
- Declared scales keep arithmetic visible.
- Real learned preprocessing belongs inside training folds.
- Label 0 = routine; 1 = urgent.

**2 · Fit a boundary that balances margin size and training violations**

- Nu-SVC replaces direct C tuning with nu in a related margin formulation.
- Here nu=0.5; it bounds training margin errors from above and the support fraction from below under standard nondegenerate conditions.
- Not an accuracy target.

- RBF kernel; gamma=2; nu=0.5.
- Support vectors = training cases with nonzero fitted coefficients.
- Linear margins are measured in scaled feature space; nonlinear kernels use a mapped space.

**3 · Add the support-vector contributions for the new ticket**

New ticket: wait=3.5 h, reopens=1.5 → u=(0.7,0.5). f(u) = Σ aᵢ K(zᵢ,u) + b. Coefficients below were fitted, not chosen by hand.

The same RBF calculation gives ticket 2 similarity 0.790132. Nu-SVC changes the learned coefficients through its training constraints; it does not change that kernel formula.

| Support ticket | Scaled support z | Signed coefficient a | Kernel K | Contribution aK |
| --- | --- | --- | --- | --- |
| 2 | (0.4000, 0.3333) | -3.396233 | 0.790132 | -2.683472 |
| 3 | (0.6000, 0.0000) | -1.698117 | 0.594521 | -1.009565 |
| 4 | (0.6000, 0.6667) | 1.698117 | 0.927228 | 1.574542 |
| 5 | (0.8000, 0.3333) | 3.396233 | 0.927228 | 3.149083 |

- Sum contributions = 1.030588; fitted bias b=-0.000000.
- Final score=1.030588.
- Score>0 → urgent; score<0 → routine.
- Predicted class: URGENT.

**4 · Look at the boundary and check its limits**

<img src="../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/202-nu-svc-small-diagram.png" alt="Nu-Svm Classifier: compact model diagram; calculations are in the editable tables." width="100%" style="--vditor-image-max-height: none; display: block; width: 100%; height: auto; max-height: none;">

- A decision score is not a probability.
- Validate C/nu, kernel settings, scaling and class costs.
- A very flexible boundary can fit noise. A very rigid boundary can miss useful patterns.
- A support vector is a row, not a selected feature.

**5 · Check predictions on data not used for training**

Compare feasible nu/kernel settings on validation folds. Check held-out class errors; nu bounds on training support/margin errors do not state the future error rate.

<a id="ml-class-ovr-ovo"></a>
###### 4.1.2.3.5 · One-vs-Rest and One-vs-One

**One-vs-Rest and One-vs-One turn a multiclass problem into several binary classification problems. They combine the binary decisions to return one class.** OvR uses $K$ models; OvO uses $K(K-1)/2$, where $K$ is the number of classes.

**1 · Give each ticket one correct category**

| Class | Example ticket |
| --- | --- |
| Billing | Invoice problem |
| Technical | Application failure |
| Account | Password issue |

**2 · One-vs-rest: K classifiers**

- Train Billing vs others, Technical vs others, Account vs others.
- New ticket → compare class decision scores.
- Supplied scores illustrate the decision; they are not probabilities.

| Binary model | New score | Decision |
| --- | --- | --- |
| Billing vs rest | −0.2 | Not strongest |
| Technical vs rest | 1.1 | Largest → Technical |
| Account vs rest | 0.4 | Not strongest |

**3 · One-vs-one: K(K−1)/2 classifiers**

| Pair model | Supplied winning class |
| --- | --- |
| Billing vs Technical | Technical |
| Billing vs Account | Billing |
| Technical vs Account | Technical |

- Three classes → three pair models.
- Votes: Billing=1, Technical=2, Account=0 → Technical.
- Pairwise scores do not become class probabilities merely by counting votes.

- Tie rules matter.
- K=3 gives the same model count for OvR and OvO; larger K separates their costs.
- SVC trains multiclass models using OvO internally; decision_function_shape="ovr" only changes returned score shape.
- External OneVsRestClassifier changes the training strategy.

`SVC` trains multiclass models using OvO internally. Its `decision_function_shape="ovr"` changes the returned score layout, not that training scheme. See [SVC](https://scikit-learn.org/stable/modules/generated/sklearn.svm.SVC.html).

**4 · Check predictions on data not used for training**

Run the whole multiclass strategy on unused tickets. Use a multiclass confusion matrix and macro/per-class scores; compare latency, tie handling and rare-class recall.

<a id="ml-class-neighbors"></a>
##### 4.1.2.4 · Nearest-neighbor classifiers

<a id="ml-class-knn"></a>
###### 4.1.2.4.1 · K-Nearest Neighbors Classifier

**KNN Classifier finds nearby training cases and uses their labels to predict a class. Each neighbor can get an equal vote or a distance-based weight. The final class depends on this combined support.**

**1 · Store labeled examples and choose a distance rule**

| Ticket wait (h) | Urgent label | Distance from new 2.8 h | Selected with k=3? |
| --- | --- | --- | --- |
| 1.0 | 0 | 1.800000 | Yes |
| 2.0 | 1 | 0.800000 | Yes |
| 4.0 | 1 | 1.200000 | Yes |
| 6.0 | 0 | 3.200000 | No |

- One feature: distance = |old wait−new wait|.
- Multiple features: choose a suitable distance and training-only scaling.
- Unknown new labels never enter distance calculation.

**2 · Find the nearest three and count or weight their labels**

Nearest waits: [2.0, 4.0, 1.0]; labels: [1, 1, 0]. Uniform P(urgent)=2/3=0.666667; P(routine)=1/3 → URGENT.

| Neighbor wait | Urgent label | Inverse-distance weight |
| --- | --- | --- |
| 2.0 | 1 | 1.250000 |
| 4.0 | 1 | 0.833333 |
| 1.0 | 0 | 0.555556 |

Distance-weighted urgent share = (1/0.8 + 1/1.2) / (1/0.8 + 1/1.2 + 1/1.8) = 0.789474 → URGENT. The closest cases receive more influence.

<img src="../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/204-knn-classifier-small-diagram.png" alt="K-Nearest Neighbors Classifier: compact model diagram; calculations are in the editable tables." width="100%" style="--vditor-image-max-height: none; display: block; width: 100%; height: auto; max-height: none;">

- Small k: local but noisy.
- Large k: smoother but may mix groups.
- Validate k, weights and distance.
- Irrelevant/high-dimensional features harm similarity.
- Zero-distance rows and ties need defined handling; in scikit-learn, distance weighting uses coincident rows only when any exist.
- A neighbor fraction need not be calibrated.

Distance metrics, scaling, and high-dimensional limitations follow the [neighbor fundamentals](#ml-neighbors). The output here is a class share rather than an average numerical target. See [nearest-neighbor classification](https://scikit-learn.org/stable/modules/neighbors.html#nearest-neighbors-classification).

**3 · Check predictions on data not used for training**

Choose k, weights, scaling and distance on validation folds. Predict each held-out row using training neighbors only; compare per-class recall/F1 and query cost. A row selecting itself is not a valid test.

<a id="ml-class-ensembles"></a>
##### 4.1.2.5 · Ensemble classification methods

**An ensemble combines several classifiers to make one decision.** It can help when the classifiers make different errors. Combining models that make the same mistakes gives less benefit.

<a id="ml-class-voting"></a>
###### 4.1.2.5.1 · Voting Classifier

**Voting Classifier combines predictions from several classifiers. Hard voting counts class labels; soft voting averages class probabilities. Giving models different weights can change the final decision.**

**1 · Read the example model predictions for the same ticket**

| Model | P(routine) | P(urgent) | Hard label | Chosen weight |
| --- | --- | --- | --- | --- |
| Tree | 0.2 | 0.8 | Urgent | 1 |
| Line | 0.7 | 0.3 | Routine | 3 |
| Neighbor | 0.4 | 0.6 | Urgent | 1 |

**2 · Choose hard voting or soft voting**

Unweighted hard vote: two urgent labels versus one routine → URGENT. Unweighted soft vote: mean urgent probability=(0.8+0.3+0.6)/3=0.566667 → URGENT at threshold 0.5.

**3 · Use weighted probabilities if validation shows they help**

Weighted P(urgent)=(1×0.8+3×0.3+1×0.6)/(1+3+1)=0.46 → ROUTINE. A chosen weighting can change the action; these weights are illustrative, not shown to be the best choice.

- Align class labels before averaging.
- Prefer useful error diversity.
- Poor or miscalibrated members can hurt the combination.
- Fit base models and tune weights without touching the final test labels.

**4 · Check predictions on data not used for training**

Fit base models without test labels; select weights on validation data. Evaluate the combined rule against each base model on the same unused cases; soft voting also needs meaningful class probabilities.

<a id="ml-class-bagging"></a>
###### 4.1.2.5.2 · Bagging Classifier

**Bagging Classifier trains base classifiers on different samples drawn with replacement, then combines their predictions. This can make an unstable learner, such as a decision tree, more stable.**

**1 · Start with the six completed routes**

| Distance (km) | Late label |
| --- | --- |
| 10.0 | 0 |
| 20.0 | 0 |
| 30.0 | 0 |
| 40.0 | 1 |
| 50.0 | 1 |
| 60.0 | 1 |

**2 · Draw rows with replacement; some repeat and some are left out**

| Tree | Drawn route distances (km) | Fitted cut (km) | P(late) for 42 km |
| --- | --- | --- | --- |
| 1 | 20, 10, 60, 20, 30, 10 | 45.000000 | 0.000000 |
| 2 | 60, 40, 20, 40, 10, 40 | 30.000000 | 1.000000 |
| 3 | 50, 20, 30, 50, 20, 20 | 40.000000 | 1.000000 |

**3 · Average the probabilities and choose a class**

- Each depth-1 tree chooses a class-impurity split and returns its reached leaf class share.
- Three bootstrap trees; random seed=7.
- Bagging can wrap other suitable classifiers too.

Mean P(late)=(0.000000 + 1.000000 + 1.000000)/3=0.666667. At threshold 0.5 → LATE.

- Useful for unstable learners.
- Repeating highly correlated mistakes gives little benefit.
- Random forest adds split-level feature randomness.
- OOB predictions use only learners that excluded the row; few learners and dependent data make OOB unreliable.

**4 · Check predictions on data not used for training**

Use untouched rows or suitable OOB predictions. Compare precision/recall, rare-class errors and the base learner. With dependent time/group data, naive OOB checks can be misleading.

<a id="ml-class-adaboost"></a>
###### 4.1.2.5.3 · AdaBoost Classifier

**AdaBoost Classifier trains weak classifiers one after another. It increases the weight of difficult training rows, so the next classifier pays more attention to them. The final prediction combines the classifiers using learned vote weights.**

**1 · Fit a one-split tree using row weights and check its mistakes**

| Ticket wait (h) | Actual urgency | Round-1 predicted | Initial weight | Updated weight |
| --- | --- | --- | --- | --- |
| 0.0 | 0 | 0 | 0.166667 | 0.100000 |
| 1.0 | 0 | 0 | 0.166667 | 0.100000 |
| 2.0 | 1 | 0 | 0.166667 | 0.500000 |
| 3.0 | 0 | 0 | 0.166667 | 0.100000 |
| 4.0 | 1 | 1 | 0.166667 | 0.100000 |
| 5.0 | 1 | 1 | 0.166667 | 0.100000 |

**2 · Calculate the model’s vote weight and update the row weights**

- Classical binary convention: labels and stump outputs are −1/+1.
- Weighted error ε=1/6.
- Learner strength α=½ ln[(1−ε)/ε]=0.804719.
- Correct rows multiply by exp(−α); mistakes by exp(+α); normalize to sum 1.

The single mistake receives weight 0.5; each correct case receives 0.1. Fit the next stump to these new weights, not a new copy of the original uniform weights.

| Round | Cut (hours) | Weighted error ε | Learner α | New ticket vote ±1 | Cumulative score |
| --- | --- | --- | --- | --- | --- |
| 1 | 3.500000 | 0.166667 | 0.804719 | -1 | -0.804719 |
| 2 | 1.500000 | 0.100000 | 1.098612 | 1 | 0.293893 |
| 3 | 2.500000 | 0.222222 | 0.626381 | 1 | 0.920275 |

**3 · Predict for a ticket waiting 2.5 hours**

- Final score F=Σαₘhₘ=0.920275; positive→urgent, negative→routine.
- Prediction: URGENT.
- Raw weighted votes are not automatically calibrated probabilities.

- Binary weak learner needs error below 0.5; zero error needs special stopping treatment.
- Noise and mislabeled rows can attract too much weight.
- This symmetric binary derivation differs in coefficient convention from multiclass SAMME; SAMME uses α=ln[(1−ε)/ε]+ln(K−1), before learning-rate scaling.

The worked example uses the classical symmetric binary derivation. Multiclass **SAMME** uses a different coefficient convention. [AdaBoostClassifier](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.AdaBoostClassifier.html) documents its supported formulation.

**Gradient boosting** is already explained in [4.1.2.2.4](#ml-class-gradient-boosting), including gradients, leaf corrections, logits, and probabilities. Its XGBoost, LightGBM, CatBoost, and histogram variants remain in the tree section.

**4 · Check predictions on data not used for training**

Select rounds, weak-learner complexity and rate on validation data. Compare confusion matrices and costly mistakes on unused cases; mislabeled/outlying rows can attract excessive weight.

<a id="ml-class-stacking"></a>
###### 4.1.2.5.4 · Stacking Classifier

**Stacking Classifier trains a meta-classifier to combine predictions from base models. It uses out-of-fold predictions, so each training forecast comes from a base model that did not train on that row’s target.**

**1 · Make each training forecast without fitting on that row**

- Six tickets; three stratified shuffled folds, seed=42.
- For each fold: fit depth-1 tree and logistic model on the OTHER folds; predict this fold.
- Repeat.
- Preprocessing stays inside each fold.

| Wait (h) | Actual urgent | OOF tree P(urgent) | OOF line P(urgent) |
| --- | --- | --- | --- |
| 0.0 | 0 | 0.000000 | 0.243863 |
| 1.0 | 0 | 0.000000 | 0.128613 |
| 2.0 | 1 | 0.000000 | 0.259400 |
| 3.0 | 0 | 1.000000 | 0.740638 |
| 4.0 | 1 | 1.000000 | 0.871425 |
| 5.0 | 1 | 0.666667 | 0.756218 |

**2 · Train the meta-classifier on these out-of-fold predictions**

Logistic meta-model, C=1: z=-0.245727 + (0.208248)p_tree + (0.306383)p_line; final P(urgent)=sigmoid(z).

**3 · Refit the base models and predict for a new 2.5-hour ticket**

| Stage | Calculated value |
| --- | --- |
| Refit each base model | Use all six training tickets, not the final test set |
| New base probabilities | tree=0.750000; line=0.499998 |
| Meta score / probability | z=0.063650; P(urgent)=0.515907 |
| Action at 0.5 | URGENT |

- The OOF matrix trains the meta-model; it does not evaluate the finished stack.
- Use outer validation or an untouched test set.
- Respect groups/time.
- If a base model trained on the same row’s target, its forecast can leak that answer into the combiner. Strongly correlated forecast columns can make the meta-model coefficients unstable.

**4 · Check predictions on data not used for training**

Evaluate the entire stack in an outer holdout or outer cross-validation loop. The OOF matrix trained the combiner; its rows are not an untouched score for the completed stack.

<a id="ml-class-blending"></a>
###### 4.1.2.5.5 · Blending

**Blending trains a classifier to combine base-model forecasts on a separate holdout set. The base models train on one set, the combiner trains on another, and a third set checks the finished system.**

**1 · Keep the three data roles separate**

- Base models fit on A.
- They predict B without seeing B labels.
- The combiner learns from B forecasts and B labels.
- C remains unused until evaluation.
- Below: supplied B forecasts; only the combiner is fitted in this demonstration.

| Blend row | Tree P(urgent) | Line P(urgent) | Actual urgent |
| --- | --- | --- | --- |
| 1 | 0.1 | 0.2 | 0 |
| 2 | 0.7 | 0.4 | 1 |
| 3 | 0.3 | 0.6 | 0 |
| 4 | 0.8 | 0.7 | 1 |
| 5 | 0.2 | 0.3 | 0 |
| 6 | 0.9 | 0.8 | 1 |

**2 · Fit a logistic combiner and use it to predict**

Fit C=10 logistic combiner: z=-2.379997+(3.758566)p_tree+(1.001254)p_line.

New forecasts: tree=0.8, line=0.6. Score z=1.227608; sigmoid(z)=0.773400 → URGENT at threshold 0.5.

- A small blend set can mislead.
- Use the same base-model fitting procedure when making new predictions.
- Refitting bases on A+B changes combiner inputs; validate that refitting strategy.
- Blending uses a holdout; stacking uses OOF forecasts.

**3 · Check predictions on data not used for training**

Use set C only after fitting base models on A and the combiner on B. Compare final precision/recall and probability loss with the individual base models; B is not the final test set.

<a id="ml-class-ensemble-comparison"></a>
###### 4.1.2.5.6 · Compare ensemble methods

| Method | Combination | Main check |
| --- | --- | --- |
| Voting | Fixed label votes or probability average | Class alignment, weights, and probability quality |
| Bagging | Resample, fit independently, aggregate | Learner instability, correlated errors, valid OOB use |
| AdaBoost | Reweight cases; combine weak learners | Noise, weighted errors, coefficient convention |
| Gradient boosting | Sequential loss-based corrections | Learning rate, rounds, leaf size, overfitting |
| Stacking | Learn from OOF forecast features | Fold leakage and outer evaluation |
| Blending | Learn from holdout forecasts | Representative blend set and consistent refitting |

See the [ensemble guide](https://scikit-learn.org/stable/modules/ensemble.html). Model disagreement alone is not a calibrated uncertainty estimate.

<a id="ml-class-probabilistic"></a>
##### 4.1.2.6 · Probabilistic classification models

**Probabilistic models use assumptions about features and classes to estimate class probabilities.** Logistic regression, LDA and QDA also give probabilities. This section covers Naive Bayes and Bayesian networks.

For Naive Bayes:

$$
P(c\mid\mathbf x)\propto P(c)\prod_jP(x_j\mid c)
$$

$c$: class; $x_j$: feature $j$; $P(c)$: class prior. “Naive” means **feature independence given the class**. Use log scores to avoid numerical underflow; normalize across classes.

<a id="ml-class-gaussian-nb"></a>
###### 4.1.2.6.1 · Gaussian Naive Bayes

**Gaussian Naive Bayes models each continuous feature with a Gaussian distribution within each class. It combines the feature densities with the class prior to predict class probabilities. It assumes the features are conditionally independent given the class.**

**1 · Read the measurements and their class labels**

| Temperature (°C) | Vibration (mm/s) | Fault label |
| --- | --- | --- |
| 40.0 | 0.2 | 0 |
| 45.0 | 1.2 | 0 |
| 50.0 | 0.7 | 0 |
| 60.0 | 2.2 | 1 |
| 65.0 | 3.2 | 1 |
| 70.0 | 2.7 | 1 |

$$
\log S_k=\log\pi_k-\frac12\sum_j\left[\log(2\pi\sigma_{kj}^2)+\frac{(x_j-\mu_{kj})^2}{\sigma_{kj}^2}\right],\qquad P(k\mid\mathbf x)=\frac{e^{\log S_k}}{\sum_r e^{\log S_r}}
$$

$\pi_k$: class prior; $\mu_{kj},\sigma_{kj}^2$: feature $j$'s mean and variance in class $k$; $S_k$: unnormalized class score. Subtract the largest log score before exponentiating.

**2 · Calculate a Gaussian mean and variance for each feature and class**

| Class | Prior | Temperature mean / variance | Vibration mean / variance |
| --- | --- | --- | --- |
| 0 | 0.500000 | 45.000000 / 16.666667 | 0.700000 / 0.166667 |
| 1 | 0.500000 | 65.000000 / 16.666667 | 2.700000 / 0.166667 |

- Means = class sums / class rows.
- Variances = mean squared deviations (maximum likelihood, divide by class row count).
- Temperature variance: (25+0+25)/3=16.666667.
- Here smoothing=0 because both variances are positive.

**3 · Calculate class probabilities for the new machine**

- Per-feature log density: −½ ln(2π variance) − (value−mean)²/(2 variance).
- Add feature log densities and the log prior.
- Conditional independence is GIVEN the class; features need not be independent overall.

| Class | Log prior | Temperature log density | Vibration log density | Total log score | Posterior |
| --- | --- | --- | --- | --- | --- |
| 0 | -0.693147 | -5.325644 | -6.773059 | -12.791850 | 0.002473 |
| 1 | -0.693147 | -5.325644 | -0.773059 | -6.791850 | 0.997527 |

- Normalize: posterior = exp(class score)/Σexp(scores), computed stably.
- P(fault)=0.997527 → FAULT at threshold 0.5.
- The two temperature log densities are equal here; vibration supplies the log-score difference.

- Use as a fast continuous-feature baseline.
- Check roughly Gaussian within-class shapes and duplicated/correlated evidence.
- A nearly zero variance can make the density calculation unstable. Use an appropriate variance-smoothing rule.
- A confident posterior can be miscalibrated; a density can exceed one because it is not a probability at one exact point.

**4 · Check predictions on data not used for training**

Fit means, variances and any preprocessing on training rows. Compare unseen fault recall, false alarms and log loss; correlated/duplicated evidence can make probabilities too confident.

<a id="ml-class-multinomial-nb"></a>
###### 4.1.2.6.2 · Multinomial Naive Bayes

**Multinomial Naive Bayes uses nonnegative count-like features, such as word counts. It learns word rates within each class, then combines those rates with the counts in a new document to predict its class.**

**1 · Use word counts as the features**

| Email | Count: free | Count: meeting | Spam label |
| --- | --- | --- | --- |
| 1 | 3 | 0 | 1 |
| 2 | 2 | 1 | 1 |
| 3 | 0 | 3 | 0 |
| 4 | 1 | 2 | 0 |

$$
P(w_j\mid k)=\frac{N_{kj}+\alpha}{\sum_rN_{kr}+\alpha V},\qquad \log S_k=\log\pi_k+\sum_j c_j\log P(w_j\mid k)
$$

$N_{kj}$: class-$k$ token count for word $j$; $\alpha$: smoothing strength; $V$: vocabulary size; $c_j$: new email's word count; $\pi_k$: class prior. Normalize class scores to obtain posterior probabilities.

**2 · Count words within each class and add Laplace smoothing**

- Vocabulary size V=2; smoothing α=1.
- P(word j | class k) = (class token count j + α)/(all class tokens + αV).
- Each class has two emails → prior=0.5.

| Class | Token totals (free, meeting) | Smoothed P(free) | Smoothed P(meeting) |
| --- | --- | --- | --- |
| Routine (0) | (1,5); total=6 | (1+1)/(6+2)=0.25 | (5+1)/(6+2)=0.75 |
| Spam (1) | (5,1); total=6 | (5+1)/(6+2)=0.75 | (1+1)/(6+2)=0.25 |

**3 · Score a new email: free twice, meeting once**

- Unnormalized spam score = 0.5×0.75²×0.25=0.0703125.
- Routine score=0.5×0.25²×0.75=0.0234375.
- Common document-count factor cancels when comparing classes.

P(spam)=0.0703125/(0.0703125+0.0234375)=0.750000 → SPAM. In practice add log rates multiplied by counts to avoid underflow.

- Use for nonnegative count-like text features; TF–IDF may also work empirically.
- Vocabulary/feature extraction must fit on training data.
- Correlated words and prior changes can distort probabilities; unseen words and zero counts need a defined policy.

**4 · Check predictions on data not used for training**

Fit vocabulary and class token rates on training emails only. Evaluate unseen spam precision/recall and probability loss; inspect new vocabulary and class-prior changes.

<a id="ml-class-bernoulli-nb"></a>
###### 4.1.2.6.3 · Bernoulli Naive Bayes

**Bernoulli Naive Bayes uses binary features that record presence or absence. Both present and absent features affect the class score. Repeating an already present word does not add more count evidence.**

**1 · Record whether each word is present or absent**

| Email | free present? | meeting present? | Spam label |
| --- | --- | --- | --- |
| 1 | 1 | 0 | 1 |
| 2 | 1 | 1 | 1 |
| 3 | 0 | 1 | 0 |
| 4 | 1 | 1 | 0 |

$$
\log S_k=\log\pi_k+\sum_j\left[x_j\log q_{kj}+(1-x_j)\log(1-q_{kj})\right]
$$

$x_j\in\{0,1\}$: presence indicator; $q_{kj}$: smoothed presence probability for feature $j$ in class $k$; $\pi_k$: class prior. Both presence and absence affect the score.

**2 · Calculate presence probabilities with smoothing**

For each feature and class: P(present)=(number of class emails containing word + α)/(number of class emails + 2α). α=1; class priors=0.5.

| Class | P(free present) | P(meeting present) |
| --- | --- | --- |
| Routine | (1+1)/(2+2)=0.5 | (2+1)/(2+2)=0.75 |
| Spam | (2+1)/(2+2)=0.75 | (1+1)/(2+2)=0.5 |

**3 · Score a new email: free present, meeting absent**

- Class likelihood = Π pⱼˣʲ(1−pⱼ)¹⁻ˣʲ.
- Spam score=0.5×0.75×(1−0.5)=0.1875.
- Routine score=0.5×0.5×(1−0.75)=0.0625.

P(spam)=0.1875/(0.1875+0.0625)=0.750000 → SPAM. Missing word meeting contributes through its absence factor; simply ignoring it would be a different model.

- Useful for binary features or short-text presence.
- Repeating an already present word does not add count evidence.
- Validate the feature representation; do not silently treat continuous measurements as binary without a meaningful rule.

| Variant | Feature representation | Main caution |
| --- | --- | --- |
| Gaussian | Continuous measurements | Within-class shape; tiny variances |
| Multinomial | Nonnegative counts / suitable text weights | Token-frequency assumptions and vocabulary leakage |
| Bernoulli | Binary indicators | Absence matters; counts are discarded |

All three can overcount correlated evidence. Validate calibration, smoothing, and priors. See [Naive Bayes](https://scikit-learn.org/stable/modules/naive_bayes.html).

**4 · Check predictions on data not used for training**

Apply the same training-fitted binary feature definition to test emails. Compare per-class recall/F1 with count-based NB; the best representation depends on the task.

<a id="ml-class-bayesian-network"></a>
###### 4.1.2.6.4 · Bayesian Networks

**A Bayesian Network uses a directed acyclic graph—a graph with no directed cycles—to show dependencies between variables and probability tables to describe them. We use these tables to update probabilities when evidence is observed. Unlike Naive Bayes, the graph can represent more feature dependencies.**

**1 · State the graph and the example probability tables**

- Graph: Rain → Traffic.
- Joint factorization: P(Rain,Traffic)=P(Rain)P(Traffic | Rain).
- These probabilities are supplied, not estimated from a hidden dataset.

| Weather state | Prior P(weather) | P(traffic \| weather) | Joint: prior × conditional |
| --- | --- | --- | --- |
| Rain | .2 | .8 | .16 |
| Dry | .8 | .1 | .08 |

**An equivalent training count table**

If the graph Rain → Traffic is specified, these dummy observations recover the supplied probabilities:

| Training weather | Traffic observed | No traffic | Total | Estimated P(traffic given weather) |
| --- | --- | --- | --- | --- |
| Rain | 16 | 4 | 20 | 16/20 = 0.8 |
| Dry | 8 | 72 | 80 | 8/80 = 0.1 |
| Total | 24 | 76 | 100 | Rain prior = 20/100 = 0.2 |

Count outcomes within each parent configuration → estimate conditional probabilities (with smoothing when needed) → retain the tables for inference. Learning the graph itself is a separate structure-search problem.

**2 · Observe traffic and add the probabilities of its possible causes**

P(traffic)=P(rain,traffic)+P(dry,traffic)=0.16+0.08=0.24. Unknown variables are summed out; observed evidence is held fixed.

**3 · Divide by the evidence probability to get the posterior**

- P(rain | traffic)=0.16/0.24=0.666667; P(dry | traffic)=0.08/0.24=0.333333.
- Rain has the largest posterior probability, so predict RAIN.
- Before evidence, rain prior was only 0.2.

- Training can estimate conditional tables from counts with smoothing, or use expert-supplied tables.
- The graph must be acyclic: following its directed arrows must never lead back to the starting node.
- The graph shows conditional dependencies: how variables depend on others after relevant information is given. An arrow does not automatically show cause and effect.
- Larger graphs require suitable exact or approximate inference; parameter uncertainty also matters.

Fit conditional tables from data or supply justified probabilities; inference updates beliefs after evidence. Graph arrows alone do not prove causation. See [conditional-parameter estimation](https://pgmpy.org/guides/parameter_estimation.html).

**4 · Check predictions on data not used for training**

Estimate conditional tables from training data or declare expert-supplied tables, then infer on unused cases. Compare predicted posterior probabilities with observed outcomes; test sensitivity to sparse counts and dependency assumptions.

<a id="ml-class-specialized"></a>
##### 4.1.2.7 · Specialized classification settings

**These sections describe how targets are organized or what reference data we have.** Choose a suitable base model for each setting; they are not all separate model families.

<a id="ml-class-multilabel"></a>
###### 4.1.2.7.1 · Multi-Label Classification

**Multilabel classification allows several labels to be correct for one case. A ticket can be both billing-related and urgent. We can fit one classifier per label, use classifier chains or share neural-network layers.**

**1 · Record one binary target for each possible label**

| Ticket labels | Billing | Delivery | Urgent |
| --- | --- | --- | --- |
| Actual target vector | 1 | 0 | 1 |
| Supplied model logit | 1.2 | -0.4 | 0.8 |

**2 · Calculate a probability and decision for each label**

| Label | Logit z | p=1/(1+exp(−z)) | Threshold | Predicted label | Binary log loss |
| --- | --- | --- | --- | --- | --- |
| Billing | 1.2 | 0.768525 | .5 | 1 | 0.263282 |
| Delivery | -0.4 | 0.401312 | .5 | 0 | 0.513015 |
| Urgent | 0.8 | 0.689974 | .5 | 1 | 0.371101 |

- Prediction=(1,0,1) → billing AND urgent.
- Probabilities sum to 1.859812; they are not required to sum to one.
- Mean binary loss=0.382466.

**3 · Choose how to learn the labels and measure errors**

- Binary relevance: fit one classifier per label.
- Classifier chains use earlier labels to help predict later ones. During prediction, earlier labels are model predictions, so mistakes can carry forward. Keep the training and prediction procedure consistent.
- Shared neural heads are another option.
- Tune thresholds using validation, not test labels.

- Evaluate per-label precision/recall, micro/macro F1 and Hamming loss.
- Exact-match accuracy counts the whole vector wrong if any label is wrong.
- Rare labels and chain error propagation need separate checks.

**4 · Check predictions on data not used for training**

On unused labeled tickets, compare each label and the complete vector. For the supplied target (1,0,1) and prediction (1,0,1): Hamming loss = 0/3 = 0; exact match = 1. Aggregate micro/macro F1 over a real test set.

<a id="ml-class-multioutput"></a>
###### 4.1.2.7.2 · Multi-Output Classification

**Multioutput classification predicts several categorical answers for one case. Each answer has its own classes. For example, a property listing may need both a region and a property-type prediction.**

**1 · List the outputs needed for this property**

| New listing | Area | Rooms | Unknown outputs |
| --- | --- | --- | --- |
| Example property | 100 m² | 3 | Region AND property type |

A model predicts one region and one property type. Supplied reached-leaf summaries from separate classifiers illustrate how each output is decoded; no joint model is claimed fitted here.

**2 · Calculate class probabilities separately for each output**

| Output | Class | Supplied leaf count | Probability within this output |
| --- | --- | --- | --- |
| Region | North | 4 | 4/5=0.8 |
| Region | South | 1 | 1/5=0.2 |
| Type | Apartment | 1 | 1/10=0.1 |
| Type | House | 6 | 6/10=0.6 |
| Type | Studio | 3 | 3/10=0.3 |

**3 · Choose one class for each output**

- Region → largest probability 0.8 → NORTH.
- Type → largest probability 0.6 → HOUSE.
- Final prediction=(North, House).
- Each output group sums to one; the two groups together sum to two.

- A simple baseline fits one classifier per output (MultiOutputClassifier).
- A shared model may exploit dependencies.
- Multilabel is the special case of several binary outputs.
- Score each output and important joint combinations; one strong output must not hide a weak one.

See [multioutput strategies](https://scikit-learn.org/stable/modules/multiclass.html). Multilabel classification is the binary-output special case; score each output separately.

**4 · Check predictions on data not used for training**

Evaluate each output separately and important joint predictions. If a dummy actual outcome is (North, Apartment), the prediction (North, House) gets region right but type wrong; a joint exact-match score is 0.

<a id="ml-class-ordinal"></a>
###### 4.1.2.7.3 · Ordinal Classification

**Ordinal classification predicts categories with a meaningful order, such as Low, Medium and High. An ordered-threshold model uses that order when calculating class probabilities. The order alone does not mean the gaps between classes are equal.**

**1 · Choose a model that uses the class order**

- Example: ordered logistic model.
- Shared feature score s; ordered cutpoints θ1≤θ2.
- P(priority>Low)=sigmoid(s−θ1); P(priority>Medium)=sigmoid(s−θ2).
- The same slope is used across the ordered thresholds. This is the proportional-odds assumption.

**2 · Use the example parameters to score a new ticket**

| Quantity | Value / calculation |
| --- | --- |
| Feature score | s=2 |
| Ordered cutpoints | θ1=0.613706; θ2=2.847298 |
| Above Low | sigmoid(2−θ1)=0.8 |
| Above Medium | sigmoid(2−θ2)=0.3 |

**3 · Subtract cumulative probabilities to get each class probability**

| Class | Calculation | Probability |
| --- | --- | --- |
| Low | 1−0.8 | 0.2 |
| Medium | 0.8−0.3 | 0.5 |
| High | 0.3 | 0.3 |

- Medium has the largest probability, so predict MEDIUM.
- Threshold order ensures P(>Low)≥P(>Medium); reversing them could produce a negative middle-class probability.
- Parameters above are supplied for a transparent forward calculation.

- Fit the ordered cutpoints and feature coefficients by maximizing the ordinal likelihood.
- Validate proportional odds and rank-distance errors, such as ordinal absolute error or weighted kappa.
- If mistakes have different costs, the best action may differ from the class with the largest probability.
- Ordering does not imply equal numerical spacing between labels.

An ordered-logit model has a proportional-odds assumption; class order does not imply equal spacing. See [OrderedModel](https://www.statsmodels.org/stable/generated/statsmodels.miscmodels.ordinal_model.OrderedModel.html).

**4 · Check predictions on data not used for training**

Preserve the order when scoring errors. If a separate ticket is actually High and predicted Medium, rank error is one level; Low would be two. Ordering does not prove equal real-world costs between levels.

<a id="ml-class-one-class"></a>
###### 4.1.2.7.4 · One-Class Classification / Novelty Detection

**One-class classification learns a reference region, often using normal cases only, and flags new cases outside that region. This helps when fault examples are scarce. An unusual case still needs investigation; it is not automatically a confirmed fault.**

**1 · Learn the normal reference region without fault labels**

| Reference machine | Temperature (°C) | Vibration (mm/s) |
| --- | --- | --- |
| 1 | 56.0 | 1.9 |
| 2 | 58.0 | 2.15 |
| 3 | 60.0 | 2.0 |
| 4 | 63.0 | 2.1 |
| 5 | 64.0 | 1.9 |

- Declared scaling: u1=(temperature−60)/10; u2=(vibration−2)/0.5.
- Fit an RBF OneClassSVM with gamma=1, nu=0.2.
- The estimator learns a boundary around the normal reference cases. It is not trained as an ordinary labeled normal-versus-fault classifier.

**2 · Scale the new measurement and check its boundary score**

| New temperature | New vibration | Scaled feature vector | Fitted decision score |
| --- | --- | --- | --- |
| 80 | 3 | [(80−60)/10, (3−2)/0.5]=[2,2] | -0.730514 |

- Decision score = fitted support similarity sum minus offset.
- Score<0 → outside reference region → INVESTIGATE.
- Score≥0 → accepted as inlier by the threshold.
- A negative score flags an unusual case. It is not a probability or proof of a fault.

<img src="../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/217-one-class-classification-small-diagram.png" alt="One-Class Classification / Novelty Detection: compact model diagram; calculations are in the editable tables." width="100%" style="--vditor-image-max-height: none; display: block; width: 100%; height: auto; max-height: none;">

- Under standard conditions, nu bounds the training outlier fraction above and support-vector fraction below; it is not the future fault rate.
- Abnormal reference rows, changed operating conditions, scaling or too many features can distort the learned boundary.
- Investigate alerts and check the method on realistic new cases.

This method learns from reference cases rather than ordinary labeled normal/fault pairs. Check whether abnormal rows entered the reference data, whether operating conditions changed, and how many alerts are valid. [novelty and outlier detection](https://scikit-learn.org/stable/modules/outlier_detection.html).

**3 · Check predictions on data not used for training**

Use confirmed normal/fault cases not used in fitting. Report false-alarm rate, detection recall and operating-mode errors. A negative novelty score is a prompt to investigate, not confirmed fault probability.

<a id="ml-class-neural"></a>
##### 4.1.2.8 · Neural networks for classification

**Neural classifiers learn feature combinations through layers and use an output head to make class predictions. Choose the output head and loss for the kind of labels we need.**

<a id="ml-class-mlp"></a>
###### 4.1.2.8.1 · MLP / Feed-Forward Classifier

**An MLP Classifier combines features through fully connected layers with nonlinear activations. Its output layer produces class scores or probabilities. Training compares these with the actual labels and adjusts the weights.**

**1 · Read the visitor’s features and the starting weights**

| Ad clicks | Weekend | Prepared features | Actual booking |
| --- | --- | --- | --- |
| 200 | 1 | x=[2,1]; clicks in hundreds | 1 |

- Hidden weight rows W=[[0.5,−0.2],[−0.3,0.8]], biases b=[0.1,0].
- Output weights v=[2,−1], output bias c=0.5.
- These are starting values for one learning step, not a final trained solution.

$$
\mathbf h=\operatorname{ReLU}(W\mathbf x+\mathbf b),\quad z=\mathbf v^\top\mathbf h+c,\quad p=\sigma(z),\quad L=-y\log p-(1-y)\log(1-p)
$$

$W,\mathbf b$: hidden weights/biases; $\mathbf v,c$: output weights/bias; $y$: actual binary label; $p$: predicted positive-class probability. The table traces each quantity and its update.

**2 · Make a forward pass: weighted sums, ReLU and sigmoid**

| Step | Calculation | Value |
| --- | --- | --- |
| Hidden unit 1 | 0.5×2−0.2×1+0.1 | 0.9 |
| Hidden unit 2 | −0.3×2+0.8×1 | 0.2 |
| ReLU | max(0,z), applied to each hidden value | h=[0.9,0.2] |
| Output logit | 2×0.9−1×0.2+0.5 | 2.100000 |
| Booking probability | sigmoid(logit) | 0.890903 |
| Decision at 0.5 | Probability exceeds threshold | BOOKING |

**3 · Calculate loss and gradients, then update all parameters together**

- Actual booking y=1.
- Binary cross-entropy L=−ln(p)=0.115520.
- Output-logit gradient δout=p−y=-0.109097.
- Backpropagation uses the chain rule to calculate gradients. The optimizer then uses those gradients to update the parameters.

| Parameter group | Gradient | Update rule |
| --- | --- | --- |
| Output weights v | δout×h = [-0.098187, -0.021819] | v ← v−0.1×gradient |
| Output bias c | -0.109097 | c ← c−0.1×gradient |
| Hidden sums | δout×v×ReLU′ = [-0.218194, 0.109097] | Only active ReLU units pass gradients |
| Hidden weight rows W | [-0.436387, -0.218194]; [0.218194, 0.109097] | W ← W−0.1×gradient |
| Hidden biases b | [-0.218194, 0.109097] | b ← b−0.1×gradient |

- Recompute with all updated parameters: logit=2.448616; P(booking)=0.920460; loss=0.082882.
- This training row improves.
- Lower loss on one training row does not show that the model will predict new cases well.

<img src="../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/218-neural-classifier-small-diagram.png" alt="Neural Network Classifier: compact model diagram; calculations are in the editable tables." width="100%" style="--vditor-image-max-height: none; display: block; width: 100%; height: auto; max-height: none;">

**4 · Choose the output head for the target**

| Target structure | Output / loss | Decision |
| --- | --- | --- |
| Binary | One sigmoid + binary cross-entropy | Threshold |
| Exclusive multiclass | Softmax + categorical cross-entropy | One largest class probability |
| Multilabel | Separate sigmoids + binary losses | Threshold per label |
| Multioutput | One suitable head per output | One decision per output |

- Use nonlinear activations to learn nonlinear feature combinations.
- Fit scaling on training data. Use validation to choose layer width/depth, learning rate, regularization and early stopping.
- Training is nonconvex: different starting weights and random seeds can lead to different fits.
- A connection weight does not give one fixed feature effect for the whole network. Check probability calibration when decisions depend on probabilities.

The output-head table includes binary, multiclass, multilabel, and multioutput targets. A point probability does not automatically give calibrated uncertainty. See [supervised neural networks](https://scikit-learn.org/stable/modules/neural_networks_supervised.html).

**5 · Check predictions on data not used for training**

Train using the training data and use validation for early stopping. Then predict cases not used in either step. Check class errors and probability loss. Lower loss on the one training visitor does not show that the model predicts new visitors well.

<a id="ml-class-recurrent"></a>
###### 4.1.2.8.2 · Recurrent Classifier

**A Recurrent Classifier reads an ordered sequence and carries a hidden state from one step to the next. It uses this summary to predict a class. The same recurrent weights are reused across time and trained using backpropagation through time.**

**1 · Keep the observations in their original order**

| Hour | New tickets | Input u (tickets / 10) |
| --- | --- | --- |
| 1 | 10 | 1.0 |
| 2 | 20 | 2.0 |
| 3 | 30 | 3.0 |

- Supplied RNN parameters: h0=0; input weight wx=0.5; recurrent weight wh=0.4; hidden bias=0.
- Use hₜ=tanh(0.5uₜ+0.4hₜ₋₁).
- The same weights are reused at every hour.

$$
h_t=\tanh(w_xu_t+w_hh_{t-1}+b_h),\quad z=w_oh_T+b_o,\quad p=\sigma(z)
$$

$u_t$: hour-$t$ input; $h_t$: carried hidden state; $w_x,w_h$: shared input/recurrent weights; $w_o$: output weight; $b_h,b_o$: biases. $T$: final observed hour. Training uses the actual later label, never future inputs unavailable at prediction time.

**2 · Update the hidden state one hour at a time**

| Hour | Update | Hidden state |
| --- | --- | --- |
| 1 | tanh(0.5×1+0.4×0.000000) | 0.462117 |
| 2 | tanh(0.5×2+0.4×0.462117) | 0.828974 |
| 3 | tanh(0.5×3+0.4×0.828974) | 0.949981 |

- Final sigmoid head: z=2h3−1=0.899963; P(escalation)=sigmoid(z)=0.710942.
- At 0.5 → ESCALATE.
- The hidden state summarizes earlier inputs using the learned weights. Its value is not a ticket count.

**3 · Use the actual next-period label to update the weights**

If actual escalation y=1: binary log loss=0.341165; output gradient p−y=-0.289058. Backpropagation through time traces this error through shared recurrent steps.

| Time step | Hidden-sum gradient δt | How it is obtained |
| --- | --- | --- |
| 3 | -0.056387 | (p−y)×2×(1−h3²) |
| 2 | -0.007055 | δ3×0.4×(1−h2²) |
| 1 | -0.002219 | δ2×0.4×(1−h1²) |

Shared input-weight gradient Σδt uₜ=-0.185490; recurrent-weight gradient Σδt hₜ₋₁=-0.050004. An optimizer subtracts learning rate × gradients, then repeats across sequences.

<img src="../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/219-recurrent-classifier-small-diagram.png" alt="Recurrent Network Classifier: compact model diagram; calculations are in the editable tables." width="100%" style="--vditor-image-max-height: none; display: block; width: 100%; height: auto; max-height: none;">

- Split by time and entity where needed. Keep future observations and overlapping-window information from leaking across the split.
- Across many time steps, gradients can become too small or too large. LSTM/GRU gates or gradient clipping can help.
- CNNs can classify local sequence/spatial patterns; choose a classification head rather than a numerical regression head.
- Use a bidirectional network only when both directions of context are available at prediction time.

**4 · Check predictions on data not used for training**

Keep the recurrent weights and threshold fixed. Test future periods or entities kept out of training. Check escalation recall, false alerts and loss. Overlapping windows must not leak test information, and a forecast must not use future hours.

<a id="ml-class-neural-architectures"></a>
###### 4.1.2.8.3 · Match architecture to data

| Architecture | Useful structure | Classification example / check |
| --- | --- | --- |
| ANN / shallow MLP | Tabular feature combinations | Visitor booking; validate against simpler baselines |
| Deep feed-forward network | Multiple learned feature layers | Complex interactions; depth alone does not ensure improvement |
| RNN | Ordered observations | Sequence-level escalation; avoid future leakage |
| LSTM / GRU | Gated recurrent state | Longer dependencies; monitor gradient/training behavior |
| Bidirectional recurrent model | Both directions of an available sequence | Use only context available at prediction time |
| CNN / temporal CNN | Local spatial or temporal patterns | Image classes / sensor events; causal filtering where needed |
| Transformer / attention model | Context-dependent representations | Text or sequence classes; valid masks and available context |

Use sigmoid for binary output, softmax for multiclass with one correct class per case, separate sigmoids for multilabel, or separate appropriate output heads. Reuse architecture details from [ANN](../04-Deep-Learning/Deep-Learning.md#dl-ann), [RNN](../04-Deep-Learning/Deep-Learning.md#dl-rnn), [CNN](../04-Deep-Learning/Deep-Learning.md#dl-cnn), and [the deep-learning overview](../04-Deep-Learning/Deep-Learning.md).

<a id="ml-class-evaluation"></a>
##### 4.1.2.9 · Classification evaluation and model choice

**We evaluate a classifier by checking its predictions on cases it did not train on.** Accuracy, ranking, probability quality and decision costs tell us different things about the model.

**1 · Use test emails that were not used for training or tuning**

- 100 emails: 95 routine, 5 spam.
- Positive class=spam.
- Score≥0.5 predicts spam.
- Test scores are supplied for this metric demonstration; they are not used to fit a model.

| Actual / predicted | Predicted routine | Predicted spam |
| --- | --- | --- |
| Actual routine | TN = 93 | FP = 2 |
| Actual spam | FN = 2 | TP = 3 |

**2 · Calculate each metric and read what it tells us**

| Metric | Calculation | Question answered |
| --- | --- | --- |
| Accuracy | (93+3)/100 = 0.96 | How many labels are correct overall? |
| Always-routine baseline | 95/100 = 0.95; spam recall=0 | Could majority guessing look good? |
| Precision | TP/(TP+FP)=3/5=0.6 | Of spam alerts, how many are spam? |
| Recall / sensitivity | TP/(TP+FN)=3/5=0.6 | Of actual spam, how much was found? |
| Specificity | TN/(TN+FP)=93/95=0.978947 | Of routine emails, how many stayed unflagged? |
| F1 | 2PR/(P+R)=0.6 | Harmonic balance of precision and recall |
| Balanced accuracy | (recall+specificity)/2=0.789474 | Give each class equal recall weight |
| Binary log loss | mean[−y ln p−(1−y)ln(1−p)]=0.342444 | How much probability loss? |
| Binary Brier score | mean[(p−y)²]=0.098444 | How large are squared probability errors? |

**3 · Check the threshold, ranking and probability calibration separately**

- Lower threshold → more alerts; recall usually rises, precision can change.
- ROC-AUC=0.851579; average precision (AP)=0.571852.
- AP is a recall-weighted precision summary, not automatically trapezoidal PR area.

<img src="../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/220-classification-evaluation-worked-example.png" alt="Evaluate A Classifier · One Shared Example: compact model diagram; calculations are in the editable tables." width="100%" style="--vditor-image-max-height: none; display: block; width: 100%; height: auto; max-height: none;">

- A ROC curve plots true-positive rate against false-positive rate as the threshold changes.
- A precision–recall curve focuses on finding the positive class.
- Neither curve shows whether the predicted probabilities match observed class frequencies.
- Calibration curves compare predicted probabilities with observed frequencies; log loss/Brier also reflect discrimination and are not pure calibration measures.

- For multiclass with one correct class per case, report per-class confusion and macro/weighted summaries.
- Micro combines the decisions before scoring. Macro gives each class or label equal weight. A frequency-weighted average can hide poor results on rare classes.
- Multilabel exact-match/Hamming/F1 and ordinal rank-distance metrics answer different questions.
- Choose thresholds and fit calibration using validation data or a valid cross-validation procedure. Keep final test labels out of these choices.

| Need | Choose / inspect | Caution |
| --- | --- | --- |
| Few unnecessary alerts | Precision and false-positive costs | High precision can coexist with low recall |
| Find most positives | Recall / sensitivity and false-negative costs | More alerts can increase false positives |
| Equal class attention | Balanced accuracy, per-class recall, macro scores | Weighted averages may hide rare-class errors |
| Threshold-free ranking | ROC-AUC, PR curve, average precision | Ranking is not calibration; inspect positive-class prevalence |
| Probability quality | Log loss, Brier score, calibration curve | Log loss/Brier combine several aspects, not calibration alone |
| Ordinal predictions | Rank-distance error, weighted kappa, error costs | Class order does not guarantee equal error costs |
| Multilabel outputs | Per-label scores, micro/macro F1, Hamming and exact-match accuracy | Each metric weights mistakes differently |

See [classification metrics](https://scikit-learn.org/stable/modules/model_evaluation.html) and [calibration](https://scikit-learn.org/stable/modules/calibration.html).

**Problem and target → baseline → valid training/validation split → preprocessing and tuning → threshold/calibration → untouched test → monitoring.** Calibrate using data not used to fit the underlying model, or a valid cross-validation scheme. Tune decisions on validation data; final test data remain untouched.

| Family | Useful starting situation | Main tradeoff |
| --- | --- | --- |
| Linear / discriminant | Simple baseline or class-distribution assumptions | Boundary/shape assumptions and feature design |
| Trees / tree ensembles | Nonlinear tabular rules and interactions | Complexity, number or weight of rows in a leaf, probability quality |
| SVM | Useful margin/kernel structure | Scaling, tuning, computational cost |
| Neighbors | Meaningful local similarity | High dimensions, coverage, query cost |
| General ensembles | Useful differences among base-model errors | Leakage control and operational cost |
| Naive Bayes / Bayesian networks | Fast probabilistic baseline or explicit dependencies | Distribution/independence/structure assumptions |
| Specialized settings | Overlapping, multiple, ordered, or reference-only targets | Match the target and evaluation method correctly |
| Neural networks | Learned combinations or sequence/spatial context | Data, optimization, resources, and interpretability |

No model family is best for every problem. Compare the same held-out cases, errors in important groups, calibration, prediction time, memory and maintenance. These worked examples explain the methods; they are not an accuracy ranking.

---

<a id="ml-unsupervised"></a>
### 4.2 · Unsupervised learning

**Unsupervised learning finds patterns in data without using a supplied target label. We choose the features and the kind of pattern to look for, then check whether the result is stable and useful.** A group found by the model is not automatically a real customer type or a correct business answer.

| Main type | What we want to find | Example |
| --- | --- | --- |
| Clustering | Groups of similar rows | Customers with similar ordering habits |
| Anomaly detection | Rows that differ from reference behavior | Unusual equipment readings |
| Association rules | Items that occur together | Products bought in the same basket |
| Dimensionality reduction | A smaller representation of the features | Compress correlated sensor measurements |

**Prepare the data before choosing the algorithm**

| Decision | What to do and why |
| --- | --- |
| What one row represents | Decide whether it is a customer, session, machine or transaction. Mixing them changes the question. |
| Which features matter | Use information relevant to the pattern. An ID should not become a numerical distance. |
| Missing values and duplicates | Handle them deliberately. Repeated rows can change estimated density, centers and counts. |
| Scaling | For distance-based methods, a large-unit feature can dominate. Fit the chosen scaling on training/reference rows. |
| Categories | Use a meaningful distance or a category-aware method. Coding Red = 1, Blue = 2 does not make Blue twice Red. |
| How results will be used | Decide whether the model only describes this dataset or must handle new rows later. Not every method has a native `predict` or `transform`. |
| How to evaluate | Compare settings, samples and time periods. Labels may be available for evaluation even though they were not used for fitting. |

For a future prediction task, keep validation/test data out of learned scaling, embeddings and model settings. A plot fitted to the entire dataset is exploratory; it is not an untouched estimate of future performance.

<a id="ml-unsup-clustering"></a>
#### 4.2.1 · Clustering

**Clustering puts similar rows into groups without using known group labels. The groups depend on the features, distance rule and algorithm, so the same data can have more than one useful grouping.**

We use this small customer dataset in several examples. **Weekly orders are a feature, not a target to predict.**

| Customer | C1 | C2 | C3 | C4 |
| --- | --- | --- | --- | --- |
| Orders per week | 1 | 2 | 8 | 9 |

| Family | How it forms groups | Main choice |
| --- | --- | --- |
| Partitioning | Assign rows to representatives | Number of groups and distance rule |
| Hierarchical | Merge or split groups in stages | Linkage/split rule and where to cut |
| Density-based | Connect dense neighborhoods | Density settings and noise handling |
| Distribution-based | Fit a mixture of probability distributions | Components, covariance and regularization |
| Graph-based | Group rows connected by strong similarities | How to build the graph |
| Mode-seeking | Move toward dense peaks | Neighborhood bandwidth |

<a id="ml-unsup-kmeans"></a>
##### 4.2.1.1 · K-Means

**K-Means divides numerical rows into $k$ groups and represents each group by its mean, called a centroid. It repeatedly assigns rows to their nearest centroid and updates the means to reduce within-group squared distance.**

<a id="ml-unsup-distance-choices"></a>
**1 · Choose features, scaling and the right distance**

**A distance tells us how different two rows are using the chosen features. A small distance means similar feature values under that rule. It does not automatically mean the customers have the same needs.**

For two customer profiles, weekly orders differ by **3** and weekly visits by **4**. These are feature differences, not target errors.

| Distance | Formula for prepared feature vectors $\mathbf u,\mathbf v$ | Calculation here | What it measures |
| --- | --- | --- | --- |
| **Euclidean / L2** | $\sqrt{\sum_j(u_j-v_j)^2}$ | $\sqrt{3^2+4^2}=\mathbf5$ | Straight-line distance across the feature coordinates |
| **Squared Euclidean** | $\sum_j(u_j-v_j)^2$ | $3^2+4^2=\mathbf{25}$ | The squared distance used in ordinary K-Means cost |
| **Manhattan / L1** | $\sum_j\lvert u_j-v_j\rvert$ | $3+4=\mathbf7$ | Sum of absolute differences, like moving along grid directions |

$j$ indexes feature columns. In **one dimension**, Euclidean and Manhattan both equal the absolute difference. That is why the earlier weekly-order example could not show their difference. Squaring does not change which center is closest, but it changes the total fitting cost and how strongly large distances contribute.

<img src="../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/229-euclidean-manhattan-distance-small.png" alt="Straight-line and grid-path distances for feature differences three and four; circles and diamonds show equal-distance boundaries." width="100%" style="display:block; width:100%; height:auto; max-height:none; --vditor-image-max-height:none;">

**When to use which distance**

| Situation | Useful choice | Reason / remaining check |
| --- | --- | --- |
| Numerical features where straight-line closeness makes sense | Euclidean | Fits ordinary K-Means geometry. Check scale, compactness and outliers; features do not have to be normally distributed just to run the algorithm. |
| Absolute differences should add, or movement is restricted to grid directions | Manhattan | Adds each coordinate difference without squaring. It can reduce the pull of a large coordinate difference relative to squared loss, but is not automatically robust or best in high dimensions. |
| Document/embedding direction matters more than vector magnitude | Cosine distance | Compares direction. Choose a compatible method, such as a suitable spherical K-Means or medoid method; ordinary K-Means does not accept a cosine distance parameter. |
| Presence sets where shared absences should not count as similarity | Jaccard distance | Useful for sets or suitable binary features. It ignores shared absences; counts/quantities need their own formulation. |
| Categorical fields | Mismatch / Hamming-based dissimilarity | K-Modes uses category mismatches. State whether the distance is a count or a proportion. Arbitrary numeric category codes are not measurements. |
| Numerical features with important correlations | Mahalanobis distance | Accounts for covariance; needs a stable, suitable covariance estimate. It is not a drop-in metric for standard K-Means. |
| Mixed numerical and categorical records | A justified mixed distance or K-Prototypes | Decide how numeric and category differences are weighted. Gower-style dissimilarity is another option for methods supporting it. |

**Changing the distance can change the nearest profile**

Suppose a new customer's prepared feature vector is (0,0). Compare two candidate profiles on the same feature scale:

| Profile | Prepared feature values | Euclidean distance | Manhattan distance |
| --- | --- | --- | --- |
| A | (3,0) | 3 | **3** |
| B | (2,2) | **√8 ≈ 2.828427** | 4 |

Euclidean chooses **B**; Manhattan chooses **A**. The metric changes what we call “close”; it is not merely another way to display the same number.

There is no distance that is always best. Choose it from what a feature difference means, then compare stability and task usefulness. Cosine distance ignores some magnitude information; Manhattan still needs sensible units. [Pairwise distance reference](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.pairwise_distances.html)

**Standard K-Means uses squared Euclidean distance and mean updates.** We cannot replace its distance with Manhattan while keeping the same mean-update algorithm and claim it still minimizes an L1 cost.

| Method | Fitting cost / representative |
| --- | --- |
| **K-Means** | Sum of squared Euclidean distances; representative is the **mean** |
| **K-Medians** | Sum of Manhattan distances; representative is the **coordinate-wise median** |
| **K-Medoids** | Chosen dissimilarity to an **actual observed row**; score candidate medoids using that distance |

For one group containing values **1,2,10**, the median 2 gives total absolute distance **1+0+8=9**. The mean $13/3$ gives total absolute distance **34/3 ≈ 11.333333**. The mean is right for squared-error fitting; it need not minimize absolute error.

**Scale before measuring closeness**

If spend is recorded in rupees and orders are small counts, spend can dominate either Euclidean or Manhattan distance. Standardization uses training means and standard deviations; robust scaling can use a median and IQR when justified. Scaling changes the geometry—it does not remove outliers or make every feature useful.

Save the fitted transform and use it for new rows. Add feature weights only when their meaning is justified and validated. In the one-feature worked fit below, we retain raw weekly orders to keep the arithmetic clear. Try **$k=2$** for that fit; we compare candidate values of $k$ after the trace.

<a id="ml-unsup-kmeans-plusplus"></a>
**2 · Choose initial centers with K-Means++**

**K-Means++ chooses starting centers that are more likely to be spread apart. It is an initialization method, not a separate clustering algorithm or a way to choose K.** After initialization, the usual K-Means assignment and mean updates still run.

For the basic unweighted K-Means++ rule:

1. Choose the first center randomly from the data.
2. For each row, find its squared distance $D_i^2$ to the **nearest already selected center**.
3. Choose the next center with probability $D_i^2/\sum_rD_r^2$.
4. Recalculate these nearest-center distances and repeat until $k$ centers are selected.

If the first center is **1 order/week**:

| Customer's weekly orders | Squared distance to selected center 1 | Chance of being the next center |
| --- | --- | --- |
| 1 | 0 | 0 |
| 2 | 1 | 1/114 ≈ 0.88% |
| 8 | 49 | 49/114 ≈ 42.98% |
| 9 | 64 | 64/114 ≈ 56.14% |

This makes 8 or 9 more likely, but does **not** always choose the farthest row. Suppose this draw chooses 9. We now start the worked fit with centers **1 and 9**.

Scikit-learn commonly uses a **greedy K-Means++ variant** that tries several local candidates at a center-selection step. The table illustrates the basic probability rule, not every detail of that implementation. Set the variant deliberately when reproducing an exact initialization. [K-Means++ reference](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.kmeans_plusplus.html)

Different starts can still reach different local minima. **`n_init`** controls how many full starts we try; keep the run with the lowest training inertia for that K. **`random_state`** helps reproduce randomness, not guarantee the best grouping. State `n_init` explicitly when comparing runs; its default behavior can depend on the initialization and library version.

**3 · Assign each customer to the nearest center**

| Customer / weekly orders | Squared distance to 1 | Squared distance to 9 | Choose |
| --- | --- | --- | --- |
| C1 / 1 | (1−1)² = 0 | (1−9)² = 64 | Group A |
| C2 / 2 | 1 | 49 | Group A |
| C3 / 8 | 49 | 1 | Group B |
| C4 / 9 | 64 | 0 | Group B |

**4 · Update the means and repeat**

| Operation | Calculation | Result |
| --- | --- | --- |
| New center A | (1+2)/2 | **1.5** |
| New center B | (8+9)/2 | **8.5** |
| Assign again | Compare distances to 1.5 and 8.5 | Same membership |
| Final within-group SSE, or inertia | 0.25+0.25+0.25+0.25 | **1** |

$$
J=\sum_i\|\mathbf u_i-\boldsymbol\mu_{c_i}\|_2^2,
\qquad c_i=\arg\min_j\|\mathbf u_i-\boldsymbol\mu_j\|_2^2
$$

$\mathbf u_i$: prepared features for row $i$; $\boldsymbol\mu_j$: centroid $j$; $c_i$: assigned group. Recompute each centroid as its assigned rows' mean. Stop when the assignments/centers change little enough or an iteration limit is reached. Implementations need a rule for empty clusters.

<img src="../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/222-kmeans-assignment-and-centers-small.png" alt="Customer orders and K-means centers before and after the mean update." width="100%" style="display:block; width:100%; height:auto; max-height:none; --vditor-image-max-height:none;">

**5 · Assign a new customer using the saved centers**

A new customer places **7 orders/week**. Squared distances: $(7-1.5)^2=30.25$ and $(7-8.5)^2=2.25$. Assign to **group B** without changing the fitted centers.

<a id="ml-unsup-select-k"></a>
**6 · Compare candidate values of K**

**K is the number of groups we ask K-Means to fit. It is a hyperparameter, not a number that K-Means learns automatically.** Choosing K is different from choosing K initial centers.

Use the same data, features and scaling for each candidate K. Fit each candidate with enough restarts before comparing results.

| Trial K | One best grouping of orders 1,2,8,9 | Training inertia / SSE | Mean Euclidean silhouette |
| --- | --- | --- | --- |
| 1 | {1,2,8,9}; center 5 | 16+9+9+16 = **50** | Undefined: no other group to compare |
| 2 | {1,2}, {8,9} | **1** | **0.856410** |
| 3 | {1,2}, {8}, {9}, or a tied equivalent | **0.5** | **0.422619**; singleton rows contribute 0 |
| 4 | One customer per group | **0** | Undefined: every row is its own group |

**Elbow method:** plot K against inertia. Look for a bend after which extra groups reduce error much less. Here K=1 → 2 removes **49**, while K=2 → 3 removes only **0.5**. That suggests K=2 as a simple candidate; an elbow is not a statistical proof and may be unclear or absent.

The best achievable inertia cannot increase when we allow more centers, so choosing the smallest inertia alone favors more groups. Imperfect finite-iteration/local fits can behave differently. A lower cost under a different scaling is also not automatically a better model.

<img src="../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/230-selecting-k-inertia-silhouette-small.png" alt="For the same four customers, inertia drops from fifty to one at K two, while silhouette favors two over three groups." width="100%" style="display:block; width:100%; height:auto; max-height:none; --vditor-image-max-height:none;">

**Silhouette method:** compare how close rows are within their group with how far they are from other groups. Higher average silhouette is one useful check; also inspect the distribution within each group. See the [full silhouette calculation](#ml-unsup-silhouette-worked) below.

**Stability and usefulness:** try different seeds, samples and later periods. Check whether similar customer profiles return, whether groups are large enough to use, and whether each group supports a useful action. Cluster ID numbers can swap between runs. A grouping does not become stable just because the same fixed seed reproduces it. [Silhouette-based K comparison](https://scikit-learn.org/stable/auto_examples/cluster/plot_kmeans_silhouette_analysis.html)

There may be several reasonable K values at different levels of detail—or no convincing cluster structure. The **gap statistic** compares the observed log within-cluster dispersion with results from a stated reference distribution. Its conclusion depends on that reference choice; it is an additional method, not an automatic truth about K. [Gap statistic paper](https://statistics.stanford.edu/technical-reports/estimating-number-clusters-dataset-gap-statistic)

**7 · Evaluate the fitted grouping and its limits**

| Check | What it answers / what to do |
| --- | --- |
| Inertia and elbow | How tightly the chosen centers fit these prepared features; compare K under the same setup |
| Silhouette | How separated groups are under the chosen distance; inspect low/negative-score rows |
| Davies–Bouldin / Calinski–Harabasz | Additional compactness/separation checks; their usual forms use Euclidean centroid geometry |
| Group sizes and profiles | Are there empty, tiny, duplicate or hard-to-interpret groups? |
| New rows or later periods | Apply the saved scaler and centers; inspect assignment distances and changes in group sizes |
| Resampling stability | Do broadly similar groups return after small data changes? |
| Downstream outcome | Does segmentation actually help the intended analysis or decision? |

A new customer's nearest-center assignment is not automatically a class probability. K-Means will still choose a nearest center for a very distant row; add a separately validated distance/review rule if unfamiliar cases need rejection.

K-Means works best when squared-Euclidean compactness is useful. It can split curved groups poorly, be pulled by outliers or divide unequal-size/density groups in an unhelpful way. It does not require normally distributed features just to calculate a fit. Choose another method when its grouping idea better fits the data. [KMeans reference](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.KMeans.html)


<a id="ml-unsup-kmedoids"></a>
##### 4.2.1.2 · K-Medoids

**K-Medoids represents each group by an actual observed row, called a medoid. It tries to reduce the total distance to those representatives. This helps when we need real example cases or a distance rule that is unsuitable for a mean.**

**1 · Read five customers and choose initial medoids**

| Customer | A | B | C | D | E |
| --- | --- | --- | --- | --- | --- |
| Orders/week | 1 | 2 | 3 | 8 | 9 |

Choose $k=2$, absolute distance and medoids **1 and 9**. Assign each row to its closest medoid. Initial total distance = $0+1+2+1+0=4$.

**2 · Try replacing one medoid with a nonmedoid**

This is one full PAM-style swap comparison. After a proposed swap, reassign **all** rows before calculating cost.

| Proposed replacement | New medoids | Total nearest-medoid distance | Decision |
| --- | --- | --- | --- |
| 1 → 2 | 2, 9 | **3** | Best improvement |
| 1 → 3 | 3, 9 | 4 | No improvement |
| 1 → 8 | 8, 9 | 18 | Worse |
| 9 → 2 | 1, 2 | 14 | Worse |
| 9 → 3 | 1, 3 | 12 | Worse |
| 9 → 8 | 1, 8 | 4 | No improvement |

**3 · Accept the improving swap and repeat**

Choose medoids **2 and 9**. Groups are {1,2,3} and {8,9}; cost = $1+0+1+1+0=3$. No strictly improving swap remains here; a tied solution may use 8 instead of 9.

**4 · Assign a new row and evaluate**

For 7 orders/week, distances to 2 and 9 are 5 and 2 → second group. Compare cost, stability and task usefulness under the chosen distance. Medoids can be less sensitive than means to extreme values, but are not immune to bad features or distances. Pairwise distances and swaps can be expensive. [KMedoids reference](https://scikit-learn-extra.readthedocs.io/en/stable/generated/sklearn_extra.cluster.KMedoids.html)

<a id="ml-unsup-kmodes"></a>
##### 4.2.1.3 · K-Modes and mixed-feature grouping

**K-Modes groups categorical rows by counting mismatched feature values. Each group is represented by the most common category in each column, rather than a numerical mean.**

**1 · Start with categorical customer records**

| Customer | Channel | Payment | Mismatches to (Mobile, Card) | Mismatches to (Web, Cash) |
| --- | --- | --- | --- | --- |
| A | Mobile | Card | 0 | 2 |
| B | Mobile | Card | 0 | 2 |
| C | Mobile | Cash | 1 | 1 |
| D | Web | Cash | 2 | 0 |
| E | Web | Cash | 2 | 0 |
| F | Web | Card | 1 | 1 |

**2 · Assign rows and update the category modes**

Start with the two prototypes shown above. Send ties to the first group in this example.

| Group | Assigned rows | Updated prototype | Total mismatches |
| --- | --- | --- | --- |
| A | A, B, C, F | Mobile appears 3 times; Card 3 times → **(Mobile, Card)** | 2 |
| B | D, E | **(Web, Cash)** | 0 |

**3 · Repeat, predict and check**

The prototypes do not change, so the assignments stay the same. A new (Web, Card) customer ties; use the declared tie rule. Try other starts and check how much ties and rare categories affect the result.

Use K-Modes when simple categorical mismatch is meaningful. A field with many categories or several near-duplicate fields can dominate the cost. **K-Prototypes** combines numerical distance with categorical mismatch for mixed data; its weighting controls how much each part matters. [K-Modes/K-Prototypes implementation](https://github.com/nicodv/kmodes)

<a id="ml-unsup-agglomerative"></a>
##### 4.2.1.4 · Agglomerative clustering and dendrograms

**Agglomerative clustering starts with one group per row and merges groups step by step. A linkage rule tells us how to measure distance between groups. The recorded merges form a hierarchy that we can cut at different levels.**

**1 · Choose a distance and linkage rule**

Use weekly orders **1, 2, 8, 9** and absolute distance. Start with single linkage: the distance between two groups is their closest pair of rows.

**2 · Find the closest groups, merge them and recalculate**

| Stage | Comparison / calculation | Result |
| --- | --- | --- |
| Start | Four single-customer groups | {1}, {2}, {8}, {9} |
| Merge 1 | Closest pair: 1 and 2, distance 1 | {1,2} |
| Merge 2 | 8 and 9 also have distance 1 | {8,9} |
| Final merge | Closest cross-group pair: 2 and 8, distance 6 | {1,2,8,9} |

The first two merges tie; either order gives the same hierarchy here.

**3 · Read the dendrogram and choose a cut**

<img src="../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/223-hierarchical-dendrogram-small.png" alt="Single-linkage dendrogram for four customers, with merge heights 1, 1 and 6." width="100%" style="display:block; width:100%; height:auto; max-height:none; --vditor-image-max-height:none;">

The vertical axis is **merge distance**, not time or model accuracy. A cut at height 3 keeps {1,2} and {8,9}; a cut above 6 joins everything.

| Linkage | How group distance is calculated | Final merge height here |
| --- | --- | --- |
| Single | Closest cross-group pair | 6 |
| Complete | Farthest cross-group pair | 8 |
| Average | Mean of all cross-group distances | 7 |
| Ward | Merge with the smallest increase in within-group SSE | About 9.8995 under SciPy's Ward distance convention |

Ward uses Euclidean geometry. Its height is not the raw nearest-pair distance. Single linkage can connect groups through a chain of intermediate rows; complete linkage favors tighter groups.

**4 · Evaluate and decide how new rows will be handled**

Check several cuts, linkage rules and resamples. Standard agglomerative clustering describes the fitted rows and has no native new-row prediction in scikit-learn. Refit on a new batch or define and validate a separate assignment rule; do not silently call nearest-centroid assignment the original algorithm. [AgglomerativeClustering reference](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.AgglomerativeClustering.html)

<a id="ml-unsup-divisive"></a>
##### 4.2.1.5 · Divisive clustering

**Divisive clustering starts with all rows in one group and splits groups into smaller ones. It gives a top-down hierarchy. The result depends on which group we split next and how that split is made.**

**1 · Put the customers in one group**

Use orders **1, 2, 8, 9**. Mean = 5; SSE = $16+9+9+16=50$.

**2 · Split a selected group and keep its children**

Here we use **bisecting K-Means**, one specific divisive method—not the definition of every divisive algorithm.

| Stage | Calculation | Result |
| --- | --- | --- |
| Split all four customers into two | Two-means gives centers 1.5 and 8.5 | {1,2}, {8,9} |
| Compare costs | Parent SSE 50 → child SSE 1 | Reduction **49** |
| If four leaves are requested | Split each pair again | Single-customer leaves; SSE 0 |

**3 · Stop and evaluate the chosen level**

Stop at the required number of groups, a minimum size or a validated improvement rule. Lower training SSE alone keeps favoring more groups. Check whether each finer split is stable and useful. A chosen divisive strategy need not reproduce an agglomerative hierarchy. [BisectingKMeans reference](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.BisectingKMeans.html)

<a id="ml-unsup-dbscan"></a>
##### 4.2.1.6 · DBSCAN

**DBSCAN joins rows connected through dense neighborhoods and can leave isolated rows as noise. We choose a neighborhood radius and minimum sample count instead of choosing the number of clusters first.**

**1 · Read drop-off locations along a road**

| Location ID | A | B | C | D | E | F | G |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Road position (km) | 1 | 2 | 3 | 8 | 9 | 10 | 20 |

Choose **eps = 1.1 km** and **min_samples = 3**, counting the row itself, as in scikit-learn.

**2 · Count neighbors and identify core, border and noise rows**

| Position | Neighbors within eps, including itself | Count | Type after cluster expansion |
| --- | --- | --- | --- |
| 1 | 1, 2 | 2 | Border of first group |
| 2 | 1, 2, 3 | 3 | **Core** |
| 3 | 2, 3 | 2 | Border of first group |
| 8 | 8, 9 | 2 | Border of second group |
| 9 | 8, 9, 10 | 3 | **Core** |
| 10 | 9, 10 | 2 | Border of second group |
| 20 | 20 | 1 | **Noise** |

**3 · Expand from core rows**

Visit a core row → add its neighbors → continue through any newly reached core rows. A border row joins but does not expand the cluster. A row first marked noise can later become a border row if a core reaches it.

Core 2 reaches 1 and 3 → {1,2,3}. Core 9 reaches 8 and 10 → {8,9,10}. Position 20 stays noise. The two groups are not joined because there is no chain of neighboring core rows between them.

**4 · Check the result and handle new locations deliberately**

Inspect eps, minimum count, distance, group stability and the noise fraction. DBSCAN can handle irregular connected shapes, but one radius can fail when densities differ. High-dimensional distances can also be unhelpful. A border row touching two clusters can be order-dependent.

Scikit-learn DBSCAN has no native `predict` for new rows. A validated rule based on nearby training core rows is an extra rule; adding new data and refitting can change core status and connectivity. [DBSCAN reference](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.DBSCAN.html)

<a id="ml-unsup-optics"></a>
##### 4.2.1.7 · OPTICS

**OPTICS records how rows are reached through dense neighborhoods across distance scales. Its ordering and reachability plot help us inspect groups when one DBSCAN radius is hard to choose. A separate extraction step turns that structure into cluster labels.**

**1 · Use the same seven road positions**

Set min_samples = 3 and max_eps = infinity for this trace. The **core distance** is the distance to the third nearest row, including itself. A proposed reachability from a processed core row is the larger of that row's core distance and the distance to the neighbor.

**2 · Update the next reachable rows in order**

| Visit order | Road position | Core distance | Best recorded reachability | Where it comes from |
| --- | --- | --- | --- | --- |
| 1 | 1 | 2 | Infinity | Starting row; no predecessor |
| 2 | 2 | 1 | 2 | max(core distance of 1 = 2, distance 1) |
| 3 | 3 | 2 | 1 | max(core distance of 2 = 1, distance 1) |
| 4 | 8 | 2 | 5 | Reach from 3 across the gap |
| 5 | 9 | 1 | 2 | Reach from 8; max(2,1) |
| 6 | 10 | 2 | 1 | Improved by 9; max(1,1) |
| 7 | 20 | 11 | 10 | Best previous reach is from 10 |

Keep the smallest available reachability proposal for an unprocessed row and visit the next best row. Ties and starting order can change the displayed ordering.

<img src="../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/224-density-neighborhoods-and-reachability-small.png" alt="DBSCAN cores and borders beside an OPTICS reachability plot for road locations." width="100%" style="display:block; width:100%; height:auto; max-height:none; --vditor-image-max-height:none;">

**3 · Extract groups and check the settings**

DBSCAN-style extraction at eps = 2.1 gives **{1,2,3}, {8,9,10}, noise {20}**. Xi extraction instead finds sufficiently steep reachability changes and has its own settings. OPTICS is not simply DBSCAN with an automatically perfect eps.

Check reachability valleys, minimum cluster size, extraction parameters and stability. The usual estimator describes the fitted batch, rather than supplying a general new-row classifier. [OPTICS reference](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.OPTICS.html)

<a id="ml-unsup-hdbscan"></a>
##### 4.2.1.8 · HDBSCAN

**HDBSCAN builds a hierarchy of density-connected groups, then selects groups that persist across density levels. It can find groups with different densities and mark some rows as noise, without asking for one global eps.**

**1 · Calculate local core distances**

Use orders **1, 2, 8, 9**, min_samples = 2 including itself, and min_cluster_size = 2. Each row's core distance is **1**, its nearest other row's distance.

**2 · Replace raw distance with mutual reachability**

$$
d_{\mathrm{mr}}(a,b)=\max\{d_{\mathrm{core}}(a),d_{\mathrm{core}}(b),d(a,b)\}
$$

$d_{\mathrm{core}}$: local core distance; $d(a,b)$: chosen feature distance. The maximum prevents a sparse row from creating a deceptively cheap connection.

| Connection | Calculation | Mutual reachability |
| --- | --- | --- |
| 1 ↔ 2 | max(1,1,1) | 1 |
| 2 ↔ 8 | max(1,1,6) | 6 |
| 8 ↔ 9 | max(1,1,1) | 1 |

**3 · Build and condense the hierarchy**

A minimum spanning tree uses edges with weights **1, 6, 1** to connect these rows with minimum total weight. Raise the density requirement, equivalently reduce the allowed distance: the bridge of 6 breaks before either close pair.

Condense branches using the minimum cluster size. Cluster stability measures how long rows remain in a group as density level changes. Selection methods such as excess of mass compare parent and child stability; selecting every visible branch is not the algorithm.

**4 · Read and evaluate the selected groups**

For this example, the standard fitted selection returns **{1,2} and {8,9}**. That matches the transparent hierarchy; it is not a rule to always cut at the largest edge. Other data/settings can produce noise or no selected clusters.

Check minimum sizes, distance, persistence and noise behavior. Membership strengths are not verified probabilities of a true customer type. New-row prediction depends on the implementation: scikit-learn HDBSCAN has no native `predict`; some other implementations offer approximate assignment with additional fitted data. [HDBSCAN reference](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.HDBSCAN.html)

<a id="ml-unsup-gmm"></a>
##### 4.2.1.9 · Gaussian Mixture Models and Expectation-Maximization

**A Gaussian Mixture Model (GMM) describes data using several Gaussian components. Each row can have a probability of belonging to each component. This helps when groups overlap and a hard assignment hides that uncertainty.**

**Expectation-Maximization (EM)** is the fitting procedure used here. It alternates between estimating component membership and updating component parameters. EM is a general procedure, not another name for GMM.

**1 · Choose components and starting parameters**

Use orders **1, 2, 8, 9**; two components; starting means **2 and 8**, variances **4 and 4**, and mixture weights **0.5 each**. These are given starting values.

**2 · E-step: calculate membership weights**

$$
r_{ij}=\frac{\pi_j\mathcal N(u_i;\mu_j,\sigma_j^2)}{\sum_k\pi_k\mathcal N(u_i;\mu_k,\sigma_k^2)}
$$

$r_{ij}$: responsibility, or fitted component probability, for row $i$ and component $j$; $\pi_j$: mixture weight; $\mu_j,\sigma_j^2$: component mean and variance. A Gaussian **density** is not a probability at one exact value; the normalized component weights are probabilities.

| Customer / orders | Responsibility A | Responsibility B |
| --- | --- | --- |
| C1 / 1 | 0.997527 | 0.002473 |
| C2 / 2 | 0.989013 | 0.010987 |
| C3 / 8 | 0.010987 | 0.989013 |
| C4 / 9 | 0.002473 | 0.997527 |

For the first customer, component score ratio B/A is $\exp[-(49-1)/8]=e^{-6}$. Therefore A's probability is $1/(1+e^{-6})=0.997527$.

**3 · M-step: update parameters using those weights**

$$
N_j=\sum_i r_{ij},\quad
\pi_j=\frac{N_j}{n},\quad
\mu_j=\frac{\sum_i r_{ij}u_i}{N_j},\quad
\sigma_j^2=\frac{\sum_i r_{ij}(u_i-\mu_j)^2}{N_j}
$$

$N_j$ is an effective weighted count; it need not be an integer. $n$ is the total row count. In several dimensions, update a covariance matrix instead of one variance.

| Component | Effective count | Updated mean | Updated variance | Updated mixture weight |
| --- | --- | --- | --- | --- |
| A | 2.000000 | 1.542851 | 0.548123 | 0.500000 |
| B | 2.000000 | 8.457149 | 0.548123 | 0.500000 |

**4 · Repeat until the likelihood changes little enough**

Total log likelihood improves from **−9.443885 to −6.164736** after this one E/M round. Continue alternating; one round is not a converged fit. Exact EM does not decrease the likelihood, but can reach a local optimum. Numerical tolerances or extra penalties require their own checks.

<img src="../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/225-gaussian-mixture-one-em-update-small.png" alt="Mixture component densities before and after one responsibility and parameter update." width="100%" style="display:block; width:100%; height:auto; max-height:none; --vditor-image-max-height:none;">

**5 · Score a new customer and evaluate**

Using the **one-round parameters** above, a new customer with 7 orders/week has component B probability about **0.999999999989**. Choose B if a hard label is needed. This confident number depends on a very small, artificial Gaussian fit; it does not prove a real customer type.

Compare component count, covariance type, restarts, held-out log likelihood and BIC/AIC. For the same data, lower BIC/AIC balances likelihood against parameter count; neither proves useful segments. Covariance regularization helps prevent a component collapsing around too few rows. [GaussianMixture reference](https://scikit-learn.org/stable/modules/generated/sklearn.mixture.GaussianMixture.html)

<a id="ml-unsup-spectral"></a>
##### 4.2.1.10 · Spectral clustering

**Spectral clustering groups rows using a similarity graph. It first turns graph connections into a new set of coordinates, then groups those coordinates. This can separate connected shapes that a nearest-centroid rule splits poorly.**

**1 · Build a similarity graph**

Four shops have supplied visit-overlap similarities: shops A–B connect with weight 1; C–D connect with weight 1; other weights are 0. This graph is given for a transparent calculation, not learned from hidden data.

$$
W=\begin{bmatrix}0&1&0&0\\1&0&0&0\\0&0&0&1\\0&0&1&0\end{bmatrix},\quad
D=I,\quad L=D-W
$$

$W$: symmetric similarity matrix; $D$: diagonal matrix of row sums; $I$: identity matrix; $L$: unnormalized graph Laplacian. Normalized Laplacians are also common.

**2 · Find the low-eigenvalue directions**

Here $L$ has eigenvalues **0, 0, 2, 2**. One valid pair of zero-eigenvalue vectors is $(1,1,0,0)/\sqrt2$ and $(0,0,1,1)/\sqrt2$.

| Shop | New coordinate 1 | New coordinate 2 | Group in the new coordinates |
| --- | --- | --- | --- |
| A | 0.707107 | 0 | First pair |
| B | 0.707107 | 0 | First pair |
| C | 0 | 0.707107 | Second pair |
| D | 0 | 0.707107 | Second pair |

**3 · Group the coordinates and check the graph**

K-Means with two groups on these rows separates **A/B from C/D**. The eigenvector basis can rotate or change sign without changing this grouping.

Choose the similarity rule, neighborhood size/kernel and group count carefully. A disconnected graph or a bad neighborhood graph can determine the answer before the final grouping. Large graphs can be costly. Standard scikit-learn spectral clustering has no native new-row `predict`; an extension or refit is a separate decision. [SpectralClustering reference](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.SpectralClustering.html)

<a id="ml-unsup-mean-shift"></a>
##### 4.2.1.11 · Mean Shift

**Mean Shift moves starting points toward dense peaks by repeatedly averaging nearby rows. Starting points that reach the same peak are combined into a group. We choose a bandwidth rather than fixing the cluster count first.**

**1 · Choose a bandwidth and starting points**

Use weekly orders **1, 2, 8, 9** and a flat-window bandwidth of **1.5 orders/week**. Start from each observed row.

**2 · Move each start to its neighborhood mean**

| Start | Rows within bandwidth | New location | Next update |
| --- | --- | --- | --- |
| 1 | 1, 2 | 1.5 | Same mean → stop |
| 2 | 1, 2 | 1.5 | Same mean → stop |
| 8 | 8, 9 | 8.5 | Same mean → stop |
| 9 | 8, 9 | 8.5 | Same mean → stop |

**3 · Combine nearby converged peaks and assign rows**

Two peaks remain: **1.5 and 8.5**. Assign rows to their selected peak. With nearest-peak assignment, a new value 7 joins the 8.5 peak. Some settings instead leave rows outside peak neighborhoods unassigned.

**4 · Evaluate the bandwidth**

A small bandwidth can produce many peaks; a large one can merge useful groups. Check group stability, scaling and computation. The result depends on the window/kernel and peak-merging rules. [MeanShift reference](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.MeanShift.html)

<a id="ml-unsup-scalable-clustering"></a>
##### 4.2.1.12 · Mini-Batch K-Means, BIRCH and Affinity Propagation

These methods address different fitting needs. They do not share one training objective.

| Method | How training works | Small calculation / output | Main check |
| --- | --- | --- | --- |
| **Mini-Batch K-Means** | Read small batches; assign rows; update each center using its accumulated count | A center of 2 based on 2 rows receives 8: new center = (2×2+8)/3 = **4** | Faster approximate updates; compare inertia and stability with full K-Means |
| **BIRCH** | Store compact summaries in a clustering-feature tree; absorb a row if the subcluster stays small enough, otherwise create/split nodes; optionally cluster the summaries | A subcluster with values 1,2 has count 2, sum 3, sum of squares 5. Add 3 → count 3, sum 6, squares 14; radius = √(14/3−2²) = **0.816497** | Radius threshold, branching factor, order and numeric scaling change the summaries |
| **Affinity Propagation** | Exchange responsibility and availability messages between candidate exemplars until exemplar choices settle | Similarities and a self-preference decide which observed rows represent groups; output is exemplar IDs and memberships | Preference affects group count; damping helps avoid oscillation; pairwise messages can need substantial memory |

For affinity propagation, a responsibility compares how good candidate $k$ is against other candidates for row $i$. An availability measures whether other rows support $k$ as an exemplar. These are fitting messages, not class probabilities.

Use the same evaluation checks below. A speed improvement or automatically selected group count does not establish better groups. [Mini-Batch K-Means](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.MiniBatchKMeans.html), [BIRCH](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.Birch.html), [Affinity Propagation](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.AffinityPropagation.html).

<a id="ml-unsup-cluster-evaluation"></a>
##### 4.2.1.13 · Clustering evaluation and choosing a method

**A clustering score measures a property of the grouping, not whether the groups are the correct business answer. Use several checks rather than choosing a model from one score or one plot.**

<a id="ml-unsup-silhouette-worked"></a>
**1 · Understand silhouette with one complete calculation**

**Silhouette compares a row's closeness to its own group with its closeness to the next-best group. It uses feature distances and fitted group labels; it does not need true target labels.**

For row $i$:

$$
a_i=\text{mean distance to the other rows in its own group},\qquad
b_i=\min_{C\ne C_i}\text{mean distance from }i\text{ to rows in }C
$$

$$
s_i=\frac{b_i-a_i}{\max(a_i,b_i)}
$$

$C_i$: row $i$'s fitted group; $C$: another group; $a_i$: within-group distance; $b_i$: mean distance to the nearest competing **group**. Exclude the row itself from $a_i$. The competing group is chosen by its mean distance—not its nearest individual row or centroid.

For fitted groups **A={1,2} and B={8,9}**, using ordinary Euclidean distance on weekly orders:

| Row | Own-group mean distance $a_i$ | Other-group mean distance $b_i$ | Silhouette calculation | Result |
| --- | --- | --- | --- | --- |
| 1 | Distance to 2 = 1 | [(8−1)+(9−1)]/2 = 7.5 | (7.5−1)/7.5 | **0.866667** |
| 2 | Distance to 1 = 1 | [(8−2)+(9−2)]/2 = 6.5 | (6.5−1)/6.5 | **0.846154** |
| 8 | Distance to 9 = 1 | [(8−1)+(8−2)]/2 = 6.5 | (6.5−1)/6.5 | **0.846154** |
| 9 | Distance to 8 = 1 | [(9−1)+(9−2)]/2 = 7.5 | (7.5−1)/7.5 | **0.866667** |
| **Overall mean** | | | Sum of four scores / 4 | **0.856410** |

**How to read the score**

| Score | What it suggests |
| --- | --- |
| Near +1 | The row is much closer to its own group than to the competing group |
| Near 0 | The two mean distances are similar; the row may lie near an overlap/boundary |
| Negative | The competing group's mean distance is smaller; inspect whether this row's assignment or the grouping is useful |

A score of 0.85 is **not 85% accuracy or an 85% chance that a cluster is correct**. There is no universal “above 0.5 means correct” rule. A singleton gets score 0 by the usual implementation convention. If both compared distances are zero, use the implementation's defined handling rather than divide by zero.

Silhouette can use Euclidean, Manhattan or a suitable precomputed distance. For standard K-Means, ordinary Euclidean silhouette is common even though the training cost sums **squared** Euclidean distances. For Manhattan K-Medoids, use a Manhattan silhouette when that matches the intended geometry. Do not silently compare scores calculated under different distance rules as though nothing changed.

A high average can hide a small badly grouped cluster. Inspect per-cluster distributions, negative rows, minimum group size and stability. Silhouette can favor compact groups over meaningful curved/density-connected groups. It is usually undefined unless **2 ≤ number of labels ≤ number of rows − 1**; duplicate/degenerate data need extra care. Large pairwise calculations may need a representative sample. [Silhouette score reference](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.silhouette_score.html)

**2 · Compare the internal metrics**

For orders **1,2,8,9**, groups {1,2} and {8,9}, and ordinary Euclidean distance:

| Metric | Calculation / meaning | Result here | Better direction |
| --- | --- | --- | --- |
| **Silhouette** | For a row, $a$ = mean distance to its own other group members; $b$ = smallest mean distance to another group. Score = $(b-a)/\max(a,b)$ | Row 1: $a=1,b=7.5$ → 0.866667. Row 2: $a=1,b=6.5$ → 0.846154. Overall **0.856410** | Higher; usually between −1 and 1 |
| **Davies–Bouldin index** | For each group, compare within-group scatter with separation from the most similar other group | Each group's mean distance from its center = 0.5; center distance = 7 → **1/7 = 0.142857** | Lower |
| **Calinski–Harabasz index** | Between-group dispersion per degree of freedom divided by within-group dispersion per degree of freedom | Between SS = 49; within SS = 1; $n=4,k=2$: $(49/1)/(1/2)$ = **98** | Higher |

These scores need valid group counts and can be undefined for degenerate data. Silhouette requires at least two labels and fewer labels than rows. Single-row groups use a special zero-silhouette convention. State how noise rows are treated; silently treating all noise as one real cluster can distort a comparison.

**3 · Check stability and meaning**

| Check | What to do |
| --- | --- |
| Different starts and resamples | Compare whether broadly similar groups return. Cluster ID 0 is only a name; IDs can swap between fits. |
| Known labels, if available for evaluation | ARI compares pairwise grouping beyond chance; AMI/NMI compare shared information. Fit without those labels, then assess agreement. |
| Useful geometry | Silhouette and centroid-based scores can favor compact groups over valid curved/density groups. |
| Mixture density | Compare held-out log likelihood and suitable BIC/AIC, not only hard-label silhouette. |
| Business use | Inspect group sizes, feature profiles, support and whether a group leads to a sensible action. |
| Future use | Test the actual refitting/assignment procedure on later or held-out data. |

**4 · Match the model to the pattern**

| Need | Useful starting method | Caution |
| --- | --- | --- |
| Compact numerical groups | K-Means / Mini-Batch K-Means | Scale and chosen $k$ |
| Real representative cases or custom distance | K-Medoids | Pairwise cost and distance quality |
| Categorical / mixed features | K-Modes / K-Prototypes | Mismatch definition and numeric/category weighting |
| Several grouping levels | Agglomerative or divisive | Linkage/split rule and cut level |
| Irregular shapes and noise | DBSCAN | One radius may miss varying densities |
| Density structure across scales | OPTICS / HDBSCAN | Extraction, minimum sizes and noise treatment |
| Overlapping Gaussian-like groups | GMM | Component assumptions and covariance stability |
| Graph-connected structure | Spectral | Similarity graph and scalability |
| Dense peaks with no fixed group count | Mean Shift | Bandwidth and computation |

[Clustering evaluation guide](https://scikit-learn.org/stable/modules/clustering.html#clustering-performance-evaluation)

**Use the distance supported by the algorithm's objective**

| Method | Distance/similarity choice | What to reconsider when it changes |
| --- | --- | --- |
| K-Means / Mini-Batch / Bisecting K-Means | Squared Euclidean cost with mean centers | Features, scaling, K and initializations; changing to L1 calls for a different objective/update |
| K-Medians | Manhattan cost with coordinate-wise medians | Units, feature weights and K |
| K-Medoids | A supported meaningful distance or precomputed dissimilarity, including L1/L2 in suitable implementations | Medoid cost, assignments and validation under that distance |
| Hierarchical: single/complete/average | A supported distance with the chosen linkage | Merge heights and the resulting hierarchy |
| Hierarchical: Ward | Euclidean-based variance increase | Do not substitute Manhattan into Ward's usual formula |
| DBSCAN / OPTICS / HDBSCAN | Supported distance on prepared features | Radius/core distances, density settings, neighbors and noise; retune after changing units or metric |
| K-Modes / K-Prototypes | Categorical mismatches; mixed numeric/category cost for K-Prototypes | Category weighting, numerical scale and prototype interpretation |
| Spectral clustering | A **similarity graph**, such as an RBF affinity or suitable neighbor graph | A large distance means dissimilar; do not pass distances as affinities without the required conversion |
| GMM | Gaussian component likelihood with covariance and priors | It is not ordinary nearest-center Manhattan/Euclidean clustering; change the distribution model when needed |
| Common Mean Shift implementation | Euclidean neighborhoods and a bandwidth | Rescale/reconsider bandwidth and the implementation's supported kernel |

For DBSCAN, eps = 1 has a different meaning after standardization or after changing the metric. For silhouette with precomputed distances, pass a distance matrix for the **same evaluated rows in the same order**, with valid self-distances; a similarity matrix is not interchangeable with it.


<a id="ml-unsup-anomalies"></a>
#### 4.2.2 · Anomaly detection

**Anomaly detection finds rows that differ from expected behavior. A high anomaly score means a row deserves attention under the chosen model; it does not prove fraud, failure or incorrect data.**

| Setting | What data we fit on | What we want to do |
| --- | --- | --- |
| Outlier detection | A batch that may already contain unusual rows | Find unusual rows in that batch |
| Novelty detection | A mostly normal reference set | Flag unusual future rows |
| Labeled fault classification | Known normal/fault labels | Learn the supplied class distinction; this is supervised |

A detector can learn a low-density region, distance, isolation path or reconstruction error. Check whether the data contain several valid operating modes before labeling a rare mode abnormal. [Outlier and novelty settings](https://scikit-learn.org/stable/modules/outlier_detection.html)

<a id="ml-unsup-statistical-anomalies"></a>
##### 4.2.2.1 · Statistical methods: Z-score, IQR and MAD

**Statistical methods flag values that are far from a reference center or range. They are easy baselines, but their usefulness depends on the distribution, time pattern and meaning of the measurement.**

**1 · Read the equipment readings**

| Reading ID | A | B | C | D | E | F | G |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Vibration (mm/s) | 10 | 11 | 12 | 12 | 13 | 14 | 50 |

**2 · Calculate a reference range or standardized distance**

| Method | Calculation on these readings | Interpretation |
| --- | --- | --- |
| **IQR rule** | With linear-interpolated quartiles: Q1 = 11.5, Q3 = 13.5, IQR = 2. Fences: Q1−1.5 IQR = 8.5; Q3+1.5 IQR = 16.5 | 50 exceeds the upper fence |
| **MAD / modified Z-score** | Median = 12. Absolute deviations = 2,1,0,0,1,2,38; MAD = 1. Modified score for 50 = 0.6745(50−12)/1 = **25.631** | Far from the robust center; a common screening threshold is an absolute score above 3.5 |
| **Ordinary Z-score** | $(u-\mu)/\sigma$, with reference mean $\mu$ and standard deviation $\sigma$ | Useful when the reference distribution and scale support it; extremes can pull both mean and SD |

**3 · Flag, investigate and validate**

Flag 50 for investigation under either illustrated robust rule. Check sensor errors, changed operation and genuine rare events. If MAD or SD is zero, the division needs an explicit fallback; adding an arbitrary tiny number can create misleading scores.

For future alerts, estimate the reference statistics on a training/baseline period and keep them fixed until a planned update. Seasonal equipment may need a seasonal baseline or residual-based checks. Common fences are screening rules, not guaranteed false-alarm probabilities. A multifeature alternative is **Mahalanobis distance**, which accounts for covariance but needs a stable reference covariance and suitable distribution assumptions.

<a id="ml-unsup-distance-anomalies"></a>
##### 4.2.2.2 · Distance-based anomaly detection

**Distance-based methods flag rows that are far from other reference rows. A common score is the distance to the $k$th neighbor or the average distance to the nearest $k$ neighbors.**

**1 · Choose the feature, distance and score rule**

Use road positions **1,2,3,8,9,10,20 km**. This example scores each existing row against its **two nearest other rows** using mean absolute distance; it is not the KNN class-voting rule.

**2 · Find neighbors and calculate scores**

| Row | Two nearest other positions | Distances | Mean distance score |
| --- | --- | --- | --- |
| 2 | 1, 3 | 1, 1 | **1** |
| 9 | 8, 10 | 1, 1 | **1** |
| 20 | 10, 9 | 10, 11 | **10.5** |

**3 · Apply a threshold and evaluate**

Under an illustrative threshold of **3 km**, position 20 is flagged. Choose a real threshold from validation/reference behavior and the cost of false alerts—not from a desire to flag a fixed example.

Fit scaling using reference data. A large-unit or irrelevant feature can dominate distance. Sparse but valid groups can look anomalous, and high-dimensional distances can lose meaning. For a new row, search only the saved reference set; do not use its unknown fault label or count the row as its own neighbor.

<a id="ml-unsup-lof"></a>
##### 4.2.2.3 · Local Outlier Factor (LOF)

**LOF compares a row's local density with the density around its neighbors. It can flag a row that is unusually isolated relative to its own neighborhood, even when different valid groups have different densities.**

**1 · Find neighbors and their core distances**

Use vibration values **0,1,2,10 mm/s** and $k=2$ other neighbors. Here $k$-distance means distance to the second nearest other row.

| Vibration | Two neighbors | k-distance |
| --- | --- | --- |
| 0 | 1, 2 | 2 |
| 1 | 0, 2 | 1 |
| 2 | 1, 0 | 2 |
| 10 | 2, 1 | 9 |

**2 · Calculate reachability distance and local reachability density**

$$
\operatorname{reach}_k(a,b)=\max\{k\text{-distance}(b),d(a,b)\},\qquad
\operatorname{lrd}_k(a)=\frac{1}{\text{mean}_{b\in N_k(a)}\operatorname{reach}_k(a,b)}
$$

$N_k(a)$: neighbor set of row $a$; lrd: local reachability density. This smoothed distance reduces the effect of very small within-neighborhood distances.

| Row | Reachability distances to its neighbors | Mean | lrd |
| --- | --- | --- | --- |
| 0 | max(1,1)=1; max(2,2)=2 | 1.5 | 2/3 |
| 1 | max(2,1)=2; max(2,1)=2 | 2 | 1/2 |
| 2 | max(1,1)=1; max(2,2)=2 | 1.5 | 2/3 |
| 10 | max(2,8)=8; max(1,9)=9 | 8.5 | 2/17 |

**3 · Compare neighbor densities with the row's density**

$$
\operatorname{LOF}_k(a)=\text{mean}_{b\in N_k(a)}\frac{\operatorname{lrd}_k(b)}{\operatorname{lrd}_k(a)}
$$

For 10: $[(2/3)/(2/17)+(1/2)/(2/17)]/2=\mathbf{4.958333}$. Its neighbors are much denser. Values near 1 indicate broadly similar density; a value above 1 is not automatically a fault probability or a universal alert threshold.

<img src="../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/226-local-density-outlier-small.png" alt="Vibration readings with their local outlier factors; the separated reading has a larger score." width="100%" style="display:block; width:100%; height:auto; max-height:none; --vditor-image-max-height:none;">

**4 · Choose the detection setting and evaluate**

Scikit-learn reports **negative** LOF values in `negative_outlier_factor_`; the positive score above reverses that sign. For future novelty detection, fit with `novelty=True` and score **new rows**, rather than reusing novelty predictions as training-set outlier scores.

Tune neighbor count and threshold using realistic review/fault data. Check sparse valid modes, duplicates, scaling and alerts per group. [LocalOutlierFactor reference](https://scikit-learn.org/stable/modules/generated/sklearn.neighbors.LocalOutlierFactor.html)

<a id="ml-unsup-isolation"></a>
##### 4.2.2.4 · Isolation Forest

**Isolation Forest repeatedly separates rows using random feature cuts. Unusual rows often become isolated after fewer cuts. It averages this path length across trees to produce an anomaly score.** Unlike a supervised tree, it does not select splits using a target label or Gini gain.

**1 · Build random isolation trees**

Use equipment readings **1,2,3,10**. These three hand-specified cut sequences illustrate valid random-tree paths; they are not claimed to be library-default fitted trees.

| Tree | Cuts | Path lengths for readings (1,2,3,10) |
| --- | --- | --- |
| A | Root at 6; left branch at 1.5; its {2,3} branch at 2.5 | **2,3,3,1** |
| B | Root at 2.5; left at 1.5; right at 6 | **2,2,2,2** |
| C | Root at 8; left at 2.5; its {1,2} branch at 1.5 | **3,3,2,1** |

**2 · Average paths and calculate an isolation score**

$$
s(u)=2^{-E[h(u)]/c(n)},\qquad
c(n)=2H_{n-1}-\frac{2(n-1)}n
$$

$h(u)$: isolation path length; $E[h(u)]$: average across trees; $n$: tree sample size; $H_m=1+1/2+\cdots+1/m$. For $n=4$, the exact harmonic normalizer is **13/6 = 2.166667**. Implementations may use an approximation.

| Reading | Mean path | Original positive isolation score |
| --- | --- | --- |
| 1 | 7/3 | 0.474039 |
| 2 | 8/3 | 0.426090 |
| 3 | 7/3 | 0.474039 |
| 10 | 4/3 | **0.652756** |

The isolated reading has a shorter path and a larger original score. If a tree stops with several rows in a leaf, its path needs an expected remaining-length correction; do not treat that leaf as a fully isolated row.

**3 · Score new rows and check the alert rule**

Send a new row through the saved trees, average corrected path lengths, then apply the chosen score threshold. Scikit-learn's score/sign and decision offset differ from the original positive score above; check the API before reversing an alert rule.

Validate false alerts and missed faults, tree sample size, feature choice, random seeds and reference contamination. More trees stabilize scores, but do not make rare behavior automatically faulty. [IsolationForest reference](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.IsolationForest.html)

<a id="ml-unsup-one-class-svm"></a>
##### 4.2.2.5 · One-Class SVM

**One-Class SVM learns a boundary around a reference distribution and flags new rows outside it. It is useful when we have normal examples but few labeled faults. It is not trained to separate two supplied fault classes.**

The [earlier One-Class SVM example](#ml-class-one-class) shows the same fitted boundary. Here is the anomaly-detection flow without repeating that plot.

**1 · Fit a reference region**

| Reference machine | Temperature (°C) | Vibration (mm/s) |
| --- | --- | --- |
| A | 56 | 1.90 |
| B | 58 | 2.15 |
| C | 60 | 2.00 |
| D | 63 | 2.10 |
| E | 64 | 1.90 |

Use declared scaling $u_1=(T-60)/10$, $u_2=(V-2)/0.5$; RBF kernel, gamma = 1 and nu = 0.2. The optimizer learns support coefficients and an offset; the feature scaling is part of this example's model.

**2 · Score a new machine**

| Operation | Calculation / result |
| --- | --- |
| New reading | 80°C and 3 mm/s |
| Same scaling | $[(80-60)/10,(3-2)/0.5]=[2,2]$ |
| Decision function | Learned support-kernel sum minus offset = **−0.730514** |
| Decision at zero | Negative → outside the learned reference region → **investigate** |

**3 · Evaluate the reference and the threshold**

Nu controls the training formulation; under its usual mathematical conditions it bounds the training outlier fraction above and support fraction below. It is not the future fault rate. Check gamma, scaling, normal-mode coverage and contamination. Compare validated alert rates and labeled fault recall where possible. A positive or negative decision score is not a calibrated fault probability.

<a id="ml-unsup-autoencoder-anomalies"></a>
##### 4.2.2.6 · Autoencoders for anomaly detection

**An autoencoder learns to reconstruct its input through an encoder and decoder. A reconstruction-based detector flags rows the model reconstructs poorly. This can help when normal measurements have a repeatable structure, but a high reconstruction error is not proof of a fault.**

**1 · Train reconstruction on the intended reference data**

Prepare features → encode into a smaller or constrained representation → decode → compare reconstruction with the original input → update weights using backpropagation. Use a bottleneck, regularization or another useful constraint so the network cannot merely copy every input.

$$
L_i=\frac1p\sum_{j=1}^{p}(u_{ij}-\hat u_{ij})^2
$$

$u_{ij}$: prepared feature $j$ of row $i$; $\hat u_{ij}$: reconstructed value; $p$: feature count. This is reconstruction MSE, not error against a supplied fault label.

**2 · Calculate scores from example reconstructions**

The reconstructions below are **supplied outputs** to show score calculation, not a claim that two rows trained a network.

| Case | Prepared input | Reconstructed input | Reconstruction MSE |
| --- | --- | --- | --- |
| Reference-like reading | (0.60,0.20) | (0.59,0.21) | (0.01²+0.01²)/2 = **0.0001** |
| Unusual reading | (0.90,0.80) | (0.62,0.25) | (0.28²+0.55²)/2 = **0.19045** |

**3 · Choose a threshold and validate alerts**

Under a declared validation threshold of **0.01**, flag the unusual row. Choose the threshold using separate validation/reference behavior and fault costs. Balance feature units; otherwise one reconstruction column can dominate.

A flexible autoencoder may reconstruct anomalies well. It may also reconstruct an unfamiliar but valid normal mode poorly. Check false alerts, detected fault types and drift. Autoencoders can also reduce dimension by keeping the encoder representation; that use is covered under dimensionality reduction. Full network architectures belong in the deep-learning notes.

<a id="ml-unsup-anomaly-evaluation"></a>
##### 4.2.2.7 · Evaluate and compare anomaly detectors

| Question | What to check |
| --- | --- |
| Do we have confirmed fault labels? | Precision, recall, PR curve and cost at the actual alert threshold. Rare faults can make ordinary accuracy misleading. |
| Labels are scarce | Review top alerts and a sample of unflagged rows. Estimate false alerts per machine/day, known-fault coverage and repeatability. Unreviewed alerts are not confirmed positives. |
| Did we force a contamination rate? | A configured percentile/contamination cutoff can control alert count; it does not estimate the true fault rate. |
| Are there several normal modes? | Score by relevant operating context or ensure the reference covers valid modes. |
| What happens after deployment? | Monitor score shifts, alert workload, verified outcomes and changed sensors/units. |

Statistical rules are useful baselines; distance methods use isolation from neighbors; LOF compares local densities; Isolation Forest uses path lengths; One-Class SVM learns a reference boundary; autoencoders use reconstruction error. Compare them under the same data and alert-cost conditions.

<a id="ml-unsup-association"></a>
#### 4.2.3 · Association rules and market-basket analysis

**Association rules find items that occur together and express the pattern as “if A is present, B is often present.” They describe co-occurrence, not causation. Buying A does not prove it caused the purchase of B.**

Market-basket analysis is one application. A basket can also represent a session, set of symptoms or group of events, provided that combining them into one row makes sense.

<a id="ml-unsup-itemsets"></a>
##### 4.2.3.1 · Read transactions and count itemsets

**An itemset is a set of items. It is frequent when it appears in enough transactions under our chosen support threshold.** Ordinary basket presence counts an item once per basket; quantities need a different formulation.

| Basket | Items present |
| --- | --- |
| T1 | Milk, Bread |
| T2 | Milk, Bread |
| T3 | Milk, Diapers |
| T4 | Bread, Diapers |
| T5 | Milk, Bread, Diapers |
| T6 | Eggs |

Choose minimum support **2 of 6 transactions**, or **1/3**. This is a teaching choice, not a universal threshold.

| Itemset | Transaction count | Support | Frequent? |
| --- | --- | --- | --- |
| Milk | 4 | 4/6 | Yes |
| Bread | 4 | 4/6 | Yes |
| Diapers | 3 | 3/6 | Yes |
| Eggs | 1 | 1/6 | No |
| Milk + Bread | 3 | 3/6 | Yes |
| Milk + Diapers | 2 | 2/6 | Yes |
| Bread + Diapers | 2 | 2/6 | Yes |
| Milk + Bread + Diapers | 1 | 1/6 | No |

<a id="ml-unsup-apriori"></a>
##### 4.2.3.2 · Apriori

**Apriori finds frequent itemsets one size at a time. It avoids testing a larger itemset if one of its subsets is already infrequent, because the larger set cannot occur more often than that subset.**

**1 · Find frequent single items**

From the table: keep Milk, Bread and Diapers; remove Eggs.

**2 · Join smaller frequent sets and count valid candidates**

| Round | Candidate generation and count | Keep |
| --- | --- | --- |
| Size 2 | Join the three surviving single items | Milk/Bread: 3; Milk/Diapers: 2; Bread/Diapers: 2 |
| Size 3 | All three pair subsets are frequent, so test Milk/Bread/Diapers | Count 1 → remove |
| Next round | No surviving larger itemset to extend | Stop |

If Milk/Diapers had failed support, we could have pruned the triple **before counting** it. This subset property is the Apriori pruning rule.

**3 · Generate candidate rules and filter them**

Milk/Bread produces Milk → Bread and Bread → Milk. These directions have the same joint support, but can have different confidence. Check confidence, lift, support and business constraints before using a rule.

Apriori is readable, but can generate many candidates when transactions are long or support is low. Count efficiently and avoid treating repeated scans as free. [Apriori reference](https://rasbt.github.io/mlxtend/user_guide/frequent_patterns/apriori/)

<a id="ml-unsup-fp-growth"></a>
##### 4.2.3.3 · FP-Growth

**FP-Growth stores shared transaction prefixes in a compact tree, then mines conditional patterns. It finds frequent itemsets without generating all the level-by-level candidates used by Apriori.**

**1 · Count items, remove infrequent ones and choose an order**

Keep the same support threshold. Remove Eggs. Sort retained items by global frequency: **Milk, Bread, Diapers**, with the Milk/Bread tie deliberately resolved in that order. T6 becomes empty after filtering; it still counts in the original six-transaction support denominator.

**2 · Insert ordered baskets into the prefix tree**

T1 and T2 share Milk → Bread. T5 shares that prefix and adds Diapers. T3 follows Milk → Diapers; T4 starts Bread → Diapers. Increase counts along each inserted path.

<img src="../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/227-fp-growth-prefix-tree-small.png" alt="FP tree showing shared Milk and Bread prefixes and counts for the six teaching baskets." width="100%" style="display:block; width:100%; height:auto; max-height:none; --vditor-image-max-height:none;">

**3 · Mine conditional prefix paths**

| Suffix item | Prefix paths ending before this item, with counts | Frequent extensions |
| --- | --- | --- |
| Bread | Milk: 3; the root-level Bread has no prefix | Milk/Bread appears 3 times |
| Diapers | Milk: 1; Bread: 1; Milk/Bread: 1 | Milk/Diapers: 2; Bread/Diapers: 2 |
| Diapers with Milk/Bread | Joint prefix occurs only once | Triple fails minimum count 2 |

A header table links nodes for the same item, so counts can be collected across different paths. Build conditional trees and repeat until no frequent extension remains.

**4 · Generate rules and evaluate**

With the same transaction definition and thresholds, FP-Growth and Apriori should recover the same frequent itemsets. Their search/storage methods differ. Compression can help, but dense data and low support can still produce many patterns. [FP-Growth reference](https://rasbt.github.io/mlxtend/user_guide/frequent_patterns/fpgrowth/)

<a id="ml-unsup-rule-metrics"></a>
##### 4.2.3.4 · Support, confidence, lift and rule evaluation

**Use the base rate of the predicted item when reading a rule. High confidence alone can simply mean that the item is common.** For **Milk → Bread**:

| Metric | Calculation | How to read it |
| --- | --- | --- |
| **Support** | P(Milk and Bread) = 3/6 = **0.5** | Half the baskets contain both |
| **Confidence** | P(Bread given Milk) = 3/4 = **0.75** | Three of four milk baskets also contain bread |
| **Bread base rate** | 4/6 = **0.666667** | Bread is already common |
| **Lift** | 0.75/(4/6) = **1.125** | Co-occurrence is above the independence baseline; not a 112.5% certainty |
| **Leverage** | 0.5 − (4/6)(4/6) = **0.055556** | Joint frequency exceeds the independence baseline by about 5.56 percentage points |
| **Conviction** | (1−4/6)/(1−0.75) = **1.333333** | Compares expected rule failures under independence with observed failures; perfect confidence needs special handling |

Lift above 1 suggests positive association; around 1 suggests little association relative to base rates; below 1 suggests less co-occurrence. With tiny counts, these estimates are unstable.

For a new basket containing Milk, this rule makes Bread a **candidate** recommendation. It is not a trained probability model for every customer. Check rules on later transactions, minimum counts, redundancy and segment differences. Test actual recommendation usefulness, margin and customer response. Searching thousands of rules can find chance patterns; use suitable statistical or resampling checks and an independent evaluation period. [Association-rule metrics](https://rasbt.github.io/mlxtend/user_guide/frequent_patterns/association_rules/)

<a id="ml-unsup-dimensions"></a>
#### 4.2.4 · Dimensionality reduction

**Dimensionality reduction represents rows using fewer features or components. It can reduce repeated information, simplify plots or help another model. A smaller representation is useful only if it keeps the information needed for the task.**

**Feature selection** keeps some original columns. **Feature extraction** creates new columns, such as principal components. A new component usually combines several original features.

<a id="ml-unsup-pca"></a>
##### 4.2.4.1 · Principal Component Analysis (PCA)

**PCA finds perpendicular directions that preserve as much centered data variation as possible. It projects rows onto the chosen directions. This can compress correlated numerical features, but the directions of greatest variation are not always the most useful for predicting a target.**

**1 · Read and center the features**

| Server reading | CPU use (%) | Memory use (%) | Centered CPU | Centered memory |
| --- | --- | --- | --- | --- |
| A | 20 | 40 | −10 | −20 |
| B | 30 | 60 | 0 | 0 |
| C | 40 | 80 | 10 | 20 |
| **Training mean** | **30** | **60** | | |

This example uses raw percentages. PCA centers but does not automatically standardize every feature. Choose scaling deliberately: different feature ranges change which variation dominates.

**2 · Find the covariance directions**

$$
Z=U-\boldsymbol\mu,\qquad
C=\frac{Z^\top Z}{n-1}
=\begin{bmatrix}100&200\\200&400\end{bmatrix}
$$

$U$: training feature matrix; $\boldsymbol\mu$: training column means; $Z$: centered features; $C$: sample covariance matrix; $n=3$ readings.

| Calculation | Result |
| --- | --- |
| Covariance eigenvalues | **500 and 0** |
| First direction, length 1 | $v_1=(1,2)/\sqrt5\approx(0.447214,0.894427)$ |
| Explained variance ratio of PC1 | $500/(500+0)=\mathbf{100\%}$ for these perfectly correlated dummy readings |

A covariance eigenvector gives a direction; its eigenvalue gives variance along that direction. In practice, PCA often obtains the directions by SVD of centered data. The eigenvector sign can reverse without changing the model's information.

**3 · Project each row onto the retained direction**

$$
t_i=(\mathbf u_i-\boldsymbol\mu)^\top v_1
$$

| Reading | Projection calculation | PC1 score |
| --- | --- | --- |
| A | (−10)(0.447214)+(−20)(0.894427) | −22.360680 |
| B | 0 | 0 |
| C | (10)(0.447214)+(20)(0.894427) | 22.360680 |
| New reading: CPU 35%, memory 70% | (5)(0.447214)+(10)(0.894427) | **11.180340** |

Use the **saved training mean and direction** for new readings. Do not recenter each test row around itself.

<img src="../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/228-pca-direction-small.png" alt="CPU and memory measurements aligned with the first principal-component direction." width="100%" style="display:block; width:100%; height:auto; max-height:none; --vditor-image-max-height:none;">

**4 · Reconstruct and choose how many components to keep**

$$
\hat{\mathbf u}_i=\boldsymbol\mu+t_i v_1
$$

The three training rows and the new reading lie exactly on this line, so one component reconstructs them exactly. Real data usually lose some information. With several retained directions, sum their contributions.

Check explained variance, held-out reconstruction error and the downstream task. Keeping 95% of variance does not mean keeping 95% of prediction quality. Outliers can dominate covariance. Whitening additionally rescales retained components to unit variance; it changes their relative weighting. **Kernel PCA** uses kernel-space directions for nonlinear structure and needs its own new-row/inverse-transform checks. [PCA reference](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.PCA.html)

<a id="ml-unsup-svd"></a>
##### 4.2.4.2 · Truncated SVD and latent semantic analysis

**Truncated SVD represents a matrix using a small number of singular directions. Unlike ordinary PCA, scikit-learn's TruncatedSVD does not center the input. This makes it useful for sparse document–term matrices, where centering would make many stored zeros nonzero.**

**1 · Build a numerical document matrix**

| Document | Count of “invoice” | Count of “delivery” |
| --- | --- | --- |
| A | 3 | 0 |
| B | 2 | 1 |
| C | 0 | 3 |

Fit vocabulary and any TF–IDF transform using the permitted training documents.

**2 · Keep the leading singular direction**

$$
U_{\mathrm{data}}\approx P_r\Sigma_r V_r^\top,\qquad
T=U_{\mathrm{data}}V_r
$$

$U_{\mathrm{data}}$: document matrix; $r$: retained rank; $P_r,V_r$: left/right singular directions; $\Sigma_r$: retained singular values; $T$: document coordinates. The matrix name distinguishes this formula from the common convention that also calls left singular vectors $U$.

For this matrix, singular values are **3.741657 and 3**. Choose the first direction with positive first entry: **(0.894427, 0.447214)**.

| Document | Dot product with the retained direction | One-component coordinate |
| --- | --- | --- |
| A | 3(0.894427) | 2.683282 |
| B | 2(0.894427)+1(0.447214) | 2.236068 |
| C | 3(0.447214) | 1.341641 |
| New document counts (1,1) | 0.894427+0.447214 | **1.341641** |

**3 · Reuse the transform and evaluate what was lost**

Keeping one direction loses the other direction's information. For sparse text, this use is called **latent semantic analysis (LSA)**. Component signs and rotations are not human topic labels by themselves. Check retrieval or downstream validation performance, not only compression. [TruncatedSVD reference](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.TruncatedSVD.html)

<a id="ml-unsup-nmf"></a>
##### 4.2.4.3 · Nonnegative Matrix Factorization (NMF)

**NMF approximates a nonnegative data matrix as the product of two smaller nonnegative matrices. Each row becomes an additive mixture of components. This can make parts easier to inspect than components that cancel through positive and negative values.**

**1 · Read nonnegative customer purchase counts**

| Customer | Product A | Product B | Product C |
| --- | --- | --- | --- |
| C1 | 2 | 0 | 2 |
| C2 | 0 | 3 | 3 |
| C3 | 2 | 3 | 5 |

**2 · Choose a rank and reduce reconstruction loss**

$$
X\approx WH,\qquad W\ge0,\ H\ge0,\qquad
\min_{W,H}\frac12\|X-WH\|_F^2
$$

$X$: count matrix; $W$: row/component weights; $H$: component/feature patterns; Frobenius squared norm: sum of squared entry errors. Choose rank 2 here. Initialize nonnegative factors, then update them to reduce the cost. Coordinate descent or multiplicative updates are common choices.

For the unpenalized squared-error version, one multiplicative update is:

$$
H\leftarrow H\odot\frac{W^\top X}{W^\top WH},\qquad
W\leftarrow W\odot\frac{XH^\top}{WHH^\top}
$$

The multiplication and division are entry by entry; $\odot$ denotes entrywise multiplication. Recalculate after each update, guard zero denominators and stop using a tolerance/iteration limit. Other NMF losses use other update rules.

**3 · Read an exact factorization of the dummy data**

These factors are a **constructed valid solution**, not a claim that every initialized solver returns the same factors:

$$
W=\begin{bmatrix}2&0\\0&3\\2&3\end{bmatrix},\qquad
H=\begin{bmatrix}1&0&1\\0&1&1\end{bmatrix}
$$

| Customer | Component weights | Reconstruction |
| --- | --- | --- |
| C1 | (2,0) | 2(1,0,1) = **(2,0,2)** |
| C2 | (0,3) | 3(0,1,1) = **(0,3,3)** |
| C3 | (2,3) | 2(1,0,1)+3(0,1,1) = **(2,3,5)** |

**4 · Transform new rows and evaluate**

With $H$ fixed, solve for nonnegative weights of a new row. A purchase row (1,2,3) has weights **(1,2)** under this $H$ and reconstructs exactly.

Check rank, restarts, reconstruction and the downstream use. Scaling and component permutations can make several factorizations equivalent. Nonnegative components are not automatically unique or true purchase causes. Negative input values need a suitable alternative, not silent clipping. [NMF reference](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.NMF.html)

<a id="ml-unsup-ica"></a>
##### 4.2.4.4 · Independent Component Analysis (ICA)

**ICA tries to separate observed mixtures into statistically independent source signals. It is useful when measurements combine underlying signals, such as two microphones recording two sources. PCA removes correlation; ICA seeks a stronger independence condition.**

**1 · State the mixture assumptions**

The usual linear ICA model is $X=SA^\top$, where $S$ contains source signals and $A$ mixes them into observed channels. Sources are assumed independent; at most one is Gaussian under the standard identifiability result. Noise, nonlinear mixing or too few observed channels can break the simple model.

**2 · Fit an unmixing transform**

Center the observations → often whiten them → update candidate directions using an independence/non-Gaussianity objective → decorrelate directions → repeat until convergence. FastICA commonly uses a fixed-point iteration. It does not find labeled sound classes.

**3 · Trace an example unmixing calculation**

Suppose a fitted or known transform uses $s_1=(m_1+m_2)/2$, $s_2=(m_1-m_2)/2$. The example gives this transform to show recovery; three samples do not establish statistical independence.

| Time | Microphone 1 | Microphone 2 | Recovered source 1 | Recovered source 2 |
| --- | --- | --- | --- | --- | --- |
| 1 | 3 | −1 | (3−1)/2 = **1** | (3+1)/2 = **2** |
| 2 | 0 | −2 | **−1** | **1** |
| 3 | 1 | 3 | **2** | **−1** |

**4 · Apply the saved transform and evaluate**

Use the saved centering, whitening and unmixing transform for later compatible measurements. Check signal quality and independence assumptions. Source order, sign and scale can be ambiguous; recovered component 1 is not automatically a named speaker. [FastICA reference](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.FastICA.html)

<a id="ml-unsup-tsne"></a>
##### 4.2.4.5 · t-SNE

**t-SNE makes a low-dimensional map that tries to keep nearby rows close. It compares neighborhood probabilities in the original features with neighborhood probabilities on the map. It is mainly a visualization method, not a general rule for classifying or clustering new rows.**

**1 · Prepare customer features and choose neighborhood scale**

| Customer | Weekly orders | Weekly spend (₹ hundreds) |
| --- | --- | --- |
| A | 1 | 10 |
| B | 2 | 12 |
| C | 8 | 80 |
| D | 9 | 82 |

Standardize the two columns for this example. Choose perplexity **2**, smaller than the four-row sample count. Perplexity controls the effective neighborhood size; it is not a cluster count.

**2 · Turn feature distances into neighborhood probabilities**

Nearby rows receive larger Gaussian-based conditional similarities. A search chooses local bandwidths to match the requested perplexity. Symmetrize the conditional similarities to form pair probabilities $p_{ij}$.

**3 · Move map coordinates to reduce neighborhood mismatch**

$$
q_{ij}=\frac{(1+\|z_i-z_j\|^2)^{-1}}{\sum_{a\ne b}(1+\|z_a-z_b\|^2)^{-1}},\qquad
KL(P\|Q)=\sum_{i\ne j}p_{ij}\log\frac{p_{ij}}{q_{ij}}
$$

$z_i$: 2D map coordinate; $p_{ij}$: original-space pair probability; $q_{ij}$: map pair probability. Diagonal self-pairs are excluded. The heavy-tailed low-dimensional similarity helps separate neighborhoods without forcing all rows into a small crowded area.

Initialize coordinates → calculate similarities and gradients → update coordinates using the learning rate and schedule → stop at convergence/iteration limits. Early exaggeration temporarily changes attractive weights. The cost is nonconvex, so different starts can produce different maps.

**4 · Read one fitted map carefully**

| Customer | Fitted map coordinate 1 | Fitted map coordinate 2 |
| --- | --- | --- |
| A | 282.788 | -732.364 |
| B | 673.929 | -466.474 |
| C | -76.428 | 320.269 |
| D | -479.793 | 556.605 |

These coordinates come from a local exact-method fit: standardized features, perplexity 2, learning rate 50, random initialization, seed 7 and 1000 maximum iterations. They have **arbitrary units**; mirror images, rotations or a new fit can look different. Four points teach the process, not reliable population structure.

**5 · Evaluate neighborhoods, not imagined classes**

Check original-space neighbors, several perplexities/seeds and suitable trustworthiness measures. Apparent group area, density or distance between separated islands need not reflect original global distances. Scikit-learn t-SNE has no native `transform` for new rows; adding rows and refitting can move the whole map. Do not use a visually attractive plot alone as evidence of clusters. [TSNE reference](https://scikit-learn.org/stable/modules/generated/sklearn.manifold.TSNE.html)

<a id="ml-unsup-umap"></a>
##### 4.2.4.6 · UMAP

**UMAP builds a weighted graph of nearby rows, then learns a smaller representation that keeps useful graph connections. It can be used for visualization or as a feature transform. The result depends on the distance, neighborhood size and embedding settings.**

**1 · Build a locally scaled neighbor graph**

Find nearest neighbors in the chosen feature distance. For each row, estimate a local distance offset $\rho_i$ and scale $\sigma_i$; these help compare neighborhoods with different spacing.

A simplified directed edge weight is:

$$
w_{i\to j}=\exp\left[-\frac{\max(0,d_{ij}-\rho_i)}{\sigma_i}\right],\qquad
w_{ij}=w_{i\to j}+w_{j\to i}-w_{i\to j}w_{j\to i}
$$

$d_{ij}$: feature distance; $\rho_i$: local connectivity offset; $\sigma_i$: local scale. The second expression combines both directed connections into one fuzzy edge.

**2 · Trace one sensor-pair edge**

The local scales below are supplied to show the arithmetic; a real fit estimates them from its neighborhoods.

| Operation | Calculation | Result |
| --- | --- | --- |
| Pair distance | $d_{ij}=2$ | Same raw distance both ways |
| Forward: $\rho_i=1,\sigma_i=1$ | exp[−(2−1)/1] | 0.367879 |
| Reverse: $\rho_j=1,\sigma_j=2$ | exp[−(2−1)/2] | 0.606531 |
| Combined edge | 0.367879+0.606531−their product | **0.751280** |

**3 · Optimize low-dimensional coordinates**

A common low-dimensional similarity is $q_{ij}=1/(1+a\|z_i-z_j\|^{2b})$. Parameters $a,b$ follow the chosen embedding curve; they are not class coefficients. Connected pairs attract; sampled non-neighbor pairs help keep unrelated rows apart.

For a transparent **full binary cross-entropy edge example**, set $a=b=1$. A map distance of 1 gives $q=0.5$ and edge loss 0.693147. Moving the pair to distance 0.5 gives $q=0.8$ and loss **0.567943**, closer to the desired edge weight 0.751280. This isolates one edge; it is not a claim that production UMAP uses this one-edge update or full all-pairs loss directly. Its optimization commonly uses sampling.

**4 · Transform new rows and evaluate**

With a fitted nonparametric UMAP implementation supporting `transform`, a new row uses neighbors in the saved reference graph to initialize and optimize its coordinates. This differs from refitting the entire map; validate the actual transformation used.

Choose `n_neighbors`, `min_dist`, output dimension and distance using the intended task. Smaller `min_dist` allows tighter visual packing; it does not discover more trustworthy classes. Compare original neighbors, seeds, trustworthiness and downstream validation performance. A 2D island alone is not proof of a discrete group. [UMAP explanation](https://umap-learn.readthedocs.io/en/latest/how_umap_works.html)

<a id="ml-unsup-lda-boundary"></a>
##### 4.2.4.7 · Where LDA belongs

**Linear Discriminant Analysis uses class labels to find directions that separate classes. Its dimensionality-reduction use is supervised, so it should not be presented as an unlabeled alternative to PCA.** It is kept here to explain the boundary, not to change its learning type.

| Method | What it tries to retain | Does fitting need labels? |
| --- | --- | --- |
| PCA | Centered feature variation | No |
| LDA | Separation between known classes relative to within-class spread | **Yes** |

LDA compares between-class and within-class scatter. With $K$ classes, its discriminant representation has at most $K-1$ directions, also limited by feature rank. See the existing [LDA classifier](#ml-class-lda) for Gaussian assumptions, class summaries and predictions. Do not confuse **Linear Discriminant Analysis** with **Latent Dirichlet Allocation**, a different topic model that shares the acronym LDA.

<a id="ml-unsup-dimension-evaluation"></a>
##### 4.2.4.8 · Autoencoder embeddings and reduction evaluation

**An autoencoder's encoder can provide a smaller learned representation.** Train encoder → smaller/constrained hidden representation → decoder → reconstruction loss. Keep the encoder output when the goal is compression or features, rather than using reconstruction error as an anomaly score.

| Decision | What to check |
| --- | --- |
| Linear compression | PCA or uncentered Truncated SVD; inspect reconstruction and retained information |
| Additive nonnegative components | NMF; check rank, restarts and whether the components are useful |
| Independent mixed sources | ICA; check source/mixing assumptions and recovered signal quality |
| Nonlinear learned compression | Autoencoder; constrain copying and evaluate reconstruction plus the downstream task |
| Local-neighborhood visualization | t-SNE or UMAP; compare neighborhoods and several seeds/settings |
| Representation for a predictor | Fit the reducer only on each training fold, then transform validation/test rows as supported |

**Trustworthiness** checks whether rows that look like neighbors on the map were actually nearby in the original data. It does not verify every global distance or the business meaning of a group. For compression, compare held-out reconstruction error; for a predictor, compare the full pipeline's held-out score. A high-variance component or low reconstruction error can still lose a rare but important target signal.

<a id="ml-unsup-full-flow"></a>
#### 4.2.5 · Put an unsupervised method into a useful workflow

| Step | What we do | What we keep separate |
| --- | --- | --- |
| 1. Define the use | Decide the row, features and action: segment, investigate, recommend or compress | A visual pattern and a confirmed business fact |
| 2. Prepare a reference set | Handle units, missing values, categories and scaling | Reference fitting and later evaluation |
| 3. Fit a baseline | Choose a simple method and explicit settings | Learned parameters and manually supplied teaching values |
| 4. Inspect the result | Read centers, examples, densities, rules or component contributions | Group IDs and real-world labels |
| 5. Compare settings | Use stability, appropriate scores, reviews and downstream outcomes | Validation choices and final evaluation |
| 6. Handle new data | Use a native supported prediction/transform, refit deliberately or validate an extension | A new-row method and a fitted-batch visualization |
| 7. Monitor | Track group drift, alert burden, item base rates and representation quality | A changing data process and an assumed fixed pattern |

A small dummy example makes the algorithm understandable. Useful real-world behavior still needs enough data, appropriate evaluation and a reason to act on the output.

---

<a id="ml-self-supervised"></a>
### 4.3 · Self-supervised learning

**Self-supervised learning creates training targets from the data itself. The model solves a prediction or matching task to learn useful representations, without needing a person to label every example.** We can then use the learned features for another task.

It is often grouped under unsupervised learning, but the training objective still has a target. The difference is **where that target comes from**, not whether the optimizer calculates a loss.

<a id="ml-self-supervised-objectives"></a>
#### 4.3.1 · Create a learning task from the available data

| Step | What happens | Example |
| --- | --- | --- |
| 1. Prepare the input | Hide a part, create two useful views or limit the visible context | Mask a word in a sentence |
| 2. Create the target | Use another part or view of the same original data | The original hidden word |
| 3. Train | Predict or match the target and reduce the loss | Cross-entropy for the hidden token |
| 4. Reuse what was learned | Keep the encoder/features, fine-tune or use a suitable prediction head | Train a small classifier on labeled examples |
| 5. Evaluate | Check the intended task on independent data | Accuracy/F1, retrieval quality or forecasting error |

A **representation** is the feature vector learned by the model. Lower pretraining loss does not guarantee a better downstream task. Keep people, documents and time periods separated where needed; creating targets automatically does not remove data leakage.

<a id="ml-self-supervised-models"></a>
#### 4.3.2 · Main objectives and model examples

| Objective | How it works | Common examples | Main check |
| --- | --- | --- | --- |
| **Contrastive learning** | Bring matching views closer; distinguish them from chosen nonmatching views | SimCLR; MoCo | Augmentations should preserve useful meaning; some negative pairs may actually be semantically related |
| **Negative-free / self-distillation** | Learn matching representations through a teacher–student or related objective without an explicit list of negative pairs | BYOL, SimSiam, DINO | The training design needs a way to avoid every input collapsing to the same representation |
| **Masked prediction** | Hide selected parts and predict them from visible context | BERT for text; masked autoencoders for image patches | Avoid leaking the hidden answer; choose useful masking difficulty |
| **Next-token prediction** | Predict the next token from earlier tokens | Causal language models, including GPT-style decoder models | Respect the causal mask; evaluate later/unseen text |
| **Temporal/context prediction** | Predict another window or match views of the same underlying sequence | Sensor/audio representation learning | Do not use future information unavailable to the final prediction task |

For a text example, **“The parcel arrived on [MASK]”** can use the original word **“time”** as its target. For causal prediction, **“The parcel arrived on” → “time”** uses only preceding context. These objectives expose different context and are not the same training mask. For the related image objective, see the [masked autoencoder paper](https://arxiv.org/abs/2111.06377). [BERT paper](https://arxiv.org/abs/1810.04805)

Examples of negative-free learning include [BYOL](https://arxiv.org/abs/2006.07733) and [DINO](https://arxiv.org/abs/2104.14294).

Language-model training normally creates many token-level targets across many sequences. Self-supervised pretraining, supervised instruction tuning and reinforcement/preference training are different stages or choices; they should not all be called the same learning method.

<a id="ml-self-supervised-contrastive-example"></a>
#### 4.3.3 · One contrastive example and how to evaluate it

**Contrastive learning teaches the encoder which examples should match under a chosen view-generation rule.** For an invoice image, make two readable crops of the same invoice; compare them with crops from other invoices.

| Operation | Calculation / decision |
| --- | --- |
| Positive pair | Two allowed views of the same invoice |
| Negative candidates | Two views from other invoices, under this objective's sampling rule |
| Given similarity/temperature logits | Positive = 2; negatives = 1 and 0 |
| Positive's normalized probability | $e^2/(e^2+e^1+e^0)=\mathbf{0.665241}$ |
| Contrastive loss | $-\log(0.665241)=\mathbf{0.407606}$ |
| Update | Backpropagate the loss through the encoder; repeat over many valid pairs |

The logits above are supplied to show one loss calculation, not probabilities of a real invoice class. In an InfoNCE-style objective, temperature controls how strongly similarity differences affect the normalized comparison. Negative sampling chooses which alternatives the objective must distinguish. [SimCLR paper](https://arxiv.org/abs/2002.05709)

Evaluate with a labeled **linear probe** on frozen features, fine-tuning, retrieval or the intended task. Compare with a supervised-only baseline at the same label budget. If the view removes the amount/date needed later, learning invariance to that change can hurt the task.

---

<a id="ml-semi-supervised"></a>
### 4.4 · Semi-supervised learning

**Semi-supervised learning uses a small labeled dataset together with additional unlabeled rows for the same task. It tries to use the unlabeled data to improve predictions when collecting more labels is costly.** It can also make a model worse if the extra data or its assumed structure are wrong.

<a id="ml-semi-supervised-setup"></a>
#### 4.4.1 · Keep labeled, unlabeled and evaluation data separate

| Dataset | Example: receipt classification | Use |
| --- | --- | --- |
| Labeled training | 100 receipts with checked expense categories | Learn from known answers |
| Unlabeled training | 5,000 comparable receipts without checked categories | Supply extra input structure or provisional targets |
| Labeled validation | Separate checked receipts | Choose settings and confidence thresholds |
| Labeled test | A final separate set | Check performance after the choices are fixed |

Unlabeled inputs must relate to the deployment task. Many methods assume nearby examples tend to share labels, decision boundaries pass through low-density regions or valid perturbations preserve the class. These are useful assumptions to check, not facts guaranteed by having more data.

<a id="ml-semi-supervised-methods"></a>
#### 4.4.2 · Main methods

| Method | Main steps | What to check |
| --- | --- | --- |
| **Pseudo-labeling / self-training** | Fit labeled data → predict unlabeled rows → keep confident predictions as provisional labels → retrain and repeat if useful | Confident errors can reinforce themselves; tune thresholds and label weights |
| **Label Propagation** | Build a similarity graph → keep known labels fixed → repeatedly pass label probabilities between connected rows | Wrong edges can spread wrong labels; graph structure must match the task |
| **Label Spreading** | Use a normalized graph and a softer clamping/regularization rule | Known labels and graph influence are balanced rather than treated exactly as hard-clamped propagation |
| **Consistency regularization** | Make predictions agree across task-preserving perturbations of the same unlabeled row | The change must preserve the true class |
| **Mean Teacher** | Compare student predictions with a teacher built from a moving average of student weights | Teacher agreement is not proof that the label is correct |
| **FixMatch** | Use a confident prediction from a weakly augmented view as the target for a strongly augmented view | Confidence, augmentation validity and class balance matter |
| **Co-training** | Models using suitable different feature views teach one another with selected predictions | The feature views must provide useful, sufficiently compatible information |

For graph propagation, a small supplied graph could connect unlabeled receipt U to one grocery receipt with edge weight 0.8 and one travel receipt with weight 0.2. One weighted pass gives probabilities **(0.8,0.2)**. Iteration through other unlabeled nodes can change them. This is a graph calculation, not a guaranteed correct grocery label. [Semi-supervised methods](https://scikit-learn.org/stable/modules/semi_supervised.html), [FixMatch paper](https://arxiv.org/abs/2001.07685)

<a id="ml-semi-supervised-example"></a>
#### 4.4.3 · One self-training round

**Pseudo-labels are model predictions used as training targets. They remain uncertain; they are not newly verified human labels.**

| Unlabeled receipt | Predicted grocery probability | Predicted travel probability | With confidence threshold 0.95 |
| --- | --- | --- | --- |
| U1 | 0.98 | 0.02 | Add provisional grocery label |
| U2 | 0.60 | 0.40 | Leave unlabeled |
| U3 | 0.03 | 0.97 | Add provisional travel label |

Train first on checked labels → select U1/U3 → combine checked-label loss with a chosen weight on pseudo-label loss → refit → compare labeled validation performance. Stop when the chosen rule is met or validation stops improving. Do not lower the threshold merely to use every unlabeled row.

Compare with the labeled-only baseline using the same split and label budget. Check each class, confidence calibration and data-source differences. A large number of easy pseudo-labels can overwhelm a rare class.

<a id="ml-semi-supervised-weak"></a>
#### 4.4.4 · Weak supervision and a limited-label check

**Weak supervision creates noisy labels from rules, heuristics or other imperfect sources. It is related to semi-supervised learning, but is not the same definition: noisy labels and missing labels are different problems.**

For receipts, a labeling function may vote grocery when it recognizes a supermarket name, vote travel when it recognizes a railway operator, or abstain. Rules can overlap, conflict or repeat the same source of evidence. Combine or model those votes deliberately, then check them against a small trusted set.

For a practical review, hide most training labels, compare labeled-only learning with the chosen semi-supervised method, and score on a separate genuinely labeled set. The hidden true labels are for controlled evaluation—not for selecting pseudo-labels. Watch for misleading gains caused by easier data or leaked duplicates.

---

<a id="ml-reinforcement"></a>
### 4.5 · Reinforcement learning

**Reinforcement learning trains an agent to choose actions using rewards from interaction. An action can change what happens next, so the agent tries to improve its expected total return rather than only make the best immediate prediction.**

<a id="ml-rl-fundamentals"></a>
#### 4.5.1 · Agent, environment, policy, rewards and returns

Use a warehouse-dispatch example: the agent chooses which queue receives the next available worker.

| Term | Meaning | Dispatch example |
| --- | --- | --- |
| **Agent** | Makes decisions | Dispatch controller |
| **Environment** | Responds to actions | Queues, workers and new arrivals |
| **State / observation** | Information available for the decision | Queue lengths, waiting times and worker availability |
| **Action** | A permitted choice | Send a worker to queue A or B |
| **Reward** | Immediate feedback | Completed work minus a specified waiting-time penalty |
| **Policy** $\pi(a\mid s)$ | Rule or probability distribution for choosing actions | Probability of choosing A in state $s$ |
| **Return** | Total discounted future rewards | Service quality over the coming decisions |
| **Value** $V^\pi(s)$ | Expected return from a state under a policy | How useful the current dispatch state is |
| **Action value** $Q^\pi(s,a)$ | Expected return after a state/action under a policy | How useful choosing queue A is now |

A **Markov decision process (MDP)** specifies states, actions, transition probabilities, rewards and discounting. Its state must contain the information needed for the next-step distribution given the action. If the agent sees only part of that information, a history or partially observable model may be needed.

$$
G_t=r_{t+1}+\gamma r_{t+2}+\gamma^2r_{t+3}+\cdots
$$

$G_t$: return; $r$: reward; $\gamma$: discount factor. With rewards 2 then 5 and $\gamma=0.9$, return = **2+0.9(5)=6.5**. A terminal state has no later reward contribution. The reward function is a modeling choice; increasing a poorly chosen reward can make the actual service worse.

**The learning loop:** observe → choose an action → receive reward and next observation → update the policy/value estimates → repeat → evaluate the resulting policy on separate episodes. [RL concepts](https://spinningup.openai.com/en/latest/spinningup/rl_intro.html)

<a id="ml-rl-model-free"></a>
#### 4.5.2 · Model-free methods

**Model-free methods learn values or a policy without using a learned environment-transition model for planning.** They can still use a neural network as a value or policy model; “model-free” does not mean “no fitted function.”

| Method | Main idea | Useful distinction |
| --- | --- | --- |
| **Q-Learning** | Update an action value toward reward plus the largest next-action value | Off-policy target: the next best action can differ from the exploratory action actually taken |
| **SARSA** | Update using reward plus the value of the next action actually chosen | On-policy target: accounts for continuing the behavior policy |
| **DQN** | Use a neural network to estimate Q-values; learn from replayed transitions with a separate target network | Usually a discrete-action method; shared weights mean one update can affect many estimates |
| **Policy gradients / REINFORCE** | Increase action probabilities using sampled returns or suitable advantage estimates | Directly train the policy; estimates can be noisy |
| **Actor–critic** | An actor chooses actions; a critic estimates values to help train the actor | The critic's errors can affect policy updates |
| **PPO** | Train a policy using an objective that limits the incentive for some large probability-ratio changes | Common clipped objective; it is not a strict guarantee that every policy change stays small |
| **DDPG / TD3** | Learn a deterministic actor with action-value critics for continuous actions | Exploration and critic errors need care; TD3 adds controls for overestimation/update instability |
| **SAC** | Train an actor–critic with an entropy term encouraging a useful amount of exploration | Reward and entropy settings affect behavior |

The [RL method overview](https://spinningup.openai.com/en/latest/spinningup/rl_intro2.html) distinguishes value-based, policy and model-based choices.

**One tabular Q update**

$$
Q(s,a)\leftarrow Q(s,a)+\alpha\,[r+\gamma B-Q(s,a)]
$$

$\alpha$: learning rate; $B$: selected next-action value. The update changes one table entry here, not all neural-network weights directly.

| Quantity | Q-Learning | SARSA |
| --- | --- | --- |
| Current Q; reward; discount; learning rate | 4; 2; 0.9; 0.5 | Same |
| Next value used | Maximum next-action Q = 6 | Actual selected next-action Q = 3 |
| Target | 2+0.9(6) = 7.4 | 2+0.9(3) = 4.7 |
| Updated Q | 4+0.5(7.4−4) = **5.7** | 4+0.5(4.7−4) = **4.35** |

If the next state is terminal, use target **2**, without a future-value term. DQN uses related targets to fit a network, commonly with squared or Huber loss; it does not guarantee the tabular 5.7 output after one optimizer step.

For PPO's clipped example, old action probability 0.4 and new probability 0.52 give ratio **1.3**. With positive advantage 2 and clip width 0.2, compare $1.3(2)=2.6$ with $1.2(2)=2.4$; the clipped objective uses **2.4** for that sample. Advantage means better or worse than a baseline estimate, not simply the raw reward. [PPO explanation](https://spinningup.openai.com/en/latest/algorithms/ppo.html)

<a id="ml-rl-model-based"></a>
#### 4.5.3 · Model-based and multi-agent learning

| Setting | Main idea | What to check |
| --- | --- | --- |
| **Model-based RL** | Use known or learned transition/reward dynamics to plan actions | Planning can exploit mistakes in a learned simulator |
| **Dyna-style learning** | Combine real interaction updates with simulated experience from a learned model | Simulation quality and the mix of real/simulated updates |
| **Model predictive control** | Simulate candidate short action sequences, execute the first action, then plan again from the new state | Planning horizon, dynamics errors and computation; MPC itself need not involve learning |
| **Multi-agent RL** | Several agents act and learn in a shared environment | Cooperation/competition, credit assignment and the fact that other agents' policies can change during training |

For dispatch, a model-based controller could predict both queues after each candidate allocation before acting. A multi-agent version could give each depot a policy. Neither is automatically better than a well-designed fixed rule; compare with a sensible operational baseline.

<a id="ml-rl-bandits"></a>
#### 4.5.4 · Exploration, bandits and off-policy evaluation

**Exploration tries actions to learn about them. Exploitation chooses actions that currently look best.** Epsilon-greedy mixes a random choice with the currently best action; UCB uses an uncertainty bonus; Thompson sampling chooses using a sampled reward-model belief.

A **multi-armed bandit** focuses on action rewards without a modeled action-dependent future state sequence. A contextual bandit also uses the current context. This can suit a one-step recommendation choice; delayed sequential effects may require a fuller model.

**Off-policy evaluation** asks how a different policy might perform using logged behavior. It needs support for the target actions and justified assumptions about logging/context.

| Logged case | Behavior probability of logged action | Target probability | Reward | Importance-weighted reward |
| --- | --- | --- | --- | --- |
| Action A | 0.5 | 0.75 | 1 | (0.75/0.5)×1 = 1.5 |
| Action B | 0.5 | 0.25 | 0 | (0.25/0.5)×0 = 0 |

The two-row contextual-bandit IPS average is **0.75**. This is a teaching calculation, not evidence of a reliable deployment gain. Rare actions can create very large weights. If the behavior policy never took a needed target action, this estimator cannot learn its outcome from missing evidence. Sequential-policy evaluation has additional trajectory and dependence issues.

<a id="ml-rl-human-feedback"></a>
#### 4.5.5 · RLHF, preference methods and policy evaluation

**Reinforcement learning from human feedback (RLHF)** uses human feedback to help define a reward signal for policy training. In one language-model setup: collect demonstrations and train a starting policy → collect ranked responses → fit a reward model → optimize the policy against that reward while limiting unwanted drift. [InstructGPT paper](https://arxiv.org/abs/2203.02155)

**Direct Preference Optimization (DPO)** is a different way to train from preference pairs. It directly optimizes a preference-based objective rather than running the same explicit reward-model-plus-RL loop. Preference tuning and RLHF should not be treated as identical names for every alignment method. [DPO paper](https://arxiv.org/abs/2305.18290)

| Evaluation check | What to compare |
| --- | --- |
| Return | Mean and variation across independent episodes and several random seeds |
| Actual task | Waiting times, failure rates or human judgments—not only the training reward |
| Exploration | Separate exploratory training behavior from the evaluated deployment policy |
| Baseline | Compare with a fixed rule, greedy strategy or suitable non-RL method |
| Changed conditions | Test new arrival patterns, states and relevant simulator-to-real differences |
| Limits | Inspect costly failures, reward exploitation and uncertainty in off-policy estimates |

A policy that scores well on one training run is not complete evidence. The environment, available actions, reward and evaluation conditions are part of the result.

---

<a id="ml-workflow"></a>
## 05 · End-to-end machine learning workflow

**An ML workflow is the set of steps used to build, check and use a model.** Start with the problem. Prepare the data, train the model, check new examples, then use and monitor it.

![ML workflow: define the problem, train, validate, test, predict and monitor](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/231-ml-workflow-train-validation-test-small.png)

<a id="ml-workflow-problem"></a>
### 5.1 · Define the problem before choosing a model

Suppose a delivery company wants to predict delivery time when an order is accepted.

| Decision | Our delivery problem | What can go wrong? |
|---|---|---|
| One row | One accepted order | Mixing order-level and customer-level rows |
| Dependent variable / target | Minutes from acceptance to delivery | Using different start times in different rows |
| Independent variables / features | Distance, package weight, queue size, traffic estimate | Including the actual arrival time |
| Prediction time | Immediately after acceptance | Using information learned after acceptance |
| Prediction horizon | The current order’s remaining delivery time | Training for tomorrow but predicting next month |
| Action | Show an expected arrival time | Giving a number with no useful action |
| Error measure | MAE, in minutes | Choosing a score that hides expensive late deliveries |
| Business check | Fewer badly missed arrival promises | Assuming a smaller average error fixes every problem |

**State what to predict, its unit and when the prediction is made.** “Predict delivery minutes when an order is accepted” is clearer than “predict delay”.

Check whether a simple rule already works. Use ML when learning from past examples gives a useful improvement.

<a id="ml-workflow-data-split"></a>
### 5.2 · Separate learning, choosing and checking

| Dataset | Used for | Should it change the model? |
|---|---|---|
| Training | Learn imputation values, encodings, scaling and model parameters | Yes |
| Validation | Compare features, algorithms, settings and thresholds | Yes, through our choices |
| Test | Estimate performance after choices are fixed | No; keep it out of development decisions |

**Training teaches. Validation helps us choose. Testing checks the final choice.** Reusing the same validation set for many choices can make its score look better than real performance.

For future deliveries, keep earlier orders in training and later orders in validation/test. To predict for new customers, keep each customer in only one part. Use a random split when rows are independent enough and represent the future cases.

There is no fixed best split ratio. Each part needs enough useful examples, including rare classes. Cross-validation repeats training and validation across splits. It does not make a repeatedly inspected test set honest.

<a id="ml-workflow-baseline"></a>
### 5.3 · Build a baseline

**A baseline is a simple method used to compare the model against.** If the model cannot beat it, the extra work may not help.

Training delivery times: **15, 19, 26, 20 minutes**. Their mean is **20 minutes**. Use 20 for every new order as a simple baseline. The training median is another useful choice, especially when MAE is the main measure.

The candidate predictions below are given values for this example. They were not produced by a fitted model.

| Held-out order | Actual minutes | Baseline prediction | Absolute error | Candidate prediction | Absolute error |
|---|---:|---:|---:|---:|---:|
| A | 18 | 20 | 2 | 17 | 1 |
| B | 24 | 20 | 4 | 23 | 1 |
| C | 27 | 20 | 7 | 26 | 1 |
| **MAE** | — | — | **13 ÷ 3 = 4.33 min** | — | **3 ÷ 3 = 1 min** |

MAE is the average absolute error. Three orders show the calculation; they are too few to judge a model reliably.

| Problem | Useful starting baseline |
|---|---|
| Numeric prediction | Training mean or median; an existing business rule |
| Classification | Majority class; a simple probability model |
| Forecasting | Last observed value; same period last week |
| Clustering | Check whether groups add useful structure beyond a simple business grouping |

If 80 of 100 deliveries are on time, “always on time” gives **80% accuracy**, but finds **0 of the 20 late deliveries**. A high baseline accuracy can still be useless for detecting delay.

<a id="ml-workflow-build"></a>
### 5.4 · Train and improve in a controlled way

| Step | What we do | Why it matters |
|---|---|---|
| 1 | Check labels, units, missing values and prediction-time availability | A model cannot fix a wrong target or future information |
| 2 | Fit preprocessing on training data | New data must not influence learned preparation rules |
| 3 | Fit a simple model | Get a clear starting point |
| 4 | Predict validation rows | Check examples the model did not train on |
| 5 | Compare with the baseline | Measure useful improvement |
| 6 | Inspect errors; change one useful thing | Find the actual weakness |
| 7 | Record the change and result | Avoid losing track of what helped |
| 8 | Freeze choices, then evaluate on the test set | Keep the final estimate separate from model selection |

A **pipeline** joins the steps: fill missing weights → encode traffic → scale numbers → fit the model. Learn each step from the training part only. Apply the learned steps to validation.

After choosing the settings, we may train the chosen pipeline again using training plus validation data. Decide this process in advance. Keep test data out of all fitting.

<a id="ml-workflow-errors"></a>
### 5.5 · Look at where the errors happen

**Error analysis means checking the mistakes to find what needs improvement.** One average score can hide where the model fails.

| Pattern in validation errors | Check first | Possible action |
|---|---|---|
| Large errors on night orders | Enough night examples? Different traffic pattern? | Add relevant examples or an available time feature |
| Errors mainly where weight is missing | Missingness linked to order type? | Check collection; compare imputation with a missing indicator |
| Good train score, weak validation score | Overfitting, leakage, split mismatch | Check the split; simplify or regularize |
| Large errors in both datasets | Wrong features, weak model, noisy labels | Fix data or improve the model’s ability to learn the pattern |
| One extreme error | Wrong unit or a valid rare event? | Correct a proven error; retain and study valid rare cases |

Use validation errors to improve the model. If test errors guide repeated changes, that test set is now being used for validation.

<a id="ml-workflow-reproduce"></a>
### 5.6 · Save the complete prediction process

| Save | Reason |
|---|---|
| Data version and split rules | Recreate the experiment |
| Feature names, types, units and order | Prevent wrong-column predictions |
| Fitted preparation steps and model | Reuse exactly the learned transformations |
| Parameters, random seeds and library versions | Trace how the result was produced |
| Validation results and decision notes | Explain why this version was chosen |
| Input checks and example predictions | Catch broken or unexpected requests |

A fixed random seed helps repeat the same run. It does **not** show how well the model works with different samples or future data.

For a new order: check the features → apply saved preparation → predict → return minutes. Later, check missing data, changed inputs, failed requests and actual errors. If the data change, investigate first; do not retrain blindly.

---

<a id="ml-data-preparation"></a>
## 06 · Data preparation and feature engineering

**Data preparation cleans and organizes data for a model. Feature engineering creates or changes features to make useful patterns easier to learn.** Use only information available when making the prediction.

The full EDA notes are in [Data Understanding and Preparation](../02-Statistics-and-Data/03-EDA/Data.md). Here we follow the data decisions used in ML.

<a id="ml-data-quality"></a>
### 6.1 · Check the raw data

| Check | Delivery example | Decision |
|---|---|---|
| Data type | Distance stored as `"12 km"` | Extract the number and keep the unit clear |
| Units | Some weights in grams, others in kilograms | Convert to one unit |
| Invalid values | Negative delivery duration | Check the source; do not silently treat it as valid |
| Duplicates | Same event loaded twice | Remove the duplicate after checking the event key |
| Repeated entities | Same customer places two real orders | Keep both; these are not automatically duplicates |
| Inconsistent categories | `High`, `high`, `HIGH` traffic | Standardize labels |
| Extreme values | A valid 100 kg package | Keep or model it appropriately; unusual does not mean wrong |
| Target availability | Order has not been delivered yet | Wait for the label or use an appropriate incomplete-outcome method |

**A missing target is an unknown answer. Do not replace it with the average and call it a real label.** Unlabelled rows can still help in suitable semi-supervised methods.

For an outlier, first ask: wrong value or valid rare case? Correct proven errors. For valid extremes, compare a robust model, transformation or justified cap. Learn data-based limits from training only and record the change.

<a id="ml-data-missing"></a>
### 6.2 · Handle missing values

**Imputation fills a missing feature with an estimated value.** Learn the filling rule from training data; reuse it for later rows.

![Missing-value patterns across six dummy delivery records](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/232-missing-feature-pattern-small.png)

*This six-row diagram shows where values are missing. It cannot tell us why they are missing.*

| Missingness type | Simple meaning | Example |
|---|---|---|
| MCAR: missing completely at random | Missingness is unrelated to the observed or missing values | A random logging failure drops some weights |
| MAR: missing at random | Missingness can depend on observed information | A known branch records weights less often |
| MNAR: missing not at random | Missingness still depends on the missing value after observed information is considered | Very heavy packages are less likely to be weighed |

These terms describe why data may be missing. The chart shows the pattern, but cannot prove its cause.

| Method | Useful when | Main limit |
|---|---|---|
| Mean | Numeric values without strong extremes | Pulled by extreme values; reduces observed variation |
| Median | Numeric values with a skew or extremes | Does not preserve relationships by itself |
| Most frequent category | A simple categorical starting point | Can overuse the dominant category |
| Constant such as `Unknown` | Missingness may carry useful information | “Unknown” is a new representation, not the true value |
| KNN imputation | Similar rows may have similar missing values | Distances depend on scaling; costly on large data |
| Iterative imputation | Other features help predict the missing feature | More assumptions and computation; check convergence |
| Missing indicator | Knowing that a value is missing may help | The reason for missingness can change later |
| Drop rows or columns | Few unusable rows, or an unavailable/mostly empty feature | Can lose data and change the represented population |

**A small median-imputation example**

| Row | Dataset | Weight before (kg) | Weight after | Was missing? |
|---|---|---:|---:|---:|
| A | Train | 1 | 1 | 0 |
| B | Train | 3 | 3 | 0 |
| C | Train | 5 | 5 | 0 |
| D | Train | Missing | **3** | **1** |
| E | Validation | 20 | 20 | 0 |
| F | Validation | Missing | **3** | **1** |

Training median = **3 kg**. Validation values do not change it. The indicator preserves the fact that row D or F originally had no weight.

An imputed value is an estimate, not the recovered true value. One filled value also hides uncertainty. Check model errors separately for rows that had missing features.

Implementation reference: [scikit-learn imputation](https://scikit-learn.org/stable/modules/impute.html).

<a id="ml-data-encoding"></a>
### 6.3 · Convert categories into usable features

**Encoding converts categories into numbers a model can use.** Choose numbers that preserve the category meaning.

| Method | Representation | Use and caution |
|---|---|---|
| One-hot encoding | Traffic Low → `[1,0,0]`; Medium → `[0,1,0]`; High → `[0,0,1]` | No artificial order; many categories create many columns |
| Ordinal encoding | Small → 0; Medium → 1; Large → 2 | Preserves a real order; numeric gaps may still be artificial |
| Frequency encoding | Category → its training count or proportion | Compact; equally common categories become indistinguishable |
| Target encoding | Category → a regularized estimate based on its target values | Useful for many categories; unsafe if a row contributes its own target to its training encoding |
| Hash encoding | Category → a fixed set of hashed columns | Fixed memory and unseen-category handling; different categories can collide |

For target encoding, a training row must not use its own answer. Use **out-of-fold encoding**: calculate its encoding from other training folds. For later rows, use the mapping learned from training. Smoothing pulls estimates for small categories toward the overall average. Keep validation/test answers out.

Decide what to do with a new category: ignore its one-hot columns, use `Other`, or apply a defined fallback. Do not give it an unrelated old category’s meaning.

**Integer labels for target classes are different from an ordered numeric feature.** Coding traffic as Low = 0, Medium = 1, High = 2 imposes spacing that some models will use. Choose it deliberately.

<a id="ml-data-transforms"></a>
### 6.4 · Transform numeric features

**A transformation changes feature values using a rule.** It can reduce a large range or help represent a curved pattern.

![Dummy invoice amounts before and after log1p transformation](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/233-log-transform-shape-small.png)

*Invoice amounts are measured in ₹ hundreds. The log reduces the gap between very large amounts; it does not guarantee a normal distribution.*

| Transformation | What happens | Suitable use / limit |
|---|---|---|
| Natural log | Positive values become `ln(value)` | Multiplicative effects or a long right tail; requires values above 0 |
| `log1p` | Becomes `ln(1 + value)` | Handles zero for nonnegative values; scale and units still matter |
| Square root | Large nonnegative values are compressed | Sometimes useful for counts; not a universal variance fix |
| Box–Cox | Learn a power transformation | Requires strictly positive data |
| Yeo–Johnson | Learn a power transformation | Allows zero and negative values |
| Quantile transformation | Map ranks toward a chosen distribution | Can change distances and tail relationships; fit on training only |
| Binning | Replace values with intervals | Simple thresholds; loses within-bin detail |

For a nonnegative amount measured in a stated unit:

$$
z = \ln(1 + x), \qquad x = \exp(z)-1
$$

Here, **x** is the original numeric amount and **z** is the transformed value. The formula uses its numeric value in that chosen unit; changing units changes the transformation.

If the **target** is log-transformed, convert predictions back before reporting original-unit errors. Simply exponentiating a predicted mean on the log scale does not generally give the original-scale mean. The target distribution and prediction goal matter.

Learn bin limits and transformation settings from training. Check whether validation improves. A nicer histogram alone does not mean a better model.

<a id="ml-data-create-features"></a>
### 6.5 · Create useful features

| Feature | Example | What it helps express |
|---|---|---|
| Ratio | Orders ÷ number of active riders | Workload per rider; handle a zero denominator explicitly |
| Difference | Current temperature − usual temperature | Departure from a normal condition |
| Interaction | Ad spend × weekend indicator | Advertising may work differently on weekends |
| Polynomial | Distance squared | A curved effect in a model that is linear in its coefficients |
| Aggregation | Customer’s earlier average order value | Past behavior; include only information available at prediction time |
| Domain feature | Distance × congestion estimate | A useful combination suggested by the delivery process |
| Missing indicator | Weight unavailable = 1 | Information about the collection process |

For ad spend **₹200**, the interaction is **200 × 1 = 200** on a weekend and **200 × 0 = 0** on a weekday. The model can learn a separate change in advertising effect on weekends.

An easy-to-calculate feature may still be unavailable. “Final fare ÷ distance” uses the answer, so it cannot help predict that fare before the trip ends.

Hour 23 and hour 0 are one hour apart. Ordinary numbers hide this. Two cyclic features keep them close:

$$
s = \sin\left(\frac{2\pi h}{24}\right), \qquad
c = \cos\left(\frac{2\pi h}{24}\right)
$$

**h** = hour of day; **s, c** = two cyclic features; **π** = pi. Both features are needed to distinguish positions around the cycle.

<a id="ml-data-time-features"></a>
### 6.6 · Build date, lag and rolling features safely

**A lag is an earlier value. A rolling feature summarizes a recent set of values.** Keep the answer being predicted out of both.

| Day | Observed orders | Available before predicting Thursday? |
|---|---:|---|
| Monday | 10 | Yes |
| Tuesday | 20 | Yes |
| Wednesday | 30 | Yes |
| Thursday | 25 | **No — this is the answer we are predicting** |

Before Thursday: **lag 1 = 30 orders**; **previous 3-day mean = (10 + 20 + 30) ÷ 3 = 20 orders**. Shift the outcome history before calculating rolling target features.

![Prediction-time cutoff: earlier information is available, later outcomes are not](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/234-feature-availability-cutoff-small.png)

An event may happen early but be recorded late. Use a record only if it was **available** before the prediction cutoff.

Other useful features: weekday, month, holiday status, time since the last purchase and known future promotions. For a multi-day forecast, future actual orders are unavailable. Use a direct horizon-specific approach or a clearly defined recursive prediction process.

<a id="ml-data-selection"></a>
### 6.7 · Feature selection and feature extraction

**Feature selection chooses original columns. Feature extraction creates new features from them.** Keeping distance and weight is selection. Combining columns into principal components is extraction.

![Feature selection methods: filter, wrapper and embedded](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/235-feature-selection-methods-small.png)

| Method | Process | Useful check |
|---|---|---|
| Filter | Score features before fitting the final model | Correlation detects linear association; mutual information can capture broader dependence |
| Wrapper | Fit and compare models using different feature sets | Use validation inside the selection process; more searches cost more time |
| Embedded | Selection happens while fitting | Lasso can set coefficients to zero; tree-based selection depends on importance estimates |

**Common filter checks**

| Filter | What it checks | Main condition |
|---|---|---|
| Low-variance filter | Columns that barely change | Apply after considering units; a rare binary feature may still be important |
| Pearson / Spearman correlation | Linear / monotonic association | Does not capture every useful interaction or nonlinear effect |
| ANOVA F test | Numeric feature differences across target classes | Check its assumptions and multiple-testing effects |
| Chi-squared test | Association for suitable nonnegative counts/frequencies | Do not pass negative standardized values into a count-based chi-squared feature score |
| Mutual information | Dependence beyond a straight-line relationship | Estimates depend on sample size and estimator settings |

| Wrapper method | How it moves |
|---|---|
| Forward selection | Start with few/no features; add a useful feature each round |
| Backward selection | Start with the candidate features; remove a less useful one each round |
| Recursive feature elimination (RFE) | Refit and repeatedly remove low-ranked features |

**Worked comparison:** 90 dummy restaurant days; 70 training, 20 validation. Each candidate is a fitted linear regression model. Features are ad spend, weekend indicator and humidity. The dummy outcome was generated from spend and weekend plus random noise.

| Candidate features | Validation MAE (orders/day) |
|---|---:|
| Spend | 2.083 |
| Weekend | 4.672 |
| Humidity | 5.365 |
| Spend + weekend | 1.289 |
| Spend + humidity | 2.099 |
| Spend + weekend + humidity | **1.269** |

All three features give the lowest MAE **in this sample**. But humidity did not create the dummy target. Its small gain can happen by chance. Repeat suitable validation before deciding that the extra feature helps.

A filter can miss two features that help only together. Related features can share importance. A small coefficient can also come from its units; it does not always mean low usefulness.

Select features **inside each training fold**. Selecting once with all labels lets validation answers influence the choice. Learn extraction steps inside training too; see [PCA](#ml-unsup-pca).

<a id="ml-data-preparation-order"></a>
### 6.8 · Put preparation steps in a safe order

| Stage | Rule |
|---|---|
| Split | Follow the real prediction setting: random, grouped or time-based |
| Clean | Apply known unit/schema rules consistently; estimate data-based rules from training only |
| Impute | Fit missing-value estimates on training |
| Encode / transform / scale | Learn mappings and statistics on training |
| Select / extract features | Fit using the permitted training features and labels |
| Fit the model | Use the prepared training rows |
| Validate | Reuse the fitted steps; do not relearn from validation |
| Predict later | Apply the saved preparation and model to the same input schema |

The exact order can differ. KNN imputation, for example, needs sensible feature distances; text pipelines need tokenization and a training-fitted vocabulary. Choose a sequence that fits the method, then validate the **whole** sequence.

Implementation reference: [scikit-learn feature selection](https://scikit-learn.org/stable/modules/feature_selection.html).

---

<a id="ml-feature-scaling"></a>
## 07 · Feature scaling

**Feature scaling changes the numeric range or spread of features.** Distance-based models, regularized models and gradient-based training can depend on scale. A feature should not dominate just because its unit gives larger numbers.

<a id="ml-scaling-terms"></a>
### 7.1 · Scaling, normalization and transformation

| Term | What changes? | Example |
|---|---|---|
| Column scaling | Each feature uses a common rule across rows | Standardize all distances using the training mean and standard deviation |
| Row normalization | Each sample vector is changed to a chosen length | Divide a document vector by its L2 norm |
| Nonlinear transformation | Values change nonlinearly | Log-transform a long-tailed amount |

“Normalization” can mean different things. Name the exact method: **min–max scaling**, **L2 row normalization**, and so on.

<a id="ml-scaling-worked"></a>
### 7.2 · Compare column scalers using one example

Training distances: **10, 20, 30 km**. New distance: **40 km**.

| Statistic learned from training | Value |
|---|---:|
| Mean, μ | 20 km |
| Population variance | 66.667 km² |
| Standard deviation, σ | 8.165 km |
| Minimum / maximum | 10 / 30 km |
| Median | 20 km |
| First / third quartile, Q₁ / Q₃ | 15 / 25 km |
| Interquartile range, IQR = Q₃ − Q₁ | 10 km |
| Maximum absolute value, M | 30 km |

These quartiles use linear interpolation. Different quartile rules can give different answers for three values. `StandardScaler` divides the variance sum by **n** (`ddof=0`), not n − 1.

| Scaler | Formula for transformed value z | Train: 10 | Train: 20 | Train: 30 | New: 40 |
|---|---|---:|---:|---:|---:|
| Standard | z = (x − μ) / σ | −1.225 | 0 | 1.225 | **2.449** |
| Min–max, range 0 to 1 | z = (x − min) / (max − min) | 0 | 0.5 | 1 | **1.5** |
| Robust | z = (x − median) / IQR | −1 | 0 | 1 | **2** |
| MaxAbs | z = x / M | 0.333 | 0.667 | 1 | **1.333** |

**x** = original feature value; **z** = scaled value. All statistics in the formulas come from training data. The new 40 km row does not change them.

For standard scaling:

$$
\mu=\frac{1}{n}\sum_{i=1}^{n}x_i,\qquad
\sigma=\sqrt{\frac{1}{n}\sum_{i=1}^{n}(x_i-\mu)^2},\qquad
z=\frac{x-\mu}{\sigma}
$$

**n** = number of training observations; **i** = row index; **xᵢ** = its feature value; **μ** = training mean; **σ** = training standard deviation. The scaled values have no original distance unit.

<a id="ml-scaling-choose"></a>
### 7.3 · Choose a scaler

| Scaler | Useful when | What it does not do |
|---|---|---|
| StandardScaler | A useful starting point for many linear, distance-based and neural models | Does not make a feature normally distributed; mean/SD are sensitive to extremes |
| MinMaxScaler | A fixed training range is useful | Does not keep every future value between 0 and 1 |
| RobustScaler | Extreme values badly affect mean/SD | Does not remove outliers or bound the result |
| MaxAbsScaler | Preserve zero entries, often in sparse data | Still depends on the largest absolute value |

![Same five dummy values under standard, min-max and robust scaling](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/236-scaling-with-an-extreme-value-small.png)

*This separate illustration uses 10, 20, 30, 40 and 100. Each scaler is fitted to these five values; its statistics differ from the three-value table above.*

These four methods shift and/or multiply a nonconstant column; these are **affine transformations**. They do not remove skew. Log and power transformations can change the shape.

Min–max can give **1.5** for the new 40 km value. That is expected: 40 exceeds the training maximum of 30. Optional clipping can limit the output, but hides how far outside the old range it was. It does not solve a change in the data.

A constant feature has zero spread. Use the library’s defined handling or remove it when suitable; do not divide by zero. Training also gives no evidence about its effect if it changes later.

<a id="ml-scaling-row-normalization"></a>
### 7.4 · Normalize each row to unit length

**Unit-vector normalization makes each row’s vector have length one, keeping its direction.** Use it when the pattern matters more than total size, as in some text-similarity tasks.

$$
\lVert v\rVert_2=\sqrt{v_1^2+v_2^2+\cdots+v_p^2},\qquad
z_j=\frac{v_j}{\lVert v\rVert_2}
$$

**v** = one row’s feature vector; **p** = number of features; **vⱼ** = its j-th value; **‖v‖₂** = L2 length; **zⱼ** = normalized value.

| One row | L2 length | L2-normalized row | What is lost? |
|---|---:|---|---|
| [3, 4] | √(9 + 16) = 5 | [0.6, 0.8] | Original magnitude |
| [6, 8] | √(36 + 64) = 10 | [0.6, 0.8] | This row was twice as large |

L1 normalization divides by the sum of absolute values. `[3,4]` becomes `[3/7,4/7]`. A zero vector needs defined handling because its norm is zero.

Do not normalize rows if total magnitude is useful, such as the difference between ₹3,000 and ₹6,000 of spending. Mixing unrelated units in a vector also needs care. Row normalization is not a substitute for deciding what each feature means.

<a id="ml-scaling-distance"></a>
### 7.5 · See how scaling changes a distance decision

We want the nearest customer profile to a new customer with **9 orders/week and ₹1,100 monthly spending**.

| Profile | Orders/week | Monthly spending (₹) | Raw Euclidean distance | Standardized distance |
|---|---:|---:|---:|---:|
| A | 1 | 1,000 | 100.319 | 2.142 |
| B | 2 | 1,100 | **7.000** | 1.738 |
| C | 10 | 1,300 | 200.002 | **1.623** |

The standard scaler is fitted on profiles A–C only. Training mean/SD: **4.333 / 4.028 orders/week** and **₹1,133.333 / ₹124.722**. The new customer uses those same statistics.

![Nearest profile changes after column standardization](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/237-scaling-changes-neighbors-small.png)

Without scaling, rupee differences dominate: **B** is nearest. After standardization, both features contribute relative to their training variation: **C** is nearest.

**Scaling changes what “near” means.** It does not prove C is the better customer match. Choose a sensible representation and check validation. See [distance choices](#ml-unsup-distance-choices).

<a id="ml-scaling-models"></a>
### 7.6 · Which models need attention to scale?

| Model / method | Why scale matters |
|---|---|
| KNN, K-means and distance-based clustering | Larger numeric ranges can dominate distance |
| SVM / SVR | Distances, dot products, kernels and penalties depend on feature scale |
| Ridge, Lasso, Elastic Net | Equal coefficient penalties are not equal feature-effect penalties when units differ |
| PCA | Large-variance units can dominate components; choose whether that variance is meaningful |
| Neural networks / gradient-based models | Uneven scales can make optimization harder |
| Ordinary least squares without a penalty | Rescaling alone does not change exact fitted predictions with an intercept and consistent inputs; numerical conditioning and coefficient units change |
| Standard decision trees and their ensembles | Split ordering usually survives positive affine scaling; scaling is usually unnecessary |
| Count-based text models | Preserve the required representation; negative standardized values are invalid for models requiring nonnegative counts |

For Lasso, a large-scale feature can need a smaller coefficient for the same effect and therefore receive a smaller penalty. Scaling makes coefficient penalties more comparable; it does not make every feature equally useful.

<a id="ml-scaling-safe-use"></a>
### 7.7 · Fit once on training; reuse correctly

| Step | Correct operation |
|---|---|
| 1 | Split using the chosen validation design |
| 2 | Fit the scaler on training numeric columns |
| 3 | Transform training and validation using that fitted scaler |
| 4 | Fit the model and compare validation results |
| 5 | Repeat fitting inside each cross-validation training fold |
| 6 | Save the scaler with the final model for later predictions |

Binary indicators and one-hot columns do not automatically need scaling. Decide based on the model and representation. Centering a sparse matrix can destroy its memory advantage; use a suitable non-centering option, such as `StandardScaler(with_mean=False)`, when needed.

Feature scaling and **target scaling** are separate. If delivery minutes are scaled during training, inverse-transform predictions before showing minutes or computing original-unit metrics. Changing units may also require changing regularization or numerical tolerances.

Implementation reference: [scikit-learn preprocessing](https://scikit-learn.org/stable/modules/preprocessing.html) and [StandardScaler](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.StandardScaler.html).

---

<a id="ml-generalization"></a>
## 08 · Generalization, bias–variance and model complexity

**Generalization means working well on new examples from the intended setting.** Low training error only tells us the model fits its training examples.

<a id="ml-generalization-fit"></a>
### 8.1 · Underfitting and overfitting

| Fit | What the model learns | Common signal | Starting response |
|---|---|---|---|
| Underfitting | Misses useful patterns | Training and validation errors both high | Better features, enough training, or more suitable complexity |
| Useful fit | Captures patterns that repeat | Good validation results across appropriate checks | Check stability and practical errors |
| Overfitting | Learns sample-specific details or noise | Training error low; validation error much higher | Regularize, simplify, improve data or use more representative examples |

Judge “high error” against the baseline and task. Similar errors can both be bad. A train–validation gap may mean overfitting, but different populations or changed conditions can also cause it.

![Polynomial fits illustrate too little, moderate and excessive flexibility](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/238-model-complexity-fitted-curves-small.png)

*Dummy restaurant data: daily ad spend → average daily orders. The dashed curve is the known mean used to generate the data. Real datasets do not reveal this true curve.*

Degree 1 cannot follow the curved pattern. Degree 3 follows much of it. Degree 9 fits many small movements and bends sharply near the edges. These are fitted examples, not a rule that a particular degree always underfits or overfits.

For the polynomial figures in this section, fits use a Legendre polynomial basis and the same small Ridge penalty, **α = 0.01**. Observation noise has standard deviation **2 orders/day**. Different figures use separate simulated samples; they are not one continuous model run.

<a id="ml-generalization-bias-variance"></a>
### 8.2 · Bias and variance

Imagine collecting a different training sample from the same process and fitting the same model again.

| Term | Simple meaning | What we compare |
|---|---|---|
| Bias | The average fitted prediction misses the true mean | Average prediction across training samples versus the true mean |
| Variance | The fitted prediction changes across training samples | Spread of predictions at the same input |
| Noise | Outcome variation not explained by the available information | Individual outcomes around the true conditional mean |

**Bias: the average learned prediction misses the true mean. Variance: the prediction changes across training samples.** Here, model bias has a different meaning from social bias or biased data collection.

![Predictions across repeated training samples and their squared-error components](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/239-bias-variance-repeated-fits-small.png)

Here we predict at the **same ad spend, ₹650**, after fitting each model on **300 independent samples of 25 days**. The true mean at ₹650 is **20 orders/day**. Purple diamonds show average predictions; dots show predictions from individual fits.

| Polynomial degree | Average prediction | Bias | Squared bias | Prediction variance | Noise variance | Estimated expected MSE |
|---|---:|---:|---:|---:|---:|---:|
| 1 | 21.100 | 1.100 | 1.211 | 1.225 | 4.000 | **6.436** |
| 3 | 19.817 | −0.183 | 0.033 | 0.771 | 4.000 | **4.805** |
| 9 | 20.100 | 0.100 | 0.010 | 1.284 | 4.000 | **5.294** |

Degree 9 has the smallest squared bias **at this input**, but more variance than degree 3. It therefore has a larger estimated expected squared error here. The result at one input is not the whole model’s performance.

<a id="ml-generalization-noise"></a>
### 8.3 · How the bias–variance trade-off affects error

For squared-error regression at a fixed input:

$$
\mathbb{E}_{D,\epsilon}\left[(Y-\hat f_D(x))^2\right]
=
\underbrace{\left(\mathbb{E}_D[\hat f_D(x)]-f(x)\right)^2}_{\text{squared bias}}
+
\underbrace{\operatorname{Var}_D(\hat f_D(x))}_{\text{variance}}
+
\underbrace{\operatorname{Var}(\epsilon\mid x)}_{\text{noise variance}}
$$

| Symbol | Meaning |
|---|---|
| x | One fixed feature vector; here, ad spend ₹650 |
| D | A possible training dataset from the same process |
| f(x) | True mean outcome at that input |
| f̂_D(x) | Prediction from a model fitted on dataset D |
| Y = f(x) + ε | A new actual outcome |
| ε | Zero-mean outcome noise, independent of the training sample given x |
| E / Var | Average / variance over the indicated source of randomness |

The table above estimates these parts from repeated fits. Squared bias, variance and MSE have **squared target units**. Noise SD is 2; noise variance is **2² = 4**.

More flexibility can lower bias but raise variance. Choose using unseen-data performance, not one component alone. In practice, either component can change unevenly.

**Irreducible noise** is variation we cannot explain with the available information. Better measurement or a useful new feature may explain more. A bigger model alone cannot recover missing information.

With real data, we usually do not know the true mean. One split cannot give exact bias and variance. This squared-error formula is not a formula for classification accuracy.

Reference: [scikit-learn bias–variance example](https://scikit-learn.org/stable/auto_examples/ensemble/plot_bias_variance.html).

<a id="ml-generalization-learning-curves"></a>
### 8.4 · Learning curves: would more data help?

**A learning curve shows what happens when training data size changes.** Keep the model and settings fixed; compare training and validation errors.

![Learning curves for a fixed low-complexity model and a fixed flexible model](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/240-learning-curves-small.png)

*Each point summarizes 60 simulated fits, with independent validation examples. Error is the square root of average squared error across runs. The panels have different vertical ranges; compare the axis values.*

| Model | Training days | Training RMS error | Validation RMS error |
|---|---:|---:|---:|
| Degree 1 | 20 | 5.274 | 5.814 |
| Degree 1 | 160 | 5.370 | 5.460 |
| Degree 9 | 20 | 1.491 | 3.768 |
| Degree 9 | 160 | 1.927 | 2.100 |

Degree 1 stays poor even with more data: its shape is too limited for this simulated relationship. Degree 9 benefits more from additional examples: its validation error falls and its train–validation gap narrows.

| Curve pattern | Likely explanation | What to try |
|---|---|---|
| Both errors high and flattening | Underfitting, weak features or high noise | Better representation/model; check label quality |
| Training low, validation high; gap narrows with more rows | Sample sensitivity / variance | More representative data; regularization |
| Both low and close | A useful fit for these checks | Check groups, stability and future conditions |
| Validation changes sharply across samples | Too little data or unstable evaluation | Inspect split design and report variation |

Use the curves as clues. More data from the wrong population may not help. Real curves are not always smooth.

<a id="ml-generalization-validation-curves"></a>
### 8.5 · Validation curves: how much complexity?

**A validation curve shows what happens when one model setting changes.** Keep the data splits and evaluation process the same.

![Training error falls as polynomial degree rises, while validation favors moderate complexity](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/241-validation-curve-complexity-small.png)

In this simulation, each degree is evaluated on the same 60 paired train/validation samples. Each training sample has 25 days. Degree 7 has the lowest average validation error among the tried degrees; degree 12 has a lower training error but a worse validation error.

The degree 3 and 7 validation results are close. Without uncertainty checks, a small difference is weak evidence for a more complex choice.

| Curve | Horizontal axis | Main question |
|---|---|---|
| Learning curve | Number of training rows | Would more data help? |
| Validation curve | A setting such as degree, depth or penalty | Which setting generalizes better? |
| Training history | Iteration, epoch or boosting round | When should training stop? |

Choosing the setting uses validation information. The best validation score is therefore not an untouched test result.

Reference: [scikit-learn learning and validation curves](https://scikit-learn.org/stable/modules/learning_curve.html).

<a id="ml-generalization-controls"></a>
### 8.6 · Control model complexity

| Method | What changes | Useful when / limit |
|---|---|---|
| L2 regularization | Penalizes large coefficients | Can stabilize a fit; too much can underfit |
| L1 regularization | Can shrink some coefficients to exactly zero | Useful for sparse selection; correlated features can make selection unstable |
| Elastic Net | Combines L1 and L2 penalties | Useful with many related features; still needs tuning |
| Tree depth / minimum leaf size | Limits how finely a tree splits data | Prevents tiny sample-specific leaves; may miss real detail |
| Pruning | Removes branches with too little useful improvement relative to complexity | Choose the pruning strength using validation |
| Bagging / Random Forest | Averages varied fitted models | Often reduces variance; highly correlated trees limit the gain |
| Early stopping | Stops an iterative fit before unnecessary extra training | Requires a suitable validation signal |
| Dropout in neural networks | Randomly disables units during training | Can reduce co-adaptation; training and prediction behavior differ |

The full coefficient calculations are already in [Ridge](#ml-ridge), [Lasso](#ml-lasso) and [Elastic Net](#ml-elastic-net). These are controls, not guaranteed improvements. Compare validation results.

| Change | May help | May hurt |
|---|---|---|
| More representative rows | Reduce sensitivity to one sample | More bad labels or shifted examples may add problems |
| More useful features | Explain missing signal | Irrelevant/leaking features add noise or false performance |
| More complexity | Capture a missed pattern | Fit noise and small subgroups too closely |
| Stronger regularization | Reduce instability | Remove a genuine signal |
| More training iterations | Finish learning | Continue fitting noise after useful progress stops |

<a id="ml-generalization-early-stopping"></a>
### 8.7 · Early stopping

**Early stopping stops training when validation no longer improves enough.** It limits extra fitting after useful progress has stopped.

![Actual gradient boosting training and validation errors across 500 rounds](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/242-early-stopping-validation-small.png)

This dummy run fits a Gradient Boosting Regressor with 45 training days and 180 validation days: depth 3, learning rate 0.05, up to 500 trees. The chart records predictions after each added tree.

| Point in the run | Training RMSE | Validation RMSE |
|---|---:|---:|
| Best validation round: **68** | 1.424 | **2.306** |
| Final round: **500** | **0.096** | 3.112 |

By round 500, training predictions are much closer to training outcomes. New-data performance is worse than at round 68. More training did not mean better generalization.

| Step | Practical stopping process |
|---|---|
| 1 | Choose the validation metric and whether higher or lower is better |
| 2 | After each round, check validation performance |
| 3 | Save the best model state |
| 4 | Count rounds without a meaningful improvement |
| 5 | Stop after a chosen **patience**; restore the best saved state |

**Patience** = how many checks to wait. **Minimum improvement** = how much change counts as progress. These avoid stopping at one noisy result.

We found round 68 after recording all 500 rounds. During live training, a patience rule may stop earlier or later; it cannot know the best future round. Keep test data out of the stopping decision.

<a id="ml-generalization-diagnosis"></a>
### 8.8 · Decide what to change next

| What we see | First check | Useful next step |
|---|---|---|
| Poor train and validation performance | Training converged? Target and units correct? | Fix data/features; increase suitable capacity |
| Excellent train, poor validation | Same population? Leakage? Too much capacity? | Check split and pipeline; regularize or simplify |
| Validation unexpectedly near perfect | Duplicate rows, target-derived feature or future data? | Audit leakage before celebrating |
| Good average, poor results for one group | Too few examples or a different relationship? | Study group errors and collect relevant data |
| Good historical validation, weak live performance | Input/label process changed? | Check schema, drift, outcome delay and deployment inputs |
| Very different results across random samples | Small data or unstable model? | Repeat appropriate evaluation; compare stable alternatives |
| Both errors approach a floor | Unexplained noise or limited information? | Improve measurement/features; avoid chasing impossible precision |

**Check the error pattern before changing the model.** More data, more features and more complexity solve different problems. Keep a change only if suitable validation supports it.

---

<a id="ml-training"></a>
## 09 · Model training and optimization

**Training means learning model parameters from training examples.** Optimization is the method used to find parameters that reduce the training objective.

<a id="ml-training-terms"></a>
### 9.1 · Parameters, hyperparameters, loss and cost

| Term | Simple meaning | Delivery-time example |
|---|---|---|
| Parameter | A value learned during training | The fitted coefficient for distance |
| Hyperparameter | A setting we choose before or during the training process | Tree depth, learning rate, penalty strength |
| Prediction | The model’s answer for one row | Estimated delivery time: 30 minutes |
| Residual | Actual value − predicted value | Actual 34, prediction 30 → residual 4 minutes |
| Loss | Error measure for one example | Squared error: 4² = 16 min² |
| Cost / empirical risk | Loss averaged or summed over training examples | Mean squared error over all training orders |
| Objective | The quantity the optimizer tries to reduce | Average loss plus a regularization penalty |
| Metric | A measure used to judge performance | MAE on unseen deliveries |

Some libraries use “loss” and “cost” for the same quantity. Check whether the formula is for **one row**, a **sum**, or an **average**.

$$
J(\theta)=\frac{1}{n}\sum_{i=1}^{n}L\big(y_i,f_\theta(x_i)\big)+\lambda R(\theta)
$$

**θ** = learned parameters; **n** = training rows; **i** = row index; **xᵢ** = features; **yᵢ** = actual target; **fθ(xᵢ)** = prediction; **L** = per-row loss; **R** = penalty; **λ ≥ 0** = penalty strength; **J** = objective.

Training loss and the final metric need not be identical. A model may minimize a smooth loss but be judged using recall, MAE or business cost.

<a id="ml-training-losses"></a>
### 9.2 · Choose a loss for the target

| Loss | What it encourages | Useful when / caution |
|---|---|---|
| Squared error | Conditional mean prediction | Large errors receive a larger penalty; sensitive to extremes |
| Absolute error | Conditional median prediction | Less affected by extreme errors; less smooth to optimize |
| Huber loss | Quadratic near zero; linear for large errors | A compromise; the transition setting matters |
| Quantile / pinball loss | A chosen conditional quantile | Predict an upper delivery-time bound; it is not a mean prediction |
| Binary cross-entropy | Useful binary class probabilities | Confident wrong probabilities are heavily penalized |
| Multiclass cross-entropy | Probabilities across mutually exclusive classes | The target has one correct class per case |
| Poisson deviance | A conditional mean for count outcomes | Match the count assumptions and positive predicted mean |
| Hinge loss | A separating margin | Useful for SVMs; the score is not automatically a probability |

Loss details already appear with the [linear models](#ml-05-2), [SVMs](#ml-class-svm) and their worked examples. The shared point is: choose a loss that fits the prediction goal.

<a id="ml-training-gradient"></a>
### 9.3 · Gradient descent: change parameters in a useful direction

**A gradient tells us how the objective changes when parameters change.** Gradient descent takes a step in the opposite direction to reduce it locally.

$$
\theta_{t+1}=\theta_t-\eta\nabla J(\theta_t)
$$

**t** = update number; **η > 0** = learning rate; **∇J** = vector of derivatives of the objective. All updated values should use the same old parameter state.

**One clear calculation:** suppose a model predicts the same delivery time **b** for every order. For this teaching example, the mean squared loss is:

$$
J(b)=(b-20)^2+25,\qquad \frac{dJ}{db}=2(b-20)
$$

**b** = baseline prediction in minutes. The best b is 20; the remaining 25 min² comes from variation the constant model cannot explain. The learning-rate numbers below use this exact scale of the objective.

| Update | Old b | Gradient 2(b − 20) | New b with η = 0.2 |
|---|---:|---:|---:|
| 1 | 0 | −40 | 0 − 0.2 × (−40) = **8** |
| 2 | 8 | −24 | 8 − 0.2 × (−24) = **12.8** |
| 3 | 12.8 | −14.4 | 12.8 − 0.2 × (−14.4) = **15.68** |

![Gradient descent moves toward the minimum or diverges when steps are too large](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/243-gradient-descent-learning-rate-small.png)

A small learning rate can be slow. A large one can jump across the minimum and diverge. Scaling features can make the problem easier to optimize; see [section 07](#ml-feature-scaling).

<a id="ml-training-solvers"></a>
### 9.4 · OLS, solvers and gradient descent

**Ordinary Least Squares (OLS) defines the squared-error fitting goal.** It is not the name of one required search procedure.

| Method | How it fits | Useful situation |
|---|---|---|
| QR / SVD least-squares solver | Uses linear algebra to solve the linear least-squares problem | Many ordinary linear regression problems |
| Batch gradient descent | Uses all training rows for each gradient update | A manageable dataset; stable but potentially costly updates |
| Stochastic gradient descent (SGD) | Uses one sampled row per update | Streaming or large data; updates are noisy |
| Mini-batch gradient descent | Uses a small batch per update | A balance between computation and gradient noise |
| Momentum | Carries part of earlier update directions forward | Can speed progress; still needs suitable settings |
| Adam | Uses running estimates of gradients and squared gradients | Common for neural networks; not guaranteed to be best |
| Coordinate descent | Updates one parameter at a time | Often useful for Lasso and Elastic Net |
| Newton / quasi-Newton methods | Use curvature or an approximation to it | Can need fewer steps, but each step may cost more |
| Tree split search | Compares candidate feature rules | Tree training does not use ordinary coefficient gradient descent |

Gradient boosting uses loss gradients to define what later trees should correct. That does not mean tree split thresholds themselves are learned by the same gradient update as a neural-network weight.

For convex, unregularized linear least squares, a suitable solver finds a global minimum. Rank-deficient features can give several coefficient solutions with the same fitted predictions. Avoid manually forming an inverse when a stable solver is available.

Gradient descent is useful when data are large, arrive gradually, or the model has no convenient direct solution. **OLS and gradient descent answer different questions: what to minimize, and how to minimize it.**

<a id="ml-training-checks"></a>
### 9.5 · Batches, epochs, convergence and debugging

| Term / check | What to understand |
|---|---|
| Batch | Rows used for one update |
| Iteration | Usually one update; some libraries define it differently |
| Epoch | One pass through the training data |
| Learning-rate schedule | Changes the step size during training |
| Convergence tolerance | Stop when the chosen change is small enough |
| Maximum iterations | A limit, not proof of convergence |
| Gradient clipping | Limits a gradient’s size; useful for exploding gradients, not a fix for wrong data |
| Numerical stability | Avoid overflow, divide-by-zero and invalid log operations |

If loss is flat, check learning rate, feature scale, data/label alignment and whether parameters update. If loss becomes `NaN`, check invalid inputs and overflow before adding complexity. If training improves but validation worsens, inspect [early stopping and overfitting](#ml-generalization-early-stopping).

Train and prediction modes can differ: dropout and batch normalization are examples. Save the correct fitted state and use prediction mode for evaluation.

Implementation reference: [scikit-learn SGD](https://scikit-learn.org/stable/modules/sgd.html).

---

<a id="ml-validation"></a>
## 10 · Data splitting and cross-validation

**A validation design should copy the way the model will meet new data.** The wrong split can make a weak system look strong.

<a id="ml-validation-choose"></a>
### 10.1 · Choose the right split

| Situation | Useful split | Main reason |
|---|---|---|
| Independent rows from a similar population | Random holdout or shuffled K-fold | Avoid depending on one arbitrary partition |
| Rare classes | Stratified split / stratified K-fold | Keep roughly similar class proportions |
| Several rows per person, device or store | Group split / Group K-fold | Stop one entity appearing in both train and validation |
| Predict future outcomes | Time-based holdout / rolling backtest | Do not train using future information |
| Nearby places strongly resemble each other | Spatial or geographic block split | Check performance away from nearby training locations |
| Both new entities and future time | A design that respects both constraints | One ordinary splitter may not be enough |

Stratification does not solve group or time leakage. Decide whether future users are **new people** or **new rows from known people**; these are different tests.

![Independent, grouped and time-ordered validation patterns](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/244-validation-split-patterns-small.png)

*The ordinary panel shows three example folds, not a complete rotation over all 12 rows. The time panel includes an unused gap before each validation window.*

<a id="ml-validation-kfold"></a>
### 10.2 · K-fold cross-validation

**K-fold cross-validation divides the development data into K parts. Each part is used for validation once; the other parts are used for training.**

| Round | Train | Validate | Dummy delivery MAE |
|---|---|---|---:|
| 1 | Folds B + C | Fold A | 2 min |
| 2 | Folds A + C | Fold B | 3 min |
| 3 | Folds A + B | Fold C | 4 min |
| Summary | A new model is fitted each round | Every row is validated once | Mean **3 min**; sample SD **1 min** |

The scores above are supplied teaching results. Refit preparation, feature selection and the model inside each training fold. Do not reuse a scaler fitted to all development rows.

Fold variation shows sensitivity to the split. Fold scores are not independent because their training sets overlap. **Mean ± one fold SD is not automatically a 95% confidence interval.**

<a id="ml-validation-variants"></a>
### 10.3 · Other cross-validation methods

| Method | How it works | Main limit |
|---|---|---|
| Stratified K-fold | Preserves class proportions approximately | Cannot create rare-class examples that do not exist |
| Group K-fold | Holds out complete groups | Needs enough independent groups |
| Stratified Group K-fold | Tries to balance classes while keeping groups separate | Exact balance may be impossible |
| Leave-One-Out (LOO) | Validate on one row at a time | Many fits; highly overlapping training sets |
| Leave-One-Group-Out | Hold out each group once | Some held-out groups may be very different |
| Repeated K-fold | Repeat with different random partitions | More computation; repetitions do not make all scores independent |
| Shuffle split | Repeated random train/validation samples | Validation rows can repeat or be missed |
| Predefined split | Use a fixed domain-based partition | Must explain why it represents future use |
| Out-of-bag (OOB) estimate | For bootstrap ensembles, predict a row using trees that did not sample it | Not a general replacement for time/group-aware evaluation |

Choose K using data size, class/group counts and computation. A larger K is not always better. With very few positives, some metrics may be undefined in a fold.

<a id="ml-validation-time"></a>
### 10.4 · Time-based validation

| Window choice | Training data | Useful when |
|---|---|---|
| Expanding window | Keep all history available before each cutoff | Older observations still help |
| Rolling window | Keep only a recent fixed-length window | Old patterns have become less relevant |
| Gap / embargo | Leave an interval between training and validation | Labels, features or overlapping outcome windows could cross the boundary |

Example: train on January–March, validate April; then train January–April, validate May. Each fold predicts later data.

A gap is not chosen just to improve a score. Choose it from feature availability, label delay and overlapping target horizons. If a training label covers the same future interval as validation, remove overlapping training examples where needed.

For irregular timestamps, “gap = 5 rows” is not necessarily “gap = 5 days”. Check the implementation and the actual dates.

<a id="ml-validation-nested"></a>
### 10.5 · Nested cross-validation and final fitting

**Nested cross-validation separates model selection from performance estimation.**

| Loop | Role |
|---|---|
| Inner loop | Select hyperparameters and feature choices using only the outer-training data |
| Outer loop | Score that entire selection process on the untouched outer-validation fold |
| After evaluation | Run the chosen selection procedure on all development data, then fit the final model |

For 3 outer folds and 4 inner folds, each outer fold has its own inner search. The outer score evaluates the **selection procedure**, not one fixed parameter choice shared from the start.

An out-of-fold (OOF) prediction is made for a row by a model that did not train on that row. It is useful for stacking and some evaluation steps. If settings were chosen using all rows first, the resulting OOF score can still contain selection bias.

Use the same folds when comparing models. Keep the final test separate unless the pre-decided evaluation design uses nested CV as its final estimate.

Reference: [scikit-learn cross-validation](https://scikit-learn.org/stable/modules/cross_validation.html).

---

<a id="ml-leakage-pipelines"></a>
## 11 · Data leakage and safe pipelines

**Data leakage means using information during development that would not be available for the real prediction or honest evaluation.** It often improves the reported score while hurting real use.

<a id="ml-leakage-types"></a>
### 11.1 · Common leakage paths

| Leakage | Example | Fix |
|---|---|---|
| Target leakage | Final delivery status used to predict delay | Remove target-derived and post-outcome features |
| Proxy leakage | Refund code almost reveals a complaint label | Check when and why the code is created |
| Preprocessing leakage | Imputation, scaling or PCA fitted before the split | Fit learned steps inside training folds |
| Selection leakage | Choose features using all labels, then cross-validate | Repeat selection inside each fold |
| Resampling leakage | SMOTE before splitting | Resample only the training portion |
| Group leakage | Same patient in train and validation | Split by patient |
| Duplicate leakage | Copies of one record appear in both parts | Deduplicate/group before a valid split |
| Temporal leakage | Tomorrow’s outcome enters today’s rolling average | Apply prediction-time cutoffs and correct shifts |
| Human leakage | Change settings after repeatedly inspecting test results | Use validation for choices; reserve a fresh final check |

A strong correlation is not proof of leakage. Check the feature’s **origin and availability time**. A low-correlation feature can still leak.

<a id="ml-pipeline-process"></a>
### 11.2 · Fit and transform are different

**Fit learns a rule. Transform applies the learned rule.** A validation row must not help learn its own imputation value, scale, vocabulary or selected features.

![Training fits pipeline steps; validation only reuses the fitted steps](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/245-fold-safe-pipeline-small.png)

| Stage | Numeric columns | Categorical columns |
|---|---|---|
| Fit on training | Learn medians; learn scaling statistics | Learn categories and encoding rules |
| Transform training | Fill and scale using those statistics | Encode using those rules |
| Transform validation/new rows | Reuse the same fitted medians/scaler | Handle known and unseen categories as defined |
| Combine | Join transformed numeric and categorical columns | Keep a stable output schema |
| Model | Learn from the combined training features | Predict from the combined later features |

A `ColumnTransformer` applies different preparation to different columns. A `Pipeline` connects preparation and estimation. Neither can repair a future-information feature that was created incorrectly before it entered the pipeline.

For resampling, use a pipeline designed for samplers, such as an imbalanced-learn pipeline. Training can create sampled rows; validation and prediction must not be resampled.

<a id="ml-leakage-labels"></a>
### 11.3 · Label quality and selection bias

| Problem | What happens | Check |
|---|---|---|
| Noisy labels | Some recorded answers are wrong | Review disagreement and difficult cases |
| Delayed labels | Recent cases have no final outcome yet | Wait for an outcome window; avoid coding “not yet known” as negative |
| Selection bias | Training rows differ from the people/cases served | Compare data coverage with the intended population |
| Historical decisions | Labels exist only for earlier accepted/treated cases | Acknowledge missing outcomes; do not assume rejected cases are negatives |
| Measurement changes | A new device or policy changes recorded values | Track collection versions and dates |
| Label definition changes | “Late” changes from over 30 to over 40 minutes | Keep the target definition/version clear |

More data do not automatically fix systematic label or selection problems. Document what the dataset includes and leaves out.

<a id="ml-pipeline-checks"></a>
### 11.4 · Check the whole pipeline

Use a tiny sample to check column order, units, missing values and unseen categories. Confirm that predictions from the saved pipeline match predictions before saving.

Check training and serving use the same feature rules. For example, a training “daily average” computed after the day ends cannot be used by a live morning prediction.

References: [scikit-learn common pitfalls](https://scikit-learn.org/stable/common_pitfalls.html), [imbalanced-learn resampling pitfalls](https://imbalanced-learn.org/stable/common_pitfalls.html).

---

<a id="ml-tuning"></a>
## 12 · Model selection and hyperparameter tuning

**Model selection chooses a useful model and settings using validation.** Hyperparameter tuning searches settings; it does not learn ordinary coefficients directly.

<a id="ml-tuning-start"></a>
### 12.1 · Start with a fair comparison

Fix the target, split design and main metric first. Compare a baseline and a few suitable models using the same held-out rows. Record prediction time and memory as well as score.

| Setting | What it controls | Search idea |
|---|---|---|
| Tree depth / minimum leaf size | How detailed the rules become | Try a small range of sensible complexity |
| Number of trees | Ensemble size and cost | Increase until useful gains flatten |
| Learning rate | Size of iterative updates | Compare positive values across orders of magnitude |
| Ridge/Lasso penalty | Amount of coefficient shrinkage | Log-spaced strengths, with appropriate scaling |
| SVM C and gamma | Penalty and kernel locality | Search them together on log scales |
| KNN neighbors | How local the prediction is | Respect the fold’s training size |
| K-means K | Number of groups | Combine geometry, stability and usefulness |

A log search treats **0.001 → 0.01 → 0.1 → 1** as comparable jumps. This is useful when order of magnitude matters more than a fixed additive step.

<a id="ml-tuning-methods"></a>
### 12.2 · Search methods

| Method | How it searches | Useful when / limit |
|---|---|---|
| Manual search | Try choices guided by data and earlier results | Good first pass; record decisions |
| Grid search | Try every specified combination | Clear, small search space; cost grows quickly |
| Random search | Sample combinations from chosen distributions | Wider spaces and fixed budgets; distributions matter |
| Bayesian optimization | Use earlier trials to choose promising next trials | Expensive training; balances learning about the space with trying strong candidates |
| Successive halving / Hyperband | Give many candidates a small budget, then keep better ones | Saves resources if early scores predict later quality; may discard slow starters |
| Genetic algorithms | Evolve a population using selection, mutation and crossover | Flexible search; can need many evaluations |

![Grid and random search cover a two-parameter space differently](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/246-grid-random-search-small.png)

The points show candidate settings, not measured performance. Neither pattern guarantees a better model.

Optuna and Hyperopt are search tools. Their search methods, trial budgets and pruning settings still need a valid objective and split. AutoML also searches choices; it does not remove leakage or poor labels.

<a id="ml-tuning-worked"></a>
### 12.3 · Read a tuning result

Supplied three-fold validation results for delivery-time trees:

| Max depth | Fold 1 MAE | Fold 2 MAE | Fold 3 MAE | Mean MAE | Sample SD |
|---|---:|---:|---:|---:|---:|
| 2 | 4 | 5 | 6 | 5 | 1 |
| 5 | 2 | 3 | 4 | **3** | **1** |
| Unlimited | 2 | 4 | 6 | 4 | 2 |

Depth 5 has the best mean in this example. Unlimited depth is less stable and worse on average. Do not choose unlimited depth because it has the lowest training error.

Three candidates × three folds = **nine candidate fits**, plus a final refit if requested. Search preprocessing settings inside the same process.

<a id="ml-tuning-limits"></a>
### 12.4 · Avoid tuning to noise

| Risk | Better action |
|---|---|
| Thousands of trials on one small validation set | Limit the budget; use nested or fresh evaluation |
| Tune the metric after seeing results | Define the main goal first; report other important measures |
| Tiny score gain, much slower model | Compare the real cost of the gain |
| Fit crashes or fails to converge | Record the failure; do not silently present it as a valid result |
| Best score is a negative loss in a search API | Check scorer direction; “higher is better” may mean less negative |
| Choose threshold on final test labels | Use a separate selection/calibration process |

Keep the search space, budget and random seed with results. A simpler model can be a better choice when scores are close and it is easier to run or explain.

Reference: [scikit-learn hyperparameter search](https://scikit-learn.org/stable/modules/grid_search.html).

---

<a id="ml-imbalance"></a>
## 13 · Imbalanced data and decision costs

**An imbalanced dataset has unequal class counts.** The practical problem is whether the model learns the important class and whether its mistakes have acceptable costs.

<a id="ml-imbalance-problem"></a>
### 13.1 · Accuracy can hide complete failure

![Always predicting the common class gives 99 percent accuracy but finds no fraud](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/247-imbalance-accuracy-trap-small.png)

In 1,000 transactions, 990 are legitimate and 10 are fraud. Predicting “legitimate” every time gives **99% accuracy** and **0% fraud recall**. Start with per-class counts and the confusion matrix.

More rare-class examples help only when they are representative and correctly labelled. Check rare subtypes and how positive examples were found.

<a id="ml-imbalance-methods"></a>
### 13.2 · Methods and their limits

| Method | What changes | Main caution |
|---|---|---|
| Class weights / sample weights | Some mistakes count more during training | Does not create new information; can change probability calibration |
| Random oversampling | Repeat minority training examples | Can overfit repeated cases |
| Random undersampling | Remove some majority training examples | Discards potentially useful cases |
| SMOTE | Create points between nearby minority training cases | Can create unrealistic or overlapping cases; requires suitable numeric geometry |
| SMOTE-NC / categorical-aware sampling | Handle mixed numeric/categorical features more carefully | Ordinary numeric interpolation is wrong for category IDs |
| Borderline-SMOTE / ADASYN | Add samples near selected difficult areas | Can emphasize noise or ambiguous boundaries |
| Tomek links / edited nearest neighbors | Remove selected overlapping or inconsistent cases | Can remove valid boundary information |
| Balanced ensembles | Sample or weight differently across base models | Still need validation on the real class distribution |
| Focal loss | Downweight easy cases so hard ones count more | Mainly a loss-design choice; hard cases may be wrongly labelled |
| Threshold adjustment | Change how probabilities become actions | Does not retrain the model or improve its ranking by itself |

A simple SMOTE step is:

$$
x_{new}=x_a+u(x_b-x_a),\qquad 0\leq u\leq1
$$

**xₐ, xᵦ** = neighboring minority feature vectors; **u** = a sampled interpolation fraction; **x_new** = synthetic features. If one numeric feature is 10 for case A and 14 for case B, u = 0.25 gives **11**. This is a new feature point, not a newly observed person or event.

Split first. Resample only inside each training fold. Keep validation/test at a distribution that represents the intended use. If evaluation deliberately samples classes differently, use a suitable weighting or prevalence adjustment and explain it.

<a id="ml-imbalance-threshold"></a>
### 13.3 · Choose a threshold using the cost of mistakes

A fraud probability becomes an alert when it reaches a chosen threshold. Lowering the threshold usually finds more positives but also sends more cases for review.

| Decision | Actual legitimate | Actual fraud |
|---|---|---|
| No alert | Correct | False negative: missed fraud |
| Alert | False positive: unnecessary review | Correct |

For the ten-case example in [section 14](#ml-evaluation-classification), suppose a false alert costs **5 cost units** and missed fraud costs **20**:

| Threshold, alert if p ≥ threshold | TP | FP | FN | TN | Total cost: 5FP + 20FN |
|---|---:|---:|---:|---:|---:|
| 0.80 | 1 | 1 | 3 | 5 | **65** |
| 0.50 | 3 | 2 | 1 | 4 | **30** |
| 0.20 | 4 | 4 | 0 | 2 | **20** |

Here 0.20 has the lowest cost among these three choices. It is not a universal fraud threshold.

If probabilities are calibrated, costs are constant and correct decisions have zero cost, alert when:

$$
p>\frac{C_{FP}}{C_{FP}+C_{FN}}
$$

**p** = fraud probability; **C_FP** = false-alert cost; **C_FN** = missed-fraud cost. With costs 5 and 20, the boundary is **0.20**; at exact equality, both actions have equal expected cost under these assumptions. A hard review-capacity limit can require a different rule.

<a id="ml-imbalance-capacity"></a>
### 13.4 · Review capacity, ranking and probability shifts

If reviewers can inspect only three cases, compare **precision@3** and fraud found within those three. Do not choose a threshold that creates more alerts than the team can handle.

A model trained with weights or oversampling may no longer output probabilities calibrated to the live class rate. Check probabilities on representative held-out data and calibrate if needed. If live fraud prevalence changes, precision can change even when class-conditional ranking behavior stays similar.

Reference: [imbalanced-learn sampling guidance](https://imbalanced-learn.org/stable/common_pitfalls.html).

---

<a id="ml-evaluation"></a>
## 14 · Model evaluation: metrics and diagnostics

**Model evaluation checks how useful predictions are on suitable unseen data.** Choose the measure from the mistake that matters, then inspect errors that an average can hide.

<a id="ml-evaluation-choose"></a>
### 14.1 · Match the measure to the decision

| Need | Start with | Also check |
|---|---|---|
| Typical numeric error | MAE | Large-error tail and important groups |
| Large numeric errors matter more | RMSE / MSE | Outliers and label errors |
| Find most positive cases | Recall | False alerts and review capacity |
| Alerts must usually be correct | Precision | Positives missed |
| Rank rare positives | PR curve / average precision | Prevalence and precision at the action budget |
| Good probabilities | Log loss, Brier score, reliability diagram | Ranking and class prevalence |
| Useful clusters | Geometry, stability, meaning | Held-out labels only when available and appropriate |
| Future forecasts | Horizon-specific errors against a time-aware baseline | Backtest design and intervals |
| Choose an action | Expected cost or benefit | Constraints, uncertainty and real outcomes |

A training loss is not an unseen-data score. A score is not a full deployment decision. Include data coverage, prediction time and the costs of important mistakes.

<a id="ml-evaluation-regression"></a>
### 14.2 · Regression: use one worked table

We predict delivery minutes. **Residual e = actual y − prediction ŷ.**

| Delivery | Actual y | Prediction ŷ | Residual e | Absolute error | Squared error | Absolute percentage error |
|---|---:|---:|---:|---:|---:|---:|
| A | 10 | 12 | −2 | 2 | 4 | 20% |
| B | 20 | 18 | 2 | 2 | 4 | 10% |
| C | 30 | 33 | −3 | 3 | 9 | 10% |
| D | 40 | 37 | 3 | 3 | 9 | 7.5% |
| Total | 100 | 100 | 0 | **10** | **26** | **47.5%** |

| Metric | Formula | Result | What it tells us / limitation |
|---|---|---:|---|
| MAE | mean of absolute errors | **2.5 min** | Average error size; treats each extra minute equally |
| MSE | mean of squared errors | **6.5 min²** | Large errors count more; squared units are harder to read |
| RMSE | √MSE | **2.550 min** | Large-error-sensitive score in target units |
| Median absolute error | Median of absolute errors | **2.5 min** | Typical central error; can hide a bad tail |
| MAPE | mean of absolute error / absolute actual, × 100 | **11.875%** | Relative error; unstable near zero and undefined at zero without a convention |

**Why RMSE if MAE already measures error?** MAE treats errors linearly. RMSE penalizes large misses more. A model can have lower MAE and higher RMSE if it improves many small errors but creates a few large ones.

Other useful measures: a high quantile of absolute error for bad misses; pinball loss for quantile forecasts; Poisson deviance for suitable count predictions. RMSLE compares `log1p` values for nonnegative targets and predictions, so it answers a different question from original-unit RMSE.

<a id="ml-evaluation-r2"></a>
### 14.3 · R², adjusted R² and explained variance

**Variance describes how much values differ from their mean. R² measures how much squared error the model removes compared with predicting the evaluation set’s mean.**

$$
R^2=1-\frac{\sum_{i=1}^{n}(y_i-\hat y_i)^2}{\sum_{i=1}^{n}(y_i-\bar y)^2}
=1-\frac{SSE}{SST}
$$

**n** = evaluated rows; **i** = row index; **yᵢ** = actual value; **ŷᵢ** = prediction; **ȳ** = mean actual value in those rows; **SSE** = sum of squared prediction errors; **SST** = sum of squared differences from that mean.

For the four deliveries, ȳ = 25, SST = **500** and SSE = **26**. R² = 1 − 26/500 = **0.948**. Prediction removes **94.8% of the mean-baseline squared error on these rows**. It does not mean 94.8% of predictions are correct or that the features cause 94.8% of the outcome.

| R² | Interpretation |
|---|---|
| 1 | No squared prediction error on the evaluated rows |
| 0 | Same squared error as the evaluated rows’ mean baseline |
| Negative | Worse than that mean baseline |
| Constant actual target | Denominator is zero; check the library’s handling |

Training R² in ordinary unpenalized OLS with an intercept cannot decrease when another feature is added. Even an unhelpful feature can make a small improvement. Adjusted R² applies a penalty for the number of predictors:

$$
\bar R^2=1-(1-R^2)\frac{n-1}{n-p-1}
$$

**p** = number of predictors, excluding the intercept; **n > p + 1**. To show this adjustment numerically, use n = 4, p = 1 and R² = 0.948: adjusted R² = **0.922**. The supplied predictions illustrate scoring; they are not an OLS fit used to test a real added feature.

**Why adjusted R²?** It asks whether the improved fit is enough relative to the added predictors. It can fall when a feature is added. It is mainly a linear-model fit summary; it does not replace held-out evaluation or describe the effective complexity of every nonlinear model.

Explained variance score is different:

$$
EV=1-\frac{\operatorname{Var}(y-\hat y)}{\operatorname{Var}(y)}
$$

**Var** = variance across evaluated rows. In our table, mean residual is zero, so EV = R² = **0.948**. Add 5 minutes to every prediction: residual spread stays the same, so EV stays **0.948**, but R² drops to **0.748**. **EV can miss a constant prediction offset.**

The familiar “total variation = explained + residual variation” decomposition needs the usual OLS-with-intercept fit conditions on the fitted data. It is not an automatic identity for every held-out prediction system.

<a id="ml-evaluation-residuals"></a>
### 14.4 · Residual and Q–Q plots

![Actual versus predicted values, residual pattern and a separate illustrative Q-Q plot](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/248-regression-diagnostics-small.png)

*The first two panels use the four-delivery table. The Q–Q panel uses 30 separate simulated residual values; four rows are too few for a useful normality check.*

| Plot / pattern | What it suggests | Check next |
|---|---|---|
| Actual versus predicted, near diagonal | Predictions track outcomes | Error size and difficult groups |
| Curved residual pattern | A missed relationship | Features, interactions or a different model |
| Funnel-shaped residual spread | Error variance changes with the prediction | Suitable transformation, variance model or robust inference |
| Residuals linked across time | Dependence remains | Lag structure and time-aware evaluation |
| Q–Q points near a straight line | Residual shape is roughly compatible with a normal distribution | Tails, outliers and sample size |
| Extreme residual | A rare event or data problem | Inspect the row; do not delete it automatically |

Normally distributed residuals are not required just to fit OLS or make a prediction. Normality supports exact small-sample classical inference under the other assumptions. Assumption details remain in [simple linear regression](#slr-assumptions).

<a id="ml-evaluation-classification"></a>
### 14.5 · Classification: one dataset, several questions

**A probability is a score for an event. A threshold turns it into a class decision.** Here “fraud” is positive (1); “legitimate” is negative (0). These supplied probabilities are dummy data.

| Transaction | Actual label | Fraud probability p | Prediction at p ≥ 0.50 |
|---|---:|---:|---|
| A | 1 | 0.90 | Fraud — TP |
| B | 0 | 0.80 | Fraud — FP |
| C | 1 | 0.70 | Fraud — TP |
| D | 0 | 0.60 | Fraud — FP |
| E | 1 | 0.55 | Fraud — TP |
| F | 0 | 0.40 | Legitimate — TN |
| G | 0 | 0.30 | Legitimate — TN |
| H | 1 | 0.20 | Legitimate — FN |
| I | 0 | 0.10 | Legitimate — TN |
| J | 0 | 0.05 | Legitimate — TN |

| Actual / predicted | Legitimate | Fraud |
|---|---:|---:|
| Legitimate | **TN = 4** | **FP = 2** |
| Fraud | **FN = 1** | **TP = 3** |

TP = true positive; TN = true negative; FP = false positive; FN = false negative. Always check which class the metric treats as positive.

| Metric | Formula | Result | Use / limitation |
|---|---|---:|---|
| Accuracy | (TP + TN) / all cases | **0.700** | Overall correctness; can hide failure on a rare class |
| Precision | TP / (TP + FP) | **0.600** | Of alerts, how many were fraud? Does not count missed fraud |
| Recall / sensitivity / TPR | TP / (TP + FN) | **0.750** | Of actual fraud, how many did we find? Does not count false alerts |
| Specificity / TNR | TN / (TN + FP) | **0.667** | How many legitimate cases were correctly cleared? |
| FPR | FP / (FP + TN) | **0.333** | Fraction of legitimate cases incorrectly alerted |
| F1 | 2TP / (2TP + FP + FN) | **0.667** | Balances precision and recall; ignores TN and does not encode business cost |
| Balanced accuracy | (TPR + TNR) / 2 | **0.708** | Gives the two actual classes equal weight |

A zero denominator makes some measures undefined. State the chosen convention rather than hiding the missing support.

Fβ gives recall more weight when β > 1 and precision more weight when 0 < β < 1:

$$
F_\beta=\frac{(1+\beta^2)PR}{\beta^2P+R}
$$

**P** = precision; **R** = recall; **β** = chosen balance. β = 1 gives F1. This balance is not automatically the same as a monetary cost ratio.

<a id="ml-evaluation-ranking"></a>
### 14.6 · ROC-AUC, PR curves and review budgets

![Confusion matrix, ROC and precision-recall curves for the ten-transaction example](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/249-confusion-roc-pr-small.png)

| Measure | What it checks | Important limit |
|---|---|---|
| ROC curve | Recall versus false-positive rate as the threshold changes | A small FPR can still create many false alerts when negatives are numerous |
| ROC-AUC | How often a random positive is ranked above a random negative; ties count half | Measures ranking, not probability calibration or the chosen operating threshold |
| PR curve | Precision versus recall across thresholds | Depends strongly on positive-class prevalence |
| Average precision (AP) | Precision summarized using increases in recall | Not automatically equal to trapezoidal PR area |
| Precision@K | Positive cases among the top K / K | K should match a real action budget |
| Recall@K | Positives among the top K / all positives | Shows how much of the target class the budget reaches |

For our data: **ROC-AUC = 0.7083; AP = 0.6917**. Among the top three scores, A and C are fraud, B is legitimate. **Precision@3 = 2/3; recall@3 = 2/4 = 0.5.**

AUC 0.5 is random-ranking performance in expectation, not proof that a particular model is random. AUC below 0.5 can also signal reversed score direction. Verify labels and score orientation first.

For random ranking, the PR reference level is positive prevalence; here it is **4/10 = 0.4**. Do not compare AP values across datasets with different prevalence as though they measured only model quality.

<a id="ml-evaluation-probabilities"></a>
### 14.7 · Log loss, Brier score and calibration

$$
\text{Binary log loss}=-\frac1n\sum_{i=1}^{n}\left[y_i\ln p_i+(1-y_i)\ln(1-p_i)\right]
$$

$$
\text{Binary Brier score}=\frac1n\sum_{i=1}^{n}(p_i-y_i)^2
$$

**n** = cases; **yᵢ** = actual label 0 or 1; **pᵢ** = positive-class probability; **ln** = natural logarithm. Lower is better. In the ten-case example: **log loss = 0.6219; Brier score = 0.2205**.

A prediction of p = 0.01 for actual fraud is punished more than p = 0.4 by log loss. Very confident wrong probabilities are costly. Implementations avoid taking a log of exact zero using defined numerical handling.

**Calibration means predicted probabilities match observed frequencies.** Among many similar cases predicted near 0.70, roughly 70% should be positive if calibration holds.

![Reliability diagram and the number of examples supporting each probability bin](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/250-calibration-reliability-small.png)

*Constructed example: five bins of 20 cases. Mean predicted probabilities are 0.1, 0.3, 0.5, 0.7, 0.9; observed fractions are 0.05, 0.15, 0.35, 0.55, 0.75. These are teaching values, not a fitted calibration experiment.*

| Calibration method | What it does | Limit |
|---|---|---|
| Platt / sigmoid scaling | Fits a sigmoid mapping from model scores to probabilities | Simple; may not fit a complex calibration shape |
| Isotonic calibration | Fits a nondecreasing mapping | Flexible; needs enough calibration examples |
| Temperature scaling | Adjusts the scale of logits before probabilities | Common for neural classifiers; one temperature cannot repair every class-specific problem |

Fit the calibrator on predictions for rows not used to fit the underlying model, or use a valid cross-validation scheme. Evaluate the result on separate data. Calibration data also must not become the final test through repeated choices.

Expected calibration error (ECE) averages absolute prediction–frequency gaps across bins, weighted by bin counts. For the constructed bins, ECE = **0.13**. Its value depends on bin choices and sample size; it can hide subgroup errors. Log loss and Brier score reflect more than calibration alone.

Reference: [scikit-learn probability calibration](https://scikit-learn.org/stable/modules/calibration.html).

<a id="ml-evaluation-class-variants"></a>
### 14.8 · Kappa, MCC, multiclass and multilabel evaluation

| Measure / setting | Meaning | Caution |
|---|---|---|
| Cohen’s kappa | Agreement beyond agreement expected from the actual/predicted class proportions | Sensitive to prevalence and the chosen chance baseline |
| Matthews correlation coefficient (MCC) | A correlation-style summary using all four binary confusion counts | Read with support and the confusion matrix; undefined cases need a convention |
| Multiclass | One correct class among more than two | Inspect the full matrix and per-class results |
| Multilabel | Several labels may be correct together | Per-label and whole-row measures answer different questions |
| Ordinal classes | Classes have an order | Confusing adjacent ranks may cost less than distant ranks |

For kappa:

$$
\kappa=\frac{p_o-p_e}{1-p_e}
$$

**pₒ** = observed agreement; **pₑ** = agreement expected from the two sets of class proportions. Here pₒ = 0.7 and pₑ = 0.5, so **κ = 0.4**.

For binary MCC:

$$
MCC=\frac{TP\times TN-FP\times FN}
{\sqrt{(TP+FP)(TP+FN)(TN+FP)(TN+FN)}}
$$

Using the same confusion counts gives **10/√600 = 0.4082**. Values range from −1 to 1 where defined; 1 means perfect agreement.

| Averaging rule | How it combines classes / labels |
|---|---|
| Macro | Compute each class’s score, then average equally |
| Weighted | Average by actual class support; common classes count more |
| Micro | Add counts across classes/labels first, then calculate |
| Samples | For multilabel data, calculate per row, then average |

For ordinary single-label multiclass classification, micro precision/recall/F1 over all classes equal accuracy. Weighted scores can hide rare-class failure. Multiclass ROC-AUC needs a stated One-vs-Rest or One-vs-One scheme and averaging rule.

For multilabel data, **Hamming loss** counts incorrect label decisions; **exact-match accuracy** requires the entire label set to be right. For ordinal data, inspect distance between ranks and suitable weighted kappa or explicit error costs.

<a id="ml-evaluation-unsupervised"></a>
### 14.9 · Clustering, anomaly and association evaluation

| Measure | Checks | Better direction / limit |
|---|---|---|
| Silhouette | Within-cluster distance versus nearest-other-cluster distance | Higher; needs suitable distances and at least two nonempty groups |
| Davies–Bouldin index | Within-cluster spread relative to separation | Lower; usual centroid geometry may not fit curved groups |
| Calinski–Harabasz index | Between-cluster versus within-cluster dispersion | Higher; can favor compact groups |
| Adjusted Rand Index (ARI) | Agreement of two group assignments, adjusted for chance | 1 is identical grouping; labels may be renamed; needs a reference grouping |
| AMI / NMI | Shared information between two group assignments | State normalization/chance adjustment and reference labels |
| GMM log likelihood / AIC / BIC | Density fit with model-complexity considerations | Log likelihood higher; AIC/BIC lower; assumptions and compared data must match |
| Stability | Whether groups remain similar across starts/samples | Stability alone does not prove the groups are useful |

Do not choose K only because one score peaks. Check sizes, unusual rows, reproducibility and what the groups mean. The full silhouette calculation is in [clustering evaluation](#ml-unsup-cluster-evaluation).

For anomaly detection, check reviewed precision, recall when labels exist, alerts per day and detection delay. A high anomaly score is not automatically a fraud probability. Unknown true anomalies make recall hard to measure.

For association rules, **support** measures how common the joint itemset is; **confidence** measures the conditional frequency of the consequent given the antecedent; **lift** compares that confidence with the consequent’s overall frequency. A high-lift rule based on very few transactions can be unreliable. Check held-out stability and usefulness, not causation.

<a id="ml-evaluation-forecast-ranking"></a>
### 14.10 · Forecasting, ranking and several outputs

| Setting | Useful measure | Main caution |
|---|---|---|
| Forecasts across horizons | MAE / RMSE separately for each horizon | An overall average can hide poor long-horizon results |
| Percentage forecast error | MAPE / sMAPE with a stated zero convention | Small actual values can dominate; sMAPE conventions differ |
| Forecast versus naive baseline | MASE | Scale absolute errors by an in-sample naive-error denominator; zero denominator needs handling |
| Many related series | WAPE, scaled scores, business-weighted scores | Large series can dominate; state weights |
| Quantile forecasts | Pinball loss | A quantile forecast answers a different question from a mean |
| Prediction intervals | Coverage and interval width | A very wide interval can cover almost everything |
| Search / recommendation ranking | Precision@K, recall@K, MAP, NDCG | Relevance labels, position bias and candidate sets matter |
| Several numeric outputs | Per-output errors and a stated aggregate | Outputs may have different units and costs |

MAP is mean average precision across queries. NDCG discounts relevant items placed lower in the ranking and compares with an ideal ranking. Neither score alone proves that users benefit.

Reference for metric definitions and edge cases: [scikit-learn metrics](https://scikit-learn.org/stable/modules/model_evaluation.html).

---

<a id="ml-uncertainty"></a>
## 15 · Uncertainty and fair model comparisons

**A prediction and a score are estimates.** Their reliability depends on the sample, data process and evaluation design.

<a id="ml-uncertainty-kinds"></a>
### 15.1 · Different kinds of uncertainty

| Question | Useful idea | What it means |
|---|---|---|
| Could another training sample give another model? | Model / epistemic uncertainty | Limited knowledge from finite data |
| Can similar inputs still have different outcomes? | Outcome / aleatoric uncertainty | Variation not explained by the available features |
| How uncertain is an estimated mean or score? | Confidence interval | A repeated-sampling procedure for an unknown quantity |
| Where might one new outcome fall? | Prediction interval | Includes new-outcome variation as well as estimation effects |
| Which parameter values are plausible under a Bayesian model? | Credible interval | A posterior probability statement under the stated prior and likelihood |

A narrow confidence interval for average delivery time does not imply a narrow range for one delivery. One order can vary much more than the estimated mean.

<a id="ml-uncertainty-compare"></a>
### 15.2 · Compare models on the same cases

Suppose both models predict the same five independent deliveries:

| Delivery | Model A absolute error | Model B absolute error | Improvement: A − B |
|---|---:|---:|---:|
| 1 | 4 | 3 | 1 |
| 2 | 3 | 2 | 1 |
| 3 | 5 | 4 | 1 |
| 4 | 2 | 2 | 0 |
| 5 | 6 | 4 | 2 |
| Mean | **4 min** | **3 min** | **1 min** |

Use the **paired differences**. Comparing two unrelated sets of errors adds variation that is not needed.

For a simple teaching calculation, the difference SD is **0.707 min**, standard error is **0.707/√5 = 0.316 min**. A paired t interval gives roughly **1 ± 2.776 × 0.316 = [0.122, 1.878] min** at 95% confidence, under its sampling assumptions. Five examples are too few for a strong practical conclusion.

The interval describes uncertainty in the **mean improvement**, not the range of improvements for individual orders. Frequentist 95% confidence refers to coverage across repeated samples, not a 95% posterior probability for a fixed unknown mean.

<a id="ml-uncertainty-bootstrap"></a>
### 15.3 · Bootstrap and paired testing

**Bootstrap resamples observed evaluation units with replacement to study sampling variation.**

| Step | What to do |
|---|---|
| 1 | Keep each row’s actual outcome and both models’ predictions together |
| 2 | Sample evaluation units with replacement |
| 3 | Recalculate the score difference |
| 4 | Repeat many times |
| 5 | Use an appropriate bootstrap interval and report the method |

For repeated customers, resample customers rather than pretending their orders are independent. For dependent time data, use a suitable block method. Row bootstrap is not automatically valid for all data.

| Comparison | Possible method | Condition to check |
|---|---|---|
| Paired numeric errors | Paired interval/test or paired bootstrap | Dependence and distribution of error differences |
| Two binary classifiers | McNemar’s test on disagreeing correctness outcomes | Independent evaluation cases; consider exact handling for small discordant counts |
| ROC-AUC on the same cases | Paired AUC method or suitable paired bootstrap | Positive/negative support and dependent observations |
| Many models / many metrics | Planned comparisons and multiplicity control | Searching many results raises false-discovery risk |

A statistically detectable change can be too small to matter. Report effect size, uncertainty, latency and cost. A non-significant result does not prove the models are identical.

<a id="ml-uncertainty-conformal"></a>
### 15.4 · Split conformal prediction

**Conformal prediction uses held-out calibration errors to build prediction sets or intervals.** Standard split conformal gives a marginal coverage guarantee when calibration and future examples are exchangeable. Informally, their order should not carry information about a distribution change.

| Step | Delivery-time process |
|---|---|
| 1 | Fit the prediction pipeline on training data |
| 2 | Keep separate calibration rows; do not train the model on them |
| 3 | Calculate calibration scores: absolute actual-minus-predicted errors |
| 4 | Choose a finite-sample corrected error quantile |
| 5 | Put that radius around each new prediction |
| 6 | On separate evaluation data, check coverage and width |

Worked calibration errors in minutes: **1, 1, 2, 2, 3, 3, 4, 5, 7**. There are **n_cal = 9** scores. For target coverage 80%, **α = 0.20**:

$$
k=\left\lceil(n_{cal}+1)(1-\alpha)\right\rceil=8,\qquad q=5
$$

$$
\text{Interval for a new prediction }\hat y:\quad [\hat y-q,\ \hat y+q]
$$

**⌈ ⌉** = round up to an integer; **k** = rank in sorted calibration errors; **q** = that ranked error; **α** = allowed marginal miscoverage. A prediction of **30 min** gives **[25, 35] min**.

![Illustrative future delivery outcomes and split-conformal intervals](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/251-conformal-prediction-intervals-small.png)

*The four future points are illustrative. One misses its interval. A four-case observed coverage is not the population coverage guarantee.*

The guarantee is across future examples overall. It does not promise 80% coverage for every feature value, every subgroup or each individual case. Time drift can break exchangeability. If the corrected rank exceeds the number of calibration scores, the standard finite-sample construction may require an unbounded interval; do not silently replace it with the largest observed error.

For varying error spread, use a suitable scaled-score or conformalized-quantile method. Classification conformal prediction returns a **set of possible labels**; ambiguous cases may receive several labels.

Reference: [Angelopoulos and Bates: conformal prediction introduction](https://arxiv.org/abs/2107.07511).

<a id="ml-uncertainty-report"></a>
### 15.5 · Report coverage and useful precision together

| Measure | Question |
|---|---|
| Interval coverage | What fraction of actual outcomes lie inside the intervals? |
| Interval width | How wide are the intervals? |
| Subgroup / horizon coverage | Are certain groups or forecast horizons poorly covered? |
| Prediction-set size | How many class labels must we keep to reach coverage? |
| Abstention coverage | What fraction of cases does the system choose to answer? |

A 0–10,000 minute interval may cover nearly everything and still be useless. A very narrow interval can look helpful but miss too often. Report both coverage and width, with sample size and assumptions.

---

<a id="ml-interpretability"></a>
## 16 · Model interpretation and explanations

**Model interpretation explains how a fitted model uses features.** It does not automatically explain what would happen if we changed the real world.

<a id="ml-interpretability-levels"></a>
### 16.1 · Global and local explanations

| Level | Question | Example |
|---|---|---|
| Global | What does the model generally use? | Distance is important across held-out deliveries |
| Local | Why this prediction? | This delivery gets a larger estimate because of distance and queue size |
| Model behavior | What would the fitted prediction do if inputs changed? | Increase the entered distance and recompute |
| Causal effect | What would really happen under an intervention? | Would adding a rider reduce waiting time? |

The last question needs causal assumptions or experimental evidence. Feature importance alone cannot answer it.

<a id="ml-interpretability-simple"></a>
### 16.2 · Coefficients and built-in feature importance

| Explanation | What it shows | Limit |
|---|---|---|
| Linear coefficient | Predicted target change per feature unit, holding other features fixed | Units, transformations, interactions and correlated features affect interpretation |
| Standardized coefficient | Change relative to the scaling convention | Not automatic proof of causal importance |
| Tree path | Feature rules used for one prediction | A nearby row can follow a different path |
| Impurity-based tree importance | Total weighted improvement credited to splits | Can favor features with many candidate splits; measured from the training fit |

An unimportant feature may be redundant with another useful feature. A small importance is not proof that the feature has no real-world relationship with the target.

<a id="ml-interpretability-permutation"></a>
### 16.3 · Permutation importance

**Permutation importance measures how much a fitted model’s score worsens when one feature is shuffled.** Shuffling breaks that feature’s link with the outcome while the model stays fixed.

Here, a Random Forest Regressor is fitted on 300 dummy deliveries and checked on 150 separate deliveries. Target time depends on distance and queue size plus noise. Held-out baseline MAE is **2.048 min**.

| Feature shuffled | Mean increase in held-out MAE | SD across 15 shuffles |
|---|---:|---:|
| Distance | **15.275 min** | 0.752 |
| Queue size | **2.056 min** | 0.188 |
| Random noise | **−0.029 min** | 0.024 |

![Held-out permutation importance from a fitted dummy delivery model](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/252-permutation-importance-small.png)

Distance matters most **to this model on this evaluation sample**. Shuffling random noise slightly improves MAE; a small negative importance can occur by chance or because the model used an unhelpful feature.

Check model quality before explaining it. Correlated features can substitute for each other, making individual importance appear small. Shuffling can also create unrealistic feature combinations. Repeat shuffles and use domain checks.

Reference: [scikit-learn permutation importance](https://scikit-learn.org/stable/modules/permutation_importance.html).

<a id="ml-interpretability-curves"></a>
### 16.4 · PDP, ICE and ALE

| Method | Process | What to watch |
|---|---|---|
| Partial Dependence Plot (PDP) | Set a feature to a chosen value across reference rows, predict, then average | Can create unrealistic combinations when features depend on each other |
| Individual Conditional Expectation (ICE) | Draw that prediction curve separately for each reference row | Shows different responses hidden by the PDP average |
| Accumulated Local Effects (ALE) | Summarize local changes within observed feature regions | Often reduces extrapolation from dependence; binning and sparse regions still matter |

![ICE curves and average PDP beside a separate constructed additive local explanation](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/253-pdp-ice-local-attribution-small.png)

*Left: actual PDP/ICE from the dummy forest. Right: a separate constructed contribution example, not SHAP values computed from that forest.*

If queue size changes the effect of distance, ICE curves can differ. A flat average PDP can hide opposite effects in different rows.

Reference: [scikit-learn PDP and ICE](https://scikit-learn.org/stable/modules/partial_dependence.html).

<a id="ml-interpretability-local"></a>
### 16.5 · SHAP, LIME and counterfactual explanations

| Method | Simple meaning | Main limit |
|---|---|---|
| SHAP | Allocates a prediction’s difference from a reference value across features | Depends on the background data, dependence assumptions, explainer and output scale |
| LIME | Fits a simple local approximation around one prediction | Neighborhood and sampling choices can change the explanation |
| Counterfactual explanation | Finds feature changes that would change the model’s decision | Changes must be possible, actionable and consistent |

An additive explanation may look like:

$$
\text{prediction}=\text{reference}+\sum_{j=1}^{p}\phi_j
$$

**p** = explained features; **φⱼ** = signed contribution for feature j on the stated output scale. Constructed example: **20 min + 8 min distance + 3 min queue − 1 min other = 30 min**. A positive contribution raises the prediction relative to that reference.

SHAP contributions may be in raw-score or log-odds units instead of probability units. Do not call a log-odds contribution “a 10% probability increase”. State the scale.

A counterfactual such as “reduce your age by five years” is not actionable. Even an actionable input change only guarantees the model’s response, not the real outcome. Check explanation stability across similar cases and reasonable reference choices.

Reference: [SHAP documentation](https://shap.readthedocs.io/en/latest/index.html).

---

<a id="ml-reliability"></a>
## 17 · Real-world reliability and monitoring

**A useful model must keep working with real inputs, changing conditions and practical limits.** A good offline average is the starting evidence.

<a id="ml-reliability-slices"></a>
### 17.1 · Error slices and subgroup checks

| Slice | What to compare |
|---|---|
| New versus returning customers | Does the model depend on customer history? |
| Region, branch or device | Different data collection or behavior? |
| Rare classes and rare combinations | Enough support to trust the score? |
| Missing-feature rows | Does the model fail where data are unavailable? |
| Low / high target values | Does the average hide large-value errors? |
| Time periods and forecast horizons | Does performance hold later and further ahead? |

Show each slice’s sample count and uncertainty. Searching many tiny slices can find chance differences. Use important planned slices and investigate new patterns before drawing conclusions.

<a id="ml-reliability-shift"></a>
### 17.2 · Data drift, concept drift and out-of-distribution inputs

| Change | Meaning | Delivery example |
|---|---|---|
| Covariate / input shift | Feature distribution P(X) changes | More long-distance orders |
| Label / prior shift | Class frequency P(Y) changes, with stable class-conditional features in the usual label-shift model | Fraud becomes more common |
| Concept drift | Outcome relationship P(Y given X) changes | The same distance now takes longer after road closures |
| Out-of-distribution (OOD) input | Input is poorly represented by the training setting | A new vehicle type or a much larger service region |
| Training–serving mismatch | Feature computation differs between training and live prediction | Different unit conversion or time-window definition |

**X** = feature vector; **Y** = target; **P** = probability distribution. These changes can overlap.

![A changed input distribution and a separate illustrative error trend](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/254-input-drift-error-monitoring-small.png)

*Both panels are constructed monitoring examples. The left shows an input change; it does not prove the error increase shown separately on the right.*

Input drift can be detected before labels arrive, but it does not prove the model has become worse. Check actual outcomes when available. A high softmax probability is not a reliable guarantee that an input is familiar.

<a id="ml-reliability-actions"></a>
### 17.3 · Monitoring, abstention and feedback

| Monitor | Response when something changes |
|---|---|
| Schema, missingness and valid ranges | Reject invalid inputs or use a defined fallback |
| Feature and prediction distributions | Investigate the source and affected population |
| MAE, recall, calibration or business outcomes | Compare with the baseline and important slices |
| Latency, memory and failure rates | Check the full serving system |
| Prediction-interval coverage | Investigate loss of coverage and distribution changes |
| Label delay and coverage | Avoid calling unknown outcomes correct or negative |

**Abstention means choosing not to make an automatic decision for some cases.** Route uncertain or unfamiliar cases to a person or safe fallback. Report both the fraction answered and the error on answered cases. High accuracy on a tiny accepted subset is not complete performance.

A human-review process can create a feedback loop: only alerted cases are labelled, then the next model learns from those labels. Track how outcomes were selected and look for missed cases outside the alert stream.

<a id="ml-reliability-fairness"></a>
### 17.4 · Fairness, privacy and robustness

| Topic | Check |
|---|---|
| Fairness | Compare relevant group error rates, access and impact with enough support |
| Demographic parity | Do groups receive positive decisions at similar rates? |
| Equal opportunity | Do actual positives receive similar true-positive rates across groups? |
| Equalized odds | Are both true- and false-positive rates similar across groups? |
| Calibration by group | Do stated probabilities match frequencies within each group? |
| Privacy | Collect necessary data, limit access and check exposure through outputs |
| Robustness | Test missing fields, realistic noise, rare valid cases and plausible input changes |

Fairness measures ask different questions and can conflict. Removing a sensitive column does not remove all proxy information. Choose checks for the decision and affected people; one score is not a complete fairness claim.

Useful reliability records: data/target versions, training code, evaluation evidence, limitations, intended use and rollback/fallback instructions. Prediction quality, fairness and privacy each need their own evidence.

<a id="ml-reliability-online"></a>
### 17.5 · Offline-to-online evaluation

| Stage | What it adds | Limit |
|---|---|---|
| Offline holdout | Compare on past unseen examples | May miss feedback from real use |
| Shadow mode | Run predictions without changing decisions | Does not show the effect of acting on predictions |
| Limited rollout / canary | Expose a small part of traffic | Monitor harm, errors and system limits |
| Randomized A/B test | Compare real outcomes under two decision systems | Needs suitable randomization, duration and interference checks |
| Monitor and rollback | Keep checking after release | Requires delayed labels and a working fallback |

A recommendation can change what users see and therefore change the next dataset. A better offline ranking score does not automatically mean a better real-world outcome.

---

<a id="ml-related-advanced"></a>
## 18 · Related learning settings, forecasting and advanced topics

**A learning setting describes how data, labels or tasks become available.** It can combine with supervised or unsupervised learning. A method may belong to more than one setting.

<a id="ml-related-settings"></a>
### 18.1 · Batch, online and active learning

| Setting | Simple process | Main check |
|---|---|---|
| Batch / offline learning | Fit from a collected dataset; update in later training runs | Training cost and how quickly the data change |
| Online / incremental learning | Update the model as new labelled batches arrive | Changing scale, label delay and update stability |
| Active learning | Choose which unlabelled examples should be labelled next | Labelling budget, sample bias and difficult/noisy cases |
| Weak supervision | Combine imperfect rules or sources into training signals | Sources may share errors and are not true labels |
| Inductive learning | Learn a rule that can predict for new examples | Check genuinely unseen cases |
| Transductive learning | Use a fixed set of unlabelled cases while learning predictions for that set | State that these unlabelled cases were available during training |

For online prediction, **predict first → observe the outcome later → score that earlier prediction → update**. Scoring a row after training on its answer is not an honest stream evaluation. This predict-then-update approach is often called prequential evaluation.

Active learning steps: fit with available labels → score unlabelled candidates → choose informative and diverse cases → obtain labels → refit → check on a separate representative evaluation set. Uncertainty sampling alone can keep selecting ambiguous or wrongly labelled cases.

<a id="ml-related-transfer"></a>
### 18.2 · Transfer, multi-task, few-shot and meta-learning

| Method | What is shared | Example / caution |
|---|---|---|
| Transfer learning | Knowledge from a source task/domain | Reuse an image representation; check negative transfer |
| Feature extraction | Keep a pretrained representation fixed | Train only a new task model/head |
| Fine-tuning | Update some or all pretrained parameters | Small data can overfit or damage useful earlier features |
| Domain adaptation | Adjust from source to target data | Target distribution and allowed labels matter |
| Multi-task learning | A shared representation across related tasks | Jointly predict delivery time and delay risk; tasks can conflict |
| Few-shot learning | Learn or adapt using very few labelled examples | Separate the new classes/tasks from training during evaluation |
| Zero-shot learning | Predict a task/class without task-specific labelled examples in the stated setup | Does not mean the model learned with no prior data |
| Meta-learning | Learn across tasks to adapt more quickly to a new task | Train/test tasks must be suitably separated |

MAML learns starting parameters that can adapt to a new task with a few gradient steps. It trains across tasks, not just one fixed task. See the [MAML paper](https://arxiv.org/abs/1703.03400).

<a id="ml-related-continual-federated"></a>
### 18.3 · Continual and federated learning

**Continual learning updates across changing tasks or data while trying to retain earlier knowledge. Catastrophic forgetting is loss of earlier performance after learning new data.**

| Continual method | Idea | Limit |
|---|---|---|
| Memory replay | Mix selected old examples with new data | Memory, privacy and sample-selection cost |
| Elastic Weight Consolidation (EWC) | Penalize changes to parameters estimated important for earlier tasks | Importance estimates and task compatibility matter |
| Separate modules / adapters | Keep some task-specific parameters | More storage and task-routing decisions |

Check both new-task performance and retained old-task performance. Updating a score only on recent data can hide forgetting.

**Federated learning trains across data owners without pooling all raw training records centrally.** In a basic FedAvg round: send a global model → clients train locally → aggregate parameter updates, often weighted by local sample counts → repeat.

Different client populations, missing clients and communication cost can affect the result. Updates can still reveal information; federated learning alone is not a privacy guarantee. See the [FedAvg paper](https://arxiv.org/abs/1602.05629).

Differential privacy limits how much the released result can depend on one protected unit’s data, under a stated mechanism and privacy budget. **ε** controls one part of that budget; smaller ε usually means stronger protection at a possible accuracy cost. State whether the unit is a row, person or client, the extra probability term **δ** allowed by the privacy bound, and how repeated releases are accounted for. Secure aggregation hides individual client updates from the aggregator under its protocol assumptions; it solves a different privacy problem. Reference: [Dwork and Roth: differential privacy](https://www.cis.upenn.edu/~aaroth/Papers/privacybook.pdf).

<a id="ml-forecast-workflow"></a>
### 18.4 · Forecasting and temporal ML

**Forecasting predicts future values. Temporal ML is broader: it learns from data where order and time relationships matter.** Examples include next-day sales, failure detection from sensor history and remaining delivery time.

| Define first | Example |
|---|---|
| Target | Orders per store per day |
| Granularity | One row per store-day |
| Cutoff | End of today |
| Horizon | Tomorrow or the next seven days |
| Lead time | How early the business needs the answer |
| Available future information | Calendar and confirmed promotions, not future actual sales |

![Seasonal-naive forecast copies the value from the same position in the previous week](../images/curriculum/03-Artificial-Intelligence/01-Machine-Learning/255-forecast-seasonal-baseline-small.png)

**Start with baselines**

| Baseline | Forecast | Suitable pattern |
|---|---|---|
| Naive | Last observed value | Recent level matters |
| Seasonal naive | Same period last season/week | Repeating seasonality |
| Drift | Extend average historical change | A simple continuing trend |

In the chart, day 15 uses day 8’s **22 orders** for a 7-day seasonal-naive forecast. It does not use the still-unknown day 15 actual value.

**Build and evaluate in time order**

| Step | Process |
|---|---|
| 1 | Define target, horizon, cutoff and business cost |
| 2 | Check trend, seasonality, missing periods and changing definitions |
| 3 | Build lag, rolling and known-future features using only available information |
| 4 | Fit a naive baseline and a suitable model |
| 5 | Backtest across several historical cutoffs |
| 6 | Report errors by horizon, series and important time periods |
| 7 | Check interval coverage and width; monitor later outcomes |

A tree model can predict tomorrow’s demand from lags, earlier rolling summaries and known calendar features. ARIMA/SARIMA, exponential smoothing and suitable regression or neural models address different time patterns. Match the method to the data; a more complex model is not automatically better.

<a id="ml-forecast-strategies"></a>
### 18.5 · Multi-step, grouped and irregular forecasts

| Strategy | How it predicts several steps | Trade-off |
|---|---|---|
| Recursive | Predict one step; feed that prediction into later steps | One model, but errors can build up |
| Direct | Fit a model for each horizon | Avoids recursive feedback; needs more fits |
| Multi-output | Predict several horizons together | Can share information; model/output design matters |
| Global model | Train one model across related series | Shares data; series differences and scale matter |
| Local model | Fit separately for each series | Flexible per series; weak when each has little data |

For product → store → region totals, **hierarchical reconciliation** adjusts forecasts so levels add up consistently. It is not just adding unrelated forecasts after the fact; reconciliation can use the error structure and chosen constraints.

Intermittent demand contains many zeros and occasional demand. Zero-heavy series need suitable baselines and metrics; MAPE is a poor default. Irregular timestamps need duration-aware features or a clear resampling rule. For all cases, distinguish an unrecorded observation from a real zero.

Detailed time-series analysis remains in the [time-series chapter](../02-Statistics-and-Data/05-Time-Series/Time-Series.md); this section covers its ML workflow connection.

<a id="ml-advanced-graph"></a>
### 18.6 · Graph learning and structured data

**A graph represents entities as nodes and relationships as edges.** Examples: customers linked by transactions, papers linked by citations, products linked by co-purchases.

| Method / concept | Simple meaning |
|---|---|
| Graph embeddings | Represent nodes or relationships as vectors |
| Graph Convolutional Network (GCN) | Combine transformed neighboring-node information using a graph rule |
| Graph Attention Network (GAT) | Learn weights for neighboring messages |
| GraphSAGE | Sample neighbors and learn an aggregation function |
| Node classification | Predict a node label |
| Link prediction | Predict whether a relationship exists or will occur |
| Graph classification | Predict a label for a whole graph |
| Knowledge graph | Typed entities and typed relationships |

A message-passing step: take neighbors’ features → transform/combine them → update the node representation → predict. Several layers collect information from wider neighborhoods.

For an original example of neighborhood aggregation, see the [GraphSAGE paper](https://arxiv.org/abs/1706.02216).

For future link prediction, train only with edges known by the cutoff. Sample negative edges carefully; “not observed” is not always “truly impossible”. Randomly splitting edges can leak future structure or information about held-out entities.

<a id="ml-advanced-causal"></a>
### 18.7 · Prediction, causal inference and decision-making

**Prediction asks what outcome is likely. Causal inference asks what would change if we intervened.** A feature can predict an outcome without causing it.

| Concept | Simple meaning | Main check |
|---|---|---|
| Confounder | A shared cause of treatment and outcome | What variables affect both? |
| Mediator | A variable on the treatment-to-outcome pathway | Do we want the total effect or a direct effect? |
| Collider | A shared effect of two variables | Conditioning on it can create a misleading association |
| Randomized experiment | Assign treatment randomly | Randomization unit, interference and compliance |
| Matching / propensity weighting | Adjust measured treatment-group differences | No unmeasured confounding and sufficient treatment overlap |
| Difference-in-differences | Compare changes in treated and comparison groups | Parallel-trend and design assumptions |
| Uplift / treatment-effect modeling | Estimate how action changes the outcome | Evaluate treatment effects, not only observed-outcome accuracy |

A hospital-risk prediction does not tell us the benefit of giving a treatment. Treatment may be more common among high-risk patients, making naive comparisons misleading.

Decision systems add actions, costs and constraints. Contextual bandits learn which action works while balancing exploration and exploitation. Off-policy evaluation estimates a new policy using logged decisions; support/overlap and logging probabilities matter. Constraint programming and operations research can allocate resources using forecasts while respecting limits. Simulation can test a decision process, but a wrong simulator can give false confidence.

<a id="ml-advanced-other-models"></a>
### 18.8 · Other important model settings and mathematical ideas

| Topic | What it adds | Use / limit |
|---|---|---|
| Generalized Linear Models (GLMs) | A response distribution and link connect features to a conditional mean | Logistic and Poisson models are examples; check distribution/link assumptions |
| Generalized Additive Models (GAMs) | Add learned smooth feature effects | More flexible than a straight-line effect; interactions need explicit handling |
| Kernel Ridge Regression | Ridge with a kernel representation | Nonlinear fits; kernel and regularization choices, memory cost |
| Partial Least Squares (PLS) | Learn components using feature–target relationships | Useful with correlated features; extraction is supervised and must stay inside folds |
| Survival analysis | Model time until an event, including censoring | A customer not yet churned is not a proven permanent non-churner |
| Cox model / survival forests | Model hazards or survival patterns | Check method assumptions; use survival-aware metrics and censoring handling |
| Density estimation / KDE | Estimate how values are distributed | Bandwidth and dimension matter; density is not a class probability |
| Covariance estimation | Estimate feature variation and dependence | Shrinkage can help unstable estimates; robust estimates need suitable assumptions |
| Robust learning | Reduce sensitivity to certain unusual/noisy cases | Robustness to one contamination type is not protection from every shift |
| Bayesian learning | Combine a prior with data through a likelihood | Posterior conclusions depend on the model and prior |
| Empirical risk minimization | Minimize observed training loss | Training success alone does not prove generalization |
| Capacity / VC dimension | Describe how flexible a model class can be | Capacity, sample size, noise and assumptions together affect learnability |
| No Free Lunch idea | No method is best over every possible problem without assumptions | Use problem structure and fair validation rather than universal rankings |

**Likelihood, MLE and MAP**

A probability model gives probabilities or densities for data. **Likelihood** views the observed data as fixed and compares parameter values. **Maximum Likelihood Estimation (MLE)** chooses parameters with the largest likelihood. **Maximum A Posteriori (MAP)** chooses the largest posterior density after including a prior. Bayesian prediction can average over parameter uncertainty instead of using one fitted value.

Under suitable models, an L2 penalty corresponds to a Gaussian coefficient prior and an L1 penalty to a Laplace prior. The scaling of the loss and penalty matters. This connection explains a regularizer; it does not prove that the chosen prior or penalty is right for the data.

**Survival example:** a subscription has been active for 90 days when observation ends. We know time-to-churn is **more than 90 days**, not exactly 90 and not infinity. That is right censoring. Ordinary regression on 90 as the event time would misstate the target. Check censoring assumptions, discrimination and time-dependent calibration.

<a id="ml-advanced-automl-quantum"></a>
### 18.9 · AutoML, quantum ML and research replication

| Track | Main idea | Useful caution |
|---|---|---|
| AutoML | Search preprocessing, models and settings under a budget | Protect validation and test data; include serving cost |
| Neural Architecture Search (NAS) | Search network structures | Search cost and fair resource comparisons matter |
| Auto-sklearn, TPOT, H2O AutoML | Examples of AutoML tool families | Check the supported tasks and chosen evaluation design |
| Quantum ML | Use quantum models or procedures for learning tasks | Compare with strong classical baselines and include real hardware/simulation limits |
| Quantum neural networks | Train parameterized quantum circuits with a learning objective | Optimization, noise, data encoding and scale are major concerns |

Basic quantum terms: a **qubit** is a quantum information unit; **gates** change its state; **measurement** produces a classical outcome; a **circuit** is a sequence of gates and measurements. These concepts do not by themselves establish a practical ML advantage.

**Replication means checking whether a reported result can be obtained again under its stated setup.**

For any research result: define the claim → reproduce the data split → match preprocessing and compute budget → reproduce the baseline → change one component → repeat across suitable seeds/samples → report uncertainty and failures.

An **ablation** removes or changes one component to test its contribution. Benchmark comparisons are weak when datasets, splits, extra training data or resource budgets differ. A paper result is evidence under its stated setup, not a promise for every dataset.

<a id="ml-chapter-reading-map"></a>
### 18.10 · Use this chapter for learning and revision

| Need | Go to |
|---|---|
| Understand a learning type or algorithm’s worked process | [Section 04](#ml-04) |
| Build a complete ML experiment | [Section 05](#ml-workflow) |
| Clean and represent data | [Section 06](#ml-data-preparation) |
| Choose and apply scaling | [Section 07](#ml-feature-scaling) |
| Diagnose fit and complexity | [Section 08](#ml-generalization) |
| Understand training and optimization | [Section 09](#ml-training) |
| Design honest validation | [Section 10](#ml-validation) |
| Prevent leakage | [Section 11](#ml-leakage-pipelines) |
| Compare settings | [Section 12](#ml-tuning) |
| Handle imbalance and action costs | [Section 13](#ml-imbalance) |
| Choose and interpret a metric | [Section 14](#ml-evaluation) |
| Quantify uncertainty | [Section 15](#ml-uncertainty) |
| Explain predictions | [Section 16](#ml-interpretability) |
| Check real-world reliability | [Section 17](#ml-reliability) |
| Connect to other settings and specializations | [Section 18](#ml-related-advanced) |
