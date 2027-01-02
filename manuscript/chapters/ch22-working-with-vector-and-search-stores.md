← [21. Building Ingestion for Retrieval](ch21-building-ingestion-for-retrieval.md) · [Contents](../../README.md) · [23. Evolving Data Platforms](ch23-evolving-data-platforms.md) →

<a id="sec-vector-and-search-stores"></a>

# 22. Working with Vector and Search Stores

A vector store looks simple from the outside. Write vectors, ask for the nearest ones, get passages back. In production, the details decide everything. How are records updated without duplicates? Which filters run before the similarity search and which after? What happens when the embedding model changes and every vector becomes obsolete? How does anyone know whether retrieval got better or worse after a change? The *AI Systems Architecture Handbook* ([Section 6.2](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch06-retrieval-and-knowledge-architecture.md#sec-embeddings-indexes)) chooses retrieval designs and stores. The *Data Architecture Handbook*, [Chapter 9 (Vector Databases and Indexes)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch09-vector-databases-and-indexes.md#sec-vector-databases-indexes), places vector and search stores among the other store families. This chapter covers the engineering work: writing to vector stores, queries with filters and hybrid search, re-indexing when embedding models change, testing retrieval and managing performance and cost. It closes with the retailer’s change of embedding model for the store assistant.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - You load embeddings into a vector or search store and must keep them current.
> - Retrieval quality changes after releases, and nobody can say why.
> - Filters by permission, language or date give unexpected or slow results.
> - An embedding model will be retired or replaced.
> - The bill for the vector store grows faster than the number of documents.

> [!TIP]
>
> ### Key Takeaway
>
> Treat a vector index as a derived table: rebuildable from versioned sources, tested with a fixed question set, and replaced by switching aliases rather than edited in place.

<a id="sec-writing-to-vector-stores"></a>

## 22.1 Writing to Vector Stores

Writing vectors is easy. Writing them so that the index stays correct through updates, deletions and failures takes the same discipline as writing any table (<a href="#fig-22-1">Figure 22.1</a>).



<a id="fig-22-1"></a>

![Records in a vector store: identity, vector, text and metadata, with the retailer’s example](../../assets/diagrams/rendered/ch22-write.png)

*Figure 22.1: Records in a vector store: identity, vector, text and metadata, with the retailer’s example*



<a id="sec_22_1_1"></a>

### 22.1.1 The Record

**Definition.** A record in a vector store is a unit of retrieval: an identifier, one or more vectors, the passage text and metadata.

**Purpose.** Its design decides what can be updated, filtered and returned.

**What it includes.** A stable identifier derived from document and position, as <a href="ch21-building-ingestion-for-retrieval.md#sec-building-ingestion-retrieval">Chapter 21</a> describes. A vector with a known dimension and model version. The passage text, or a reference to it, for returning to the model. Metadata fields for filtering: document type, language, store type, validity dates and permissions. Fields for lineage: source document, version and ingestion run. Some stores hold several vectors per record, such as text and image embeddings.

**Why it is needed.** A record without a stable identifier cannot be updated or deleted precisely. A record without metadata cannot be filtered. A record without a model version cannot be checked for compatibility. Each field prevents a class of failure.

<a id="sec_22_1_2"></a>

### 22.1.2 Upserts and Idempotency

**Definition.** An upsert inserts a record if its identifier is new and replaces it if it exists; idempotency means that repeating a write gives the same result.

**Purpose.** They make writes safe to retry and to repeat.

**What it includes.** Writes by identifier, never by append only. Retries after timeouts without creating duplicates. Batch writes sized to the store’s limits. Confirmation of each batch, with failed records retried or quarantined. The same principles as idempotent ingestion in <a href="ch05-ingestion.md#sec-ingestion">Chapter 5</a>, applied to indexes.

**Why it is needed.** Networks fail, and pipelines retry. If writes append, every retry adds a duplicate passage. Duplicates crowd out other results and skew evaluation. Upserts by identifier make retries harmless.

<a id="sec_22_1_3"></a>

### 22.1.3 Deletes and Tombstones

**Definition.** Deletes remove records from a vector store; tombstones are markers that record a deletion until the store physically removes the data.

**Purpose.** They keep deleted content out of results and eventually out of storage.

**What it includes.** Deletes by record identifier or by document identifier for all its passages. Stores that mark deleted records and compact later, which affects storage and sometimes performance. Verification that deleted records no longer appear in queries. Deletion requests for personal data, as <a href="ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">Chapter 16</a> describes, reaching every index. Periodic reconciliation with sources to catch missed deletions.

**Why it is needed.** Many vector pipelines write and never delete. Over months, indexes fill with passages from withdrawn documents. Assistants quote them with confidence. Deletes are as important as writes.

<a id="sec_22_1_4"></a>

### 22.1.4 Consistency and Visibility

**Definition.** Consistency and visibility describe when a write becomes visible to queries and whether queries see a consistent state.

**Purpose.** They determine whether users see partial updates during ingestion.

**What it includes.** Stores with eventual consistency, where new records appear after a delay. Refresh intervals in search engines, which make writes visible periodically. Bulk loads that are visible only after completion. Alias switches that change a whole index at once. Tests that measure the delay from write to visibility, which counts toward the freshness objective of <a href="ch21-building-ingestion-for-retrieval.md#sec-building-ingestion-retrieval">Chapter 21</a>.

**Why it is needed.** An engineer who tests a write and queries immediately may see nothing and assume failure. A user may see half of a re-ingested document. Knowing the store’s visibility model avoids both confusion and inconsistent answers.

<a id="sec_22_1_5"></a>

### 22.1.5 Index Build and Tuning Parameters

**Definition.** Index build and tuning parameters are settings of approximate nearest neighbor indexes that trade speed, memory and recall.

**Purpose.** They decide how fast queries are and how often the true nearest neighbors are found.

**What it includes.** Graph-based indexes with parameters for connections per node and search breadth. Partition-based indexes with numbers of partitions and partitions searched. Quantization that compresses vectors to save memory at some cost in precision. Build time and memory during index construction. Parameters set by testing recall and latency on the company’s own data, not by defaults alone.

**Why it is needed.** Default settings may give fast answers that miss a fifth of the best passages. Settings tuned for perfect recall may need too much memory. Measuring both on real queries finds the balance the use case needs.

<a id="sec_22_1_6"></a>

### 22.1.6 Multi-Tenancy and Collections

**Definition.** Multi-tenancy and collections are the ways a vector store separates data for different uses, audiences or customers.

**Purpose.** They keep data apart where it must be and together where it helps.

**What it includes.** Separate collections or indexes per use case, such as procedures and product search. Partitions or namespaces per tenant, such as country, where data must not mix. Metadata filters for finer separation within a collection. Limits and quotas per collection. Choice guided by security needs, query patterns and the store’s limits on collection count.

**Why it is needed.** Putting every use in one collection makes filters carry the whole burden of separation, and one wrong filter leaks data. Putting every small audience in its own collection multiplies management. The choice is a design decision with security consequences.

<a id="tbl-22-1"></a>



Table 22.1: Safe patterns for index operations

| Operation | Safe pattern | Failure if ignored |
|:---|:---|:---|
| Insert or update | Upsert by stable identifier | Duplicates on retry |
| Delete | By identifier, verified, reconciled | Withdrawn content in answers |
| Full rebuild | New index, alias switch | Partial results during rebuild |
| Model change | New index, re-embed all | Mixed vector spaces |
| Tuning | Measured recall and latency | Fast but incomplete results |



**Example.** The retailer’s product search index for the web shop was loaded by appending new vectors each night. After two months, about 18 % of records were duplicates of products whose descriptions had changed. Search results showed the same product two or three times. The team switched to upserts by product variant identifier and added a delete step for retired products. A one-time rebuild removed the duplicates. Click-through on search results rose by about 6 %.

> [!WARNING]
>
> ### Common Pitfall
>
> Append-only vector loads. Pipelines that only append create duplicates on every update and retry. Use upserts by stable identifier and delete records whose sources are gone.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how separation between audiences is achieved.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Metadata filters in one collection | Many small audiences, shared content | Flexible; a wrong filter leaks data |
> | Partitions or namespaces per tenant | Strict separation by country or customer | Clear boundaries; more to manage |
> | Separate collections per use case | Different schemas or models | Clean; duplication of shared content |

<a id="sec-queries-filters-hybrid"></a>

## 22.2 Queries, Filters and Hybrid Search

A retrieval query combines meaning, words and constraints. Getting the combination right matters more than the choice of store (<a href="#fig-22-2">Figure 22.2</a>).



<a id="fig-22-2"></a>

![Hybrid retrieval with filters, fusion and reranking](../../assets/diagrams/rendered/ch22-hybrid.png)

*Figure 22.2: Hybrid retrieval with filters, fusion and reranking*



<a id="sec_22_2_1"></a>

### 22.2.1 Similarity Search

**Definition.** Similarity search finds records whose vectors are closest to a query vector by a distance or similarity measure.

**Purpose.** It finds passages that mean the same as the question even when they use other words.

**What it includes.** The query embedded with the same model and version as the index. A similarity measure matching the model, such as cosine similarity or dot product. A number of results, often called top k, chosen by testing. Approximate search for speed, with recall measured. Similarity thresholds used with care, since scores are not comparable across models or queries.

**Why it is needed.** Similarity search is what makes “freezer beeps” find “temperature alarm on low-temperature cabinets”. It also finds passages that are similar but wrong, such as the procedure for a different cabinet type. That is why it is rarely used alone.

<a id="sec_22_2_2"></a>

### 22.2.2 Keyword Search

**Definition.** Keyword search finds records that contain the query’s words, ranked by statistical relevance measures such as BM25.

**Purpose.** It finds exact terms that similarity search may blur.

**What it includes.** Inverted indexes on passage text, headers and enrichment fields. Analysers for each language: tokenization, stemming and synonyms. Exact matches on codes, product numbers and error codes. Field weights, such as titles counted more than body text. Fast and explainable results.

**Why it is needed.** A question with an error code such as “E17” needs the passage that contains “E17”. Similarity search may return passages about other error codes that look alike. Keyword search finds the exact match.

<a id="sec_22_2_3"></a>

### 22.2.3 Hybrid Search and Fusion

**Definition.** Hybrid search runs similarity and keyword searches and combines their results into one ranking.

**Purpose.** It captures both meaning and exact terms.

**What it includes.** Two queries over the same records with the same filters. Fusion methods such as reciprocal rank fusion, which combine ranks rather than raw scores. Weights between the two, tuned by testing. Stores that run hybrid queries natively, or pipelines that merge results from two systems. Tests that compare vector-only, keyword-only and hybrid retrieval. Some stores also hold learned sparse vectors, which weight terms by meaning, or several vectors per passage for late interaction. Both sit between keyword and dense search. They raise storage and must be tested like any other method.

**Why it is needed.** In many evaluations, hybrid search outperforms either method alone. The gain is largest for questions that mix concepts with exact terms, which are common in operational documents.

<a id="sec_22_2_4"></a>

### 22.2.4 Filters before and after Search

**Definition.** Pre-filtering applies metadata conditions before the nearest neighbor search; post-filtering applies them to its results.

**Purpose.** The choice decides whether filtered queries return enough relevant results and whether hidden records can influence them.

**What it includes.** Pre-filtering restricts the search to permitted records, which is required for permissions. Post-filtering searches everything and drops records afterwards, which can leave too few results when filters are selective. Stores that integrate filtering into the index search. Performance testing of selective filters, such as a small store type. Permission filters always pre-filtered, as <a href="ch21-building-ingestion-for-retrieval.md#sec-building-ingestion-retrieval">Chapter 21</a> requires.

The query below is illustrative and follows no product’s syntax.

``` json
{
  "search": "what does E17 mean on the oven",
  "vector": {"field": "embedding", "k": 40},
  "filter": {"allowed_groups": {"any_of": ["store-staff", "country-es"]},
             "trust_tier": "curated"},
  "fusion": "reciprocal_rank",
  "rerank": {"top": 40},
  "top": 10
}
```

**Why it is needed.** Take a user who can see 2 % of documents. A post-filtered query may return two results out of ten requested, or none. Pre-filtering keeps results to permitted records. With very selective filters, graph indexes may lose recall or switch to exhaustive search, so test latency and recall per role. For permissions, post-filtering also risks leaks through logs and caches.

<a id="sec_22_2_5"></a>

### 22.2.5 Reranking

**Definition.** Reranking reorders an initial set of retrieved passages with a more precise model that reads the question and each passage together.

**Purpose.** It improves the order of the final passages given to the language model.

**What it includes.** Retrieval of a larger candidate set, such as 40 passages. A cross-encoder or reranking model that scores each pair of question and passage. Selection of the top few, such as 5 to 10, for the model. Added latency and cost per query. Rerankers offered as services or as open-weight models run in house.

**Why it is needed.** Initial retrieval is fast but coarse. A reranker reads more carefully and puts the best passage first. Language models use the first passages most, so better order often means better answers.

<a id="sec_22_2_6"></a>

### 22.2.6 Query Rewriting

**Definition.** Query rewriting transforms the user’s question before retrieval, for example by expanding, clarifying or splitting it.

**Purpose.** It closes gaps between how users ask and how documents are written.

**What it includes.** Expansion with synonyms or related terms. Rewriting conversational follow-ups into standalone questions, such as “and for freezers?” into a full question. Splitting compound questions into parts. Generating hypothetical answers whose embeddings find similar passages. Logging of original and rewritten queries for evaluation.

**Why it is needed.** Users ask in short, conversational ways. Documents are written formally. Rewriting helps them meet. It also adds latency and can distort questions, so it is tested like any other step.

<a id="tbl-22-2"></a>



Table 22.2: Market examples of vector stores (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Vectors in existing databases | <span data-product="mongodb-atlas-vector-search">MongoDB Vector Search</span>, <span data-product="oracle-ai-vector-search">Oracle AI Vector Search</span>, <span data-product="pgvector">pgvector for PostgreSQL</span> | Vectors beside operational data; filters with joins; limits at very large scale |
| Search engines with vectors | <span data-product="elasticsearch">Elasticsearch</span>, <span data-product="opensearch">OpenSearch</span>, <span data-product="vespa">Vespa</span> | Keyword and vector search in one engine; hybrid queries native |
| Dedicated vector databases | <span data-product="chroma">Chroma</span>, <span data-product="lancedb">LanceDB</span>, <span data-product="milvus">Milvus</span>, <span data-product="pinecone">Pinecone</span>, <span data-product="qdrant">Qdrant</span>, <span data-product="weaviate">Weaviate</span> | Built for vectors at scale; filtering and hybrid support vary |
| Managed vector storage and search services | <span data-product="amazon-s3-vectors">Amazon S3 Vectors</span>, <span data-product="azure-ai-search">Azure AI Search</span>, <span data-product="google-vector-search">Vector Search in Gemini Enterprise Agent Platform</span> (Google Cloud) | Managed, close to that cloud’s storage and models |
| Rerankers | <span data-product="bge-reranker">BGE reranker</span>, <span data-product="cohere-rerank">Cohere Rerank</span>, Voyage AI (MongoDB) rerankers | Service or open weights; added latency per query |



Examples, not recommendations; check the provider’s current documentation.

<a id="tbl-22-3"></a>



Table 22.3: Retrieval methods

| Method | Strength | Weakness | Use |
|:---|:---|:---|:---|
| Vector search | Meaning, synonyms | Exact terms, codes | Natural language questions |
| Keyword search | Exact terms, explainable | Vocabulary gaps | Codes, names, rare terms |
| Hybrid with fusion | Both | Two queries, tuning | Default for documents |
| Reranking | Precise order | Latency, cost | Final selection |
| Query rewriting | Conversational questions | Can distort | Assistants with dialogue |



**Example.** The retailer’s store assistant began with vector search only. Questions with equipment error codes failed often: “what does E17 mean on the oven?” returned passages about other codes. The team enabled hybrid search in the same index with reciprocal rank fusion. They added a reranker on the top 40 candidates. On the 120 pre-launch questions, recall at 10 rose from 0.77 to 0.84. Questions with codes went from 52 % to 91 % answered correctly.

> [!WARNING]
>
> ### Common Pitfall
>
> Post-filtering permissions. Dropping unauthorized results after the search can return too few results and lets hidden records influence ranking and logs. Apply permission filters inside the search.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the retrieval method for a document index.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Vector search only | Short natural language questions, few exact terms | Simple; misses codes and names |
> | Hybrid search with fusion | Operational documents with codes and terms | Better recall; tuning of weights |
> | Hybrid plus reranking | Answer quality matters more than latency | Best order; added latency and cost |

<a id="sec-reindexing-model-changes"></a>

## 22.3 Re-Indexing and Embedding Model Changes

Embedding models improve, and providers retire old ones. Each change makes every stored vector obsolete. Re-indexing must be planned like a migration (<a href="#fig-22-3">Figure 22.3</a>).



<a id="fig-22-3"></a>

![Blue-green re-indexing for an embedding model change](../../assets/diagrams/rendered/ch22-bluegreen.png)

*Figure 22.3: Blue-green re-indexing for an embedding model change*



<a id="sec_22_3_1"></a>

### 22.3.1 Why Vectors Expire

**Definition.** Vector expiry is the loss of usefulness of stored vectors when the model that produced them is replaced or retired.

**Purpose.** Recognizing it makes model changes a planned event.

**What it includes.** Vectors from different models are not comparable; a query embedded with a new model cannot search an index built with an old one. Provider retirements with months of notice. New models with better quality, languages or lower cost. Changes in dimension that need a new index schema. Changes to chunking or headers that also require re-embedding, as <a href="ch21-building-ingestion-for-retrieval.md#sec-building-ingestion-retrieval">Chapter 21</a> describes.

**Why it is needed.** A team that ignores model retirements learns of them when queries fail. A team that tracks them can test the new model, budget the re-embedding and switch calmly.

<a id="sec_22_3_2"></a>

### 22.3.2 Blue-Green Re-Indexing

**Definition.** Blue-green re-indexing builds a new index with the new model beside the live index and switches traffic when it is ready and tested.

**Purpose.** It changes models without downtime and with a way back.

**What it includes.** A new index with the new schema and model. Full re-embedding of all passages from the versioned sources. Incremental changes applied to both indexes during the build, so that the new index is current at switch time. Evaluation on the test set. A switch of the alias or configuration that queries use. The old index kept for a rollback period, then removed.

**Why it is needed.** Re-embedding in place leaves a mixed index for hours or days, with some vectors from each model. Results during that time are unpredictable. Blue-green keeps each index consistent and makes rollback a switch.

<a id="sec_22_3_3"></a>

### 22.3.3 Dual Writes during Migration

**Definition.** Dual writes are the writing of changes to both old and new indexes while the new one is being built and evaluated.

**Purpose.** They keep the new index current so that switching loses no changes.

**What it includes.** The ingestion pipeline writes each change to both indexes, with each model’s embedding. A marker of where the full build started, so that changes after it are not missed. Monitoring of both indexes for errors. A plan for stopping dual writes after the switch and rollback period. Cost of double embedding for changed passages during the migration.

**Why it is needed.** A new index built from a snapshot of sources misses every change made during the build. If the build takes a day, the switch brings back a day of staleness. Dual writes close that gap.

<a id="sec_22_3_4"></a>

### 22.3.4 Re-Embedding Cost and Time

**Definition.** Re-embedding cost and time are the money and duration needed to compute new vectors for every passage.

**Purpose.** They let teams plan and budget model changes.

**What it includes.** Number of passages and tokens. Price per token or hardware hours. Throughput limits and batch interfaces. Time for index build and tuning. Evaluation time. A rule of thumb from the first full load, adjusted for the new model’s speed and price. Approval by the index owner for runs above a threshold.

**Why it is needed.** A model change for a small index costs little. For millions of passages, interface fees stay modest; time, throughput limits and evaluation dominate. Knowing the numbers lets teams time changes, for example after a peak season.

<a id="sec_22_3_5"></a>

### 22.3.5 Deciding Whether to Change Models

**Definition.** Deciding whether to change models is the evaluation of a new embedding model against the current one on the company’s own data.

**Purpose.** It prevents changes that cost money and do not improve retrieval.

**What it includes.** Public benchmarks as a first filter. Evaluation on the company’s test set, as the next section describes. Comparison of recall, ranking quality and latency. Language coverage for all countries served. Cost per query and per re-embedding. Data location and license terms. A decision recorded with the results.

**Why it is needed.** A model at the top of a public leaderboard may do worse on retail procedures in five languages. Only the company’s own test set says whether a change helps. Many changes are worth it; some are not.

<a id="tbl-22-4"></a>



Table 22.4: Steps of an embedding model change

| Step | Duration (example) | Risk if skipped |
|:---|:---|:---|
| Test new model on test set | 1-2 days | Change without benefit |
| Build new index (full re-embed) | Hours to days | n/a |
| Dual writes during build | Duration of build | New index stale at switch |
| Evaluate both indexes | 1 day | Worse retrieval goes live |
| Switch alias | Minutes | n/a |
| Keep old index for rollback | 1-2 weeks | No way back |



**Example.** A provider announced the retirement of the embedding model used by the retailer’s product search, with six months’ notice. The team tested two candidate models on 500 product search queries in five languages. One improved recall in four languages but was worse in Portuguese. The other improved all five. The team re-embedded 240,000 product variants into a new index over a weekend, with dual writes for changes. After a two-week rollback period, the old index was dropped.

> [!WARNING]
>
> ### Common Pitfall
>
> Re-embedding in place. Replacing vectors one by one in the live index mixes two vector spaces for hours or days. Build a new index, dual-write changes, evaluate and switch.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how an embedding model change is carried out.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Blue-green with dual writes | Live index with frequent changes | No downtime, current at switch; double cost during build |
> | Blue-green from a snapshot, short freeze | Few changes, short build | Simpler; brief staleness |
> | Rebuild in place during a maintenance window | Small internal index | Simplest; downtime and no easy rollback |

*Developed as a case:* [An index that remembers what was withdrawn](https://cesarcastrocuba.github.io/docforge-data-engineering/site/procedures-index/index.html).

<a id="sec-testing-retrieval"></a>

## 22.4 Testing Retrieval

Retrieval quality must be measured, or every change is a guess. A fixed question set with known answers turns retrieval into something that can be tested like code (<a href="#fig-22-4">Figure 22.4</a>).



<a id="fig-22-4"></a>

![A retrieval test set and the metrics it produces, with the retailer’s example](../../assets/diagrams/rendered/ch22-evalset.png)

*Figure 22.4: A retrieval test set and the metrics it produces, with the retailer’s example*



<a id="sec_22_4_1"></a>

### 22.4.1 Building a Test Set

**Definition.** A retrieval test set is a versioned collection of questions with the passages or documents judged relevant for each.

**Purpose.** It is the fixed yardstick against which every retrieval change is measured.

**What it includes.** Questions sampled from real usage logs, with personal data removed, plus questions written by domain experts for important cases. Relevant passages judged by experts, with grades where useful. Coverage of languages, document types, user roles and hard cases such as codes. Size enough for stable results, often a few hundred questions. Versioning and periodic refresh, keeping a stable core for trends.

**Why it is needed.** Without a test set, teams judge changes by trying a few questions they remember. Those questions are rarely representative. A test set of 300 real questions shows whether a change helps most users.

<a id="sec_22_4_2"></a>

### 22.4.2 Retrieval Metrics

**Definition.** Retrieval metrics are measures of how well a system finds and ranks relevant passages.

**Purpose.** They summarize test results in numbers that can be compared and tracked.

**What it includes.** Recall at k: share of all relevant passages for a question that appear in the top k, averaged over questions. Hit rate at k is the share of questions with a relevant passage in the top k. Retrieval work often calls it recall, loosely. Precision at k: share of the top k that are relevant. Mean reciprocal rank: how high the first relevant result appears. Normalized discounted cumulative gain: quality of the whole ranking with graded relevance. Metrics per segment, such as language or role, to find weak spots. The retailer’s figures in this chapter are recall at 10 as defined above, over one to three relevant passages per question.

**Why it is needed.** One overall number hides problems. Recall may rise overall while it falls for Portuguese or for questions with codes. Metrics per segment show who a change helps and who it hurts.

<a id="sec_22_4_3"></a>

### 22.4.3 End-to-End Answer Evaluation

**Definition.** End-to-end answer evaluation judges the final answers of an assistant, not only the passages retrieved.

**Purpose.** It checks that good retrieval leads to good answers.

**What it includes.** Grading of answers for correctness, completeness and faithfulness to the retrieved passages. Graders who are experts, or language models used as judges with checked agreement against experts. Checks for citations: does each claim cite a passage that supports it? Separate measurement of retrieval and generation, so that failures can be attributed. The *AI Software Engineering Handbook*, <a href="ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">Chapter 10</a> (Testing and Evaluation in Code), treats evaluation of AI applications in depth.

**Why it is needed.** Retrieval can find the right passage and the model can still answer wrongly. Evaluating answers shows that. Evaluating retrieval separately shows whether the fault lies in finding or in answering.

<a id="sec_22_4_4"></a>

### 22.4.4 Retrieval Tests in Continuous Integration

**Definition.** Retrieval tests in continuous integration run the test set on every change to ingestion, chunking, embeddings or query logic.

**Purpose.** They catch regressions before release.

**What it includes.** A test job that rebuilds a small index or queries a staging index with the changed pipeline. Metrics compared with the current release. Thresholds that block merges when metrics drop beyond tolerance. Reports in the pull request, by segment. Cost controls, such as a sampled subset for every change and the full set for releases.

**Why it is needed.** A change to a text cleaner can silently reduce recall by removing words that matter. Without automated tests, the drop is found by users weeks later. A test in the pull request finds it in minutes.

<a id="sec_22_4_5"></a>

### 22.4.5 Monitoring Retrieval in Production

**Definition.** Monitoring retrieval in production tracks signals of retrieval quality from real use.

**Purpose.** It shows how retrieval performs on questions the test set does not contain.

**What it includes.** Queries with no or few results. Low similarity scores for top results. User feedback on answers. Questions that lead to follow-ups or rephrasing. Sampled questions reviewed by experts and added to the test set. Drift in query topics, such as a new product range. Dashboards and alerts as <a href="ch19-dataops-delivery-observability-and-cost.md#sec-dataops-delivery-observability-cost">Chapter 19</a> describes.

**Why it is needed.** Test sets age as the business changes. Production signals reveal new kinds of questions. Feeding them back into the test set keeps it representative.

<a id="tbl-22-5"></a>



Table 22.5: Market examples of retrieval evaluation (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Open-source evaluation libraries | <span data-product="deepeval">DeepEval</span>, <span data-product="ragas">Ragas</span> | Retrieval and answer metrics in code; judges configured by the team |
| Evaluation in observability platforms | <span data-product="arize-phoenix">Arize Phoenix</span>, <span data-product="langfuse">Langfuse</span> (ClickHouse), <span data-product="langsmith">LangSmith</span> | Traces, datasets and evaluations together; hosted or self-hosted |
| Evaluation features of cloud AI platforms | Amazon Bedrock evaluations, Gen AI evaluation in <span data-product="gemini-enterprise-agent-platform">Gemini Enterprise Agent Platform</span> (Google Cloud), <span data-product="microsoft-foundry-evaluations">Microsoft Foundry evaluations</span> | Integrated with that platform’s models and indexes |



Examples, not recommendations; check the provider’s current documentation.

<a id="tbl-22-6"></a>



Table 22.6: Retrieval metrics

| Metric | Measures | Good for |
|:---|:---|:---|
| Recall at k | Share of relevant passages in top k | Overall retrieval coverage |
| Precision at k | Share of top k relevant | Noise given to the model |
| Mean reciprocal rank | Position of first relevant | Ranking quality |
| nDCG | Ranking with graded relevance | Fine comparisons |
| Answer correctness | Final answer quality | End-to-end value |
| Faithfulness | Claims supported by passages | Hallucination risk |



**Example.** The retailer’s test set began with 120 questions written before launch. After the first month, it added 180 questions sampled from real use, reviewed by four store operations experts. Each question had one to three relevant passages. The 300 questions covered five languages and five roles. A change to the text cleaner, meant to remove page footers, also removed lines that started with numbers. In the second month, recall at 10 dropped from 0.80 to 0.75 in the pull request report. The change was fixed before merge.

> [!WARNING]
>
> ### Common Pitfall
>
> Testing with remembered questions. A handful of questions that the team knows by heart are not a test. Build a versioned set from real questions, judged by experts, and run it on every change.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how retrieval changes are evaluated.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Retrieval metrics on a test set in CI | Most changes to ingestion and queries | Fast, objective; needs a good test set |
> | Plus end-to-end answer grading | Changes that affect answers | Fuller picture; judges need checking |
> | Plus production monitoring and sampling | Live assistants with real users | Catches new question types; ongoing effort |

*Developed as a case:* [An index that remembers what was withdrawn](https://cesarcastrocuba.github.io/docforge-data-engineering/site/procedures-index/index.html).

<a id="sec-performance-and-cost"></a>

## 22.5 Performance and Cost

Vector and search stores can become expensive. Memory, replicas, embedding calls and reranking add up. Performance and cost are managed together (<a href="#fig-22-5">Figure 22.5</a>).



<a id="fig-22-5"></a>

![Levers on latency and cost of retrieval, with the retailer’s example](../../assets/diagrams/rendered/ch22-perfcost.png)

*Figure 22.5: Levers on latency and cost of retrieval, with the retailer’s example*



<a id="sec_22_5_1"></a>

### 22.5.1 Latency Budgets

**Definition.** A latency budget is the time allowed for each step of retrieval within the response time promised to users.

**Purpose.** It keeps the sum of steps within what users accept.

**What it includes.** A total target, such as two seconds to first token for an assistant. Shares for query rewriting, query embedding, search, reranking and generation. Measurement of each step at the 95th percentile. Choices that fit the budget, such as a smaller reranker or fewer candidates. Caching of embeddings for frequent queries.

**Why it is needed.** Each step seems fast alone. Together, rewriting, embedding, hybrid search and reranking can take longer than the model’s answer. A budget per step shows where time goes and what to trim.

<a id="sec_22_5_2"></a>

### 22.5.2 Memory and Quantization

**Definition.** Memory and quantization concern how much memory vector indexes need and how compression reduces it.

**Purpose.** Memory is often the largest cost of vector stores.

**What it includes.** Memory per vector: dimension times bytes per value, plus index overhead. Quantization to fewer bytes per value, or to binary codes, with rescoring of top candidates using full vectors. Smaller embedding dimensions where models support them. Storage of vectors on disk with memory caches. Recall measured after each compression step.

**Why it is needed.** 410,000 passages with 1,024-dimension vectors in 32-bit floats need about 1.7 gigabytes before index overhead. Millions of records need tens of gigabytes. Quantization can cut that several times with small recall loss, which testing must confirm.

<a id="sec_22_5_3"></a>

### 22.5.3 Scaling: Shards and Replicas

**Definition.** Shards split an index across nodes for size; replicas copy it for throughput and availability.

**Purpose.** They let a store grow with data and traffic.

**What it includes.** Shards added as the index grows beyond one node’s memory. Replicas added for query load and for resilience across zones. Rebalancing when shards move. Costs that scale with both. Autoscaling where the service supports it. Capacity planned for peaks, such as Black Friday for product search.

**Why it is needed.** An index that fits on one node today may not next year. A single replica fails with its node. Planning shards and replicas early avoids emergency re-sharding during a peak.

<a id="sec_22_5_4"></a>

### 22.5.4 Cost per Query and per Index

**Definition.** Cost per query and per index is the attribution of store, embedding and reranking costs to uses.

**Purpose.** It shows where retrieval money goes and whether it is worth it.

**What it includes.** Store costs by index, from tags. Query embedding and reranking costs per query, from usage logs. Ingestion costs per index, as <a href="ch21-building-ingestion-for-retrieval.md#sec-building-ingestion-retrieval">Chapter 21</a> describes. Cost per answered question as a summary measure. Comparison with value, such as calls avoided in customer service. Reviews of the most expensive indexes, as <a href="ch19-dataops-delivery-observability-and-cost.md#sec-dataops-delivery-observability-cost">Chapter 19</a> describes for pipelines.

**Why it is needed.** A reranker that adds a cent per query is cheap for an internal assistant. For a web shop search with millions of queries, it is costly. Cost per query makes such trade-offs visible.

<a id="sec_22_5_5"></a>

### 22.5.5 Tiering and Lifecycle of Indexes

**Definition.** Tiering and lifecycle of indexes place data in faster or cheaper storage by use and remove indexes that are no longer needed.

**Purpose.** They keep costs proportional to value.

**What it includes.** Hot indexes in memory for frequent queries. Warm or cold indexes on disk or object storage for rare queries, accepting higher latency. Vector storage in object stores for large, rarely searched collections. Removal of old indexes after migrations. Retention rules for indexes of temporary projects.

**Why it is needed.** Indexes built for experiments often stay alive for months. Old indexes kept after a model change double memory costs. Lifecycle rules remove them automatically.

<a id="tbl-22-7"></a>



Table 22.7: Cost levers for vector search

| Lever | Saves | Costs | Check |
|:---|:---|:---|:---|
| Quantization | Memory | Some recall | Recall on test set |
| Smaller dimensions | Memory, compute | Some recall | Recall on test set |
| Fewer rerank candidates | Latency, cost | Some precision | Answer quality |
| Query embedding cache | Latency, cost | Memory | Hit rate |
| Cold tier for rare indexes | Memory | Latency | Usage logs |
| Removing old indexes | Memory | Nothing | Inventory |



**Example.** The retailer’s product search index served about 9 million queries a month, rising to 40 million in November. Memory for vectors and replicas was the largest cost. The team tested scalar quantization: memory fell by about 70 %, and recall at 10 fell from 0.91 to 0.90, which the product owner accepted. Rescoring the top 100 candidates with full vectors recovered the loss. Store costs for the index fell by about 45 %, and peak latency stayed within its budget.

> [!WARNING]
>
> ### Common Pitfall
>
> Tuning cost without measuring recall. Quantization, smaller dimensions and fewer candidates all save money and can quietly harm results. Run the test set after each change and accept losses only by decision.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to reduce vector store cost.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Quantization with rescoring | Memory dominates cost | Large savings; small recall loss to verify |
> | Fewer replicas, autoscaling | Traffic varies strongly | Lower base cost; scaling must be fast |
> | Cold tier or object storage | Rarely queried collections | Lowest cost; higher latency |

<a id="sec-changing-the-embedding-model"></a>

## 22.6 Worked Example — Changing the Embedding Model

**Context and constraints.** A year after launch, the store assistant’s embedding model was weak in two of the five languages. Its provider would retire it in eight months. The index held about 410,000 passages, updated every 10 minutes with about 300 changed documents a day. The assistant had to stay available, with permission filters, during any change. The test set of 300 questions, refreshed with new usage, showed the model in use at 0.78, down from 0.80 in its second month. That was also below the 0.84 measured on the smaller launch set.

**Alternatives considered.** The team compared three approaches.

<a id="tbl-22-8"></a>



Table 22.8: Options considered for changing the embedding model

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Keep the current model until retirement | No work now | Rejected: weak languages hurt staff now, and the deadline would force a rushed change |
| Re-embed in place, document by document | No second index | Rejected: mixed vectors for days, unpredictable results |
| Test candidates, then blue-green with dual writes | Measured choice, no downtime, rollback | Chosen |



**Outcome.** The team tested three candidate models on the test set. One raised recall at 10 from 0.78 to 0.86 overall, with the largest gains in the two weak languages. The new model also produced 1,024-dimension vectors, so the index schema stayed the same. The team still built a new index beside the old one, because vectors from different models cannot share one. The full re-embedding of 410,000 passages took about five hours. During the build and two days of evaluation, the pipeline wrote every change to both indexes. Role tests confirmed that permission filters worked on the new index. The alias switched on a Tuesday morning, and the old index was kept for two weeks.

<a id="tbl-22-9"></a>



Table 22.9: The old and new embedding models compared

| Measure                         | Old model | New model |
|:--------------------------------|:----------|:----------|
| Recall at 10 (all languages)    | 0.78      | 0.86      |
| Recall at 10 (weakest language) | 0.64      | 0.83      |
| Re-embedding time               | n/a       | ~5 h      |
| Downtime                        | n/a       | 0         |
| Rollback used                   | n/a       | No        |





<a id="fig-22-6"></a>

![Changing the embedding model: test, build beside the live index, switch the alias, and the query instance that kept the old model. Dotted: evaluation input.](../../assets/diagrams/rendered/ch22-retailer-reindex.png)

*Figure 22.6: Changing the embedding model: test, build beside the live index, switch the alias, and the query instance that kept the old model. Dotted: evaluation input.*



**Costs and measures.** The evaluation of candidates took a week of one engineer and two days of expert review. Re-embedding cost under 100 euros in interface fees; evaluation and expert review were the real cost. Running both indexes for two weeks and two days added about 900 euros. Store staff in the two weak languages rated answers higher in the next quarterly survey (<a href="#fig-22-6">Figure 22.6</a>).

**Failure scenario.** On the second day after the switch, the assistant’s query embedding service still used the old model for about 8 % of requests. One of four service instances had not picked up the new configuration because it had been restarted from an old image; it had joined late and received a smaller share of traffic. Its queries, embedded with the old model, searched the new index without error, because the dimensions matched, and returned unrelated passages. Users of that instance received poor answers. Monitoring showed a rise in queries with very low top similarity scores, which led the team to the instance.

The team fixed the image and added a check: every query carries the model version used to embed it, and the search layer rejects queries whose version does not match the index. The deployment pipeline gained a test that compares the configured model version across all instances after a release. The lesson was that a model change touches two sides, the index and the queries, and both must switch together.

> [!NOTE]
>
> ### Review Checklist — Working with Vector and Search Stores
>
> - □ Records carry stable identifiers, model versions, metadata and lineage fields.
> - □ Writes are upserts by identifier, and deletes are applied and reconciled.
> - □ Index tuning parameters are set by measured recall and latency.
> - □ Separation between audiences is designed, and permission filters run inside the search.
> - □ Hybrid search and reranking are evaluated against vector-only retrieval.
> - □ Embedding model changes use a new index, dual writes, evaluation and an alias switch.
> - □ Queries carry their embedding model version, and mismatches are rejected.
> - □ A versioned test set of real questions runs in continuous integration with metrics by segment.
> - □ Production signals feed new questions into the test set.
> - □ Latency budgets, cost per query and index lifecycle are tracked and reviewed.

*Developed as a case:* [An index that remembers what was withdrawn](https://cesarcastrocuba.github.io/docforge-data-engineering/site/procedures-index/index.html).

<a id="sec_22_7"></a>

## 22.7 Chapter Review

<a id="sec_22_7_1"></a>

### 22.7.1 Key Takeaways

- A vector index is a derived table: rebuildable, tested and replaced by switching aliases.
- Upserts by stable identifier and real deletes keep indexes free of duplicates and stale content.
- Hybrid search with permission filters inside the query is the safe default for documents.
- Every embedding model change is a migration: new index, dual writes, evaluation, switch.
- A fixed, versioned test set of real questions turns retrieval changes into measured decisions.
- Memory and reranking drive cost; save only after measuring recall.
- A model change touches both index and queries; both must switch together.

<a id="sec_22_7_2"></a>

### 22.7.2 Review Questions

1.  Why should writes to a vector store be upserts by stable identifier (<a href="#sec-writing-to-vector-stores">Section 22.1</a>)?
2.  Why must permission filters be applied before or inside the nearest neighbor search (Section 22.2)?
3.  What do dual writes add to a blue-green re-indexing (<a href="#sec-reindexing-model-changes">Section 22.3</a>)?
4.  Why report retrieval metrics by segment and not only overall (<a href="#sec-testing-retrieval">Section 22.4</a>)?
5.  What went wrong after the model switch, and which check prevents a repeat (<a href="#sec-changing-the-embedding-model">Section 22.6</a>)?

<a id="sec_22_8"></a>

## 22.8 Further Reading

<!-- library:further-reading ch22 -->

- Malkov, Y. and Yashunin, D. “Efficient and Robust Approximate Nearest Neighbor Search Using Hierarchical Navigable Small World Graphs”. *IEEE Transactions on Pattern Analysis and Machine Intelligence*, 42(4), 2020.
- Robertson, S. and Zaragoza, H. “The Probabilistic Relevance Framework: BM25 and Beyond”. *Foundations and Trends in Information Retrieval*, 2009.
- Cormack, G., Clarke, C. and Büttcher, S. “Reciprocal Rank Fusion Outperforms Condorcet and Individual Rank Learning Methods”. *ACM SIGIR Conference*, 2009.
- Järvelin, K. and Kekäläinen, J. “Cumulated Gain-Based Evaluation of IR Techniques”. *ACM Transactions on Information Systems* 20(4), 2002.
- Jégou, H., Douze, M. and Schmid, C. “Product Quantization for Nearest Neighbor Search”. *IEEE Transactions on Pattern Analysis and Machine Intelligence*, 2011.
- Es, S. et al. “RAGAs: Automated Evaluation of Retrieval Augmented Generation”. *EACL System Demonstrations*, 2024.
- Manning, C. D., Raghavan, P. and Schütze, H. *Introduction to Information Retrieval*. Cambridge University Press, 2008.
- MongoDB. *Atlas Vector Search*. mongodb.com/docs.
- Oracle. *AI Vector Search User’s Guide*. docs.oracle.com.
- pgvector. *pgvector: Open-Source Vector Similarity Search for Postgres*. github.com/pgvector/pgvector.
- Elastic. *Vector Search*. elastic.co/docs.
- OpenSearch Project. *Vector Search*. docs.opensearch.org.
- Vespa. *Vespa Documentation*. docs.vespa.ai.
- Chroma. *Chroma Documentation*. docs.trychroma.com.
- LanceDB. *LanceDB Documentation*. lancedb.com/docs.
- Milvus. *Milvus Documentation*. milvus.io/docs.
- Pinecone. *Documentation*. docs.pinecone.io.
- Qdrant. *Documentation*. qdrant.tech/documentation.
- Weaviate. *Documentation*. docs.weaviate.io.
- Amazon Web Services. *Amazon S3 Vectors*. docs.aws.amazon.com.
- Microsoft. *Vector Search in Azure AI Search*. learn.microsoft.com.
- Google Cloud. *Vector Search Overview*. docs.cloud.google.com.
- BAAI. *BGE Reranker Models*. huggingface.co/BAAI.
- Cohere. *Rerank*. docs.cohere.com.
- Voyage AI. *Rerankers*. docs.voyageai.com.
- Confident AI. *DeepEval Documentation*. deepeval.com/docs.
- Ragas. *Ragas Documentation*. docs.ragas.io.
- Arize AI. *Phoenix Documentation*. arize.com/docs/phoenix.
- Langfuse. *Langfuse Documentation*. langfuse.com/docs.
- LangChain. *LangSmith Documentation*. docs.langchain.com.
- Amazon Web Services. *Amazon Bedrock Evaluations*. docs.aws.amazon.com.
- Google Cloud. *Gen AI Evaluation Service Overview*. docs.cloud.google.com.
- Microsoft. *Evaluate Generative AI Apps in Microsoft Foundry*. learn.microsoft.com.

<!-- /library -->

---

← [21. Building Ingestion for Retrieval](ch21-building-ingestion-for-retrieval.md) · [Contents](../../README.md) · [23. Evolving Data Platforms](ch23-evolving-data-platforms.md) →
