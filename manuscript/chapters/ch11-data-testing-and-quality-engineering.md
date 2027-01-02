← [10. Building on Open Table Formats](ch10-building-on-open-table-formats.md) · [Contents](../../README.md) · [12. Data Contracts in Code](ch12-data-contracts-in-code.md) →

<a id="sec-data-testing-quality-engineering"></a>

# 11. Data Testing and Quality Engineering

A pipeline can run without an error and still deliver nonsense. The job finishes green, the table fills, the dashboard refreshes, and every number is wrong. Software engineers learned long ago that code needs tests. Data engineers learned that data needs them too, because the input changes even when the code does not. Quality engineering is the discipline of finding bad data before a consumer does. It places checks where data is produced, measures what fit for use means, and stops bad data from spreading. This chapter starts with tests inside pipelines and the assertions that express them. It then covers anomaly detection for what no rule foresaw, quarantine and circuit breakers that contain damage, and the reports that show quality over time. It closes with the day the retailer’s web shop showed double prices for almost three hours.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Your pipelines run green while consumers keep finding wrong numbers.
> - Each consumer has written private checks, and the checks disagree.
> - A bad source file once reached a customer-facing system before anyone noticed.
> - You are asked to prove that a critical data set is complete and fresh.
> - Alerts about data are either absent or so frequent that nobody reads them.

> [!TIP]
>
> ### Key Takeaway
>
> Test data where it is produced, not where it is used. Every check needs an owner, a threshold and an action. A check that only logs a warning protects nobody.

<a id="sec-tests-in-pipelines"></a>

## 11.1 Tests in Pipelines

Tests for data borrow the habits of software testing and add one difficulty: the thing under test changes every run. The *Software Architecture Handbook* ([Chapter 16](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch16-testable-architecture.md#sec-testable-architecture)) treats tests of code. This section treats tests of the data that code produces (<a href="#fig-11-1">Figure 11.1</a>).



<a id="fig-11-1"></a>

![Where tests sit in a pipeline: on code before release, on data at every run, with the retailer’s example](../../assets/diagrams/rendered/ch11-test-layers.png)

*Figure 11.1: Where tests sit in a pipeline: on code before release, on data at every run, with the retailer’s example*



<a id="sec_11_1_1"></a>

### 11.1.1 Tests of Code and Tests of Data

**Definition.** A test of code checks that logic behaves as intended on known inputs; a test of data checks that real inputs and outputs meet expectations at run time.

**Purpose.** The distinction tells a team which failures each kind of test can catch.

**What it includes.** Tests of code run in continuous integration on small fixed data sets. They prove that a join, a rule or a deduplication works. Tests of data run in production on every batch or window. They prove that today’s data is complete, valid and plausible. A pipeline needs both. Code tests catch the engineer’s mistakes, and data tests catch the world’s surprises.

**Why it is needed.** Teams with only code tests ship correct logic that processes broken files faithfully. Teams with only data tests discover logic errors in production, when a consumer already relies on the output. The two kinds answer different questions and neither replaces the other.

<a id="sec_11_1_2"></a>

### 11.1.2 Unit Tests for Transformations

**Definition.** A unit test for a transformation runs one model or function on a small, hand-made input and compares the result with an expected output.

**Purpose.** It fixes the meaning of a business rule in a form that a machine checks on every change.

**What it includes.** An input of five to twenty rows that covers the normal case and the edge cases: nulls, duplicates, returns, time zones, the last day of a month. An expected output written by hand, not copied from a run. A test per rule, named after the rule. SQL transformation frameworks support such tests with mocked inputs. Python transformations use ordinary test runners. <a href="ch06-transformation-and-elt.md#sec-transformation-and-elt">Chapter 6</a> describes testing of transformations in detail.

**Why it is needed.** A rule such as “a sale is net of returns within 30 days” has edge cases. Nobody remembers them a year later. The unit test remembers them. It also tells a reviewer what the author meant, which a query alone rarely does.

<a id="sec_11_1_3"></a>

### 11.1.3 Integration Tests on Sample Data

**Definition.** An integration test runs a pipeline from end to end on a representative sample, in an environment that mirrors production.

**Purpose.** It catches failures between steps that unit tests cannot see.

**What it includes.** A sample of real-shaped data, stripped of personal data as <a href="ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">Chapter 16</a> describes. The full chain of ingestion, transformation and publication. Checks on the final outputs: row counts, keys, totals against a known answer. Integration tests run before a release and after changes to shared components. <a href="ch19-dataops-delivery-observability-and-cost.md#sec-dataops-delivery-observability-cost">Chapter 19</a> treats the environments they need.

**Why it is needed.** Most production failures sit between components: a renamed column, a changed partition, a date format that one step writes and another misreads. Unit tests of each step pass. Only a run of the whole chain shows that the steps no longer fit.

<a id="sec_11_1_4"></a>

### 11.1.4 Data Tests at Run Time

**Definition.** A data test at run time is a check executed on each new batch or window before its output is used.

**Purpose.** It stops bad data at the point where it is cheapest to stop.

**What it includes.** Checks on arrival, such as file present, schema as expected and row count in range. Checks after each transformation, such as keys unique, foreign keys found and totals preserved. A gate before publication that decides whether the output replaces the previous version. Each check has a severity: blocking, which stops the run, or warning, which records and continues. The orchestrator of <a href="ch09-orchestration-and-workflows.md#sec-orchestration-and-workflows">Chapter 9</a> runs them as ordinary steps.

**Why it is needed.** A check placed after publication only measures damage. A check placed before it prevents damage. The cost of a failed run is a late table. The cost of a wrong table is decisions taken on it.

<a id="sec_11_1_5"></a>

### 11.1.5 Reconciliation Tests

**Definition.** A reconciliation test compares a total or count in the data platform with the same figure in the system of record.

**Purpose.** It proves that nothing was lost or duplicated on the way.

**What it includes.** Daily sales per store against the point-of-sale totals. Orders per day against the order database. Payments against the payment provider’s settlement file. General ledger balances against finance exports. Each reconciliation names its tolerance, for example 0.1 % or exact. Differences open a ticket with the owner of the data set, not a silent adjustment.

**Why it is needed.** Finance, auditors and regulators trust reconciled figures. A platform that cannot reconcile to its sources will see its numbers questioned in every meeting. One reconciliation that runs daily ends many arguments before they begin.

<a id="tbl-11-1"></a>



Table 11.1: Kinds of data tests

| Test kind | Runs when | Input | Catches |
|:---|:---|:---|:---|
| Unit test of a transformation | Every change, in CI | Hand-made rows | Logic errors, edge cases |
| Integration test | Before release | Representative sample | Mismatches between steps |
| Data test at run time | Every batch or window | Real data | Bad or incomplete inputs |
| Reconciliation | Daily or per period | Totals from both sides | Loss and duplication |
| Freshness check | Continuously | Table timestamps | Stale outputs |



<a id="sec_11_1_6"></a>

### 11.1.6 Where Tests Run

**Definition.** The placement of tests is the choice of the pipeline steps and environments in which each check executes.

**Purpose.** It decides how early a fault is caught and how much it costs to catch.

**What it includes.** Code tests run in continuous integration on every pull request. Source checks run in the ingestion step. Transformation checks run after each model, often inside the same framework. Publication gates run before a table version becomes visible, which open table formats make easy with branches or staged commits, as <a href="ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">Chapter 10</a> shows. Reconciliations run after the period closes. The rule is to test each property as close to its cause as possible.

**Why it is needed.** Tests that all run at the end report problems late and point nowhere. A failed total at the end could come from any of twenty steps. A failed uniqueness check right after a join names the join.

**Example.** The retailer’s margin pipeline had 140 checks, all at the end, written by an analyst who had left. A failure on a Tuesday showed the margin of one category at minus 300 %. It took a day to find the cause, a currency table loaded with an empty rate. The team moved checks next to their causes. Currency rates got a check on arrival: no rate may be null or zero. Joins got uniqueness checks on their keys. The 140 checks became 85, and the next failure named its step within minutes.

> [!WARNING]
>
> ### Common Pitfall
>
> Testing only the happy sample. A test data set built once from a good month passes forever. Real months have store closures, a leap day, a new country and a price in a new currency. Refresh test inputs from recent edge cases, and add a case for every incident.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where a check runs.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | At the source, on arrival | The property depends only on the source | Earliest stop; cannot see joined results |
> | After each transformation | The property is created by that step | Clear cause; more checks to maintain |
> | Only at publication | Small pipelines with few steps | Simple; failures point nowhere specific |

<a id="sec-expectations-and-assertions"></a>

## 11.2 Expectations and Assertions

An expectation is a statement about data written so that a machine can check it. Good expectations are few, precise and owned (<a href="#fig-11-2">Figure 11.2</a>).



<a id="fig-11-2"></a>

![From a requirement to a checked expectation with a severity and an action, with the retailer’s example](../../assets/diagrams/rendered/ch11-expectations.png)

*Figure 11.2: From a requirement to a checked expectation with a severity and an action, with the retailer’s example*



<a id="sec_11_2_1"></a>

### 11.2.1 Dimensions of Quality

**Definition.** Dimensions of quality are the families of properties by which fitness for use is judged.

**Purpose.** They give a shared vocabulary for writing and grouping expectations.

**What it includes.** Completeness: all expected records and values are present. Validity: values follow types, formats and allowed ranges. Uniqueness: no unwanted duplicates. Consistency: related values agree across tables and systems. Timeliness: data is as fresh as promised. Accuracy: values match the real world, which usually needs an external reference. The *Data Governance Handbook*, [Chapter 7 (Data Quality Management)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch07-data-quality-management.md#sec-data-quality-management), defines the dimensions as policy and sets targets for critical data sets. This book implements them as checks.

**Why it is needed.** Without shared dimensions, every team writes checks in its own words, and nobody can compare quality across data sets. With them, a report can say that completeness holds everywhere and timeliness fails in two places.

<a id="sec_11_2_2"></a>

### 11.2.2 Schema Expectations

**Definition.** A schema expectation checks the names, types, order and nullability of columns in a data set.

**Purpose.** It detects structural change before any value is read.

**What it includes.** Expected columns and types, checked on arrival. A policy for new columns: accept, accept and alert, or reject. A policy for missing columns: always reject. Nullability for key columns. Schema registries of <a href="ch02-data-formats-serialization.md#sec-data-formats-serialization">Chapter 2</a> enforce part of this for events. File sources and database extracts need an explicit check in the pipeline. Contracts of <a href="ch12-data-contracts-in-code.md#sec-data-contracts-in-code">Chapter 12</a> carry the expected schema as a versioned artefact.

**Why it is needed.** A renamed column silently becomes a column full of nulls in many tools. Downstream totals drop, and nobody sees an error. A schema check turns that silent drop into a loud failure at the first step.

<a id="sec_11_2_3"></a>

### 11.2.3 Value Expectations

**Definition.** A value expectation checks that values in a column or row meet a stated rule.

**Purpose.** It encodes the knowledge of what a correct value looks like.

**What it includes.** Not null for required fields. Allowed sets for codes, such as country or currency. Ranges for amounts and quantities, such as a price between 0.01 and 50,000 euros. Patterns for identifiers. Rules across columns, such as end date after start date. Rules across tables, such as every sale line referencing an existing product. Each rule states the share of rows that may fail, which is often zero but sometimes not.

**Why it is needed.** Value rules are where business knowledge meets code. A buyer knows that no yoghurt costs 400 euros. Written as a range, that knowledge protects every run.

<a id="sec_11_2_4"></a>

### 11.2.4 Volume and Distribution Expectations

**Definition.** A volume or distribution expectation checks the size and shape of a batch against what is normal.

**Purpose.** It detects partial loads, duplicated loads and silent shifts that pass every value rule.

**What it includes.** Row counts within a band around recent runs. Share of nulls per column. Mean, median and percentiles of key amounts. Number of distinct values, such as stores that sent sales. Share of rows per category or country. Bands are set from history, for example the last eight comparable days, and adjusted for known calendar effects such as holidays.

**Why it is needed.** Doubled data passes every value rule. Each row is valid; there are just twice as many of them. Only a volume or distribution check sees it. The closing example of this chapter shows what that blind spot cost.

<a id="sec_11_2_5"></a>

### 11.2.5 Freshness Expectations

**Definition.** A freshness expectation checks that the latest data in a table is no older than its promise.

**Purpose.** It detects pipelines that stopped without failing.

**What it includes.** The maximum event time or load time in a table, compared with the current time. A threshold per table, taken from its service level, such as 60 seconds for available stock or 06:00 for yesterday’s sales. A check that runs on a schedule independent of the pipeline it watches, so that it fires even when the pipeline never started. Freshness is the cheapest check and often the most valuable.

**Why it is needed.** The most dangerous table is the one that stopped updating and still looks plausible. <a href="ch01-data-engineering-foundations.md#sec-data-engineering-foundations">Chapter 1</a> told of a dashboard frozen for a year. A freshness check would have caught it on the first morning.

<a id="sec_11_2_6"></a>

### 11.2.6 Writing Expectations as Code

**Definition.** Writing expectations as code means expressing checks in versioned files that run in the pipeline and in continuous integration.

**Purpose.** It makes checks reviewable, testable and reusable like any other code.

**What it includes.** Declarative files that list expectations per table, or assertions in the transformation language. Shared definitions for common checks, such as a standard freshness test. Severity and owner as attributes of each check. The same files run against test data in continuous integration and against real data in production. A short example in a declarative style:

``` yaml
table: sales.daily_store_sales
owner: commerce-data
checks:
  - row_count_between: {min_pct_of_median_8d: 80, max_pct_of_median_8d: 125}
    severity: block
  - not_null: [store_id, sale_date, net_amount]
    severity: block
  - unique: [store_id, sale_date, product_id]
    severity: block
  - freshness: {column: loaded_at, deadline: "06:00", timezone: store_local}
    severity: block
  - accepted_range: {column: net_amount, min: -50000, max: 500000}
    severity: warn
```

**Why it is needed.** Checks kept in a tool’s interface drift from the code they protect. Nobody reviews them, and nobody knows why one was disabled. Checks in the repository change with the pipeline and leave a history.

<a id="tbl-11-2"></a>



Table 11.2: Market examples of data quality checks (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Open-source check libraries | <span data-product="deequ">Deequ</span>, <span data-product="great-expectations">Great Expectations</span>, <span data-product="pandera">Pandera</span>, <span data-product="soda">Soda</span> Core | Run inside the pipeline; checks as code; the team operates them |
| Checks in transformation frameworks | <span data-product="dbt">dbt</span> tests, <span data-product="sqlmesh">SQLMesh</span> audits | Live next to the models; limited to what SQL expresses |
| Data observability services | <span data-product="anomalo">Anomalo</span>, <span data-product="bigeye">Bigeye</span>, <span data-product="monte-carlo">Monte Carlo</span>, Soda Cloud | Learned thresholds, lineage-aware alerts, dashboards; data or metadata leaves to the service |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer wrote its first expectations as a long list per table. Within three months, the 2,400 tables had about 19,000 checks, and a third of them were warnings that nobody read. The team set a rule. Each check must name its owner, its severity and the requirement it protects. Checks without a requirement were deleted. Warnings older than 30 days without action became blocking or disappeared. A year later, there were 7,600 checks, and every failure reached a person who knew what to do.

> [!WARNING]
>
> ### Common Pitfall
>
> Hundreds of warnings. A warning that fires every day trains people to ignore all warnings. Make each check blocking, quarantining or deleted. Keep warnings only for a short trial period with a date to decide.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the severity of a new expectation.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Blocking | Wrong data would harm decisions or customers | Safe; late tables when the check is noisy |
> | Quarantine rows | Few bad rows, rest usable | Flow continues; needs a review queue |
> | Warning, with a date to decide | Threshold not yet known | Learns the normal; ignored if left forever |

*Developed as a case:* [Every value check passed](https://cesarcastrocuba.github.io/docforge-data-engineering/site/price-pipeline/index.html).

<a id="sec-anomaly-detection"></a>

## 11.3 Anomaly Detection

Rules catch what someone foresaw. Anomaly detection looks for what nobody foresaw: a shape, a level or a pattern that differs from the past (<a href="#fig-11-3">Figure 11.3</a>).



<a id="fig-11-3"></a>

![Anomaly detection learns a normal band from history and flags points outside it](../../assets/diagrams/rendered/ch11-anomaly.png)

*Figure 11.3: Anomaly detection learns a normal band from history and flags points outside it*



<a id="sec_11_3_1"></a>

### 11.3.1 Metrics to Watch

**Definition.** Metrics to watch are the measurements of a data set that anomaly detection tracks over time.

**Purpose.** They turn a table into a few time series that a model can learn.

**What it includes.** Row counts per load and per partition. Null and distinct shares per column. Sums and averages of key amounts. Arrival time of each load. Number of sources that contributed. Share of rows in each category. Metadata such as schema and file count. A modest set per table is enough; more metrics mean more false alarms.

**Why it is needed.** A model cannot watch everything. Choosing metrics that reflect how the table fails, such as missing stores or doubled rows, makes the alerts meaningful.

<a id="sec_11_3_2"></a>

### 11.3.2 Statistical Baselines

**Definition.** A statistical baseline is the expected range of a metric derived from its own history.

**Purpose.** It replaces fixed thresholds that nobody can maintain for thousands of tables.

**What it includes.** Simple methods first: a band of median plus or minus a multiple of the deviation over comparable periods. Seasonal comparisons, such as the same weekday over eight weeks. Robust statistics that ignore a few past outliers. A minimum history before the baseline is trusted, often four to eight weeks. Simple baselines explain themselves, which matters when an engineer is woken at night.

**Why it is needed.** Retail data is seasonal by day, week and year. A fixed threshold either fires every Monday or misses a real drop on Saturday. A baseline that knows the weekday fires when Saturday looks like a Tuesday.

<a id="sec_11_3_3"></a>

### 11.3.3 Learned Detectors

**Definition.** A learned detector is a model trained on many metrics and their history to flag unusual combinations.

**Purpose.** It finds anomalies that no single metric reveals.

**What it includes.** Models that forecast each metric and compare the forecast with reality. Models of several metrics together, such as volume and amount per store. Detectors offered by observability services, which learn thresholds without configuration. Every learned detector needs feedback: engineers mark alerts as useful or not, and the model adjusts.

**Why it is needed.** Some faults show only in combinations. Volume can be normal while the share of one country falls to zero. Learned detectors find such cases. They are also harder to explain, so they complement rules and baselines rather than replace them.

<a id="sec_11_3_4"></a>

### 11.3.4 Calendar and Business Events

**Definition.** Calendar and business events are known future causes of unusual data that detection should expect.

**Purpose.** They prevent alerts on days that are unusual by design.

**What it includes.** Public holidays by country and region. Promotions, launches and sales events such as Black Friday. Store openings, closures and refits. Price changes and migrations. A shared calendar, maintained by the business and read by detectors and baselines. Events widen or shift the band for the affected metrics.

**Why it is needed.** On Black Friday, online orders reach five times the average. A detector that does not know the date raises dozens of alerts, and the on-call engineer mutes them all. On that day, a real fault would hide among the false alarms.

<a id="sec_11_3_5"></a>

### 11.3.5 Alert Design

**Definition.** Alert design is the choice of who is told about an anomaly, how and with what context.

**Purpose.** It makes the difference between an alert that leads to action and one that is ignored.

**What it includes.** Routing to the owner of the data set, not to a shared channel. Context in the alert: the metric, its band, recent history, the last change to the pipeline and the downstream assets that depend on it. Grouping of related alerts into one incident. Severity linked to the impact on consumers. Limits on repeats, so that one fault sends one alert. <a href="ch19-dataops-delivery-observability-and-cost.md#sec-dataops-delivery-observability-cost">Chapter 19</a> treats on-call and incidents.

**Why it is needed.** An alert without context starts an investigation from nothing. An alert with lineage and recent changes often names the cause. Good alerts shorten the time from fault to fix more than better detection does.

<a id="tbl-11-3"></a>



Table 11.3: Anomaly detection methods for alerts

| Method | Strength | Weakness | Fits |
|:---|:---|:---|:---|
| Fixed threshold | Simple, explainable | Breaks with seasonality | Hard limits, such as zero rows |
| Seasonal baseline | Handles weekly patterns | Needs weeks of history | Most volume and amount metrics |
| Forecast model | Handles trends and seasons | Less transparent | Key business metrics |
| Multivariate detector | Finds hidden combinations | Needs tuning and feedback | Large estates with many tables |



**Example.** The retailer turned on a learned detector for its 300 most used tables. The first week produced 410 alerts, and the engineers marked 360 as useless. Most fell on regional holidays in three countries. The team fed the shared calendar into the detector and grouped alerts by pipeline run. The second month produced 46 alerts, of which 31 led to a fix. One of them found that a store in Portugal had sent no returns for six weeks, which no rule had foreseen.

> [!WARNING]
>
> ### Common Pitfall
>
> Turning detection on everywhere at once. Thousands of tables with untrained baselines produce a flood of alerts in the first week. Start with the most used tables, give baselines time to learn, and add the calendar before widening the scope.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how anomalies are detected.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Rules and seasonal baselines in house | Few hundred tables, skills available | Explainable and cheap; maintenance grows with tables |
> | Observability service with learned detectors | Thousands of tables, little time | Fast coverage; cost and metadata sent outside |
> | Both, with rules for contracts and learning for the rest | Critical data sets plus a large long tail | Best coverage; two systems to run |

<a id="sec-quarantine-and-circuit-breakers"></a>

## 11.4 Quarantine and Circuit Breakers

A test that fails must do something. Quarantine sets bad records aside. A circuit breaker stops a pipeline before it spreads damage (<a href="#fig-11-4">Figure 11.4</a>).



<a id="fig-11-4"></a>

![A circuit breaker stops publication while quarantine keeps bad rows aside](../../assets/diagrams/rendered/ch11-breaker.png)

*Figure 11.4: A circuit breaker stops publication while quarantine keeps bad rows aside*



<a id="sec_11_4_1"></a>

### 11.4.1 Quarantine of Records

**Definition.** Quarantine is the separation of records that failed a check into a holding area, with the reason, until they are fixed or discarded.

**Purpose.** It lets good records flow while bad ones wait for a decision.

**What it includes.** A quarantine table per data set with the original record, the failed rule, the run and the time. A count of quarantined rows checked against a limit; above it, the whole batch fails. A review queue owned by the data set owner. A path to release fixed records into the next run. An expiry rule, because quarantine is not a second archive. Personal data in quarantine follows the same protection as the main table.

**Why it is needed.** Without quarantine, a team chooses between dropping bad rows silently and failing the whole run. Quarantine is the middle way. It keeps evidence and lets the business decide what a record should have been.

<a id="sec_11_4_2"></a>

### 11.4.2 Circuit Breakers

**Definition.** A circuit breaker is a control that stops a pipeline from publishing when checks show that its output may cause harm.

**Purpose.** It protects consumers by preferring stale data to wrong data.

**What it includes.** Conditions that open the breaker: a blocking check fails, quarantine exceeds its limit, a distribution shifts beyond a band. A state that persists until a person closes it or a later run passes. Consumers keep reading the last good version. An alert to the owner and a status visible to consumers. The rule “stale beats wrong” must be agreed with consumers in advance, because some prefer partial data.

**Why it is needed.** A pipeline that publishes whatever it computed lets one bad source reach every consumer. A breaker contains the damage to a late table. Most consumers accept data that is an hour late. Few accept data that is wrong.

<a id="sec_11_4_3"></a>

### 11.4.3 Write-Audit-Publish

**Definition.** Write-audit-publish is a pattern in which a pipeline writes to a hidden location, audits the result and then makes it visible in one step.

**Purpose.** It ensures that consumers never see an output that has not passed its checks.

**What it includes.** Write the new data to a staging table, a branch or an uncommitted snapshot. Run the publication checks against it. Publish by swapping a pointer, committing the snapshot or merging the branch. If checks fail, discard or keep for inspection. Open table formats support the pattern natively, as <a href="ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">Chapter 10</a> describes. Warehouses support it with views over swapped tables.

**Why it is needed.** Checks that run after the data is visible are always too late for someone. A dashboard refreshed in the minute between write and check shows wrong numbers. Write-audit-publish closes that window.

<a id="sec_11_4_4"></a>

### 11.4.4 Partial Publication

**Definition.** Partial publication is the release of the parts of a batch that passed checks while holding back the parts that failed.

**Purpose.** It keeps most consumers served when a fault affects only one source or partition.

**What it includes.** Partition by source, country or store, with checks per partition. Publication of passing partitions and a flag for missing ones. A completeness indicator that consumers read, such as “212 of 220 stores loaded”. Rules agreed with consumers on whether partial data is acceptable for each use. Finance closings usually refuse partial data; stock displays usually accept it.

**Why it is needed.** One late store should not stop the whole country’s report. Partial publication with a clear indicator keeps the report useful and honest about what is missing.

<a id="sec_11_4_5"></a>

### 11.4.5 Recovering from an Open Breaker

**Definition.** Recovery from an open breaker is the procedure that brings a pipeline back to publishing after a stop.

**Purpose.** It turns a stopped pipeline into a short, routine event rather than a crisis.

**What it includes.** Diagnosis with the failed checks and their context. A fix at the source, in the code or in the thresholds. A rerun for the affected periods, which depends on the idempotent writes of <a href="ch05-ingestion.md#sec-ingestion">Chapter 5</a>. A decision on quarantined records. A note in the incident log, and a new test if the fault was new. Consumers are told when fresh data is back.

**Why it is needed.** A breaker that nobody knows how to close becomes a breaker that someone disables. A written procedure keeps the protection in place when it is inconvenient.

<a id="tbl-11-4"></a>



Table 11.4: Controls that stop bad data

| Control | Acts on | Consumer sees | Needs |
|:---|:---|:---|:---|
| Quarantine | Individual records | Good rows, bad ones missing | Review queue and owner |
| Circuit breaker | Whole publication | Last good version | Agreement that stale beats wrong |
| Write-audit-publish | Each new version | Only audited versions | Staging, branches or snapshots |
| Partial publication | Partitions | Passing parts, completeness flag | Checks per partition |



**Example.** The retailer’s loyalty points pipeline once credited points twice to 41,000 members after a source replayed a day. Members saw doubled balances in the app for a morning. After the fix, the pipeline wrote to a branch of the open table and compared total points issued with the loyalty system. A difference above 0.5 % kept the branch unmerged and opened the breaker. Three months later, the same replay happened. The app showed balances one hour old, and no member noticed.

> [!WARNING]
>
> ### Common Pitfall
>
> Breakers without an owner. A breaker that opens at night and alerts a shared channel stays open until Monday. Every breaker needs a named owner, a procedure and a time within which someone must decide.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what happens when a publication check fails.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Open a circuit breaker, keep the last good version | Wrong data harms customers or money | Safe; data goes stale until fixed |
> | Publish partially with a completeness flag | Consumers can use incomplete data | Most served; consumers must read the flag |
> | Publish and alert | Low impact, fast correction | Fresh; errors reach consumers |

*Developed as a case:* [Every value check passed](https://cesarcastrocuba.github.io/docforge-data-engineering/site/price-pipeline/index.html).

<a id="sec-quality-reporting"></a>

## 11.5 Quality Reporting

Checks produce results. Reporting turns those results into a view of quality that owners, consumers and managers can act on (<a href="#fig-11-5">Figure 11.5</a>).



<a id="fig-11-5"></a>

![Check results flow into scores, reports and decisions, with the retailer’s example](../../assets/diagrams/rendered/ch11-reporting.png)

*Figure 11.5: Check results flow into scores, reports and decisions, with the retailer’s example*



<a id="sec_11_5_1"></a>

### 11.5.1 Storing Check Results

**Definition.** Storing check results means keeping the outcome of every check run in a queryable history.

**Purpose.** It makes quality measurable over time instead of visible only in the moment.

**What it includes.** A results table with data set, check, run, time, outcome, observed value and threshold. Retention long enough to see trends, such as two years. Links to the pipeline run and the version of the code. The same lineage identifiers as <a href="ch14-metadata-lineage-and-catalog-engineering.md#sec-metadata-lineage-catalog-engineering">Chapter 14</a> uses, so that results attach to data sets in the catalog. Results are data, and they deserve their own tests.

**Why it is needed.** Without history, a team cannot answer whether quality improves or decays. It cannot show an auditor that a control ran every day. A results table answers both.

<a id="sec_11_5_2"></a>

### 11.5.2 Quality Scores

**Definition.** A quality score is a summary measure of how well a data set meets its expectations over a period.

**Purpose.** It lets owners and consumers compare data sets and track progress.

**What it includes.** The share of checks passed, weighted by severity. Scores per dimension, such as completeness and timeliness. Scores over a window, such as 30 days, to smooth single failures. A clear method, published with the score. Scores are guides, not targets; a team that games them by deleting checks defeats their purpose.

**Why it is needed.** Consumers want to know whether a table is safe to use. A score with its dimensions answers in a glance. Managers want to know where to invest. A ranking by score and usage points there.

<a id="sec_11_5_3"></a>

### 11.5.3 Service Levels for Data

**Definition.** A service level for data is a measured promise about freshness, completeness or accuracy, with a target and a period.

**Purpose.** It turns quality from an opinion into a commitment that can be checked.

**What it includes.** Indicators such as the share of days on which the table was fresh by 06:00. Objectives such as 99 % of days in a quarter. Error budgets that allow some failures and trigger action when spent. Service levels are agreed in the contract of <a href="ch12-data-contracts-in-code.md#sec-data-contracts-in-code">Chapter 12</a> and reported here. They follow the practice of service level objectives described in site reliability engineering.

**Why it is needed.** “The data should be fresh” invites endless debate. “Fresh by 06:00 on 99 % of days” can be measured and met. When it is missed, the error budget tells the team to stop adding features and fix reliability.

<a id="sec_11_5_4"></a>

### 11.5.4 Reports for Owners and Consumers

**Definition.** Reports for owners and consumers are views of quality tailored to the decisions each group takes.

**Purpose.** They put the right detail in front of the right person.

**What it includes.** Owners see failing checks, open quarantine, breakers and trends for their data sets. Consumers see a badge in the catalog with score, last check and known issues. Management sees scores of critical data sets and their direction. Each report links to the evidence, so that a figure can be traced to the checks behind it.

**Why it is needed.** One dashboard for everyone serves nobody. Owners drown in summaries, and managers drown in details. Reports shaped by audience are read.

<a id="sec_11_5_5"></a>

### 11.5.5 Quality Incidents and Learning

**Definition.** A quality incident is an event in which wrong, late or missing data reached or nearly reached consumers.

**Purpose.** Treating such events as incidents makes the organization learn from them.

**What it includes.** A severity scale tied to consumer impact. A short review after each significant incident: what happened, how it was found, why checks missed it and what changed. A new or adjusted check for every incident. A count of incidents found by checks against those found by consumers. The last ratio is the most honest measure of a quality programme.

**Why it is needed.** If consumers find most faults, the checks are in the wrong place or measure the wrong thing. Counting who found each fault shows whether the programme works. Reviews turn each fault into a permanent protection.

<a id="tbl-11-5"></a>



Table 11.5: Quality reports by audience

| Report | Audience | Shows | Frequency |
|:---|:---|:---|:---|
| Owner dashboard | Data set owners | Failing checks, quarantine, breakers | Live |
| Catalog badge | Consumers | Score, last check, known issues | Per run |
| Service level report | Owners and consumers | Objectives met, error budget | Monthly |
| Quality review | Chief data officer | Critical data sets, incidents, trends | Quarterly |



**Example.** In its first quarter of reporting, the retailer found that consumers had discovered 64 % of quality incidents. The figure surprised the platform team, which had believed its checks were thorough. Reviews showed that most missed faults were volume problems and late sources. The team added volume bands and freshness checks to the 60 critical data sets. Four quarters later, checks found 81 % of incidents first. The chief data officer reported the ratio to the board every quarter.

> [!WARNING]
>
> ### Common Pitfall
>
> Scores as targets. When teams are judged by their score, some delete hard checks. Publish scores with the number of checks and the share of incidents found by checks. A score rising while incidents stay level is a warning sign.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how quality is reported.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Scores per data set in the catalog | Many consumers choose among tables | Easy to read; can be gamed |
> | Service levels with error budgets | Critical data sets with contracts | Clear commitments; needs measurement discipline |
> | Incident ratio found by checks | Judging the programme as a whole | Honest; slow to move |

<a id="sec-day-prices-doubled"></a>

## 11.6 Worked Example — The Day Prices Doubled

**Context and constraints.** The retailer’s web shop read prices from a price table in the lakehouse, refreshed every 15 minutes. The pipeline joined the base price list with active promotions per country. It had unit tests for the promotion rules and value checks on every price: not null, positive, below 50,000 euros. It had no volume or distribution check. On a Wednesday morning, a supplier change in one country left two promotion rows for each affected product. The join doubled the rows, and a later aggregation summed them. About 11,800 sellable variants showed double prices for 2 hours 40 minutes. Every value check passed. A customer service agent noticed after three complaints. By then, 214 orders had been placed. Most customers kept their orders at the correct price, with a refund of the difference and a voucher. The others cancelled with a larger voucher. The cost was about 31,000 euros.

**Alternatives considered.** The review discussed three responses.

<a id="tbl-11-6"></a>



Table 11.6: Options considered after the price error

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Fix the join and add a uniqueness test | Quick, targets the cause | Kept, but not enough: the next fault would be different |
| Manual approval of every price publication | Human judgment | Rejected: 96 publications a day, approval would become a click |
| Distribution checks and a circuit breaker on publication | Catches unforeseen faults by their effect | Chosen, together with the uniqueness test |



**Outcome.** The pipeline gained a uniqueness check on product and country after each join. It gained a distribution check that compares each new price with the last published one. If more than 2 % of prices move by more than 30 % in one run, the breaker opens. The web shop keeps the last good prices, and the pricing owner is paged. Planned price campaigns announce themselves in the shared calendar and raise the limit for their run.

<a id="tbl-11-7"></a>



Table 11.7: The price pipeline before and after one year

| Measure | Before | After one year |
|:---|:---|:---|
| Checks on the price pipeline | 9 | 23 |
| Faults reaching the web shop | 3 in the year before | 0, and one 50-minute gap caused by the breaker |
| Breaker openings | n/a | 8: 5 real faults, 2 campaigns, 1 launch |
| Mean time to detect a price fault | ~2 h | under 15 min |
| Planned campaigns blocked by mistake | n/a | 2, both missing from the calendar |





<a id="fig-11-6"></a>

![The price pipeline after the change: its checks, the breaker rule, the owner, and the launch fault. Dashed: fix path; dotted: optional input.](../../assets/diagrams/rendered/ch11-retailer-prices.png)

*Figure 11.6: The price pipeline after the change: its checks, the breaker rule, the owner, and the launch fault. Dashed: fix path; dotted: optional input.*



**Costs and measures.** The work took three weeks of one engineer and a pricing analyst. The distribution check adds about 40 seconds to each run. The breaker opened eight times in the first year. Five openings were real faults, including a currency file with rates inverted. Two were planned campaigns that someone forgot to enter in the calendar; both were released within 20 minutes after the owner confirmed them. The eighth came at a country launch, described below (<a href="#fig-11-6">Figure 11.6</a>).

**Failure scenario.** In the tenth month, a new country joined the web shop. Its prices were loaded for the first time, so every price “moved” from nothing to a value. The breaker opened on the launch morning, and the country’s shop showed no prices for 50 minutes. The check had treated a new product as a price change of infinite size. The team changed the rule: new products are checked against the range rules and a sample review, not against the last price. Launches now enter the calendar like campaigns. The lesson was that a breaker needs to know the difference between a change and a beginning.

> [!NOTE]
>
> ### Review Checklist — Data Testing and Quality Engineering
>
> - □ Code tests run on every change, and data tests run on every batch.
> - □ Each check names its owner, its severity and the requirement it protects.
> - □ Volume, distribution and freshness checks cover every critical data set.
> - □ Checks sit as close as possible to the step that could cause the fault.
> - □ Anomaly detection reads a shared business calendar.
> - □ Quarantine has an owner, a limit and an expiry.
> - □ Customer-facing publications pass through write-audit-publish and a breaker.
> - □ Check results are stored, scored and reported by audience.
> - □ Every quality incident produces a new or adjusted check.
> - □ The share of incidents found by checks is measured and reported.

*Developed as a case:* [Every value check passed](https://cesarcastrocuba.github.io/docforge-data-engineering/site/price-pipeline/index.html).

<a id="sec_11_7"></a>

## 11.7 Chapter Review

<a id="sec_11_7_1"></a>

### 11.7.1 Key Takeaways

- Tests of code catch engineers’ mistakes; tests of data catch the world’s surprises.
- Every check needs an owner, a severity and an action; warnings without a date are noise.
- Volume and distribution checks catch faults that every value rule passes.
- Freshness is the cheapest check and finds pipelines that stopped silently.
- Anomaly detection finds the unforeseen, but only with history and a business calendar.
- Stale beats wrong: breakers and write-audit-publish keep bad outputs from consumers.
- Measure the share of incidents found by checks rather than by consumers.

<a id="sec_11_7_2"></a>

### 11.7.2 Review Questions

1.  Why does a pipeline need both tests of code and tests of data (<a href="#sec-tests-in-pipelines">Section 11.1</a>)?
2.  Which kind of expectation would have caught the doubled prices, and why did value checks miss them (<a href="#sec-expectations-and-assertions">Section 11.2</a>)?
3.  How does a business calendar change the alerts of an anomaly detector (<a href="#sec-anomaly-detection">Section 11.3</a>)?
4.  When is partial publication better than an open circuit breaker (<a href="#sec-quarantine-and-circuit-breakers">Section 11.4</a>)?
5.  Why did the price breaker block a country launch, and how was the rule changed (<a href="#sec-day-prices-doubled">Section 11.6</a>)?

<a id="sec_11_8"></a>

## 11.8 Further Reading

<!-- library:further-reading ch11 -->

- Reis, J. and Housley, M. *Fundamentals of Data Engineering*. O’Reilly Media, 2022.
- Moses, B., Gavish, L. and Vorwerck, M. *Data Quality Fundamentals*. O’Reilly Media, 2022.
- Schelter, S. et al. “Automating Large-Scale Data Quality Verification”. *Proceedings of the VLDB Endowment* 11(12), 2018.
- Betsy Beyer, Chris Jones, Jennifer Petoff and Niall Richard Murphy (eds.). *Site Reliability Engineering: How Google Runs Production Systems*. O’Reilly Media, 2016.
- Redman, T. C. *Data Driven: Profiting from Your Most Important Business Asset*. Harvard Business Press, 2008.
- Breck, E. et al. “Data Validation for Machine Learning”. *Proceedings of SysML*, 2019.
- Amazon Web Services Labs. *Deequ*. github.com/awslabs/deequ.
- Great Expectations. *GX Core Documentation*. docs.greatexpectations.io.
- Union.ai. *Pandera Documentation*. pandera.readthedocs.io.
- Soda. *Soda Core and Soda Cloud Documentation*. docs.soda.io.
- dbt Labs. *Data Tests*. docs.getdbt.com.
- SQLMesh project. *SQLMesh*. Linux Foundation. github.com/SQLMesh/sqlmesh.
- Anomalo. *Product Documentation*. anomalo.com.
- Bigeye. *Documentation*. docs.bigeye.com.
- Monte Carlo. *Documentation*. docs.getmontecarlo.com.

<!-- /library -->

---

← [10. Building on Open Table Formats](ch10-building-on-open-table-formats.md) · [Contents](../../README.md) · [12. Data Contracts in Code](ch12-data-contracts-in-code.md) →
