# Outline — *Data Engineering Handbook*

| Field | Value |
| --- | --- |
| Status | **Proposed** — Gate 2 |
| Version | 0.1 |
| Date | 2026-12-26 |
| Depends on | [Editorial brief](brief.md) approval (Gate 1) |
| Profile | `standard` `1.2.0` |

Every chapter opens with *When to Use This Chapter* and *Key Takeaway*. It ends with a *Worked Example*, a
*Chapter Review* (key takeaways and review questions) and *Further Reading*; the last two are not repeated
below. EA, SA and SW are the *Enterprise*, *Solutions* and *Software Architecture Handbooks*; SEC, SSD and
DIR the *Security Architecture*, *Secure Software Delivery* and *Detection and Incident Response Handbooks*;
AIG, AIS and AIE the three AI books; DG and DA the other two data books. A ⚠ marks a topic with a
counterpart in a published book: this book treats it in more depth and links to it.

Sources are gathered per chapter. Each one is opened and checked before a chapter cites it, and a source
that cannot be confirmed is dropped.

## Front matter

- **Document Control**
- **Introduction**: purpose, scope, the four trilogies, audience, how to use this handbook, conventions, reference scenario
- **The Data Engineer's Role**: responsibilities, work with other roles, competencies and career paths, anti-patterns

## Part I — Foundations

*What does a data engineer build, with which formats and from which code?*

### Chapter 1 — Data Engineering Foundations ⚠ SW 10

1.1 The Data Engineering Lifecycle · 1.2 Batch, Micro-Batch and Streaming · 1.3 Undercurrents: Security,
Quality and Orchestration · 1.4 Roles and Team Topologies · 1.5 The Data Engineer's Toolbox · 1.6 Worked
Example — The Data Team of the Retailer

### Chapter 2 — Data Formats and Serialization ⚠ SW 10

2.1 Row and Columnar Formats · 2.2 Parquet and ORC · 2.3 Avro, Protobuf and JSON · 2.4 Compression and
Encoding · 2.5 Schemas and Registries · 2.6 Worked Example — Shrinking the Sales Files

### Chapter 3 — Working with Databases from Code ⚠ SW 10.2

3.1 Connections and Pools · 3.2 SQL Well Written · 3.3 Mappers and Query Builders · 3.4 Schema Migrations ·
3.5 Bulk Loading and Extraction · 3.6 Worked Example — A Migration without Downtime

### Chapter 4 — Data Modeling in Practice ⚠ SW 10

4.1 Dimensional Models Built · 4.2 Slowly Changing Dimensions · 4.3 Data Vault Built · 4.4 Wide Tables and
One Big Table · 4.5 Models for Documents and Key-Value Stores · 4.6 Worked Example — Building the Sales Star

## Part II — Building Pipelines

*How does data get in, change shape and move on time?*

### Chapter 5 — Ingestion ⚠ SW 14

5.1 Sources and Connectors · 5.2 Change Data Capture in Practice · 5.3 Files and APIs · 5.4 Landing Zones
and Raw Storage · 5.5 Idempotency and Reprocessing · 5.6 Worked Example — Ingesting Two Hundred Sources

### Chapter 6 — Transformation and ELT ⚠ SW 10.7

6.1 SQL-Based Transformation · 6.2 Transformation Frameworks · 6.3 Incremental Models · 6.4 Testing
Transformations · 6.5 Documentation as Code · 6.6 Worked Example — Rebuilding the Margin Model

### Chapter 7 — Distributed Processing with Spark and Hadoop ⚠ SA 9.2.6

7.1 From MapReduce to Spark · 7.2 The Spark Execution Model · 7.3 Partitions, Shuffles and Skew · 7.4 Tuning
and Cost · 7.5 Hadoop Workloads Today · 7.6 Worked Example — A Job that Took Nine Hours

### Chapter 8 — Stream Processing ⚠ SW 14

8.1 Streams and Topics · 8.2 Stream Processing Engines · 8.3 Windows, Time and Watermarks · 8.4 Exactly Once
and State · 8.5 Streaming into Tables · 8.6 Worked Example — Live Stock from Store Sales

### Chapter 9 — Orchestration and Workflows ⚠ SW 15

9.1 Directed Graphs and Schedulers · 9.2 Orchestration Tools · 9.3 Dependencies and Backfills · 9.4 Failure
Handling and Retries · 9.5 Event-Driven Pipelines · 9.6 Worked Example — Untangling the Night Batch

### Chapter 10 — Building on Open Table Formats ⚠ SA 9.2.6

10.1 Tables in Iceberg, Delta Lake and Hudi · 10.2 Compaction and Maintenance · 10.3 Time Travel and
Rollback · 10.4 Schema and Partition Evolution · 10.5 Catalog Integration · 10.6 Worked Example — Moving
Sales History to Open Tables

## Part III — Quality, Contracts and Products

*How do teams trust, agree on and reuse data?*

### Chapter 11 — Data Testing and Quality Engineering ⚠ SW 16

11.1 Tests in Pipelines · 11.2 Expectations and Assertions · 11.3 Anomaly Detection · 11.4 Quarantine and
Circuit Breakers · 11.5 Quality Reporting · 11.6 Worked Example — The Day Prices Doubled

### Chapter 12 — Data Contracts in Code ⚠ SA 9.3.3

12.1 What a Contract Holds · 12.2 Contracts in Continuous Integration · 12.3 Breaking Changes · 12.4 Duties
of Producers and Consumers · 12.5 Contract Tooling · 12.6 Worked Example — A Contract for Store Sales

### Chapter 13 — Building Data Products ⚠ EA 10.3.3

13.1 Product Thinking for Data · 13.2 Ports and Interfaces · 13.3 Packaging and Deployment · 13.4
Documentation and Discoverability · 13.5 Product Metrics · 13.6 Worked Example — Shipping the
Available-Stock Product

### Chapter 14 — Metadata, Lineage and Catalog Engineering ⚠ SA 9.3.5

14.1 Open Lineage Standards · 14.2 Emitting Metadata from Pipelines · 14.3 Catalog Integration · 14.4
Column-Level Lineage · 14.5 Lineage in Operations · 14.6 Worked Example — Finding Who Reads a Column

### Chapter 15 — Serving Data ⚠ SW 10.4

15.1 Serving Layers · 15.2 APIs over Data · 15.3 Reverse ETL · 15.4 Semantic Layers and Metrics in Code ·
15.5 Caching Results · 15.6 Worked Example — Metrics that Agree

## Part IV — Protection and Operation

*How is data protected, backed up and run in code?*

### Chapter 16 — Privacy Engineering in Pipelines ⚠ SEC 16

16.1 Detecting Personal Data · 16.2 Masking and Tokenization Implemented · 16.3 Format-Preserving Encryption
· 16.4 Deletion Requests in Pipelines · 16.5 Test Data without Personal Data · 16.6 Worked Example — Erasing
a Customer Everywhere

### Chapter 17 — Encryption and Secrets in Data Code ⚠ SEC 15

17.1 Encrypting Files and Columns · 17.2 Envelope Encryption with Key Services · 17.3 Secrets for Pipelines
· 17.4 Signing and Integrity · 17.5 Key Rotation in Practice · 17.6 Worked Example — Rotating the Lake's
Keys

### Chapter 18 — Backup, Restore and Recovery Drills ⚠ SEC 21

18.1 Backing Up Databases · 18.2 Backing Up Lakes and Object Stores · 18.3 Point-in-Time Recovery in
Practice · 18.4 Restore Drills · 18.5 Recovering Pipelines after an Incident · 18.6 Worked Example — The
Quarterly Restore Drill

### Chapter 19 — DataOps: Delivery, Observability and Cost ⚠ SSD 15

19.1 Continuous Integration and Delivery for Data · 19.2 Environments and Test Data · 19.3 Pipeline
Observability · 19.4 Incidents and On-Call · 19.5 Cost Control in Code · 19.6 Worked Example — From Weekly
Releases to Daily

## Part V — Data for AI and Evolution

*How do pipelines feed models and assistants, and how does the platform change?*

### Chapter 20 — Data Pipelines for Machine Learning ⚠ AIS 5

20.1 Feature Pipelines · 20.2 Feature Stores in Code · 20.3 Versioning Training Data · 20.4 Labelling and
Annotation · 20.5 Monitoring Model Data · 20.6 Worked Example — Features for the Fresh-Food Forecast

### Chapter 21 — Building Ingestion for Retrieval ⚠ AIS 6.1

21.1 Extracting Documents from Storage · 21.2 Chunking and Enrichment · 21.3 Embedding at Scale · 21.4
Indexers and Push Interfaces · 21.5 Fresh and Permissioned Indexes · 21.6 Worked Example — Feeding the Store
Procedures Index

### Chapter 22 — Working with Vector and Search Stores ⚠ AIS 6.2

22.1 Writing to Vector Stores · 22.2 Queries, Filters and Hybrid Search · 22.3 Re-Indexing and Embedding
Model Changes · 22.4 Testing Retrieval · 22.5 Performance and Cost · 22.6 Worked Example — Changing the
Embedding Model

### Chapter 23 — Evolving Data Platforms ⚠ SW 23

23.1 Migrating Pipelines · 23.2 Retiring Legacy ETL · 23.3 Agents in Data Engineering · 23.4 Growing the
Team · 23.5 Emerging Directions · 23.6 Worked Example — Retiring the Old ETL Tool

## Back matter and appendices

- Conclusions
- Appendix A — Worked Data Engineering Cases on the Reference Scenario, with the canonical facts
- Appendix B — Artifact Schemas: pipeline specification, data contract, data product descriptor, restore
  drill record, ingestion specification
- Appendix C — Reference Models and Viewpoints
- Appendix D — Data Engineering Review Checklist
- Appendix E — Pattern and Anti-Pattern Catalog
- Appendix F — Decision Catalog
- Appendix G — Standards, Frameworks and Regulations
- Appendix H — Glossary of Terms and Acronyms
- References
