[Contents](../../README.md) · [Introduction](introduction.md) →

<a id="sec_document_control"></a>

# Document Control

<a id="tbl-0-1"></a>



Table 0.1: Document control

| Field | Value |
|:---|:---|
| Title | Data Engineering Handbook |
| Subtitle | Pipelines, Products and Operations |
| Author | Franz César Castro Cuba |
| Approver and maintainer | Franz César Castro Cuba |
| Version | 1.2.0 |
| Status | Released |
| Date | January 2027 |
| Language | English |
| License | Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) |
| Scope | The Data Engineer’s Role, Chapters <a href="../chapters/ch01-data-engineering-foundations.md#sec-data-engineering-foundations">1</a>–<a href="../chapters/ch23-evolving-data-platforms.md#sec-evolving-data-platforms">23</a>, Conclusions, Appendices <a href="../appendices/appendix-a-worked-engineering-cases.md#sec_app_a">A</a>–<a href="../appendices/appendix-i-answers-to-the-review-questions.md#sec_app_i">I</a> and References |
| Companion works | The architecture, security and AI trilogies, and the sibling data books, *Data Governance Handbook* and *Data Architecture Handbook*; all are cross-referenced rather than repeated |
| Review cycle | At least every six months, and whenever a referenced standard, specification or format publishes a new version |



<a id="B_sec_version_history_manuscr_812837511f"></a>

#### Version History

<a id="tbl-0-2"></a>



Table 0.2: Version history

| Version | Date | Summary of changes |
|:---|:---|:---|
| 1.2.0 | January 2027 | Figures and study edition: the 138 figures share one book look (grey boxes, one blue key box, bold titles over grey detail, about 9 pt text, boxes fitted to their text); 8 are drawn as DiagramForge types such as steps, cycles, timelines, bars and before-after; 72 figures that only repeated headings now carry the facts of their sections, 10 figures that contradicted their text are corrected, and no figure text prints below 8 pt. Each chapter gets a full-page reference card and a practice box, the book gets a study page and reading paths by role, and the new <a href="../appendices/appendix-i-answers-to-the-review-questions.md#sec_app_i">Appendix I</a> answers the 115 review questions. The 174 chapter tables are numbered and captioned. Origin seal on every release file (toolkit 0.54.0). |
| 1.1.1 | December 2026 | Corrections after the review of December 2026: the retailer’s Hadoop jobs (412), platform budget and order database recovery objectives now match the companion books, and Chapters <a href="../chapters/ch01-data-engineering-foundations.md#sec-data-engineering-foundations">1</a>, <a href="../chapters/ch12-data-contracts-in-code.md#sec-data-contracts-in-code">12</a> and <a href="../chapters/ch22-working-with-vector-and-search-stores.md#sec-vector-and-search-stores">22</a> correct cost, filtering and contract details, references and seven figures. |
| 1.1.0 | December 2026 | Shared library: the references, the further reading and the glossary are generated from the shared records of the handbook library, and the standards, laws and market products named in the text are linked to those records. Every chapter was reviewed: <a href="../chapters/ch21-building-ingestion-for-retrieval.md#sec-building-ingestion-retrieval">Chapter 21</a> cites the 2026 edition of the OWASP Top 10 for LLM Applications; the links to the companion cases point at the Data Engineering case site (toolkit 0.53.0). |
| 1.0.1 | December 2026 | Links within the data trilogy: 51 references to chapters of the *Data Governance Handbook* and *Data Architecture Handbook* become links. The link lock is refreshed, so the sections that the companion case site develops show the line “Developed as a case”. No other text changes. |
| 1.0.0 | December 2026 | First edition: front matter, Chapters <a href="../chapters/ch01-data-engineering-foundations.md#sec-data-engineering-foundations">1</a>–<a href="../chapters/ch23-evolving-data-platforms.md#sec-evolving-data-platforms">23</a> in five parts, Conclusions, Appendices <a href="../appendices/appendix-a-worked-engineering-cases.md#sec_app_a">A</a>–<a href="../appendices/appendix-h-glossary.md#sec_app_h">H</a> and References, written to the standard handbook profile with the omnichannel retailer reference scenario |



<a id="B_sec_maintenance_and_contrib_3ec98f394d"></a>

#### Maintenance and Contributions

The handbook follows a single-maintainer model: the maintainer is the author and final approver of all changes. Substantive changes, including the maintainer’s own, also require an independent review record before approval. The reviewer must not be the author.

- **Minor corrections**, such as typographical errors, broken references and formatting, are integrated directly.
- **Substantive changes** are published as proposals open for comments and are reviewed independently before approval.
- **Contributions** from engineers, architects and other practitioners are welcome as proposals with a short rationale and supporting sources. They are accepted under the same CC BY-SA 4.0 license.

Each release is recorded in the version history. A minor version adds or corrects content without changing the structure. A major version changes the structure or the reference scenario.

Statements that depend on a standard, specification or format name it, so that they can be rechecked when it changes. Engines, formats and services for data change within months. The text reflects the state of December 2026. Products are named only in dated tables of market examples at the end of a unit, as examples and not as recommendations. <a href="../appendices/appendix-g-standards-and-specifications.md#sec_app_g">Appendix G</a> lists the standards, specifications and formats with the chapters that use them.

<a id="B_sec_authenticity_of_this_ed_f96d9d071a"></a>

#### Authenticity of This Edition

Every file of a released edition (PDF, Word, EPUB, Markdown, the HTML and source archives and their checksums) carries an origin seal: a build-provenance attestation that GitHub records when the release workflow builds the file from the repository’s commit. The seal shows that the file came from the book’s repository and has not been changed since. To check a downloaded file, run `gh attestation verify book.pdf --repo cesarcastrocuba/handbook-data-engineering` with the GitHub CLI; the checksums in `SHA256SUMS.txt` check the bytes without it. The seal proves origin and integrity; it is not a legal signature and does not restrict copying, which the licence below allows.

<a id="B_sec_license_and_usage_notic_7443dd232c"></a>

#### License and Usage Notice

© 2026 Franz César Castro Cuba. This work is licensed under the Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0). It may be shared and adapted, including commercially, provided that appropriate credit is given and adaptations are distributed under the same license. License text: creativecommons.org/licenses/by-sa/4.0. Code samples and build scripts in the repository are licensed under the MIT License.

This handbook is a professional reference. It is not legal, regulatory, audit or contractual advice. Numeric targets and examples are illustrative and describe a fictitious company. Standards, frameworks, formats and product names cited are the property of their respective owners and appear only as labeled examples. Apache, Apache Spark, Apache Kafka, Apache Iceberg, Apache Parquet and related names are trademarks of the Apache Software Foundation. ISO and IEC standards are the property of their publishers.

---

[Contents](../../README.md) · [Introduction](introduction.md) →
