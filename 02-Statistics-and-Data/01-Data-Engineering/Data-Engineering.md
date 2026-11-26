# Data Engineering

*Last updated: 27 November 2026 · Simple explanations, editable processes and detailed topic notes.*

**Contents**

- [01 · Start here](#engineering-start)
- [02 · Follow one complete process](#engineering-worked-process)
- [03 · Data Engineering and Analytics Engineering](#engineering-data-engineering-and-analytics-engineering)
- [04 · Build a trustworthy analytics table](#practice-build-a-trustworthy-analytics-table)
- [05 · Data Engineering for ML](#data-engineering-for-ml)
    - [5.1 · Data Pipelines](#data-pipelines)
    - [5.2 · ETL Processes](#etl-processes)
    - [5.3 · Data Validation](#data-validation)
    - [5.4 · Data Versioning](#data-versioning)
        - [5.4.1 · DVC](#dvc)
        - [5.4.2 · Git LFS](#git-lfs)
    - [5.5 · Workflow Orchestration](#workflow-orchestration)
        - [5.5.1 · Apache Airflow](#apache-airflow)
        - [5.5.2 · Prefect](#prefect)
        - [5.5.3 · Kubeflow Pipelines](#kubeflow-pipelines)
- [06 · Data Modeling and Storage](#data-modeling-and-storage)
    - [6.1 · Table Grain Keys Cardinality and Join Fanout](#table-grain-keys-cardinality-and-join-fanout)
    - [6.2 · Transactions Isolation and Indexes](#transactions-isolation-and-indexes)
    - [6.3 · Normalization and Dimensional Modeling](#normalization-and-dimensional-modeling)
    - [6.4 · Fact and Dimension Tables](#fact-and-dimension-tables)
    - [6.5 · Slowly Changing Dimensions](#slowly-changing-dimensions)
    - [6.6 · Columnar Formats Partitioning and File Sizing](#columnar-formats-partitioning-and-file-sizing)
    - [6.7 · Warehouses Lakes and Lakehouses](#warehouses-lakes-and-lakehouses)
- [07 · Ingestion and Transformation](#ingestion-and-transformation)
    - [7.1 · Batch Streaming and Change Data Capture](#batch-streaming-and-change-data-capture)
    - [7.2 · Event Time Watermarks and Late Arrivals](#event-time-watermarks-and-late-arrivals)
    - [7.3 · Idempotency Deduplication and Delivery Semantics](#idempotency-deduplication-and-delivery-semantics)
    - [7.4 · Incremental Models Backfills and Reprocessing](#incremental-models-backfills-and-reprocessing)
    - [7.5 · Distributed Execution Shuffles and Query Plans](#distributed-execution-shuffles-and-query-plans)
    - [7.6 · Data Contracts Schema Evolution and Lineage](#data-contracts-schema-evolution-and-lineage)
    - [7.7 · Quality Tests Freshness and Reconciliation](#quality-tests-freshness-and-reconciliation)
- [08 · Analytics Engineering](#analytics-engineering)
    - [8.1 · Staging Intermediate and Mart Layers](#staging-intermediate-and-mart-layers)
    - [8.2 · Metric Definitions and Semantic Layers](#metric-definitions-and-semantic-layers)
    - [8.3 · BI Dashboards and Data Documentation](#bi-dashboards-and-data-documentation)
    - [8.4 · Orchestration Dependencies Retries and SLAs](#orchestration-dependencies-retries-and-slas)
    - [8.5 · Cost Performance and Ownership](#cost-performance-and-ownership)
- [09 · Pipeline Lab](#pipeline-lab)
    - [9.1 · Ingest Raw Events Validate Build a Mart and Backfill](#ingest-raw-events-validate-build-a-mart-and-backfill)
    - [9.2 · Demonstrate Reruns Schema Changes and Duplicate Events](#demonstrate-reruns-schema-changes-and-duplicate-events)
- [10 · Build an orders table that tolerates late events](#practical-case)
- [11 · Data Engineering](#engineering-data-engineering)
- [12 · Key Concepts](#engineering-key-concepts)
    - [12.1 · data-pipelines|Data Pipelines]]](#engineering-data-pipelinesdata-pipelines)
    - [12.2 · batch-vs-streaming|Batch vs Streaming Processing]]](#engineering-batch-vs-streamingbatch-vs-streaming-processing)
    - [12.3 · data-storage|Data Storage Solutions]]](#engineering-data-storagedata-storage-solutions)
    - [12.4 · orchestration|Workflow Orchestration]]](#engineering-orchestrationworkflow-orchestration)
    - [12.5 · data-quality|Data Quality]]](#engineering-data-qualitydata-quality)
    - [12.6 · data-modeling|Data Modeling]]](#engineering-data-modelingdata-modeling)
- [13 · Advanced Topics](#engineering-advanced-topics)
- [14 · Common Pitfalls](#engineering-common-pitfalls)
- [15 · Best Practices](#engineering-best-practices)

<a id="engineering-start"></a>
## 01 · Start here

**Data engineering builds reliable ways to collect, store, transform and serve data.** Analytics engineering turns that data into tested tables with clear business definitions.

| Step | What we decide | What can go wrong |
|---|---|---|
| Define | One row represents what? Which key identifies it? | Orders mixed with order items; double counting |
| Collect | Batch files, API calls or change events? | Missing events, duplicates, changing schemas |
| Store | Database, warehouse, lake or lakehouse? | Unsuitable access patterns and rising cost |
| Transform | Types, joins, business rules and history | Wrong joins, overwritten history, future data |
| Serve | Tables/features available by a stated deadline | Stale data and inconsistent definitions |
| Operate | Tests, ownership, lineage and recovery | Silent failure and no safe way to replay |

**ETL:** transform before loading the target. **ELT:** load first, then transform there. Neither removes the need for validation. A data contract states fields, types, meaning, ownership and change rules.

A normalized source reduces update anomalies. A star model groups a fact table around a declared grain and joins dimensions for analysis. A fact table may contain transactions, periodic snapshots or accumulating snapshots; choose its grain before choosing measures.


<a id="engineering-worked-process"></a>
## 02 · Follow one complete process

**Order updates arrive more than once.** We want the current order state, without counting a replay as another sale.

| Arrival | Event ID | Order ID | Version | Amount | Action |
|---:|---|---|---:|---:|---|
| 1 | e1 | 42 | 1 | 100 | Insert order 42 |
| 2 | e2 | 42 | 2 | 120 | Update to version 2 |
| 3 | e2 | 42 | 2 | 120 | Replay: no second update/count |
| 4 | e1 | 42 | 1 | 100 | Older version: do not overwrite version 2 |

![Replay-safe loading writes the sink before committing progress](../../images/curriculum/02-Statistics-and-Data/01-Data-Engineering/002-engineering-idempotent-load.png)

1. Validate the schema and required keys; keep rejected records for inspection.
2. Use the event ID to recognize replay. Use the order ID to identify the business entity.
3. Apply a version-aware upsert. Store deletion events as a defined delete/tombstone rule.
4. Mark progress only after the sink write is safe. A crash may cause replay, so writes must tolerate replay.
5. Reconcile source counts and totals. The current-state table has one order worth **120**, not a sales total of 460.

**Exactly-once results depend on the whole source–processing–sink design.** A checkpoint alone is not enough. Use transactional coordination or replay-safe writes with clear guarantees. Two conflicting updates at the same version need a conflict rule.

![Event time and arrival time differ; some events arrive late](../../images/curriculum/02-Statistics-and-Data/01-Data-Engineering/001-engineering-event-arrival-time.png)

**Event time** says when something happened; **processing time** says when the system handled it. A watermark is a progress estimate used with a late-data policy, not proof that no older event can arrive. Decide whether to update closed windows, keep late records separately or reject them.

| Need | Approach | Check |
|---|---|---|
| Correct a historic transformation | Versioned backfill | Reconcile before replacing published tables |
| Keep dimension history | SCD Type 2 with validity ranges | No overlapping active ranges per entity |
| Repeat a failed task | Idempotent operation | Same input does not double the result |
| Follow a value to its origin | Lineage | Include source, transformation and version |
| Supply training features | Point-in-time join | Value was available at prediction time |

Reference: [Apache Kafka delivery semantics](https://kafka.apache.org/41/design/design/).


<a id="engineering-data-engineering-and-analytics-engineering"></a>
## 03 · Data Engineering and Analytics Engineering

One document from data modeling and storage through pipelines, analytics models, and the pipeline lab.


<a id="practice-build-a-trustworthy-analytics-table"></a>
## 04 · Build a trustworthy analytics table

A pipeline works like a warehouse receipt. You need to know what arrived, what changed, and whether processing it twice alters the ledger.


**Ingest events** → **Transform safely** → **Publish a mart**

A listing event arrives twice after a delivery retry. Deduplicate by event ID before calculating daily active listings. A rerun for the affected partition should give the same count.


| Situation | What to try |
| --- | --- |
| Freshness measured in hours | Use a scheduled batch with replay. |
| Decisions need fresh events | Stream and define late-event rules. |
| Several dashboards use the measure | Centralize metric logic and test the grain. |


<a id="data-engineering-for-ml"></a>
## 05 · Data Engineering for ML

Models need features and labels aligned to the time at which predictions would have been made. Store feature definitions, availability timestamps, splits, and input snapshots. If the same transformation supports training and serving, test both paths on the same known record.


<a id="data-pipelines"></a>
### 5.1 · Data Pipelines

![A pipeline turns a bounded input or event stream into a data product under a declared contract. Each stage should define its input, output, ownership, and retry behavior. Stage boundaries also create places to compare counts and reject invalid records.](../../images/curriculum/02-Data-Science/01-Data-Engineering-and-Analytics-Engineering/007-data-pipelines.png)

A pipeline turns a bounded input or event stream into a data product under a declared contract. Each stage should define its input, output, ownership, and retry behavior. Stage boundaries also create places to compare counts and reject invalid records.


<a id="etl-processes"></a>
### 5.2 · ETL Processes

![ETL transforms records before loading to the target, useful when payloads must be masked or normalized before entering it. ELT loads first and transforms using destination compute, retaining raw detail where permission and governance allow. Fixed operational constraints such as data residency can decide the order.](../../images/curriculum/02-Data-Science/01-Data-Engineering-and-Analytics-Engineering/008-etl-processes.png)

ETL transforms records before loading to the target, useful when payloads must be masked or normalized before entering it. ELT loads first and transforms using destination compute, retaining raw detail where permission and governance allow. Fixed operational constraints such as data residency can decide the order.


<a id="data-validation"></a>
### 5.3 · Data Validation

![Test schema, uniqueness, accepted values, foreign-key coverage, and expected totals. Validate early enough to locate defects and late enough to verify the product people consume. For example, a row count alone cannot detect doubled revenue from duplicate joined keys.](../../images/curriculum/02-Data-Science/01-Data-Engineering-and-Analytics-Engineering/009-data-validation.png)

Test schema, uniqueness, accepted values, foreign-key coverage, and expected totals. Validate early enough to locate defects and late enough to verify the product people consume. For example, a row count alone cannot detect doubled revenue from duplicate joined keys.

**Worked process — An idempotent merge prevents replay from changing the result**

![An idempotent merge prevents replay from changing the result. Events: id1=10, id2=20, id2=20 again; primary grain is event ID. Raw delivered count=3 and amount=50. Unique IDs=2 and unique amount=30. Replaying the same event IDs adds zero new records. The published result should remain 2 rows totaling 30 after a retry.](../../images/curriculum/02-Data-Science/01-Data-Engineering-and-Analytics-Engineering/043-data-validation-worked-calculation.png)

Events: id1=10, id2=20, id2=20 again; primary grain is event ID.

Validate event schema, resolve duplicate IDs according to a documented policy, and publish a version only after uniqueness and reconciliation checks pass.

Raw delivered count=3 and amount=50. Unique IDs=2 and unique amount=30. Replaying the same event IDs adds zero new records.

The published result should remain 2 rows totaling 30 after a retry.

**When this helps.** Use a stable idempotency key at the write boundary and reconcile both counts and amounts.

**Check before applying.** If a repeated ID can carry a correction, record the versioning and conflict policy. Dropping duplicates arbitrarily can discard legitimate updates.


<a id="data-versioning"></a>
### 5.4 · Data Versioning

Record a stable dataset reference, schema version, source interval, and transformation revision for each run. A timestamp alone may point at mutated data. Use immutable snapshots or manifests so a model evaluation can be reproduced even after corrected source data arrive.


<a id="dvc"></a>
#### 5.4.1 · DVC

![DVC tracks datasets and model artifacts through metadata alongside Git, with payloads in a cache or remote. Use it when code and a relatively small set of reproducible artifacts need to move together across experiments. It does not replace production orchestration or warehouse governance. DVC user guide](../../images/curriculum/02-Data-Science/01-Data-Engineering-and-Analytics-Engineering/011-dvc.png)

DVC tracks datasets and model artifacts through metadata alongside Git, with payloads in a cache or remote. Use it when code and a relatively small set of reproducible artifacts need to move together across experiments. It does not replace production orchestration or warehouse governance. [DVC user guide](https://doc.dvc.org/user-guide)


<a id="git-lfs"></a>
#### 5.4.2 · Git LFS

![Git LFS stores a small pointer in the repository and transfers large referenced content through an LFS service. Use it for selected artifacts that belong in normal repository history. Frequent dense dataset snapshots, access-sensitive records, and rapidly changing partitions often suit managed object storage or table versioning better.](../../images/curriculum/02-Data-Science/01-Data-Engineering-and-Analytics-Engineering/012-git-lfs.png)

Git LFS stores a small pointer in the repository and transfers large referenced content through an LFS service. Use it for selected artifacts that belong in normal repository history. Frequent dense dataset snapshots, access-sensitive records, and rapidly changing partitions often suit managed object storage or table versioning better.


<a id="workflow-orchestration"></a>
### 5.5 · Workflow Orchestration

An orchestrator decides when jobs run, enforces dependencies, records outcomes, and retries recoverable failures. Keep data transformations inside separately testable tasks. Check retry safety and avoid publishing a result before its upstream validation completes.


<a id="apache-airflow"></a>
#### 5.5.1 · Apache Airflow

![Airflow arranges tasks in DAGs and is well suited to scheduled jobs with dependency tracking and backfills. Pass references to large data products between tasks, while storing the data in a durable location. Keep each task repeatable for a particular interval. Airflow core concepts](../../images/curriculum/02-Data-Science/01-Data-Engineering-and-Analytics-Engineering/014-apache-airflow.png)

Airflow arranges tasks in DAGs and is well suited to scheduled jobs with dependency tracking and backfills. Pass references to large data products between tasks, while storing the data in a durable location. Keep each task repeatable for a particular interval. [Airflow core concepts](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/index.html)


<a id="prefect"></a>
#### 5.5.2 · Prefect

![Prefect organizes Python flows and tasks and adds orchestration for runs. It is useful when existing Python workflows need retries, scheduling, and runtime visibility. Keep policy for retry and output identity explicit where a flow has side effects. Prefect concepts](../../images/curriculum/02-Data-Science/01-Data-Engineering-and-Analytics-Engineering/015-prefect.png)

Prefect organizes Python flows and tasks and adds orchestration for runs. It is useful when existing Python workflows need retries, scheduling, and runtime visibility. Keep policy for retry and output identity explicit where a flow has side effects. [Prefect concepts](https://docs.prefect.io/)


<a id="kubeflow-pipelines"></a>
#### 5.5.3 · Kubeflow Pipelines

![Use containerized pipeline components with declared parameters and artifacts when ML workflows must run on compatible backends. A training component can emit a versioned model and evaluation report consumed by a later component. Use the added infrastructure when reproducibility and run management justify it. Kubeflow Pipelines overview](../../images/curriculum/02-Data-Science/01-Data-Engineering-and-Analytics-Engineering/016-kubeflow-pipelines.png)

Use containerized pipeline components with declared parameters and artifacts when ML workflows must run on compatible backends. A training component can emit a versioned model and evaluation report consumed by a later component. Use the added infrastructure when reproducibility and run management justify it. [Kubeflow Pipelines overview](https://www.kubeflow.org/docs/components/pipelines/overview/)


<a id="data-modeling-and-storage"></a>
## 06 · Data Modeling and Storage

Start by writing the grain and dominant queries. Use rows arranged for transactions when single-record updates dominate, and columnar storage when analysis scans many rows and few attributes. Test query plans and data integrity before standardizing a representation.


<a id="table-grain-keys-cardinality-and-join-fanout"></a>
### 6.1 · Table Grain Keys Cardinality and Join Fanout

![Grain describes what one row means. If purchases have one row per order and line items have many rows per order, summing a purchase total after the join repeats it once per item. Aggregate the detail to order grain first or intentionally compute totals from the detail values.](../../images/curriculum/02-Data-Science/01-Data-Engineering-and-Analytics-Engineering/018-table-grain-keys-cardinality-and-join-fanout.png)

Grain describes what one row means. If purchases have one row per order and line items have many rows per order, summing a purchase total after the join repeats it once per item. Aggregate the detail to order grain first or intentionally compute totals from the detail values.


<a id="transactions-isolation-and-indexes"></a>
### 6.2 · Transactions Isolation and Indexes

![Transactions group changes into an atomic unit. Isolation controls which concurrent effects a transaction can observe. An index can improve selective lookups at the cost of writes and storage. Select an isolation level by the anomalies you must prevent and verify using concurrent tests.](../../images/curriculum/02-Data-Science/01-Data-Engineering-and-Analytics-Engineering/019-transactions-isolation-and-indexes.png)

Transactions group changes into an atomic unit. Isolation controls which concurrent effects a transaction can observe. An index can improve selective lookups at the cost of writes and storage. Select an isolation level by the anomalies you must prevent and verify using concurrent tests.


<a id="normalization-and-dimensional-modeling"></a>
### 6.3 · Normalization and Dimensional Modeling

![Normalization reduces duplication and update anomalies in operational systems. Dimensional modeling flattens common descriptive attributes and organizes facts for easy aggregation. Choose based on workload, while protecting keys and avoiding inconsistent metric definitions.](../../images/curriculum/02-Data-Science/01-Data-Engineering-and-Analytics-Engineering/020-normalization-and-dimensional-modeling.png)

Normalization reduces duplication and update anomalies in operational systems. Dimensional modeling flattens common descriptive attributes and organizes facts for easy aggregation. Choose based on workload, while protecting keys and avoiding inconsistent metric definitions.


<a id="fact-and-dimension-tables"></a>
### 6.4 · Fact and Dimension Tables

![Facts record observations such as one row per purchased line item. Dimensions supply descriptive context such as product category. Decide which measures are additive. Inventory balances can sum across products on one day but summing daily balances across a week usually answers the wrong question.](../../images/curriculum/02-Data-Science/01-Data-Engineering-and-Analytics-Engineering/021-fact-and-dimension-tables.png)

Facts record observations such as one row per purchased line item. Dimensions supply descriptive context such as product category. Decide which measures are additive. Inventory balances can sum across products on one day but summing daily balances across a week usually answers the wrong question.


<a id="slowly-changing-dimensions"></a>
### 6.5 · Slowly Changing Dimensions

![A Type 1 update overwrites a dimension attribute, while Type 2 preserves versions with effective time ranges and usually separate surrogate keys. Use Type 2 for historical analyses such as the region at the time of sale. Enforce non-overlapping ranges so an as-of join returns one matching record.](../../images/curriculum/02-Data-Science/01-Data-Engineering-and-Analytics-Engineering/022-slowly-changing-dimensions.png)

A Type 1 update overwrites a dimension attribute, while Type 2 preserves versions with effective time ranges and usually separate surrogate keys. Use Type 2 for historical analyses such as the region at the time of sale. Enforce non-overlapping ranges so an as-of join returns one matching record.

A customer moves from region A to B on 1 April. A type-1 overwrite puts both March and April historical orders in B. A type-2 dimension keeps rows with validity intervals, so a March order joins to A and an April order to B. Check nonoverlapping intervals per customer and exactly one matched version at each event timestamp.


<a id="columnar-formats-partitioning-and-file-sizing"></a>
### 6.6 · Columnar Formats Partitioning and File Sizing

![Columnar formats let engines read needed columns and skip some data using metadata. Partition on frequently filtered, low-enough-cardinality attributes such as date. Too many small files incur scheduling and listing overhead. Measure scan bytes, file count, and data skew before deciding partition size.](../../images/curriculum/02-Data-Science/01-Data-Engineering-and-Analytics-Engineering/023-columnar-formats-partitioning-and-file-sizing.png)

Columnar formats let engines read needed columns and skip some data using metadata. Partition on frequently filtered, low-enough-cardinality attributes such as date. Too many small files incur scheduling and listing overhead. Measure scan bytes, file count, and data skew before deciding partition size.


<a id="warehouses-lakes-and-lakehouses"></a>
### 6.7 · Warehouses Lakes and Lakehouses

![A warehouse prioritizes governed analytical queries; a lake keeps diverse raw and refined objects; a lakehouse uses a table layer to add metadata and transactional features to lake storage. Choose based on access patterns, governance, and operations rather than using a product label as proof of guarantees.](../../images/curriculum/02-Data-Science/01-Data-Engineering-and-Analytics-Engineering/024-warehouses-lakes-and-lakehouses.png)

A warehouse prioritizes governed analytical queries; a lake keeps diverse raw and refined objects; a lakehouse uses a table layer to add metadata and transactional features to lake storage. Choose based on access patterns, governance, and operations rather than using a product label as proof of guarantees.


<a id="ingestion-and-transformation"></a>
## 07 · Ingestion and Transformation

Ingestion captures what arrived and when. Transformation translates source shapes into consistent downstream entities. Preserve source identifiers and the raw payload when allowed so you can rerun a repaired transformation without requesting the source again.


<a id="batch-streaming-and-change-data-capture"></a>
### 7.1 · Batch Streaming and Change Data Capture

![Batch. Bounded periodic jobs and manageable freshness targets · Consumers wait for the next load Streaming. Low-latency incremental updates · Adds state and late-data handling CDC. Replicate inserts, updates, and deletes from a source log · Requires durable offsets and correct ordering](../../images/curriculum/02-Data-Science/01-Data-Engineering-and-Analytics-Engineering/026-batch-streaming-and-change-data-capture.png)

| Method | Use | Tradeoff |
| --- | --- | --- |
| Batch | Bounded periodic jobs and manageable freshness targets | Consumers wait for the next load |
| Streaming | Low-latency incremental updates | Adds state and late-data handling |
| CDC | Replicate inserts, updates, and deletes from a source log | Requires durable offsets and correct ordering |


<a id="event-time-watermarks-and-late-arrivals"></a>
### 7.2 · Event Time Watermarks and Late Arrivals

![Event time is when a business event happened; processing time is when the pipeline saw it. A watermark is an estimate of progress through event time and helps close windows. Set a lateness policy based on observed delays and update published outputs or quarantine late records according to the consumer contract.](../../images/curriculum/02-Data-Science/01-Data-Engineering-and-Analytics-Engineering/027-event-time-watermarks-and-late-arrivals.png)

Event time is when a business event happened; processing time is when the pipeline saw it. A watermark is an estimate of progress through event time and helps close windows. Set a lateness policy based on observed delays and update published outputs or quarantine late records according to the consumer contract.


<a id="idempotency-deduplication-and-delivery-semantics"></a>
### 7.3 · Idempotency Deduplication and Delivery Semantics

![An idempotent rerun applies the same logical event once even if processing repeats. Use stable event IDs and upsert or replace a deterministic output partition. At-least-once delivery needs deduplication. An exactly-once claim is only meaningful when it covers the relevant source, state, sink, and side effects.](../../images/curriculum/02-Data-Science/01-Data-Engineering-and-Analytics-Engineering/028-idempotency-deduplication-and-delivery-semantics.png)

An idempotent rerun applies the same logical event once even if processing repeats. Use stable event IDs and upsert or replace a deterministic output partition. At-least-once delivery needs deduplication. An exactly-once claim is only meaningful when it covers the relevant source, state, sink, and side effects.


<a id="incremental-models-backfills-and-reprocessing"></a>
### 7.4 · Incremental Models Backfills and Reprocessing

![Incremental jobs update changed partitions instead of rebuilding everything. Use an overlap window for late updates and merge on stable keys. Backfills should pass explicit dates, be safe to rerun, and reconcile totals against a complete rebuild on a small sample first.](../../images/curriculum/02-Data-Science/01-Data-Engineering-and-Analytics-Engineering/029-incremental-models-backfills-and-reprocessing.png)

Incremental jobs update changed partitions instead of rebuilding everything. Use an overlap window for late updates and merge on stable keys. Backfills should pass explicit dates, be safe to rerun, and reconcile totals against a complete rebuild on a small sample first.


<a id="distributed-execution-shuffles-and-query-plans"></a>
### 7.5 · Distributed Execution Shuffles and Query Plans

![A shuffle redistributes records for joins, groups, or ordering and can dominate runtime. Inspect the physical plan and partition metrics, especially for a key that sends most rows to one worker. Reduce data early or use an appropriate broadcast join only when its smaller side fits safely.](../../images/curriculum/02-Data-Science/01-Data-Engineering-and-Analytics-Engineering/030-distributed-execution-shuffles-and-query-plans.png)

A shuffle redistributes records for joins, groups, or ordering and can dominate runtime. Inspect the physical plan and partition metrics, especially for a key that sends most rows to one worker. Reduce data early or use an appropriate broadcast join only when its smaller side fits safely.


<a id="data-contracts-schema-evolution-and-lineage"></a>
### 7.6 · Data Contracts Schema Evolution and Lineage

![Specify names, types, nullability, units, keys, freshness, and producers. Additive nullable columns are often easier to adopt than a rename or type change. Test reader compatibility and track lineage so an upstream revision can be traced through affected reports and models.](../../images/curriculum/02-Data-Science/01-Data-Engineering-and-Analytics-Engineering/031-data-contracts-schema-evolution-and-lineage.png)

Specify names, types, nullability, units, keys, freshness, and producers. Additive nullable columns are often easier to adopt than a rename or type change. Test reader compatibility and track lineage so an upstream revision can be traced through affected reports and models.


<a id="quality-tests-freshness-and-reconciliation"></a>
### 7.7 · Quality Tests Freshness and Reconciliation

![A useful quality suite includes uniqueness for identity, freshness for timing, and reconciliation for business totals. Decide which failures block publishing and which trigger an investigation. Calibrate alert thresholds against seasonal changes so alerts remain meaningful.](../../images/curriculum/02-Data-Science/01-Data-Engineering-and-Analytics-Engineering/032-quality-tests-freshness-and-reconciliation.png)

A useful quality suite includes uniqueness for identity, freshness for timing, and reconciliation for business totals. Decide which failures block publishing and which trigger an investigation. Calibrate alert thresholds against seasonal changes so alerts remain meaningful.


<a id="analytics-engineering"></a>
## 08 · Analytics Engineering

Analytics engineers turn source records into documented, testable business entities. Use common definitions such as paid order, active user, or net revenue as governed models or metrics. Revised definitions should specify whether historical numbers are recomputed.


<a id="staging-intermediate-and-mart-layers"></a>
### 8.1 · Staging Intermediate and Mart Layers

![Staging models standardize each source entity without changing its natural grain. Intermediate models combine reusable rules. Marts expose business-facing grains and measures. Avoid hiding cardinality changes inside a vaguely named staging step.](../../images/curriculum/02-Data-Science/01-Data-Engineering-and-Analytics-Engineering/034-staging-intermediate-and-mart-layers.png)

Staging models standardize each source entity without changing its natural grain. Intermediate models combine reusable rules. Marts expose business-facing grains and measures. Avoid hiding cardinality changes inside a vaguely named staging step.


<a id="metric-definitions-and-semantic-layers"></a>
### 8.2 · Metric Definitions and Semantic Layers

![Define measures with a numerator, denominator, time basis, filters, grain, and owner. A semantic layer exposes these definitions consistently across tools. Test the results against examples including cancellations, late corrections, and missing joins.](../../images/curriculum/02-Data-Science/01-Data-Engineering-and-Analytics-Engineering/035-metric-definitions-and-semantic-layers.png)

Define measures with a numerator, denominator, time basis, filters, grain, and owner. A semantic layer exposes these definitions consistently across tools. Test the results against examples including cancellations, late corrections, and missing joins.


<a id="bi-dashboards-and-data-documentation"></a>
### 8.3 · BI Dashboards and Data Documentation

![A dashboard should show what question each metric answers, how fresh it is, and whether the comparison uses comparable periods. Include data owner and metric links so users can resolve discrepancies. A chart with attractive numbers has little value if the denominator is unknown.](../../images/curriculum/02-Data-Science/01-Data-Engineering-and-Analytics-Engineering/036-bi-dashboards-and-data-documentation.png)

A dashboard should show what question each metric answers, how fresh it is, and whether the comparison uses comparable periods. Include data owner and metric links so users can resolve discrepancies. A chart with attractive numbers has little value if the denominator is unknown.


<a id="orchestration-dependencies-retries-and-slas"></a>
### 8.4 · Orchestration Dependencies Retries and SLAs

![Set dependency checks, retry bounds, and freshness targets. Separate an operational objective from the agreement with consumers about when data can be relied on. When a dependency is late, a published status or withheld publish step is clearer than silently displaying stale totals.](../../images/curriculum/02-Data-Science/01-Data-Engineering-and-Analytics-Engineering/037-orchestration-dependencies-retries-and-slas.png)

Set dependency checks, retry bounds, and freshness targets. Separate an operational objective from the agreement with consumers about when data can be relied on. When a dependency is late, a published status or withheld publish step is clearer than silently displaying stale totals.


<a id="cost-performance-and-ownership"></a>
### 8.5 · Cost Performance and Ownership

![Track scanned bytes, runtime, storage, memory, and failure rates by job or model. An optimization succeeds when it preserves results and improves the relevant cost or latency. Assign ownership for data quality and for responding to broken contracts.](../../images/curriculum/02-Data-Science/01-Data-Engineering-and-Analytics-Engineering/038-cost-performance-and-ownership.png)

Track scanned bytes, runtime, storage, memory, and failure rates by job or model. An optimization succeeds when it preserves results and improves the relevant cost or latency. Assign ownership for data quality and for responding to broken contracts.


<a id="pipeline-lab"></a>
## 09 · Pipeline Lab

Build a daily order mart over a fixture containing duplicate IDs, missing amounts, and a late event. The goal is a deterministic result, a clear quarantine report, and proof that retries do not change correct totals. Start with a small local dataset.


<a id="ingest-raw-events-validate-build-a-mart-and-backfill"></a>
### 9.1 · Ingest Raw Events Validate Build a Mart and Backfill

![Preserve each raw event, validate keys and amounts, deduplicate by event identity, and aggregate valid purchases by event date. Rebuild one date using the same transformation and compare it to the originally published output. Record input versions and rows excluded.](../../images/curriculum/02-Data-Science/01-Data-Engineering-and-Analytics-Engineering/040-ingest-raw-events-validate-build-a-mart-and-backfill.png)

Preserve each raw event, validate keys and amounts, deduplicate by event identity, and aggregate valid purchases by event date. Rebuild one date using the same transformation and compare it to the originally published output. Record input versions and rows excluded.


<a id="demonstrate-reruns-schema-changes-and-duplicate-events"></a>
### 9.2 · Demonstrate Reruns Schema Changes and Duplicate Events

![Events A = 12 and B = 8 should yield daily revenue of 20. Replay B and verify the total stays 20. Add a nullable new source field and verify older payloads still parse. Then add late event C = 5 for that date and verify a bounded backfill publishes 25 once.](../../images/curriculum/02-Data-Science/01-Data-Engineering-and-Analytics-Engineering/041-demonstrate-reruns-schema-changes-and-duplicate-events.png)

Events A = 12 and B = 8 should yield daily revenue of 20. Replay B and verify the total stays 20. Add a nullable new source field and verify older payloads still parse. Then add late event C = 5 for that date and verify a bounded backfill publishes 25 once.


<a id="practical-case"></a>
## 10 · Build an orders table that tolerates late events

![Situation. An order placed Monday is delivered to the warehouse Wednesday, after Monday's report has run. Keep event_time and ingestion_time separately. Use event_time for business dates and ingestion_time to find newly arrived records. Reason through it. Deduplicate using immutable event IDs, then merge by the declared data grain. Recompute affected Monday aggregates. Record which partitions were updated and reconcile raw and published totals by date. Verify. Replaying the Wednesday import should leave totals unchanged. Simulate one duplicate, one late event, and one correction to an existing order. Record deletion and retention semantics for downstream tables.](../../images/curriculum/02-Data-Science/01-Data-Engineering-and-Analytics-Engineering/042-practical-case.png)

An order placed Monday is delivered to the warehouse Wednesday, after Monday's report has run. Keep event_time and ingestion_time separately. Use event_time for business dates and ingestion_time to find newly arrived records.

Deduplicate using immutable event IDs, then merge by the declared data grain. Recompute affected Monday aggregates. Record which partitions were updated and reconcile raw and published totals by date.

Replaying the Wednesday import should leave totals unchanged. Simulate one duplicate, one late event, and one correction to an existing order. Record deletion and retention semantics for downstream tables.


<a id="engineering-data-engineering"></a>
## 11 · Data Engineering

**💙 Building Data Infrastructure**
Designing and building systems for data collection, storage, processing, and delivery. Foundation for machine learning and analytics pipelines.

---


<a id="engineering-key-concepts"></a>
## 12 · Key Concepts




<a id="engineering-data-pipelinesdata-pipelines"></a>
### 12.1 · data-pipelines|Data Pipelines]]

**💙 Automated Data Workflows**
End-to-end systems that extract, transform, and load data from sources to destinations.

**Pipeline Architecture:**
```mermaid
graph LR
    A[Data Sources<br/>APIs, DBs, Files] --> B[Extract]
    B --> C[Transform<br/>Clean, Enrich]
    C --> D[Load]
    D --> E[Data Warehouse]
    D --> F[Data Lake]
    E --> G[Analytics/ML]
    F --> G
```

**ETL vs ELT:**

**ETL (Extract, Transform, Load):**
- Transform before loading
- Traditional approach
- Good for complex transformations
- Example: Extract from MySQL → Transform in Python → Load to warehouse

**ELT (Extract, Load, Transform):**
- Load raw data first, transform later
- Modern approach with cloud warehouses
- Leverage warehouse compute power
- Example: Load to BigQuery → Transform with SQL

**💡 Pipeline Design Principles**
- **Idempotency:** Re-running produces same result
- **Incrementality:** Only process new/changed data
- **Monitoring:** Track success, failures, data quality
- **Error handling:** Retry transient errors, alert on persistent failures

---


<a id="engineering-batch-vs-streamingbatch-vs-streaming-processing"></a>
### 12.2 · batch-vs-streaming|Batch vs Streaming Processing]]

**💙 Data Processing Paradigms**
Two fundamental approaches to processing data - periodic batches vs continuous streams.

**Processing Comparison:**
```mermaid
graph TD
    A[Data Processing] --> B[Batch Processing]
    A --> C[Stream Processing]
    B --> D[Process periodically<br/>Hourly, Daily]
    B --> E[Higher throughput<br/>Lower complexity]
    C --> F[Process continuously<br/>Real-time]
    C --> G[Lower latency<br/>Higher complexity]
```

**Batch Processing:**
- **When:** Process data in chunks (hourly, daily)
- **Examples:** Daily reports, model training, data aggregation
- **Tools:** Apache Spark, Airflow, dbt
- **Pros:** Simpler, cheaper, higher throughput
- **Cons:** Higher latency, not real-time

**Stream Processing:**
- **When:** Process data as it arrives
- **Examples:** Fraud detection, real-time recommendations, monitoring
- **Tools:** Apache Kafka, Flink, Spark Streaming
- **Pros:** Real-time, immediate insights
- **Cons:** More complex, more expensive

**Lambda Architecture:**
- Combine batch and streaming
- Batch layer: Historical data processing
- Speed layer: Real-time processing
- Serving layer: Merge results

**✅ Choosing Batch vs Streaming**
- **Batch:** Reports, analytics, model training, cost-sensitive
- **Streaming:** Real-time alerts, live dashboards, fraud detection
- **Hybrid:** Most systems use both

---


<a id="engineering-data-storagedata-storage-solutions"></a>
### 12.3 · data-storage|Data Storage Solutions]]

**💙 Where to Store Data**
Different storage systems optimized for different access patterns and use cases.

**Storage Landscape:**
```mermaid
graph TD
    A[Data Storage] --> B[Databases<br/>OLTP]
    A --> C[Data Warehouses<br/>OLAP]
    A --> D[Data Lakes<br/>Raw Storage]
    B --> E[PostgreSQL<br/>MySQL, MongoDB]
    C --> F[Snowflake<br/>BigQuery, Redshift]
    D --> G[S3<br/>Azure Blob, GCS]
```

**Storage Types:**

**1. Operational Databases (OLTP)**
- **Purpose:** Transaction processing, applications
- **Examples:** PostgreSQL, MySQL, MongoDB
- **Characteristics:** Row-oriented, low latency, high concurrency
- **Use cases:** User data, orders, real-time updates

**2. Data Warehouses (OLAP)**
- **Purpose:** Analytics, business intelligence
- **Examples:** Snowflake, BigQuery, Redshift
- **Characteristics:** Column-oriented, optimized for queries
- **Use cases:** Reporting, dashboards, ML feature engineering

**3. Data Lakes**
- **Purpose:** Store raw, unstructured data
- **Examples:** S3, Azure Blob, Google Cloud Storage
- **Characteristics:** Schema-on-read, cheap, scalable
- **Use cases:** Data archives, ML datasets, logs

**4. Data Lakehouses**
- **Modern approach:** Combine lake and warehouse
- **Examples:** Databricks (Delta Lake), Apache Iceberg
- **Benefits:** ACID transactions on lake data

**💡 Storage Strategy**
- **OLTP:** Application databases
- **Lake:** Raw data dump from all sources
- **Warehouse:** Cleaned, modeled data for analytics
- **Lakehouse:** Emerging unified approach

---


<a id="engineering-orchestrationworkflow-orchestration"></a>
### 12.4 · orchestration|Workflow Orchestration]]

**💙 Managing Pipeline Execution**
Tools for scheduling, monitoring, and coordinating data pipeline tasks with dependencies.

**Orchestrator Role:**
```mermaid
graph TD
    A[Orchestrator] --> B[Schedule Tasks]
    A --> C[Manage Dependencies]
    A --> D[Retry Failures]
    A --> E[Monitor Progress]
    A --> F[Alert on Errors]
    B --> G[Task 1]
    G --> H[Task 2 depends on 1]
    H --> I[Task 3 depends on 2]
```

**Popular Orchestrators:**

**Apache Airflow:**
- Most popular
- Python-based DAGs (Directed Acyclic Graphs)
- Rich UI and integrations
- Complex setup

**Prefect:**
- Modern alternative to Airflow
- Python-native, easier to use
- Better error handling
- Cloud-managed option

**Dagster:**
- Software-defined assets
- Strong typing, testing
- Development-focused
- Asset-oriented paradigm

**Managed Options:**
- **AWS Step Functions:** Serverless workflows
- **Google Cloud Composer:** Managed Airflow
- **Azure Data Factory:** No-code pipelines

**💡 Orchestration Best Practices**
- Define task dependencies explicitly
- Make tasks idempotent
- Set appropriate retries and timeouts
- Monitor task duration and failures
- Use sensors for external dependencies

---


<a id="engineering-data-qualitydata-quality"></a>
### 12.5 · data-quality|Data Quality]]

**💙 Ensuring Data Reliability**
Validating, testing, and monitoring data to catch issues early and maintain trust.

**Data Quality Dimensions:**
```mermaid
graph TD
    A[Data Quality] --> B[Completeness<br/>No missing values]
    A --> C[Accuracy<br/>Correct values]
    A --> D[Consistency<br/>Same across systems]
    A --> E[Timeliness<br/>Up-to-date]
    A --> F[Validity<br/>Meets constraints]
```

**Quality Checks:**

**1. Schema Validation**
- Expected columns present?
- Correct data types?
- New unexpected columns?

**2. Value Validation**
- Within expected ranges?
- Matches allowed categories?
- No nulls where required?

**3. Distribution Checks**
- Mean/median in expected range?
- No sudden spikes or drops?
- Outlier detection

**4. Freshness Checks**
- Data arrived on time?
- No stale data?
- Upstream delays?

**Data Quality Tools:**
- **Great Expectations:** Python framework for data testing
- **dbt tests:** Built-in data testing in dbt
- **Soda:** Data quality platform
- **Monte Carlo:** Data observability

**⚠️ Data Quality Anti-Patterns**
- No validation until production breaks
- Manual quality checks (automate!)
- Catching issues too late in pipeline
- No alerts on quality degradation

---


<a id="engineering-data-modelingdata-modeling"></a>
### 12.6 · data-modeling|Data Modeling]]

**💙 Structuring Data for Use**
Designing schemas and tables optimized for analytics and machine learning.

**Modeling Approaches:**
```mermaid
graph TD
    A[Data Modeling] --> B[Normalized<br/>3NF, OLTP]
    A --> C[Dimensional<br/>Star Schema, OLAP]
    A --> D[One Big Table<br/>OBT, ML]
    B --> E[Minimize Redundancy]
    C --> F[Optimize Queries]
    D --> G[Optimize ML Training]
```

**Dimensional Modeling (Data Warehouse):**
- **Fact tables:** Measurements, events (sales, clicks)
- **Dimension tables:** Context (customers, products, dates)
- **Star schema:** Fact in center, dimensions around
- **Snowflake schema:** Normalized dimensions

**One Big Table (ML):**
- Denormalized, all features in one table
- Fast for ML training (no joins)
- Increased storage, easier to use

**Slowly Changing Dimensions (SCD):**
- Type 1: Overwrite old value
- Type 2: Keep history with version/timestamp
- Type 3: Keep old and new in separate columns

**💡 Modeling Guidelines**
- **OLTP:** Normalize for updates
- **Analytics:** Denormalize for query speed
- **ML:** One big table with all features
- **Use dbt** for transformation logic

---


<a id="engineering-advanced-topics"></a>
## 13 · Advanced Topics

**🔮 Change Data Capture (CDC)**
Capture changes from databases in real-time:
- Debezium for streaming DB changes
- Keep warehouse in sync with operational DB
- Enables real-time analytics

**🔮 Data Versioning**
Version control for datasets:
- DVC (Data Version Control)
- Track dataset changes like code
- Reproducibility for ML experiments

**🔮 Feature Engineering Pipelines**
Automated feature computation:
- Feature stores (Feast, Tecton)
- Consistent features across training/serving
- Reusable features across teams

**🔮 Data Mesh**
Decentralized data architecture:
- Domain-oriented ownership
- Data as a product
- Self-serve infrastructure

---


<a id="engineering-common-pitfalls"></a>
## 14 · Common Pitfalls

**⚠️ No Incremental Processing**
- **Problem:** Reprocessing all data every time (slow, expensive)
- **Solution:** Track watermarks, process only new data

**⚠️ Ignoring Data Quality**
- **Problem:** Bad data breaks ML models and analytics
- **Solution:** Validation checks, automated testing, monitoring

**⚠️ Not Handling Failures**
- **Problem:** Pipeline breaks, no retry, manual intervention
- **Solution:** Idempotent operations, retries, alerts

**⚠️ Over-Engineering**
- **Problem:** Building complex systems before needed
- **Solution:** Start simple (cron + SQL), add complexity as needed

---


<a id="engineering-best-practices"></a>
## 15 · Best Practices

**💡 Pipeline Design**
- Make operations idempotent
- Process data incrementally
- Fail fast with clear errors
- Log everything for debugging
- Monitor data quality

**💡 Starting Simple**
1. **Day 1:** Cron + SQL scripts
2. **Scale:** Airflow for orchestration
3. **More scale:** Spark for big data
4. **Streaming:** Kafka for real-time
5. **Don't over-engineer early**

**💡 Data Engineer Mindset**
- Data quality is paramount
- Build for reliability, not just features
- Monitor everything
- Document data lineage
- Make data discoverable

---
