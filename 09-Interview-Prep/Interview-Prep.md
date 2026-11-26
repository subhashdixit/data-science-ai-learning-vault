# Interview Preparation

*Last updated: 27 November 2026 · Simple explanations, editable processes and detailed topic notes.*

**Contents**

- [Additional chapter questions](#additional-chapter-questions)

- [01 · Start here](#interview-start)
- [02 · Follow one complete process](#interview-worked-process)
- [03 · Answer a case with a decision and evidence](#practice-answer-a-case-with-a-decision-and-evidence)
- [04 · What the interview formats assess](#what-the-interview-formats-assess)
- [05 · How to choose and follow a practice path by role](#how-to-choose-and-follow-a-practice-path-by-role)
- [06 · Coding Interviews](#coding-interviews)
    - [6.1 · Data Structures](#data-structures)
        - [6.1.1 · Arrays and Strings](#arrays-and-strings)
        - [6.1.2 · Linked Lists](#linked-lists)
        - [6.1.3 · Stacks and Queues](#stacks-and-queues)
        - [6.1.4 · Trees and Graphs](#trees-and-graphs)
        - [6.1.5 · Hash Tables](#hash-tables)
    - [6.2 · Algorithms](#algorithms)
        - [6.2.1 · Sorting and Searching](#sorting-and-searching)
        - [6.2.2 · Dynamic Programming](#dynamic-programming)
        - [6.2.3 · Recursion and Backtracking](#recursion-and-backtracking)
        - [6.2.4 · Greedy Algorithms](#greedy-algorithms)
    - [6.3 · Problem Solving Patterns](#problem-solving-patterns)
        - [6.3.1 · Two Pointers](#two-pointers)
        - [6.3.2 · Sliding Window](#sliding-window)
        - [6.3.3 · Fast and Slow Pointers](#fast-and-slow-pointers)
    - [6.4 · Practice Problems](#practice-problems)
        - [6.4.1 · Easy](#easy)
        - [6.4.2 · Medium](#medium)
        - [6.4.3 · Hard](#hard)
- [07 · ML Theory Interviews](#ml-theory-interviews)
    - [7.1 · ML Fundamentals Questions](#ml-fundamentals-questions)
    - [7.2 · Supervised Learning Questions](#supervised-learning-questions)
        - [7.2.1 · Shared Model Families and Regression vs Classification](#shared-model-families-and-regression-vs-classification)
    - [7.3 · Unsupervised Learning Questions](#unsupervised-learning-questions)
    - [7.4 · Deep Learning Questions](#deep-learning-questions)
        - [7.4.1 · Recurrent Neural Networks and Sequence Tasks](#recurrent-neural-networks-and-sequence-tasks)
    - [7.5 · NLP Questions](#nlp-questions)
    - [7.6 · Computer Vision Questions](#computer-vision-questions)
    - [7.7 · Statistics Questions](#statistics-questions)
    - [7.8 · Model Evaluation Questions](#model-evaluation-questions)
- [08 · System Design Interviews](#system-design-interviews)
    - [8.1 · ML System Design Fundamentals](#ml-system-design-fundamentals)
    - [8.2 · Case Studies](#case-studies)
        - [8.2.1 · Recommendation System](#recommendation-system)
        - [8.2.2 · Search Ranking](#search-ranking)
        - [8.2.3 · Fraud Detection](#fraud-detection)
        - [8.2.4 · News Feed Ranking](#news-feed-ranking)
        - [8.2.5 · Chatbot System](#chatbot-system)
    - [8.3 · Scalability and Performance](#scalability-and-performance)
    - [8.4 · Monitoring and Maintenance](#monitoring-and-maintenance)
- [09 · SQL Interviews](#sql-interviews)
    - [9.1 · Basic SQL Questions](#basic-sql-questions)
    - [9.2 · Advanced SQL Questions](#advanced-sql-questions)
    - [9.3 · Window Functions](#window-functions)
    - [9.4 · Query Optimization](#query-optimization)
- [10 · Behavioral Interviews](#behavioral-interviews)
    - [10.1 · STAR Method](#star-method)
    - [10.2 · Common Questions](#common-questions)
    - [10.3 · Project Discussion](#project-discussion)
    - [10.4 · Communication Skills](#communication-skills)
- [11 · Case Studies](#case-studies-2)
    - [11.1 · Business Cases](#business-cases)
    - [11.2 · Technical Cases](#technical-cases)
    - [11.3 · Metrics Design](#metrics-design)
- [12 · Interview Strategy](#interview-strategy)
    - [12.1 · Company Research](#company-research)
    - [12.2 · Resume Optimization](#resume-optimization)
    - [12.3 · Portfolio Projects](#portfolio-projects)
    - [12.4 · Negotiation](#negotiation)
- [13 · Role Based Mock Loops](#role-based-mock-loops)
    - [13.1 · Data Analyst SQL Dashboards and Metric Diagnosis](#data-analyst-sql-dashboards-and-metric-diagnosis)
    - [13.2 · Data Scientist Experiment Design and Model Diagnostics](#data-scientist-experiment-design-and-model-diagnostics)
    - [13.3 · Data Engineer Data Modeling Pipeline Design and Backfills](#data-engineer-data-modeling-pipeline-design-and-backfills)
    - [13.4 · ML Engineer Model Serving Monitoring and System Design](#ml-engineer-model-serving-monitoring-and-system-design)
    - [13.5 · AI Engineer RAG Evaluation and Tool Workflow Design](#ai-engineer-rag-evaluation-and-tool-workflow-design)
- [14 · Practical Assessments](#practical-assessments)
    - [14.1 · Timed SQL and Python Data Manipulation](#timed-sql-and-python-data-manipulation)
    - [14.2 · Applied Statistics and Experiment Readout](#applied-statistics-and-experiment-readout)
    - [14.3 · Take Home Modeling and Code Review](#take-home-modeling-and-code-review)
    - [14.4 · Data Leakage and Production Incident Debugging](#data-leakage-and-production-incident-debugging)
    - [14.5 · Project Deep Dive and Tradeoff Defense](#project-deep-dive-and-tradeoff-defense)
        - [14.5.1 · Defend Architecture Decisions](#defend-architecture-decisions)
    - [14.6 · Scoring Rubrics Hints and Follow Up Questions](#scoring-rubrics-hints-and-follow-up-questions)
- [15 · Practice a capacity-constrained detection case](#practical-case)
- [16 · Interview Preparation](#interview-interview-preparation)
- [17 · Structure](#interview-structure)
- [18 · Interview Types](#interview-interview-types)
    - [18.1 · Coding Round (LeetCode-style)](#interview-coding-round-leetcode-style)
    - [18.2 · ML Theory Round](#interview-ml-theory-round)
    - [18.3 · System Design Round](#interview-system-design-round)
    - [18.4 · Behavioral Round](#interview-behavioral-round)
- [19 · Study Plan (8 Weeks)](#interview-study-plan-8-weeks)
    - [19.1 · Weeks 1-3: Coding](#interview-weeks-1-3-coding)
    - [19.2 · Weeks 4-5: ML Theory](#interview-weeks-4-5-ml-theory)
    - [19.3 · Weeks 6-7: System Design](#interview-weeks-6-7-system-design)
    - [19.4 · Week 8: Mock Interviews](#interview-week-8-mock-interviews)
    - [19.5 · Coding](#interview-coding)
    - [19.6 · ML Theory](#interview-ml-theory)
    - [19.7 · System Design](#interview-system-design)
    - [19.8 · Behavioral](#interview-behavioral)
    - [19.9 · FAANG](#interview-faang)
    - [19.10 · Tech Giants](#interview-tech-giants)
    - [19.11 · AI-First](#interview-ai-first)
    - [19.12 · Coding](#interview-coding-2)
    - [19.13 · ML Theory](#interview-ml-theory-2)
    - [19.14 · System Design](#interview-system-design-2)
    - [19.15 · Behavioral](#interview-behavioral-2)
    - [19.16 · Morning (1 hour)](#interview-morning-1-hour)
    - [19.17 · Afternoon (1 hour)](#interview-afternoon-1-hour)
    - [19.18 · Evening (30 min)](#interview-evening-30-min)
- [20 · INTERVIEW QUESTIONS](#interview-interview-questions)
- [21 · Questions from NumPy](#interview-questions-from-numpy)
- [22 · Questions from Pandas](#interview-questions-from-pandas)
- [23 · Questions from SQL](#interview-questions-from-sql)
    - [23.1 · Common Interview Questions:](#interview-common-interview-questions)
- [24 · Questions from Mathematics for Data and AI](#interview-questions-from-mathematics-for-data-and-ai)
- [25 · CALCULUS INTERVIEW QUESTIONS](#interview-calculus-interview-questions)
    - [25.1 · Q1: Gradient Descent](#interview-q1-gradient-descent)
    - [25.2 · Q2: Chain Rule](#interview-q2-chain-rule)
    - [25.3 · Q3: Vanishing Gradients](#interview-q3-vanishing-gradients)
- [26 · PROBABILITY INTERVIEW QUESTIONS](#interview-probability-interview-questions)
    - [26.1 · Q1: Law of Total Probability](#interview-q1-law-of-total-probability)
    - [26.2 · Q2: Expected Value](#interview-q2-expected-value)
    - [26.3 · Q3: Conditional Probability](#interview-q3-conditional-probability)
- [27 · Questions from Statistics](#interview-questions-from-statistics)
    - [27.1 · Common Interview Questions:](#interview-common-interview-questions-2)
- [28 · Questions from Data Understanding and Preparation](#interview-questions-from-data-understanding-and-preparation)
- [29 · Questions from Time Series Analysis](#interview-questions-from-time-series-analysis)
- [30 · Questions from Unsupervised Learning](#interview-questions-from-unsupervised-learning)
- [31 · Questions from Linear Models](#interview-questions-from-linear-models)
- [32 · Top 20 Interview Questions](#interview-top-20-interview-questions)
    - [32.1 · Conceptual (Must Know!)](#interview-conceptual-must-know)
    - [32.2 · Practical (How to Apply)](#interview-practical-how-to-apply)
- [33 · Questions from Tree Based Models](#interview-questions-from-tree-based-models)
    - [33.1 · Interview Questions](#interview-interview-questions-2)
- [34 · Questions from Model Evaluation](#interview-questions-from-model-evaluation)

<a id="interview-start"></a>
## 01 · Start here

**Interview preparation means explaining a decision, showing how it works and stating its limits.** A memorized definition is a starting point; a small correct example shows understanding.

![A technical answer starts with a clear question and ends with a justified decision](../images/curriculum/09-Interview-Prep/002-interview-answer-process.png)

| Part | Short answer pattern |
|---|---|
| Definition | Name the standard concept in simple words |
| Mechanism | Give the important steps or equation |
| Example | Trace a small real-world case with stated units |
| Choice | Explain when it helps and what alternative changes |
| Limits | State assumptions, failure cases and checks |

Use real experience for behavioral answers. Separate what you personally did, what the team did and what you would propose. Do not invent a production result to make an answer sound stronger.


<a id="interview-worked-process"></a>
## 02 · Follow one complete process

**A fraud model is 96% accurate. Is that enough?** First define the positive class, error costs and population.

![A confusion matrix shows errors hidden by one accuracy number](../images/curriculum/09-Interview-Prep/001-interview-confusion-case.png)

| Actual / predicted | Not fraud | Fraud |
|---|---:|---:|
| Not fraud | TN = 88 | FP = 2 |
| Fraud | FN = 2 | TP = 8 |

| Measure | Calculation | Interpretation |
|---|---|---|
| Accuracy | (88+8)/100 = 96% | Correct fraction across all cases |
| Precision | 8/(8+2) = 80% | 8 of 10 alerts are real fraud |
| Recall | 8/(8+2) = 80% | Finds 8 of 10 fraud cases; misses 2 |
| Specificity | 88/(88+2) ≈ 97.78% | Correctly clears most legitimate cases |
| All-negative baseline | 90/100 = 90% accuracy | A weak baseline can still look accurate |

The model improves accuracy over this baseline, but whether it is useful depends on missed-fraud cost, review cost, calibration and validation design. A new threshold needs validation probabilities and a declared objective; these counts alone cannot determine it.

| Area | Practice decision |
|---|---|
| Python / computer science | Pick a structure, trace an edge case and state time/space costs |
| SQL / data | Declare row grain; explain join cardinality, NULL and window frames |
| Statistics | Separate effect size, uncertainty, p-value and causal claim |
| ML | Explain leakage, model assumptions, validation and metric trade-offs |
| Deep learning | Trace tensor shapes, forward/backpropagation and gradient problems |
| NLP / AI systems | Compare a simple baseline, retrieval evidence and generated claims |
| MLOps | Detect a bad release, handle delayed labels and restore a compatible pipeline |
| System design | State volume, latency, reliability, permissions and cost before choosing tools |

Practice in short rounds: answer → work one case → challenge an assumption → revise. Record the concept that failed, rather than collecting only more questions.


<a id="practice-answer-a-case-with-a-decision-and-evidence"></a>
## 03 · Answer a case with a decision and evidence

A good interview answer is a map. It shows the route you chose, an alternative, and where you expect trouble.


**Frame** → **Solve** → **Defend**

Case: 1% of records are positive and review capacity is 20 per day. Start with the label window and a realistic split, compare precision and recall at 20, and explain why 99% accuracy can be unhelpful.


| Situation | What to try |
| --- | --- |
| Coding task | State the invariant and test boundary inputs. |
| ML theory question | Explain mechanism, assumptions, and failure. |
| System design case | Tie architecture to cost, scale, and fallback. |


<a id="what-the-interview-formats-assess"></a>
## 04 · What the interview formats assess

![Coding assesses implementation and edge cases. ML theory assesses explanations and assumptions. Design assesses tradeoffs and validity, while project and behavioral rounds assess what you did and learned.](../images/curriculum/07-Interview-Preparation/003-what-the-interview-formats-assess.png)

Coding assesses implementation and edge cases. ML theory assesses explanations and assumptions. Design assesses tradeoffs and validity, while project and behavioral rounds assess what you did and learned.


<a id="how-to-choose-and-follow-a-practice-path-by-role"></a>
## 05 · How to choose and follow a practice path by role

![Select tasks that match the role's day-to-day decisions. A data analyst should prioritize grain, SQL, and experiments, while an AI engineer should include evidence retrieval, evaluation, and reliable tool workflows.](../images/curriculum/07-Interview-Preparation/004-how-to-choose-and-follow-a-practice-path-by-role.png)

Select tasks that match the role's day-to-day decisions. A data analyst should prioritize grain, SQL, and experiments, while an AI engineer should include evidence retrieval, evaluation, and reliable tool workflows.


<a id="coding-interviews"></a>
## 06 · Coding Interviews

Restate inputs, outputs, and constraints, then give a simple approach before optimizing. Walk through an example and state time and memory only after making the data structure clear.


<a id="data-structures"></a>
### 6.1 · Data Structures

Choose a representation by operations. Use a map for lookup, a queue for breadth-first traversal, and a heap for priority retrieval. Count the expensive operations to justify the choice.


<a id="arrays-and-strings"></a>
#### 6.1.1 · Arrays and Strings

![Practice frequency counts, prefixes, and boundary indexes. For example, a prefix sum answers a range sum by subtracting the prefix before the range from the prefix after it. Test empty inputs and single items.](../images/curriculum/07-Interview-Preparation/008-arrays-and-strings.png)

Practice frequency counts, prefixes, and boundary indexes. For example, a prefix sum answers a range sum by subtracting the prefix before the range from the prefix after it. Test empty inputs and single items.


<a id="linked-lists"></a>
#### 6.1.2 · Linked Lists

![Use a dummy node to simplify changes at the head and preserve references before rewiring. For reversal, track previous, current, and next nodes. Draw the pointer state to check for dropped suffixes or cycles.](../images/curriculum/07-Interview-Preparation/009-linked-lists.png)

Use a dummy node to simplify changes at the head and preserve references before rewiring. For reversal, track previous, current, and next nodes. Draw the pointer state to check for dropped suffixes or cycles.


<a id="stacks-and-queues"></a>
#### 6.1.3 · Stacks and Queues

![A stack handles the most recent unresolved item, such as a nested bracket. A queue processes items in arrival order, as in breadth-first traversal. Confirm what happens when the structure is empty.](../images/curriculum/07-Interview-Preparation/010-stacks-and-queues.png)

A stack handles the most recent unresolved item, such as a nested bracket. A queue processes items in arrival order, as in breadth-first traversal. Confirm what happens when the structure is empty.


<a id="trees-and-graphs"></a>
#### 6.1.4 · Trees and Graphs

![Clarify direction, cycles, and whether all nodes are reachable. Choose depth-first search for recursive structure or breadth-first search for minimum unweighted hop count. Mark visited nodes at the correct point.](../images/curriculum/07-Interview-Preparation/011-trees-and-graphs.png)

Clarify direction, cycles, and whether all nodes are reachable. Choose depth-first search for recursive structure or breadth-first search for minimum unweighted hop count. Mark visited nodes at the correct point.


<a id="hash-tables"></a>
#### 6.1.5 · Hash Tables

![Use a map for counts or complement lookup. A two-sum solution checks for the complement before inserting the current item to avoid using it twice. Distinguish expected time from guaranteed bounds.](../images/curriculum/07-Interview-Preparation/012-hash-tables.png)

Use a map for counts or complement lookup. A two-sum solution checks for the complement before inserting the current item to avoid using it twice. Distinguish expected time from guaranteed bounds.


<a id="algorithms"></a>
### 6.2 · Algorithms

State the invariant behind your algorithm. For search, describe where the answer can still be. For dynamic programming, describe what each state represents and why its dependencies are available.


<a id="sorting-and-searching"></a>
#### 6.2.1 · Sorting and Searching

![Use sorting if ordering simplifies grouping or comparisons. Binary search requires a sorted sequence or monotone predicate. State how your boundaries change when values repeat.](../images/curriculum/07-Interview-Preparation/014-sorting-and-searching.png)

Use sorting if ordering simplifies grouping or comparisons. Binary search requires a sorted sequence or monotone predicate. State how your boundaries change when values repeat.


<a id="dynamic-programming"></a>
#### 6.2.2 · Dynamic Programming

![Derive a state, recurrence, and base case. For edit distance, each entry covers two prefixes and considers insertion, deletion, or replacement. Check whether state compression keeps all needed dependencies.](../images/curriculum/07-Interview-Preparation/015-dynamic-programming.png)

Derive a state, recurrence, and base case. For edit distance, each entry covers two prefixes and considers insertion, deletion, or replacement. Check whether state compression keeps all needed dependencies.


<a id="recursion-and-backtracking"></a>
#### 6.2.3 · Recursion and Backtracking

![Build a candidate, reject invalid partial states when justified, and undo mutations before exploring siblings. Estimate the search tree's worst case, then explain the practical effect of pruning.](../images/curriculum/07-Interview-Preparation/016-recursion-and-backtracking.png)

Build a candidate, reject invalid partial states when justified, and undo mutations before exploring siblings. Estimate the search tree's worst case, then explain the practical effect of pruning.


<a id="greedy-algorithms"></a>
#### 6.2.4 · Greedy Algorithms

![Verify that a locally best choice can appear in an optimal solution. For interval scheduling, earliest finish leaves at least as much time for the remainder. Give a counterexample when a different greedy rule fails.](../images/curriculum/07-Interview-Preparation/017-greedy-algorithms.png)

Verify that a locally best choice can appear in an optimal solution. For interval scheduling, earliest finish leaves at least as much time for the remainder. Give a counterexample when a different greedy rule fails.


<a id="problem-solving-patterns"></a>
### 6.3 · Problem Solving Patterns

Select patterns from constraints, such as monotonicity, contiguity, or repeated state. Draw a small counterexample before applying a pattern you recognize from another problem.


<a id="two-pointers"></a>
#### 6.3.1 · Two Pointers

![On a sorted array for a target sum, move the lower pointer up when the sum is too small and the upper pointer down when too large. Sorted order is what makes discarded pairs unnecessary.](../images/curriculum/07-Interview-Preparation/019-two-pointers.png)

On a sorted array for a target sum, move the lower pointer up when the sum is too small and the upper pointer down when too large. Sorted order is what makes discarded pairs unnecessary.


<a id="sliding-window"></a>
#### 6.3.2 · Sliding Window

![Maintain a contiguous region and update the aggregate as boundaries move. Variable windows require a condition that moves predictably when the window grows or shrinks. Negative values can break a sum-based rule.](../images/curriculum/07-Interview-Preparation/020-sliding-window.png)

Maintain a contiguous region and update the aggregate as boundaries move. Variable windows require a condition that moves predictably when the window grows or shrinks. Negative values can break a sum-based rule.


<a id="fast-and-slow-pointers"></a>
#### 6.3.3 · Fast and Slow Pointers

![Two pointers moving at different speeds can find a cycle or midpoint in a linked structure. Make the loop guard protect both pointer dereferences.](../images/curriculum/07-Interview-Preparation/021-fast-and-slow-pointers.png)

Two pointers moving at different speeds can find a cycle or midpoint in a linked structure. Make the loop guard protect both pointer dereferences.


<a id="practice-problems"></a>
### 6.4 · Practice Problems

Solve one problem without notes and explain the invariants aloud. Revisit tests for empty, duplicate, and maximal inputs. Score correctness before brevity and record where the first solution failed.


<a id="easy"></a>
#### 6.4.1 · Easy

![Given listing IDs, find duplicates in order of first repeat. A seen set and a reported set give a one-pass solution and handle IDs that repeat three times.](../images/curriculum/07-Interview-Preparation/023-easy.png)

Given listing IDs, find duplicates in order of first repeat. A seen set and a reported set give a one-pass solution and handle IDs that repeat three times.


<a id="medium"></a>
#### 6.4.2 · Medium

![Find the longest contiguous interval with at most two categories. Maintain counts and shrink the left boundary when the number of distinct values exceeds two. Check what happens when a category count reaches zero.](../images/curriculum/07-Interview-Preparation/024-medium.png)

Find the longest contiguous interval with at most two categories. Maintain counts and shrink the left boundary when the number of distinct values exceeds two. Check what happens when a category count reaches zero.


<a id="hard"></a>
#### 6.4.3 · Hard

![Given dependency edges and task durations, find the earliest completion time or report a cycle. Use topological order and propagate the maximum predecessor finish time. A count of processed vertices detects cycles.](../images/curriculum/07-Interview-Preparation/025-hard.png)

Given dependency edges and task durations, find the earliest completion time or report a cycle. Use topological order and propagate the maximum predecessor finish time. A count of processed vertices detects cycles.


<a id="ml-theory-interviews"></a>
## 07 · ML Theory Interviews

Answer with the problem, assumptions, mechanism, and failure mode. Use a small example to distinguish a model, a training objective, and a held-out metric.


<a id="ml-fundamentals-questions"></a>
### 7.1 · ML Fundamentals Questions

![Explain why a random split gives a different estimate than a property-group split. The right answer names the deployment unit and clarifies which information was available at prediction time.](../images/curriculum/07-Interview-Preparation/027-ml-fundamentals-questions.png)

Explain why a random split gives a different estimate than a property-group split. The right answer names the deployment unit and clarifies which information was available at prediction time.


<a id="supervised-learning-questions"></a>
### 7.2 · Supervised Learning Questions

![Compare a numerical target and a class label, then show why a training loss can differ from a business error. For rents, squared loss and inventory or review decisions can value misses differently.](../images/curriculum/07-Interview-Preparation/028-supervised-learning-questions.png)

Compare a numerical target and a class label, then show why a training loss can differ from a business error. For rents, squared loss and inventory or review decisions can value misses differently.


<a id="shared-model-families-and-regression-vs-classification"></a>
#### 7.2.1 · Shared Model Families and Regression vs Classification

![Compare a decision tree's shared recursive partitioning with the different split criteria and leaf outputs. Regression can predict leaf means, while classification can report class proportions.](../images/curriculum/07-Interview-Preparation/029-shared-model-families-and-regression-vs-classification.png)

Compare a decision tree's shared recursive partitioning with the different split criteria and leaf outputs. Regression can predict leaf means, while classification can report class proportions.


<a id="unsupervised-learning-questions"></a>
### 7.3 · Unsupervised Learning Questions

![Describe why a high silhouette score may give unhelpful segments. Include scaling, cluster geometry, stability, and a way to judge use with domain evidence.](../images/curriculum/07-Interview-Preparation/030-unsupervised-learning-questions.png)

Describe why a high silhouette score may give unhelpful segments. Include scaling, cluster geometry, stability, and a way to judge use with domain evidence.


<a id="deep-learning-questions"></a>
### 7.4 · Deep Learning Questions

![Explain why a deeper model can learn more complex representations yet train poorly. Discuss gradients, normalization, residual connections, and validation before assuming capacity is the issue.](../images/curriculum/07-Interview-Preparation/031-deep-learning-questions.png)

Explain why a deeper model can learn more complex representations yet train poorly. Discuss gradients, normalization, residual connections, and validation before assuming capacity is the issue.


<a id="recurrent-neural-networks-and-sequence-tasks"></a>
#### 7.4.1 · Recurrent Neural Networks and Sequence Tasks

![Compare a sequence classification head to a per-step prediction head. An RNN reuses a state across time, while a bidirectional model requires future context and is unsuitable for causal prediction.](../images/curriculum/07-Interview-Preparation/032-recurrent-neural-networks-and-sequence-tasks.png)

Compare a sequence classification head to a per-step prediction head. An RNN reuses a state across time, while a bidirectional model requires future context and is unsuitable for causal prediction.


<a id="nlp-questions"></a>
### 7.5 · NLP Questions

![Compare TF-IDF with contextual embeddings. The first is an interpretable baseline for lexical overlap. The second can handle context and paraphrases at increased cost. Evaluate both on the target documents.](../images/curriculum/07-Interview-Preparation/033-nlp-questions.png)

Compare TF-IDF with contextual embeddings. The first is an interpretable baseline for lexical overlap. The second can handle context and paraphrases at increased cost. Evaluate both on the target documents.


<a id="computer-vision-questions"></a>
### 7.6 · Computer Vision Questions

![Explain how classification accuracy differs from detection AP. Detection needs both correct labels and spatial overlap, so mention IoU thresholds, duplicate detection, and class variation.](../images/curriculum/07-Interview-Preparation/034-computer-vision-questions.png)

Explain how classification accuracy differs from detection AP. Detection needs both correct labels and spatial overlap, so mention IoU thresholds, duplicate detection, and class variation.


<a id="statistics-questions"></a>
### 7.7 · Statistics Questions

![Contrast confidence intervals, significance, and practical effect size. An experiment decision should include expected impact, uncertainty, guardrails, and possible sources of bias.](../images/curriculum/07-Interview-Preparation/035-statistics-questions.png)

Contrast confidence intervals, significance, and practical effect size. An experiment decision should include expected impact, uncertainty, guardrails, and possible sources of bias.


<a id="model-evaluation-questions"></a>
### 7.8 · Model Evaluation Questions

![For one percent positives and limited reviewers, explain why accuracy is weak. Recommend a ranking measure and precision and recall at the operating point. Keep evaluation prevalence realistic.](../images/curriculum/07-Interview-Preparation/036-model-evaluation-questions.png)

For one percent positives and limited reviewers, explain why accuracy is weak. Recommend a ranking measure and precision and recall at the operating point. Keep evaluation prevalence realistic.


<a id="system-design-interviews"></a>
## 08 · System Design Interviews

Define users, decision, constraints, and scale before drawing components. Design a simple path first, then expand on training, serving, validation, and failure recovery.


<a id="ml-system-design-fundamentals"></a>
### 8.1 · ML System Design Fundamentals

![Describe the target, prediction time, source availability, offline validation, and online measurement. Tie architecture to throughput, latency, and cost. Explicitly state the fallback.](../images/curriculum/07-Interview-Preparation/038-ml-system-design-fundamentals.png)

Describe the target, prediction time, source availability, offline validation, and online measurement. Tie architecture to throughput, latency, and cost. Explicitly state the fallback.


<a id="case-studies"></a>
### 8.2 · Case Studies

Practice one case using the same outline: objective, baseline, candidate, evaluation, launch, monitoring. Change a constraint during the mock to see whether your design adapts.


<a id="recommendation-system"></a>
#### 8.2.1 · Recommendation System

![Design retrieval, ranking, and filtering for a marketplace. Compare popularity, measure Recall@K and final NDCG, and explain cold start, diversity, and online evidence.](../images/curriculum/07-Interview-Preparation/040-recommendation-system.png)

Design retrieval, ranking, and filtering for a marketplace. Compare popularity, measure Recall@K and final NDCG, and explain cold start, diversity, and online evidence.


<a id="search-ranking"></a>
#### 8.2.2 · Search Ranking

![Separate candidate retrieval from reranking. Diagnose low candidate recall before improving the ranker. Define relevance labels, index freshness, and fallback for ambiguous or empty queries.](../images/curriculum/07-Interview-Preparation/041-search-ranking.png)

Separate candidate retrieval from reranking. Diagnose low candidate recall before improving the ranker. Define relevance labels, index freshness, and fallback for ambiguous or empty queries.


<a id="fraud-detection"></a>
#### 8.2.3 · Fraud Detection

![Set review capacity and label-maturity rules. Score time-based holdouts, monitor alert quality, and estimate the costs of false negatives and review. Discuss fallback when key signals are delayed.](../images/curriculum/07-Interview-Preparation/042-fraud-detection.png)

Set review capacity and label-maturity rules. Score time-based holdouts, monitor alert quality, and estimate the costs of false negatives and review. Discuss fallback when key signals are delayed.


<a id="news-feed-ranking"></a>
#### 8.2.4 · News Feed Ranking

![State goals beyond clicks and include freshness or diversity. Establish time-aware validation, exposure logging, feedback effects, and safeguards for long-term relevance.](../images/curriculum/07-Interview-Preparation/043-news-feed-ranking.png)

State goals beyond clicks and include freshness or diversity. Establish time-aware validation, exposure logging, feedback effects, and safeguards for long-term relevance.


<a id="chatbot-system"></a>
#### 8.2.5 · Chatbot System

![Bound the task, use authorized evidence, and handle unanswerable questions. Evaluate retrieval and answer correctness separately. Include escalation and safe tool boundaries.](../images/curriculum/07-Interview-Preparation/044-chatbot-system.png)

Bound the task, use authorized evidence, and handle unanswerable questions. Evaluate retrieval and answer correctness separately. Include escalation and safe tool boundaries.


<a id="scalability-and-performance"></a>
### 8.3 · Scalability and Performance

![Estimate arrival rate, work per request, and allowed latency. Identify the bottleneck before proposing batching, caching, or replication. Test performance at peak load.](../images/curriculum/07-Interview-Preparation/045-scalability-and-performance.png)

Estimate arrival rate, work per request, and allowed latency. Identify the bottleneck before proposing batching, caching, or replication. Test performance at peak load.


<a id="monitoring-and-maintenance"></a>
### 8.4 · Monitoring and Maintenance

![Name a quality signal, label delay, latency target, and responsible owner. Explain how to distinguish invalid inputs from model decline and when to fall back or roll back.](../images/curriculum/07-Interview-Preparation/046-monitoring-and-maintenance.png)

Name a quality signal, label delay, latency target, and responsible owner. Explain how to distinguish invalid inputs from model decline and when to fall back or roll back.


<a id="sql-interviews"></a>
## 09 · SQL Interviews

Start by naming the grain of each table and desired output. Use sample rows to check joins, null handling, and duplicates. Then optimize the query if needed.


<a id="basic-sql-questions"></a>
### 9.1 · Basic SQL Questions

![Compute listings by neighborhood including neighborhoods with no listings. Use a left join and count the listing ID instead of counting all rows. Be explicit about the status filter.](../images/curriculum/07-Interview-Preparation/048-basic-sql-questions.png)

Compute listings by neighborhood including neighborhoods with no listings. Use a left join and count the listing ID instead of counting all rows. Be explicit about the status filter.


<a id="advanced-sql-questions"></a>
### 9.2 · Advanced SQL Questions

![Compare daily active listings with a trailing average. Decide how to handle missing days, ties, and duplicate events before writing the window expression.](../images/curriculum/07-Interview-Preparation/049-advanced-sql-questions.png)

Compare daily active listings with a trailing average. Decide how to handle missing days, ties, and duplicate events before writing the window expression.


<a id="window-functions"></a>
### 9.3 · Window Functions

![Find the most recent listing per property with ROW_NUMBER partitioned by property and ordered by event time and a tie-breaker. Explain how rank and dense rank handle ties differently.](../images/curriculum/07-Interview-Preparation/050-window-functions.png)

Find the most recent listing per property with ROW_NUMBER partitioned by property and ordered by event time and a tie-breaker. Explain how rank and dense rank handle ties differently.


<a id="query-optimization"></a>
### 9.4 · Query Optimization

![Inspect the query plan and actual row counts before guessing. Reduce unnecessary scanned columns, filter early where semantically equivalent, and check whether join multiplication is the true bottleneck.](../images/curriculum/07-Interview-Preparation/051-query-optimization.png)

Inspect the query plan and actual row counts before guessing. Reduce unnecessary scanned columns, filter early where semantically equivalent, and check whether join multiplication is the true bottleneck.


<a id="behavioral-interviews"></a>
## 10 · Behavioral Interviews

Describe specific actions and outcomes you influenced. Include constraints, collaboration, and what you learned. Use a clear example instead of adjectives about your work style.


<a id="star-method"></a>
### 10.1 · STAR Method

![Set the Situation and Task briefly, then detail your Action and Result. Quantify results when evidence exists and identify what you learned or would change.](../images/curriculum/07-Interview-Preparation/053-star-method.png)

Set the Situation and Task briefly, then detail your Action and Result. Quantify results when evidence exists and identify what you learned or would change.


<a id="common-questions"></a>
### 10.2 · Common Questions

![Prepare examples of a mistake, a disagreement, and a decision under uncertainty. Describe how you tested your understanding, changed course, and communicated the outcome.](../images/curriculum/07-Interview-Preparation/054-common-questions.png)

Prepare examples of a mistake, a disagreement, and a decision under uncertainty. Describe how you tested your understanding, changed course, and communicated the outcome.


<a id="project-discussion"></a>
### 10.3 · Project Discussion

![Explain the problem, split, baseline, results, and failure profile in two minutes. Dig into one architectural choice if asked. Be precise about the part you built.](../images/curriculum/07-Interview-Preparation/055-project-discussion.png)

Explain the problem, split, baseline, results, and failure profile in two minutes. Dig into one architectural choice if asked. Be precise about the part you built.


<a id="communication-skills"></a>
### 10.4 · Communication Skills

![Answer at the requested level, summarize decisions clearly, and state uncertainty early. If the problem is ambiguous, ask a question that changes your approach.](../images/curriculum/07-Interview-Preparation/056-communication-skills.png)

Answer at the requested level, summarize decisions clearly, and state uncertainty early. If the problem is ambiguous, ask a question that changes your approach.


<a id="case-studies-2"></a>
## 11 · Case Studies

For a case, connect your recommendation to evidence and explain which observation would change your mind. Include a baseline, practical next step, and a limitation.


<a id="business-cases"></a>
### 11.1 · Business Cases

![If retention falls, validate denominator and instrumentation, segment by acquisition cohort, then test explanations. Avoid attributing the decline to one feature release without identification.](../images/curriculum/07-Interview-Preparation/058-business-cases.png)

If retention falls, validate denominator and instrumentation, segment by acquisition cohort, then test explanations. Avoid attributing the decline to one feature release without identification.


<a id="technical-cases"></a>
### 11.2 · Technical Cases

![If model error jumps after deployment, check labels, input schema and freshness, version changes, and distribution. Contain harm with rollback or fallback before proposing retraining.](../images/curriculum/07-Interview-Preparation/059-technical-cases.png)

If model error jumps after deployment, check labels, input schema and freshness, version changes, and distribution. Contain harm with rollback or fallback before proposing retraining.

**Worked process — A worked interview case begins with the action and its budget**

![A worked interview case begins with the action and its budget. 100 review slots/day; 75 actual issues; candidate finds 60 issues in 100 reviews. Precision=60/100=.6. Recall=60/75=.8. Missed issues=15 and nonissue reviews=40. Compare candidate and baseline under the same 100-review capacity and label collection process.](../images/curriculum/07-Interview-Preparation/081-technical-cases-worked-calculation.png)

100 review slots/day; 75 actual issues; candidate finds 60 issues in 100 reviews.

Clarify the target and information cutoff, build a baseline and realistic split, then compute the quantities that relate to the review action.

Precision=60/100=.6. Recall=60/75=.8. Missed issues=15 and nonissue reviews=40.

Compare candidate and baseline under the same 100-review capacity and label collection process.

**When this helps.** A complete answer justifies the metric, split, features, cost tradeoff, and how outcomes from unreviewed cases will be learned.

**Check before applying.** Labels collected only on reviewed cases create selection bias. Ask for a random audit or another justified outcome-observation strategy.


<a id="metrics-design"></a>
### 11.3 · Metrics Design

![Define the unit, event, window, numerator, denominator, and guardrails. Choose a metric tied to a decision and describe how it could be gamed or skewed by exposure.](../images/curriculum/07-Interview-Preparation/060-metrics-design.png)

Define the unit, event, window, numerator, denominator, and guardrails. Choose a metric tied to a decision and describe how it could be gamed or skewed by exposure.


<a id="interview-strategy"></a>
## 12 · Interview Strategy

Collect role requirements, choose practice topics tied to them, and measure progress with a rubric. Balance whiteboard practice with realistic take-home and discussion exercises.


<a id="company-research"></a>
### 12.1 · Company Research

![Read publicly available descriptions of the product and role. Prepare questions about scale, feedback, and ownership rather than guessing how internal teams work.](../images/curriculum/07-Interview-Preparation/062-company-research.png)

Read publicly available descriptions of the product and role. Prepare questions about scale, feedback, and ownership rather than guessing how internal teams work.


<a id="resume-optimization"></a>
### 12.2 · Resume Optimization

![Describe contributions with a concrete action, measurable outcome, and scope. Qualify estimates and distinguish personal work from team results.](../images/curriculum/07-Interview-Preparation/063-resume-optimization.png)

Describe contributions with a concrete action, measurable outcome, and scope. Qualify estimates and distinguish personal work from team results.


<a id="portfolio-projects"></a>
### 12.3 · Portfolio Projects

![Select projects you can explain end to end and link to a reproducible artifact. Put the baseline, evaluation, and limitations where a reviewer can find them quickly.](../images/curriculum/07-Interview-Preparation/064-portfolio-projects.png)

Select projects you can explain end to end and link to a reproducible artifact. Put the baseline, evaluation, and limitations where a reviewer can find them quickly.


<a id="negotiation"></a>
### 12.4 · Negotiation

![List your priorities, ask about scope and the complete offer, and respond in writing with clear terms. Base comparisons on evidence and decide which tradeoffs matter to you.](../images/curriculum/07-Interview-Preparation/065-negotiation.png)

List your priorities, ask about scope and the complete offer, and respond in writing with clear terms. Base comparisons on evidence and decide which tradeoffs matter to you.


<a id="role-based-mock-loops"></a>
## 13 · Role Based Mock Loops

Practice a role-specific task, score it, and repeat after targeted feedback. Keep each mock short enough to review your reasoning and spot recurring mistakes.


<a id="data-analyst-sql-dashboards-and-metric-diagnosis"></a>
### 13.1 · Data Analyst SQL Dashboards and Metric Diagnosis

![Build a cohort query, describe a diagnostic chart, and explain a metric decline under alternate denominators. Score grain, joins, and the recommendation separately.](../images/curriculum/07-Interview-Preparation/067-data-analyst-sql-dashboards-and-metric-diagnosis.png)

Build a cohort query, describe a diagnostic chart, and explain a metric decline under alternate denominators. Score grain, joins, and the recommendation separately.


<a id="data-scientist-experiment-design-and-model-diagnostics"></a>
### 13.2 · Data Scientist Experiment Design and Model Diagnostics

![Given an intervention, propose units, guardrails, and effect estimation. Then diagnose a candidate model that improves the mean while hurting a priority slice.](../images/curriculum/07-Interview-Preparation/068-data-scientist-experiment-design-and-model-diagnostics.png)

Given an intervention, propose units, guardrails, and effect estimation. Then diagnose a candidate model that improves the mean while hurting a priority slice.


<a id="data-engineer-data-modeling-pipeline-design-and-backfills"></a>
### 13.3 · Data Engineer Data Modeling Pipeline Design and Backfills

![Design an event model, incremental refresh, and an idempotent backfill. Explain how late data and schema changes affect counts and how you validate the rebuild.](../images/curriculum/07-Interview-Preparation/069-data-engineer-data-modeling-pipeline-design-and-backfills.png)

Design an event model, incremental refresh, and an idempotent backfill. Explain how late data and schema changes affect counts and how you validate the rebuild.


<a id="ml-engineer-model-serving-monitoring-and-system-design"></a>
### 13.4 · ML Engineer Model Serving Monitoring and System Design

![Propose a serving architecture with feature freshness and latency constraints. Describe offline-online parity, release checks, monitoring, and an operational fallback.](../images/curriculum/07-Interview-Preparation/070-ml-engineer-model-serving-monitoring-and-system-design.png)

Propose a serving architecture with feature freshness and latency constraints. Describe offline-online parity, release checks, monitoring, and an operational fallback.


<a id="ai-engineer-rag-evaluation-and-tool-workflow-design"></a>
### 13.5 · AI Engineer RAG Evaluation and Tool Workflow Design

![Design a retrieval pipeline and tool workflow with scoped permissions. Define groundedness, abstention, safe approvals, and traces to locate errors.](../images/curriculum/07-Interview-Preparation/071-ai-engineer-rag-evaluation-and-tool-workflow-design.png)

Design a retrieval pipeline and tool workflow with scoped permissions. Define groundedness, abstention, safe approvals, and traces to locate errors.


<a id="practical-assessments"></a>
## 14 · Practical Assessments

Reproduce baseline results in a clear environment and name the assumptions. Review how a grader can check outputs and bring one failure case to the discussion.


<a id="timed-sql-and-python-data-manipulation"></a>
### 14.1 · Timed SQL and Python Data Manipulation

![Work from a small sample with duplicate and missing rows. Explain grain and choose a simple transformation first. Save time to test boundary cases and output ordering.](../images/curriculum/07-Interview-Preparation/073-timed-sql-and-python-data-manipulation.png)

Work from a small sample with duplicate and missing rows. Explain grain and choose a simple transformation first. Save time to test boundary cases and output ordering.


<a id="applied-statistics-and-experiment-readout"></a>
### 14.2 · Applied Statistics and Experiment Readout

![Write an experiment readout with estimated effect, interval, unit, guardrails, and decision. Identify missing information and say how it would affect the recommendation.](../images/curriculum/07-Interview-Preparation/074-applied-statistics-and-experiment-readout.png)

Write an experiment readout with estimated effect, interval, unit, guardrails, and decision. Identify missing information and say how it would affect the recommendation.


<a id="take-home-modeling-and-code-review"></a>
### 14.3 · Take Home Modeling and Code Review

![Use a realistic split, simple baseline, and reproducible setup. Prefer a small reliable pipeline and clear error analysis to a large unverified search. Record tradeoffs for review.](../images/curriculum/07-Interview-Preparation/075-take-home-modeling-and-code-review.png)

Use a realistic split, simple baseline, and reproducible setup. Prefer a small reliable pipeline and clear error analysis to a large unverified search. Record tradeoffs for review.


<a id="data-leakage-and-production-incident-debugging"></a>
### 14.4 · Data Leakage and Production Incident Debugging

![Diagnose an implausibly high validation score by checking prediction-time feature availability and duplicate groups. For a live incident, first isolate impact and preserve evidence.](../images/curriculum/07-Interview-Preparation/076-data-leakage-and-production-incident-debugging.png)

Diagnose an implausibly high validation score by checking prediction-time feature availability and duplicate groups. For a live incident, first isolate impact and preserve evidence.


<a id="project-deep-dive-and-tradeoff-defense"></a>
### 14.5 · Project Deep Dive and Tradeoff Defense

![Select one consequential decision, explain two alternatives, and describe why evidence supported the choice. Include a scenario where you would pick the other design.](../images/curriculum/07-Interview-Preparation/077-project-deep-dive-and-tradeoff-defense.png)

Select one consequential decision, explain two alternatives, and describe why evidence supported the choice. Include a scenario where you would pick the other design.


<a id="defend-architecture-decisions"></a>
#### 14.5.1 · Defend Architecture Decisions

![Give the evaluation that supported your choice, then discuss what would change under a tighter budget, less evidence, or higher failure cost. A decision record is stronger when it names a reversal point.](../images/curriculum/07-Interview-Preparation/078-defend-architecture-decisions.png)

Give the evaluation that supported your choice, then discuss what would change under a tighter budget, less evidence, or higher failure cost. A decision record is stronger when it names a reversal point.


<a id="scoring-rubrics-hints-and-follow-up-questions"></a>
### 14.6 · Scoring Rubrics Hints and Follow Up Questions

![Score requirement framing, correctness, validation quality, and communication independently. Use a hint only after the candidate's initial model is clear, then probe an edge case or changed constraint.](../images/curriculum/07-Interview-Preparation/079-scoring-rubrics-hints-and-follow-up-questions.png)

Score requirement framing, correctness, validation quality, and communication independently. Use a hint only after the candidate's initial model is clear, then probe an edge case or changed constraint.


<a id="practical-case"></a>
## 15 · Practice a capacity-constrained detection case

![Situation. Prompt: a team has only 100 review slots per day and asks for a high-accuracy model. Candidate should ask which errors cost more, how outcomes are observed, and which split resembles deployment. Reason through it. Work with a sample: model A finds 50 issues among 100 reviewed and model B finds 60. If 75 issues occur each day, A has 50% precision and 66.7% recall, B 60% precision and 80% recall. Ask whether the test outcomes cover unreviewed items. Verify. A strong response identifies selection bias, confirms real review capacity, and proposes a separate random audit. Follow up by changing prevalence or asking for a rollback trigger when staffing drops.](../images/curriculum/07-Interview-Preparation/080-practical-case.png)

Prompt: a team has only 100 review slots per day and asks for a high-accuracy model. Candidate should ask which errors cost more, how outcomes are observed, and which split resembles deployment.

Work with a sample: model A finds 50 issues among 100 reviewed and model B finds 60. If 75 issues occur each day, A has 50% precision and 66.7% recall, B 60% precision and 80% recall. Ask whether the test outcomes cover unreviewed items.

A strong response identifies selection bias, confirms real review capacity, and proposes a separate random audit. Follow up by changing prevalence or asking for a rollback trigger when staffing drops.


<a id="interview-interview-preparation"></a>
## 16 · Interview Preparation

Complete interview prep for Data Science & ML Engineering roles

> **Goal:** Land a Data Science / ML Engineer role at top companies

---


<a id="interview-structure"></a>
## 17 · Structure

```
09-Interview-Prep/
├── Coding/              # LeetCode, DSA, Python
├── ML-Theory/           # ML concepts, math questions
├── System-Design/       # ML system design interviews
└── Behavioral/          # STAR method, company research
```

---


<a id="interview-interview-types"></a>
## 18 · Interview Types




<a id="interview-coding-round-leetcode-style"></a>
### 18.1 · Coding Round (LeetCode-style)

- [Coding Interview Guide](#coding-interviews)
- Data Structures & Algorithms
- Python-specific questions
- Time/Space complexity analysis


<a id="interview-ml-theory-round"></a>
### 18.2 · ML Theory Round

- [ML Theory Guide](#ml-theory-interviews)
- Algorithms (supervised, unsupervised)
- Math (linear algebra, calculus, probability)
- Model evaluation and metrics


<a id="interview-system-design-round"></a>
### 18.3 · System Design Round

- [System Design Guide](#system-design-interviews)
- ML system architecture
- Scalability and deployment
- Trade-offs and decisions


<a id="interview-behavioral-round"></a>
### 18.4 · Behavioral Round

- [Behavioral Guide](#behavioral-interviews)
- STAR method stories
- Leadership principles
- Culture fit

---


<a id="interview-study-plan-8-weeks"></a>
## 19 · Study Plan (8 Weeks)




<a id="interview-weeks-1-3-coding"></a>
### 19.1 · Weeks 1-3: Coding

- [ ] Complete 50 Easy LeetCode
- [ ] Complete 30 Medium LeetCode
- [ ] Master common patterns
- [ ] Practice under time pressure


<a id="interview-weeks-4-5-ml-theory"></a>
### 19.2 · Weeks 4-5: ML Theory

- [ ] Review all ML algorithms
- [ ] Practice explaining concepts
- [ ] Memorize key formulas
- [ ] Work through past questions


<a id="interview-weeks-6-7-system-design"></a>
### 19.3 · Weeks 6-7: System Design

- [ ] Study 10 common designs
- [ ] Practice drawing architectures
- [ ] Learn scaling strategies
- [ ] Review trade-offs


<a id="interview-week-8-mock-interviews"></a>
### 19.4 · Week 8: Mock Interviews

- [ ] 5+ coding mocks
- [ ] 3+ ML theory mocks
- [ ] 2+ system design mocks
- [ ] Practice behavioral stories

---


<a id="interview-coding"></a>
### 19.5 · Coding

- [ ] Arrays & Strings (20 problems)
- [ ] Hash Tables (15 problems)
- [ ] Trees (20 problems)
- [ ] Dynamic Programming (15 problems)


<a id="interview-ml-theory"></a>
### 19.6 · ML Theory

- [ ] Supervised Learning ✓
- [ ] Unsupervised Learning
- [ ] Deep Learning Basics
- [ ] Model Evaluation ✓


<a id="interview-system-design"></a>
### 19.7 · System Design

- [ ] Recommendation System
- [ ] Search Ranking
- [ ] Real-time Prediction


<a id="interview-behavioral"></a>
### 19.8 · Behavioral

- [ ] Prepare 10 STAR stories
- [ ] Research target companies
- [ ] Practice common questions

---


<a id="interview-faang"></a>
### 19.9 · FAANG

- [ ] Meta (Facebook)
- [ ] Amazon
- [ ] Apple
- [ ] Netflix
- [ ] Google


<a id="interview-tech-giants"></a>
### 19.10 · Tech Giants

- [ ] Microsoft
- [ ] LinkedIn
- [ ] Uber
- [ ] Airbnb


<a id="interview-ai-first"></a>
### 19.11 · AI-First

- [ ] OpenAI
- [ ] Anthropic
- [ ] Hugging Face
- [ ] Scale AI

---


<a id="interview-coding-2"></a>
### 19.12 · Coding

- [LeetCode](https://leetcode.com/)
- [NeetCode](https://neetcode.io/)
- [AlgoExpert](https://www.algoexpert.io/)


<a id="interview-ml-theory-2"></a>
### 19.13 · ML Theory

- [Chip Huyen's ML Interviews](https://huyenchip.com/ml-interviews-book/)
- [Introduction to ML Interviews](https://github.com/khangich/machine-learning-interview)


<a id="interview-system-design-2"></a>
### 19.14 · System Design

- [Machine Learning System Design](https://www.educative.io/courses/machine-learning-system-design)
- [ML System Design Patterns](https://github.com/chiphuyen/machine-learning-systems-design)


<a id="interview-behavioral-2"></a>
### 19.15 · Behavioral

- [STAR Method Guide](https://www.indeed.com/career-advice/interviewing/how-to-use-the-star-interview-response-technique)

---


<a id="interview-morning-1-hour"></a>
### 19.16 · Morning (1 hour)

- 1 LeetCode Medium problem
- Review solution and patterns


<a id="interview-afternoon-1-hour"></a>
### 19.17 · Afternoon (1 hour)

- Study ML theory topic
- Practice explaining out loud


<a id="interview-evening-30-min"></a>
### 19.18 · Evening (30 min)

- Review mistakes
- Update this tracker
- Plan tomorrow

---

**Tags:** #interview #career #preparation  
**Status:** 🟡 In Progress  
**Target Date:** [Set your target date]


<a id="interview-interview-questions"></a>
## 20 · INTERVIEW QUESTIONS

**💎 Q: Bias-Variance Tradeoff - explain with examples**

**Perfect Answer:**
"The bias-variance tradeoff is fundamental to understanding model performance.

**Bias:** Error from wrong assumptions

- High bias = Model too simple (underfitting)
- Example: Linear model for non-linear data
- Consistently off target

**Variance:** Error from sensitivity to training data

- High variance = Model too complex (overfitting)
- Example: Deep tree memorizing training data
- All over the place

**Total Error = Bias² + Variance + Irreducible Error**

**Tradeoff:**
Simple model → High bias, Low variance
Complex model → Low bias, High variance

**Goal:** Find sweet spot in middle!

**In Practice:**

- Start simple (linear/shallow tree)
- Increase complexity if underfitting
- Add regularization if overfitting
- Use cross-validation to find balance"

**💎 Q: Random Forest vs Gradient Boosting - when to use?**

**Perfect Answer:**

**Random Forest:**

- Parallel training (faster)
- More robust to overfitting
- Less tuning needed
- Good default choice
- Better with outliers/noise

**Gradient Boosting:**

- Sequential training (slower)
- Often higher accuracy
- More tuning required
- Better for competitions
- Needs cleaner data

**My Approach:**

1. Start with Random Forest (quick baseline)
2. If need more accuracy → XGBoost/LightGBM
3. Tune hyperparameters carefully
4. Use early stopping
5. Cross-validate thoroughly

**Real Example:**
Customer churn (imbalanced, noisy):
→ Random Forest (more robust)

Kaggle competition (clean data, need max accuracy):
→ Gradient Boosting (XGBoost)"

**💎 Q: Why scale features for some algorithms but not others?**

**Perfect Answer:**
"Feature scaling is crucial for distance-based and gradient-based algorithms.

**Need Scaling:**

- KNN (distance-based)
- SVM (distance to hyperplane)
- Neural Networks (gradient descent)
- Linear/Logistic Regression (coefficient comparison)
- K-Means (distance-based)
- PCA (variance-based)

**Why?** These algorithms treat large-scale features as more important!

**Don't Need Scaling:**

- Decision Trees (split-based, not distance)
- Random Forest
- XGBoost/LightGBM
- Naive Bayes

**Why?** These use splits/probabilities, not distances.

**Example:**
Age: [20-80] vs Income: [20K-200K]
Without scaling → Income dominates distance!
With scaling → Both features equal weight

**Best Practice:** Always scale unless using tree-based models!"

---

**Tags:** #supervised-learning #ml-algorithms #classification #regression #ensemble
**Difficulty:** ⭐⭐⭐ Medium
**Time to Master:** 3-4 weeks
**Last Updated:** 2026-11-11

**💎 Q: Explain NumPy broadcasting with example**

**Perfect Answer:**
"Broadcasting allows operations on arrays of different shapes without explicit loops.

**How it works:**
NumPy automatically expands smaller arrays to match larger ones.

**Rules:**
1. Compare dimensions from right to left
2. Dimensions must be equal OR one must be 1
3. Missing dimensions treated as 1

**Example:**
Shape (3, 4) + Shape (4,)
- Right dimension: 4 = 4 ✓
- Left dimension: 3 vs missing → treat as (1, 4) → broadcast to (3, 4) ✓

**Why important:**
- 100x faster than loops
- Cleaner code
- Used everywhere in ML (batch processing, normalization)

**Real use:**
Normalizing data:
data - mean  # mean is broadcast to all rows
Used in standardization, batch normalization"

**💎 Q: NumPy vs Python lists - why is NumPy faster?**

**Perfect Answer:**
"NumPy is 50-100x faster due to:

**1. Contiguous Memory:**
- Lists: Store pointers, data scattered
- NumPy: Actual data in continuous block
- Result: Cache-friendly, faster access

**2. Written in C:**
- Lists: Interpreted Python code
- NumPy: Compiled C code
- Result: No interpreter overhead

**3. Vectorization:**
- Lists: One element at a time (loops)
- NumPy: All elements at once (SIMD)
- Result: Parallel processing

**4. Type Homogeneity:**
- Lists: Mixed types, type checking each operation
- NumPy: Same type, no checking needed
- Result: Faster operations

**Tradeoff:**
- Lists: Flexible, dynamic
- NumPy: Fast, but fixed type

**Use NumPy for:** Numerical data, large datasets, math operations
**Use Lists for:** Mixed types, small data, general purpose"

**💎 Q: What is vectorization and why does it matter?**

**Perfect Answer:**
"Vectorization means operating on entire arrays at once instead of using loops.

**Without vectorization:**
Loop through each element (slow, Python overhead)

**With vectorization:**
Single operation on all elements (fast, compiled C)

**Why it matters:**

**1. Speed:**
- 50-100x faster
- Critical for large datasets

**2. Readability:**
- a + b vs for loop
- More intuitive

**3. Memory:**
- No intermediate lists
- More efficient

**4. Optimization:**
- Compiler can parallelize
- SIMD instructions

**Real example:**
Normalizing 1 million values:
- Loop: 100ms
- Vectorized: 1ms

**In ML:**
- All operations vectorized
- Batch processing
- GPU acceleration possible

**Rule:** Always vectorize in data science!"

---

**Tags:** #numpy #arrays #vectorization #broadcasting #numerical-computing  
**Difficulty:** ⭐⭐ Beginner-Friendly  
**Time to Master:** 1-2 weeks  
**Last Updated:** 2026-11-11

**💎 Q: Explain GroupBy split-apply-combine**

**Perfect Answer:**
"GroupBy follows a 3-step pattern:

**1. Split:**
Break DataFrame into groups based on key(s)
Like: Split sales by region

**2. Apply:**
Apply aggregation to each group independently
Like: Calculate mean sales for each region

**3. Combine:**
Combine results into new DataFrame
Like: Final table with region and avg_sales

**Example:**
Sales data (1000 rows, 5 regions)
→ GroupBy region
→ Calculate total sales per region
→ Get 5-row result (one per region)

**Why powerful:**
- Automates data summarization
- Like SQL GROUP BY but more flexible
- Essential for exploratory analysis

**Common uses:**
- Summary statistics by category
- Time-based aggregations
- Customer/product analytics"

**💎 Q: .loc vs .iloc - when to use each?**

**Perfect Answer:**
".loc and .iloc both select data but use different indexing:

**.loc (label-based):**
- Uses row/column labels
- Inclusive slicing
- df.loc[0:5] includes row 5
- Example: df.loc['2023-01-01', 'price']

**.iloc (position-based):**
- Uses integer positions
- Exclusive slicing (like Python)
- df.iloc[0:5] excludes row 5
- Example: df.iloc[0, 2]

**When to use:**

Use .loc when:
- Working with meaningful index (dates, IDs)
- Column names known
- Most common in production code

Use .iloc when:
- Position matters (first 10 rows)
- Dynamic column selection
- Index not meaningful

**Key difference:**
.loc[0:5] → 6 rows (includes 5)
.iloc[0:5] → 5 rows (excludes 5)

This confuses beginners but critical to know!"

**💎 Q: How do you handle missing data?**

**Perfect Answer:**
"Missing data strategy depends on amount and context:

**1. Detect:**
- df.isnull().sum() → Count missing per column
- df.isnull().sum() / len(df) → Percentage missing

**2. Decide strategy:**

**< 5% missing:**
- Safe to drop rows: df.dropna()
- Minimal data loss

**5-30% missing:**
- Numerical: Fill with mean/median
  df.fillna(df.median())
- Categorical: Fill with mode
  df.fillna(df.mode()[0])
- Time series: Forward fill
  df.fillna(method='ffill')

**> 30% missing:**
- Consider dropping column
- Or create 'missing' indicator
  df['was_missing'] = df['col'].isnull()

**3. Best practices:**
- Check WHY data is missing (MCAR, MAR, MNAR)
- Never fill with 0 blindly (0 might be real value)
- For ML: Median > Mean (robust to outliers)
- Document your decision

**Interview tip:** Always explain your reasoning, not just the code!"

---

**Tags:** #pandas #dataframes #data-manipulation #data-cleaning #groupby  
**Difficulty:** ⭐⭐⭐ Intermediate  
**Time to Master:** 2-3 weeks  
**Last Updated:** 2026-11-11

**💎 Q: Explain dot product and its ML applications**

**Perfect Answer:**
"Dot product is a fundamental operation that takes two vectors and returns a scalar.

**Definition:**
v₁ · v₂ = v₁[0]×v₂[0] + v₁[1]×v₂[1] + ... + v₁[n]×v₂[n]

**Geometric meaning:**
Measures similarity and angle between vectors.
- Large positive: Same direction
- Zero: Perpendicular
- Large negative: Opposite direction

**Formula:** v₁ · v₂ = ||v₁|| × ||v₂|| × cos(θ)

**ML Applications:**

**1. Neural Networks:**
Every neuron computes weighted sum = dot product
Input × Weights = x₁w₁ + x₂w₂ + ... + xₙwₙ

**2. Similarity Measures:**
Cosine similarity for:
- Recommendation systems
- Document comparison
- Face recognition

**3. Linear Models:**
Prediction = features · weights
Linear regression, logistic regression, SVM

**4. Attention Mechanism:**
Transformer models use dot product attention
Query · Key = attention score

**Why important:**
Single most-used operation in deep learning!"

**💎 Q: How does PCA use eigenvalues/eigenvectors?**

**Perfect Answer:**
"PCA finds principal components using eigen-decomposition.

**Process:**

**1. Compute covariance matrix:**
Σ = (1/n) × XᵀX
Captures feature relationships

**2. Find eigenvalues and eigenvectors:**
Solve: Σv = λv
- Eigenvectors (v): Directions of variance
- Eigenvalues (λ): Amount of variance

**3. Sort by eigenvalue:**
Largest eigenvalue → Most important direction
Keep top k eigenvectors

**4. Project data:**
X_new = X × V_k
Transform to new coordinate system

**Intuition:**
Original data (1000 features):
- Features correlated
- Redundant information

PCA finds:
- Independent directions (eigenvectors)
- Ranked by importance (eigenvalues)
- Top 50 might explain 95% of variance

**Real example:**
Image dataset (784 pixels):
- Eigenvalue 1: 25% variance (brightness)
- Eigenvalue 2: 15% variance (edges)
- Eigenvalue 3: 10% variance (texture)
- Eigenvalues 4-50: 45% variance
- Eigenvalues 51-784: Only 5% variance

Keep top 50 → Reduce 784 to 50 dimensions!

**Why it works:**
Eigenvectors ARE the principal components
Eigenvalues tell us which ones matter"

**💎 Q: Explain matrix multiplication in neural networks**

**Perfect Answer:**
"Matrix multiplication is how data flows through neural networks.

**Single Layer:**
Input (batch × features) × Weights (features × neurons) = Output (batch × neurons)

**Example:**
```
Batch of 100 samples, 784 features (28×28 images):
X: (100 × 784)

First hidden layer with 128 neurons:
W1: (784 × 128)

Matrix multiplication:
H1 = X × W1
H1: (100 × 128)

Each of 100 samples now has 128 hidden features!
```

**Why matrix multiplication?**

**1. Batch processing:**
Process 100 samples at once
Parallelizes on GPU
Much faster than loops

**2. Linear transformation:**
Each neuron computes weighted sum of inputs
Weight matrix encodes all connections

**3. Dimension matching:**
(m×n) × (n×p) = (m×p)
Inner dimension must match!

**Deep network example:**
```
Input: (100×784)

Layer 1: (100×784) × (784×128) = (100×128)
Layer 2: (100×128) × (128×64) = (100×64)
Layer 3: (100×64) × (64×10) = (100×10)

Output: (100×10) - 10 classes for each sample
```

**Key insight:**
One matrix multiplication = Entire layer forward pass
This is why GPUs (optimized for matrix ops) are critical!

**Interview tip:**
Always mention shapes! Shows deep understanding."

---

**Tags:** #linear-algebra #vectors #matrices #eigenvalues #svd #pca  
**Difficulty:** ⭐⭐⭐ Medium  
**Time to Master:** 2 weeks  
**Last Updated:** 2026-11-11

**💎 Q: How to handle high cardinality categorical features?**

**Perfect Answer:**
"High cardinality (100+ categories) makes one-hot encoding impractical.

**Solutions:**

1. **Grouping** (Best if possible)
   - Combine rare categories into 'Other'
   - Keep top 10-20, group rest
   - Example: 50 cities → Keep top 10 + 'Other'

2. **Target Encoding**
   - Replace with mean of target
   - Use CV to prevent overfitting
   - Works with any cardinality

3. **Frequency Encoding**
   - Replace with occurrence count
   - Simple, single column

4. **Embeddings** (Deep Learning)
   - Learn low-dimensional representation
   - Best for very high cardinality (>1000)

5. **Hash Encoding**
   - Hash to fixed number of bins
   - Collisions possible but controlled

**Example:**
Zip codes (40,000 unique)
- Group by region: 40,000 → 50 regions
- Or target encode: 40,000 → 1 feature
- Or embedding: 40,000 → 10 dimensions"

**💎 Q: Explain feature scaling and when it's needed**

**Perfect Answer:**
"Feature scaling normalizes features to similar ranges.

**Why needed:**
Distance-based algorithms treat large-scale features as more important.

Example:
- Age: 20-80 (range 60)
- Income: 20K-200K (range 180K)

Without scaling: Income dominates distance calculations!

**Models that NEED scaling:**
- KNN (distance-based)
- SVM (distance to hyperplane)
- Neural Networks (gradient descent)
- Linear/Logistic Regression (coefficient interpretation)
- K-Means (distance-based)
- PCA (variance-based)

**Models that DON'T need scaling:**
- Decision Trees (split-based)
- Random Forest
- XGBoost/LightGBM
- Naive Bayes

**Methods:**
1. **Standardization** (z-score)
   - Mean=0, Std=1
   - For normally distributed data
   - Not bounded

2. **Min-Max Normalization**
   - Range [0,1]
   - For neural networks
   - Sensitive to outliers

3. **Robust Scaler**
   - Uses median and IQR
   - For data with outliers

**Critical:** Fit on train, transform train AND test!"

**💎 Q: What are the best practices for feature engineering?**

**Perfect Answer:**

**1. Understand the Data**
- Domain knowledge is key
- Talk to domain experts
- Understand business context

**2. Start Simple**
- Baseline with raw features
- Add features incrementally
- Measure impact of each

**3. Create Features Systematically**
- Mathematical: polynomials, ratios, logs
- Aggregations: group-by statistics
- Datetime: extract components
- Text: counts, sentiment
- Domain-specific: business rules

**4. Avoid Data Leakage**
- No future information
- No target information
- Fit on train only

**5. Handle Missing Smartly**
- Understand why missing
- Create missing indicators
- Don't always impute

**6. Remove Redundancy**
- Check correlation
- Remove duplicates
- Use feature selection

**7. Validate Everything**
- Use cross-validation
- Check on holdout set
- A/B test in production

**8. Document Features**
- Why created
- How computed
- When to update

**Example workflow:**
1. EDA → Understand patterns
2. Create features → Try ideas
3. Select features → Keep best
4. Validate → Cross-validation
5. Iterate → Improve incrementally"

---

**Tags:** #feature-engineering #feature-selection #encoding #scaling #ml-preprocessing  
**Difficulty:** ⭐⭐⭐⭐ Medium-Hard  
**Time to Master:** 2-3 weeks  
**Last Updated:** 2026-11-11

**💎 Q: How do you choose the right visualization?**

**Perfect Answer:**
"I follow a decision framework:

**1. Understand the goal:**
- Show distribution? → Histogram, box plot
- Compare categories? → Bar chart
- Show correlation? → Scatter plot
- Show trend over time? → Line chart
- Show composition? → Pie chart, treemap

**2. Consider the data:**
- Continuous numeric: Histogram, scatter, line
- Categorical: Bar, pie, count plot
- Time series: Line, area chart
- Multiple variables: Pair plot, heatmap

**3. Know the audience:**
- Technical audience: Complex plots OK
- Executive audience: Simple, clear message
- Public: Interactive, self-explanatory

**4. Best practices:**
- Keep it simple
- Use appropriate colors
- Label everything
- Tell a story

Example: For showing model performance across algorithms, I'd use a grouped bar chart comparing metrics (accuracy, precision, recall) with error bars showing variance."

**💎 Q: What makes a good data visualization?**

**Perfect Answer:**
"A good visualization should:

**1. Be Accurate:**
- No misleading scales
- Appropriate chart type
- Honest representation

**2. Be Clear:**
- Simple, not cluttered
- Clear labels and title
- Legend when needed
- Readable fonts

**3. Be Efficient:**
- Shows data-to-ink ratio
- No chart junk
- Highlight what matters

**4. Tell a Story:**
- Has a message
- Guides viewer's attention
- Answers a question

**5. Be Accessible:**
- Colorblind-friendly
- Works in grayscale
- Proper contrast

Bad example: 3D pie chart with 10 slices
Good example: Simple bar chart with top 5 categories, 'Other' for rest"

---

**Tags:** #visualization #matplotlib #seaborn #plotly #data-viz #charts  
**Difficulty:** ⭐⭐ Easy-Medium  
**Time to Master:** 1-2 weeks  
**Last Updated:** 2026-11-11

**💎 Q: Walk me through your EDA process**

**Perfect Answer:**
"My EDA follows a structured approach:

**1. First Look** (5 min):
- Load data, check shape and dtypes
- df.info(), df.head(), df.describe()
- Get overall sense of data

**2. Data Quality** (15 min):
- Missing values: How many? Pattern? Can impute?
- Duplicates: Check and remove
- Data types: Correct? Need conversion?

**3. Univariate Analysis** (20 min):
- Each variable individually
- Numeric: Distribution, outliers, skewness
- Categorical: Cardinality, frequency

**4. Bivariate Analysis** (20 min):
- Relationships with target
- Correlation matrix
- Group statistics

**5. Insights & Feature Engineering** (20 min):
- Document findings
- Create new features
- Prepare for modeling

Key: Look for patterns, anomalies, and relationships that inform modeling decisions!"

---

**Tags:** #eda #data-analysis #exploratory #data-quality #feature-engineering  
**Difficulty:** ⭐⭐ Easy-Medium  
**Time to Master:** 1-2 weeks  
**Last Updated:** 2026-11-11

**💎 Q: Explain the difference between AR and MA in ARIMA**

**Perfect Answer:**
"AR and MA are two components of ARIMA:

**AutoRegressive (AR):**
- Models value as function of past VALUES
- y_t = c + φ₁y_{t-1} + φ₂y_{t-2} + ... + ε_t
- Example: Today's stock price depends on yesterday's price
- Identified using PACF plot

**Moving Average (MA):**
- Models value as function of past ERRORS
- y_t = c + ε_t + θ₁ε_{t-1} + θ₂ε_{t-2} + ...
- Example: Today's value corrects past prediction errors
- Identified using ACF plot

**Key Difference:**
- AR looks at actual past values
- MA looks at past forecast errors

**In Practice:**
- AR captures persistence (momentum)
- MA captures shock effects (corrections)

ARIMA combines both for more flexible modeling."

**💎 Q: How do you evaluate time series forecast accuracy?**

**Perfect Answer:**
"Several metrics for time series evaluation:

**1. MAE (Mean Absolute Error):**
```python
MAE = mean(|actual - predicted|)
```
- Easy to interpret (same units as data)
- Not sensitive to outliers

**2. RMSE (Root Mean Squared Error):**
```python
RMSE = sqrt(mean((actual - predicted)²))
```
- Penalizes large errors more
- Same units as data

**3. MAPE (Mean Absolute Percentage Error):**
```python
MAPE = mean(|actual - predicted| / |actual|) × 100
```
- Scale-independent (good for comparing series)
- Problems when actual values near zero

**4. AIC/BIC (Model Selection):**
- Lower is better
- Penalizes model complexity
- Used to compare different models

**Best Practice:**
- Use multiple metrics
- Always use walk-forward validation (not random split!)
- Check if errors are random (white noise)
- Visualize forecasts vs actuals"

**💎 Q: When would you use Prophet vs ARIMA?**

**Perfect Answer:**

**Use ARIMA when:**
- Data is stationary (or can be made stationary)
- Need interpretable model
- Small to medium datasets
- Want statistical rigor
- No missing values or outliers

**Use Prophet when:**
- Strong seasonal patterns (daily/weekly/yearly)
- Holiday effects matter
- Missing data or outliers present
- Multiple seasonality periods
- Need quick production deployment
- Non-technical stakeholders
- Trend changes (changepoints)

**Example:**
- Website traffic: Prophet (daily/weekly patterns, holidays)
- Stock prices: ARIMA (more random walk, need stationarity)
- Retail sales: Prophet (strong seasonality, promotions)
- Economic indicators: ARIMA (statistical properties matter)"

---

**💎 Q: K-Means vs Hierarchical Clustering - when to use which?**

**Perfect Answer:**

**Use K-Means when:**
- Large datasets (>10,000 points)
- Know approximate number of clusters
- Clusters are spherical
- Need fast results
- Example: Customer segmentation

**Use Hierarchical when:**
- Small to medium datasets
- Don't know number of clusters
- Need dendrogram visualization
- Want to explore different K values
- Clusters may have complex shapes
- Example: Gene expression analysis

**Key Differences:**
- K-Means: O(n) iterations | Hierarchical: O(n³)
- K-Means: Need K upfront | Hierarchical: Cut dendrogram later
- K-Means: Random start | Hierarchical: Deterministic
- K-Means: Spherical clusters | Hierarchical: Any shape

**💎 Q: Explain curse of dimensionality**

**Perfect Answer:**
"The curse of dimensionality refers to problems that arise when working with high-dimensional data:

**Problems:**
1. **Distance becomes meaningless**
   - All points become equally distant
   - Near and far lose meaning

2. **Data becomes sparse**
   - Points spread out in high-D space
   - Need exponentially more data

3. **Computation explodes**
   - O(2^d) complexity
   - Algorithms slow down

**Solutions:**
- Feature selection (keep important features)
- Dimensionality reduction (PCA, t-SNE)
- Regularization
- Domain knowledge (remove irrelevant features)

**Example:**
- 1D: 10 points cover space well
- 10D: Need 10^10 points for same coverage!
- 100D: Distances all look the same"

**💎 Q: How do you evaluate clustering results?**

**Perfect Answer:**
"Evaluating clustering is tricky since we don't have labels!

**Internal Metrics (no labels needed):**

1. **Silhouette Score** (-1 to 1)
   - Measures cluster cohesion & separation
   - Higher is better
   - >0.5 is good

2. **Davies-Bouldin Index**
   - Average similarity between clusters
   - Lower is better

3. **Calinski-Harabasz Score**
   - Ratio of between-cluster to within-cluster variance
   - Higher is better

**External Metrics (if labels available):**

1. **Adjusted Rand Index (ARI)**
   - Compare to ground truth
   - 1 = perfect match

2. **Normalized Mutual Information (NMI)**
   - Information theoretic measure

**Business Metrics:**
- Do clusters make business sense?
- Can we action on them?
- Do they align with domain knowledge?

**Best Practice:**
- Use multiple metrics
- Visualize clusters (t-SNE)
- Validate with domain experts
- A/B test in production"

---

**Tags:** #unsupervised-learning #clustering #dimensionality-reduction #anomaly-detection  
**Difficulty:** ⭐⭐⭐ Medium  
**Time to Master:** 2-3 weeks  
**Last Updated:** 2026-11-11

**💎 Q: Precision vs Recall - explain with example**

**Perfect Answer:**
"Let me explain with a cancer detection example:

**Scenario:** Screening 1000 patients
- 50 actually have cancer
- Model predicts 60 have cancer

**Results:**
- 40 correct cancer predictions (TP)
- 20 false cancer predictions (FP)
- 10 missed cancers (FN)

**Precision = TP/(TP+FP) = 40/60 = 67%**
- Of people we told have cancer, 67% actually do
- 33% healthy people unnecessarily worried

**Recall = TP/(TP+FN) = 40/50 = 80%**
- We caught 80% of actual cancer cases
- Missed 20% (10 people) - very dangerous!

**Tradeoff:**
- Relax threshold → More predictions → Higher recall, lower precision
- Stricter threshold → Fewer predictions → Higher precision, lower recall

**For cancer:** Optimize Recall! (Can't afford to miss cases)
**For spam:** Optimize Precision! (Don't want good emails in spam)"

**💎 Q: When is accuracy not a good metric?**

**Perfect Answer:**
"Accuracy fails in imbalanced datasets. Example:

**Fraud Detection:**
- 99% legitimate transactions
- 1% fraudulent

**Dumb Model:** Always predict 'legitimate'
- Accuracy = 99% ✓ (looks great!)
- But catches 0% fraud ✗ (useless!)

**Why it fails:**
- Accuracy treats all classes equally
- Dominated by majority class
- Hides poor performance on minority class

**Better metrics for imbalanced data:**
1. **F1-Score** - Balances precision & recall
2. **AUC-ROC** - Threshold-independent
3. **Precision-Recall Curve** - Focus on positive class
4. **Matthews Correlation Coefficient** - Considers all confusion matrix values

**General Rule:**
If class imbalance >10:1, don't trust accuracy alone!"

**💎 Q: Explain overfitting and how to detect it**

**Perfect Answer:**
"Overfitting = Model memorizes training data instead of learning patterns

**Detection:**
1. **Train vs Validation Performance**
   - Train accuracy: 99%
   - Validation accuracy: 65%
   - Large gap → Overfitting!

2. **Learning Curves**
   - Train error keeps decreasing
   - Validation error increases
   - Curves diverge → Overfitting!

3. **Model Complexity**
   - Too many parameters relative to data
   - Deep tree (depth > 10)
   - High-degree polynomials

**Prevention:**
1. **More data** - Best solution!
2. **Regularization** - L1/L2 penalties
3. **Simpler model** - Fewer features/layers
4. **Cross-validation** - K-fold validation
5. **Early stopping** - Stop before overfitting
6. **Dropout** - Random neuron dropout (neural nets)
7. **Data augmentation** - Synthetic examples

**Real example:**
Decision tree with max_depth=None overfits.
Solution: max_depth=5, min_samples_leaf=10"

---

**Tags:** #model-evaluation #metrics #cross-validation #classification #regression  
**Difficulty:** ⭐⭐⭐ Medium  
**Time to Master:** 1-2 weeks  
**Last Updated:** 2026-11-11


<a id="interview-questions-from-numpy"></a>
## 21 · Questions from NumPy




<a id="interview-questions-from-pandas"></a>
## 22 · Questions from Pandas




<a id="interview-questions-from-sql"></a>
## 23 · Questions from SQL




<a id="interview-common-interview-questions"></a>
### 23.1 · Common Interview Questions:

- [ ] "Write a query to find 2nd highest salary"
- [ ] "Difference between INNER JOIN and LEFT JOIN"
- [ ] "WHERE vs HAVING - explain with example"
- [ ] "Find employees earning more than department average"
- [ ] "Write a query for running total"
- [ ] "Delete duplicate rows keeping one"
- [ ] "Find gaps in sequential IDs"


<a id="interview-questions-from-mathematics-for-data-and-ai"></a>
## 24 · Questions from Mathematics for Data and AI




<a id="interview-calculus-interview-questions"></a>
## 25 · CALCULUS INTERVIEW QUESTIONS

**⚠️ Must-Know Interview Questions**


<a id="interview-q1-gradient-descent"></a>
### 25.1 · Q1: Gradient Descent

**💎 Q: Explain gradient descent and potential issues**
```
Answer:
"Gradient descent minimizes loss by iteratively moving opposite to gradient.

Algorithm:
1. Start with random weights
2. Compute gradient ∇L
3. Update: w = w - lr × ∇L
4. Repeat until convergence

Issues:
1. Local minima: Can get stuck (less issue with deep networks)
2. Learning rate: Too high → diverge, too low → slow
3. Saddle points: Gradient near zero but not minimum
4. Vanishing gradients: Deep networks, gradients become tiny

Solutions:
- Adaptive learning rates (Adam)
- Momentum
- Better initialization
- Skip connections (ResNet)"
```


<a id="interview-q2-chain-rule"></a>
### 25.2 · Q2: Chain Rule

**💎 Q: Why is chain rule important for deep learning?**
```
Answer:
"Chain rule is the foundation of backpropagation.

Neural network is nested functions:
y = f_n(...f_2(f_1(x)))

To train, need ∂L/∂w for each weight.
Chain rule: ∂L/∂w₁ = (∂L/∂y) × (∂y/∂f_n) × ... × (∂f_1/∂w₁)

Without chain rule:
- Would need to compute each gradient independently
- Computational cost: O(n²) or worse

With chain rule (backprop):
- Reuse intermediate computations
- Computational cost: O(n)

This makes training deep networks feasible!"
```


<a id="interview-q3-vanishing-gradients"></a>
### 25.3 · Q3: Vanishing Gradients

**💎 Q: What is vanishing gradient problem?**
```
Answer:
"In deep networks, gradients can become extremely small (vanish) as they propagate backward.

Cause:
- Chain rule multiplies many small derivatives
- Sigmoid: derivative max 0.25
- 10 layers: 0.25^10 ≈ 0.0000001 (vanished!)

Effects:
- Early layers train very slowly
- Network can't learn long-term dependencies

Solutions:
1. ReLU activation (derivative 0 or 1, not small)
2. Batch normalization
3. Skip connections (ResNet)
4. Better initialization (Xavier/He)
5. LSTM/GRU for sequences

Modern networks rarely have this issue due to these techniques."
```

---


<a id="interview-probability-interview-questions"></a>
## 26 · PROBABILITY INTERVIEW QUESTIONS

**⚠️ Must-Know Interview Questions**


<a id="interview-q1-law-of-total-probability"></a>
### 26.1 · Q1: Law of Total Probability

**💎 Q: Three factories produce light bulbs. Factory A produces 30% (2% defective), Factory B produces 50% (3% defective), Factory C produces 20% (4% defective). What's the probability a random bulb is defective?**
```python
## Law of Total Probability:
## P(D) = P(D|A)·P(A) + P(D|B)·P(B) + P(D|C)·P(C)

P_A = 0.30
P_B = 0.50
P_C = 0.20

P_defective_given_A = 0.02
P_defective_given_B = 0.03
P_defective_given_C = 0.04

P_defective = (P_defective_given_A * P_A +
               P_defective_given_B * P_B +
               P_defective_given_C * P_C)

print(f"P(defective) = {P_defective:.3f}")  # 0.029 = 2.9%

## Follow-up: Given defective bulb, what's P(from Factory A)?
## Use Bayes' Theorem!
P_A_given_defective = (P_defective_given_A * P_A) / P_defective
print(f"P(A|defective) = {P_A_given_defective:.3f}")  # 0.207 = 20.7%
```


<a id="interview-q2-expected-value"></a>
### 26.2 · Q2: Expected Value

**💎 Q: You pay $1 to play. Roll die: if 6, win $5. If 1-5, win nothing. Should you play?**
```python
## Calculate expected value
## E[Winnings] = Σ (outcome × probability)

cost = 1

## Outcomes:
## Roll 6: Win $5 - $1 = $4 net
## Roll 1-5: Win $0 - $1 = -$1 net

P_win = 1/6
P_lose = 5/6

net_win = 5 - cost   # $4
net_lose = 0 - cost  # -$1

expected_value = P_win * net_win + P_lose * net_lose

print(f"Expected value: ${expected_value:.2f}")  # -$0.17

## Answer: NO! You lose $0.17 on average per game.

## Perfect Answer:
## "Calculate expected value: E[X] = 1/6 × $4 + 5/6 × (-$1) = -$0.17
##  This is a losing game. Over many plays, you'll lose $0.17 per game on average."
```


<a id="interview-q3-conditional-probability"></a>
### 26.3 · Q3: Conditional Probability

**💎 Q: 1% have disease. Test is 95% sensitive (true positive) and 90% specific (true negative). Test positive - what's probability you have disease?**
```python
## Bayes' Theorem application

P_disease = 0.01
P_healthy = 0.99

P_positive_given_disease = 0.95  # Sensitivity
P_negative_given_healthy = 0.90  # Specificity
P_positive_given_healthy = 1 - P_negative_given_healthy  # 0.10

## P(positive) using law of total probability
P_positive = (P_positive_given_disease * P_disease +
              P_positive_given_healthy * P_healthy)

print(f"P(positive) = {P_positive:.4f}")  # 0.1045

## P(disease|positive) using Bayes
P_disease_given_positive = (P_positive_given_disease * P_disease) / P_positive

print(f"P(disease|positive) = {P_disease_given_positive:.2%}")  # 9.09%

## Answer: Only 9.09% chance!
## Even with positive test, low because disease is rare.
```

---


<a id="interview-questions-from-statistics"></a>
## 27 · Questions from Statistics




<a id="interview-common-interview-questions-2"></a>
### 27.1 · Common Interview Questions:

- [ ] "Explain p-value in simple terms"
- [ ] "How do you detect outliers?"
- [ ] "Correlation vs Causation - give example"
- [ ] "Explain Central Limit Theorem"
- [ ] "How to handle skewed data?"
- [ ] "Design an A/B test"
- [ ] "Type I vs Type II error - which is worse?"

---


<a id="interview-questions-from-data-understanding-and-preparation"></a>
## 28 · Questions from Data Understanding and Preparation




<a id="interview-questions-from-time-series-analysis"></a>
## 29 · Questions from Time Series Analysis




<a id="interview-questions-from-unsupervised-learning"></a>
## 30 · Questions from Unsupervised Learning




<a id="interview-questions-from-linear-models"></a>
## 31 · Questions from Linear Models

**Interview Questions**


**Q1: Bayesian vs Frequentist regression?**
**A:**

- **Frequentist:** Weights are fixed unknowns, point estimates
- **Bayesian:** Weights are random variables, distributions
- **Advantage:** Bayesian gives uncertainty quantification

**Q2: What's the "prior"?**
**A:** Prior belief about parameters before seeing data:

- **Informative:** w ~ N(0, 0.1) - strong belief weights are small
- **Uninformative:** w ~ N(0, 100) - weak prior, let data decide

**Q3: When to use Bayesian regression?**
**A:**

- Need uncertainty quantification (medical, finance)
- Small datasets (prior helps regularize)
- Online learning (update posterior as new data arrives)
- Interpretability (probability statements)

---


**Interview Questions**


**Q1: Why Elastic Net instead of just Lasso?**
**A:** Lasso limitations:

- Unstable with correlated features
- Selects at most n features (sample size)
- Arbitrarily picks one from correlated group

Elastic Net fixes this while keeping feature selection!

**Q2: How to tune hyperparameters?**
**A:** Two parameters to tune:

- **α (overall strength):** Cross-validation over range [10⁻⁴, 10²]
- **l1_ratio (L1/L2 mix):** Try [0.1, 0.3, 0.5, 0.7, 0.9, 0.95, 0.99]
- Use ElasticNetCV for automatic tuning

**Q3: What's the difference from Lasso?**
**A:**

- **Lasso:** MSE + α Σ|w|
- **Elastic Net:** MSE + α × r × Σ|w| + α × (1-r)/2 × Σw²
- Elastic Net = Lasso + Ridge penalty (groups correlated features)

---


**Interview Questions**


**Q1: Why does Lasso create sparse solutions?**
**A:** Geometric reason - L1 constraint creates corners (diamond shape). Contours of MSE hit corners, making some weights exactly zero.

**Q2: Lasso vs Ridge for multicollinearity?**
**A:**

- **Ridge:** Better! Distributes weight across correlated features
- **Lasso:** Arbitrary picks one, sets others to zero (unstable)

**Q3: How to implement Lasso (no closed-form)?**
**A:**

- **Coordinate Descent:** Optimize one weight at a time
- **Proximal Gradient:** Gradient descent + soft thresholding
- **LARS (Least Angle Regression):** Efficient path algorithm

**Q4: What if λ is too large?**
**A:** All weights → 0, model predicts mean(y) for everything (underfitting!)

---


**Interview Questions**


**Q1: When to use Ridge?**
**A:**

- Multicollinearity (correlated features)
- Many features (prevents overfitting)
- All features are potentially useful (Ridge keeps all, just shrinks)

**Q2: How does Ridge solve multicollinearity?**
**A:** Makes (XᵀX + λI) always invertible by adding λ to diagonal:

- Standard: (XᵀX) might be singular
- Ridge: (XᵀX + λI) is always invertible

**Q3: Why scale features for Ridge?**
**A:** Penalty Σwᵢ² treats all weights equally:

- Large-scale features (income: $100K) get small weights
- Small-scale features (age: 30) get large weights
- Unfair penalization! Scale first so all features have equal footing.

**Q4: Ridge vs standard regression?**
**A:**

- **Ridge:** Better generalization, handles multicollinearity, more stable
- **Standard:** Unbiased (Ridge is biased), simpler, interpretable when few features

---


**Interview Questions**


**Q1: Is polynomial regression still "linear"?**
**A:** YES! It's linear in **parameters (weights)**, not features:

- y = w₁x + w₂x² + w₃x³ + b is LINEAR in w₁, w₂, w₃
- Solved using standard linear regression after feature transformation

**Q2: How does PolynomialFeatures work?**
**A:** Creates new features by raising existing features to powers:

```python
Original: [x₁, x₂]
Degree 2: [1, x₁, x₂, x₁², x₁x₂, x₂²]
Degree 3: [1, x₁, x₂, x₁², x₁x₂, x₂², x₁³, x₁²x₂, x₁x₂², x₂³]
```

**Q3: Polynomial vs non-linear models?**
**A:**

- **Polynomial:** Limited flexibility, fixed form, can overfit
- **Non-linear (trees, neural nets):** More flexible, learns any shape
- **When to use polynomial:** Data has clear polynomial shape, need interpretability

---


**Interview Questions**


**Q1: Simple vs Multiple Linear Regression?**
**A:**

- **Simple:** 1 feature (y = wx + b)
- **Multiple:** Many features (y = w₁x₁ + w₂x₂ + ... + b)
- Multiple can capture interactions and confounding variables

**Q2: How to interpret coefficients?**
**A:** "Holding all other features constant, a 1-unit increase in feature xᵢ leads to wᵢ units change in y"

- **Positive coefficient:** Feature increases → output increases
- **Negative coefficient:** Feature increases → output decreases
- **Magnitude:** Strength of relationship (after scaling!)

**Q3: What's the curse of dimensionality?**
**A:** As features (n) increase:

- Need exponentially more data
- Risk of overfitting increases
- Computational cost grows (O(n³) for matrix inversion)
- Solution: Feature selection, regularization, dimensionality reduction

**Q4: When to use closed-form vs gradient descent?**
**A:**

- **Closed-form (Normal Equation):** n < 10K features, want exact solution
- **Gradient Descent:** n > 10K features, large datasets, online learning

---


**Interview Questions**


**Q1: How do you find the best fit line?**
**A:** Minimize Mean Squared Error (MSE) using:

- **Closed-form:** Ordinary Least Squares (OLS) formula
- **Iterative:** Gradient Descent (useful for large datasets)

**Q2: What assumptions does linear regression make?**
**A:** **LINE** acronym:

1. **L**inearity - relationship is linear
2. **I**ndependence - observations are independent
3. **N**ormality - residuals are normally distributed
4. **E**qual variance (Homoscedasticity) - constant error variance

**Q3: What if assumptions are violated?**
**A:**

- Non-linearity → Use polynomial or non-linear models
- Heteroscedasticity → Use weighted regression or transform y
- Non-normal residuals → Use robust regression (Huber)
- Correlated errors → Use time series models (ARIMA)

**Q4: When does simple linear regression fail?**
**A:**

- Non-linear relationships (needs polynomial/non-linear models)
- Multiple confounding variables (needs multiple regression)
- Outliers dominate (needs robust regression)
- Multicollinearity (needs regularization)

---


<a id="interview-top-20-interview-questions"></a>
## 32 · Top 20 Interview Questions




<a id="interview-conceptual-must-know"></a>
### 32.1 · Conceptual (Must Know!)

**Q1: What is linear regression?**
**A:** Predicts continuous output as weighted sum of features: y = w·x + b. Finds weights by minimizing Mean Squared Error.

**Q2: How do you find optimal weights?**
**A:** Two methods:

- **Closed-form:** Normal equation w = (XᵀX)⁻¹Xᵀy (fast for small n)
- **Gradient Descent:** Iterative optimization (for large n or online learning)

**Q3: What are the assumptions?**
**A:** **LINE:**

- **L**inearity of relationship
- **I**ndependence of observations
- **N**ormality of residuals
- **E**qual variance (homoscedasticity)

**Q4: What is R²?**
**A:** Proportion of variance explained: R² = 1 - (SS_residual/SS_total)

- R² = 1: Perfect fit
- R² = 0: No better than predicting mean
- Can be negative on test set (worse than mean)

**Q5: R² vs Adjusted R²?**
**A:**

- **R²:** Always increases with more features (even random ones!)
- **Adjusted R²:** Penalizes additional features, better for model selection

**Q6: What is regularization?**
**A:** Adding penalty to loss function to prevent overfitting:

- **Ridge (L2):** MSE + λΣw² (shrinks weights)
- **Lasso (L1):** MSE + λΣ|w| (feature selection)

**Q7: L1 vs L2 regularization?**
**A:**

- **L1 (Lasso):** Creates sparse models (many weights = 0), feature selection
- **L2 (Ridge):** Shrinks all weights smoothly, handles multicollinearity better

**Q8: What is multicollinearity?**
**A:** High correlation between features. Problems:

- Unstable coefficients
- Hard to interpret
- High variance
  **Solution:** Ridge regression, remove features, or PCA

**Q9: How to detect multicollinearity?**
**A:**

- **Correlation matrix:** Check pairwise correlations (>0.8 problematic)
- **VIF (Variance Inflation Factor):** VIF > 10 indicates multicollinearity

**Q10: What is overfitting?**
**A:** Model fits training data too well, poor generalization:

- High training R², low test R²
  **Solutions:** Regularization, more data, simpler model, cross-validation


<a id="interview-practical-how-to-apply"></a>
### 32.2 · Practical (How to Apply)

**Q11: How to choose between models?**
**A:**

- Few features, no correlation → Simple Linear
- Many features, all useful → Ridge
- Many features, some irrelevant → Lasso
- Correlated + irrelevant → Elastic Net

**Q12: Why scale features?**
**A:**

- **Gradient descent:** Converges faster with similar scales
- **Regularization:** Fair penalization (large-scale features get unfairly small penalties)
- **Interpretation:** Comparable coefficient magnitudes

**Q13: Polynomial regression: How to choose degree?**
**A:** Cross-validation:

- Try degrees 1-10
- Plot validation error vs degree
- Choose degree at minimum validation error
- Watch for overfitting with high degrees

**Q14: How to tune λ (regularization strength)?**
**A:**

- **Grid search:** Try [0.001, 0.01, 0.1, 1, 10, 100, 1000]
- **Cross-validation:** 5-fold or 10-fold
- **Use built-in:** RidgeCV, LassoCV, ElasticNetCV
- Plot performance vs λ (log scale)

**Q15: What if assumptions are violated?**
**A:**

- **Non-linearity:** Polynomial regression, non-linear models
- **Heteroscedasticity:** Weighted regression, transform target
- **Non-normal residuals:** Robust regression (Huber)
- **Autocorrelation:** Time series models

**Q16: How to handle outliers?**
**A:**

- **Detect:** Plot residuals, leverage, Cook's distance
- **Handle:** Remove, robust regression (Huber, RANSAC), transform data

**Q17: Closed-form vs Gradient Descent?**
**A:**

- **Closed-form:** O(n³), exact, n < 10K features
- **Gradient Descent:** O(knd), iterative, large n, online learning
- **Use:** Closed-form unless n > 10K or streaming data

**Q18: How to interpret coefficients?**
**A:** "Holding all other features constant, 1-unit increase in xᵢ → wᵢ units change in y"

- **Sign:** Positive (↑x → ↑y), Negative (↑x → ↓y)
- **Magnitude:** After scaling, larger |w| = more important
- **p-value:** Statistical significance

**Q19: What is feature selection?**
**A:** Choosing subset of relevant features:

- **Filter:** Correlation, mutual information
- **Wrapper:** Forward/backward selection
- **Embedded:** Lasso (automatic via L1 penalty)

**Q20: Ridge vs Lasso vs Elastic Net - when to use?**
**A:**

- **Ridge:** All features useful, correlated features, need stability
- **Lasso:** Many irrelevant features, want interpretability, feature selection
- **Elastic Net:** Correlated + irrelevant features, p > n, Lasso unstable

---


<a id="interview-questions-from-tree-based-models"></a>
## 33 · Questions from Tree Based Models

**Interview Questions**


**Q1: How does Random Forest work?**
**A:** Bootstrap aggregating (bagging) + random feature subsets:
1. Train many trees on random samples (with replacement)
2. At each split, consider only random subset of features
3. Average predictions from all trees

**Q2: Why is it called "Random"?**
**A:** Two randomness sources:
1. **Bootstrap sampling** - each tree sees different random subset of data
2. **Feature sampling** - each split considers random subset of features
These decorrelate trees → better averaging

**Q3: How many trees to use?**
**A:** More is better (diminishing returns):
- **n=10:** Too few, still high variance
- **n=100:** Good starting point
- **n=500-1000:** Marginal gains, but slower
- **Rule:** Increase until OOB score plateaus

**Q4: What's max_features?**
**A:** Number of features to consider at each split:
- **'sqrt':** √n features (default for classification)
- **'log2':** log₂(n) features
- **None:** All features (becomes bagging, less random)
- **Rule:** sqrt usually optimal for most datasets

**Q5: Random Forest vs Gradient Boosting?**
**A:**
- **RF:** Parallel, fast training, less tuning, more robust
- **GB:** Sequential, slower, needs careful tuning, often more accurate
- **Use RF:** First baseline, limited time, want stability
- **Use GB:** Competition, have time to tune, want max accuracy

---


**Interview Questions**


**Q1: How does a decision tree make predictions?**
**A:** Follows path from root to leaf based on feature thresholds:
- At each node: "Is feature_i < threshold?"
- Go left (yes) or right (no)
- Leaf contains prediction (mean of training samples that reached it)

**Q2: What's the splitting criterion for regression?**
**A:** **Variance Reduction** (or MSE reduction):
- Try all features and thresholds
- Choose split that minimizes weighted variance of children
- Maximize information gain

**Q3: Why do trees overfit?**
**A:** Can grow until each leaf has 1 sample:
- Memorizes training data perfectly
- No generalization
**Solution:** Pre-pruning (max_depth, min_samples_split) or post-pruning (ccp_alpha)

**Q4: Trees vs Linear Regression?**
**A:**
- **Trees:** Handle non-linearity, no scaling, feature interactions, interpretable
- **Linear:** Faster, more stable, better for linear relationships, extrapolate
- **Use trees when:** Non-linear, complex interactions, don't need extrapolation

**Q5: What are leaf predictions?**
**A:** **Mean** of all training samples that reached that leaf:
- ŷ = (1/n) Σ yᵢ for samples in leaf
- Simple but effective!

---


<a id="interview-interview-questions-2"></a>
### 33.1 · Interview Questions

**Q1: Gradient Boosting vs Random Forest?**
**A:**
- **GB:** Sequential, more accurate, needs tuning, slower training, overfits easier
- **RF:** Parallel, fast training, robust, less tuning, slightly less accurate
- **Use GB:** When accuracy matters most, have time to tune
- **Use RF:** Fast baseline, limited time, want robustness

**Q2: Why "Gradient" Boosting?**
**A:** Uses gradient descent in function space:
- Traditional GD: optimize parameters
- Gradient Boosting: optimize functions (add trees in direction of negative gradient)
- Each tree is a "step" in function space

**Q3: What's the learning rate?**
**A:** Shrinks contribution of each tree:
- Update: F = F_old + lr × new_tree
- Lower lr → slower learning, more trees needed, less overfitting
- Typical: 0.01-0.1
- Trade-off: accuracy vs speed

**Q4: Why shallow trees (max_depth=3-5)?**
**A:** Boosting creates complexity through ensemble:
- Each tree only needs to capture simple patterns
- Deep trees → overfit → poor ensemble
- Shallow trees (stumps even!) → better generalization
- 100 shallow trees > 10 deep trees!

**Q5: What's subsample parameter?**
**A:** Fraction of samples to use per tree (< 1.0):
- subsample=0.8 → Use random 80% for each tree
- Adds randomness (like Random Forest)
- Reduces overfitting
- Faster training
- Called "Stochastic Gradient Boosting"

---

*[Due to length constraints, I'll continue with XGBoost, LightGBM, CatBoost, and remaining sections in the next part. Should I continue?]*

---

**Created:** 2026-11-12  
**Tags:** #decision-trees #random-forest #gradient-boosting #ensemble #machine-learning  
**Difficulty:** ⭐⭐⭐ Intermediate to Advanced  
**Status:** Part 1 of 2 - Foundation + RF + GB completed
**Next:** XGBoost, LightGBM, CatBoost, Comparison Tables, Interview Prep


<a id="interview-questions-from-model-evaluation"></a>
## 34 · Questions from Model Evaluation




<a id="additional-chapter-questions"></a>
## 35 · Additional chapter questions

**COMMON QUESTIONS**

**💎 "Do I really need math for ML?"**

**Short answer: YES, but...**

**Level 1 (User):** Use pre-built models
- Math needed: 20%
- Just understand inputs/outputs

**Level 2 (Practitioner):** Tune and apply models
- Math needed: 60%
- Understand what's happening inside

**Level 3 (Expert):** Build custom solutions
- Math needed: 90%
- Debug, optimize, create new methods

**Level 4 (Researcher):** Invent new algorithms
- Math needed: 100%
- Read papers, prove theorems

**💎 "Can I learn ML without strong math?"**

**Yes, BUT:**
```
Without math, you can:
✅ Use scikit-learn
✅ Fine-tune models
✅ Build basic applications

Without math, you CANNOT:
❌ Understand why models fail
❌ Debug complex issues
❌ Read research papers
❌ Create custom architectures
❌ Optimize effectively

Think of it like driving:
- No math = Automatic car (limited control)
- With math = Manual car (full control)
```

**💎 "What math is most important?"**

**Priority ranking:**
```
1. Linear Algebra (40% importance)
   - Used EVERYWHERE in ML
   - Neural nets, PCA, SVD
   
2. Probability (30% importance)
   - Understanding uncertainty
   - All ML is probabilistic
   
3. Calculus (25% importance)
   - Training and optimization
   - Gradient descent
   
4. Statistics (5% importance)
   - Covered separately
```

---

**INTERVIEW MATH QUESTIONS**

**⚠️ Common Math Interview Questions**

**Linear Algebra**

**💎 Q1: Explain dot product and its ML use**
```
Perfect Answer:
"Dot product measures similarity between vectors.

Formula: a · b = |a| |b| cos(θ)

ML Applications:
1. Neural Networks: Computing layer outputs
2. Similarity: Cosine similarity in recommendations
3. Projections: PCA component computation

Example in code:
similarity = np.dot(user_vector, item_vector)
Higher dot product = More similar"
```

**Calculus**

**💎 Q2: Explain gradient descent**
```
Perfect Answer:
"Gradient descent is an optimization algorithm that:

1. Calculates gradient (direction of steepest ascent)
2. Moves opposite direction (descend)
3. Uses learning rate to control step size

Formula:
w_new = w_old - learning_rate * gradient

It's how neural networks learn by minimizing loss.

Key insight: Gradient points uphill, we go downhill."
```

**Probability**

**💎 Q3: Explain Bayes' Theorem in ML context**
```
Perfect Answer:
"Bayes' Theorem: P(A|B) = P(B|A) * P(A) / P(B)

In ML terms:
P(Class|Data) = P(Data|Class) * P(Class) / P(Data)

Posterior = Likelihood * Prior / Evidence

Used in:
1. Naive Bayes classifier
2. Spam detection
3. Medical diagnosis
4. Bayesian networks

It lets us update beliefs given new evidence."
```

---

