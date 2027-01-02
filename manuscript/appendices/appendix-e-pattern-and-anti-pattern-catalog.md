← [Appendix D — Data Engineering Review Checklist](appendix-d-review-checklist.md) · [Contents](../../README.md) · [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) →

<a id="sec_app_e"></a>

# Appendix E — Pattern and Anti-Pattern Catalog

This catalog collects the patterns and anti-patterns that the chapters describe. A pattern is a solution to a recurring problem that has worked in a known context, with known consequences. An anti-pattern looks reasonable at the beginning and leads to the same trouble again and again. The entries are short on purpose. The cited section gives the reasons and the conditions.

**Using the catalog.** Start from the problem and not from the name. Each pattern has a price, often in storage, compute or one more thing to operate. Use the anti-patterns as questions in a retrospective: “Are we doing this?” Almost every team does several of them, including teams whose pipelines run well.

<a id="sec_e_1"></a>

## E.1 Patterns for Foundations

<a id="tbl-e-1"></a>



Table E.1: Patterns for Foundations

| Pattern | Problem it solves | Solution in brief | Section |
|:---|:---|:---|:---|
| Rhythm by need | Streaming everywhere costs more than it returns | Choose batch, micro-batch or stream by the freshness consumers need | <a href="../chapters/ch01-data-engineering-foundations.md#sec_1_2_6">1.2.6</a> |
| Owner per data set | Nobody can approve a fix | A team and a person named for every shared table and job | <a href="../chapters/ch01-data-engineering-foundations.md#sec_1_4_6">1.4.6</a> |
| Columnar files for analysis | Scans read far more than they need | Parquet or ORC with sensible row groups and statistics | <a href="../chapters/ch02-data-formats-serialization.md#sec_2_2_1">2.2.1</a>, <a href="../chapters/ch02-data-formats-serialization.md#sec_2_2_4">2.2.4</a> |
| Decimal for money | Floating point drifts in totals | Decimal types with declared precision from source to report | <a href="../chapters/ch02-data-formats-serialization.md#sec_2_2_5">2.2.5</a> |
| Schema with compatibility rule | Producers break readers silently | A registry that refuses incompatible versions | <a href="../chapters/ch02-data-formats-serialization.md#sec_2_5_2">2.5.2</a>, <a href="../chapters/ch02-data-formats-serialization.md#sec_2_5_3">2.5.3</a> |
| Pool sized for parallel jobs | Jobs exhaust database connections | Pool and parallelism sized together, with a limit per job | <a href="../chapters/ch03-working-with-databases-from-code.md#sec_3_1_3">3.1.3</a> |
| Expand and contract | A schema change breaks readers | Add, migrate, switch readers, then remove | <a href="../chapters/ch03-working-with-databases-from-code.md#sec_3_4_2">3.4.2</a> |
| Declared grain | Duplicates and wrong totals | State what one row means and test it | <a href="../chapters/ch04-data-modeling-in-practice.md#sec_4_1_1">4.1.1</a> |
| Type 2 history with validity | Past reports change after updates | New row per change with valid-from and valid-to | <a href="../chapters/ch04-data-modeling-in-practice.md#sec_4_2_2">4.2.2</a>, <a href="../chapters/ch04-data-modeling-in-practice.md#sec_4_2_3">4.2.3</a> |
| Access-pattern model | A document store modeled like a relational one | Design from the queries, embed or reference by use | <a href="../chapters/ch04-data-modeling-in-practice.md#sec_4_5_1">4.5.1</a>, <a href="../chapters/ch04-data-modeling-in-practice.md#sec_4_5_2">4.5.2</a> |



<a id="sec_e_2"></a>

## E.2 Patterns for Building Pipelines

<a id="tbl-e-2"></a>



Table E.2: Patterns for Building Pipelines

| Pattern | Problem it solves | Solution in brief | Section |
|:---|:---|:---|:---|
| Ingestion metadata on every record | No one can trace a row to its delivery | Source, batch, arrival time and checksum stored with each row | <a href="../chapters/ch05-ingestion.md#sec_5_1_6">5.1.6</a> |
| Log-based capture or outbox | Polling misses deletes and loads the source | Read the change log, or publish events from an outbox | <a href="../chapters/ch05-ingestion.md#sec_5_2_1">5.2.1</a>, <a href="../chapters/ch05-ingestion.md#sec_5_2_6">5.2.6</a> |
| Completeness marker | Jobs read half-delivered files | A manifest or marker file that lists what is complete | <a href="../chapters/ch05-ingestion.md#sec_5_3_2">5.3.2</a> |
| Immutable landing | Corrections destroy evidence | Keep every delivery as received, new names for corrections | <a href="../chapters/ch05-ingestion.md#sec_5_4_1">5.4.1</a> |
| Replace by period | Reruns double the data | Overwrite whole partitions or intervals instead of appending | <a href="../chapters/ch05-ingestion.md#sec_5_5_1">5.5.1</a>, <a href="../chapters/ch05-ingestion.md#sec_5_5_3">5.5.3</a> |
| Measured lookback | Incremental runs miss late corrections | Lookback set from the measured lateness of every input | <a href="../chapters/ch06-transformation-and-elt.md#sec_6_3_2">6.3.2</a>, <a href="../chapters/ch06-transformation-and-elt.md#sec_6_3_3">6.3.3</a> |
| Unit tests with fixed inputs | Business rules break unnoticed | Small input tables and expected outputs in continuous integration | <a href="../chapters/ch06-transformation-and-elt.md#sec_6_4_2">6.4.2</a> |
| Salting hot keys | One task runs for hours | Split hot keys over several partitions and recombine | <a href="../chapters/ch07-distributed-processing-spark-hadoop.md#sec_7_3_4">7.3.4</a>, <a href="../chapters/ch07-distributed-processing-spark-hadoop.md#sec_7_3_5">7.3.5</a> |
| Watermark with allowed lateness | Late events vanish or windows never close | Event-time windows that wait a measured time, then update | <a href="../chapters/ch08-stream-processing.md#sec_8_3_3">8.3.3</a>, <a href="../chapters/ch08-stream-processing.md#sec_8_3_4">8.3.4</a> |
| Idempotent or transactional sink | Restarts duplicate results | Sinks that commit with checkpoints or upsert by key | <a href="../chapters/ch08-stream-processing.md#sec_8_4_4">8.4.4</a> |
| Data interval as parameter | Reruns of a day give a different day | Every run receives the interval it processes | <a href="../chapters/ch09-orchestration-and-workflows.md#sec_9_1_2">9.1.2</a> |
| Pools for shared sources | Backfills overload production systems | Concurrency limits per source, also for backfills | <a href="../chapters/ch09-orchestration-and-workflows.md#sec_9_3_5">9.3.5</a> |
| Owned table maintenance | Small files and old snapshots pile up | Compaction, expiry and orphan removal with owners and safe thresholds | <a href="../chapters/ch10-building-on-open-table-formats.md#sec_10_2_6">10.2.6</a> |



<a id="sec_e_3"></a>

## E.3 Patterns for Quality, Contracts and Products

<a id="tbl-e-3"></a>



Table E.3: Patterns for Quality, Contracts and Products

| Pattern | Problem it solves | Solution in brief | Section |
|:---|:---|:---|:---|
| Expectations as code | Quality rules live in heads | Declared rules in the repository, run with each load | <a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec_11_2_6">11.2.6</a> |
| Circuit breaker | Bad data reaches dashboards | Stop publication when a critical rule fails | <a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec_11_4_2">11.4.2</a> |
| Write-audit-publish | Readers see data before checks | Write hidden, check, publish in one step | <a href="../chapters/ch10-building-on-open-table-formats.md#sec_10_3_4">10.3.4</a>, <a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec_11_4_3">11.4.3</a> |
| Contract file in the repository | Promises are emails | Schema, meaning, quality and service levels in a versioned file | <a href="../chapters/ch12-data-contracts-in-code.md#sec_12_2_1">12.2.1</a> |
| Compatibility check in CI | Breaking changes reach production | Pull requests compared with the published contract | <a href="../chapters/ch12-data-contracts-in-code.md#sec_12_2_2">12.2.2</a> |
| Parallel running | Consumers cannot migrate in one day | Old and new versions published side by side for a stated time | <a href="../chapters/ch12-data-contracts-in-code.md#sec_12_3_4">12.3.4</a> |
| Product template | Every product is built differently | A template with ports, contract, checks and documentation | <a href="../chapters/ch13-building-data-products.md#sec_13_3_2">13.3.2</a> |
| Lineage emitted by pipelines | Lineage is drawn by hand and goes stale | Lineage events from engines and orchestrators | <a href="../chapters/ch14-metadata-lineage-and-catalog-engineering.md#sec_14_2_1">14.2.1</a> |
| Column lineage in pull requests | Changes break unknown consumers | Show affected columns and consumers before merging | <a href="../chapters/ch14-metadata-lineage-and-catalog-engineering.md#sec_14_4_6">14.4.6</a> |
| Metrics as code | Each tool computes revenue differently | Shared definitions in a semantic layer, tested against finance | <a href="../chapters/ch15-serving-data.md#sec_15_4_2">15.4.2</a>, <a href="../chapters/ch15-serving-data.md#sec_15_4_5">15.4.5</a> |



<a id="sec_e_4"></a>

## E.4 Patterns for Protection and Operation

<a id="tbl-e-4"></a>



Table E.4: Patterns for Protection and Operation

| Pattern | Problem it solves | Solution in brief | Section |
|:---|:---|:---|:---|
| Detection at landing | Personal data spreads before it is found | Scan new sources and fields as they arrive | <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec_16_1_5">16.1.5</a> |
| Protection by policy | Masks are applied by hand and forgotten | Tags on columns drive masking and access | <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec_16_2_5">16.2.5</a> |
| Orchestrated deletion | Erasure misses copies | One workflow that deletes in every copy and records proof | <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec_16_4_6">16.4.6</a> |
| Test data without personal data | Production copies leak in test | Masked subsets, synthetic data or fixtures | <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec-test-data">16.5</a> |
| Envelope encryption | Keys spread with data | Data keys encrypted by keys in a key service | <a href="../chapters/ch17-encryption-and-secrets-in-data-code.md#sec_17_2_3">17.2.3</a> |
| Workload identity | Stored secrets leak | Jobs receive identities instead of passwords | <a href="../chapters/ch17-encryption-and-secrets-in-data-code.md#sec_17_3_3">17.3.3</a> |
| Copies out of reach | One compromised account deletes data and backups | Immutable copies in another account and region | <a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec_18_1_5">18.1.5</a> |
| Side-by-side restore | Restores overwrite evidence | Restore to a new location, compare, then switch | <a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec_18_3_2">18.3.2</a> |
| Automated restore test | Backups are never proven | Scheduled restores with checks on the restored data | <a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec_18_4_6">18.4.6</a> |
| Isolated build of changed models | Changes are tested on all data or none | Build only what changed, compare with production | <a href="../chapters/ch19-dataops-delivery-observability-and-cost.md#sec_19_1_3">19.1.3</a>, <a href="../chapters/ch19-dataops-delivery-observability-and-cost.md#sec_19_1_4">19.1.4</a> |
| Alerts on symptoms | Alerts on every task failure tire on-call | Alert on freshness, volume and service levels | <a href="../chapters/ch19-dataops-delivery-observability-and-cost.md#sec_19_3_5">19.3.5</a> |
| Cost in pull requests | Expensive changes reach production | Estimate cost of changed models before merging | <a href="../chapters/ch19-dataops-delivery-observability-and-cost.md#sec_19_5_6">19.5.6</a> |



<a id="sec_e_5"></a>

## E.5 Patterns for Data for AI and Evolution

<a id="tbl-e-5"></a>



Table E.5: Patterns for Data for AI and Evolution

| Pattern | Problem it solves | Solution in brief | Section |
|:---|:---|:---|:---|
| Point-in-time join | Training uses future data | Join features as known at each example’s time | <a href="../chapters/ch20-data-pipelines-for-machine-learning.md#sec_20_1_5">20.1.5</a> |
| One definition for training and serving | Features differ between training and inference | A feature store or shared code for both paths | <a href="../chapters/ch20-data-pipelines-for-machine-learning.md#sec_20_2_3">20.2.3</a> |
| Training data as a snapshot | Models cannot be reproduced | Table E.5 or versioned data sets per training run | <a href="../chapters/ch20-data-pipelines-for-machine-learning.md#sec_20_3_2">20.3.2</a> |
| Structure-aware chunking | Passages cut tables and sections apart | Split by headings and structure, with contextual headers | <a href="../chapters/ch21-building-ingestion-for-retrieval.md#sec_21_2_2">21.2.2</a>, <a href="../chapters/ch21-building-ingestion-for-retrieval.md#sec_21_2_3">21.2.3</a> |
| Embedding cache by content hash | Unchanged text is embedded again | Reuse vectors when content and model are unchanged | <a href="../chapters/ch21-building-ingestion-for-retrieval.md#sec_21_3_3">21.3.3</a> |
| Permissions captured with documents | Assistants show what readers may not see | Access lists stored with passages and trimmed at query time | <a href="../chapters/ch21-building-ingestion-for-retrieval.md#sec_21_5_3">21.5.3</a>, <a href="../chapters/ch21-building-ingestion-for-retrieval.md#sec_21_5_4">21.5.4</a> |
| Blue-green re-indexing | A new embedding model breaks search | Build the new index beside the old, test, then switch | <a href="../chapters/ch22-working-with-vector-and-search-stores.md#sec_22_3_2">22.3.2</a> |
| Retrieval test set | Changes to search are judged by feeling | Fixed questions with expected passages, run in CI | <a href="../chapters/ch22-working-with-vector-and-search-stores.md#sec_22_4_1">22.4.1</a>, <a href="../chapters/ch22-working-with-vector-and-search-stores.md#sec_22_4_4">22.4.4</a> |
| Equivalence checks in migration | The new pipeline differs silently | Compare outputs of old and new before cutting over | <a href="../chapters/ch23-evolving-data-platforms.md#sec_23_1_5">23.1.5</a> |
| Guardrails for agents | Agents change production pipelines | Branches, reviews and limited rights for coding agents | <a href="../chapters/ch23-evolving-data-platforms.md#sec_23_3_3">23.3.3</a> |



<a id="sec_e_6"></a>

## E.6 Anti-Patterns in Part I — Foundations

<a id="tbl-e-6"></a>



Table E.6: Anti-patterns from Chapters 1–4

| Anti-pattern | What goes wrong | Section |
|:---|:---|:---|
| Drawing only the happy path | A lifecycle diagram with five boxes looks complete. | <a href="../chapters/ch01-data-engineering-foundations.md#sec-de-lifecycle">1.1</a> |
| “Real time” as a default | Streaming everything feels modern. | <a href="../chapters/ch01-data-engineering-foundations.md#sec-batch-micro-batch-streaming">1.2</a> |
| Reviewing only the transformation | Code reviews often focus on the logic of a query. | <a href="../chapters/ch01-data-engineering-foundations.md#sec-undercurrents">1.3</a> |
| Ownership by job title | “The data team owns it” names nobody. | <a href="../chapters/ch01-data-engineering-foundations.md#sec-roles-team-topologies">1.4</a> |
| Choosing by demonstration | A tool that impresses in a demonstration may fail at the second team, the tenth source or the first audit. | <a href="../chapters/ch01-data-engineering-foundations.md#sec-de-toolbox">1.5</a> |
| Converting too early | Some teams convert files to a columnar format during ingestion and discard the original. | <a href="../chapters/ch02-data-formats-serialization.md#sec-row-columnar-formats">2.1</a> |
| Trusting the defaults | Writers choose row group sizes, encodings and timestamp types by default. | <a href="../chapters/ch02-data-formats-serialization.md#sec-parquet-orc">2.2</a> |
| Readable means debuggable | Teams keep JSON on streams because they can read messages in a console. | <a href="../chapters/ch02-data-formats-serialization.md#sec-avro-protobuf-json">2.3</a> |
| Maximum compression levels | The highest levels of a codec can multiply write time for a few percent of size. | <a href="../chapters/ch02-data-formats-serialization.md#sec-compression-encoding">2.4</a> |
| Disabling compatibility to ship | Under pressure, teams switch a subject to “none” to publish a change. | <a href="../chapters/ch02-data-formats-serialization.md#sec-schemas-registries">2.5</a> |
| Connections per task | Distributed engines create a connection in each task by default. | <a href="../chapters/ch03-working-with-databases-from-code.md#sec-connections-pools">3.1</a> |
| Trusting a plausible number | The most dangerous SQL result is one that looks right. | <a href="../chapters/ch03-working-with-databases-from-code.md#sec-sql-well-written">3.2</a> |
| One query per row through a mapper | Code that loads parent objects and then touches a relationship in a loop sends one query per parent. | <a href="../chapters/ch03-working-with-databases-from-code.md#sec-mappers-query-builders">3.3</a> |
| Generated drops | Tools that compare schemas propose to drop whatever is missing from the desired state. | <a href="../chapters/ch03-working-with-databases-from-code.md#sec-schema-migrations">3.4</a> |
| Huge transactions | Loading a billion rows in one transaction seems safe: all or nothing. | <a href="../chapters/ch03-working-with-databases-from-code.md#sec-bulk-loading-extraction">3.5</a> |
| Grain by accident | A fact table built from a convenient source query inherits whatever grain that query had. | <a href="../chapters/ch04-data-modeling-in-practice.md#sec-dimensional-models-built">4.1</a> |
| Type 2 on every column | Versioning every attribute creates a new row whenever a phone number or an opening hour changes. | <a href="../chapters/ch04-data-modeling-in-practice.md#sec-slowly-changing-dimensions">4.2</a> |
| Database keys as business keys | Loading internal identifiers into hubs is easy and wrong. | <a href="../chapters/ch04-data-modeling-in-practice.md#sec-data-vault-built">4.3</a> |
| One big table for everything | A single table with every attribute of every subject becomes impossible to document, slow to rebuild and full of nulls. | <a href="../chapters/ch04-data-modeling-in-practice.md#sec-wide-tables-obt">4.4</a> |
| Designing the store before the patterns | Teams create collections and keys first and discover access patterns later. | <a href="../chapters/ch04-data-modeling-in-practice.md#sec-models-documents-kv">4.5</a> |



<a id="sec_e_7"></a>

## E.7 Anti-Patterns in Part II — Building Pipelines

<a id="tbl-e-7"></a>



Table E.7: Anti-patterns from Chapters 5–10

| Anti-pattern | What goes wrong | Section |
|:---|:---|:---|
| Extracting everything because it is possible | Ready-made connectors offer to sync every table and field of a source. | <a href="../chapters/ch05-ingestion.md#sec-sources-connectors">5.1</a> |
| Capture without retention limits | A reader that stops forces the database to keep its log. | <a href="../chapters/ch05-ingestion.md#sec-cdc-in-practice">5.2</a> |
| Overwritten files | A sender that corrects data by replacing yesterday’s file destroys the evidence of what was first delivered. | <a href="../chapters/ch05-ingestion.md#sec-files-and-apis">5.3</a> |
| Business logic in the landing step | Converting currencies or filtering test stores while landing data seems efficient. | <a href="../chapters/ch05-ingestion.md#sec-landing-zones-raw">5.4</a> |
| Watermarks set from results | Storing the maximum timestamp of returned rows as the next starting point loses records that become visible later. | <a href="../chapters/ch05-ingestion.md#sec-idempotency-reprocessing">5.5</a> |
| Reading raw sources from marts | A mart that reads a raw table directly bypasses cleaning, tests and contracts. | <a href="../chapters/ch06-transformation-and-elt.md#sec-sql-based-transformation">6.1</a> |
| One giant project | A single project for all domains eventually takes minutes just to compile, and every team waits for every other. | <a href="../chapters/ch06-transformation-and-elt.md#sec-transformation-frameworks">6.2</a> |
| Copying the lookback from an example | A lookback of one day is fine for clicks and wrong for supplier invoices. | <a href="../chapters/ch06-transformation-and-elt.md#sec-incremental-models">6.3</a> |
| Tests that always pass | Tests with thresholds so loose that they never fail give false comfort. | <a href="../chapters/ch06-transformation-and-elt.md#sec-testing-transformations">6.4</a> |
| Descriptions that repeat names | A column “net_sales” described as “the net sales” helps nobody. | <a href="../chapters/ch06-transformation-and-elt.md#sec-documentation-as-code">6.5</a> |
| A cluster for a gigabyte | Teams that start every job on a cluster pay start-up time and overhead for data that fits on a laptop. | <a href="../chapters/ch07-distributed-processing-spark-hadoop.md#sec-mapreduce-to-spark">7.1</a> |
| Collecting to the driver | Calling collect or converting a large data frame to a local object pulls all data into one process. | <a href="../chapters/ch07-distributed-processing-spark-hadoop.md#sec-spark-execution-model">7.2</a> |
| Joining on nulls and defaults | Rows with placeholder keys, or with null keys in outer joins, all hash to the same partition. | <a href="../chapters/ch07-distributed-processing-spark-hadoop.md#sec-partitions-shuffles-skew">7.3</a> |
| Tuning without a target | Tuning can go on forever. | <a href="../chapters/ch07-distributed-processing-spark-hadoop.md#sec-tuning-and-cost">7.4</a> |
| Migrating jobs before asking who uses them | Teams translate every job and only then discover that a third of the outputs are never read. | <a href="../chapters/ch07-distributed-processing-spark-hadoop.md#sec-hadoop-workloads-today">7.5</a> |
| Retention shorter than recovery | A consumer that is down for a long weekend comes back to find its events deleted. | <a href="../chapters/ch08-stream-processing.md#sec-streams-and-topics">8.1</a> |
| One engine for every stream | A heavy distributed engine for a filter that one service could run adds a platform dependency and an on-call team for nothing. | <a href="../chapters/ch08-stream-processing.md#sec-stream-processing-engines">8.2</a> |
| Processing time by default | Many examples use processing time because it is simple. | <a href="../chapters/ch08-stream-processing.md#sec-windows-time-watermarks">8.3</a> |
| State that never expires | A session job that keeps every visitor’s state forever grows until it fails. | <a href="../chapters/ch08-stream-processing.md#sec-exactly-once-and-state">8.4</a> |
| Commit intervals of seconds into tables | Very frequent commits create millions of small files and table versions. | <a href="../chapters/ch08-stream-processing.md#sec-streaming-into-tables">8.5</a> |
| Computing “yesterday” inside the code | A job that asks the clock for yesterday cannot be rerun for last Tuesday. | <a href="../chapters/ch09-orchestration-and-workflows.md#sec-directed-graphs-schedulers">9.1</a> |
| Heavy work inside the orchestrator | Running large transformations in the orchestrator’s own workers makes it slow and fragile. | <a href="../chapters/ch09-orchestration-and-workflows.md#sec-orchestration-tools">9.2</a> |
| Backfills without announcements | Changing history surprises consumers whose reports suddenly show different numbers for past periods. | <a href="../chapters/ch09-orchestration-and-workflows.md#sec-dependencies-backfills">9.3</a> |
| Retrying bad data | A task that fails on a malformed file will fail on every retry, each time loading the source again. | <a href="../chapters/ch09-orchestration-and-workflows.md#sec-failure-handling-retries">9.4</a> |
| Events without a deadline | An event-driven pipeline that receives no event does nothing and says nothing. | <a href="../chapters/ch09-orchestration-and-workflows.md#sec-event-driven-pipelines">9.5</a> |
| Writing around the format | A job that drops files into a table’s folder with a plain file writer bypasses the metadata. | <a href="../chapters/ch10-building-on-open-table-formats.md#sec-iceberg-delta-hudi">10.1</a> |
| Relying on defaults of managed maintenance | Platforms that maintain tables automatically use generic settings. | <a href="../chapters/ch10-building-on-open-table-formats.md#sec-compaction-maintenance">10.2</a> |
| Time travel as a backup | Snapshots live in the same storage, under the same permissions, as the table. | <a href="../chapters/ch10-building-on-open-table-formats.md#sec-time-travel-rollback">10.3</a> |
| Automatic schema merging on curated tables | A typo in an upstream column name becomes a new, permanent column in a table that many people read. | <a href="../chapters/ch10-building-on-open-table-formats.md#sec-schema-partition-evolution">10.4</a> |
| Catalog without backup | Teams back up data files and forget the catalog. | <a href="../chapters/ch10-building-on-open-table-formats.md#sec-table-catalog-integration">10.5</a> |



<a id="sec_e_8"></a>

## E.8 Anti-Patterns in Part III — Quality, Contracts and Products

<a id="tbl-e-8"></a>



Table E.8: Anti-patterns from Chapters 11–15

| Anti-pattern | What goes wrong | Section |
|:---|:---|:---|
| Testing only the happy sample | A test data set built once from a good month passes forever. | <a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec-tests-in-pipelines">11.1</a> |
| Hundreds of warnings | A warning that fires every day trains people to ignore all warnings. | <a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec-expectations-and-assertions">11.2</a> |
| Turning detection on everywhere at once | Thousands of tables with untrained baselines produce a flood of alerts in the first week. | <a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec-anomaly-detection">11.3</a> |
| Breakers without an owner | A breaker that opens at night and alerts a shared channel stays open until Monday. | <a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec-quarantine-and-circuit-breakers">11.4</a> |
| Scores as targets | When teams are judged by their score, some delete hard checks. | <a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec-quality-reporting">11.5</a> |
| A contract as a form | A long template filled once and never read is not a contract. | <a href="../chapters/ch12-data-contracts-in-code.md#sec-what-a-contract-holds">12.1</a> |
| Checks only in the producer’s build | If run-time data is never checked, a source system can break the contract without any code change. | <a href="../chapters/ch12-data-contracts-in-code.md#sec-contracts-in-ci">12.2</a> |
| Changing meaning under the same name | A field that keeps its name and type while its meaning changes passes every check and breaks every consumer. | <a href="../chapters/ch12-data-contracts-in-code.md#sec-breaking-changes">12.3</a> |
| Consumers reading internal tables | When a consumer reads a producer’s working table instead of the published data set, no contract protects either side. | <a href="../chapters/ch12-data-contracts-in-code.md#sec-duties-producers-consumers">12.4</a> |
| Building a contract platform before writing contracts | Teams sometimes spend months on tooling and publish no contracts. | <a href="../chapters/ch12-data-contracts-in-code.md#sec-contract-tooling">12.5</a> |
| Product as a label | Renaming a folder “products” changes nothing. | <a href="../chapters/ch13-building-data-products.md#sec-product-thinking-for-data">13.1</a> |
| One port for everything | Forcing applications to query an analytical table for lookups overloads it and gives slow answers. | <a href="../chapters/ch13-building-data-products.md#sec-ports-and-interfaces">13.2</a> |
| Templates that cannot evolve | A template copied once and never updated leaves early products behind. | <a href="../chapters/ch13-building-data-products.md#sec-packaging-and-deployment">13.3</a> |
| Documentation written once | A product page written at launch and never updated misleads within months. | <a href="../chapters/ch13-building-data-products.md#sec-documentation-and-discoverability">13.4</a> |
| Counting queries as value | A product queried a million times by one automated job is not more valuable than one read daily by twenty buyers. | <a href="../chapters/ch13-building-data-products.md#sec-product-metrics">13.5</a> |
| Lineage from one tool only | A graph built from the transformation framework shows a neat middle and nothing at the edges. | <a href="../chapters/ch14-metadata-lineage-and-catalog-engineering.md#sec-open-lineage-standards">14.1</a> |
| Lineage that fails jobs | An emitter that throws an error when the collector is down will stop production pipelines and be disabled. | <a href="../chapters/ch14-metadata-lineage-and-catalog-engineering.md#sec-emitting-metadata">14.2</a> |
| A catalog filled by data entry | A team that asks stewards to describe 2,400 tables by hand will finish a third and see the rest decay. | <a href="../chapters/ch14-metadata-lineage-and-catalog-engineering.md#sec-catalog-integration">14.3</a> |
| Trusting a complete-looking graph | Column lineage hides its gaps: a report that computes a field in the reporting tool simply has no edge. | <a href="../chapters/ch14-metadata-lineage-and-catalog-engineering.md#sec-column-level-lineage">14.4</a> |
| Lineage only for incidents | A graph consulted only when something breaks is rarely trusted, because nobody keeps it healthy. | <a href="../chapters/ch14-metadata-lineage-and-catalog-engineering.md#sec-lineage-in-operations">14.5</a> |
| One engine for every pattern | Using the warehouse for application lookups and live dashboards works until the first peak. | <a href="../chapters/ch15-serving-data.md#sec-serving-layers">15.1</a> |
| Direct database access for external consumers | Giving a partner or a portal a database account exposes the layout and makes row filtering fragile. | <a href="../chapters/ch15-serving-data.md#sec-apis-over-data">15.2</a> |
| Syncing everything to every tool | Reverse ETL makes it easy to send whole tables of customer data to many destinations. | <a href="../chapters/ch15-serving-data.md#sec-reverse-etl">15.3</a> |
| A semantic layer that only one tool can read | Metrics defined inside one reporting tool help that tool’s users. | <a href="../chapters/ch15-serving-data.md#sec-semantic-layers-metrics">15.4</a> |
| Caching without permissions in the key | A shared result cache can serve one user’s filtered result to another with different rights. | <a href="../chapters/ch15-serving-data.md#sec-caching-results">15.5</a> |



<a id="sec_e_9"></a>

## E.9 Anti-Patterns in Part IV — Protection and Operation

<a id="tbl-e-9"></a>



Table E.9: Anti-patterns from Chapters 16–19

| Anti-pattern | What goes wrong | Section |
|:---|:---|:---|
| Scanning once | A detection project that classifies the estate and stops leaves every new source unclassified. | <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec-detecting-personal-data">16.1</a> |
| Unkeyed hashes as anonymization | Hashing an e-mail or phone number without a secret key is reversible by trying likely values. | <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec-masking-tokenization">16.2</a> |
| Encrypting small fields | Applying format-preserving encryption to birth years, short codes or flags protects nothing, because the few possible values can be enumerated. | <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec-format-preserving-encryption">16.3</a> |
| Deleting rows but keeping history | A delete in an open table hides the row while snapshots still hold it for weeks. | <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec-deletion-requests">16.4</a> |
| Synthetic data without privacy checks | Generators can reproduce real records, especially rare ones. | <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec-test-data">16.5</a> |
| Disabling certificate checks | Drivers configured to accept any certificate turn TLS into encryption with an unknown party. | <a href="../chapters/ch17-encryption-and-secrets-in-data-code.md#sec-encrypting-files-columns">17.1</a> |
| One key for everything | A single key used by every pipeline gives every pipeline access to every encrypted data set. | <a href="../chapters/ch17-encryption-and-secrets-in-data-code.md#sec-envelope-encryption">17.2</a> |
| Removing a secret from the latest commit only | The secret remains in repository history and in every clone. | <a href="../chapters/ch17-encryption-and-secrets-in-data-code.md#sec-secrets-for-pipelines">17.3</a> |
| Checksums computed by the consumer | A hash computed after the file arrived proves only that it arrived as it is now. | <a href="../chapters/ch17-encryption-and-secrets-in-data-code.md#sec-signing-and-integrity">17.4</a> |
| Disabling the old key too early | Data keys still wrapped by the old version become unreadable. | <a href="../chapters/ch17-encryption-and-secrets-in-data-code.md#sec-key-rotation">17.5</a> |
| Backups in the same account as production | An administrator credential that can delete the database can usually delete its backups. | <a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec-backing-up-databases">18.1</a> |
| Trusting replication as a backup | Replication that copies deletions spreads a mistake to the second region in seconds. | <a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec-backing-up-lakes">18.2</a> |
| Restoring over the live system | A restore that overwrites production loses every good change since the restore point. | <a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec-point-in-time-recovery">18.3</a> |
| Drills that only copy files | A drill that ends when the restore command finishes measures the easy part. | <a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec-restore-drills">18.4</a> |
| Resuming pipelines before resetting markers | Connectors and incremental models that resume with old positions create silent gaps or duplicates. | <a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec-recovering-pipelines">18.5</a> |
| Testing only on fixtures | Unit tests on hand-made rows pass while the change breaks on real data shapes. | <a href="../chapters/ch19-dataops-delivery-observability-and-cost.md#sec-ci-cd-for-data">19.1</a> |
| Long-lived development copies | A copy of production made once drifts in shape and holds personal data indefinitely. | <a href="../chapters/ch19-dataops-delivery-observability-and-cost.md#sec-environments-and-test-data">19.2</a> |
| Alerting on every failure | Pages for each failed task drown the few that matter. | <a href="../chapters/ch19-dataops-delivery-observability-and-cost.md#sec-pipeline-observability">19.3</a> |
| Fixing without telling | Correcting a wrong table silently leaves consumers with decisions taken on bad numbers. | <a href="../chapters/ch19-dataops-delivery-observability-and-cost.md#sec-incidents-and-on-call">19.4</a> |
| Optimizing without measuring | Teams tune the jobs they know instead of the jobs that cost most. | <a href="../chapters/ch19-dataops-delivery-observability-and-cost.md#sec-cost-control-in-code">19.5</a> |



<a id="sec_e_10"></a>

## E.10 Anti-Patterns in Part V — Data for AI and Evolution

<a id="tbl-e-10"></a>



Table E.10: Anti-patterns from Chapters 20–23

| Anti-pattern | What goes wrong | Section |
|:---|:---|:---|
| Leaking the future | Joining labels to features without regard to time lets models learn from information that did not yet exist. | <a href="../chapters/ch20-data-pipelines-for-machine-learning.md#sec-feature-pipelines">20.1</a> |
| Two definitions of one feature | Writing a feature in SQL for training and again in application code for serving almost guarantees skew. | <a href="../chapters/ch20-data-pipelines-for-machine-learning.md#sec-feature-stores">20.2</a> |
| Recording versions that expire | Logging a snapshot identifier is useless if expiry removes the snapshot. | <a href="../chapters/ch20-data-pipelines-for-machine-learning.md#sec-versioning-training-data">20.3</a> |
| Labels without guidelines | Annotators who interpret labels in their own way produce noise that no model can learn past. | <a href="../chapters/ch20-data-pipelines-for-machine-learning.md#sec-labeling-and-annotation">20.4</a> |
| Monitoring accuracy only | Outcomes arrive late, so accuracy shows problems weeks after they start. | <a href="../chapters/ch20-data-pipelines-for-machine-learning.md#sec-monitoring-model-data">20.5</a> |
| Plain text from everything | Reading every document as flat text loses tables, order and images. | <a href="../chapters/ch21-building-ingestion-for-retrieval.md#sec-extracting-documents">21.1</a> |
| Choosing chunk size by habit | A size copied from a tutorial may suit nothing in your documents. | <a href="../chapters/ch21-building-ingestion-for-retrieval.md#sec-chunking-and-enrichment">21.2</a> |
| Changing headers without counting | A small change to the text that is embedded, such as a header format, invalidates every cached embedding. | <a href="../chapters/ch21-building-ingestion-for-retrieval.md#sec-embedding-at-scale">21.3</a> |
| Rebuilding an index in place | Deleting and refilling the live index leaves users with partial answers for hours. | <a href="../chapters/ch21-building-ingestion-for-retrieval.md#sec-indexers-and-push">21.4</a> |
| Treating missing permissions as public | A document whose permissions the pipeline cannot read is not open to everyone. | <a href="../chapters/ch21-building-ingestion-for-retrieval.md#sec-fresh-and-permissioned">21.5</a> |
| Append-only vector loads | Pipelines that only append create duplicates on every update and retry. | <a href="../chapters/ch22-working-with-vector-and-search-stores.md#sec-writing-to-vector-stores">22.1</a> |
| Post-filtering permissions | Dropping unauthorized results after the search can return too few results and lets hidden records influence ranking and logs. | <a href="../chapters/ch22-working-with-vector-and-search-stores.md#sec-queries-filters-hybrid">22.2</a> |
| Re-embedding in place | Replacing vectors one by one in the live index mixes two vector spaces for hours or days. | <a href="../chapters/ch22-working-with-vector-and-search-stores.md#sec-reindexing-model-changes">22.3</a> |
| Testing with remembered questions | A handful of questions that the team knows by heart are not a test. | <a href="../chapters/ch22-working-with-vector-and-search-stores.md#sec-testing-retrieval">22.4</a> |
| Tuning cost without measuring recall | Quantization, smaller dimensions and fewer candidates all save money and can quietly harm results. | <a href="../chapters/ch22-working-with-vector-and-search-stores.md#sec-performance-and-cost">22.5</a> |
| Migrating everything | Moving every job to the new platform carries dead pipelines and their costs along. | <a href="../chapters/ch23-evolving-data-platforms.md#sec-migrating-pipelines">23.1</a> |
| Retirement without a freeze | Teams keep adding jobs to the old tool because it is familiar. | <a href="../chapters/ch23-evolving-data-platforms.md#sec-retiring-legacy-etl">23.2</a> |
| Agents with production access | An agent that can write to production tables or read personal data can cause damage at machine speed. | <a href="../chapters/ch23-evolving-data-platforms.md#sec-agents-in-data-engineering">23.3</a> |
| Knowledge in one head | A critical pipeline understood by one person is a risk that grows quietly. | <a href="../chapters/ch23-evolving-data-platforms.md#sec-growing-the-team">23.4</a> |
| Chasing every new tool | Adopting each promising technology spreads the team thin and leaves half-finished migrations. | <a href="../chapters/ch23-evolving-data-platforms.md#sec-emerging-directions">23.5</a> |



<a id="sec_e_11"></a>

## E.11 Using the Catalog in Practice

**Choose by failure.** Take the last five data incidents and the last ten corrections of reports. Look for the pattern that would have prevented each of them. Two or three will appear several times, and these are the ones to introduce.

**Prefer enforcement.** Many patterns say the same thing in different words. A rule moves from a wiki page to a place where it takes effect: a test, a setting in code, a limit in the orchestrator. If a pattern seems not to work, check whether it was introduced as a sentence.

**Introduce them one at a time.** Three new patterns in the same month cannot be evaluated. After six weeks, ask what has become better and what the pattern costs in compute and attention.

**Ask how a protection could be lost.** Three worked examples lost a protection this way (Sections <a href="../chapters/ch07-distributed-processing-spark-hadoop.md#sec-a-job-that-took-nine-hours">7.6</a>, <a href="../chapters/ch10-building-on-open-table-formats.md#sec-moving-sales-history-to-open-tables">10.6</a> and <a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec-quarterly-restore-drill">18.6</a>). Test that each protection is still in force.

**Extend it.** A team that keeps its own list with its own examples will use it. A list from a book is only the beginning.

---

← [Appendix D — Data Engineering Review Checklist](appendix-d-review-checklist.md) · [Contents](../../README.md) · [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) →
