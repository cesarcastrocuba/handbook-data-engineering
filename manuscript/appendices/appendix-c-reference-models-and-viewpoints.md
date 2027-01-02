← [Appendix B — Data Engineering Artifact Templates](appendix-b-artifact-templates.md) · [Contents](../../README.md) · [Appendix D — Data Engineering Review Checklist](appendix-d-review-checklist.md) →

<a id="sec_app_c"></a>

# Appendix C — Reference Models and Viewpoints

This appendix gathers the models that the chapters use repeatedly. Each is short enough to draw on a whiteboard. Together they give a team a shared vocabulary for designing and reviewing pipelines and data products.

<a id="sec_c_1"></a>

## C.1 The Lifecycle and Its Undercurrents

The lifecycle of <a href="../chapters/ch01-data-engineering-foundations.md#sec-data-engineering-foundations">Chapter 1</a> has four stages with storage under all of them. Five concerns run under every stage.

<a id="tbl-c-1"></a>



Table C.1: Stages of the lifecycle

| Stage | Question | Main chapters |
|:---|:---|:---|
| Generation | Who produces the data, and how does it change? | 3, 5 |
| Ingestion | How does data enter the platform unchanged and traceable? | 5, 8 |
| Transformation | How do business rules become tested code? | 4, 6, 7 |
| Serving | How do consumers receive data with promises? | 13, 15, 20–22 |
| Storage | How is data laid out, kept and expired? | 2, 10, 18 |



<a id="tbl-c-2"></a>



Table C.2: Undercurrents of the lifecycle

| Undercurrent | Question | Main chapters |
|:---|:---|:---|
| Security and privacy | Who may see what, and how is it protected? | 16, 17 |
| Quality and contracts | What is promised, and how is it proven? | 11, 12 |
| Orchestration | When does each step run, and how does it recover? | 9 |
| Metadata and lineage | Where does data come from and go? | 14 |
| DataOps | How do changes reach production safely? | 19 |



<a id="sec_c_2"></a>

## C.2 Layers from Landing to Products

<a id="tbl-c-3"></a>



Table C.3: Layers of a data platform

| Layer | Content | Rules | Typical readers |
|:---|:---|:---|:---|
| Landing | Files and batches as received | Immutable, restricted, retention by policy | Ingestion, operators |
| Raw | Typed records with ingestion metadata | Append only, no business rules | Data engineers |
| Cleaned | Deduplicated, conformed, tested | Contracts with producers | Engineers, some analysts |
| Modeled | Facts, dimensions, wide tables | Tests on grain, history and totals | Analysts, tools |
| Products and serving | Published data sets, interfaces, indexes | Contracts with consumers, service levels | Consumers inside and outside the domain |



The names of the layers vary between organizations. The rules for each layer matter more than the names. A model reads only from the same or earlier layers, never from a later one.

<a id="sec_c_3"></a>

## C.3 Five Clocks of Data

Data carries several times. Confusing them causes most errors with late data, history and reproducibility.

<a id="tbl-c-4"></a>



Table C.4: Five clocks of data

| Clock | Meaning | Used for | Chapters |
|:---|:---|:---|:---|
| Event time | When it happened in the world | Business results, windows | <a href="../chapters/ch04-data-modeling-in-practice.md#sec-data-modeling-in-practice">4</a>, <a href="../chapters/ch08-stream-processing.md#sec-stream-processing">8</a> |
| Arrival time | When the platform received it | Partitioning raw data, reprocessing | <a href="../chapters/ch05-ingestion.md#sec-ingestion">5</a> |
| Processing time | When a job processed it | Operational metrics only | <a href="../chapters/ch08-stream-processing.md#sec-stream-processing">8</a> |
| Valid time | When a fact was true in the business | History, prices, contracts | <a href="../chapters/ch04-data-modeling-in-practice.md#sec-data-modeling-in-practice">4</a> |
| Transaction time | When the platform recorded it | Audit, reproducing past reports, time travel | <a href="../chapters/ch04-data-modeling-in-practice.md#sec-data-modeling-in-practice">4</a>, <a href="../chapters/ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">10</a> |



<a id="sec_c_4"></a>

## C.4 Anatomy of a Dependable Pipeline

A pipeline that others can rely on has the same eight properties, whatever its engine.

<div class="rc2-list-group">

1.  **Declared input and output.** Each run names the data it reads and writes (<a href="../chapters/ch09-orchestration-and-workflows.md#sec-directed-graphs-schedulers">Section 9.1</a>).
2.  **Interval as a parameter.** Each run processes a named period, never “now” (<a href="../chapters/ch09-orchestration-and-workflows.md#sec_9_1_2">Section 9.1.2</a>).
3.  **Idempotent writes.** Reruns replace output rather than add to it (<a href="../chapters/ch05-ingestion.md#sec-idempotency-reprocessing">Section 5.5</a>).
4.  **Measured lateness.** The lookback covers how late every input really arrives (<a href="../chapters/ch06-transformation-and-elt.md#sec-incremental-models">Section 6.3</a>).
5.  **Checks before publication.** Tests run before readers see new data (Sections <a href="../chapters/ch10-building-on-open-table-formats.md#sec-time-travel-rollback">10.3</a> and <a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec-quarantine-and-circuit-breakers">11.4</a>).
6.  **Protection of sources.** Pools and limits cap what any run takes from shared systems (<a href="../chapters/ch09-orchestration-and-workflows.md#sec-dependencies-backfills">Section 9.3</a>).
7.  **Observability.** Freshness, volume, failures and cost are monitored (<a href="../chapters/ch19-dataops-delivery-observability-and-cost.md#sec-dataops-delivery-observability-cost">Chapter 19</a>).
8.  **Ownership.** A team and a person answer for it (<a href="../chapters/ch01-data-engineering-foundations.md#sec-roles-team-topologies">Section 1.4</a>).

</div>

<a id="sec_c_5"></a>

## C.5 Quality Dimensions and Where They Are Checked

<a id="tbl-c-5"></a>



Table C.5: Quality dimensions

| Dimension | Example rule | Typical place of the check | Chapter |
|:---|:---|:---|:---|
| Completeness | Every store sent its sales for the day | Ingestion, reconciliation | <a href="../chapters/ch05-ingestion.md#sec-ingestion">5</a>, <a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering">11</a> |
| Validity | Amounts are decimals within a range | Raw to cleaned | <a href="../chapters/ch02-data-formats-serialization.md#sec-data-formats-serialization">2</a>, <a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering">11</a> |
| Uniqueness | One row per sales line | Every model | <a href="../chapters/ch04-data-modeling-in-practice.md#sec-data-modeling-in-practice">4</a>, <a href="../chapters/ch06-transformation-and-elt.md#sec-transformation-and-elt">6</a> |
| Consistency | Facts find their dimension rows | Modeled layer | <a href="../chapters/ch04-data-modeling-in-practice.md#sec-data-modeling-in-practice">4</a>, <a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering">11</a> |
| Accuracy | Totals match the general ledger | Reconciliation with owners | <a href="../chapters/ch06-transformation-and-elt.md#sec-transformation-and-elt">6</a>, <a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering">11</a> |
| Freshness | Stock is at most 60 seconds old | Serving and monitoring | <a href="../chapters/ch08-stream-processing.md#sec-stream-processing">8</a>, <a href="../chapters/ch19-dataops-delivery-observability-and-cost.md#sec-dataops-delivery-observability-cost">19</a> |



<a id="sec_c_6"></a>

## C.6 Anatomy of a Data Product

<a id="tbl-c-6"></a>



Table C.6: Elements of a data product

| Element | Content | Chapter |
|:---|:---|:---|
| Owner | Accountable product owner in a domain and an engineering owner | <a href="../chapters/ch13-building-data-products.md#sec-building-data-products">13</a> |
| Ports | Tables, interfaces, streams or files through which consumers read | <a href="../chapters/ch13-building-data-products.md#sec-building-data-products">13</a>, <a href="../chapters/ch15-serving-data.md#sec-serving-data">15</a> |
| Contract | Schema, semantics, quality rules, service levels and change policy | <a href="../chapters/ch12-data-contracts-in-code.md#sec-data-contracts-in-code">12</a> |
| Documentation | Purpose, grain, definitions, limitations and examples | <a href="../chapters/ch06-transformation-and-elt.md#sec-transformation-and-elt">6</a>, <a href="../chapters/ch13-building-data-products.md#sec-building-data-products">13</a> |
| Lineage and metadata | Inputs, consumers and technical metadata | <a href="../chapters/ch14-metadata-lineage-and-catalog-engineering.md#sec-metadata-lineage-catalog-engineering">14</a> |
| Controls | Classification, access, masking and retention | <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">16</a>, <a href="../chapters/ch17-encryption-and-secrets-in-data-code.md#sec-encryption-secrets-data-code">17</a> |
| Metrics | Usage, attainment of service levels, incidents and cost | <a href="../chapters/ch13-building-data-products.md#sec-building-data-products">13</a>, <a href="../chapters/ch19-dataops-delivery-observability-and-cost.md#sec-dataops-delivery-observability-cost">19</a> |



<a id="sec_c_7"></a>

## C.7 Protection in Pipelines

The *Data Governance Handbook* sets classes and rules. The *Data Architecture Handbook* designs the controls in stores and platforms. This book implements them in pipelines.

<a id="tbl-c-7"></a>



Table C.7: Protection in pipelines

| Concern | Rule comes from | Implemented in pipelines by | Chapter |
|:---|:---|:---|:---|
| Who may see data | Classification and access policy | Identities per pipeline, catalog grants, masks | <a href="../chapters/ch03-working-with-databases-from-code.md#sec-working-with-databases-from-code">3</a>, <a href="../chapters/ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">10</a>, <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">16</a> |
| Personal data | Privacy rules | Detection, masking, tokenization, test data without personal data | <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">16</a> |
| Encryption | Encryption standard and key ownership (12) | Key hierarchy and key services (17) | Envelope encryption and rotation in code (<a href="../chapters/ch17-encryption-and-secrets-in-data-code.md#sec-encryption-secrets-data-code">17</a>) |
| Secrets | Security standards | Secrets services, short-lived credentials | <a href="../chapters/ch17-encryption-and-secrets-in-data-code.md#sec-encryption-secrets-data-code">17</a> |
| Deletion | Retention and erasure rules | Deletion in pipelines, expiry, crypto-shredding where designed | <a href="../chapters/ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">10</a>, <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">16</a> |
| Recovery | Recovery objectives and tiers per data set (17) | Backup, replication and recovery designs (18) | Backups as code and restore drills (<a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec-backup-restore-recovery-drills">18</a>) |



<a id="sec_c_8"></a>

## C.8 Classes of Failure

The failures of the worked examples fall into recurring classes. <a href="appendix-a-worked-engineering-cases.md#sec_a_7">Appendix A.7</a> groups the cases of this book by these classes. Silent incompleteness and duplication, the most common symptoms, appear inside several of them.

<a id="tbl-c-8"></a>



Table C.8: Classes of failure

| Class | Typical signal | First defense |
|:---|:---|:---|
| Unknown consumer | A change breaks someone not on the list | Lineage, access statistics, notice periods |
| Protection lost | A setting reset, a limit or retention shortened | Settings in code with tests that fail when they disappear |
| Wrong time | Results shift between periods, late data vanishes | Event time, explicit time semantics, measured lateness |
| Meaning changed under a stable schema | Totals drift while every schema check passes | Semantics in contracts, metrics defined once |
| Copy or path not covered | One copy, instance or job outside the process | Reconciliation across every copy and instance |
| Unowned or untested shared thing | Nobody can approve a fix, an edge case fails | Owners, tests with edge cases, pools |



<a id="sec_c_9"></a>

## C.9 Seams Between the Books of the Data Trilogy

<a id="tbl-c-9"></a>



Table C.9: Seams between the books of the data trilogy (chapter numbers of each book in brackets)

| Subject | *Data Governance Handbook* decides | *Data Architecture Handbook* designs | This book builds |
|:---|:---|:---|:---|
| Retention | Retention classes and legal holds (16) | Storage tiers and lifecycle rules (4) | Expiry jobs, legal holds in code, snapshot retention, deletion proofs (10, 16) |
| Classification | Classes and their rules (6, 11) | Controls in stores and platforms (16) | Detection, masking and tokenization in pipelines (16) |
| Encryption | Encryption standard and key ownership (12) | Key hierarchy and key services (17) | Envelope encryption and rotation in code (17) |
| Recovery | Recovery objectives and tiers per data set (17) | Backup, replication and recovery designs (18) | Backups as code and restore drills (18) |
| Quality | Critical data sets, owners, thresholds (3, 7) | Platforms for quality and observability (22) | Tests, contracts and circuit breakers (11, 12) |
| Metadata | Glossary, catalog policy (5) | Catalog platform and lineage design (22) | Emission of metadata and lineage from pipelines (14) |
| Data products | Ownership and approval (3) | Platform and ports (15) | Building, packaging and operating products (13) |
| Data for AI | Rules for use of data in AI (19) | Retrieval and feature architectures (20, 21) | Ingestion, chunking, embedding, indexing, features (20 to 22) |



The other trilogies meet this book at further seams. The *Software Architecture Handbook* ([Chapter 10](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch10-data-design.md#sec-data-design)) treats data inside one system. The *Security Architecture Handbook* ([Chapter 14](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch14-data-security-architecture.md#sec-data-security-architecture)) treats data security architecture. The *AI Systems Architecture Handbook* ([Chapter 6](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch06-retrieval-and-knowledge-architecture.md#sec-retrieval-knowledge)) treats retrieval architecture. Each chapter names the book and the chapter or section it continues.

<a id="sec_c_10"></a>

## C.10 Viewpoints

<a id="tbl-c-10"></a>



Table C.10: Viewpoints for data engineering

| Viewpoint | Concern | Model or artifact | Audience |
|:---|:---|:---|:---|
| Lifecycle | Where each pipeline sits from source to consumer | Lifecycle diagram (<a href="#sec_c_1">C.1</a>) | Team, new members |
| Flow | Which data moves where, how often | Lineage graph | Engineers, owners |
| Model | What rows mean and how history is kept | Model sheets (<a href="appendix-b-artifact-templates.md#sec_b_3">B.3</a>) | Analysts, engineers |
| Contract | What is promised to consumers | Contracts (<a href="appendix-b-artifact-templates.md#sec_b_5">B.5</a>) | Producers, consumers |
| Operation | When pipelines run and how they recover | Pipeline sheets (<a href="appendix-b-artifact-templates.md#sec_b_4">B.4</a>), service levels | On-call, consumers |
| Protection | How data is protected and deleted | Protection table (<a href="#sec_c_7">C.7</a>) | Security, privacy, audit |
| Recovery | Recovery objectives and tiers per data set (17) | Backup, replication and recovery designs (18) | Backups as code and restore drills (18) |
| Cost | What pipelines and tables cost | Cost reports by owner | Leads, finance |

---

← [Appendix B — Data Engineering Artifact Templates](appendix-b-artifact-templates.md) · [Contents](../../README.md) · [Appendix D — Data Engineering Review Checklist](appendix-d-review-checklist.md) →
