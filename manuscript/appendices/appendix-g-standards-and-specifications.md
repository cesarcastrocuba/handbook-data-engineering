← [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) · [Contents](../../README.md) · [Appendix H — Glossary of Terms and Acronyms](appendix-h-glossary.md) →

<a id="sec_app_g"></a>

# Appendix G — Standards, Specifications and Frameworks

This appendix brings together the standards, specifications, laws and frameworks that matter for building and running data pipelines. Each entry gives the edition on which the text relies, where the specification is versioned, its use and the chapters to which it belongs. An asterisk after the name marks entries that no chapter names. They complete the picture, and their numbers point to chapters on a related subject. The References give the full details of the sources that the chapters recommend.

**How to read the catalog.** *Laws* bind, within their scope. *Standards* describe requirements or guidance that can be adopted. *Specifications* define formats and protocols. *Frameworks and methods* help to ask complete questions. None of them replaces a test in your own pipeline.

**Editions.** The state is December 2026. Check the current edition before you rely on a field name, a clause or a date.

<a id="sec_g_1"></a>

## G.1 File and Message Formats

<a id="tbl-g-1"></a>



Table G.1: File and message formats

| Specification | Issuer and edition | Use in pipelines | See |
|:---|:---|:---|:---|
| <span data-source="parquet-format-spec">Apache Parquet</span> | Apache Software Foundation, format specification 2.x | Columnar files for analytical tables | <a href="../chapters/ch02-data-formats-serialization.md#sec-data-formats-serialization">2</a>, <a href="../chapters/ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">10</a> |
| <span data-source="orc-spec">Apache ORC</span> | Apache Software Foundation, specification v1 | Columnar files, common in older Hadoop estates | <a href="../chapters/ch02-data-formats-serialization.md#sec-data-formats-serialization">2</a>, <a href="../chapters/ch07-distributed-processing-spark-hadoop.md#sec-distributed-processing-spark-hadoop">7</a> |
| <span data-source="avro-spec">Apache Avro</span> | Apache Software Foundation, specification 1.12 | Row-oriented messages and files with schemas | <a href="../chapters/ch02-data-formats-serialization.md#sec-data-formats-serialization">2</a>, <a href="../chapters/ch12-data-contracts-in-code.md#sec-data-contracts-in-code">12</a> |
| <span data-source="google-protocol-buffers-documentation">Protocol Buffers</span> | Open source specification, proto3 and editions | Compact messages between services and streams | <a href="../chapters/ch02-data-formats-serialization.md#sec-data-formats-serialization">2</a> |
| JSON | IETF <span data-source="rfc-8259">RFC 8259</span> | Exchange with interfaces and partners | <a href="../chapters/ch02-data-formats-serialization.md#sec-data-formats-serialization">2</a>, <a href="../chapters/ch05-ingestion.md#sec-ingestion">5</a> |
| JSON Lines | Open convention, one JSON value per line | Logs, exports and streaming files | <a href="../chapters/ch02-data-formats-serialization.md#sec-data-formats-serialization">2</a>, <a href="../chapters/ch05-ingestion.md#sec-ingestion">5</a> |
| <span data-source="json-schema-2020-json-schema-specification">JSON Schema</span> | Draft 2020-12 | Schemas for JSON messages and files | <a href="../chapters/ch02-data-formats-serialization.md#sec-data-formats-serialization">2</a> |
| Comma-separated values | IETF <span data-source="rfc-4180">RFC 4180</span> | Delimited files from partners | <a href="../chapters/ch02-data-formats-serialization.md#sec-data-formats-serialization">2</a>, <a href="../chapters/ch05-ingestion.md#sec-ingestion">5</a> |
| <span data-source="arrow-columnar-format">Apache Arrow</span> | Apache Software Foundation, columnar format 1.x | In-memory exchange between engines and libraries | <a href="../chapters/ch02-data-formats-serialization.md#sec-data-formats-serialization">2</a>, <a href="../chapters/ch03-working-with-databases-from-code.md#sec-working-with-databases-from-code">3</a> |
| Zstandard | IETF <span data-source="rfc-8878">RFC 8878</span> | Compression codec for files and messages | <a href="../chapters/ch02-data-formats-serialization.md#sec-data-formats-serialization">2</a> |
| <span data-source="iso-8601-1">ISO 8601</span>\* | ISO 8601-1:2019 and Amd 1:2022 | Text form of dates, times and offsets | <a href="../chapters/ch02-data-formats-serialization.md#sec-data-formats-serialization">2</a>, <a href="../chapters/ch04-data-modeling-in-practice.md#sec-data-modeling-in-practice">4</a> |



<a id="sec_g_2"></a>

## G.2 Table Formats, Catalogs and Interfaces

<a id="tbl-g-2"></a>



Table G.2: Table formats, catalogs and interfaces

| Specification | Issuer and edition | Use in pipelines | See |
|:---|:---|:---|:---|
| <span data-source="iceberg-table-spec">Apache Iceberg</span> | Table G.2, format versions 1 to 3 | Open tables with snapshots and hidden partitioning | <a href="../chapters/ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">10</a>, <a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec-backup-restore-recovery-drills">18</a> |
| <span data-source="iceberg-rest-catalog-spec">Iceberg REST catalog</span> | OpenAPI description in the Iceberg project | Common interface between engines and catalogs | <a href="../chapters/ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">10</a>, <a href="../chapters/ch13-building-data-products.md#sec-building-data-products">13</a>, <a href="../chapters/ch23-evolving-data-platforms.md#sec-evolving-data-platforms">23</a> |
| Delta Lake | <span data-source="delta-transaction-log-protocol">Delta transaction log protocol</span>, Linux Foundation | Open tables with a transaction log | <a href="../chapters/ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">10</a> |
| <span data-source="apache-software-foundation-apache-hudi-documentation">Apache Hudi</span> | Apache Software Foundation, table format | Open tables tuned for upserts and incremental reads | <a href="../chapters/ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">10</a> |
| <span data-source="apache-software-foundation-apache-paimon-documentation">Apache Paimon</span> | Apache Software Foundation, table format | Open tables for streaming updates | <a href="../chapters/ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">10</a> |
| <span data-source="apache-software-foundation-arrow-database-connectivity">Arrow Database Connectivity</span> | Apache Arrow project | Columnar access to databases from code | <a href="../chapters/ch03-working-with-databases-from-code.md#sec-working-with-databases-from-code">3</a> |
| <span data-source="iso-iec-9075">SQL</span>\* | ISO/IEC 9075:2023 | Common core of query languages and dialects | <a href="../chapters/ch03-working-with-databases-from-code.md#sec-working-with-databases-from-code">3</a>, <a href="../chapters/ch06-transformation-and-elt.md#sec-transformation-and-elt">6</a> |
| <span data-source="iso-iec-39075">GQL</span> | ISO/IEC 39075:2024 | Graph query language for extraction from graph stores | <a href="../chapters/ch03-working-with-databases-from-code.md#sec-working-with-databases-from-code">3</a> |
| <span data-source="openapi-3-2">OpenAPI Specification</span>\* | OpenAPI Initiative, version 3.2, 2025 | Description of data interfaces | <a href="../chapters/ch15-serving-data.md#sec-serving-data">15</a> |
| <span data-source="asyncapi-spec">AsyncAPI</span>\* | AsyncAPI Initiative, version 3.1 | Description of event and stream interfaces | <a href="../chapters/ch08-stream-processing.md#sec-stream-processing">8</a>, <a href="../chapters/ch12-data-contracts-in-code.md#sec-data-contracts-in-code">12</a> |
| <span data-source="cloudevents-cloudevents-specification">CloudEvents</span>\* | Cloud Native Computing Foundation, version 1.0 | Common envelope for events | <a href="../chapters/ch08-stream-processing.md#sec-stream-processing">8</a>, <a href="../chapters/ch09-orchestration-and-workflows.md#sec-orchestration-and-workflows">9</a> |



<a id="sec_g_3"></a>

## G.3 Contracts, Metadata and Lineage

<a id="tbl-g-3"></a>



Table G.3: Contracts, metadata and lineage

| Specification | Issuer and edition | Use in pipelines | See |
|:---|:---|:---|:---|
| <span data-source="bitol-odcs-odps">Open Data Contract Standard</span> | Bitol project, Linux Foundation AI & Data, version 3.2 (2026) | Contracts as files with schema, quality and service levels | <a href="../chapters/ch12-data-contracts-in-code.md#sec-data-contracts-in-code">12</a> |
| <span data-source="openlineage-specification">OpenLineage</span> | Linux Foundation AI & Data, specification 2 | Lineage events for jobs, runs and data sets | <a href="../chapters/ch14-metadata-lineage-and-catalog-engineering.md#sec-metadata-lineage-catalog-engineering">14</a> |
| <span data-source="opentelemetry-specification">OpenTelemetry</span> | Cloud Native Computing Foundation, specification 1.x | Traces, metrics and logs of pipelines | <a href="../chapters/ch19-dataops-delivery-observability-and-cost.md#sec-dataops-delivery-observability-cost">19</a> |
| <span data-source="w3c-dcat-3">DCAT</span>\* | W3C Recommendation, version 3, 2024 | Data sets and services described in catalogs | <a href="../chapters/ch13-building-data-products.md#sec-building-data-products">13</a>, <a href="../chapters/ch14-metadata-lineage-and-catalog-engineering.md#sec-metadata-lineage-catalog-engineering">14</a> |
| <span data-source="preston-werner-semantic-versioning">Semantic Versioning</span> | Version 2.0.0 | Promise on the compatibility of a version | <a href="../chapters/ch12-data-contracts-in-code.md#sec-data-contracts-in-code">12</a>, <a href="../chapters/ch13-building-data-products.md#sec-building-data-products">13</a> |
| <span data-source="w3c-prov-o">PROV-O</span>\* | W3C Recommendation, 2013 | Vocabulary for provenance | <a href="../chapters/ch14-metadata-lineage-and-catalog-engineering.md#sec-metadata-lineage-catalog-engineering">14</a> |
| <span data-source="agentic-ai-foundation-2026-model-context-protocol">Model Context Protocol</span> | Agentic AI Foundation, specification of 2026-07-28 | Offering catalogs and queries to assistants and agents | <a href="../chapters/ch14-metadata-lineage-and-catalog-engineering.md#sec-metadata-lineage-catalog-engineering">14</a>, <a href="../chapters/ch15-serving-data.md#sec-serving-data">15</a>, <a href="../chapters/ch23-evolving-data-platforms.md#sec-evolving-data-platforms">23</a> |
| <span data-source="mlcommons-2026-croissant-1-1">Croissant</span>\* | MLCommons, version 1.1 | Machine-readable description of data sets for learning | <a href="../chapters/ch20-data-pipelines-for-machine-learning.md#sec-data-pipelines-machine-learning">20</a> |



<a id="sec_g_4"></a>

## G.4 Security, Privacy and Integrity

<a id="tbl-g-4"></a>



Table G.4: Security, privacy and integrity

| Standard | Issuer and edition | Use in pipelines | See |
|:---|:---|:---|:---|
| AES | NIST <span data-source="fips-197">FIPS 197</span> (2001, updated 2023) | Block cipher under most encryption at rest | <a href="../chapters/ch17-encryption-and-secrets-in-data-code.md#sec-encryption-secrets-data-code">17</a> |
| GCM and GMAC | <span data-source="nist-sp-800-38d">NIST SP 800-38D</span>, 2007 | Authenticated encryption of files and columns | <a href="../chapters/ch17-encryption-and-secrets-in-data-code.md#sec-encryption-secrets-data-code">17</a> |
| Format-preserving encryption | <span data-source="nist-sp-800-38g">NIST SP 800-38G</span>, 2016 | Encryption that keeps the form of a value | <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">16</a> |
| SIV | IETF <span data-source="rfc-5297">RFC 5297</span> | Deterministic authenticated encryption | <a href="../chapters/ch17-encryption-and-secrets-in-data-code.md#sec-encryption-secrets-data-code">17</a> |
| HMAC | IETF <span data-source="rfc-2104">RFC 2104</span> | Keyed hashing for pseudonyms and integrity | <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">16</a> |
| <span data-source="pci-dss-4-0-1">PCI DSS</span> | PCI Security Standards Council, version 4.0.1, 2024 | Card numbers unreadable where stored; scope kept out of the lake | <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">16</a> |
| TLS 1.3 | IETF <span data-source="rfc-8446">RFC 8446</span> | Encryption in transit | <a href="../chapters/ch17-encryption-and-secrets-in-data-code.md#sec-encryption-secrets-data-code">17</a> |
| Key management | <span data-source="nist-sp-800-57p1">NIST SP 800-57 Part 1</span> Rev. 5, 2020 (Rev. 6 draft, 2025) | Life of keys, crypto periods, rotation | <a href="../chapters/ch17-encryption-and-secrets-in-data-code.md#sec-encryption-secrets-data-code">17</a> |
| Media sanitization\* | <span data-source="nist-sp-800-88r2">NIST SP 800-88</span> Rev. 2, 2025 | Proof that deleted data cannot be recovered | <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">16</a>, <a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec-backup-restore-recovery-drills">18</a> |
| Information security management\* | <span data-source="iso-iec-27001">ISO/IEC 27001:2022</span> | Controls that audits of data platforms expect | <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">16</a>, <a href="../chapters/ch17-encryption-and-secrets-in-data-code.md#sec-encryption-secrets-data-code">17</a> |
| <span data-source="sigstore">Sigstore</span> | Open source project | Signing and verifying artifacts and pipeline code | <a href="../chapters/ch17-encryption-and-secrets-in-data-code.md#sec-encryption-secrets-data-code">17</a> |
| Post-quantum cryptography | NIST <span data-source="fips-203">FIPS 203</span>, 204 and 205, 2024; NIST IR 8547, 2026 | Algorithms and timetable for replacing public-key cryptography | <a href="../chapters/ch17-encryption-and-secrets-in-data-code.md#sec-encryption-secrets-data-code">17</a> |
| <span data-source="ogsp-2026-owasp-top-10">Top 10 for LLM Applications</span> | OWASP GenAI Security Project, 2026 | Risks such as prompt injection and poisoned data in retrieval | <a href="../chapters/ch21-building-ingestion-for-retrieval.md#sec-building-ingestion-retrieval">21</a> |



<a id="sec_g_5"></a>

## G.5 Laws

<a id="tbl-g-5"></a>



Table G.5: Laws

| Law | Reference | What it asks of pipelines | See |
|:---|:---|:---|:---|
| General Data Protection Regulation | <span data-source="eu-regulation-2016-679">Regulation (EU) 2016/679</span> | Lawful use, minimization, erasure in every copy | <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">16</a> |
| Data Act | <span data-source="eu-regulation-2023-2854">Regulation (EU) 2023/2854</span>, applies from September 2025 | Access to product data, switching between providers | <a href="../chapters/ch23-evolving-data-platforms.md#sec-evolving-data-platforms">23</a> |
| AI Act | <span data-source="eu-regulation-2024-1689">Regulation (EU) 2024/1689</span>, amended by Regulation (EU) 2026/1744; high-risk obligations from 2 December 2027 (Annex III) and 2 August 2028 (Annex I) | Data governance for training, validation and testing data | <a href="../chapters/ch20-data-pipelines-for-machine-learning.md#sec-data-pipelines-machine-learning">20</a> |
| NIS2 Directive\* | <span data-source="eu-directive-2022-2555">Directive (EU) 2022/2555</span> | Security and continuity measures for essential services | <a href="../chapters/ch17-encryption-and-secrets-in-data-code.md#sec-encryption-secrets-data-code">17</a>, <a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec-backup-restore-recovery-drills">18</a> |
| <span data-source="eu-regulation-2022-2554">Digital Operational Resilience Act</span>\* | Regulation (EU) 2022/2554 | Backup, restore and testing duties for financial entities | <a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec-backup-restore-recovery-drills">18</a> |



The *Data Governance Handbook* explains what these laws mean for policy. This book shows only where they reach the code: deletion, minimization, evidence and recovery.

<a id="sec_g_6"></a>

## G.6 Frameworks, Methods and Bodies of Knowledge

<a id="tbl-g-6"></a>



Table G.6: Frameworks, methods and bodies of knowledge

| Framework | Issuer and edition | Use in pipelines | See |
|:---|:---|:---|:---|
| <span data-source="kimball-2013-data-warehouse-toolkit">Dimensional modeling</span> | Kimball and Ross, 3rd edition, 2013 | Facts, dimensions, slowly changing history | <a href="../chapters/ch04-data-modeling-in-practice.md#sec-data-modeling-in-practice">4</a>, <a href="../chapters/ch06-transformation-and-elt.md#sec-transformation-and-elt">6</a> |
| <span data-source="linstedt-2015-building-scalable-data">Data Vault 2.0</span> | Linstedt and Olschimke, 2015 | Hubs, links and satellites for integration | <a href="../chapters/ch04-data-modeling-in-practice.md#sec-data-modeling-in-practice">4</a> |
| <span data-source="dama-dmbok-2r">Data Management Body of Knowledge</span> | DAMA International, 2nd edition revised, 2024 | Shared vocabulary for data management | <a href="../chapters/ch14-metadata-lineage-and-catalog-engineering.md#sec-metadata-lineage-catalog-engineering">14</a> |
| <span data-source="iso-iec-25012">Data quality model</span>\* | ISO/IEC 25012:2008 | Named dimensions of quality | <a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering">11</a> |
| Data quality\* | <span data-source="iso-8000">ISO 8000</span> series | Quality and portability of master data | <a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering">11</a> |
| Data quality for analytics and machine learning\* | <span data-source="iso-iec-5259-series">ISO/IEC 5259 series</span>, 2024–2025 | Quality measures and processes for training and analytical data | <a href="../chapters/ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering">11</a>, <a href="../chapters/ch20-data-pipelines-for-machine-learning.md#sec-data-pipelines-machine-learning">20</a> |
| Privacy information management\* | <span data-source="iso-iec-27701">ISO/IEC 27701:2025</span> | Privacy controls as a management system | <a href="../chapters/ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">16</a> |
| <span data-source="gebru-2021-datasheets-datasets">Datasheets for Datasets</span> | Gebru and others, 2021 | Documentation of training data | <a href="../chapters/ch20-data-pipelines-for-machine-learning.md#sec-data-pipelines-machine-learning">20</a> |
| <span data-source="pushkarna-2022-data-cards-purposeful">Data Cards</span> | Pushkarna and others, 2022 | Documentation of data sets for AI | <a href="../chapters/ch20-data-pipelines-for-machine-learning.md#sec-data-pipelines-machine-learning">20</a> |
| Contingency planning | <span data-source="nist-sp-800-34r1">NIST SP 800-34 Rev. 1</span>, 2010 | Recovery planning and testing | <a href="../chapters/ch18-backup-restore-and-recovery-drills.md#sec-backup-restore-recovery-drills">18</a> |

---

← [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) · [Contents](../../README.md) · [Appendix H — Glossary of Terms and Acronyms](appendix-h-glossary.md) →
