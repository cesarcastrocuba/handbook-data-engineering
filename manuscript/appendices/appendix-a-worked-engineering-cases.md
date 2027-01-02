← [Conclusions](../back-matter/conclusions.md) · [Contents](../../README.md) · [Appendix B — Data Engineering Artifact Templates](appendix-b-artifact-templates.md) →

<a id="sec_app_a"></a>

# Appendix A — Worked Engineering Cases on the Reference Scenario

The chapters develop the data engineering of the reference retailer one concern at a time. This appendix assembles those steps into cases that cross chapters. A.1 describes the organization and its data estate. A.2 to <a href="#sec_a_6">A.6</a> follow the five parts of the book. A.7 brings the failures together, since they carry most of the lessons. <a href="#sec_a_8">A.8</a> lists the canonical facts, and A.9 is an index of cases by chapter.

All figures are illustrative. They describe a fictitious company and are not benchmarks.

<a id="sec_a_1"></a>

## A.1 The Reference Organization

**Context.** The reference retailer is the fictitious, mid-size omnichannel retailer of the companion trilogies. It runs about 180 own stores, 40 more from an acquired chain and 62 franchise stores. It sells through a web shop, a mobile app and a marketplace, in nine countries, with about 7,200 staff. It has about 7.2 million customer accounts, and 4.6 million of them are loyalty members.

**The data estate.** The retailer stores about 2.1 petabytes. The lakehouse holds 0.9 petabytes in about 2,400 tables. About 310 database instances run on nine engines. About 200 sources feed the platform, and about 900 pipelines are scheduled. Four data domains match the business domains: commerce, supply chain, customer and finance. The first three appear most in the cases. A data governance office under a chief data officer sets policy.

**The data team.** A platform team of 14 people offers ingestion, orchestration, storage and the catalog as products. Engineers embedded in the domains build pipelines and data products on them. Analytics engineers build models with the business.

<a id="tbl-a-1"></a>



Table A.1: Groups in the cases

| Group | Responsible for | Appears above all in |
|:---|:---|:---|
| Platform team | Ingestion, orchestration, storage, catalog, table maintenance | Chapters <a href="../chapters/ch01-data-engineering-foundations.md#sec-data-engineering-foundations">1</a>, <a href="../chapters/ch09-orchestration-and-workflows.md#sec-orchestration-and-workflows">9</a>, <a href="../chapters/ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">10</a>, <a href="../chapters/ch19-dataops-delivery-observability-and-cost.md#sec-dataops-delivery-observability-cost">19</a> |
| Commerce domain | Sales, prices, margin, net sales | Chapters <a href="../chapters/ch02-data-formats-serialization.md#sec-data-formats-serialization">2</a>, <a href="../chapters/ch04-data-modeling-in-practice.md#sec-data-modeling-in-practice">4</a>, <a href="../chapters/ch06-transformation-and-elt.md#sec-transformation-and-elt">6</a>, <a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering">11</a>, <a href="../chapters/ch15-serving-data.md#sec-serving-data">15</a> |
| Supply Chain domain | Stock, transfers, replenishment, forecasts | Chapters <a href="../chapters/ch08-stream-processing.md#sec-stream-processing">8</a>, <a href="../chapters/ch13-building-data-products.md#sec-building-data-products">13</a>, <a href="../chapters/ch20-data-pipelines-for-machine-learning.md#sec-data-pipelines-machine-learning">20</a> |
| Customer domain | Customer data, consent, erasure | Chapters <a href="../chapters/ch05-ingestion.md#sec-ingestion">5</a>, <a href="../chapters/ch14-metadata-lineage-and-catalog-engineering.md#sec-metadata-lineage-catalog-engineering">14</a>, <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">16</a> |
| Store knowledge assistant team | Procedures index, embeddings | Chapters <a href="../chapters/ch21-building-ingestion-for-retrieval.md#sec-building-ingestion-retrieval">21</a>, <a href="../chapters/ch22-working-with-vector-and-search-stores.md#sec-vector-and-search-stores">22</a> |
| Governance office | Policies, owners, recovery objectives, privacy | Chapters <a href="../chapters/ch14-metadata-lineage-and-catalog-engineering.md#sec-metadata-lineage-catalog-engineering">14</a>, <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">16</a>, <a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec-backup-restore-recovery-drills">18</a> |



<a id="sec_a_2"></a>

## A.2 Foundations

**From 410 jobs to owners (<a href="../chapters/ch01-data-engineering-foundations.md#sec-data-engineering-foundations">Chapter 1</a>).** The old shared scheduler held 410 jobs, 96 without an owner. Forty-one found an owner, and 55 were switched off, saving about 7 % of compute. The platform team was given four products, and the queue for new data sets fell from eleven weeks to three. A shared library without an owner later shifted exchange rates for Swiss stores by one day.

**Smaller sales files (<a href="../chapters/ch02-data-formats-serialization.md#sec-data-formats-serialization">Chapter 2</a>).** Store sales run at about 2.4 million lines a day. Seven years of them shrank from <a href="../chapters/ch04-data-modeling-in-practice.md#sec-building-the-sales-star">4.6</a> terabytes of text to 0.35 terabytes of sorted columnar files. A parser that read amounts as floating point left a difference of 1,184 euros against the ledger.

**A column split without downtime (<a href="../chapters/ch03-working-with-databases-from-code.md#sec-working-with-databases-from-code">Chapter 3</a>).** The order database of <a href="../chapters/ch02-data-formats-serialization.md#sec-avro-protobuf-json">2.3</a> terabytes was changed by expand and contract in five releases over six weeks. An unknown consumer, the fraud team’s nightly query, failed silently when the old column was dropped.

**The sales star (<a href="../chapters/ch04-data-modeling-in-practice.md#sec-data-modeling-in-practice">Chapter 4</a>).** A star at sales-line grain with Type 2 history for stores replaced several report tables. A rebuild of the product dimension regenerated surrogate keys and broke a planning tool that stored them.

<a id="sec_a_3"></a>

## A.3 Building Pipelines

**Two hundred sources (<a href="../chapters/ch05-ingestion.md#sec-ingestion">Chapter 5</a>).** Sixty-four databases by change data capture, 71 file feeds, 48 interfaces and 17 streams were moved. All landed in one structure with the same metadata and monitoring. A watermark computed from the results instead of the source missed consent withdrawals.

**The margin model (<a href="../chapters/ch06-transformation-and-elt.md#sec-transformation-and-elt">Chapter 6</a>).** About 140 scripts became 46 models with 210 tests, and the run fell from five hours to 40 minutes. A three-day lookback missed supplier cost corrections, and the first quarterly close showed 0.6 % too much margin.

**Spark and Hadoop (<a href="../chapters/ch07-distributed-processing-spark-hadoop.md#sec-distributed-processing-spark-hadoop">Chapter 7</a>).** A basket job fell from nine hours to about 50 minutes after salting and a broadcast join. Of the Hadoop cluster’s 412 jobs, 252 were retired; the other 160 were rewritten as SQL models or moved to Spark. A template upgrade later reset the salt count.

**Live stock (<a href="../chapters/ch08-stream-processing.md#sec-stream-processing">Chapter 8</a>).** A stream job fed available stock for click and collect, and picking failures fell from about 4 % to 0.7 %. The first version dropped 1,900 late sales from a store that had been offline.

**The night batch (<a href="../chapters/ch09-orchestration-and-workflows.md#sec-orchestration-and-workflows">Chapter 9</a>).** Query logs mapped 410 time-chained jobs and 1,180 data dependencies; after retirements, the rest became 64 graphs. Reports ready by 06:00 rose from 85 % to 98 % of days. A backfill without a concurrency limit delayed picking in the distribution center by 40 minutes.

**Sales history in open tables (<a href="../chapters/ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">Chapter 10</a>).** About six billion store sales lines moved into an open table in 84 monthly rewrites. A shortened orphan threshold deleted the files of a running backfill.

<a id="sec_a_4"></a>

## A.4 Quality, Contracts and Products

**Prices that doubled (<a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering">Chapter 11</a>).** A duplicate promotion row doubled about 11,800 prices for 2 hours 40 minutes. Volume and distribution checks and a circuit breaker followed. The breaker then blocked a country launch, because new products looked like infinite price changes.

**A contract for store sales (<a href="../chapters/ch12-data-contracts-in-code.md#sec-data-contracts-in-code">Chapter 12</a>).** Fourteen consumers of store sales events had suffered about three breaking changes a year. A contract with a registry and declared consumer fields reduced them to one in the first year: a change of rounding that passed every schema check.

**The available-stock product (<a href="../chapters/ch13-building-data-products.md#sec-building-data-products">Chapter 13</a>).** About 19 million product-location pairs were served through stream, table and interface ports. Freshness reached 41 seconds at the 95th percentile. A changed transfer event left stock in the wrong warehouse while completeness checks passed.

**Who reads a column (<a href="../chapters/ch14-metadata-lineage-and-catalog-engineering.md#sec-metadata-lineage-catalog-engineering">Chapter 14</a>).** Table lineage found 11 assets that might use the date of birth; column lineage found 63. A calculated field in a reporting tool and an analyst’s spreadsheet escaped both.

**Metrics that agree (<a href="../chapters/ch15-serving-data.md#sec-serving-data">Chapter 15</a>).** Four definitions of net sales differed by up to 2.7 %. One definition in a semantic layer replaced them, until a dashboard formula reintroduced tax.

<a id="sec_a_5"></a>

## A.5 Protection and Operation

**Erasure everywhere (<a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">Chapter 16</a>).** Customer data lived in 23 data sets beyond the sources. An orchestrated deletion cut the mean time to erase from 19 days to four. A restore of a service database brought back 43 erased customers, because the deletion log did not cover it.

**Rotating the lake’s keys (<a href="../chapters/ch17-encryption-and-secrets-in-data-code.md#sec-encryption-secrets-data-code">Chapter 17</a>).** A re-wrap job rotated the key-encryption keys of about 2,400 tables in about three hours. A streaming job failed because its checkpoint held a data key wrapped by the retired key version.

**The quarterly restore drill (<a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec-backup-restore-recovery-drills">Chapter 18</a>).** Restored from backup copies, the order database came back in 3 hours 10 minutes, within its four-hour objective. Two lakehouse tables could not, because their snapshot expiry was shorter than the recovery window. The nightly check then found 14 tables whose backup copy retention a cost change had cut to seven days.

**Daily releases (<a href="../chapters/ch19-dataops-delivery-observability-and-cost.md#sec-dataops-delivery-observability-cost">Chapter 19</a>).** Weekly batches of 30 to 60 changes became small releases on demand, about 25 a day. The change failure rate fell from about 18 % to 6 %. A shared macro change broke 37 models that the branch build did not select.

<a id="sec_a_6"></a>

## A.6 Data for AI and Evolution

**Fresh-food features (<a href="../chapters/ch20-data-pipelines-for-machine-learning.md#sec-data-pipelines-machine-learning">Chapter 20</a>).** A feature computed with a different week in training and in serving cost most of a new forecast’s gain. A feature store fixed the skew. A later change of ordering days showed that skew checks cannot see a changed world.

**The procedures index (<a href="../chapters/ch21-building-ingestion-for-retrieval.md#sec-building-ingestion-retrieval">Chapter 21</a>).** About 38,000 documents became about 410,000 passages with permissions, refreshed every ten minutes. A document moved to an archive folder kept answering questions.

**A new embedding model (<a href="../chapters/ch22-working-with-vector-and-search-stores.md#sec-vector-and-search-stores">Chapter 22</a>).** A new model raised recall at 10 from 0.78 to 0.86 on 300 questions. Blue-green re-indexing made the switch safe. One service instance on an old image embedded queries with the old model.

**Retiring the old ETL tool (<a href="../chapters/ch23-evolving-data-platforms.md#sec-evolving-data-platforms">Chapter 23</a>).** The tool ran about 1,150 jobs. About 380 were retired as unused, about 600 translated with agents and about 170 rebuilt by hand. A yearly job whose partner downloads left no trace in the access logs was retired as unused, and a partner file failed to arrive.

<a id="sec_a_7"></a>

## A.7 What the Failures Have in Common

The failure scenarios fall into six groups, the classes of <a href="appendix-c-reference-models-and-viewpoints.md#sec_c_8">Appendix C.8</a>.

<a id="tbl-a-2"></a>



Table A.2: Failures by group

| Group | Failures | Common cause | First defense |
|:---|:---|:---|:---|
| Unknown consumer | 3 (fraud query), 4 (planning tool), 14 (spreadsheet), 23 (yearly job) | Use that no lineage or log showed | Lineage, notice periods, asking the business |
| Protection lost | 7 (salt count), 10 (orphan threshold), 18 (backup retention cut by a cost change) | A default, template or optimization removed a safeguard | A test that fails when the protection disappears |
| Wrong time | 5 (watermark), 6 (lookback), 8 (late sales), 20 (week definition, ordering day) | Lateness or time semantics assumed | Measured lateness, explicit time semantics |
| Meaning changed under a stable schema | 12 (rounding), 13 (transfer events), 15 (tax in a formula) | Semantics not in the contract or not enforced | Semantics in contracts, metrics in one place |
| Copy or path not covered | 16 (restored database), 17 (key in checkpoint), 21 (moved document), 22 (old image) | One path outside the designed process | Reconciliation across every copy and instance |
| Unowned or untested shared thing | 1 (shared library), 2 (float parser), 9 (unlimited backfill), 11 (new products), 19 (shared macro) | Nobody owned the rule or its edge case | Owners, tests with edge cases, pools |



Three lessons stand out. First, most failures passed every existing check, because the checks tested what someone had thought of. Second, about a third came from changes that looked harmless: an upgrade, a cost saving, a move of a file. Third, every fix added a test or a reconciliation, not a document.

<a id="sec_a_8"></a>

## A.8 Canonical Facts

<a id="tbl-a-3"></a>



Table A.3: Canonical facts of the reference scenario

| Fact | Value | Chapter |
|:---|:---|:---|
| Stores | About 180 own, 40 acquired, 62 franchise, in nine countries and three time zones | Introduction, <a href="../chapters/ch02-data-formats-serialization.md#sec-data-formats-serialization">2</a>, <a href="../chapters/ch04-data-modeling-in-practice.md#sec-data-modeling-in-practice">4</a> |
| Staff | About 7,200 | Introduction |
| Customers | About 7.2 million accounts; about 4.6 million loyalty members | Introduction, <a href="../chapters/ch04-data-modeling-in-practice.md#sec-data-modeling-in-practice">4</a> |
| Data function | Governance office of 5; platform team of 14; about 30 domain data engineers | Introduction, <a href="../chapters/ch01-data-engineering-foundations.md#sec-data-engineering-foundations">1</a> |
| Platform budget | About 4.2 million euros a year for the platform team, tools and compute; domain engineers paid by domains | <a href="../chapters/ch01-data-engineering-foundations.md#sec-data-engineering-foundations">1</a> |
| Data stored | About 2.1 petabytes; lakehouse 0.9 petabytes in about 2,400 tables | <a href="../chapters/ch01-data-engineering-foundations.md#sec-data-engineering-foundations">1</a>, <a href="../chapters/ch17-encryption-and-secrets-in-data-code.md#sec-encryption-secrets-data-code">17</a>, <a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec-backup-restore-recovery-drills">18</a> |
| Critical data sets | 60, each with a named owner | <a href="../chapters/ch01-data-engineering-foundations.md#sec-data-engineering-foundations">1</a>, <a href="../chapters/ch12-data-contracts-in-code.md#sec-data-contracts-in-code">12</a>, <a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec-backup-restore-recovery-drills">18</a> |
| Database instances | About 310, on nine engines | <a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec-backup-restore-recovery-drills">18</a> |
| Sources | About 200: 64 databases, 71 file feeds, 48 interfaces, 17 streams | <a href="../chapters/ch05-ingestion.md#sec-ingestion">5</a> |
| Scheduled pipelines | About 900 | <a href="../chapters/ch14-metadata-lineage-and-catalog-engineering.md#sec-metadata-lineage-catalog-engineering">14</a> |
| Old shared scheduler | 410 jobs, 96 without owner, 55 switched off (one restored) | <a href="../chapters/ch01-data-engineering-foundations.md#sec-data-engineering-foundations">1</a>, <a href="../chapters/ch09-orchestration-and-workflows.md#sec-orchestration-and-workflows">9</a> |
| Store sales | About 2.4 million lines a day; seven years in 0.35 terabytes | <a href="../chapters/ch02-data-formats-serialization.md#sec-data-formats-serialization">2</a>, <a href="../chapters/ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">10</a> |
| Order database | 2.3 terabytes; recovery point 5 minutes; recovery time 1 hour after corruption, 4 hours from backup copies after loss of the region | <a href="../chapters/ch03-working-with-databases-from-code.md#sec-working-with-databases-from-code">3</a>, <a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec-backup-restore-recovery-drills">18</a> |
| Product dimension | About 240,000 sellable variants | <a href="../chapters/ch04-data-modeling-in-practice.md#sec-data-modeling-in-practice">4</a> |
| Sales fact | About 8.5 billion lines in all channels over seven years | <a href="../chapters/ch04-data-modeling-in-practice.md#sec-data-modeling-in-practice">4</a> |
| Margin model | 140 scripts to 46 models and 210 tests | <a href="../chapters/ch06-transformation-and-elt.md#sec-transformation-and-elt">6</a> |
| Hadoop retirement | 412 jobs: 252 without consumer, 109 to SQL, 51 to Spark | <a href="../chapters/ch07-distributed-processing-spark-hadoop.md#sec-distributed-processing-spark-hadoop">7</a> |
| Stream state | About 60 gigabytes; picking failures from 4 % to 0.7 % | <a href="../chapters/ch08-stream-processing.md#sec-stream-processing">8</a> |
| Orchestration | 410 jobs and 1,180 dependencies mapped, 64 graphs; reports by 06:00 from 85 % to 98 % | <a href="../chapters/ch09-orchestration-and-workflows.md#sec-orchestration-and-workflows">9</a> |
| Available stock | About 19 million pairs; target freshness 60 seconds, measured 41 seconds at the 95th percentile | <a href="../chapters/ch13-building-data-products.md#sec-building-data-products">13</a> |
| Erasure requests | About 1,100 a year; 23 data sets; 19 days to four | <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">16</a> |
| Restore drill | Order database restored in 3 hours 10 minutes | <a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec-backup-restore-recovery-drills">18</a> |
| Releases | Weekly to on demand, ~25 a day; change failures from 18 % to 6 % | <a href="../chapters/ch19-dataops-delivery-observability-and-cost.md#sec-dataops-delivery-observability-cost">19</a> |
| Fresh-food forecast | About 6,000 variants in about 220 stores | <a href="../chapters/ch20-data-pipelines-for-machine-learning.md#sec-data-pipelines-machine-learning">20</a> |
| Procedures index | About 38,000 documents on 14 shared drives, 410,000 passages; 15-minute freshness target, runs every 10 minutes; five languages | <a href="../chapters/ch21-building-ingestion-for-retrieval.md#sec-building-ingestion-retrieval">21</a>, <a href="../chapters/ch22-working-with-vector-and-search-stores.md#sec-vector-and-search-stores">22</a> |
| Old ETL tool | About 1,150 jobs; license about 380,000 euros a year | <a href="../chapters/ch23-evolving-data-platforms.md#sec-evolving-data-platforms">23</a> |



<a id="sec_a_9"></a>

## A.9 Case Index

<a id="tbl-a-4"></a>



Table A.4: Case index

| Chapter | Worked example | Failure scenario |
|:---|:---|:---|
| <a href="../chapters/ch01-data-engineering-foundations.md#sec-data-engineering-foundations">1</a> | The Data Team of the Retailer | Shared currency library shifted rates by a day |
| <a href="../chapters/ch02-data-formats-serialization.md#sec-data-formats-serialization">2</a> | Shrinking the Sales Files | Floating-point amounts differed by 1,184 euros |
| <a href="../chapters/ch03-working-with-databases-from-code.md#sec-working-with-databases-from-code">3</a> | A Migration without Downtime | Fraud query failed after the column drop |
| <a href="../chapters/ch04-data-modeling-in-practice.md#sec-data-modeling-in-practice">4</a> | Building the Sales Star | Rebuilt surrogate keys broke a planning tool |
| <a href="../chapters/ch05-ingestion.md#sec-ingestion">5</a> | Ingesting Two Hundred Sources | Watermark from results missed consent withdrawals |
| <a href="../chapters/ch06-transformation-and-elt.md#sec-transformation-and-elt">6</a> | Rebuilding the Margin Model | Lookback missed supplier cost corrections |
| <a href="../chapters/ch07-distributed-processing-spark-hadoop.md#sec-distributed-processing-spark-hadoop">7</a> | A Job that Took Nine Hours | Template upgrade reset the salt count |
| <a href="../chapters/ch08-stream-processing.md#sec-stream-processing">8</a> | Live Stock from Store Sales | Late sales from an offline store were dropped |
| <a href="../chapters/ch09-orchestration-and-workflows.md#sec-orchestration-and-workflows">9</a> | Untangling the Night Batch | Unlimited backfill delayed warehouse picking |
| <a href="../chapters/ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">10</a> | Moving Sales History to Open Tables | Short orphan threshold deleted backfill files |
| <a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering">11</a> | The Day Prices Doubled | Breaker blocked a country launch |
| <a href="../chapters/ch12-data-contracts-in-code.md#sec-data-contracts-in-code">12</a> | A Contract for Store Sales | Rounding change passed every schema check |
| <a href="../chapters/ch13-building-data-products.md#sec-building-data-products">13</a> | Shipping the Available-Stock Product | Changed transfer events left stale stock |
| <a href="../chapters/ch14-metadata-lineage-and-catalog-engineering.md#sec-metadata-lineage-catalog-engineering">14</a> | Finding Who Reads a Column | Calculated report field escaped lineage |
| <a href="../chapters/ch15-serving-data.md#sec-serving-data">15</a> | Metrics that Agree | Dashboard formula reintroduced tax |
| <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">16</a> | Erasing a Customer Everywhere | Restored database brought back erased customers |
| <a href="../chapters/ch17-encryption-and-secrets-in-data-code.md#sec-encryption-secrets-data-code">17</a> | Rotating the Lake’s Keys | Job checkpoint held a key wrapped by the retired version |
| <a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec-backup-restore-recovery-drills">18</a> | The Quarterly Restore Drill | Backup retention cut below the recovery window by a cost change |
| <a href="../chapters/ch19-dataops-delivery-observability-and-cost.md#sec-dataops-delivery-observability-cost">19</a> | From Weekly Releases to Daily | Macro change broke models not selected for build |
| <a href="../chapters/ch20-data-pipelines-for-machine-learning.md#sec-data-pipelines-machine-learning">20</a> | Features for the Fresh-Food Forecast | Changed ordering days, skew checks green |
| <a href="../chapters/ch21-building-ingestion-for-retrieval.md#sec-building-ingestion-retrieval">21</a> | Feeding the Store Procedures Index | Moved document kept answering questions |
| <a href="../chapters/ch22-working-with-vector-and-search-stores.md#sec-vector-and-search-stores">22</a> | Changing the Embedding Model | One instance embedded queries with the old model |
| <a href="../chapters/ch23-evolving-data-platforms.md#sec-evolving-data-platforms">23</a> | Retiring the Old ETL Tool | Yearly job retired as unused |

---

← [Conclusions](../back-matter/conclusions.md) · [Contents](../../README.md) · [Appendix B — Data Engineering Artifact Templates](appendix-b-artifact-templates.md) →
