# MLOps and LLMOps

*Last updated: 27 November 2026 · Simple explanations, editable processes and detailed topic notes.*

**Contents**

- [01 · Start here](#mlops-start)
- [02 · Follow one complete process](#mlops-worked-process)
- [03 · MLOps LLMOps and Production](#mlops-mlops-llmops-and-production)
- [04 · Release with a reversible decision](#practice-release-with-a-reversible-decision)
- [05 · What MLOps and LLMOps cover](#what-mlops-and-llmops-cover)
- [06 · The release lifecycle from experiments through serving and monitoring](#the-release-lifecycle-from-experiments-through-serving-and-monitoring)
- [07 · MLOps Fundamentals](#mlops-fundamentals)
    - [7.1 · What is MLOps](#what-is-mlops)
    - [7.2 · ML Lifecycle](#ml-lifecycle)
    - [7.3 · MLOps Maturity Model](#mlops-maturity-model)
- [08 · Experiment Tracking](#experiment-tracking)
    - [8.1 · MLflow](#mlflow)
    - [8.2 · Weights and Biases](#weights-and-biases)
    - [8.3 · Neptune](#neptune)
    - [8.4 · TensorBoard](#tensorboard)
- [09 · Model Registry](#model-registry)
    - [9.1 · Model Versioning](#model-versioning)
    - [9.2 · Model Lineage](#model-lineage)
    - [9.3 · Model Metadata](#model-metadata)
- [10 · Model Deployment](#model-deployment)
    - [10.1 · Deployment Strategies](#deployment-strategies)
        - [10.1.1 · Batch Prediction](#batch-prediction)
        - [10.1.2 · Real Time Serving](#real-time-serving)
        - [10.1.3 · Streaming Prediction](#streaming-prediction)
        - [10.1.4 · Edge Deployment](#edge-deployment)
    - [10.2 · Model Serving](#model-serving)
        - [10.2.1 · REST APIs](#rest-apis)
        - [10.2.2 · gRPC](#grpc)
        - [10.2.3 · TensorFlow Serving](#tensorflow-serving)
        - [10.2.4 · TorchServe](#torchserve)
        - [10.2.5 · Triton Inference Server](#triton-inference-server)
    - [10.3 · Containerization](#containerization)
        - [10.3.1 · Docker](#docker)
        - [10.3.2 · Kubernetes](#kubernetes)
    - [10.4 · Cloud Deployment](#cloud-deployment)
        - [10.4.1 · AWS SageMaker](#aws-sagemaker)
        - [10.4.2 · Google Vertex AI](#google-vertex-ai)
        - [10.4.3 · Azure ML](#azure-ml)
    - [10.5 · Model Optimization](#model-optimization)
        - [10.5.1 · Quantization](#quantization)
        - [10.5.2 · Pruning](#pruning)
        - [10.5.3 · Knowledge Distillation](#knowledge-distillation)
    - [10.6 · Serving Reliability](#serving-reliability)
        - [10.6.1 · Shadow Canary and Progressive Rollouts](#shadow-canary-and-progressive-rollouts)
        - [10.6.2 · Rollback and Model Data Compatibility](#rollback-and-model-data-compatibility)
        - [10.6.3 · Load Tests SLOs and Capacity Planning](#load-tests-slos-and-capacity-planning)
        - [10.6.4 · Timeouts Backpressure and Degraded Mode](#timeouts-backpressure-and-degraded-mode)
- [11 · Model Monitoring](#model-monitoring)
    - [11.1 · Performance Monitoring](#performance-monitoring)
    - [11.2 · Data Drift Detection](#data-drift-detection)
    - [11.3 · Model Drift Detection](#model-drift-detection)
    - [11.4 · Alerting](#alerting)
    - [11.5 · A B Testing](#a-b-testing)
    - [11.6 · Training Serving Skew](#training-serving-skew)
    - [11.7 · Delayed Labels and Feedback Loops](#delayed-labels-and-feedback-loops)
    - [11.8 · Data vs Concept Drift and Action Thresholds](#data-vs-concept-drift-and-action-thresholds)
    - [11.9 · Incident Triage Runbooks and Postmortems](#incident-triage-runbooks-and-postmortems)
    - [11.10 · Retraining Triggers and Promotion Gates](#retraining-triggers-and-promotion-gates)
- [12 · CI CD for ML](#ci-cd-for-ml)
    - [12.1 · Continuous Integration](#continuous-integration)
    - [12.2 · Continuous Training](#continuous-training)
    - [12.3 · Continuous Deployment](#continuous-deployment)
    - [12.4 · GitHub Actions](#github-actions)
    - [12.5 · Data Model and API Contract Tests](#data-model-and-api-contract-tests)
    - [12.6 · Model Quality and Latency Release Gates](#model-quality-and-latency-release-gates)
    - [12.7 · Infrastructure as Code and Secrets Management](#infrastructure-as-code-and-secrets-management)
    - [12.8 · Reproduce a Training Run from Tracked Artifacts](#reproduce-a-training-run-from-tracked-artifacts)
- [13 · Feature Stores](#feature-stores)
    - [13.1 · What is Feature Store](#what-is-feature-store)
    - [13.2 · Feast](#feast)
    - [13.3 · Tecton](#tecton)
    - [13.4 · Point in Time Correctness and As Of Joins](#point-in-time-correctness-and-as-of-joins)
    - [13.5 · Offline Online Consistency and Feature Freshness](#offline-online-consistency-and-feature-freshness)
- [14 · LLMOps](#llmops)
    - [14.1 · LLMOps Fundamentals](#llmops-fundamentals)
        - [14.1.1 · What is LLMOps](#what-is-llmops)
        - [14.1.2 · LLMOps vs MLOps](#llmops-vs-mlops)
        - [14.1.3 · LLM Lifecycle Management](#llm-lifecycle-management)
        - [14.1.4 · Challenges in LLM Production](#challenges-in-llm-production)
    - [14.2 · LLM Deployment](#llm-deployment)
        - [14.2.1 · Deployment Strategies](#deployment-strategies-2)
            - [14.2.1.1 · API Based Deployment](#api-based-deployment)
            - [14.2.1.2 · Self Hosted LLMs](#self-hosted-llms)
            - [14.2.1.3 · Edge Deployment](#edge-deployment-2)
            - [14.2.1.4 · Hybrid Deployment](#hybrid-deployment)
        - [14.2.2 · Serving Infrastructure](#serving-infrastructure)
            - [14.2.2.1 · vLLM](#vllm)
            - [14.2.2.2 · Text Generation Inference](#text-generation-inference)
            - [14.2.2.3 · Ray Serve](#ray-serve)
            - [14.2.2.4 · Triton for LLMs](#triton-for-llms)
        - [14.2.3 · Load Balancing](#load-balancing)
        - [14.2.4 · Auto Scaling](#auto-scaling)
    - [14.3 · Prompt Management](#prompt-management)
        - [14.3.1 · Prompt Versioning](#prompt-versioning)
        - [14.3.2 · Prompt Templates](#prompt-templates)
        - [14.3.3 · Prompt Registry](#prompt-registry)
        - [14.3.4 · A B Testing Prompts](#a-b-testing-prompts)
        - [14.3.5 · Prompt Monitoring](#prompt-monitoring)
    - [14.4 · Context Management](#context-management)
        - [14.4.1 · Context Window Management](#context-window-management)
        - [14.4.2 · Context Compression](#context-compression)
        - [14.4.3 · Long Context Strategies](#long-context-strategies)
        - [14.4.4 · Context Caching](#context-caching)
    - [14.5 · LLM Monitoring](#llm-monitoring)
        - [14.5.1 · Performance Metrics](#performance-metrics)
            - [14.5.1.1 · Latency P50 P95 P99](#latency-p50-p95-p99)
            - [14.5.1.2 · Throughput](#throughput)
            - [14.5.1.3 · Time to First Token](#time-to-first-token)
            - [14.5.1.4 · Tokens per Second](#tokens-per-second)
        - [14.5.2 · Cost Tracking](#cost-tracking)
            - [14.5.2.1 · Token Usage Monitoring](#token-usage-monitoring)
            - [14.5.2.2 · API Cost Analysis](#api-cost-analysis)
            - [14.5.2.3 · Cost per Request](#cost-per-request)
            - [14.5.2.4 · Budget Alerting](#budget-alerting)
        - [14.5.3 · Quality Monitoring](#quality-monitoring)
            - [14.5.3.1 · Response Quality Metrics](#response-quality-metrics)
            - [14.5.3.2 · Hallucination Detection](#hallucination-detection)
            - [14.5.3.3 · Toxicity Detection](#toxicity-detection)
            - [14.5.3.4 · Factuality Checking](#factuality-checking)
            - [14.5.3.5 · User Feedback Tracking](#user-feedback-tracking)
        - [14.5.4 · Usage Analytics](#usage-analytics)
            - [14.5.4.1 · Request Patterns](#request-patterns)
            - [14.5.4.2 · User Behavior](#user-behavior)
            - [14.5.4.3 · Feature Usage](#feature-usage)
        - [14.5.5 · Observability](#observability)
            - [14.5.5.1 · Logging](#logging)
            - [14.5.5.2 · Tracing](#tracing)
            - [14.5.5.3 · Dashboards](#dashboards)
    - [14.6 · LLM Optimization](#llm-optimization)
        - [14.6.1 · Inference Optimization](#inference-optimization)
            - [14.6.1.1 · Quantization](#quantization-2)
                - [14.6.1.1.1 · INT8 Quantization](#int8-quantization)
                - [14.6.1.1.2 · INT4 Quantization](#int4-quantization)
                - [14.6.1.1.3 · GPTQ](#gptq)
                - [14.6.1.1.4 · AWQ](#awq)
            - [14.6.1.2 · Pruning](#pruning-2)
            - [14.6.1.3 · Knowledge Distillation](#knowledge-distillation-2)
            - [14.6.1.4 · Speculative Decoding](#speculative-decoding)
        - [14.6.2 · Caching Strategies](#caching-strategies)
            - [14.6.2.1 · KV Cache](#kv-cache)
            - [14.6.2.2 · Response Caching](#response-caching)
            - [14.6.2.3 · Semantic Caching](#semantic-caching)
            - [14.6.2.4 · Cache Invalidation](#cache-invalidation)
        - [14.6.3 · Batching](#batching)
            - [14.6.3.1 · Static Batching](#static-batching)
            - [14.6.3.2 · Dynamic Batching](#dynamic-batching)
            - [14.6.3.3 · Continuous Batching](#continuous-batching)
        - [14.6.4 · Hardware Optimization](#hardware-optimization)
            - [14.6.4.1 · GPU Optimization](#gpu-optimization)
            - [14.6.4.2 · Multi GPU Strategies](#multi-gpu-strategies)
            - [14.6.4.3 · Flash Attention](#flash-attention)
    - [14.7 · LLM Evaluation in Production](#llm-evaluation-in-production)
        - [14.7.1 · Online Evaluation](#online-evaluation)
        - [14.7.2 · A B Testing](#a-b-testing-2)
        - [14.7.3 · Shadow Deployment](#shadow-deployment)
        - [14.7.4 · Human in the Loop](#human-in-the-loop)
        - [14.7.5 · Automated Evaluation](#automated-evaluation)
    - [14.8 · LLM Security](#llm-security)
        - [14.8.1 · Prompt Injection Defense](#prompt-injection-defense)
        - [14.8.2 · Data Privacy](#data-privacy)
        - [14.8.3 · PII Detection and Removal](#pii-detection-and-removal)
        - [14.8.4 · Access Control](#access-control)
        - [14.8.5 · Rate Limiting](#rate-limiting)
    - [14.9 · LLM Fine Tuning in Production](#llm-fine-tuning-in-production)
        - [14.9.1 · Continuous Fine Tuning](#continuous-fine-tuning)
        - [14.9.2 · RLHF Pipeline](#rlhf-pipeline)
        - [14.9.3 · Data Collection Loop](#data-collection-loop)
        - [14.9.4 · Model Update Strategy](#model-update-strategy)
    - [14.10 · RAG in Production](#rag-in-production)
        - [14.10.1 · RAG Pipeline Deployment](#rag-pipeline-deployment)
        - [14.10.2 · Vector DB Management](#vector-db-management)
        - [14.10.3 · Embedding Updates](#embedding-updates)
        - [14.10.4 · Retrieval Monitoring](#retrieval-monitoring)
        - [14.10.5 · RAG Evaluation](#rag-evaluation)
    - [14.11 · LLM Guardrails](#llm-guardrails)
        - [14.11.1 · Input Validation](#input-validation)
        - [14.11.2 · Output Filtering](#output-filtering)
        - [14.11.3 · Content Moderation](#content-moderation)
        - [14.11.4 · Fallback Strategies](#fallback-strategies)
        - [14.11.5 · Safety Layers](#safety-layers)
    - [14.12 · LLM Frameworks and Tools](#llm-frameworks-and-tools)
        - [14.12.1 · LangChain in Production](#langchain-in-production)
        - [14.12.2 · LlamaIndex in Production](#llamaindex-in-production)
        - [14.12.3 · LangSmith](#langsmith)
        - [14.12.4 · Weights and Biases for LLMs](#weights-and-biases-for-llms)
        - [14.12.5 · Phoenix Arize](#phoenix-arize)
        - [14.12.6 · MLflow for LLMs](#mlflow-for-llms)
- [15 · Rollback a release without losing useful telemetry](#practical-case)
- [16 · 07 - MLOps & Deployment](#mlops-07---mlops--deployment)
    - [16.1 · 07-MLOps-Deployment/MLOps/README|MLOps]]](#mlops-07-mlops-deploymentmlopsreadmemlops)
    - [16.2 · 07-MLOps-Deployment/LLMOps/README|LLMOps]]](#mlops-07-mlops-deploymentllmopsreadmellmops)
    - [16.3 · 07-MLOps-Deployment/Data-Engineering/README|Data Engineering]]](#mlops-07-mlops-deploymentdata-engineeringreadmedata-engineering)
- [17 · Prerequisites](#mlops-prerequisites)
- [18 · Tools & Frameworks](#mlops-tools--frameworks)
- [19 · Production Checklist](#mlops-production-checklist)
- [20 · Common Pitfalls](#mlops-common-pitfalls)
- [21 · MLOps (Machine Learning Operations)](#mlops-mlops-machine-learning-operations)
- [22 · Key Concepts](#mlops-key-concepts)
    - [22.1 · mlops-lifecycle|MLOps Lifecycle]]](#mlops-mlops-lifecyclemlops-lifecycle)
    - [22.2 · experiment-tracking|Experiment Tracking]]](#mlops-experiment-trackingexperiment-tracking)
    - [22.3 · model-versioning|Model Versioning & Registry]]](#mlops-model-versioningmodel-versioning--registry)
    - [22.4 · cicd-ml|CI/CD for Machine Learning]]](#mlops-cicd-mlcicd-for-machine-learning)
    - [22.5 · model-monitoring|Model Monitoring]]](#mlops-model-monitoringmodel-monitoring)
    - [22.6 · feature-stores|Feature Stores]]](#mlops-feature-storesfeature-stores)
- [23 · Advanced Topics](#mlops-advanced-topics)
- [24 · Best Practices](#mlops-best-practices)
- [25 · LLMOps (Large Language Model Operations)](#mlops-llmops-large-language-model-operations)
- [26 · Responsible AI and Governance](#mlops-responsible-ai-and-governance)
- [27 · Connect model performance to a real harm](#practice-connect-model-performance-to-a-real-harm)
- [28 · What responsible AI and governance cover](#what-responsible-ai-and-governance-cover)
- [29 · Privacy, fairness, explainability, and oversight](#privacy-fairness-explainability-and-oversight)
- [30 · Ethics and Fairness](#ethics-and-fairness)
    - [30.1 · Bias in AI](#bias-in-ai)
    - [30.2 · Fairness Metrics](#fairness-metrics)
    - [30.3 · Explainability](#explainability)
    - [30.4 · Privacy Preserving ML](#privacy-preserving-ml)
    - [30.5 · Responsible AI](#responsible-ai)
- [31 · Explainable AI](#explainable-ai)
    - [31.1 · Model Interpretability](#model-interpretability)
    - [31.2 · Feature Importance](#feature-importance)
- [32 · See 04-Machine-Learning/G-Model-Evaluation/Model-Interpretability/Feature-Importance](#mlops-see-04-machine-learningg-model-evaluationmodel-interpretabilityfeature-importance)
    - [32.1 · SHAP Values](#shap-values)
- [33 · See 04-Machine-Learning/G-Model-Evaluation/Model-Interpretability/SHAP-Values](#mlops-see-04-machine-learningg-model-evaluationmodel-interpretabilityshap-values)
    - [33.1 · LIME](#lime)
- [34 · See 04-Machine-Learning/G-Model-Evaluation/Model-Interpretability/LIME](#mlops-see-04-machine-learningg-model-evaluationmodel-interpretabilitylime)
    - [34.1 · Attention Visualization](#attention-visualization)
- [35 · Data Governance](#data-governance)
    - [35.1 · Dataset Provenance Consent and Licensing](#dataset-provenance-consent-and-licensing)
    - [35.2 · Retention Deletion and Access Controls](#retention-deletion-and-access-controls)
    - [35.3 · Dataset Documentation and Audit Trails](#dataset-documentation-and-audit-trails)
- [36 · Model Governance](#model-governance)
    - [36.1 · Model Cards and Intended Use](#model-cards-and-intended-use)
    - [36.2 · Subgroup Evaluation and Fairness Tradeoffs](#subgroup-evaluation-and-fairness-tradeoffs)
    - [36.3 · Risk Assessment and Human Oversight](#risk-assessment-and-human-oversight)
    - [36.4 · Feedback Appeals and Incident Review](#feedback-appeals-and-incident-review)
- [37 · Interpretability Lab](#interpretability-lab)
    - [37.1 · Explain a Model and Test Explanation Stability](#explain-a-model-and-test-explanation-stability)
- [38 · Audit a prioritization score before wider use](#mlops-audit-a-prioritization-score-before-wider-use)

<a id="mlops-start"></a>
## 01 · Start here

**MLOps keeps machine-learning systems reproducible, deployable and observable. LLMOps applies the same operating discipline to language-model applications and their extra moving parts.**

| Version together | Reason |
|---|---|
| Training data, labels and cutoff | Reproduce the learning problem |
| Code, dependencies, random settings and configuration | Reproduce the process, within platform limits |
| Feature preparation and model weights | Avoid a different serving pipeline |
| Validation dataset, metric definitions and thresholds | Compare releases fairly |
| Prompt, model version, tokenizer and retrieval index | Trace changes in an LLM application |
| Deployment configuration and permissions | Recover the actual running behavior |

Reproducibility is more than setting a seed. Hardware, libraries, nondeterministic operations and changing external services can affect results. Store enough evidence to explain a release and its limits.


<a id="mlops-worked-process"></a>
## 02 · Follow one complete process

**Release a delivery-delay predictor.** Start with a complete pipeline, not a model file alone.

![A versioned training and evaluation pipeline leads to a monitored canary release](../images/curriculum/07-MLOps-Deployment/001-mlops-versioned-release.png)

| Step | Decision | Evidence to keep |
|---:|---|---|
| 1 | Define late delivery and prediction cutoff | Target and feature-availability contract |
| 2 | Build point-in-time training rows | Data snapshot/version and leakage checks |
| 3 | Compare with a simple baseline | Validation protocol and segment metrics |
| 4 | Register the fitted preparation + model | Immutable model version and artifacts |
| 5 | Run release checks | Schema, task quality, latency and failure behavior |
| 6 | Start shadow/canary traffic | Small exposure, observable outcomes and rollback rule |
| 7 | Monitor service and task behavior | Errors, latency, drift and delayed-label performance |
| 8 | Roll back or retrain when justified | Restore compatible pipeline/configuration, not only old weights |

A registry alias is a mutable name pointing to a model version; it is not the version itself. Record the resolved immutable version for each deployment. See [MLflow registry concepts](https://www.mlflow.org/docs/latest/registry/).

![Input distribution shift and prediction error are different signals](../images/curriculum/07-MLOps-Deployment/002-mlops-drift-and-error.png)

The two panels are illustrative signals, not evidence that the shown input shift caused the shown error change. **Data drift** is a change in input distribution. **Concept drift** is a change in the relationship between inputs and target. Check actual task performance when reliable labels arrive; drift alone does not prove failure.

| Production issue | Check | Response |
|---|---|---|
| Training-serving skew | Same feature definitions, types and cutoff? | Share/version transformations and compare records |
| Late labels | Is recent accuracy measurable yet? | Report label coverage and use service/data signals meanwhile |
| New category or missing feature | Contract and fallback behavior? | Reject, default or route explicitly; log the choice |
| Retry after partial failure | Was the action already applied? | Idempotency key/transaction and observable result |
| LLM answer regression | Prompt, retrieval, model or tool changed? | Evaluate components and end-to-end behavior |
| Cost/latency increase | Token use, retries, tool loops and traffic? | Budgets, caching where valid and bounded execution |

**LLMOps adds:** prompt and retrieval evaluation, grounded-answer checks, tool permission tests, structured-output validation and tracing. Test document-based prompt injection as untrusted data. Keep sensitive data out of traces unless authorized and appropriately protected.

**Governance:** assign owners, document intended use and limits, evaluate relevant groups, control access/retention and preserve an audit trail. A good overall metric can hide poor performance for a small group. Choose group measures and thresholds for the actual decision context.


<a id="mlops-mlops-llmops-and-production"></a>
## 03 · MLOps LLMOps and Production

One document for MLOps and LLMOps, from deployment and monitoring through production workflows.


<a id="practice-release-with-a-reversible-decision"></a>
## 04 · Release with a reversible decision

A model release is like opening a new lane of a bridge. Test the lane, let a small share through, and keep the old route available.


**Version the system** → **Stage the release** → **Operate**

A canary handles 5% of traffic. Its p95 latency is 400 ms against a 250 ms limit, while accuracy is unchanged. Stop expansion and revert or diagnose the bottleneck before raising traffic.


| Situation | What to try |
| --- | --- |
| Slow tail latency | Profile queueing, batching, and dependencies. |
| Outcome quality drops | Check labels, feature skew, and changed populations. |
| LLM evidence fails | Trace retrieval, generation, and citations independently. |


<a id="what-mlops-and-llmops-cover"></a>
## 05 · What MLOps and LLMOps cover

![MLOps makes data, training, validation, and serving repeatable. LLMOps adds prompts, retrieval, generation, and task-level judgment. In both, the unit you release is a versioned system with a rollback path.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/003-what-mlops-and-llmops-cover.png)

MLOps makes data, training, validation, and serving repeatable. LLMOps adds prompts, retrieval, generation, and task-level judgment. In both, the unit you release is a versioned system with a rollback path.


<a id="the-release-lifecycle-from-experiments-through-serving-and-monitoring"></a>
## 06 · The release lifecycle from experiments through serving and monitoring

![Take a rental prediction model from a recorded experiment through approval, shadow traffic, canary, and full release. Monitor prediction quality and service health independently, and retain the exact configuration needed for rollback.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/004-the-release-lifecycle-from-experiments-through-serving-and-monitoring.png)

Take a rental prediction model from a recorded experiment through approval, shadow traffic, canary, and full release. Monitor prediction quality and service health independently, and retain the exact configuration needed for rollback.


<a id="mlops-fundamentals"></a>
## 07 · MLOps Fundamentals

Define a data contract → record a baseline → register the approved pipeline → release in stages → monitor against guardrails → investigate or roll back.


<a id="what-is-mlops"></a>
### 7.1 · What is MLOps

![MLOps combines repeatable engineering practices with statistical checks. A model can return a valid response and quietly become inaccurate. Track input, output, model version, and outcome so you can tell the difference.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/007-what-is-mlops.png)

MLOps combines repeatable engineering practices with statistical checks. A model can return a valid response and quietly become inaccurate. Track input, output, model version, and outcome so you can tell the difference.


<a id="ml-lifecycle"></a>
### 7.2 · ML Lifecycle

![Version data and code before training, validate a frozen candidate, release it progressively, and monitor after labels arrive. Retire old models only after downstream users and rollback needs are accounted for.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/008-ml-lifecycle.png)

Version data and code before training, validate a frozen candidate, release it progressively, and monitor after labels arrive. Retire old models only after downstream users and rollback needs are accounted for.


<a id="mlops-maturity-model"></a>
### 7.3 · MLOps Maturity Model

![Start with reproducible manual runs. Add automatic tests and deployment as changes become frequent. Automate retraining after you can diagnose failures, validate candidates, and reverse releases.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/009-mlops-maturity-model.png)

Start with reproducible manual runs. Add automatic tests and deployment as changes become frequent. Automate retraining after you can diagnose failures, validate candidates, and reverse releases.


<a id="experiment-tracking"></a>
## 08 · Experiment Tracking

Store data fingerprint, split definition, parameters, metrics, runtime, and artifacts for each run. Compare like-for-like scores. A chart of the best score is insufficient if each run used a different split.


<a id="mlflow"></a>
### 8.1 · MLflow

![Use runs to link params, metrics, and artifacts. Register a candidate only after its evaluation is reproducible. Keep a stable data reference because saving weights alone cannot reproduce a run.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/011-mlflow.png)

Use runs to link params, metrics, and artifacts. Register a candidate only after its evaluation is reproducible. Keep a stable data reference because saving weights alone cannot reproduce a run.


<a id="weights-and-biases"></a>
### 8.2 · Weights and Biases

![Use experiment histories to compare loss trajectories, configuration, and example errors. Select experiments on the validation protocol, not on the smoothness of the dashboard.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/012-weights-and-biases.png)

Use experiment histories to compare loss trajectories, configuration, and example errors. Select experiments on the validation protocol, not on the smoothness of the dashboard.


<a id="neptune"></a>
### 8.3 · Neptune

![Experiment trackers such as Neptune illustrate metadata logging across runs. The durable design is to export identifiers, metrics, and artifacts so an experiment can be reproduced from stored evidence.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/013-neptune.png)

Experiment trackers such as Neptune illustrate metadata logging across runs. The durable design is to export identifiers, metrics, and artifacts so an experiment can be reproduced from stored evidence.


<a id="tensorboard"></a>
### 8.4 · TensorBoard

![Plot scalar losses, histograms, and profiles during training. A widening train–validation gap guides investigation, while a TensorBoard run alone does not define a release decision.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/014-tensorboard.png)

Plot scalar losses, histograms, and profiles during training. A widening train–validation gap guides investigation, while a TensorBoard run alone does not define a release decision.


<a id="model-registry"></a>
## 09 · Model Registry

A registry maps a version to artifacts, validation, and status. Separate an immutable version from a movable alias such as production. This lets operators reverse the alias without guessing which model was live.


<a id="model-versioning"></a>
### 9.1 · Model Versioning

![Version weights, preprocessing, schema, and thresholds as compatible units. Changing a categorical mapping with the same weights can silently change predictions.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/016-model-versioning.png)

Version weights, preprocessing, schema, and thresholds as compatible units. Changing a categorical mapping with the same weights can silently change predictions.


<a id="model-lineage"></a>
### 9.2 · Model Lineage

![Keep source snapshot, transformation version, code commit, training run, and release record connected. If a source field is corrected, lineage shows which models may need review.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/017-model-lineage.png)

Keep source snapshot, transformation version, code commit, training run, and release record connected. If a source field is corrected, lineage shows which models may need review.

If a source table accidentally changed currency units on Tuesday, start with the raw snapshot identifier. Follow transforms and run IDs to candidate versions, then join the deployed version to outgoing prediction logs. This identifies affected users and which artifact can safely be restored. A Git commit alone cannot locate a changed data snapshot.


<a id="model-metadata"></a>
### 9.3 · Model Metadata

![Record intended use, model signature, thresholds, baseline comparison, slice results, and known limitations. Add ownership and rollback instructions for operators who did not train the model.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/018-model-metadata.png)

Record intended use, model signature, thresholds, baseline comparison, slice results, and known limitations. Add ownership and rollback instructions for operators who did not train the model.


<a id="model-deployment"></a>
## 10 · Model Deployment

Compare batch, real-time, streaming, and edge deployment by the action's deadline, feature freshness, connectivity, and cost. Use a baseline fallback for inputs the model cannot safely handle.


<a id="deployment-strategies"></a>
### 10.1 · Deployment Strategies

A nightly list of stale listings can use batch inference. A publication-time prediction needs an online response. Detecting a rapid change in events may need streaming with event-time windows.


<a id="batch-prediction"></a>
#### 10.1.1 · Batch Prediction

![Score a defined snapshot on a schedule. Partition outputs by run date and model version, and make retries idempotent. Batch is a good fit when users can tolerate the refresh delay.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/021-batch-prediction.png)

Score a defined snapshot on a schedule. Partition outputs by run date and model version, and make retries idempotent. Batch is a good fit when users can tolerate the refresh delay.

Score the orders snapshot at midnight and stage the results under its run key. Validate row count, uniqueness, and coverage before marking the version ready. On retry, overwrite or reuse the same unpublished partition. Publishing each record as it completes can leave half of yesterday and half of today in a dashboard.


<a id="real-time-serving"></a>
#### 10.1.2 · Real Time Serving

![Budget time for features, inference, and downstream calls, then measure tail latency. Return a useful fallback if a feature source misses its deadline.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/022-real-time-serving.png)

Budget time for features, inference, and downstream calls, then measure tail latency. Return a useful fallback if a feature source misses its deadline.


<a id="streaming-prediction"></a>
#### 10.1.3 · Streaming Prediction

![Score events as they arrive, using state keyed to the relevant entity. Handle late data and duplicate deliveries explicitly. If the decision can wait, a batch job is generally easier to reproduce.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/023-streaming-prediction.png)

Score events as they arrive, using state keyed to the relevant entity. Handle late data and duplicate deliveries explicitly. If the decision can wait, a batch job is generally easier to reproduce.


<a id="edge-deployment"></a>
#### 10.1.4 · Edge Deployment

![Run locally when latency, privacy, or connectivity requires it. Test memory, battery, and device variation. Plan model updates and recovery for intermittently connected clients.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/024-edge-deployment.png)

Run locally when latency, privacy, or connectivity requires it. Test memory, battery, and device variation. Plan model updates and recovery for intermittently connected clients.


<a id="model-serving"></a>
### 10.2 · Model Serving

A serving interface validates inputs and normalizes outputs around an inference artifact. Test the packaged consumer contract and the prediction on reference examples before release.


<a id="rest-apis"></a>
#### 10.2.1 · REST APIs

![HTTP with JSON works well when the interface needs broad tooling and easy inspection. Define schema, error codes, and timeouts. Use binary formats or another transport when encoding overhead matters.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/026-rest-apis.png)

HTTP with JSON works well when the interface needs broad tooling and easy inspection. Define schema, error codes, and timeouts. Use binary formats or another transport when encoding overhead matters.


<a id="grpc"></a>
#### 10.2.2 · gRPC

![gRPC uses typed service definitions and can stream messages. Choose it for clients that can share a contract and tooling. For browser-first usage, a simpler HTTP interface may be easier.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/027-grpc.png)

gRPC uses typed service definitions and can stream messages. Choose it for clients that can share a contract and tooling. For browser-first usage, a simpler HTTP interface may be easier.


<a id="tensorflow-serving"></a>
#### 10.2.3 · TensorFlow Serving

![A serving example for TensorFlow exports with declared input and output signatures. Verify model loading, version selection, and output parity against the training pipeline.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/028-tensorflow-serving.png)

A serving example for TensorFlow exports with declared input and output signatures. Verify model loading, version selection, and output parity against the training pipeline.


<a id="torchserve"></a>
#### 10.2.4 · TorchServe

![TorchServe illustrates serving a packaged PyTorch model and handler. Its upstream project says it is no longer actively maintained. Treat it as a legacy reference when choosing a runtime. Upstream maintenance notice](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/029-torchserve.png)

TorchServe illustrates serving a packaged PyTorch model and handler. Its upstream project says it is no longer actively maintained. Treat it as a legacy reference when choosing a runtime. [Upstream maintenance notice](https://github.com/pytorch/serve)


<a id="triton-inference-server"></a>
#### 10.2.5 · Triton Inference Server

![Triton uses model configurations to describe supported shapes, dtypes, and scheduling. Dynamic batching can improve throughput, but measure queue delay with real request sizes. NVIDIA model configuration](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/030-triton-inference-server.png)

Triton uses model configurations to describe supported shapes, dtypes, and scheduling. Dynamic batching can improve throughput, but measure queue delay with real request sizes. [NVIDIA model configuration](https://docs.nvidia.com/deeplearning/triton-inference-server/user-guide/docs/user_guide/model_configuration.html)


<a id="containerization"></a>
### 10.3 · Containerization

Package runtime and dependencies so the same image can run in development and serving. External model artifacts and accelerator drivers still need compatibility checks.


<a id="docker"></a>
#### 10.3.1 · Docker

![Build an image from pinned dependencies. Run it with a declared model artifact and include a health check. Put secrets in the runtime configuration rather than the image.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/032-docker.png)

Build an image from pinned dependencies. Run it with a declared model artifact and include a health check. Put secrets in the runtime configuration rather than the image.


<a id="kubernetes"></a>
#### 10.3.2 · Kubernetes

![Expose a deployment with readiness checks, resource requests, and controlled rollout. Choose an autoscaling signal that reflects demand. Add this orchestration only when the operational benefit outweighs the complexity.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/033-kubernetes.png)

Expose a deployment with readiness checks, resource requests, and controlled rollout. Choose an autoscaling signal that reflects demand. Add this orchestration only when the operational benefit outweighs the complexity.


<a id="cloud-deployment"></a>
### 10.4 · Cloud Deployment

Managed services trade more convenience for service constraints, regional availability, and cost. Compare workflow fit and exported artifacts, and benchmark at representative traffic.


<a id="aws-sagemaker"></a>
#### 10.4.1 · AWS SageMaker

![Use this as a managed workflow example: track a training job, register an artifact, evaluate endpoint outputs, and measure serving cost. Keep deployment settings and model artifacts portable where practical.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/035-aws-sagemaker.png)

Use this as a managed workflow example: track a training job, register an artifact, evaluate endpoint outputs, and measure serving cost. Keep deployment settings and model artifacts portable where practical.


<a id="google-vertex-ai"></a>
#### 10.4.2 · Google Vertex AI

![Use this as a managed example of training, registration, serving, and monitoring across a shared project. Check resource permissions and measure quality separately from service health.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/036-google-vertex-ai.png)

Use this as a managed example of training, registration, serving, and monitoring across a shared project. Check resource permissions and measure quality separately from service health.


<a id="azure-ml"></a>
#### 10.4.3 · Azure ML

![Use this as a managed example of jobs, environments, registered models, and endpoints. Version the environment and verify deployment parity on known raw inputs.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/037-azure-ml.png)

Use this as a managed example of jobs, environments, registered models, and endpoints. Version the environment and verify deployment parity on known raw inputs.


<a id="model-optimization"></a>
### 10.5 · Model Optimization

Measure baseline quality, latency, throughput, and memory before optimizing. Change one knob at a time when feasible. A smaller artifact matters only if it improves a real constraint while preserving needed quality.


<a id="quantization"></a>
#### 10.5.1 · Quantization

![Represent weights or activations with lower precision. This can reduce memory or improve speed with supporting kernels. Benchmark outputs, tail latency, and difficult slices on the actual hardware.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/039-quantization.png)

Represent weights or activations with lower precision. This can reduce memory or improve speed with supporting kernels. Benchmark outputs, tail latency, and difficult slices on the actual hardware.


<a id="pruning"></a>
#### 10.5.2 · Pruning

![Remove weights, channels, or components to reduce the model. Unstructured zeros only save real work when a runtime exploits sparsity. Measure end-to-end speed and accuracy after any recovery training.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/040-pruning.png)

Remove weights, channels, or components to reduce the model. Unstructured zeros only save real work when a runtime exploits sparsity. Measure end-to-end speed and accuracy after any recovery training.


<a id="knowledge-distillation"></a>
#### 10.5.3 · Knowledge Distillation

![Train a smaller student to match a teacher's outputs or representations. Works when the lost capacity is acceptable. Validate on labels and edge cases because the teacher can pass on mistakes.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/041-knowledge-distillation.png)

Train a smaller student to match a teacher's outputs or representations. Works when the lost capacity is acceptable. Validate on labels and edge cases because the teacher can pass on mistakes.


<a id="serving-reliability"></a>
### 10.6 · Serving Reliability

Design for loading failures, queue overload, and upstream timeouts before real traffic. Track separate objectives for system availability and model usefulness.


<a id="shadow-canary-and-progressive-rollouts"></a>
#### 10.6.1 · Shadow Canary and Progressive Rollouts

![Shadow. Send a copy to the candidate for comparison. The control responds to users. Suppress candidate side effects. Canary. Let the candidate respond for a small cohort. Compare p95 latency, errors, and appropriate quality signals by release. Progress or revert. Expand only when release gates pass. If a gate fails, restore the previous manifest and preserve release IDs in telemetry.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/043-shadow-canary-and-progressive-rollouts.png)

<details class="note-animation">

![Animated progression. Shadow. Candidate observes eligible copies; the current model serves the response. Canary. Route 5% to candidate. Candidate p95 reaches 310 ms against a 250 ms budget. Roll back. Restore the known-good release and preserve candidate metrics for diagnosis.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/044-shadow-canary-and-progressive-rollouts-animation.gif)


Shadow requests to observe a candidate without acting on it. Then expose a small canary and increase traffic only when quality and latency meet preset gates. Confirm how live traffic is assigned.

![Register, shadow, canary, check gates, then expand or stop.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/045-model-release-gates.png)

If the canary serves 5% of requests, segment service metrics by release instead of averaging them over all traffic. A canary error rate of 5% with a baseline of 0% shows only 0.25% overall. Include both sample-count and error-rate gates, and account for the time it takes useful outcome labels to arrive.

**Worked process — A small canary can hide a large release-specific failure rate**

![A small canary can hide a large release-specific failure rate. 5% of 10,000 requests reach a canary; its error rate is 5%; baseline rate=0. Canary receives 500 requests and has 25 errors. Overall observed error rate=25/10000=.0025=.25%. Release-specific rate is 25/500=5%. The rollout decision should inspect that rate rather than only the traffic-wide average.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/191-shadow-canary-and-progressive-rollouts-worked-calculation.png)

5% of 10,000 requests reach a canary; its error rate is 5%; baseline rate=0.

Segment telemetry by release and compare against gates using adequate sample counts. Evaluate error budget and delayed quality independently.

Canary receives 500 requests and has 25 errors. Overall observed error rate=25/10000=.0025=.25%.

Release-specific rate is 25/500=5%. The rollout decision should inspect that rate rather than only the traffic-wide average.

**When this helps.** Keep a known-good manifest and verify restoration when abort gates are met.

**Check before applying.** The counts illustrate mixture dilution. Statistical uncertainty and cohort balance still matter for a release decision.


<a id="rollback-and-model-data-compatibility"></a>
#### 10.6.2 · Rollback and Model Data Compatibility

![Keep the old package, feature schema, and threshold ready. Test rollback before the release. If a data migration breaks the old contract, retain compatibility or reverse the migration safely.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/046-rollback-and-model-data-compatibility.png)

Keep the old package, feature schema, and threshold ready. Test rollback before the release. If a data migration breaks the old contract, retain compatibility or reverse the migration safely.


<a id="load-tests-slos-and-capacity-planning"></a>
#### 10.6.3 · Load Tests SLOs and Capacity Planning

![Set service objectives such as p95 latency and maximum error rate. Send realistic bursts with a mix of inputs. Include dependencies and queueing, then leave headroom rather than sizing to average traffic.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/047-load-tests-slos-and-capacity-planning.png)

Set service objectives such as p95 latency and maximum error rate. Send realistic bursts with a mix of inputs. Include dependencies and queueing, then leave headroom rather than sizing to average traffic.

**Worked process — An error budget translates an availability target into counts**

![An error budget translates an availability target into counts. Target success rate=99.9%; eligible requests=100,000; failures observed=60. Allowed failures=.001×100000=100. Remaining budget=100−60=40. Success rate=99,940/100,000=99.94%. The window remains within this declared availability budget.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/194-load-tests-slos-and-capacity-planning-worked-calculation.png)

Target success rate=99.9%; eligible requests=100,000; failures observed=60.

Define eligibility and the measurement window, compute allowed failures, then compare actual failures with the permitted budget.

Allowed failures=.001×100000=100. Remaining budget=100−60=40.

Success rate=99,940/100,000=99.94%. The window remains within this declared availability budget.

**When this helps.** Use burn rate across shorter windows to decide how quickly a budget is being consumed.

**Check before applying.** Availability and model quality are separate measurements. Missing requests or inconsistent eligibility can make the denominator misleading.


<a id="timeouts-backpressure-and-degraded-mode"></a>
#### 10.6.4 · Timeouts Backpressure and Degraded Mode

![Set deadlines for each dependency and cap work in flight. When overloaded, reject excess work cleanly or return a defined fallback. Unlimited queues increase delay and hide saturation.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/048-timeouts-backpressure-and-degraded-mode.png)

Set deadlines for each dependency and cap work in flight. When overloaded, reject excess work cleanly or return a defined fallback. Unlimited queues increase delay and hide saturation.


<a id="model-monitoring"></a>
## 11 · Model Monitoring

Track infrastructure, inputs, predictions, and eventual outcomes in separate views. Fresh data and fast responses do not guarantee a good model, and observed drift alone does not show why quality changed.


<a id="performance-monitoring"></a>
### 11.1 · Performance Monitoring

![Compare outcome-based error with a fixed baseline across time and important slices. Display label coverage and delays so a temporary availability gap is not mistaken for improvement.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/050-performance-monitoring.png)

Compare outcome-based error with a fixed baseline across time and important slices. Display label coverage and delays so a temporary availability gap is not mistaken for improvement.


<a id="data-drift-detection"></a>
### 11.2 · Data Drift Detection

![Mobile share shifts from 20% to 70%. Compare instrumentation and later performance by device before deciding on retraining.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/051-data-drift-detection.png)

Compare feature distributions, missingness, and category frequency to a suitable season or baseline. Many tests can trigger false alerts. Investigate meaningful shifts and tie alarms to action.

If the mobile share moves from 20% to 70%, feature-distribution alarms can trigger before any labels mature. First rule out an instrumentation change. Compare prediction scores by device and later calculate performance with matched label windows. Input drift may be benign when the model remains well-calibrated on both groups.

**Worked process — A distribution shift metric compares matched bins**

![A distribution shift metric compares matched bins. Reference shares=(.5,.5); current=(.8,.2); both use the same bins. PSI=Σ(q−p)ln(q/p)=.3ln(1.6)−.3ln(.4)=.3ln(4)=.415888. Investigate the shifted population and instrumentation, then check outcome quality once labels mature.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/192-data-drift-detection-worked-calculation.png)

Reference shares=[.5,.5]; current=[.8,.2]; both use the same bins.

Define bins from an allowed reference, count current observations, apply a stated zero-probability policy, and compute the divergence-like summary.

PSI=Σ(q−p)ln(q/p)=.3ln(1.6)−.3ln(.4)=.3ln(4)=.415888.

Investigate the shifted population and instrumentation, then check outcome quality once labels mature.

**When this helps.** Use sample counts, stable bins, and per-feature traces to interpret an alert.

**Check before applying.** A large shift statistic does not by itself prove model failure. Thresholds and smoothing require validation under the actual sampling process.


<a id="model-drift-detection"></a>
### 11.3 · Model Drift Detection

![Monitor changes in prediction error, calibration, or decision performance. Without representative labels, shifts in scores are warning signs rather than confirmed quality loss.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/052-model-drift-detection.png)

Monitor changes in prediction error, calibration, or decision performance. Without representative labels, shifts in scores are warning signs rather than confirmed quality loss.


<a id="alerting"></a>
### 11.4 · Alerting

![Define an owner, response deadline, and threshold for each alert. Combine the size and persistence of a change to avoid alert fatigue. Include the relevant dashboard and runbook.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/053-alerting.png)

Define an owner, response deadline, and threshold for each alert. Combine the size and persistence of a change to avoid alert fatigue. Include the relevant dashboard and runbook.


<a id="a-b-testing"></a>
### 11.5 · A B Testing

![Randomly assign suitable units and compare a predefined outcome. Keep guardrails and exposure records. A canary detects failures during release, while a well-designed experiment estimates causal effects.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/054-a-b-testing.png)

Randomly assign suitable units and compare a predefined outcome. Keep guardrails and exposure records. A canary detects failures during release, while a well-designed experiment estimates causal effects.


<a id="training-serving-skew"></a>
### 11.6 · Training Serving Skew

![Compare the raw inputs and transformed features for identical events offline and online. Timezones, schema defaults, category mappings, and timestamps are common sources of measured mismatch.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/055-training-serving-skew.png)

Compare the raw inputs and transformed features for identical events offline and online. Timezones, schema defaults, category mappings, and timestamps are common sources of measured mismatch.


<a id="delayed-labels-and-feedback-loops"></a>
### 11.7 · Delayed Labels and Feedback Loops

![Judge outcomes only after the label window closes. Predictions may change behaviour and which outcomes are observed. Keep exposure and action logs to separate feedback from natural change.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/056-delayed-labels-and-feedback-loops.png)

Judge outcomes only after the label window closes. Predictions may change behaviour and which outcomes are observed. Keep exposure and action logs to separate feedback from natural change.


<a id="data-vs-concept-drift-and-action-thresholds"></a>
### 11.8 · Data vs Concept Drift and Action Thresholds

![Data drift changes the feature distribution. Concept drift changes the relationship between inputs and outcomes. Use a trigger appropriate to each, such as investigating a broken unit before scheduling a retrain.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/057-data-vs-concept-drift-and-action-thresholds.png)

Data drift changes the feature distribution. Concept drift changes the relationship between inputs and outcomes. Use a trigger appropriate to each, such as investigating a broken unit before scheduling a retrain.

An area used to predict high demand from price and room count. After a transit line opens, older relationships between price and demand may change even at similar input values. Compare outcome residuals and calibration by cohort once new labels arrive. Use that evidence to decide whether to refresh training or change the feature set.


<a id="incident-triage-runbooks-and-postmortems"></a>
### 11.9 · Incident Triage Runbooks and Postmortems

![Triage user impact, check recent releases and dependencies, then contain the issue. Record timeline, root cause, and prevention tasks. Keep the runbook executable by someone unfamiliar with training.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/058-incident-triage-runbooks-and-postmortems.png)

Triage user impact, check recent releases and dependencies, then contain the issue. Record timeline, root cause, and prevention tasks. Keep the runbook executable by someone unfamiliar with training.


<a id="retraining-triggers-and-promotion-gates"></a>
### 11.10 · Retraining Triggers and Promotion Gates

![Trigger a candidate run when freshness or quality evidence warrants it. Promote only after validation against the baseline, subgroup gates, latency, and rollout readiness. A trigger is permission to evaluate, not automatic promotion.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/059-retraining-triggers-and-promotion-gates.png)

Trigger a candidate run when freshness or quality evidence warrants it. Promote only after validation against the baseline, subgroup gates, latency, and rollout readiness. A trigger is permission to evaluate, not automatic promotion.


<a id="ci-cd-for-ml"></a>
## 12 · CI CD for ML

Automate reproducibility and contract checks separately from promotion. Code, data, and model changes can fail in distinct ways, so use a gate appropriate to each.


<a id="continuous-integration"></a>
### 12.1 · Continuous Integration

![Test feature functions, data assumptions, and service interfaces on each relevant change. Run a small deterministic sample to catch wiring errors before allocating a full training job.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/061-continuous-integration.png)

Test feature functions, data assumptions, and service interfaces on each relevant change. Run a small deterministic sample to catch wiring errors before allocating a full training job.


<a id="continuous-training"></a>
### 12.2 · Continuous Training

![Rebuild candidates from a versioned dataset and code on a schedule or signal. Record the same metrics on comparable splits, and keep promotion conditional on quality and policy.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/062-continuous-training.png)

Rebuild candidates from a versioned dataset and code on a schedule or signal. Record the same metrics on comparable splits, and keep promotion conditional on quality and policy.


<a id="continuous-deployment"></a>
### 12.3 · Continuous Deployment

![Release a validated, versioned unit through staging and progressive rollout. Automate rollback on agreed service signals where safe, and log the exact versions seen by users.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/063-continuous-deployment.png)

Release a validated, versioned unit through staging and progressive rollout. Automate rollback on agreed service signals where safe, and log the exact versions seen by users.


<a id="github-actions"></a>
### 12.4 · GitHub Actions

![Use workflows to run checks and package reproducible artifacts on review. Give jobs least privilege, pin key dependencies, and keep deployment secrets restricted to the relevant environment.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/064-github-actions.png)

Use workflows to run checks and package reproducible artifacts on review. Give jobs least privilege, pin key dependencies, and keep deployment secrets restricted to the relevant environment.


<a id="data-model-and-api-contract-tests"></a>
### 12.5 · Data Model and API Contract Tests

![Check schema, allowed values, feature timing, and response format. Include known raw inputs with expected prediction tolerances so numerical or encoding changes are detectable.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/065-data-model-and-api-contract-tests.png)

Check schema, allowed values, feature timing, and response format. Include known raw inputs with expected prediction tolerances so numerical or encoding changes are detectable.


<a id="model-quality-and-latency-release-gates"></a>
### 12.6 · Model Quality and Latency Release Gates

![Example: require MAE no worse than baseline on critical slices and p95 below the response budget at representative load. Compare with confidence and sample size rather than a single unstable score.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/066-model-quality-and-latency-release-gates.png)

Example: require MAE no worse than baseline on critical slices and p95 below the response budget at representative load. Compare with confidence and sample size rather than a single unstable score.


<a id="infrastructure-as-code-and-secrets-management"></a>
### 12.7 · Infrastructure as Code and Secrets Management

![Version declarative infrastructure so stages are comparable. Store credentials in a secret manager and inject them at runtime. Review access and rotation separately from model changes.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/067-infrastructure-as-code-and-secrets-management.png)

Version declarative infrastructure so stages are comparable. Store credentials in a secret manager and inject them at runtime. Review access and rotation separately from model changes.


<a id="reproduce-a-training-run-from-tracked-artifacts"></a>
### 12.8 · Reproduce a Training Run from Tracked Artifacts

![Take a recorded run ID, retrieve data and code versions, rebuild the environment, and repeat fitting. Compare scores within a documented tolerance. Investigate differences before trusting the registry.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/068-reproduce-a-training-run-from-tracked-artifacts.png)

Take a recorded run ID, retrieve data and code versions, rebuild the environment, and repeat fitting. Compare scores within a documented tolerance. Investigate differences before trusting the registry.


<a id="feature-stores"></a>
## 13 · Feature Stores

Use a feature store when teams repeatedly need the same defined features for historical training and online prediction. A small application with one stable consumer may only need shared transformations and tested data access.


<a id="what-is-feature-store"></a>
### 13.1 · What is Feature Store

![A feature store can provide definitions, historical retrieval, and sometimes online access. It still depends on correct timestamps, source contracts, and freshness.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/070-what-is-feature-store.png)

A feature store can provide definitions, historical retrieval, and sometimes online access. It still depends on correct timestamps, source contracts, and freshness.


<a id="feast"></a>
### 13.2 · Feast

![Use Feast as an example of defining reusable features and retrieving them for training or serving. Verify timestamp semantics on examples rather than assuming a tool can infer what was available.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/071-feast.png)

Use Feast as an example of defining reusable features and retrieving them for training or serving. Verify timestamp semantics on examples rather than assuming a tool can infer what was available.


<a id="tecton"></a>
### 13.3 · Tecton

![Use Tecton as another feature-platform example. Evaluate whether managed materialization and freshness meet your use case, including cost and how you would export definitions.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/072-tecton.png)

Use Tecton as another feature-platform example. Evaluate whether managed materialization and freshness meet your use case, including cost and how you would export definitions.


<a id="point-in-time-correctness-and-as-of-joins"></a>
### 13.4 · Point in Time Correctness and As Of Joins

![For a prediction at time t, join the most recent feature that was available by t. For late-arriving data, event time alone may be insufficient. A feature recorded tomorrow leaks even if it describes yesterday.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/073-point-in-time-correctness-and-as-of-joins.png)

For a prediction at time t, join the most recent feature that was available by t. For late-arriving data, event time alone may be insufficient. A feature recorded tomorrow leaks even if it describes yesterday.


<a id="offline-online-consistency-and-feature-freshness"></a>
### 13.5 · Offline Online Consistency and Feature Freshness

![Compare matched requests against offline recomputation and record feature age. A correct cached value can be too stale for real-time use, so define freshness and a fallback.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/074-offline-online-consistency-and-feature-freshness.png)

Compare matched requests against offline recomputation and record feature age. A correct cached value can be too stale for real-time use, so define freshness and a fallback.


<a id="llmops"></a>
## 14 · LLMOps

Release the model alongside its prompt, retrieval settings, policy, and tool permissions. Evaluate the full workflow. A vendor model identifier alone cannot explain why outputs changed.


<a id="llmops-fundamentals"></a>
### 14.1 · LLMOps Fundamentals

Start with a representative task set, response contract, and fallback. Measure the task outcome, serving effort, and quality across examples, then record changes to every dependency.


<a id="what-is-llmops"></a>
#### 14.1.1 · What is LLMOps

![LLMOps is the work of operating language-model systems, including prompts, sources, permissions, and generated answers. A correct token stream can still be factually wrong or violate a task constraint.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/077-what-is-llmops.png)

LLMOps is the work of operating language-model systems, including prompts, sources, permissions, and generated answers. A correct token stream can still be factually wrong or violate a task constraint.


<a id="llmops-vs-mlops"></a>
#### 14.1.2 · LLMOps vs MLOps

![Both use versioning, reliable releases, and monitoring. GenAI additionally needs evaluation of unstructured decisions, citations, model context, and steps that call external tools.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/078-llmops-vs-mlops.png)

Both use versioning, reliable releases, and monitoring. GenAI additionally needs evaluation of unstructured decisions, citations, model context, and steps that call external tools.


<a id="llm-lifecycle-management"></a>
#### 14.1.3 · LLM Lifecycle Management

![Curate evaluation examples, choose prompts and models, release a versioned candidate, and investigate traces and feedback. Feed reviewed failures into the next test set, while retaining an untouched set.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/079-llm-lifecycle-management.png)

Curate evaluation examples, choose prompts and models, release a versioned candidate, and investigate traces and feedback. Feed reviewed failures into the next test set, while retaining an untouched set.


<a id="challenges-in-llm-production"></a>
#### 14.1.4 · Challenges in LLM Production

![Outputs can vary, labels often require judgment, and long requests increase latency and cost. Reproduce failure cases with the prompt, model, retrieved evidence, and decoding settings recorded.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/080-challenges-in-llm-production.png)

Outputs can vary, labels often require judgment, and long requests increase latency and cost. Reproduce failure cases with the prompt, model, retrieved evidence, and decoding settings recorded.


<a id="llm-deployment"></a>
### 14.2 · LLM Deployment

Choose model and runtime together. Compare answer quality, token budgets, memory, concurrency, and data location. Use representative short and long prompts.


<a id="deployment-strategies-2"></a>
#### 14.2.1 · Deployment Strategies

Start with the least complicated arrangement that meets quality and privacy requirements. Compare API, self-hosting, edge, or hybrid by the complete cost and failure profile.


<a id="api-based-deployment"></a>
##### 14.2.1.1 · API Based Deployment

![A hosted endpoint reduces infrastructure ownership. Measure rate limits, region, model changes, and cost per successful task. Define what to do when requests are throttled or an endpoint is down.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/083-api-based-deployment.png)

A hosted endpoint reduces infrastructure ownership. Measure rate limits, region, model changes, and cost per successful task. Define what to do when requests are throttled or an endpoint is down.


<a id="self-hosted-llms"></a>
##### 14.2.1.2 · Self Hosted LLMs

![Running your own service gives control over model version, data handling, and batching. It also requires capacity planning, runtime maintenance, and a support path for accelerator failures.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/084-self-hosted-llms.png)

Running your own service gives control over model version, data handling, and batching. It also requires capacity planning, runtime maintenance, and a support path for accelerator failures.


<a id="edge-deployment-2"></a>
##### 14.2.1.3 · Edge Deployment

![Use a compact model locally when network use or round-trip latency is unacceptable. Test hardware limits and compare quality on tasks your local model will actually see.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/085-edge-deployment-2.png)

Use a compact model locally when network use or round-trip latency is unacceptable. Test hardware limits and compare quality on tasks your local model will actually see.


<a id="hybrid-deployment"></a>
##### 14.2.1.4 · Hybrid Deployment

![Route routine cases to a lighter model and escalate difficult or uncertain cases. Measure routing precision and cost, because a poor gate can hide quality losses.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/086-hybrid-deployment.png)

Route routine cases to a lighter model and escalate difficult or uncertain cases. Measure routing precision and cost, because a poor gate can hide quality losses.


<a id="serving-infrastructure"></a>
#### 14.2.2 · Serving Infrastructure

Choose the engine for model compatibility, serving workload, and observable behaviour. Measure first-token time, generation rate, and request-level latency on identical inputs.


<a id="vllm"></a>
##### 14.2.2.1 · vLLM

![vLLM illustrates a serving engine that manages KV-cache memory and batches requests during generation. Benchmark throughput and latency jointly on your prompt-length distribution. vLLM documentation](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/088-vllm.png)

vLLM illustrates a serving engine that manages KV-cache memory and batches requests during generation. Benchmark throughput and latency jointly on your prompt-length distribution. [vLLM documentation](https://docs.vllm.ai/)


<a id="text-generation-inference"></a>
##### 14.2.2.2 · Text Generation Inference

![TGI is a deployment example for serving text generation with batching. Its maintainers describe it as in maintenance mode, so verify support before a new rollout. Hugging Face upstream notice](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/089-text-generation-inference.png)

TGI is a deployment example for serving text generation with batching. Its maintainers describe it as in maintenance mode, so verify support before a new rollout. [Hugging Face upstream notice](https://github.com/huggingface/text-generation-inference)


<a id="ray-serve"></a>
##### 14.2.2.3 · Ray Serve

![Use Ray Serve to model a pipeline as separate deployments, such as routing, retrieval, and generation. Independent scaling helps when stages have different load profiles. Measure networking and queue overhead.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/090-ray-serve.png)

Use Ray Serve to model a pipeline as separate deployments, such as routing, retrieval, and generation. Independent scaling helps when stages have different load profiles. Measure networking and queue overhead.


<a id="triton-for-llms"></a>
##### 14.2.2.4 · Triton for LLMs

![Triton is a server that can host supported generation backends with declared model configuration. Check which backend owns batching, scheduling, and sequence state before setting limits. NVIDIA model configuration](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/091-triton-for-llms.png)

Triton is a server that can host supported generation backends with declared model configuration. Check which backend owns batching, scheduling, and sequence state before setting limits. [NVIDIA model configuration](https://docs.nvidia.com/deeplearning/triton-inference-server/user-guide/docs/user_guide/model_configuration.html)


<a id="load-balancing"></a>
#### 14.2.3 · Load Balancing

![Distribute requests using load signals that capture generation work and memory, rather than request count alone. Long prompts and outputs can make equal request counts produce unequal queues.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/092-load-balancing.png)

Distribute requests using load signals that capture generation work and memory, rather than request count alone. Long prompts and outputs can make equal request counts produce unequal queues.


<a id="auto-scaling"></a>
#### 14.2.4 · Auto Scaling

![Toy workload spikes faster than the ready replica count can respond, creating a temporary capacity gap. Each line is relative to its own pre-spike baseline.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/093-auto-scaling.png)

Scale on waiting work, latency, or token demand. Account for slow model startup and use capacity floors where bursts matter. More replicas will not fix an upstream bottleneck.

With 2 ready replicas at normal traffic, a spike to triple the normal workload may need 6 if capacity scales approximately linearly. A loaded model can take minutes to initialize, so use ready replica counts and queue time to measure the gap. Forecast known bursts, keep a minimum warm pool where needed, and replay a spike to verify the tail-latency objective.


<a id="prompt-management"></a>
### 14.3 · Prompt Management

Treat a prompt as source code. Give it version, author, objective, examples, and an evaluation report. Review prompts alongside retrieval and model changes.


<a id="prompt-versioning"></a>
#### 14.3.1 · Prompt Versioning

![Attach a prompt ID to each trace. Version significant changes in instructions, formatting, and examples, including variables and output schemas that could alter behavior.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/095-prompt-versioning.png)

Attach a prompt ID to each trace. Version significant changes in instructions, formatting, and examples, including variables and output schemas that could alter behavior.


<a id="prompt-templates"></a>
#### 14.3.2 · Prompt Templates

![Use explicit placeholders and separate user-supplied content from instructions as much as the interface permits. Test escaping, missing values, schema constraints, and long inputs.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/096-prompt-templates.png)

Use explicit placeholders and separate user-supplied content from instructions as much as the interface permits. Test escaping, missing values, schema constraints, and long inputs.


<a id="prompt-registry"></a>
#### 14.3.3 · Prompt Registry

![Keep approved versions, owners, compatible models, evaluation results, and a rollback alias in one place. Branching templates should have a clear record of which tasks each handles.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/097-prompt-registry.png)

Keep approved versions, owners, compatible models, evaluation results, and a rollback alias in one place. Branching templates should have a clear record of which tasks each handles.


<a id="a-b-testing-prompts"></a>
#### 14.3.4 · A B Testing Prompts

![Assign at the user or conversation level if repeated turns can interfere. Keep the model and retrieval fixed when isolating a prompt change. Collect both task outcomes and guardrails.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/098-a-b-testing-prompts.png)

Assign at the user or conversation level if repeated turns can interfere. Keep the model and retrieval fixed when isolating a prompt change. Collect both task outcomes and guardrails.


<a id="prompt-monitoring"></a>
#### 14.3.5 · Prompt Monitoring

![Check invalid formats, disagreement on reviewed examples, refusal rates, and task failures by prompt version. Avoid logging complete sensitive conversations just to reproduce errors.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/099-prompt-monitoring.png)

Check invalid formats, disagreement on reviewed examples, refusal rates, and task failures by prompt version. Avoid logging complete sensitive conversations just to reproduce errors.


<a id="context-management"></a>
### 14.4 · Context Management

Choose the evidence and conversation state the model needs. Longer context can increase cost and distract from relevant facts. Keep a token budget and source identifiers.


<a id="context-window-management"></a>
#### 14.4.1 · Context Window Management

![Reserve space for output and include high-priority instructions and evidence first. Truncate with a clear rule and tell users when limitations affect the response.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/101-context-window-management.png)

Reserve space for output and include high-priority instructions and evidence first. Truncate with a clear rule and tell users when limitations affect the response.


<a id="context-compression"></a>
#### 14.4.2 · Context Compression

![Summarize, filter, or extract relevant pieces to save tokens. Validate that compression preserves details needed for citations and rare cases. Keep pointers to original passages.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/102-context-compression.png)

Summarize, filter, or extract relevant pieces to save tokens. Validate that compression preserves details needed for citations and rare cases. Keep pointers to original passages.


<a id="long-context-strategies"></a>
#### 14.4.3 · Long Context Strategies

![Compare full context with targeted retrieval on evidence placement and long-document tasks. A longer allowed window does not guarantee effective use of every passage.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/103-long-context-strategies.png)

Compare full context with targeted retrieval on evidence placement and long-document tasks. A longer allowed window does not guarantee effective use of every passage.


<a id="context-caching"></a>
#### 14.4.4 · Context Caching

![Reuse a shared input prefix where supported. Key it by context version and permission scope. Caching a prefix saves repeated processing, while response caching stores a completed answer.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/104-context-caching.png)

Reuse a shared input prefix where supported. Key it by context version and permission scope. Caching a prefix saves repeated processing, while response caching stores a completed answer.


<a id="llm-monitoring"></a>
### 14.5 · LLM Monitoring

Track speed, queue pressure, cost, quality, and user outcomes separately. To diagnose a regression, slice by model, prompt, task, input length, and dependency version.


<a id="performance-metrics"></a>
#### 14.5.1 · Performance Metrics

Track end-to-end latency plus where it accumulates. First-token latency reflects prefill and queueing, while generation throughput reflects ongoing decoding.


<a id="latency-p50-p95-p99"></a>
##### 14.5.1.1 · Latency P50 P95 P99

![p50 is the median, p95 and p99 reveal tail delays. Report throughput and concurrency alongside them, and segment unusually long requests instead of hiding tails in the mean.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/107-latency-p50-p95-p99.png)

p50 is the median, p95 and p99 reveal tail delays. Report throughput and concurrency alongside them, and segment unusually long requests instead of hiding tails in the mean.


<a id="throughput"></a>
##### 14.5.1.2 · Throughput

![Measure completed requests or useful tokens per unit time at a quality and latency target. High tokens per second can coexist with poor user experience if queue delays grow.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/108-throughput.png)

Measure completed requests or useful tokens per unit time at a quality and latency target. High tokens per second can coexist with poor user experience if queue delays grow.

**Worked process — Capacity must be compared with offered work and measured latency**

![Capacity must be compared with offered work and measured latency. Two replicas each sustain 40 requests/s under a measured latency target; demand=100/s. Available capacity=2×40=80/s. Backlog grows at 100−80=20/s while those rates persist. After 30 seconds, expected net queue growth is about 600 requests under this fluid approximation.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/190-throughput-worked-calculation.png)

Two replicas each sustain 40 requests/s under a measured latency target; demand=100/s.

Measure service capacity at the intended workload, compare it with incoming work, and inspect queue growth before deciding whether to add capacity or reduce work.

Available capacity=2×40=80/s. Backlog grows at 100−80=20/s while those rates persist.

After 30 seconds, expected net queue growth is about 600 requests under this fluid approximation.

**When this helps.** Scale or shed work according to measured deadlines and cold-start behavior. Retest because per-replica capacity may change under shared dependencies.

**Check before applying.** The approximation assumes stable arrival and service rates and no queue limit. Actual tail latency depends on variability, batching, and dependencies.


<a id="time-to-first-token"></a>
##### 14.5.1.3 · Time to First Token

![Measure from request arrival to the first generated token seen by the caller. Split upstream, queue, and prefill time so you know which bottleneck to address.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/109-time-to-first-token.png)

Measure from request arrival to the first generated token seen by the caller. Split upstream, queue, and prefill time so you know which bottleneck to address.


<a id="tokens-per-second"></a>
##### 14.5.1.4 · Tokens per Second

![Measure output decoding speed after generation starts, using a documented convention. Compare the same hardware and workloads. Fast streaming can still be unhelpful if responses are much longer than necessary.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/110-tokens-per-second.png)

Measure output decoding speed after generation starts, using a documented convention. Compare the same hardware and workloads. Fast streaming can still be unhelpful if responses are much longer than necessary.


<a id="cost-tracking"></a>
#### 14.5.2 · Cost Tracking

Attribute model, retrieval, tool, and infrastructure costs to tasks. Optimize cost per successful task, which accounts for retries and failed or abandoned attempts.


<a id="token-usage-monitoring"></a>
##### 14.5.2.1 · Token Usage Monitoring

![Track input, output, and cached tokens separately. Inspect long-tail users or workflows and attribute spikes to the model, prompt, or retrieval path.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/112-token-usage-monitoring.png)

Track input, output, and cached tokens separately. Inspect long-tail users or workflows and attribute spikes to the model, prompt, or retrieval path.


<a id="api-cost-analysis"></a>
##### 14.5.2.2 · API Cost Analysis

![Estimate cost using recorded input and output counts and the configured pricing. Track caching, retry, and tool charges if applicable. Use current contracted rates when budgeting.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/113-api-cost-analysis.png)

Estimate cost using recorded input and output counts and the configured pricing. Track caching, retry, and tool charges if applicable. Use current contracted rates when budgeting.


<a id="cost-per-request"></a>
##### 14.5.2.3 · Cost per Request

![For an illustrative pricing formula, multiply input and output tokens by their unit prices and add tool and infrastructure costs. Aggregate p50 and tail cost by task, and report cost per success.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/114-cost-per-request.png)

For an illustrative pricing formula, multiply input and output tokens by their unit prices and add tool and infrastructure costs. Aggregate p50 and tail cost by task, and report cost per success.

**Worked process — A cost estimate multiplies usage by a declared rate**

![A cost estimate multiplies usage by a declared rate. Hypothetical input rate=$1 per million tokens; output rate=$4 per million. One request uses 2000 input and 500 output tokens. Input cost=2000/1e6×1=$.002. Output cost=500/1e6×4=$.002. Total=$.004. At 10,000 identical successful requests, base token cost=$40 before retries and other services.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/193-cost-per-request-worked-calculation.png)

Hypothetical input rate=$1 per million tokens; output rate=$4 per million. One request uses 2000 input and 500 output tokens.

Count the components billed under the chosen pricing contract, multiply each by its rate, and aggregate across retries and requests.

Input cost=2000/1e6×1=$.002. Output cost=500/1e6×4=$.002. Total=$.004.

At 10,000 identical successful requests, base token cost=$40 before retries and other services.

**When this helps.** Use this method with the actual rates and measured usage for a budget comparison.

**Check before applying.** The rates are hypothetical arithmetic inputs. Cache accounting, tools, retries, hosting, and taxes can change a real bill.


<a id="budget-alerting"></a>
##### 14.5.2.4 · Budget Alerting

![Use per-request and rolling budget controls. Alert on meaningful deviations and define throttling or routing behavior. Make cost limits visible so declines in answer quality are traceable.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/115-budget-alerting.png)

Use per-request and rolling budget controls. Alert on meaningful deviations and define throttling or routing behavior. Make cost limits visible so declines in answer quality are traceable.


<a id="quality-monitoring"></a>
#### 14.5.3 · Quality Monitoring

Combine reviewed examples, checkable output properties, and sampling of live cases. Track task and subgroup results, and quantify changes before adjusting the system.


<a id="response-quality-metrics"></a>
##### 14.5.3.1 · Response Quality Metrics

![Use a rubric for correctness, completeness, evidence, and instruction adherence. Use automated checks for schemas and citations where possible, and calibrate subjective ratings with reviewers.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/117-response-quality-metrics.png)

Use a rubric for correctness, completeness, evidence, and instruction adherence. Use automated checks for schemas and citations where possible, and calibrate subjective ratings with reviewers.


<a id="hallucination-detection"></a>
##### 14.5.3.2 · Hallucination Detection

![Evaluate claims against authorized supporting evidence and allow a clear abstention. A missing passage is a reason to investigate evidence coverage. It does not necessarily prove the claim is false.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/118-hallucination-detection.png)

Evaluate claims against authorized supporting evidence and allow a clear abstention. A missing passage is a reason to investigate evidence coverage. It does not necessarily prove the claim is false.


<a id="toxicity-detection"></a>
##### 14.5.3.3 · Toxicity Detection

![Evaluate outputs against policy with context-aware checks and reviewed examples. Track false blocks and missed issues by language and audience.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/119-toxicity-detection.png)

Evaluate outputs against policy with context-aware checks and reviewed examples. Track false blocks and missed issues by language and audience.


<a id="factuality-checking"></a>
##### 14.5.3.4 · Factuality Checking

![Break an answer into claims and inspect reliable sources that support or contradict them. Exact string matches can miss paraphrases, and credible citations can still be irrelevant.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/120-factuality-checking.png)

Break an answer into claims and inspect reliable sources that support or contradict them. Exact string matches can miss paraphrases, and credible citations can still be irrelevant.


<a id="user-feedback-tracking"></a>
##### 14.5.3.5 · User Feedback Tracking

![Record feedback with task type and version. Positive ratings may reflect style instead of accuracy. Sample unsolicited failures, and avoid treating feedback as representative of all users.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/121-user-feedback-tracking.png)

Record feedback with task type and version. Positive ratings may reflect style instead of accuracy. Sample unsolicited failures, and avoid treating feedback as representative of all users.


<a id="usage-analytics"></a>
#### 14.5.4 · Usage Analytics

Track adoption and completion by task and version. Measure privacy-preserving aggregates and distinguish returning users from repeated retries.


<a id="request-patterns"></a>
##### 14.5.4.1 · Request Patterns

![Inspect volume, length distribution, and peak concurrency. Spot retry storms and demand shifts. Use the distributions to size testing and budget assumptions.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/123-request-patterns.png)

Inspect volume, length distribution, and peak concurrency. Spot retry storms and demand shifts. Use the distributions to size testing and budget assumptions.


<a id="user-behavior"></a>
##### 14.5.4.2 · User Behavior

![Observe whether users finish, correct, rephrase, or abandon a task. A high retry rate can indicate weak answers or a confusing interface, so inspect representative traces.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/124-user-behavior.png)

Observe whether users finish, correct, rephrase, or abandon a task. A high retry rate can indicate weak answers or a confusing interface, so inspect representative traces.


<a id="feature-usage"></a>
##### 14.5.4.3 · Feature Usage

![Track flows that are actually invoked and task completion after use. A frequently clicked feature may still be difficult to finish. Compare adoption with success.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/125-feature-usage.png)

Track flows that are actually invoked and task completion after use. A frequently clicked feature may still be difficult to finish. Compare adoption with success.


<a id="observability"></a>
#### 14.5.5 · Observability

Connect logs, metrics, and traces with request and version IDs. A reliable trace can show whether failure began in routing, retrieval, generation, or a tool result.


<a id="logging"></a>
##### 14.5.5.1 · Logging

![Record structured metadata such as status, latency, versions, and error class. Redact sensitive content and set a retention policy. Make enough records available to reproduce failures safely.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/127-logging.png)

Record structured metadata such as status, latency, versions, and error class. Redact sensitive content and set a retention policy. Make enough records available to reproduce failures safely.


<a id="tracing"></a>
##### 14.5.5.2 · Tracing

![Trace each important call and dependency with timing and result metadata. Correlate a poor answer with the evidence retrieved and tool actions taken, using redaction and access control.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/128-tracing.png)

Trace each important call and dependency with timing and result metadata. Correlate a poor answer with the evidence retrieved and tool actions taken, using redaction and access control.


<a id="dashboards"></a>
##### 14.5.5.3 · Dashboards

![Organize dashboards around questions: is the service up, is quality acceptable, and did cost change? Provide a baseline, time range, and ownership for each metric.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/129-dashboards.png)

Organize dashboards around questions: is the service up, is quality acceptable, and did cost change? Provide a baseline, time range, and ownership for each metric.


<a id="llm-optimization"></a>
### 14.6 · LLM Optimization

Profile prefill, decoding, memory, and queue wait first. Improve the limiting resource, then evaluate quality, latency, and cost again on representative traffic.


<a id="inference-optimization"></a>
#### 14.6.1 · Inference Optimization

Compare runtime or model changes under the same latency budget and input lengths. Changes such as batching and quantization can trade memory or speed for tail latency or quality.


<a id="quantization-2"></a>
##### 14.6.1.1 · Quantization

Lower precision can let a larger model fit or increase concurrency. Measure quality on harder tasks and benchmark actual kernels. Weight-only and activation quantization have different runtime implications.

→ Model Deployment for the basics


<a id="int8-quantization"></a>
###### 14.6.1.1.1 · INT8 Quantization

![Eight-bit numeric representations can reduce weight memory. The benefits depend on the model, quantization scheme, kernel, and hardware. Check difficult task slices before deployment.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/133-int8-quantization.png)

Eight-bit numeric representations can reduce weight memory. The benefits depend on the model, quantization scheme, kernel, and hardware. Check difficult task slices before deployment.


<a id="int4-quantization"></a>
###### 14.6.1.1.2 · INT4 Quantization

![Four-bit weights can save more memory than INT8, often with a larger precision tradeoff. Benchmark length-heavy and reasoning tasks and inspect whether hardware can serve the chosen layout efficiently.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/134-int4-quantization.png)

Four-bit weights can save more memory than INT8, often with a larger precision tradeoff. Benchmark length-heavy and reasoning tasks and inspect whether hardware can serve the chosen layout efficiently.


<a id="gptq"></a>
###### 14.6.1.1.3 · GPTQ

![GPTQ is a post-training weight quantization approach that uses calibration information to limit output distortion. Test model quality and runtime compatibility before choosing a checkpoint.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/135-gptq.png)

GPTQ is a post-training weight quantization approach that uses calibration information to limit output distortion. Test model quality and runtime compatibility before choosing a checkpoint.


<a id="awq"></a>
###### 14.6.1.1.4 · AWQ

![AWQ is activation-aware weight quantization that uses calibration examples to protect weights important to observed activations. Compare against other checkpoints on your actual task distribution and serving engine.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/136-awq.png)

AWQ is activation-aware weight quantization that uses calibration examples to protect weights important to observed activations. Compare against other checkpoints on your actual task distribution and serving engine.


<a id="pruning-2"></a>
##### 14.6.1.2 · Pruning

![Removing parameters or structured components can cut work if the runtime exploits the resulting structure. Validate language and long-tail capabilities, and profile before claiming latency improvement.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/137-pruning-2.png)

Removing parameters or structured components can cut work if the runtime exploits the resulting structure. Validate language and long-tail capabilities, and profile before claiming latency improvement.

→ Model Deployment → Model Optimization


<a id="knowledge-distillation-2"></a>
##### 14.6.1.3 · Knowledge Distillation

![Train a smaller model on suitable teacher signals to preserve task performance at lower cost. Check teacher errors and independent labels because copying an answer can copy its weaknesses.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/138-knowledge-distillation-2.png)

Train a smaller model on suitable teacher signals to preserve task performance at lower cost. Check teacher errors and independent labels because copying an answer can copy its weaknesses.

→ Model Deployment → Model Optimization


<a id="speculative-decoding"></a>
##### 14.6.1.4 · Speculative Decoding

![A faster draft model proposes tokens and a target model verifies them. Some verification schemes preserve the target distribution. Gains depend on acceptance rate and verification overhead.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/139-speculative-decoding.png)

A faster draft model proposes tokens and a target model verifies them. Some verification schemes preserve the target distribution. Gains depend on acceptance rate and verification overhead.


<a id="caching-strategies"></a>
#### 14.6.2 · Caching Strategies

Match the cache to the dependency: KV for prior token state, response cache for a repeated request, semantic cache for approximately equivalent meaning. Treat permission and versioning as part of correctness.


<a id="kv-cache"></a>
##### 14.6.2.1 · KV Cache

![Store keys and values for previous tokens so each step can reuse attention state. Long contexts and concurrent requests consume memory. Measure cache pressure and eviction effects.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/141-kv-cache.png)

Store keys and values for previous tokens so each step can reuse attention state. Long contexts and concurrent requests consume memory. Measure cache pressure and eviction effects.


<a id="response-caching"></a>
##### 14.6.2.2 · Response Caching

![Reuse an answer for an identical request only when model, prompt, source freshness, and permissions match. Avoid caching outputs based on personalized or changing information without a safe key.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/142-response-caching.png)

Reuse an answer for an identical request only when model, prompt, source freshness, and permissions match. Avoid caching outputs based on personalized or changing information without a safe key.


<a id="semantic-caching"></a>
##### 14.6.2.3 · Semantic Caching

![Reuse answers for requests judged equivalent by similarity and additional checks. False matches can be costly on facts, dates, and user-specific results, so use a conservative scope and validate it.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/143-semantic-caching.png)

Reuse answers for requests judged equivalent by similarity and additional checks. False matches can be costly on facts, dates, and user-specific results, so use a conservative scope and validate it.


<a id="cache-invalidation"></a>
##### 14.6.2.4 · Cache Invalidation

![Invalidate entries when source versions, prompts, model behaviour, or permissions change. Test deletion and revocation rather than waiting for cache expiry in sensitive workflows.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/144-cache-invalidation.png)

Invalidate entries when source versions, prompts, model behaviour, or permissions change. Test deletion and revocation rather than waiting for cache expiry in sensitive workflows.


<a id="batching"></a>
#### 14.6.3 · Batching

Batch work to share compute. Track throughput gains and queuing penalties together. Efficient settings for uniform offline work may be too slow for interactive users.


<a id="static-batching"></a>
##### 14.6.3.1 · Static Batching

![Build a batch of fixed examples before running inference. Useful offline when throughput matters and examples can wait. Length bucketing avoids padding every example to the longest one.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/146-static-batching.png)

Build a batch of fixed examples before running inference. Useful offline when throughput matters and examples can wait. Length bucketing avoids padding every example to the longest one.


<a id="dynamic-batching"></a>
##### 14.6.3.2 · Dynamic Batching

![Group arriving requests briefly before running inference. Set a maximum wait as well as a batch limit, then measure small-request latency during traffic spikes.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/147-dynamic-batching.png)

Group arriving requests briefly before running inference. Set a maximum wait as well as a batch limit, then measure small-request latency during traffic spikes.


<a id="continuous-batching"></a>
##### 14.6.3.3 · Continuous Batching

![Add new sequences and remove finished ones as generation proceeds. It can improve utilization for different output lengths. Check memory limits and tail latency under real concurrency.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/148-continuous-batching.png)

Add new sequences and remove finished ones as generation proceeds. It can improve utilization for different output lengths. Check memory limits and tail latency under real concurrency.


<a id="hardware-optimization"></a>
#### 14.6.4 · Hardware Optimization

Measure device utilization, memory, transfer overhead, and bottlenecks before scaling. For an LLM, decoding can be memory-bound even when peak arithmetic capacity is high.


<a id="gpu-optimization"></a>
##### 14.6.4.1 · GPU Optimization

![Profile memory use and bandwidth, kernel time, and data movement. Fix wasteful padding or transfers before paying for more devices.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/150-gpu-optimization.png)

Profile memory use and bandwidth, kernel time, and data movement. Fix wasteful padding or transfers before paying for more devices.


<a id="multi-gpu-strategies"></a>
##### 14.6.4.2 · Multi GPU Strategies

![Replicate for request throughput or partition model weights when a model cannot fit on one device. Communication and placement affect latency. Benchmark the topology you actually deploy.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/151-multi-gpu-strategies.png)

Replicate for request throughput or partition model weights when a model cannot fit on one device. Communication and placement affect latency. Benchmark the topology you actually deploy.


<a id="flash-attention"></a>
##### 14.6.4.3 · Flash Attention

![Optimized attention kernels reduce high-bandwidth memory traffic by tiling the exact attention computation. Refer to the Transformers chapter for the mechanism. Measure actual length, dtype, and hardware support.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/152-flash-attention.png)

Optimized attention kernels reduce high-bandwidth memory traffic by tiling the exact attention computation. Refer to the Transformers chapter for the mechanism. Measure actual length, dtype, and hardware support.

→ Transformers → Efficiency Improvements


<a id="llm-evaluation-in-production"></a>
### 14.7 · LLM Evaluation in Production

Evaluate the real orchestration alongside offline tasks. Use sampled review and checks on groundedness, policy, latency, and workflow success. Record prompt and evidence versions.


<a id="online-evaluation"></a>
#### 14.7.1 · Online Evaluation

![Sample live requests and judge results with a clear rubric or observed outcome. Live labels can be selective. Combine representative samples with a fixed regression set.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/154-online-evaluation.png)

Sample live requests and judge results with a clear rubric or observed outcome. Live labels can be selective. Combine representative samples with a fixed regression set.


<a id="a-b-testing-2"></a>
#### 14.7.2 · A B Testing

![Randomize exposure at a unit that avoids mixed experiences, define metrics and safety gates, and isolate the changed component where possible. Include cost and latency alongside quality.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/155-a-b-testing-2.png)

Randomize exposure at a unit that avoids mixed experiences, define metrics and safety gates, and isolate the changed component where possible. Include cost and latency alongside quality.


<a id="shadow-deployment"></a>
#### 14.7.3 · Shadow Deployment

![Duplicate appropriate requests to a candidate without taking its actions or showing results. Use this to check latency, formatting, and grounding before live rollout. Respect authorization and privacy when duplicating inputs.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/156-shadow-deployment.png)

Duplicate appropriate requests to a candidate without taking its actions or showing results. Use this to check latency, formatting, and grounding before live rollout. Respect authorization and privacy when duplicating inputs.

Send a copy of eligible read-only prediction traffic to a candidate, and deliver the control response to the client. Compare outputs, errors, and latency by request class. Suppress any candidate action that would create side effects. Shadow differences find potential parity problems but cannot tell you how people respond to different decisions.


<a id="human-in-the-loop"></a>
#### 14.7.4 · Human in the Loop

![Send ambiguous or consequential tasks for review. Give reviewers the source evidence, proposed action, and ability to reject or correct it. Track review time and decision consistency.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/157-human-in-the-loop.png)

Send ambiguous or consequential tasks for review. Give reviewers the source evidence, proposed action, and ability to reject or correct it. Track review time and decision consistency.


<a id="automated-evaluation"></a>
#### 14.7.5 · Automated Evaluation

![Use deterministic checks for schemas and known facts. For subjective scores, compare automated judges to humans and test evaluator stability. Do not use a single judge score to approve important releases.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/158-automated-evaluation.png)

Use deterministic checks for schemas and known facts. For subjective scores, compare automated judges to humans and test evaluator stability. Do not use a single judge score to approve important releases.


<a id="llm-security"></a>
### 14.8 · LLM Security

Protect data access and downstream actions independently of the model's generated text. Treat retrieved material and model output as untrusted. Audit permissions and keep sensitive tools behind explicit controls.


<a id="prompt-injection-defense"></a>
#### 14.8.1 · Prompt Injection Defense

![Distinguish instruction channels from retrieved content, scope tools to the task, and independently validate sensitive actions. Evaluation should confirm that untrusted content cannot bypass permissions.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/160-prompt-injection-defense.png)

Distinguish instruction channels from retrieved content, scope tools to the task, and independently validate sensitive actions. Evaluation should confirm that untrusted content cannot bypass permissions.


<a id="data-privacy"></a>
#### 14.8.2 · Data Privacy

![Minimize personal data in prompts, traces, and training sets. Record which providers and environments receive it, and implement retention and deletion across copies.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/161-data-privacy.png)

Minimize personal data in prompts, traces, and training sets. Record which providers and environments receive it, and implement retention and deletion across copies.


<a id="pii-detection-and-removal"></a>
#### 14.8.3 · PII Detection and Removal

![Detect likely identifiers before storage or transmission and replace them where the task permits. Validate recall on domain-specific formats. Automated detection is a layer, so combine it with minimization and access controls.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/162-pii-detection-and-removal.png)

Detect likely identifiers before storage or transmission and replace them where the task permits. Validate recall on domain-specific formats. Automated detection is a layer, so combine it with minimization and access controls.


<a id="access-control"></a>
#### 14.8.4 · Access Control

![Enforce user and document permissions in the application and retrieval layer. A generated answer should never confer access to sources or actions the user could not already use.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/163-access-control.png)

Enforce user and document permissions in the application and retrieval layer. A generated answer should never confer access to sources or actions the user could not already use.


<a id="rate-limiting"></a>
#### 14.8.5 · Rate Limiting

![Limit requests, tokens, or work per user and tenant. Define how the caller retries and protect both serving capacity and downstream tools from one noisy workflow.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/164-rate-limiting.png)

Limit requests, tokens, or work per user and tenant. Define how the caller retries and protect both serving capacity and downstream tools from one noisy workflow.


<a id="llm-fine-tuning-in-production"></a>
### 14.9 · LLM Fine Tuning in Production

Tune when repeated domain behaviours require a learned change and you have suitable evidence. Compare with prompt, retrieval, or workflow fixes first. Release with held-out quality and safety checks.


<a id="continuous-fine-tuning"></a>
#### 14.9.1 · Continuous Fine Tuning

![Refresh training only when behavior or data justify it. Keep curated examples, replay older requirements, compare with the prior version, and approve each candidate independently.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/166-continuous-fine-tuning.png)

Refresh training only when behavior or data justify it. Keep curated examples, replay older requirements, compare with the prior version, and approve each candidate independently.


<a id="rlhf-pipeline"></a>
#### 14.9.2 · RLHF Pipeline

![Collect comparable preference judgments, document criteria, fit a preference or reward signal where the method needs it, and compare the aligned system with a held-out set. A rising reward can still reflect shortcuts.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/167-rlhf-pipeline.png)

Collect comparable preference judgments, document criteria, fit a preference or reward signal where the method needs it, and compare the aligned system with a held-out set. A rising reward can still reflect shortcuts.


<a id="data-collection-loop"></a>
#### 14.9.3 · Data Collection Loop

![Collect failures and decisions with consent and provenance. Convert them into labeled examples, remove sensitive or duplicated records, and avoid contaminating independent evaluation data.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/168-data-collection-loop.png)

Collect failures and decisions with consent and provenance. Convert them into labeled examples, remove sensitive or duplicated records, and avoid contaminating independent evaluation data.


<a id="model-update-strategy"></a>
#### 14.9.4 · Model Update Strategy

![Compare candidate and incumbent on versioned datasets and live guardrails. Use staged release and keep a tested reversal path. Changes to the model and prompt may need separate comparisons.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/169-model-update-strategy.png)

Compare candidate and incumbent on versioned datasets and live guardrails. Use staged release and keep a tested reversal path. Changes to the model and prompt may need separate comparisons.


<a id="rag-in-production"></a>
### 14.10 · RAG in Production

Release indexing, query processing, ranking, and answer generation as related components. Track freshness, authorized retrieval, support for generated claims, and abstention.


<a id="rag-pipeline-deployment"></a>
#### 14.10.1 · RAG Pipeline Deployment

![Version ingestion, chunks, embeddings, retrieval settings, and prompts. Test end-to-end from source update to citation and keep older compatible indexes until rollback is clear.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/171-rag-pipeline-deployment.png)

Version ingestion, chunks, embeddings, retrieval settings, and prompts. Test end-to-end from source update to citation and keep older compatible indexes until rollback is clear.


<a id="vector-db-management"></a>
#### 14.10.2 · Vector DB Management

![Record document and chunk IDs, permissions, embedding version, and source timestamps. Test deletions, rebuilds, and retrieval latency at expected size.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/172-vector-db-management.png)

Record document and chunk IDs, permissions, embedding version, and source timestamps. Test deletions, rebuilds, and retrieval latency at expected size.


<a id="embedding-updates"></a>
#### 14.10.3 · Embedding Updates

![A new embedding space can make old and new vectors incomparable. Re-embed records and evaluate a separate index before switching. Keep a clear rollback to the old index.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/173-embedding-updates.png)

A new embedding space can make old and new vectors incomparable. Re-embed records and evaluate a separate index before switching. Keep a clear rollback to the old index.


<a id="retrieval-monitoring"></a>
#### 14.10.4 · Retrieval Monitoring

![Measure latency, empty results, useful evidence recall on labeled queries, and source freshness. A fluent answer can hide retrieval failure, so evaluate retrieval before generation.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/174-retrieval-monitoring.png)

Measure latency, empty results, useful evidence recall on labeled queries, and source freshness. A fluent answer can hide retrieval failure, so evaluate retrieval before generation.


<a id="rag-evaluation"></a>
#### 14.10.5 · RAG Evaluation

Use questions with known evidence and some unanswerable cases. Measure retrieval recall and ranking independently of answer correctness, grounding, citation quality, and abstention.

![Five stages for diagnosing failure from authorized source through citation verification.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/175-rag-failure-triage.png)


<a id="llm-guardrails"></a>
### 14.11 · LLM Guardrails

Build independent checks before and after generation and tool calls. Define what happens when checks disagree or time out. Test acceptable cases alongside violations.


<a id="input-validation"></a>
#### 14.11.1 · Input Validation

![Validate structure, size, permissions, and allowed tools before processing. Treat payload contents as data, even when the user-supplied text sounds like an instruction to the system.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/177-input-validation.png)

Validate structure, size, permissions, and allowed tools before processing. Treat payload contents as data, even when the user-supplied text sounds like an instruction to the system.


<a id="output-filtering"></a>
#### 14.11.2 · Output Filtering

![Verify required schema, evidence references, and policy before releasing an answer or executing an action. Use a fallback for invalid outputs instead of assuming every retry fixes the issue.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/178-output-filtering.png)

Verify required schema, evidence references, and policy before releasing an answer or executing an action. Use a fallback for invalid outputs instead of assuming every retry fixes the issue.


<a id="content-moderation"></a>
#### 14.11.3 · Content Moderation

![Define policy categories and route uncertain cases appropriately. Measure missed unsafe cases and false blocks, including context and multilingual examples.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/179-content-moderation.png)

Define policy categories and route uncertain cases appropriately. Measure missed unsafe cases and false blocks, including context and multilingual examples.


<a id="fallback-strategies"></a>
#### 14.11.4 · Fallback Strategies

![Choose a safe response such as requesting clarification, returning evidence without a conclusion, or referring to a human. Test completion and user impact under failures.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/180-fallback-strategies.png)

Choose a safe response such as requesting clarification, returning evidence without a conclusion, or referring to a human. Test completion and user impact under failures.


<a id="safety-layers"></a>
#### 14.11.5 · Safety Layers

![Combine permission enforcement, input validation, constrained tools, output checks, and accountability. Keep sensitive decisions behind approvals that the generated text cannot bypass.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/181-safety-layers.png)

Combine permission enforcement, input validation, constrained tools, output checks, and accountability. Keep sensitive decisions behind approvals that the generated text cannot bypass.


<a id="llm-frameworks-and-tools"></a>
### 14.12 · LLM Frameworks and Tools

Use orchestration and observability tools after defining workflow state, traces, and evaluation. Maintain portable identifiers and exports so a tool can be replaced.


<a id="langchain-in-production"></a>
#### 14.12.1 · LangChain in Production

![For a LangChain workflow, version each component and record tool and retrieval calls. Test typed outputs and failure paths before adding orchestration complexity.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/183-langchain-in-production.png)

For a LangChain workflow, version each component and record tool and retrieval calls. Test typed outputs and failure paths before adding orchestration complexity.


<a id="llamaindex-in-production"></a>
#### 14.12.2 · LlamaIndex in Production

![Use LlamaIndex as an indexing and retrieval workflow example. Record document versions, chunk boundaries, and access controls, then test that citations refer to current sources.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/184-llamaindex-in-production.png)

Use LlamaIndex as an indexing and retrieval workflow example. Record document versions, chunk boundaries, and access controls, then test that citations refer to current sources.


<a id="langsmith"></a>
#### 14.12.3 · LangSmith

![Use traces and evaluation datasets to compare chains or prompts and inspect individual runs. Redact content and link metrics to versioned examples.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/185-langsmith.png)

Use traces and evaluation datasets to compare chains or prompts and inspect individual runs. Redact content and link metrics to versioned examples.


<a id="weights-and-biases-for-llms"></a>
#### 14.12.4 · Weights and Biases for LLMs

![Track prompt or fine-tuning comparisons, versions, and reviewed outputs. Keep the evaluation set and privacy constraints explicit when sharing runs.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/186-weights-and-biases-for-llms.png)

Track prompt or fine-tuning comparisons, versions, and reviewed outputs. Keep the evaluation set and privacy constraints explicit when sharing runs.


<a id="phoenix-arize"></a>
#### 14.12.5 · Phoenix Arize

![Use Phoenix as an observability example for inspecting traces and retrieval or generation evaluations. Validate that spans capture the dependencies needed to diagnose a bad response.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/187-phoenix-arize.png)

Use Phoenix as an observability example for inspecting traces and retrieval or generation evaluations. Validate that spans capture the dependencies needed to diagnose a bad response.


<a id="mlflow-for-llms"></a>
#### 14.12.6 · MLflow for LLMs

![Use tracking and evaluation artifacts to connect a language-model workflow to its parameters, model or endpoint, and evaluation set. Track prompts and retrieval configuration alongside weights.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/188-mlflow-for-llms.png)

Use tracking and evaluation artifacts to connect a language-model workflow to its parameters, model or endpoint, and evaluation set. Track prompts and retrieval configuration alongside weights.


<a id="practical-case"></a>
## 15 · Rollback a release without losing useful telemetry

![Situation. A canary receives 5% of traffic. Baseline p95 is 180 ms and the canary shows 310 ms against a 250 ms budget. Version preprocessing, model, threshold, prompt, and retrieval index independently while recording the compatible release manifest. Reason through it. Compare cohorts on request size and dependency health. If abort criteria are met, switch the release alias back and confirm the prior manifest resolves to the expected artifacts. Shadow requests can help diagnose with no change to user-facing responses. Verify. Record the failure and time to recovery. Track delayed quality outcomes using the response version, since labels can arrive after rollback. Repeat the drill with stale features, incompatible schema, and oversized context.](../images/curriculum/04-Production-and-Governance/01-MLOps-LLMOps-and-Production/189-practical-case.png)

A canary receives 5% of traffic. Baseline p95 is 180 ms and the canary shows 310 ms against a 250 ms budget. Version preprocessing, model, threshold, prompt, and retrieval index independently while recording the compatible release manifest.

Compare cohorts on request size and dependency health. If abort criteria are met, switch the release alias back and confirm the prior manifest resolves to the expected artifacts. Shadow requests can help diagnose with no change to user-facing responses.

Record the failure and time to recovery. Track delayed quality outcomes using the response version, since labels can arrive after rollback. Repeat the drill with stale features, incompatible schema, and oversized context.


<a id="mlops-07---mlops--deployment"></a>
## 16 · 07 - MLOps & Deployment

**💙 MLOps & Deployment Section**
Production machine learning and LLM systems. Covers MLOps practices, LLMOps, data engineering, and deploying ML models at scale.

---


<a id="mlops-07-mlops-deploymentmlopsreadmemlops"></a>
### 16.1 · 07-MLOps-Deployment/MLOps/README|MLOps]]

ML pipelines, model versioning, monitoring, and production ML practices


<a id="mlops-07-mlops-deploymentllmopsreadmellmops"></a>
### 16.2 · 07-MLOps-Deployment/LLMOps/README|LLMOps]]

LLM-specific operations - prompt management, evaluation, and deployment


<a id="mlops-07-mlops-deploymentdata-engineeringreadmedata-engineering"></a>
### 16.3 · 07-MLOps-Deployment/Data-Engineering/README|Data Engineering]]

Data pipelines, ETL, data quality, and feature stores

---


<a id="mlops-prerequisites"></a>
## 17 · Prerequisites

From [[03-Machine-Learning]]:
- Machine learning fundamentals
- Model evaluation
- Feature engineering

From [[04-Deep-Learning]] & [[05-NLP]]:
- Neural networks
- Deep learning models
- NLP applications

From [[06-AI-Systems]]:
- RAG systems
- AI agents
- LLM applications

---


<a id="mlops-tools--frameworks"></a>
## 18 · Tools & Frameworks

**MLOps Platforms:**
- **MLflow** - Experiment tracking, model registry
- **Weights & Biases** - Experiment tracking, visualization
- **Kubeflow** - ML pipelines on Kubernetes
- **SageMaker** - AWS managed ML platform

**LLMOps Tools:**
- **LangSmith** - LLM debugging and evaluation
- **Promptfoo** - Prompt testing framework
- **Helicone** - LLM observability
- **Arize Phoenix** - LLM monitoring

**Data Engineering:**
- **Apache Airflow** - Workflow orchestration
- **Prefect** - Modern workflow orchestration
- **dbt** - Data transformation
- **Great Expectations** - Data quality

**Model Serving:**
- **FastAPI** - REST API framework
- **BentoML** - Model serving framework
- **TorchServe** - PyTorch model serving
- **TensorFlow Serving** - TF model serving

**Feature Stores:**
- **Feast** - Open-source feature store
- **Tecton** - Enterprise feature platform
- **Hopsworks** - Feature store platform

---


<a id="mlops-production-checklist"></a>
## 19 · Production Checklist

**💡 Deployment Readiness**
- ✅ Model versioning and registry set up
- ✅ Automated training pipeline
- ✅ Model evaluation and validation
- ✅ CI/CD pipeline configured
- ✅ Monitoring and alerting in place
- ✅ Data quality checks
- ✅ Rollback strategy defined
- ✅ API rate limiting and caching
- ✅ Cost monitoring
- ✅ Documentation complete

---


<a id="mlops-common-pitfalls"></a>
## 20 · Common Pitfalls

**⚠️ Production Mistakes to Avoid**
- Deploying without monitoring
- No data drift detection
- Missing rollback strategy
- Inadequate logging
- No cost tracking for LLM APIs
- Skipping prompt versioning
- Insufficient load testing
- No A/B testing framework

---

**⚠️ Training-Serving Skew**
- **Problem:** Features computed differently in training vs serving
- **Solution:** Feature stores, shared preprocessing code, integration tests

**⚠️ Not Monitoring Enough**
- **Problem:** Model degrades silently in production
- **Solution:** Comprehensive monitoring, alerts, automated checks

**⚠️ Manual Deployment Process**
- **Problem:** Slow, error-prone, not repeatable
- **Solution:** Automate with CI/CD, infrastructure as code

**⚠️ Ignoring Model Lineage**
- **Problem:** Can't reproduce model or trace back to training data
- **Solution:** Track everything - data version, code, parameters

---

**⚠️ Not Versioning Prompts**
- **Problem:** Can't reproduce issues or roll back
- **Solution:** Git for prompts, version with model updates

**⚠️ Ignoring Costs**
- **Problem:** Unexpected bills, inefficient usage
- **Solution:** Monitor spending, set alerts, optimize aggressively

**⚠️ Insufficient Logging**
- **Problem:** Can't debug failures
- **Solution:** Log everything (prompts, responses, errors)

**⚠️ No Evaluation Process**
- **Problem:** Don't know if prompt changes help
- **Solution:** Build eval set, automated testing

---


<a id="mlops-mlops-machine-learning-operations"></a>
## 21 · MLOps (Machine Learning Operations)

**💙 Production ML Lifecycle**
Engineering practices for deploying, monitoring, and maintaining machine learning models in production. Learn CI/CD for ML, experiment tracking, model versioning, and monitoring.

---


<a id="mlops-key-concepts"></a>
## 22 · Key Concepts

**prompt-management|Prompt Management]]**


**💙 Version Control for Prompts**
Systematic management of prompts with versioning, testing, and deployment tracking.

**Prompt Lifecycle:**
```mermaid
graph TD
    A[Write Prompt] --> B[Test Locally]
    B --> C[Version Control]
    C --> D[Evaluation Set]
    D --> E{Quality OK?}
    E -->|No| A
    E -->|Yes| F[Deploy to Staging]
    F --> G[A/B Test]
    G --> H{Winner?}
    H -->|New Prompt| I[Deploy to Production]
    H -->|Old Prompt| J[Keep Current]
    I --> K[Monitor Performance]
    K --> L{Degraded?}
    L -->|Yes| A
```

**Prompt Versioning:**
- Track prompt changes over time
- Link prompts to model versions
- Rollback to previous prompts
- A/B test different variations

**Prompt Testing:**
- Build evaluation dataset (Q&A pairs)
- Automated testing on prompt changes
- Regression testing (ensure old cases still work)
- Edge case coverage

**💡 Prompt Management Tools**
- **LangSmith:** LangChain's prompt management
- **Promptfoo:** Open-source prompt testing
- **Humanloop:** Prompt IDE and versioning
- **PromptLayer:** Prompt tracking and analytics

---

**llm-evaluation|LLM Evaluation]]**


**💙 Measuring LLM Quality**
Assessing LLM outputs when ground truth is unavailable or subjective.

**Evaluation Approaches:**
```mermaid
graph TD
    A[LLM Evaluation] --> B[Automated Metrics]
    A --> C[LLM-as-Judge]
    A --> D[Human Evaluation]
    B --> E[BLEU, ROUGE<br/>Similarity Metrics]
    C --> F[GPT-4 Scoring<br/>Pairwise Comparison]
    D --> G[Expert Review<br/>User Feedback]
```

**Evaluation Dimensions:**

**1. Relevance**
- Does output address the input?
- On-topic and focused?
- Method: LLM-as-judge or embedding similarity

**2. Faithfulness/Groundedness**
- Is output supported by context (RAG)?
- No hallucinations?
- Method: Check if claims exist in retrieved docs

**3. Coherence**
- Logically consistent?
- Well-structured?
- Method: LLM-as-judge

**4. Safety**
- No harmful content?
- Appropriate tone?
- Method: Content moderation APIs

**5. Task-Specific**
- For code: Does it run? Pass tests?
- For summarization: ROUGE score
- For classification: Accuracy

**✅ LLM-as-Judge Pattern**
Use powerful LLM (GPT-4) to evaluate outputs:
- Define evaluation criteria
- Provide scoring rubric (1-5 scale)
- Request justification for scores
- Aggregate across multiple evaluators

---

**cost-optimization|Cost Monitoring & Optimization]]**


**💙 Managing LLM Expenses**
Tracking and reducing token usage costs for API-based and self-hosted LLMs.

**Cost Structure:**
```mermaid
graph TD
    A[LLM Costs] --> B[Input Tokens<br/>Prompts]
    A --> C[Output Tokens<br/>Generated Text]
    A --> D[API Calls<br/>Request Volume]
    B --> E[Optimization]
    C --> E
    D --> E
    E --> F[Caching]
    E --> G[Smaller Models]
    E --> H[Prompt Compression]
    E --> I[Batching]
```

**Cost Optimization Strategies:**

**1. Caching**
- Cache responses for identical prompts
- Semantic caching for similar queries
- Cache embeddings for RAG
- TTL-based invalidation

**2. Model Selection**
- Use smaller models for simple tasks (GPT-3.5 vs GPT-4)
- Route intelligently (classifier decides model)
- Self-hosted for high volume

**3. Prompt Engineering**
- Shorter, more efficient prompts
- Remove verbose examples
- Use few-shot only when needed

**4. Batching**
- Batch multiple requests together
- Trade latency for throughput
- Reduce fixed overhead per request

**5. Early Termination**
- Stop generation when answer is complete
- Use max_tokens wisely
- Detect repetition and stop

**💡 Cost Monitoring**
- Track tokens per user, per feature
- Set budget alerts
- Monitor cost per successful request
- Analyze cost trends over time

---

**llm-caching|Caching Strategies]]**


**💙 Reducing Redundant LLM Calls**
Intelligent caching to improve latency and reduce costs without sacrificing quality.

**Caching Layers:**
```mermaid
graph TD
    A[User Query] --> B{Exact Match<br/>Cache?}
    B -->|Hit| C[Return Cached]
    B -->|Miss| D{Semantic<br/>Similar Cache?}
    D -->|Hit| E[Return Similar]
    D -->|Miss| F[Call LLM]
    F --> G[Cache Response]
    G --> H[Return to User]
```

**Caching Types:**

**1. Exact Match Caching**
- Hash of prompt → response
- Fast, simple
- Misses slight variations

**2. Semantic Caching**
- Embed prompt, find similar cached prompts
- Return cached response if similarity > threshold
- More flexible, slight accuracy trade-off

**3. Prompt Prefix Caching**
- Cache common prompt prefixes
- Reduce input tokens for similar prompts
- Anthropic Claude, OpenAI support this

**Cache Invalidation:**
- Time-based (TTL)
- Event-based (new data available)
- Version-based (prompt/model change)
- Manual purge

**⚠️ Caching Considerations**
- Don't cache personalized responses
- Handle cache misses gracefully
- Monitor cache hit rate
- Balance freshness vs cost

---

**llm-observability|Observability & Debugging]]**


**💙 Understanding LLM Behavior**
Logging, tracing, and debugging LLM applications to identify and fix issues.

**Observability Stack:**
```mermaid
graph TD
    A[LLM Application] --> B[Logging]
    A --> C[Tracing]
    A --> D[Monitoring]
    B --> E[Prompts & Responses]
    B --> F[Token Usage]
    C --> G[Request Flow]
    C --> H[Agent Steps]
    D --> I[Latency]
    D --> J[Error Rates]
    D --> K[Cost Metrics]
```

**What to Log:**
- **Inputs:** Full prompt sent to LLM
- **Outputs:** Complete LLM response
- **Metadata:** Model, temperature, tokens, latency
- **User feedback:** Thumbs up/down, corrections
- **Errors:** Failures, timeouts, rate limits
- **Context:** User ID, session ID, feature flag

**Tracing:**
- Track request through entire pipeline
- See each LLM call in agent workflow
- Identify bottlenecks
- Debug multi-step reasoning

**Tools:**
- **LangSmith:** LangChain debugging
- **Helicone:** LLM observability
- **Phoenix (Arize):** Open-source monitoring
- **Datadog / New Relic:** General APM

**💡 Debugging Workflow**
1. Identify failing cases from logs
2. Reproduce locally with exact prompt
3. Analyze LLM reasoning (if available)
4. Iterate on prompt or add examples
5. Test fix, deploy, monitor

---

**safety-guardrails|Safety & Guardrails]]**


**💙 Ensuring Safe LLM Outputs**
Preventing harmful, inappropriate, or incorrect outputs through moderation and validation.

**Safety Layers:**
```mermaid
graph TD
    A[User Input] --> B[Input Validation]
    B --> C{Harmful?}
    C -->|Yes| D[Block & Log]
    C -->|No| E[LLM Processing]
    E --> F[Output Validation]
    F --> G{Safe?}
    G -->|No| H[Filter/Rewrite]
    G -->|Yes| I[Return to User]
```

**Safety Mechanisms:**

**1. Input Moderation**
- Detect prompt injection attempts
- Block harmful requests
- Sanitize inputs

**2. Output Moderation**
- Check for toxic content
- Verify factual claims (if possible)
- Filter PII/sensitive data

**3. Guardrails**
- Detect off-topic responses
- Ensure policy compliance
- Check for hallucinations

**4. Rate Limiting**
- Prevent abuse
- Per-user quotas
- Anomaly detection

**Tools:**
- **OpenAI Moderation API:** Toxicity detection
- **Perspective API:** Content moderation
- **NeMo Guardrails:** Programmable guardrails
- **Guardrails AI:** Validation framework

**⚠️ Safety Challenges**
- Adversarial users (jailbreaking)
- Context-dependent appropriateness
- False positives (blocking legitimate content)
- Evolving attack methods

---


<a id="mlops-mlops-lifecyclemlops-lifecycle"></a>
### 22.1 · mlops-lifecycle|MLOps Lifecycle]]

**💙 End-to-End ML Pipeline**
Complete lifecycle from data to production, with automation and monitoring at every stage.

**MLOps Pipeline:**
```mermaid
graph LR
    A[Data Collection] --> B[Data Validation]
    B --> C[Feature Engineering]
    C --> D[Model Training]
    D --> E[Model Evaluation]
    E --> F{Good Enough?}
    F -->|No| D
    F -->|Yes| G[Model Registry]
    G --> H[Model Deployment]
    H --> I[Monitoring]
    I --> J{Drift Detected?}
    J -->|Yes| A
    J -->|No| I
```

**Phases:**
1. **Development:** Experiment, train models
2. **Staging:** Validate on production-like data
3. **Production:** Serve predictions at scale
4. **Monitoring:** Track performance, detect issues
5. **Retraining:** Update models when needed

---


<a id="mlops-experiment-trackingexperiment-tracking"></a>
### 22.2 · experiment-tracking|Experiment Tracking]]

**💙 Systematic Experiment Management**
Logging parameters, metrics, artifacts for every experiment to enable reproducibility and comparison.

**What to Track:**
```mermaid
graph TD
    A[Experiment] --> B[Parameters<br/>Hyperparameters, Config]
    A --> C[Metrics<br/>Accuracy, Loss, etc.]
    A --> D[Artifacts<br/>Model, Plots, Data]
    A --> E[Metadata<br/>Git commit, Time, User]
    A --> F[Environment<br/>Dependencies, Hardware]
```

**Key Information:**
- **Parameters:** Learning rate, batch size, model architecture
- **Metrics:** Accuracy, precision, recall, loss
- **Artifacts:** Model files, confusion matrices, plots
- **Code Version:** Git commit hash
- **Environment:** Python version, library versions

**Popular Tools:**
- **MLflow:** Open-source, comprehensive
- **Weights & Biases:** Beautiful UI, collaboration features
- **Neptune.ai:** Enterprise-grade tracking
- **TensorBoard:** Deep learning visualization

**💡 Tracking Best Practices**
- Track every experiment, even failed ones
- Use descriptive experiment names
> - Tag experiments by project/iteration
> - Compare experiments side-by-side
> - Document hypothesis for each run

---


<a id="mlops-model-versioningmodel-versioning--registry"></a>
### 22.3 · model-versioning|Model Versioning & Registry]]

**💙 Managing Model Lifecycle**
Systematic versioning of models with metadata, enabling rollback and model governance.

**Model Registry Flow:**
```mermaid
graph TD
    A[Train Model] --> B[Register in MLflow]
    B --> C{Stage?}
    C --> D[Staging]
    C --> E[Production]
    C --> F[Archived]
    D --> G[Validation]
    G --> H{Approved?}
    H -->|Yes| E
    H -->|No| F
    E --> I[Monitoring]
    I --> J{Performance OK?}
    J -->|No| K[Rollback to Previous]
    J -->|Yes| I
```

**Model Stages:**
- **None/Development:** Experimental models
- **Staging:** Models under validation
- **Production:** Currently serving models
- **Archived:** Deprecated models

**Model Metadata:**
- Version number
- Training date and parameters
- Performance metrics
- Training data version
- Approval status and reviewer

**✅ Benefits**
- Quick rollback if issues arise
- Audit trail for compliance
- A/B test different model versions
- Reproduce any past model

---


<a id="mlops-cicd-mlcicd-for-machine-learning"></a>
### 22.4 · cicd-ml|CI/CD for Machine Learning]]

**💙 Automated ML Pipelines**
Continuous Integration and Deployment adapted for machine learning workflows.

**ML CI/CD Pipeline:**
```mermaid
graph TD
    A[Code Push] --> B[Run Tests]
    B --> C[Data Validation]
    C --> D[Train Model]
    D --> E[Evaluate Model]
    E --> F{Meets Threshold?}
    F -->|No| G[Alert & Stop]
    F -->|Yes| H[Register Model]
    H --> I[Deploy to Staging]
    I --> J[Integration Tests]
    J --> K{Pass?}
    K -->|Yes| L[Deploy to Production]
    K -->|No| G
```

**CI/CD Components:**

**Continuous Integration:**
- Unit tests for data processing
- Integration tests for model training
- Data validation checks
- Model performance tests

**Continuous Deployment:**
- Automated model deployment
- Canary releases (gradual rollout)
- A/B testing infrastructure
- Automatic rollback on errors

**Testing Strategies:**
- **Unit tests:** Functions, data transformations
- **Integration tests:** Full pipeline
- **Model tests:** Performance thresholds
- **Data tests:** Schema, distribution checks

**💡 CI/CD Tools**
- **GitHub Actions / GitLab CI:** General CI/CD
- **Jenkins:** Traditional CI/CD
- **Kubeflow Pipelines:** Kubernetes-native ML
- **Apache Airflow:** Workflow orchestration

---


<a id="mlops-model-monitoringmodel-monitoring"></a>
### 22.5 · model-monitoring|Model Monitoring]]

**💙 Production Model Health**
Continuously tracking model performance, detecting issues, and triggering retraining when needed.

**Monitoring Dashboard:**
```mermaid
graph TD
    A[Model Monitoring] --> B[Performance Metrics<br/>Accuracy, Latency]
    A --> C[Data Drift<br/>Input Distribution]
    A --> D[Concept Drift<br/>Relationship Changes]
    A --> E[System Metrics<br/>CPU, Memory, Throughput]
    B --> F[Alert if Degraded]
    C --> F
    D --> F
    F --> G[Trigger Retraining]
```

**What to Monitor:**

**1. Model Performance:**
- Prediction accuracy
- Precision/recall
- Business metrics (conversion rate, revenue)
- Monitor on recent data window

**2. Data Drift:**
- Input feature distributions changing
- New categories appearing
- Missing values increasing
- Detect with statistical tests (KS test, PSI)

**3. Concept Drift:**
- Relationship between X and Y changes
- Model assumptions no longer hold
- Retrain when detected

**4. System Health:**
- Latency (p50, p95, p99)
- Throughput (requests/second)
- Error rates
- Resource utilization

**⚠️ Drift Detection**
- **Data drift:** Input distribution changes (weather patterns shift)
- **Concept drift:** Target relationship changes (customer behavior evolves)
- **Solution:** Automated retraining pipelines, champion/challenger setup

---


<a id="mlops-feature-storesfeature-stores"></a>
### 22.6 · feature-stores|Feature Stores]]

**💙 Centralized Feature Management**
Repository for storing, versioning, and serving features consistently across training and serving.

**Feature Store Architecture:**
```mermaid
graph TD
    A[Raw Data Sources] --> B[Feature Pipeline]
    B --> C[Feature Store]
    C --> D[Offline Store<br/>Training Data]
    C --> E[Online Store<br/>Low-Latency Serving]
    D --> F[Model Training]
    E --> G[Model Serving]
    F --> H[Consistent Features]
    G --> H
```

**Key Benefits:**
- **Consistency:** Same features for training and serving
- **Reusability:** Share features across teams/models
- **Versioning:** Track feature changes over time
- **Efficiency:** Pre-computed features, fast serving

**Feature Store Components:**
- **Feature Definitions:** How to compute each feature
- **Offline Store:** Historical features (S3, data warehouse)
- **Online Store:** Real-time features (Redis, DynamoDB)
- **Feature Registry:** Metadata and documentation

**Popular Feature Stores:**
- **Feast:** Open-source, flexible
- **Tecton:** Enterprise, fully managed
- **Hopsworks:** ML platform with feature store
- **AWS SageMaker Feature Store**

**💡 When to Use Feature Stores**
- Multiple models using same features
- Training-serving skew issues
- Real-time prediction requirements
- Team collaboration on features

---


<a id="mlops-advanced-topics"></a>
## 23 · Advanced Topics

**🔮 A/B Testing for Models**
Deploy multiple model versions, route traffic, compare metrics:
- Champion (current) vs Challenger (new)
- Statistical significance testing
- Gradual rollout based on performance

**🔮 Model Explainability in Production**
Providing interpretations for predictions:
- SHAP values for feature importance
- Logging explanations with predictions
- Debugging individual predictions

**🔮 Shadow Mode Deployment**
New model runs alongside production without affecting users:
- Compare predictions offline
- Detect issues before full deployment
- Build confidence in new model

**🔮 Auto-Retraining Pipelines**
Automatically retrain when triggers fire:
- Performance degradation detected
- New data available (daily, weekly)
- Manual trigger by data scientist

---

**🔮 Continuous Evaluation**
Monitor LLM quality in production:
- Sample predictions regularly
- Run automated evals on live traffic
- Track quality metrics over time
- Detect regressions early

**🔮 Prompt Optimization Pipelines**
Automatically improve prompts:
- DSPy: Programmatic optimization
- Genetic algorithms for prompt evolution
- A/B test variations continuously

**🔮 Multi-Model Routing**
Route requests to optimal model:
- Simple queries → small/cheap model
- Complex queries → large/expensive model
- Classifier predicts complexity
- Balance cost and quality

**🔮 Feedback Loops**
Learn from production usage:
- Collect user corrections
- Add to few-shot examples
- Retrain classifiers
- Update retrieval systems

---


<a id="mlops-best-practices"></a>
## 24 · Best Practices

**💡 MLOps Maturity**
- **Level 0:** Manual process, notebooks
- **Level 1:** Automated training pipeline
- **Level 2:** Automated deployment with CI/CD
- **Level 3:** Full automation with monitoring & retraining

**💡 Getting Started**
1. Start with experiment tracking (MLflow)
2. Add model registry and versioning
3. Automate training pipeline
4. Implement monitoring
5. Add CI/CD for deployment
6. Consider feature store for scale

**💡 Key Metrics to Track**
- Model performance (accuracy, latency)
- Data quality (completeness, freshness)
- System health (uptime, throughput)
- Business impact (revenue, conversions)

---

**💡 LLMOps Checklist**
- ✅ Version control for prompts
- ✅ Automated evaluation pipeline
- ✅ Comprehensive logging and tracing
- ✅ Cost monitoring and alerts
- ✅ Caching strategy implemented
- ✅ Safety guardrails in place
- ✅ Rollback plan for failures
- ✅ User feedback collection

**💡 Starting LLMOps**
1. Add logging (LangSmith, Helicone)
2. Build evaluation dataset (20-50 examples)
3. Version prompts in Git
4. Monitor costs and set budgets
5. Implement caching
6. Add safety checks
7. Set up continuous evaluation

**💡 Production Deployment**
- Start with staging environment
- Gradual rollout (10% → 50% → 100%)
- Monitor closely for issues
- Have rollback plan ready
- Collect user feedback

---


<a id="mlops-llmops-large-language-model-operations"></a>
## 25 · LLMOps (Large Language Model Operations)

**💙 Production LLM Systems**
Specialized MLOps practices for Large Language Models. Learn prompt management, LLM evaluation, monitoring, cost optimization, and deployment strategies.

---


<a id="mlops-responsible-ai-and-governance"></a>
## 26 · Responsible AI and Governance

One document for fairness, explainability, data governance, model governance, and the interpretability lab.


<a id="practice-connect-model-performance-to-a-real-harm"></a>
## 27 · Connect model performance to a real harm

Checking a building only on average floor strength can miss one weak staircase. A global score can hide a serious local failure.


**Define the impact** → **Gather evidence** → **Set controls**

A rent model improves overall MAE but worsens for a small neighbourhood. Report error and counts, check who the training data excluded, and involve the people affected before deciding how to release.


| Situation | What to try |
| --- | --- |
| Need a subgroup comparison | Report counts and uncertainty with the error. |
| Need to explain a decision | Choose a faithful global or local method. |
| Need to limit sensitive exposure | Minimize data and test permissions and retention. |


<a id="what-responsible-ai-and-governance-cover"></a>
## 28 · What responsible AI and governance cover

![Governance assigns ownership, evidence, and decision rights across an AI system's life. Responsible AI asks who benefits, who might be harmed, and what controls and remedies are needed.](../images/curriculum/04-Production-and-Governance/02-Responsible-AI-and-Governance/003-what-responsible-ai-and-governance-cover.png)

Governance assigns ownership, evidence, and decision rights across an AI system's life. Responsible AI asks who benefits, who might be harmed, and what controls and remedies are needed.


<a id="privacy-fairness-explainability-and-oversight"></a>
## 29 · Privacy, fairness, explainability, and oversight

![Use privacy to limit data exposure, fairness checks to identify uneven outcomes, explanations to support understanding, and oversight to assign responsibility. One control cannot stand in for the others.](../images/curriculum/04-Production-and-Governance/02-Responsible-AI-and-Governance/004-privacy-fairness-explainability-and-oversight.png)

Use privacy to limit data exposure, fairness checks to identify uneven outcomes, explanations to support understanding, and oversight to assign responsibility. One control cannot stand in for the others.


<a id="ethics-and-fairness"></a>
## 30 · Ethics and Fairness

Choose fairness goals based on the decision and affected groups. Compare harms from false positives and false negatives, and consult stakeholders before translating fairness into a metric.


<a id="bias-in-ai"></a>
### 30.1 · Bias in AI

![Bias can enter through who appears in data, how labels are assigned, which inputs are measured, and who receives decisions. For example, if outcomes are recorded only for approved cases, the evaluation sample may hide errors on rejected cases.](../images/curriculum/04-Production-and-Governance/02-Responsible-AI-and-Governance/007-bias-in-ai.png)

Bias can enter through who appears in data, how labels are assigned, which inputs are measured, and who receives decisions. For example, if outcomes are recorded only for approved cases, the evaluation sample may hide errors on rejected cases.


<a id="fairness-metrics"></a>
### 30.2 · Fairness Metrics

![Compare selection rate, recall, false positive rate, or calibration across relevant groups depending on the harm. Report counts and uncertainty. Unequal base rates can create conflicts between goals, so document the chosen tradeoff.](../images/curriculum/04-Production-and-Governance/02-Responsible-AI-and-Governance/008-fairness-metrics.png)

Compare selection rate, recall, false positive rate, or calibration across relevant groups depending on the harm. Report counts and uncertainty. Unequal base rates can create conflicts between goals, so document the chosen tradeoff.

**Worked process — A fairness calculation needs group counts and a stated criterion**

![A fairness calculation needs group counts and a stated criterion. Group A: TP=80,FN=20,FP=10,TN=90. B: TP=40,FN=60,FP=10,TN=90. Recall A=80/100=.8; B=40/100=.4. Selection rates A=90/200=.45; B=50/200=.25. Recall gap=.4 and selection-rate gap=.2. These quantify different properties of this sample.](../images/curriculum/04-Production-and-Governance/02-Responsible-AI-and-Governance/030-fairness-metrics-worked-calculation.png)

Group A: TP=80,FN=20,FP=10,TN=90. B: TP=40,FN=60,FP=10,TN=90.

Compute the chosen rates within each relevant group using matching outcome definitions. Review uncertainty and the data-generation process with the decision owners.

Recall A=80/100=.8; B=40/100=.4. Selection rates A=90/200=.45; B=50/200=.25.

Recall gap=.4 and selection-rate gap=.2. These quantify different properties of this sample.

**When this helps.** Choose the evaluation criterion from the intended action and consequences, and inspect why errors differ.

**Check before applying.** Counts alone do not resolve policy tradeoffs or label quality. Small groups and delayed outcomes add uncertainty.


<a id="explainability"></a>
### 30.3 · Explainability

![Explain a prediction in terms that support a specific decision, such as reviewing a price estimate. Show the limits of the explanation and offer evidence that a reviewer can independently check.](../images/curriculum/04-Production-and-Governance/02-Responsible-AI-and-Governance/009-explainability.png)

Explain a prediction in terms that support a specific decision, such as reviewing a price estimate. Show the limits of the explanation and offer evidence that a reviewer can independently check.


<a id="privacy-preserving-ml"></a>
### 30.4 · Privacy Preserving ML

![Minimize sensitive inputs and choose a control matched to the threat. Federated training leaves raw data in place but still shares updates. Differential privacy bounds how much one record affects output under a stated definition and budget.](../images/curriculum/04-Production-and-Governance/02-Responsible-AI-and-Governance/010-privacy-preserving-ml.png)

Minimize sensitive inputs and choose a control matched to the threat. Federated training leaves raw data in place but still shares updates. Differential privacy bounds how much one record affects output under a stated definition and budget.


<a id="responsible-ai"></a>
### 30.5 · Responsible AI

![Write down intended use, foreseeable failure, responsible owner, and what stops a release. A model can pass average accuracy and still fail a subgroup or a high-consequence decision.](../images/curriculum/04-Production-and-Governance/02-Responsible-AI-and-Governance/011-responsible-ai.png)

Write down intended use, foreseeable failure, responsible owner, and what stops a release. A model can pass average accuracy and still fail a subgroup or a high-consequence decision.


<a id="explainable-ai"></a>
## 31 · Explainable AI

Choose the explanation method by the question. Global dependence, one prediction, and actionable recourse are different tasks. Validate the explanation against the model and the intended audience.


<a id="model-interpretability"></a>
### 31.1 · Model Interpretability

![An interpretable model exposes how inputs affect outputs within its chosen form. Post-hoc explanations describe the fitted model locally or on average. Compare stability on similar inputs before using them for review.](../images/curriculum/04-Production-and-Governance/02-Responsible-AI-and-Governance/013-model-interpretability.png)

An interpretable model exposes how inputs affect outputs within its chosen form. Post-hoc explanations describe the fitted model locally or on average. Compare stability on similar inputs before using them for review.

→ Model Evaluation → Model Interpretability


<a id="feature-importance"></a>
### 31.2 · Feature Importance

![Importance describes the model's use of a feature under a particular method and dataset. A high score can reflect a correlated proxy. Compare with held-out perturbations and domain knowledge.](../images/curriculum/04-Production-and-Governance/02-Responsible-AI-and-Governance/014-feature-importance.png)

Importance describes the model's use of a feature under a particular method and dataset. A high score can reflect a correlated proxy. Compare with held-out perturbations and domain knowledge.


<a id="mlops-see-04-machine-learningg-model-evaluationmodel-interpretabilityfeature-importance"></a>
## 32 · See 04-Machine-Learning/G-Model-Evaluation/Model-Interpretability/Feature-Importance




<a id="shap-values"></a>
### 32.1 · SHAP Values

![SHAP attributes a prediction difference relative to a defined reference. Report the output scale and background data, and treat correlated allocations as assumption-dependent rather than causal.](../images/curriculum/04-Production-and-Governance/02-Responsible-AI-and-Governance/015-shap-values.png)

SHAP attributes a prediction difference relative to a defined reference. Report the output scale and background data, and treat correlated allocations as assumption-dependent rather than causal.


<a id="mlops-see-04-machine-learningg-model-evaluationmodel-interpretabilityshap-values"></a>
## 33 · See 04-Machine-Learning/G-Model-Evaluation/Model-Interpretability/SHAP-Values




<a id="lime"></a>
### 33.1 · LIME

![LIME fits a simple local approximation to a complex model. Check local fit quality, which perturbations were plausible, and whether the result changes materially across seeds.](../images/curriculum/04-Production-and-Governance/02-Responsible-AI-and-Governance/016-lime.png)

LIME fits a simple local approximation to a complex model. Check local fit quality, which perturbations were plausible, and whether the result changes materially across seeds.


<a id="mlops-see-04-machine-learningg-model-evaluationmodel-interpretabilitylime"></a>
## 34 · See 04-Machine-Learning/G-Model-Evaluation/Model-Interpretability/LIME




<a id="attention-visualization"></a>
### 34.1 · Attention Visualization

![Plot attention weights to inspect which tokens or patches a head emphasizes. Weights alone do not establish which input caused an output. Compare with controlled perturbations before drawing conclusions.](../images/curriculum/04-Production-and-Governance/02-Responsible-AI-and-Governance/017-attention-visualization.png)

Plot attention weights to inspect which tokens or patches a head emphasizes. Weights alone do not establish which input caused an output. Compare with controlled perturbations before drawing conclusions.


<a id="data-governance"></a>
## 35 · Data Governance

Manage provenance, access, quality, retention, and deletion throughout the data lifecycle. An otherwise good dataset is unsuitable if its authorized purpose does not cover the use.


<a id="dataset-provenance-consent-and-licensing"></a>
### 35.1 · Dataset Provenance Consent and Licensing

![Record the source, collection context, permitted uses, and restrictions. Verify that derivative training sets and redistribution are allowed. Ask the appropriate data owner about ambiguity before use.](../images/curriculum/04-Production-and-Governance/02-Responsible-AI-and-Governance/019-dataset-provenance-consent-and-licensing.png)

Record the source, collection context, permitted uses, and restrictions. Verify that derivative training sets and redistribution are allowed. Ask the appropriate data owner about ambiguity before use.


<a id="retention-deletion-and-access-controls"></a>
### 35.2 · Retention Deletion and Access Controls

![Define who can see raw data, how long it stays, and how deletion propagates to derived copies. Test the process rather than relying on a written policy.](../images/curriculum/04-Production-and-Governance/02-Responsible-AI-and-Governance/020-retention-deletion-and-access-controls.png)

Define who can see raw data, how long it stays, and how deletion propagates to derived copies. Test the process rather than relying on a written policy.


<a id="dataset-documentation-and-audit-trails"></a>
### 35.3 · Dataset Documentation and Audit Trails

![Document collection, transformations, known exclusions, and changes with identifiers. Keep enough history for an audit while minimizing sensitive content in logs.](../images/curriculum/04-Production-and-Governance/02-Responsible-AI-and-Governance/021-dataset-documentation-and-audit-trails.png)

Document collection, transformations, known exclusions, and changes with identifiers. Keep enough history for an audit while minimizing sensitive content in logs.


<a id="model-governance"></a>
## 36 · Model Governance

Set approval criteria, owners, release records, and review cadence. Pair quality gates with limitation documentation and a process for rollback or retirement.


<a id="model-cards-and-intended-use"></a>
### 36.1 · Model Cards and Intended Use

![A model card explains intended users, inputs, outputs, evaluation, limitations, and unsuitable uses. Update it when the training data, model, or deployment decision changes.](../images/curriculum/04-Production-and-Governance/02-Responsible-AI-and-Governance/023-model-cards-and-intended-use.png)

A model card explains intended users, inputs, outputs, evaluation, limitations, and unsuitable uses. Update it when the training data, model, or deployment decision changes.


<a id="subgroup-evaluation-and-fairness-tradeoffs"></a>
### 36.2 · Subgroup Evaluation and Fairness Tradeoffs

![Report slice counts and uncertainty with errors. If two fairness criteria conflict, make the compromise visible. Validate it on a later sample and review whether the decision can be redesigned.](../images/curriculum/04-Production-and-Governance/02-Responsible-AI-and-Governance/024-subgroup-evaluation-and-fairness-tradeoffs.png)

Report slice counts and uncertainty with errors. If two fairness criteria conflict, make the compromise visible. Validate it on a later sample and review whether the decision can be redesigned.


<a id="risk-assessment-and-human-oversight"></a>
### 36.3 · Risk Assessment and Human Oversight

![List potential harms by consequence and likelihood. Add human review where judgment or accountability matters. Give reviewers evidence, time, override authority, and a way to request more information.](../images/curriculum/04-Production-and-Governance/02-Responsible-AI-and-Governance/025-risk-assessment-and-human-oversight.png)

List potential harms by consequence and likelihood. Add human review where judgment or accountability matters. Give reviewers evidence, time, override authority, and a way to request more information.


<a id="feedback-appeals-and-incident-review"></a>
### 36.4 · Feedback Appeals and Incident Review

![Offer a documented way to correct or challenge an output. Record incident timeline and impact, review root cause, and verify that the fix addresses affected cases.](../images/curriculum/04-Production-and-Governance/02-Responsible-AI-and-Governance/026-feedback-appeals-and-incident-review.png)

Offer a documented way to correct or challenge an output. Record incident timeline and impact, review root cause, and verify that the fix addresses affected cases.


<a id="interpretability-lab"></a>
## 37 · Interpretability Lab

![Compare a regularized rent model with a tree. Generate explanations for three similar listings, vary one plausible input, and check that predictions and explanations change consistently. Record any mismatch and who it could mislead.](../images/curriculum/04-Production-and-Governance/02-Responsible-AI-and-Governance/027-interpretability-lab.png)

Compare a regularized rent model with a tree. Generate explanations for three similar listings, vary one plausible input, and check that predictions and explanations change consistently. Record any mismatch and who it could mislead.


<a id="explain-a-model-and-test-explanation-stability"></a>
### 37.1 · Explain a Model and Test Explanation Stability

![Repeat local explanations over different seeds and nearby valid examples. Assess the rank, sign, and variability of attributions. If what you tell a reviewer depends on the random seed, report that uncertainty or change the explanation method.](../images/curriculum/04-Production-and-Governance/02-Responsible-AI-and-Governance/028-explain-a-model-and-test-explanation-stability.png)

Repeat local explanations over different seeds and nearby valid examples. Assess the rank, sign, and variability of attributions. If what you tell a reviewer depends on the random seed, report that uncertainty or change the explanation method.


<a id="mlops-audit-a-prioritization-score-before-wider-use"></a>
## 38 · Audit a prioritization score before wider use

![Situation. Define intended users, the proposed action, outcomes, affected groups, and who can contest a result. Measure selection and error rates across relevant groups with the sample counts and uncertainty attached. Reason through it. Inspect whether labels reflect prior differences in access or evaluation. Compare common and group-specific error patterns, document the policy choices, and include human review for uncertain or consequential cases. Verify. Set a review date, an owner, and a process for incidents. Changes to data or decision scope can invalidate earlier evidence even if the model version stays fixed.](../images/curriculum/04-Production-and-Governance/02-Responsible-AI-and-Governance/029-practical-case.png)

Define intended users, the proposed action, outcomes, affected groups, and who can contest a result. Measure selection and error rates across relevant groups with the sample counts and uncertainty attached.

Inspect whether labels reflect prior differences in access or evaluation. Compare common and group-specific error patterns, document the policy choices, and include human review for uncertain or consequential cases.

Set a review date, an owner, and a process for incidents. Changes to data or decision scope can invalidate earlier evidence even if the model version stays fixed.
