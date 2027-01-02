← [8. Stream Processing](ch08-stream-processing.md) · [Contents](../../README.md) · [10. Building on Open Table Formats](ch10-building-on-open-table-formats.md) →

<a id="sec-orchestration-and-workflows"></a>

# 9. Orchestration and Workflows

At three in the morning, a job starts because the clock says so. Its input was supposed to be ready at two, but tonight it is not. The job runs anyway, processes yesterday’s half-loaded data and reports success. By eight, a report shows sales down 40 % in one country, and the morning is spent explaining a number that was never true. Orchestration exists to prevent that morning. It runs steps when their inputs are ready, in the right order, with retries for failures that pass and alerts for those that do not. It also reruns the past when the past was wrong. This chapter covers directed graphs and schedulers and the tools that run them. It then treats dependencies and backfills, failure handling and retries, and pipelines driven by events instead of clocks. The *Software Architecture Handbook* ([Section 15.4](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch15-distributed-workflows-resilience.md#sec-timeouts-retries-breakers)) treats timeouts and retries between services. Here they apply to pipelines that run for hours. The *Data Architecture Handbook*, [Chapter 22 (Data Operations and Observability)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch22-data-operations-observability.md#sec-data-operations-observability), places orchestration among the platform’s operations. The closing example untangles the retailer’s night batch and shows what an unlimited backfill does to a warehouse.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Jobs start at fixed times and hope that their inputs are ready.
> - Nobody can draw the dependencies between the night’s jobs.
> - Reruns of past days are done by hand, one by one.
> - Failures stop the whole night, or pass unnoticed.
> - Pipelines wait for files and events by polling in loops.

> [!TIP]
>
> ### Key Takeaway
>
> Orchestrate by data, not by clock. Declare what each step needs and produces, and let the orchestrator start it when that is ready. Make every step safe to rerun. Limit how much any run can take from shared systems.

<a id="sec-directed-graphs-schedulers"></a>

## 9.1 Directed Graphs and Schedulers

A pipeline is a graph of steps with dependencies. A scheduler decides when the graph runs (<a href="#fig-9-1">Figure 9.1</a>).



<a id="fig-9-1"></a>

![A directed acyclic graph of pipeline steps with a schedule and a sensor, with the retailer’s example](../../assets/diagrams/rendered/ch09-dag.png)

*Figure 9.1: A directed acyclic graph of pipeline steps with a schedule and a sensor, with the retailer’s example*



<a id="sec_9_1_1"></a>

### 9.1.1 Directed Acyclic Graphs

**Definition.** A directed acyclic graph is a set of steps connected by dependencies that point in one direction and never form a loop.

**Purpose.** It expresses which steps must finish before others can start.

**What it includes.** Nodes are tasks: extracting a source, running a model, publishing a table. Edges say “this needs that”. The absence of cycles guarantees that an order exists. Independent branches run in parallel. A graph has a name, an owner, a schedule or trigger, and parameters such as the period it processes. Graphs are defined in code, reviewed and versioned like any other code.

**Why it is needed.** Jobs chained by start times encode dependencies implicitly. When one runs late, the next runs on old data. A graph makes dependencies explicit, so that a late step delays its consumers instead of corrupting them.

<a id="sec_9_1_2"></a>

### 9.1.2 Schedules and Data Intervals

**Definition.** A schedule defines when a graph runs, and a data interval defines which period of data each run processes.

**Purpose.** Separating the two makes runs reproducible and backfills possible.

**What it includes.** A daily schedule at 02:00 starts a run for the previous day’s interval. The run receives the interval as a parameter and processes exactly that period. A run for 14 March processes 14 March, whether it runs on 15 March or a year later. Time zones are explicit, because “yesterday” differs between countries. Schedules can be cron expressions, fixed intervals or data-aware triggers.

**Why it is needed.** Code that computes “yesterday” from the current clock produces different results when rerun. It cannot process a past day without editing code. Passing the interval as a parameter fixes both.

<a id="sec_9_1_3"></a>

### 9.1.3 Tasks and Operators

**Definition.** A task is one unit of work in a graph. An operator or asset definition is the template that defines what a task does.

**Purpose.** They standardize common work and keep task definitions short.

**What it includes.** Tasks that run SQL, start a Spark job, call a transformation framework, copy files or call an interface. Each task has inputs, outputs, retries, timeouts and resources. Tasks should be small enough to retry cheaply and large enough to avoid overhead. Heavy work runs on processing engines. The orchestrator coordinates and does not compute.

**Why it is needed.** Orchestrators that run heavy transformations in their own workers become bottlenecks and single points of failure. Keeping the orchestrator thin, as a coordinator of work done elsewhere, keeps it stable.

<a id="sec_9_1_4"></a>

### 9.1.4 Task-Centric and Asset-Centric Models

**Definition.** A task-centric model describes pipelines as tasks to run, and an asset-centric model describes them as data assets to keep up to date.

**Purpose.** The model shapes how engineers think about freshness, lineage and reruns.

**What it includes.** In task-centric orchestration, the graph lists jobs, and data is a side effect. In asset-centric orchestration, the graph lists tables, files and models, with the code that produces each. The orchestrator knows which assets are stale and which need rebuilding. Lineage and freshness come naturally. Both models can express the same pipelines, and many tools support elements of both.

**Why it is needed.** Consumers care about data, not jobs. “Is the margin table current?” is easier to answer when the orchestrator thinks in tables. Teams choosing a tool should know which model it favors.

<a id="sec_9_1_5"></a>

### 9.1.5 Parameters and Templating

**Definition.** Parameters are values passed to a graph or task at run time, and templating inserts them into commands and queries.

**Purpose.** They let one definition serve many periods, environments and sources.

**What it includes.** The data interval, the environment, the source name and flags for full refreshes. Templates that render these into SQL, paths and commands. Defaults for scheduled runs, overrides for manual ones. Parameters recorded with each run, so that the team knows exactly what ran.

**Why it is needed.** Copying a graph for each source or environment multiplies code and drift. One parameterized graph is changed once. The risk is templating so clever that nobody can tell what a task will run, which logging of the rendered command prevents.

<a id="sec_9_1_6"></a>

### 9.1.6 Idempotent and Deterministic Tasks

**Definition.** An idempotent task produces the same outputs when rerun with the same parameters. A deterministic task produces the same outputs from the same inputs.

**Purpose.** Together they make reruns, retries and backfills safe and predictable.

**What it includes.** Writes that replace the partition of the run’s interval rather than appending. No reads of the current clock, random values without a seed or “latest” versions of inputs that change between runs. Inputs pinned to the interval, or to a table version where the table format supports it, as <a href="ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">Chapter 10</a> shows. Outputs written to a staging location and switched at the end. Side effects, such as sending e-mails or calling external systems, guarded so that a rerun does not repeat them.

**Why it is needed.** An orchestrator retries tasks automatically, and engineers rerun them by hand. A task that is not idempotent duplicates data on every retry. A task that is not deterministic gives a different answer each time, and nobody can tell which one is right. Both properties are cheap to build in from the start and expensive to add later.

<a id="sec_9_1_7"></a>

### 9.1.7 Graph Design

**Definition.** Graph design decides how work is divided into graphs and tasks and how graphs relate.

**Purpose.** It keeps pipelines understandable and independent.

**What it includes.** One graph per data product or domain flow, not one graph for everything. Tasks of moderate size that can be retried alone. Cross-graph dependencies through data, such as waiting for a table’s new partition, not through direct calls between graphs. Naming that says what a graph produces. A short description and an owner on each graph.

**Why it is needed.** A single graph of 2,000 tasks fails as a whole, renders slowly and has no single owner. Many small graphs that depend on data can be owned, changed and rerun separately.

**Example.** The retailer’s first orchestrated graph for sales had 180 tasks, one per country and step. A failure in one country’s task, often caused by a single store, blocked the whole graph’s downstream steps. The team restructured it into one task per step that processed all stores, with store-level failures written to quarantine. The graph shrank to 12 tasks, and a single store’s bad file no longer delayed the country.

> [!WARNING]
>
> ### Common Pitfall
>
> Computing “yesterday” inside the code. A job that asks the clock for yesterday cannot be rerun for last Tuesday. Pass the data interval as a parameter from the orchestrator, always.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how pipelines are modeled in the orchestrator.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Task-centric graphs | Existing jobs, mixed work beyond data | Familiar; freshness of data is indirect |
> | Asset-centric definitions | Data products, strong lineage needs | Data-first view; requires adapting habits |
> | Mixed, assets for data and tasks for operations | Varied workloads | Flexible; two styles to teach |

<a id="sec-orchestration-tools"></a>

## 9.2 Orchestration Tools

Orchestrators differ in model, operation and integration. Most teams use one main orchestrator for data pipelines (<a href="#fig-9-2">Figure 9.2</a>).



<a id="fig-9-2"></a>

![The parts of an orchestrator](../../assets/diagrams/rendered/ch09-orchestrator.png)

*Figure 9.2: The parts of an orchestrator*



<a id="sec_9_2_1"></a>

### 9.2.1 What an Orchestrator Does

**Definition.** An orchestrator schedules graphs, starts tasks, tracks their state, retries failures and records history.

**Purpose.** It is the control system of a data platform.

**What it includes.** A scheduler that decides which runs and tasks are due. Executors that start tasks on workers, containers or external services. A metadata store with the state and history of every run. An interface for operators to see, rerun and mark tasks. Alerts and notifications. Integrations with processing engines, storage, transformation frameworks and catalogs.

**Why it is needed.** Without an orchestrator, the same functions exist in scattered scripts, cron tables and memory. An orchestrator centralizes them and records what happened, which is the first thing anyone asks after an incident.

<a id="sec_9_2_2"></a>

### 9.2.2 Workflow Orchestrators for Data

**Definition.** A workflow orchestrator for data is a tool designed to run data pipelines as graphs with schedules, dependencies and backfills.

**Purpose.** It provides the features data teams need without building them.

**What it includes.** Graph definitions in a general-purpose language, often Python. Rich libraries of integrations. Data intervals and backfills as first-class concepts. Some tools center on assets and data awareness, others on tasks. Open-source tools can be run in house or bought as managed services.

**Why it is needed.** General job schedulers lack data intervals, backfills and data-aware triggers. Teams that use them for data end up writing those features themselves.

<a id="sec_9_2_3"></a>

### 9.2.3 Cloud Workflow Services and Container Workflows

**Definition.** Cloud workflow services and container workflow engines coordinate steps as managed state machines or as containers on a cluster.

**Purpose.** They suit pipelines that are part of wider application or infrastructure flows.

**What it includes.** State machine services that call cloud functions and services with retries and branches. Data integration services with visual pipeline designers. Workflow engines that run each step as a container on a container orchestrator. They integrate tightly with their platform. They often lack data intervals and backfills, which must be built on top.

**Why it is needed.** A pipeline that mostly calls services of one cloud can be simplest in that cloud’s workflow service. A pipeline that must run across platforms, or that needs backfills, usually fits a data orchestrator better.

<a id="sec_9_2_4"></a>

### 9.2.4 Durable Execution

**Definition.** Durable execution lets a workflow’s code run as if it never failed. The engine records each step and resumes after crashes.

**Purpose.** It suits long-running, stateful processes with many external calls.

**What it includes.** Workflows written as ordinary functions. Each call to an external activity is recorded. After a crash, the engine replays the record and continues from the last completed step. Timers can wait for days. Such engines are used for business processes and increasingly for agents and data operations that call many services.

**Why it is needed.** Data pipelines are usually batch graphs, where classic orchestrators fit. Some processes, such as onboarding a new source with approvals and long waits, look more like business workflows. Durable execution handles them without a tangle of state tables.

<a id="tbl-9-1"></a>



Table 9.1: Market examples of orchestrators (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Open-source data orchestrators | <span data-product="apache-airflow">Apache Airflow</span>, <span data-product="dagster">Dagster</span>, <span data-product="prefect">Prefect</span> | Graphs in Python; Dagster centers on assets, and Airflow 3 added assets and versioned graphs; run in house or as a service |
| Managed orchestration services | <span data-product="amazon-mwaa">Amazon Managed Workflows for Apache Airflow</span>, <span data-product="astronomer">Astronomer</span>, Dagster+, <span data-product="google-cloud-composer">Google Cloud Composer</span>, Prefect Cloud | Operated by a provider; upgrades and scaling handled |
| Cloud workflow and integration services | <span data-product="aws-step-functions">AWS Step Functions</span>, <span data-product="azure-data-factory">Azure Data Factory</span>, <span data-product="google-cloud-workflows">Google Cloud Workflows</span> | State machines or visual pipelines native to one cloud |
| Container workflows and durable execution | <span data-product="argo-workflows">Argo Workflows</span>, <span data-product="temporal">Temporal</span> | Steps as containers on Kubernetes; workflows that resume after failures |



Examples, not recommendations; check the provider’s current documentation.

<a id="sec_9_2_5"></a>

### 9.2.5 Running the Orchestrator

**Definition.** Running the orchestrator means operating it as a critical production service.

**Purpose.** It keeps the platform’s control system available and trustworthy.

**What it includes.** High availability for the scheduler and metadata store. Backups of the metadata store, which holds the history needed after incidents. Separate environments for development and production. Capacity for peaks, such as the start of the night. Upgrades planned and tested. Access control, because whoever controls the orchestrator can run code with the platform’s credentials.

**Why it is needed.** When the orchestrator is down, nothing runs. When its metadata is lost, nobody knows what ran. An orchestrator deserves the same operational care as the databases it coordinates.

<a id="sec_9_2_6"></a>

### 9.2.6 Choosing an Orchestrator

**Definition.** Choosing an orchestrator means selecting the control system that the platform will depend on for years.

**Purpose.** It balances features, skills, operation and fit with the platform.

**What it includes.** Criteria: model (tasks or assets), language, data intervals and backfills, integrations with the team’s engines and frameworks, observability, multi-team support, managed options, license and community. A trial with three real pipelines, including a backfill and a failure, shows more than a feature list.

<a id="tbl-9-2"></a>



Table 9.2: Criteria for choosing an orchestrator

| Criterion | Question | Warning sign |
|:---|:---|:---|
| Data intervals | Does each run know the period it processes? | Only cron times, no interval |
| Backfills | Can a range of past periods be rerun safely? | Manual loops in scripts |
| Data awareness | Can a run start when data is ready? | Polling loops written by teams |
| Multi-team | Can teams own graphs independently? | One shared repository and deployment |
| Operation | Who runs it, and how are upgrades done? | No backup of run history |



**Why it is needed.** Orchestrators are hard to replace, because every pipeline is defined in their terms. A deliberate choice, tested with real pipelines, saves a painful migration later.

**Example.** The retailer ran three schedulers: the old warehouse’s, a cron server for Hadoop jobs and a cloud integration service bought by the online division. The platform team chose one open-source data orchestrator, operated as a managed service. Migration took ten months. The cloud integration service stayed for two pipelines that only moved files between cloud services.

> [!WARNING]
>
> ### Common Pitfall
>
> Heavy work inside the orchestrator. Running large transformations in the orchestrator’s own workers makes it slow and fragile. Keep it a coordinator, and send heavy work to engines built for it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how the orchestrator is operated.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Managed service | Small platform team, standard needs | Little operation; less control over versions |
> | Self-hosted on the platform | Special integrations or data location rules | Control; the team runs a critical service |
> | Platform’s built-in scheduling | Few pipelines, one platform | Simplest; limited across platforms |

<a id="sec-dependencies-backfills"></a>

## 9.3 Dependencies and Backfills

Dependencies decide when a step can run. Backfills rerun the past. Both need care with shared systems (<a href="#fig-9-3">Figure 9.3</a>).



<a id="fig-9-3"></a>

![A backfill reruns past intervals with limited concurrency](../../assets/diagrams/rendered/ch09-backfill.png)

*Figure 9.3: A backfill reruns past intervals with limited concurrency*



<a id="sec_9_3_1"></a>

### 9.3.1 Data Dependencies

**Definition.** A data dependency makes a step wait until the data it needs is available and complete.

**Purpose.** It replaces assumptions about timing with facts about data.

**What it includes.** Waiting for a partition of an upstream table, a file with its completeness marker or an event that announces new data. Upstream assets updated by other graphs, watched through the orchestrator or the catalog. Completeness checks, not just existence: a partition with 10 % of its usual rows is not ready. Deadlines that raise an alert when data does not arrive in time.

**Why it is needed.** A step that starts because a file exists may read half a file. A step that starts because a partition exists may read an empty one. Dependencies on completeness, with deadlines, catch late and partial data before it spreads.

<a id="sec_9_3_2"></a>

### 9.3.2 Sensors and Their Costs

**Definition.** A sensor is a task that waits for a condition, such as a file arriving or a partition appearing.

**Purpose.** It lets graphs wait for external data.

**What it includes.** Sensors poll at intervals or wait for notifications. A polling sensor occupies a worker while it waits, unless it runs in a mode that releases resources between checks. Timeouts end the wait and raise an alert. Event-driven triggers, described in <a href="#sec-event-driven-pipelines">Section 9.5</a>, avoid polling altogether.

**Why it is needed.** Hundreds of sensors polling every minute can exhaust the orchestrator’s workers and delay real work. Sensors that release resources, sensible intervals and event triggers keep waiting cheap.

<a id="sec_9_3_3"></a>

### 9.3.3 Cross-Team Dependencies

**Definition.** Cross-team dependencies connect pipelines owned by different teams.

**Purpose.** They let teams build on each other’s data without coupling their code.

**What it includes.** Dependencies on published data assets, such as a data product’s table, not on another team’s internal tasks. Contracts that define freshness and completeness, as <a href="ch12-data-contracts-in-code.md#sec-data-contracts-in-code">Chapter 12</a> describes. Notifications from producers when data is ready. Visibility in the catalog of who depends on what.

**Why it is needed.** A graph that triggers another team’s internal task breaks whenever that team refactors. Dependencies on published data survive refactoring, because the interface is the data.

<a id="sec_9_3_4"></a>

### 9.3.4 Backfills

**Definition.** A backfill runs a graph for a range of past intervals.

**Purpose.** It fills gaps, applies fixes to history and initializes new pipelines.

**What it includes.** A range of intervals, run in order or in parallel. Each run processes its interval independently, if the pipeline is designed that way, as Chapters <a href="ch05-ingestion.md#sec-ingestion">5</a> and <a href="ch06-transformation-and-elt.md#sec-transformation-and-elt">6</a> recommend. Concurrency limits control how many intervals run at once. Backfills write to the same targets as normal runs, replacing partitions. They are announced to consumers when history will change.

**Why it is needed.** Backfills are where weak designs show. A pipeline that depends on the previous run’s state must backfill day by day. One that reads “now” processes the wrong period. One that appends duplicates. A pipeline is not finished until it has been backfilled successfully.

<a id="sec_9_3_5"></a>

### 9.3.5 Concurrency Limits and Pools

**Definition.** Concurrency limits cap how many runs or tasks execute at once, and pools share a limited capacity among tasks that use the same resource.

**Purpose.** They protect shared systems from being overwhelmed.

**What it includes.** Limits per graph on active runs. Limits per task on parallel instances. Pools per source system, such as “warehouse database: 4 slots”, shared by all graphs that read from it. Priorities so that daily runs go before backfills. Quotas per team on shared compute.

``` yaml
# Orchestration settings, in a neutral form; each tool has its own syntax.
pools:
  warehouse_db_replica: {slots: 4, owner: warehouse-team}   # agreed with the owner
graphs:
  stock_snapshot:
    schedule: daily
    max_active_runs: 2            # backfills run two intervals at a time
    tasks:
      extract_stock:
        pool: warehouse_db_replica
        priority: 10              # nightly runs go before backfills (priority 1)
        params: {interval_start: "{{ data_interval_start }}",
                 interval_end: "{{ data_interval_end }}"}
```

**Why it is needed.** An orchestrator that can start a hundred tasks at once will. Without pools, a backfill competes with the normal night and with the source’s own users. The closing example of this chapter shows how far that can go.

<a id="sec_9_3_6"></a>

### 9.3.6 Reruns and Clearing

**Definition.** Rerunning or clearing tasks resets their state so that the orchestrator runs them again, optionally with their downstream tasks.

**Purpose.** It recovers from failures and applies fixes to recent runs.

**What it includes.** Clear a failed task to retry it. Clear a task and its descendants when its output changed. Mark a task as successful only when its output was produced another way, with a note. All actions are recorded with the person and reason. Runbooks describe when to use which.

**Why it is needed.** Manually marking tasks as successful to “get the night going” hides missing data downstream. Recorded clearing with reasons keeps the history honest.

**Example.** The retailer’s new margin model needed 18 months of history. The backfill was planned as 78 weekly intervals, eight at a time, during weekends. It finished in three weekends. A comparison with the old model, week by week, found differences in five weeks, all traced to known corrections. Consumers had been told which weeks would change and when.

> [!WARNING]
>
> ### Common Pitfall
>
> Backfills without announcements. Changing history surprises consumers whose reports suddenly show different numbers for past periods. Announce backfills to the owners of downstream assets, with the periods and the reason.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how cross-team pipelines wait for each other.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Wait on published data with completeness checks | Teams own separate graphs | Loose coupling; checks must be defined |
> | Trigger downstream graphs from upstream | Same team, tightly linked steps | Fast; couples graphs |
> | Fixed time windows agreed between teams | Legacy, no data awareness | Simple; fragile when anything is late |

*Developed as a case:* [Nothing failed, everything was late](https://cesarcastrocuba.github.io/docforge-data-engineering/site/night-batch/index.html).

<a id="sec-failure-handling-retries"></a>

## 9.4 Failure Handling and Retries

Pipelines fail. Good orchestration distinguishes failures that pass from failures that need people, and handles each accordingly (<a href="#fig-9-4">Figure 9.4</a>).



<a id="fig-9-4"></a>

![From a failure to retry, alert or skip](../../assets/diagrams/rendered/ch09-failures.png)

*Figure 9.4: From a failure to retry, alert or skip*



<a id="sec_9_4_1"></a>

### 9.4.1 Transient and Permanent Failures

**Definition.** Transient failures pass on their own, such as network timeouts, and permanent failures repeat until someone acts, such as a schema change.

**Purpose.** Classifying them decides whether to retry or to alert.

**What it includes.** Transient failures include timeouts, throttling, temporary unavailability and preempted machines. Permanent failures include missing permissions, bad data, schema changes and bugs. Error messages and codes often indicate the class. Retrying permanent failures wastes time and may harm sources. Alerting on transient ones wakes people for nothing.

**Why it is needed.** Many teams retry everything three times. Permanent failures then take three times as long to reach a person, and transient failures that need four tries still fail. Classification makes retries useful.

<a id="sec_9_4_2"></a>

### 9.4.2 Retries with Backoff

**Definition.** Retries with backoff repeat a failed task after increasing delays, often with random jitter.

**Purpose.** They recover from transient failures without overwhelming the system that failed.

**What it includes.** A maximum number of attempts. Delays that grow, such as doubling each time. Random jitter that spreads retries of many tasks, so they do not all hit the source at once. Retries only for idempotent tasks. Total time limits so that retries do not run past the point where results are useful.

**Why it is needed.** Retries without backoff or jitter turn a brief outage into a storm. A thousand tasks retrying at the same second can keep a recovering service down. Backoff with jitter is a small setting with a large effect.

<a id="sec_9_4_3"></a>

### 9.4.3 Timeouts

**Definition.** A timeout ends a task that runs longer than a set limit.

**Purpose.** It stops hung tasks from blocking the pipeline indefinitely.

**What it includes.** Timeouts per task, set from observed runtimes with margin, such as three times the median. Separate timeouts for connections and for whole tasks. Service level alerts that fire before the timeout, when a task is unusually slow. Clean-up of resources held by timed-out tasks.

**Why it is needed.** A task without a timeout that hangs on a lock can hold up a night. Timeouts make hangs visible as failures, which can be retried or alerted.

<a id="sec_9_4_4"></a>

### 9.4.4 Partial Failures and Quarantine

**Definition.** A partial failure affects some records or units of a run while others succeed.

**Purpose.** Handling it lets good data flow while bad data is held.

**What it includes.** Units such as stores, files or sources processed independently. Failed units written to quarantine with reasons, as <a href="ch05-ingestion.md#sec-ingestion">Chapter 5</a> describes. Thresholds: if more than a set share fails, the whole run fails. Downstream steps informed of which units are missing, so that they can flag incomplete results.

**Why it is needed.** A night that stops because one of 220 stores sent a bad file punishes 219 stores. A night that ignores the missing store reports wrong totals without saying so. Quarantine with thresholds and flags handles both.

<a id="sec_9_4_5"></a>

### 9.4.5 Alerts and Ownership

**Definition.** Alerts notify the owner of a pipeline when a failure or delay needs action.

**Purpose.** They bring failures to people who can fix them, at the right speed.

**What it includes.** Alerts routed by graph ownership to teams, not to a shared inbox. Severity from the importance of the data set and its consumers. Context in the alert: what failed, the error, recent changes and a runbook link. Quiet hours for non-critical pipelines. Escalation when an alert is not acknowledged.

**Why it is needed.** Alerts that go to everyone are read by no one. Alerts without context send people searching for basics at three in the morning. Owned, contextual alerts turn a failure into a fix.

<a id="sec_9_4_6"></a>

### 9.4.6 Service Levels for Pipelines

**Definition.** A pipeline service level defines when its outputs must be ready and how often that promise may be missed.

**Purpose.** It turns “the night batch” into commitments that can be monitored.

**What it includes.** A deadline per output, such as “margin ready by 06:30 on business days”. A target, such as 99 % of days. Measurement of actual readiness. Alerts when a run will probably miss its deadline, based on progress. Reports of service level attainment to consumers.

<a id="tbl-9-3"></a>



Table 9.3: Service levels for the main pipelines

| Data set | Deadline | Target | Consumer |
|:---|:---|:---|:---|
| Daily sales by store | 06:00 | 99 % of days | Store managers |
| Margin by product and week | 06:30 | 98 % of business days | Merchandising |
| Available stock | 60 s after a sale | 95th percentile | Web shop, app |
| Finance close extract | 3rd working day, 12:00 | 100 % | Finance |



**Why it is needed.** Without service levels, every delay is a crisis or none is. With them, teams know which failures to fix at night and which can wait for the morning.

**Example.** The retailer’s ingestion of 48 software-as-a-service tools hit rate limits every Monday morning, when many connectors ran together. Tasks failed and were retried at once, hitting the limits again. Retries were changed to exponential backoff with jitter, and a pool limited concurrent calls per provider. Monday failures fell from about 30 to two, and runs finished earlier than before.

> [!WARNING]
>
> ### Common Pitfall
>
> Retrying bad data. A task that fails on a malformed file will fail on every retry, each time loading the source again. Classify the error, and send data errors to quarantine and alerts instead of retries.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what happens when a critical step fails at night.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Stop downstream and alert on-call | Critical outputs, wrong data worse than late | Safe; consumers wait |
> | Publish with a flag of incompleteness | Partial data useful, consumers can read flags | Timely; needs consumers who check flags |
> | Publish previous day’s output | Stale data acceptable, freshness shown | Always available; risk of unnoticed staleness |

<a id="sec-event-driven-pipelines"></a>

## 9.5 Event-Driven Pipelines

Not every pipeline should wait for a clock. Events can start runs as soon as data arrives (<a href="#fig-9-5">Figure 9.5</a>).



<a id="fig-9-5"></a>

![Events from storage, streams and other pipelines start runs](../../assets/diagrams/rendered/ch09-events.png)

*Figure 9.5: Events from storage, streams and other pipelines start runs*



<a id="sec_9_5_1"></a>

### 9.5.1 Triggers from Storage Events

**Definition.** Storage event triggers start a pipeline when objects are created or changed in storage.

**Purpose.** They process files as soon as they arrive, without polling.

**What it includes.** Object storage emits notifications for new objects. A queue or function receives them and starts the orchestrator’s run for that file or batch. The trigger checks completeness markers before starting. Duplicate notifications are expected, so runs are idempotent. Batching notifications avoids starting a run per tiny file.

**Why it is needed.** A partner who delivers at varying times is badly served by a fixed schedule. Event triggers start processing within seconds of a complete delivery, and do nothing when nothing arrives.

<a id="sec_9_5_2"></a>

### 9.5.2 Data-Aware Scheduling

**Definition.** Data-aware scheduling starts a graph when the data assets it depends on have been updated.

**Purpose.** It chains pipelines by data across teams and graphs.

**What it includes.** Upstream graphs declare the assets they produce. Downstream graphs declare the assets they consume. The orchestrator starts downstream runs when upstream assets update, optionally waiting for several. Asset-centric orchestrators make this the default model.

**Why it is needed.** Data-aware scheduling replaces both time windows and direct triggers between graphs. Each team declares what it needs, and the orchestrator connects them.

<a id="sec_9_5_3"></a>

### 9.5.3 Streams Triggering Batch

**Definition.** Streams can trigger batch work when they reach a point, such as the end of a period or a volume threshold.

**Purpose.** They combine the freshness of streams with the simplicity of batch steps.

**What it includes.** A stream job emits a marker when the watermark passes the end of a day. A batch graph waits for the marker and processes the complete day. Thresholds, such as “every million events”, start compaction or aggregation. The pattern bridges the two worlds of <a href="ch01-data-engineering-foundations.md#sec-data-engineering-foundations">Chapter 1</a>.

**Why it is needed.** Pure streaming is costly for results that need a complete period. Pure batch is late. A stream that tells batch when a period is complete gives timely and complete results.

<a id="sec_9_5_4"></a>

### 9.5.4 Avoiding Event Storms

**Definition.** Event storms are floods of triggers that start too many runs at once.

**Purpose.** Preventing them keeps the orchestrator and downstream systems stable.

**What it includes.** Debouncing, which waits for a quiet period before triggering. Batching, which collects events into one run. Concurrency limits on triggered graphs. Deduplication of repeated notifications. Monitoring of trigger rates.

**Why it is needed.** A partner who uploads 5,000 small files in a minute can start 5,000 runs. The orchestrator then stalls, and normal work waits. Debouncing and batching turn the flood into a handful of runs.

<a id="sec_9_5_5"></a>

### 9.5.5 Hybrid Scheduling

**Definition.** Hybrid scheduling combines event triggers with schedules as fallbacks and deadlines.

**Purpose.** It gives the speed of events with the reliability of schedules.

**What it includes.** An event trigger starts the run when data arrives. A scheduled check at the deadline alerts if no event came, or starts the run with whatever is available, flagged. The schedule also catches events that were lost. Every pipeline has both a fast path and a safety net.

**Why it is needed.** Events get lost, and partners forget to deliver. A pipeline that relies only on events waits forever without telling anyone. A deadline check turns silence into an alert.

<a id="sec_9_5_6"></a>

### 9.5.6 Observability of Runs

**Definition.** Observability of runs is the ability to see what each run did, with what inputs and outputs, and why it started.

**Purpose.** It answers questions about past runs during incidents and audits.

**What it includes.** The trigger that started each run: schedule, event, manual or backfill. Parameters, inputs read and outputs written. Durations, retries and failures. Links to logs and to lineage, as <a href="ch14-metadata-lineage-and-catalog-engineering.md#sec-metadata-lineage-catalog-engineering">Chapter 14</a> describes. Retention of run history for long enough to investigate.

**Why it is needed.** Someone asks why the margin changed on Tuesday. The run history answers quickly: a backfill started on Monday by an engineer, with a reason. Without that history, the answer takes days.

**Example.** The retailer’s 71 file feeds moved from fixed schedules to storage triggers with deadline checks. Median delay from delivery to loaded data fell from about three hours to eight minutes. In the first month, the deadline checks found four feeds whose partners had stopped delivering weeks earlier. Nobody had noticed, because the old jobs had simply loaded nothing.

> [!WARNING]
>
> ### Common Pitfall
>
> Events without a deadline. An event-driven pipeline that receives no event does nothing and says nothing. Add a scheduled deadline check to every event-driven pipeline that consumers depend on.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how a file-based pipeline starts.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Fixed schedule after the agreed delivery time | Partner delivers reliably on time | Simple; delays when partner is late or early |
> | Storage event trigger with deadline check | Delivery times vary | Fast and safe; more setup |
> | Data-aware trigger on upstream asset | Input is another pipeline’s output | Chains by data; requires asset declarations |

<a id="sec-untangling-the-night-batch"></a>

## 9.6 Worked Example — Untangling the Night Batch

**Context and constraints.** The retailer’s old shared scheduler ran about 410 jobs every night. They were chained by start times: a job started at 01:40 because its input “usually” finished by 01:30. Nobody had a complete map of dependencies. About twice a week, a late job caused a later one to run on incomplete data. Reports showed wrong numbers until someone noticed and reran by hand. The platform team had to move all jobs to the new orchestrator within a year, without disrupting the morning reports, which had a target of 99 % of days by 06:00.

**Alternatives considered.** Three approaches were discussed.

<a id="tbl-9-4"></a>



Table 9.4: Options considered for untangling the nightly run

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Copy the jobs with their start times | Fast, no analysis | Rejected: would preserve the failures |
| Recreate dependencies from interviews with job owners | Uses knowledge of people | Rejected as sole source: owners missing for 96 jobs |
| Derive dependencies from the tables each job reads and writes, confirm with owners | Objective, complete | Chosen |



**Outcome.** Query logs showed which tables each job read and wrote. From them, the team built a graph of 410 jobs and 1,180 dependencies, then confirmed it with owners. Jobs without owners or consumers were retired, as <a href="ch01-data-engineering-foundations.md#sec-data-engineering-foundations">Chapter 1</a> described. The rest became 64 graphs with data dependencies.

<a id="tbl-9-5"></a>



Table 9.5: The nightly run before and after

| Measure | Before | After |
|:---|:---|:---|
| Scheduled units | ~410 time-chained jobs | 64 graphs, ~300 tasks |
| Nights with a run on incomplete data | ~2 a week | ~1 a quarter |
| Morning reports ready by 06:00 | ~85 % of days | ~98 % of days |
| Manual reruns per month | ~40 | ~5 |
| Time to rerun a past day | Hours, by hand | One command |





<a id="fig-9-6"></a>

![410 clock-chained jobs became 64 data-dependency graphs, and a backfill without a pool reached the warehouse](../../assets/diagrams/rendered/ch09-retailer-night.png)

*Figure 9.6: 410 clock-chained jobs became 64 data-dependency graphs, and a backfill without a pool reached the warehouse*



The remaining gap to the 99 % target came mostly from late source files, which the team then took up with their owners (<a href="#fig-9-6">Figure 9.6</a>).

**Costs and measures.** The migration took about 300 engineer-days over ten months. Graphs moved domain by domain, each with two weeks of parallel running and output comparison. The old scheduler was switched off in month eleven.

**Failure scenario.** In month seven, a new stock snapshot pipeline needed 90 days of history. An engineer started a backfill on a Tuesday at 05:30, before going on a morning break. The graph had no concurrency limit, and the orchestrator started all 90 intervals at once. Each interval ran a heavy query against a replica of the warehouse management database, the system that directs picking in the distribution center.

The replica could not serve 90 heavy queries. Replication fell behind, and the database’s configuration made the primary wait for the replica under load, a setting chosen years earlier for safety. Write latency on the primary rose from milliseconds to seconds. Hand scanners in the distribution center began to time out. The morning shift’s picking started 40 minutes late, and about 300 store deliveries left late that day.

The warehouse team traced the load to the replica within 20 minutes and killed the queries. The data team learned of it from the warehouse team’s incident channel. The backfill had been launched with good intentions and no limits.

Three changes followed. Every graph that reads an operational source now uses a pool for that source, with a small number of slots agreed with its owner. Backfills have a default concurrency of two and require a reason. For operational sources, they need a window outside business hours and a note in the source owner’s channel. The warehouse team reviewed the replica setting that had tied the primary to the replica and changed it. The engineer who launched the backfill wrote the runbook for backfills, and it is now the most read page in the platform’s documentation.

> [!NOTE]
>
> ### Review Checklist — Orchestration and Workflows
>
> - □ Pipelines are graphs with explicit dependencies, defined in code.
> - □ Every run receives its data interval as a parameter.
> - □ The orchestrator coordinates; heavy work runs on engines.
> - □ Steps wait for complete data, with deadlines that raise alerts.
> - □ Cross-team dependencies use published data, not internal tasks.
> - □ Every pipeline has been backfilled successfully at least once.
> - □ Operational sources are protected by pools with agreed slots.
> - □ Retries use backoff with jitter and apply only to transient, idempotent failures.
> - □ Outputs have service levels, monitored and reported.
> - □ Event-driven pipelines have scheduled deadline checks.

*Developed as a case:* [Nothing failed, everything was late](https://cesarcastrocuba.github.io/docforge-data-engineering/site/night-batch/index.html).

<a id="sec_9_7"></a>

## 9.7 Chapter Review

<a id="sec_9_7_1"></a>

### 9.7.1 Key Takeaways

- Orchestrate by data, not by clock.
- Pass the data interval to every run; never compute “yesterday” in code.
- Keep the orchestrator thin and send heavy work elsewhere.
- A pipeline is not finished until it has been backfilled.
- Pools and concurrency limits protect the systems you read from.
- Retry what passes, alert on what does not, quarantine what is partial.
- Every event-driven pipeline needs a deadline check.

<a id="sec_9_7_2"></a>

### 9.7.2 Review Questions

1.  Why should the data interval be a parameter of each run (<a href="#sec-directed-graphs-schedulers">Section 9.1</a>)?
2.  When is a cloud workflow service a better fit than a data orchestrator (<a href="#sec-orchestration-tools">Section 9.2</a>)?
3.  What makes a pipeline safe to backfill in parallel (<a href="#sec-dependencies-backfills">Section 9.3</a>)?
4.  How do backoff and jitter prevent retry storms (<a href="#sec-failure-handling-retries">Section 9.4</a>)?
5.  Which three changes followed the backfill that delayed picking (<a href="#sec-untangling-the-night-batch">Section 9.6</a>)?

<a id="sec_9_8"></a>

## 9.8 Further Reading

<!-- library:further-reading ch09 -->

- de Ruiter, J. et al. *Data Pipelines with Apache Airflow*, 2nd ed. Manning, 2025.
- Beauchemin, M. “Functional Data Engineering: A Modern Paradigm for Batch Data Processing”. Medium,
  2018. 
- Nygard, M. T. *Release It!*, 2nd ed. Pragmatic Bookshelf, 2018.
- Brooker, M. “Timeouts, Retries, and Backoff with Jitter”. Amazon Builders’ Library.
- Betsy Beyer, Chris Jones, Jennifer Petoff and Niall Richard Murphy (eds.). *Site Reliability Engineering: How Google Runs Production Systems*. O’Reilly Media, 2016.
- Apache Software Foundation. *Apache Airflow Documentation*. airflow.apache.org.
- Dagster Labs. *Dagster Documentation*. docs.dagster.io.
- Prefect. *Prefect Documentation*. docs.prefect.io.
- Amazon Web Services. *Amazon Managed Workflows for Apache Airflow*. docs.aws.amazon.com.
- Astronomer. *Astro Documentation*. astronomer.io/docs.
- Google Cloud. *Cloud Composer Documentation*. cloud.google.com.
- Amazon Web Services. *AWS Step Functions Developer Guide*. docs.aws.amazon.com.
- Microsoft. *Azure Data Factory Documentation*. learn.microsoft.com.
- Google Cloud. *Workflows Documentation*. cloud.google.com.
- Argo Project. *Argo Workflows Documentation*. argoproj.github.io.
- Temporal Technologies. *Temporal Documentation*. docs.temporal.io.

<!-- /library -->

---

← [8. Stream Processing](ch08-stream-processing.md) · [Contents](../../README.md) · [10. Building on Open Table Formats](ch10-building-on-open-table-formats.md) →
