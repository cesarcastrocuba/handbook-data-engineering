← [Appendix E — Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) · [Contents](../../README.md) · [Appendix G — Standards, Specifications and Frameworks](appendix-g-standards-and-specifications.md) →

<a id="sec_app_f"></a>

# Appendix F — Decision Catalog

This catalog lists the recurring decisions from the Decision & Trade-off callouts of each chapter, with the options that the chapter compares. It is a starting point for a decision record. Find the decision, and read the options and their consequences in the cited section. Then record the choice with its reasons, the origin of its numbers and the event that would reopen it.

**Using the catalog.** Go through one part of the book per meeting. Mark the decisions that your team has already taken without noticing. These are the interesting ones. The default setting of a tool or a template is a decision as well, taken by somebody who did not know your data (<a href="../chapters/ch07-distributed-processing-spark-hadoop.md#sec-a-job-that-took-nine-hours">Section 7.6</a>).

**Which decisions are hard to reverse.** Most choices in this catalog can be changed within weeks, provided that pipelines are in code and tested. A few cannot. They concern published contracts and schemas, keys and the encryption of stored data, the layout of large tables, and deletions. Spend the time on these.

**Which decisions expire.** Choices of engines and services are valid for a few years at most. Decisions on grain, contracts, ownership and retention last much longer. Write the expiry into the record.

<a id="sec_f_1"></a>

## F.1 Chapter 1: Data Engineering Foundations

<a id="tbl-f-1"></a>



Table F.1: Decisions from Chapter 1

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide where raw data is kept unchanged. | In a raw zone of object storage, by source and date; In the source only, re-extracted on demand; In the streaming log with long retention | <a href="../chapters/ch01-data-engineering-foundations.md#sec-de-lifecycle">1.1</a> |
| Decide the processing rhythm for a new data set. | Batch; Micro-batch; Streaming | <a href="../chapters/ch01-data-engineering-foundations.md#sec-batch-micro-batch-streaming">1.2</a> |
| Decide how undercurrents are enforced. | Guidelines and reviews; Templates for new pipelines; Checks in continuous integration and the platform | <a href="../chapters/ch01-data-engineering-foundations.md#sec-undercurrents">1.3</a> |
| Decide where data engineers sit. | Central team; Embedded in domains; Federated with a platform team | <a href="../chapters/ch01-data-engineering-foundations.md#sec-roles-team-topologies">1.4</a> |
| Decide how much of the toolbox to standardize. | One standard per family; Approved list with two or three options; Free choice per team | <a href="../chapters/ch01-data-engineering-foundations.md#sec-de-toolbox">1.5</a> |



<a id="sec_f_2"></a>

## F.2 Chapter 2: Data Formats and Serialization

<a id="tbl-f-2"></a>



Table F.2: Decisions from Chapter 2

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide the layout for a new analytical data set. | Columnar files under an open table format; Tables inside one analytical database; Row-oriented files | <a href="../chapters/ch02-data-formats-serialization.md#sec-row-columnar-formats">2.1</a> |
| Decide how columnar files are laid out. | Partition by date, sort by main filter column; Partition only; Clustering managed by the table format | <a href="../chapters/ch02-data-formats-serialization.md#sec-parquet-orc">2.2</a> |
| Decide the encoding of internal events. | Avro with a registry; Protocol Buffers with published schemas; JSON with <span data-source="json-schema-2020-json-schema-specification">JSON Schema</span> | <a href="../chapters/ch02-data-formats-serialization.md#sec-avro-protobuf-json">2.3</a> |
| Decide the default codec for analytical files. | Zstandard, moderate level; Snappy; gzip or high Zstandard | <a href="../chapters/ch02-data-formats-serialization.md#sec-compression-encoding">2.4</a> |
| Decide the default compatibility rule for event schemas. | Backward, transitive; Full, transitive; Forward | <a href="../chapters/ch02-data-formats-serialization.md#sec-schemas-registries">2.5</a> |



<a id="sec_f_3"></a>

## F.3 Chapter 3: Working with Databases from Code

<a id="tbl-f-3"></a>



Table F.3: Decisions from Chapter 3

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide where extraction queries run. | Primary database; Read replica; Change data capture from the log | <a href="../chapters/ch03-working-with-databases-from-code.md#sec-connections-pools">3.1</a> |
| Decide where heavy transformation logic runs. | In the source database; In the analytical platform after extraction; In application code | <a href="../chapters/ch03-working-with-databases-from-code.md#sec-sql-well-written">3.2</a> |
| Decide how pipeline code talks to relational databases. | Parameterized SQL in files; Query builder; Mapper with bulk features | <a href="../chapters/ch03-working-with-databases-from-code.md#sec-mappers-query-builders">3.3</a> |
| Decide how breaking schema changes are released. | Expand and contract over several releases; Coordinated release with all readers; Versioned views over a changing table | <a href="../chapters/ch03-working-with-databases-from-code.md#sec-schema-migrations">3.4</a> |
| Decide how a large table is loaded every night. | Full reload into staging, then switch; Incremental merge by key; Change data capture applied continuously | <a href="../chapters/ch03-working-with-databases-from-code.md#sec-bulk-loading-extraction">3.5</a> |



<a id="sec_f_4"></a>

## F.4 Chapter 4: Data Modeling in Practice

<a id="tbl-f-4"></a>



Table F.4: Decisions from Chapter 4

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how surrogate keys are generated. | Hash of natural key, source and, for versioned rows, valid-from; Sequence assigned at load; Natural key from the source | <a href="../chapters/ch04-data-modeling-in-practice.md#sec-dimensional-models-built">4.1</a> |
| Decide how history is kept for an attribute. | Type 1; Type 2; Bitemporal | <a href="../chapters/ch04-data-modeling-in-practice.md#sec-slowly-changing-dimensions">4.2</a> |
| Decide whether to add a Data Vault layer. | Data Vault between raw and marts; Dimensional models directly on cleaned data; Raw history plus marts, no vault | <a href="../chapters/ch04-data-modeling-in-practice.md#sec-data-vault-built">4.3</a> |
| Decide what users query directly. | Star schema with a semantic layer; Wide tables derived from a star; Wide tables built directly from sources | <a href="../chapters/ch04-data-modeling-in-practice.md#sec-wide-tables-obt">4.4</a> |
| Decide how analytical results reach applications. | Bulk refresh into a serving store; Stream into a serving store; Application queries the analytical platform | <a href="../chapters/ch04-data-modeling-in-practice.md#sec-models-documents-kv">4.5</a> |



<a id="sec_f_5"></a>

## F.5 Chapter 5: Ingestion

<a id="tbl-f-5"></a>



Table F.5: Decisions from Chapter 5

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how a new software-as-a-service source is connected. | Managed connector; Open-source connector run in house; Custom connector | <a href="../chapters/ch05-ingestion.md#sec-sources-connectors">5.1</a> |
| Decide how changes are taken from an important database. | Log-based capture of tables; Outbox events from the application; Query-based incremental extraction | <a href="../chapters/ch05-ingestion.md#sec-cdc-in-practice">5.2</a> |
| Decide how a partner delivers large daily data. | Files with manifests to object storage; Bulk export through the partner’s interface; Event stream from the partner | <a href="../chapters/ch05-ingestion.md#sec-files-and-apis">5.3</a> |
| Decide how long raw data is kept. | Full retention period set by policy; Short retention, rely on cleaned layers; Retention per source class | <a href="../chapters/ch05-ingestion.md#sec-landing-zones-raw">5.4</a> |
| Decide how ingestion proves completeness. | Counts and sums per period, daily; Key-set comparison, weekly; Full re-extract and compare, monthly | <a href="../chapters/ch05-ingestion.md#sec-idempotency-reprocessing">5.5</a> |



<a id="sec_f_6"></a>

## F.6 Chapter 6: Transformation and ELT

<a id="tbl-f-6"></a>



Table F.6: Decisions from Chapter 6

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide where a transformation runs. | SQL model inside the platform; General-purpose language model in the platform; Before loading, outside the platform | <a href="../chapters/ch06-transformation-and-elt.md#sec-sql-based-transformation">6.1</a> |
| Decide how transformation projects are organized. | One project for all domains; One project per domain, shared packages; Projects per data product | <a href="../chapters/ch06-transformation-and-elt.md#sec-transformation-frameworks">6.2</a> |
| Decide how an incremental model guards against drift. | Scheduled full refresh; Sampled comparison with full results; Time slices with measured lookback and correction path | <a href="../chapters/ch06-transformation-and-elt.md#sec-incremental-models">6.3</a> |
| Decide what blocks a change from merging. | Compilation and unit tests only; Plus data tests on changed models; Plus regression comparison with production | <a href="../chapters/ch06-transformation-and-elt.md#sec-testing-transformations">6.4</a> |
| Decide where measure definitions are implemented. | In one model per measure family; In a semantic layer; In each report | <a href="../chapters/ch06-transformation-and-elt.md#sec-documentation-as-code">6.5</a> |



<a id="sec_f_7"></a>

## F.7 Chapter 7: Distributed Processing with Spark and Hadoop

<a id="tbl-f-7"></a>



Table F.7: Decisions from Chapter 7

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide which engine runs a new batch workload. | General distributed engine; Distributed SQL engine; Single-machine engine | <a href="../chapters/ch07-distributed-processing-spark-hadoop.md#sec-mapreduce-to-spark">7.1</a> |
| Decide how executors are sized. | Few large executors; Many small executors; Medium executors with four to five cores | <a href="../chapters/ch07-distributed-processing-spark-hadoop.md#sec-spark-execution-model">7.2</a> |
| Decide how to handle a skewed join. | Let adaptive execution split skewed partitions; Broadcast the smaller side; Salt heavy keys explicitly | <a href="../chapters/ch07-distributed-processing-spark-hadoop.md#sec-partitions-shuffles-skew">7.3</a> |
| Decide how batch compute is provisioned. | Shared long-running clusters; Job clusters per run; Serverless compute of a platform | <a href="../chapters/ch07-distributed-processing-spark-hadoop.md#sec-tuning-and-cost">7.4</a> |
| Decide how Hadoop jobs are moved. | Lift and shift to managed Hadoop or Spark; Rewrite from purpose into SQL and Spark; Retire and rebuild only what consumers need | <a href="../chapters/ch07-distributed-processing-spark-hadoop.md#sec-hadoop-workloads-today">7.5</a> |



<a id="sec_f_8"></a>

## F.8 Chapter 8: Stream Processing

<a id="tbl-f-8"></a>



Table F.8: Decisions from Chapter 8

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how long a topic retains events. | Short retention, a few days; Long retention with tiered storage; Compacted topic for current state | <a href="../chapters/ch08-stream-processing.md#sec-streams-and-topics">8.1</a> |
| Decide where a new stream pipeline runs. | Library inside the owning service; Shared distributed engine; Streaming SQL service | <a href="../chapters/ch08-stream-processing.md#sec-stream-processing-engines">8.2</a> |
| Decide how late events are treated. | Update results within allowed lateness; Side output for separate handling; Drop and count | <a href="../chapters/ch08-stream-processing.md#sec-windows-time-watermarks">8.3</a> |
| Decide how strong the delivery guarantee must be. | At least once with idempotent sinks; Exactly once with transactional sinks; At most once | <a href="../chapters/ch08-stream-processing.md#sec-exactly-once-and-state">8.4</a> |
| Decide where streaming results are served from. | Key-value store fed by the stream; Open table updated every few minutes; Streaming database view | <a href="../chapters/ch08-stream-processing.md#sec-streaming-into-tables">8.5</a> |



<a id="sec_f_9"></a>

## F.9 Chapter 9: Orchestration and Workflows

<a id="tbl-f-9"></a>



Table F.9: Decisions from Chapter 9

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how pipelines are modeled in the orchestrator. | Task-centric graphs; Asset-centric definitions; Mixed, assets for data and tasks for operations | <a href="../chapters/ch09-orchestration-and-workflows.md#sec-directed-graphs-schedulers">9.1</a> |
| Decide how the orchestrator is operated. | Managed service; Self-hosted on the platform; Platform’s built-in scheduling | <a href="../chapters/ch09-orchestration-and-workflows.md#sec-orchestration-tools">9.2</a> |
| Decide how cross-team pipelines wait for each other. | Wait on published data with completeness checks; Trigger downstream graphs from upstream; Fixed time windows agreed between teams | <a href="../chapters/ch09-orchestration-and-workflows.md#sec-dependencies-backfills">9.3</a> |
| Decide what happens when a critical step fails at night. | Stop downstream and alert on-call; Publish with a flag of incompleteness; Publish previous day’s output | <a href="../chapters/ch09-orchestration-and-workflows.md#sec-failure-handling-retries">9.4</a> |
| Decide how a file-based pipeline starts. | Fixed schedule after the agreed delivery time; Storage event trigger with deadline check; Data-aware trigger on upstream asset | <a href="../chapters/ch09-orchestration-and-workflows.md#sec-event-driven-pipelines">9.5</a> |



<a id="sec_f_10"></a>

## F.10 Chapter 10: Building on Open Table Formats

<a id="tbl-f-10"></a>



Table F.10: Decisions from Chapter 10

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide the default table format of a platform. | Iceberg; Delta Lake; Hudi or Paimon for specific tables | <a href="../chapters/ch10-building-on-open-table-formats.md#sec-iceberg-delta-hudi">10.1</a> |
| Decide how table maintenance runs. | Managed by the platform automatically; Scheduled jobs by table class; Triggered by metrics, such as file counts | <a href="../chapters/ch10-building-on-open-table-formats.md#sec-compaction-maintenance">10.2</a> |
| Decide how new data reaches readers. | Direct writes to the main table; Write-audit-publish with branches or staging; Staging tables and swaps | <a href="../chapters/ch10-building-on-open-table-formats.md#sec-time-travel-rollback">10.3</a> |
| Decide how curated tables evolve. | Reviewed migrations in code; Automatic schema merging; New table version with a view over both | <a href="../chapters/ch10-building-on-open-table-formats.md#sec-schema-partition-evolution">10.4</a> |
| Decide where table permissions are enforced. | In the catalog, for all engines; In storage permissions; In each engine separately | <a href="../chapters/ch10-building-on-open-table-formats.md#sec-table-catalog-integration">10.5</a> |



<a id="sec_f_11"></a>

## F.11 Chapter 11: Data Testing and Quality Engineering

<a id="tbl-f-11"></a>



Table F.11: Decisions from Chapter 11

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide where a check runs. | At the source, on arrival; After each transformation; Only at publication | <a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec-tests-in-pipelines">11.1</a> |
| Decide the severity of a new expectation. | Blocking; Quarantine rows; Warning, with a date to decide | <a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec-expectations-and-assertions">11.2</a> |
| Decide how anomalies are detected. | Rules and seasonal baselines in house; Observability service with learned detectors; Both, with rules for contracts and learning for the rest | <a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec-anomaly-detection">11.3</a> |
| Decide what happens when a publication check fails. | Open a circuit breaker, keep the last good version; Publish partially with a completeness flag; Publish and alert | <a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec-quarantine-and-circuit-breakers">11.4</a> |
| Decide how quality is reported. | Scores per data set in the catalog; Service levels with error budgets; Incident ratio found by checks | <a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec-quality-reporting">11.5</a> |



<a id="sec_f_12"></a>

## F.12 Chapter 12: Data Contracts in Code

<a id="tbl-f-12"></a>



Table F.12: Decisions from Chapter 12

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how much a first contract must hold. | Schema only; Core: schema, grain, owner, freshness, class; Full template | <a href="../chapters/ch12-data-contracts-in-code.md#sec-what-a-contract-holds">12.1</a> |
| Decide how strictly contracts are enforced at run time. | Observe and report; Quarantine violating records; Block publication | <a href="../chapters/ch12-data-contracts-in-code.md#sec-contracts-in-ci">12.2</a> |
| Decide how a breaking change is introduced. | Expand and contract within one version; New major version in parallel; New data set | <a href="../chapters/ch12-data-contracts-in-code.md#sec-breaking-changes">12.3</a> |
| Decide who drafts a new contract. | The producer, reviewed by consumers; The main consumer, accepted by the producer; A joint session led by the platform team | <a href="../chapters/ch12-data-contracts-in-code.md#sec-duties-producers-consumers">12.4</a> |
| Decide the contract format. | An open standard with existing tools; Framework-native contracts; Own format | <a href="../chapters/ch12-data-contracts-in-code.md#sec-contract-tooling">12.5</a> |



<a id="sec_f_13"></a>

## F.13 Chapter 13: Building Data Products

<a id="tbl-f-13"></a>



Table F.13: Decisions from Chapter 13

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide whether a data set becomes a product. | Promote to product; Keep as internal asset; Merge into an existing product | <a href="../chapters/ch13-building-data-products.md#sec-product-thinking-for-data">13.1</a> |
| Decide which ports a product offers first. | Table F.13 only; Table and stream ports; Table, stream and API ports | <a href="../chapters/ch13-building-data-products.md#sec-ports-and-interfaces">13.2</a> |
| Decide how products are structured in repositories. | One repository per product; One repository per domain, folder per product; One platform repository for all | <a href="../chapters/ch13-building-data-products.md#sec-packaging-and-deployment">13.3</a> |
| Decide how access to a product is granted. | Automatic by policy; Owner approval; Governance approval | <a href="../chapters/ch13-building-data-products.md#sec-documentation-and-discoverability">13.4</a> |
| Decide what to do with a product that has few consumers. | Keep and promote; Simplify or reduce frequency; Retire with notice | <a href="../chapters/ch13-building-data-products.md#sec-product-metrics">13.5</a> |



<a id="sec_f_14"></a>

## F.14 Chapter 14: Metadata, Lineage and Catalog Engineering

<a id="tbl-f-14"></a>



Table F.14: Decisions from Chapter 14

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how lineage is collected. | Run-time events from emitters in every tool; Design-time parsing of code and manifests; Both, joined by consistent names | <a href="../chapters/ch14-metadata-lineage-and-catalog-engineering.md#sec-open-lineage-standards">14.1</a> |
| Decide where business metadata is maintained. | In the repository, pushed to the catalog; In the catalog interface; Both, with sync rules | <a href="../chapters/ch14-metadata-lineage-and-catalog-engineering.md#sec-emitting-metadata">14.2</a> |
| Decide what the business catalog is built on. | Open-source catalog run in house; Commercial catalog; Catalog of the main data platform | <a href="../chapters/ch14-metadata-lineage-and-catalog-engineering.md#sec-catalog-integration">14.3</a> |
| Decide how column lineage is obtained. | SQL parsing only; Parsing plus engine listeners; Parsing, listeners and manual declarations for critical paths | <a href="../chapters/ch14-metadata-lineage-and-catalog-engineering.md#sec-column-level-lineage">14.4</a> |
| Decide how lineage reaches daily work. | Comments in pull requests; Alert routing to downstream owners; Periodic clean-up reports | <a href="../chapters/ch14-metadata-lineage-and-catalog-engineering.md#sec-lineage-in-operations">14.5</a> |



<a id="sec_f_15"></a>

## F.15 Chapter 15: Serving Data

<a id="tbl-f-15"></a>



Table F.15: Decisions from Chapter 15

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide the serving layer for a new consumer. | Analytical layer; Low-latency copy; Real-time analytical store | <a href="../chapters/ch15-serving-data.md#sec-serving-layers">15.1</a> |
| Decide how an application reads platform data. | Interface over a low-latency store; Generated interface over tables; Direct query to the analytical layer | <a href="../chapters/ch15-serving-data.md#sec-apis-over-data">15.2</a> |
| Decide how data reaches an operational tool. | Reverse ETL from modeled tables; Events from a product’s stream port; Manual exports | <a href="../chapters/ch15-serving-data.md#sec-reverse-etl">15.3</a> |
| Decide where governed metrics are defined. | A standalone semantic layer; The transformation framework’s semantic layer; The main reporting tool’s model | <a href="../chapters/ch15-serving-data.md#sec-semantic-layers-metrics">15.4</a> |
| Decide how frequent aggregate queries are made fast. | Materialized aggregates; Result cache keyed by request and permission; Larger engine or more compute | <a href="../chapters/ch15-serving-data.md#sec-caching-results">15.5</a> |



<a id="sec_f_16"></a>

## F.16 Chapter 16: Privacy Engineering in Pipelines

<a id="tbl-f-16"></a>



Table F.16: Decisions from Chapter 16

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how personal data is detected. | Rules and patterns only; Rules plus models for text; A service of the cloud or catalog | <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec-detecting-personal-data">16.1</a> |
| Decide how analysts receive customer data. | Protected copy with tokens and generalization; Dynamic masking on one table; Clear data with access control only | <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec-masking-tokenization">16.2</a> |
| Decide how to protect an identifier that must keep its format. | Format-preserving encryption; Format-aware tokens from a vault; Change downstream schemas, use ordinary tokens | <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec-format-preserving-encryption">16.3</a> |
| Decide how deletion reaches derived data. | Hooks on every product and index, called by an orchestrator; Rebuild derived data from cleaned sources; Short retention on derived data | <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec-deletion-requests">16.4</a> |
| Decide how test environments get data. | Masked subsets refreshed regularly; Synthetic data; Hand-made fixtures only | <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec-test-data">16.5</a> |



<a id="sec_f_17"></a>

## F.17 Chapter 17: Encryption and Secrets in Data Code

<a id="tbl-f-17"></a>



Table F.17: Decisions from Chapter 17

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how a sensitive column is protected. | Masking by policy at query time; Column-level encryption; Tokenization | <a href="../chapters/ch17-encryption-and-secrets-in-data-code.md#sec-encrypting-files-columns">17.1</a> |
| Decide how keys are divided. | One key per environment; Keys per domain and data class; Keys per table or data product | <a href="../chapters/ch17-encryption-and-secrets-in-data-code.md#sec-envelope-encryption">17.2</a> |
| Decide how a pipeline authenticates to a system. | Workload identity; Dynamic secrets from a manager; Static secret in a store | <a href="../chapters/ch17-encryption-and-secrets-in-data-code.md#sec-secrets-for-pipelines">17.3</a> |
| Decide what integrity proof a file exchange requires. | Checksums in a manifest; Signed manifest; Signed manifest plus tamper-evident archive | <a href="../chapters/ch17-encryption-and-secrets-in-data-code.md#sec-signing-and-integrity">17.4</a> |
| Decide how key-encryption keys are rotated. | Automatic rotation by the key service; Scheduled re-wrap job with inventory; Rotation only on event | <a href="../chapters/ch17-encryption-and-secrets-in-data-code.md#sec-key-rotation">17.5</a> |



<a id="sec_f_18"></a>

## F.18 Chapter 18: Backup, Restore and Recovery Drills

<a id="tbl-f-18"></a>



Table F.18: Decisions from Chapter 18

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how a database is backed up. | Managed service backups with cross-region copies; Native tools with logs and vault copies; Enterprise backup platform | <a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec-backing-up-databases">18.1</a> |
| Decide how a lakehouse table is protected. | Snapshots and versioning only; Table-level backup copies; Backup copy plus immutable vault | <a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec-backing-up-lakes">18.2</a> |
| Decide how to recover from a bad write. | Rollback to snapshot; Side-by-side restore and selective repair; Full point-in-time restore and replay | <a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec-point-in-time-recovery">18.3</a> |
| Decide the drill programme for critical data sets. | Automated restore tests only; Quarterly drills plus automated tests; Add yearly vault and unannounced drills | <a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec-restore-drills">18.4</a> |
| Decide how pipelines resume after a source restore. | Reset positions and backfill the gap; Full re-snapshot of the source; Rebuild downstream from raw zone | <a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec-recovering-pipelines">18.5</a> |



<a id="sec_f_19"></a>

## F.19 Chapter 19: DataOps: Delivery, Observability and Cost

<a id="tbl-f-19"></a>



Table F.19: Decisions from Chapter 19

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how a changed transformation is released. | Direct overwrite after tests; Blue-green with switch-over; Shadow run for several days | <a href="../chapters/ch19-dataops-delivery-observability-and-cost.md#sec-ci-cd-for-data">19.1</a> |
| Decide how pull requests get test data. | Branches or clones of production under production controls; Masked subsets refreshed regularly; Fixtures and synthetic data only | <a href="../chapters/ch19-dataops-delivery-observability-and-cost.md#sec-environments-and-test-data">19.2</a> |
| Decide what wakes the on-call engineer. | Breach or forecast breach of critical service levels; Any failure of critical pipelines; All failures | <a href="../chapters/ch19-dataops-delivery-observability-and-cost.md#sec-pipeline-observability">19.3</a> |
| Decide who is on call for data. | Each domain for its products, plus a platform rotation; One central rotation; Business hours only | <a href="../chapters/ch19-dataops-delivery-observability-and-cost.md#sec-incidents-and-on-call">19.4</a> |
| Decide how cost is controlled. | Showback with dashboards per domain; Guardrails and budgets in code; Chargeback to domain budgets | <a href="../chapters/ch19-dataops-delivery-observability-and-cost.md#sec-cost-control-in-code">19.5</a> |



<a id="sec_f_20"></a>

## F.20 Chapter 20: Data Pipelines for Machine Learning

<a id="tbl-f-20"></a>



Table F.20: Decisions from Chapter 20

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how fresh a feature must be. | Batch, daily; Streaming; On-demand | <a href="../chapters/ch20-data-pipelines-for-machine-learning.md#sec-feature-pipelines">20.1</a> |
| Decide how features are managed. | Features as code in the existing platform; Open-source feature store; Platform or commercial feature store | <a href="../chapters/ch20-data-pipelines-for-machine-learning.md#sec-feature-stores">20.2</a> |
| Decide how training data is versioned. | Snapshot identifiers and tags in table formats; Data version control for files; Full copies of training sets | <a href="../chapters/ch20-data-pipelines-for-machine-learning.md#sec-versioning-training-data">20.3</a> |
| Decide how labels are produced for a new model. | Natural labels from outcomes; Language model first pass with human review; Human annotation by staff or vendors | <a href="../chapters/ch20-data-pipelines-for-machine-learning.md#sec-labeling-and-annotation">20.4</a> |
| Decide when a model is retrained. | On a fixed schedule; On drift or performance triggers; On schedule with triggers for early retraining | <a href="../chapters/ch20-data-pipelines-for-machine-learning.md#sec-monitoring-model-data">20.5</a> |



<a id="sec_f_21"></a>

## F.21 Chapter 21: Building Ingestion for Retrieval

<a id="tbl-f-21"></a>



Table F.21: Decisions from Chapter 21

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how documents are extracted. | Library run in house; Cloud extraction service; Built-in extraction of a search service | <a href="../chapters/ch21-building-ingestion-for-retrieval.md#sec-extracting-documents">21.1</a> |
| Decide how documents are chunked. | Fixed size with overlap; By structure with contextual headers; Structure plus model enrichment | <a href="../chapters/ch21-building-ingestion-for-retrieval.md#sec-chunking-and-enrichment">21.2</a> |
| Decide where embeddings are computed. | Provider interface; Managed endpoint in own cloud; Self-hosted open-weight model | <a href="../chapters/ch21-building-ingestion-for-retrieval.md#sec-embedding-at-scale">21.3</a> |
| Decide how an index is filled. | Pull with the service’s indexer; Push from an own pipeline; Hybrid | <a href="../chapters/ch21-building-ingestion-for-retrieval.md#sec-indexers-and-push">21.4</a> |
| Decide how permissions are applied. | Permission fields filtered inside the query; Separate indexes per audience; Only public documents indexed | <a href="../chapters/ch21-building-ingestion-for-retrieval.md#sec-fresh-and-permissioned">21.5</a> |



<a id="sec_f_22"></a>

## F.22 Chapter 22: Working with Vector and Search Stores

<a id="tbl-f-22"></a>



Table F.22: Decisions from Chapter 22

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how separation between audiences is achieved. | Metadata filters in one collection; Partitions or namespaces per tenant; Separate collections per use case | <a href="../chapters/ch22-working-with-vector-and-search-stores.md#sec-writing-to-vector-stores">22.1</a> |
| Decide the retrieval method for a document index. | Vector search only; Hybrid search with fusion; Hybrid plus reranking | <a href="../chapters/ch22-working-with-vector-and-search-stores.md#sec-queries-filters-hybrid">22.2</a> |
| Decide how an embedding model change is carried out. | Blue-green with dual writes; Blue-green from a snapshot, short freeze; Rebuild in place during a maintenance window | <a href="../chapters/ch22-working-with-vector-and-search-stores.md#sec-reindexing-model-changes">22.3</a> |
| Decide how retrieval changes are evaluated. | Retrieval metrics on a test set in CI; Plus end-to-end answer grading; Plus production monitoring and sampling | <a href="../chapters/ch22-working-with-vector-and-search-stores.md#sec-testing-retrieval">22.4</a> |
| Decide how to reduce vector store cost. | Quantization with rescoring; Fewer replicas, autoscaling; Cold tier or object storage | <a href="../chapters/ch22-working-with-vector-and-search-stores.md#sec-performance-and-cost">22.5</a> |



<a id="sec_f_23"></a>

## F.23 Chapter 23: Evolving Data Platforms

<a id="tbl-f-23"></a>



Table F.23: Decisions from Chapter 23

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how a pipeline is moved to a new platform. | Retire; Rehost with translation; Rebuild on the new platform | <a href="../chapters/ch23-evolving-data-platforms.md#sec-migrating-pipelines">23.1</a> |
| Decide how legacy jobs are translated. | Automated converters; AI agents with review; Manual rebuild by experts | <a href="../chapters/ch23-evolving-data-platforms.md#sec-retiring-legacy-etl">23.2</a> |
| Decide how far agents act on their own. | Draft only, humans commit; Open pull requests, humans review and merge; Act directly on low-risk tasks | <a href="../chapters/ch23-evolving-data-platforms.md#sec-agents-in-data-engineering">23.3</a> |
| Decide how the team grows its skills. | Hire for fundamentals and train on tools; Hire for current tool expertise; Grow from within, with rotation and mentoring | <a href="../chapters/ch23-evolving-data-platforms.md#sec-growing-the-team">23.4</a> |
| Decide how a new technology is evaluated. | Time-boxed experiment with a clear question; Pilot with one team in production; Wait and watch | <a href="../chapters/ch23-evolving-data-platforms.md#sec-emerging-directions">23.5</a> |

---

← [Appendix E — Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) · [Contents](../../README.md) · [Appendix G — Standards, Specifications and Frameworks](appendix-g-standards-and-specifications.md) →
