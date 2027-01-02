← [9. Orchestration and Workflows](ch09-orchestration-and-workflows.md) · [Contents](../../README.md) · [11. Data Testing and Quality Engineering](ch11-data-testing-and-quality-engineering.md) →

<a id="sec-building-on-open-table-formats"></a>

# 10. Building on Open Table Formats

A folder of files is not a table. Two jobs writing to it at once can leave it half updated. A reader can see some of today’s files and none of yesterday’s corrections. Deleting one customer means rewriting files by hand, and nobody can say what the folder contained last Tuesday. Open table formats turned folders of columnar files into tables with transactions, history and evolving schemas, readable by many engines. They are the foundation of the retailer’s lakehouse. The *Enterprise Architecture Handbook* chose it, and the *Data Architecture Handbook*, [Chapter 13 (Lakehouse and Open Table Formats)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch13-lakehouse-open-table-formats.md#sec-lakehouse-open-table-formats), designs. This chapter is about building on them in code. It compares Iceberg, Delta Lake and Hudi from the inside, then covers compaction and maintenance, time travel and rollback, schema and partition evolution, and catalogs. The closing example moves six billion sales lines into open tables and shows how a cleanup job can delete a table’s own future.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Tables in object storage are written by more than one job or engine.
> - Readers occasionally see partial results of a write.
> - Updates and deletes in the lake require rewriting folders by hand.
> - Queries slow down over weeks without any change in data volume.
> - Engines disagree about which tables exist and what they contain.

> [!TIP]
>
> ### Key Takeaway
>
> An open table format is a protocol for changing files safely. Respect its rules. Commit through it and maintain it on a schedule. Keep history as long as recovery needs it, and let one catalog say where the current state is.

<a id="sec-iceberg-delta-hudi"></a>

## 10.1 Tables in Iceberg, Delta Lake and Hudi

Three open table formats dominate, with a fourth growing. They solve the same problem with different structures (<a href="#fig-10-1">Figure 10.1</a>).



<a id="fig-10-1"></a>

![An open table format: data files, metadata that lists them and a catalog that points to the current state](../../assets/diagrams/rendered/ch10-tableformat.png)

*Figure 10.1: An open table format: data files, metadata that lists them and a catalog that points to the current state*



<a id="sec_10_1_1"></a>

### 10.1.1 What a Table Format Adds

**Definition.** An open table format is a specification for metadata over data files in object storage. It turns them into a table with transactions, schema and history.

**Purpose.** It gives files in a lake the guarantees that databases give tables.

**What it includes.** The ACID guarantees (atomicity, consistency, isolation and durability) for each commit. Atomic commits: a write becomes visible completely or not at all. Snapshot isolation: readers see a consistent version while writers work. Schema and its evolution, tracked by column identifiers. Partitioning described in metadata, not inferred from folder names. Row-level updates and deletes. History of table versions for time travel. Statistics in metadata that let engines skip files without opening them. Several engines can read and write the same table, because the rules are written down.

**Why it is needed.** Without a table format, every engine guesses what a folder means. Concurrent writes corrupt tables, deletes require rewriting partitions and history depends on backups. With one, the lake behaves like a database while its data stays in open files. A platform built this way, with object storage, an open table format, a catalog and several engines over the same tables, is called a lakehouse.

<a id="sec_10_1_2"></a>

### 10.1.2 Apache Iceberg

**Definition.** Apache Iceberg is an open table format that tracks data files through a tree of metadata files, manifest lists and manifests.

**Purpose.** It was designed for very large tables, many engines and safe evolution.

**What it includes.** Each commit writes new metadata that points to a manifest list, which points to manifests, which list data files with statistics. The catalog stores a pointer to the current metadata file and swaps it atomically on commit. Hidden partitioning derives partition values from columns through transforms, such as day of a timestamp, so queries filter on the column and get pruning automatically. Partition specs can evolve without rewriting data. Row-level deletes use delete files or, in the third version of the specification, deletion vectors. A standard catalog interface over HTTP lets engines and catalogs from different vendors work together.

**Why it is needed.** Iceberg’s strength is its neutrality and its evolution rules. Many engines and cloud services support it natively. Its tree of metadata needs maintenance, because every commit adds files, as <a href="#sec-compaction-maintenance">Section 10.2</a> explains.

<a id="sec_10_1_3"></a>

### 10.1.3 Delta Lake

**Definition.** Delta Lake is an open table format that records changes in an ordered transaction log of JSON files with periodic checkpoints.

**Purpose.** It brought transactions and history to data lakes and grew with the Spark ecosystem.

**What it includes.** Each commit adds a numbered log entry that lists files added and removed. Checkpoints in Parquet summarize the log so readers need not replay it all. Writers use optimistic concurrency: they attempt a commit and retry if another writer committed first. Deletion vectors mark deleted rows without rewriting files. Clustering features reorganize data by chosen columns. Compatibility features can expose a Delta table’s metadata in Iceberg form as well, so that Iceberg readers can query it.

**Why it is needed.** Delta Lake is the default format in some major data platforms and has a large ecosystem. Teams on those platforms get many maintenance features built in. Interoperability with other engines has improved and should be tested for each engine used.

<a id="sec_10_1_4"></a>

### 10.1.4 Apache Hudi and Apache Paimon

**Definition.** Apache Hudi is a table format built for frequent upserts and incremental processing. Apache Paimon is designed for streaming writes with a log-structured layout.

**Purpose.** They serve workloads where record-level changes arrive continuously.

**What it includes.** Hudi offers two table types. Copy-on-write rewrites files on update and is fast to read. Merge-on-read writes changes to log files and merges them at read time or during compaction, which suits high update rates. A timeline records actions on the table. Indexes map record keys to files, which speeds upserts. Hudi also provides incremental queries that return only changed records. Paimon organizes data like a log-structured merge tree and integrates closely with stream engines.

**Why it is needed.** Change data capture into the lake and streaming upserts stress formats differently from batch appends. Hudi and Paimon were built for that pressure. For mainly batch workloads with many engines, other formats are more common choices.

<a id="tbl-10-1"></a>



Table 10.1: Iceberg, Delta Lake and Hudi compared

| Aspect | Iceberg | Delta Lake | Hudi |
|:---|:---|:---|:---|
| Metadata structure | Metadata files, manifest lists, manifests | Ordered JSON log with checkpoints | Timeline of actions, indexes |
| Partitioning | Hidden, evolvable specs | Columns, clustering features | Columns, with record-level indexes |
| Row-level changes | Delete files, deletion vectors | Deletion vectors, file rewrites | Copy-on-write or merge-on-read |
| Strength | Engine neutrality, evolution | Ecosystem of its platforms, built-in maintenance | Frequent upserts, incremental reads |
| Catalog | Catalogs, standard REST interface | Platform catalogs, file system | Metastore-compatible catalogs |



<a id="sec_10_1_5"></a>

### 10.1.5 Commits and Concurrency

**Definition.** A commit is the atomic step that makes a write part of the table. Concurrency control decides what happens when writers commit at the same time.

**Purpose.** Understanding commits explains conflicts, retries and the limits of parallel writing.

**What it includes.** Writers prepare data files, then try to commit new metadata. Optimistic concurrency checks whether another commit happened in between. If the changes do not conflict, such as appends to different partitions, the commit is retried on top of the new state. If they conflict, such as two updates of the same files, one writer fails. Isolation levels in some formats control how strict the checks are. Commit rates are limited by the catalog or storage, typically to a few commits per second per table.

**Why it is needed.** Two jobs that update the same table at the same time will conflict. Streaming writers that commit every few seconds and compaction jobs that rewrite the same files will collide. Designing who writes what, and when, avoids failed jobs and wasted work.

<a id="sec_10_1_6"></a>

### 10.1.6 Choosing a Format

**Definition.** Choosing a format means selecting the table format a platform standardizes on.

**Purpose.** It sets interoperability, features and maintenance for years.

**What it includes.** Criteria: support in every engine the platform uses, for reading and writing; the catalogs available; row-level change patterns; streaming write support; maintenance features; community and governance of the project. Most platforms standardize on one format for most tables and allow a second for special workloads. Conversion and metadata translation tools can bridge formats, but each bridge adds a component to operate.

**Why it is needed.** The format decision is easy to make and hard to undo. Testing it with real workloads, including concurrent writes, deletes and the slowest engine in the estate, is worth more than any comparison table.

**Example.** The retailer’s data used three approaches: plain Parquet folders, one format in the online division and another in the archive kept from the acquired chain’s reporting. The *Data Architecture Handbook*, <a href="ch13-building-data-products.md#sec-building-data-products">Chapter 13</a> (Lakehouse and Open Table Formats), describes the decision for one format and one catalog. On the engineering side, the team wrote a test suite of 40 scenarios, covering concurrent appends, merges, deletes, schema changes and reads from four engines. Two scenarios failed for one candidate format in one engine, which settled the choice.

> [!WARNING]
>
> ### Common Pitfall
>
> Writing around the format. A job that drops files into a table’s folder with a plain file writer bypasses the metadata. Readers ignore the files, or a later cleanup deletes them. Always write through the format’s libraries or engines.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the default table format of a platform.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Iceberg | Many engines and vendors, neutral catalog wanted | Broad interoperability; maintenance to schedule |
> | Delta Lake | Platform built around it, built-in features wanted | Strong ecosystem; check other engines |
> | Hudi or Paimon for specific tables | Heavy upserts or streaming writes | Fit for change-heavy data; a second format to run |

<a id="sec-compaction-maintenance"></a>

## 10.2 Compaction and Maintenance

Every commit adds files. Without maintenance, tables slow down and storage grows, even when data volume does not (<a href="#fig-10-2">Figure 10.2</a>).



<a id="fig-10-2"></a>

![Maintenance jobs that keep a table fast and small, with the retailer’s example](../../assets/diagrams/rendered/ch10-maintenance.png)

*Figure 10.2: Maintenance jobs that keep a table fast and small, with the retailer’s example*



<a id="sec_10_2_1"></a>

### 10.2.1 Why Tables Degrade

**Definition.** Table degradation is the gradual loss of read performance and growth of storage caused by many small commits and accumulated history.

**Purpose.** Understanding it explains why maintenance is not optional.

**What it includes.** Streaming and frequent batch writes create many small data files. Row-level deletes add delete files or vectors that readers must apply. Each commit adds metadata files. Old snapshots keep files alive that are no longer part of the current table. Readers then open more files, apply more deletes and read more metadata for the same data. A streaming table at the retailer once reached about 1.8 million small files, with queries about 20 times slower. The *Data Architecture Handbook*, <a href="ch13-building-data-products.md#sec-building-data-products">Chapter 13</a> (Lakehouse and Open Table Formats), describes it.

**Why it is needed.** A table that was fast at launch and slow three months later, with no growth in data, is degraded. The cure is maintenance, and the prevention is maintenance scheduled from the first day.

<a id="sec_10_2_2"></a>

### 10.2.2 Compaction

**Definition.** Compaction rewrites many small data files into fewer large ones and merges delete files into data files.

**Purpose.** It restores read performance and reduces the number of files readers open.

**What it includes.** Bin-packing compaction combines files up to a target size, such as 512 megabytes. Sort compaction also orders rows by chosen columns, improving skipping. Compaction of delete files applies deletes and removes the delete files. Compaction runs per partition, focused on partitions with many small files. It commits like any other write and can conflict with concurrent writers on the same partitions.

**Why it is needed.** Compaction is the single most effective maintenance task. Scheduled after heavy write periods and focused on recent partitions, it keeps tables fast at modest cost.

<a id="sec_10_2_3"></a>

### 10.2.3 Expiring Snapshots

**Definition.** Expiring snapshots removes old table versions from metadata, so that files referenced only by them can be deleted.

**Purpose.** It limits storage growth and metadata size while keeping enough history.

**What it includes.** A retention period for snapshots, such as seven or 35 days, with a minimum number kept. Files referenced only by expired snapshots become deletable. Time travel and rollback are possible only within the retention period. Retention is set per table from recovery needs, legal requirements and cost. Some formats separate the retention of the log from the retention of data files.

**Why it is needed.** Snapshot retention is a recovery decision disguised as a maintenance setting. Expiring too early removes the ability to roll back to the point that recovery promises. Expiring too late keeps deleted personal data in old files longer than policy allows.

<a id="sec_10_2_4"></a>

### 10.2.4 Removing Orphan Files

**Definition.** Removing orphan files deletes data and metadata files in a table’s location that no snapshot references.

**Purpose.** It cleans up files left by failed writes and other leftovers.

**What it includes.** Failed or killed jobs leave files that were never committed. Bugs and manual copies leave others. Orphan removal lists all files in the location and deletes those not referenced by any valid snapshot and older than a safety threshold. The threshold protects files of writes still in progress, which are not yet referenced. Defaults of several days exist for this reason.

``` yaml
# Maintenance policy for one table class, kept in code and reviewed
table_class: history
compaction:
  trigger: after_load
  target_file_size_mb: 512
snapshot_expiry:
  keep_days: 35          # 7 for tables with personal identifiers (Chapter 16)
orphan_removal:
  schedule: weekly
  older_than_hours: 72   # must exceed the longest write, backfills included
  guard: fail_if_below_longest_run_hours
```

**Why it is needed.** Orphan removal is the most dangerous maintenance task. With a threshold shorter than the longest running write, it deletes files that a running job is about to commit. The closing example of this chapter shows the result.

<a id="sec_10_2_5"></a>

### 10.2.5 Rewriting Metadata

**Definition.** Rewriting metadata reorganizes manifests, logs or checkpoints so that readers plan queries faster.

**Purpose.** It keeps query planning fast as tables accumulate commits.

**What it includes.** Manifest rewriting groups file entries by partition, which speeds pruning during planning. Log checkpoints summarize many log entries. Metadata cleanup removes old metadata files beyond a retention. Statistics refreshes help engines estimate sizes. These tasks are light and can run often.

**Why it is needed.** Planning time grows with metadata. Tables with tens of thousands of small manifests can take longer to plan than to read. Light metadata maintenance avoids this.

<a id="sec_10_2_6"></a>

### 10.2.6 Scheduling and Owning Maintenance

**Definition.** Scheduling and owning maintenance assigns each maintenance task a frequency, a window and an owner for every table.

**Purpose.** It makes maintenance reliable instead of occasional.

**What it includes.** Default policies per table class: streaming tables compacted hourly, batch tables daily or after loads, snapshots expired daily with a retention by class. Windows that avoid peak writes. Monitoring of file counts, average file size, snapshot count and planning time per table. Managed services and platforms that run maintenance automatically, whose settings must still be checked. One owner for the maintenance policy.

<a id="tbl-10-2"></a>



Table 10.2: Table maintenance tasks

| Task | Typical frequency | Main risk | Guardrail |
|:---|:---|:---|:---|
| Compaction | Hourly to daily, by write rate | Conflicts with writers | Run on cold partitions, retry |
| Snapshot expiry | Daily | Losing needed history | Retention by recovery promise |
| Orphan file removal | Weekly | Deleting in-flight files | Threshold of several days |
| Metadata rewrite | Daily | Little | Monitor planning time |
| Statistics refresh | After large loads | Stale estimates | Automate after loads |



**Why it is needed.** Maintenance that depends on someone remembering does not happen. Default policies, automated and monitored, keep thousands of tables healthy with little attention.

**Example.** The retailer’s 2,400 lakehouse tables were grouped into four maintenance classes. Streaming tables were compacted every hour, batch facts after each load, dimensions daily and archives monthly. A dashboard showed the ten tables with the most small files each morning. In the first quarter, median query planning time fell from 2.1 seconds to 0.4 seconds.

> [!WARNING]
>
> ### Common Pitfall
>
> Relying on defaults of managed maintenance. Platforms that maintain tables automatically use generic settings. A streaming table may need far more frequent compaction, and a regulated table a longer snapshot retention. Review the settings per class.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how table maintenance runs.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Managed by the platform automatically | Platform offers it, standard workloads | Little effort; generic settings |
> | Scheduled jobs by table class | Mixed workloads, several engines | Control; jobs to own and monitor |
> | Triggered by metrics, such as file counts | Very variable write patterns | Efficient; more logic to build |

<a id="sec-time-travel-rollback"></a>

## 10.3 Time Travel and Rollback

Table formats keep history as snapshots. Engineers use it to query the past, debug changes and undo bad writes (<a href="#fig-10-3">Figure 10.3</a>).



<a id="fig-10-3"></a>

![Snapshots let readers query the past and writers roll back, with the retailer’s example](../../assets/diagrams/rendered/ch10-timetravel.png)

*Figure 10.3: Snapshots let readers query the past and writers roll back, with the retailer’s example*



<a id="sec_10_3_1"></a>

### 10.3.1 Querying Past Versions

**Definition.** Time travel queries a table as it was at a past snapshot or timestamp.

**Purpose.** It answers what a table contained at a given moment.

**What it includes.** Queries with a snapshot identifier or timestamp read the files of that version. Use cases include reproducing a report as it was and comparing before and after a load. Others are debugging a change and training models on data as it was known. Time travel is limited by snapshot retention. It reflects transaction time, when data was written, not the business validity time that <a href="ch04-data-modeling-in-practice.md#sec-data-modeling-in-practice">Chapter 4</a> describes for bitemporal models.

**Why it is needed.** Before table formats, reproducing last week’s report meant restoring a backup. Now it is a clause in a query, within the retention period. Teams that know this resolve disputes in minutes.

<a id="sec_10_3_2"></a>

### 10.3.2 Rolling Back a Bad Write

**Definition.** Rollback sets a table’s current state back to an earlier snapshot.

**Purpose.** It undoes a bad write quickly without restoring backups.

**What it includes.** A rollback command makes an older snapshot current. Later snapshots remain in history until expired, so the rollback itself can be undone. Downstream tables built from the bad data must be rebuilt as well, which lineage helps find, as <a href="ch14-metadata-lineage-and-catalog-engineering.md#sec-metadata-lineage-catalog-engineering">Chapter 14</a> describes. Rollback restores data files and schema of the snapshot. It does not undo external effects, such as exports already sent.

**Why it is needed.** A merge with a wrong key can update every row. In a folder of files, that is a disaster. In a table format, it is a two-minute fix. Teams should practice rollback before they need it.

<a id="sec_10_3_3"></a>

### 10.3.3 Branches and Tags

**Definition.** Branches are named, independent lines of table history, and tags are named, retained snapshots.

**Purpose.** They allow isolated changes and long-lived reference points.

**What it includes.** A branch lets a job write and test changes without affecting readers of the main line, then publish them by fast-forwarding. Tags mark snapshots to keep beyond normal retention, such as a month-end close or the data used to train a model. Some catalogs offer branches across many tables at once, which allows multi-table changes to be tested and published together.

**Why it is needed.** Writing directly to production tables means readers see changes as they happen, including mistakes. Branches give data the workflow that code has had for years: change, check and then merge.

<a id="sec_10_3_4"></a>

### 10.3.4 Branches and Staged Commits for Publication

**Definition.** Branches and staged commits are the table-format features that let a write stay invisible until it is published, the mechanism behind write-audit-publish (<a href="ch11-data-testing-and-quality-engineering.md#sec_11_4_3">Section 11.4.3</a>).

**Purpose.** They make publication one atomic metadata change instead of a copy.

**What it includes.** The pipeline writes to a branch, a staging snapshot or a staging table. Quality tests run against it, as <a href="ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering">Chapter 11</a> describes. If they pass, the data is published by fast-forwarding the branch or swapping the snapshot. If they fail, the data stays unpublished, with an alert. Readers always see the last good state.

``` text
write-audit-publish, as steps of one orchestrated run:
1. create branch  audit_<run_id>  from main            (no data copied)
2. write the new interval to the branch               (readers still see main)
3. run checks on the branch: uniqueness, totals vs source, freshness
4a. all critical checks pass  -> fast-forward main to the branch in one commit
4b. a critical check fails    -> keep main, drop or keep the branch for diagnosis, page the owner
```

**Why it is needed.** Tests that run after publishing find problems after consumers have read them. Write-audit-publish moves the tests before the publication. It turns the circuit breakers of Chapter 11 into a property of the table.

<a id="sec_10_3_5"></a>

### 10.3.5 Change Feeds and Incremental Reads

**Definition.** A change feed returns the rows inserted, updated or deleted between two snapshots of a table.

**Purpose.** It lets downstream pipelines process only what changed.

**What it includes.** Formats and platforms offer incremental reads of appended files, or full change feeds with before and after images of rows. Downstream incremental models consume them instead of comparing whole tables. Change feeds depend on retained snapshots: a consumer that falls behind retention must fall back to a full read.

**Why it is needed.** Incremental processing that rescans whole tables wastes compute. Change feeds give exact deltas, as change data capture does for databases.

<a id="sec_10_3_6"></a>

### 10.3.6 Reproducibility for Machine Learning and Audit

**Definition.** Reproducibility means being able to recreate exactly the data used for a past result.

**Purpose.** It supports audits, model training records and investigations.

**What it includes.** Record the snapshot identifiers or tags of every table used for a model’s training or a regulatory report. Keep those snapshots with tags beyond normal retention, within the limits of deletion obligations. <a href="ch20-data-pipelines-for-machine-learning.md#sec-data-pipelines-machine-learning">Chapter 20</a> applies this to training data versions. Where personal data must be deleted, reproducibility yields to deletion, and the record states what can no longer be reproduced.

**Why it is needed.** An auditor asks which data produced a figure in last year’s report. A tag and a snapshot identifier answer precisely. Without them, the team reconstructs and hopes.

**Example.** A merge into the retailer’s product table matched on a variant code that the source had started to reuse for new variants. It updated 180,000 rows of old variants with the new variants’ values. The data quality test on the next model failed 20 minutes later. The on-call engineer rolled the product table back to the previous snapshot, fixed the key and reran the merge. Downstream models rebuilt automatically. The incident lasted 50 minutes, and no report was affected.

> [!WARNING]
>
> ### Common Pitfall
>
> Time travel as a backup. Snapshots live in the same storage, under the same permissions, as the table. A deleted bucket, a compromised account or an over-eager expiry removes them with the table. Backups belong elsewhere, as <a href="ch18-backup-restore-and-recovery-drills.md#sec-backup-restore-recovery-drills">Chapter 18</a> describes.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how new data reaches readers.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Direct writes to the main table | Low risk, simple tables | Simple; readers may see bad data briefly |
> | Write-audit-publish with branches or staging | Critical tables, many readers | Readers see only checked data; more steps |
> | Staging tables and swaps | Engines without branch support | Works everywhere; more tables to manage |

<a id="sec-schema-partition-evolution"></a>

## 10.4 Schema and Partition Evolution

Tables change over their lives. Table formats let schemas and partitioning evolve without rewriting data (<a href="#fig-10-4">Figure 10.4</a>).



<a id="fig-10-4"></a>

![Schema and partition changes recorded in metadata, without rewriting files, with the retailer’s example](../../assets/diagrams/rendered/ch10-evolution.png)

*Figure 10.4: Schema and partition changes recorded in metadata, without rewriting files, with the retailer’s example*



<a id="sec_10_4_1"></a>

### 10.4.1 Column Identifiers

**Definition.** Column identifiers are stable numbers that a table format assigns to columns, independent of their names and positions.

**Purpose.** They make renames and reordering safe.

**What it includes.** Each column has an identifier stored in metadata and in the data files. Readers match columns by identifier, not by name or position. A rename changes only the metadata. Dropping and re-adding a column with the same name creates a new identifier, so old values do not reappear. Formats without identifiers match by name, which makes renames break old files.

**Why it is needed.** In folders of plain files, renaming a column breaks old files. They show nulls under the new name and values under the old. Identifiers remove the problem.

<a id="sec_10_4_2"></a>

### 10.4.2 Safe and Unsafe Schema Changes

**Definition.** Safe schema changes keep existing data readable and existing readers working, and unsafe ones do not.

**Purpose.** Classifying changes decides which need coordination.

**What it includes.** Adding an optional column is safe. Renaming is safe in formats with identifiers, but breaks readers that use the old name. Widening a type, such as integer to long, is usually safe. Narrowing a type, changing a type’s meaning or making an optional column required is unsafe. Dropping a column is safe for the table and unsafe for its readers.

<a id="tbl-10-3"></a>



Table 10.3: Safe and unsafe schema changes in open tables

| Change | Safe for the table | Safe for readers | Note |
|:---|:---|:---|:---|
| Add optional column | Yes | Yes | Readers ignore unknown columns |
| Rename column | Yes, with identifiers | No, if readers use names | Version views or announce |
| Widen type | Usually | Usually | Check every engine |
| Narrow or change type | No | No | New column, migrate |
| Drop column | Yes | No | Expand and contract |



**Why it is needed.** The table format makes many changes possible. The readers decide whether they are harmless. Contracts, described in <a href="ch12-data-contracts-in-code.md#sec-data-contracts-in-code">Chapter 12</a>, extend the classification to consumers.

<a id="sec_10_4_3"></a>

### 10.4.3 Schema Enforcement and Merging

**Definition.** Schema enforcement rejects writes that do not match the table schema, and schema merging lets writes add new columns automatically.

**Purpose.** They balance protection against flexibility.

**What it includes.** Enforcement stops a job from writing a column with the wrong type or an unexpected name. Merging, enabled per write, adds new columns from the incoming data to the table. Automatic merging is convenient for raw tables and dangerous for curated ones, where a typo becomes a new column forever. Curated tables evolve through reviewed changes.

**Why it is needed.** Automatic schema merging on a curated table turns every upstream mistake into a permanent column. Enforcement turns the mistake into a failed write that someone fixes.

<a id="sec_10_4_4"></a>

### 10.4.4 Partition Evolution

**Definition.** Partition evolution changes how a table partitions new data without rewriting existing data.

**Purpose.** It adapts tables to growing volume or changing queries.

**What it includes.** A table partitioned by month can switch to daily partitions as volume grows. Old data keeps its monthly layout, new data uses daily, and queries span both because the format knows both specs. Formats with hidden partitioning apply this transparently. Others require rewriting data or creating a new table. Rewriting old data into the new layout is optional, done later if queries need it.

**Why it is needed.** Partitioning chosen at launch is often wrong a year later. Without evolution, fixing it means rewriting the whole table, which is often postponed for years while queries suffer.

<a id="sec_10_4_5"></a>

### 10.4.5 Clustering and Sort Orders

**Definition.** Clustering and sort orders arrange data within partitions so that related rows share files.

**Purpose.** They improve skipping beyond what partitions alone provide.

**What it includes.** Sort orders declared in table metadata, applied by writers and compaction. Clustering by several columns using space-filling curves or format-specific features. Incremental clustering that reorganizes only new or changed data. Choosing columns from the filters of the most frequent queries.

**Why it is needed.** Partitioning by date and clustering by store and product often gives the best of both. Clustering without partitioning suits tables filtered in many different ways.

<a id="sec_10_4_6"></a>

### 10.4.6 Evolving Tables in Code

**Definition.** Evolving tables in code means applying schema and partition changes through versioned migrations, like database schemas.

**Purpose.** It makes table changes reviewable, repeatable and consistent across environments.

**What it includes.** Migration scripts or declarative table definitions in the repository. Changes applied by the pipeline or a deployment step, not by hand in a notebook. Tests in continuous integration that apply the change to a copy and run readers against it. Records of which version of the table definition each environment has.

**Why it is needed.** Tables changed by hand in production drift from their definitions in code. The next deployment then fails or, worse, reverts the change. Versioned table changes, as <a href="ch03-working-with-databases-from-code.md#sec-working-with-databases-from-code">Chapter 3</a> describes for databases, prevent drift.

**Example.** The retailer’s clickstream table was partitioned by month at launch, with about 40 million events a month. Two years later it received 900 million a month, and daily queries read a whole month. The partition spec was evolved to daily partitions in one metadata change. Queries on recent data became 25 times faster at once. The old monthly partitions were left as they were, because few queries read them.

> [!WARNING]
>
> ### Common Pitfall
>
> Automatic schema merging on curated tables. A typo in an upstream column name becomes a new, permanent column in a table that many people read. Enable merging only on raw tables, and evolve curated tables through reviewed changes.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how curated tables evolve.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Reviewed migrations in code | Curated tables with consumers | Controlled; slower changes |
> | Automatic schema merging | Raw tables, exploratory data | Fast; accidental columns |
> | New table version with a view over both | Breaking changes, many readers | Smooth transition; two tables for a time |

<a id="sec-table-catalog-integration"></a>

## 10.5 Catalog Integration

A catalog says which tables exist and where their current state is. Engines and people find tables through it (<a href="#fig-10-5">Figure 10.5</a>).



<a id="fig-10-5"></a>

![One catalog shared by engines, with access control and discovery](../../assets/diagrams/rendered/ch10-catalog.png)

*Figure 10.5: One catalog shared by engines, with access control and discovery*



<a id="sec_10_5_1"></a>

### 10.5.1 What a Table Catalog Does

**Definition.** A table catalog maps table names to their current metadata and coordinates commits.

**Purpose.** It lets every engine find the same tables and agree on their current state.

**What it includes.** Namespaces and table names. A pointer to each table’s current metadata, updated atomically on commit. Locks or compare-and-swap operations that prevent conflicting commits. Often also access control, credentials for storage and audit records. Business catalogs for discovery, described in <a href="ch14-metadata-lineage-and-catalog-engineering.md#sec-metadata-lineage-catalog-engineering">Chapter 14</a>, build on table catalogs but serve people rather than engines.

**Why it is needed.** Without a shared catalog, each engine keeps its own list of tables. One engine sees a new table and another does not. Commits by different engines can overwrite each other. One catalog is the condition for many engines on one lake.

<a id="sec_10_5_2"></a>

### 10.5.2 Catalog Interfaces

**Definition.** A catalog interface is the protocol through which engines talk to a catalog.

**Purpose.** Standard interfaces let engines and catalogs from different vendors work together.

**What it includes.** An open interface over HTTP specified with the Iceberg project lets any compliant engine use any compliant catalog. Older metastore interfaces from the Hadoop era remain widely supported. Platform catalogs offer their own interfaces and, increasingly, the open one as well. Catalogs that vend short-lived storage credentials let engines read files without holding long-lived keys.

**Why it is needed.** A catalog with a proprietary interface ties every engine to its vendor. The open interface has made catalogs replaceable, which strengthens the case for open formats.

<a id="sec_10_5_3"></a>

### 10.5.3 Access Control through the Catalog

**Definition.** Access control through the catalog grants permissions on tables, columns and rows in one place for all engines.

**Purpose.** It replaces scattered storage permissions with consistent table-level rules.

**What it includes.** Grants on catalogs, namespaces, tables and views. Column masks and row filters, where the catalog and engines support them. Credential vending, so that engines receive only the storage access needed for an authorized query. Audit of access per table. The retailer reduced readers of clear customer data from about 410 to 38 this way. The *Data Architecture Handbook*, [Chapter 16 (Data Security Architecture)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch16-data-security-architecture.md#sec-data-security-architecture), describes it.

**Why it is needed.** Permissions on storage folders are coarse and engine-agnostic: whoever can read the folder can read every column. Catalog-level control is finer and consistent across engines, if every engine goes through the catalog.

<a id="sec_10_5_4"></a>

### 10.5.4 Registering and Discovering Tables

**Definition.** Registering tables makes them known to the catalog, and discovery lets people and tools find them.

**Purpose.** It keeps the inventory of tables complete and searchable.

**What it includes.** Tables created through the catalog are registered automatically. Existing files can be registered as tables. Descriptions, owners and tags are added from code, as <a href="ch06-transformation-and-elt.md#sec-transformation-and-elt">Chapter 6</a> describes, and flow to business catalogs and lineage tools. Tables without owners or descriptions are flagged.

**Why it is needed.** A lake where tables are created outside the catalog becomes a swamp of folders nobody can explain. Registration at creation, with ownership, keeps the inventory honest.

<a id="sec_10_5_5"></a>

### 10.5.5 Multi-Table Transactions and Catalog Versioning

**Definition.** Multi-table transactions commit changes to several tables atomically, and catalog versioning keeps history of the catalog as a whole.

**Purpose.** They make related tables change together.

**What it includes.** Some catalogs support transactions across tables or commit histories for the whole catalog, with branches and tags across tables. Uses include publishing a set of related facts and dimensions at once, or testing a change across many tables before release. Support varies between catalogs and engines.

**Why it is needed.** Publishing a fact and its dimension in two commits lets readers see a fact whose dimension row does not exist yet. Multi-table commits close that window where they are available. Elsewhere, write-audit-publish per table and ordered publication reduce it.

<a id="sec_10_5_6"></a>

### 10.5.6 Choosing a Catalog

**Definition.** Choosing a catalog means selecting the service that will hold the inventory and current state of every table.

**Purpose.** It decides interoperability, access control and operations for the whole lakehouse.

**What it includes.** Criteria: support for the chosen format and the open interface; support in every engine used; access control features; credential vending; availability and backup; multi-region needs; managed or self-hosted. Backups of the catalog are essential, because without its pointers, tables are hard to reconstruct.

**Why it is needed.** The catalog becomes a single point of control for the lakehouse. A weak choice limits engines and security for years. A strong one makes engines interchangeable.

<a id="tbl-10-4"></a>



Table 10.4: Market examples of table catalogs (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Open-source catalogs | <span data-product="apache-polaris">Apache Polaris</span>, <span data-product="project-nessie">Project Nessie</span>, <span data-product="unity-catalog">Unity Catalog</span> (open source) | Run in house; Polaris and Nessie implement the Iceberg REST interface; Nessie versions the whole catalog |
| Catalogs of cloud providers | <span data-product="amazon-s3-tables">Amazon S3 Tables</span>, <span data-product="aws-glue">AWS Glue</span> Data Catalog, <span data-product="google-biglake">Google BigLake metastore</span> | Native to one cloud’s storage and identities; S3 Tables manages Iceberg tables and their maintenance |
| Catalogs of data platforms | Databricks Unity Catalog, <span data-product="snowflake">Snowflake</span> Open Catalog | Governance, lineage and access across the platform; open interfaces for other engines |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer’s three divisions had three catalogs: an old Hadoop metastore, a cloud catalog and a platform catalog. The *Data Architecture Handbook*, [Chapter 13 (Lakehouse and Open Table Formats)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch13-lakehouse-open-table-formats.md#sec-lakehouse-open-table-formats), records the choice of one. The engineering work took four months: tables were registered in the chosen catalog, engines pointed at it one by one and the old catalogs made read-only. Two engines could only use the old metastore interface, and a compatibility layer was kept for them for six months.

> [!WARNING]
>
> ### Common Pitfall
>
> Catalog without backup. Teams back up data files and forget the catalog. If its database is lost, tables exist as files with no pointer to their current state. Back up the catalog like the most important database of the platform.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where table permissions are enforced.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | In the catalog, for all engines | Engines support catalog-based access | Consistent, fine-grained; every engine must comply |
> | In storage permissions | Simple estate, few readers | Coarse; any reader of a folder reads everything |
> | In each engine separately | Engines cannot use a shared catalog | Fragmented; rules drift between engines |

<a id="sec-moving-sales-history-to-open-tables"></a>

## 10.6 Worked Example — Moving Sales History to Open Tables

**Context and constraints.** After <a href="ch02-data-formats-serialization.md#sec-data-formats-serialization">Chapter 2</a>’s work, the retailer’s sales history was 0.35 terabytes of compressed Parquet in date folders. It held about six billion store sales lines over seven years. It was read by four engines and written by a nightly job and a late-data job. Twice in a year, readers had seen half-written days. Deleting a customer’s loyalty identifier, as erasure requests required, meant rewriting folders by hand. The task was to move sales history into the platform’s chosen open table format, with no disruption to readers.

**Alternatives considered.** Three migration paths were considered.

<a id="tbl-10-5"></a>



Table 10.5: Options considered for moving the sales history

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Register existing files in place as a table | No rewrite, fast | Rejected: old files lacked consistent types and sort order |
| Rewrite all history into a new table in one run | Clean layout | Rejected: one long run that blocks loads, one risky cutover |
| Rewrite month by month into a new table, readers switched by view | Gradual, verifiable | Chosen |



**Outcome.** History was rewritten in 84 monthly steps over three weekends, each compared with the source by counts and sums. Readers used a view that pointed first to the folders, then to the new table.

<a id="tbl-10-6"></a>



Table 10.6: Sales history in folders of files and in an open table

| Measure | Folders of files | Open table |
|:---|:---|:---|
| Half-written days seen by readers per year | 2 | 0 |
| Time to apply erasure of one loyalty identifier | ~2 days by hand | ~10 minutes logically; files purged within ~7 days |
| Rollback of a bad load | Restore from backup | Minutes, by snapshot |
| Typical store-month query | 40 s | 22 s, with clustering |
| Engines reading the table | 4 | 4, through one catalog |





<a id="fig-10-6"></a>

![Sales history moved into an open table, and orphan removal that deleted a running backfill’s files](../../assets/diagrams/rendered/ch10-retailer-open-tables.png)

*Figure 10.6: Sales history moved into an open table, and orphan removal that deleted a running backfill’s files*



**Costs and measures.** The migration took about 30 engineer-days and about 9 hours of cluster time in total. Maintenance policies were set for the table: compaction after each nightly load, snapshot expiry at seven days and orphan removal weekly with a three-day threshold. Seven days apply because the table holds loyalty identifiers (<a href="ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">Chapter 16</a>); table backups cover 35 days (<a href="ch18-backup-restore-and-recovery-drills.md#sec-backup-restore-recovery-drills">Chapter 18</a>; <a href="#fig-10-6">Figure 10.6</a>).

**Failure scenario.** Four months later, a cost report showed that orphan files in the lakehouse occupied about 18 terabytes. An engineer reviewing the report noticed that orphan removal ran weekly with a threshold of three days. They changed the platform default to run daily with a threshold of one hour, to free storage faster. The platform’s own guard rejected thresholds under a day, so they also turned that check off. The change passed review, because the setting looked like a simple cost optimization.

Two weeks later, a backfill rewrote eleven months of sales history after a correction in returns logic. The job ran for about three hours. It wrote new data files throughout, and committed them at the end. One hour and ten minutes into the job, the daily orphan removal ran. It listed the table’s location, found hundreds of files not referenced by any snapshot and older than one hour, and deleted them. They were the backfill’s own output.

At the end, the backfill committed a snapshot that referenced files that no longer existed. The commit succeeded, because the format does not check file existence at commit. Readers began failing with “file not found” errors on any query touching those eleven months. Store reports failed at 06:00. The on-call engineer rolled the table back to the snapshot before the backfill and re-ran the one nightly load committed after it. Within 40 minutes, reports recovered. The backfill was rerun the next night.

The orphan threshold went back to three days. The platform’s maintenance code now refuses any threshold shorter than the longest job’s maximum runtime plus a day. The setting moved from a free parameter into a reviewed policy with a comment explaining why. A test of maintenance now starts a long write and runs orphan removal during it. The 18 terabytes were mostly files from failed jobs older than a month, and a monthly cleanup with a long threshold removed them safely.

> [!NOTE]
>
> ### Review Checklist — Building on Open Table Formats
>
> - □ Every table is written only through its table format’s libraries or engines.
> - □ One table format is the default; exceptions are documented.
> - □ Concurrent writers to a table are designed not to conflict.
> - □ Compaction, snapshot expiry, orphan removal and metadata rewrites run on schedules by table class.
> - □ Snapshot retention matches the recovery promise and the deletion policy.
> - □ Orphan removal thresholds exceed the longest running write.
> - □ Critical tables use write-audit-publish.
> - □ Rollback has been practiced on a test table.
> - □ Curated tables evolve through reviewed changes; automatic merging only on raw tables.
> - □ One catalog serves all engines, enforces access and is backed up.

<a id="sec_10_7"></a>

## 10.7 Chapter Review

<a id="sec_10_7_1"></a>

### 10.7.1 Key Takeaways

- A table format is a protocol for changing files safely; never write around it.
- Tables degrade with every commit unless maintenance runs on a schedule.
- Snapshot retention is a recovery decision, not a storage setting.
- Orphan removal must never be faster than the slowest write.
- Time travel is not a backup.
- Write, audit, then publish.
- One catalog makes many engines work on one lake.

<a id="sec_10_7_2"></a>

### 10.7.2 Review Questions

1.  What guarantees does an open table format add to files in object storage (<a href="#sec-iceberg-delta-hudi">Section 10.1</a>)?
2.  Why do tables degrade without maintenance (<a href="#sec-compaction-maintenance">Section 10.2</a>)?
3.  How does write-audit-publish protect readers (<a href="#sec-time-travel-rollback">Section 10.3</a>)?
4.  Which schema changes are safe for the table but unsafe for readers (<a href="#sec-schema-partition-evolution">Section 10.4</a>)?
5.  Why did the backfill commit a snapshot with missing files (<a href="#sec-moving-sales-history-to-open-tables">Section 10.6</a>)?

<a id="sec_10_8"></a>

## 10.8 Further Reading

<!-- library:further-reading ch10 -->

- Armbrust, M. et al. “Delta Lake: High-Performance ACID Table Storage over Cloud Object Stores”. *Proceedings of the VLDB Endowment* 13(12), 2020.
- Armbrust, M., Ghodsi, A., Xin, R. and Zaharia, M. “Lakehouse: A New Generation of Open Platforms that Unify Data Warehousing and Advanced Analytics”. *CIDR*, 2021.
- Shiran, T., Hughes, J. and Merced, A. *Apache Iceberg: The Definitive Guide*. O’Reilly, 2024.
- Lee, D., Wentling, T., Haines, S. and Babu, P. *Delta Lake: The Definitive Guide*. O’Reilly, 2024.
- Apache Iceberg. Table Spec and REST Catalog Specification. iceberg.apache.org.
- Apache Software Foundation. *Apache Iceberg REST Catalog API Specification*. iceberg.apache.org.
- Delta Lake Project. *Delta Transaction Log Protocol*. github.com/delta-io/delta.
- Apache Software Foundation. *Apache Hudi Documentation*. hudi.apache.org.
- Apache Software Foundation. *Apache Paimon Documentation*. paimon.apache.org.
- Apache Software Foundation. *Apache Polaris Documentation*. polaris.apache.org.
- Project Nessie. *Nessie Documentation*. projectnessie.org.
- Unity Catalog. *Unity Catalog Documentation*. LF AI & Data Foundation.
- Amazon Web Services. *AWS Glue Data Catalog*. docs.aws.amazon.com.
- Amazon Web Services. *Amazon S3 Tables*. docs.aws.amazon.com.
- Google Cloud. *BigLake Metastore*. cloud.google.com.
- Databricks. *Unity Catalog*. docs.databricks.com.
- Snowflake. *Snowflake Open Catalog*. docs.snowflake.com.

<!-- /library -->

---

← [9. Orchestration and Workflows](ch09-orchestration-and-workflows.md) · [Contents](../../README.md) · [11. Data Testing and Quality Engineering](ch11-data-testing-and-quality-engineering.md) →
