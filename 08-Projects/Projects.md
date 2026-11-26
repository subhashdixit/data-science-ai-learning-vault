# Projects

*Last updated: 27 November 2026 · Simple explanations, editable processes and detailed topic notes.*

**Contents**

- [01 · Start here](#projects-start)
- [02 · Follow one complete process](#projects-worked-process)
- [03 · Make a project decision easy to review](#practice-make-a-project-decision-easy-to-review)
- [04 · How to choose a project by level and objective](#how-to-choose-a-project-by-level-and-objective)
- [05 · From project brief to reproducible deliverable and review](#from-project-brief-to-reproducible-deliverable-and-review)
- [06 · Beginner Projects](#beginner-projects)
    - [6.1 · EDA Projects](#eda-projects)
    - [6.2 · Regression Projects](#regression-projects)
    - [6.3 · Classification Projects](#classification-projects)
    - [6.4 · Data Visualization Projects](#data-visualization-projects)
- [07 · Intermediate Projects](#intermediate-projects)
    - [7.1 · End to End ML Projects](#end-to-end-ml-projects)
    - [7.2 · NLP Projects](#nlp-projects)
    - [7.3 · Computer Vision Projects](#computer-vision-projects)
    - [7.4 · Time Series Projects](#time-series-projects)
    - [7.5 · Recommendation Systems](#recommendation-systems)
- [08 · Advanced Projects](#advanced-projects)
    - [8.1 · Deep Learning Projects](#deep-learning-projects)
    - [8.2 · LLM Applications](#llm-applications)
    - [8.3 · RAG Systems](#rag-systems)
    - [8.4 · Multi Modal Projects](#multi-modal-projects)
    - [8.5 · Production Grade Systems](#production-grade-systems)
- [09 · Kaggle Competitions](#kaggle-competitions)
    - [9.1 · Completed Competitions](#completed-competitions)
    - [9.2 · Ongoing Competitions](#ongoing-competitions)
    - [9.3 · Competition Strategies](#competition-strategies)
- [10 · Portfolio Capstones](#portfolio-capstones)
    - [10.1 · Product Retention and Experiment Readout](#product-retention-and-experiment-readout)
        - [10.1.1 · SQL Mart Metric Definitions and Decision Memo](#sql-mart-metric-definitions-and-decision-memo)
    - [10.2 · Fraud Detection with Delayed Labels](#fraud-detection-with-delayed-labels)
        - [10.2.1 · Time Split Review Capacity and Monitoring](#time-split-review-capacity-and-monitoring)
    - [10.3 · Retail Demand Forecasting](#retail-demand-forecasting)
        - [10.3.1 · Seasonal Baseline Backtests and Inventory Tradeoffs](#seasonal-baseline-backtests-and-inventory-tradeoffs)
    - [10.4 · Search and Recommendations](#search-and-recommendations)
        - [10.4.1 · Candidate Retrieval Ranking and Offline Evaluation](#candidate-retrieval-ranking-and-offline-evaluation)
    - [10.5 · Grounded Document Assistant](#grounded-document-assistant)
        - [10.5.1 · Ingestion Labeled Evaluation Citations and Abstention](#ingestion-labeled-evaluation-citations-and-abstention)
    - [10.6 · Production ML Service](#production-ml-service)
        - [10.6.1 · Reproducible Training Canary Rollout and Rollback](#reproducible-training-canary-rollout-and-rollback)
- [11 · Project Review Criteria](#project-review-criteria)
    - [11.1 · Problem Framing Dataset License and Reproducible Setup](#problem-framing-dataset-license-and-reproducible-setup)
    - [11.2 · Baseline Validation Error Analysis and Tradeoffs](#baseline-validation-error-analysis-and-tradeoffs)
    - [11.3 · Demo or Deployment Cost and Operational Plan](#demo-or-deployment-cost-and-operational-plan)
    - [11.4 · Architecture Decision Record](#architecture-decision-record)
- [12 · Write an acceptance test before adding complexity](#practical-case)

<a id="projects-start"></a>
## 01 · Start here

**A project shows how a method solves a defined problem, including where it fails.** A fitted model or attractive dashboard alone is not a complete result.

| Project field | State it before building |
|---|---|
| Decision | Who uses the result and what action changes? |
| Unit and target | One row represents what; what is predicted/measured? |
| Available information | What was known at the decision time? |
| Baseline | What simple rule/model must the project improve? |
| Validation | Which time periods, groups or unseen cases are held out? |
| Success measure | Task quality plus relevant time/cost/error constraints |
| Deliverable | Reproducible analysis, application or operating pipeline |
| Limits | Failure cases, uncertainty and data limitations |

![A project moves from a clear problem through a baseline to tested outcomes](../images/curriculum/08-Projects/001-project-deliverables.png)

Use public or deliberately created dummy data with clear provenance. Keep private information out of examples. The project ideas below are learning plans, not claims that they have already been completed.


<a id="projects-worked-process"></a>
## 02 · Follow one complete process

**A metric can change the selected model.** Two dummy candidates make the following absolute errors on the same four held-out deliveries.

![A candidate with one large error can win on MAE and lose on RMSE](../images/curriculum/08-Projects/002-project-metric-tradeoff.png)

| Candidate | Absolute errors | MAE | RMSE | Decision |
|---|---|---:|---:|---|
| A | 1,1,1,9 | 3 | 4.583 | Lower average absolute error |
| B | 4,4,4,4 | 4 | 4 | Lower squared-error penalty |

MAE = mean absolute error; RMSE = square root of mean squared error. These are constructed predictions, not evidence that a named algorithm is better. Choose a metric from the real cost of errors before model selection.

| Algorithm/topic | Real-world project | Process and deliverable |
|---|---|---|
| Linear regression / regularized models | Estimate rent | Define units → train-only encoding/scaling → compare baseline/regularization → interpret coefficients and residuals |
| Decision tree / random forest / boosting | Predict delivery delay | Time split → fit baseline and trees → choose threshold using validation costs → inspect errors by route |
| SVR / nearest neighbors | Estimate service duration | Scale within folds → tune kernel/neighborhood → compare unseen-case error and latency |
| Clustering | Explore shopper segments | Define comparable behavior → scale → compare cluster counts/distances → check stability and useful differences |
| Anomaly detection | Prioritize unusual transactions | Define review budget → score held-out cases → inspect precision among top alerts and missed events |
| Association rules | Study basket combinations | Define basket/time window → count support → inspect confidence/lift and small-count uncertainty |
| PCA / reduction | Compress sensor features | Fit training-only reduction → measure reconstruction and downstream quality → compare retained dimensions |
| Time-series forecasting | Forecast weekly demand | Seasonal baseline → rolling origins → horizon-wise error → stockout/uncertainty checks |
| NLP classification | Route support tickets | Group/time split → TF-IDF baseline → compare encoder → inspect confusion and rare classes |
| Computer vision / transfer learning | Detect damaged packages | Separate related images → train head/fine-tune → inspect lighting/device failures |
| RAG | Answer from a policy collection | Version documents → measure retrieval → verify citations, refusals and permission boundaries |
| Agents | Complete a bounded research task | Allowed tools → state transitions → failure/retry tests → evidence-backed result |
| Recommendations | Rank useful learning resources | Candidate retrieval → ranking → offline relevance → suitable online outcome design |
| Product / causal analysis | Measure a retention intervention | Define cohort/outcome → randomized design if feasible → effect interval and guardrails |
| MLOps capstone | Release and monitor a predictor | Version full pipeline → canary → label-aware monitoring → demonstrate rollback |

For every project keep a small error-analysis table: failed case, likely reason, proposed change and evidence after the change. Do not tune repeatedly against the final test set or a public leaderboard and still call it an untouched test.


<a id="practice-make-a-project-decision-easy-to-review"></a>
## 03 · Make a project decision easy to review

A portfolio project is an experiment with a receipt. A reader should be able to recover how you reached your conclusion.


**State the decision** → **Validate** → **Deliver**

For a demand project, compare seasonal naive and a candidate at the same cutoffs. Include an example where the more accurate model did worse at the inventory decision because underprediction was costly.


| Situation | What to try |
| --- | --- |
| Time or data is limited | Finish one useful baseline and a clear error analysis. |
| Model quality improves modestly | Test whether the gain changes a real decision. |
| Demo may fail live | Include a fallback and traceable outputs. |


<a id="how-to-choose-a-project-by-level-and-objective"></a>
## 04 · How to choose a project by level and objective

![Choose a project by the decision you want to understand and the evidence you can access. Start with an analysis you can finish and explain. Add a model or an operational constraint once the baseline is clear.](../images/curriculum/06-Projects/003-how-to-choose-a-project-by-level-and-objective.png)

Choose a project by the decision you want to understand and the evidence you can access. Start with an analysis you can finish and explain. Add a model or an operational constraint once the baseline is clear.


<a id="from-project-brief-to-reproducible-deliverable-and-review"></a>
## 05 · From project brief to reproducible deliverable and review

![Define a question, data permission, validation design, baseline, and deliverable. Record enough setup to reproduce results. End with a short memo of findings, limitations, and the next decision.](../images/curriculum/06-Projects/004-from-project-brief-to-reproducible-deliverable-and-review.png)

Define a question, data permission, validation design, baseline, and deliverable. Record enough setup to reproduce results. End with a short memo of findings, limitations, and the next decision.

**Worked process — A project comparison follows the same frozen examples end to end**

![A project comparison follows the same frozen examples end to end. Three outcomes=(10,20,30); baseline predictions=(12,18,33); candidate=(11,19,31). Baseline absolute errors=(2,2,3), MAE=7/3. Candidate errors=(1,1,1), MAE=1. This sample improves MAE from 2.333333 to 1. Record latency, uncertainty, and failures before choosing a release.](../images/curriculum/06-Projects/046-from-project-brief-to-reproducible-deliverable-and-review-worked-calculation.png)

Three outcomes=[10,20,30]; baseline predictions=[12,18,33]; candidate=[11,19,31].

Freeze the split and input availability, run both pipelines, compare their errors on the same rows, and inspect which costs or slices changed.

Baseline absolute errors=[2,2,3], MAE=7/3. Candidate errors=[1,1,1], MAE=1.

This sample improves MAE from 2.333333 to 1. Record latency, uncertainty, and failures before choosing a release.

**When this helps.** Make the report reproducible from a data version, pipeline version, prediction file, and evaluation definition.

**Check before applying.** Three rows demonstrate calculation, not sufficient evidence of generalization. A project should state how much evaluation data supports its decision.


<a id="beginner-projects"></a>
## 06 · Beginner Projects

Take one public or synthetic dataset with a clear question. Produce a small set of well-labeled charts or a simple predictive comparison. Scope success to a decision you can communicate.


<a id="eda-projects"></a>
### 6.1 · EDA Projects

![Audit a table for duplicate IDs, mixed units, missingness, and anomalies. Explain which rows are usable and which need investigation. A distribution plot is valuable when it changes an analysis choice.](../images/curriculum/06-Projects/007-eda-projects.png)

Audit a table for duplicate IDs, mixed units, missingness, and anomalies. Explain which rows are usable and which need investigation. A distribution plot is valuable when it changes an analysis choice.


<a id="regression-projects"></a>
### 6.2 · Regression Projects

![Predict numeric rent or demand and compare with a constant or seasonal baseline on realistic holdouts. Report absolute error and a meaningful slice. Avoid comparing models using different feature timing.](../images/curriculum/06-Projects/008-regression-projects.png)

Predict numeric rent or demand and compare with a constant or seasonal baseline on realistic holdouts. Report absolute error and a meaningful slice. Avoid comparing models using different feature timing.


<a id="classification-projects"></a>
### 6.3 · Classification Projects

![Predict whether a listing remains active, define when labels mature, and compare precision and recall at a review capacity. Accuracy alone can hide the outcome of interest.](../images/curriculum/06-Projects/009-classification-projects.png)

Predict whether a listing remains active, define when labels mature, and compare precision and recall at a review capacity. Accuracy alone can hide the outcome of interest.


<a id="data-visualization-projects"></a>
### 6.4 · Data Visualization Projects

![Design a view for one audience and decision, such as a time-series summary of listing volume. Label units, show uncertainty where relevant, and include a counterexample to avoid overclaiming.](../images/curriculum/06-Projects/010-data-visualization-projects.png)

Design a view for one audience and decision, such as a time-series summary of listing volume. Label units, show uncertainty where relevant, and include a counterexample to avoid overclaiming.


<a id="intermediate-projects"></a>
## 07 · Intermediate Projects

Add a workflow challenge such as split-safe preprocessing, temporal validation, subgroup errors, or serving. Keep the baseline and clear deliverable from the beginner project.


<a id="end-to-end-ml-projects"></a>
### 7.1 · End to End ML Projects

![Package raw data validation, a fitted pipeline, evaluation, and repeatable predictions. Test one known input across training and serving so the deliverable includes more than a reported score.](../images/curriculum/06-Projects/012-end-to-end-ml-projects.png)

Package raw data validation, a fitted pipeline, evaluation, and repeatable predictions. Test one known input across training and serving so the deliverable includes more than a reported score.


<a id="nlp-projects"></a>
### 7.2 · NLP Projects

![Classify or retrieve public text with a simple token-based baseline. Use document or author splits to avoid near duplicates. Review short, ambiguous, and domain-specific failures.](../images/curriculum/06-Projects/013-nlp-projects.png)

Classify or retrieve public text with a simple token-based baseline. Use document or author splits to avoid near duplicates. Review short, ambiguous, and domain-specific failures.


<a id="computer-vision-projects"></a>
### 7.3 · Computer Vision Projects

![Start with labeled images and record grouping, image dimensions, transformations, and evaluation thresholds. Split by scene or source when near-duplicate frames could leak.](../images/curriculum/06-Projects/014-computer-vision-projects.png)

Start with labeled images and record grouping, image dimensions, transformations, and evaluation thresholds. Split by scene or source when near-duplicate frames could leak.


<a id="time-series-projects"></a>
### 7.4 · Time Series Projects

![Forecast a future period using data available at each cutoff. Compare a seasonal baseline using rolling backtests and report error by horizon. Explain the effect of trends, stockouts, or missing data.](../images/curriculum/06-Projects/015-time-series-projects.png)

Forecast a future period using data available at each cutoff. Compare a seasonal baseline using rolling backtests and report error by horizon. Explain the effect of trends, stockouts, or missing data.


<a id="recommendation-systems"></a>
### 7.5 · Recommendation Systems

![Recommend items from historical interactions and compare with a popularity baseline. Hold out later behavior and test cold start. Report metric at K with coverage so the system cannot succeed by showing only common items.](../images/curriculum/06-Projects/016-recommendation-systems.png)

Recommend items from historical interactions and compare with a popularity baseline. Hold out later behavior and test cold start. Report metric at K with coverage so the system cannot succeed by showing only common items.


<a id="advanced-projects"></a>
## 08 · Advanced Projects

Add one realistic constraint such as data freshness, rights, label delay, latency, or evidence quality. Make the constraint part of the validation rather than a paragraph at the end.


<a id="deep-learning-projects"></a>
### 8.1 · Deep Learning Projects

![Train a modest network with documented shapes, loss, and optimization. Compare with a simpler baseline and inspect high-loss examples. More layers are worthwhile only if they solve a measured problem.](../images/curriculum/06-Projects/018-deep-learning-projects.png)

Train a modest network with documented shapes, loss, and optimization. Compare with a simpler baseline and inspect high-loss examples. More layers are worthwhile only if they solve a measured problem.


<a id="llm-applications"></a>
### 8.2 · LLM Applications

![Choose a bounded task and define answer shape, failure conditions, and a useful fallback. Compare a simple prompt with the proposed workflow on reviewed examples.](../images/curriculum/06-Projects/019-llm-applications.png)

Choose a bounded task and define answer shape, failure conditions, and a useful fallback. Compare a simple prompt with the proposed workflow on reviewed examples.


<a id="rag-systems"></a>
### 8.3 · RAG Systems

![Build a source-to-answer flow with chunk IDs, evidence annotations, and unanswerable cases. Evaluate retrieval independently of answer quality so you can locate a failure.](../images/curriculum/06-Projects/020-rag-systems.png)

Build a source-to-answer flow with chunk IDs, evidence annotations, and unanswerable cases. Evaluate retrieval independently of answer quality so you can locate a failure.


<a id="multi-modal-projects"></a>
### 8.4 · Multi Modal Projects

![Combine two modalities only when each contributes evidence, such as document text and layout. Compare unimodal and combined baselines, and test cases where one input is missing.](../images/curriculum/06-Projects/021-multi-modal-projects.png)

Combine two modalities only when each contributes evidence, such as document text and layout. Compare unimodal and combined baselines, and test cases where one input is missing.


<a id="production-grade-systems"></a>
### 8.5 · Production Grade Systems

![Version a serving artifact, test the contract, set latency and quality targets, and describe rollback. Simulate one incident and demonstrate how the recorded evidence identifies it.](../images/curriculum/06-Projects/022-production-grade-systems.png)

Version a serving artifact, test the contract, set latency and quality targets, and describe rollback. Simulate one incident and demonstrate how the recorded evidence identifies it.


<a id="kaggle-competitions"></a>
## 09 · Kaggle Competitions

Treat a competition as a way to practice split design, baselines, and disciplined iteration. The leaderboard estimates performance on its particular samples, so reuse a local validation protocol.


<a id="completed-competitions"></a>
### 9.1 · Completed Competitions

![Reproduce a baseline and study one solution idea. Document the score under your own split and distinguish what you verified from what the original author reported.](../images/curriculum/06-Projects/024-completed-competitions.png)

Reproduce a baseline and study one solution idea. Document the score under your own split and distinguish what you verified from what the original author reported.


<a id="ongoing-competitions"></a>
### 9.2 · Ongoing Competitions

![Plan submission budgets and record experiment details. Frequent leaderboard checks can leak selection feedback, so reserve a local holdout and use competition rules carefully.](../images/curriculum/06-Projects/025-ongoing-competitions.png)

Plan submission budgets and record experiment details. Frequent leaderboard checks can leak selection feedback, so reserve a local holdout and use competition rules carefully.


<a id="competition-strategies"></a>
### 9.3 · Competition Strategies

![Choose a target-aligned split, establish a baseline, and iterate on hypotheses. Try ensembling only when models contribute different errors and the gain holds on local validation.](../images/curriculum/06-Projects/026-competition-strategies.png)

Choose a target-aligned split, establish a baseline, and iterate on hypotheses. Try ensembling only when models contribute different errors and the gain holds on local validation.


<a id="portfolio-capstones"></a>
## 10 · Portfolio Capstones

A capstone should read as a decision story: intended use, evidence, alternatives, measurement, failure, and what you would change. Include repeatable artifacts and a concise memo.


<a id="product-retention-and-experiment-readout"></a>
### 10.1 · Product Retention and Experiment Readout

![Define a cohort and retention window, check exposure and denominator stability, and estimate the effect of one intervention. Report guardrails and whether evidence supports rollout.](../images/curriculum/06-Projects/028-product-retention-and-experiment-readout.png)

Define a cohort and retention window, check exposure and denominator stability, and estimate the effect of one intervention. Report guardrails and whether evidence supports rollout.


<a id="sql-mart-metric-definitions-and-decision-memo"></a>
#### 10.1.1 · SQL Mart Metric Definitions and Decision Memo

![Create a mart with one row per cohort and time period. Document joins, event rules, and missingness. Write a memo that connects the metric to an action and states uncertainty.](../images/curriculum/06-Projects/029-sql-mart-metric-definitions-and-decision-memo.png)

Create a mart with one row per cohort and time period. Document joins, event rules, and missingness. Write a memo that connects the metric to an action and states uncertainty.


<a id="fraud-detection-with-delayed-labels"></a>
### 10.2 · Fraud Detection with Delayed Labels

![Use historical data where outcomes arrive late and preserve the label maturity window. Compare an alert policy at a fixed review capacity and report delayed-label blind spots.](../images/curriculum/06-Projects/030-fraud-detection-with-delayed-labels.png)

Use historical data where outcomes arrive late and preserve the label maturity window. Compare an alert policy at a fixed review capacity and report delayed-label blind spots.


<a id="time-split-review-capacity-and-monitoring"></a>
#### 10.2.1 · Time Split Review Capacity and Monitoring

![Design time-based splits with labels mature by the cutoff. Set review capacity, report precision and recall at that level, and monitor feature freshness and sample mix over time.](../images/curriculum/06-Projects/031-time-split-review-capacity-and-monitoring.png)

Design time-based splits with labels mature by the cutoff. Set review capacity, report precision and recall at that level, and monitor feature freshness and sample mix over time.


<a id="retail-demand-forecasting"></a>
### 10.3 · Retail Demand Forecasting

![Compare seasonal naive and learned demand forecasts at a horizon used by inventory planners. Flag stockouts because observed sales can underestimate demand.](../images/curriculum/06-Projects/032-retail-demand-forecasting.png)

Compare seasonal naive and learned demand forecasts at a horizon used by inventory planners. Flag stockouts because observed sales can underestimate demand.


<a id="seasonal-baseline-backtests-and-inventory-tradeoffs"></a>
#### 10.3.1 · Seasonal Baseline Backtests and Inventory Tradeoffs

![Run rolling backtests and compare MAE with an inventory cost that distinguishes shortage and surplus. A lower average error may still lose under asymmetric costs.](../images/curriculum/06-Projects/033-seasonal-baseline-backtests-and-inventory-tradeoffs.png)

Run rolling backtests and compare MAE with an inventory cost that distinguishes shortage and surplus. A lower average error may still lose under asymmetric costs.


<a id="search-and-recommendations"></a>
### 10.4 · Search and Recommendations

![Build a candidate retrieval and ranking approach with a held-out relevance set. Report both ranking quality and coverage across common and rare queries or items.](../images/curriculum/06-Projects/034-search-and-recommendations.png)

Build a candidate retrieval and ranking approach with a held-out relevance set. Report both ranking quality and coverage across common and rare queries or items.


<a id="candidate-retrieval-ranking-and-offline-evaluation"></a>
#### 10.4.1 · Candidate Retrieval Ranking and Offline Evaluation

![Measure Recall@K before reranking, then compare NDCG or precision at the product's list size. If the correct item never reaches the candidate set, reranking cannot recover it.](../images/curriculum/06-Projects/035-candidate-retrieval-ranking-and-offline-evaluation.png)

Measure Recall@K before reranking, then compare NDCG or precision at the product's list size. If the correct item never reaches the candidate set, reranking cannot recover it.


<a id="grounded-document-assistant"></a>
### 10.5 · Grounded Document Assistant

![Answer questions using approved documents, cite the evidence, and abstain when the collection does not support a conclusion. Test questions that require multiple passages and permissions.](../images/curriculum/06-Projects/036-grounded-document-assistant.png)

Answer questions using approved documents, cite the evidence, and abstain when the collection does not support a conclusion. Test questions that require multiple passages and permissions.


<a id="ingestion-labeled-evaluation-citations-and-abstention"></a>
#### 10.5.1 · Ingestion Labeled Evaluation Citations and Abstention

![Version documents and chunk metadata. Annotate useful passages and expected abstentions. Verify that every cited passage supports the specific claim rather than just mentioning the topic.](../images/curriculum/06-Projects/037-ingestion-labeled-evaluation-citations-and-abstention.png)

Version documents and chunk metadata. Annotate useful passages and expected abstentions. Verify that every cited passage supports the specific claim rather than just mentioning the topic.


<a id="production-ml-service"></a>
### 10.6 · Production ML Service

![Deliver a versioned endpoint or batch job with a baseline, schema checks, logs, and rollback. Demonstrate a deployment under realistic constraints and record what an operator needs.](../images/curriculum/06-Projects/038-production-ml-service.png)

Deliver a versioned endpoint or batch job with a baseline, schema checks, logs, and rollback. Demonstrate a deployment under realistic constraints and record what an operator needs.


<a id="reproducible-training-canary-rollout-and-rollback"></a>
#### 10.6.1 · Reproducible Training Canary Rollout and Rollback

![Recreate training from stored artifacts, deploy a small canary, compare predefined health and quality gates, and demonstrate reversal to a compatible previous version.](../images/curriculum/06-Projects/039-reproducible-training-canary-rollout-and-rollback.png)

Recreate training from stored artifacts, deploy a small canary, compare predefined health and quality gates, and demonstrate reversal to a compatible previous version.


<a id="project-review-criteria"></a>
## 11 · Project Review Criteria

Review each project for usefulness, validity, reproducibility, and operational risk. A polished demo helps only when the underlying comparison and assumptions can be defended.

![Five project review steps from decision definition to explaining tradeoffs.](../images/curriculum/06-Projects/040-project-review-sequence.png)


<a id="problem-framing-dataset-license-and-reproducible-setup"></a>
### 11.1 · Problem Framing Dataset License and Reproducible Setup

![State who acts on the result, which data can be used, and how to rerun the workflow. Include the target and timing assumptions that a reviewer needs to replicate your split.](../images/curriculum/06-Projects/041-problem-framing-dataset-license-and-reproducible-setup.png)

State who acts on the result, which data can be used, and how to rerun the workflow. Include the target and timing assumptions that a reviewer needs to replicate your split.


<a id="baseline-validation-error-analysis-and-tradeoffs"></a>
### 11.2 · Baseline Validation Error Analysis and Tradeoffs

![Report the same validation rows for all candidates, show representative misses, and explain which tradeoff drove your choice. Check weak slices and avoid claiming improvement from one lucky split.](../images/curriculum/06-Projects/042-baseline-validation-error-analysis-and-tradeoffs.png)

Report the same validation rows for all candidates, show representative misses, and explain which tradeoff drove your choice. Check weak slices and avoid claiming improvement from one lucky split.


<a id="demo-or-deployment-cost-and-operational-plan"></a>
### 11.3 · Demo or Deployment Cost and Operational Plan

![Describe compute, latency, maintenance, and expected intervention cost. Show what happens when an input is missing or a dependency fails. Keep a simple fallback.](../images/curriculum/06-Projects/043-demo-or-deployment-cost-and-operational-plan.png)

Describe compute, latency, maintenance, and expected intervention cost. Show what happens when an input is missing or a dependency fails. Keep a simple fallback.


<a id="architecture-decision-record"></a>
### 11.4 · Architecture Decision Record

![Record the decision, alternatives considered, evidence, tradeoffs, and when to revisit it. A concise record is most useful when future readers can tell why a simpler option was rejected.](../images/curriculum/06-Projects/044-architecture-decision-record.png)

Record the decision, alternatives considered, evidence, tradeoffs, and when to revisit it. A concise record is most useful when future readers can tell why a simpler option was rejected.


<a id="practical-case"></a>
## 12 · Write an acceptance test before adding complexity

![Situation. Choose one workflow such as next-week forecast for staffing. Freeze an example dataset and define the output columns and prediction cutoff. Begin with a seasonal naive baseline. Reason through it. A minimal acceptance test can check four things: exactly one row per site and day, the issue timestamp precedes the forecast period, no duplicate keys, and validation error below an agreed baseline tolerance. Verify. Document one failure and how you diagnosed it with a chart or trace. Save artifacts needed to repeat the split and model comparison, then write the handoff assuming the reviewer has never seen the notebook.](../images/curriculum/06-Projects/045-practical-case.png)

Choose one workflow such as next-week forecast for staffing. Freeze an example dataset and define the output columns and prediction cutoff. Begin with a seasonal naive baseline.

A minimal acceptance test can check four things: exactly one row per site and day, the issue timestamp precedes the forecast period, no duplicate keys, and validation error below an agreed baseline tolerance.

Document one failure and how you diagnosed it with a chart or trace. Save artifacts needed to repeat the split and model comparison, then write the handoff assuming the reviewer has never seen the notebook.
