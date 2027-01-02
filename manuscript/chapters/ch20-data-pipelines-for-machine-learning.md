← [19. DataOps: Delivery, Observability and Cost](ch19-dataops-delivery-observability-and-cost.md) · [Contents](../../README.md) · [21. Building Ingestion for Retrieval](ch21-building-ingestion-for-retrieval.md) →

<a id="sec-data-pipelines-machine-learning"></a>

# 20. Data Pipelines for Machine Learning

A model is only as good as the data it learns from and the data it sees in production. Most of the work behind a dependable model is data engineering: building features, keeping training and serving consistent, versioning data so that results can be reproduced, collecting labels and watching the data a model receives. Data scientists design the model. Data engineers build the pipelines that make it work day after day. The *AI Systems Architecture Handbook* ([Chapter 5](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch05-data-architecture-for-ai-systems.md#sec-data-architecture-ai)) designs data for AI systems at the solution level. The *Data Architecture Handbook*, [Chapter 20 (Data Architecture for AI)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch20-data-architecture-for-ai.md#sec-data-architecture-for-ai), designs the platform for AI. The *Data Governance Handbook*, [Chapter 19 (Governing Data for AI)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch19-governing-data-for-ai.md#sec-governing-data-for-ai), sets the rules for training data. The *AI Software Engineering Handbook* treats the code of AI applications. This chapter covers the pipelines underneath: feature pipelines, feature stores in code, versioning of training data, labeling and annotation, and monitoring of model data. It closes with the features for the retailer’s fresh-food forecast, which worked in training and failed in the stores.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Data scientists rebuild the same features in each notebook.
> - A model scores well offline and poorly in production.
> - Nobody can reproduce the data a model was trained on six months ago.
> - Labels are collected in spreadsheets and their quality is unknown.
> - Models degrade and nobody notices until the business does.

> [!TIP]
>
> ### Key Takeaway
>
> Compute each feature once, the same way for training and serving, from versioned data. Most failures of models in production are failures of the data pipelines around them.

<a id="sec-feature-pipelines"></a>

## 20.1 Feature Pipelines

A feature is an input to a model computed from raw data. Feature pipelines compute features reliably, at the freshness the model needs, for training and for prediction (<a href="#fig-20-1">Figure 20.1</a>).



<a id="fig-20-1"></a>

![Feature pipelines feed both training and serving from the same definitions](../../assets/diagrams/rendered/ch20-features.png)

*Figure 20.1: Feature pipelines feed both training and serving from the same definitions*



<a id="sec_20_1_1"></a>

### 20.1.1 What a Feature Is

**Definition.** A feature is a measurable property of an entity, computed from data, used as an input to a model.

**Purpose.** The term gives data engineers and data scientists a shared unit of work.

**What it includes.** An entity, such as a product in a store on a day. A value, such as sales in the last seven days, average temperature next week or days to the next holiday. A definition in code. A time at which the value was known. Features range from raw attributes to complex aggregates and embeddings. Each feature has an owner, a description and tests, like any data set.

**Why it is needed.** A model is a function of its features. When features are ad hoc expressions in notebooks, nobody can say what a model actually used. Treating features as named, owned data sets makes models understandable and their inputs testable.

<a id="sec_20_1_2"></a>

### 20.1.2 Batch Features

**Definition.** Batch features are computed on a schedule over historical data and stored for later use.

**Purpose.** They provide history for training and slowly changing inputs for prediction.

**What it includes.** Aggregates over windows, such as sales per product and store over 7, 28 and 364 days. Attributes from reference data, such as product category and shelf life. Calendar features, such as holidays and school vacations per region. Computed with the transformation tools of <a href="ch06-transformation-and-elt.md#sec-transformation-and-elt">Chapter 6</a> or the distributed engines of <a href="ch07-distributed-processing-spark-hadoop.md#sec-distributed-processing-spark-hadoop">Chapter 7</a>. Stored in tables partitioned by date for training and as latest values for serving.

**Why it is needed.** Most features for forecasting and classification change daily or slower. Batch pipelines compute them cheaply and reliably. They also produce the long history that training needs.

<a id="sec_20_1_3"></a>

### 20.1.3 Streaming Features

**Definition.** Streaming features are computed continuously from events and updated within seconds or minutes.

**Purpose.** They give models inputs that reflect what has just happened.

**What it includes.** Counts and sums over short windows, such as sales in the last hour. Latest states, such as current stock. Session features, such as items viewed in the current visit. Computed with the stream processors of <a href="ch08-stream-processing.md#sec-stream-processing">Chapter 8</a>, with watermarks and state. Written to a low-latency store for serving and to tables for training history.

**Why it is needed.** A recommendation that ignores what a customer did a minute ago feels blind. A fraud signal computed overnight arrives too late. Streaming features serve decisions that depend on the latest events.

<a id="sec_20_1_4"></a>

### 20.1.4 On-Demand Features

**Definition.** On-demand features are computed at the moment of prediction from data in the request.

**Purpose.** They use information that only exists when the prediction is asked for.

**What it includes.** Features from the request itself, such as basket contents or time of day. Combinations of request data with stored features, such as distance between the customer’s location and a store. Computed by functions called in the serving path. The same functions run on logged requests to produce training data, so that training and serving agree.

**Why it is needed.** Some inputs cannot be precomputed because they depend on the request. Defining them as functions shared between serving and training avoids rewriting them in two languages.

<a id="sec_20_1_5"></a>

### 20.1.5 Point-in-Time Correctness

**Definition.** Point-in-time correctness is the property that each training example uses only feature values that were known at the time of the event it describes.

**Purpose.** It prevents models from learning from information they will not have in production.

**What it includes.** Feature values stored with the time they became valid. Joins of labels to features “as of” the label’s event time, never later. Care with late-arriving data and corrections, which change history. Tests that check no feature value in a training set has a timestamp after its example. Feature stores and table formats with time travel help, as <a href="ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">Chapter 10</a> describes.

**Why it is needed.** A training set that joins today’s customer segment to last year’s purchases leaks the future. The model looks excellent offline and fails in production. Point-in-time joins are the most common source of such leaks and the most important to get right.

<a id="sec_20_1_6"></a>

### 20.1.6 Feature Engineering Code

**Definition.** Feature engineering code is the implementation of feature definitions in a form that pipelines can run and tests can check.

**Purpose.** It turns notebook experiments into production assets.

**What it includes.** Features defined in modules, not notebooks, with a function or query per feature. Unit tests with fixtures for edge cases, such as products with no sales. Data tests on outputs, as <a href="ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering">Chapter 11</a> describes. Code review by both data scientists and data engineers. Packaging and deployment through the delivery pipeline of <a href="ch19-dataops-delivery-observability-and-cost.md#sec-dataops-delivery-observability-cost">Chapter 19</a>. A short example of a windowed feature:

``` sql
-- sales_7d: units sold in the 7 days before the forecast date, per product and store
select f.product_id, f.store_id, f.as_of_date,
       coalesce(sum(s.units), 0) as sales_7d
from forecast_grid f
left join sales_daily s
  on s.product_id = f.product_id and s.store_id = f.store_id
 and s.business_date >= f.as_of_date - interval '7' day
 and s.business_date <  f.as_of_date
group by f.product_id, f.store_id, f.as_of_date
```

**Why it is needed.** A feature that exists only in a notebook is rewritten when the model goes to production. The rewrite rarely matches the original exactly. Writing features as tested modules from the start removes that gap.

<a id="tbl-20-1"></a>



Table 20.1: Feature types

| Feature type | Freshness | Computed by | Stored in | Example |
|:---|:---|:---|:---|:---|
| Batch | Daily or slower | Transformation jobs | Tables, online store | Sales last 28 days |
| Streaming | Seconds to minutes | Stream processors | Online store, tables | Sales last hour |
| On-demand | At request | Serving functions | Logged for training | Basket value now |
| Embedding | Varies | Model inference | Vector or feature store | Product description vector |



**Example.** The retailer’s data scientists each computed “sales in the last week” in their own notebooks. Three versions existed: calendar week, last seven days including today and last seven days excluding today. A promotion model trained on one and served with another produced uplift forecasts 12 % too high. The team defined one feature per window in a shared module, with tests and an owner. All three models were retrained on the shared features, and the promotion forecast error fell back within its target.

> [!WARNING]
>
> ### Common Pitfall
>
> Leaking the future. Joining labels to features without regard to time lets models learn from information that did not yet exist. Join as of the event time and test training sets for timestamps after their examples.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how fresh a feature must be.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Batch, daily | The model acts on daily or slower decisions | Cheapest, simplest; misses recent events |
> | Streaming | Decisions depend on the last minutes | Fresh; stream processing to operate |
> | On-demand | Inputs exist only in the request | Exact; computed in the serving path |

<a id="sec-feature-stores"></a>

## 20.2 Feature Stores in Code

A feature store manages feature definitions, their computation, their storage for training and serving, and their discovery (<a href="#fig-20-2">Figure 20.2</a>).



<a id="fig-20-2"></a>

![A feature store with offline and online stores fed from one definition](../../assets/diagrams/rendered/ch20-store.png)

*Figure 20.2: A feature store with offline and online stores fed from one definition*



<a id="sec_20_2_1"></a>

### 20.2.1 What a Feature Store Does

**Definition.** A feature store is a system that stores feature definitions and values and serves them consistently for training and prediction.

**Purpose.** It removes duplicate feature work and keeps training and serving aligned.

**What it includes.** A registry of features with definitions, owners, entities and descriptions. An offline store with feature history, usually tables in the lakehouse. An online store with latest values for low-latency lookups, usually a key-value store. Materialization jobs that load the online store from the offline store or from streams. Point-in-time joins for training sets. Interfaces for data scientists and serving code.

**Why it is needed.** Without a feature store, each model team builds features, pipelines and lookups again. Their features drift from one another and from production. A feature store makes features shared products, as data products are in <a href="ch13-building-data-products.md#sec-building-data-products">Chapter 13</a>.

<a id="sec_20_2_2"></a>

### 20.2.2 Offline and Online Stores

**Definition.** The offline store holds feature history for training and batch scoring; the online store holds current feature values for real-time prediction.

**Purpose.** Separating them gives each its best storage and access pattern.

**What it includes.** Offline: columnar tables, partitioned by date, read in bulk. Online: key-value store indexed by entity, read by key in milliseconds. Consistency between them: the online value equals the latest offline value for the same entity and time. Freshness objectives per feature. Time to live for online values that should expire.

**Why it is needed.** Training reads millions of rows over years. Serving reads a few values in milliseconds. One store cannot do both well, as <a href="ch15-serving-data.md#sec-serving-data">Chapter 15</a> explains for serving layers. Two stores with one definition can.

<a id="sec_20_2_3"></a>

### 20.2.3 Training-Serving Skew

**Definition.** Training-serving skew is a difference between the feature values a model saw in training and those it receives in production.

**Purpose.** Naming it makes it something to prevent and measure, not a mystery.

**What it includes.** Different code for training and serving, such as SQL in training and Java in serving. Different data sources, such as a cleaned table in training and a raw stream in serving. Different timing, such as end-of-day values in training and midday values in serving. Prevention by one definition used by both paths. Detection by logging served features and comparing them with offline values for the same entities and times.

**Why it is needed.** Skew makes a model that was accurate in testing wrong in production, often without errors. The closing example of this chapter shows how one feature’s definition of a week caused it. Measuring skew is the only way to see it.

<a id="sec_20_2_4"></a>

### 20.2.4 Feature Reuse and Discovery

**Definition.** Feature reuse and discovery are the means by which teams find and use features that others have built.

**Purpose.** They multiply the value of each feature built.

**What it includes.** A searchable registry with descriptions, owners and statistics. Usage records: which models use which features. Certification for features with tests and service levels. Integration with the business catalog of <a href="ch14-metadata-lineage-and-catalog-engineering.md#sec-metadata-lineage-catalog-engineering">Chapter 14</a>. Conventions for naming features by entity and window.

**Why it is needed.** A feature such as “sales in the last 28 days per product and store” serves forecasting, promotion and assortment models. Without discovery, each team builds it again, slightly differently. With it, they share one version.

<a id="sec_20_2_5"></a>

### 20.2.5 Feature Store as Code or as Platform

**Definition.** The choice between feature store as code and as platform concerns how features are managed. A library and conventions in the existing data platform are one way; a dedicated product is the other.

**Purpose.** It matches the investment to the number and needs of models.

**What it includes.** As code: feature definitions in the transformation framework, tables in the lakehouse, a key-value store for serving, and point-in-time joins in a shared library. As platform: an open-source or commercial feature store with registry, materialization and serving built in. Many teams start with code and move to a platform when online serving and reuse grow.

**Why it is needed.** A dedicated feature store for two batch models is overhead. A library of conventions for fifty models with online serving is a burden. Choosing by need avoids both.

<a id="sec_20_2_6"></a>

### 20.2.6 Embeddings as Features

**Definition.** Embeddings as features are vector representations of entities, such as products or customers, used as model inputs.

**Purpose.** They give models dense information about entities learned from text, images or behavior.

**What it includes.** Embeddings computed by models from product descriptions, images or purchase sequences. Stored with the model version that produced them. Recomputed when the model changes, as <a href="ch22-working-with-vector-and-search-stores.md#sec-vector-and-search-stores">Chapter 22</a> describes for retrieval. Served from feature stores or vector stores. Monitored for drift, like other features.

**Why it is needed.** A product embedding lets a forecast learn that a new yoghurt resembles an existing one. It is a feature like any other, with the extra need to track which model produced it.

<a id="tbl-20-2"></a>



Table 20.2: Market examples of feature stores (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Open-source feature stores | <span data-product="feast">Feast</span>, <span data-product="hopsworks">Hopsworks</span> | Registry, offline and online stores, run in house or managed by a vendor |
| Feature stores of data and cloud platforms | <span data-product="amazon-sagemaker-ai">Amazon SageMaker</span> Feature Store, <span data-product="databricks">Databricks</span> Feature Engineering in Unity Catalog, Feature Store on <span data-product="gemini-enterprise-agent-platform">Gemini Enterprise Agent Platform</span> (Google Cloud) | Integrated with that platform’s training and serving; less portable |
| Commercial feature platforms | <span data-product="tecton">Tecton</span> (Databricks) | Streaming and real-time features managed; license and platform dependency |



Examples, not recommendations; check the provider’s current documentation.

<a id="tbl-20-3"></a>



Table 20.3: Features without and with a feature store

| Concern | Without feature store | With feature store |
|:---|:---|:---|
| Duplicate features | Each team builds its own | Shared, discovered |
| Training-serving skew | Common, unmeasured | Prevented by one definition, measured |
| Point-in-time joins | Hand-written per model | Built in |
| Online serving | Custom per model | Standard lookups |
| Lineage of features | Unknown | Registry and lineage |



**Example.** The retailer first managed features as code: definitions in the transformation framework and point-in-time joins in a shared library. That served the six batch models of the first year well. In the second year, the app’s recommendation model needed features updated within a minute and served in 20 milliseconds. The team adopted an open-source feature store for online serving. It kept the offline features in the lakehouse tables that already existed. The recommendation model went live with 34 features, 19 of them reused from earlier models.

> [!WARNING]
>
> ### Common Pitfall
>
> Two definitions of one feature. Writing a feature in SQL for training and again in application code for serving almost guarantees skew. Use one definition for both, and log served values to check.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how features are managed.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Features as code in the existing platform | Few models, mostly batch | Little new infrastructure; online serving built by hand |
> | Open-source feature store | Growing reuse and online serving | Standard registry and serving; operation is yours |
> | Platform or commercial feature store | Many real-time models, little capacity | Managed; dependency and cost |

<a id="sec-versioning-training-data"></a>

## 20.3 Versioning Training Data

A model is the product of code, configuration and data. Code and configuration are versioned by habit. Data must be versioned too, or results cannot be reproduced (<a href="#fig-20-3">Figure 20.3</a>).



<a id="fig-20-3"></a>

![A model version linked to the versions of its code, data and features](../../assets/diagrams/rendered/ch20-version.png)

*Figure 20.3: A model version linked to the versions of its code, data and features*



<a id="sec_20_3_1"></a>

### 20.3.1 Why Version Training Data

**Definition.** Versioning training data is recording exactly which data a model was trained and evaluated on, in a form that can be retrieved later.

**Purpose.** It makes models reproducible, auditable and debuggable.

**What it includes.** Reproduction of a model to investigate a complaint or an error. Comparison of models trained on different data. Evidence for regulators and auditors about the data behind a decision, as the *Enterprise AI Governance Handbook* requires for high-risk systems. Deletion requests that must know which models used a person’s data. Debugging of a model that changed behavior after retraining.

**Why it is needed.** “Which data was this model trained on?” is a question asked months later. Without versions, the answer is a guess. With versions, it is a lookup. For high-risk systems, the <span data-source="eu-regulation-2024-1689">EU AI Act</span> (Article 10) requires governed training, validation and testing data. As amended by Regulation (EU) 2026/1744, this applies from 2 December 2027 or 2 August 2028, by type of system. Versioned snapshots are how engineers show it.

<a id="sec_20_3_2"></a>

### 20.3.2 Snapshots in Table Formats

**Definition.** Snapshots in table formats are immutable versions of tables that can be read by identifier or timestamp.

**Purpose.** They give data versioning on lakehouse tables without copying data.

**What it includes.** Training jobs that record the snapshot identifier of each table they read. Retention of those snapshots for as long as the model is in use, overriding normal expiry, except for erasures: tables with personal data are rebuilt without erased people, or the privacy office approves a recorded exception. Tags on snapshots, such as the model name. Reading by snapshot to reproduce a training set. <a href="ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">Chapter 10</a> describes the mechanics; <a href="ch18-backup-restore-and-recovery-drills.md#sec-backup-restore-recovery-drills">Chapter 18</a> warns about expiry.

**Why it is needed.** Snapshots are almost free when data does not change. Recording the snapshot identifier costs one line in the training job. Without that line, the snapshot expires and the training data is gone.

<a id="sec_20_3_3"></a>

### 20.3.3 Data Version Control Tools

**Definition.** Data version control tools track versions of files and data sets alongside code, often with Git-like commands.

**Purpose.** They extend versioning to data outside table formats, such as images, documents and exported sets.

**What it includes.** Pointers to data files stored in object storage, tracked in the code repository. Branches and commits for data. Reproduction of pipelines from versioned inputs. Branching of whole lakes or catalogs, as <a href="ch19-dataops-delivery-observability-and-cost.md#sec-dataops-delivery-observability-cost">Chapter 19</a> describes. Choice depends on where data lives: table formats for tables, file-based tools for files.

**Why it is needed.** Images, audio and document sets for training often live as files. Table formats do not cover them. File-based version control keeps them reproducible.

<a id="sec_20_3_4"></a>

### 20.3.4 Data Cards and Documentation

**Definition.** Data cards are short documents that describe a training data set: its sources, collection, composition, labels, known limits and intended use.

**Purpose.** They make training data understandable to reviewers, auditors and future engineers.

**What it includes.** Sources and time range. Selection and filtering rules. Composition by key attributes, such as regions and product groups. Label definitions and quality. Known gaps and biases. Personal data and its legal basis. Generated partly from metadata and partly written by the team. Linked to the model version.

**Why it is needed.** A model trained only on large urban stores will forecast badly for rural ones. A data card that states the composition makes that visible before deployment. It also answers many audit questions in one page.

<a id="sec_20_3_5"></a>

### 20.3.5 Splits and Evaluation Sets

**Definition.** Splits and evaluation sets are the division of data into training, validation and test sets, and the fixed sets used to compare models.

**Purpose.** They make model evaluation honest and comparable.

**What it includes.** Time-based splits for forecasting, with test periods after training periods. Splits by entity, such as stores, to test generalization. Fixed evaluation sets versioned and reused across model versions. Guard against leakage between splits, such as the same customer in training and test. Sets for specific risks, such as holidays and new products.

**Why it is needed.** A random split of time series data lets the model see the future and look better than it is. A versioned, time-based evaluation set gives every model version the same honest test.

<a id="tbl-20-4"></a>



Table 20.4: Versioned items for training

| Versioned item | Method | Retained for |
|:---|:---|:---|
| Lakehouse tables | Snapshot identifiers, tags | Life of the model plus audit period |
| Files: images, documents | Data version control, object versions | Life of the model plus audit period |
| Feature definitions | Code repository | Permanent |
| Labels | Versioned label tables | Life of the model plus audit period |
| Evaluation sets | Versioned tables or files | Permanent, as benchmarks |



**Example.** A store manager complained that the forecast for one store had been far too low for a month. The data scientists wanted to retrain the model version in use on its original data. The training job had recorded snapshot identifiers, but snapshot expiry had removed three of the eleven tables after seven days. Reproduction failed. The team added a step to the training job that tags every snapshot it reads. Tagged snapshots are exempt from expiry while the model is deployed. The next investigation reproduced a model from four months earlier in an hour.

> [!WARNING]
>
> ### Common Pitfall
>
> Recording versions that expire. Logging a snapshot identifier is useless if expiry removes the snapshot. Tag snapshots used for training and exempt them from expiry while the model is in use.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how training data is versioned.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Snapshot identifiers and tags in table formats | Training data in lakehouse tables | Cheap, no copies; retention must be managed |
> | Data version control for files | Images, documents, exported sets | Reproducible files; another tool |
> | Full copies of training sets | Small sets, strict audit needs | Simplest to reason about; storage cost |

<a id="sec-labeling-and-annotation"></a>

## 20.4 Labeling and Annotation

Supervised models learn from labeled examples. Labels are data, and their pipelines need the same care as any other (<a href="#fig-20-4">Figure 20.4</a>).



<a id="fig-20-4"></a>

![A labeling pipeline with quality checks and feedback](../../assets/diagrams/rendered/ch20-labels.png)

*Figure 20.4: A labeling pipeline with quality checks and feedback*



<a id="sec_20_4_1"></a>

### 20.4.1 Sources of Labels

**Definition.** Sources of labels are the ways in which correct answers for training examples are obtained.

**Purpose.** Knowing them lets teams choose cheap, reliable labels where possible.

**What it includes.** Natural labels from business outcomes, such as actual sales for a forecast or returns for a quality model. Labels from operational decisions, such as fraud cases confirmed by investigators. Human annotation by staff or vendors, such as tagging product images. Labels proposed by models and checked by people. Weak labels from rules, used in volume and corrected over time.

**Why it is needed.** Natural labels are often free and plentiful. Human annotation is slow and costly. Teams that look for natural labels first save money and get labels that match the business outcome.

<a id="sec_20_4_2"></a>

### 20.4.2 Annotation Guidelines

**Definition.** Annotation guidelines are the written instructions that define each label and how to apply it.

**Purpose.** They make labels consistent across annotators and over time.

**What it includes.** A definition for each label with examples and counter-examples. Rules for ambiguous cases. A process for raising questions and updating guidelines. Versioning of guidelines, linked to the labels produced under each version. Training for annotators with a test set.

**Why it is needed.** Two annotators without guidelines will disagree on many examples. The model learns their disagreement. Clear guidelines, updated as cases arise, turn labeling into a repeatable process.

<a id="sec_20_4_3"></a>

### 20.4.3 Label Quality

**Definition.** Label quality is the degree to which labels are correct and consistent.

**Purpose.** It caps the quality any model can reach.

**What it includes.** Agreement between annotators on a shared sample, measured with statistics such as Cohen’s kappa. Review of a sample by experts. Gold examples with known labels mixed into annotation work. Detection of suspicious labels with models that flag disagreement. Correction loops that fix labels and record changes.

**Why it is needed.** Suppose 15 % of the evaluation labels are wrong. Measured accuracy is then capped near 85 %, whatever the model’s true quality, and noisy training labels limit what it can learn. Measuring label quality tells the team where effort pays off.

<a id="sec_20_4_4"></a>

### 20.4.4 Active Learning and Sampling

**Definition.** Active learning and sampling are methods for choosing which examples to label next.

**Purpose.** They get the most model improvement for each label.

**What it includes.** Random samples for unbiased evaluation sets. Uncertainty sampling: label examples the model is least sure about. Diversity sampling: cover different regions of the data. Samples of rare cases, such as unusual products. Balance between active learning for training and random samples for evaluation.

**Why it is needed.** Labeling a million random examples spends most effort on easy cases the model already gets right. Choosing examples carefully gets the same improvement for a fraction of the cost.

<a id="sec_20_4_5"></a>

### 20.4.5 Annotation with Language Models

**Definition.** Annotation with language models is the use of large models to propose or produce labels, with human review.

**Purpose.** It speeds up labeling while keeping humans responsible for quality.

**What it includes.** Models that classify text, extract fields or tag images under the same guidelines as people. Human review of model labels, fully for samples and spot checks for volume. Agreement between model and human labels measured like agreement between people. Records of which labels came from models. Care with personal data sent to external models, as <a href="ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">Chapter 16</a> and governance rules require.

**Why it is needed.** Language models can label thousands of examples in minutes. They also make confident mistakes. Used as first-pass annotators with measured agreement and human review, they cut cost without hiding errors.

<a id="sec_20_4_6"></a>

### 20.4.6 Labels as Data Sets

**Definition.** Treating labels as data sets means storing, versioning, testing and governing labels like any other data.

**Purpose.** It makes labels traceable and reusable.

**What it includes.** Label tables with example identifier, label, annotator or source, guideline version and time. Tests for valid values and completeness. Versioning, so that each model version records its label version. Access control and retention, since labels may include personal data. Lineage from examples to labels to models.

**Why it is needed.** Labels kept in spreadsheets on a shared drive are lost, overwritten and impossible to audit. Labels as data sets can be traced from a model back to the person or rule that produced them.

<a id="tbl-20-5"></a>



Table 20.5: Market examples of labeling tools (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Open-source annotation tools | <span data-product="cvat">CVAT</span>, <span data-product="label-studio">Label Studio</span> | Run in house; text, image and audio tasks; workforce is yours |
| Annotation platforms and services | <span data-product="labelbox">Labelbox</span>, <span data-product="scale-ai">Scale AI</span>, <span data-product="superannotate">SuperAnnotate</span> | Tools plus managed workforces; data processed by the vendor |
| Labeling in cloud ML platforms | <span data-product="amazon-sagemaker-ai">Amazon SageMaker</span> Ground Truth, <span data-product="azure-machine-learning">Azure Machine Learning</span> data labeling | Integrated with that platform’s training; less portable |



Examples, not recommendations; check the provider’s current documentation.

<a id="tbl-20-6"></a>



Table 20.6: Sources of labels

| Label source | Cost | Quality | Fits |
|:---|:---|:---|:---|
| Natural outcomes | Very low | High for the outcome | Forecasts, churn, returns |
| Operational decisions | Low | Depends on process | Fraud, quality incidents |
| Human annotation | High | Depends on guidelines | Images, text, rare cases |
| Model-proposed, human-checked | Medium | Measured agreement | Volume text and image tasks |
| Weak rules | Very low | Noisy | Bootstrapping |



**Example.** The retailer wanted a model to classify customer service messages by topic. Agents had tagged messages for years, but tags were inconsistent: two agents agreed on only 61 % of a sample. The team wrote guidelines with 14 topics and examples. A language model proposed topics for 40,000 messages under the guidelines. Agents reviewed a sample of 2,000, and agreement between model and agents reached 87 %, close to agreement between trained agents. The classifier trained on these labels routed messages with 84 % accuracy, against 58 % with the old tags.

> [!WARNING]
>
> ### Common Pitfall
>
> Labels without guidelines. Annotators who interpret labels in their own way produce noise that no model can learn past. Write guidelines with examples, measure agreement and fix the guidelines when agreement is low.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how labels are produced for a new model.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Natural labels from outcomes | The outcome is recorded by the business | Cheapest; only for outcome-based tasks |
> | Language model first pass with human review | Text or image tasks in volume | Fast; agreement must be measured |
> | Human annotation by staff or vendors | Expert judgment needed, rare cases | Highest control; slow and costly |

<a id="sec-monitoring-model-data"></a>

## 20.5 Monitoring Model Data

Models do not fail loudly. They drift. Monitoring the data that models receive and produce catches drift before the business does (<a href="#fig-20-5">Figure 20.5</a>).



<a id="fig-20-5"></a>

![Monitoring inputs, predictions and outcomes of a model in production](../../assets/diagrams/rendered/ch20-drift.png)

*Figure 20.5: Monitoring inputs, predictions and outcomes of a model in production*



<a id="sec_20_5_1"></a>

### 20.5.1 Input Data Quality

**Definition.** Input data quality monitoring checks the feature values that a model receives in production against the expectations of <a href="ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering">Chapter 11</a>.

**Purpose.** It catches broken pipelines before they produce bad predictions.

**What it includes.** Freshness of each feature, so a model does not predict on yesterday’s values. Nulls, ranges and types per feature. Volume of prediction requests. Default values used when features are missing, counted. Alerts routed to the owners of the feature pipelines.

**Why it is needed.** A model receiving zeros for a feature because a pipeline failed will still produce predictions. They will just be wrong. Input checks catch this in minutes, while drift checks may take days to notice.

<a id="sec_20_5_2"></a>

### 20.5.2 Data Drift

**Definition.** Data drift is a change in the distribution of model inputs compared with the data the model was trained on.

**Purpose.** It signals that the model may no longer fit the world it is used in.

**What it includes.** Statistical comparisons per feature, such as population stability index or distance between distributions. Comparison windows: training data against the last day or week. Seasonal baselines, since retail data changes by season without real drift. Thresholds per feature, set from history. Drift in embeddings measured with distances between vector distributions.

**Why it is needed.** A forecast trained before a new competitor opened will see different sales patterns afterwards. Drift detection shows that the world changed, which tells the team to check the model, retrain or add a feature.

<a id="sec_20_5_3"></a>

### 20.5.3 Prediction Drift

**Definition.** Prediction drift is a change in the distribution of a model’s outputs over time.

**Purpose.** It gives an early signal when outcomes are not yet known.

**What it includes.** Distributions of predicted values or classes. Share of predictions in each band. Comparison with recent history and with training-time predictions. Alerts for sudden shifts, such as a forecast that doubles overnight. Correlation with input drift to find causes.

**Why it is needed.** Outcomes such as actual sales arrive days or weeks later. Prediction drift arrives immediately. A forecast whose average jumps 40 % in a night is suspect before any sale confirms it.

<a id="sec_20_5_4"></a>

### 20.5.4 Performance against Outcomes

**Definition.** Performance against outcomes is the measurement of model accuracy once the real results are known.

**Purpose.** It is the final test of whether the model still works.

**What it includes.** Joins of predictions with outcomes by entity and time, as natural labels arrive. Metrics suited to the task, such as weighted absolute percentage error for forecasts. Breakdowns by segment, such as store type or product group. Comparison with a simple baseline, such as last year’s sales. Dashboards and alerts when performance falls below agreed levels.

**Why it is needed.** Drift says the inputs changed. Only outcomes say whether that hurts. A model whose error rose from 24 % to 35 % in fresh produce needs action, whatever the drift scores say.

<a id="sec_20_5_5"></a>

### 20.5.5 Feedback Loops

**Definition.** Feedback loops arise when a model’s predictions influence the data later used to evaluate or retrain it.

**Purpose.** Recognizing them prevents models from confirming their own mistakes.

**What it includes.** A forecast that sets orders, which limit sales, which become training labels: a low forecast leads to low stock and low sales. A recommender that shows items, which get clicks because they were shown. Mitigations: record when supply limited outcomes, keep exploration traffic, use outcomes not shaped by the model where possible. Notes in data cards about known loops.

**Why it is needed.** A store that ran out of strawberries sold fewer strawberries. If the model learns that demand was low, next week’s order is lower still. Without correction, the loop drives stock down. Recording stock-outs breaks it.

<a id="sec_20_5_6"></a>

### 20.5.6 Retraining Pipelines

**Definition.** Retraining pipelines are automated workflows that train, evaluate and deploy new model versions from fresh data.

**Purpose.** They keep models current with a controlled, repeatable process.

**What it includes.** Triggers: schedule, drift, performance drop or new data volume. Training on versioned data, as the third section describes. Evaluation against fixed sets and the current model. Promotion only if the new model is better on agreed metrics and segments. Deployment through the delivery practices of <a href="ch19-dataops-delivery-observability-and-cost.md#sec-dataops-delivery-observability-cost">Chapter 19</a>, with shadow or canary release. Records linking each version to its data, code and evaluation.

**Why it is needed.** Manual retraining happens late or never. Automatic retraining without evaluation can deploy a worse model. A pipeline with evaluation gates gives both freshness and safety.

<a id="tbl-20-7"></a>



Table 20.7: Market examples of model monitoring (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Open-source monitoring libraries | <span data-product="evidently">Evidently</span>, <span data-product="nannyml">NannyML</span> (Soda) | Drift and performance reports in house; dashboards and alerts to build |
| Commercial model monitoring | <span data-product="arize-ax">Arize</span>, <span data-product="fiddler">Fiddler</span> | Managed drift, performance and explainability; data sent to the service |
| Monitoring in cloud ML platforms | <span data-product="amazon-sagemaker-ai">Amazon SageMaker</span> Model Monitor, <span data-product="azure-machine-learning">Azure Machine Learning</span> model monitoring, Model monitoring in <span data-product="gemini-enterprise-agent-platform">Gemini Enterprise Agent Platform</span> (Google Cloud) | Integrated with that platform’s endpoints; less portable |



Examples, not recommendations; check the provider’s current documentation.

<a id="tbl-20-8"></a>



Table 20.8: Monitors for models and their data

| Monitor | Signal arrives | Catches | Action |
|:---|:---|:---|:---|
| Input quality | Minutes | Broken feature pipelines | Fix pipeline, fall back |
| Data drift | Hours to days | Changed world | Investigate, retrain |
| Prediction drift | Minutes to hours | Sudden shifts | Investigate inputs |
| Performance vs outcomes | Days to weeks | Real degradation | Retrain or redesign |
| Feedback loop checks | Weeks | Self-confirming errors | Correct labels, explore |



**Example.** The retailer’s replenishment forecast for bakery products drifted in one region over a month. Error rose from 22 % to 31 %. Input checks were green, and drift on most features was small. Performance by segment showed the rise only in stores near a new competitor that had opened with a bakery. The team added a feature for competitor openings near each store from the location data team. After retraining, error in the affected stores fell back to 24 %.

> [!WARNING]
>
> ### Common Pitfall
>
> Monitoring accuracy only. Outcomes arrive late, so accuracy shows problems weeks after they start. Monitor inputs and predictions as well, so that broken pipelines and sudden shifts are caught the same day.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide when a model is retrained.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | On a fixed schedule | Stable domain, regular new data | Predictable; may retrain too often or too late |
> | On drift or performance triggers | Changing domain, good monitoring | Responsive; triggers need tuning |
> | On schedule with triggers for early retraining | Most production models | Balanced; more pipeline logic |

<a id="sec-fresh-food-features"></a>

## 20.6 Worked Example — Features for the Fresh-Food Forecast

**Context and constraints.** The retailer forecast demand for about 6,000 fresh variants in about 220 own and acquired stores: fruit, vegetables, bakery, dairy and ready meals. Stores ordered daily, with a main weekly order on Mondays. Forecasts set orders, and errors meant either waste or empty shelves. The data science team built a new forecasting model with features for recent sales, promotions, weather, holidays and stock-outs. Offline, it reduced weighted absolute percentage error from 31 % to 23 % against the old model. In its first month in the stores, error was 30 %, almost no better than before.

**Alternatives considered.** The teams debated what to do.

<a id="tbl-20-9"></a>



Table 20.9: Options considered for the forecast features

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Retrain with more recent data | Quick | Rejected: did not explain the offline-online gap |
| Roll back to the old model | Safe | Kept as fallback; did not find the cause |
| Log served features and compare with training features | Finds skew directly | Chosen |



**Outcome.** The team logged the features served to the model for every prediction for a week. It compared them with offline values for the same products, stores and dates. Most features matched. One did not: “sales in the last week”. The ordering application had been built before the shared feature module existed, and nobody had moved it over. Training computed it from the offline store, by calendar week from Monday to Sunday. The serving path computed it in the ordering application, as the last seven days up to yesterday. On Mondays the two values matched; later in the week they drifted apart, by up to a third. The team moved the feature into the feature store with one definition, the last seven days, used by both training and serving. It retrained the model on that definition.

<a id="tbl-20-10"></a>



Table 20.10: Forecast features before and after the fix

| Measure | Offline, before fix | Stores, before fix | Stores, after fix |
|:---|:---|:---|:---|
| Forecast error (WAPE) | 23 % | 30 % | 24 % |
| Features with skew above threshold | not measured | 1 of 41 | 0 of 41 |
| Features defined in two places | unknown | 6 | 0 |
| Waste in fresh produce (index) | n/a | 100 | 91 |





<a id="fig-20-6"></a>

![The skewed feature: two definitions of last week’s sales, the fix in the feature store, and the change in the world that no skew check sees. Dashed: the investigation that found the skew.](../../assets/diagrams/rendered/ch20-retailer-forecast.png)

*Figure 20.6: The skewed feature: two definitions of last week’s sales, the fix in the feature store, and the change in the world that no skew check sees. Dashed: the investigation that found the skew.*



**Costs and measures.** Logging and comparison took two weeks for one data engineer. Moving all six double-defined features into the feature store took another six weeks. Skew monitoring became a standard check on every model: served features are sampled daily and compared with offline values. Waste in fresh produce fell by about 9 % over the following quarter, which the commercial team valued well above the project’s cost (<a href="#fig-20-6">Figure 20.6</a>).

**Failure scenario.** Three months later, error in ready meals rose again, to 29 %. Skew checks were green. Monitoring of outcomes by segment showed the rise in stores that had changed their ordering day from Monday to Wednesday. The model had been trained when all stores placed their main weekly fresh order on Mondays. It had learned patterns tied to that day, and none of its features described the ordering schedule. The skew check could not catch this: training and serving computed the same values, but the world had changed under both.

The team added the ordering day and days until the next delivery as features. It also added to the data card a list of operational assumptions in the training data, with an owner for each. Changes to those assumptions now notify the model owner. The lesson was that consistent features prevent skew, but only monitoring of outcomes by segment shows when the world itself has moved.

> [!NOTE]
>
> ### Review Checklist — Data Pipelines for Machine Learning
>
> - □ Features are defined once in tested code and used by both training and serving.
> - □ Training sets are built with point-in-time joins and tested for future leaks.
> - □ Feature owners, descriptions and usage are visible in a registry.
> - □ Served features are logged and compared with offline values to measure skew.
> - □ Every model version records the versions of its code, data, features, labels and evaluation sets.
> - □ Snapshots used for training are exempt from expiry while the model is deployed; erasures trigger a rebuild or a recorded exception.
> - □ Labels follow written guidelines, and their agreement is measured.
> - □ Labels from language models are reviewed on samples and marked as such.
> - □ Inputs, predictions and outcomes are monitored, with breakdowns by segment.
> - □ Retraining runs through evaluation gates before any new version is deployed.

<a id="sec_20_7"></a>

## 20.7 Chapter Review

<a id="sec_20_7_1"></a>

### 20.7.1 Key Takeaways

- Most model failures in production are failures of the data pipelines around them.
- Compute each feature once, the same way for training and serving.
- Point-in-time joins prevent models from learning the future.
- A model is reproducible only if its training data versions are kept as long as the model.
- Labels are data: guide, measure, version and govern them.
- Monitor inputs and predictions the same day, and outcomes by segment as they arrive.
- Consistent features stop skew; only outcome monitoring shows when the world has changed.

<a id="sec_20_7_2"></a>

### 20.7.2 Review Questions

1.  What makes a training set point-in-time correct (<a href="#sec-feature-pipelines">Section 20.1</a>)?
2.  How does a feature store prevent training-serving skew (<a href="#sec-feature-stores">Section 20.2</a>)?
3.  Why must snapshots used for training be exempt from expiry (<a href="#sec-versioning-training-data">Section 20.3</a>)?
4.  How should labels proposed by a language model be checked (<a href="#sec-labeling-and-annotation">Section 20.4</a>)?
5.  Which feature caused the forecast’s offline-online gap, and what did skew checks miss later (<a href="#sec-fresh-food-features">Section 20.6</a>)?

<a id="sec_20_8"></a>

## 20.8 Further Reading

<!-- library:further-reading ch20 -->

- Huyen, C. *Designing Machine Learning Systems*. O’Reilly Media, 2022.
- Sculley, D. et al. “Hidden Technical Debt in Machine Learning Systems”. *Advances in Neural Information Processing Systems* 28, 2015.
- Gebru, T. et al. “Datasheets for Datasets”. *Communications of the ACM*, 64(12), 2021.
- Pushkarna, M., Zaldivar, A. and Kjartansson, O. “Data Cards: Purposeful and Transparent Dataset Documentation for Responsible AI”. *ACM FAccT*, 2022.
- Settles, B. *Active Learning*. Morgan & Claypool, 2012.
- Polyzotis, N., Roy, S., Whang, S. E. and Zinkevich, M. “Data Lifecycle Challenges in Production Machine Learning: A Survey”. *ACM SIGMOD Record* 47(2), 2018.
- Hyndman, R. and Athanasopoulos, G. *Forecasting: Principles and Practice*, 3rd ed. OTexts, 2021.
- Feast documentation. docs.feast.dev.
- Hopsworks. *Hopsworks Documentation*. docs.hopsworks.ai.
- Amazon Web Services. *Amazon SageMaker Feature Store*. docs.aws.amazon.com.
- Databricks. *Feature Engineering and Serving*. docs.databricks.com.
- Google Cloud. *About Feature Store on Gemini Enterprise Agent Platform*. docs.cloud.google.com.
- Tecton. *Documentation*. docs.tecton.ai.
- CVAT.ai. *CVAT Documentation*. docs.cvat.ai.
- HumanSignal. *Label Studio Documentation*. labelstud.io.
- Labelbox. *Documentation*. docs.labelbox.com.
- Scale AI. *Documentation*. scale.com/docs.
- SuperAnnotate. *Documentation*. doc.superannotate.com.
- Amazon Web Services. *Amazon SageMaker Ground Truth*. docs.aws.amazon.com.
- Microsoft. *Set Up a Data Labeling Project in Azure Machine Learning*. learn.microsoft.com.
- Evidently AI. *Evidently Documentation*. docs.evidentlyai.com.
- NannyML. *NannyML Documentation*. nannyml.readthedocs.io.
- Arize AI. *Documentation*. arize.com/docs.
- Fiddler AI. *Documentation*. docs.fiddler.ai.
- Amazon Web Services. *Amazon SageMaker Model Monitor*. docs.aws.amazon.com.
- Microsoft. *Azure Machine Learning Model Monitoring*. learn.microsoft.com.
- Google Cloud. *Model Monitoring Overview*. docs.cloud.google.com.

<!-- /library -->

---

← [19. DataOps: Delivery, Observability and Cost](ch19-dataops-delivery-observability-and-cost.md) · [Contents](../../README.md) · [21. Building Ingestion for Retrieval](ch21-building-ingestion-for-retrieval.md) →
