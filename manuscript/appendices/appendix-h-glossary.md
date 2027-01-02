← [Appendix G — Standards, Specifications and Frameworks](appendix-g-standards-and-specifications.md) · [Contents](../../README.md) · [Appendix I — Answers to the Review Questions](appendix-i-answers-to-the-review-questions.md) →

<a id="sec_app_h"></a>

# Appendix H — Glossary of Terms and Acronyms

Terms are listed alphabetically, followed by the acronyms. The last column points to the section that defines or discusses each term. General terms of software design, such as cohesion or event, are explained in the *Software Architecture Handbook*. Terms for the design of stores and platforms, such as replication or storage tier, belong to the *Data Architecture Handbook*. Terms of policy, such as retention class or data owner, belong to the *Data Governance Handbook*.

The definitions describe how this book uses a term. Suppliers often use the same words differently, above all for catalogs, lakehouses and data products. Ask for the meaning before you compare tools.

<a id="sec_h_1"></a>

## H.1 Terms

<!-- library:glossary terms -->

<a id="tbl-h-1"></a>



Table H.1: Terms

| Term | Meaning | Defined in |
|:---|:---|:---|
| Adaptive query execution | Re-planning of a distributed query between stages from measured sizes. | <a href="../chapters/ch07-distributed-processing-spark-hadoop.md#sec_7_2_5">7.2.5</a> |
| Analytics engineer | A person who turns raw data into tested, documented models for analysis. | <a href="../chapters/ch01-data-engineering-foundations.md#sec_1_4_2">1.4.2</a> |
| Anomaly detection | Automatic detection of values, volumes or distributions that depart from a baseline. | <a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec-anomaly-detection">11.3</a> |
| Arrival time | The time at which the platform received a record. | <a href="../chapters/ch05-ingestion.md#sec_5_4_4">5.4.4</a> |
| Asset-centric orchestration | Orchestration that schedules data sets and their freshness rather than tasks. | <a href="../chapters/ch09-orchestration-and-workflows.md#sec_9_1_4">9.1.4</a> |
| Backfill | A run that processes past intervals, for a new pipeline or after a fix. | <a href="../chapters/ch09-orchestration-and-workflows.md#sec_9_3_4">9.3.4</a> |
| Backpressure | A signal that slows producers when consumers cannot keep up. | <a href="../chapters/ch08-stream-processing.md#sec_8_2_6">8.2.6</a> |
| Batch processing | Processing of a bounded set of records in one run. | <a href="../chapters/ch01-data-engineering-foundations.md#sec_1_2_1">1.2.1</a> |
| Bitemporal data | Data that records both valid time and transaction time. | <a href="../chapters/ch04-data-modeling-in-practice.md#sec_4_2_5">4.2.5</a> |
| Blue-green re-indexing | Building a new index beside the old one and switching readers in one step. | <a href="../chapters/ch22-working-with-vector-and-search-stores.md#sec_22_3_2">22.3.2</a> |
| Bridge table | In dimensional modeling, a table that links one fact row to several members of a dimension, with weights; in a Data Vault, a table that pre-joins hubs and links for faster queries. | <a href="../chapters/ch04-data-modeling-in-practice.md#sec_4_1_2">4.1.2</a>, <a href="../chapters/ch04-data-modeling-in-practice.md#sec_4_3_4">4.3.4</a> |
| Broadcast join | A join that copies a small table to every worker instead of shuffling both sides. | <a href="../chapters/ch07-distributed-processing-spark-hadoop.md#sec_7_3_3">7.3.3</a> |
| Business key | The identifier of an entity as the business knows it. | <a href="../chapters/ch04-data-modeling-in-practice.md#sec_4_3_3">4.3.3</a> |
| Catalog (for open tables) | The service that records where each table’s current metadata is and who may use it. | <a href="../chapters/ch10-building-on-open-table-formats.md#sec_10_5_1">10.5.1</a> |
| Change data capture | Reading the changes of a source database as a stream of inserts, updates and deletes. | <a href="../chapters/ch05-ingestion.md#sec-cdc-in-practice">5.2</a> |
| Checkpoint | A consistent snapshot of a stream job’s state and positions, used to recover. | <a href="../chapters/ch08-stream-processing.md#sec_8_4_2">8.4.2</a> |
| Chunk | A passage of a document stored and retrieved as one unit for retrieval. | <a href="../chapters/ch21-building-ingestion-for-retrieval.md#sec_21_2_1">21.2.1</a> |
| Circuit breaker | A check that stops publication when data fails a critical rule. | <a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec_11_4_2">11.4.2</a> |
| Column lineage | Lineage that records which input columns produce each output column. | <a href="../chapters/ch14-metadata-lineage-and-catalog-engineering.md#sec-column-level-lineage">14.4</a> |
| Column-oriented layout | Storage that keeps the values of each column together. | <a href="../chapters/ch02-data-formats-serialization.md#sec_2_1_2">2.1.2</a> |
| Compaction (files) | Rewriting many small files into fewer large ones. | <a href="../chapters/ch10-building-on-open-table-formats.md#sec_10_2_2">10.2.2</a> |
| Compatibility rule | A rule that says which schema changes old readers or writers survive. | <a href="../chapters/ch02-data-formats-serialization.md#sec_2_5_2">2.5.2</a> |
| Conformed dimension | A dimension with the same keys and meaning in several fact tables. | <a href="../chapters/ch04-data-modeling-in-practice.md#sec_4_1_6">4.1.6</a> |
| Connection pool | A set of open database connections that a process reuses. | <a href="../chapters/ch03-working-with-databases-from-code.md#sec_3_1_2">3.1.2</a> |
| Consumer group | A set of consumers that share the partitions of a topic. | <a href="../chapters/ch08-stream-processing.md#sec_8_1_4">8.1.4</a> |
| Consumer-driven contract test | A test written from a consumer’s needs and run against the producer. | <a href="../chapters/ch12-data-contracts-in-code.md#sec_12_2_4">12.2.4</a> |
| Contextual header | Text added to a chunk that names the document and section it comes from. | <a href="../chapters/ch21-building-ingestion-for-retrieval.md#sec_21_2_3">21.2.3</a> |
| Copy-on-write | A table write strategy that rewrites whole files when rows change. | <a href="../chapters/ch10-building-on-open-table-formats.md#sec_10_1_4">10.1.4</a> |
| Crypto-agility | The ability to change cryptographic algorithms by configuration instead of rewriting code. | <a href="../chapters/ch17-encryption-and-secrets-in-data-code.md#sec_17_5_6">17.5.6</a> |
| Data contract | An agreement in code on schema, meaning, quality and service levels of a data set. | <a href="../chapters/ch12-data-contracts-in-code.md#sec-what-a-contract-holds">12.1</a> |
| Data drift | A change in the distribution of input data of a model. | <a href="../chapters/ch20-data-pipelines-for-machine-learning.md#sec_20_5_2">20.5.2</a> |
| Data interval | The period of data that one run of a pipeline processes. | <a href="../chapters/ch09-orchestration-and-workflows.md#sec_9_1_2">9.1.2</a> |
| Data product | A data set offered to consumers with an owner, contract, documentation and support. | <a href="../chapters/ch13-building-data-products.md#sec_13_1_1">13.1.1</a> |
| Data test | A check on the content of data at run time. | <a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec_11_1_4">11.1.4</a> |
| Data vault | A modeling method with hubs, links and satellites for integrating many sources. | <a href="../chapters/ch04-data-modeling-in-practice.md#sec-data-vault-built">4.3</a> |
| DataOps | Practices that bring version control, testing, delivery and observability to data work. | <a href="../chapters/ch01-data-engineering-foundations.md#sec_1_3_5">1.3.5</a> |
| Deletion vector | A file that marks deleted rows without rewriting the data file. | <a href="../chapters/ch10-building-on-open-table-formats.md#sec_10_1_2">10.1.2</a> |
| Directed acyclic graph | A graph of tasks with dependencies and no cycles. | <a href="../chapters/ch09-orchestration-and-workflows.md#sec_9_1_1">9.1.1</a> |
| Durable execution | Execution that records each step so a workflow resumes after failure. | <a href="../chapters/ch09-orchestration-and-workflows.md#sec_9_2_4">9.2.4</a> |
| Dynamic masking | Masking applied when data is read, depending on who reads it. | <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec_16_2_1">16.2.1</a> |
| Dynamic secret | A credential created on request with a short life. | <a href="../chapters/ch17-encryption-and-secrets-in-data-code.md#sec_17_3_4">17.3.4</a> |
| Embedding | A vector that represents the meaning of text or another object. | <a href="../chapters/ch21-building-ingestion-for-retrieval.md#sec-embedding-at-scale">21.3</a> |
| Envelope encryption | Encrypting data with a data key that is itself encrypted with a key-encryption key. | <a href="../chapters/ch17-encryption-and-secrets-in-data-code.md#sec_17_2_3">17.2.3</a> |
| Event time | The time at which an event happened in the world. | <a href="../chapters/ch08-stream-processing.md#sec_8_3_1">8.3.1</a> |
| Expand and contract | Changing a schema in steps so old and new readers work throughout. | <a href="../chapters/ch03-working-with-databases-from-code.md#sec_3_4_2">3.4.2</a> |
| Expectation | A declared rule that data must meet. | <a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec-expectations-and-assertions">11.2</a> |
| Fact table | A table of measurements at a declared grain. | <a href="../chapters/ch04-data-modeling-in-practice.md#sec_4_1_1">4.1.1</a> |
| Feature | A value derived from data and used as input to a model. | <a href="../chapters/ch20-data-pipelines-for-machine-learning.md#sec_20_1_1">20.1.1</a> |
| Feature store | A system that computes, stores and serves features for training and inference. | <a href="../chapters/ch20-data-pipelines-for-machine-learning.md#sec_20_2_1">20.2.1</a> |
| Format-preserving encryption | Encryption whose output has the same form as the input. | <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec_16_3_1">16.3.1</a> |
| Freshness | How old the newest data is when a consumer reads it. | <a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec_11_2_5">11.2.5</a> |
| Full refresh | Rebuilding a model from all of its input. | <a href="../chapters/ch06-transformation-and-elt.md#sec_6_3_4">6.3.4</a> |
| Grain | What one row of a table represents. | <a href="../chapters/ch04-data-modeling-in-practice.md#sec_4_1_1">4.1.1</a> |
| Hybrid search | Search that combines keyword and similarity results. | <a href="../chapters/ch22-working-with-vector-and-search-stores.md#sec_22_2_3">22.2.3</a> |
| Idempotent load | A load that gives the same result however often it runs. | <a href="../chapters/ch05-ingestion.md#sec_5_5_1">5.5.1</a> |
| Incremental model | A model that processes only new or changed input. | <a href="../chapters/ch06-transformation-and-elt.md#sec-incremental-models">6.3</a> |
| Indexer (built-in) | A service feature that pulls documents from storage into a search index. | <a href="../chapters/ch21-building-ingestion-for-retrieval.md#sec_21_4_1">21.4.1</a> |
| Keyed hashing | Hashing with a secret key so values cannot be guessed by hashing candidates. | <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec_16_2_4">16.2.4</a> |
| Keyed state | State kept per key in a stream job. | <a href="../chapters/ch08-stream-processing.md#sec_8_4_1">8.4.1</a> |
| Lakehouse | A platform that stores tables in open formats on object storage and serves both analysis and processing. | <a href="../chapters/ch10-building-on-open-table-formats.md#sec_10_1_1">10.1.1</a> |
| Landing zone | Storage where data arrives exactly as delivered. | <a href="../chapters/ch05-ingestion.md#sec_5_4_1">5.4.1</a> |
| Late event | An event that arrives after its window was computed. | <a href="../chapters/ch08-stream-processing.md#sec_8_3_4">8.3.4</a> |
| Lazy evaluation | Building a plan of operations and running it only when a result is needed. | <a href="../chapters/ch07-distributed-processing-spark-hadoop.md#sec_7_1_5">7.1.5</a> |
| Lineage | The record of which data and jobs produce which data. | <a href="../chapters/ch14-metadata-lineage-and-catalog-engineering.md#sec-open-lineage-standards">14.1</a> |
| Lookback window | The period before the watermark that an incremental run reprocesses. | <a href="../chapters/ch06-transformation-and-elt.md#sec_6_3_2">6.3.2</a> |
| Manifest | A file that lists the files of a delivery with sizes and checksums. | <a href="../chapters/ch05-ingestion.md#sec_5_3_2">5.3.2</a> |
| Materialization | The form in which a model is stored: view, table, incremental table. | <a href="../chapters/ch06-transformation-and-elt.md#sec_6_2_3">6.2.3</a> |
| Merge-on-read | A table write strategy that writes changes separately and merges them when read. | <a href="../chapters/ch10-building-on-open-table-formats.md#sec_10_1_4">10.1.4</a> |
| Micro-batch | Processing a stream in small batches at short intervals. | <a href="../chapters/ch01-data-engineering-foundations.md#sec_1_2_2">1.2.2</a> |
| Migration (schema) | A versioned script that changes a database schema. | <a href="../chapters/ch03-working-with-databases-from-code.md#sec_3_4_1">3.4.1</a> |
| Object-relational mapper | A library that maps rows to objects in code. | <a href="../chapters/ch03-working-with-databases-from-code.md#sec_3_3_3">3.3.3</a> |
| Offset | The position of a record in a partition of a topic. | <a href="../chapters/ch08-stream-processing.md#sec_8_1_4">8.1.4</a> |
| Open table format | A specification that turns files in object storage into tables with commits. | <a href="../chapters/ch10-building-on-open-table-formats.md#sec_10_1_1">10.1.1</a> |
| Orphan file | A file in table storage that no snapshot references. | <a href="../chapters/ch10-building-on-open-table-formats.md#sec_10_2_4">10.2.4</a> |
| Outbox | A table written in the same transaction as business data and published as events. | <a href="../chapters/ch05-ingestion.md#sec_5_2_6">5.2.6</a> |
| Partition | An ordered log that holds part of a topic. | <a href="../chapters/ch08-stream-processing.md#sec_8_1_2">8.1.2</a> |
| Partition (table) | A subset of a table’s files grouped by the value of a column. | <a href="../chapters/ch07-distributed-processing-spark-hadoop.md#sec_7_3_6">7.3.6</a> |
| Partition evolution | Changing how a table is partitioned without rewriting old data. | <a href="../chapters/ch10-building-on-open-table-formats.md#sec_10_4_4">10.4.4</a> |
| Point-in-time correctness | Using only data known at the time of each training example. | <a href="../chapters/ch20-data-pipelines-for-machine-learning.md#sec_20_1_5">20.1.5</a> |
| Port | The way consumers read from or producers write to a data product. | <a href="../chapters/ch13-building-data-products.md#sec-ports-and-interfaces">13.2</a> |
| Predicate pushdown | Skipping files or row groups whose statistics exclude a filter. | <a href="../chapters/ch02-data-formats-serialization.md#sec_2_2_3">2.2.3</a> |
| Quantization | Storing vectors with fewer bits to save memory, at some cost in recall. | <a href="../chapters/ch22-working-with-vector-and-search-stores.md#sec_22_5_2">22.5.2</a> |
| Quarantine | Holding records that fail checks apart from published data. | <a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec_11_4_1">11.4.1</a> |
| Recall at k | The share of relevant passages for a question that appear in the top k results. | <a href="../chapters/ch22-working-with-vector-and-search-stores.md#sec_22_4_2">22.4.2</a> |
| Reconciliation | Comparing a source and a target to detect missing, extra or different records. | <a href="../chapters/ch05-ingestion.md#sec_5_5_5">5.5.5</a> |
| Reranking | Reordering retrieved results with a stronger model. | <a href="../chapters/ch22-working-with-vector-and-search-stores.md#sec_22_2_5">22.2.5</a> |
| Restore drill | A planned restore that proves backups work and measures recovery time. | <a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec-restore-drills">18.4</a> |
| Reverse ETL | Copying data from the platform into operational applications. | <a href="../chapters/ch15-serving-data.md#sec-reverse-etl">15.3</a> |
| Row group | A horizontal slice of a columnar file with its own statistics. | <a href="../chapters/ch02-data-formats-serialization.md#sec_2_2_1">2.2.1</a> |
| Salting | Adding a random part to a hot key to spread its rows over partitions. | <a href="../chapters/ch07-distributed-processing-spark-hadoop.md#sec_7_3_5">7.3.5</a> |
| Schema registry | A service that stores schemas and checks compatibility of new versions. | <a href="../chapters/ch02-data-formats-serialization.md#sec_2_5_3">2.5.3</a> |
| Security trimming | Filtering search results by what the reader may see. | <a href="../chapters/ch21-building-ingestion-for-retrieval.md#sec_21_5_4">21.5.4</a> |
| Semantic layer | Definitions of measures and dimensions in code that tools share. | <a href="../chapters/ch15-serving-data.md#sec-semantic-layers-metrics">15.4</a> |
| Sensor | A task that waits for a condition, such as the arrival of a file. | <a href="../chapters/ch09-orchestration-and-workflows.md#sec_9_3_2">9.3.2</a> |
| Shuffle | Moving data between workers so rows with the same key meet. | <a href="../chapters/ch07-distributed-processing-spark-hadoop.md#sec_7_3_2">7.3.2</a> |
| Skew | Uneven distribution of rows over partitions or keys. | <a href="../chapters/ch07-distributed-processing-spark-hadoop.md#sec_7_3_4">7.3.4</a> |
| Slowly changing dimension | A dimension that keeps or overwrites history of changing attributes. | <a href="../chapters/ch04-data-modeling-in-practice.md#sec-slowly-changing-dimensions">4.2</a> |
| Snapshot (table) | A version of a table recorded by a commit. | <a href="../chapters/ch10-building-on-open-table-formats.md#sec_10_3_1">10.3.1</a> |
| Snapshot expiry | Removing old snapshots and the files only they reference. | <a href="../chapters/ch10-building-on-open-table-formats.md#sec_10_2_3">10.2.3</a> |
| Speculative execution | Starting a copy of a slow task and using whichever finishes first. | <a href="../chapters/ch07-distributed-processing-spark-hadoop.md#sec_7_2_6">7.2.6</a> |
| Spill | Writing data to disk when it does not fit in memory. | <a href="../chapters/ch07-distributed-processing-spark-hadoop.md#sec_7_2_4">7.2.4</a> |
| Stage | A part of a distributed job between two shuffles. | <a href="../chapters/ch07-distributed-processing-spark-hadoop.md#sec_7_2_2">7.2.2</a> |
| Static masking | Masking applied when data is copied, so the copy never holds real values. | <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec_16_2_1">16.2.1</a> |
| Stream processing | Processing records continuously as they arrive. | <a href="../chapters/ch01-data-engineering-foundations.md#sec_1_2_3">1.2.3</a> |
| Surrogate key | A key generated by the platform instead of taken from a source. | <a href="../chapters/ch04-data-modeling-in-practice.md#sec_4_1_3">4.1.3</a> |
| Synthetic data | Generated data with the form and statistics of real data. | <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec_16_5_3">16.5.3</a> |
| Time travel | Reading a table as it was at an earlier snapshot. | <a href="../chapters/ch10-building-on-open-table-formats.md#sec_10_3_1">10.3.1</a> |
| Tokenization | Replacing a value with a token and keeping the mapping in a vault. | <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec_16_2_3">16.2.3</a> |
| Tombstone | A record that marks a deletion. | <a href="../chapters/ch05-ingestion.md#sec_5_2_4">5.2.4</a> |
| Training-serving skew | A difference between features at training and at inference. | <a href="../chapters/ch20-data-pipelines-for-machine-learning.md#sec_20_2_3">20.2.3</a> |
| Transaction time | The time at which the platform recorded a fact. | <a href="../chapters/ch04-data-modeling-in-practice.md#sec_4_2_5">4.2.5</a> |
| Untrusted content | Text in indexed documents that could mislead or instruct a model reading it. | <a href="../chapters/ch21-building-ingestion-for-retrieval.md#sec_21_1_7">21.1.7</a> |
| Valid time | The period during which a fact was true in the business. | <a href="../chapters/ch04-data-modeling-in-practice.md#sec_4_2_5">4.2.5</a> |
| Vector store | A store that indexes embeddings for similarity search, often with filters and keyword search. | <a href="../chapters/ch22-working-with-vector-and-search-stores.md#sec-writing-to-vector-stores">22.1</a> |
| Watermark (incremental) | The highest position already loaded by an incremental pipeline. | <a href="../chapters/ch06-transformation-and-elt.md#sec_6_3_2">6.3.2</a> |
| Watermark (stream) | An estimate that no earlier events are still to come. | <a href="../chapters/ch08-stream-processing.md#sec_8_3_3">8.3.3</a> |
| Wide table | A denormalized table that joins facts with their dimensions. | <a href="../chapters/ch04-data-modeling-in-practice.md#sec_4_4_1">4.4.1</a> |
| Window | A bounded group of events in a stream, by time or by count. | <a href="../chapters/ch08-stream-processing.md#sec_8_3_2">8.3.2</a> |
| Workload identity | An identity given to a running job instead of a stored secret. | <a href="../chapters/ch17-encryption-and-secrets-in-data-code.md#sec_17_3_3">17.3.3</a> |
| Write-audit-publish | Writing data hidden, checking it and then publishing it in one step. | <a href="../chapters/ch10-building-on-open-table-formats.md#sec_10_3_4">10.3.4</a> |
| Zero-copy clone | A copy of a table that shares its files until either side changes. | <a href="../chapters/ch19-dataops-delivery-observability-and-cost.md#sec_19_2_2">19.2.2</a> |



<!-- /library -->

<a id="sec_h_2"></a>

## H.2 Acronyms

<!-- library:glossary acronyms -->

<a id="tbl-h-2"></a>



Table H.2: Acronyms

| Acronym | Meaning | See |
|:---|:---|:---|
| ACID | Atomicity, consistency, isolation, durability | <a href="../chapters/ch10-building-on-open-table-formats.md#sec_10_1_1">10.1.1</a> |
| AQE | Adaptive query execution | <a href="../chapters/ch07-distributed-processing-spark-hadoop.md#sec_7_2_5">7.2.5</a> |
| BM25 | Best Matching 25, a keyword ranking function | <a href="../chapters/ch22-working-with-vector-and-search-stores.md#sec_22_2_2">22.2.2</a> |
| CDC | Change data capture | <a href="../chapters/ch05-ingestion.md#sec-cdc-in-practice">5.2</a> |
| CI | Continuous integration | <a href="../chapters/ch19-dataops-delivery-observability-and-cost.md#sec-ci-cd-for-data">19.1</a> |
| DAG | Directed acyclic graph | <a href="../chapters/ch09-orchestration-and-workflows.md#sec_9_1_1">9.1.1</a> |
| DEK | Data encryption key | <a href="../chapters/ch17-encryption-and-secrets-in-data-code.md#sec_17_2_1">17.2.1</a> |
| ELT | Extract, load, transform | <a href="../chapters/ch06-transformation-and-elt.md#sec_6_1_1">6.1.1</a> |
| ETL | Extract, transform, load | <a href="../chapters/ch06-transformation-and-elt.md#sec_6_1_1">6.1.1</a> |
| FPE | Format-preserving encryption | <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec-format-preserving-encryption">16.3</a> |
| HDFS | Hadoop Distributed File System | <a href="../chapters/ch07-distributed-processing-spark-hadoop.md#sec_7_1_2">7.1.2</a> |
| KEK | Key-encryption key | <a href="../chapters/ch17-encryption-and-secrets-in-data-code.md#sec_17_2_1">17.2.1</a> |
| ODCS | Open Data Contract Standard | <a href="../chapters/ch12-data-contracts-in-code.md#sec_12_5_1">12.5.1</a> |
| OLAP | Online analytical processing | <a href="../chapters/ch15-serving-data.md#sec-serving-layers">15.1</a> |
| ORM | Object-relational mapper | <a href="../chapters/ch03-working-with-databases-from-code.md#sec_3_3_3">3.3.3</a> |
| PITR | Point-in-time recovery | <a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec-point-in-time-recovery">18.3</a> |
| RAG | Retrieval-augmented generation | <a href="../chapters/ch21-building-ingestion-for-retrieval.md#sec-extracting-documents">21.1</a> |
| RPO | Recovery point objective | <a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec_18_4_4">18.4.4</a> |
| RTO | Recovery time objective | <a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec_18_4_4">18.4.4</a> |
| SCD | Slowly changing dimension | <a href="../chapters/ch04-data-modeling-in-practice.md#sec-slowly-changing-dimensions">4.2</a> |
| SLI | Service level indicator | <a href="../chapters/ch19-dataops-delivery-observability-and-cost.md#sec_19_3_3">19.3.3</a> |
| SLO | Service level objective | <a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec_11_5_3">11.5.3</a> |
| WAP | Write-audit-publish | <a href="../chapters/ch10-building-on-open-table-formats.md#sec_10_3_4">10.3.4</a> |
| YARN | Yet Another Resource Negotiator, the resource manager of Hadoop | <a href="../chapters/ch07-distributed-processing-spark-hadoop.md#sec_7_1_3">7.1.3</a> |



<!-- /library -->

---

← [Appendix G — Standards, Specifications and Frameworks](appendix-g-standards-and-specifications.md) · [Contents](../../README.md) · [Appendix I — Answers to the Review Questions](appendix-i-answers-to-the-review-questions.md) →
