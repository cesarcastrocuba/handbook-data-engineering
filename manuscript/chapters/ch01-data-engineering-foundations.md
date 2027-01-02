← [The Data Engineer’s Role](../front-matter/data-engineer-role.md) · [Contents](../../README.md) · [2. Data Formats and Serialization](ch02-data-formats-serialization.md) →

<a id="sec-data-engineering-foundations"></a>

# 1. Data Engineering Foundations

A sales file arrives at two in the morning. By eight, a buyer looks at a chart and orders forty pallets of strawberries. Between the file and the order lie a dozen programs, three stores, two teams and one assumption that nobody wrote down. Data engineering is the discipline that builds and runs that path. It is younger than software engineering and borrows most of its habits from it. It adds a difficulty that ordinary software does not have: the input changes without asking, and the output is trusted by people who never see the code. This chapter describes the lifecycle that every pipeline follows and the three rhythms of processing. It then covers the concerns under every stage, the roles that share the work and the daily tools. It closes with the retailer’s data team, which reorganized itself in one year and learned what a pipeline without an owner costs.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - You build, review or lead work that moves data between systems.
> - Your team argues about batch against streaming without agreeing on the question.
> - Nobody can say who answers for a data set once it has left its source.
> - A new colleague asks what a data engineer does, and the answers differ.
> - Tools have multiplied faster than the habits that hold them together.

> [!TIP]
>
> ### Key Takeaway
>
> Data engineering turns data that others produce into data that others can trust. The code is the smaller part. The larger part is the agreements, tests and operation that make the result dependable every day.

<a id="sec-de-lifecycle"></a>

## 1.1 The Data Engineering Lifecycle

Every pipeline, however small, passes through the same stages. Naming them helps a team see what it has built and what it has forgotten (<a href="#fig-1-1">Figure 1.1</a>).



<a id="fig-1-1"></a>

![The data engineering lifecycle from generation to serving, with storage under every stage and the reverse paths (dashed): quarantine and reprocessing](../../assets/diagrams/rendered/ch01-lifecycle.png)

*Figure 1.1: The data engineering lifecycle from generation to serving, with storage under every stage and the reverse paths (dashed): quarantine and reprocessing*



<a id="sec_1_1_1"></a>

### 1.1.1 Generation

**Definition.** Generation is the creation of data in a source system that the data team does not own.

**Purpose.** The stage reminds engineers that the shape, timing and quality of data are decided before the pipeline begins.

**What it includes.** Operational databases of applications, event streams, files from partners, logs, sensors, software-as-a-service tools and documents. Each source has an owner, a change rhythm and a way of failing. A database may change a column type in a release. A partner may send a file twice. A sensor may report minus forty degrees when its battery dies. The data engineer documents for each source who owns it, how it is reached, how often it changes and how it signals errors.

**Why it is needed.** Most pipeline failures start in a source that changed. A team that treats sources as fixed will learn about every change from an angry consumer. A team that knows its sources asks to be told in advance, and it builds checks for the changes it cannot prevent.

<a id="sec_1_1_2"></a>

### 1.1.2 Ingestion

**Definition.** Ingestion is the movement of data from a source into storage that the data team controls.

**Purpose.** It separates the reliability of sources from the reliability of everything downstream.

**What it includes.** Full extracts and incremental extracts by a change column. Change data capture from database logs. Files received or collected, application programming interfaces and event subscriptions. <a href="ch05-ingestion.md#sec-ingestion">Chapter 5</a> treats each in detail. A good ingestion step keeps the raw data unchanged, records when and from where it came, and can be repeated without creating duplicates.

**Why it is needed.** Ingestion is where the outside world meets the platform. If it alters data on the way in, nobody can later tell whether an error came from the source or from the pipeline. Keeping raw data unchanged costs storage. It saves the days of argument that follow every disputed number.

<a id="sec_1_1_3"></a>

### 1.1.3 Transformation

**Definition.** Transformation is the work that turns raw data into data that answers questions.

**Purpose.** It applies the rules of the business to data that was shaped for the needs of an application.

**What it includes.** Cleaning, typing and standardizing values. Joining sources and resolving identities. Applying business rules such as “a sale is net of returns within 30 days”. Aggregating and modeling for analysis, as Chapters <a href="ch04-data-modeling-in-practice.md#sec-data-modeling-in-practice">4</a> and <a href="ch06-transformation-and-elt.md#sec-transformation-and-elt">6</a> describe. Transformations are code, and they deserve the same review, tests and version control as application code.

**Why it is needed.** The business rules live here, often nowhere else. When a rule is buried in a query that only one person understands, the company depends on that person’s memory. Written as tested code with a name and an owner, the rule can be read, changed and trusted.

<a id="sec_1_1_4"></a>

### 1.1.4 Serving

**Definition.** Serving is the delivery of transformed data to the people and programs that use it.

**Purpose.** It turns stored data into decisions, reports, features and answers.

**What it includes.** Tables for analysts and reporting tools. Semantic layers with shared metric definitions. Interfaces for applications and exports to operational tools. Features for models and indexes for assistants. <a href="ch15-serving-data.md#sec-serving-data">Chapter 15</a> treats serving, and Part V treats serving to models and retrieval. Each consumer needs a promise about freshness, completeness and stability.

**Why it is needed.** A data set that nobody uses has no value, however well it was built. Serving also exposes every error to an audience. Teams that design serving last discover too late that the consumer needed the data an hour earlier or a grain finer.

<a id="sec_1_1_5"></a>

### 1.1.5 Storage across the Lifecycle

**Definition.** Storage is the set of places where data rests between and during the stages of the lifecycle.

**Purpose.** It makes each stage independent of the speed and availability of the others.

**What it includes.** Object storage holds raw and modeled files. Databases serve operational and serving needs. Streaming logs hold events in motion, and caches give fast reads. The choice of store and its resilience are set in the *Data Architecture Handbook*: [Chapter 3 (Choosing Data Stores)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch03-choosing-data-stores.md#sec-choosing-data-stores) and [Chapter 18 (Backup, Restore and Disaster Recovery)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery). The data engineer decides how data is laid out within it: formats, partitions, file sizes and retention of intermediate results.

**Why it is needed.** Storage is cheap per gigabyte and expensive in total. The retailer stores about 2.1 petabytes, and the bill was 1.9 million euros a year before a review, including replicas, backups and requests. Much of it came from intermediate files that no stage read again. Layout decisions made in code decide both the speed of queries and the size of that bill.

<a id="sec_1_1_6"></a>

### 1.1.6 Reverse Paths: Reprocessing and Quarantine

**Definition.** Reverse paths are the routes by which data goes back through the lifecycle, or is held aside, when something went wrong.

**Purpose.** They make recovery from bad inputs and bad code a planned operation rather than an improvisation.

**What it includes.** Reprocessing runs a stage again for a past period, after a source correction or a code fix. Quarantine holds records that failed a check, with the reason, until someone decides. Backfills fill periods that were never processed, for example after a new source joins. Each path needs the raw data to still exist, code that can run for an old period and outputs that can be replaced without duplicates. <a href="ch05-ingestion.md#sec-ingestion">Chapter 5</a> treats idempotency, <a href="ch09-orchestration-and-workflows.md#sec-orchestration-and-workflows">Chapter 9</a> backfills and <a href="ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering">Chapter 11</a> quarantine.

**Why it is needed.** Every pipeline will one day process something wrong. A team without reverse paths edits tables by hand under pressure. Each manual edit is a new error waiting, and none of them is recorded. Planned paths turn a bad night into a routine rerun.

<a id="tbl-1-1"></a>



Table 1.1: Reverse paths: reprocessing, quarantine, backfill and rollback

| Path | Trigger | Needs | Typical owner |
|:---|:---|:---|:---|
| Reprocessing | Source correction, code fix | Raw data kept, idempotent writes | Pipeline team |
| Quarantine | Failed check on records | Reason recorded, review queue | Data set owner |
| Backfill | New source, new column, gap | Code that runs per period | Pipeline team |
| Rollback of a table | Bad write detected | Table versions or backups | Pipeline team with owner |



**Example.** A new engineer at the retailer drew the lifecycle for the margin report on a whiteboard. Generation had four sources, ingestion five jobs, transformation eleven models and serving two dashboards. Storage under them held 31 intermediate tables. The team asked which of the 31 were read by anything. Nine were not. Three had not been written for a year, yet one dashboard still read them. The dashboard showed a regional comparison that a manager used every Monday. Its figures had been frozen for twelve months, and nobody had noticed because they looked plausible. The team added a freshness check to every table that a dashboard reads. The check now fails loudly when a table is older than its promise.

> [!WARNING]
>
> ### Common Pitfall
>
> Drawing only the happy path. A lifecycle diagram with five boxes looks complete. It hides the reprocessing path, the quarantine for bad records and the late data from a store that was offline. Draw those paths too, because they carry most of the operational work.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where raw data is kept unchanged.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | In a raw zone of object storage, by source and date | Several consumers, audits, reprocessing likely | Storage cost; full history for replays |
> | In the source only, re-extracted on demand | Small sources with stable history | Cheap; the source may no longer hold the old state |
> | In the streaming log with long retention | Event sources, replays by time | Elegant replays; long retention is costly and limited |

<a id="sec-batch-micro-batch-streaming"></a>

## 1.2 Batch, Micro-Batch and Streaming

Data moves in three rhythms. The choice is about how fresh the result must be and what that freshness costs (<a href="#fig-1-2">Figure 1.2</a>).



<a id="fig-1-2"></a>

![Three processing rhythms and the freshness each delivers](../../assets/diagrams/rendered/ch01-rhythms.png)

*Figure 1.2: Three processing rhythms and the freshness each delivers*



<a id="sec_1_2_1"></a>

### 1.2.1 Batch Processing

**Definition.** Batch processing handles a bounded set of data in one run, usually on a schedule.

**Purpose.** It processes large volumes cheaply when the result is needed hours later.

**What it includes.** A run reads a defined input, for example yesterday’s sales, transforms it and writes a complete output. Runs are numbered by the period they cover. A failed run is repeated for its period. Batch suits reports, reconciliations, monthly closings and the training of models. Its simplicity is real: inputs are complete, results are reproducible and testing is straightforward.

**Why it is needed.** Batch remains the backbone of most data platforms. Teams that replace it everywhere with streaming pay more for results that nobody reads faster. The question is not whether batch is old. It is whether anyone acts on the result before the next run.

<a id="sec_1_2_2"></a>

### 1.2.2 Micro-Batch Processing

**Definition.** Micro-batch processing runs small batches at short intervals, typically every few seconds to minutes.

**Purpose.** It gives near-real-time freshness while keeping the simple model of bounded inputs.

**What it includes.** Each run reads what has arrived since the last one. Engines that process streams as a sequence of small batches use this model. The interval sets the minimum delay. State between runs, such as a running total, must be kept and recovered after failures. Many incremental models of <a href="ch06-transformation-and-elt.md#sec-transformation-and-elt">Chapter 6</a> are micro-batches in all but name.

**Why it is needed.** Micro-batch is often the sensible middle. A stock figure that is two minutes old is good enough for most decisions. It avoids the harder problems of continuous processing, such as watermarks and state per key, which <a href="ch08-stream-processing.md#sec-stream-processing">Chapter 8</a> describes.

<a id="sec_1_2_3"></a>

### 1.2.3 Stream Processing

**Definition.** Stream processing handles each event, or small groups of events, continuously as it arrives.

**Purpose.** It delivers results within seconds for decisions that cannot wait.

**What it includes.** Consumers read from an event log and update results as events come in. They keep state, handle events that arrive late or out of order, and must recover without losing or duplicating results. Uses include fraud signals, live stock, monitoring of refrigeration and personalization. <a href="ch08-stream-processing.md#sec-stream-processing">Chapter 8</a> treats the engines, time and state.

**Why it is needed.** Some decisions lose their value in minutes. A refrigeration alarm an hour late means discarded food. Streaming is the right tool there. It costs more to build and run, and it needs engineers who understand time and state.

<a id="sec_1_2_4"></a>

### 1.2.4 Lambda and Kappa Designs

**Definition.** Lambda and Kappa are two patterns for combining historical and real-time processing.

**Purpose.** They answer how one result can be both fresh and correct over long history.

**What it includes.** Lambda runs a batch path and a streaming path side by side and merges their results. Kappa uses one streaming path and replays the event log to rebuild history. Lambda doubles the code and its divergences. Kappa needs a log with long retention and an engine that can replay quickly. Open table formats, described in <a href="ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">Chapter 10</a>, have blurred the line, because one table can receive both streaming and batch writes.

**Why it is needed.** The patterns appear in many architecture discussions. Knowing their costs prevents a team from building two pipelines that must give the same answer and never quite do.

<a id="tbl-1-2"></a>



Table 1.2: Processing rhythms compared

| Rhythm | Typical freshness | Typical uses | Main difficulty |
|:---|:---|:---|:---|
| Batch | Hours to a day | Reports, closings, training | Late discovery of errors |
| Micro-batch | Seconds to minutes | Near-real-time tables, stock | State between runs |
| Streaming | Below a few seconds | Alerts, fraud, live stock | Time, order and state |
| Hybrid on open tables | Minutes, with full history | Tables used by both | Concurrent writes, maintenance |



<a id="sec_1_2_5"></a>

### 1.2.5 Late and Out-of-Order Data

**Definition.** Late data is data that arrives after the period it belongs to has already been processed.

**Purpose.** Recognizing it early decides whether results are corrected, flagged or left as they are.

**What it includes.** Stores that lose their connection and send sales the next morning. Partners who correct a file a week later. Mobile apps that buffer events while offline. Each rhythm handles lateness differently. Batch can wait for completeness or rerun a period. Streaming uses watermarks, as <a href="ch08-stream-processing.md#sec-stream-processing">Chapter 8</a> explains. Every data set states how late data is treated and how long a period stays open.

**Why it is needed.** Late data is normal, not exceptional. In the retailer’s stores, about 0.3 % of sales arrive more than six hours late, mostly from three rural locations. A daily report that ignores them understates those stores every day. A report that waits for all of them is never finished.

<a id="sec_1_2_6"></a>

### 1.2.6 Choosing the Rhythm

**Definition.** Choosing the rhythm means matching processing frequency to the latest moment someone acts on the result.

**Purpose.** It prevents both stale data and needless cost.

**What it includes.** Three questions. When does the consumer act on the data? What does a delay of one hour cost? What does continuous processing add in build and run effort? The answers are written into the data set’s service levels. A freshness target, such as the 60 seconds of the available-stock product, is a requirement, not a wish.

**Why it is needed.** Freshness is often requested as “real time” without a number. A team that asks for the number usually learns that fifteen minutes suffice. When it truly needs seconds, the number justifies the cost.

**Example.** The buying team asked for real-time sales. The data team asked when buyers changed orders. The answer was twice a day, at nine and at two. An hourly micro-batch was built in three weeks instead of a streaming pipeline estimated at four months. Live stock, by contrast, needed a sale to reach the web shop within 60 seconds. Otherwise customers bought items that had just sold out in the store that should ship them. It got a streaming pipeline, as <a href="ch08-stream-processing.md#sec-stream-processing">Chapter 8</a> shows. A year later, the team counted what each rhythm cost to run. The hourly sales pipeline needed about two hours of attention a month. The streaming stock pipeline needed about two days.

> [!WARNING]
>
> ### Common Pitfall
>
> “Real time” as a default. Streaming everything feels modern. It multiplies on-call load, state to recover and cost. Ask for the number of seconds or minutes, and choose the slowest rhythm that meets it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the processing rhythm for a new data set.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Batch | Consumers act daily or less | Cheapest, simplest; errors found late |
> | Micro-batch | Minutes are enough | Moderate cost; state between runs |
> | Streaming | Seconds change the outcome | Freshest; highest build and operating cost |

<a id="sec-undercurrents"></a>

## 1.3 Undercurrents across the Lifecycle

Some concerns do not belong to one stage. They run under all of them, and a pipeline is only as good as the weakest of them (<a href="#fig-1-3">Figure 1.3</a>).



<a id="fig-1-3"></a>

![Concerns that run under every stage of the lifecycle](../../assets/diagrams/rendered/ch01-undercurrents.png)

*Figure 1.3: Concerns that run under every stage of the lifecycle*



<a id="sec_1_3_1"></a>

### 1.3.1 Security and Privacy

**Definition.** Security and privacy in data engineering protect data against unauthorized access and use at every stage.

**Purpose.** They keep a pipeline from becoming the easiest path to the company’s most sensitive data.

**What it includes.** Least privilege for pipeline identities and secrets outside code. Encryption at rest and in transit. Masking and tokenization of personal data, deletion on request and audit of access. Chapters <a href="ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">16</a> and <a href="ch17-encryption-and-secrets-in-data-code.md#sec-encryption-secrets-data-code">17</a> show the code. The policy behind it is set in the *Data Governance Handbook*, [Chapter 10 (Privacy Governance)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch10-privacy-governance.md#sec-privacy-governance) and [Chapter 12 (Protection and Encryption Policy)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch12-protection-and-encryption-policy.md#sec-protection-and-encryption-policy). The architecture of controls is described in the *Security Architecture Handbook* ([Chapter 14](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch14-data-security-architecture.md#sec-data-security-architecture)).

**Why it is needed.** A data platform concentrates data that was spread across many systems. A single pipeline credential may read more customer data than any application. Treated as an afterthought, security turns that concentration into risk.

<a id="sec_1_3_2"></a>

### 1.3.2 Quality and Contracts

**Definition.** Quality is the degree to which data is fit for its intended use, and a contract is the written promise that defines it.

**Purpose.** Together they let consumers trust data without checking it themselves.

**What it includes.** Tests in pipelines for completeness, validity, uniqueness and freshness. Contracts that state schema, meaning and service levels. Quarantine for records that fail. Chapters 11 and 12 treat both. Quality is measured where data is produced, not discovered where it is used.

**Why it is needed.** Every consumer who cannot trust a data set builds a private check. Soon there are ten checks, each slightly different, and ten versions of the truth. One tested source with a contract replaces them.

<a id="sec_1_3_3"></a>

### 1.3.3 Orchestration

**Definition.** Orchestration is the coordination of pipeline steps in the right order, at the right time and with the right recovery.

**Purpose.** It turns separate jobs into a system that runs without a person watching.

**What it includes.** Dependencies between steps, schedules and event triggers, retries, backfills for past periods and alerts. <a href="ch09-orchestration-and-workflows.md#sec-orchestration-and-workflows">Chapter 9</a> describes the tools and patterns. An orchestrator records what ran, when and with what result, which makes it a central source of operational evidence.

**Why it is needed.** Without orchestration, pipelines run by habit. Jobs start at fixed times and hope their inputs are ready. When one is late, the next runs on old data and nobody notices. Explicit dependencies replace hope with facts.

<a id="sec_1_3_4"></a>

### 1.3.4 Metadata and Lineage

**Definition.** Metadata describes data, and lineage records where data came from and where it goes.

**Purpose.** They make the platform understandable to people who did not build it.

**What it includes.** Technical metadata such as schemas and sizes, operational metadata such as run times, and business metadata such as owners and definitions. Lineage at table and column level, emitted by pipelines as they run. <a href="ch14-metadata-lineage-and-catalog-engineering.md#sec-metadata-lineage-catalog-engineering">Chapter 14</a> shows how to emit and use them.

**Why it is needed.** A question such as “who reads this column?” is easy to ask and hard to answer. Without lineage, every change is a guess, and every incident starts with archaeology.

<a id="sec_1_3_5"></a>

### 1.3.5 DataOps

**Definition.** DataOps applies the practices of continuous delivery and operations to data pipelines.

**Purpose.** It makes changes to pipelines small, tested and reversible.

**What it includes.** Version control for all code and configuration, automated tests, separate environments, continuous integration and delivery, monitoring, incident handling and cost control. <a href="ch19-dataops-delivery-observability-and-cost.md#sec-dataops-delivery-observability-cost">Chapter 19</a> treats each. DataOps borrows from software delivery and adds data-specific tests and the problem of test data.

**Why it is needed.** Data teams that deploy by hand release rarely and fear every release. Errors accumulate, and fixes wait for the next window. Small automated releases make change routine.

**Example.** In one month, the retailer’s platform had three incidents. A credential for the loyalty pipeline was found in a notebook. A price file with doubled prices reached the margin report. A night job ran before its input and published zero sales for one country. Each incident touched a different undercurrent: security, quality and orchestration. None was a transformation error, where the team had spent most of its review time.

> [!WARNING]
>
> ### Common Pitfall
>
> Reviewing only the transformation. Code reviews often focus on the logic of a query. Credentials, missing tests and implicit schedules pass unnoticed. Use a checklist that names the undercurrents, and review them in every change.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how undercurrents are enforced.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Guidelines and reviews | Small team, few pipelines | Flexible; depends on reviewers’ attention |
> | Templates for new pipelines | Many similar pipelines | Consistent start; drift afterwards |
> | Checks in continuous integration and the platform | Many teams, regulated data | Reliable; requires investment in the platform |

<a id="sec-roles-team-topologies"></a>

## 1.4 Roles and Team Topologies

Data work is shared among several roles. The boundaries between them matter more than their titles (<a href="#fig-1-4">Figure 1.4</a>).



<a id="fig-1-4"></a>

![Roles around the data lifecycle and where they overlap](../../assets/diagrams/rendered/ch01-roles.png)

*Figure 1.4: Roles around the data lifecycle and where they overlap*



<a id="sec_1_4_1"></a>

### 1.4.1 The Data Engineer

**Definition.** A data engineer builds and operates the systems that move and shape data.

**Purpose.** The role makes data available, reliable and affordable for its consumers.

**What it includes.** Ingestion from sources, processing at scale, storage layout, orchestration, tests, performance, cost and operation. A data engineer writes code in general-purpose languages and in SQL, understands distributed systems and works with the owners of sources. The role overlaps with software engineering more than with analysis.

**Why it is needed.** Without the role, analysts build pipelines in spreadsheets and notebooks, and software engineers build exports nobody maintains. Both work for a while. Neither scales to two hundred sources.

<a id="sec_1_4_2"></a>

### 1.4.2 The Analytics Engineer

**Definition.** An analytics engineer transforms clean data into models that analysts and business users can query directly.

**Purpose.** The role brings software practices to the modeling layer.

**What it includes.** Dimensional models, metric definitions, tests on models, documentation and semantic layers. The analytics engineer works mostly in SQL and transformation frameworks, close to the business. The boundary with the data engineer is usually the clean, typed and joined layer.

**Why it is needed.** The role closes the gap between engineers who know code and analysts who know questions. It keeps business rules in tested models rather than in report formulas.

<a id="sec_1_4_3"></a>

### 1.4.3 Platform and Machine Learning Engineers

**Definition.** Platform engineers build the shared tools that data teams use, and machine learning engineers build the systems that train and serve models.

**Purpose.** The roles let domain teams focus on their data rather than on infrastructure.

**What it includes.** The platform team provides compute, storage, orchestration, catalogs, templates and paved paths. Machine learning engineers build feature pipelines, training pipelines and model serving, using what <a href="ch20-data-pipelines-for-machine-learning.md#sec-data-pipelines-machine-learning">Chapter 20</a> describes. Both consume the data engineer’s output and supply tools in return.

**Why it is needed.** When every team builds its own platform, the company pays for many half-built ones. A platform team that treats domain teams as customers avoids that waste.

<a id="sec_1_4_4"></a>

### 1.4.4 Centralized, Embedded and Federated Teams

**Definition.** Team topologies describe where data engineers sit and to whom they report.

**Purpose.** The topology decides how fast domains get help and how consistent the platform stays.

**What it includes.** A central team owns all pipelines. Embedded engineers sit in domain teams. A federated model combines a central platform team with domain engineers who follow shared standards. Data mesh, which <a href="ch13-building-data-products.md#sec-building-data-products">Chapter 13</a> discusses, is a federated model with product ownership by domains.

<a id="tbl-1-3"></a>



Table 1.3: Team topologies for data engineering

| Topology | Strength | Weakness | Fits when |
|:---|:---|:---|:---|
| Central team | Consistency, shared skills | Queue of requests, distance from the business | Few domains, early platform |
| Embedded in domains | Speed, domain knowledge | Inconsistency, duplicated tooling | Mature domains, simple needs |
| Federated with platform team | Speed with standards | Needs strong platform and agreed rules | Many domains, shared platform |



**Why it is needed.** Topology is often changed to solve a problem it cannot solve. A central team with a long queue does not get faster by being split. It gets faster when domains can build safely on their own, which needs a platform.

<a id="sec_1_4_5"></a>

### 1.4.5 Working with Source Teams

**Definition.** Working with source teams is the practice of agreeing with the owners of operational systems how their data is shared.

**Purpose.** It replaces surprise changes with planned ones.

**What it includes.** A named contact in each source team. Notice of schema changes before release, ideally through the contracts of <a href="ch12-data-contracts-in-code.md#sec-data-contracts-in-code">Chapter 12</a>. Access through a supported interface, such as change data capture or published events, rather than direct reads of internal tables. Tests that the source team can run in its own pipeline to see whether a change breaks consumers. A short meeting each quarter for the most important sources.

**Why it is needed.** Software engineers who own sources rarely know who reads their data. They rename a column to make their code clearer and break thirty reports. They are not careless. They simply had no way to know. Data engineers who make consumers visible to source teams prevent most breaking changes before they happen.

<a id="sec_1_4_6"></a>

### 1.4.6 Ownership of Data Sets

**Definition.** Ownership assigns one accountable person or team to each data set.

**Purpose.** It ensures that someone answers when a data set is wrong, late or no longer needed.

**What it includes.** An owner for each critical data set, named in the catalog. Duties: keep the contract, fix incidents, approve changes and retire the data set when its time comes. The retailer has named owners for 60 critical data sets, following the *Data Governance Handbook*, [Chapter 3 (Operating Model, Roles and Stewardship)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch03-operating-model-roles-and-stewardship.md#sec-operating-model-roles). Ownership of the pipeline and ownership of the data may differ, and both must be written down.

**Why it is needed.** Data sets without owners do not disappear. They keep running, cost money and occasionally break something important. Ownership is the cheapest control a data team has.

**Example.** The retailer’s platform team, then nine engineers, worked beside about 30 data engineers in domains. A survey of the old shared scheduler found 410 jobs. Of them, 96 had no owner in any record. The team gave each a sixty-day notice in the job’s alert channel. Forty-one jobs found owners. Fifty-five were switched off, and only one was missed: it fed a quarterly tax report and was restored within a day. Another copied files for a supplier who had left four years earlier, which confirmed the switch-off. The switch-off saved about 7 % of the platform’s compute bill.

> [!WARNING]
>
> ### Common Pitfall
>
> Ownership by job title. “The data team owns it” names nobody. When an incident happens at night, a team does not wake up. Name a team and a person for each critical data set, and review the names every quarter.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where data engineers sit.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Central team | Platform young, domains few | Consistency; slower response to domains |
> | Embedded in domains | Domains mature, platform simple | Speed; duplicated work and drift |
> | Federated with a platform team | Many domains on one platform | Balance; needs strong standards and tools |

*Developed as a case:* [Nothing failed, everything was late](https://cesarcastrocuba.github.io/docforge-data-engineering/site/night-batch/index.html).

<a id="sec-de-toolbox"></a>

## 1.5 The Data Engineer’s Toolbox

A data engineer uses a small set of tool families every day. Knowing the families matters more than knowing any single product (<a href="#fig-1-5">Figure 1.5</a>).



<a id="fig-1-5"></a>

![Families of tools that a data engineer uses](../../assets/diagrams/rendered/ch01-toolbox.png)

*Figure 1.5: Families of tools that a data engineer uses*



<a id="sec_1_5_1"></a>

### 1.5.1 Languages

**Definition.** The languages of data engineering are the means by which pipelines and transformations are expressed.

**Purpose.** They decide who can read, review and change the pipeline.

**What it includes.** SQL for querying and transforming tables. Python for orchestration, glue code, data science and many processing frameworks. JVM languages such as Java and Scala for stream processing and some distributed engines. Shell for the last mile. Configuration languages such as YAML for declarative pipelines. A team chooses few languages and uses them well.

**Why it is needed.** Every additional language narrows the group that can review a change. A pipeline in a language that only one engineer reads is a pipeline that only one engineer can fix.

<a id="sec_1_5_2"></a>

### 1.5.2 Processing Engines

**Definition.** A processing engine executes transformations over data, from one machine to thousands.

**Purpose.** It decides how much data can be processed, how fast and at what cost.

**What it includes.** Database and warehouse engines that run SQL. Distributed engines such as Spark for large batch and streaming work, described in <a href="ch07-distributed-processing-spark-hadoop.md#sec-distributed-processing-spark-hadoop">Chapter 7</a>. Stream processors, described in Chapter 8. Single-machine engines for data that fits in memory, which have become surprisingly capable. The choice of platform belongs to the *Data Architecture Handbook*, [Chapter 1 (Data Architecture Foundations)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch01-data-architecture-foundations.md#sec-data-architecture-foundations). The engineer chooses how to use it.

**Why it is needed.** Many data sets are smaller than teams assume. Running a cluster for a gigabyte costs more and fails more often than one machine. Running one machine for ten terabytes simply fails.

<a id="sec_1_5_3"></a>

### 1.5.3 Development Environments

**Definition.** A development environment is where an engineer writes, runs and debugs pipeline code.

**Purpose.** It shortens the loop between an idea and a tested change.

**What it includes.** An editor or integrated development environment with language support, linters and a debugger. Notebooks for exploration. A project layout that keeps modules, tests and configuration apart. Code moves from notebooks into modules before it goes into production. The engines and data that this code runs on are treated in <a href="#sec_1_5_5">Section 1.5.5</a>.

**Why it is needed.** Notebooks are good for exploration and bad for production. Hidden state and the order in which cells ran make results irreproducible. Teams that schedule notebooks directly inherit those defects.

<a id="sec_1_5_4"></a>

### 1.5.4 Version Control and Continuous Integration

**Definition.** Version control records every change to code and configuration, and continuous integration tests each change automatically.

**Purpose.** They make pipelines reviewable, reproducible and reversible.

**What it includes.** One repository or a few, with branches, pull requests and reviews. Automated runs of linting, unit tests, data tests on samples and contract checks. <a href="ch19-dataops-delivery-observability-and-cost.md#sec-dataops-delivery-observability-cost">Chapter 19</a> extends this to delivery. Everything that defines a pipeline lives in version control, including schedules, permissions and infrastructure.

**Why it is needed.** A pipeline defined partly in a user interface and partly in code cannot be rebuilt after a disaster. It cannot be reviewed either. Version control is the minimum.

<a id="sec_1_5_5"></a>

### 1.5.5 Local and Shared Engines for Development

**Definition.** Local and shared engines for development let engineers run pipeline code on realistic data before it reaches production.

**Purpose.** They catch errors in minutes on a laptop rather than in hours on a cluster.

**What it includes.** Embedded analytical engines that query files directly. Containers that start a small database or broker. Samples of production data with personal data removed, as <a href="ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">Chapter 16</a> describes. A shared development space on the platform for work that does not fit on one machine. The same code runs in all places, with only configuration changing.

**Why it is needed.** When code can only run in production, every change is an experiment on real data. Engineers then avoid changes, or make them late at night. A local loop of a few seconds changes how people work. They test more, and they refactor with confidence.

<a id="sec_1_5_6"></a>

### 1.5.6 Choosing Tools

**Definition.** Choosing tools means selecting the products and libraries that a team will build on for years.

**Purpose.** It balances fit, skills, cost and the ability to leave.

**What it includes.** Criteria come in five groups. Open formats and standard interfaces. Support for version control and testing. Operational maturity. Community and skills in the market. License, total cost and an exit path. The *Data Architecture Handbook*, [Chapter 1 (Data Architecture Foundations)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch01-data-architecture-foundations.md#sec-data-architecture-foundations), decides platforms. Teams still choose libraries, frameworks and development tools, and the same criteria apply.

<a id="tbl-1-4"></a>



Table 1.4: Criteria for choosing tools

| Criterion | Question to ask | Warning sign |
|:---|:---|:---|
| Open formats | Can another engine read our data? | Data only reachable through one product |
| Code and versioning | Is everything defined in files under version control? | Configuration only in a user interface |
| Testing | Can we test a change before production? | No local or sample run possible |
| Skills | Can we hire people who know it? | One expert in the team |
| Exit | What would leaving cost? | No export, proprietary logic |



**Why it is needed.** Tools outlive the people who chose them. A tool chosen for one feature can lock a team into a format for a decade. Criteria written down at the start make the choice explainable later.

**Example.** The retailer’s analytics engineers wanted a new transformation framework. The platform team asked the five questions of <a href="#tbl-1-4">Table 1.4</a>. The framework passed four but stored models in its own repository format, outside version control. The team chose another framework with similar features and models as plain files. The decision record took one page. Two years later, the company considered a different reporting tool. Because models were plain files under version control, the migration estimate took one afternoon. The engineers could search all 640 models for functions specific to the old tool and count them.

> [!WARNING]
>
> ### Common Pitfall
>
> Choosing by demonstration. A tool that impresses in a demonstration may fail at the second team, the tenth source or the first audit. Test it with your own data, your own review process and one failure.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how much of the toolbox to standardize.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One standard per family | Many teams, shared platform | Consistency, shared skills; less freedom |
> | Approved list with two or three options | Diverse needs | Some choice; more to support |
> | Free choice per team | Few teams, early exploration | Speed; fragmentation and duplicated effort |

<a id="sec-data-team-of-the-retailer"></a>

## 1.6 Worked Example — The Data Team of the Retailer

**Context and constraints.** The retailer’s data work had grown in layers. An on-premises warehouse from the early years fed two reporting tools. The online division ran its own Hadoop cluster. Domains had hired data engineers on their own. The chief data officer arrived with a mandate from the *Enterprise Architecture Handbook* ([Chapter 10](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data)): one cloud lakehouse, one reporting tool and data products owned by domains. The first question was how to organize the people. There were nine engineers in a central platform team and about 30 in domains. The platform budget of 4.2 million euros a year covered the platform team, tools and compute, but not storage. Domains paid their own engineers.

**Alternatives considered.** Three structures were discussed for six weeks.

<a id="tbl-1-5"></a>



Table 1.5: Options considered for organizing the retailer’s data team

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Everybody in one central team | Consistent tools and skills | Rejected: the queue of requests was already eleven weeks long |
| Everybody in domains, no platform team | Close to the business | Rejected: four domains had built four ingestion frameworks |
| Platform team for tools, domain engineers for pipelines | Speed with standards | Chosen |



**Outcome.** The platform team was given four products: ingestion, orchestration, storage and the catalog. Domain engineers built pipelines on them. Each critical data set got an owner in a domain.

<a id="tbl-1-6"></a>



Table 1.6: The data team before and after one year

| Measure | Before | After one year |
|:---|:---|:---|
| Queue for new data sets | 11 weeks | 3 weeks |
| Ingestion frameworks | 4 | 1, plus one being retired |
| Scheduled jobs without owner | 96 | 0 |
| Pipelines with tests in continuous integration | 18 % | 71 % |
| Incidents per month affecting reports | 9 | 4 |





<a id="fig-1-6"></a>

![Platform products for domains, and the shared library that nobody owned (dashed arrows: the failure path; blue: where it entered)](../../assets/diagrams/rendered/ch01-retailer-team.png)

*Figure 1.6: Platform products for domains, and the shared library that nobody owned (dashed arrows: the failure path; blue: where it entered)*



**Costs and measures.** The change took nine months. Two engineers moved from domains into the platform team, and three new ones were hired, which brought it to its present 14. The old ingestion frameworks were retired one by one, each after its last pipeline moved. Platform costs rose by about 6 % in the first year, mainly for parallel running. They fell below the starting level in the second year (<a href="#fig-1-6">Figure 1.6</a>).

**Failure scenario.** In the eighth month, a pipeline in the Commerce domain began producing wrong currency conversions for Swiss stores. The domain engineer traced the cause to a shared library of date and currency functions. A platform engineer had written it in the first month, as a convenience. Every domain used it. A change for a new reporting calendar had shifted the date used to pick exchange rates by one day.

The fix took ten minutes. Finding who could approve it took two days. The platform team said the library belonged to the domains, since they used it. The domains said it belonged to the platform team, since it had written it. Meanwhile, the Swiss margin figures were wrong in four weekly reports. A finance controller noticed a 0.4 % difference in a reconciliation and raised it.

The team had assigned owners to pipelines, data sets and platform products. It had not assigned an owner to code shared between them. The library became a fifth platform product, with an owner, tests for every function and a changelog. A rule followed: any code imported by more than one domain is either a platform product or copied. Six other shared modules were found the next week. Two became products, and four were copied into the domains that used them.

> [!NOTE]
>
> ### Review Checklist — Data Engineering Foundations
>
> - □ Every pipeline can be drawn through generation, ingestion, transformation, serving and storage.
> - □ Raw data is kept unchanged, with its source and arrival time.
> - □ Each data set has a freshness target written as a number.
> - □ The rhythm of processing is the slowest one that meets that target.
> - □ Security, quality, orchestration, lineage and delivery are reviewed in every change.
> - □ Each critical data set has a named owning team and person.
> - □ Code shared across teams has an owner, tests and a changelog.
> - □ Tool choices are recorded with their criteria and exit path.
> - □ Notebooks are used for exploration and not scheduled directly.
> - □ Everything that defines a pipeline is under version control.

*Developed as a case:* [The cent that came back](https://cesarcastrocuba.github.io/docforge-data-engineering/site/store-sales-pipeline/index.html).

<a id="sec_1_7"></a>

## 1.7 Chapter Review

<a id="sec_1_7_1"></a>

### 1.7.1 Key Takeaways

- Data engineering makes data from others trustworthy for others.
- Every pipeline passes through generation, ingestion, transformation, serving and storage.
- Choose the slowest processing rhythm that meets a freshness target written as a number.
- Security, quality, orchestration, metadata and delivery run under every stage.
- The topology of teams matters less than a platform that lets domains build safely.
- Every data set and every piece of shared code needs an owner.
- Choose tools by open formats, versioning, testability, skills and exit.

<a id="sec_1_7_2"></a>

### 1.7.2 Review Questions

1.  Why should ingestion keep raw data unchanged (<a href="#sec-de-lifecycle">Section 1.1</a>)?
2.  What three questions decide the processing rhythm of a data set (<a href="#sec-batch-micro-batch-streaming">Section 1.2</a>)?
3.  Which undercurrents did the retailer’s three incidents touch (<a href="#sec-undercurrents">Section 1.3</a>)?
4.  When does a federated topology work better than a central team (<a href="#sec-roles-team-topologies">Section 1.4</a>)?
5.  What gap did the shared currency library reveal (<a href="#sec-data-team-of-the-retailer">Section 1.6</a>)?

<a id="sec_1_8"></a>

## 1.8 Further Reading

<!-- library:further-reading ch01 -->

- Reis, J. and Housley, M. *Fundamentals of Data Engineering*. O’Reilly Media, 2022.
- Kleppmann, M. and Riccomini, C. *Designing Data-Intensive Applications*, 2nd ed. O’Reilly Media,
  2026. 
- Kimball, R. and Ross, M. *The Data Warehouse Toolkit*, 3rd ed. Wiley, 2013.
- Kreps, J. “Questioning the Lambda Architecture”. O’Reilly Radar, 2014.
- Marz, N. and Warren, J. *Big Data: Principles and Best Practices of Scalable Realtime Data Systems*. Manning, 2015.
- Skelton, M. and Pais, M. *Team Topologies: Organizing Business and Technology Teams for Fast Flow*, 2nd ed. IT Revolution, 2025.
- Dehghani, Z. *Data Mesh: Delivering Data-Driven Value at Scale*. O’Reilly Media, 2022.
- Densmore, J. *Data Pipelines Pocket Reference*. O’Reilly Media, 2021.
- Forsgren, N., Humble, J. and Kim, G. *Accelerate: The Science of Lean Software and DevOps*. IT Revolution, 2018.

<!-- /library -->

---

← [The Data Engineer’s Role](../front-matter/data-engineer-role.md) · [Contents](../../README.md) · [2. Data Formats and Serialization](ch02-data-formats-serialization.md) →
