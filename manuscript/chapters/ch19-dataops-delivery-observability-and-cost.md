← [18. Backup, Restore and Recovery Drills](ch18-backup-restore-and-recovery-drills.md) · [Contents](../../README.md) · [20. Data Pipelines for Machine Learning](ch20-data-pipelines-for-machine-learning.md) →

<a id="sec-dataops-delivery-observability-cost"></a>

# 19. DataOps: Delivery, Observability and Cost

Software teams learned to release small changes often, to watch their systems in production and to share the pager. Many data teams still release on Thursdays, after a manual check, with a prayer. Their pipelines fail at night and are fixed in the morning, and the cloud bill arrives as a surprise at the end of the month. DataOps applies the habits of continuous delivery and operations to data. It adds what is specific to data: tests that depend on the input, environments that need realistic data, failures that look like success and costs that grow with every query. The *Secure Software Delivery Handbook* ([Chapter 15](https://github.com/cesarcastrocuba/handbook-secure-software-delivery/blob/read/manuscript/chapters/ch15-securing-the-ci-cd-system.md#sec-securing-cicd)) treats delivery pipelines and their controls. This chapter treats their use for data: continuous integration and delivery, environments and test data, pipeline observability, incidents and on-call, and cost control in code. It closes with the retailer’s move from weekly releases to daily.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Pipeline changes are released in a weekly batch after manual checks.
> - A change that worked in development regularly fails in production.
> - You learn about failed or late pipelines from consumers.
> - Nobody is on call for data, or everyone is.
> - The data platform’s cost grows faster than its use, and nobody knows why.

> [!TIP]
>
> ### Key Takeaway
>
> Make changes small, tested and reversible; make pipelines observable; make cost visible to those who cause it. Data teams that do these three things release more often with fewer incidents.

<a id="sec-ci-cd-for-data"></a>

## 19.1 Continuous Integration and Delivery for Data

Continuous integration tests every change before it merges. Continuous delivery releases every merged change through automated steps. For data, both need tests on data and a safe way to deploy logic that rewrites tables (<a href="#fig-19-1">Figure 19.1</a>).



<a id="fig-19-1"></a>

![A delivery pipeline for data code, from pull request to production](../../assets/diagrams/rendered/ch19-cicd.png)

*Figure 19.1: A delivery pipeline for data code, from pull request to production*



<a id="sec_19_1_1"></a>

### 19.1.1 Version Control for Everything

**Definition.** Version control for everything means that code, configuration, schemas, contracts, tests, infrastructure and orchestration definitions all live in repositories.

**Purpose.** It makes every change reviewable, reproducible and reversible.

**What it includes.** Transformation code and pipeline definitions. Contract files of <a href="ch12-data-contracts-in-code.md#sec-data-contracts-in-code">Chapter 12</a> and expectations of <a href="ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering">Chapter 11</a>. Infrastructure definitions and access policies. Orchestrator configurations and schedules. Notebooks only when converted to tested modules for production. Nothing changed in production through a console without a matching change in the repository.

**Why it is needed.** A pipeline may keep its schedule in a console and its query in a repository. It can then change in two places with no link between them. When it breaks, nobody can tell what changed. One source of truth for everything makes the history complete.

<a id="sec_19_1_2"></a>

### 19.1.2 Continuous Integration Checks

**Definition.** Continuous integration checks are the automated tests and analyses that run on every proposed change.

**Purpose.** They catch errors before review and merge.

**What it includes.** Formatting and linting of SQL and code. Unit tests of transformations on fixtures. Contract and compatibility checks. Compilation of models and resolution of dependencies. Security checks such as secret scanning and dependency scanning. Lineage-based impact comments, as <a href="ch14-metadata-lineage-and-catalog-engineering.md#sec-metadata-lineage-catalog-engineering">Chapter 14</a> describes. Checks finish in minutes, so that engineers wait for them rather than skip them.

**Why it is needed.** Reviewers are poor at catching typos in column names and broken dependencies. Machines are good at it. Checks free reviewers to judge logic and meaning, which only people can do.

<a id="sec_19_1_3"></a>

### 19.1.3 Building Changed Models in Isolation

**Definition.** Building changed models in isolation means running only the models affected by a change, in a separate environment, before merge.

**Purpose.** It tests the change on real-shaped data without touching production.

**What it includes.** Selection of changed models and their downstream dependants using the dependency graph. Builds in a temporary schema or branch of the lakehouse. Inputs from production tables read through zero-copy clones or branches, or from masked subsets, as <a href="ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">Chapter 16</a> describes. Tests and expectations run on the outputs. Temporary environments removed after merge.

``` yaml
# CI job for a pull request with state-based selection (neutral form),
# as changed after the failure in Section 19.6
on: pull_request
steps:
  - name: changed models and everything downstream
    run: transform build --select "state:modified+" --defer --state prod-manifest/
    env: {TARGET: ci_branch}                  # zero-copy branch of production tables
  - name: compare outputs with production (rows, sums, keys)
    run: transform compare --select "state:modified+" --against prod
  - name: post comparison and cost estimate
    run: post-to-pull-request reports/compare.md reports/cost.md
```

**Why it is needed.** Building every model for every change is slow and expensive. Building none leaves logic untested on real shapes. Building only what changed, with its dependants, gives meaningful tests in minutes.

<a id="sec_19_1_4"></a>

### 19.1.4 Comparing Outputs

**Definition.** Comparing outputs is the automated comparison of tables produced by the changed code with those produced by the current code.

**Purpose.** It shows reviewers exactly what a change does to the data.

**What it includes.** Row counts, key sets and totals compared between the two versions. Column-level differences, such as values changed per column. Samples of changed rows. Summaries in the pull request. Expected differences marked by the author; unexpected ones flagged. Comparison on a recent period rather than full history, to keep cost down.

**Why it is needed.** A reviewer can read a changed query and still miss that it drops 3 % of rows. A comparison that shows “3,104 rows removed, all from one store” makes the effect visible. Many bugs are caught this way that no test anticipated.

<a id="sec_19_1_5"></a>

### 19.1.5 Release Strategies for Data

**Definition.** Release strategies for data are ways of deploying changed logic so that its outputs can be checked before consumers rely on them.

**Purpose.** They reduce the risk of releasing logic that rewrites tables.

**What it includes.** Blue-green release: build the new version beside the old one and switch consumers when checks pass. Shadow release: run the new version in parallel without exposing its outputs, compare for some days, then switch. Write-audit-publish of <a href="ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering">Chapter 11</a> for each run. Feature flags for new logic in shared code. Rollback by switching back or by table rollback, as <a href="ch18-backup-restore-and-recovery-drills.md#sec-backup-restore-recovery-drills">Chapter 18</a> describes.

**Why it is needed.** A release that overwrites a production table in place has no way back except a restore. Blue-green and shadow releases keep the old version until the new one has proved itself. Rollback becomes a pointer change.

<a id="sec_19_1_6"></a>

### 19.1.6 Delivery Pipelines and Approvals

**Definition.** Delivery pipelines and approvals are the automated paths that deploy merged changes and the human decisions that some changes require.

**Purpose.** They make releases routine while keeping control where risk is high.

**What it includes.** Automatic deployment of merged changes to production for most pipelines. Required approvals for breaking contract changes, changes to protected data and changes to regulated reports. Deployment records with commit, time and approver. Freeze periods for critical business days, such as month-end close. Automatic rollback on failed post-release checks.

**Why it is needed.** Manual deployment of every change makes releases rare and large. Automatic deployment of every change ignores real risks. Approvals reserved for the risky few keep speed and control together.

<a id="tbl-19-1"></a>



Table 19.1: Stages of the delivery pipeline

| Stage | Checks | Runs on | Blocks |
|:---|:---|:---|:---|
| Pull request | Lint, unit tests, contracts, secrets | Fixtures | Merge |
| Isolated build | Expectations, comparisons | Clones or masked subsets | Merge |
| Release | Blue-green or shadow checks | Production inputs | Switch-over |
| Post-release | Freshness, volumes, reconciliation | Production outputs | Triggers rollback |



**Example.** The retailer’s margin model was changed to treat gift card sales differently. Unit tests passed. The comparison step showed that the change also moved margin for marketplace sales by 1.8 %. Marketplace commissions had been joined through a column that the change renamed. The author had not noticed, and no test covered marketplace margin. The fix took an hour, and a marketplace fixture was added to the unit tests. Without the comparison, the error would have reached the finance report.

> [!WARNING]
>
> ### Common Pitfall
>
> Testing only on fixtures. Unit tests on hand-made rows pass while the change breaks on real data shapes. Build changed models on clones or masked subsets and compare outputs with production before merge.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how a changed transformation is released.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Direct overwrite after tests | Low-risk models, easy to rebuild | Fastest; rollback needs table history |
> | Blue-green with switch-over | Shared or customer-facing tables | Safe switch; double storage briefly |
> | Shadow run for several days | Logic changes with uncertain effects | Strongest evidence; slowest |

*Developed as a case:* [Every value check passed](https://cesarcastrocuba.github.io/docforge-data-engineering/site/price-pipeline/index.html).

<a id="sec-environments-and-test-data"></a>

## 19.2 Environments and Test Data

Data code needs environments where it can run on realistic data without harming production or exposing personal data (<a href="#fig-19-2">Figure 19.2</a>).



<a id="fig-19-2"></a>

![Environments for data, from personal sandboxes to production](../../assets/diagrams/rendered/ch19-envs.png)

*Figure 19.2: Environments for data, from personal sandboxes to production*



<a id="sec_19_2_1"></a>

### 19.2.1 Environment Layout

**Definition.** Environment layout is the set of separated places where data code is developed, tested and run.

**Purpose.** It isolates work in progress from production data and consumers.

**What it includes.** Personal or feature sandboxes for development. Short-lived environments per pull request. A staging environment that mirrors production configuration. Production. Separation by accounts, workspaces, catalogs or schemas, depending on the platform. Permissions that prevent code in lower environments from writing to production.

**Why it is needed.** A developer running a job against production tables by mistake can overwrite a day of sales. Separated environments with enforced permissions make that impossible rather than unlikely.

<a id="sec_19_2_2"></a>

### 19.2.2 Zero-Copy Clones and Branches

**Definition.** Zero-copy clones and branches are copies of tables or whole catalogs that share storage with the original until they change.

**Purpose.** They give realistic data to development and testing at almost no storage cost.

**What it includes.** Branches of open tables or catalogs, created in seconds. Clones of warehouse tables that reference the same files. Changes written to the branch only. Merge of branches for write-audit-publish. Expiry of branches after use. Access controls on branches, since a clone of personal data is still personal data.

**Why it is needed.** Copying a terabyte table for each pull request is slow and expensive. A branch costs nothing until the test writes to it. It lets every change be tested on production shapes.

<a id="sec_19_2_3"></a>

### 19.2.3 Test Data Strategies

**Definition.** Test data strategies are the choices of which data each environment uses, balancing realism, privacy and cost.

**Purpose.** They let each kind of test run on data fit for its purpose.

**What it includes.** Fixtures for unit tests, synthetic data for development and masked subsets for integration, as <a href="ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">Chapter 16</a> describes. Clones or branches of production for performance and comparison tests, under production access controls. Edge cases collected from incidents and added to fixtures. Refresh schedules so that test data does not age. Rules on which environments may hold personal data.

**Why it is needed.** One kind of test data for all tests either exposes personal data or misses real shapes. Matching data to test kind gives realism where it matters and safety everywhere else.

<a id="sec_19_2_4"></a>

### 19.2.4 Parity of Configuration

**Definition.** Parity of configuration is the similarity of settings, versions and infrastructure between staging and production.

**Purpose.** It ensures that tests in staging predict behavior in production.

**What it includes.** Same engine versions and library versions. Same infrastructure modules with different sizes. Same orchestrator configuration and schedules. Differences documented and kept small. Drift detection that compares environments and alerts on differences.

**Why it is needed.** A job may run on a newer engine version in staging. In production, it then fails on a feature that does not exist there. Parity removes such surprises. Drift detection keeps parity from eroding over months.

<a id="sec_19_2_5"></a>

### 19.2.5 Data Environments as Code

**Definition.** Data environments as code define schemas, branches, permissions and test data provisioning in versioned files.

**Purpose.** They make environments reproducible and disposable.

**What it includes.** Infrastructure modules that create an environment from parameters. Scripts that provision test data by type. Automatic creation for each pull request and removal after merge. Cost tags per environment. Limits on size and lifetime.

**Why it is needed.** Environments created by hand drift, linger and cost money. Environments created by code can be destroyed and recreated in minutes. That makes it safe to give every change its own.

<a id="tbl-19-2"></a>



Table 19.2: Market examples of data environments and branching (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Branching for lakes and catalogs | <span data-product="apache-iceberg">Apache Iceberg</span> branches, <span data-product="lakefs">lakeFS</span>, <span data-product="project-nessie">Project Nessie</span> | Git-like branches over object storage or tables; merge for publication |
| Clones in warehouses and lakehouses | <span data-product="google-bigquery">BigQuery</span> table clones, <span data-product="databricks">Databricks</span> Delta clones, <span data-product="snowflake">Snowflake</span> zero-copy cloning | Fast clones inside one platform; billed for changed data |
| Branching for operational databases | <span data-product="neon">Neon</span> (Databricks), <span data-product="planetscale">PlanetScale</span> branching, <span data-product="xata">Xata</span> | Copies of databases for tests and previews; engine-specific |



Examples, not recommendations; check the provider’s current documentation.

<a id="tbl-19-3"></a>



Table 19.3: Data environments

| Environment | Data | Personal data allowed | Lifetime |
|:---|:---|:---|:---|
| Developer sandbox | Fixtures, synthetic | No | Days to weeks |
| Pull request environment | Branches of production, masked subsets | Only under production controls | Hours to days |
| Staging | Masked subsets or clones | Only under production controls | Permanent |
| Production | Real | Yes, by policy | Permanent |



**Example.** The retailer’s analytics engineers developed against a shared development schema with a copy of production from the previous year. Tests passed there and failed in production on new columns and new stores. The platform team introduced a branch per pull request, cloned from production catalog tables under production access controls. Personal columns were masked in branches by the policy functions of <a href="ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">Chapter 16</a>. Changes that failed after release fell from about one in five to one in sixteen within six months.

> [!WARNING]
>
> ### Common Pitfall
>
> Long-lived development copies. A copy of production made once drifts in shape and holds personal data indefinitely. Create test data per change from branches or masked subsets, and let it expire.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how pull requests get test data.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Branches or clones of production under production controls | Platform supports branching, strict access possible | Realistic and cheap; personal data needs masking in branches |
> | Masked subsets refreshed regularly | No branching, or sensitive data | Safe; less realistic, refresh effort |
> | Fixtures and synthetic data only | Small pipelines, strict privacy | Safest; misses real shapes |

<a id="sec-pipeline-observability"></a>

## 19.3 Pipeline Observability

Observability means being able to tell, from outside, what a pipeline is doing and why. For data, that includes the data itself (<a href="#fig-19-3">Figure 19.3</a>).



<a id="fig-19-3"></a>

![Signals of pipeline observability and where they are used, with the retailer’s example](../../assets/diagrams/rendered/ch19-observe.png)

*Figure 19.3: Signals of pipeline observability and where they are used, with the retailer’s example*



<a id="sec_19_3_1"></a>

### 19.3.1 Signals of Pipelines

**Definition.** Signals of pipelines are the logs, metrics, traces and data measurements that describe how pipelines run and what they produce.

**Purpose.** They give the raw material for monitoring, alerting and diagnosis.

**What it includes.** Logs with structured fields: run, step, data set and error. Metrics such as duration, rows read and written, consumer lag and resource use. Traces that link the steps of a run, and runs across pipelines. Data signals from <a href="ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering">Chapter 11</a>: freshness, volume, distribution and check results. Lineage events from <a href="ch14-metadata-lineage-and-catalog-engineering.md#sec-metadata-lineage-catalog-engineering">Chapter 14</a> that tie them to data sets.

**Why it is needed.** A pipeline that only logs “done” gives nothing to diagnose with. Structured signals let an engineer see which step slowed down, which input shrank and which check failed. They also feed the alerts that should wake someone.

<a id="sec_19_3_2"></a>

### 19.3.2 Instrumenting Pipelines

**Definition.** Instrumenting pipelines is adding the code and configuration that emit signals from jobs, engines and orchestrators.

**Purpose.** It makes pipelines observable by default rather than by effort.

**What it includes.** A shared library or base image that emits standard metrics and structured logs. Open standards for telemetry, such as <span data-source="opentelemetry-specification">OpenTelemetry</span>, so that signals go to any backend. Orchestrator integrations for run and task events. Engine metrics for stages, shuffles and spills, as <a href="ch07-distributed-processing-spark-hadoop.md#sec-distributed-processing-spark-hadoop">Chapter 7</a> describes. Consistent labels: domain, product, pipeline, environment and owner.

**Why it is needed.** If each team instruments differently, dashboards cannot compare pipelines and alerts cannot route by owner. A shared library with standard labels makes every pipeline look the same from outside.

<a id="sec_19_3_3"></a>

### 19.3.3 Service Level Indicators for Pipelines

**Definition.** Service level indicators for pipelines are measured values that reflect what consumers experience, such as freshness and completeness.

**Purpose.** They focus monitoring on outcomes rather than internals.

**What it includes.** Freshness of each published data set against its promise. Completeness, such as the share of stores loaded. Correctness proxies, such as checks passed. Latency for streams, such as end-to-end delay from event to table. Availability of serving layers. Objectives and error budgets set in contracts, as <a href="ch12-data-contracts-in-code.md#sec-data-contracts-in-code">Chapter 12</a> describes.

**Why it is needed.** A pipeline can be busy, green and useless if its output is late. Indicators tied to consumers show the problems that matter. Internal metrics then help explain why an indicator moved.

<a id="sec_19_3_4"></a>

### 19.3.4 Dashboards

**Definition.** Dashboards are visual summaries of signals for a pipeline, a product, a domain or the platform.

**Purpose.** They let people see the state of the platform at a glance.

**What it includes.** A platform view with service levels of critical data sets. A domain view with its products and pipelines. A pipeline view with runs, durations, volumes and failures. A cost view, as the last section describes. Links from each panel to logs, traces and lineage. Dashboards defined as code and versioned.

**Why it is needed.** During an incident, nobody has time to write queries. Prepared dashboards show where the problem is. Defined as code, they stay consistent across domains.

<a id="sec_19_3_5"></a>

### 19.3.5 Alerting on Symptoms

**Definition.** Alerting on symptoms means paging people when consumers are or will soon be affected, rather than on every internal error.

**Purpose.** It keeps alerts few and meaningful.

**What it includes.** Pages for breached or soon-breached service levels of critical data sets. Tickets, not pages, for failures that retries will fix or that do not affect consumers yet. Alerts with context: impact, recent changes, runbook link. Routing by owner label. Grouping of alerts from the same cause. Review of noisy alerts every month.

**Why it is needed.** A pager that rings for every failed task trains people to ignore it. A pager that rings when the morning sales will be late gets attention. Symptom-based alerting makes on-call bearable.

<a id="sec_19_3_6"></a>

### 19.3.6 Tracing across Pipelines

**Definition.** Tracing across pipelines links runs of different pipelines that process the same data. A delay or error can then be followed end to end.

**Purpose.** It shows where time goes between a source event and its use.

**What it includes.** Run identifiers passed from upstream to downstream runs. Parent relations in lineage events. Trace views that show a data set’s journey through ingestion, transformation and serving with times per step. End-to-end latency for streaming products such as available stock. Critical path analysis for nightly batches.

**Why it is needed.** When the morning report is late, the delay may sit in any of twenty upstream jobs. A trace shows which step took longer than usual. Without it, engineers check each job in turn.

<a id="tbl-19-4"></a>



Table 19.4: Market examples of pipeline observability (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Open telemetry standards and backends | <span data-product="grafana">Grafana</span>, <span data-product="opentelemetry">OpenTelemetry</span>, <span data-product="prometheus">Prometheus</span> | Open formats, self-hosted or managed; dashboards and alerts to build |
| Commercial observability platforms | <span data-product="datadog">Datadog</span>, <span data-product="dynatrace">Dynatrace</span>, <span data-product="new-relic">New Relic</span>, <span data-product="splunk-observability">Splunk Observability</span> | Broad integrations, managed; cost grows with data volume |
| Data observability services | <span data-product="bigeye">Bigeye</span>, <span data-product="monte-carlo">Monte Carlo</span>, <span data-product="sifflet">Sifflet</span> | Data signals, lineage-aware alerts; complement infrastructure monitoring |



Examples, not recommendations; check the provider’s current documentation.

<a id="tbl-19-5"></a>



Table 19.5: Signals of pipeline health

| Signal | Example | Alert on | Used for |
|:---|:---|:---|:---|
| Freshness | Sales table loaded at 05:42 | Breach of 06:00 promise | Paging |
| Volume | 212 of 220 stores | Below threshold | Paging or ticket |
| Duration | Job took 2 h vs 40 min usual | Trend | Diagnosis, capacity |
| Consumer lag | 4 min behind | Above objective | Paging for streams |
| Cost | 340 euros per run | Trend or spike | Cost review |



**Example.** The retailer’s data on-call engineer received about 60 alerts a night, mostly failed tasks that succeeded on retry. Real problems hid among them. The team moved to symptom-based alerting: pages only for service levels of the 60 critical data sets at risk. Everything else became tickets reviewed in the morning. Pages fell to about four a week. The time to detect a breached service level fell from about 90 minutes to 12, because the pages that remained were read.

> [!WARNING]
>
> ### Common Pitfall
>
> Alerting on every failure. Pages for each failed task drown the few that matter. Page on consumer-facing symptoms and send the rest to a queue.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what wakes the on-call engineer.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Breach or forecast breach of critical service levels | Clear objectives exist | Few, meaningful pages; objectives needed |
> | Any failure of critical pipelines | Objectives not yet defined | Broad coverage; noisy |
> | All failures | Very small estates | Nothing missed; burnout |

<a id="sec-incidents-and-on-call"></a>

## 19.4 Incidents and On-Call

Pipelines will fail. What matters is how quickly the right people know, how calmly they act and what the team learns (<a href="#fig-19-4">Figure 19.4</a>).



<a id="fig-19-4"></a>

![The data incident lifecycle: severity decides who acts and when, mitigation comes before the fix, and every review feeds a new check. Dotted: optional or parallel steps; dashed: the learning loop.](../../assets/diagrams/rendered/ch19-incident.png)

*Figure 19.4: The data incident lifecycle: severity decides who acts and when, mitigation comes before the fix, and every review feeds a new check. Dotted: optional or parallel steps; dashed: the learning loop.*



<a id="sec_19_4_1"></a>

### 19.4.1 What Makes a Data Incident

**Definition.** A data incident is an event in which data that consumers rely on is wrong, late, missing or exposed, or is about to be.

**Purpose.** A shared definition lets teams treat such events consistently.

**What it includes.** Wrong data published, such as the doubled prices of <a href="ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering">Chapter 11</a>. Late data beyond its service level. Missing data, such as a store or a day. Exposure of data to people who should not see it. Near misses caught by breakers, which are logged as lower-severity incidents. Severity levels tied to consumer and business impact.

**Why it is needed.** Many data failures are treated as bugs and fixed quietly. Consumers who acted on wrong data are never told. Treating them as incidents brings communication, review and learning.

<a id="sec_19_4_2"></a>

### 19.4.2 Severity and Communication

**Definition.** Severity and communication are the classification of an incident’s impact and the messages sent to those affected.

**Purpose.** They make sure the response matches the impact and consumers are not left guessing.

**What it includes.** Severity levels with criteria, such as customer-facing or financial impact for the highest. Roles for larger incidents: incident lead, communications, technical lead. Status messages to consumers on product pages and channels. Updates at regular intervals. A final message when data is correct again, with the period affected. Escalation paths to security or the privacy office for exposures.

**Why it is needed.** A consumer who learns that a report was wrong after acting on it loses trust. A consumer told early, with a clear period and a correction time, keeps it. Communication is part of the fix.

<a id="sec_19_4_3"></a>

### 19.4.3 On-Call for Data

**Definition.** On-call for data is the rotation of engineers who respond to data incidents outside working hours.

**Purpose.** It ensures that critical failures get a response when they happen.

**What it includes.** A rotation per domain for its products, and one for the platform. Scope limited to critical data sets with service levels that need night response. Runbooks for common failures. Compensation and limits on load. Handover at the end of each shift. Measures of load, such as pages per shift, reviewed monthly.

**Why it is needed.** Without on-call, failures wait until morning, and the morning report is late. With everyone on call, nobody is. A clear rotation with limited scope gives response without burnout.

<a id="sec_19_4_4"></a>

### 19.4.4 Runbooks

**Definition.** A runbook is a documented procedure for diagnosing and fixing a known kind of failure.

**Purpose.** It lets any on-call engineer act correctly, even on a pipeline they did not build.

**What it includes.** One runbook per critical pipeline or failure type. Symptoms, likely causes and checks. Steps to mitigate: open the breaker, rerun, roll back. Steps to resolve and backfill. Contacts for source owners. Runbooks linked from alerts. Updated after each incident.

**Why it is needed.** At three in the morning, an engineer facing an unfamiliar pipeline will either guess or wake its author. A runbook avoids both. Over time, runbook steps become automation.

<a id="sec_19_4_5"></a>

### 19.4.5 Post-Incident Reviews

**Definition.** A post-incident review is a blameless analysis of an incident that records what happened, why and what will change.

**Purpose.** It turns incidents into lasting improvements.

**What it includes.** A timeline from cause to resolution. Contributing factors in code, data, process and tools. What went well and what did not. Actions with owners and dates, such as a new check or a contract. A review for every high-severity incident and a sample of others. Tracking of actions to completion. The *Detection and Incident Response Handbook* treats incident management in depth.

**Why it is needed.** Without reviews, the same incident recurs with a different table. With blameful reviews, people hide mistakes. Blameless reviews with tracked actions make the platform stronger after each failure.

<a id="sec_19_4_6"></a>

### 19.4.6 Automating Toil

**Definition.** Automating toil is replacing repeated manual operational work with code.

**Purpose.** It frees engineers from routine fixes and reduces errors.

**What it includes.** Measurement of toil: manual reruns, backfills, data fixes and access requests per week. Automation of the most frequent, such as automatic retries with backoff, self-service backfills and automatic breaker recovery after a passing run. Agents that diagnose common failures and propose fixes for human approval, as <a href="ch23-evolving-data-platforms.md#sec-evolving-data-platforms">Chapter 23</a> describes. A target share of time for toil, such as below a third.

**Why it is needed.** Teams drowning in toil have no time to improve the platform, so toil grows. Measuring it and automating the worst breaks that loop.

<a id="tbl-19-6"></a>



Table 19.6: Severity levels of pipeline incidents

| Severity | Example | Response | Review |
|:---|:---|:---|:---|
| 1 | Wrong prices on web shop | Immediate, all hands, communication | Always |
| 2 | Critical report late by hours | On-call within 15 min | Always |
| 3 | Non-critical product late | Next working hours | Sample |
| 4 | Breaker stopped bad data | Next working hours | Trend review |



**Example.** In its first year with on-call for data, the retailer logged 46 data incidents. Reviews found that 14 shared one cause: source systems released changes without notice. That finding gave weight to the contracts of <a href="ch12-data-contracts-in-code.md#sec-data-contracts-in-code">Chapter 12</a>. Another nine came from the same three legacy file transfers. Those were rewritten in the next quarter. Incidents in the second year fell to 29, with most found by checks rather than consumers.

> [!WARNING]
>
> ### Common Pitfall
>
> Fixing without telling. Correcting a wrong table silently leaves consumers with decisions taken on bad numbers. Tell affected consumers what was wrong, for which period and when it was corrected.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide who is on call for data.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Each domain for its products, plus a platform rotation | Federated ownership | Responders know the data; more rotations |
> | One central rotation | Small team, few critical products | Simple; responders may not know the domain |
> | Business hours only | No critical night-time consumers | No night load; late fixes |

*Developed as a case:* [Every value check passed](https://cesarcastrocuba.github.io/docforge-data-engineering/site/price-pipeline/index.html).

<a id="sec-cost-control-in-code"></a>

## 19.5 Cost Control in Code

Cloud data platforms charge for every byte stored, scanned and moved. Cost control works best when it is built into code and visible to the engineers who make the choices (<a href="#fig-19-5">Figure 19.5</a>).



<a id="fig-19-5"></a>

![Cost made visible and controlled in code, with the retailer’s example](../../assets/diagrams/rendered/ch19-cost.png)

*Figure 19.5: Cost made visible and controlled in code, with the retailer’s example*



<a id="sec_19_5_1"></a>

### 19.5.1 Making Cost Visible

**Definition.** Making cost visible is attributing platform spending to the pipelines, products and teams that cause it.

**Purpose.** It lets engineers and owners see the cost of their choices.

**What it includes.** Cost tags on every resource, set by templates and infrastructure modules. Query-level cost from engine logs for shared warehouses. Allocation rules for shared resources. Cost per pipeline run, per product and per consumer. Dashboards for each domain. FinOps practices for showback and chargeback.

**Why it is needed.** An engineer who cannot see the cost of a query will not optimize it. A dashboard that shows “this model costs 900 euros a day” starts a conversation. Visibility alone often reduces cost before any rule is set.

<a id="sec_19_5_2"></a>

### 19.5.2 Guardrails

**Definition.** Guardrails are automated limits that prevent runaway spending.

**Purpose.** They stop accidents from becoming large bills.

**What it includes.** Auto-stop for idle clusters and warehouses. Maximum sizes and run times for jobs. Query limits on bytes scanned per query or per user. Budgets with alerts at thresholds. Approval for resources above a size. Guardrails defined in infrastructure code and reviewed like other code.

**Why it is needed.** A forgotten cluster can run all weekend. A query without a filter can scan a petabyte. Guardrails catch these before the invoice does.

<a id="sec_19_5_3"></a>

### 19.5.3 Efficient Data Layout

**Definition.** Efficient data layout is the organization of stored data so that queries read as little as possible.

**Purpose.** It reduces both query cost and time.

**What it includes.** Columnar formats and compression, as <a href="ch02-data-formats-serialization.md#sec-data-formats-serialization">Chapter 2</a> describes. Partitioning and clustering on common filters. Right-sized files, maintained by compaction, as <a href="ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">Chapter 10</a> describes. Pruning of unused columns from wide tables. Lifecycle rules that move old data to cheaper tiers, designed in the *Data Architecture Handbook*, [Chapter 4 (Storage Architecture)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch04-storage-architecture.md#sec-storage-architecture).

**Why it is needed.** The same query on a well-laid-out table can cost a hundredth of its cost on a badly laid-out one. Layout is the largest lever on query cost.

<a id="sec_19_5_4"></a>

### 19.5.4 Incremental Over Full

**Definition.** Incremental over full is the practice of processing only new or changed data rather than rebuilding whole tables.

**Purpose.** It cuts compute for large tables that change a little each day.

**What it includes.** Incremental models as <a href="ch06-transformation-and-elt.md#sec-transformation-and-elt">Chapter 6</a> describes. Change data capture instead of full extracts, as <a href="ch05-ingestion.md#sec-ingestion">Chapter 5</a> describes. Merge operations on open tables. Periodic full rebuilds only where needed to correct drift. Tests that incremental and full results agree.

**Why it is needed.** A model that rebuilds three years of sales every night spends most of its compute on data that did not change. Incremental processing spends it on yesterday. The saving grows with history.

<a id="sec_19_5_5"></a>

### 19.5.5 Right-Sizing Compute

**Definition.** Right-sizing compute is matching the size and type of compute to each workload’s needs.

**Purpose.** It avoids paying for idle capacity.

**What it includes.** Measurement of utilization per job. Smaller clusters for small jobs; autoscaling for variable ones. Spot or preemptible capacity for jobs that can retry. Serverless options for spiky workloads. Separate pools for interactive and scheduled work. Regular review of the largest consumers.

**Why it is needed.** Clusters sized once for the largest job run every other job with idle capacity. Right-sizing by workload often saves a third without slowing anything.

<a id="sec_19_5_6"></a>

### 19.5.6 Cost in Pull Requests

**Definition.** Cost in pull requests is the estimate of a change’s effect on platform cost shown during review.

**Purpose.** It brings cost into the decision before the change runs.

**What it includes.** Estimates from the isolated build: bytes scanned, run time and compute size. Comparison with the current version. Warnings above thresholds. Infrastructure cost estimates for changed resources. Reviewers who ask about cost as they ask about correctness.

**Why it is needed.** A change that doubles a model’s cost passes every functional test. Without an estimate, the increase shows up a month later in the bill. In the pull request, it can still be questioned.

<a id="tbl-19-7"></a>



Table 19.7: Cost levers and where they live in code

| Lever | Typical saving | Effort | Where in code |
|:---|:---|:---|:---|
| Auto-stop idle compute | High for interactive use | Low | Infrastructure modules |
| Partitioning and compaction | High for scans | Medium | Table definitions, maintenance jobs |
| Incremental models | High for large tables | Medium | Transformation code |
| Right-sizing | Medium | Medium | Job configuration |
| Query limits and budgets | Prevents spikes | Low | Platform settings |
| Cost estimates in pull requests | Prevents growth | Medium | CI pipeline |



**Example.** The retailer’s data platform compute cost grew by about 30 % in a year while use grew by 10 %. Cost tags showed that 20 models caused 45 % of transformation cost. Eleven of them rebuilt full history every night. Converting them to incremental processing and adding auto-stop to interactive clusters cut platform compute cost by about 22 %. This saving was part of the reduction in analytics compute described in the *Data Architecture Handbook*, [Chapter 19 (Performance, Scale and Cost)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch19-performance-scale-cost.md#sec-performance-scale-cost). A cost estimate in pull requests then flagged two new models that would have added 8 % back.

> [!WARNING]
>
> ### Common Pitfall
>
> Optimizing without measuring. Teams tune the jobs they know instead of the jobs that cost most. Tag costs first, rank pipelines by spend and optimize from the top.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how cost is controlled.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Showback with dashboards per domain | Teams act on information | Low friction; relies on goodwill |
> | Guardrails and budgets in code | Accidental spikes are common | Prevents runaway costs; needs tuning |
> | Chargeback to domain budgets | Mature domains with own budgets | Strong incentive; disputes over allocation |

<a id="sec-weekly-to-daily"></a>

## 19.6 Worked Example — From Weekly Releases to Daily

**Context and constraints.** The retailer’s data platform released pipeline changes once a week, on Thursday. A platform engineer reviewed each change by hand and deployed the batch. Batches held 30 to 60 changes. About 18 % of releases caused a failure that needed a fix or a rollback. Rollbacks were hard, because one batch mixed many changes. Domains waited up to a week for small fixes. Consumers learned of most failures themselves.

**Alternatives considered.** The platform team considered three paths.

<a id="tbl-19-8"></a>



Table 19.8: Options considered for releasing more often

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| More reviewers for the weekly batch | No tooling change | Rejected: did not address batch size or rollback |
| Daily batch with the same manual process | Smaller batches | Rejected: manual effort would grow fivefold |
| Continuous delivery per change with automated checks | Small, reversible changes | Chosen |



**Outcome.** Each pull request ran lint, unit tests and contract checks, then built changed models on a branch of production tables. A comparison summary appeared in the pull request. Merged changes deployed automatically. Customer-facing and finance tables used blue-green release with post-release checks. Breaking contract changes and regulated reports required an owner’s approval. On-call moved to symptom-based alerts. Cost estimates were added to pull requests in the second half of the year.

<a id="tbl-19-9"></a>



Table 19.9: Releases before and after one year

| Measure                       | Before       | After one year       |
|:------------------------------|:-------------|:---------------------|
| Release frequency             | Weekly       | On demand, ~25 a day |
| Changes per release           | 30-60        | 1                    |
| Change failure rate           | ~18 %        | ~6 %                 |
| Time from merge to production | up to 7 days | ~20 minutes          |
| Failures found by consumers   | most         | ~1 in 5              |
| Platform compute cost         | baseline     | ~22 % lower          |





<a id="fig-19-6"></a>

![The delivery pipeline after the change: automated gates, where a person still approves, and the macro change the branch build missed](../../assets/diagrams/rendered/ch19-retailer-dataops.png)

*Figure 19.6: The delivery pipeline after the change: automated gates, where a person still approves, and the macro change the branch build missed*



**Costs and measures.** The change took about five months for three platform engineers. Branch builds added compute cost of roughly 4,000 euros a month. Cost reductions from tags and guardrails, made in the same period, more than offset it. The weekly release meeting, which took eight people two hours, was dropped (<a href="#fig-19-6">Figure 19.6</a>).

**Failure scenario.** In the fourth month, a merged change to a shared macro deployed automatically and broke 37 models across four domains. The macro formatted store codes. Unit tests covered it, but the branch build selected only models whose files had changed. Models that used the macro had not changed, so they were not built. The break appeared in the next night’s runs, and nine data sets were late.

The team changed the selection to include models that depend on changed macros and shared code, using the dependency graph. Shared code got its own owner and tests, as the shared library in <a href="ch01-data-engineering-foundations.md#sec-data-engineering-foundations">Chapter 1</a> had taught. Changes to shared code now required a full build of affected models in the branch, even if it took longer. The lesson was that a fast pipeline must still see every model a change can reach, not only the files it touches.

> [!NOTE]
>
> ### Review Checklist — DataOps: Delivery, Observability and Cost
>
> - □ Code, configuration, contracts, tests, schedules and infrastructure all live in version control.
> - □ Every pull request runs lint, unit tests, contract checks and secret scanning.
> - □ Changed models and their dependants, including users of shared code, build on branches or clones.
> - □ Output comparisons with production appear in every pull request.
> - □ Critical tables use blue-green or shadow release with post-release checks and rollback.
> - □ Environments are created by code and test data matches the kind of test.
> - □ Pipelines emit standard metrics, logs, traces and data signals with owner labels.
> - □ Pages fire on consumer-facing symptoms; other failures become tickets.
> - □ Incidents are communicated to consumers and reviewed without blame.
> - □ Every resource carries cost tags, guardrails stop runaway spend and pull requests show cost.

*Developed as a case:* [Every value check passed](https://cesarcastrocuba.github.io/docforge-data-engineering/site/price-pipeline/index.html).

<a id="sec_19_7"></a>

## 19.7 Chapter Review

<a id="sec_19_7_1"></a>

### 19.7.1 Key Takeaways

- Small, tested, reversible changes release more often with fewer failures.
- Build changed models on realistic data and compare outputs before merge.
- Blue-green and shadow releases turn rollback into a switch.
- Observe what consumers experience: freshness, completeness and latency.
- Page on symptoms, not on every failed task, and keep runbooks beside the code.
- Make cost visible to those who cause it, and stop runaway spend with guardrails.
- A fast pipeline must still see every model that a change can reach.

<a id="sec_19_7_2"></a>

### 19.7.2 Review Questions

1.  Why do output comparisons catch errors that unit tests miss (<a href="#sec-ci-cd-for-data">Section 19.1</a>)?
2.  How do zero-copy branches change the economics of testing (<a href="#sec-environments-and-test-data">Section 19.2</a>)?
3.  What is the difference between alerting on symptoms and on failures (<a href="#sec-pipeline-observability">Section 19.3</a>)?
4.  Why should consumers be told about corrected data (<a href="#sec-incidents-and-on-call">Section 19.4</a>)?
5.  Why did the shared macro change break 37 models, and what did the team change (<a href="#sec-weekly-to-daily">Section 19.6</a>)?

<a id="sec_19_8"></a>

## 19.8 Further Reading

<!-- library:further-reading ch19 -->

- Humble, J. and Farley, D. *Continuous Delivery*. Addison-Wesley, 2010.
- Forsgren, N., Humble, J. and Kim, G. *Accelerate: The Science of Lean Software and DevOps*. IT Revolution, 2018.
- Betsy Beyer, Chris Jones, Jennifer Petoff and Niall Richard Murphy (eds.). *Site Reliability Engineering: How Google Runs Production Systems*. O’Reilly Media, 2016.
- Bergh, C., Benghiat, G. and Strod, E. *The DataOps Cookbook*, 2nd ed. DataKitchen, 2019.
- Storment, J.R. and Fuller, M. *Cloud FinOps*. O’Reilly Media, 2nd edition, 2023.
- OpenTelemetry Authors. *OpenTelemetry Specification*. Cloud Native Computing Foundation.
- Majors, C., Fong-Jones, L. and Miranda, G. *Observability Engineering*. O’Reilly, 2022.
- Apache Software Foundation. *Iceberg Branching and Tagging*. iceberg.apache.org.
- lakeFS. *lakeFS Documentation*. docs.lakefs.io.
- Project Nessie. *Nessie Documentation*. projectnessie.org.
- Google Cloud. *Introduction to Table Clones*. docs.cloud.google.com.
- Databricks. *Clone a Table*. docs.databricks.com.
- Snowflake. *Cloning Considerations*. docs.snowflake.com.
- Neon. *Branching*. neon.com/docs.
- PlanetScale. *Branching*. planetscale.com/docs.
- Xata. *Documentation*. xata.io/docs.
- Grafana Labs. *Grafana Documentation*. grafana.com/docs.
- Prometheus. *Documentation*. prometheus.io/docs.
- Datadog. *Documentation*. docs.datadoghq.com.
- Dynatrace. *Documentation*. docs.dynatrace.com.
- New Relic. *Documentation*. docs.newrelic.com.
- Splunk. *Splunk Observability Cloud*. help.splunk.com.
- Monte Carlo. *Documentation*. docs.getmontecarlo.com.
- Bigeye. *Documentation*. docs.bigeye.com.
- Sifflet. *Documentation*. docs.siffletdata.com.

<!-- /library -->

---

← [18. Backup, Restore and Recovery Drills](ch18-backup-restore-and-recovery-drills.md) · [Contents](../../README.md) · [20. Data Pipelines for Machine Learning](ch20-data-pipelines-for-machine-learning.md) →
