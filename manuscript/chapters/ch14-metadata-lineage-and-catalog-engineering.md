← [13. Building Data Products](ch13-building-data-products.md) · [Contents](../../README.md) · [15. Serving Data](ch15-serving-data.md) →

<a id="sec-metadata-lineage-catalog-engineering"></a>

# 14. Metadata, Lineage and Catalog Engineering

Every data platform reaches a size at which nobody knows everything in it. A few thousand tables, a few hundred pipelines and a few dozen teams are enough. From then on, simple questions become hard. Where does this number come from? Who reads this column? What breaks if this job fails? Which tables hold personal data? Metadata answers them, if it is collected as a by-product of the work rather than typed in afterwards. Lineage is the part of metadata that records how data flows. The catalog is where people and tools look it up. The *Data Governance Handbook*, [Chapter 5 (Inventory, Catalog and Metadata)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch05-inventory-catalog-and-metadata.md#sec-inventory-catalog-metadata), sets the policy for metadata and decides what must be known about each data set. The *Data Architecture Handbook*, [Chapter 22 (Data Operations and Observability)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch22-data-operations-observability.md#sec-data-operations-observability), designs the catalog as a platform. This chapter shows how engineers make pipelines emit metadata and lineage, connect them to a catalog and use them in daily operation. It closes with a search for every reader of a customer’s date of birth.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Nobody can say with confidence which reports depend on a table.
> - Impact analysis before a change takes days of reading code.
> - Your catalog is full of entries that nobody maintains.
> - An audit or a deletion request needs to know where personal data flows.
> - Incidents start with hours of finding which job produced a broken table.

> [!TIP]
>
> ### Key Takeaway
>
> Metadata that pipelines emit while they run stays true. Metadata that people type in afterwards decays. Build lineage into the pipeline, not into a spreadsheet.

<a id="sec-open-lineage-standards"></a>

## 14.1 Open Lineage Standards

Lineage was long locked inside each tool. Open standards let every engine, orchestrator and catalog speak the same language about runs, jobs and data sets (<a href="#fig-14-1">Figure 14.1</a>).



<a id="fig-14-1"></a>

![The core model of open lineage: runs of jobs that read and write data sets, with facets, with the retailer’s example](../../assets/diagrams/rendered/ch14-lineage-model.png)

*Figure 14.1: The core model of open lineage: runs of jobs that read and write data sets, with facets, with the retailer’s example*



<a id="sec_14_1_1"></a>

### 14.1.1 Why Lineage Needs a Standard

**Definition.** A lineage standard is a shared specification for describing which processes read and write which data, and when.

**Purpose.** It lets lineage from different tools be combined into one graph.

**What it includes.** A data platform mixes ingestion tools, transformation frameworks, distributed engines, streaming jobs and orchestrators. Each knows a piece of the flow. Without a standard, each piece stays in its own tool or is translated by custom code. With one, every tool emits events in the same format to one collector. The collector builds a graph that crosses tool boundaries.

**Why it is needed.** The most valuable lineage questions cross tools. A report built on a model built on an ingested table spans three products. Lineage that stops at each tool’s edge answers none of the interesting questions.

<a id="sec_14_1_2"></a>

### 14.1.2 Jobs, Runs and Data Sets

**Definition.** Jobs, runs and data sets are the three core entities of the open lineage model: a job is a recurring process, a run is one execution and a data set is what it reads or writes.

**Purpose.** The entities let lineage record both the design of the flow and each actual execution.

**What it includes.** A job has a stable name in a namespace, such as an orchestrator and a pipeline. A run has a unique identifier, a start and an end, and a state such as running, complete or failed. Data sets have a namespace, such as a database or a bucket, and a name. Each run event lists its input and output data sets. Repeated runs of a job build a history of what was read and written, and when.

``` json
{
  "eventType": "COMPLETE",
  "eventTime": "2026-11-03T04:12:09Z",
  "run": {"runId": "0193f0c2-6b1e-7a55-9d1e-2f6c1a8e4b10"},
  "job": {"namespace": "orchestrator.prod", "name": "sales.fct_sales_line"},
  "inputs": [{"namespace": "lakehouse", "name": "raw.pos_sales"}],
  "outputs": [{
    "namespace": "lakehouse",
    "name": "modeled.fct_sales_line",
    "facets": {"schema": {
      "_producer": "https://example.com/pipelines/sales",
      "_schemaURL": "https://openlineage.io/spec/facets/1-1-1/SchemaDatasetFacet.json",
      "fields": [
        {"name": "sale_line_id", "type": "string"},
        {"name": "net_amount_eur", "type": "decimal(12,2)"}
      ]}}
  }],
  "producer": "https://example.com/pipelines/sales",
  "schemaURL": "https://openlineage.io/spec/2-0-2/OpenLineage.json#/$defs/RunEvent"
}
```

**Why it is needed.** Design-time lineage tells what a job is supposed to read. Run-time lineage tells what it actually read last night. Incidents need the second. The model captures both with three simple entities.

<a id="sec_14_1_3"></a>

### 14.1.3 Facets

**Definition.** Facets are extensible pieces of metadata attached to jobs, runs or data sets in lineage events.

**Purpose.** They let tools add detail without changing the core model.

**What it includes.** Schema facets with the columns of a data set. Data quality facets with check results, as <a href="ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering">Chapter 11</a> produces. Column lineage facets that map output columns to input columns. Source code facets with the version of the job. Ownership and documentation facets. Error facets for failed runs. Custom facets for company needs, under a company prefix.

**Why it is needed.** Each consumer of lineage needs different detail. A catalog wants schemas; an incident tool wants errors; a privacy tool wants column mappings. Facets let one event carry all of them without a new standard for each.

<a id="sec_14_1_4"></a>

### 14.1.4 Event Transport and Collection

**Definition.** Event transport and collection are the means by which lineage events travel from emitters to a store that builds the graph.

**Purpose.** They decide whether lineage is complete, timely and safe.

**What it includes.** Emitters send events over HTTP or a message stream to a collector. The collector validates events, stores them and updates the graph. A buffer protects pipelines when the collector is down, because lineage must never fail a job. Retention of raw events for replay. Authentication of emitters, since lineage reveals where sensitive data flows. Transport to several consumers, such as a catalog and a security tool, from one stream.

**Why it is needed.** Lineage that blocks a pipeline when the collector is slow will be switched off. Lineage that loses events silently gives a false picture. Buffered, asynchronous transport with monitoring gives both safety and completeness.

<a id="sec_14_1_5"></a>

### 14.1.5 Naming Data Sets Consistently

**Definition.** Consistent naming of data sets means that every tool refers to the same physical data with the same namespace and name.

**Purpose.** It lets lineage from different tools join into one graph.

**What it includes.** Naming rules from the standard for common systems, such as a database connection string and table name. Normalization of aliases, such as a bucket path and a table name that point to the same files. Rules for views, temporary tables and staging areas. A test that finds data sets known by two names. The catalog of <a href="ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">Chapter 10</a> helps, because open tables have one identity in the catalog.

**Why it is needed.** If the ingestion tool calls a table one name and the transformation tool calls it another, the graph splits in two. Lineage then shows a table with no source and another with no consumers. Consistent names are dull work that makes lineage useful.

<a id="sec_14_1_6"></a>

### 14.1.6 Design-Time and Run-Time Lineage

**Definition.** Design-time lineage is derived from code and configuration before it runs; run-time lineage is recorded from actual executions.

**Purpose.** Knowing both lets a team use each for what it does best.

**What it includes.** Design-time lineage comes from parsing SQL, reading transformation manifests or analysing code. It is available before deployment and supports impact analysis in pull requests. Run-time lineage comes from emitters in engines and orchestrators. It shows what really happened, including dynamic queries and failed runs. Most platforms combine both: design-time for planning, run-time for operations and audit.

**Why it is needed.** Design-time lineage misses dynamic paths, such as a job that picks its input table from a parameter. Run-time lineage misses paths that have not run yet, such as a new model. A team that relies on one alone has blind spots exactly where it least expects them.

<a id="tbl-14-1"></a>



Table 14.1: Entities of the OpenLineage model

| Entity or concept | Represents | Example |
|:---|:---|:---|
| Job | Recurring process | Nightly margin model |
| Run | One execution of a job | Margin model, 3 March, 02:14 |
| Data set | Data read or written | lakehouse.sales.daily_store_sales |
| Facet | Extra metadata | Schema, column lineage, quality results |
| Namespace | Where names are unique | A database server, a bucket, an orchestrator |



**Example.** The retailer’s first lineage graph used the transformation framework’s manifest only. It showed 1,800 tables and their dependencies inside the framework. It showed no ingestion, no Spark jobs and no reports. The platform team added open lineage emitters to the orchestrator and the Spark jobs. A month later, the graph held 2,400 tables and 900 pipelines. It also showed 140 tables that were written by one name and read by another. A naming rule and a normalization step joined them.

> [!WARNING]
>
> ### Common Pitfall
>
> Lineage from one tool only. A graph built from the transformation framework shows a neat middle and nothing at the edges. Emit lineage from ingestion, processing engines, orchestrators and serving too, and check that names match.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how lineage is collected.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Run-time events from emitters in every tool | Many tools, operational use | Complete and true; needs emitters everywhere |
> | Design-time parsing of code and manifests | Impact analysis before deployment | Early and cheap; misses dynamic paths |
> | Both, joined by consistent names | Large platforms with audit needs | Best coverage; two sources to reconcile |

<a id="sec-emitting-metadata"></a>

## 14.2 Emitting Metadata from Pipelines

The best metadata is produced by the work itself. Pipelines know what they read, what they wrote and how it went. They should say so (<a href="#fig-14-2">Figure 14.2</a>).



<a id="fig-14-2"></a>

![Where metadata is emitted along a pipeline, with the retailer’s example](../../assets/diagrams/rendered/ch14-emit.png)

*Figure 14.2: Where metadata is emitted along a pipeline, with the retailer’s example*



<a id="sec_14_2_1"></a>

### 14.2.1 Integrations in Engines and Orchestrators

**Definition.** Integrations in engines and orchestrators are plug-ins that emit lineage and metadata automatically when jobs run.

**Purpose.** They capture metadata without engineers writing code for it.

**What it includes.** Listeners in distributed engines that read the query plan and emit inputs, outputs and column mappings. Plug-ins in orchestrators that emit job and run events with parent relations. Hooks in transformation frameworks that emit model lineage and test results. Configuration through environment variables or a small settings file. Integrations are added to the platform’s base images, so every job uses them.

**Why it is needed.** Metadata that depends on each engineer remembering to emit it will be incomplete. Integrations in the platform make emission a default. Engineers then add detail only where the integration cannot see.

<a id="sec_14_2_2"></a>

### 14.2.2 Manual Emission for Custom Code

**Definition.** Manual emission is the sending of lineage events from code that no integration covers, such as scripts and custom services.

**Purpose.** It closes gaps that automatic integrations leave.

**What it includes.** Client libraries that build and send events. A wrapper in the platform’s shared library that emits start and end events around a function. Explicit declaration of inputs and outputs in the code. A test in continuous integration that fails if a job declares no outputs. A short example with the <span data-source="openlineage-specification">OpenLineage</span> Python client (version 1.56), sending to the console here and to the lineage service in production:

``` python
from datetime import datetime, timezone
from uuid import uuid4
from openlineage.client import OpenLineageClient
from openlineage.client.event_v2 import (InputDataset, Job, OutputDataset,
                                         Run, RunEvent, RunState)
from openlineage.client.facet_v2 import output_statistics_output_dataset as stats

client = OpenLineageClient(config={"transport": {"type": "console"}})
job = Job(namespace="supply", name="supply.stock_snapshot")
run = Run(runId=str(uuid4()))
src = [InputDataset(namespace="lakehouse", name="supply.stock_events")]

def emit(state, outputs=None):
    client.emit(RunEvent(eventType=state, run=run, job=job, inputs=src,
                         outputs=outputs or [], producer="stock-jobs/2.3",
                         eventTime=datetime.now(timezone.utc).isoformat()))

emit(RunState.START)
rows = [("store-104", "sku-1", 12)]          # build_snapshot(...) in the real job
out = OutputDataset(namespace="lakehouse", name="supply.stock_snapshot",
    outputFacets={"outputStatistics":
                  stats.OutputStatisticsOutputDatasetFacet(rowCount=len(rows))})
emit(RunState.COMPLETE, [out])
```

**Why it is needed.** Custom code is often the most critical and least visible. A file transfer script that feeds finance may be invisible to every tool. A few lines of explicit emission put it on the map.

<a id="sec_14_2_3"></a>

### 14.2.3 Schema and Statistics Metadata

**Definition.** Schema and statistics metadata describe the structure and contents of data sets, such as columns, types, row counts and value distributions.

**Purpose.** They let users and tools understand a data set without querying it.

**What it includes.** Schemas captured on every write, with history, so that changes are visible. Row counts, sizes and partition counts. Null shares, distinct counts and ranges per column, sampled where full scans are too costly. Last modified time and freshness. Statistics feed the anomaly detection of <a href="ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering">Chapter 11</a> and the query planners of engines.

**Why it is needed.** A consumer deciding whether a table fits needs to know its shape. Opening a query editor to find out is slow and sometimes forbidden. Statistics in the catalog answer the question at a glance and without access to the data itself.

<a id="sec_14_2_4"></a>

### 14.2.4 Operational Metadata

**Definition.** Operational metadata records how pipelines ran: start, end, duration, state, volumes and cost.

**Purpose.** It supports operations, cost control and service level reporting.

**What it includes.** Run state and timings from the orchestrator. Rows read and written per step. Compute used and cost tags, as <a href="ch19-dataops-delivery-observability-and-cost.md#sec-dataops-delivery-observability-cost">Chapter 19</a> describes. Retries and failures with error messages. Links from each run to the code version and the configuration. Operational metadata is stored long enough to see trends, such as a job that grows slower every month.

**Why it is needed.** When a pipeline is late, the first question is which step was slow. When a bill rises, the first question is which job grew. Operational metadata answers both without guessing.

<a id="sec_14_2_5"></a>

### 14.2.5 Business Metadata

**Definition.** Business metadata describes data sets and fields in business terms: definitions, owners, classifications and links to glossary terms.

**Purpose.** It connects technical assets to the meanings and people that governance cares about.

**What it includes.** Owners and stewards from the contract of <a href="ch12-data-contracts-in-code.md#sec-data-contracts-in-code">Chapter 12</a>. Definitions linked to the glossary. Classifications such as personal or confidential, set in contracts or proposed by detection, as <a href="ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">Chapter 16</a> describes. Certification status. Business metadata is kept in the repository, beside the code, and pushed to the catalog by the build.

**Why it is needed.** Business metadata typed into a catalog by hand goes stale when the code changes. Kept in the repository, it changes in the same pull request. The catalog then shows what the code actually does.

<a id="sec_14_2_6"></a>

### 14.2.6 Metadata Quality

**Definition.** Metadata quality is the degree to which metadata is complete, correct and current.

**Purpose.** It decides whether people can trust the catalog and lineage graph.

**What it includes.** Checks for missing owners, descriptions and classifications on critical data sets. Checks for orphans: data sets with no producer or no reader. Checks for stale entries: data sets not written for a long time. Checks for broken lineage, such as runs without outputs. A metadata quality score per domain, reported like the data quality scores of <a href="ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering">Chapter 11</a>.

**Why it is needed.** A catalog with wrong owners sends questions to people who left. Lineage with gaps misses the consumer who will break. Metadata needs the same quality engineering as data, or nobody trusts it.

<a id="tbl-14-2"></a>



Table 14.2: Kinds of metadata and their use

| Metadata kind | Produced by | Example | Main use |
|:---|:---|:---|:---|
| Lineage | Engines, orchestrators, scripts | Job reads A, writes B | Impact, audit, incidents |
| Schema and statistics | Engines on write | 24 columns, 3.1 M rows | Understanding, anomalies |
| Operational | Orchestrator, engines | Run took 41 min, cost 12 euros | Operations, cost |
| Business | Repository, contracts | Owner, definition, class | Governance, discovery |
| Quality results | Test frameworks | 23 checks passed | Trust, reporting |



**Example.** The retailer had 320 scheduled scripts outside the main orchestrator, mostly file transfers and exports for partners. None appeared in the lineage graph. The platform team wrapped them in the shared library’s lineage context, at about ten minutes per script. Among them, 27 read customer data and sent it to external partners. Three of those partners no longer had a contract with the retailer. The exports were stopped the same week, and the privacy office reviewed the rest.

> [!WARNING]
>
> ### Common Pitfall
>
> Lineage that fails jobs. An emitter that throws an error when the collector is down will stop production pipelines and be disabled. Emit asynchronously, buffer events and alert on gaps instead.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where business metadata is maintained.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | In the repository, pushed to the catalog | Engineers own data sets | Stays current with code; non-engineers need help to edit |
> | In the catalog interface | Stewards outside engineering maintain it | Easy to edit; drifts from code |
> | Both, with sync rules | Mixed ownership | Flexible; conflicts need a rule for which wins |

<a id="sec-catalog-integration"></a>

## 14.3 Catalog Integration

The catalog is where people and tools look up metadata. Integrating with it is an engineering task, not a data entry task (<a href="#fig-14-3">Figure 14.3</a>).



<a id="fig-14-3"></a>

![A catalog fed by pipelines, repositories and platforms, read by people and tools](../../assets/diagrams/rendered/ch14-catalog.png)

*Figure 14.3: A catalog fed by pipelines, repositories and platforms, read by people and tools*



<a id="sec_14_3_1"></a>

### 14.3.1 Technical and Business Catalogs

**Definition.** A technical catalog stores the definitions of tables and their locations for engines; a business catalog presents data assets to people with descriptions, owners and lineage.

**Purpose.** Distinguishing them avoids expecting one tool to do both jobs.

**What it includes.** Technical catalogs, such as those of open table formats in <a href="ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">Chapter 10</a>, store schemas, partitions and snapshots. Engines read them on every query. Business catalogs crawl or receive metadata from technical catalogs and many other sources. They add search, documentation, lineage views and access requests. Some products combine both roles. Engineers integrate with both: the technical catalog for correctness, the business catalog for discovery.

**Why it is needed.** A technical catalog that fails stops queries. A business catalog that fails stops discovery. They have different reliability needs, owners and change rhythms. Treating them as one leads to wrong expectations of each.

<a id="sec_14_3_2"></a>

### 14.3.2 Push and Pull Integration

**Definition.** Push integration sends metadata from sources to the catalog as events; pull integration lets the catalog crawl sources on a schedule.

**Purpose.** The choice decides how fresh and complete the catalog is.

**What it includes.** Push through lineage events, build steps that publish contracts and hooks in engines. Pull through crawlers that read database schemas, storage listings and tool interfaces. Push is fresher and carries context such as run identifiers. Pull covers systems that cannot push. Most catalogs use both, with push for the platform and pull for legacy systems.

**Why it is needed.** A crawler that runs nightly shows yesterday’s schema. A pipeline that pushes on every write shows the current one. For systems that change often, push avoids a catalog that is always a day behind.

<a id="sec_14_3_3"></a>

### 14.3.3 Catalog as Code

**Definition.** Catalog as code is the practice of defining catalog content, such as descriptions, tags, owners and glossary terms, in versioned files applied by automation.

**Purpose.** It brings review and history to metadata that people maintain.

**What it includes.** Files per data set or product with business metadata. A glossary in the repository of the governance office. Build steps that validate files and push them through the catalog’s interface. Rules for which source wins when the interface and files disagree. Changes reviewed in pull requests like code.

**Why it is needed.** Catalog edits made in a web interface leave little history and no review. A wrong classification can silently remove protection. Files in a repository record who changed what and why, and they can be reviewed before taking effect.

<a id="sec_14_3_4"></a>

### 14.3.4 Certification and Status

**Definition.** Certification is a status in the catalog that marks a data set as meeting a defined standard of quality and ownership.

**Purpose.** It guides consumers toward assets they can rely on.

**What it includes.** Criteria for certification, such as an owner, a contract, tests and service levels met for 90 days. Automatic checks of the criteria from metadata. Certification granted or removed by the owner, with automated withdrawal when criteria fail. Badges in search results and on pages. Deprecated status for assets being retired.

**Why it is needed.** In a catalog of thousands of entries, consumers need a quick signal. Certification that is automatically withdrawn when quality fails is a signal they can trust. Certification granted once and never checked is a decoration.

<a id="sec_14_3_5"></a>

### 14.3.5 Integrating Access and Policies

**Definition.** Integrating access and policies means using catalog metadata, such as classifications and owners, to drive access control and data protection.

**Purpose.** It turns metadata into enforcement rather than documentation.

**What it includes.** Classifications in the catalog read by policy engines to apply masking or row filters. Access requests routed to owners named in the catalog. Tags propagated through lineage, so that a column derived from personal data inherits its class. Deletion requests that use lineage to find every copy, as <a href="ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">Chapter 16</a> describes. The *Data Architecture Handbook*, [Chapter 16 (Data Security Architecture)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch16-data-security-architecture.md#sec-data-security-architecture), designs the policy enforcement points.

**Why it is needed.** A classification that nothing reads protects nothing. When access and masking follow catalog tags, a correct classification protects data everywhere it flows. Propagation through lineage protects derived tables that nobody remembered to tag.

<a id="sec_14_3_6"></a>

### 14.3.6 Catalogs for Assistants and Agents

**Definition.** Catalogs for assistants and agents are catalog interfaces that let language model applications search metadata, understand data sets and generate queries.

**Purpose.** They let people ask about data in their own words and let agents find the right data safely.

**What it includes.** Search over descriptions, glossary and lineage in natural language. Retrieval of table schemas and definitions as context for query generation. Tool interfaces, such as servers of the <span data-source="agentic-ai-foundation-2026-model-context-protocol">Model Context Protocol</span>, that expose catalog search to assistants. Permissions applied per user, so an assistant never reveals assets the user cannot see. The *AI Systems Architecture Handbook* ([Section 6.2](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch06-retrieval-and-knowledge-architecture.md#sec-embeddings-indexes)) treats retrieval design.

**Why it is needed.** An assistant that writes queries without metadata guesses table and column meanings, often wrongly. With certified definitions and lineage as context, its answers improve sharply. The catalog becomes the memory that keeps assistants honest about data.

<a id="tbl-14-3"></a>



Table 14.3: Market examples of catalogs and lineage tools (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Open-source catalogs and lineage | <span data-product="apache-atlas">Apache Atlas</span>, <span data-product="datahub">DataHub</span>, <span data-product="marquez">Marquez</span>, <span data-product="openmetadata">OpenMetadata</span> | Run in house; open lineage support varies; the team operates them |
| Commercial business catalogs | <span data-product="alation">Alation</span>, <span data-product="atlan">Atlan</span>, <span data-product="collibra">Collibra</span> | Search, governance workflows, many connectors; license per user or asset |
| Catalogs of cloud and data platforms | <span data-product="aws-glue">AWS Glue</span> Data Catalog, <span data-product="unity-catalog">Databricks Unity Catalog</span>, <span data-product="google-cloud-knowledge-catalog">Google Cloud Knowledge Catalog</span>, <span data-product="microsoft-purview">Microsoft Purview</span>, <span data-product="snowflake-horizon-catalog">Snowflake Horizon Catalog</span> | Close to the platform’s engines and policies; weaker beyond it |



Examples, not recommendations; check the provider’s current documentation.

<a id="tbl-14-4"></a>



Table 14.4: Integrations between pipelines and the catalog

| Integration | Direction | Freshness | Typical source |
|:---|:---|:---|:---|
| Lineage events | Push | Seconds | Engines, orchestrators |
| Contract and docs publication | Push | Every build | Repositories |
| Schema crawl | Pull | Daily | Databases, legacy systems |
| Access policies from tags | Catalog to enforcement | Minutes | Policy engines |
| Assistant search | Catalog to assistants | Live | Tool interfaces |



**Example.** The retailer’s analysts started using an assistant to write queries. In its first month, about a third of its queries used the wrong table, often an old copy of sales. The platform team gave the assistant a catalog tool that searched only certified tables first and returned definitions with each schema. Wrong-table queries fell to about one in twenty in a sample review. The assistant also began to cite the product page in its answers, which sent analysts to the documentation.

> [!WARNING]
>
> ### Common Pitfall
>
> A catalog filled by data entry. A team that asks stewards to describe 2,400 tables by hand will finish a third and see the rest decay. Generate what can be generated, and ask people only for meanings that only they know.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what the business catalog is built on.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Open-source catalog run in house | Engineering capacity, open standards valued | Control and no license; operation is yours |
> | Commercial catalog | Many non-technical users, governance workflows | Rich features; license cost and connectors to check |
> | Catalog of the main data platform | Most data on one platform | Tight integration; weaker for other sources |

<a id="sec-column-level-lineage"></a>

## 14.4 Column-Level Lineage

Table lineage tells which tables feed which. Column lineage tells which fields feed which. Many important questions need the finer grain (<a href="#fig-14-4">Figure 14.4</a>).



<a id="fig-14-4"></a>

![Table lineage shows a link; column lineage shows which fields carry the data](../../assets/diagrams/rendered/ch14-column.png)

*Figure 14.4: Table lineage shows a link; column lineage shows which fields carry the data*



<a id="sec_14_4_1"></a>

### 14.4.1 Why Column Lineage Matters

**Definition.** Column lineage records, for each output column, the input columns from which it is derived and how.

**Purpose.** It answers questions about individual fields that table lineage cannot.

**What it includes.** Which reports use a column that a producer wants to remove. Where a personal field flows, including fields derived from it. Which inputs explain a wrong value. Which columns in a wide table are never used. Column lineage distinguishes direct copies, transformations and aggregations, and columns used only in filters or joins.

**Why it is needed.** Table lineage says that a report depends on the customer table. It cannot say whether the report uses the date of birth or only the name. For a privacy request or a field change, that difference decides whether the report matters.

<a id="sec_14_4_2"></a>

### 14.4.2 Deriving Column Lineage from SQL

**Definition.** Deriving column lineage from SQL means parsing queries to map each output column to the input columns it uses.

**Purpose.** It produces column lineage for most transformations without changes to code.

**What it includes.** Parsers that understand the SQL dialects of the platform. Resolution of aliases, common table expressions and subqueries. Expansion of “select star” using known schemas. Handling of functions, case expressions and window functions. Classification of each dependency: copy, transformation, aggregation, filter or join. Parsing runs at build time for design-time lineage and on executed queries for run-time lineage.

**Why it is needed.** Most transformations on modern platforms are SQL. Parsing them gives column lineage for the bulk of the estate at low cost. The remaining cases need other methods, but SQL parsing does most of the work.

<a id="sec_14_4_3"></a>

### 14.4.3 Column Lineage from Engines

**Definition.** Column lineage from engines is extracted from the execution plans of distributed processing engines at run time.

**Purpose.** It covers transformations written in code rather than SQL.

**What it includes.** Listeners that read the logical plan of a job and map output fields to input fields. Coverage of data frame operations, user-defined functions with known inputs and joins. Limits where code transforms data opaquely, such as a function that takes a whole row. Emission as a column lineage facet in open lineage events.

**Why it is needed.** Pipelines in Python or Scala on distributed engines are invisible to SQL parsers. Engine listeners close much of that gap. Where they cannot see inside a function, the engineer can declare the mapping explicitly.

<a id="sec_14_4_4"></a>

### 14.4.4 Propagating Classifications

**Definition.** Propagating classifications is the automatic transfer of tags, such as personal or confidential, from input columns to the output columns derived from them.

**Purpose.** It keeps protection on data as it is transformed and copied.

**What it includes.** Rules for each kind of dependency: a copy inherits the tag; a transformation usually inherits it; an aggregation above a threshold may remove it; a filter or join passes a weaker tag, because it still reveals something about the person. Suggestions to owners rather than silent changes, for cases that need judgment. Review of propagated tags in pull requests. Integration with policy engines that apply masking by tag.

**Why it is needed.** A date of birth copied into a new table without its tag loses its protection. Propagation through column lineage catches such copies automatically. It also finds derived fields, such as an age band, that still carry personal meaning.

<a id="sec_14_4_5"></a>

### 14.4.5 Limits and Gaps

**Definition.** The limits of column lineage are the cases in which automated methods cannot determine or can only approximate field-level dependencies.

**Purpose.** Knowing them avoids false confidence in a complete-looking graph.

**What it includes.** Dynamic SQL built from strings. Code that transforms whole records, such as machine learning features computed in a library. Exports to files and spreadsheets outside the platform. Reports that compute fields in the reporting tool. Data copied by people. Each gap is listed, and critical paths are checked by manual declaration or by tests.

**Why it is needed.** A lineage graph never says “I do not know”. It simply lacks an edge. A team that treats the graph as complete will miss the consumer behind the gap. Marking known gaps keeps the graph honest.

<a id="sec_14_4_6"></a>

### 14.4.6 Column Lineage in Pull Requests

**Definition.** Column lineage in pull requests is the display of the downstream impact of a change to a column in the review of that change.

**Purpose.** It puts impact analysis where the decision is made.

**What it includes.** A bot that comments on pull requests with the list of downstream columns, reports and owners affected by changed or removed columns. Severity based on certification and use. Automatic addition of owners of affected products as reviewers. Links to the lineage view for detail. The check uses design-time lineage for new code and run-time lineage for actual use.

**Why it is needed.** Impact analysis done after the merge is incident analysis. In the pull request, the engineer still has time to choose a safer change, such as expand and contract from <a href="ch12-data-contracts-in-code.md#sec-data-contracts-in-code">Chapter 12</a>.

<a id="tbl-14-5"></a>



Table 14.5: Methods for column lineage

| Method | Covers | Misses | Cost |
|:---|:---|:---|:---|
| SQL parsing at build time | SQL models and views | Dynamic SQL, code | Low |
| Engine listeners at run time | Data frame jobs | Opaque functions | Medium |
| Manual declaration | Custom code, scripts | Whatever is not declared | Effort per job |
| Reporting tool integration | Fields in reports | Calculated fields in some tools | Varies by tool |



**Example.** Before a migration, the retailer wanted to change the format of product codes. Table lineage showed 140 downstream tables. Column lineage showed that only 52 used the product code itself. The others joined on an internal key. The team changed the 52 with expand and contract and left the rest alone. The migration took five weeks instead of the twelve first estimated.

> [!WARNING]
>
> ### Common Pitfall
>
> Trusting a complete-looking graph. Column lineage hides its gaps: a report that computes a field in the reporting tool simply has no edge. List known gaps and test critical paths, especially for personal data.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how column lineage is obtained.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | SQL parsing only | Most transformations are SQL | Cheap and broad; code paths missing |
> | Parsing plus engine listeners | Mixed SQL and code pipelines | Broad coverage; more integration work |
> | Parsing, listeners and manual declarations for critical paths | Personal data and regulated reports | Best coverage; ongoing effort |

<a id="sec-lineage-in-operations"></a>

## 14.5 Lineage in Operations

Lineage pays for itself in daily operation. It speeds up incidents, guides changes and supports audits (<a href="#fig-14-5">Figure 14.5</a>).



<a id="fig-14-5"></a>

![Lineage used for incidents: upstream to find the cause, downstream to find the impact](../../assets/diagrams/rendered/ch14-ops.png)

*Figure 14.5: Lineage used for incidents: upstream to find the cause, downstream to find the impact*



<a id="sec_14_5_1"></a>

### 14.5.1 Impact Analysis

**Definition.** Impact analysis is the use of lineage to find everything that a planned change or a failure will affect.

**Purpose.** It lets teams warn the right people and choose safer changes.

**What it includes.** Downstream traversal from the changed or failed asset. Filtering by certification, use and criticality. Owners of affected assets listed with contacts. Estimated impact on service levels. Notifications to owners for planned changes, with the notice period of Chapter 12. The same traversal runs automatically when a breaker of <a href="ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering">Chapter 11</a> opens.

**Why it is needed.** Without lineage, impact analysis means asking around and hoping. Questions sent to a shared channel get partial answers. A traversal names every affected owner in seconds.

<a id="sec_14_5_2"></a>

### 14.5.2 Root Cause Analysis

**Definition.** Root cause analysis with lineage is the upstream traversal from a broken asset to find the change or failure that caused it.

**Purpose.** It shortens the search for causes during incidents.

**What it includes.** Upstream traversal with run history: which inputs changed, which jobs failed, which code was deployed. Comparison of schemas and statistics before and after. Correlation with source system releases. Ordering of suspects by time and distance. Operational metadata from the earlier section makes the traversal meaningful.

**Why it is needed.** A broken report has dozens of possible causes. Lineage with run history narrows them to a few in minutes. The difference between a one-hour and a one-day incident is often how fast the cause is found.

<a id="sec_14_5_3"></a>

### 14.5.3 Alert Routing by Lineage

**Definition.** Alert routing by lineage is the sending of data alerts to the owners of downstream assets that a fault affects.

**Purpose.** It tells consumers of a problem before they discover it.

**What it includes.** An alert on a source table expanded to the owners of affected products and reports. Messages that state the impact: “the margin report will be late today”. Suppression of duplicate alerts on downstream assets that fail for the same cause. Status on product pages updated automatically. Integration with the incident process of <a href="ch19-dataops-delivery-observability-and-cost.md#sec-dataops-delivery-observability-cost">Chapter 19</a>.

**Why it is needed.** Consumers who learn of a fault from a status note keep their trust. Consumers who find a wrong figure in a meeting lose it. Lineage lets the platform tell them first. Suppression keeps one fault from becoming fifty alerts.

<a id="sec_14_5_4"></a>

### 14.5.4 Lineage for Audit and Compliance

**Definition.** Lineage for audit and compliance is the use of lineage records as evidence of how regulated figures and personal data are processed.

**Purpose.** It answers auditors and regulators with facts rather than descriptions.

**What it includes.** Lineage of regulated reports from source to figure, with the code version of each step. Records of where personal data flows, used for records of processing and for deletion. Evidence that controls, such as checks and masking, ran on each path. Retention of lineage history as long as the audit period requires. Export of lineage subgraphs for auditors.

**Why it is needed.** An auditor asked to trust a diagram drawn for the audit will test it. A lineage record emitted by the pipelines themselves is evidence of what actually happened. It also costs far less to produce every year.

<a id="sec_14_5_5"></a>

### 14.5.5 Cleaning Up with Lineage

**Definition.** Cleaning up with lineage is the use of lineage and usage data to find and retire assets that nobody uses.

**Purpose.** It reduces cost, risk and confusion in the platform.

**What it includes.** Lists of tables with no readers for a defined period, such as 90 days. Lists of jobs that write only to unused tables. Lists of copies of personal data with no current purpose. A retirement process with notice to owners. Savings tracked per retirement. The retailer’s storage review in the *Data Governance Handbook*, [Chapter 18 (Storage Strategy and Cost Governance)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch18-storage-strategy-and-cost-governance.md#sec-storage-strategy-and-cost-governance), used such lists.

**Why it is needed.** Platforms grow by addition. Nobody deletes a table that someone might need. Lineage shows who needs it. When the answer is nobody, the table can go, and its storage and risk go with it.

<a id="tbl-14-6"></a>



Table 14.6: Uses of lineage

| Use | Direction | Input | Output |
|:---|:---|:---|:---|
| Impact analysis | Downstream | Changed asset | Affected owners and assets |
| Root cause | Upstream | Broken asset | Suspect changes and failures |
| Alert routing | Downstream | Failed check | Notified consumers |
| Audit | Both | Regulated figure or personal field | Evidence subgraph |
| Clean-up | Downstream, with usage | All assets | Unused assets to retire |



**Example.** The retailer ran its first clean-up from lineage and access logs in the second year. It found 610 tables with no reader in 90 days and 140 jobs that wrote only to them. After notices to owners and a check of periodic schedules, 520 tables and 118 jobs were retired. Storage fell by about 60 terabytes, and the nightly batch finished 40 minutes earlier. Twelve of the retired tables held copies of customer data. Removing them also removed them from the scope of future deletion requests.

> [!WARNING]
>
> ### Common Pitfall
>
> Lineage only for incidents. A graph consulted only when something breaks is rarely trusted, because nobody keeps it healthy. Use it daily in pull requests, alert routing and clean-up, and its gaps get noticed and fixed.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how lineage reaches daily work.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Comments in pull requests | Engineers change shared assets often | Impact seen before merge; needs reliable lineage |
> | Alert routing to downstream owners | Many consumers, frequent incidents | Consumers warned first; needs owners in catalog |
> | Periodic clean-up reports | Large estate with unused assets | Savings and less risk; needs usage data |

<a id="sec-finding-who-reads-a-column"></a>

## 14.6 Worked Example — Finding Who Reads a Column

**Context and constraints.** The governance office decided to stop using customers’ full date of birth outside two purposes: age verification and legally required records. Other uses would get an age band. The privacy office asked the data team which assets used the date of birth. Table lineage answered quickly: 11 tables and reports read the customer table’s columns in a way that might include it. The privacy officer asked for certainty, because the change would be reported to the data protection officer.

**Alternatives considered.** The team weighed three approaches.

<a id="tbl-14-7"></a>



Table 14.7: Options considered for finding who reads the field

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Trust table lineage and review the 11 assets | Fast | Rejected: table lineage could not show derived fields or copies |
| Ask all teams to report their uses | Covers manual copies | Kept as a complement; answers were incomplete alone |
| Column lineage with propagation, plus checks for gaps | Finds derived fields and copies | Chosen |



**Outcome.** The team enabled column lineage from SQL parsing and from engine listeners on the Spark jobs. It traced the date of birth through every derived column. Column lineage found 63 downstream assets. Twenty-nine copied the field directly, 21 derived an age or age band, and 13 used it only in filters, for example for birthday campaigns. Six assets were exports to partners. The team marked every derived column as personal through propagation and replaced the date with an age band or birthday month in 54 assets. Seven assets that nobody used were retired. The two permitted uses kept the full date, with access limited to their service identities.

<a id="tbl-14-8"></a>



Table 14.8: Table lineage and column lineage compared

| Measure | Table lineage | Column lineage |
|:---|:---|:---|
| Assets found reading the field | 11 | 63 |
| Derived fields found | 0 | 21 |
| Exports to partners found | 2 | 6 |
| Time to produce the list | 1 hour | 3 days (first time), 5 minutes after |
| Assets changed | n/a | 54 |





<a id="fig-14-6"></a>

![Where the date of birth flowed: what table and column lineage found, what each group became, and the gap outside the graph. Dotted: table lineage, incomplete; dashed: the path lineage missed.](../../assets/diagrams/rendered/ch14-retailer-birthdate.png)

*Figure 14.6: Where the date of birth flowed: what table and column lineage found, what each group became, and the gap outside the graph. Dotted: table lineage, incomplete; dashed: the path lineage missed.*



**Costs and measures.** Enabling column lineage took three weeks for two engineers, mostly to install listeners and fix naming mismatches. The changes to the 54 assets took two months across six teams. The list of affected assets became a saved query. When a second field, the customer’s phone number, came under review, the list took five minutes (<a href="#fig-14-6">Figure 14.6</a>).

**Failure scenario.** A month after the change, the marketing team’s birthday campaign still used full dates. The privacy office found it during a routine check of campaign data. The campaign tool received a weekly spreadsheet built by an analyst from a report. The report computed the date in the reporting tool’s own formula language. No lineage method covered calculated fields in that tool, and the analyst’s spreadsheet lived outside the platform.

The team added the reporting tool’s metadata interface to the lineage collection, which covered most calculated fields. It made a list of known lineage gaps, with the reporting tool’s remaining blind spots and manual exports. The privacy office added a quarterly attestation by owners of reports that feed external tools. The campaign moved to a governed export from the customer product, using the age band and the birthday month only. The lesson was that a lineage graph shows edges, not gaps, and the gaps need their own list.

> [!NOTE]
>
> ### Review Checklist — Metadata, Lineage and Catalog Engineering
>
> - □ Every engine, orchestrator and script emits lineage in one open standard.
> - □ Data sets have one name across tools, and a test finds duplicates.
> - □ Emitters never fail jobs; events are buffered and gaps are alerted.
> - □ Schemas, statistics, operational and business metadata flow to the catalog automatically.
> - □ Business metadata lives in repositories and is pushed by the build.
> - □ Certification is granted on criteria and withdrawn automatically when they fail.
> - □ Classifications propagate through column lineage and drive masking.
> - □ Pull requests show downstream impact of changed columns.
> - □ Known lineage gaps are listed, and critical paths are checked by other means.
> - □ Lineage is used daily for incidents, alerts, audits and clean-up.

<a id="sec_14_7"></a>

## 14.7 Chapter Review

<a id="sec_14_7_1"></a>

### 14.7.1 Key Takeaways

- Metadata emitted by pipelines stays true; metadata typed in afterwards decays.
- An open lineage standard lets every tool contribute to one graph.
- Consistent names for data sets are the dull work that makes lineage useful.
- Column lineage answers privacy and change questions that table lineage cannot.
- Catalog metadata should drive access and masking, not only documentation.
- Assistants write better queries with certified definitions as context.
- A lineage graph shows edges, not gaps; keep a list of the gaps.

<a id="sec_14_7_2"></a>

### 14.7.2 Review Questions

1.  Why does lineage need an open standard on a platform with many tools (<a href="#sec-open-lineage-standards">Section 14.1</a>)?
2.  How should a lineage emitter behave when its collector is unavailable (<a href="#sec-emitting-metadata">Section 14.2</a>)?
3.  Why is certification useful only when it can be withdrawn automatically (<a href="#sec-catalog-integration">Section 14.3</a>)?
4.  What can column lineage find that table lineage cannot (<a href="#sec-column-level-lineage">Section 14.4</a>)?
5.  Which gap let the birthday campaign keep full dates, and how was it closed (<a href="#sec-finding-who-reads-a-column">Section 14.6</a>)?

<a id="sec_14_8"></a>

## 14.8 Further Reading

<!-- library:further-reading ch14 -->

- OpenLineage. *OpenLineage Specification*. LF AI and Data Foundation.
- Ikeda, R. and Widom, J. “Data Lineage: A Survey”. Stanford InfoLab Technical Report, 2009.
- Halevy, A. et al. “Goods: Organizing Google’s Datasets”. *Proceedings of SIGMOD*, 2016.
- Strengholt, P. *Data Management at Scale*, 2nd ed. O’Reilly Media, 2023.
- DAMA International. *DAMA-DMBOK: Data Management Body of Knowledge*, 2nd ed., revised. Technics Publications, 2024.
- Agentic AI Foundation. *Model Context Protocol Specification*, version 2026-07-28.
- Reis, J. and Housley, M. *Fundamentals of Data Engineering*. O’Reilly Media, 2022.
- Apache Software Foundation. *Apache Atlas*. atlas.apache.org.
- DataHub Project. *DataHub Documentation*. LF AI & Data Foundation.
- Marquez Project. *Marquez*. marquezproject.ai.
- OpenMetadata. *OpenMetadata Documentation*. docs.open-metadata.org.
- Alation. *Documentation*. docs.alation.com.
- Atlan. *Documentation*. docs.atlan.com.
- Collibra. *Collibra Platform Documentation*. productresources.collibra.com.
- Amazon Web Services. *AWS Glue Data Catalog*. docs.aws.amazon.com.
- Databricks. *Unity Catalog*. docs.databricks.com.
- Google Cloud. *Knowledge Catalog Overview*. docs.cloud.google.com.
- Microsoft. *Microsoft Purview Unified Catalog*. learn.microsoft.com.
- Snowflake. *Snowflake Horizon Catalog*. docs.snowflake.com.

<!-- /library -->

---

← [13. Building Data Products](ch13-building-data-products.md) · [Contents](../../README.md) · [15. Serving Data](ch15-serving-data.md) →
