← [Document Control](document-control.md) · [Contents](../../README.md) · [The Data Engineer’s Role](data-engineer-role.md) →

<a id="sec_introduction"></a>

# Introduction

<a id="B_sec_purpose_manuscript_fron_1248837e54"></a>

## Purpose

This handbook is a practitioner reference for building and running the pipelines and products that move data between systems. Data engineering sits between those who produce data and those who use it. Its work is mostly invisible when it succeeds. A buyer sees a chart, a customer sees available stock, an assistant finds the right procedure. Behind each of them are formats, connections, jobs, tests, keys, backups and people on call.

The central observation of the book is simple. Moving data is easy. Moving it so that others can trust it, every day, at a known cost and within the rules, is not. Most methods in this book serve that difference. They borrow heavily from software engineering, and they add what data needs: attention to time, history, completeness, privacy and recovery.

<a id="B_sec_objectives_manuscript_f_303ac823e6"></a>

## Objectives

The handbook aims to help data engineers, analytics engineers and their leads:

<div class="rc2-list-group">

1.  Choose formats and work with databases from code without surprises.
2.  Build ingestion, transformation, distributed, streaming and orchestrated pipelines that can be repeated and reconciled.
3.  Build on open table formats and keep tables healthy.
4.  Test data, enforce contracts and ship data products with lineage.
5.  Implement masking, tokenization, encryption, deletion and restore drills in code.
6.  Build pipelines that feed machine learning, retrieval and vector stores.
7.  Operate all of this with delivery practices, observability and cost control.

</div>

<a id="B_sec_scope_manuscript_front__4f6f16a613"></a>

## Scope

**In scope.** Formats and serialization, databases from code and data models. Ingestion, transformation, Spark and Hadoop, stream processing, orchestration and open table formats. Tests, contracts, data products, metadata, lineage and serving. Privacy engineering, encryption and secrets, backup and restore drills, and the operation of pipelines. Pipelines for machine learning, ingestion for retrieval, vector and search stores, and the evolution of platforms.

**Out of scope.** Data policy, regulation and ownership, which the *Data Governance Handbook* covers. The choice of stores and platforms and their resilience, which the *Data Architecture Handbook* covers. Data design inside one system, which the *Software Architecture Handbook* describes in [Chapter 10](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch10-data-design.md#sec-data-design). The training of models and the theory of machine learning. Tutorials for one tool, cloud or framework, which are outdated before a book is printed.

<a id="B_sec_data_engineering_and_th_9afadaab60"></a>

## Data Engineering and the Four Trilogies

This handbook is the third book of the data trilogy, the fourth trilogy of the library. The architecture trilogy decides what an organization builds. The security trilogy protects it. The AI trilogy brings models into products and into the way software is written. The data trilogy follows the same descent, from the enterprise through the solution to the code. Its subject is the data that all the others depend on.

<a id="tbl-0-3"></a>



Table 0.3: The three books of the data trilogy

|  | Data governance | Data architecture | Data engineering (this book) |
|:---|:---|:---|:---|
| Question | Which rules apply to data, and who answers for it? | Which stores and platforms meet the needs and the rules? | How are pipelines and data products built and run? |
| Time horizon | Quarters to years | Months | Days to iterations |
| Typical artifacts | Policies, classes, retention schedules, owners | Store choices, platform designs, recovery designs | Code, tests, contracts, runbooks, drills |
| Primary readers | Data officers, owners, privacy and risk | Data and solutions architects | Data, analytics and platform engineers |



The books meet at seams. From governance come classes, retention periods, recovery objectives and rules for masking and deletion. From architecture come the stores, platforms, keys and recovery designs. This book turns them into pipelines, tests, jobs and drills, and returns measurements, incidents and costs. <a href="../appendices/appendix-c-reference-models-and-viewpoints.md#sec_c_9">Appendix C.9</a> lists the seams.

Published books of the other trilogies already treat parts of the subject at their level. The *Solutions Architecture Handbook* places data in a solution ([Chapter 9](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch09-data-architecture.md#sec_ch_9)). The *Software Architecture Handbook* designs data inside one system ([Chapter 10](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch10-data-design.md#sec-data-design)). The *Security Architecture Handbook* treats data security, cryptography and privacy ([Chapter 14](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch14-data-security-architecture.md#sec-data-security-architecture), [Chapter 15](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch15-cryptography-and-key-management.md#sec-cryptography-key-management), [Chapter 16](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch16-privacy-engineering-architecture.md#sec-privacy-engineering-architecture)) and cyber recovery ([Chapter 21](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-cyber-resilience-architecture)). The *AI Systems Architecture Handbook* treats data for AI systems and retrieval ([Chapter 5](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch05-data-architecture-for-ai-systems.md#sec-data-architecture-ai), [Chapter 6](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch06-retrieval-and-knowledge-architecture.md#sec-retrieval-knowledge)). This book goes deeper at the level of code and links back rather than repeating.

<a id="B_sec_audience_and_prerequisi_3d2fd5ef43"></a>

## Audience and Prerequisites

The primary readers are data engineers and analytics engineers. Software engineers who build pipelines will find the chapters that concern them. So will platform and machine learning engineers, technical leads and managers, and the security and operations engineers who review data code.

<a id="tbl-0-4"></a>



Table 0.4: The handbook as a reference for each role and reader

| Profile | What they use the handbook for | Start with |
|:---|:---|:---|
| Data engineer | Pipelines from source to serving | Chapters <a href="../chapters/ch01-data-engineering-foundations.md#sec-data-engineering-foundations">1</a>–<a href="../chapters/ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">10</a> |
| Analytics engineer | Models, transformations, tests, metrics | Chapters <a href="../chapters/ch04-data-modeling-in-practice.md#sec-data-modeling-in-practice">4</a>, <a href="../chapters/ch06-transformation-and-elt.md#sec-transformation-and-elt">6</a>, <a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering">11</a> and <a href="../chapters/ch15-serving-data.md#sec-serving-data">15</a> |
| Software engineer who owns a source | What consumers need from a source | Chapters <a href="../chapters/ch03-working-with-databases-from-code.md#sec-working-with-databases-from-code">3</a>, <a href="../chapters/ch05-ingestion.md#sec-ingestion">5</a> and <a href="../chapters/ch12-data-contracts-in-code.md#sec-data-contracts-in-code">12</a> |
| Data platform engineer | Engines, tables, orchestration, operation | Chapters <a href="../chapters/ch07-distributed-processing-spark-hadoop.md#sec-distributed-processing-spark-hadoop">7</a>, <a href="../chapters/ch09-orchestration-and-workflows.md#sec-orchestration-and-workflows">9</a>, <a href="../chapters/ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">10</a> and <a href="../chapters/ch19-dataops-delivery-observability-and-cost.md#sec-dataops-delivery-observability-cost">19</a> |
| Machine learning engineer | Features, training data, retrieval | Chapters <a href="../chapters/ch20-data-pipelines-for-machine-learning.md#sec-data-pipelines-machine-learning">20</a>–<a href="../chapters/ch22-working-with-vector-and-search-stores.md#sec-vector-and-search-stores">22</a> |
| Data product owner | Products, contracts, metrics | Chapters <a href="../chapters/ch12-data-contracts-in-code.md#sec-data-contracts-in-code">12</a>, <a href="../chapters/ch13-building-data-products.md#sec-building-data-products">13</a> and <a href="../chapters/ch15-serving-data.md#sec-serving-data">15</a> |
| Security or privacy engineer | Masking, encryption, deletion, secrets | Chapters <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">16</a> and <a href="../chapters/ch17-encryption-and-secrets-in-data-code.md#sec-encryption-secrets-data-code">17</a> |
| Operations or recovery lead | Backups, restores, incidents | Chapters <a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec-backup-restore-recovery-drills">18</a> and <a href="../chapters/ch19-dataops-delivery-observability-and-cost.md#sec-dataops-delivery-observability-cost">19</a> |
| Technical lead or manager | Teams, delivery, cost, evolution | Chapters <a href="../chapters/ch01-data-engineering-foundations.md#sec-data-engineering-foundations">1</a>, <a href="../chapters/ch19-dataops-delivery-observability-and-cost.md#sec-dataops-delivery-observability-cost">19</a> and <a href="../chapters/ch23-evolving-data-platforms.md#sec-evolving-data-platforms">23</a> |
| Person starting in the profession | Foundations and the lifecycle | Chapters <a href="../chapters/ch01-data-engineering-foundations.md#sec-data-engineering-foundations">1</a>–<a href="../chapters/ch06-transformation-and-elt.md#sec-transformation-and-elt">6</a> |



Readers should have experience in software delivery: version control, automated tests and reviews. They should have worked with a database and written SQL. No vendor, cloud provider or industry is assumed. Code examples use SQL, with some Python, YAML and JSON, because many people can read them. Special terms are explained where they first appear and listed in the glossary (<a href="../appendices/appendix-h-glossary.md#sec_app_h">Appendix H</a>).

<a id="B_sec_structure_of_the_handbo_09372fb5d4"></a>

## Structure of the Handbook

The chapters are grouped in five parts, each answering one question.

<a id="tbl-0-5"></a>



Table 0.5: Parts of the handbook

| Part | Chapters | Question |
|:---|:---|:---|
| I — Foundations | <a href="../chapters/ch01-data-engineering-foundations.md#sec-data-engineering-foundations">1</a>–<a href="../chapters/ch04-data-modeling-in-practice.md#sec-data-modeling-in-practice">4</a> | What does a data engineer build, with which formats and from which code? |
| II — Building Pipelines | <a href="../chapters/ch05-ingestion.md#sec-ingestion">5</a>–<a href="../chapters/ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">10</a> | How does data get in, change shape and move on time? |
| III — Quality, Contracts and Products | <a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering">11</a>–<a href="../chapters/ch15-serving-data.md#sec-serving-data">15</a> | How do teams trust, agree on and reuse data? |
| IV — Protection and Operation | <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">16</a>–<a href="../chapters/ch19-dataops-delivery-observability-and-cost.md#sec-dataops-delivery-observability-cost">19</a> | How is data protected, backed up and run in code? |
| V — Data for AI and Evolution | <a href="../chapters/ch20-data-pipelines-for-machine-learning.md#sec-data-pipelines-machine-learning">20</a>–<a href="../chapters/ch23-evolving-data-platforms.md#sec-evolving-data-platforms">23</a> | How do pipelines feed models and assistants, and how does the platform change? |



- **The Data Engineer’s Role** describes the responsibilities, competencies and anti-patterns of the role.
- **Part I (Chapters <a href="../chapters/ch01-data-engineering-foundations.md#sec-data-engineering-foundations">1</a>–<a href="../chapters/ch04-data-modeling-in-practice.md#sec-data-modeling-in-practice">4</a>)** covers the lifecycle, formats, databases from code and data models.
- **Part II (Chapters <a href="../chapters/ch05-ingestion.md#sec-ingestion">5</a>–<a href="../chapters/ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">10</a>)** covers ingestion, transformation, Spark and Hadoop, streams, orchestration and open table formats.
- **Part III (Chapters <a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering">11</a>–<a href="../chapters/ch15-serving-data.md#sec-serving-data">15</a>)** covers testing, contracts, data products, lineage and serving.
- **Part IV (Chapters <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">16</a>–<a href="../chapters/ch19-dataops-delivery-observability-and-cost.md#sec-dataops-delivery-observability-cost">19</a>)** covers privacy engineering, encryption and secrets, backup and restore, and DataOps.
- **Part V (Chapters <a href="../chapters/ch20-data-pipelines-for-machine-learning.md#sec-data-pipelines-machine-learning">20</a>–<a href="../chapters/ch23-evolving-data-platforms.md#sec-evolving-data-platforms">23</a>)** covers pipelines for machine learning, ingestion for retrieval, vector and search stores, and the evolution of platforms.
- **Conclusions** draw the principles together. **Appendices <a href="../appendices/appendix-a-worked-engineering-cases.md#sec_app_a">A</a>–<a href="../appendices/appendix-d-review-checklist.md#sec_app_d">D</a>** provide the worked cases with the canonical facts, artifact templates, reference models and a review checklist. **Appendices <a href="../appendices/appendix-e-pattern-and-anti-pattern-catalog.md#sec_app_e">E</a>–<a href="../appendices/appendix-h-glossary.md#sec_app_h">H</a>** provide patterns and anti-patterns, a decision catalog, the standards cited and the glossary. **References** list the sources.

Every chapter follows the same anatomy. It opens with when to use it and a key takeaway. Its sections are made of units that say what a concept is, what it is for, what it includes and why it is needed. Each section adds an example, a common pitfall and a decision table. A worked example with a failure, a review checklist, a chapter review and further reading close the chapter.

<a id="B_sec_how_to_use_this_handboo_f1e279ff61"></a>

## How to Use This Handbook

Rows follow the reading sequence of the handbook.

<a id="tbl-0-6"></a>



Table 0.6: Reading routes by need

| If you need to… | Start with |
|:---|:---|
| Explain what a data team builds and who owns what | <a href="../chapters/ch01-data-engineering-foundations.md#sec-data-engineering-foundations">Chapter 1</a> |
| Cut storage and make queries read less | <a href="../chapters/ch02-data-formats-serialization.md#sec-data-formats-serialization">Chapter 2</a> |
| Read from a busy database without hurting it | <a href="../chapters/ch03-working-with-databases-from-code.md#sec-working-with-databases-from-code">Chapter 3</a> |
| Build a model that people can sum without asking | <a href="../chapters/ch04-data-modeling-in-practice.md#sec-data-modeling-in-practice">Chapter 4</a> |
| Bring two hundred sources onto one approach | <a href="../chapters/ch05-ingestion.md#sec-ingestion">Chapter 5</a> |
| Turn long scripts into tested models | <a href="../chapters/ch06-transformation-and-elt.md#sec-transformation-and-elt">Chapter 6</a> |
| Speed up a slow distributed job | <a href="../chapters/ch07-distributed-processing-spark-hadoop.md#sec-distributed-processing-spark-hadoop">Chapter 7</a> |
| Deliver results within seconds | <a href="../chapters/ch08-stream-processing.md#sec-stream-processing">Chapter 8</a> |
| Stop jobs from running on incomplete data | <a href="../chapters/ch09-orchestration-and-workflows.md#sec-orchestration-and-workflows">Chapter 9</a> |
| Give files in a lake transactions and history | <a href="../chapters/ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">Chapter 10</a> |
| Stop bad data before consumers see it | <a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering">Chapter 11</a> |
| Agree a change with fourteen consumers | <a href="../chapters/ch12-data-contracts-in-code.md#sec-data-contracts-in-code">Chapter 12</a> |
| Ship data as a product | <a href="../chapters/ch13-building-data-products.md#sec-building-data-products">Chapter 13</a> |
| Find who reads a column | <a href="../chapters/ch14-metadata-lineage-and-catalog-engineering.md#sec-metadata-lineage-catalog-engineering">Chapter 14</a> |
| Make every report show the same number | <a href="../chapters/ch15-serving-data.md#sec-serving-data">Chapter 15</a> |
| Erase a customer everywhere | <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">Chapter 16</a> |
| Rotate keys without stopping pipelines | <a href="../chapters/ch17-encryption-and-secrets-in-data-code.md#sec-encryption-secrets-data-code">Chapter 17</a> |
| Prove that a restore works | <a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec-backup-restore-recovery-drills">Chapter 18</a> |
| Release daily and know what pipelines cost | <a href="../chapters/ch19-dataops-delivery-observability-and-cost.md#sec-dataops-delivery-observability-cost">Chapter 19</a> |
| Give a model the features it was trained on | <a href="../chapters/ch20-data-pipelines-for-machine-learning.md#sec-data-pipelines-machine-learning">Chapter 20</a> |
| Build an index over documents in storage | <a href="../chapters/ch21-building-ingestion-for-retrieval.md#sec-building-ingestion-retrieval">Chapter 21</a> |
| Change an embedding model without losing quality | <a href="../chapters/ch22-working-with-vector-and-search-stores.md#sec-vector-and-search-stores">Chapter 22</a> |
| Retire an old tool and keep what matters | <a href="../chapters/ch23-evolving-data-platforms.md#sec-evolving-data-platforms">Chapter 23</a> |
| Review a pipeline, a product or a platform | <a href="../appendices/appendix-d-review-checklist.md#sec_app_d">Appendix D</a> |



<a id="B_sec_conventions_manuscript__75c5338a5e"></a>

## Conventions

**Normative language.** *Must* marks a condition without which the stated claim does not hold. *Should* marks a recommended default that may be overridden with a recorded reason. *May* marks an option.

**Data set, table and product.** A data set is any named collection of data with an owner. A table is a data set with a schema in a store or a table format. A data product is a data set published for consumers with a contract, an owner and service levels, as <a href="../chapters/ch13-building-data-products.md#sec-building-data-products">Chapter 13</a> describes.

**Numbers.** All figures of the reference scenario are illustrative. They show how to reason and must be measured again in each organization. Technical defaults, such as file sizes or partition counts, are starting points that depend on engines and versions.

**Code.** Examples are short and use open libraries, such as Arrow, PySpark, <span data-source="openlineage-specification">OpenLineage</span> and the Python `cryptography` package, or plain Python. The Python and SQL examples were parsed, and most were run on test data. They show a structure and leave out logging, configuration and error handling that production needs. SQL uses a neutral dialect; engines differ in details. Calls to a store or key service are passed in as functions, so that no product is assumed.

**Figures.** Boxes are components, data sets or steps; diamonds are decisions; notes carry the facts of a worked example. Solid arrows show the main flow of data or control. Dashed arrows show a secondary path: in worked examples, the failure and its fix; elsewhere, an occasional flow named by its label. Dotted lines show optional or asynchronous links. The blue box marks the element under discussion: in worked examples, the point where the failure entered or the fix the example turns on. Figures are sized so that their text prints at 8 points or more.

**Products.** The teaching text names categories, criteria and standards. Products appear only in tables captioned *Market examples of … (December 2026)* at the end of a unit. They are listed alphabetically, with no scores, prices or rankings, and each name is cited in the references.

**Cross-references.** References such as “<a href="../chapters/ch06-transformation-and-elt.md#sec-transformation-frameworks">Section 6.2</a>” point within this handbook. References to the books of the other trilogies name the book and link to the exact section in its published edition. References to the sibling data books name the book, the chapter and its title; they become keyed links once all three books are listed in the library.

**Sources.** Each chapter lists its further reading. The References bring all sources together.

<a id="B_sec_reference_scenario_manu_7393a6c2e6"></a>

## Reference Scenario

All handbooks of the four trilogies use the same organization. It is a fictitious, mid-size omnichannel retailer, described in the *Enterprise Architecture Handbook*. For this book, the following assumptions matter:

- The retailer sells through about 180 own stores, about 40 stores of an acquired chain and 62 franchise stores. It also sells through a web shop, a mobile app and a marketplace, in nine countries, with about 7,200 staff. It has about 7.2 million customer accounts and about 4.6 million loyalty members.
- Its data estate holds about 2.1 petabytes. Around 200 sources feed the data platform, and about 310 database instances run on nine engines.
- A chief data officer leads the data function. It has a governance office of five, a central data platform team of 14 and about 30 data engineers in the domains. The platform budget of about 4.2 million euros a year covers the platform team, tools and compute; domains pay their own engineers.
- The direction is one cloud lakehouse on open table formats and one reporting tool. An on-premises warehouse and a Hadoop cluster from the online division are being retired. Available stock is the first enterprise data product, with a freshness of 60 seconds.
- A store knowledge assistant answers questions from a library of about 38,000 procedures, indexed from storage.

Each chapter develops one step in this environment and shows at least one failure. Most of the rules in this book were derived from one. <a href="../appendices/appendix-a-worked-engineering-cases.md#sec_app_a">Appendix A</a> assembles the examples into cases and lists the canonical facts.

---

← [Document Control](document-control.md) · [Contents](../../README.md) · [The Data Engineer’s Role](data-engineer-role.md) →
