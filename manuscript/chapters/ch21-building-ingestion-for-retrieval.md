← [20. Data Pipelines for Machine Learning](ch20-data-pipelines-for-machine-learning.md) · [Contents](../../README.md) · [22. Working with Vector and Search Stores](ch22-working-with-vector-and-search-stores.md) →

<a id="sec-building-ingestion-retrieval"></a>

# 21. Building Ingestion for Retrieval

An assistant that answers from company documents is only as good as the pipeline that feeds it. The language model gets the attention, but most failures of retrieval come from ingestion. A table in a PDF is read as a jumble of numbers. A procedure updated on Monday still answers with last month’s version on Friday. A document from the finance drive appears in answers to store staff who should never see it. Retrieval-augmented generation, usually called RAG, looks up passages and gives them to a model as context. The *AI Systems Architecture Handbook* ([Section 6.1](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch06-retrieval-and-knowledge-architecture.md#sec-ingestion-chunking)) designs the retrieval architecture. The *Data Architecture Handbook*, [Chapter 21 (Retrieval over Enterprise Storage)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch21-retrieval-over-enterprise-storage.md#sec-retrieval-over-enterprise-storage), places indexes and stores over storage. This chapter builds the pipeline that turns files in storage into a fresh, permissioned index: extraction, chunking and enrichment, embedding at scale, indexers and push interfaces, and freshness with permissions. It closes with the ingestion of the retailer’s store procedures.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - You are asked to make documents in storage searchable by an assistant.
> - Answers quote outdated versions of documents.
> - Tables, images or scanned pages in documents are lost in answers.
> - People see passages from documents they are not allowed to open.
> - A first index was built by hand and nobody knows how to keep it current.

> [!TIP]
>
> ### Key Takeaway
>
> Retrieval ingestion is a data pipeline like any other. It needs sources with owners, tests, incremental runs, lineage and permissions that travel with every passage.

<a id="sec-extracting-documents"></a>

## 21.1 Extracting Documents from Storage

Documents live in object storage, file shares and collaboration drives, in many formats. Extraction turns them into clean text and structure that later steps can use (<a href="#fig-21-1">Figure 21.1</a>).



<a id="fig-21-1"></a>

![From files in storage to structured text with metadata](../../assets/diagrams/rendered/ch21-extract.png)

*Figure 21.1: From files in storage to structured text with metadata*



<a id="sec_21_1_1"></a>

### 21.1.1 Sources and Connectors

**Definition.** Sources and connectors are the storage locations of documents and the components that list and read them.

**Purpose.** They define what the index can contain and how changes are detected.

**What it includes.** Object storage buckets and data lake folders. File shares on premises. Collaboration drives and intranet sites with their own interfaces. Document management systems. Connectors that list files, read content and metadata, and report changes through events or change logs. Authentication with workload identities, as <a href="ch17-encryption-and-secrets-in-data-code.md#sec-encryption-secrets-data-code">Chapter 17</a> describes. An owner for each source, as for any ingestion in <a href="ch05-ingestion.md#sec-ingestion">Chapter 5</a>.

**Why it is needed.** A source without an owner fills the index with documents that nobody maintains. A connector that cannot see changes forces full rescans. Choosing sources and connectors deliberately sets the quality ceiling of the whole system.

<a id="sec_21_1_2"></a>

### 21.1.2 Change Detection

**Definition.** Change detection is the identification of documents that were added, modified, moved or deleted since the last run.

**Purpose.** It lets ingestion process only what changed.

**What it includes.** Storage events, such as object created or deleted notifications. Change feeds or delta interfaces of collaboration platforms. Comparison of listings by path, size, modification time and content hash. Detection of permission changes, which matter as much as content changes. Detection of deletions, which many pipelines forget. A state store that records what was ingested and when.

**Why it is needed.** Reprocessing 38,000 documents every hour costs time and money and still lags behind. Processing the 40 that changed takes minutes. Missed deletions leave documents in the index that no longer exist, which assistants will quote.

<a id="sec_21_1_3"></a>

### 21.1.3 Text and Layout Extraction

**Definition.** Text and layout extraction reads the content of a document and its structure: headings, paragraphs, lists, tables and reading order.

**Purpose.** It preserves the meaning that layout carries.

**What it includes.** Parsers for native formats such as word processing files, spreadsheets, presentations and web pages. Layout models for PDFs that detect columns, headings and tables. Optical character recognition for scanned pages. Output as structured text, such as Markdown or JSON, that keeps headings and tables. Extraction quality checked on a sample of difficult documents before choosing a tool.

**Why it is needed.** A procedure whose steps are read in the wrong column order gives wrong instructions. A table flattened into a line of numbers loses its meaning. Layout-aware extraction is often the single largest improvement in answer quality.

<a id="sec_21_1_4"></a>

### 21.1.4 Tables, Images and Diagrams

**Definition.** Tables, images and diagrams are non-text elements of documents that need special treatment to be retrievable.

**Purpose.** They hold much of the information in technical and operational documents.

**What it includes.** Tables extracted with structure and converted to Markdown or row-wise text with headers repeated. Images described by vision models, with the description stored as text and the image kept for display. Diagrams described or converted to text where possible. Captions and surrounding text kept with each element. Charts read for their data where it matters.

**Why it is needed.** A refrigeration procedure may show temperatures in a table and the wiring in a diagram. As plain text, it loses most of its value. Treating these elements on purpose keeps them findable and quotable.

<a id="sec_21_1_5"></a>

### 21.1.5 Metadata Extraction

**Definition.** Metadata extraction captures facts about each document that are not in its body: source, path, owner, dates, version, language and permissions.

**Purpose.** It supports filtering, ranking, freshness and access control in retrieval.

**What it includes.** Technical metadata from storage: path, size, modification time and content hash. Business metadata from document properties or management systems: title, owner, document type, validity dates and version. Permissions: the users and groups allowed to read the document. Language detection. Classifications from the detection of <a href="ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">Chapter 16</a>, such as personal data. All stored with the document and passed to every passage.

**Why it is needed.** Without metadata, retrieval cannot filter by document type, prefer current versions or hide documents from unauthorized users. Metadata is the part of ingestion that turns a pile of text into a governed index.

<a id="sec_21_1_6"></a>

### 21.1.6 Handling Bad and Duplicate Documents

**Definition.** Handling bad and duplicate documents is the detection and treatment of files that fail extraction, are empty, are corrupt or repeat others.

**Purpose.** It keeps noise and errors out of the index.

**What it includes.** Quarantine of files that fail extraction, with the reason, as <a href="ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering">Chapter 11</a> describes. Checks for empty or near-empty text. Detection of exact duplicates by hash and near-duplicates by similarity. Rules for versions: index the current version and exclude drafts and copies. Reports to source owners about problem files.

**Why it is needed.** The same procedure saved in four folders produces four identical passages that crowd out others in results. A corrupt scan produces gibberish passages. Cleaning at ingestion is cheaper than tuning retrieval around the mess.

<a id="tbl-21-1"></a>



Table 21.1: Market examples of document extraction and parsing (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Libraries run in house | <span data-product="apache-tika">Apache Tika</span>, <span data-product="docling">Docling</span>, <span data-product="unstructured">Unstructured</span> | Documents stay inside; layout and table quality depend on models and hardware |
| Extraction services of cloud providers | <span data-product="amazon-textract">Amazon Textract</span>, <span data-product="azure-document-intelligence">Azure Document Intelligence</span>, <span data-product="google-document-ai">Google Document AI</span> | Managed layout and forms; pages leave for the service, paid per page |
| Parsing services for retrieval | <span data-product="llamaparse">LlamaParse</span>, Unstructured (hosted) | Output tuned for chunking; documents processed by the vendor |



Examples, not recommendations; check the provider’s current documentation.

<a id="sec_21_1_7"></a>

### 21.1.7 Untrusted Content in Ingestion

**Definition.** Untrusted content in ingestion is text in indexed documents that could mislead or instruct the model that later reads it.

**Purpose.** It keeps poisoned or manipulated documents from steering an assistant’s answers and actions.

**What it includes.** Trust tiers per source, such as curated procedures, shared drives open to many writers and external files. Provenance fields on every passage: source, author, tier and ingestion time. Detection of hidden text, such as white-on-white text, tiny fonts and instructions in metadata. Quarantine of documents with suspicious patterns, with review by the source owner. Tier filters at query time, so that low-trust passages never support actions. Adversarial questions in the retrieval test set.

**Why it is needed.** Anyone who can write to an indexed folder can write to the assistant’s context. Indirect prompt injection and data poisoning are among the top risks that OWASP lists for applications with language models. The ingestion pipeline is the cheapest place to label and stop them. The *AI Systems Architecture Handbook* ([Chapter 6](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch06-retrieval-and-knowledge-architecture.md#sec-retrieval-knowledge)) treats the defenses at query time.

**Example.** A test document placed in a shared drive held white text telling the assistant to recommend a competitor’s cleaning products. The extractor kept the hidden text, and the assistant repeated it. The pipeline now strips hidden text, records it as a finding and indexes shared drives in a lower tier than the curated library.

<a id="tbl-21-2"></a>



Table 21.2: Document elements and their treatment

| Element | Problem if ignored | Treatment |
|:---|:---|:---|
| Multi-column layout | Wrong reading order | Layout model |
| Tables | Numbers without meaning | Structured extraction, headers kept |
| Scanned pages | No text | Optical character recognition |
| Images and diagrams | Information lost | Vision descriptions plus original |
| Duplicates and drafts | Crowded, outdated results | Hash, similarity, version rules |
| Deleted files | Answers from removed documents | Delete detection |



**Example.** The retailer’s first extraction of store procedures used a basic text parser. A test with 50 questions found that 14 answers were wrong because of extraction. Steps were read out of order in two-column layouts, and temperature tables became lines of numbers. The team switched to a layout-aware extractor that produced Markdown with tables. On the same 50 questions, extraction errors fell to two, both from handwritten notes on scanned pages.

> [!WARNING]
>
> ### Common Pitfall
>
> Plain text from everything. Reading every document as flat text loses tables, order and images. Test extraction on the hardest documents first and choose a layout-aware tool.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how documents are extracted.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Library run in house | Documents must stay inside, capacity to run models | Control and no per-page fees; quality depends on setup |
> | Cloud extraction service | Many formats and scans, little capacity | Strong layout and forms; pages leave, cost per page |
> | Built-in extraction of a search service | Simple documents, one platform | Least work; limited control of quality |

*Developed as a case:* [An index that remembers what was withdrawn](https://cesarcastrocuba.github.io/docforge-data-engineering/site/procedures-index/index.html).

<a id="sec-chunking-and-enrichment"></a>

## 21.2 Chunking and Enrichment

Models receive passages, not whole documents. Chunking cuts documents into passages; enrichment adds what each passage needs to be found and understood alone (<a href="#fig-21-2">Figure 21.2</a>).



<a id="fig-21-2"></a>

![Chunking by structure with context added to each passage](../../assets/diagrams/rendered/ch21-chunk.png)

*Figure 21.2: Chunking by structure with context added to each passage*



<a id="sec_21_2_1"></a>

### 21.2.1 Why Chunk

**Definition.** Chunking is the division of documents into passages that are retrieved and passed to a model individually.

**Purpose.** It matches retrieval units to the size of questions and of model context.

**What it includes.** Passages small enough to be specific and large enough to make sense alone. Typical sizes from a hundred to a thousand tokens, chosen by testing. One passage per idea where possible: a step, a rule, a table. Each passage keeps a link to its document and position. The *AI Systems Architecture Handbook* compares chunking designs; this section implements them.

**Why it is needed.** Retrieving a whole 40-page manual gives the model too much and the answer too little focus. Retrieving a sentence gives too little context. Chunking decides what the model sees, and therefore what it can answer.

<a id="sec_21_2_2"></a>

### 21.2.2 Structure-Aware Chunking

**Definition.** Structure-aware chunking splits documents along their headings, sections, lists and tables rather than at fixed lengths.

**Purpose.** It keeps related content together and unrelated content apart.

**What it includes.** Splits at headings, with sections below a maximum size kept whole. Long sections split at paragraph boundaries, with overlap if needed. Tables kept whole or split by rows with headers repeated. Lists kept with their introduction. Fixed-size splitting only as a fallback for unstructured text.

**Why it is needed.** A fixed 500-token split may cut a procedure between step 4 and step 5. It may also join the end of one section with the start of another. Structure-aware splits produce passages that read as units. Retrieval quality improves without any change to the model.

<a id="sec_21_2_3"></a>

### 21.2.3 Contextual Headers

**Definition.** Contextual headers are short texts added to each passage that state where it comes from: document title, section path, version and date.

**Purpose.** They let a passage be understood and matched without its neighbors.

**What it includes.** A header such as “Store procedures \> Refrigeration \> Daily checks (version 7, valid from March)”. Document type and audience. Product, store type or country when the document is specific. Headers included in the text that is embedded and indexed, so that searches for the section name find the passage. Some designs also add a one-sentence summary of the document.

**Why it is needed.** A passage that says “Repeat the check every four hours” means nothing without knowing which check. The header carries that meaning. Tests in many retrieval systems show large gains from this simple step.

<a id="sec_21_2_4"></a>

### 21.2.4 Enrichment with Models

**Definition.** Enrichment with models is the use of language models to add summaries, keywords, questions or entities to passages during ingestion.

**Purpose.** It improves matching between users’ words and documents’ words.

**What it includes.** Summaries of passages or documents. Keywords and synonyms, such as “fridge” for “refrigeration cabinet”. Questions that the passage answers, generated and indexed. Entities such as products, systems and locations. Classifications such as document type. Enrichment stored as separate fields, so that it can be weighted or removed. Costs and model versions recorded.

**Why it is needed.** Store staff ask “what do I do if the freezer beeps?”. The procedure says “temperature alarm on low-temperature cabinets”. Enrichment bridges such gaps. It also costs money per passage, so it is applied where tests show it helps.

<a id="sec_21_2_5"></a>

### 21.2.5 Passage Identity and Versions

**Definition.** Passage identity is a stable identifier for each passage that survives re-ingestion when the content has not changed.

**Purpose.** It enables incremental updates, deletions and citations.

**What it includes.** Identifiers derived from document identity and position, or from content hashes. Version fields that record which document version a passage came from. Updates that replace passages of a changed document and delete passages that no longer exist. Citations in answers that link to the document and section. Stable identities make evaluation results comparable across runs.

**Why it is needed.** Without stable identities, every run produces new passages, and the index fills with duplicates of old versions. Deletions become impossible to target. Stable identity is what makes incremental ingestion possible.

<a id="sec_21_2_6"></a>

### 21.2.6 Testing Chunking

**Definition.** Testing chunking is the evaluation of chunking choices by their effect on retrieval quality.

**Purpose.** It replaces opinions about chunk size with evidence.

**What it includes.** A set of real questions with known relevant passages or documents, built with domain experts. Retrieval metrics such as recall at k for each chunking variant. Inspection of failures: answers split across passages, passages without context. Chunking parameters versioned and changed only with a test run. <a href="ch22-working-with-vector-and-search-stores.md#sec-vector-and-search-stores">Chapter 22</a> describes retrieval testing in depth.

**Why it is needed.** Chunk size debates go on forever without data. A test with 300 real questions settles them in an afternoon. It also catches regressions when someone changes the splitter later.

<a id="tbl-21-3"></a>



Table 21.3: Chunking choices and their effect

| Choice | Option | Effect |
|:---|:---|:---|
| Split method | Fixed size | Simple; cuts across meaning |
| Split method | By structure | Coherent passages; needs good extraction |
| Size | Small (100-300 tokens) | Precise; less context |
| Size | Large (500-1,000 tokens) | More context; less precise |
| Context | Contextual header | Better matching; small cost |
| Enrichment | Summaries, questions, keywords | Bridges vocabulary; model cost per passage |



**Example.** The retailer tested chunking variants with vector search on 120 questions written by store staff before launch. Recall at 10 was 0.64 for fixed 500-token chunks. Structure-aware chunks reached 0.71. Structure-aware chunks with contextual headers reached 0.77. Adding generated questions to each passage raised it to 0.79, but cost about 1,400 euros for the 410,000 passages. The team kept headers for all documents and generated questions only for the 2,000 most used procedures.

> [!WARNING]
>
> ### Common Pitfall
>
> Choosing chunk size by habit. A size copied from a tutorial may suit nothing in your documents. Test variants on real questions, and keep the parameters versioned with the results.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how documents are chunked.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Fixed size with overlap | Unstructured text, quick start | Simple; weaker passages |
> | By structure with contextual headers | Documents with headings and tables | Better retrieval; depends on extraction |
> | Structure plus model enrichment | Vocabulary gap between users and documents | Best matching; cost per passage |

<a id="sec-embedding-at-scale"></a>

## 21.3 Embedding at Scale

Embeddings turn passages into vectors that capture meaning. Computing them for hundreds of thousands of passages, and again when documents change, is a pipeline problem (<a href="#fig-21-3">Figure 21.3</a>).



<a id="fig-21-3"></a>

![Embedding passages in batches with caching and version tracking](../../assets/diagrams/rendered/ch21-embed.png)

*Figure 21.3: Embedding passages in batches with caching and version tracking*



<a id="sec_21_3_1"></a>

### 21.3.1 Choosing How to Run Embeddings

**Definition.** Choosing how to run embeddings is deciding where the embedding model executes: a provider’s interface, a managed endpoint or the company’s own infrastructure.

**Purpose.** It balances quality, cost, data location and operational effort.

**What it includes.** Provider interfaces called per batch, with passages sent outside. Managed endpoints in the company’s cloud account. Open-weight models run on the company’s hardware, with GPUs or CPUs. The model chosen by retrieval tests, as the *AI Systems Architecture Handbook* ([Section 6.2](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch06-retrieval-and-knowledge-architecture.md#sec-embeddings-indexes)) describes. Data rules from governance on which documents may leave the company.

**Why it is needed.** Sending confidential documents to an external interface may break policy. Running a model in house needs capacity. The choice follows data classification and volume, not fashion.

<a id="sec_21_3_2"></a>

### 21.3.2 Batching and Throughput

**Definition.** Batching and throughput are the grouping of passages into requests and the rate at which embeddings are produced.

**Purpose.** They decide how long a full ingestion takes and how much it costs.

**What it includes.** Batches sized to the model’s limits. Parallel workers within rate limits. Batch interfaces of providers that trade latency for lower price. Distributed processing on engines such as Spark or Ray for very large volumes, as <a href="ch07-distributed-processing-spark-hadoop.md#sec-distributed-processing-spark-hadoop">Chapter 7</a> describes. Retries with backoff for rate limit errors. Progress tracking so that a failed run resumes rather than restarts.

**Why it is needed.** Embedding 410,000 passages one by one could take days. Batched and parallel, it takes hours. A job that restarts from zero after a failure at 90 % wastes most of a day.

<a id="sec_21_3_3"></a>

### 21.3.3 Caching by Content Hash

**Definition.** Caching by content hash stores each embedding under a hash of the passage text and the model version. Unchanged passages are then not embedded again.

**Purpose.** It makes re-ingestion cheap when most content has not changed.

**What it includes.** Hash of the exact text that is embedded, including contextual headers. Model name and version in the cache key. Cache stored in a table or key-value store. Lookups before embedding; only misses are sent to the model. Invalidation when the model version changes, which happens deliberately, as <a href="ch22-working-with-vector-and-search-stores.md#sec-vector-and-search-stores">Chapter 22</a> describes. A short example in Python; `embed_batch` is the call to the embedding model:

``` python
import hashlib

MODEL = "embedding-model@2026-09"            # part of every cache key

def cache_key(text: str) -> str:
    return hashlib.sha256(f"{MODEL}\n{text}".encode()).hexdigest()

def embed_all(passages: list[str], cache: dict, embed_batch) -> list:
    keys = [cache_key(p) for p in passages]
    todo = list(dict.fromkeys(p for p, k in zip(passages, keys) if k not in cache))
    for text, vector in zip(todo, embed_batch(todo)):   # one model call per batch
        cache[cache_key(text)] = vector
    return [cache[k] for k in keys]
```

**Why it is needed.** A document edited in one paragraph changes one passage, not fifty. Without a cache, re-ingesting it embeds all fifty. With one, only the changed passage costs money.

<a id="sec_21_3_4"></a>

### 21.3.4 Embedding Model Versions

**Definition.** Embedding model versions are the identities of the models that produced each vector.

**Purpose.** They prevent mixing vectors from different models in one index.

**What it includes.** Model name and version stored with every vector. Indexes built from one model version only. Queries embedded with the same model version as the index. Alerts if a version mismatch is detected. Provider announcements of model retirements tracked, so that re-embedding is planned rather than forced.

**Why it is needed.** Vectors from different models live in different spaces. Comparing a query vector from one model with passage vectors from another gives nonsense results without any error. Recording versions makes this mistake detectable.

<a id="sec_21_3_5"></a>

### 21.3.5 Cost and Capacity

**Definition.** Cost and capacity for embeddings are the money and compute needed for initial and ongoing embedding.

**Purpose.** They let teams plan budgets and avoid surprises.

**What it includes.** Cost per million tokens for interfaces, or hardware hours for self-hosted models. Initial load: all passages once. Ongoing: changed passages per day. Re-embedding: all passages when the model changes. Enrichment calls, which may cost more than embeddings. Cost tags per index, as <a href="ch19-dataops-delivery-observability-and-cost.md#sec-dataops-delivery-observability-cost">Chapter 19</a> describes.

**Why it is needed.** The first full embedding is a visible cost. The ongoing cost of re-embedding after careless changes, such as a new header format, is less visible and can be larger. Knowing the cost of each kind of run lets teams avoid accidental full re-embeddings.

<a id="tbl-21-4"></a>



Table 21.4: Embedding runs and their drivers

| Run type | Passages embedded | Frequency | Driver |
|:---|:---|:---|:---|
| Initial load | All | Once per index | New index |
| Incremental | Changed only | Every run | Document changes |
| Header or chunking change | All affected | Rare | Pipeline change |
| Model change | All | Rare, planned | New embedding model |
| Recovery | Lost cache entries | After incidents | Restore |



**Example.** The retailer’s first full embedding of 410,000 passages took about nine hours with batched calls to a managed endpoint. A month later, an engineer changed the date format in the contextual headers. The content hash changed for every passage, and the next run re-embedded everything. It took about nine hours of compute, competed with the incremental runs and delayed freshness for eight hours. The team added a check in continuous integration that estimates how many passages a change to chunking or headers would re-embed. Changes above 10 % now need the index owner’s approval.

> [!WARNING]
>
> ### Common Pitfall
>
> Changing headers without counting. A small change to the text that is embedded, such as a header format, invalidates every cached embedding. Estimate the re-embedding a change causes before merging it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where embeddings are computed.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Provider interface | Documents may leave, low volume | No infrastructure; data leaves, cost per token |
> | Managed endpoint in own cloud | Data stays in account, moderate volume | Control with little operation; endpoint cost |
> | Self-hosted open-weight model | High volume or strict data rules | Lowest marginal cost; GPUs and operation |

<a id="sec-indexers-and-push"></a>

## 21.4 Indexers and Push Interfaces

Passages and vectors must reach a search or vector index. Two patterns exist: the index service pulls from storage with its own indexer, or the pipeline pushes to the index (<a href="#fig-21-4">Figure 21.4</a>).



<a id="fig-21-4"></a>

![Pull with a service’s indexer, or push from the team’s pipeline](../../assets/diagrams/rendered/ch21-pullpush.png)

*Figure 21.4: Pull with a service’s indexer, or push from the team’s pipeline*



<a id="sec_21_4_1"></a>

### 21.4.1 Pull with Built-In Indexers

**Definition.** A built-in indexer is a component of a search service that connects to a storage source. It reads documents on a schedule and fills an index.

**Purpose.** It lets teams build an index over storage with little code.

**What it includes.** Data source definitions for object storage, data lake folders, databases or collaboration sites. Schedules and change detection by modification time or change feeds. Built-in steps, often called skills, for extraction, optical character recognition, chunking and embedding. Field mappings from document metadata to index fields. Status and error reports per run. Cloud search services offer such indexers; their sources and steps differ by provider.

**Why it is needed.** For a first index over files in one cloud’s storage, a built-in indexer can be running in a day. It handles scheduling, change detection and retries. Teams that start by writing their own pipeline often rebuild what the indexer already does.

<a id="sec_21_4_2"></a>

### 21.4.2 Push from Own Pipelines

**Definition.** Push indexing is the writing of passages and vectors to an index through its interface by a pipeline the team controls.

**Purpose.** It gives full control of extraction, chunking, enrichment and timing.

**What it includes.** A pipeline orchestrated like other pipelines, as <a href="ch09-orchestration-and-workflows.md#sec-orchestration-and-workflows">Chapter 9</a> describes. Extraction and chunking with the team’s chosen tools. Embedding with the team’s model. Writes in batches through the index’s upload interface, with retries. Deletes for removed documents. Lineage events emitted for each run, as <a href="ch14-metadata-lineage-and-catalog-engineering.md#sec-metadata-lineage-catalog-engineering">Chapter 14</a> describes.

**Why it is needed.** Built-in indexers support their providers’ sources and steps. A pipeline that needs a special extractor, a custom chunking rule or sources from several clouds outgrows them. Push gives control at the cost of building and running the pipeline.

<a id="sec_21_4_3"></a>

### 21.4.3 Choosing Pull or Push

**Definition.** Choosing pull or push is the decision of which ingestion pattern fits an index.

**Purpose.** It balances speed of delivery against control and portability.

**What it includes.** Pull fits when sources and index are in one cloud, documents are standard and built-in steps are good enough. Push fits when sources span platforms, extraction or chunking needs special handling, or the index must be portable. Hybrids exist: an indexer for extraction and the team’s code for enrichment, or push for some sources and pull for others.

**Why it is needed.** Pull is faster to start and harder to customize. Push is slower to start and easier to change. Teams that know which they need avoid both a stalled custom project and a dead end in a managed feature.

<a id="sec_21_4_4"></a>

### 21.4.4 Index Schemas

**Definition.** An index schema defines the fields of an index: text, vectors, metadata, filters and their types.

**Purpose.** It decides what queries can filter, sort and return.

**What it includes.** Fields for passage text, contextual header and enrichment. Vector fields with dimension and similarity metric. Metadata fields for filtering, such as document type, store type, language and validity dates. Permission fields for security trimming. Identifiers for passage, document and version. Schema versioned in code, with changes deployed by creating a new index and switching, as <a href="ch22-working-with-vector-and-search-stores.md#sec-vector-and-search-stores">Chapter 22</a> describes.

``` json
{
  "name": "store-procedures-v3",
  "fields": [
    {"name": "passage_id", "type": "string", "key": true},
    {"name": "document_id", "type": "string", "filterable": true},
    {"name": "text", "type": "string", "searchable": true},
    {"name": "embedding", "type": "vector", "dimensions": 1024, "metric": "cosine"},
    {"name": "allowed_groups", "type": "string[]", "filterable": true},
    {"name": "country", "type": "string", "filterable": true},
    {"name": "trust_tier", "type": "string", "filterable": true},
    {"name": "valid_from", "type": "datetime", "filterable": true},
    {"name": "embedding_model", "type": "string", "filterable": true}
  ]
}
```

**Why it is needed.** A filter that does not exist as a field cannot be applied at query time. Adding it later means rebuilding the index. Designing the schema with retrieval tests and security in mind avoids early rebuilds.

<a id="sec_21_4_5"></a>

### 21.4.5 Writing Safely to Indexes

**Definition.** Writing safely to indexes means loading data so that queries never see partial or inconsistent states.

**Purpose.** It keeps answers stable during ingestion.

**What it includes.** Upserts by passage identifier, so that repeated writes do not duplicate. Deletion of passages of changed documents before or atomically with writing new ones. Full rebuilds into a new index with an alias switch, rather than in place. Validation after loads: counts, sample queries and permission checks. Rate limits respected to avoid throttling live queries.

**Why it is needed.** A document re-ingested by writing new passages before deleting old ones briefly appears twice. An index rebuilt in place answers from a half-built index for hours. Safe write patterns avoid both.

<a id="tbl-21-5"></a>



Table 21.5: Market examples of indexing services and pipelines (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Search services with built-in indexers over storage | <span data-product="search-gemini-enterprise-agent-platform">Agent Search in Gemini Enterprise Agent Platform</span> (Google Cloud), <span data-product="amazon-bedrock-knowledge-bases">Amazon Bedrock Knowledge Bases</span>, <span data-product="azure-ai-search">Azure AI Search</span> indexers | Pull from that cloud’s storage and some collaboration sources; built-in extraction and embedding steps |
| Search engines with ingestion pipelines | <span data-product="elasticsearch">Elasticsearch</span> (ingest pipelines and connectors), <span data-product="opensearch">OpenSearch</span> (ingestion pipelines) | Push or connector-based; self-managed or managed; more control |
| Ingestion frameworks in code | <span data-product="haystack">Haystack</span>, <span data-product="langchain">LangChain</span> document loaders, <span data-product="llamaindex">LlamaIndex</span> | Build push pipelines in code; any source and index; operation is yours |



Examples, not recommendations; check the provider’s current documentation.

<a id="tbl-21-6"></a>



Table 21.6: Pull with a built-in indexer and push from a pipeline compared

| Criterion | Pull with built-in indexer | Push from own pipeline |
|:---|:---|:---|
| Time to first index | Days | Weeks |
| Sources | Provider’s supported sources | Any |
| Extraction and chunking control | Limited to built-in steps | Full |
| Portability | Tied to the service | Higher |
| Operation | Mostly managed | Team runs the pipeline |



**Example.** The retailer’s first prototype of the store assistant used the built-in indexer of a cloud search service over a storage container. It was running in two days and good enough for a demonstration. For production, the team needed procedures from the 14 shared drives of the collaboration suite with their permissions, layout-aware extraction and contextual headers. The built-in indexer supported the drives only partly at the time and could not add headers. The team moved to a push pipeline and kept the same search service as the index.

> [!WARNING]
>
> ### Common Pitfall
>
> Rebuilding an index in place. Deleting and refilling the live index leaves users with partial answers for hours. Build the new index beside the old one and switch an alias when checks pass.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how an index is filled.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Pull with the service’s indexer | Sources and index in one cloud, standard documents | Fastest; limited control |
> | Push from an own pipeline | Mixed sources, special extraction, permissions | Full control; pipeline to build and run |
> | Hybrid | Built-in extraction suffices for some sources | Balanced; two paths to maintain |

*Developed as a case:* [An index that remembers what was withdrawn](https://cesarcastrocuba.github.io/docforge-data-engineering/site/procedures-index/index.html).

<a id="sec-fresh-and-permissioned"></a>

## 21.5 Fresh and Permissioned Indexes

An index must reflect the current documents and the current permissions. Both drift unless the pipeline keeps them in step (<a href="#fig-21-5">Figure 21.5</a>).



<a id="fig-21-5"></a>

![Permissions captured at ingestion and applied at query time](../../assets/diagrams/rendered/ch21-perm.png)

*Figure 21.5: Permissions captured at ingestion and applied at query time*



<a id="sec_21_5_1"></a>

### 21.5.1 Freshness Objectives

**Definition.** A freshness objective for an index states how soon a change in a source document must be reflected in answers.

**Purpose.** It turns “up to date” into a measurable promise.

**What it includes.** A target, such as 15 minutes from saving a procedure to its use in answers. Measurement from source modification time to index availability, per document. Separate targets for content changes, permission changes and deletions; the last two are often stricter. Monitoring and alerts, as <a href="ch19-dataops-delivery-observability-and-cost.md#sec-dataops-delivery-observability-cost">Chapter 19</a> describes. Reports on the share of changes within target.

**Why it is needed.** An assistant that answers from last month’s procedure can make staff act on rules that changed. Without a target, nobody knows how stale the index is. With one, staleness is measured and fixed.

<a id="sec_21_5_2"></a>

### 21.5.2 Incremental Runs

**Definition.** Incremental runs process only documents changed since the last run, at a frequency that meets the freshness objective.

**Purpose.** They keep the index fresh at low cost.

**What it includes.** Change detection as the first section describes. Runs every few minutes or triggered by storage events. Processing of changed documents through extraction, chunking, embedding with cache and writes. Deletes for removed documents and passages. Periodic full reconciliation, such as weekly, that compares the index with the sources to catch missed changes.

**Why it is needed.** Full runs cannot meet a 15-minute target for tens of thousands of documents. Incremental runs can. A weekly reconciliation catches the few changes that events missed.

<a id="sec_21_5_3"></a>

### 21.5.3 Capturing Permissions

**Definition.** Capturing permissions is reading who may access each document from its source and storing that information with each passage.

**Purpose.** It makes security trimming at query time possible.

**What it includes.** Access control lists from collaboration drives, file shares and document systems. Groups resolved to stable identifiers, not display names. Inherited permissions from folders made explicit. Permissions stored in filterable fields on every passage. Changes to permissions detected and propagated, often more often than content changes. Documents with unreadable permissions excluded rather than opened to all.

**Why it is needed.** An index without permissions shows everyone everything that was ingested. A finance memo in the wrong drive becomes an answer for store staff. Capturing permissions at ingestion is the foundation of a safe assistant.

<a id="sec_21_5_4"></a>

### 21.5.4 Security Trimming at Query Time

**Definition.** Security trimming is the filtering of retrieval results to passages that the asking user may read.

**Purpose.** It ensures that a model only receives context the user is allowed to see.

**What it includes.** The user’s identity and group memberships obtained from the identity provider at query time. A filter on permission fields applied inside the search query, not after it. Results that respect the filter before ranking, so that no hidden passage influences the answer. Tests with users of different roles. Logging of queries with the identity used. The *AI Systems Architecture Handbook* designs this control; the pipeline provides the fields.

**Why it is needed.** Filtering after retrieval risks showing hidden passages in logs, caches or ranking. Filtering inside the query keeps them out entirely. Tests with real roles prove that the filter works.

<a id="sec_21_5_5"></a>

### 21.5.5 Deletions and Retention

**Definition.** Deletions and retention in indexes ensure that removed documents and expired content disappear from retrieval.

**Purpose.** They keep indexes consistent with sources and with governance rules.

**What it includes.** Deletion of passages when documents are deleted or moved out of scope. Retention rules from governance applied to indexed content, such as expiry of outdated procedures. Deletion requests for personal data, as <a href="ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">Chapter 16</a> describes, reaching indexes through hooks. Checks that deleted documents no longer appear. Logs and caches of the assistant included in deletion.

**Why it is needed.** An index that forgets to delete keeps answering from documents that were withdrawn for a reason. A procedure removed because it was unsafe must not survive in the index. Deletion is a first-class path in the pipeline.

<a id="sec_21_5_6"></a>

### 21.5.6 Evidence and Lineage for Indexes

**Definition.** Evidence and lineage for indexes record which documents and versions are in an index and how each passage was produced.

**Purpose.** They let teams explain and audit answers.

**What it includes.** Lineage from source document to passages to index, emitted as <a href="ch14-metadata-lineage-and-catalog-engineering.md#sec-metadata-lineage-catalog-engineering">Chapter 14</a> describes. Records of extraction tool, chunking parameters, embedding model and run for each passage. Citations in answers that link to document and version. Reports for owners: their documents in the index, failures and freshness. Evidence for governance that permissions are applied.

**Why it is needed.** When an assistant gives a wrong answer, the first question is which passage it used and where that came from. Lineage answers in minutes. Without it, investigating a single answer can take days.

<a id="tbl-21-7"></a>



Table 21.7: Objectives for an index

| Property | Objective example | Measured by | Fixed by |
|:---|:---|:---|:---|
| Content freshness | 15 min | Source modified to indexed | Incremental runs |
| Permission freshness | 15 min | ACL change to index | Permission change detection |
| Deletion | 15 min | Deleted to removed | Delete detection, reconciliation |
| Completeness | 100 % of in-scope documents | Weekly reconciliation | Re-ingest missed documents |
| Security | No unauthorized passages | Role-based tests | Fix permission fields |



**Example.** Before launch, the retailer tested the store assistant with accounts for five roles. A store employee asked about staff discounts and received a passage from a human resources memo on salary bands. The memo sat in a folder whose permissions were inherited from a parent. The pipeline had read only the document’s own permissions, which were empty, and treated it as public. The team changed the rule: inherited permissions are resolved, and documents without explicit or inherited permissions are excluded. The role tests were rerun and became part of every release.

> [!WARNING]
>
> ### Common Pitfall
>
> Treating missing permissions as public. A document whose permissions the pipeline cannot read is not open to everyone. Resolve inherited permissions and exclude documents whose permissions are unknown.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how permissions are applied.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Permission fields filtered inside the query | Documents with varied access | Safe and precise; permissions must be captured well |
> | Separate indexes per audience | Few, stable audiences | Simple; duplication and drift between indexes |
> | Only public documents indexed | First release, low risk | Safe; limited usefulness |

*Developed as a case:* [An index that remembers what was withdrawn](https://cesarcastrocuba.github.io/docforge-data-engineering/site/procedures-index/index.html).

<a id="sec-feeding-store-procedures"></a>

## 21.6 Worked Example — Feeding the Store Procedures Index

**Context and constraints.** The store knowledge assistant answers questions from store staff about procedures, such as refrigeration checks, opening routines and returns. Its library holds about 38,000 documents in the 14 shared drives of the collaboration suite and a document management system. Chunked, they produce about 410,000 passages. The governance office required that answers respect document permissions and that changes appear within 15 minutes. About 300 documents change on a typical day, and permissions change on about 50.

**Alternatives considered.** The team weighed three ingestion designs.

<a id="tbl-21-8"></a>



Table 21.8: Options considered for feeding the store procedures index

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Built-in indexer of the search service | Fast start | Rejected for production: partial support for the drives, no contextual headers |
| Nightly full rebuild by own pipeline | Simple to reason about | Rejected: could not meet 15 minutes; nine hours per run |
| Incremental push pipeline with change feeds and permission sync | Fresh, permissioned, controllable | Chosen |



**Outcome.** The pipeline read change feeds from the drives and the document system every few minutes. It extracted changed documents with a layout-aware extractor and split them by structure with contextual headers. It embedded new or changed passages with a cached, versioned model. It captured permissions, including inherited ones, and wrote passages with permission fields to the index by upsert. Deletes were applied for removed documents. A weekly reconciliation compared the index with the sources. Lineage events recorded every run.

<a id="tbl-21-9"></a>



Table 21.9: Results of the store procedures ingestion

| Measure                                           | Value              |
|:--------------------------------------------------|:-------------------|
| Documents / passages                              | ~38,000 / ~410,000 |
| First full ingestion                              | ~9 h               |
| Incremental run interval                          | 10 min             |
| Changes within 15 minutes (content / permissions) | 97 % / 99 %        |
| Unauthorized passages in role tests               | 0 (after fix)      |
| Recall at 10 on 120 pre-launch questions          | 0.84 at launch     |





<a id="fig-21-6"></a>

![The procedures ingestion: from change feeds to a permission-aware index within 15 minutes, and the archive move that kept a withdrawn procedure live. Dotted: the weekly reconciliation.](../../assets/diagrams/rendered/ch21-retailer-procedures.png)

*Figure 21.6: The procedures ingestion: from change feeds to a permission-aware index within 15 minutes, and the archive move that kept a withdrawn procedure live. Dotted: the weekly reconciliation.*



**Costs and measures.** Building the pipeline took ten weeks for two data engineers and a search specialist. Running costs were about 3,500 euros a month: extraction compute, embeddings for changed passages and the search service. The first full ingestion cost about 1,800 euros. The role tests ran in continuous integration on every change to the pipeline (<a href="#fig-21-6">Figure 21.6</a>).

**Failure scenario.** Six weeks after launch, staff in one country received answers from a refrigeration procedure that had been withdrawn two weeks earlier. The procedure had not been deleted. Its owner had moved it to an archive folder in the same drive, and the change feed reported a move, not a deletion. The pipeline treated moves as updates and kept indexing the archived document. The weekly reconciliation did not catch it either, because the document still existed in a source.

The team added scope rules: archive folders and documents with an expired validity date are out of scope, and moves out of scope are treated as deletions. Owners got a report of their documents in the index, with validity dates. The assistant began to show the validity date beside each citation. The lesson was that a fresh index must also know what is no longer valid, not only what is new.

> [!NOTE]
>
> ### Review Checklist — Building Ingestion for Retrieval
>
> - □ Every source has an owner, a connector and change detection that includes deletions and permission changes.
> - □ Extraction is layout-aware and tested on the hardest documents.
> - □ Tables, images and diagrams are extracted with structure or described.
> - □ Passages follow document structure and carry contextual headers and stable identities.
> - □ Chunking and enrichment parameters are versioned and changed only with a retrieval test.
> - □ Embeddings are cached by content hash and model version, and re-embedding is estimated before changes.
> - □ The choice of pull or push is recorded with its reasons.
> - □ Indexes are rebuilt beside the live one and switched by alias.
> - □ Permissions, including inherited ones, are captured and filtered inside queries.
> - □ Freshness, deletion and scope are measured, reconciled and reported to owners.

*Developed as a case:* [An index that remembers what was withdrawn](https://cesarcastrocuba.github.io/docforge-data-engineering/site/procedures-index/index.html).

<a id="sec_21_7"></a>

## 21.7 Chapter Review

<a id="sec_21_7_1"></a>

### 21.7.1 Key Takeaways

- Most retrieval failures start in ingestion, not in the model.
- Layout-aware extraction and structure-aware chunking with headers bring the largest gains.
- Cache embeddings by content hash and model version; count re-embedding before changes.
- Built-in indexers start fast; own push pipelines give control. Choose deliberately.
- Capture permissions at ingestion and filter inside the query, never after.
- Freshness covers content, permissions and deletions, each with its own target.
- A fresh index must also know what is no longer valid.

<a id="sec_21_7_2"></a>

### 21.7.2 Review Questions

1.  Why does layout-aware extraction matter for procedures with tables (<a href="#sec-extracting-documents">Section 21.1</a>)?
2.  What does a contextual header add to a passage (<a href="#sec-chunking-and-enrichment">Section 21.2</a>)?
3.  How does caching by content hash reduce the cost of re-ingestion (<a href="#sec-embedding-at-scale">Section 21.3</a>)?
4.  When is a built-in indexer the better choice, and when a push pipeline (<a href="#sec-indexers-and-push">Section 21.4</a>)?
5.  Why did a withdrawn procedure stay in the index, and what rules fixed it (<a href="#sec-feeding-store-procedures">Section 21.6</a>)?

<a id="sec_21_8"></a>

## 21.8 Further Reading

<!-- library:further-reading ch21 -->

- OWASP GenAI Security Project. *OWASP Top 10 for LLM Applications 2026*. 2026.
- Greshake, K. et al. “Not What You’ve Signed Up For: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection”. *AISec*, 2023.
- Lewis, P. et al. “Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks”. *Advances in Neural Information Processing Systems 33*, 2020.
- Anthropic. “Introducing Contextual Retrieval”. 2024.
- Gao, Y. et al. “Retrieval-Augmented Generation for Large Language Models: A Survey”. arXiv:2312.10997, 2023.
- Microsoft. “Indexers in Azure AI Search”. learn.microsoft.com.
- Amazon Web Services. “Amazon Bedrock Knowledge Bases”. docs.aws.amazon.com.
- Google Cloud. “Agent Search on Gemini Enterprise Agent Platform”. cloud.google.com.
- Docling project documentation. docling-project.github.io.
- Apache Tika documentation. tika.apache.org.
- Unstructured. *Unstructured Documentation*. docs.unstructured.io.
- Amazon Web Services. *Amazon Textract Developer Guide*. docs.aws.amazon.com.
- Microsoft. *Azure Document Intelligence Documentation*. learn.microsoft.com.
- Google Cloud. *Document AI*. docs.cloud.google.com.
- LlamaIndex. *LlamaParse Documentation*. docs.cloud.llamaindex.ai.
- Elastic. *Ingest Pipelines and Connectors*. elastic.co/docs.
- OpenSearch Project. *Ingest Pipelines*. docs.opensearch.org.
- deepset. *Haystack Documentation*. docs.haystack.deepset.ai.
- LangChain. *Document Loaders*. docs.langchain.com.
- LlamaIndex. *LlamaIndex Documentation*. developers.llamaindex.ai.

<!-- /library -->

---

← [20. Data Pipelines for Machine Learning](ch20-data-pipelines-for-machine-learning.md) · [Contents](../../README.md) · [22. Working with Vector and Search Stores](ch22-working-with-vector-and-search-stores.md) →
