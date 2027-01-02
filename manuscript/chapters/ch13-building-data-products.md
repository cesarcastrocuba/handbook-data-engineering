← [12. Data Contracts in Code](ch12-data-contracts-in-code.md) · [Contents](../../README.md) · [14. Metadata, Lineage and Catalog Engineering](ch14-metadata-lineage-and-catalog-engineering.md) →

<a id="sec-building-data-products"></a>

# 13. Building Data Products

A table becomes a product when someone outside its team can find it, understand it, trust it and use it without asking. That sounds simple. In practice, most tables fail at least one of those tests. They are hard to find, their meaning lives in one person’s head, nobody promises when they refresh, and access takes a ticket and a week. The idea of data as a product comes from data mesh. It asks domain teams to treat the data they share as something they ship to customers. The *Enterprise Architecture Handbook* ([Section 10.3](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch10-enterprise-information-and-data-architecture.md#sec-data-strategy-products)) describes the operating model that makes domains own products. This chapter describes how engineers build one. It covers product thinking and the ports through which a product is read. It then treats packaging, documentation and the metrics that show whether a product is used. It closes with the retailer’s first data product: available stock.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Domain teams are asked to own and share data, and nobody has shown them how.
> - Consumers copy tables because the original is hard to use or unreliable.
> - You must ship a data set to many consumers with different needs and rhythms.
> - A platform team builds templates for data products and needs a target.
> - You want to know which shared data sets are actually used.

> [!TIP]
>
> ### Key Takeaway
>
> A data product is code, data, contract and owner shipped together. Build it like software: from a template, through a pipeline, with documentation and metrics that show who uses it.

<a id="sec-product-thinking-for-data"></a>

## 13.1 Product Thinking for Data

Product thinking starts with the consumer, not the source. It asks who needs the data, for what decision and with what promise (<a href="#fig-13-1">Figure 13.1</a>).



<a id="fig-13-1"></a>

![From consumer needs to a data product and back through feedback](../../assets/diagrams/rendered/ch13-product-thinking.png)

*Figure 13.1: From consumer needs to a data product and back through feedback*



<a id="sec_13_1_1"></a>

### 13.1.1 What Makes Data a Product

**Definition.** A data product is a data set or stream published by an owning team for others, with a contract, interfaces, documentation and support.

**Purpose.** It sets a bar that separates shared data people can rely on from data that merely exists.

**What it includes.** Characteristics often listed for data products: discoverable, addressable, understandable, trustworthy, natively accessible, interoperable, valuable on its own and secure. In engineering terms, that means a catalog entry, a stable address, documentation and a contract with service levels. It also means ports, shared identifiers, a purpose and access control. A table that lacks these is a data asset, not yet a product.

**Why it is needed.** Calling every table a product empties the word. A clear bar lets teams know what they must add before others build on their data. It also lets consumers tell a product from an intermediate table that may change tomorrow.

<a id="sec_13_1_2"></a>

### 13.1.2 Consumers and Use Cases

**Definition.** The consumers of a data product are the teams and systems that read it; its use cases are the decisions or processes it supports.

**Purpose.** Knowing them shapes every design choice that follows.

**What it includes.** A list of known consumers and their use cases, gathered in interviews before building. For each, the grain, freshness, history and interface they need. The value of each use case, even roughly. Consumers who need very different things may need different ports of one product, or different products. New consumers are added through a request process.

**Why it is needed.** A product built from the source outward serves the source’s structure. A product built from the consumer inward serves decisions. Interviews with three consumers often change the design more than a month of modeling.

<a id="sec_13_1_3"></a>

### 13.1.3 Product Boundaries

**Definition.** The boundary of a data product is the scope of data and responsibility that it covers.

**Purpose.** It avoids products that are too small to be useful or too large to be owned.

**What it includes.** One business concept or event family per product, such as orders, customers or available stock. Ownership by the domain that creates or best understands the data. Source-aligned products that expose a domain’s events and entities close to the source. Consumer-aligned or aggregate products that combine several sources for a use, such as a customer view for marketing. A product can depend on others through their ports.

**Why it is needed.** Products with fuzzy boundaries end up with two owners and none. A boundary that follows a business concept gives a clear owner. It also helps when the product changes, because the domain that changes the concept also changes the product.

<a id="sec_13_1_4"></a>

### 13.1.4 The Product Owner Role

**Definition.** The product owner of a data product is the person accountable for its value, its contract and its roadmap.

**Purpose.** It gives consumers someone who decides, not only someone who fixes.

**What it includes.** Accountability for the contract and service levels. A backlog of consumer requests and improvements. Decisions on breaking changes and deprecation. Regular contact with consumers. Reporting of product metrics. The role is usually part-time in a domain team, combined with engineering or analysis. It is distinct from the data steward role in governance, though one person may hold both.

**Why it is needed.** Without an owner, requests go to whoever is nearest, and priorities follow whoever shouts loudest. An owner weighs requests against value and capacity. Consumers know whom to convince.

<a id="sec_13_1_5"></a>

### 13.1.5 Value and Cost

**Definition.** The value of a data product is the benefit its consumers gain from it; its cost is what it takes to build, run and support.

**Purpose.** Comparing them decides whether a product should grow, stay or be retired.

**What it includes.** Value expressed through use cases, such as orders saved from cancellation or hours of manual work removed. Cost from compute, storage, licenses and engineering time, tagged per product as <a href="ch19-dataops-delivery-observability-and-cost.md#sec-dataops-delivery-observability-cost">Chapter 19</a> describes. Usage as a proxy for value when direct value is hard to measure. A yearly review of each product’s value against its cost.

**Why it is needed.** Products are easy to create and hard to retire. Without a view of value and cost, the platform fills with products that cost money and serve nobody. A yearly review keeps the portfolio honest.

<a id="tbl-13-1"></a>



Table 13.1: Characteristics of a data product and how they are engineered

| Characteristic | Engineering means | Checked by |
|:---|:---|:---|
| Discoverable | Catalog entry with owner and tags | Catalog completeness check |
| Addressable | Stable name or endpoint per version | Naming convention in CI |
| Understandable | Documentation and semantics | Review before publication |
| Trustworthy | Contract, tests, service levels | Monitoring reports |
| Accessible | One or more ports for consumers | Port tests |
| Secure | Access policies and classification | Policy checks |



**Example.** The retailer’s Commerce domain listed 34 tables it considered products. The platform team checked them against the bar. Only five had a contract, and only nine were in the catalog with an owner. Twelve were intermediate tables that consumers had found and started to read. The domain kept six products, promoted after adding contracts and documentation. It closed access to the twelve intermediate tables, after moving their readers to the products. The other sixteen stayed as internal assets.

> [!WARNING]
>
> ### Common Pitfall
>
> Product as a label. Renaming a folder “products” changes nothing. A product needs a contract, an owner, ports, documentation and metrics. If a data set lacks them, call it an asset and keep consumers away until it is ready.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide whether a data set becomes a product.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Promote to product | Several consumers, stable concept, owner willing | Investment in contract and support; others can build on it |
> | Keep as internal asset | Only the owning team uses it | Cheap; close it to outside readers |
> | Merge into an existing product | Overlaps a product’s concept | Fewer products; the other owner must agree |

<a id="sec-ports-and-interfaces"></a>

## 13.2 Ports and Interfaces

A port is a way to read a product. Different consumers need different ports, and each port is part of the contract (<a href="#fig-13-2">Figure 13.2</a>).



<a id="fig-13-2"></a>

![One data product with several output ports for different consumers](../../assets/diagrams/rendered/ch13-ports.png)

*Figure 13.2: One data product with several output ports for different consumers*



<a id="sec_13_2_1"></a>

### 13.2.1 Output Ports

**Definition.** An output port is an interface through which consumers read a data product, with its own technology, address and service level.

**Purpose.** It lets one product serve analysts, applications and partners without copying its logic.

**What it includes.** Table ports in the lakehouse or warehouse for analysis. Stream ports on an event platform for systems that react to change. Application programming interface ports for lookups by key, as <a href="ch15-serving-data.md#sec-serving-data">Chapter 15</a> describes. File or sharing ports for partners. Each port has a contract section: schema, freshness, limits and access. All ports of a product are fed from one core, so that they agree.

**Why it is needed.** Consumers differ in how they read. An analyst wants a table; a web shop wants a fast lookup; a partner wants a file. Forcing all of them through one interface makes some of them copy the data into their own form, and copies drift.

<a id="sec_13_2_2"></a>

### 13.2.2 Input Ports

**Definition.** An input port is the declared way a data product receives its source data.

**Purpose.** It makes a product’s dependencies explicit and testable.

**What it includes.** Subscriptions to source events, extracts from operational databases and reads from other products’ output ports. Each input is declared in the product’s configuration with its contract version. Lineage of <a href="ch14-metadata-lineage-and-catalog-engineering.md#sec-metadata-lineage-catalog-engineering">Chapter 14</a> is emitted from these declarations. A product reads other products only through their output ports, never their internal tables.

**Why it is needed.** A product whose inputs are undeclared cannot be tested or migrated safely. Declared inputs let the platform show who depends on whom. They also let a producer warn its consumer products before a change.

<a id="sec_13_2_3"></a>

### 13.2.3 Discovery and Control Ports

**Definition.** Discovery and control ports are interfaces that expose a product’s metadata, status and controls rather than its data.

**Purpose.** They let catalogs, monitoring and governance tools work with every product the same way.

**What it includes.** A metadata endpoint with the contract, owner, version and lineage. A status endpoint with freshness, last run and open incidents. Access request and approval hooks. Hooks for deletion requests, which <a href="ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">Chapter 16</a> uses. A standard shape for these ports, defined by the platform, so that tools need not learn each product.

**Why it is needed.** Governance at scale needs automation. If every product exposes status and metadata differently, no tool can watch them all. A standard control port makes a hundred products as easy to oversee as ten.

<a id="sec_13_2_4"></a>

### 13.2.4 Shared Identifiers

**Definition.** Shared identifiers are keys that mean the same thing across data products, such as customer, product, store and date.

**Purpose.** They let consumers join products without guessing how keys match.

**What it includes.** An identifier per business entity, owned by one domain, such as the product number from the product information system. Mapping tables for legacy identifiers, published as products themselves. Standard formats for dates, currencies and countries. Rules in the contract that state which identifier each key uses. Master data management in the *Data Architecture Handbook*, [Chapter 2 (Data Modeling)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch02-data-modeling.md#sec-data-modeling), designs the sources of these identifiers.

**Why it is needed.** Products that cannot be joined are islands. The value of a product often comes from combining it with others, such as stock with sales. Shared identifiers make that combination a simple join instead of a project.

<a id="sec_13_2_5"></a>

### 13.2.5 Sharing across Platforms

**Definition.** Sharing across platforms is the publication of a product’s data to consumers on other engines or in other organizations without copying it by hand.

**Purpose.** It extends a product to partners and other clouds while keeping one source.

**What it includes.** Open sharing protocols that expose tables to other engines. Sharing features of warehouses and lakehouses within one provider. Open table formats read directly by other engines, as <a href="ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">Chapter 10</a> describes. Access control and audit on every share. Contracts for shared ports include the partner’s obligations.

**Why it is needed.** Exporting files to partners creates copies that nobody updates or deletes. Sharing protocols keep one copy, under the owner’s control, with access that can be revoked. They also reduce the work of sending files every night.

<a id="tbl-13-2"></a>



Table 13.2: Market examples of data sharing protocols (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Open sharing protocols and catalog interfaces | <span data-product="delta-sharing">Delta Sharing</span>, Iceberg REST catalogs with credential vending | Readers on many engines; the owner keeps one copy |
| Sharing within a platform | <span data-product="google-bigquery">BigQuery</span> sharing (Google Cloud), Databricks Delta Sharing, <span data-product="microsoft-fabric">Microsoft Fabric</span> external data sharing, <span data-product="snowflake">Snowflake</span> Secure Data Sharing | Simple inside that platform; readers outside need connectors or copies |



Examples, not recommendations; check the provider’s current documentation.

<a id="tbl-13-3"></a>



Table 13.3: Output ports of a data product

| Port | Consumer | Typical service level | Main risk |
|:---|:---|:---|:---|
| Table | Analysts, reports, models | Fresh by a time of day | Heavy queries, wide access |
| Stream | Systems that react | Seconds after the event | Replays, ordering |
| API | Applications, lookups | Milliseconds, high availability | Load spikes, caching |
| Share or file | Partners | Daily or weekly | Copies outside control |



**Example.** The retailer’s customer product started with a single table port. The marketing tool, the contact center and the app all wanted customer data in their own way. Each built an export from the table, and three copies drifted. The domain added a stream port for changes to customer preferences and an API port for lookups by customer number. The three exports were retired in four months. Consent changes now reach every consumer within a minute instead of the next night.

> [!WARNING]
>
> ### Common Pitfall
>
> One port for everything. Forcing applications to query an analytical table for lookups overloads it and gives slow answers. Give applications an API or stream port fed from the same core.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide which ports a product offers first.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Table port only | Consumers are analysts and models | Simple; applications will copy |
> | Table and stream ports | Some consumers must react to change | Fresh for systems; two ports to operate |
> | Table, stream and API ports | Applications need lookups too | Serves all; highest operating effort |

<a id="sec-packaging-and-deployment"></a>

## 13.3 Packaging and Deployment

A product is shipped as a unit. Its code, configuration, contract and infrastructure move together through one pipeline (<a href="#fig-13-3">Figure 13.3</a>).



<a id="fig-13-3"></a>

![A data product repository built and deployed as one unit](../../assets/diagrams/rendered/ch13-packaging.png)

*Figure 13.3: A data product repository built and deployed as one unit*



<a id="sec_13_3_1"></a>

### 13.3.1 The Product Repository

**Definition.** The product repository is the version-controlled home of everything that defines a data product.

**Purpose.** It makes the product reproducible and its changes reviewable as a whole.

**What it includes.** Transformation code and tests. The contract file. Infrastructure definitions for storage, compute and ports. Access policies. Documentation sources. Configuration per environment. A manifest that names the product, owner, version and ports. One repository per product, or a folder per product in a domain repository; the choice matters less than keeping each product’s parts together.

**Why it is needed.** Code often lives in one place, infrastructure in another and the contract in a wiki. A change to one then silently breaks the others. One repository makes a pull request show the full impact of a change.

<a id="sec_13_3_2"></a>

### 13.3.2 Product Templates

**Definition.** A product template is a starter repository provided by the platform team, with the standard structure, checks and pipelines already in place.

**Purpose.** It lets domain teams build products that meet the bar from day one.

**What it includes.** A folder layout and manifest. Example models, tests and a contract. Pipelines for build, test and deployment. Standard control ports. Default monitoring, cost tags and access policies. A command that creates a new product from the template and registers it. The template is versioned, and products can adopt new versions.

``` yaml
# product.yaml at the root of a product repository created from the template
name: available-stock
domain: supply-chain
owner: {team: supply-stock, contact: stock-product-owner}
template: data-product-template@3.2.0      # upgrades are tracked per product
contract: contracts/available_stock.yaml
output_ports:
  - {name: stock_table, kind: table, location: lakehouse.supply.available_stock}
  - {name: stock_api, kind: api, path: /stock/v1}
  - {name: stock_events, kind: stream, topic: supply.stock.changed.v1}
control_ports: [freshness, quality, lineage, usage, cost]
classification: internal
```

**Why it is needed.** Asking every domain to assemble a product from scratch produces as many shapes as domains. A template produces the same shape every time. It also carries the platform’s improvements to all products that adopt them.

<a id="sec_13_3_3"></a>

### 13.3.3 Infrastructure as Code for Products

**Definition.** Infrastructure as code for products is the definition of a product’s storage, compute, ports and permissions in versioned files applied by automation.

**Purpose.** It creates and changes a product’s resources the same way in every environment.

**What it includes.** Definitions of schemas, tables, topics, endpoints and service identities. Permissions for input and output ports. Modules provided by the platform for common resources. Plans reviewed in pull requests before they are applied. No manual changes in production. The *Secure Software Delivery Handbook* treats infrastructure as code and its controls in depth.

**Why it is needed.** Resources created by hand differ between environments and leave no record. When a product moves or is rebuilt after an incident, nobody knows its exact setup. Code makes the setup reproducible.

<a id="sec_13_3_4"></a>

### 13.3.4 Deployment Pipelines

**Definition.** A deployment pipeline for a data product builds, tests and releases the product’s code and resources through environments.

**Purpose.** It makes releases routine and reversible.

**What it includes.** Build, unit tests and contract tests come first. Deployment to a test environment and integration tests on sample data follow. Approval for breaking changes, deployment to production and registration in the catalog close the run. Blue-green or shadow deployment for changes to logic, so that new outputs can be compared with old ones. Automatic rollback when post-deployment checks fail. <a href="ch19-dataops-delivery-observability-and-cost.md#sec-dataops-delivery-observability-cost">Chapter 19</a> treats continuous delivery for data in general.

**Why it is needed.** Manual deployments of data products repeat the errors of manual software releases. A pipeline gives each release the same checks. It also leaves a record of what was deployed, when and by whom.

<a id="sec_13_3_5"></a>

### 13.3.5 Versions of a Product

**Definition.** Versions of a product are the numbered releases of its code and contract, visible to consumers.

**Purpose.** They let consumers know what changed and depend on a known state.

**What it includes.** A semantic version on the product, tied to the contract version. Release notes generated from merged changes. Major versions published side by side during migrations, as Chapter 12 describes. Version visible in the catalog and in the control port. The version of the data, such as table snapshots, is distinct from the version of the code and tracked separately.

**Why it is needed.** A consumer who asks “what changed last week?” needs an answer in minutes. Versioned releases with notes give it. They also make an incident easier to trace to a release.

<a id="tbl-13-4"></a>



Table 13.4: Parts of a data product and who changes them

| Part of a product | Lives in | Changed by | Reviewed by |
|:---|:---|:---|:---|
| Transformation code | Product repository | Product team | Peers |
| Contract | Product repository | Product owner | Main consumers |
| Infrastructure | Product repository, platform modules | Product team | Platform team for modules |
| Access policies | Product repository | Product owner | Governance for sensitive data |
| Documentation | Product repository, rendered to catalog | Product team | Consumers |



**Example.** Before templates, the retailer’s domains took about seven weeks to put a new product into production. Most of the time went into infrastructure requests, monitoring setup and catalog entries. The platform team built a template with all three. The next product, returns by reason, went live in eleven days. The template had a gap: it set no cost tags on streaming resources. Two products ran for a quarter without their costs being visible, until the template’s next version fixed it.

> [!WARNING]
>
> ### Common Pitfall
>
> Templates that cannot evolve. A template copied once and never updated leaves early products behind. Version the template, provide an upgrade path and track which products run old versions.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how products are structured in repositories.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One repository per product | Products with separate teams or lifecycles | Clear ownership; many repositories to maintain |
> | One repository per domain, folder per product | Small domains, shared tooling | Fewer repositories; boundaries need discipline |
> | One platform repository for all | Very small estates | Simple start; ownership blurs as it grows |

<a id="sec-documentation-and-discoverability"></a>

## 13.4 Documentation and Discoverability

A product nobody finds or understands is not used. Documentation and discoverability are part of the product, not an extra (<a href="#fig-13-4">Figure 13.4</a>).



<a id="fig-13-4"></a>

![How a consumer finds, understands and gets access to a product](../../assets/diagrams/rendered/ch13-discover.png)

*Figure 13.4: How a consumer finds, understands and gets access to a product*



<a id="sec_13_4_1"></a>

### 13.4.1 The Product Page

**Definition.** The product page is the entry in the catalog that presents a data product to potential consumers.

**Purpose.** It answers, in one place, whether the product fits a consumer’s need.

**What it includes.** Purpose and use cases in two or three sentences. Owner and support channel. Ports with addresses and examples. Contract summary with service levels and current measurements. Grain, key fields and definitions. Known limitations and open issues. Version and release notes. Lineage to sources and to main consumers. The page is generated from the repository, so it never goes stale.

**Why it is needed.** Consumers judge a product in a few minutes. If the page does not answer their question, they ask a colleague, copy a table they know or build their own. A good page wins the consumer before a shortcut does.

<a id="sec_13_4_2"></a>

### 13.4.2 Examples and Sample Queries

**Definition.** Examples and sample queries are ready-to-run snippets that show how to read a product for common use cases.

**Purpose.** They shorten the time from finding a product to using it correctly.

**What it includes.** Queries for the main use cases, such as “stock of a product in all stores of a region”. Examples per port: SQL for tables, client code for APIs, consumer configuration for streams. Notes on common mistakes, such as joining on the wrong date. Examples tested in the build, so that they still run after changes.

**Why it is needed.** Many errors come from using a correct product the wrong way. A tested example shows the right way. It is often copied as the starting point for a consumer’s work, which spreads good practice.

<a id="sec_13_4_3"></a>

### 13.4.3 Semantic Descriptions

**Definition.** Semantic descriptions are the business meanings of a product’s fields and records, linked to the business glossary.

**Purpose.** They let a consumer from another domain understand the data without its creators.

**What it includes.** Field descriptions drawn from the contract. Links to glossary terms, such as available stock or net sales. Units, currencies, time zones and rounding. Valid values for codes. Business rules applied, such as exclusions. Descriptions written for a reader who knows the business but not the source system.

**Why it is needed.** Field names are written by engineers for engineers. A buyer reading “avl_qty_net” cannot tell whether it includes reserved stock. A description in plain words answers that before the wrong decision is made.

<a id="sec_13_4_4"></a>

### 13.4.4 Search and Tags

**Definition.** Search and tags are the means by which consumers find products in a catalog among thousands of assets.

**Purpose.** They connect a consumer’s words to the right product.

**What it includes.** Names that use business words. Tags for domain, business concept, classification and certification. Synonyms in the glossary, so that “inventory” finds “stock”. Ranking that favors certified products and those with more use. Hiding of deprecated and internal assets from default search. Search in natural language through assistants, described in <a href="ch14-metadata-lineage-and-catalog-engineering.md#sec-metadata-lineage-catalog-engineering">Chapter 14</a>.

**Why it is needed.** In a catalog with 2,400 tables, a search for “stock” returns dozens. Without tags and ranking, a consumer picks the first result, often an old copy. With them, the certified product appears first.

<a id="sec_13_4_5"></a>

### 13.4.5 Access Requests

**Definition.** An access request is the process by which a consumer asks for and receives permission to read a product.

**Purpose.** It makes access quick for legitimate use while keeping control.

**What it includes.** A request button on the product page. Automatic approval for products classified as internal, under policy. Owner approval for confidential data and governance approval for personal data. Time-limited access with review. Access granted to groups or service identities, not individuals where possible. A record of every grant. <a href="ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">Chapter 16</a> and the *Data Governance Handbook*, [Chapter 11 (De-identification and Obfuscation)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch11-de-identification-and-obfuscation.md#sec-de-identification), set the rules.

**Why it is needed.** If access takes weeks, consumers find ways around it, such as asking a colleague for an extract. A fast, recorded process keeps use inside the controls. Most requests for internal data can be approved by policy in seconds.

<a id="tbl-13-5"></a>



Table 13.5: Elements of a product page

| Element of the page         | Source                        | Updated       |
|:----------------------------|:------------------------------|:--------------|
| Purpose, owner, ports       | Product manifest              | Every release |
| Contract and service levels | Contract file and monitoring  | Every run     |
| Field descriptions          | Contract and glossary         | Every release |
| Examples                    | Tested snippets in repository | Every release |
| Lineage                     | Emitted by pipelines          | Every run     |
| Usage                       | Access logs                   | Daily         |



**Example.** The retailer’s catalog search for “stock” returned 61 assets. A survey showed that two thirds of analysts picked the wrong one at least once. The platform team certified the available-stock product, added synonyms and hid deprecated tables. The first result for “stock”, “inventory” and “availability” became the product page. Requests to the Supply Chain team about which stock table to use fell from about twelve a week to two.

> [!WARNING]
>
> ### Common Pitfall
>
> Documentation written once. A product page written at launch and never updated misleads within months. Generate pages from the repository and the monitoring, so that they change with the product.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how access to a product is granted.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Automatic by policy | Internal data, no personal fields | Fast; relies on correct classification |
> | Owner approval | Confidential data | Controlled; owner becomes a bottleneck |
> | Governance approval | Personal or regulated data | Strongest control; slow without clear rules |

<a id="sec-product-metrics"></a>

## 13.5 Product Metrics

A product without metrics cannot be improved or retired on evidence. Metrics show use, reliability and cost (<a href="#fig-13-5">Figure 13.5</a>).



<a id="fig-13-5"></a>

![Three families of product metrics feeding the yearly review, with the retailer’s example](../../assets/diagrams/rendered/ch13-metrics.png)

*Figure 13.5: Three families of product metrics feeding the yearly review, with the retailer’s example*



<a id="sec_13_5_1"></a>

### 13.5.1 Usage Metrics

**Definition.** Usage metrics measure who reads a product, how often and through which ports.

**Purpose.** They show whether the product delivers value and to whom.

**What it includes.** Distinct consumers per month, by team and by system. Queries, API calls or stream subscriptions per port. Reads of each field, which show what can be removed. New consumers and lost consumers. Usage drawn from access logs, query history and lineage. Personal identities are aggregated where privacy requires it.

**Why it is needed.** An owner who does not know who uses the product cannot warn them of changes or judge its value. Usage data turns guesses into facts. It also finds fields that nobody reads and can be retired.

<a id="sec_13_5_2"></a>

### 13.5.2 Reliability Metrics

**Definition.** Reliability metrics measure how well a product keeps the promises of its contract.

**Purpose.** They show consumers whether to trust the product and owners where to invest.

**What it includes.** Share of periods meeting freshness, completeness and availability objectives. Incidents per quarter by severity. Contract breaches and their causes. Time to detect and to restore. Error budgets consumed. These metrics come from the checks of <a href="ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering">Chapter 11</a> and the monitoring of <a href="ch19-dataops-delivery-observability-and-cost.md#sec-dataops-delivery-observability-cost">Chapter 19</a>.

**Why it is needed.** Trust is earned by keeping promises and showing it. A product page that displays reliability over time convinces consumers more than any assurance from its owner.

<a id="sec_13_5_3"></a>

### 13.5.3 Satisfaction and Feedback

**Definition.** Satisfaction and feedback are the consumers’ views of a product, collected regularly and through issues.

**Purpose.** They capture needs and frustrations that usage and reliability cannot show.

**What it includes.** Short surveys of main consumers, once or twice a year. Issues and requests in the product’s tracker. Comments on the product page. Meetings with the largest consumers. A simple score, such as the likelihood of recommending the product to a colleague, tracked over time.

**Why it is needed.** A product can be used and reliable while consumers struggle with it. They may work around a missing field or a confusing definition. Feedback reveals those struggles before consumers build their own copy.

<a id="sec_13_5_4"></a>

### 13.5.4 Cost per Product

**Definition.** Cost per product is the total of compute, storage, licenses and effort attributed to a data product.

**Purpose.** It lets owners compare a product’s cost with its use and value.

**What it includes.** Cost tags on all resources of the product, set by the template. Shared platform costs allocated by a stated rule. Engineering effort estimated from team time. Cost per consumer or per query as a simple ratio. Trends that show growth before it surprises anyone. Chapter 19 treats cost control in code.

**Why it is needed.** A product that costs 200,000 euros a year and serves two reports may be worth it or not. Without the figure, nobody can ask. With it, the owner can simplify, reprice or retire.

<a id="sec_13_5_5"></a>

### 13.5.5 The Product Review

**Definition.** The product review is a regular assessment of each product’s usage, reliability, feedback and cost that decides its future.

**Purpose.** It keeps the portfolio of products aligned with value.

**What it includes.** A yearly review for each product, quarterly for the most critical. Inputs from the four metric families. Decisions: invest, keep, simplify, merge or retire. Retirement follows the deprecation path of <a href="ch12-data-contracts-in-code.md#sec-data-contracts-in-code">Chapter 12</a>. Results shared with the chief data officer and domain leads.

**Why it is needed.** Without reviews, products accumulate. Each costs a little and together they cost a lot. A review with numbers makes the hard decision to retire a product a matter of evidence, not of opinion.

<a id="tbl-13-6"></a>



Table 13.6: Metric families for the product review

| Metric family | Example indicator | Source | Used for |
|:---|:---|:---|:---|
| Usage | Distinct consumers per month | Access logs, lineage | Value, change notices |
| Reliability | Days meeting freshness objective | Checks, monitoring | Trust, investment |
| Feedback | Recommendation score | Surveys, issues | Priorities |
| Cost | Euros per month, per consumer | Cost tags | Simplify or retire |



**Example.** In its first product review, the retailer looked at nine live products. Seven had growing use and met their objectives. One, a weekly promotions summary, had two consumers and cost about 90,000 euros a year, mostly for a large daily rebuild. The owner changed it to incremental processing and cut its cost by two thirds. The ninth product had one consumer, a report that had itself not been opened in five months. It was retired after a 60-day notice that nobody answered.

> [!WARNING]
>
> ### Common Pitfall
>
> Counting queries as value. A product queried a million times by one automated job is not more valuable than one read daily by twenty buyers. Count distinct consumers and use cases, not only calls.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what to do with a product that has few consumers.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Keep and promote | Valuable use case, little awareness | Effort in documentation and outreach |
> | Simplify or reduce frequency | Use is real but cost is high | Lower cost; consumers accept less freshness |
> | Retire with notice | No value shown in a year | Saves cost; last consumers must move |

<a id="sec-shipping-available-stock"></a>

## 13.6 Worked Example — Shipping the Available-Stock Product

**Context and constraints.** The enterprise architecture named available stock as the first enterprise data product. Its owner was Supply Chain. It promised freshness of 60 seconds from a store sale and completeness of at least 99.5 % of active product-location pairs. The estate held about 19 million active pairs across stores, warehouses and the web shop. Six consumers needed it: the web shop, the app, the marketplace, the store app, replenishment and customer service. Before the product, each had its own stock feed. Store stock came from the stream job of <a href="ch08-stream-processing.md#sec-stream-processing">Chapter 8</a>, but the web shop’s warehouse feed was 15 minutes old. About 2 % of web shop orders were cancelled for missing stock.

**Alternatives considered.** The team compared three designs.

<a id="tbl-13-7"></a>



Table 13.7: Options considered for the available stock product

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| One shared table refreshed every minute | Simple, one port | Rejected: applications needed lookups in milliseconds |
| Six feeds, each improved | No change for consumers | Rejected: six logics, six definitions of available |
| One product with stream, table and API ports | One definition, ports for each consumer | Chosen |



**Outcome.** The product consumed sales, receipts, transfers and reservations as events. It computed available stock per product and location in a stream processor, as <a href="ch08-stream-processing.md#sec-stream-processing">Chapter 8</a> describes. A stream port published changes. A table port in the lakehouse held the current state and history for analysis. An API port served lookups for the web shop and the app, backed by a key-value store. The definition of available was written once in the contract: on hand, minus reserved, minus a safety buffer set per category.

<a id="tbl-13-8"></a>



Table 13.8: Available stock before and after six months

| Measure | Before | After six months |
|:---|:---|:---|
| Definitions of available stock | 6 | 1 |
| Freshness at p95 | ~15 min (web shop) | 41 s |
| Completeness of active pairs | not measured | 99.7 % |
| Web shop orders cancelled for missing stock | ~2 % | ~1.3 % |
| Consumers on the product | 0 | 6 |





<a id="fig-13-6"></a>

![The available-stock product: one definition, three ports for six consumers, its promises, and the uncontracted input that failed](../../assets/diagrams/rendered/ch13-retailer-stock.png)

*Figure 13.6: The available-stock product: one definition, three ports for six consumers, its promises, and the uncontracted input that failed*



**Costs and measures.** The product took five months with four engineers from Supply Chain and help from the platform team. Running costs were about 26,000 euros a month, mostly for stream processing and the key-value store. The six retired feeds had cost about 14,000 euros a month together. The difference was justified by cancelled orders. The fall from 2 % to 1.3 % kept about 0.7 % of web orders that would otherwise have been cancelled (<a href="#fig-13-6">Figure 13.6</a>).

**Failure scenario.** In the fourth month, a warehouse management release changed how transfers between warehouses were reported. Transfers arrived as a single event at the destination instead of two events, one per location. The product’s stream processor kept the stock in the origin warehouse unchanged. Over three days, about 2,300 product-location pairs showed stock that had already left. The completeness check passed, because every pair still had a value. Customer service noticed a rise in calls about late orders.

The contract for transfer events had not existed, because warehouse events were an input, not a product. The team added a contract for the warehouse events with a consumer declaration from the stock product. It added a reconciliation that compared stock per warehouse with the warehouse system each hour. It also added a check that the sum of stock across locations changes only by sales, receipts and adjustments, never by transfers. The lesson was that a product is only as reliable as its least contracted input.

> [!NOTE]
>
> ### Review Checklist — Building Data Products
>
> - □ Each product meets the bar: catalog entry, address, documentation, contract, ports and access control.
> - □ Consumers and use cases are known before the product is designed.
> - □ Boundaries follow a business concept, and the owner is in the domain that understands it.
> - □ Each port has its own contract section and is fed from one core.
> - □ Inputs are declared, and other products are read only through their output ports.
> - □ Products are built from a versioned template with infrastructure as code.
> - □ The product page is generated from the repository and monitoring.
> - □ Access for internal data is approved by policy; sensitive data needs approval.
> - □ Usage, reliability, feedback and cost are measured per product.
> - □ Every product is reviewed at least yearly and retired when it no longer serves.

<a id="sec_13_7"></a>

## 13.7 Chapter Review

<a id="sec_13_7_1"></a>

### 13.7.1 Key Takeaways

- A data product is data, code, contract and owner shipped together for others.
- Design from the consumers’ decisions inward, not from the source outward.
- Offer the ports consumers need, all fed from one core so they agree.
- Templates and infrastructure as code make every product meet the bar from day one.
- Documentation and fast access win consumers before shortcuts do.
- Measure distinct consumers, reliability, feedback and cost, and review products yearly.
- A product is only as reliable as its least contracted input.

<a id="sec_13_7_2"></a>

### 13.7.2 Review Questions

1.  What separates a data product from a data asset (<a href="#sec-product-thinking-for-data">Section 13.1</a>)?
2.  Why should all ports of a product be fed from one core (<a href="#sec-ports-and-interfaces">Section 13.2</a>)?
3.  What does a product template provide to a domain team (<a href="#sec-packaging-and-deployment">Section 13.3</a>)?
4.  Why are distinct consumers a better usage metric than query counts (<a href="#sec-product-metrics">Section 13.5</a>)?
5.  Which input failed the available-stock product, and what did the team add (<a href="#sec-shipping-available-stock">Section 13.6</a>)?

<a id="sec_13_8"></a>

## 13.8 Further Reading

<!-- library:further-reading ch13 -->

- Dehghani, Z. *Data Mesh: Delivering Data-Driven Value at Scale*. O’Reilly Media, 2022.
- Dehghani, Z. “How to Move Beyond a Monolithic Data Lake to a Distributed Data Mesh”. martinfowler.com, 2019.
- Machado, I. A., Costa, C. and Santos, M. Y. “Data Mesh: Concepts and Principles of a Paradigm Shift in Data Architectures”. *Procedia Computer Science* 196, 2022.
- Strengholt, P. *Data Management at Scale*, 2nd ed. O’Reilly Media, 2023.
- Delta Sharing protocol specification. delta.io.
- Morris, K. *Infrastructure as Code*, 3rd ed. O’Reilly Media, 2025.
- Cagan, M. *Inspired: How to Create Tech Products Customers Love*, 2nd ed. Wiley, 2017.
- Apache Software Foundation. *Apache Iceberg REST Catalog API Specification*. iceberg.apache.org.
- Google Cloud. *Introduction to BigQuery Sharing*. docs.cloud.google.com.
- Databricks. *What is Delta Sharing?*. docs.databricks.com.
- Microsoft. *External Data Sharing in Microsoft Fabric*. learn.microsoft.com.
- Snowflake. *About Secure Data Sharing*. docs.snowflake.com.

<!-- /library -->

---

← [12. Data Contracts in Code](ch12-data-contracts-in-code.md) · [Contents](../../README.md) · [14. Metadata, Lineage and Catalog Engineering](ch14-metadata-lineage-and-catalog-engineering.md) →
