← [4. Data Modeling in Practice](ch04-data-modeling-in-practice.md) · [Contents](../../README.md) · [6. Transformation and ELT](ch06-transformation-and-elt.md) →

<a id="sec-ingestion"></a>

# 5. Ingestion

Ingestion is the border crossing of a data platform. Everything that enters passes through it, and almost everything that goes wrong later can be traced to something that happened there. A source sends a file twice. A connector skips a deleted row. An interface returns the second page of results while the first is still changing underneath it. None of these raise an error, and all of them change numbers that people trust. This chapter treats ingestion as engineering rather than plumbing. It covers sources and connectors, and change data capture as it really behaves. It then treats files and interfaces, the landing zones that keep raw data, and the idempotency that makes every load safe to repeat. The *Software Architecture Handbook* ([Chapter 14](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch14-messaging-events.md#sec-messaging-events)) describes messaging inside systems. Here the view is from the platform that receives data from two hundred systems it does not control. The closing example builds that ingestion at the retailer and finds a consent record that arrived too late to be read.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - The platform receives data from many systems owned by other teams.
> - Loads occasionally produce duplicates or miss records without failing.
> - Sources are added one by one, each with its own scripts.
> - Deletes in sources never reach the platform.
> - Reprocessing a past day requires manual work and courage.

> [!TIP]
>
> ### Key Takeaway
>
> Ingest so that every load can be repeated, every record can be traced to its source and every gap can be detected. Speed comes second. A fast load that cannot be repeated or reconciled is a fast way to wrong numbers.

<a id="sec-sources-connectors"></a>

## 5.1 Sources and Connectors

Every source has its own way of exposing data. Connectors translate those ways into a common one (<a href="#fig-5-1">Figure 5.1</a>).



<a id="fig-5-1"></a>

![Kinds of sources and the connectors that read them](../../assets/diagrams/rendered/ch05-sources.png)

*Figure 5.1: Kinds of sources and the connectors that read them*



<a id="sec_5_1_1"></a>

### 5.1.1 Kinds of Sources

**Definition.** A source is any system from which the platform receives data, classified by how it exposes that data.

**Purpose.** The classification tells the engineer which extraction methods are possible and what can go wrong.

**What it includes.** Operational databases, read by query or by change data capture. Files delivered or collected, from partners, devices or exports. Application programming interfaces of internal services and software-as-a-service tools. Event streams published by applications. Logs and telemetry. Documents and media, treated in <a href="ch21-building-ingestion-for-retrieval.md#sec-building-ingestion-retrieval">Chapter 21</a>. Each kind has typical failure modes. Databases change schemas, files arrive late or twice, interfaces limit rates and change versions, and streams reorder events.

**Why it is needed.** Treating all sources alike leads to one generic method that fits none. A team that knows the kind of each source can choose the right method and the right checks from the start.

<a id="sec_5_1_2"></a>

### 5.1.2 Source Inventory

**Definition.** A source inventory is a register of every source the platform ingests, with its owner, method and service levels.

**Purpose.** It makes the ingestion estate visible and manageable.

**What it includes.** For each source, the inventory names the owning team and contact, and the kind and method of extraction. It records frequency, volume and the data sets fed. It adds classification, agreed freshness and the date of the last review. The inventory lives in the catalog of <a href="ch14-metadata-lineage-and-catalog-engineering.md#sec-metadata-lineage-catalog-engineering">Chapter 14</a> or next to the ingestion code, generated from configuration where possible. It feeds lineage and impact analysis.

**Why it is needed.** Platforms accumulate sources faster than anyone remembers. When a source system is to be replaced, the first question is “what reads from it?”. Without an inventory, the answer takes weeks and is incomplete.

<a id="sec_5_1_3"></a>

### 5.1.3 Connectors

**Definition.** A connector is a component that reads data from one kind of source and delivers it in a standard form to the platform.

**Purpose.** It isolates the specifics of each source behind a common interface.

**What it includes.** A connector handles authentication, discovery of available objects and extraction. It deals with pagination, rate limits and retries. It keeps the state that remembers where the last run stopped. It emits records with a schema and metadata such as extraction time. Connectors come from libraries, open-source platforms, managed services or the team’s own code. A connector framework lets the team write new connectors in the same pattern, with the same tests and monitoring.

**Why it is needed.** Without a common pattern, each source gets its own script, with its own error handling and its own ideas of state. Twenty scripts mean twenty ways of failing. A connector framework turns them into one way that can be monitored.

<a id="sec_5_1_4"></a>

### 5.1.4 Build or Buy Connectors

**Definition.** Building or buying connectors is the decision whether to write extraction code or use connectors maintained by others.

**Purpose.** It balances control and cost against maintenance and coverage.

**What it includes.** Ready-made connectors exist for common databases and hundreds of software-as-a-service tools. They save the effort of tracking interface changes. They may extract more than needed, handle deletes poorly or cost per row. Custom connectors suit internal systems, unusual sources and cases where volume makes per-row pricing expensive. Most platforms mix both, with criteria written down: coverage, delete handling, schema change handling, cost model, data location and exit.

**Why it is needed.** Teams that build every connector spend their time on interface changes of other companies’ products. Teams that buy every connector find that some sources cannot be bought, and that costs grow with volume. A written rule avoids deciding from scratch each time.

<a id="tbl-5-1"></a>



Table 5.1: Market examples of connector platforms and services (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Open-source connector platforms and libraries | <span data-product="airbyte">Airbyte</span>, <span data-product="dlt">dlt</span>, <span data-product="kafka-connect">Kafka Connect</span>, <span data-product="meltano">Meltano</span> (Singer) | Run in house; connectors maintained by a community or written by the team |
| Managed connector services | Airbyte Cloud, <span data-product="fivetran">Fivetran</span> | Nothing to operate; hundreds of ready connectors; billed by volume or rows |
| Data movement in cloud platforms | <span data-product="aws-glue">AWS Glue</span>, <span data-product="azure-data-factory">Azure Data Factory</span>, <span data-product="google-cloud-data-fusion">Google Cloud Data Fusion</span> | Integrated with the provider’s storage, identities and orchestration |



Examples, not recommendations; check the provider’s current documentation.

<a id="sec_5_1_5"></a>

### 5.1.5 Access Agreements with Source Owners

**Definition.** An access agreement records how the platform may read a source and what the source owner promises in return.

**Purpose.** It turns ingestion from a favor into a supported interface.

**What it includes.** The method and identity of access, and the permitted load and time windows. The notice period for changes and the contact for incidents. The data classification. For important sources, a data contract as described in <a href="ch12-data-contracts-in-code.md#sec-data-contracts-in-code">Chapter 12</a>. The agreement is short. Its value lies in existing and in naming people.

**Why it is needed.** Ingestion that relies on an undocumented read of internal tables breaks when the source team refactors. The source team is not at fault, since nobody told it. An agreement makes the dependency visible to the people who can break it.

<a id="sec_5_1_6"></a>

### 5.1.6 Metadata on Every Record

**Definition.** Ingestion metadata is information added to each record about where, when and how it was ingested.

**Purpose.** It makes every record traceable to its origin and its load.

**What it includes.** Source system and object, extraction time and load identifier. The source position, such as a log sequence number or file name and line. The connector version. Some teams add a hash of the record content for change detection. Metadata columns are added in the landing zone and carried through cleaned layers.

**Why it is needed.** When a number is disputed, the first question is where it came from. A record that carries its source file and load identifier answers in seconds. One that does not starts an investigation that may never finish.

**Example.** The retailer’s inventory found 214 sources at first. Fourteen were duplicates under different names, so about 200 remained: 64 databases read by change data capture, 71 file feeds, 48 interfaces and software-as-a-service tools and 17 event streams. Eleven sources had no owner in the source organization. Four of them belonged to systems already switched off, whose last files were still being loaded every night.

> [!WARNING]
>
> ### Common Pitfall
>
> Extracting everything because it is possible. Ready-made connectors offer to sync every table and field of a source. The platform then stores personal data it does not need and pays for volumes nobody reads. Select objects and fields deliberately, and record why each is needed.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how a new software-as-a-service source is connected.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Managed connector | Common tool, moderate volume | Fast, maintained; volume-based cost, data passes a third party |
> | Open-source connector run in house | Common tool, high volume or data location constraints | Control; the team maintains and upgrades it |
> | Custom connector | Internal or unusual source | Fits exactly; the team owns every change |

<a id="sec-cdc-in-practice"></a>

## 5.2 Change Data Capture in Practice

Change data capture reads changes from a database’s log instead of querying its tables. It is powerful and full of details (<a href="#fig-5-2">Figure 5.2</a>).



<a id="fig-5-2"></a>

![Change data capture from a database log to the platform, with the retailer’s example](../../assets/diagrams/rendered/ch05-cdc.png)

*Figure 5.2: Change data capture from a database log to the platform, with the retailer’s example*



<a id="sec_5_2_1"></a>

### 5.2.1 Log-Based Capture

**Definition.** Log-based change data capture reads the database’s transaction log and emits an event for every committed insert, update and delete.

**Purpose.** It captures all changes, including deletes, with low load on the source and low delay.

**What it includes.** Databases write every change to a log for recovery and replication. A capture process reads that log through a replication interface, decodes changes into events and remembers its position. Events carry the operation type, the key, the new values and often the old values, plus the transaction and commit time. The database must be configured for capture: logical decoding, supplemental logging or equivalent settings, and retention of the log long enough for the reader.

**Why it is needed.** Query-based extraction misses deletes and intermediate states, and it loads tables. Log-based capture sees everything the database committed, in order. It is the method of choice for important operational sources, provided its operational needs are respected.

<a id="sec_5_2_2"></a>

### 5.2.2 Query-Based Incremental Extraction

**Definition.** Query-based incremental extraction selects rows changed since the last run using a column such as an update timestamp or an increasing identifier.

**Purpose.** It provides incremental loads when log access is not available.

**What it includes.** A watermark column, indexed, updated on every change. Each run selects rows with values greater than the stored watermark, with an overlap to catch transactions that committed late. Deletes are invisible unless the source uses soft deletes or a separate delete table. Updates that do not touch the watermark column are missed. Clock differences between application servers can produce timestamps out of order.

**Why it is needed.** Many teams start here because it needs only read access. It works when its limits are known and checked. Periodic reconciliation by counts and keys reveals the deletes and missed updates that it cannot see.

<a id="sec_5_2_3"></a>

### 5.2.3 Initial Snapshots and Backfills

**Definition.** An initial snapshot is the first full copy of a table that change data capture starts from, and a backfill repeats it later.

**Purpose.** It gives the target a complete starting state consistent with the stream of changes.

**What it includes.** Capture tools take a consistent snapshot of selected tables, then stream changes from the log position at which the snapshot was taken. Large tables are snapshotted in chunks, interleaved with streaming, so that changes are not delayed for hours. A backfill for a table already being captured uses signals or watermarks so that snapshot rows and live changes merge in the right order.

**Why it is needed.** A snapshot and a stream that do not meet exactly leave gaps or duplicates. Getting the hand-over right is the hardest part of starting capture on a large table. Tools have solved it, but their settings must be understood and tested.

<a id="sec_5_2_4"></a>

### 5.2.4 Deletes, Updates and Tombstones

**Definition.** Delete handling is the way captured deletes are represented and applied downstream.

**Purpose.** It keeps the platform from holding data that the source has removed.

**What it includes.** Capture emits delete events with the key and often the old values. On event streams, a tombstone, a record with a key and no value, lets compacted topics remove the key. Downstream, deletes are applied as hard deletes, as soft deletes with a flag and time, or kept in history tables. Personal data deleted in the source may need to be deleted downstream too, as <a href="ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">Chapter 16</a> describes.

**Why it is needed.** Platforms that ignore deletes slowly fill with products that no longer exist and orders that were cancelled. They also keep customers who asked to be erased. Each one distorts counts. Some of them break the law.

<a id="sec_5_2_5"></a>

### 5.2.5 Operating Capture

**Definition.** Operating capture means running capture processes with monitoring, capacity and recovery.

**Purpose.** It keeps capture from becoming a risk to the source database.

**What it includes.** Monitoring of delay between commit and delivery, and of the log the database must retain for the reader. Alerts when a reader stops, because the database keeps log segments until the reader confirms them, and the disk can fill. Procedures for restarting from a stored position, for re-snapshotting a table and for handling schema changes. Coordination with database owners for failovers, upgrades and log settings.

**Why it is needed.** A stopped capture reader is not harmless. One at the retailer let the order database’s replication log grow until its disk reached 92 %. The *Data Architecture Handbook*, [Chapter 14 (Data Integration and Streaming)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch14-data-integration-streaming.md#sec-data-integration-streaming), tells the story. Capture is a production system attached to another production system, and it needs the same care.

<a id="tbl-5-2"></a>



Table 5.2: Market examples of change data capture (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Open-source capture | <span data-product="debezium">Debezium</span> | Runs on Kafka Connect or standalone; connectors for many databases; the team operates it |
| Commercial replication products | <span data-product="oracle-goldengate">Oracle GoldenGate</span>, <span data-product="qlik-replicate">Qlik Replicate</span> | Broad database support, management consoles; licenses |
| Cloud capture services | <span data-product="aws-database-migration-service">AWS Database Migration Service</span>, <span data-product="google-cloud-datastream">Google Cloud Datastream</span> | Managed; tied to the provider’s targets and networks |



Examples, not recommendations; check the provider’s current documentation.

<a id="sec_5_2_6"></a>

### 5.2.6 The Outbox Alternative

**Definition.** The outbox pattern has the application write events to a table in the same transaction as its data, from which they are published.

**Purpose.** It publishes business events rather than table changes, without dual writes.

**What it includes.** The application inserts an event row in an outbox table within its transaction. Capture or a relay reads the outbox and publishes events. Consumers receive events designed for them, such as “order placed”, instead of raw row changes. The *Software Architecture Handbook* describes the pattern ([Section 15.3](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch15-distributed-workflows-resilience.md#sec-outbox-inbox)). It requires the application team to design and maintain the events.

**Why it is needed.** Row-level capture exposes the internal structure of a database. Every refactoring becomes a breaking change for consumers. Outbox events form a deliberate interface. Where application teams can provide them, they are the more stable source.

**Example.** The retailer captured 64 databases. In the first months, three incidents taught the team the operational side. A failover of the loyalty database changed the log position format, and capture restarted from the beginning, producing 9 million duplicate events. A schema change in the returns database stopped one connector for a weekend. A capture reader on a test copy kept a replication slot open on production for two weeks. Each led to a runbook entry and an alert.

> [!WARNING]
>
> ### Common Pitfall
>
> Capture without retention limits. A reader that stops forces the database to keep its log. Set a limit on retained log size where the database supports it, and alert long before it is reached. Losing a few hours of capture is better than stopping the source.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how changes are taken from an important database.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Log-based capture of tables | Need all changes and deletes, source cannot change | Complete; exposes internal schema, needs operation |
> | Outbox events from the application | Application team can design events | Stable interface; effort in the application |
> | Query-based incremental extraction | No log access, deletes rare or soft | Simple; misses deletes and some updates |

<a id="sec-files-and-apis"></a>

## 5.3 Files and APIs

Files and interfaces remain the most common sources. Each needs discipline to be reliable (<a href="#fig-5-3">Figure 5.3</a>).



<a id="fig-5-3"></a>

![Files and interfaces arrive differently and need different checks](../../assets/diagrams/rendered/ch05-filesapis.png)

*Figure 5.3: Files and interfaces arrive differently and need different checks*



<a id="sec_5_3_1"></a>

### 5.3.1 File Delivery Patterns

**Definition.** File delivery patterns describe how files reach the platform: pushed by the sender or pulled by the platform.

**Purpose.** They decide who controls timing, retries and completeness.

**What it includes.** Senders push to an object storage location or a secure transfer server. The platform pulls from the sender’s location on a schedule. Event notifications from object storage can trigger processing as soon as a file lands. Each pattern needs agreed naming, timing, encoding and dialect. Files are treated as immutable: a correction is a new file, not an overwritten one.

**Why it is needed.** Unclear delivery rules produce the classic failures: a file processed while it is still being written, a correction that silently replaces the original, a file that never arrives and nobody notices. Agreed patterns prevent each of them.

<a id="sec_5_3_2"></a>

### 5.3.2 Completeness Markers and Manifests

**Definition.** A completeness marker signals that a file or set of files is fully written. A manifest lists the files of a delivery with their sizes and checksums.

**Purpose.** They stop the platform from reading partial or incomplete deliveries.

**What it includes.** A marker file written after the data files. A manifest with file names, row counts, sizes and checksums. Atomic renames from a temporary name to the final one. The platform waits for the marker, checks the manifest and only then processes. Missing files raise an alert at the agreed deadline.

**Why it is needed.** Without markers, a large file can be read halfway and loaded as complete. The day’s figures look low, and the remainder appears tomorrow as an unexplained jump. A manifest turns that into a clear failure with a clear cause.

<a id="sec_5_3_3"></a>

### 5.3.3 Calling Application Interfaces

**Definition.** Calling application interfaces for ingestion means extracting data through requests to a service’s programming interface.

**Purpose.** It reaches data in software-as-a-service tools and services that offer no other access.

**What it includes.** Authentication with tokens that expire. Pagination by page number, offset or cursor, where cursors are the most reliable. Rate limits, with back-off and respect for headers that announce them. Incremental filters such as “modified since”, with their own semantics. Bulk export endpoints for large volumes, which return files asynchronously. Version headers, because interfaces change.

**Why it is needed.** Interfaces are designed for applications, not for bulk extraction. Paging through millions of records one hundred at a time can take days and trip rate limits. Knowing the interface’s bulk options and incremental semantics is the difference between a load of minutes and one that never completes.

<a id="sec_5_3_4"></a>

### 5.3.4 Incremental Semantics of Interfaces

**Definition.** Incremental semantics define which records an interface returns for a “changed since” request.

**Purpose.** Understanding them prevents silent gaps in incremental loads.

**What it includes.** Some interfaces filter by the time a record changed, others by the time it was indexed for search. Some include deletes, most do not. Timestamps may have second resolution while many records change in the same second. Results may be eventually consistent, so a record changed a minute ago may not yet appear. Safe patterns use overlapping windows, deduplicate by key and version, and reconcile periodically with a full list of keys.

**Why it is needed.** Setting the next watermark to the latest timestamp in the results looks correct. It loses every record that becomes visible later with an earlier timestamp. The closing example of this chapter shows the consequences.

<a id="tbl-5-3"></a>



Table 5.3: Incremental patterns for interfaces and their safeguards

| Pattern | Works when | Fails when | Safeguard |
|:---|:---|:---|:---|
| Watermark on max timestamp returned | Interface is strongly consistent | Records appear late with old timestamps | Overlap window, dedup by key |
| Cursor or change token from the interface | Interface offers one | Token expires between runs | Fall back to full sync, alert |
| Bulk export of all records | Volume moderate, no reliable increments | Volume large, frequent runs | Run weekly, compare with increments |
| Webhook notifications plus fetch | Interface pushes events | Notifications lost | Periodic reconciliation |



<a id="sec_5_3_5"></a>

### 5.3.5 Partner Files and Dialects

**Definition.** A file dialect is the set of conventions a sender uses: delimiters, quoting, encoding, decimal and date formats, headers and line endings.

**Purpose.** Documenting it makes parsing correct and testable.

**What it includes.** A written specification per feed, agreed with the sender. A parser configured for the dialect, not a generic one that guesses. Tests with samples that include awkward cases: quoted delimiters, line breaks inside fields, empty values, special characters and very long lines. Validation of every file against the specification before loading. Rejected files go to quarantine with a reason sent to the sender.

**Why it is needed.** Parsers that guess succeed on most files and corrupt a few. A specification and tests turn surprises into rejected files with clear messages.

<a id="sec_5_3_6"></a>

### 5.3.6 Events from Streams as Sources

**Definition.** Event streams as sources are topics on a broker from which the platform reads published events.

**Purpose.** They deliver data continuously and decouple the platform from source internals.

**What it includes.** Consumer groups that track offsets. Schemas from a registry, as <a href="ch02-data-formats-serialization.md#sec-data-formats-serialization">Chapter 2</a> describes. Delivery semantics of at least once, which require deduplication. Retention on the broker that limits how far back the platform can re-read. Sinks that write events into the landing zone in batches of sensible size. <a href="ch08-stream-processing.md#sec-stream-processing">Chapter 8</a> treats stream processing in depth.

**Why it is needed.** Streams are the most direct path from applications to the platform. Their retention is limited, so the platform’s copy is often the only long-term record. That copy must be complete, deduplicated and kept like any other raw data.

**Example.** The retailer received 71 file feeds. A review found that 23 had no completeness marker and 9 overwrote yesterday’s file with the same name. Four used different decimal separators depending on the sender’s server locale. All feeds moved to a standard: immutable names with dates, a manifest with counts and checksums, and a written dialect. Load failures rose briefly as hidden problems surfaced, then fell to about one a week.

> [!WARNING]
>
> ### Common Pitfall
>
> Overwritten files. A sender that corrects data by replacing yesterday’s file destroys the evidence of what was first delivered. Require new names for corrections, and keep every version in the landing zone.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how a partner delivers large daily data.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Files with manifests to object storage | Partner can produce files | Robust, auditable; partner must follow the standard |
> | Bulk export through the partner’s interface | Interface offers bulk jobs | No files to agree; interface limits apply |
> | Event stream from the partner | Partner publishes events, freshness needed | Fresh; requires streaming on both sides |

*Developed as a case:* [The cent that came back](https://cesarcastrocuba.github.io/docforge-data-engineering/site/store-sales-pipeline/index.html).

<a id="sec-landing-zones-raw"></a>

## 5.4 Landing Zones and Raw Storage

The landing zone receives data exactly as it arrived. It is the platform’s memory of what sources said (<a href="#fig-5-4">Figure 5.4</a>).



<a id="fig-5-4"></a>

![Raw data lands unchanged, then moves into cleaned layers, with the retailer’s example](../../assets/diagrams/rendered/ch05-landing.png)

*Figure 5.4: Raw data lands unchanged, then moves into cleaned layers, with the retailer’s example*



<a id="sec_5_4_1"></a>

### 5.4.1 Landing Zones

**Definition.** A landing zone is storage where ingested data is written exactly as received, before any transformation.

**Purpose.** It preserves an unaltered record of what sources delivered.

**What it includes.** Object storage paths organized by source, object and arrival date, with the original file names or event batches. Write-once permissions for connectors. No changes after landing: corrections arrive as new data. Encryption and access restricted to ingestion and a few operators, because raw data is often the most sensitive. Retention set by policy, for example 13 months at the retailer, as the *Data Governance Handbook*, [Chapter 16 (Retention Schedules and Legal Hold)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold), decided.

**Why it is needed.** When a parser has a bug, the landing zone allows the data to be parsed again. When a source disputes what it sent, the landing zone is the evidence. When a regulator asks what was received, it is the answer. Without it, the platform’s history depends on its code having always been right.

<a id="sec_5_4_2"></a>

### 5.4.2 Raw Tables and Layers

**Definition.** Raw tables expose landed data in queryable form with minimal typing, and layers organize data by degree of refinement.

**Purpose.** They give engineers a stable starting point for transformation.

**What it includes.** Many platforms use three layers, sometimes named bronze, silver and gold. Bronze holds raw data with metadata, close to the source shape. Silver holds cleaned, typed, deduplicated and conformed data. Gold holds models for consumption. The names matter less than the rules for each layer: what is allowed, who may read it and which tests apply.

<a id="tbl-5-4"></a>



Table 5.4: Layers of ingested data

| Layer | Content | Rules | Readers |
|:---|:---|:---|:---|
| Landing | Files and batches as received | Immutable, restricted | Ingestion, operators |
| Raw or bronze | Typed records with metadata | Append or replace whole partitions; no business rules | Data engineers |
| Cleaned or silver | Deduplicated, conformed, tested | Contracts with producers | Engineers, some analysts |
| Modeled or gold | Facts, dimensions, products | Contracts with consumers | Analysts, tools, applications |



**Why it is needed.** Without layers, every consumer starts from raw data and repeats the cleaning. With layers that have rules, cleaning happens once, and each layer can be trusted for what it promises.

<a id="sec_5_4_3"></a>

### 5.4.3 Organizing Raw Storage

**Definition.** Organizing raw storage means choosing paths, partitions, formats and file sizes for landed and raw data.

**Purpose.** It keeps raw data findable, cheap and efficient to reprocess.

**What it includes.** Paths that encode source, object and date, and that never encode things that change, such as team names. Partitions by arrival date for landed data, so that one day can be reprocessed. Raw tables in columnar formats under an open table format, with event or business dates added for queries. Lifecycle rules move old raw data to colder tiers and delete it at the end of retention. The *Data Architecture Handbook*, [Chapter 4 (Storage Architecture)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch04-storage-architecture.md#sec-storage-architecture), describes these storage tiers.

**Why it is needed.** Raw storage grows fastest of all layers. Disorganized, it becomes a swamp: nobody knows what is there, and nobody dares delete anything. Organized from day one, it stays a library.

<a id="sec_5_4_4"></a>

### 5.4.4 Arrival Time and Event Time

**Definition.** Arrival time is when data reached the platform, and event time is when the recorded event happened in the world.

**Purpose.** Keeping both allows correct business reporting and correct reprocessing.

**What it includes.** Landed data is partitioned by arrival time, because that is what ingestion knows for certain. Business tables are partitioned by event time, because that is what users ask about. Late data has an event time long before its arrival. Transformations read by arrival time and write by event time, updating past partitions when late data appears.

**Why it is needed.** A table partitioned only by arrival puts yesterday’s late sales into today’s figures. One partitioned only by event time cannot be reprocessed by load. Both times, carried on every record, solve both problems.

<a id="sec_5_4_5"></a>

### 5.4.5 Sensitive Data at Landing

**Definition.** Sensitive data at landing is personal, financial or confidential data that arrives in raw form before any protection is applied.

**Purpose.** Recognizing it decides how the landing zone is protected and how quickly data is masked.

**What it includes.** Classification of each source and field from the inventory. Encryption with keys controlled by the platform. Access limited to ingestion identities and named operators. Early masking or tokenization in the first transformation, as <a href="ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">Chapter 16</a> shows. Short retention for raw sensitive data where policy allows.

**Why it is needed.** Raw zones often hold more sensitive data than any other place in the company, in its least protected form. A landing zone designed as a vault rather than a dumping ground reduces that risk.

<a id="sec_5_4_6"></a>

### 5.4.6 Quarantine

**Definition.** Quarantine is a separate place for records or files that failed validation during ingestion.

**Purpose.** It stops bad data from flowing on while keeping it available for diagnosis and repair.

**What it includes.** Some records do not parse, violate the schema or fail basic checks. They are written to quarantine with the reason, the source and the load identifier. Whole files go there when they fail completeness or format checks. Alerts go to the owning team. A process decides whether to fix and reload, ask the source for a correction or discard. <a href="ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering">Chapter 11</a> extends quarantine to quality rules.

**Why it is needed.** Without quarantine, a pipeline has two choices: fail entirely or let bad data through. Quarantine adds a third, which keeps good data flowing and bad data visible.

**Example.** The retailer’s raw zone held 380 terabytes when the team first measured it. About 40 % came from four sources whose data was landed daily as full copies, never deleted. Switching those sources to incremental extraction with periodic snapshots and applying the 13-month retention reduced the raw zone to 140 terabytes in three months. No consumer noticed, because none read raw data directly.

> [!WARNING]
>
> ### Common Pitfall
>
> Business logic in the landing step. Converting currencies or filtering test stores while landing data seems efficient. It destroys the original. Keep landing dumb and immutable, and put every rule in a later, versioned step.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how long raw data is kept.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Full retention period set by policy | Reprocessing and audit matter | Safety; storage cost |
> | Short retention, rely on cleaned layers | Raw data very large and sensitive | Cheaper, less exposure; limited reprocessing |
> | Retention per source class | Sources differ in value and sensitivity | Balanced; more rules to maintain |

<a id="sec-idempotency-reprocessing"></a>

## 5.5 Idempotency and Reprocessing

Every load will run twice one day. Idempotent loads make that harmless (<a href="#fig-5-5">Figure 5.5</a>).



<a id="fig-5-5"></a>

![An idempotent load produces the same result however often it runs](../../assets/diagrams/rendered/ch05-idem.png)

*Figure 5.5: An idempotent load produces the same result however often it runs*



<a id="sec_5_5_1"></a>

### 5.5.1 Idempotent Loads

**Definition.** An idempotent load produces the same target state whether it runs once or several times with the same input.

**Purpose.** It makes retries, reruns and recovery safe.

**What it includes.** Writes that replace a partition or a defined unit rather than appending to it. Merges by a unique key instead of inserts. Deduplication by key and version in events. Load identifiers that let the target ignore a load it has already applied. Outputs written to a temporary location and switched atomically.

``` sql
-- Idempotent daily load: replace the whole partition for the run's interval.
-- :interval_start and :interval_end come from the orchestrator, never from now().
-- raw.pos_sales is partitioned by arrival date, like the landing zone.
DELETE FROM raw.pos_sales
WHERE arrival_date >= :interval_start AND arrival_date < :interval_end;

INSERT INTO raw.pos_sales (store_id, receipt_id, line_no, business_date,
       product_id, quantity, net_amount_eur, arrival_date, batch_id, loaded_at)
SELECT s.store_id, s.receipt_id, s.line_no, s.business_date,
       s.product_id, s.quantity, s.net_amount_eur, s.arrival_date,
       :batch_id, current_timestamp
FROM landing.pos_sales_files s   -- external table over the immutable landing files
WHERE s.arrival_date >= :interval_start AND s.arrival_date < :interval_end;
-- Both statements run in one transaction, or as one partition overwrite.
```

**Why it is needed.** Retries are automatic in modern orchestrators and connectors. A non-idempotent load turns each retry into duplicates. The numbers then grow by a few percent after every bad night, and nobody can say why.

<a id="sec_5_5_2"></a>

### 5.5.2 Deduplication

**Definition.** Deduplication removes repeated records that represent the same event or state.

**Purpose.** It corrects the duplicates that at-least-once delivery and repeated files produce.

**What it includes.** A unique key per record, from the source or derived from content. A version or sequence to choose the latest of several. Windows within which duplicates are expected, such as one day for events. Deduplication applied in the raw-to-cleaned step, with counts of removed duplicates monitored. Distinguishing real duplicates from legitimately repeated events, such as two identical purchases, requires a source identifier.

**Why it is needed.** Duplicates are normal in distributed systems. Ignoring them inflates counts. Removing them without a proper key collapses legitimate events. Both errors are common.

<a id="sec_5_5_3"></a>

### 5.5.3 Reprocessing by Period

**Definition.** Reprocessing by period reruns ingestion or transformation for a defined past period.

**Purpose.** It applies fixes and corrections to history in a controlled way.

**What it includes.** Loads parameterized by period, so that any day can be run on demand. Raw data still present for the period. Code versions recorded, so that the team knows which logic produced which output. Targets that accept replacement of past partitions. Orchestrators that run reprocessing for many periods in sequence or in parallel, as <a href="ch09-orchestration-and-workflows.md#sec-orchestration-and-workflows">Chapter 9</a> describes for backfills.

**Why it is needed.** A fix that applies only from today leaves history wrong. Reports that compare periods then compare different logic. Reprocessing by period is how fixes reach the past.

<a id="sec_5_5_4"></a>

### 5.5.4 Exactly-Once Effects

**Definition.** Exactly-once effects mean that each source record affects the target exactly once, even when delivery is at least once.

**Purpose.** They give correct results on top of unreliable delivery.

**What it includes.** True exactly-once delivery is rare and expensive. Exactly-once effects combine at-least-once delivery with idempotent writes or transactional writes that commit data and progress together. Stream processors provide them within their own boundaries, as <a href="ch08-stream-processing.md#sec-stream-processing">Chapter 8</a> explains. Across boundaries, idempotency by key is the practical tool.

**Why it is needed.** Teams sometimes buy tools for exactly-once delivery and still get duplicates at the next boundary. Designing every write to be idempotent is simpler and survives any change of tool.

<a id="sec_5_5_5"></a>

### 5.5.5 Reconciliation

**Definition.** Reconciliation compares source and target to detect missing, extra or different records.

**Purpose.** It proves that ingestion is complete, or shows where it is not.

**What it includes.** Counts per period and object. Sums of key amounts. Comparisons of key sets, often by hashing keys into buckets and comparing bucket counts. Periodic full extracts compared with incremental results. Differences reported with thresholds and owners. Reconciliation is scheduled, not left for audits.

**Why it is needed.** Incremental ingestion fails silently. Its typical errors, such as missed deletes or late records, never raise exceptions. Only comparison with the source reveals them, and only regular comparison reveals them early.

<a id="sec_5_5_6"></a>

### 5.5.6 Monitoring Ingestion

**Definition.** Monitoring ingestion observes every connector and load for freshness, volume, errors and delay.

**Purpose.** It detects failures and anomalies before consumers do.

**What it includes.** Freshness per source against its agreed target. Volumes compared with the usual range for the day of the week. Error rates and quarantined records. Capture delays and retained logs. Cost per source. Dashboards per source owner, and alerts routed to the team that can act. <a href="ch19-dataops-delivery-observability-and-cost.md#sec-dataops-delivery-observability-cost">Chapter 19</a> extends this to all pipelines.

**Why it is needed.** A store feed at the retailer once arrived 26 hours late without any error. The *Data Architecture Handbook*, [Chapter 22 (Data Operations and Observability)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch22-data-operations-observability.md#sec-data-operations-observability), describes it. Dashboards showed a 9 % drop in sales, and replenishment over-ordered for two days. A freshness monitor on that feed would have raised an alarm within an hour of the deadline.

**Example.** A night of network problems made the retailer’s file collector retry 31 feeds. Twelve of them appended rows instead of replacing partitions, and store sales for that night appeared twice in the raw tables. Cleaned tables were correct, because deduplication by receipt identifier removed the copies. The team still changed the twelve loads to replace by partition. Deduplication was the second line of defense, not the first.

> [!WARNING]
>
> ### Common Pitfall
>
> Watermarks set from results. Storing the maximum timestamp of returned rows as the next starting point loses records that become visible later. Use an overlap, deduplicate by key and version, and reconcile periodically.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how ingestion proves completeness.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Counts and sums per period, daily | Most sources | Cheap; misses offsetting errors |
> | Key-set comparison, weekly | Important sources, incremental loads | Finds missing and extra records; more compute |
> | Full re-extract and compare, monthly | Sources without reliable increments | Thorough; load on the source |

<a id="sec-ingesting-two-hundred-sources"></a>

## 5.6 Worked Example — Ingesting Two Hundred Sources

**Context and constraints.** The retailer’s ingestion had grown source by source over a decade. There were four ingestion frameworks, about 140 scripts and several managed connectors bought by different teams. The new platform team of <a href="ch01-data-engineering-foundations.md#sec-data-engineering-foundations">Chapter 1</a> received ingestion as one of its products. It had a year to move about 200 sources onto one approach. Sources could not be changed without their owners’ agreement, and no consumer should notice the move except through better freshness.

**Alternatives considered.** Three strategies were weighed.

<a id="tbl-5-5"></a>



Table 5.5: Options considered for ingesting two hundred sources

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Managed connectors for everything | Little code, quick start | Rejected: 64 internal databases, volume pricing, data location rules |
| Custom framework for everything | Full control | Rejected: 48 software-as-a-service tools to maintain |
| One connector framework, with managed connectors for common tools and capture for databases | Standard pattern, bought where it pays | Chosen |



**Outcome.** All sources were moved in 13 months. Each landed in the same structure with the same metadata and monitoring.

<a id="tbl-5-6"></a>



Table 5.6: Sources ingested by kind and method

| Source kind | Number | Method | Median freshness after |
|:---|:---|:---|:---|
| Databases | 64 | Log-based capture into streams | 2 minutes |
| File feeds | 71 | Manifests to object storage | As delivered |
| Interfaces and software-as-a-service | 48 | Connectors with overlap windows | 1 hour |
| Event streams | 17 | Stream sinks with deduplication | 5 minutes |





<a id="fig-5-6"></a>

![About 200 sources in one landing structure, and the watermark that skipped late-indexed consent changes (dashed arrows: the failure path)](../../assets/diagrams/rendered/ch05-retailer-ingestion.png)

*Figure 5.6: About 200 sources in one landing structure, and the watermark that skipped late-indexed consent changes (dashed arrows: the failure path)*



**Costs and measures.** The move took about 520 engineer-days. Managed connector costs rose by about 90,000 euros a year. Retiring the four frameworks and their servers saved about 160,000 euros a year. Incidents caused by ingestion fell from about six a month to two. Every source got a freshness monitor and an owner contact (<a href="#fig-5-6">Figure 5.6</a>).

**Failure scenario.** In the tenth month, a customer complained to the data protection officer. They had withdrawn their consent to marketing e-mails in the app three weeks earlier and still received the weekly newsletter. The newsletter list was built on the platform from consent records ingested from the marketing tool.

The connector asked the tool every hour for records modified since the last watermark. It set the next watermark to the latest modification time among the returned records. The tool’s interface served queries from a search index that was updated a few minutes after each change. A consent change made at 10:58 could appear in the index at 11:03 with its original time. If the 11:00 run had already returned a record changed at 10:59, the watermark stood at 10:59. The 10:58 change was never returned.

The newsletter went to loyalty members only. A key-set comparison over the full consent list found 2,870 records out of date out of about 4.6 million. Most changes were harmless, such as new consents not yet counted. About 600 were withdrawals. The team corrected the data the same day and informed the data protection officer. The officer decided with the governance office how to handle the affected customers.

The connector now uses a 30-minute overlap window and deduplicates by record key and version. A full comparison of consent keys runs every night, and any difference above zero raises an alert. Seven other interface connectors used the same watermark logic. Four had similar gaps, all in less sensitive data. The connector framework now forbids watermarks computed from results without an overlap.

> [!NOTE]
>
> ### Review Checklist — Ingestion
>
> - □ Every source is in an inventory with owner, method, freshness and classification.
> - □ Connectors follow one framework with common state, retries and monitoring.
> - □ Important databases use log-based capture or outbox events.
> - □ Capture readers have alerts on delay and retained log size.
> - □ Files arrive with immutable names, manifests and completeness markers.
> - □ Interface connectors use overlap windows and deduplicate by key and version.
> - □ Landing zones are immutable, restricted and organized by source and arrival date.
> - □ Records carry source, load identifier and arrival time.
> - □ Every load is idempotent and can be rerun for any period.
> - □ Completeness is reconciled against sources on a schedule.

*Developed as a case:* [The cent that came back](https://cesarcastrocuba.github.io/docforge-data-engineering/site/store-sales-pipeline/index.html).

<a id="sec_5_7"></a>

## 5.7 Chapter Review

<a id="sec_5_7_1"></a>

### 5.7.1 Key Takeaways

- Ingest so that every load can be repeated, traced and reconciled.
- Know each source’s kind, owner and failure modes.
- Log-based capture sees everything, including deletes, and needs operating care.
- Never set a watermark from results without an overlap.
- Keep landing zones dumb, immutable and protected.
- Idempotency is the first defense against duplicates; deduplication is the second.
- Silent gaps are found only by reconciliation.

<a id="sec_5_7_2"></a>

### 5.7.2 Review Questions

1.  Which details does a source inventory record, and why (<a href="#sec-sources-connectors">Section 5.1</a>)?
2.  Why can a stopped capture reader endanger the source database (<a href="#sec-cdc-in-practice">Section 5.2</a>)?
3.  How can incremental requests to an interface miss records (<a href="#sec-files-and-apis">Section 5.3</a>)?
4.  What rules distinguish the layers from landing to modeled data (<a href="#sec-landing-zones-raw">Section 5.4</a>)?
5.  Which two changes closed the gap in consent records (<a href="#sec-ingesting-two-hundred-sources">Section 5.6</a>)?

<a id="sec_5_8"></a>

## 5.8 Further Reading

<!-- library:further-reading ch05 -->

- Reis, J. and Housley, M. *Fundamentals of Data Engineering*. O’Reilly Media, 2022.
- Kleppmann, M. and Riccomini, C. *Designing Data-Intensive Applications*, 2nd ed. O’Reilly Media,
  2026. 
- Kreps, J. “The Log: What every software engineer should know about real-time data’s unifying abstraction”. LinkedIn Engineering, 2013.
- Das, S. et al. “All Aboard the Databus! LinkedIn’s Scalable Consistent Change Data Capture Platform”. *Proceedings of ACM SoCC*, 2012.
- Andreakis, A. and Papapanagiotou, I. “DBLog: A Watermark Based Change-Data-Capture Framework”. arXiv 2010.12597, 2020.
- Richardson, C. *Microservices Patterns*. Manning, 2019.
- Debezium project (Commonhaus Foundation). *Debezium Documentation*. debezium.io.
- Apache Software Foundation. *Kafka Connect*. kafka.apache.org.
- Airbyte. *Airbyte Documentation*. docs.airbyte.com.
- dltHub. *dlt Documentation*. dlthub.com/docs.
- Meltano. *Meltano Documentation and the Singer Specification*. docs.meltano.com.
- Fivetran. *Fivetran Documentation*. fivetran.com/docs.
- Amazon Web Services. *AWS Glue Developer Guide*. docs.aws.amazon.com.
- Microsoft. *Azure Data Factory Documentation*. learn.microsoft.com.
- Google Cloud. *Cloud Data Fusion Documentation*. cloud.google.com.
- Oracle. *Oracle GoldenGate Documentation*. docs.oracle.com.
- Qlik. *Qlik Replicate Documentation*. help.qlik.com.
- Amazon Web Services. *AWS Database Migration Service User Guide*. docs.aws.amazon.com.
- Google Cloud. *Datastream Documentation*. cloud.google.com.

<!-- /library -->

---

← [4. Data Modeling in Practice](ch04-data-modeling-in-practice.md) · [Contents](../../README.md) · [6. Transformation and ELT](ch06-transformation-and-elt.md) →
