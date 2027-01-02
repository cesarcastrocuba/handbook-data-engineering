← [17. Encryption and Secrets in Data Code](ch17-encryption-and-secrets-in-data-code.md) · [Contents](../../README.md) · [19. DataOps: Delivery, Observability and Cost](ch19-dataops-delivery-observability-and-cost.md) →

<a id="sec-backup-restore-recovery-drills"></a>

# 18. Backup, Restore and Recovery Drills

Every team says it has backups. Fewer can say how long a restore takes, which point in time it reaches and what the pipelines do when the restored system rejoins them. Backups are not the goal. Restores are. A backup that has never been restored is a hope with a storage bill. The *Data Governance Handbook*, <a href="ch17-encryption-and-secrets-in-data-code.md#sec-encryption-secrets-data-code">Chapter 17</a> (Backup, Recovery and Continuity Policy), sets recovery objectives per data set: how much data may be lost and how long recovery may take. The *Data Architecture Handbook*, [Chapter 18 (Backup, Restore and Disaster Recovery)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery), designs the stores, replicas and vaults that make those objectives possible. The *Security Architecture Handbook* ([Chapter 21](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-cyber-resilience-architecture)) describes cyber resilience and the retailer’s recovery vault. This chapter treats the work of data engineers: backing up databases and lakes in code, recovering to a point in time, running restore drills and bringing pipelines back after an incident. It closes with the retailer’s quarterly restore drill and the two tables that could not go back far enough.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Nobody has restored a production database in the last year.
> - Recovery objectives exist on paper but have never been measured.
> - Lakehouse tables rely on snapshots whose retention nobody chose.
> - A ransomware scenario is part of your risk register.
> - Pipelines would replay, duplicate or lose data after a restore, and nobody knows which.

> [!TIP]
>
> ### Key Takeaway
>
> A backup proves nothing until it has been restored. Measure every restore against its objective, and rehearse what pipelines do when a restored system comes back.

<a id="sec-backing-up-databases"></a>

## 18.1 Backing Up Databases

Databases change constantly and hold the records that matter most. Their backups need to be consistent, frequent and restorable to a chosen moment (<a href="#fig-18-1">Figure 18.1</a>).



<a id="fig-18-1"></a>

![Full, incremental and log backups combine to restore a database to a point in time](../../assets/diagrams/rendered/ch18-db-backup.png)

*Figure 18.1: Full, incremental and log backups combine to restore a database to a point in time*



<a id="sec_18_1_1"></a>

### 18.1.1 Logical and Physical Backups

**Definition.** A logical backup exports database objects and data as statements or portable files; a physical backup copies the database’s storage files.

**Purpose.** The two serve different restore needs and scales.

**What it includes.** Logical backups with export tools produce portable output that can be restored to another version or engine. Single tables can be restored too. They are slow for large databases. Physical backups copy data files and logs, often with the database running. They restore quickly and support point-in-time recovery, but only to compatible versions. Most production databases need physical backups, with logical exports as a complement for portability and single-object restores.

**Why it is needed.** A logical export of a 2.3-terabyte order database can take many hours to restore. A physical backup with logs restores in a fraction of the time. Knowing which kind exists for each database decides what a restore can achieve.

<a id="sec_18_1_2"></a>

### 18.1.2 Full, Incremental and Log Backups

**Definition.** Full, incremental and log backups are the three layers from which a database can be rebuilt: a complete copy, the changes since a previous copy and the continuous record of transactions.

**Purpose.** Together they balance backup cost, restore time and the amount of data that can be lost.

**What it includes.** Full backups weekly or daily, depending on size. Incremental or differential backups between fulls. Continuous archiving of transaction logs, such as write-ahead logs, every few minutes or continuously. Restore by applying the full, then increments, then logs up to the chosen moment. Retention of each layer matched to recovery needs and governance rules.

**Why it is needed.** Logs decide how much data can be lost. With logs shipped every five minutes, the worst loss is five minutes. With daily backups alone, it is a day of orders. The difference is a configuration choice that is easy to get wrong.

<a id="sec_18_1_3"></a>

### 18.1.3 Managed Database Backups

**Definition.** Managed database backups are backups taken automatically by a cloud database service, with retention and point-in-time recovery offered as features.

**Purpose.** They give strong defaults with little effort.

**What it includes.** Automatic daily snapshots and continuous log retention for a configurable period, often up to 35 days. Point-in-time restore to a new instance. Cross-region copies as an option. Limits: retention ceilings, restores always to a new instance, deletion of backups when an instance is deleted unless configured otherwise. Settings defined in infrastructure code and checked in continuous integration.

**Why it is needed.** Managed backups remove much toil. They also hide choices that matter. A database deleted by mistake may take its automated backups with it. Teams must read the defaults and set what the defaults do not.

<a id="sec_18_1_4"></a>

### 18.1.4 Consistency across Databases

**Definition.** Consistency across databases is the ability to restore several databases to the same moment, so that references between them still match.

**Purpose.** It prevents restored systems from disagreeing about the same business events.

**What it includes.** Point-in-time recovery of each database to a common timestamp. Clock alignment between systems. Business keys and timestamps that allow reconciliation after restore. Recognition that systems linked by events or interfaces will never be perfectly aligned, and procedures to reconcile them. The order database and the payment records, for example, are reconciled by payment references after a restore.

**Why it is needed.** Restoring the order database to 10:00 and the stock database to 10:20 produces orders without reservations and reservations without orders. Restoring to a common moment, then reconciling the remainder, keeps the business consistent.

<a id="sec_18_1_5"></a>

### 18.1.5 Copies, Distance and Immutability

**Definition.** Copies, distance and immutability are the properties that keep backups usable when the primary environment is lost or attacked.

**Purpose.** They ensure that one incident cannot destroy both the data and its backups.

**What it includes.** Several copies, on different storage, with at least one in another region or account. Immutable copies under write-once retention, such as object lock in compliance mode. A copy in an isolated recovery organization with separate identities, the recovery vault of the *Security Architecture Handbook*. Keys for encrypted backups escrowed in the same isolated place, as Chapter 17 describes. Rules often summarized as three copies, two media, one off-site, one immutable.

**Why it is needed.** Ransomware operators look for backups first. Backups reachable with the same administrator credentials as production are deleted or encrypted with it. An immutable copy in a separate organization is the copy that survives.

<a id="sec_18_1_6"></a>

### 18.1.6 Backing Up Configuration and Code

**Definition.** Backing up configuration and code means keeping, outside the primary environment, everything needed to rebuild the systems that the data lives in.

**Purpose.** It ensures that restored data has somewhere to go.

**What it includes.** Infrastructure as code and deployment pipelines in repositories, mirrored to a second location. Database schemas, users, roles and parameters. Secrets and keys recoverable through escrow. Container images and packages in a registry with a copy. Documentation of manual steps that code does not cover. A restore drill includes rebuilding at least one system from these sources.

**Why it is needed.** A database backup without the schema migrations, users and parameters restores into nothing. Teams discover this when the primary environment is gone. Treating configuration as data to back up closes that gap.

<a id="tbl-18-1"></a>



Table 18.1: Market examples of backup tools and services (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Native and open-source database tools | <span data-product="barman">Barman</span>, <span data-product="pgbackrest">pgBackRest</span>, <span data-product="percona-xtrabackup">Percona XtraBackup</span>, <span data-product="oracle-rman">RMAN</span> (Oracle) | Engine-specific, fine control of logs and restores; operation is yours |
| Backup services of cloud providers | <span data-product="aws-backup">AWS Backup</span>, <span data-product="azure-backup">Azure Backup</span>, <span data-product="google-backup-and-dr">Google Cloud Backup and DR</span> | Policies across services in that cloud; immutability options; limited beyond it |
| Enterprise backup platforms | <span data-product="cohesity">Cohesity</span>, <span data-product="commvault">Commvault</span>, <span data-product="rubrik">Rubrik</span>, <span data-product="veeam">Veeam</span> | Many sources and clouds, immutable copies, ransomware features; license and agents |



Examples, not recommendations; check the provider’s current documentation.

<a id="tbl-18-2"></a>



Table 18.2: Backup layers of a database

| Backup layer | Typical frequency | Restores | Limits loss to |
|:---|:---|:---|:---|
| Full physical backup | Weekly or daily | Whole database | Time since backup |
| Incremental | Daily | With full | Time since increment |
| Transaction logs | Minutes or continuous | With full, to a moment | Minutes |
| Logical export | Weekly | Single objects, other versions | Time since export |
| Vault copy | Daily | After a major attack | One day |



**Example.** The retailer’s order database had daily physical backups and log archiving every five minutes, as configured by its team. A check of all 310 database instances found a different picture elsewhere. Forty-one had no log archiving, so their best recovery point was the previous night. Nine had backups in the same account and region only. Three development databases held production copies with no backups at all. The platform team added backup settings to the database module used in infrastructure code. A nightly check now compares each instance with its required objectives.

> [!WARNING]
>
> ### Common Pitfall
>
> Backups in the same account as production. An administrator credential that can delete the database can usually delete its backups. Keep at least one immutable copy in a separate account or organization.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how a database is backed up.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Managed service backups with cross-region copies | Cloud databases, standard needs | Little effort; check retention and deletion behavior |
> | Native tools with logs and vault copies | Self-managed or very large databases | Full control; team operates the tools |
> | Enterprise backup platform | Many engines and clouds, central team | One policy everywhere; licenses and agents |

<a id="sec-backing-up-lakes"></a>

## 18.2 Backing Up Lakes and Object Stores

Lakehouses hold huge volumes in object storage and keep history in table snapshots. Neither is a backup on its own (<a href="#fig-18-2">Figure 18.2</a>).



<a id="fig-18-2"></a>

![Protection layers for lakehouse tables in object storage, with the retailer’s example](../../assets/diagrams/rendered/ch18-lake-backup.png)

*Figure 18.2: Protection layers for lakehouse tables in object storage, with the retailer’s example*



<a id="sec_18_2_1"></a>

### 18.2.1 Why Snapshots Are Not Backups

**Definition.** A table snapshot is a version of an open table kept by the table format; a backup is an independent copy kept for recovery.

**Purpose.** The distinction prevents teams from relying on history that can vanish with the table.

**What it includes.** Snapshots let readers go back in time, as <a href="ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">Chapter 10</a> describes. They share files with the current table and live in the same storage. Snapshot expiry, set for cost and privacy, removes old versions. Deleting the table or the bucket removes all snapshots. A backup survives these events because it is stored elsewhere, often with its own retention and immutability.

**Why it is needed.** Time travel is convenient for undoing a bad write within days. It does not protect against a deleted bucket, a compromised account or a retention setting shorter than the business needs. The closing example of this chapter shows the last case.

<a id="sec_18_2_2"></a>

### 18.2.2 Object Versioning and Soft Delete

**Definition.** Object versioning keeps previous versions of overwritten or deleted objects; soft delete keeps deleted objects for a period before removing them.

**Purpose.** They protect against accidental deletion and overwrites in object storage.

**What it includes.** Versioning enabled on lake buckets. Lifecycle rules that remove noncurrent versions after a period, to control cost. Soft delete or recycle periods for deleted objects. Restore of objects to a previous version. Interaction with table formats: restoring individual files can break table metadata, so restores are done at table level where possible.

**Why it is needed.** A wrong command can delete a prefix with thousands of files in seconds. Versioning makes that reversible. Without it, the only path is a full restore from a backup copy.

<a id="sec_18_2_3"></a>

### 18.2.3 Replication

**Definition.** Replication copies objects from one bucket or region to another, continuously or on a schedule.

**Purpose.** It protects against the loss of a region and gives a second copy for recovery.

**What it includes.** Cross-region replication for critical buckets. Replication of deletions configured deliberately: replicating deletes keeps copies in sync but spreads mistakes. Replication lag monitored. Replication of table metadata and data files together, so that the copy is a readable table. Separate permissions on the target, so that a compromise of the source cannot delete the copy.

**Why it is needed.** Replication is not a backup if it copies every mistake within seconds. It is a backup if deletes are not replicated, or if the target keeps versions and immutable retention. The configuration decides.

<a id="sec_18_2_4"></a>

### 18.2.4 Table-Level Backups

**Definition.** A table-level backup is a consistent copy of an open table, including its metadata and the files of a chosen snapshot, stored independently.

**Purpose.** It allows a table to be restored to a known state even when the original storage is lost.

**What it includes.** Copy of the metadata files and the data files referenced by a snapshot. Tools or jobs that perform the copy incrementally, copying only new files. Registration of the copy in a recovery catalog. Retention matched to the data set’s recovery objective, such as 35 days for critical tables. Periodic restore tests that query the restored table. Table metadata records absolute file paths. A copy in another bucket or region is readable only after the paths are rewritten, or when the restore keeps the original paths. A drill queries the restored table at its new location.

**Why it is needed.** A lakehouse table is a set of files plus metadata that points to them. Copying files without metadata, or metadata without all files, produces a broken table. Table-level backups keep the two together.

<a id="sec_18_2_5"></a>

### 18.2.5 Choosing What to Back Up

**Definition.** Choosing what to back up is the decision of which lake data needs independent copies and which can be rebuilt.

**Purpose.** It keeps backup costs in proportion to what loss would cost.

**What it includes.** Raw data that cannot be fetched again from sources: back up. Curated data that can be recomputed from raw data and code within the recovery objective: often not, if recomputation is tested. Data products with consumers depending on history: back up. Intermediate and temporary data: never. Decisions recorded per table with the reason, from the objectives set in governance.

**Why it is needed.** Backing up 0.9 petabytes in full every day would cost more than the platform. Backing up nothing would bet the company on sources that may no longer hold old data. Choosing per data set, with recomputation tested, gives protection at a sane cost.

<a id="sec_18_2_6"></a>

### 18.2.6 Backing Up Streams

**Definition.** Backing up streams means protecting events in an event platform against loss beyond what replication within the cluster provides.

**Purpose.** It allows replay of events after a cluster loss or a corrupting bug.

**What it includes.** Replication within the cluster for broker failures. Mirroring to a second cluster in another region. Archiving of topics to object storage with tiered storage or sink connectors. Retention long enough for the replay needs of consumers. Recovery of consumer offsets, so that consumers resume from the right place. Schemas in the registry backed up with the topics.

**Why it is needed.** A stream with seven days of retention and no archive loses its history after a week. If a bug corrupted a derived table three weeks ago, the events to rebuild it are gone. Archiving makes that rebuild possible.

<a id="tbl-18-3"></a>



Table 18.3: Protections for lake tables and streams

| Protection | Guards against | Not a guard against | Cost |
|:---|:---|:---|:---|
| Table snapshots | Bad writes within days | Deleted bucket, short retention | Low |
| Object versioning | Accidental deletes, overwrites | Account compromise | Low to medium |
| Replication without deletes | Region loss, deletions | Corruption written to both | Medium |
| Table-level backup copy | Storage or table loss | Corruption copied before detection; same-account compromise | Medium |
| Immutable vault copy | Ransomware, insider deletion | Data never copied | Higher |



**Example.** The retailer classified its 2,400 lakehouse tables for backup. About 160 raw tables held data that sources no longer kept, such as old point-of-sale exports. They got table-level backups with 35-day retention and monthly copies kept a year. Sixty data product tables got the same. About 1,900 curated tables were left to recomputation, after a test rebuilt 50 of them from raw data in six hours. The rest were temporary. Backup storage for the lake fell by about 40 % compared with a plan to copy everything.

> [!WARNING]
>
> ### Common Pitfall
>
> Trusting replication as a backup. Replication that copies deletions spreads a mistake to the second region in seconds. Disable delete replication or protect the target with versions and immutability.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how a lakehouse table is protected.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Snapshots and versioning only | Curated tables that can be recomputed | Cheap; recomputation must be tested |
> | Table-level backup copies | Raw data and products with history | Independent recovery; storage cost |
> | Backup copy plus immutable vault | Critical data sets in the recovery plan | Survives attacks; highest cost |

*Developed as a case:* [A restore is a time machine](https://cesarcastrocuba.github.io/docforge-data-engineering/site/erase-rotate-restore/index.html).

<a id="sec-point-in-time-recovery"></a>

## 18.3 Point-in-Time Recovery in Practice

Many incidents are not disasters. They are bad writes: a job that deleted the wrong rows, a migration that corrupted a column. Point-in-time recovery brings data back to just before the mistake (<a href="#fig-18-3">Figure 18.3</a>).



<a id="fig-18-3"></a>

![Point-in-time recovery restores to just before a bad change, then reconciles, with the retailer’s example](../../assets/diagrams/rendered/ch18-pitr.png)

*Figure 18.3: Point-in-time recovery restores to just before a bad change, then reconciles, with the retailer’s example*



<a id="sec_18_3_1"></a>

### 18.3.1 Finding the Moment

**Definition.** Finding the moment is the identification of the exact time just before a bad change took effect.

**Purpose.** It decides how much good data a restore keeps and how much it throws away.

**What it includes.** Logs of the job or migration that caused the change, with timestamps. Database transaction logs that show when rows changed. Table format histories that list snapshots with their operations. Audit logs of manual changes. Clock alignment between systems. The moment is chosen as late as possible while still before the change.

**Why it is needed.** Restoring to midnight because the error was noticed in the morning loses every good change since midnight. Finding the minute of the bad change keeps the morning’s orders. Logs and histories make that precision possible.

<a id="sec_18_3_2"></a>

### 18.3.2 Restoring Side by Side

**Definition.** Restoring side by side means restoring data to a new instance or table next to the live one rather than overwriting it.

**Purpose.** It allows comparison and selective repair without losing changes made since.

**What it includes.** Restore to a new database instance or a new table name. Compare restored and live data for the affected rows. Extract the correct values for the damaged rows. Apply them to live data with a reviewed script. Switch over completely only when the damage is too wide for selective repair. Remove the side-by-side copy after the fix, since it may hold personal data.

**Why it is needed.** Overwriting the live database with a restore throws away every good change since the restore point. Side-by-side restore keeps them. It turns a recovery into a careful repair.

<a id="sec_18_3_3"></a>

### 18.3.3 Rollback in Open Tables

**Definition.** Rollback in open tables is the return of a table to a previous snapshot using the table format’s features.

**Purpose.** It undoes bad writes in seconds when snapshots still exist.

**What it includes.** Rollback to a snapshot identifier or timestamp. Checks that downstream consumers have not already used the bad data. Rollback of dependent tables in the right order, guided by lineage. Recording of the rollback as an operation in the table history. Limits: rollback is impossible beyond snapshot expiry, and it discards good writes made after the bad one.

**Why it is needed.** A bad merge that doubled rows in a sales table can be undone in one command if snapshots are kept. The same fix without snapshots needs a restore from backup and hours of work. Snapshot retention is a recovery decision as much as a cost decision.

<a id="sec_18_3_4"></a>

### 18.3.4 Replaying after Recovery

**Definition.** Replaying after recovery is the reprocessing of events or batches that arrived after the restore point, so that restored data catches up.

**Purpose.** It recovers good changes that a restore would otherwise lose.

**What it includes.** Events kept in streams or raw storage since the restore point. Idempotent processing, as <a href="ch05-ingestion.md#sec-ingestion">Chapter 5</a> describes, so that replays do not create duplicates. Orchestrated backfills for batch pipelines, as <a href="ch09-orchestration-and-workflows.md#sec-orchestration-and-workflows">Chapter 9</a> describes. Exclusion of the bad change from the replay. Checks after replay that totals match expectations.

**Why it is needed.** A restore to 10:41 loses everything after it, good and bad. If the raw events after 10:41 are still available, a replay brings back the good ones. The raw zone and idempotent writes of earlier chapters make this possible.

<a id="sec_18_3_5"></a>

### 18.3.5 Recovery Scripts and Runbooks

**Definition.** Recovery scripts and runbooks are tested procedures, partly automated, for common recovery cases.

**Purpose.** They make recovery fast and safe under pressure.

**What it includes.** Scripts for point-in-time restore of each database type, side-by-side by default. Scripts for table rollback with lineage-driven order. Runbooks with steps, decisions and checks, kept beside the code. Required approvals for switching over production. Practice in drills, as the next section describes. Runbooks updated after every real recovery.

``` text
runbook: restore order database to a point in time (side by side)
1. pause pipelines that read the order database        orchestrator: pause tag=orders
2. choose the target time from the incident timeline    e.g. 2026-11-03T02:14:00Z
3. restore to a NEW instance from backup plus logs      never over the original
4. verify: row counts, order totals vs payment references, latest order time
5. re-apply deletions logged since the target time, before anything reads it
6. switch the application, or copy the missing rows back, as the owner decides
7. reset change capture to a new snapshot; backfill downstream models for the gap
8. resume pipelines; record times against the recovery objectives
```

**Why it is needed.** At three in the morning, an engineer who has never restored a database will make mistakes. A tested script with clear checks reduces them. The runbook also tells the engineer when to stop and call someone.

<a id="tbl-18-4"></a>



Table 18.4: Recovery methods by case

| Case | Method | Keeps changes since | Typical time |
|:---|:---|:---|:---|
| Bad write in open table | Rollback to snapshot | No, unless replayed | Minutes |
| Bad update in database rows | Side-by-side restore, selective repair | Yes | Hours |
| Corrupted database | Point-in-time restore, switch over | No, unless replayed | Hours |
| Deleted table in lake | Restore from table backup | No, unless replayed | Hours |
| Region loss | Restore from replica or vault | Depends on lag | Hours to a day |



**Example.** A migration in the customer service database set the country field to null for about 60,000 customers at 10:42 on a Tuesday. The team noticed at 11:30. They restored the database side by side to 10:41 and extracted country values for the affected rows. A reviewed script applied them to the live database at 13:05. Changes made by agents between 10:42 and 13:05 were kept. Downstream, the lakehouse customer table had already ingested the nulls. It was rolled back to its 10:30 snapshot and the morning’s other changes were replayed from the raw zone.

> [!WARNING]
>
> ### Common Pitfall
>
> Restoring over the live system. A restore that overwrites production loses every good change since the restore point. Restore side by side, compare and repair, and switch over only when the damage is too wide.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to recover from a bad write.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Rollback to snapshot | Open table, snapshot exists, little since | Fastest; later good writes lost unless replayed |
> | Side-by-side restore and selective repair | Limited rows damaged, live changes matter | Keeps good changes; careful scripting |
> | Full point-in-time restore and replay | Damage too wide for repair | Clean state; replay must be idempotent |

<a id="sec-restore-drills"></a>

## 18.4 Restore Drills

A drill is a planned restore under realistic conditions, measured against its objectives. It is the only proof that recovery works (<a href="#fig-18-4">Figure 18.4</a>).



<a id="fig-18-4"></a>

![A restore drill: objectives from governance, a timed restore in isolation, verification beyond counts, and findings that the next drill re-tests. Dashed: findings re-tested; dotted: automated tests, run apart.](../../assets/diagrams/rendered/ch18-drill.png)

*Figure 18.4: A restore drill: objectives from governance, a timed restore in isolation, verification beyond counts, and findings that the next drill re-tests. Dashed: findings re-tested; dotted: automated tests, run apart.*



<a id="sec_18_4_1"></a>

### 18.4.1 Why Drills

**Definition.** A restore drill is a scheduled exercise in which a backup is restored and checked against recovery objectives.

**Purpose.** It turns assumptions about recovery into measured facts.

**What it includes.** Scope: one database, a set of tables, a whole service or the minimum viable company. Objective: the recovery time and recovery point set by governance for each data set. Conditions as close as possible to a real incident, such as using the recovery vault and escrowed keys. Results written down and compared with objectives. Findings turned into changes.

**Why it is needed.** Every untested backup hides a surprise: a missing key, an expired snapshot, a step known only to one person. A drill finds it on a calm day. An incident finds it on the worst day.

<a id="sec_18_4_2"></a>

### 18.4.2 Planning a Drill

**Definition.** Planning a drill is the choice of scope, scenario, participants, environment and success criteria before the drill begins.

**Purpose.** It makes the drill realistic, safe and measurable.

**What it includes.** A scenario, such as deletion of the order database or ransomware in the lake account. Scope and objectives drawn from the governance register. An isolated environment so that the drill cannot affect production. Participants from the data team, the system owners and security. Success criteria: restored within the recovery time, data loss within the recovery point, checks passed. Observers who record times and problems.

**Why it is needed.** A drill without a scenario tests little. A drill in production risks a real incident. Planning fixes both, and success criteria prevent the drill from being declared a success because it finished.

<a id="sec_18_4_3"></a>

### 18.4.3 Verifying Restored Data

**Definition.** Verifying restored data is the checking that a restored system is complete, consistent and usable.

**Purpose.** It distinguishes a restore that ran from a restore that worked.

**What it includes.** Row counts and totals compared with known values at the restore point. Integrity checks of the database or table format. Data tests of <a href="ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering">Chapter 11</a> run on the restored data. Reconciliation across restored systems, such as orders against payments. An application test: the restored system answers real queries. Personal data handled under the same controls as production. A short example in SQL:

``` sql
-- Compare the restored table with the totals recorded at the restore point.
SELECT r.business_date,
       count(*)          AS rows_restored,
       e.row_count       AS rows_expected,
       sum(r.net_amount) AS amount_restored,
       e.net_amount      AS amount_expected
FROM restore_drill.fct_sales_line AS r
JOIN ops.daily_totals AS e USING (business_date)
GROUP BY r.business_date, e.row_count, e.net_amount
HAVING count(*) <> e.row_count OR sum(r.net_amount) <> e.net_amount;
-- An empty result passes. Dates with no restored rows need a second
-- check from ops.daily_totals, which this join alone would hide.
```

**Why it is needed.** A restore can finish with missing tables, corrupt pages or an empty schema. Without verification, the drill measures the time to copy files, not the time to recover. Verification is where most drills find their real problems.

<a id="sec_18_4_4"></a>

### 18.4.4 Measuring against Objectives

**Definition.** Measuring against objectives is the recording of actual recovery time and data loss in a drill and their comparison with the objectives.

**Purpose.** It shows whether the organization can meet the promises its governance has made.

**What it includes.** Recovery time from the decision to restore to the system verified and usable. Recovery point as the gap between the restore point and the scenario’s moment of loss. Times for each step: finding backups, getting keys, restoring, verifying, reconnecting. Comparison with objectives per data set. Trends across drills. Results reported to owners and governance.

**Why it is needed.** Objectives that are never measured are guesses. A drill that takes six hours against a four-hour objective is a finding to act on, not a failure to hide. Measured steps show where time goes and where to invest.

<a id="sec_18_4_5"></a>

### 18.4.5 Drill Frequency and Rotation

**Definition.** Drill frequency and rotation are the schedule and sequence by which drills cover all critical data sets over time.

**Purpose.** They ensure that every important restore is tested regularly without drilling everything at once.

**What it includes.** A calendar of drills, such as quarterly for the most critical data sets and yearly for others. Rotation through scenarios: single database, lake tables, region loss, ransomware. At least one yearly drill from the recovery vault with escrowed keys. Unannounced drills for some teams, once the basics work. Drills after major changes, such as a new database engine.

**Why it is needed.** A drill done once proves recovery for that day. Systems change, people change and settings drift. A rotation keeps proof current. It also keeps skills alive in the team.

<a id="sec_18_4_6"></a>

### 18.4.6 Automated Restore Tests

**Definition.** Automated restore tests are scheduled jobs that restore backups, run checks and report results without human steps.

**Purpose.** They give continuous proof that backups are restorable between drills.

**What it includes.** Jobs that restore a recent backup of each database to an isolated environment. Integrity and count checks after restore. Restore of sampled lake tables from backup copies. Reports and alerts on failures. Clean-up of restored copies. Automated tests cover the technical restore; drills cover the people, decisions and reconnection.

**Why it is needed.** Backups fail silently: a corrupted file, an expired credential, a changed path. A nightly automated restore finds the failure within a day. Without it, the failure waits for the next drill or the next incident.

<a id="tbl-18-5"></a>



Table 18.5: Kinds of restore drills

| Drill type | Scope | Frequency | Proves |
|:---|:---|:---|:---|
| Automated restore test | Each database, sampled tables | Daily or weekly | Backups are restorable |
| Single-system drill | One critical database or product | Quarterly | Runbook and recovery time |
| Lake drill | Raw and product tables | Twice a year | Table backups and recomputation |
| Vault drill | Minimum viable company | Yearly | Recovery from isolated copies with escrowed keys |
| Unannounced drill | A chosen team | Yearly | Readiness without preparation |



**Example.** The retailer’s first unannounced drill asked the loyalty team to restore its points database at 9 a.m. on a Wednesday. The team found the runbook, but it referred to a backup account that had been renamed. The engineer with access was on holiday. The restore began at 11:20 and finished at 14:05, more than an hour beyond the objective. The findings were simple. The runbook was fixed, two more engineers got access to the backup account, and the automated restore test started using the runbook’s own script.

> [!WARNING]
>
> ### Common Pitfall
>
> Drills that only copy files. A drill that ends when the restore command finishes measures the easy part. Include verification, reconciliation and reconnection of pipelines in the drill and in its timing.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the drill programme for critical data sets.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Automated restore tests only | Many systems, few people | Continuous technical proof; people and decisions untested |
> | Quarterly drills plus automated tests | Most critical data sets | Balanced; effort each quarter |
> | Add yearly vault and unannounced drills | Ransomware in the risk register | Strongest proof; most disruption |

*Developed as a case:* [A restore is a time machine](https://cesarcastrocuba.github.io/docforge-data-engineering/site/erase-rotate-restore/index.html).

<a id="sec-recovering-pipelines"></a>

## 18.5 Recovering Pipelines after an Incident

Restoring a system is half the work. Pipelines that read from it, write to it or depend on it must be paused, checked and resumed without creating new damage (<a href="#fig-18-5">Figure 18.5</a>).



<a id="fig-18-5"></a>

![Bringing pipelines back after a restore without duplicating or losing data](../../assets/diagrams/rendered/ch18-pipelines.png)

*Figure 18.5: Bringing pipelines back after a restore without duplicating or losing data*



<a id="sec_18_5_1"></a>

### 18.5.1 Pausing Dependent Pipelines

**Definition.** Pausing dependent pipelines is stopping the jobs that read from or write to an affected system while it is recovered.

**Purpose.** It prevents pipelines from spreading bad data or failing in unpredictable ways during recovery.

**What it includes.** Lineage of <a href="ch14-metadata-lineage-and-catalog-engineering.md#sec-metadata-lineage-catalog-engineering">Chapter 14</a> to list dependent pipelines. Orchestrator controls to pause them as a group. Circuit breakers of <a href="ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering">Chapter 11</a> opened for affected products, so consumers keep the last good version. Notifications to consumers with expected recovery time. A record of what was paused and when.

**Why it is needed.** A pipeline that keeps running against a half-restored database may ingest an empty table and publish zero sales. Pausing first is cheap. Cleaning up after a pipeline that ran is not.

<a id="sec_18_5_2"></a>

### 18.5.2 Offsets, Watermarks and Change Data Capture

**Definition.** Offsets, watermarks and change data capture positions are the markers that tell pipelines where they stopped reading.

**Purpose.** Setting them correctly after a restore prevents gaps and duplicates.

**What it includes.** Change data capture positions in the source’s log, which become invalid when the database is restored to an earlier point. Stream consumer offsets that may point past the restored data. Watermarks of incremental models that assume data up to a time. Each marker reset to match the restore point. Full re-snapshots of sources when log positions cannot be matched.

**Why it is needed.** A change data capture connector that resumes from a position that no longer exists may skip changes or fail. A watermark that stays at 11:00 when the source was restored to 10:41 leaves a gap that nobody sees. Resetting markers is the core of pipeline recovery.

<a id="sec_18_5_3"></a>

### 18.5.3 Backfilling the Gap

**Definition.** Backfilling the gap is reprocessing the period between the restore point and the moment pipelines resume.

**Purpose.** It brings downstream data back in line with the restored source.

**What it includes.** Backfills run per period, as <a href="ch09-orchestration-and-workflows.md#sec-orchestration-and-workflows">Chapter 9</a> describes. Idempotent writes so that reprocessed periods replace earlier outputs. Ordering by lineage, so that upstream tables are complete before downstream ones run. Checks after each period. Communication to consumers when products are current again.

**Why it is needed.** Without a backfill, downstream tables carry the bad data or a hole. With a backfill on non-idempotent writes, they carry duplicates. Idempotency, built in from the start, makes recovery a rerun.

<a id="sec_18_5_4"></a>

### 18.5.4 Re-Applying Deletions

**Definition.** Re-applying deletions is the repetition of erasure requests processed after the restore point, against the restored data.

**Purpose.** It prevents restored backups from bringing back people who asked to be erased.

**What it includes.** A deletion log kept outside the systems it covers, as <a href="ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">Chapter 16</a> describes. Re-application before the restored system reconnects to pipelines. Checks that no erased identifier appears in the restored data. Evidence recorded for the privacy office. The same applies to other corrections, such as fixed prices or reversed transactions.

**Why it is needed.** A restore to twelve days ago brings back everyone erased in those twelve days. If the restored system feeds pipelines before deletions are re-applied, those people spread back into the lakehouse. Order matters: deletions first, reconnection second.

<a id="sec_18_5_5"></a>

### 18.5.5 Recovering from Ransomware

**Definition.** Recovering from ransomware is restoring data and systems after an attacker has encrypted or deleted them, without restoring the attacker’s access.

**Purpose.** It brings the business back while preventing reinfection.

**What it includes.** Restore from immutable copies in the recovery vault, taken before the intrusion began. Rebuild of systems from clean code and images, not from infected hosts. New credentials and keys for restored systems. Checks of restored data for tampering, such as altered rows or planted files. Priority by the minimum viable company, as the *Security Architecture Handbook* describes. The retailer’s second vault exercise recovered its minimum viable company in about 22 hours.

**Why it is needed.** Restoring the data into the environment the attacker still controls invites a second attack. Restoring from a backup taken after the intrusion may restore the attacker’s tools. Ransomware recovery is a recovery and a clean-up at once.

<a id="sec_18_5_6"></a>

### 18.5.6 Learning from Recoveries

**Definition.** Learning from recoveries is the review of every real recovery and drill, and the changes that follow.

**Purpose.** It makes each recovery faster than the last.

**What it includes.** A blameless review with a timeline, decisions and problems. Measured recovery time and data loss against objectives. Changes to runbooks, settings, access and automation. Updates to the objectives themselves when the business learns what it really needs. Findings shared with other teams that run similar systems.

**Why it is needed.** Recoveries are rare, so lessons are precious. A team that writes them down and acts on them builds a recovery capability. One that moves on quickly repeats the same delays next time.

<a id="tbl-18-6"></a>



Table 18.6: Steps after a restore

| Step after restore | Purpose | Tool |
|:---|:---|:---|
| Pause dependent pipelines | Stop spread of bad data | Orchestrator, lineage |
| Re-apply deletions and corrections | Keep erased data erased | Deletion log |
| Reset offsets and watermarks | Avoid gaps and duplicates | Connector and job settings |
| Backfill the gap | Bring downstream data current | Orchestrator, idempotent writes |
| Reconcile with sources | Prove completeness | Reconciliation tests |
| Resume and monitor | Return to normal | Breakers, alerts |



**Example.** When the customer service database was restored after a faulty upgrade, as <a href="ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">Chapter 16</a> told, its change data capture connector failed. Its stored log position belonged to a timeline that no longer existed. The team re-snapshotted the customer tables, which took 40 minutes. They then compared counts with the restored database. Downstream models were backfilled for the twelve days since the backup. The runbook gained a step: after any restore of a source with change data capture, plan a fresh snapshot and reset the connector, rather than resuming.

> [!WARNING]
>
> ### Common Pitfall
>
> Resuming pipelines before resetting markers. Connectors and incremental models that resume with old positions create silent gaps or duplicates. Reset offsets and watermarks to the restore point, then backfill.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how pipelines resume after a source restore.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Reset positions and backfill the gap | Positions can be matched to the restore point | Fast; requires idempotent writes |
> | Full re-snapshot of the source | Log positions are invalid | Reliable; longer, heavier on the source |
> | Rebuild downstream from raw zone | Downstream data is suspect | Cleanest; longest |

*Developed as a case:* [A restore is a time machine](https://cesarcastrocuba.github.io/docforge-data-engineering/site/erase-rotate-restore/index.html).

<a id="sec-quarterly-restore-drill"></a>

## 18.6 Worked Example — The Quarterly Restore Drill

**Context and constraints.** The governance office had set recovery objectives for 40 of its 60 critical data sets. The order database had a recovery point of five minutes. After corruption, a point-in-time clone had to restore it within one hour. After the loss of its region, a restore from the backup copies had four hours. Critical lakehouse tables had to be restorable to any day within the last 35 days, matching the central backup retention. The data team ran drills, but they covered databases only. The lakehouse had never been part of one. The quarterly drill in the second year combined both: restore the order database from its backup copies and five critical tables to a chosen moment twelve days earlier, in an isolated environment.

**Alternatives considered.** The drill design was debated.

<a id="tbl-18-7"></a>



Table 18.7: Options considered for the quarterly restore drill

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Database only, as before | Known procedure | Rejected: the lake had never been tested |
| Lake tables only, by time travel | Quick | Rejected: tested snapshots, not backups |
| Database and lake tables to the same moment, from backups | Realistic, tests consistency | Chosen |



**Outcome.** The order database (<a href="ch02-data-formats-serialization.md#sec-avro-protobuf-json">2.3</a> terabytes) was restored to the chosen moment and verified in 3 hours 10 minutes, within its four-hour objective: 2 hours 30 minutes of restore and 40 minutes of checks. Verification passed: counts matched, and orders reconciled with payment references. Three of the five lakehouse tables were restored from table-level backups to the same moment. Two could not be: they were curated tables that had been classed for recomputation, and their snapshot expiry was seven days. Recomputation from raw data was possible but would take nine hours, beyond the day’s drill.

<a id="tbl-18-8"></a>



Table 18.8: Objectives and results of the quarterly drill

| Measure | Objective | Result |
|:---|:---|:---|
| Order database recovery time from backup copies | 4 h | 3 h 10 min |
| Order database recovery point | 5 min | 5 min |
| Lake tables restorable to day minus 12 | 5 of 5 | 3 of 5 |
| Recomputation time for the two missing tables | n/a | ~9 h (estimated) |
| Reconciliation orders vs payments | exact | exact after 40 min of matching |





<a id="fig-18-6"></a>

![The quarterly drill: two restore paths measured against their objectives, the gap found, and the check that now blocks it. Dashed: the failure and the check added.](../../assets/diagrams/rendered/ch18-retailer-drill.png)

*Figure 18.6: The quarterly drill: two restore paths measured against their objectives, the gap found, and the check that now blocks it. Dashed: the failure and the check added.*



**Costs and measures.** The drill took a day for six people from the data team, the order system team and security. Restore compute and storage in the isolated environment cost about 2,000 euros. The findings led to two changes. Both curated tables were moved from recomputation to table-level backups with 35-day copy retention. Tables with personal data keep their 7-day snapshot expiry from <a href="ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">Chapter 16</a> and meet the window with table backups instead. A rule followed: any table listed as critical in the governance register must have a backup promise of at least its recovery window, checked nightly (<a href="#fig-18-6">Figure 18.6</a>).

**Failure scenario.** The nightly check, once deployed, found 14 more tables in the register whose backup copy retention was shorter than their recovery window. All had been set to seven days by a cost optimization a year earlier. That change had been reviewed for cost, not for recovery. The team restored the longer retention, at about 3,000 euros a month in extra storage. They linked the retention settings in infrastructure code to the governance register. A pull request that lowers retention below a critical table’s window now fails. The lesson was that cost and recovery decisions touch the same setting, and both owners must see the change.

> [!NOTE]
>
> ### Review Checklist — Backup, Restore and Recovery Drills
>
> - □ Every production database has physical backups with log archiving matched to its recovery point.
> - □ At least one immutable copy of each critical data set sits in a separate account or organization.
> - □ Keys for encrypted backups are escrowed with the copies and tested in restores.
> - □ Configuration, schemas and code needed to rebuild systems are backed up too.
> - □ Raw lake data and product tables have table-level backups; curated tables have tested recomputation.
> - □ Snapshot retention, or table backups for personal tables, covers each critical table’s recovery window, checked nightly.
> - □ Point-in-time recovery restores side by side by default.
> - □ Automated restore tests run daily or weekly, and drills rotate through scenarios.
> - □ Drills measure recovery time and point against objectives, including verification.
> - □ Pipeline recovery resets positions, re-applies deletions and backfills idempotently.

*Developed as a case:* [A restore is a time machine](https://cesarcastrocuba.github.io/docforge-data-engineering/site/erase-rotate-restore/index.html).

<a id="sec_18_7"></a>

## 18.7 Chapter Review

<a id="sec_18_7_1"></a>

### 18.7.1 Key Takeaways

- A backup is proven only by a restore; measure every restore against its objective.
- Transaction logs decide how much data a database can lose.
- Snapshots are history, not backups; independent copies survive what snapshots do not.
- Immutable copies in a separate organization are the ones that survive ransomware.
- Restore side by side and repair, rather than overwrite the live system.
- Pipelines need their positions reset, deletions re-applied and gaps backfilled after a restore.
- Retention settings serve cost and recovery at once; both owners must see changes.

<a id="sec_18_7_2"></a>

### 18.7.2 Review Questions

1.  Why are table snapshots not a backup (<a href="#sec-backing-up-lakes">Section 18.2</a>)?
2.  How does side-by-side restore keep changes made after a bad write (<a href="#sec-point-in-time-recovery">Section 18.3</a>)?
3.  What makes a drill measure recovery rather than file copying (<a href="#sec-restore-drills">Section 18.4</a>)?
4.  Why must deletions be re-applied before a restored system reconnects to pipelines (<a href="#sec-recovering-pipelines">Section 18.5</a>)?
5.  Why could two lake tables not be restored in the drill, and what rule followed (<a href="#sec-quarterly-restore-drill">Section 18.6</a>)?

<a id="sec_18_8"></a>

## 18.8 Further Reading

<!-- library:further-reading ch18 -->

- Preston, W. C. *Modern Data Protection*. O’Reilly Media, 2021.
- Swanson, M. et al. *NIST SP 800-34 Rev. 1: Contingency Planning Guide for Federal Information Systems*. NIST, May 2010.
- National Cyber Security Centre (UK). “Principles for Ransomware-Resistant Cloud Backups”. ncsc.gov.uk, 2023.
- Cybersecurity and Infrastructure Security Agency and Multi-State Information Sharing and Analysis Center. *\#StopRansomware Guide*. 2023.
- Betsy Beyer, Chris Jones, Jennifer Petoff and Niall Richard Murphy (eds.). *Site Reliability Engineering: How Google Runs Production Systems*. O’Reilly Media, 2016.
- PostgreSQL documentation. “Continuous Archiving and Point-in-Time Recovery”. postgresql.org.
- Apache Iceberg documentation. “Maintenance: Expire Snapshots”. iceberg.apache.org.
- Barman. *Barman Documentation*. pgbarman.org.
- pgBackRest. *User Guide*. pgbackrest.org.
- Percona. *Percona XtraBackup Documentation*. docs.percona.com.
- Oracle. *Database Backup and Recovery User’s Guide (RMAN)*. docs.oracle.com.
- Amazon Web Services. *AWS Backup Developer Guide*. docs.aws.amazon.com.
- Microsoft. *Azure Backup Documentation*. learn.microsoft.com.
- Google Cloud. *Backup and DR Service*. docs.cloud.google.com.
- Cohesity. *Documentation*. docs.cohesity.com.
- Commvault. *Documentation*. documentation.commvault.com.
- Rubrik. *Documentation*. docs.rubrik.com.
- Veeam. *Help Center*. helpcenter.veeam.com.

<!-- /library -->

---

← [17. Encryption and Secrets in Data Code](ch17-encryption-and-secrets-in-data-code.md) · [Contents](../../README.md) · [19. DataOps: Delivery, Observability and Cost](ch19-dataops-delivery-observability-and-cost.md) →
