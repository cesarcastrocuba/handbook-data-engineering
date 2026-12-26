# Editorial brief — *Data Engineering Handbook*

| Field | Value |
| --- | --- |
| Status | **Proposed** — Gate 1 |
| Version | 0.1 |
| Date | 2026-12-26 |
| Repository | `handbook-data-engineering` |
| Catalog slug | `data-engineering-handbook` |
| Cross-book key | `DE` |
| Decision owner | Project owner |
| Related documents | [Outline](outline.md) · [`AGENTS.md`](../../AGENTS.md) |

## 1. Approval status

The owner asked on 2026-12-26 for a data trilogy in three levels, created its repositories and asked for a
first edition to be written and published. Merging the pull request that adds this brief and its outline
approves both (Gates 1 and 2). It approves no chapter text.

## 2. Purpose

This is the third book of a data trilogy that follows the architecture, security and AI trilogies. Its
subtitle is *Pipelines, Products and Operations*. Chapter 10 of the *Software Architecture Handbook* treats
data inside one system: storage engines, mapping, transactions, read models, events, caching and migration.
Data engineering is the discipline that moves and shapes data between systems at scale. This book covers it
at the level of the pipeline, the repository and the team: formats, ingestion, transformation, Spark and
Hadoop, streaming, orchestration, open tables, tests, contracts, data products, privacy and encryption in
code, backup drills, operation, and ingestion for retrieval and machine learning.

The *Data Governance Handbook* (key `DG`) sets the rules. The *Data Architecture Handbook* (key `DA`)
designs the stores and platforms. This book writes, tests, runs and maintains the pipelines.

The trilogy has one book per level: enterprise, solution and software. This one works at the software level,
beside the *Software Architecture Handbook*. The level orders the trilogy; it is not part of the title.

## 3. Reader and reader promise

**Primary readers:**

- data engineers and analytics engineers;
- software engineers who build pipelines or data products;
- data platform and machine learning engineers;
- technical leads and engineering managers of data teams;
- security and operations engineers who review data code.

Readers know the basics of software delivery and have worked with a database. No vendor, cloud provider or
industry is assumed.

**After reading, the reader can:**

1. choose formats and work with databases from code without surprises;
2. build ingestion, transformation, distributed, streaming and orchestrated pipelines;
3. build on open table formats and keep tables healthy;
4. test data, enforce contracts and ship data products with lineage;
5. implement masking, tokenization, encryption, deletion and restore drills;
6. build pipelines that feed machine learning, retrieval and vector stores, and operate them.

**Reader promise.** *This book teaches how to build dependable data pipelines and data products, from the
first file to the vector index.*

## 4. Scope

**In scope:**

- Foundations: Data Engineering Foundations, Data Formats and Serialization, Working with Databases from
  Code, Data Modeling in Practice;
- Building Pipelines: Ingestion, Transformation and ELT, Distributed Processing with Spark and Hadoop,
  Stream Processing, Orchestration and Workflows, Building on Open Table Formats;
- Quality, Contracts and Products: Data Testing and Quality Engineering, Data Contracts in Code, Building
  Data Products, Metadata, Lineage and Catalog Engineering, Serving Data;
- Protection and Operation: Privacy Engineering in Pipelines, Encryption and Secrets in Data Code, Backup,
  Restore and Recovery Drills, DataOps: Delivery, Observability and Cost;
- Data for AI and Evolution: Data Pipelines for Machine Learning, Building Ingestion for Retrieval, Working
  with Vector and Search Stores, Evolving Data Platforms.

**Out of scope** (linked where another book covers it):

- data policy and regulation — *Data Governance Handbook*;
- the choice of stores and platforms — *Data Architecture Handbook*;
- software design inside one system — *Software Architecture Handbook*;
- model training and machine learning theory;
- tutorials for one tool, cloud or framework.

## 5. Editorial stance

- **Vendor-neutral.** The teaching text names categories, criteria and standards. Products appear only in
  dated *Market examples* tables at the end of a unit: alphabetical, at least three vendors plus open source
  where it exists, no scores, prices or rankings, each name cited in the references.
- **Durable first.** Each chapter teaches the decision before the current technique, and dates every fact
  that will age: standards, regulation, products and study results.
- **Decision-oriented.** Every section closes with an example, a common pitfall and a decision trade-off.
- **Deeper, not repeated.** A topic that a published book covers is treated here in more depth and linked.
- **Evidence over assertion.** No invented sources, measurements or validation claims.
- **Readable.** Sentences of 25 words at most and chapters of similar length.

## 6. Structure and length

Five parts and 23 chapters, plus front matter, appendices A–H and references. The full outline is in
[`outline.md`](outline.md).

| Part | Chapters | Question |
| --- | --- | --- |
| I — Foundations | 1–4 | What does a data engineer build, with which formats and from which code? |
| II — Building Pipelines | 5–10 | How does data get in, change shape and move on time? |
| III — Quality, Contracts and Products | 11–15 | How do teams trust, agree on and reuse data? |
| IV — Protection and Operation | 16–19 | How is data protected, backed up and run in code? |
| V — Data for AI and Evolution | 20–23 | How do pipelines feed models and assistants, and how does the platform change? |

The first edition is planned to the level of the nine published books.

| Measure | Target for this book |
| --- | --- |
| Words | 170,000 or more |
| Words per chapter | 6,500 to 8,000 |
| Figures | 125 or more |
| Tables | 190 or more, at most five columns |
| Callouts | 300 or more |
| References | 160 or more |

Each chapter has five content sections of four to six units, a worked example, a chapter review and
further reading. Every unit follows *Definition · Purpose · What it includes · Why it is needed*. Every
section closes with an *Example* on the reference scenario, a *Common Pitfall* and a *Decision &
Trade-off*. Every section has at least one figure.

## 7. Reference scenario

The fictitious **mid-size omnichannel retailer** of the other trilogies, unnamed in the books: about 180
stores, 7,200 employees, 150 applications, 7.2 million customer accounts, a web shop, an app and a
marketplace. The data facts already published (EA 10, SEC 14 to 16 and 21, AIG 17, AIS 5 and 6) are
inherited. New facts are fixed in a canonical table in Appendix A.

## 8. Owner decisions

| Date | Decision | Evidence |
| --- | --- | --- |
| 2026-12-26 | A data trilogy in three levels, with storage, retention, recovery, encryption, obfuscation, every family of database, lakes and Hadoop, product tables and AI topics | Owner's message in the project thread |
| 2026-12-26 | Public repositories, created by the owner; write and publish a first edition | Owner's messages in the project thread |
