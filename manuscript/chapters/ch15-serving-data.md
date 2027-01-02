← [14. Metadata, Lineage and Catalog Engineering](ch14-metadata-lineage-and-catalog-engineering.md) · [Contents](../../README.md) · [16. Privacy Engineering in Pipelines](ch16-privacy-engineering-in-pipelines.md) →

<a id="sec-serving-data"></a>

# 15. Serving Data

Data earns its keep at the moment someone uses it. Everything before that moment is cost: ingestion, transformation, tests and storage. Serving is the last step, and it is where the platform meets the people and programs that judge it. A report that loads in thirty seconds undoes months of careful engineering. So do two dashboards that disagree on last week’s sales, or a lookup that times out. Serving has many shapes. Analysts query tables, applications call interfaces, marketing tools receive audiences, and everyone wants the same metric to mean the same thing. The *Software Architecture Handbook* ([Section 10.4](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch10-data-design.md#sec-cqrs)) treats read models inside one system. This chapter treats serving across systems. It covers serving layers, interfaces over data, reverse ETL, semantic layers with metrics in code, and caching. It closes with the retailer’s effort to make “net sales” mean one thing.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Two reports show different values for the same metric.
> - Applications query analytical tables directly and suffer slow, uneven answers.
> - Business tools need data from the platform and receive it by manual exports.
> - Query costs rise because every dashboard recomputes the same aggregates.
> - You are asked to put metrics in front of an assistant that answers in natural language.

> [!TIP]
>
> ### Key Takeaway
>
> Serve each consumer through the layer that fits its access pattern, and define every metric once, in code. Two definitions of one metric will eventually produce two numbers.

<a id="sec-serving-layers"></a>

## 15.1 Serving Layers

A serving layer is the store and interface from which consumers read. Different access patterns need different layers (<a href="#fig-15-1">Figure 15.1</a>).



<a id="fig-15-1"></a>

![Serving layers by access pattern, all fed from the modeled core](../../assets/diagrams/rendered/ch15-serving.png)

*Figure 15.1: Serving layers by access pattern, all fed from the modeled core*



<a id="sec_15_1_1"></a>

### 15.1.1 Access Patterns

**Definition.** An access pattern is the way a consumer reads data, described by its shape, volume, latency and concurrency.

**Purpose.** It is the main input to choosing a serving layer.

**What it includes.** Scans and aggregates over large ranges, typical of reports and analysis. Lookups of single records by key, typical of applications. Fresh aggregates with many concurrent users, typical of operational dashboards and user-facing analytics. Text and similarity search, typical of catalogs and assistants. Bulk exports to tools. Each pattern is written down with numbers: rows per query, answers per second, latency at the 95th percentile.

**Why it is needed.** Engines are built for patterns. An analytical engine scans a billion rows well and serves a single row slowly. A key-value store does the reverse. Choosing the layer without the pattern produces a system that works in tests and fails at peak.

<a id="sec_15_1_2"></a>

### 15.1.2 The Analytical Layer

**Definition.** The analytical layer serves scans and aggregates over modeled tables to analysts, reports and models.

**Purpose.** It answers broad questions over large history at acceptable cost.

**What it includes.** Warehouse or lakehouse engines over columnar tables, as Chapters <a href="ch02-data-formats-serialization.md#sec-data-formats-serialization">2</a> and <a href="ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">10</a> describe. Modeled tables such as stars and wide tables from <a href="ch04-data-modeling-in-practice.md#sec-data-modeling-in-practice">Chapter 4</a>. Partitioning and clustering for common filters. Materialized aggregates for frequent queries. Workload isolation so that heavy analysis does not slow scheduled reports. Concurrency limits and queues for peaks such as month-end.

**Why it is needed.** Most consumers of a data platform use this layer. Its design decides the speed of every report. A well-laid-out table answers in seconds; a badly laid-out one scans terabytes for each click.

<a id="sec_15_1_3"></a>

### 15.1.3 The Low-Latency Layer

**Definition.** The low-latency layer serves single records or small sets by key within milliseconds to applications.

**Purpose.** It lets applications use platform data without querying analytical engines.

**What it includes.** Key-value or document stores, or relational databases, loaded from the modeled core. Keys chosen for the application’s lookups, such as product and store. Loading by stream for freshness or by batch for daily data. Replication across zones for availability. Clear separation from the analytical layer, so that application load never competes with analysis. The *Data Architecture Handbook*, <a href="ch03-working-with-databases-from-code.md#sec-working-with-databases-from-code">Chapter 3</a> (Choosing Data Stores), compares the store families.

**Why it is needed.** An application calling an analytical engine for each page view will be slow and costly at peak. A low-latency copy built for its keys answers in milliseconds. The available-stock product of <a href="ch13-building-data-products.md#sec-building-data-products">Chapter 13</a> used such a layer for its API port.

<a id="sec_15_1_4"></a>

### 15.1.4 Real-Time Analytical Stores

**Definition.** Real-time analytical stores are engines built to serve fresh aggregates to many concurrent users with sub-second latency.

**Purpose.** They support operational dashboards and analytics inside customer-facing products.

**What it includes.** Ingestion from streams with data visible in seconds. Columnar storage with indexes and pre-aggregation. Thousands of queries per second on recent data. Limited support for complex joins, compared with warehouses. Typical uses: store performance dashboards during a sale, supplier portals that show sales to suppliers and monitoring.

**Why it is needed.** A warehouse serves a few dozen analysts well. It struggles to serve five hundred store and department managers refreshing a dashboard every minute during Black Friday. Real-time analytical stores fill that gap.

<a id="sec_15_1_5"></a>

### 15.1.5 Search and Vector Layers

**Definition.** Search and vector layers serve text, attribute and similarity queries over documents and records.

**Purpose.** They support catalog search, internal search and retrieval for assistants.

**What it includes.** Search engines with text indexes, facets and ranking. Vector indexes for similarity over embeddings. Hybrid queries that combine both. Loading from the core or from document pipelines. Chapters <a href="ch21-building-ingestion-for-retrieval.md#sec-building-ingestion-retrieval">21</a> and <a href="ch22-working-with-vector-and-search-stores.md#sec-vector-and-search-stores">22</a> treat ingestion for retrieval and vector stores in depth.

**Why it is needed.** Search is a serving pattern of its own. Neither a warehouse nor a key-value store ranks results by relevance. Treating search as a separate layer with its own pipeline avoids bending other stores to a job they do badly.

<a id="sec_15_1_6"></a>

### 15.1.6 One Core, Many Layers

**Definition.** One core, many layers is the principle that every serving layer is loaded from the same modeled data, not built separately from sources.

**Purpose.** It keeps answers consistent across layers.

**What it includes.** The modeled core in the lakehouse as the single place where business rules are applied. Each layer loaded by a pipeline that adds only what the layer needs, such as keys or indexes. Reconciliation between layers, such as counts and totals. Contracts per layer, as ports of a product in <a href="ch13-building-data-products.md#sec-building-data-products">Chapter 13</a>. Layers that can be rebuilt from the core.

**Why it is needed.** When each layer applies business rules itself, the web shop and the report disagree on available stock. One core with thin loading pipelines keeps them aligned. It also makes each layer replaceable, since it can be rebuilt.

<a id="tbl-15-1"></a>



Table 15.1: Market examples of serving stores (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Real-time analytical stores | <span data-product="apache-druid">Apache Druid</span>, <span data-product="apache-pinot">Apache Pinot</span>, <span data-product="clickhouse">ClickHouse</span>, <span data-product="starrocks">StarRocks</span> | Fresh aggregates for many users; joins more limited than warehouses |
| Low-latency key-value and document stores | <span data-product="amazon-dynamodb">Amazon DynamoDB</span>, <span data-product="azure-cosmos-db">Azure Cosmos DB</span>, <span data-product="mongodb">MongoDB</span>, <span data-product="redis">Redis</span> | Millisecond lookups by key; analytics stays elsewhere |
| Warehouses and lakehouse engines | <span data-product="amazon-redshift">Amazon Redshift</span>, <span data-product="databricks">Databricks</span> SQL, <span data-product="google-bigquery">Google BigQuery</span>, <span data-product="microsoft-fabric">Microsoft Fabric</span>, <span data-product="snowflake">Snowflake</span>, <span data-product="trino">Trino</span> | Scans and aggregates over large history; latency in seconds |



Examples, not recommendations; check the provider’s current documentation.

<a id="tbl-15-2"></a>



Table 15.2: Serving layers

| Layer | Pattern | Latency | Freshness | Typical consumer |
|:---|:---|:---|:---|:---|
| Analytical | Scans, aggregates | Seconds | Minutes to a day | Analysts, reports |
| Low-latency | Lookups by key | Milliseconds | Seconds to a day | Applications |
| Real-time online analytical processing (OLAP) | Fresh aggregates, many users | Sub-second | Seconds | Operational dashboards |
| Search and vector | Relevance, similarity | Tens of milliseconds | Minutes | Search, assistants |
| Reverse ETL | Records to tools | Minutes to hours | Hours | Marketing, sales, service |



**Example.** During its first Black Friday with a new store dashboard, the retailer served 600 store and department managers from the warehouse. Queries queued, and the dashboard took up to two minutes to load at peak. The warehouse bill for the day was eight times normal. The next year, the dashboard read from a real-time analytical store fed by the sales stream. Loads stayed under one second at peak. The warehouse was left to analysts, who noticed that their queries were faster too.

> [!WARNING]
>
> ### Common Pitfall
>
> One engine for every pattern. Using the warehouse for application lookups and live dashboards works until the first peak. Write down each access pattern with numbers and choose the layer that fits it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the serving layer for a new consumer.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Analytical layer | Scans and aggregates, latency in seconds | Simple, one place; poor for lookups and many users |
> | Low-latency copy | Lookups by key, milliseconds | Fast; another store to load and reconcile |
> | Real-time analytical store | Fresh aggregates for many users | Sub-second at scale; another engine to operate |

<a id="sec-apis-over-data"></a>

## 15.2 APIs over Data

Applications and partners often need data through an interface rather than a table. An interface over data adds contracts, security and limits to the read path (<a href="#fig-15-2">Figure 15.2</a>).



<a id="fig-15-2"></a>

![An interface over data with its controls](../../assets/diagrams/rendered/ch15-api.png)

*Figure 15.2: An interface over data with its controls*



<a id="sec_15_2_1"></a>

### 15.2.1 Why an Interface over Data

**Definition.** An interface over data is a programmatic endpoint that returns data from the platform in a defined shape to authorized clients.

**Purpose.** It decouples consumers from the storage and lets the producer control how data is read.

**What it includes.** Endpoints for lookups, lists and small aggregates. A schema for requests and responses. Authentication and authorization per client. Limits on rate and response size. Versioning. The interface hides whether data comes from a key-value store, a cache or a real-time store, and allows the producer to change that.

**Why it is needed.** A client that reads tables directly depends on their layout, their engine and their credentials. When any of these change, the client breaks. An interface absorbs the change and keeps the promise.

<a id="sec_15_2_2"></a>

### 15.2.2 REST, GraphQL and gRPC

**Definition.** REST, GraphQL and gRPC are three common styles for interfaces over data, differing in how requests and responses are structured.

**Purpose.** Knowing their strengths lets teams pick the style that suits their consumers.

**What it includes.** Resource-oriented interfaces over HTTP with predictable endpoints and good caching. Query-language interfaces that let clients ask for exactly the fields they need, at the cost of harder caching and query cost control. Remote procedure call interfaces with binary encoding and strong typing, suited to service-to-service calls. The *Software Architecture Handbook* compares interface styles in depth.

**Why it is needed.** A partner integration, a mobile app and an internal service have different needs. Choosing one style for all is possible but not always wise. The choice should follow consumers, not fashion.

<a id="sec_15_2_3"></a>

### 15.2.3 Pagination, Filtering and Limits

**Definition.** Pagination, filtering and limits are the controls that keep data interfaces from returning or scanning too much.

**Purpose.** They protect both the client and the serving store from oversized requests.

**What it includes.** Cursor-based pagination that stays stable while data changes. Filters on indexed fields only. Maximum page sizes. Rate limits per client and burst limits. Timeouts on server-side queries. Bulk access through files or shares rather than through paging millions of records. Clear error messages when limits are reached.

**Why it is needed.** A client that asks for all products with no limit can take down a store at peak. Limits stated in the contract and enforced at the gateway prevent that. Bulk needs go to bulk channels.

<a id="sec_15_2_4"></a>

### 15.2.4 Security of Data Interfaces

**Definition.** Security of data interfaces covers authentication, authorization, filtering of fields and records, and protection against abuse.

**Purpose.** It ensures that each client sees only what it may see.

**What it includes.** Client identities with credentials from a secret store. Scopes per endpoint. Row filters by client, such as a supplier seeing only its own products. Field masking for personal data. Protection against enumeration of identifiers. Logging of access for audit. The *Security Architecture Handbook* ([Chapter 17](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch17-application-and-api-security.md#sec-application-api-security)) treats application and interface security.

**Why it is needed.** Data interfaces expose platform data beyond its usual walls. A missing row filter can show one supplier the sales of another. Security belongs in the design of the interface, tested like any other requirement.

<a id="sec_15_2_5"></a>

### 15.2.5 Generated Interfaces

**Definition.** Generated interfaces are endpoints produced automatically from table or product definitions rather than written by hand.

**Purpose.** They let teams offer interfaces quickly for simple lookups.

**What it includes.** Tools that turn a table definition into read endpoints with filters and pagination. Interfaces generated from a semantic layer, which serve metrics by dimension. Configuration of exposed fields, filters and limits. Generated documentation and client libraries. Custom code only for behavior that generation cannot express.

**Why it is needed.** Writing an interface by hand for every product is slow. Generated interfaces cover most lookups in hours. Their limits must still be set with care, since generation makes it easy to expose too much.

<a id="sec_15_2_6"></a>

### 15.2.6 Interfaces for Assistants and Agents

**Definition.** Interfaces for assistants and agents are endpoints and tool definitions designed for language model applications to read data safely.

**Purpose.** They let assistants answer with platform data without free access to tables.

**What it includes.** Narrow tools with clear descriptions, such as “get available stock for a product in a store”. Parameters validated before execution. Results limited in size and stripped of fields the user may not see. The user’s identity passed through, so that permissions apply. Logging of each call. Tool servers of the <span data-source="agentic-ai-foundation-2026-model-context-protocol">Model Context Protocol</span> are one way to expose them. The *AI Systems Architecture Handbook* ([Section 8.2](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch08-integration-and-tool-architecture.md#sec-mcp)) treats tool design.

**Why it is needed.** An assistant given a database connection can read anything and write expensive queries. A narrow tool gives it what it needs and nothing more. Permissions pass through, so the assistant cannot become a way around access control.

<a id="tbl-15-3"></a>



Table 15.3: Interface styles for serving data

| Style | Strength | Weakness | Fits |
|:---|:---|:---|:---|
| Resource-oriented over HTTP | Simple, cacheable | Over- or under-fetching | Partners, public interfaces |
| Query language | Clients choose fields | Caching and cost control harder | Apps with varied screens |
| Remote procedure calls | Fast, typed | Less friendly to browsers | Service-to-service |
| Generated from tables | Quick to offer | Limited behavior | Simple lookups |
| Tools for assistants | Narrow and safe | One tool per use | Assistants and agents |



**Example.** The retailer opened a supplier portal that showed each supplier its sales and stock. The first version gave the portal a database account on the analytical layer with a view per supplier. A test by the security team found that changing one parameter showed another supplier’s data. The team replaced it with an interface over a real-time analytical store. Each supplier’s identity was mapped to a row filter applied in the interface itself. The security test was repeated and found no way across suppliers.

> [!WARNING]
>
> ### Common Pitfall
>
> Direct database access for external consumers. Giving a partner or a portal a database account exposes the layout and makes row filtering fragile. Put an interface with identity-based filters in front.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how an application reads platform data.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Interface over a low-latency store | Lookups at application speed | Fast and controlled; another layer to run |
> | Generated interface over tables | Simple reads, modest load | Quick; limited behavior |
> | Direct query to the analytical layer | Internal, low volume, tolerant of seconds | Simplest; fragile at peak and hard to secure |

<a id="sec-reverse-etl"></a>

## 15.3 Reverse ETL

Reverse ETL sends modeled data from the platform back into operational tools, so that the people who act on data see it where they work (<a href="#fig-15-3">Figure 15.3</a>).



<a id="fig-15-3"></a>

![Reverse ETL from the modeled core to operational tools](../../assets/diagrams/rendered/ch15-reverse.png)

*Figure 15.3: Reverse ETL from the modeled core to operational tools*



<a id="sec_15_3_1"></a>

### 15.3.1 What Reverse ETL Does

**Definition.** Reverse ETL is the synchronization of modeled data from the data platform into operational applications such as marketing, sales and service tools.

**Purpose.** It puts the platform’s insights into the tools where people act.

**What it includes.** Sources: modeled tables such as customer segments, scores and product attributes. Destinations: marketing automation, customer relationship management, support desks and advertising platforms. Mapping of fields to the destination’s objects. Synchronization of changes only, by comparing with the last sent state. Monitoring of failures per record.

**Why it is needed.** A churn score in the warehouse helps nobody if the contact center cannot see it during a call. Reverse ETL closes that gap. Without it, teams build fragile exports, or copy data by hand from reports into tools.

<a id="sec_15_3_2"></a>

### 15.3.2 Change Detection and Syncing

**Definition.** Change detection is the identification of records that changed since the last synchronization, so that only those are sent.

**Purpose.** It keeps synchronization fast, cheap and within the destination’s limits.

**What it includes.** Snapshots of the last sent state kept by the sync job. Comparison of current and last state by key and hash. Inserts, updates and deletes sent according to destination support. Batching within the destination’s rate limits. Retries for failed records and a record of permanent failures. Full resyncs only for recovery.

**Why it is needed.** Destinations limit how many records they accept per minute. Sending all 7.2 million customers every night would exceed those limits and take hours. Sending the 40,000 that changed takes minutes.

<a id="sec_15_3_3"></a>

### 15.3.3 Mapping and Identity

**Definition.** Mapping and identity are the rules that connect platform records to destination records and fields.

**Purpose.** They make sure that data lands on the right record in the right field.

**What it includes.** Keys shared with the destination, such as customer number or e-mail. Lookup of the destination’s own identifiers. Field mappings with types and formats. Handling of records that exist only on one side. Rules for fields that people edit in the destination, which the sync must not overwrite.

**Why it is needed.** A wrong mapping writes one customer’s data onto another’s record. In a marketing tool, that can mean the wrong offer; in a service tool, the wrong history. Mapping deserves tests like any transformation.

<a id="sec_15_3_4"></a>

### 15.3.4 Consent and Purpose

**Definition.** Consent and purpose controls ensure that only data allowed for the destination’s purpose, and only for people who agreed where needed, is synchronized.

**Purpose.** They keep reverse ETL within privacy law and the company’s own policy.

**What it includes.** Filters on consent flags for marketing destinations. Purpose rules from governance that state which fields may go to which tool. Removal of records when consent is withdrawn, sent as deletes. Records of what was sent, to whom and when. <a href="ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">Chapter 16</a> treats deletion across systems. The *Data Governance Handbook*, [Chapter 10 (Privacy Governance)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch10-privacy-governance.md#sec-privacy-governance), sets the purpose rules.

**Why it is needed.** Reverse ETL makes it easy to send data to many tools. It also makes it easy to send data that should not go there. Consent filters in the sync are the last chance to stop a breach of purpose.

<a id="sec_15_3_5"></a>

### 15.3.5 Reverse ETL or Events

**Definition.** The choice between reverse ETL and events is whether a destination receives periodic syncs from tables or real-time events from streams.

**Purpose.** It matches the delivery method to how fresh the destination must be.

**What it includes.** Reverse ETL from tables suits scores and segments that change daily. Events from streams suit changes that must act within seconds, such as a consent withdrawal or a basket abandoned. Some destinations accept both. A product with a stream port, as <a href="ch13-building-data-products.md#sec-building-data-products">Chapter 13</a> describes, can feed both from one core.

**Why it is needed.** A consent withdrawal that reaches the marketing tool tomorrow may mean an e-mail sent today against the customer’s will. Events serve such cases. Daily segments do not need them, and syncing them by event wastes effort.

<a id="tbl-15-4"></a>



Table 15.4: Market examples of reverse ETL (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Reverse ETL services | <span data-product="census">Census</span> (Fivetran), <span data-product="hightouch">Hightouch</span>, <span data-product="rudderstack">RudderStack</span> | Connectors to many tools, change detection, audiences; data passes through the service |
| Customer data platforms reading the warehouse | <span data-product="adobe-real-time-cdp">Adobe Real-Time CDP</span>, <span data-product="salesforce-data-360">Salesforce Data 360</span>, <span data-product="twilio-segment">Twilio Segment</span> | Profiles and activation inside a marketing suite; the platform holds a copy of profiles |



Examples, not recommendations; check the provider’s current documentation.

<a id="tbl-15-5"></a>



Table 15.5: Reverse ETL and events compared

| Concern | Reverse ETL from tables | Events from streams |
|:---|:---|:---|
| Freshness | Minutes to hours | Seconds |
| Best for | Segments, scores, attributes | Consent changes, real-time triggers |
| Volume control | Diff and batch | Per event |
| Failure handling | Retry batch, resync | Dead-letter and replay |
| Main risk | Stale or wrong mapping | Ordering and duplicates |



**Example.** The retailer’s marketing team built customer segments in the platform and exported them weekly as files to the marketing tool. Exports took a day of an analyst’s time and were often a week old. The team introduced reverse ETL for segments with a daily sync and a consent filter. Consent withdrawals moved to events from the customer product’s stream port. A review found that the old weekly files had sent e-mails to about 1,200 customers a month after they withdrew consent. After the change, the gap was under a minute.

> [!WARNING]
>
> ### Common Pitfall
>
> Syncing everything to every tool. Reverse ETL makes it easy to send whole tables of customer data to many destinations. Send only the fields each tool’s purpose needs, filter by consent and record what was sent.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how data reaches an operational tool.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Reverse ETL from modeled tables | Daily segments and scores | Simple and controlled; not real time |
> | Events from a product’s stream port | Changes must act within seconds | Fresh; ordering and duplicates to handle |
> | Manual exports | Rare, one-off needs | Cheap to start; error-prone and unrecorded |

<a id="sec-semantic-layers-metrics"></a>

## 15.4 Semantic Layers and Metrics in Code

A metric defined in five reports will have five values. A semantic layer defines metrics once, in code, and lets every tool use the same definition (<a href="#fig-15-4">Figure 15.4</a>).



<a id="fig-15-4"></a>

![A semantic layer between modeled tables and every consumer](../../assets/diagrams/rendered/ch15-semantic.png)

*Figure 15.4: A semantic layer between modeled tables and every consumer*



<a id="sec_15_4_1"></a>

### 15.4.1 What a Semantic Layer Holds

**Definition.** A semantic layer is a model in code that defines business entities, dimensions and metrics over modeled tables and translates requests into queries.

**Purpose.** It gives every tool one shared definition of each metric.

**What it includes.** Entities such as customer, product and store, with their keys. Dimensions such as date, region and category, with hierarchies. Measures and metrics such as net sales, margin and conversion, with their formulas and filters. Relationships for joins. Time rules such as fiscal calendars. A query interface that turns “net sales by region last week” into correct SQL for the engine.

**Why it is needed.** When metrics live in each report, each analyst rewrites them a little differently. Over time, differences grow, and meetings argue about numbers instead of decisions. A semantic layer ends that argument by making the definition shared and visible.

<a id="sec_15_4_2"></a>

### 15.4.2 Metrics as Code

**Definition.** Metrics as code means defining metrics in versioned files with formulas, owners, descriptions and tests.

**Purpose.** It brings review, history and testing to the definitions that matter most to the business.

**What it includes.** One file or block per metric with its name, formula, filters, grain and owner. Descriptions written for business readers. Tests that compare metric results with known answers, such as a reconciled month. Changes reviewed by the metric owner. A short example:

``` yaml
metrics:
  - name: net_sales
    label: Net sales
    owner: finance-reporting
    description: >
      Value of items sold, after line and basket discounts,
      before returns, excluding tax, gift card sales
      and deposit lines, in euros, by business date.
    type: sum
    measure: sales_lines.net_amount_eur
    filter: >
      sales_lines.is_test_transaction = false
      and sales_lines.is_gift_card = false
      and sales_lines.is_deposit_line = false
    time_dimension: sales_lines.business_date
```

**Why it is needed.** A metric changed in a report’s formula leaves no trace. A metric changed in a reviewed file has an author, a reason and a date. When finance asks why last year’s figure changed, the history answers.

<a id="sec_15_4_3"></a>

### 15.4.3 Consumers of the Semantic Layer

**Definition.** Consumers of the semantic layer are the tools and applications that request metrics through it rather than querying tables directly.

**Purpose.** The more consumers use it, the more consistent the numbers become.

**What it includes.** Reporting tools through connectors. Notebooks through client libraries. Applications through interfaces. Spreadsheets through add-ins. Assistants through tool interfaces that list metrics and their dimensions. Each consumer gets the same result for the same request. Direct table access remains for exploration, with a clear note that figures may differ.

**Why it is needed.** A semantic layer used by half the reports reduces disagreement by half. Coverage matters. Teams should track which reports use governed metrics and move the rest over time.

<a id="sec_15_4_4"></a>

### 15.4.4 Metrics for Assistants

**Definition.** Metrics for assistants are semantic layer definitions exposed to language model applications so that they answer numeric questions with governed formulas.

**Purpose.** They prevent assistants from inventing their own versions of business metrics.

**What it includes.** A tool that lists available metrics, dimensions and their descriptions. A tool that queries a metric by dimensions and filters, returning numbers with the definition used. Restrictions to the metrics and data the user may see. Answers that name the metric used and show its formula. Tests with known questions and answers, as <a href="ch22-working-with-vector-and-search-stores.md#sec-vector-and-search-stores">Chapter 22</a> describes for retrieval.

**Why it is needed.** An assistant asked for last month’s net sales will write SQL if it has no better option. Its SQL may ignore returns, tax or test transactions. Given a metric tool, it uses the same definition as finance and says so in its answer.

<a id="sec_15_4_5"></a>

### 15.4.5 Testing and Reconciling Metrics

**Definition.** Testing and reconciling metrics means checking that governed metrics give correct results and match the systems of record.

**Purpose.** It proves that the shared definition is also the right one.

**What it includes.** Unit tests on small fixtures for each metric. Reconciliation of key metrics with finance figures for closed periods, within stated tolerances. Comparison of metrics across tools, which should be identical. Alerts when a metric moves outside its normal band, as <a href="ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering">Chapter 11</a> describes. Review of definitions when the business changes, such as a new tax.

**Why it is needed.** A wrong metric defined once is wrong everywhere. Testing and reconciliation catch that before it spreads. They also give finance a reason to trust the semantic layer for official reporting.

<a id="sec_15_4_6"></a>

### 15.4.6 Adopting a Semantic Layer

**Definition.** Adopting a semantic layer is the plan for moving metrics from reports into shared definitions.

**Purpose.** It avoids a large migration that stalls halfway.

**What it includes.** Start with the metrics that cause most disputes. Agree definitions with owners, often finance. Build them in the semantic layer and connect the most used reports. Mark governed metrics in the catalog and in reports. Retire report-level formulas as reports move. Measure coverage: share of report views that use governed metrics.

**Why it is needed.** Moving every metric at once is a project that never ends. Moving the ten most disputed metrics in a quarter ends most arguments. Success with those wins support for the rest.

<a id="tbl-15-6"></a>



Table 15.6: Market examples of semantic layers (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Standalone semantic layers | <span data-product="atscale">AtScale</span>, <span data-product="cube">Cube</span> | Serve many tools through standard interfaces; another service to run |
| Semantic layers in transformation frameworks | <span data-product="dbt">dbt</span> Semantic Layer (MetricFlow, open source) | Metrics next to models; tool support through integrations |
| Semantic models in data platforms | <span data-product="databricks">Databricks</span> metric views, <span data-product="snowflake">Snowflake</span> semantic views | Defined inside one platform; used by its tools and assistants |
| Semantic models in reporting tools | <span data-product="looker">Looker</span> (LookML), <span data-product="microsoft-power-bi">Power BI</span> semantic models, <span data-product="tableau">Tableau</span> semantic layer | Rich inside that tool; other tools reach them less easily |



Examples, not recommendations; check the provider’s current documentation.

<a id="tbl-15-7"></a>



Table 15.7: Steps for adopting a semantic layer

| Step                   | Scope            | Measure                            |
|:-----------------------|:-----------------|:-----------------------------------|
| Disputed metrics first | 10 to 20 metrics | Disputes in reviews                |
| Most used reports      | Top 50 reports   | Share of views on governed metrics |
| Assistants and APIs    | Metric tools     | Answers citing definitions         |
| All new reports        | By default       | New formulas outside the layer     |



**Example.** The retailer’s finance team reconciled the semantic layer’s net sales with the general ledger every month. In the third month, a difference of 0.6 % appeared for one country. The cause was a new deposit return scheme for bottles. Deposits were recorded as sales lines in the point of sale but not as revenue in finance. The metric owner added a filter for deposit lines and a test with a deposit transaction. All reports using the metric changed on the same day, which would have taken weeks with report-level formulas.

> [!WARNING]
>
> ### Common Pitfall
>
> A semantic layer that only one tool can read. Metrics defined inside one reporting tool help that tool’s users. Notebooks, applications and assistants still compute their own. Choose a layer that the main consumers can all reach.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where governed metrics are defined.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | A standalone semantic layer | Several tools, assistants and APIs | One definition for all; another service to run |
> | The transformation framework’s semantic layer | Models already live there | Close to models; depends on integrations |
> | The main reporting tool’s model | One reporting tool for nearly everyone | Rich features; other consumers left out |

*Developed as a case:* [Bananas with the targets of a garden hose](https://cesarcastrocuba.github.io/docforge-data-engineering/site/keys-and-definitions/index.html).

<a id="sec-caching-results"></a>

## 15.5 Caching Results

Many consumers ask the same questions. Caching answers them once and serves the result many times, as long as the result is still true (<a href="#fig-15-5">Figure 15.5</a>).



<a id="fig-15-5"></a>

![Cache levels between consumers and engines, with the retailer’s example](../../assets/diagrams/rendered/ch15-caching.png)

*Figure 15.5: Cache levels between consumers and engines, with the retailer’s example*



<a id="sec_15_5_1"></a>

### 15.5.1 Why Cache

**Definition.** Caching is the storage of computed results so that repeated requests are answered without recomputing them.

**Purpose.** It reduces latency and cost for frequent queries.

**What it includes.** Dashboards that hundreds of users open every morning. Metrics requested by many tools for the same period. Lookups of popular products during a campaign. Each cache trades freshness for speed and cost. The trade is acceptable when data changes less often than it is read.

**Why it is needed.** On analytical engines billed by data scanned or compute time, the same query repeated a thousand times costs a thousand times. A cache can turn that into one computation. For a morning dashboard, that can be most of the day’s bill.

<a id="sec_15_5_2"></a>

### 15.5.2 Cache Levels

**Definition.** Cache levels are the places along the read path where results can be cached: client, interface, semantic layer, engine and storage.

**Purpose.** Knowing them helps place a cache where it helps most with least risk.

**What it includes.** Client and tool caches inside reporting tools and browsers. Result caches in the semantic layer or interface, keyed by request. Engine result caches that reuse identical queries. Materialized aggregates and views that precompute common groupings. Storage caches on local disks of compute nodes. Each level has its own invalidation rules and owner.

**Why it is needed.** Caches at many levels interact in surprising ways. A dashboard may show stale data because its tool cached a result that the engine had already refreshed. Mapping the levels makes such issues traceable.

<a id="sec_15_5_3"></a>

### 15.5.3 Materialized Aggregates

**Definition.** Materialized aggregates are precomputed summary tables or views refreshed when their sources change.

**Purpose.** They make frequent aggregate queries fast and cheap.

**What it includes.** Aggregates at common grains, such as sales by store and day. Automatic routing of queries to aggregates by some engines and semantic layers. Incremental refresh when new data arrives, as <a href="ch06-transformation-and-elt.md#sec-transformation-and-elt">Chapter 6</a> describes. Checks that aggregates match their sources. Retirement of aggregates that queries no longer use.

**Why it is needed.** A query over a billion sales lines takes seconds and costs money. The same query over a pre-aggregated table of a few million rows takes milliseconds. For the most common views, aggregates are the largest single saving in serving.

<a id="sec_15_5_4"></a>

### 15.5.4 Invalidation

**Definition.** Invalidation is the removal or refresh of cached results when the underlying data changes.

**Purpose.** It keeps caches from serving answers that are no longer true.

**What it includes.** Time-based expiry matched to the data’s freshness, such as one hour for hourly data. Event-based invalidation when a pipeline publishes a new version, using the publish step of <a href="ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering">Chapter 11</a>. Keys that include the data version, so that a new version naturally misses the cache. Manual purge for corrections. Monitoring of cache age against service levels.

**Why it is needed.** Invalidation is famously hard. A cache that expires too slowly serves wrong numbers after a correction. One that expires too fast saves nothing. Tying invalidation to publication events gives exact freshness without guessing.

<a id="sec_15_5_5"></a>

### 15.5.5 Caching and Permissions

**Definition.** Caching and permissions concerns the risk that a cached result computed for one user is served to another who may not see it.

**Purpose.** It prevents caches from bypassing access control.

**What it includes.** Cache keys that include the user’s permissions or role. Separate caches per row filter, such as per supplier. No caching of results with personal data unless keys include the requester. Tests that request the same query under two identities and compare results. Clear rules in the semantic layer for which metrics may be shared across users.

**Why it is needed.** A cache keyed only by the query text will serve the first user’s result to everyone. If the first user saw all regions and the second only one, the cache just broke the access policy. Including permissions in keys closes that hole.

<a id="tbl-15-8"></a>



Table 15.8: Cache levels for serving data

| Cache level | Speeds up | Freshness control | Main risk |
|:---|:---|:---|:---|
| Tool or client cache | Repeated views | Tool settings | Stale views after refresh |
| Result cache in layer or API | Repeated requests | Publication events, expiry | Leaks across permissions |
| Engine result cache | Identical queries | Engine-managed | Little control |
| Materialized aggregates | Common groupings | Incremental refresh | Drift from sources |
| Storage cache | Repeated scans | Engine-managed | Cost of large nodes |



**Example.** The retailer’s morning sales dashboard was opened by about 900 people between 7 and 9 a.m. Each opening ran eleven queries on the warehouse. The team added materialized aggregates by store, day and category, and a result cache in the semantic layer. The cache was invalidated when the nightly sales publication completed. Warehouse cost for the dashboard fell by about 85 %. Average loading time went from 14 seconds to under 2. The cache key included the user’s region filter, after a test showed one regional manager’s figures appearing for another.

> [!WARNING]
>
> ### Common Pitfall
>
> Caching without permissions in the key. A shared result cache can serve one user’s filtered result to another with different rights. Include the permission context in cache keys and test with two identities.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how frequent aggregate queries are made fast.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Materialized aggregates | Common groupings, predictable queries | Large savings; aggregates to maintain |
> | Result cache keyed by request and permission | Repeated identical requests | Simple; freshness tied to invalidation |
> | Larger engine or more compute | Unpredictable queries | No new components; cost grows with use |

<a id="sec-metrics-that-agree"></a>

## 15.6 Worked Example — Metrics that Agree

**Context and constraints.** The retailer’s executive committee received weekly sales figures from three reports: the finance report, the commercial dashboard and the online performance report. “Net sales” differed among them by up to 2.7 % for the same week. A review found four definitions of the metric. They differed on tax, on returns, on gift card sales and on the date used: sale date or posting date. Each team believed its own definition was the official one. Meetings began with ten minutes of reconciling numbers.

**Alternatives considered.** The chief data officer asked for options.

<a id="tbl-15-9"></a>



Table 15.9: Options considered for metrics that agree

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Declare the finance report the only source | Quick, clear authority | Rejected: other teams needed daily and online detail that finance lacked |
| Align formulas in each report by hand | No new tools | Rejected: tried once before; drifted within a year |
| A semantic layer with governed metrics, owned by finance | One definition, many tools | Chosen |



**Outcome.** Finance owned the definition of net sales: after discounts, before returns, excluding tax, gift card sales and deposit lines, by business date. Returns became a separate metric, and “net sales after returns” a third. This is the retailer’s own convention, because returns arrive weeks after the sale; accounting usually deducts returns from net sales, so the layer’s description says so. All three were defined in the semantic layer, with tests and a monthly reconciliation with the ledger. The three reports were rebuilt on the layer. An assistant for managers used the same metrics through a metric tool.

<a id="tbl-15-10"></a>



Table 15.10: Metrics before and after one year

| Measure | Before | After one year |
|:---|:---|:---|
| Definitions of net sales in use | 4 | 1, plus two named related metrics |
| Largest difference between governed reports | 2.7 % | 0 % |
| Governed metrics in the semantic layer | 0 | ~120 |
| Share of report views on governed metrics | 0 | 72 % |
| Monthly reconciliation with ledger | none | within 0.05 % |





<a id="fig-15-6"></a>

![Net sales defined once by finance, checked against the ledger, served to every tool, and the formula that went around the layer. Dashed: failure and fix.](../../assets/diagrams/rendered/ch15-retailer-metrics.png)

*Figure 15.6: Net sales defined once by finance, checked against the ledger, served to every tool, and the formula that went around the layer. Dashed: failure and fix.*



**Costs and measures.** The project took four months with two analytics engineers and a finance analyst. The hardest part was agreement, not code: three workshops settled the definitions. Rebuilding the three reports took six weeks. Cost of the semantic layer service was modest, and the result cache reduced warehouse cost for the reports by about a third (<a href="#fig-15-6">Figure 15.6</a>).

**Failure scenario.** In the seventh month, the online team created a new dashboard for a marketplace launch. It needed net sales by seller, a dimension not yet in the semantic layer. An analyst wrote a formula in the dashboard instead, copied from an old report. The formula included tax. For six weeks, the marketplace seemed to sell about a fifth more than reported elsewhere. The difference surfaced when the commercial director compared the two numbers in a meeting.

The team added the seller dimension to the layer within a week. It added a check that scanned new dashboards for formulas named like governed metrics. Dashboards with such formulas were flagged to their owners. It also made dimension requests a fast path, with a two-day target, because analysts had copied the formula only to avoid waiting. The lesson was that a semantic layer prevents divergence only if adding to it is faster than working around it.

> [!NOTE]
>
> ### Review Checklist — Serving Data
>
> - □ Each consumer’s access pattern is written down with numbers before choosing a layer.
> - □ Every serving layer is loaded from one modeled core and reconciled with it.
> - □ Applications and partners read through interfaces with limits and identity-based filters.
> - □ Assistants read data through narrow tools that apply the user’s permissions.
> - □ Reverse ETL sends only fields allowed for the destination’s purpose and filters by consent.
> - □ Consent withdrawals reach operational tools by event, not by daily sync.
> - □ Governed metrics are defined once in code, with owners, tests and reconciliation.
> - □ The share of report views on governed metrics is measured.
> - □ Caches are invalidated by publication events and keyed by permissions.
> - □ Adding a metric or dimension to the semantic layer is fast.

*Developed as a case:* [Bananas with the targets of a garden hose](https://cesarcastrocuba.github.io/docforge-data-engineering/site/keys-and-definitions/index.html).

<a id="sec_15_7"></a>

## 15.7 Chapter Review

<a id="sec_15_7_1"></a>

### 15.7.1 Key Takeaways

- Serving is where consumers judge the whole platform.
- Choose serving layers by access pattern, and load all of them from one core.
- Interfaces over data protect both consumers and stores with contracts, limits and filters.
- Reverse ETL puts insight where people act, within consent and purpose.
- Define each metric once in code, owned and tested, and serve it to every tool and assistant.
- Cache with invalidation tied to publication and permissions in the key.
- A shared definition survives only if extending it is faster than working around it.

<a id="sec_15_7_2"></a>

### 15.7.2 Review Questions

1.  Why does an application not belong on the analytical layer for lookups (<a href="#sec-serving-layers">Section 15.1</a>)?
2.  What protects a data interface from showing one supplier another’s data (<a href="#sec-apis-over-data">Section 15.2</a>)?
3.  When should a destination receive events instead of reverse ETL syncs (<a href="#sec-reverse-etl">Section 15.3</a>)?
4.  How does a semantic layer help an assistant answer numeric questions (<a href="#sec-semantic-layers-metrics">Section 15.4</a>)?
5.  Why did the marketplace dashboard show about a fifth more sales, and what changed afterwards (<a href="#sec-metrics-that-agree">Section 15.6</a>)?

<a id="sec_15_8"></a>

## 15.8 Further Reading

<!-- library:further-reading ch15 -->

- Kimball, R. and Ross, M. *The Data Warehouse Toolkit*, 3rd ed. Wiley, 2013.
- Kleppmann, M. and Riccomini, C. *Designing Data-Intensive Applications*, 2nd ed. O’Reilly Media,
  2026. 
- Databricks. *Unity Catalog Metric Views*. docs.databricks.com.
- Snowflake. *Semantic Views*. docs.snowflake.com.
- Fielding, R. T. *Architectural Styles and the Design of Network-based Software Architectures*. Doctoral dissertation, University of California, Irvine, 2000.
- GraphQL Foundation. *GraphQL Specification*. spec.graphql.org.
- Reis, J. and Housley, M. *Fundamentals of Data Engineering*. O’Reilly Media, 2022.
- dbt Labs. “About MetricFlow”. docs.getdbt.com.
- Agentic AI Foundation. *Model Context Protocol Specification*, version 2026-07-28.
- Apache Software Foundation. *Apache Druid*. druid.apache.org.
- Apache Software Foundation. *Apache Pinot*. pinot.apache.org.
- ClickHouse. *ClickHouse Documentation*. clickhouse.com.
- StarRocks. *StarRocks Documentation*. docs.starrocks.io.
- Amazon Web Services. *Amazon DynamoDB Developer Guide: Best Practices for Designing and Architecting*. docs.aws.amazon.com.
- Microsoft. *Azure Cosmos DB Documentation*. learn.microsoft.com.
- MongoDB. *MongoDB Manual*. mongodb.com/docs.
- Redis. *Redis Documentation*. redis.io/docs.
- Amazon Web Services. *Amazon Redshift*. docs.aws.amazon.com.
- Databricks. *Databricks SQL*. docs.databricks.com.
- Google Cloud. *BigQuery Documentation*. docs.cloud.google.com.
- Microsoft. *Microsoft Fabric Documentation*. learn.microsoft.com.
- Snowflake. *Snowflake Documentation*. docs.snowflake.com.
- Trino Software Foundation. *Trino Documentation*. trino.io.
- Fivetran. *Census Documentation*. docs.getcensus.com.
- Hightouch. *Documentation*. hightouch.com/docs.
- RudderStack. *Reverse ETL*. rudderstack.com/docs.
- Adobe. *Real-Time Customer Data Platform*. experienceleague.adobe.com.
- Salesforce. *Data 360*. help.salesforce.com.
- Twilio. *Segment Documentation*. segment.com/docs.
- AtScale. *Documentation*. documentation.atscale.com.
- Cube. *Cube Documentation*. cube.dev/docs.
- Google Cloud. *LookML*. docs.cloud.google.com.
- Google Cloud. *Looker Documentation: LookML*. cloud.google.com.
- Microsoft. *Semantic Models in Power BI*. learn.microsoft.com.
- Tableau. *Tableau Semantics*. help.tableau.com.

<!-- /library -->

---

← [14. Metadata, Lineage and Catalog Engineering](ch14-metadata-lineage-and-catalog-engineering.md) · [Contents](../../README.md) · [16. Privacy Engineering in Pipelines](ch16-privacy-engineering-in-pipelines.md) →
