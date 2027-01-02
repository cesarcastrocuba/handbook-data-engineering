← [Appendix A — Worked Engineering Cases on the Reference Scenario](appendix-a-worked-engineering-cases.md) · [Contents](../../README.md) · [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) →

<a id="sec_app_b"></a>

# Appendix B — Data Engineering Artifact Templates

The chapters ask for a number of short documents: inventories, sheets, contracts, runbooks and records. This appendix gives a template for each. Every template fits on one page. Fields that do not apply are deleted, not left empty. Templates live in the repository beside the code they describe, so that they are reviewed and versioned with it.

The templates are deliberately plain. A team may already have a tool for one of them, such as a catalog for data set sheets. It then maps the fields into that tool instead of keeping a second copy.

<a id="sec_b_1"></a>

## B.1 Source Inventory Entry

One entry per source that the platform ingests (<a href="../chapters/ch05-ingestion.md#sec-sources-connectors">Section 5.1</a>).

<a id="tbl-b-1"></a>



Table B.1: Source inventory entry

| Field | Content |
|:---|:---|
| Source | Name of the system and the objects read |
| Owner | Owning team and named contact in the source organization |
| Kind and method | Database, file, interface or stream; capture, query, push or pull |
| Frequency and volume | How often, how much, peak and average |
| Classification | Highest class of data held, as defined by governance |
| Fed data sets | Raw tables and downstream products that depend on it |
| Freshness agreed | Number and unit, such as 2 minutes or 06:00 daily |
| Access agreement | Link to the agreement or contract |
| Last review | Date and reviewer |



<a id="sec_b_2"></a>

## B.2 Access Agreement

One page agreed with the owner of each important source (<a href="../chapters/ch05-ingestion.md#sec_5_1_5">Section 5.1.5</a>).

<a id="tbl-b-2"></a>



Table B.2: Access agreement

| Field | Content |
|:---|:---|
| Parties | Source team and data team, with contacts for incidents |
| Interface | Method, identity used and objects permitted |
| Load limits | Connections, pools, time windows and rate limits |
| Change notice | Notice period for schema and behavior changes |
| Data classification | Classes involved, with rules from governance |
| Monitoring | What each side monitors and how alerts reach the other |
| Review | Date of next review |



<a id="sec_b_3"></a>

## B.3 Model Sheet

One sheet per fact, dimension or wide table (<a href="../chapters/ch04-data-modeling-in-practice.md#sec-data-modeling-in-practice">Chapter 4</a>).

<a id="tbl-b-3"></a>



Table B.3: Model sheet

| Field | Content |
|:---|:---|
| Name and layer | Model name, layer and domain |
| Grain | One sentence: what one row means |
| Keys | Surrogate key, natural key and how keys are generated |
| History | Attributes kept as type 2, overwritten as type 1, and any bitemporal columns |
| Measures | Each measure with its definition reference and additivity |
| Sources | Upstream models and sources |
| Tests | Grain, relationships, ranges and reconciliation totals |
| Owner | Owning team and person |
| Known limitations | Plain statements, such as “franchise stores report weekly” |



<a id="sec_b_4"></a>

## B.4 Pipeline Sheet

One sheet per pipeline or orchestration graph (Chapters <a href="../chapters/ch05-ingestion.md#sec-ingestion">5</a>, <a href="../chapters/ch06-transformation-and-elt.md#sec-transformation-and-elt">6</a> and <a href="../chapters/ch09-orchestration-and-workflows.md#sec-orchestration-and-workflows">9</a>).

<a id="tbl-b-4"></a>



Table B.4: Pipeline sheet

| Field | Content |
|:---|:---|
| Purpose | What the pipeline produces and for whom |
| Trigger | Schedule, data dependency or event, with deadline check |
| Data interval | The period each run processes and its time zone |
| Idempotency | How a rerun replaces output: partitions, merge keys, staging and swap |
| Lateness and lookback | Measured lateness per input and the chosen lookback |
| Protection of sources | Pools, concurrency limits and agreed windows |
| Retries and timeouts | Classes of failure retried, backoff, limits |
| Service level | Deadline, target and consumers |
| Backfill procedure | How to rerun a range, with default concurrency |
| Owner and on-call | Team, person and escalation |



<a id="sec_b_5"></a>

## B.5 Data Contract

One contract per published data set or stream with consumers outside the producing team (<a href="../chapters/ch12-data-contracts-in-code.md#sec-data-contracts-in-code">Chapter 12</a>).

<a id="tbl-b-5"></a>



Table B.5: Data contract

| Field | Content |
|:---|:---|
| Identity and version | Name, version and status |
| Producer and owner | Team and accountable person |
| Schema | Fields, types, nullability and keys |
| Semantics | Meaning of each field and each measure, with glossary references |
| Quality rules | Rules with thresholds and severity |
| Service levels | Freshness, completeness and availability |
| Classification and use | Data classes and permitted uses |
| Change policy | Compatible changes, notice for breaking changes, overlap period |
| Consumers | Registered consumers and contacts |
| Support | Channel and hours |



<a id="sec_b_6"></a>

## B.6 Data Product Sheet

One sheet per data product (<a href="../chapters/ch13-building-data-products.md#sec-building-data-products">Chapter 13</a>).

<a id="tbl-b-6"></a>



Table B.6: Data product sheet

| Field          | Content                                               |
|:---------------|:------------------------------------------------------|
| Product        | Name, domain and one-sentence purpose                 |
| Owner          | Product owner and engineering owner                   |
| Ports          | Output interfaces: tables, interfaces, streams, files |
| Contracts      | Link to each contract and version                     |
| Service levels | Targets and measured attainment                       |
| Documentation  | Link to documentation and example queries             |
| Lineage        | Inputs and main downstream consumers                  |
| Metrics        | Usage, consumers, incidents, cost                     |
| Lifecycle      | Launch date, review date, retirement criteria         |



<a id="sec_b_7"></a>

## B.7 Quality Rule

One entry per rule that protects a critical data set (<a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering">Chapter 11</a>).

<a id="tbl-b-7"></a>



Table B.7: Quality rule

| Field | Content |
|:---|:---|
| Rule | Plain statement, such as “less than 2 % of prices move by more than 30 % in one run” |
| Data set and column | Where the rule applies |
| Kind | Schema, validity, uniqueness, completeness, freshness, volume, distribution |
| Threshold and severity | Warn and fail levels |
| Action on failure | Quarantine, stop publication, alert, continue with flag |
| Owner | Who decides when the rule fails |
| Origin | The incident or requirement that created the rule |



<a id="sec_b_8"></a>

## B.8 Backfill Request

Filled before any backfill that touches an operational source or a published product (<a href="../chapters/ch09-orchestration-and-workflows.md#sec-dependencies-backfills">Section 9.3</a>).

<a id="tbl-b-8"></a>



Table B.8: Backfill request

| Field | Content |
|:---|:---|
| Graph and range | Pipeline and intervals to rerun |
| Reason | Fix, correction or new pipeline |
| Concurrency | Number of intervals at once, default two |
| Sources touched | Operational sources and their pools |
| Window | Start and end, outside business hours for operational sources |
| Consumers informed | Owners of downstream assets and the message sent |
| Verification | Comparison planned after the backfill |
| Requested and approved by | Names and dates |



<a id="sec_b_9"></a>

## B.9 Maintenance Policy for Tables

One policy per table class (<a href="../chapters/ch10-building-on-open-table-formats.md#sec-compaction-maintenance">Section 10.2</a>).

<a id="tbl-b-9"></a>



Table B.9: Maintenance policy for tables

| Field | Content |
|:---|:---|
| Class | Streaming, batch fact, dimension, archive or other |
| Compaction | Frequency, target file size and sort order |
| Snapshot retention | Days and minimum snapshots, with reference to the recovery promise |
| Orphan removal | Frequency and threshold, longer than the longest write |
| Metadata maintenance | Manifest or checkpoint rewrites |
| Monitoring | File counts, average size, planning time |
| Owner | Team responsible for the policy |



<a id="sec_b_10"></a>

## B.10 Restore Drill Record

One record per restore drill (<a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec-backup-restore-recovery-drills">Chapter 18</a>).

<a id="tbl-b-10"></a>



Table B.10: Restore drill record

| Field             | Content                                       |
|:------------------|:----------------------------------------------|
| Data set and tier | Data set restored and its recovery tier       |
| Objective         | Recovery point and recovery time promised     |
| Scenario          | What was assumed lost and why                 |
| Steps and timings | Each step with start and end time             |
| Result            | Point reached, time taken, data checks passed |
| Gaps found        | Keys, dependencies, retention, documentation  |
| Actions           | Owners and dates                              |
| Next drill        | Date                                          |



<a id="sec_b_11"></a>

## B.11 Pipeline Incident Record

One record per incident that affected consumers (<a href="../chapters/ch19-dataops-delivery-observability-and-cost.md#sec-dataops-delivery-observability-cost">Chapter 19</a>).

<a id="tbl-b-11"></a>



Table B.11: Pipeline incident record

| Field     | Content                                            |
|:----------|:---------------------------------------------------|
| Summary   | What consumers saw, from when to when              |
| Detection | How and by whom it was found                       |
| Cause     | Technical cause and contributing conditions        |
| Impact    | Data sets, reports, decisions and people affected  |
| Recovery  | Steps taken, reruns and corrections                |
| Lessons   | What changes in code, tests, monitoring or process |
| Follow-up | Actions with owners and dates                      |



<a id="sec_b_12"></a>

## B.12 Retrieval Index Sheet

One sheet per index built for retrieval (Chapters <a href="../chapters/ch21-building-ingestion-for-retrieval.md#sec-building-ingestion-retrieval">21</a> and <a href="../chapters/ch22-working-with-vector-and-search-stores.md#sec-vector-and-search-stores">22</a>).

<a id="tbl-b-12"></a>



Table B.12: Retrieval index sheet

| Field | Content |
|:---|:---|
| Index | Name, purpose and consuming assistant or search |
| Sources | Storage locations, drives and document types |
| Extraction and chunking | Methods, sizes, treatment of tables and headings |
| Embedding model | Name, version and dimension |
| Freshness | Target from source change to index, and measured value |
| Permissions | How source permissions are mapped and how often synchronized |
| Deletion | Time from source deletion to index deletion |
| Evaluation | Test set, recall measures and last result |
| Owner | Team and person |



<a id="sec_b_13"></a>

## B.13 Decision Record

One record per significant decision about a pipeline, model or platform (<a href="../chapters/ch06-transformation-and-elt.md#sec_6_5_4">Section 6.5.4</a>).

<a id="tbl-b-13"></a>



Table B.13: Decision record

| Field | Content |
|:---|:---|
| Title and date | Short name of the decision |
| Context | The problem and its constraints |
| Options | Options considered, with their consequences, from <a href="appendix-f-decision-catalog.md#sec_app_f">Appendix F</a> where relevant |
| Decision | The choice and the reasons |
| Consequences | What becomes easier and harder |
| Review trigger | The event or date that would reopen it |



<a id="sec_b_14"></a>

## B.14 Retirement Plan

One plan per pipeline, table, tool or cluster to be retired (Sections <a href="../chapters/ch07-distributed-processing-spark-hadoop.md#sec-hadoop-workloads-today">7.5</a> and <a href="../chapters/ch23-evolving-data-platforms.md#sec-retiring-legacy-etl">23.2</a>).

<a id="tbl-b-14"></a>



Table B.14: Retirement plan

| Field | Content |
|:---|:---|
| Asset | What is retired |
| Consumers | Found from lineage, logs and statistics over at least 30 days and over the asset’s full schedule, such as a yearly run, confirmed with the business |
| Replacement | Where each consumer moves |
| Parallel run | Comparison criteria and end date |
| Data | Archived, migrated or deleted, with evidence |
| Switch-off date | Announced date and notice given |
| Evidence of completion | Logs showing no use, deletion records, updated inventory |



<a id="sec_b_15"></a>

## B.15 A Completed Example

The pipeline sheet of the retailer’s daily sales by store, after <a href="../chapters/ch09-orchestration-and-workflows.md#sec-orchestration-and-workflows">Chapter 9</a>’s migration.

<a id="tbl-b-15"></a>



Table B.15: Completed pipeline sheet for daily sales by store

| Field | Content |
|:---|:---|
| Purpose | Daily sales per store and product for store managers and merchandising |
| Trigger | Data dependency on the cleaned sales table for the day; deadline check at 05:30 |
| Data interval | One business day in the store’s local time zone |
| Idempotency | Replaces the day’s partition; staging and swap |
| Lateness and lookback | 99.97 % of lines within three days; lookback three days; correction path beyond |
| Protection of sources | Reads only lakehouse tables; no operational sources |
| Retries and timeouts | Two retries with backoff and jitter for transient errors; timeout 45 minutes |
| Service level | Ready by 06:00 on 99 % of days |
| Backfill procedure | Default concurrency two; consumers informed in the sales channel |
| Owner and on-call | Commerce data team; weekly on-call rotation |

---

← [Appendix A — Worked Engineering Cases on the Reference Scenario](appendix-a-worked-engineering-cases.md) · [Contents](../../README.md) · [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) →
