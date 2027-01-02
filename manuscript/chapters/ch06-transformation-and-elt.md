← [5. Ingestion](ch05-ingestion.md) · [Contents](../../README.md) · [7. Distributed Processing with Spark and Hadoop](ch07-distributed-processing-spark-hadoop.md) →

<a id="sec-transformation-and-elt"></a>

# 6. Transformation and ELT

Transformation is where data becomes information. A sale becomes a margin, a click becomes a session and a delivery becomes a service level. For decades, this work happened before loading, in tools that extracted, transformed and loaded data on servers of their own. Cheap storage and powerful analytical engines reversed the order. Data is now loaded first and transformed inside the platform, mostly in SQL. That change brought software practices into analytics: version control, tests, reviews, modular code and documentation generated from code. This chapter treats transformation as software. It covers SQL-based transformation, the frameworks that organize it, incremental models, testing and documentation as code. The closing example rebuilds the retailer’s margin model and finds that “incremental” can mean “incomplete” when costs arrive late.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Business rules live in long scripts that few people dare to change.
> - Transformations run in a fixed order that someone maintains by hand.
> - Full rebuilds of large tables no longer fit the night.
> - Numbers change after a release, and nobody knows which change caused it.
> - Documentation of models is missing or out of date.

> [!TIP]
>
> ### Key Takeaway
>
> Treat transformations as software. Write small named models with explicit dependencies and tests. Make incremental logic know how late its inputs can be, and build documentation from the same code.

<a id="sec-sql-based-transformation"></a>

## 6.1 SQL-Based Transformation

Most transformation in modern platforms is written in SQL and executed by the platform’s engine. That simple fact changed who builds pipelines (<a href="#fig-6-1">Figure 6.1</a>).



<a id="fig-6-1"></a>

![A 1,900-line script split into 14 models inside the platform](../../assets/diagrams/rendered/ch06-elt.png)

*Figure 6.1: A 1,900-line script split into 14 models inside the platform*



<a id="sec_6_1_1"></a>

### 6.1.1 ETL and ELT

**Definition.** ETL transforms data before loading it into the target, and ELT loads raw data first and transforms it inside the target platform.

**Purpose.** The distinction explains where compute runs, where raw data lives and who can write transformations.

**What it includes.** ETL tools ran transformations on dedicated servers, often with graphical designers. Only cleaned data reached the warehouse. ELT keeps raw data in the platform and runs transformations with the platform’s engine. It suits elastic engines and columnar storage. It lets anyone who writes SQL build models. ETL remains useful where data must be filtered or protected before it reaches the platform. Personal data that must never land in clear text is the usual case.

**Why it is needed.** The choice affects cost, skills and security. ELT brought speed and access, and also raw sensitive data in the platform. Knowing both lets a team use ELT by default and ETL where protection or volume demands it.

<a id="sec_6_1_2"></a>

### 6.1.2 Models as Select Statements

**Definition.** A model is a named transformation, expressed as a select statement, whose result is stored as a table or view.

**Purpose.** It breaks transformation logic into small units that can be read, tested and reused.

**What it includes.** Each model selects from sources or from other models. The framework or engine decides how to store it: as a view, a table, an incremental table or an ephemeral step inlined into others. Models are small, ideally doing one thing: cleaning a source, joining two entities or computing one family of measures. Names follow conventions that show the layer and subject, such as “stg_orders” or “fct_sales_line”.

**Why it is needed.** A transformation written as one large script hides its steps. A model per step exposes them. Reviewers see what changed. Tests target one step. Other models reuse a cleaned source instead of cleaning it again.

<a id="sec_6_1_3"></a>

### 6.1.3 Layers of Models

**Definition.** Layers of models organize transformations from source-shaped data to consumer-shaped data.

**Purpose.** They give each model a clear role and limit who depends on what.

**What it includes.** A staging layer with one model per source object, renaming, typing and lightly cleaning. An intermediate layer that joins and reshapes. A marts layer with facts, dimensions and wide tables for consumers. Rules state which layer may read which: marts read intermediate and staging models, never raw sources directly. The layers map onto the cleaned and modeled layers of <a href="ch05-ingestion.md#sec-ingestion">Chapter 5</a>.

**Why it is needed.** Without layering rules, a report reads a raw table, a mart reads another mart’s intermediate step and dependencies become a web. Changing a source then breaks things in unexpected places. Layers keep the graph readable.

<a id="sec_6_1_4"></a>

### 6.1.4 Macros and Reuse

**Definition.** Macros are reusable pieces of transformation logic that generate SQL.

**Purpose.** They avoid repeating the same expression in many models.

**What it includes.** Functions for currency conversion, retail calendars, surrogate keys and standard cleaning. Generated boilerplate, such as the type 2 logic of <a href="ch04-data-modeling-in-practice.md#sec-data-modeling-in-practice">Chapter 4</a>. Templating languages in transformation frameworks provide macros. They should stay small and tested. Complex macros that generate whole models make the produced SQL hard to read, so frameworks show the compiled SQL for review.

**Why it is needed.** A currency conversion copied into 40 models will be wrong in some of them after the next rule change. One macro, tested, is changed once. The opposite risk is real too: a macro language can become a second programming language that only one person understands.

<a id="sec_6_1_5"></a>

### 6.1.5 Naming and Style Conventions

**Definition.** Naming and style conventions are the agreed rules for naming models, columns and files and for formatting code.

**Purpose.** They make a large project navigable by people who did not write it.

**What it includes.** Prefixes that show the layer, such as “stg\_”, “int\_”, “fct\_” and “dim\_”. Column names in one case style, with units and currencies in the name where they matter, such as “net_amount_eur”. Boolean columns that read as questions, such as “is_return”. Timestamps that say which clock they use. One model per file, with the file named after the model. A formatter and a linter applied automatically, so that reviews discuss logic instead of commas.

**Why it is needed.** A project of six hundred models without conventions forces every reader to open files to learn what they hold. With conventions, the name alone tells the layer, the grain and often the unit. New engineers become productive in days instead of weeks, and agents that write models follow the same rules, as <a href="ch23-evolving-data-platforms.md#sec-evolving-data-platforms">Chapter 23</a> discusses.

<a id="sec_6_1_6"></a>

### 6.1.6 SQL Dialects and Portability

**Definition.** SQL dialects are the variations of SQL between engines, in functions, types and syntax.

**Purpose.** Awareness of them decides how portable transformations are.

**What it includes.** Date functions, string functions, handling of nulls in aggregates, semi-structured data access and merge syntax differ between engines. Frameworks and libraries can translate between dialects for common constructs. Portability has a cost: avoiding engine-specific features means giving up some performance and clarity. Most teams choose one main engine and accept some lock-in, documented.

**Why it is needed.** A migration from one engine to another is often estimated by counting tables. The real effort lies in dialect-specific functions spread through hundreds of models. Keeping them in macros makes that effort visible and smaller.

<a id="sec_6_1_7"></a>

### 6.1.7 Python and Other Languages in Transformation

**Definition.** Non-SQL transformations are models written in a general-purpose language, executed by the platform or beside it.

**Purpose.** They handle logic that SQL expresses poorly.

**What it includes.** Parsing complex text, calling libraries for geography or statistics, applying machine learning models and handling deeply nested documents. Many platforms run Python data frame code next to SQL models, with the same dependency graph. Such models need the same tests and reviews. They often run slower and cost more than SQL, so they are used where SQL is genuinely unsuitable.

**Why it is needed.** Forcing everything into SQL produces unreadable queries. Writing everything in Python loses the engine’s optimizer. A mixed graph, with a clear rule for when to use which, gives the best of both.

**Example.** The retailer’s merchandising team had a 1,900-line script that computed product performance. It cleaned three sources, applied promotions, converted currencies and computed 31 measures. It was split into 14 models across three layers. Two currency conversions with different rounding were found in the process. They had produced differences of up to 0.3 % between countries for three years.

> [!WARNING]
>
> ### Common Pitfall
>
> Reading raw sources from marts. A mart that reads a raw table directly bypasses cleaning, tests and contracts. When the source changes, the mart breaks first and loudest. Enforce layering rules with a check in continuous integration.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where a transformation runs.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | SQL model inside the platform | Logic fits SQL, data already loaded | Optimized, readable; tied to engine dialect |
> | General-purpose language model in the platform | Parsing, libraries, nested data | Flexible; slower, more to test |
> | Before loading, outside the platform | Data must be protected or reduced first | Control at the border; separate tooling |

<a id="sec-transformation-frameworks"></a>

## 6.2 Transformation Frameworks

Frameworks turn a folder of SQL files into a tested, ordered and documented pipeline (<a href="#fig-6-2">Figure 6.2</a>).



<a id="fig-6-2"></a>

![A transformation framework builds a graph from references between models](../../assets/diagrams/rendered/ch06-framework.png)

*Figure 6.2: A transformation framework builds a graph from references between models*



<a id="sec_6_2_1"></a>

### 6.2.1 What a Framework Provides

**Definition.** A transformation framework is a tool that compiles, orders, runs, tests and documents SQL and other models.

**Purpose.** It removes the manual work of ordering scripts and gives transformations the structure of a software project.

**What it includes.** References between models, from which the framework builds a dependency graph. Materialization choices per model. Compilation of templates into SQL for the target engine. Runs of all models, a subset or those affected by a change. Tests declared next to models. Documentation and lineage generated from code. Environments for development, test and production. Packages for sharing macros between projects.

**Why it is needed.** Without a framework, teams maintain execution order by hand, in scripts or schedulers. They add a model and forget to place it before its consumers. A framework derives the order from the code itself.

<a id="sec_6_2_2"></a>

### 6.2.2 Dependency Graphs

**Definition.** A dependency graph is the directed graph of models and the references between them.

**Purpose.** It defines the order of execution and the impact of a change.

**What it includes.** Each reference to another model is an edge. Sources are the roots, and consumer-facing models the leaves. The framework runs models in topological order and in parallel where possible. Selectors pick a model with its ancestors or descendants. The graph is the basis for lineage at model level, and for running only what a change affects in continuous integration.

**Why it is needed.** The graph answers “what breaks if I change this?” before the change is made. It also shows structural problems: models with dozens of parents, long chains and cycles that the framework refuses to run.

<a id="sec_6_2_3"></a>

### 6.2.3 Materializations

**Definition.** A materialization is the way a model’s result is stored: view, table, incremental table, ephemeral or materialized view.

**Purpose.** It balances freshness, cost and query speed per model.

**What it includes.** Views compute on every query and cost nothing to build. Tables compute once per run and are fast to query. Incremental tables add or update only new data. Ephemeral models are inlined into their consumers. Materialized views and dynamic tables are maintained by the engine. Staging models are often views, marts tables and large facts incremental.

<a id="tbl-6-1"></a>



Table 6.1: Materializations compared

| Materialization | Build cost | Query cost | Freshness | Typical use |
|:---|:---|:---|:---|:---|
| View | None | Recomputed each query | Always current | Staging, light logic |
| Table | Full rebuild each run | Low | As of last run | Dimensions, small marts |
| Incremental table | Only new or changed data | Low | As of last run | Large facts |
| Ephemeral | None, inlined | In the consumer | As the consumer | Shared fragments |
| Engine-maintained view | Managed by engine | Low | Near current | Aggregates, simple joins |



**Why it is needed.** Everything as a view makes dashboards slow and expensive. Everything as a table makes runs long. Choosing per model, by size and access, is one of the most effective cost levers in a platform.

<a id="sec_6_2_4"></a>

### 6.2.4 Environments and Deferral

**Definition.** Environments are separate targets for development, testing and production, and deferral lets a development run reuse production models it did not change.

**Purpose.** They let engineers test changes on realistic data without rebuilding the whole project.

**What it includes.** Each engineer has a personal schema or catalog. Continuous integration builds changed models and their descendants in a temporary environment. Deferral points unchanged references at production models, so that a change to one mart does not require rebuilding hundreds of upstream models. Production runs from the main branch only.

**Why it is needed.** A project of 600 models cannot be rebuilt for every change. Without deferral, engineers skip testing or wait hours. With it, a change is built and tested in minutes against production data that the engineer may read.

<a id="sec_6_2_5"></a>

### 6.2.5 Packages and Shared Logic

**Definition.** Packages are reusable collections of macros, tests and models shared between projects.

**Purpose.** They spread common logic and conventions across teams.

**What it includes.** Public packages for date utilities, testing helpers and common source models. Internal packages for the company’s calendar, currency rules, key generation and naming checks. Packages are versioned and upgraded deliberately. Their owners are named, as <a href="ch01-data-engineering-foundations.md#sec-data-engineering-foundations">Chapter 1</a> recommends for any shared code.

**Why it is needed.** Each domain that writes its own retail calendar will define week one differently. An internal package with tests gives every domain the same calendar and the same fiscal year.

<a id="sec_6_2_6"></a>

### 6.2.6 Choosing a Framework

**Definition.** Choosing a framework means selecting the tool that will hold the company’s transformation logic for years.

**Purpose.** It balances features, engine support, skills, openness and cost.

**What it includes.** Criteria come in four groups. First, support for the team’s engines, materializations and incremental strategies. Second, testing, documentation and state management between runs. Third, compilation speed on large projects, licensing and hosting. Fourth, community, hiring market and how models are stored. Plain files under version control are a minimum, as Chapter 1 argues.

**Why it is needed.** Frameworks hold years of business logic. Switching later means translating every model and macro. Criteria written down at the start keep the decision explainable.

<a id="tbl-6-2"></a>



Table 6.2: Market examples of transformation frameworks (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Open-source frameworks | <span data-product="dbt">dbt Core</span>, <span data-product="sqlmesh">SQLMesh</span> | Models as files; run anywhere; SQLMesh, now hosted by the Linux Foundation, tracks model versions and state natively |
| Managed or commercial platforms | <span data-product="coalesce">Coalesce</span>, dbt platform (dbt Labs, merged with Fivetran in 2026), <span data-product="matillion">Matillion</span> | Hosted development, scheduling and governance features; licenses |
| Declarative pipelines in data platforms | <span data-product="google-cloud-dataform">Dataform</span> (Google Cloud), Dynamic Tables (Snowflake), <span data-product="lakeflow-spark-declarative-pipelines">Lakeflow Spark Declarative Pipelines</span> (Databricks) | Integrated with one platform’s engine and catalog |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer’s analytics engineers maintained about 640 models in one project. Continuous integration rebuilt everything for each change and took 70 minutes. Engineers batched changes to avoid waiting, and reviews grew large. With deferral and selection of changed models, a typical check took six minutes. Pull requests shrank to a median of four files.

> [!WARNING]
>
> ### Common Pitfall
>
> One giant project. A single project for all domains eventually takes minutes just to compile, and every team waits for every other. Split by domain when the project grows, with published models as interfaces between projects.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how transformation projects are organized.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One project for all domains | Small platform, one team | Simple; slow and crowded as it grows |
> | One project per domain, shared packages | Several domains, federated team | Ownership clear; interfaces between projects |
> | Projects per data product | Mature data product practice | Independent releases; more coordination of shared logic |

<a id="sec-incremental-models"></a>

## 6.3 Incremental Models

Full rebuilds stop fitting the night as data grows. Incremental models process only what is new, and must know what “new” means (<a href="#fig-6-3">Figure 6.3</a>).



<a id="fig-6-3"></a>

![An incremental model merges new and changed rows into an existing table, with the retailer’s example](../../assets/diagrams/rendered/ch06-incremental.png)

*Figure 6.3: An incremental model merges new and changed rows into an existing table, with the retailer’s example*



<a id="sec_6_3_1"></a>

### 6.3.1 Incremental Strategies

**Definition.** An incremental strategy defines how an incremental model combines new data with the existing table.

**Purpose.** It keeps large tables current at a fraction of the cost of a full rebuild.

**What it includes.** Append adds new rows and suits immutable events. Merge updates rows by key and inserts new ones. Delete and insert removes affected keys or partitions and inserts their new versions. Insert overwrite replaces whole partitions. Microbatch strategies process fixed time slices independently. Each engine supports some strategies better than others.

<a id="tbl-6-3"></a>



Table 6.3: Incremental strategies

| Strategy | Suits | Requires | Risk |
|:---|:---|:---|:---|
| Append | Immutable events | No duplicates in input | Duplicates on rerun |
| Merge by key | Updated records | Unique key in each batch | Slow on huge tables without pruning |
| Delete and insert | Changed groups of rows | Clear grouping key | Short gaps during the step in some engines |
| Insert overwrite of partitions | Facts partitioned by date | Complete data per partition | Partial input overwrites good data |
| Microbatch by time slice | Event-time data with late arrivals | Event time on every row | Slices outside lookback never corrected |



**Why it is needed.** The strategy decides whether reruns are safe and whether late data is handled. An append strategy on data that can be corrected produces duplicates. A partition overwrite with partial input deletes good rows. Each strategy has a failure mode that must be matched to the data.

<a id="sec_6_3_2"></a>

### 6.3.2 Watermarks and Lookback Windows

**Definition.** A watermark marks how far an incremental model has processed, and a lookback window reprocesses a margin before it.

**Purpose.** Together they catch late and corrected data that arrives after its period was first processed.

**What it includes.** The model reads source rows whose arrival or update time is after the watermark minus the lookback. The lookback is chosen from evidence: how late do corrections arrive? Store sales may arrive up to two days late, supplier costs may be corrected weeks later. A lookback that is too short misses them. One that is too long costs nearly as much as a full rebuild.

``` sql
-- Incremental margin model, a starting point: reprocess rows that arrived in a
-- lookback window, then merge by key. It ignores later cost changes and deleted
-- lines; Section 6.6 shows why cost corrections need their own path.
-- :lookback_start = the watermark minus a lookback set from measured lateness.
MERGE INTO modeled.fct_margin t
USING (
  SELECT sale_line_id, business_date, net_amount_eur, cost_eur,
         net_amount_eur - cost_eur AS margin_eur
  FROM cleaned.sales_with_cost
  WHERE arrived_at >= :lookback_start
    AND arrived_at <  :interval_end
  QUALIFY row_number() OVER (PARTITION BY sale_line_id ORDER BY arrived_at DESC) = 1
) s
ON t.sale_line_id = s.sale_line_id   -- add a business_date range here to prune
WHEN MATCHED THEN UPDATE SET net_amount_eur = s.net_amount_eur,
  cost_eur = s.cost_eur, margin_eur = s.margin_eur
WHEN NOT MATCHED THEN INSERT
  (sale_line_id, business_date, net_amount_eur, cost_eur, margin_eur)
  VALUES (s.sale_line_id, s.business_date, s.net_amount_eur, s.cost_eur, s.margin_eur);
```

**Why it is needed.** The lookback is the most important number in an incremental model and often the least considered. It is usually copied from an example. It should be measured from the data and reviewed when sources change.

<a id="sec_6_3_3"></a>

### 6.3.3 Late-Arriving Data in Incremental Models

**Definition.** Late-arriving data in incremental models is input whose period has already been processed.

**Purpose.** Handling it keeps incremental tables equal to what a full rebuild would produce.

**What it includes.** Measure lateness per source: the distribution of the gap between event time and arrival time. Choose a lookback that covers nearly all of it. Route data later than the lookback to a correction path, which reprocesses its period on demand. Monitor the share of rows arriving later than the lookback.

**Why it is needed.** An incremental table that silently differs from its full rebuild is wrong in a way nobody sees. The difference grows with every late correction it misses.

<a id="sec_6_3_4"></a>

### 6.3.4 Full Refreshes and Drift

**Definition.** A full refresh rebuilds an incremental model from scratch, and drift is the difference that accumulates between incremental and full results.

**Purpose.** Periodic refreshes or comparisons detect and remove drift.

**What it includes.** Drift comes from missed late data, changed logic not applied to history and non-deterministic transformations. Some teams schedule full refreshes weekly or monthly. Others compare incremental and full results on a sample of partitions. A full refresh is also needed after logic changes that affect history, and the framework can mark models whose code changed.

**Why it is needed.** Without refreshes or comparisons, an incremental model can drift for years. When someone finally rebuilds it, history changes, and every report since then is called into question.

<a id="sec_6_3_5"></a>

### 6.3.5 State and Idempotency in Incremental Runs

**Definition.** State in incremental runs is the information about what has been processed, and idempotency ensures that rerunning a period gives the same result.

**Purpose.** They make incremental models safe to retry and backfill.

**What it includes.** State can come from the target itself, such as its maximum timestamp, or from a separate record of processed periods. Deriving it from the target is simple but fragile when the target is changed by hand. Time-slice processing, where each period is processed independently and replaced, is the most robust approach. It allows any period to be rerun without affecting others.

**Why it is needed.** Incremental models that depend on the order of previous runs cannot be backfilled in parallel. When a bug requires reprocessing a year, they must run day by day for hours. Independent periods can run side by side.

<a id="sec_6_3_6"></a>

### 6.3.6 Performance of Incremental Merges

**Definition.** The performance of incremental merges is the time and cost of combining new rows with large existing tables.

**Purpose.** It decides whether incremental models stay cheaper than rebuilds as tables grow.

**What it includes.** Merges are fast when the engine can prune the target to the affected partitions or files. Filtering the target by date in the merge condition enables pruning. Clustering by the merge key helps. Merges on huge tables without pruning read the whole target every run and can be slower than a rebuild. Open table formats, described in <a href="ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">Chapter 10</a>, add their own maintenance needs after frequent merges.

**Why it is needed.** An incremental model that reads its entire two-terabyte target every hour has saved nothing. Engineers who check query plans and bytes scanned catch this before it reaches the cost report.

**Example.** The retailer’s sales-line fact was rebuilt every night, which took 3 hours 40 minutes by the second year. It became an incremental model with time slices per day and a lookback of three days. Analysis of a year of arrival times showed that 99.97 % of sales lines arrived within that window. The nightly run fell to 18 minutes. A weekly comparison of eight random days against a full rebuild has found no drift since the first month.

> [!WARNING]
>
> ### Common Pitfall
>
> Copying the lookback from an example. A lookback of one day is fine for clicks and wrong for supplier invoices. Measure lateness for each source, and document why the lookback has its value.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how an incremental model guards against drift.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Scheduled full refresh | Moderate table size, rebuild fits a weekend | Simple, certain; periodic cost |
> | Sampled comparison with full results | Large tables, rebuild costly | Cheaper; detects rather than prevents |
> | Time slices with measured lookback and correction path | Event-time data with known lateness | Robust; needs lateness monitoring |

*Developed as a case:* [Every value check passed](https://cesarcastrocuba.github.io/docforge-data-engineering/site/price-pipeline/index.html).

<a id="sec-testing-transformations"></a>

## 6.4 Testing Transformations

Transformations are code that produces data. Both the code and the data need tests (<a href="#fig-6-4">Figure 6.4</a>).



<a id="fig-6-4"></a>

![Tests at three levels around a transformation model](../../assets/diagrams/rendered/ch06-tests.png)

*Figure 6.4: Tests at three levels around a transformation model*



<a id="sec_6_4_1"></a>

### 6.4.1 Data Tests on Models

**Definition.** Data tests on models check properties of a model’s output each time it is built.

**Purpose.** They catch errors in data and logic before consumers see them.

**What it includes.** Uniqueness of keys at the declared grain. Absence of nulls in required columns. Referential relationships between facts and dimensions. Accepted values for categorical columns. Ranges for measures. Freshness of sources. Tests are declared next to the model and run after each build. Failures stop dependent models or raise warnings, depending on severity.

**Why it is needed.** A model without tests is a promise without evidence. The most common data defects, such as duplicate keys and orphan facts, are caught by a handful of generic tests that take minutes to write.

<a id="sec_6_4_2"></a>

### 6.4.2 Unit Tests with Fixed Inputs

**Definition.** Unit tests for transformations run a model’s logic on small, fixed input rows and compare the result with expected rows.

**Purpose.** They prove that the logic is right independently of what today’s data contains.

**What it includes.** Input rows written by hand, including edge cases: nulls, duplicates, boundary dates, negative quantities, returns and currency changes. Expected outputs written by hand. Frameworks support unit tests on models by mocking their inputs. Unit tests run in continuous integration, quickly and without production data.

**Why it is needed.** Data tests check today’s data, which may not contain the case that breaks the logic. A unit test with a return on the last day of a fiscal year checks that case forever, whether or not it occurs this week.

<a id="sec_6_4_3"></a>

### 6.4.3 Regression Tests on Output

**Definition.** Regression tests compare a model’s output after a change with its output before the change.

**Purpose.** They show exactly what a change does to the data.

**What it includes.** Build the changed model in a test environment and compare with production: row counts, sums of measures, distributions and differences per key. Expected differences are explained in the pull request. Unexpected ones block the merge. Tools compare tables efficiently by hashing rows or summarizing by groups.

**Why it is needed.** Reviewers read SQL and imagine its effect. A comparison shows the real effect. “This change alters margin in Spain by 1.2 %” in a pull request starts the right conversation before release, not after.

<a id="sec_6_4_4"></a>

### 6.4.4 Test Coverage and Severity

**Definition.** Test coverage describes which models and columns have tests, and severity describes what happens when a test fails.

**Purpose.** Together they focus testing where errors would hurt most.

**What it includes.** Minimum tests per layer, enforced in continuous integration: every model has a key test, every fact has relationship tests. Severity levels such as warn and error, with thresholds for some tests. Critical data sets, named by the *Data Governance Handbook*, [Chapter 3 (Operating Model, Roles and Stewardship)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch03-operating-model-roles-and-stewardship.md#sec-operating-model-roles), have stricter coverage. Coverage is measured and reported per domain.

**Why it is needed.** Without rules, tests accumulate where engineers are careful and are missing where they are rushed. Minimums ensure a floor everywhere. Severity prevents alert fatigue from minor issues while stopping serious ones.

<a id="sec_6_4_5"></a>

### 6.4.5 Testing Business Rules with Owners

**Definition.** Testing business rules with owners means writing expected results together with the people who own the rules.

**Purpose.** It confirms that the code implements what the business means.

**What it includes.** The owner of a measure provides cases: “a return within 30 days reduces net sales in the month of the sale”. The engineer turns them into unit tests. Disputes over expected results surface before code is released. The tests become the executable specification of the rule.

**Why it is needed.** Many errors are not bugs in code but misunderstandings of the rule. A test written with the owner catches them. A test written alone confirms the engineer’s misunderstanding.

<a id="sec_6_4_6"></a>

### 6.4.6 Tests in Continuous Integration

**Definition.** Tests in continuous integration run automatically on every proposed change.

**Purpose.** They stop defects before they reach production.

**What it includes.** Linting and formatting of SQL. Compilation of all models. Unit tests. Building changed models and their descendants with deferral. Data tests on those builds. Regression comparison with production. Checks of layering rules and naming. Results posted on the pull request. <a href="ch19-dataops-delivery-observability-and-cost.md#sec-dataops-delivery-observability-cost">Chapter 19</a> extends this into full delivery.

**Why it is needed.** Tests that run only on someone’s laptop do not run. Tests in continuous integration run on every change by every person, including the urgent change on a Friday afternoon.

**Example.** The retailer’s margin team added a regression check to continuous integration. In its first month, it blocked a change that looked like a rename of a column. The comparison showed margin falling by 4 % in one category. The rename had changed a join from product variant to product, and costs of different sizes had been averaged. The fix took ten minutes. Found in production, it would have reached a board report.

> [!WARNING]
>
> ### Common Pitfall
>
> Tests that always pass. Tests with thresholds so loose that they never fail give false comfort. Review failing and passing tests alike, and tighten thresholds as data stabilizes.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what blocks a change from merging.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Compilation and unit tests only | Early project, few models | Fast; data errors pass |
> | Plus data tests on changed models | Established project | Catches most defects; needs test environment |
> | Plus regression comparison with production | Critical data sets, finance | Shows real impact; more compute per change |

<a id="sec-documentation-as-code"></a>

## 6.5 Documentation as Code

Documentation that lives apart from code goes out of date. Documentation generated from code stays current (<a href="#fig-6-5">Figure 6.5</a>).



<a id="fig-6-5"></a>

![Documentation generated from the same files as the models, with the retailer’s example](../../assets/diagrams/rendered/ch06-docs.png)

*Figure 6.5: Documentation generated from the same files as the models, with the retailer’s example*



<a id="sec_6_5_1"></a>

### 6.5.1 Descriptions Next to Code

**Definition.** Descriptions next to code are explanations of models and columns stored in the same repository and files as the models.

**Purpose.** They keep documentation in the same review process as the logic it describes.

**What it includes.** A description for each model: what one row means, the grain, the main business rules and known limitations. A description for each column, especially derived measures. Owners and contact points. Tags for classification and domain. Frameworks read these files and publish them. A change to logic and its description go through one review.

**Why it is needed.** Documentation in a wiki falls behind with the first change nobody remembers to write up. Documentation next to code is updated by the same pull request, or the reviewer asks why it was not.

<a id="sec_6_5_2"></a>

### 6.5.2 Generated Documentation and Lineage

**Definition.** Generated documentation is a site or catalog entry produced automatically from code, descriptions and the dependency graph.

**Purpose.** It gives consumers an always-current view of models, columns and their dependencies.

**What it includes.** Pages per model with description, columns, tests, compiled SQL and upstream and downstream models. Graph views of lineage. Search across models. Export to the enterprise catalog, as <a href="ch14-metadata-lineage-and-catalog-engineering.md#sec-metadata-lineage-catalog-engineering">Chapter 14</a> describes. Regeneration on every release.

**Why it is needed.** Consumers ask the same questions repeatedly: what does this column mean, where does it come from, can I trust it? Generated documentation answers them without a meeting.

<a id="sec_6_5_3"></a>

### 6.5.3 Definitions of Measures

**Definition.** A measure definition states precisely how a business measure is computed.

**Purpose.** It ensures that a name such as “net sales” means one thing everywhere.

**What it includes.** Formula, grain, filters, treatment of returns, discounts, taxes and currencies, and the owner who approves changes. Definitions belong to the glossary that the *Data Governance Handbook*, <a href="ch05-ingestion.md#sec-ingestion">Chapter 5</a> (Inventory, Catalog and Metadata), describes. Their implementation lives in one model or in a semantic layer, as <a href="ch15-serving-data.md#sec-serving-data">Chapter 15</a> shows. Other models reference them rather than recompute them.

**Why it is needed.** Different definitions under one name are the most common reason why numbers disagree in meetings. A written definition implemented once removes the disagreement at its root.

<a id="sec_6_5_4"></a>

### 6.5.4 Decision Records for Models

**Definition.** A decision record for a model explains a significant choice about its design and why it was made.

**Purpose.** It preserves the reasoning that future maintainers need.

**What it includes.** Short records in the repository: the context, the options, the choice and its consequences. Examples: why returns are attributed to the month of the original sale. Why one source wins over another for product cost. Why a lookback is five days. Linked from the model’s description.

**Why it is needed.** A rule that looks wrong may be right for a reason nobody remembers. Without a record, a new engineer “fixes” it and reopens a question that took the business three months to settle.

<a id="sec_6_5_5"></a>

### 6.5.5 Documentation Quality Checks

**Definition.** Documentation quality checks verify that required documentation exists and is meaningful.

**Purpose.** They keep documentation from decaying into empty templates.

**What it includes.** Checks in continuous integration that every mart model has a description, an owner and column descriptions. Checks that descriptions are not placeholders. Coverage reports per domain. Reviews that read the description as well as the code.

**Why it is needed.** Required fields without checks fill with “TODO”. Simple automated checks raise the floor. Reviews keep the content honest.

<a id="sec_6_5_6"></a>

### 6.5.6 Writing for Consumers

**Definition.** Writing for consumers means documenting data in the terms of the people who use it, not those who built it.

**Purpose.** It makes documentation useful to analysts and business users.

**What it includes.** Start with what a row represents and what questions the model answers. Explain measures with examples. State known limitations plainly, such as “franchise stores report weekly, not daily”. Avoid internal jargon and source system codes without explanation. Include an example query for common questions.

**Why it is needed.** Documentation written for engineers lists columns and types. Analysts need to know whether they can use the table for their question. A description that answers that saves a support request for every new user.

**Example.** The retailer’s analytics engineers measured support questions about marts for one quarter. Sixty percent asked what a column meant or why two numbers differed. Descriptions, measure definitions and limitations were added to the 40 most-used models. Support questions about those models fell by about half in the following quarter.

> [!WARNING]
>
> ### Common Pitfall
>
> Descriptions that repeat names. A column “net_sales” described as “the net sales” helps nobody. Describe the rule: what is included, what is excluded and in which currency.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where measure definitions are implemented.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | In one model per measure family | Few consumers, mostly SQL users | Simple; tools may recompute differently |
> | In a semantic layer | Many tools and consumers | One definition for all tools; another layer to run |
> | In each report | Never for shared measures | Fast to build; definitions diverge |

<a id="sec-rebuilding-the-margin-model"></a>

## 6.6 Worked Example — Rebuilding the Margin Model

**Context and constraints.** Margin per product, store and week was the retailer’s most important analytical measure. It was computed by about 140 SQL scripts on the old warehouse, run in a fixed order by a scheduler. The run took five hours and failed about twice a month. Only two people understood it. Product costs came from supplier invoices, which were often corrected weeks after delivery. The model had to move to the lakehouse within four months, with results matching the old model to within 0.1 % per category and month.

**Alternatives considered.** The team considered three approaches.

<a id="tbl-6-4"></a>



Table 6.4: Options considered for rebuilding the margin model

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Translate the 140 scripts one to one | Fast, low risk of differences | Rejected: would preserve every hidden problem |
| Rewrite as models in a framework, full rebuild nightly | Clean and simple | Rejected: rebuild estimated at four hours on the new platform |
| Rewrite as layered models, incremental for large facts | Clean, fast | Chosen |



**Outcome.** The 140 scripts became 46 models in three layers, with 210 tests and documentation generated from code.

<a id="tbl-6-5"></a>



Table 6.5: The margin model before and after the rebuild

| Measure                  | Old model   | New model  |
|:-------------------------|:------------|:-----------|
| Scripts or models        | 140 scripts | 46 models  |
| Run time                 | 5 hours     | 40 minutes |
| Failures per month       | ~2          | ~0.2       |
| Tests                    | None        | 210        |
| People able to change it | 2           | 9          |





<a id="fig-6-6"></a>

![140 scripts became 46 layered models, and supplier cost corrections arrived after the three-day lookback](../../assets/diagrams/rendered/ch06-retailer-margin.png)

*Figure 6.6: 140 scripts became 46 layered models, and supplier cost corrections arrived after the three-day lookback*



**Costs and measures.** The rebuild took about 95 engineer-days, including six weeks of parallel running. Comparison showed differences above 0.1 % in four categories. Three came from known defects in the old scripts, which finance accepted as corrections. One came from a rounding difference in the new code, which was fixed (<a href="#fig-6-6">Figure 6.6</a>).

**Failure scenario.** At the first quarterly close after go-live, finance compared margin from the model with margin from the general ledger. The model showed 0.6 % more margin for the quarter, about 1.1 million euros. The difference was concentrated in fresh produce and in the first two months of the quarter.

The incremental margin model used the same three-day lookback as the sales fact. It recomputed margin for sales lines that had arrived recently. It did not recompute old sales lines when their costs changed. Supplier invoices for fresh produce were often corrected 30 to 60 days after delivery, mostly upward, as weights and prices were settled. The old model had rebuilt everything every night, so it always used the latest costs. The new model had frozen costs at the time of the sale’s processing.

The parallel run had lasted six weeks, too short for corrections older than three days to show their full effect. The team changed the model so that a cost correction triggers reprocessing of every affected week. A correction path keyed by product and delivery date does the work. A monthly full refresh was added as a safety net. A test now compares cost totals per supplier and month between the model and the cost source. The quarter was restated in the model before the board saw it. The lesson was written into the team’s checklist: an incremental model’s lookback must cover every input, not only the main one.

> [!NOTE]
>
> ### Review Checklist — Transformation and ELT
>
> - □ Transformations are small named models in layers with enforced rules.
> - □ Dependencies come from references in code, not from a hand-kept order.
> - □ Materializations are chosen per model by size and access.
> - □ Development and continuous integration use separate environments with deferral.
> - □ Every incremental model has a measured lookback for each of its inputs.
> - □ Incremental models are compared with or refreshed from full rebuilds.
> - □ Models have data tests, unit tests for business rules and regression checks.
> - □ Business owners provide expected results for their rules.
> - □ Descriptions, owners and measure definitions live next to the code.
> - □ Significant design choices are recorded with their reasons.

*Developed as a case:* [Every value check passed](https://cesarcastrocuba.github.io/docforge-data-engineering/site/price-pipeline/index.html).

<a id="sec_6_7"></a>

## 6.7 Chapter Review

<a id="sec_6_7_1"></a>

### 6.7.1 Key Takeaways

- Transformation is software: small models, explicit dependencies, tests and reviews.
- ELT by default; ETL where data must be protected before it lands.
- Choose materializations per model; they are a major cost lever.
- An incremental model is only as good as its lookback, for every input.
- Data tests check today’s data; unit tests check the logic forever.
- Regression comparison shows what a change really does.
- Documentation next to code stays true; documentation elsewhere decays.

<a id="sec_6_7_2"></a>

### 6.7.2 Review Questions

1.  When is ETL still preferable to ELT (<a href="#sec-sql-based-transformation">Section 6.1</a>)?
2.  What does a transformation framework derive from references between models (<a href="#sec-transformation-frameworks">Section 6.2</a>)?
3.  How should a lookback window be chosen (<a href="#sec-incremental-models">Section 6.3</a>)?
4.  Why are unit tests with fixed inputs needed in addition to data tests (<a href="#sec-testing-transformations">Section 6.4</a>)?
5.  Which input did the margin model’s lookback ignore, and how was it fixed (<a href="#sec-rebuilding-the-margin-model">Section 6.6</a>)?

<a id="sec_6_8"></a>

## 6.8 Further Reading

<!-- library:further-reading ch06 -->

- Reis, J. and Housley, M. *Fundamentals of Data Engineering*. O’Reilly Media, 2022.
- Kimball, R. and Caserta, J. *The Data Warehouse ETL Toolkit*. Wiley, 2004.
- Handy, T. “What, Exactly, Is dbt?”. dbt Labs blog, 2017.
- Beck, K. *Test-Driven Development: By Example*. Addison-Wesley, 2002.
- Nygard, M. “Documenting Architecture Decisions”. Cognitect blog, 2011.
- dbt Labs. *dbt Documentation*. docs.getdbt.com.
- SQLMesh project. *SQLMesh*. Linux Foundation. github.com/SQLMesh/sqlmesh.
- Coalesce. *Coalesce Documentation*. docs.coalesce.io.
- Matillion. *Matillion Documentation*. docs.matillion.com.
- Google Cloud. *Dataform Documentation*. cloud.google.com.
- Snowflake. *Dynamic Tables*. docs.snowflake.com.
- Databricks. *Lakeflow Spark Declarative Pipelines*. docs.databricks.com.

<!-- /library -->

---

← [5. Ingestion](ch05-ingestion.md) · [Contents](../../README.md) · [7. Distributed Processing with Spark and Hadoop](ch07-distributed-processing-spark-hadoop.md) →
