← [2. Data Formats and Serialization](ch02-data-formats-serialization.md) · [Contents](../../README.md) · [4. Data Modeling in Practice](ch04-data-modeling-in-practice.md) →

<a id="sec-working-with-databases-from-code"></a>

# 3. Working with Databases from Code

Most data starts its life in a database, and most pipelines begin with a connection to one. The connection looks trivial: a host, a port, a user and a password. Behind it lie pools that run dry and transactions that hold locks for an hour. There are queries that read a whole table to return ten rows, and schema changes that stop a shop at lunchtime. The *Software Architecture Handbook* ([Section 10.2](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch10-data-design.md#sec-persistence-orm)) treats persistence inside an application. This chapter takes the view of the engineer who reads from and writes to databases owned by others, often at volumes no application ever sees. It covers connections and pools, well-written SQL, mappers and query builders, schema migrations, and bulk loading and extraction. The closing example splits a column of the order database without stopping it, and shows what a forgotten reader can do to a careful plan.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Pipelines read from operational databases that other teams own.
> - Extraction jobs slow down the applications they read from.
> - Schema changes require downtime or cause failures in consumers.
> - Loading large volumes takes hours that the schedule does not have.
> - Code mixes SQL strings, mappers and hand-written loops without a rule.

> [!TIP]
>
> ### Key Takeaway
>
> A database is shared by everyone who connects to it. Pipelines must read and write as polite guests: few connections, short transactions, indexed queries, bulk paths for bulk work and schema changes in small, reversible steps.

<a id="sec-connections-pools"></a>

## 3.1 Connections and Pools

A connection is an expensive resource on both sides. Managing it well prevents many incidents that look like database failures (<a href="#fig-3-1">Figure 3.1</a>).



<a id="fig-3-1"></a>

![Clients share a pool of connections instead of opening their own, with the retailer’s example](../../assets/diagrams/rendered/ch03-pools.png)

*Figure 3.1: Clients share a pool of connections instead of opening their own, with the retailer’s example*



<a id="sec_3_1_1"></a>

### 3.1.1 Database Connections

**Definition.** A database connection is an authenticated session between a client and a database server.

**Purpose.** It carries queries, transactions and session state between the two.

**What it includes.** Opening a connection involves a network handshake, encryption negotiation and authentication. The server allocates memory and often a process or thread. Each connection holds session settings such as time zone, isolation level and search path. Servers limit the number of connections, and many perform worse long before they reach that limit. Drivers implement the protocol for a language: standard interfaces exist for Java, Python, Open Database Connectivity and, more recently, columnar access through Arrow-based drivers.

**Why it is needed.** A distributed job that opens one connection per task can start hundreds at once. The database then spends its memory on idle sessions and refuses the application that pays for it. Many “database outages” caused by pipelines are connection storms, not slow queries.

<a id="sec_3_1_2"></a>

### 3.1.2 Connection Pools

**Definition.** A connection pool keeps a set of open connections that clients borrow and return.

**Purpose.** It removes the cost of opening connections and caps the load a client can place on the database.

**What it includes.** A pool has a minimum and maximum size and a timeout for borrowing. Each connection has a maximum lifetime and a validation check before reuse. Pools exist inside applications as libraries and outside them as proxies between many clients and the server. External poolers can share a small number of server connections among thousands of clients. Their modes assign a server connection per session, per transaction or per statement. Transaction-level pooling breaks features that depend on session state, such as temporary tables and SQL-level prepared statements; protocol-level prepared statements work only where the pooler supports them.

**Why it is needed.** The maximum pool size is a promise to the database owner. It states how much of the server one client may take. Without it, the pipeline’s parallelism decides the load, and parallelism tends to grow.

<a id="tbl-3-1"></a>



Table 3.1: Market examples of connection poolers (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Open-source poolers run in house | <span data-product="pgbouncer">PgBouncer</span>, <span data-product="pgpool-ii">Pgpool-II</span>, <span data-product="proxysql">ProxySQL</span> | Self-operated; PgBouncer and Pgpool-II for PostgreSQL, ProxySQL for MySQL-compatible servers and, in recent versions, PostgreSQL |
| Poolers in managed database services | <span data-product="amazon-rds">Amazon RDS</span> Proxy, PgBouncer built into <span data-product="azure-database-for-postgresql">Azure Database for PostgreSQL</span> | Nothing to operate; tied to the provider’s database service |



Examples, not recommendations; check the provider’s current documentation.

<a id="sec_3_1_3"></a>

### 3.1.3 Sizing Pools for Parallel Jobs

**Definition.** Sizing a pool for parallel jobs means matching the number of connections to what the database can serve and what the job really needs.

**Purpose.** It keeps extraction fast without starving other users of the database.

**What it includes.** A useful starting point is a small multiple of the database server’s processor cores for all clients together, not per client. The data team agrees a share with the owner of the source, for example eight connections for all extraction work. Distributed engines then read with at most that many parallel partitions. Jobs that need more speed use bulk paths or replicas rather than more connections. Pools are monitored for wait time and timeouts.

**Why it is needed.** Doubling connections rarely doubles speed. Beyond a point, contention for locks, memory and disks makes everything slower, including the application. A written share protects both sides and gives the data team a clear limit to design within.

<a id="sec_3_1_4"></a>

### 3.1.4 Credentials and Identity

**Definition.** Credentials prove the identity of a pipeline to a database.

**Purpose.** They decide what a pipeline may read and write, and who answers for what it did.

**What it includes.** One identity per pipeline or per data product, not one shared user for the whole platform. Short-lived credentials issued by an identity provider or a secrets service, as <a href="ch17-encryption-and-secrets-in-data-code.md#sec-encryption-secrets-data-code">Chapter 17</a> describes, instead of passwords in configuration files. Read-only roles for extraction, with access to the needed tables or views only. Encrypted connections with certificate validation. Audit records that show which identity ran which query.

**Why it is needed.** A shared “etl” user with broad rights is common and dangerous. When it reads the wrong table, nobody can tell which job did it. When its password leaks, every database it reaches is exposed. Separate identities make both incidents smaller and easier to investigate.

<a id="sec_3_1_5"></a>

### 3.1.5 Reading from Replicas

**Definition.** Reading from a replica means sending extraction queries to a copy of the database instead of its primary.

**Purpose.** It moves the load of analytical reads away from the system that serves customers.

**What it includes.** Read replicas fed by the database’s own replication. Delays between primary and replica, usually seconds, sometimes minutes during heavy writes. Long queries on a replica can conflict with replication and either delay it or be cancelled, depending on settings. Change data capture, described in <a href="ch05-ingestion.md#sec-ingestion">Chapter 5</a>, is an alternative that reads the log rather than the tables.

**Why it is needed.** A full extract from a primary at peak time can slow checkout for every customer. A replica moves that risk away. The delay must be known, because a pipeline that assumes the replica is current will occasionally miss the latest rows.

**Example.** The retailer’s loyalty extraction ran as 64 parallel tasks, each with its own connection to the loyalty database. On the first Monday of a campaign, the database reached its connection limit. Store tills could not look up members for 14 minutes. The job was changed to use a pool of six connections against a replica. It ran 20 % slower and has not touched the primary since.

> [!WARNING]
>
> ### Common Pitfall
>
> Connections per task. Distributed engines create a connection in each task by default. A job with 200 partitions opens 200 connections. Set the number of partitions for database reads explicitly, and agree it with the source’s owner.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where extraction queries run.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Primary database | Small volumes, no replica | Simple; risk to the application at peak |
> | Read replica | Regular large extracts | Protects the primary; replication delay |
> | Change data capture from the log | Frequent or continuous extraction | Lowest load on tables; more moving parts |

<a id="sec-sql-well-written"></a>

## 3.2 SQL Well Written

SQL is the most used language in data engineering and the least reviewed. Written well, it is clear, fast and correct (<a href="#fig-3-2">Figure 3.2</a>).



<a id="fig-3-2"></a>

![From a query to its plan and the decisions the optimizer makes](../../assets/diagrams/rendered/ch03-sqlplan.png)

*Figure 3.2: From a query to its plan and the decisions the optimizer makes*



<a id="sec_3_2_1"></a>

### 3.2.1 Readable SQL

**Definition.** Readable SQL is query text that a colleague can understand and review without running it.

**Purpose.** It makes business rules in queries visible and changeable.

**What it includes.** Common table expressions that name each step. One clause per line, consistent keywords and indentation. Explicit column lists instead of selecting all columns. Explicit join conditions with the join type written out. Comments that explain why a filter exists, not what it does. A formatter and a linter in continuous integration settle style questions once.

**Why it is needed.** A query of 400 lines in one block is a program without functions. Nobody reviews it, so nobody finds the condition that excludes returns from one country. Named steps break the logic into pieces that a reviewer can check one at a time.

<a id="sec_3_2_2"></a>

### 3.2.2 Set-Based Thinking

**Definition.** Set-based thinking expresses work as operations on whole sets of rows rather than loops over single rows.

**Purpose.** It lets the database optimize and parallelize the work.

**What it includes.** Joins instead of lookups inside loops. Window functions for running totals, rankings and comparisons with the previous row. Aggregations with grouping sets for several levels at once. Merge statements for inserts and updates in one pass. A loop in application code that issues one query per row is the opposite: it pays the round-trip time for every row.

**Why it is needed.** A job that updated 2 million prices one at a time took four hours at 7 milliseconds per round trip. One set-based statement did the same in 40 seconds. The database had been fast all along. The code had asked it two million small questions.

<a id="sec_3_2_3"></a>

### 3.2.3 Query Plans and Indexes

**Definition.** A query plan is the sequence of operations the database chooses to answer a query. An index is a structure that makes finding rows faster.

**Purpose.** Reading plans shows why a query is slow, and the right index often fixes it.

**What it includes.** Plans show scans, index lookups, join methods, sorts and estimated against actual row counts. Large differences between estimates and actuals point to stale statistics. Indexes suit selective filters and join keys. Composite indexes serve queries whose filters match their leading columns. Every index slows writes and uses storage. On a source owned by another team, the data team proposes indexes and the owner decides.

**Why it is needed.** Incremental extraction by an update timestamp is fast only if that column is indexed. Without it, every “incremental” run reads the whole table. Teams discover this when the table reaches a size where a full scan no longer fits the schedule.

<a id="sec_3_2_4"></a>

### 3.2.4 Null, Duplicates and Correctness

**Definition.** Correctness in SQL means that a query returns the intended rows and values for every input, including unusual ones.

**Purpose.** It protects results from the quiet errors that SQL makes easy.

**What it includes.** Nulls make comparisons unknown, so a filter “region \<\> ‘North’” drops rows with no region. Inner joins drop rows without a match. Joins on non-unique keys multiply rows. Counting distinct values of an expression with nulls behaves differently from counting rows. Integer division truncates. Date functions differ between engines. Tests on small, deliberately awkward data sets catch these errors, as <a href="ch06-transformation-and-elt.md#sec-transformation-and-elt">Chapter 6</a> shows.

**Why it is needed.** SQL errors seldom fail. They return a plausible number. A join that duplicates 3 % of order lines inflates revenue by 3 %, and the report looks healthy. Only explicit checks of grain and totals reveal such errors.

<a id="sec_3_2_5"></a>

### 3.2.5 Stored Procedures and Logic in the Database

**Definition.** Stored procedures are programs kept and executed inside a database, written in its procedural language.

**Purpose.** They run logic next to the data, without moving rows to a client.

**What it includes.** Procedures, functions and triggers that validate, transform or move data. Many older platforms hold years of business logic in them, sometimes thousands of procedures. They are fast for set-based work inside one database. They are hard to version, test and observe, and they tie logic to one engine. Pipelines meet them in two ways: as sources whose logic must be understood before migration, and as a tempting place for new transformations.

**Why it is needed.** Logic in procedures is often the only description of a business rule. When the database is replaced, the rule must be found, understood and rewritten. The *Data Architecture Handbook*, [Chapter 23 (Evolving Data Architectures)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch23-evolving-data-architectures.md#sec-evolving-data-architectures), describes the retirement of the retailer’s merchandising database, with about 1,400 procedures. New logic belongs in versioned, tested code, even when it runs inside the database.

<a id="sec_3_2_6"></a>

### 3.2.6 Transactions and Isolation

**Definition.** A transaction groups statements so that they succeed or fail together, and the isolation level decides what concurrent transactions see of each other.

**Purpose.** They keep data consistent when several programs read and write at once.

**What it includes.** Isolation levels from read committed to serializable, each allowing different anomalies, as the *Software Architecture Handbook* explains ([Section 10.3](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch10-data-design.md#sec-transactions)). For pipelines, two rules matter most. Keep transactions short, because long ones hold locks and prevent cleanup of old row versions. Use a consistent snapshot when an extract must be coherent across several tables, for example orders and order lines.

**Why it is needed.** An extraction that opens a transaction at midnight and reads for three hours can block maintenance and bloat the database. One that reads orders and order lines at different moments may find lines whose order does not yet exist. Both are common, and both are avoidable.

<a id="tbl-3-2"></a>



Table 3.2: Extraction problems, their causes and remedies

| Problem | Symptom | Typical cause | Remedy |
|:---|:---|:---|:---|
| Duplicated rows | Totals too high | Join on non-unique key | Test grain, deduplicate key |
| Missing rows | Totals too low | Inner join, null in filter | Outer join, explicit null handling |
| Slow incremental extract | Full scans each run | Change column not indexed | Index or change data capture |
| Blocked maintenance | Bloat, slow application | Long-running transaction | Short transactions, snapshots |
| Incoherent extract | Orphan lines | Tables read at different times | One snapshot for related tables |



**Example.** A margin query at the retailer joined order lines to a promotions table on product and date. One product had two promotions on the same day in one country. Its lines appeared twice, and margin in that country looked 1.8 % better for a week. A test that compared the number of lines before and after the join would have failed on the first run. It was added to every model that joins to promotions.

> [!WARNING]
>
> ### Common Pitfall
>
> Trusting a plausible number. The most dangerous SQL result is one that looks right. Write down the expected grain and a control total for each query that feeds a report, and test both.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where heavy transformation logic runs.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | In the source database | Small data, same system | Close to data; load on an operational system |
> | In the analytical platform after extraction | Most cases | Protects sources; data must be moved first |
> | In application code | Logic needs a general-purpose language | Flexible; harder to optimize and test with data |

<a id="sec-mappers-query-builders"></a>

## 3.3 Mappers and Query Builders

Between raw SQL strings and full object mapping lies a range of tools. Each suits a different kind of data work (<a href="#fig-3-3">Figure 3.3</a>).



<a id="fig-3-3"></a>

![A range from raw SQL to full object mapping](../../assets/diagrams/rendered/ch03-mapping.png)

*Figure 3.3: A range from raw SQL to full object mapping*



<a id="sec_3_3_1"></a>

### 3.3.1 Parameterized SQL

**Definition.** Parameterized SQL sends query text and values separately, so that values are never interpreted as code.

**Purpose.** It prevents injection and lets the database reuse plans.

**What it includes.** Placeholders in the query and values passed through the driver. Identifiers such as table names cannot be parameters and must come from an allowed list. Strings built by concatenating user input or configuration values into SQL are the classic injection risk, also in pipelines that read table names from files.

``` python
ALLOWED_TABLES = {"sales.orders", "sales.returns"}       # identifiers: allowed list

def extract(conn, table: str, since):
    if table not in ALLOWED_TABLES:
        raise ValueError(f"table not allowed: {table}")
    sql = f"SELECT * FROM {table} WHERE updated_at >= %s"   # value: placeholder
    with conn.cursor() as cur:
        cur.execute(sql, (since,))       # the driver sends the value separately
        yield from cur
```

**Why it is needed.** Injection is not only a web problem. A pipeline that builds queries from a configuration file can be steered by anyone who can change that file. Parameters and allowed lists close that door.

<a id="sec_3_3_2"></a>

### 3.3.2 Query Builders

**Definition.** A query builder constructs SQL from code, with functions for selections, joins and conditions.

**Purpose.** It allows queries to be composed and reused while keeping control over the SQL produced.

**What it includes.** Libraries that express queries as objects or chains of calls and render them into the dialect of a database. They help when queries vary at runtime, for example filters chosen by configuration. They also help when one code base must target several databases. The produced SQL should be visible in logs and tests.

**Why it is needed.** Queries assembled from string fragments become unreadable and unsafe. A builder gives structure without hiding the SQL, which suits most pipeline code that needs some flexibility.

<a id="sec_3_3_3"></a>

### 3.3.3 Object-Relational Mappers

**Definition.** An object-relational mapper maps rows to objects and tracks changes to write them back.

**Purpose.** It lets application code work with domain objects rather than rows.

**What it includes.** Entities, relationships, lazy loading, change tracking and unit-of-work patterns, described in the *Software Architecture Handbook* ([Section 10.2](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch10-data-design.md#sec-persistence-orm)). Mappers fit transactional code that loads a few objects, changes them and saves them. They fit bulk data work poorly. Loading a million rows as objects consumes memory, and saving them one by one is slow. Lazy loading in a loop produces one query per row.

**Why it is needed.** Data engineers often reuse an application’s mapper for a nightly export. They then meet the problem of one query per row in its most expensive form. Use the mapper’s bulk features or bypass it for bulk work.

<a id="sec_3_3_4"></a>

### 3.3.4 Data Frame Libraries

**Definition.** A data frame library represents tables in memory with operations for filtering, joining and aggregating.

**Purpose.** It gives general-purpose languages a table-shaped way to transform data.

**What it includes.** Libraries that run on one machine, some with columnar memory and lazy evaluation that optimizes a whole chain of operations. Distributed data frames on engines such as Spark, described in <a href="ch07-distributed-processing-spark-hadoop.md#sec-distributed-processing-spark-hadoop">Chapter 7</a>. Readers and writers for databases, files and Arrow. Data frame code mixes well with tests and functions, but can hide performance problems when it pulls large data into memory.

**Why it is needed.** Data frames are the natural tool for many transformations that SQL expresses awkwardly, such as complex parsing or calls to libraries. They also tempt engineers to load whole tables into a laptop’s memory. Knowing when to push work down to the database matters as much as knowing the library.

<a id="sec_3_3_5"></a>

### 3.3.5 Working with Non-Relational Stores from Code

**Definition.** Working with non-relational stores means reading and writing document, key-value, wide-column, graph and search stores through their own interfaces.

**Purpose.** It lets pipelines extract from and load into the stores that applications actually use.

**What it includes.** Document stores return nested documents and support queries on fields. Key-value stores read and write by key, and scans across keys are expensive or impossible. Wide-column stores are designed around their query patterns, so extraction often needs a full scan or a change stream. Graph stores use their own query languages. Search engines accept documents through bulk indexing interfaces. Most offer change streams, which suit extraction better than repeated scans. The choice among these families is treated in the *Data Architecture Handbook*, [Chapter 3 (Choosing Data Stores)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch03-choosing-data-stores.md#sec-choosing-data-stores).

**Why it is needed.** Some pipelines treat every store like a relational database. They scan a key-value store, or pull a document store into flat rows and lose its structure. Each family has a native way to read in bulk and a native way to observe changes. Using it is faster and kinder to the source.

<a id="tbl-3-3"></a>



Table 3.3: Reading from each store family

| Store family | Bulk read path | Change feed | Pitfall for pipelines |
|:---|:---|:---|:---|
| Relational | Snapshot query, export | Transaction log | Long transactions on the primary |
| Document | Export, cursor over a collection | Change stream | Nested arrays flattened too early |
| Key-value | Scan by key range or export | Stream of key changes, where offered | Scans that hurt latency |
| Wide-column | Token-range scan | Change data capture tables | Full scans across a cluster |
| Graph | Export of node and edge lists, query | Change feed, where offered | Single reads in a loop |
| Search | Scroll or point-in-time read | Usually none, re-read source | Index treated as the source of truth |



<a id="sec_3_3_6"></a>

### 3.3.6 Distributed Stores from Code

**Definition.** Working with distributed stores from code means writing and reading across partitions and replicas that can fail or lag.

**Purpose.** It keeps loads correct when writes time out, replicas lag and keys are unevenly used.

**What it includes.** Consistency levels chosen per read, such as reading from the leader after a write the same job needs to see. Writes made idempotent with a key derived from the input, so that a retried write overwrites instead of duplicating. Conditional writes where the store offers them. Retries with backoff and jitter, and limits that respect the store’s capacity. Bulk loads spread across partition keys, not sorted by them, so that one partition is not hot. Extraction by token or key range in parallel, or from a change feed. A short example in Python; `put` is the store client’s write call:

``` python
import hashlib, random, time

def record_key(source: str, offset: int) -> str:
    # Same input, same key: a retried write overwrites instead of adding.
    return hashlib.sha256(f"{source}:{offset}".encode()).hexdigest()

def write_with_retry(put, item: dict, attempts: int = 5) -> None:
    for n in range(attempts):
        try:
            put(key=record_key(item["source"], item["offset"]), value=item)
            return
        except TimeoutError:
            # The write may have landed; the key makes the retry safe.
            time.sleep(min(2 ** n, 30) * random.uniform(0.5, 1.0))
    raise RuntimeError(f"write failed after {attempts} attempts")
```

**Why it is needed.** A timeout does not mean the write failed. Without an idempotent key, the retry adds a second copy. Distributed stores also scale only when keys spread: a bulk load sorted by date writes to one partition at a time. The *Data Architecture Handbook*, Chapters <a href="ch06-transformation-and-elt.md#sec-transformation-and-elt">6</a> (Key-Value, Document and Wide-Column Stores) and 10 (Distributed Data Systems), treats consistency models and partitioning.

<a id="sec_3_3_7"></a>

### 3.3.7 Object and Graph Databases from Code

**Definition.** Object and graph databases store objects or nodes linked by references and are read by navigation, not by joins.

**Purpose.** It lets pipelines extract them into tables without losing identity and relationships.

**What it includes.** Object databases persist an application’s classes, and reading them usually needs the application’s model or an export to documents. Graph databases are read with query languages such as the ISO standard <span data-source="iso-iec-39075">GQL</span> (2024) or Cypher-like dialects, or by bulk export. Extraction keeps stable identifiers for each object or node. It writes one table per type of node and one per type of edge, with source and target identifiers. Traversals run in the store, not in a loop of single reads from the pipeline. Change feeds, where offered, capture new and changed nodes and edges.

**Why it is needed.** A pipeline that walks an object graph one reference at a time sends millions of small reads. Flattening without stable identifiers breaks every later join. Node and edge tables keep the graph usable for analysis and let a graph be rebuilt elsewhere. The *Data Architecture Handbook*, [Chapter 7 (Graph, Object and Multi-Model Databases)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch07-graph-object-and-multi-model-databases.md#sec-graph-object-multi-model), treats when these stores fit.

**Example.** The retailer’s product catalog lived in a document store. The first export flattened each product into one row and stored variants as a text column. Analysts parsed the text in every query. The export was rewritten to keep variants as a nested list and to produce a second table at variant grain. Queries on variants dropped from minutes to seconds, and the parsing code disappeared from 23 reports.

> [!WARNING]
>
> ### Common Pitfall
>
> One query per row through a mapper. Code that loads parent objects and then touches a relationship in a loop sends one query per parent. It works on test data and takes hours in production. Watch the number of queries in tests, not only the results.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how pipeline code talks to relational databases.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Parameterized SQL in files | Logic fits SQL, team reads SQL | Transparent; less reuse |
> | Query builder | Queries vary by configuration | Composable; one more library |
> | Mapper with bulk features | Code shared with an application | Reuse of models; risk of row-by-row access |

<a id="sec-schema-migrations"></a>

## 3.4 Schema Migrations

A database schema changes as applications evolve. Migrations make those changes repeatable, reviewed and safe (<a href="#fig-3-4">Figure 3.4</a>).



<a id="fig-3-4"></a>

![Expand and contract splits a breaking migration into safe steps](../../assets/diagrams/rendered/ch03-migrations.png)

*Figure 3.4: Expand and contract splits a breaking migration into safe steps*



<a id="sec_3_4_1"></a>

### 3.4.1 Versioned Migrations

**Definition.** A versioned migration is a numbered, reviewed script that changes a schema from one version to the next.

**Purpose.** It makes every environment reach the same schema in the same order.

**What it includes.** Scripts stored with the code, applied by a tool that records which ones have run. Each migration runs once per environment. Migrations are tested in continuous integration against a copy of the schema. Some tools also generate migrations by comparing a desired schema with the current one, which needs careful review because generated drops can destroy data.

**Why it is needed.** Without versioned migrations, schemas drift between development, test and production. A change that worked in test fails in production because a column was added there by hand two years ago. Versioning makes drift visible and repairable.

<a id="tbl-3-4"></a>



Table 3.4: Market examples of database migration tools (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Standalone migration tools | <span data-product="atlas-schema">Atlas</span>, <span data-product="flyway">Flyway</span>, <span data-product="liquibase">Liquibase</span>, <span data-product="sqitch">Sqitch</span> | Work with many databases and languages; Atlas also compares a desired schema with the current one |
| Migrations inside frameworks | <span data-product="alembic">Alembic</span> (SQLAlchemy), <span data-product="django-migrations">Django migrations</span>, <span data-product="entity-framework-core">Entity Framework Core</span> migrations | Generated from the application’s models; tied to its language and mapper |



Examples, not recommendations; check the provider’s current documentation.

<a id="sec_3_4_2"></a>

### 3.4.2 Expand and Contract

**Definition.** Expand and contract is a pattern that splits a breaking schema change into compatible steps.

**Purpose.** It changes schemas without downtime and without breaking readers or writers.

**What it includes.** First expand: add the new structure beside the old one. Then migrate: write to both, backfill old rows and move readers to the new structure. Finally contract: stop writing the old structure and remove it. Each step is a separate release that can be rolled back. The pattern applies to renaming columns, splitting tables, changing types and moving data between stores. The *Software Architecture Handbook* describes it for application code ([Section 10.7](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch10-data-design.md#sec-schema-evolution)).

**Why it is needed.** A rename in one step breaks every program that uses the old name at the moment of deployment. Pipelines, reports and other teams’ services are among them, and their owners were not in the release meeting. Expand and contract gives all of them time to move.

<a id="sec_3_4_3"></a>

### 3.4.3 Online Schema Changes

**Definition.** An online schema change alters a large table while it continues to serve reads and writes.

**Purpose.** It avoids locks that stop an application during long operations.

**What it includes.** Some changes are instant in modern databases, such as adding a nullable column. Others rewrite the table or take locks, such as changing a column type or adding a constraint that must be validated. One technique creates constraints without validation and validates later. Another builds indexes concurrently. Some tools copy the table in the background and switch at the end. Backfills run in small batches with pauses, to keep replication and caches healthy.

**Why it is needed.** An “ALTER TABLE” that takes a lock on a 2-terabyte table can stop a shop for an hour. Knowing which operations lock and how to avoid it is part of the craft. The database’s documentation is the authority, version by version.

<a id="sec_3_4_4"></a>

### 3.4.4 Migrations and Downstream Consumers

**Definition.** Downstream consumers of a schema are all the programs, pipelines and reports that read a table outside the owning application.

**Purpose.** Considering them prevents schema changes from breaking data flows silently.

**What it includes.** Change data capture streams that will carry the new column or fail on a type change. Extraction queries that select by name. Reports and models that join on the column. Lineage, described in <a href="ch14-metadata-lineage-and-catalog-engineering.md#sec-metadata-lineage-catalog-engineering">Chapter 14</a>, lists them. Contracts, described in <a href="ch12-data-contracts-in-code.md#sec-data-contracts-in-code">Chapter 12</a>, say which changes need notice. Migration reviews include a question: who reads this table outside our service?

**Why it is needed.** Application teams test their migrations against their own code. Pipelines are invisible to those tests. The result is the most common breaking change in data platforms: a column renamed or retyped by a team that did not know anyone else read it.

<a id="sec_3_4_5"></a>

### 3.4.5 Rollback and Recovery

**Definition.** Rollback is the reversal of a migration, and recovery is the restoration of data that a migration damaged.

**Purpose.** They limit the harm of a migration that goes wrong.

**What it includes.** Down migrations that reverse additive changes. Backups or snapshots before destructive steps, as <a href="ch18-backup-restore-and-recovery-drills.md#sec-backup-restore-recovery-drills">Chapter 18</a> describes. Destructive steps, such as dropping a column, delayed until the change has proven itself, often by several releases. A rehearsal on a production-sized copy for large migrations.

**Why it is needed.** Many down migrations are never tested and fail when needed. Dropped data cannot be restored by a script. The safest rollback is a design where the destructive step comes last and late.

**Example.** A team at the retailer changed the type of a product identifier from integer to text in the catalog database, in one migration. The change data capture stream failed on the first record with the new type. The lakehouse table stopped updating for nine hours on a Saturday. The repair took the form of expand and contract: a new column, a new field in the stream and a switch two weeks later.

> [!WARNING]
>
> ### Common Pitfall
>
> Generated drops. Tools that compare schemas propose to drop whatever is missing from the desired state. A column added by another team for its own needs disappears with its data. Review every generated drop as if it were a delete of production data, because it is.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how breaking schema changes are released.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Expand and contract over several releases | Shared tables, unknown readers | Safe; slower and needs discipline |
> | Coordinated release with all readers | Few known readers | Faster; one failure stops everyone |
> | Versioned views over a changing table | Many readers, frequent change | Stable interface; views to maintain |

*Developed as a case:* [Bananas with the targets of a garden hose](https://cesarcastrocuba.github.io/docforge-data-engineering/site/keys-and-definitions/index.html).

<a id="sec-bulk-loading-extraction"></a>

## 3.5 Bulk Loading and Extraction

Moving millions of rows through statements built for single records is slow. Databases offer bulk paths for bulk work (<a href="#fig-3-5">Figure 3.5</a>).



<a id="fig-3-5"></a>

![Bulk paths move data in large batches between files and databases, with the retailer’s example](../../assets/diagrams/rendered/ch03-bulk.png)

*Figure 3.5: Bulk paths move data in large batches between files and databases, with the retailer’s example*



<a id="sec_3_5_1"></a>

### 3.5.1 Choosing the Unit of Movement

**Definition.** The unit of movement is the slice of data that one run or one task moves: a table, a partition, a key range or a time window.

**Purpose.** It decides how work is parallelized, retried and checked.

**What it includes.** Whole tables suit small reference data. Partitions by date suit append-only facts. Key ranges suit large tables without a natural date. Time windows by an update column suit incremental extraction, with an overlap to catch late commits. Each unit has a clear identity, so that a failed unit can be repeated alone. Control totals per unit, such as row counts and sums, are recorded on both sides.

**Why it is needed.** A job that moves “everything since last time” in one piece cannot be partly retried. When it fails at 90 %, it starts again from zero. Units with identities turn a failure into a small rerun and make reconciliation possible.

<a id="sec_3_5_2"></a>

### 3.5.2 Bulk Insert Paths

**Definition.** A bulk insert path loads many rows with one operation instead of one statement per row.

**Purpose.** It reduces round trips, logging and overhead by orders of magnitude.

**What it includes.** Copy commands that read files or streams in a database’s native format. Batched inserts with many rows per statement. Driver features that send arrays of parameters. Loaders that write directly into storage files of the database. Warehouses that load from object storage in parallel. Loading into a staging table first, then moving data to the final table with one statement, keeps the final table consistent.

**Why it is needed.** Inserting ten million rows one by one can take hours. A copy command takes minutes. The difference changes whether a nightly load fits its window at all.

<a id="sec_3_5_3"></a>

### 3.5.3 Bulk Extraction Paths

**Definition.** A bulk extraction path reads large volumes from a database in an efficient, consistent way.

**Purpose.** It gets data out without overloading the source or producing an inconsistent copy.

**What it includes.** Export or unload commands that write directly to files. Server-side cursors that stream results instead of loading them all into client memory. Parallel reads split by ranges of a key. Consistent snapshots across tables. Columnar transfer through Arrow-based drivers, which avoids converting rows to objects and back. For very large tables, a database backup restored elsewhere can be the fastest extraction of all.

**Why it is needed.** A client that loads a full result into memory crashes on the first big table. One that reads in parallel without a consistent snapshot produces a copy that never existed. Bulk extraction chooses streaming, ranges and snapshots deliberately.

<a id="sec_3_5_4"></a>

### 3.5.4 Upserts and Merges

**Definition.** An upsert inserts a row if its key is new and updates it if the key exists. A merge generalizes this with deletes and conditions.

**Purpose.** It applies changes from a source to a target in one idempotent step.

**What it includes.** Merge statements in databases and table formats. Insert statements with conflict clauses. Patterns that load changes into staging and merge them into the target by key. The key must be unique in the staged batch, or the merge fails or produces arbitrary results. Merges are the basis of incremental models and change data capture targets, as Chapters <a href="ch05-ingestion.md#sec-ingestion">5</a> and <a href="ch06-transformation-and-elt.md#sec-transformation-and-elt">6</a> describe.

**Why it is needed.** Appending changes without merging creates duplicates. Deleting and reinserting whole tables wastes time and breaks readers. A merge with a clean key is the usual answer, and the cleanliness of the key is the usual problem.

<a id="sec_3_5_5"></a>

### 3.5.5 Constraints, Indexes and Load Order

**Definition.** Load order is the sequence in which tables, constraints and indexes are filled and enabled during a large load.

**Purpose.** It shortens loads and keeps referential integrity intact.

**What it includes.** Large initial loads are faster when indexes are built after the data and constraints are validated at the end. Parent tables load before children when foreign keys are enforced. Incremental loads keep indexes and constraints in place, because the target is live. Disabling constraints requires a check afterwards, or invalid data stays hidden.

**Why it is needed.** Loads with all indexes in place can be ten times slower. Loads with constraints disabled and never re-enabled hide orphan rows for years. The order is a design decision, written in the load procedure.

<a id="sec_3_5_6"></a>

### 3.5.6 Throughput, Batching and Back-Pressure

**Definition.** Throughput is the rate at which rows move, batching groups rows for efficiency and back-pressure slows a producer when the receiver cannot keep up.

**Purpose.** Together they keep large movements fast and stable.

**What it includes.** Batches should be large enough to amortize overhead and small enough to fit memory and transaction limits. That often means thousands to tens of thousands of rows. Retries with idempotent writes, so that a failed batch can be repeated. Rate limits agreed with the source owner. Monitoring of rows per second, errors and lag. Back-pressure from the target that slows the reader instead of letting buffers grow without limit.

**Why it is needed.** A load that pushes as fast as possible may overwhelm a target that also serves users. One that sends tiny batches never finishes. Tuning batches and respecting back-pressure gives predictable runs.

**Example.** The retailer reloaded the product dimension of 240,000 variants every night with single-row inserts through a mapper. It took 52 minutes. The team switched to writing a file and using the database’s copy command into a staging table, followed by one merge. The load took 70 seconds. The mapper is still used, but only by the application for which it was made.

> [!WARNING]
>
> ### Common Pitfall
>
> Huge transactions. Loading a billion rows in one transaction seems safe: all or nothing. It fills logs, blocks cleanup and fails after five hours with nothing to show. Load in batches into a staging area, and make the final switch atomic.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how a large table is loaded every night.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Full reload into staging, then switch | Table of moderate size, simple logic | Simple, consistent; time grows with size |
> | Incremental merge by key | Large tables with a reliable change signal | Fast; needs clean keys and change detection |
> | Change data capture applied continuously | Freshness matters, source supports it | Fresh; more components to run |

<a id="sec-migration-without-downtime"></a>

## 3.6 Worked Example — A Migration without Downtime

**Context and constraints.** The order database of the retailer held about 2.3 terabytes and served up to 4,800 transactions a second at peak. A single column, “delivery_address”, stored addresses as free text. A new delivery partner needed structured fields: street, postal code, city and country. The order service, the warehouse integration, the customer service tool and the lakehouse pipeline all read the column. The business allowed no downtime, and the change had to be finished before the peak season, eight weeks away.

**Alternatives considered.** The team weighed three approaches.

<a id="tbl-3-5"></a>



Table 3.5: Options considered for the address migration

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Rename and restructure in one release at night | Fast, one coordinated window | Rejected: four readers, one outside the team, rollback impossible |
| New table for addresses, filled by a trigger | No change to existing readers | Rejected: hidden logic in the database, hard to test |
| Expand and contract in five releases | Each step reversible, readers move at their own pace | Chosen |



**Outcome.** The five steps ran over about six weeks.

<a id="tbl-3-6"></a>



Table 3.6: The steps of the expand-and-contract migration

| Step | Change | Duration |
|:---|:---|:---|
| 1 Expand | Add structured columns, nullable, instant | 1 day |
| 2 Dual write | Order service writes old and new columns | 1 week in production |
| 3 Backfill | Parse old addresses in batches of 5,000 rows | 9 nights |
| 4 Switch readers | Each reader moves to new columns | 3 weeks |
| 5 Contract | Stop writing and drop the old column in one release, once the four listed readers had moved | 1 day |





<a id="fig-3-6"></a>

![Five releases of the address change, the reader no list contained and the check added before writes stop (dashed arrows: the failure path)](../../assets/diagrams/rendered/ch03-retailer-migration.png)

*Figure 3.6: Five releases of the address change, the reader no list contained and the check added before writes stop (dashed arrows: the failure path)*



**Costs and measures.** The change took about 34 engineer-days across three teams. The backfill parsed 61 million addresses. About 1.4 % could not be parsed automatically and were left in a review table for customer service, which corrected them as orders came in. Replication lag never exceeded four seconds during the backfill, because batches paused whenever it passed two (<a href="#fig-3-6">Figure 3.6</a>).

**Failure scenario.** The old column was dropped on a Tuesday. On Wednesday morning, the fraud team reported that its overnight scoring had produced no results. The scoring job ran a query against the order database every night. It selected “delivery_address” to compare it with the billing address, a strong fraud signal. The query had failed at the first run after the drop. The job had caught the error, logged it and finished without scores.

For one night, orders were released without the address comparison. The fraud team reviewed them manually the next day and found two suspicious orders, both already shipped. The loss was 1,140 euros.

The team had listed readers from three sources: the service’s code, the integration catalog and the lakehouse lineage. The fraud job connected directly to the database with a shared read-only user, created years earlier for “reporting”. It appeared in none of the lists. The database’s own audit records would have shown it. The contract step now includes a query of the database’s statement statistics for any use of the column in the previous 30 days. The query runs before writes stop, and the drop follows a release later. The shared user was replaced by one identity per consumer. Three more unknown readers surfaced in the process.

> [!NOTE]
>
> ### Review Checklist — Working with Databases from Code
>
> - □ Each pipeline has its own database identity with least privilege.
> - □ Connection pools have agreed maximum sizes for all extraction work.
> - □ Extraction from busy systems runs against replicas or change data capture.
> - □ Incremental extraction columns are indexed.
> - □ Queries feeding reports have tested grain and control totals.
> - □ Transactions in pipelines are short; related tables are read from one snapshot.
> - □ Schema changes follow versioned migrations, with expand and contract for breaking changes.
> - □ Readers of a table are found from code, lineage and the database’s own statistics.
> - □ Bulk work uses bulk paths, staging tables and merges.
> - □ Destructive steps come last, after backups, and late.

*Developed as a case:* [Bananas with the targets of a garden hose](https://cesarcastrocuba.github.io/docforge-data-engineering/site/keys-and-definitions/index.html).

<a id="sec_3_7"></a>

## 3.7 Chapter Review

<a id="sec_3_7_1"></a>

### 3.7.1 Key Takeaways

- Pipelines are guests in databases that serve customers.
- Pool sizes are promises to the owner of the database.
- SQL errors rarely fail; they return plausible numbers.
- Use mappers for objects and bulk paths for bulk work.
- Expand and contract turns breaking changes into reversible steps.
- The database itself knows who reads a column; ask it before dropping one.
- Load in batches into staging, then switch atomically.

<a id="sec_3_7_2"></a>

### 3.7.2 Review Questions

1.  Why can a distributed job become a connection storm (<a href="#sec-connections-pools">Section 3.1</a>)?
2.  Which SQL errors return a plausible but wrong number (<a href="#sec-sql-well-written">Section 3.2</a>)?
3.  When does an object-relational mapper hurt bulk work (<a href="#sec-mappers-query-builders">Section 3.3</a>)?
4.  What are the steps of expand and contract (<a href="#sec-schema-migrations">Section 3.4</a>)?
5.  Which source of readers did the address migration miss, and why (<a href="#sec-migration-without-downtime">Section 3.6</a>)?

<a id="sec_3_8"></a>

## 3.8 Further Reading

<!-- library:further-reading ch03 -->

- Winand, M. *SQL Performance Explained*. Self-published, 2012.
- Karwin, B. *SQL Antipatterns, Volume 1*. Pragmatic Bookshelf, 2022.
- Fowler, M. *Patterns of Enterprise Application Architecture*. Addison-Wesley, 2002.
- Ambler, S. and Sadalage, P. *Refactoring Databases: Evolutionary Database Design*. Addison-Wesley,
  2006. 
- Petrov, A. *Database Internals*. O’Reilly, 2019.
- ISO/IEC 39075:2024, Information technology — Database languages — GQL.
- Berenson, H. et al. “A Critique of ANSI SQL Isolation Levels.” Proceedings of ACM SIGMOD, 1995.
- PostgreSQL Global Development Group. *PostgreSQL Documentation: COPY, Explicit Locking, Routine Vacuuming*. postgresql.org.
- Apache Software Foundation. *Arrow Database Connectivity (ADBC)*. arrow.apache.org.
- PgBouncer. *PgBouncer Documentation*. pgbouncer.org.
- Pgpool Global Development Group. *Pgpool-II Documentation*. pgpool.net.
- ProxySQL. *ProxySQL Documentation*. proxysql.com.
- Amazon Web Services. *Amazon RDS Proxy*. docs.aws.amazon.com.
- Microsoft. *PgBouncer in Azure Database for PostgreSQL Flexible Server*. learn.microsoft.com.
- Ariga. *Atlas Documentation*. atlasgo.io.
- Redgate. *Flyway Documentation*. documentation.red-gate.com.
- Liquibase. *Liquibase Documentation*. docs.liquibase.com.
- Wheeler, D. E. *Sqitch*. sqitch.org.
- SQLAlchemy. *Alembic Documentation*. alembic.sqlalchemy.org.
- Django Software Foundation. *Django Documentation: Migrations*. docs.djangoproject.com.
- Microsoft. *Entity Framework Core: Migrations Overview*. learn.microsoft.com.

<!-- /library -->

---

← [2. Data Formats and Serialization](ch02-data-formats-serialization.md) · [Contents](../../README.md) · [4. Data Modeling in Practice](ch04-data-modeling-in-practice.md) →
