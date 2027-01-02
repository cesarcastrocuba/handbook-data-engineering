← [Introduction](introduction.md) · [Contents](../../README.md) · [1. Data Engineering Foundations](../chapters/ch01-data-engineering-foundations.md) →

<a id="sec_the_data_engineer_s_role"></a>

# The Data Engineer’s Role

A data engineer is often described by tools: someone who writes SQL, runs Spark and knows the orchestrator. The description is accurate and misleading. Tools change every few years. What stays is a responsibility that few other roles carry. A data engineer takes data that other people produce, for their own purposes, and makes it trustworthy for people who will never see the code. The engineer answers for a promise made to strangers: that the number is complete, fresh, correct and allowed.

This section describes that responsibility, how it shows in daily work, whom it involves and which habits undermine it. It does not describe a new profession. It describes software engineering applied to data that changes without asking.

<a id="B_sec_responsibilities_and_ac_0166232dcf"></a>

## Responsibilities and Accountabilities

<div class="rc2-list-group">

1.  **Sources.** Know every source, its owner and how it fails, and agree how it is read (Chapters <a href="../chapters/ch03-working-with-databases-from-code.md#sec-working-with-databases-from-code">3</a> and 5).
2.  **Pipelines.** Build ingestion, transformation, processing and orchestration that can be repeated for any period and reconciled with their sources (Chapters <a href="../chapters/ch05-ingestion.md#sec-ingestion">5</a>–<a href="../chapters/ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">10</a>).
3.  **Models.** Write down the grain, the keys and the history of every model (<a href="../chapters/ch04-data-modeling-in-practice.md#sec-data-modeling-in-practice">Chapter 4</a>).
4.  **Trust.** Test data and logic, publish contracts and stop bad data before consumers see it (Chapters <a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering">11</a> and <a href="../chapters/ch12-data-contracts-in-code.md#sec-data-contracts-in-code">12</a>).
5.  **Products.** Ship data sets as products with owners, interfaces, documentation and metrics (Chapters <a href="../chapters/ch13-building-data-products.md#sec-building-data-products">13</a>–<a href="../chapters/ch15-serving-data.md#sec-serving-data">15</a>).
6.  **Protection.** Implement masking, tokenization, encryption, deletion and access in code, as the rules require (Chapters <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">16</a> and <a href="../chapters/ch17-encryption-and-secrets-in-data-code.md#sec-encryption-secrets-data-code">17</a>).
7.  **Recovery.** Prove by drills that data can be restored to the promised point in the promised time (<a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec-backup-restore-recovery-drills">Chapter 18</a>).
8.  **Operation.** Run pipelines with delivery practices, observability, on-call and cost control (<a href="../chapters/ch19-dataops-delivery-observability-and-cost.md#sec-dataops-delivery-observability-cost">Chapter 19</a>).
9.  **Data for AI.** Feed models and assistants with point-in-time features, permitted passages and tested indexes (Chapters <a href="../chapters/ch20-data-pipelines-for-machine-learning.md#sec-data-pipelines-machine-learning">20</a>–<a href="../chapters/ch22-working-with-vector-and-search-stores.md#sec-vector-and-search-stores">22</a>).

</div>

The engineer is accountable for the pipelines and products the team owns. The data itself has an owner in the business, named by the governance function. The two kinds of ownership are written down separately, because incidents need both.

<a id="B_sec_what_the_work_looks_lik_cfbde8cd5c"></a>

## What the Work Looks Like

A typical week mixes four kinds of work. New work adds a source, a model or a product. Change work adapts pipelines to sources and consumers that have moved. Operational work answers alerts, reruns periods and investigates numbers that look wrong. Improvement work removes small files, slow jobs, unused tables and manual steps. Teams that see only the first kind fall behind on the other three, and their platforms age quickly.

The questions of the work are concrete. Which rows does this table promise, and how late can they arrive? What happens if this job runs twice? Who reads this column? How long would a restore take? What did this pipeline cost last month? An engineer who can answer them for the pipelines they own is doing the job well, whatever tools they use.

<a id="B_sec_working_with_other_peop_284370e197"></a>

## Working with Other People

<a id="tbl-0-7"></a>



Table 0.7: The data engineer’s main counterparts

| Counterpart | What the data engineer needs from them | What the data engineer gives them |
|:---|:---|:---|
| Software engineers who own sources | Notice of changes, supported interfaces | Visibility of consumers, contract tests |
| Analytics engineers and analysts | Questions, definitions, expected results | Clean, tested, documented data |
| Data owners in the business | Rules, priorities, acceptance of results | Evidence of quality, incidents, costs |
| Data architects | Store and platform designs, recovery designs | Measurements, constraints found in practice |
| Governance and privacy | Classes, retention, masking and deletion rules | Implementations and proofs of deletion |
| Security and operations | Keys, identities, recovery objectives | Drills, audit records, runbooks |
| Machine learning engineers | Feature and data needs | Reproducible training data and features |



<a id="B_sec_working_with_agents_man_706902a30b"></a>

## Working with Agents

Coding agents now write a growing share of pipeline code: models, tests, connectors and documentation. They follow conventions well when the repository states them, and they repeat mistakes when it does not. The engineer remains accountable for what is merged. Generated SQL is reviewed with the same questions as hand-written SQL: grain, keys, nulls, joins and totals. Agents that operate pipelines, such as answering alerts or backfilling periods, receive their own identities, limited rights and pools on operational sources. <a href="../chapters/ch23-evolving-data-platforms.md#sec-evolving-data-platforms">Chapter 23</a> describes agents in data engineering, and the *AI Software Engineering Handbook* treats the practice in depth.

<a id="B_sec_competencies_and_career_538dad3b79"></a>

## Competencies and Career Paths

<a id="tbl-0-8"></a>



Table 0.8: Competencies of the data engineer

| Area | Foundation | Practitioner | Lead |
|:---|:---|:---|:---|
| SQL and modeling | Writes correct queries with tests | Designs stars and incremental models | Sets modeling standards across domains |
| Programming | Writes clean scripts and modules | Builds connectors, jobs and libraries | Designs frameworks and platform interfaces |
| Distributed systems | Understands partitions and files | Tunes jobs and streams | Chooses engines and designs for scale |
| Quality and contracts | Writes data tests | Owns contracts with consumers | Builds quality into the platform |
| Protection and recovery | Follows masking and access rules | Implements encryption, deletion, drills | Designs controls with security and governance |
| Operation and cost | Answers alerts with runbooks | Owns service levels and cost of pipelines | Runs the operating model of the platform |
| People and domain | Asks good questions of owners | Agrees contracts and priorities | Shapes teams and develops engineers |



Careers branch from the practitioner level. Some engineers deepen towards platforms and distributed systems. Others move towards analytics engineering and the business. A third group moves towards machine learning and retrieval. Each path keeps the same core: data that others can trust.

<a id="B_sec_anti_patterns_manuscrip_8d24551234"></a>

## Anti-Patterns

- **The heroic fixer.** One engineer who knows every pipeline repairs every incident at night. The platform works until that person goes on holiday. Ownership, runbooks and shared knowledge replace heroism.
- **The ticket taker.** The team builds every requested extract without asking who will use it or for how long. The platform fills with data sets nobody owns. Ask for an owner and a purpose before building.
- **The tool collector.** Each problem brings a new tool, and none is mastered. Few tools, used well and chosen with written criteria, serve better.
- **The silent pipeline.** Jobs that succeed with no data, or with half the data, raise no alarm. Monitor freshness, volume and completeness, not only failures.
- **The hand edit.** A wrong number is fixed by updating a table by hand. The fix disappears at the next run, and nobody knows it happened. Fix the code or the source, and rerun the period.
- **The everlasting copy.** Data is copied “temporarily” for an analysis and kept for years with personal data inside. Every copy needs an owner and an expiry.

---

← [Introduction](introduction.md) · [Contents](../../README.md) · [1. Data Engineering Foundations](../chapters/ch01-data-engineering-foundations.md) →
