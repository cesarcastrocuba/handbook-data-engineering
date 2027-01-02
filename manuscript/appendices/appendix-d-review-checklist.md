← [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) · [Contents](../../README.md) · [Appendix E — Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) →

<a id="sec_app_d"></a>

# Appendix D — Data Engineering Review Checklist

This appendix turns the review criteria of the chapters into one checklist. It serves three kinds of review: of a single pipeline, of a data product and of the practice of a data team. D.1 and D.2 decide how deep a review should be. D.3 to <a href="#sec_d_10">D.10</a> examine the parts. <a href="#sec_d_11">D.11</a> lists the sentences at which an experienced reviewer asks again.

**How to use it.** Choose the parts that fit the occasion. Ask for evidence and not for confirmation. The second column names something that would exist if the answer were yes. Close with at most five findings, each with a reason, an owner and a date.

**Who reviews.** Somebody who did not build it. A tool or an agent can collect evidence, such as lineage, test coverage and run history. The judgment on what matters stays with people.

**Combined reviews.** Policy questions, such as retention classes and legal holds, are examined with the *Data Governance Handbook*. The design of stores, platforms and recovery is examined with the *Data Architecture Handbook*. A team should answer each question once.

<a id="sec_d_1"></a>

## D.1 Occasion and Depth

<a id="tbl-d-1"></a>



Table D.1: Occasion and depth of a review

| Occasion | Parts | Duration |
|:---|:---|:---|
| New pipeline before production | D.3, D.4, D.5, D.6 | Two hours with the owner |
| New data product | D.6, D.7 | Half a day with producer and consumers |
| New source with personal data | D.4, D.8 | One hour with privacy |
| New retrieval index or feature pipeline | D.10 | Two hours |
| After a serious data incident | The part where the incident started, then D.9 | Half a day |
| Once a year for the platform | D.5, D.8, D.9, then the weakest part | One day |



<a id="sec_d_2"></a>

## D.2 Eight Questions for the First Ten Minutes

<a id="tbl-d-2"></a>



Table D.2: Eight questions for the first ten minutes

| Question | A good sign | Section |
|:---|:---|:---|
| Who owns this pipeline and its output? | Two names and a team | <a href="../chapters/ch01-data-engineering-foundations.md#sec_1_4_6">1.4.6</a> |
| What does one row of the output mean? | One sentence, with a test | <a href="../chapters/ch04-data-modeling-in-practice.md#sec_4_1_1">4.1.1</a> |
| What happens if you rerun yesterday? | “Same result” | <a href="../chapters/ch05-ingestion.md#sec_5_5_1">5.5.1</a> |
| How late does each input arrive? | A measured number | <a href="../chapters/ch06-transformation-and-elt.md#sec_6_3_3">6.3.3</a> |
| What stops bad data before readers see it? | A named check that blocks | <a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec_11_4_2">11.4.2</a> |
| Who reads this, and how would you know? | Lineage with consumers | <a href="../chapters/ch14-metadata-lineage-and-catalog-engineering.md#sec_14_5_1">14.5.1</a> |
| When was the last restore of this data? | A date in the last quarter | <a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec-restore-drills">18.4</a> |
| What does it cost per month? | A number by owner | <a href="../chapters/ch19-dataops-delivery-observability-and-cost.md#sec_19_5_1">19.5.1</a> |



<a id="sec_d_3"></a>

## D.3 Foundations: Formats, Databases and Models

<a id="tbl-d-3"></a>



Table D.3: Foundations

| Question | Evidence | Section |
|:---|:---|:---|
| Are analytical files columnar, with sensible sizes? | File and row group statistics | <a href="../chapters/ch02-data-formats-serialization.md#sec_2_2_4">2.2.4</a> |
| Are money and quantities decimals end to end? | Schemas with decimal types | <a href="../chapters/ch02-data-formats-serialization.md#sec_2_2_5">2.2.5</a> |
| Are time zones explicit in every file and table? | Timestamp types with offsets or UTC | <a href="../chapters/ch02-data-formats-serialization.md#sec_2_4_5">2.4.5</a> |
| Do schemas have a compatibility rule and an owner? | Registry settings, owner field | <a href="../chapters/ch02-data-formats-serialization.md#sec_2_5_2">2.5.2</a>, <a href="../chapters/ch02-data-formats-serialization.md#sec_2_5_5">2.5.5</a> |
| Are connection pools sized for parallel jobs? | Pool settings and job parallelism side by side | <a href="../chapters/ch03-working-with-databases-from-code.md#sec_3_1_3">3.1.3</a> |
| Do jobs read from replicas where possible? | Connection strings, replica lag monitor | <a href="../chapters/ch03-working-with-databases-from-code.md#sec_3_1_5">3.1.5</a> |
| Are schema changes expand and contract? | Migration history in steps | <a href="../chapters/ch03-working-with-databases-from-code.md#sec_3_4_2">3.4.2</a> |
| Is the grain declared and tested? | Uniqueness test on the key | <a href="../chapters/ch04-data-modeling-in-practice.md#sec_4_1_1">4.1.1</a> |
| Is history kept as the consumers need it? | Type 2 tests on validity ranges | <a href="../chapters/ch04-data-modeling-in-practice.md#sec_4_2_6">4.2.6</a> |



<a id="sec_d_4"></a>

## D.4 Ingestion

<a id="tbl-d-4"></a>



Table D.4: Ingestion

| Question | Evidence | Section |
|:---|:---|:---|
| Is every source in the inventory with an owner and an agreement? | Inventory entry | <a href="../chapters/ch05-ingestion.md#sec_5_1_2">5.1.2</a>, <a href="../chapters/ch05-ingestion.md#sec_5_1_5">5.1.5</a> |
| Does every record carry ingestion metadata? | Columns for source, batch and arrival time | <a href="../chapters/ch05-ingestion.md#sec_5_1_6">5.1.6</a> |
| Are deletes captured? | Tombstones or delete flags in raw tables | <a href="../chapters/ch05-ingestion.md#sec_5_2_4">5.2.4</a> |
| Is capture lag monitored, with a log retention limit? | Alert definition | <a href="../chapters/ch05-ingestion.md#sec_5_2_5">5.2.5</a> |
| Do file deliveries have completeness markers? | Manifest files, check in the loader | <a href="../chapters/ch05-ingestion.md#sec_5_3_2">5.3.2</a> |
| Is landing immutable and restricted? | Storage policy, access list | <a href="../chapters/ch05-ingestion.md#sec_5_4_1">5.4.1</a>, <a href="../chapters/ch05-ingestion.md#sec_5_4_5">5.4.5</a> |
| Are loads idempotent? | Replace by period, keys for merge | <a href="../chapters/ch05-ingestion.md#sec_5_5_1">5.5.1</a> |
| Are counts reconciled with the source? | Reconciliation results | <a href="../chapters/ch05-ingestion.md#sec_5_5_5">5.5.5</a> |



<a id="sec_d_5"></a>

## D.5 Transformation, Processing and Orchestration

<a id="tbl-d-5"></a>



Table D.5: Transformation, processing and orchestration

| Question | Evidence | Section |
|:---|:---|:---|
| Are models in version control with tests in continuous integration? | Pull request checks | <a href="../chapters/ch06-transformation-and-elt.md#sec_6_4_6">6.4.6</a> |
| Does the lookback cover measured lateness? | Lateness report, lookback setting | <a href="../chapters/ch06-transformation-and-elt.md#sec_6_3_2">6.3.2</a> |
| Is there a scheduled full refresh or drift check? | Schedule, comparison results | <a href="../chapters/ch06-transformation-and-elt.md#sec_6_3_4">6.3.4</a> |
| Are business rules tested with fixed inputs? | Unit tests with owners’ cases | <a href="../chapters/ch06-transformation-and-elt.md#sec_6_4_2">6.4.2</a>, <a href="../chapters/ch06-transformation-and-elt.md#sec_6_4_5">6.4.5</a> |
| Are skew protections in code with a test? | Salting setting, test that fails without it | <a href="../chapters/ch07-distributed-processing-spark-hadoop.md#sec_7_3_5">7.3.5</a> |
| Is cost per job known? | Cost report | <a href="../chapters/ch07-distributed-processing-spark-hadoop.md#sec_7_4_6">7.4.6</a> |
| Do stream jobs handle late events explicitly? | Allowed lateness, late-event counter | <a href="../chapters/ch08-stream-processing.md#sec_8_3_4">8.3.4</a> |
| Can stateful jobs be upgraded without losing state? | Savepoint procedure, tested | <a href="../chapters/ch08-stream-processing.md#sec_8_4_5">8.4.5</a> |
| Does every run receive its data interval? | Run parameters | <a href="../chapters/ch09-orchestration-and-workflows.md#sec_9_1_2">9.1.2</a> |
| Are backfills limited by pools on shared sources? | Pool configuration | <a href="../chapters/ch09-orchestration-and-workflows.md#sec_9_3_5">9.3.5</a> |
| Are retries bounded, with timeouts? | Task settings | <a href="../chapters/ch09-orchestration-and-workflows.md#sec_9_4_2">9.4.2</a>, <a href="../chapters/ch09-orchestration-and-workflows.md#sec_9_4_3">9.4.3</a> |



<a id="sec_d_6"></a>

## D.6 Tables and Quality

<a id="tbl-d-6"></a>



Table D.6: Tables and quality

| Question | Evidence | Section |
|:---|:---|:---|
| Is table maintenance owned and scheduled? | Maintenance jobs with owners | <a href="../chapters/ch10-building-on-open-table-formats.md#sec_10_2_6">10.2.6</a> |
| Are orphan removal and expiry thresholds safe for the longest write? | Settings compared with run durations | <a href="../chapters/ch10-building-on-open-table-formats.md#sec_10_2_4">10.2.4</a> |
| Are critical tables published with write-audit-publish? | Branches or staging, checks before publication | <a href="../chapters/ch10-building-on-open-table-formats.md#sec_10_3_4">10.3.4</a> |
| Are quality rules declared as code with severities? | Expectation files | <a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec_11_2_6">11.2.6</a>, <a href="../chapters/ch06-transformation-and-elt.md#sec_6_4_4">6.4.4</a> |
| Do volume and freshness monitors exist for each critical table? | Monitor list | <a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec_11_3_1">11.3.1</a> |
| Can a circuit breaker stop publication? | Breaker in the graph, last trip | <a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec_11_4_2">11.4.2</a> |
| Are quality results stored and reported to owners? | Results table, report | <a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec_11_5_1">11.5.1</a>, <a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec_11_5_4">11.5.4</a> |



<a id="sec_d_7"></a>

## D.7 Contracts, Products, Metadata and Serving

<a id="tbl-d-7"></a>



Table D.7: Contracts, products, metadata and serving

| Question | Evidence | Section |
|:---|:---|:---|
| Is there a contract file for each shared data set? | Contract in the repository | <a href="../chapters/ch12-data-contracts-in-code.md#sec_12_2_1">12.2.1</a> |
| Do pull requests check compatibility with the contract? | Failing check on a breaking change | <a href="../chapters/ch12-data-contracts-in-code.md#sec_12_2_2">12.2.2</a> |
| Is there a deprecation policy with notice periods? | Policy in the contract | <a href="../chapters/ch12-data-contracts-in-code.md#sec_12_3_3">12.3.3</a> |
| Does the product have an owner, ports and a product page? | Product page | <a href="../chapters/ch13-building-data-products.md#sec_13_1_4">13.1.4</a>, <a href="../chapters/ch13-building-data-products.md#sec_13_4_1">13.4.1</a> |
| Are usage, reliability and cost of the product measured? | Product metrics | <a href="../chapters/ch13-building-data-products.md#sec-product-metrics">13.5</a> |
| Is lineage emitted automatically? | Lineage events from runs | <a href="../chapters/ch14-metadata-lineage-and-catalog-engineering.md#sec_14_2_1">14.2.1</a> |
| Are classifications propagated through lineage? | Tags on derived columns | <a href="../chapters/ch14-metadata-lineage-and-catalog-engineering.md#sec_14_4_4">14.4.4</a> |
| Are metrics defined once and reconciled? | Semantic layer tests | <a href="../chapters/ch15-serving-data.md#sec_15_4_5">15.4.5</a> |
| Do data interfaces enforce limits and permissions? | Interface policies | <a href="../chapters/ch15-serving-data.md#sec_15_2_3">15.2.3</a>, <a href="../chapters/ch15-serving-data.md#sec_15_2_4">15.2.4</a> |



<a id="sec_d_8"></a>

## D.8 Protection

<a id="tbl-d-8"></a>



Table D.8: Protection

| Question | Evidence | Section |
|:---|:---|:---|
| Is personal data detected when new sources and fields arrive? | Scan results at landing | <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec_16_1_5">16.1.5</a> |
| Are masks and tokens applied by policy, not by hand? | Tags and policies | <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec_16_2_5">16.2.5</a> |
| Can an erasure request be completed in every copy, with proof? | Deletion workflow and its records | <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec_16_4_6">16.4.6</a> |
| Are test environments free of production personal data? | Test data strategy | <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec-test-data">16.5</a> |
| Are data keys separate from key-encryption keys in a key service? | Key configuration | <a href="../chapters/ch17-encryption-and-secrets-in-data-code.md#sec_17_2_1">17.2.1</a>, <a href="../chapters/ch17-encryption-and-secrets-in-data-code.md#sec_17_2_3">17.2.3</a> |
| Do jobs use workload identities instead of stored secrets? | Identity configuration, secret scan | <a href="../chapters/ch17-encryption-and-secrets-in-data-code.md#sec_17_3_3">17.3.3</a>, <a href="../chapters/ch17-encryption-and-secrets-in-data-code.md#sec_17_3_6">17.3.6</a> |
| Is rotation tested, including long-running jobs? | Rotation records | <a href="../chapters/ch17-encryption-and-secrets-in-data-code.md#sec-key-rotation">17.5</a> |



<a id="sec_d_9"></a>

## D.9 Recovery and Operation

<a id="tbl-d-9"></a>



Table D.9: Recovery and operation

| Question | Evidence | Section |
|:---|:---|:---|
| Do backups meet the recovery point set for each data set? | Settings checked against the register | <a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec-backing-up-databases">18.1</a>, <a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec_18_4_4">18.4.4</a> |
| Is at least one copy immutable and in another account? | Vault configuration | <a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec_18_1_5">18.1.5</a> |
| Are restores practised and measured? | Drill records | <a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec-restore-drills">18.4</a> |
| Is there a runbook for resuming pipelines after a restore? | Runbook with offsets, watermarks and backfills | <a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec-recovering-pipelines">18.5</a> |
| Are deletions re-applied after a restore? | Step in the runbook | <a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec_18_5_4">18.5.4</a> |
| Are changes built in isolation and compared before release? | Comparison report in pull requests | <a href="../chapters/ch19-dataops-delivery-observability-and-cost.md#sec_19_1_3">19.1.3</a>, <a href="../chapters/ch19-dataops-delivery-observability-and-cost.md#sec_19_1_4">19.1.4</a> |
| Do alerts fire on symptoms and reach an owner? | Alert list with routes | <a href="../chapters/ch19-dataops-delivery-observability-and-cost.md#sec_19_3_5">19.3.5</a>, <a href="../chapters/ch09-orchestration-and-workflows.md#sec_9_4_5">9.4.5</a> |
| Are incidents reviewed and actions tracked? | Post-incident reviews | <a href="../chapters/ch19-dataops-delivery-observability-and-cost.md#sec_19_4_5">19.4.5</a> |
| Are cost guardrails in place? | Budgets, limits and alerts | <a href="../chapters/ch19-dataops-delivery-observability-and-cost.md#sec_19_5_2">19.5.2</a> |



<a id="sec_d_10"></a>

## D.10 Data for AI

<a id="tbl-d-10"></a>



Table D.10: Data for AI

| Question | Evidence | Section |
|:---|:---|:---|
| Are training features point-in-time correct? | Join logic and a test | <a href="../chapters/ch20-data-pipelines-for-machine-learning.md#sec_20_1_5">20.1.5</a> |
| Is training data versioned per model? | Snapshot identifiers in the model record | <a href="../chapters/ch20-data-pipelines-for-machine-learning.md#sec-versioning-training-data">20.3</a> |
| Are drift and outcomes monitored? | Monitors for inputs and predictions | <a href="../chapters/ch20-data-pipelines-for-machine-learning.md#sec-monitoring-model-data">20.5</a> |
| Is extraction tested on real documents, tables included? | Extraction tests | <a href="../chapters/ch21-building-ingestion-for-retrieval.md#sec_21_1_3">21.1.3</a>, <a href="../chapters/ch21-building-ingestion-for-retrieval.md#sec_21_1_4">21.1.4</a> |
| Do passages have stable identities and versions? | Passage keys | <a href="../chapters/ch21-building-ingestion-for-retrieval.md#sec_21_2_5">21.2.5</a> |
| Are permissions captured and trimmed at query time? | Access fields, trimming test | <a href="../chapters/ch21-building-ingestion-for-retrieval.md#sec_21_5_3">21.5.3</a>, <a href="../chapters/ch21-building-ingestion-for-retrieval.md#sec_21_5_4">21.5.4</a> |
| Do deletions in sources reach the index? | Deletion test | <a href="../chapters/ch21-building-ingestion-for-retrieval.md#sec_21_5_5">21.5.5</a>, <a href="../chapters/ch22-working-with-vector-and-search-stores.md#sec_22_1_3">22.1.3</a> |
| Is there a retrieval test set in continuous integration? | Test set and results | <a href="../chapters/ch22-working-with-vector-and-search-stores.md#sec_22_4_1">22.4.1</a>, <a href="../chapters/ch22-working-with-vector-and-search-stores.md#sec_22_4_4">22.4.4</a> |
| Is re-indexing blue-green? | Two indexes, switch procedure | <a href="../chapters/ch22-working-with-vector-and-search-stores.md#sec_22_3_2">22.3.2</a> |



<a id="sec_d_11"></a>

## D.11 Sentences That Deserve a Second Question

<a id="tbl-d-11"></a>



Table D.11: Sentences that deserve a second question

| Sentence | Second question |
|:---|:---|
| “It has never failed.” | How would you know if it had failed silently? |
| “We can always reload it.” | From what, and how long would that take? |
| “Nobody uses that table.” | What do the access logs and lineage say? |
| “The vendor handles backups.” | When did you last restore one yourself? |
| “It is only test data.” | Where did it come from? |
| “The numbers match.” | Which numbers, and with what tolerance? |
| “The template takes care of it.” | Which test fails if the template changes? |
| “It is real time.” | How many seconds, measured where? |
| “We delete it after 30 days.” | In every copy, backups and indexes included? |
| “The model will figure it out.” | What does the test set say? |

---

← [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) · [Contents](../../README.md) · [Appendix E — Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) →
