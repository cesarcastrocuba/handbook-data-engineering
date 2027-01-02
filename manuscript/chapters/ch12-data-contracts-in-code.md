← [11. Data Testing and Quality Engineering](ch11-data-testing-and-quality-engineering.md) · [Contents](../../README.md) · [13. Building Data Products](ch13-building-data-products.md) →

<a id="sec-data-contracts-in-code"></a>

# 12. Data Contracts in Code

Most data breaks at a boundary. A team that owns an application renames a column, and three teams downstream find out from their dashboards. Nobody acted in bad faith. The producer did not know who depended on the column, and the consumers had never said. A data contract is the written agreement that closes that gap. It states what a producer promises, in a form that machines can check and people can read. Contracts are not new in software: interfaces between services have had them for decades. What is new is applying the same discipline to tables, files and event streams. This chapter describes what a contract holds and how it is checked in continuous integration. It then covers breaking changes, the duties of each side and the tools that support contracts. It closes with the contract for store sales, read by 14 consumers.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A change in a source system breaks pipelines several times a year.
> - Consumers cannot tell which fields of a data set are stable and which may change.
> - Producers do not know who reads their data.
> - You are building a data product and must state what it promises.
> - An audit asks who agreed to the meaning and quality of a critical data set.

> [!TIP]
>
> ### Key Takeaway
>
> A contract is a promise that a machine can check. Write it next to the producer’s code, test it before every release and change it only with notice.

<a id="sec-what-a-contract-holds"></a>

## 12.1 What a Contract Holds

A contract is more than a schema. It records structure, meaning, quality, service levels and the people behind them. The *Solutions Architecture Handbook* ([Section 9.3](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch09-data-architecture.md#sec_9_3)) explains why contracts matter between systems. This section lists what goes into one (<a href="#fig-12-1">Figure 12.1</a>).



<a id="fig-12-1"></a>

![The parts of a data contract around the data set it describes](../../assets/diagrams/rendered/ch12-contract-parts.png)

*Figure 12.1: The parts of a data contract around the data set it describes*



<a id="sec_12_1_1"></a>

### 12.1.1 Schema

**Definition.** The schema part of a contract lists the fields of the data set with their names, types, nullability and keys.

**Purpose.** It fixes the structure on which every consumer’s code depends.

**What it includes.** Field names and types in a neutral notation that maps to each engine. Required and optional fields. Primary and natural keys. Allowed values for codes. Nested structures for documents and events. Partitioning when consumers depend on it. The schema may refer to a registry entry, as <a href="ch02-data-formats-serialization.md#sec-data-formats-serialization">Chapter 2</a> describes, rather than repeat it.

**Why it is needed.** Every consumer writes code against field names and types. A schema in the contract turns the producer’s internal choice into a public promise. It is the part that machines check most easily, which makes it the first to automate.

<a id="sec_12_1_2"></a>

### 12.1.2 Semantics

**Definition.** The semantics part of a contract defines what each field and record means in business terms.

**Purpose.** It prevents two teams from reading the same number in two different ways.

**What it includes.** A definition for the record, such as “one line per item sold, net of discounts, before returns”. A definition per field, with units, currency, time zone and rounding. The grain of the data set. Rules for nulls and special values. Links to business glossary terms owned under the *Data Governance Handbook*, [Chapter 5 (Inventory, Catalog and Metadata)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch05-inventory-catalog-and-metadata.md#sec-inventory-catalog-metadata). Examples of typical records.

**Why it is needed.** A field named amount says nothing about tax, currency or returns. Teams fill the gap with assumptions, and their reports disagree. A definition in the contract ends the guessing before it starts.

<a id="sec_12_1_3"></a>

### 12.1.3 Quality Rules

**Definition.** The quality part of a contract states the checks that the producer guarantees to run and pass before publication.

**Purpose.** It moves quality checks from each consumer to one place at the source.

**What it includes.** Rules in the dimensions of <a href="ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering">Chapter 11</a>: completeness, validity, uniqueness, consistency and timeliness. Thresholds, such as at most 0.1 % of rows with an unknown store. The action when a rule fails, such as holding the publication. Rules are written in the same language as the pipeline’s checks, so that the contract and the pipeline cannot drift apart.

**Why it is needed.** When the producer states its checks, consumers can stop writing private ones. When the producer does not, every consumer tests the same things differently, and nobody knows which check is right.

<a id="sec_12_1_4"></a>

### 12.1.4 Service Levels

**Definition.** The service level part of a contract states measurable promises about when and how reliably data is delivered.

**Purpose.** It lets consumers plan their own work around the producer’s rhythm.

**What it includes.** Freshness, such as “yesterday’s sales by 6 a.m.” or “events within 60 seconds”. Availability of the interface. Completeness per period, such as “99.5 % of stores by 6 a.m., all by noon”. Retention of history. Support hours and response times. Each promise has an indicator that <a href="ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering">Chapter 11</a> measures and reports.

**Why it is needed.** A consumer who builds a morning report on data that arrives at random times will fail in random ways. A stated service level tells the consumer when to start. A measured one tells both sides whether the promise holds.

<a id="sec_12_1_5"></a>

### 12.1.5 Ownership and Support

**Definition.** The ownership part of a contract names the team and person who answer for the data set and how to reach them.

**Purpose.** It makes sure that every question and incident has a destination.

**What it includes.** Owning team and accountable person. Technical contact and on-call rotation. Channel for questions and for change notices. Link to the issue tracker. The date of the last review of the contract.

**Why it is needed.** A contract without an owner is a document without a signature. When something breaks, consumers need a person, not a page. Ownership also tells governance who must approve changes to meaning and policy.

<a id="sec_12_1_6"></a>

### 12.1.6 Policy Attributes

**Definition.** Policy attributes are the parts of a contract that carry governance rules for the data set, such as classification and retention.

**Purpose.** They let pipelines enforce policy automatically, because the rule travels with the data.

**What it includes.** Classification of the data set and of sensitive fields, such as personal or confidential. Retention period and deletion rule. Allowed regions of storage and processing. Masking rules for fields with personal data, which <a href="ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines">Chapter 16</a> implements. Legal basis or purpose where governance requires it. The values come from policies set in the *Data Governance Handbook*, [Chapter 4 (Policies, Standards and Controls)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch04-policies-standards-and-controls.md#sec-policies-standards-controls); the contract records which apply.

**Why it is needed.** Policy written only in documents is enforced by memory. Policy carried in the contract can be read by the pipeline, the catalog and the access system. A field marked personal can be masked by default wherever it appears.

<a id="tbl-12-1"></a>



Table 12.1: Parts of a data contract

| Part | Example content | Checked by | Changed by |
|:---|:---|:---|:---|
| Schema | Fields, types, keys | Registry, CI tests | Producer, with notice |
| Semantics | Definitions, grain, units | Review | Producer and governance |
| Quality rules | Thresholds, actions | Pipeline checks | Producer, after consumer input |
| Service levels | Freshness, completeness | Monitoring | Agreement of both sides |
| Ownership | Team, person, channel | Catalog | Owning team |
| Policy | Class, retention, region | Access and lifecycle tools | Governance |



**Example.** The retailer’s first contract template had 42 fields to fill in. Teams found it heavy and filled in the schema only. The platform team cut the template to a required core: schema, grain, owner, freshness and classification. Other parts became optional, with defaults. Within a quarter, 48 data sets had contracts, against 6 in the previous year. Semantics were added later, starting with the fields that had caused disputes.

> [!WARNING]
>
> ### Common Pitfall
>
> A contract as a form. A long template filled once and never read is not a contract. Start with the parts that machines check, keep the rest short, and review the contract when the data set changes.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how much a first contract must hold.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Schema only | Many data sets, little time | Fast adoption; meaning and service levels still argued |
> | Core: schema, grain, owner, freshness, class | Most data products and critical data sets | Useful and light; semantics grow over time |
> | Full template | Regulated or high-risk data sets | Complete; slow to adopt elsewhere |

<a id="sec-contracts-in-ci"></a>

## 12.2 Contracts in Continuous Integration

A contract that nobody checks becomes a wish. Continuous integration turns it into a gate that every change must pass (<a href="#fig-12-2">Figure 12.2</a>).



<a id="fig-12-2"></a>

![Contract checks in the producer’s and consumers’ pipelines](../../assets/diagrams/rendered/ch12-contract-ci.png)

*Figure 12.2: Contract checks in the producer’s and consumers’ pipelines*



<a id="sec_12_2_1"></a>

### 12.2.1 Contracts as Files in the Repository

**Definition.** Keeping contracts as files means storing each contract in a versioned file next to the code that produces the data.

**Purpose.** It makes every change to the promise visible in the same review as the change to the code.

**What it includes.** One file per data set, in a declarative format such as YAML. A folder convention, such as contracts beside models. A version number inside the file. Reviewers from consuming teams added automatically when the file changes. Generated documentation for the catalog. Open standards define the file layout, so that tools can read contracts from different teams.

``` yaml
# contracts/store_sales.yaml, simplified, in the format of the Open Data Contract
# Standard v3.2.0; validate it against the standard's JSON schema
apiVersion: v3.2.0
kind: DataContract
id: sales.store_sales
name: Store sales events
version: 4.0.0
status: active
domain: commerce
schema:
  - name: store_sales
    logicalType: object
    properties:
      - name: sale_id
        logicalType: string
        required: true
        primaryKey: true
      - name: store_id
        logicalType: string
        required: true
      - name: discount_amount_eur
        logicalType: number
        required: true
        description: Discount per basket, rounded half up to the cent, then allocated to lines.
      - name: event_time
        logicalType: timestamp
        required: true
    quality:
      - description: No duplicate sales
        metric: duplicateValues
        mustBe: 0
slaProperties:
  - property: latency
    value: 30
    unit: s
    element: store_sales.event_time
    description: 95 % of events; all within 24 hours for offline stores
team:
  name: pos-data
  members:
    - username: pos-data-owner
      role: owner
```

The percentile and the 24-hour bound sit in the description, because the standard has no field for them. The monitoring of <a href="ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering">Chapter 11</a> checks them.

**Why it is needed.** A contract kept in a wiki changes without the code, and the code changes without it. In the repository, a pull request that renames a column must also change the contract. The diff shows reviewers exactly what the promise loses.

<a id="sec_12_2_2"></a>

### 12.2.2 Schema Compatibility Checks

**Definition.** A schema compatibility check compares a proposed schema with the published one and reports whether consumers would break.

**Purpose.** It catches breaking changes before they are merged.

**What it includes.** Rules such as backward compatibility, where new readers read old data, and forward compatibility, where old readers read new data. Classification of changes: adding an optional field is safe, removing or renaming a field breaks, narrowing a type breaks. Registries perform such checks for event schemas. For tables, a test compares the contract with the model’s schema in each build. <a href="ch02-data-formats-serialization.md#sec-data-formats-serialization">Chapter 2</a> describes compatibility modes in detail.

**Why it is needed.** Humans miss subtle changes, such as a decimal’s scale shrinking or a field becoming nullable. A machine never does. A failed compatibility check is a five-minute conversation; a broken consumer is a five-day incident.

<a id="sec_12_2_3"></a>

### 12.2.3 Testing the Producer against Its Contract

**Definition.** Testing the producer against its contract means running the contract’s schema and quality rules on the producer’s output in every build.

**Purpose.** It proves that the code still produces what the contract promises.

**What it includes.** A build step that builds the model on test data and validates the result against the contract. Checks of field presence, types and nullability. Quality rules run on the test output. Failures block the merge. The same rules run again in production on real data, as <a href="ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering">Chapter 11</a> describes. Some tools generate the checks directly from the contract file.

**Why it is needed.** A contract is only as true as the last test that checked it. If the producer’s build does not test it, the contract describes yesterday’s code. Testing on every build keeps promise and practice aligned.

<a id="sec_12_2_4"></a>

### 12.2.4 Consumer-Driven Contract Tests

**Definition.** A consumer-driven contract test is a check, written by a consumer, of the parts of a data set it relies on. It runs in the producer’s build.

**Purpose.** It tells the producer exactly which change would break which consumer.

**What it includes.** Each consumer declares the fields, types and rules it uses. The producer’s build runs all consumer declarations. A failure names the consumer that would break. The idea comes from consumer-driven contracts between services. For data, the declarations can be generated from lineage, which <a href="ch14-metadata-lineage-and-catalog-engineering.md#sec-metadata-lineage-catalog-engineering">Chapter 14</a> describes, instead of written by hand. A declaration is a short file in the consumer’s repository. It names the data set, the contract’s major version, the fields used and the rules relied on, such as “store_id never null”. The producer’s build collects all declarations. It fails when a proposed change removes or alters a declared field. The failure message names the consumer and its owner.

**Why it is needed.** A producer with 14 consumers cannot know which uses which field. Consumer declarations make dependencies explicit. The producer can then remove an unused field freely and must negotiate only for fields in use.

<a id="sec_12_2_5"></a>

### 12.2.5 Run-Time Enforcement

**Definition.** Run-time enforcement is the checking of each new batch or event against the contract before consumers can read it.

**Purpose.** It catches violations that tests on sample data cannot foresee.

**What it includes.** Schema validation of events by the registry or the producer’s library. Contract rules run as publication gates, with write-audit-publish from <a href="ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering">Chapter 11</a>. Records that violate the contract go to quarantine or a dead-letter topic. Violations are counted and reported against the producer. Enforcement may start in observe mode, which records violations without blocking, before it becomes blocking.

**Why it is needed.** Build tests prove that the code is right. They cannot prove that the source was. Run-time enforcement covers the space between, where a source system sends a value that nobody imagined.

<a id="tbl-12-2"></a>



Table 12.2: Checks that enforce contracts

| Check | Runs in | Catches | Blocks |
|:---|:---|:---|:---|
| Compatibility check | Producer CI | Breaking schema changes | Merge |
| Producer contract test | Producer CI | Code no longer meets the promise | Merge |
| Consumer-driven test | Producer CI | Change breaks a named consumer | Merge |
| Run-time validation | Production | Real data violates the contract | Publication |



**Example.** The retailer added contract checks to the build of its order pipeline. In the first month, they blocked four merges. One renamed a field used by the finance reconciliation. One made the delivery date nullable, which would have broken the carrier report. Two were harmless additions that the checks wrongly flagged, because the check treated new fields as breaking. The team fixed the rule to accept new optional fields. The four blocks took about two hours of discussion in total.

> [!WARNING]
>
> ### Common Pitfall
>
> Checks only in the producer’s build. If run-time data is never checked, a source system can break the contract without any code change. Enforce the contract on real data too, at least in observe mode, and report violations to the producer.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how strictly contracts are enforced at run time.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Observe and report | First months of a contract | No disruption; violations reach consumers |
> | Quarantine violating records | Few violations, rest usable | Flow continues; review queue needed |
> | Block publication | Critical data sets, customer-facing | Safest; late data when sources misbehave |

<a id="sec-breaking-changes"></a>

## 12.3 Breaking Changes

Data sets must change. A contract does not forbid change; it makes change predictable for those who depend on the data (<a href="#fig-12-3">Figure 12.3</a>).



<a id="fig-12-3"></a>

![An additive change with an overlap period instead of a sudden break](../../assets/diagrams/rendered/ch12-breaking.png)

*Figure 12.3: An additive change with an overlap period instead of a sudden break*



<a id="sec_12_3_1"></a>

### 12.3.1 What Counts as Breaking

**Definition.** A breaking change is any change to a data set that can make a correct consumer fail or produce wrong results.

**Purpose.** Knowing what breaks lets producers choose safe changes when they can.

**What it includes.** Structural breaks: removing or renaming a field, changing a type, changing a key, changing partitioning that consumers rely on. Semantic breaks: changing the meaning of a field, its unit, currency or grain, while its name stays. Service breaks: delivering later, retaining less history, changing the delivery format. Semantic breaks are the most dangerous, because no schema check detects them.

**Why it is needed.** Producers often believe that a change is harmless because no field disappeared. A switch from gross to net amounts keeps every name and type and breaks every margin report. Listing semantic breaks makes producers think before changing meaning.

<a id="sec_12_3_2"></a>

### 12.3.2 Versioning

**Definition.** Versioning is the practice of giving each incompatible form of a data set its own identifier.

**Purpose.** It lets old and new consumers coexist during a change.

**What it includes.** Semantic version numbers on the contract: major for breaking changes, minor for safe additions, patch for fixes to documentation. Separate tables, topics or views per major version, such as a suffix. A rule that a major version is never changed in place. Pointers or views for consumers who always want the latest. Event streams carry the schema version in each message.

**Why it is needed.** Without versions, a breaking change forces every consumer to change on the same day. That day rarely suits all of them. With versions, each consumer moves in its own sprint.

<a id="sec_12_3_3"></a>

### 12.3.3 Deprecation and Notice

**Definition.** Deprecation is the announcement that a version or field will be removed, with a date and a path to its replacement.

**Purpose.** It gives consumers time to adapt and producers a way to retire old forms.

**What it includes.** A notice period stated in the contract, such as 90 days for breaking changes. Notices through the channels in the ownership part. A deprecation flag in the catalog and in the schema. Usage measurement from access logs or lineage, so that the producer knows who has not yet moved. A removal date that is kept.

**Why it is needed.** A deprecation without a date never ends. Producers keep old versions forever, and costs grow. A deprecation with a date and usage data ends on time, with the last consumers contacted by name.

<a id="sec_12_3_4"></a>

### 12.3.4 Parallel Versions during the Notice Period

**Definition.** Parallel versions are the old and the new version of a data set published side by side during the notice period.

**Purpose.** It lets consumers compare results and switch when they are ready.

**What it includes.** Both versions produced by the same pipeline from the same inputs. A comparison report that shows differences, for example per day and store. A switch by consumers, not by the producer. A cost estimate for the overlap, since storage and compute double for those data sets. A defined end.

**Why it is needed.** Consumers trust a new version when they can compare it with the old one. Parallel running provides that proof. It costs money, and the notice period limits that cost.

<a id="sec_12_3_5"></a>

### 12.3.5 Field Changes without a New Version

**Definition.** A field change without a new version applies expand and contract (<a href="ch03-working-with-databases-from-code.md#sec_3_4_2">Section 3.4.2</a>) to a published data set. Consumers’ declarations decide when the old field goes.

**Purpose.** It turns many breaking changes into a series of safe ones.

**What it includes.** Expand: add the new field beside the old one and fill both. Migrate: consumers move to the new field at their own pace. Contract: remove the old field after the last consumer has moved. The same sequence works for renamed columns, changed units and split tables. Schema migrations in application databases follow the same pattern, as <a href="ch03-working-with-databases-from-code.md#sec-working-with-databases-from-code">Chapter 3</a> describes.

**Why it is needed.** Expand and contract avoids versions for small changes. A renamed field becomes two safe changes and a waiting period. It needs discipline at the end, because old fields tend to stay.

<a id="tbl-12-3"></a>



Table 12.3: Field changes and safe approaches

| Change | Breaking? | Safe approach |
|:---|:---|:---|
| Add optional field | No | Minor version, announce |
| Remove or rename field | Yes | Expand and contract, or major version |
| Change type or unit | Yes | New field, then contract |
| Change grain | Yes | New data set or major version |
| Change meaning, same name | Yes, silently | New field with new name, or new major version |
| Deliver later | Yes, for service | Agree new service level first |



**Example.** The retailer’s product team wanted to change prices from gross to net of tax in the product feed. Under the old habit, they would have changed the values on a Monday. Under the contract, they added a net price field beside the gross one. They announced the change with 90 days’ notice and showed usage of the gross field by consumer. Eleven consumers moved in eight weeks. Two had not moved by day 80. The owner called them, and one turned out to be a report that nobody used. It was retired, and the gross field was removed on day 92.

> [!WARNING]
>
> ### Common Pitfall
>
> Changing meaning under the same name. A field that keeps its name and type while its meaning changes passes every check and breaks every consumer. Give a field with a new meaning a new name, or publish it in a new major version.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how a breaking change is introduced.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Expand and contract within one version | Field-level changes | Light; old fields may linger |
> | New major version in parallel | Grain or many fields change | Clean break; double cost during overlap |
> | New data set | Purpose changes | Clear separation; consumers must rebuild |

*Developed as a case:* [The cent that came back](https://cesarcastrocuba.github.io/docforge-data-engineering/site/store-sales-pipeline/index.html).

<a id="sec-duties-producers-consumers"></a>

## 12.4 Duties of Producers and Consumers

A contract binds two sides. Each side has duties, and the agreement fails when either neglects them (<a href="#fig-12-4">Figure 12.4</a>).



<a id="fig-12-4"></a>

![Duties on each side of a data contract](../../assets/diagrams/rendered/ch12-duties.png)

*Figure 12.4: Duties on each side of a data contract*



<a id="sec_12_4_1"></a>

### 12.4.1 Duties of Producers

**Definition.** The duties of producers are the obligations of the team that publishes a data set under a contract.

**Purpose.** They make the producer accountable for what leaves its system.

**What it includes.** Publish data that meets the schema, rules and service levels. Run the contract’s checks before publication. Announce changes with the agreed notice. Keep old versions available during the overlap. Answer incidents within the support times. Report breaches openly, with the cause and the fix. Review the contract at least once a year.

**Why it is needed.** Producers have the knowledge and the control. When they treat publication as a side effect, consumers bear the cost of every surprise. Stated duties move that cost back to where it can be prevented.

<a id="sec_12_4_2"></a>

### 12.4.2 Duties of Consumers

**Definition.** The duties of consumers are the obligations of the teams that read a data set under a contract.

**Purpose.** They keep consumers within what the producer promised.

**What it includes.** Use only fields and behaviors that the contract states. Declare dependencies, through registration or lineage. Raise needs as change requests, not as private workarounds. Migrate within notice periods. Report suspected breaches with evidence. Do not depend on order of rows, internal columns or undocumented timing.

**Why it is needed.** A consumer that reads an undocumented column makes the producer responsible for something it never promised. When the column changes, both sides lose. Consumers who stay within the contract can hold the producer to it.

<a id="sec_12_4_3"></a>

### 12.4.3 Agreeing a Contract

**Definition.** Agreeing a contract is the process by which producer and consumers settle its content and sign it off.

**Purpose.** It turns a producer’s description into a shared agreement.

**What it includes.** A draft by the producer, based on what it can deliver. Review by the main consumers, who state their needs. Negotiation of service levels against cost. Approval by the owner and, for critical data sets, by governance. A short meeting usually suffices. The approval is recorded in the repository with the reviewers of the pull request.

**Why it is needed.** A contract written by one side alone is a hope. The producer may promise what consumers do not need, or miss what they do. A short negotiation sets service levels that both can live with.

<a id="sec_12_4_4"></a>

### 12.4.4 Breaches and Escalation

**Definition.** A breach is an event in which a published data set fails a promise of its contract; escalation is the path for resolving breaches that persist.

**Purpose.** They make broken promises visible and lead to a fix or a renegotiation.

**What it includes.** Automatic detection from run-time checks and service level monitoring. Notification of consumers. A record of breaches per contract and per period. An error budget that triggers a reliability review when spent. Escalation to the domain lead and then to governance for repeated breaches. Renegotiation when a promise cannot be met at a reasonable cost.

**Why it is needed.** A contract that is broken without consequence soon stops being taken seriously. Recorded breaches and a clear path to escalate keep both sides honest. Sometimes the right outcome is a lower promise, stated openly.

<a id="sec_12_4_5"></a>

### 12.4.5 Contracts across Organizations

**Definition.** Contracts across organizations are data contracts between the company and external partners, such as suppliers, franchisees or service providers.

**Purpose.** They extend the same discipline to data that crosses legal boundaries.

**What it includes.** The technical contract attached to a commercial or data-sharing agreement. Formats and schemas agreed with the partner. Validation on receipt, with rejection reports sent back. Notice periods written into the commercial agreement. Personal data and transfer rules set by governance and law. The *Data Governance Handbook*, [Chapter 13 (Sovereignty, Transfers and Sharing)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch13-sovereignty-transfers-and-sharing.md#sec-sovereignty-transfers-and-sharing), treats data sharing agreements; this section treats their technical side.

**Why it is needed.** External partners change formats without warning more often than internal teams. A contract with validation on receipt turns a silent failure into a rejection report that the partner must answer. It also gives the commercial team a clause to point at.

<a id="tbl-12-4"></a>



Table 12.4: Duties of producers and consumers

| Duty | Producer | Consumer |
|:---|:---|:---|
| Publish to the promise | Yes | n/a |
| Declare dependencies | n/a | Yes |
| Announce changes | Yes, with notice | Raise change requests |
| Migrate between versions | Keep old version available | Move within notice period |
| Report breaches | Openly, with cause | With evidence |
| Review the contract | Yearly at least | Take part |



**Example.** The franchise stores sent weekly sales to the retailer in a file format agreed years before. Formats differed by franchise group, and about one file in twenty failed. The retailer published a contract for the file, with a validator that partners could run before sending. Rejected files produced a report naming the line and the rule. The commercial agreements were amended to include the contract and a 60-day notice for changes. Failed files fell to one in two hundred within six months.

> [!WARNING]
>
> ### Common Pitfall
>
> Consumers reading internal tables. When a consumer reads a producer’s working table instead of the published data set, no contract protects either side. Publish what consumers need, and close access to internal tables.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide who drafts a new contract.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | The producer, reviewed by consumers | Producer knows its data best | Realistic promises; may miss needs |
> | The main consumer, accepted by the producer | One dominant consumer | Fits that consumer; others underserved |
> | A joint session led by the platform team | Critical data set, many consumers | Balanced; takes more time |

<a id="sec-contract-tooling"></a>

## 12.5 Contract Tooling

Contracts need a format, a place and tools that read them. Open standards help, because contracts outlive any one tool (<a href="#fig-12-5">Figure 12.5</a>).



<a id="fig-12-5"></a>

![A contract file feeds checks, the catalog and access controls](../../assets/diagrams/rendered/ch12-tooling.png)

*Figure 12.5: A contract file feeds checks, the catalog and access controls*



<a id="sec_12_5_1"></a>

### 12.5.1 Contract Formats

**Definition.** A contract format is the structure in which a contract is written so that people and tools can read it.

**Purpose.** It allows contracts from many teams to be processed by the same tools.

**What it includes.** Declarative files in YAML or JSON with sections for schema, quality, service levels and ownership. Open standards maintained by foundations, such as the Open Data Contract Standard (<span data-source="bitol-odcs-odps">ODCS</span>), which define the sections and their fields. Extensions for company-specific attributes, such as cost center. Schema languages for events, such as Avro or Protobuf, referenced from the contract. A choice of one format across the company.

**Why it is needed.** If every team invents its own contract layout, no tool can read them all. An open standard gives a shared layout, tools that already understand it and a format that survives a change of vendor.

<a id="sec_12_5_2"></a>

### 12.5.2 Registries as Contract Enforcement

**Definition.** A registry used for contracts is the schema registry of <a href="ch02-data-formats-serialization.md#sec_2_5_3">Section 2.5.3</a>. It is configured to check, at the producer, the compatibility that each contract promises.

**Purpose.** It enforces the schema part of contracts for streams at the point of production.

**What it includes.** A subject per stream or topic with its versions. Compatibility modes per subject. Serializers that fetch the schema and validate each message. Integration with the build, so that a new schema is checked before deployment. <a href="ch02-data-formats-serialization.md#sec-data-formats-serialization">Chapter 2</a> describes formats and compatibility. The registry holds the schema; the contract holds the rest.

**Why it is needed.** For event streams, validation must happen in the producer, message by message. A registry does this with little code. Without one, a bad message is found only when a consumer fails to read it.

<a id="tbl-12-5"></a>



Table 12.5: Market examples of contract standards and registries (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Open contract standards and tools | <span data-product="data-contract-cli">Data Contract CLI</span>, <span data-source="bitol-odcs-odps">Open Data Contract Standard</span> (ODCS) | Vendor-neutral files; checks generated from the contract |
| Contracts in transformation frameworks | <span data-product="dbt">dbt</span> model contracts, <span data-product="sqlmesh">SQLMesh</span> column types and audits | Enforced at build time for models; limited to tables |
| Schema registries | <span data-product="apicurio-registry">Apicurio Registry</span>, <span data-product="aws-glue">AWS Glue</span> Schema Registry, <span data-product="azure-schema-registry">Azure Schema Registry</span>, <span data-product="confluent-schema-registry">Confluent Schema Registry</span> | Event schemas and compatibility; contracts beyond schema need other tools |



Examples, not recommendations; check the provider’s current documentation.

<a id="sec_12_5_3"></a>

### 12.5.3 Generating Checks from Contracts

**Definition.** Generating checks from contracts means producing tests, validations and documentation automatically from the contract file.

**Purpose.** It keeps the contract as the single source and avoids writing the same rule twice.

**What it includes.** Generators that turn schema and quality sections into check definitions for the pipeline. Generators for model contracts in transformation frameworks. Generated documentation pages for the catalog. Generated access policies for fields marked sensitive. The generator runs in the build, and generated files are not edited by hand.

**Why it is needed.** A rule written once in the contract and once in the pipeline will diverge. Generation removes the second copy. When the contract changes, every derived check changes with it.

<a id="sec_12_5_4"></a>

### 12.5.4 Contracts in the Catalog

**Definition.** Publishing contracts in the catalog means making each contract visible next to the data set it describes.

**Purpose.** It lets consumers find promises before they build on a data set.

**What it includes.** A contract tab or section per data set in the catalog. Status: draft, active, deprecated. Service level results from monitoring beside the promises. Links to the owner and the change channel. Search by owner, domain and classification. <a href="ch14-metadata-lineage-and-catalog-engineering.md#sec-metadata-lineage-catalog-engineering">Chapter 14</a> treats catalog integration.

**Why it is needed.** A consumer who cannot find the contract builds on assumptions. Visible contracts, with their measured results, let consumers choose data sets that keep their promises.

<a id="sec_12_5_5"></a>

### 12.5.5 Adopting Contracts Gradually

**Definition.** Gradual adoption is a plan that introduces contracts first where they bring most value and extends them over time.

**Purpose.** It avoids a large programme that stalls before it helps anyone.

**What it includes.** Start with data sets that broke most often or have most consumers. Begin with schema and owner, then add service levels and quality. Use observe mode at run time before blocking. Measure incidents caused by unannounced changes before and after. Expand domain by domain. Data products of <a href="ch13-building-data-products.md#sec-building-data-products">Chapter 13</a> always have a contract from the start.

**Why it is needed.** A company with thousands of tables cannot contract them all. A few contracts on the right data sets remove most breakages. Their success persuades other teams better than a mandate.

<a id="tbl-12-6"></a>



Table 12.6: Steps for adopting contracts

| Adoption step | Scope | Enforcement | Measure |
|:---|:---|:---|:---|
| Pilot | 5 data sets with most breakages | Observe | Breakages per quarter |
| Core | 60 critical data sets | Block on schema | Unannounced changes |
| Products | Every data product | Full contract, block | Service levels met |
| Partners | External files with failures | Reject on receipt | Failed files |



**Example.** The retailer chose an open contract standard after a two-week test of three formats. The deciding criteria were tool support, a schema section that mapped to its lakehouse tables and an active community. The platform team wrote a generator that produced pipeline checks and catalog pages from each contract. In the first year, 64 contracts were active. The team counted unannounced breaking changes on contracted data sets: 11 in the year before, 1 in the year after.

> [!WARNING]
>
> ### Common Pitfall
>
> Building a contract platform before writing contracts. Teams sometimes spend months on tooling and publish no contracts. Write ten contracts in files first, check them with simple tests and build tooling for what proves painful.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the contract format.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | An open standard with existing tools | Several teams, long horizon | Portable, supported; may need extensions |
> | Framework-native contracts | All data in one transformation framework | Simple; limited to that framework |
> | Own format | Very specific needs | Fits exactly; tools and migration are yours |

<a id="sec-contract-for-store-sales"></a>

## 12.6 Worked Example — A Contract for Store Sales

**Context and constraints.** Store sales flow as events from about 220 own and acquired stores; the 62 franchise stores report weekly through a separate feed. Fourteen consumers read them: stock, replenishment, finance, loyalty, pricing, the margin model and eight reports. The point-of-sale team released new software four times a year. About three releases a year contained a change that broke at least one consumer without notice. The worst one moved discounts from a separate field into the item amount. Margin reports overstated discounts for two weeks before anyone saw it.

**Alternatives considered.** The teams weighed three approaches.

<a id="tbl-12-7"></a>



Table 12.7: Options considered for the store sales events contract

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Consumers add defensive checks | No change for the point-of-sale team | Rejected: 14 private checks, and semantic breaks still pass |
| Freeze the event format | Nothing breaks | Rejected: stores needed new fields for self-checkout |
| Contract with registry, consumer declarations and versioning | Change stays possible and predictable | Chosen |



**Outcome.** The point-of-sale team wrote a contract with the schema in the registry, semantics for every amount and a freshness promise. Freshness was set at 95 % of events within 30 seconds and all within 24 hours for offline stores. Each consumer declared the fields it used. Breaking changes required a major version, published on a new topic beside the old one for 90 days. The registry rejected incompatible schemas on the producer side.

<a id="tbl-12-8"></a>



Table 12.8: Store sales events before and after the contract

| Measure | Year before | Year after |
|:---|:---|:---|
| Unannounced breaking changes | 3 | 1, a change of meaning (see the failure scenario) |
| Versioned breaking changes | n/a | 3, each with 90-day overlap |
| Consumers with declared dependencies | 0 | 14 |
| Mean time to answer “who uses this field” | days | minutes |
| Incidents in sales-based reports | 7 | 2 |





<a id="fig-12-6"></a>

![The store sales contract: the checks in the producer build, the versioned path for breaking changes, and the semantic change that passed them.](../../assets/diagrams/rendered/ch12-retailer-contract.png)

*Figure 12.6: The store sales contract: the checks in the producer build, the versioned path for breaking changes, and the semantic change that passed them.*



**Costs and measures.** Writing the contract took four weeks of the point-of-sale lead and a data engineer. Consumer declarations took about a day per consumer. Each versioned change cost the overlap: double storage and processing for the sales topic during 90 days, about 2,000 euros each time. The three versioned changes restructured the tender field for self-checkout and introduced a new tax structure for one country. The third republished the rounding change of the failure scenario as version 4.0.0 (<a href="#fig-12-6">Figure 12.6</a>).

**Failure scenario.** In the eleventh month, a point-of-sale release changed the rounding of discounts from line level to basket level. Every field kept its name and type. The registry accepted the schema, and no consumer declaration failed. Margin figures shifted by about 0.2 % in the stores that had the new release. A finance analyst found it during a monthly reconciliation. The contract had defined discount amounts but not their rounding. The team added rounding rules to the semantics of every amount and a reconciliation check between the sales events and the point-of-sale daily totals. The rounding change was then republished as a new major version beside the old one, as the contract requires for a change of meaning. The lesson was that the semantic part of a contract is never finished; each incident shows what it still leaves unsaid.

> [!NOTE]
>
> ### Review Checklist — Data Contracts in Code
>
> - □ Each contract states schema, grain, owner, freshness and classification at least.
> - □ Contracts live as files next to the producer’s code and change in the same pull request.
> - □ Compatibility checks run in the producer’s build and block breaking changes.
> - □ Consumers declare the fields they use, and the producer’s build checks those declarations.
> - □ Real data is validated against the contract at run time.
> - □ Breaking changes use expand and contract or a new major version with notice.
> - □ Fields that change meaning get a new name or a new major version.
> - □ Breaches are recorded, reported and escalated when repeated.
> - □ Contracts follow an open format and appear in the catalog.
> - □ Adoption starts with the data sets that broke most often.

*Developed as a case:* [The cent that came back](https://cesarcastrocuba.github.io/docforge-data-engineering/site/store-sales-pipeline/index.html).

<a id="sec_12_7"></a>

## 12.7 Chapter Review

<a id="sec_12_7_1"></a>

### 12.7.1 Key Takeaways

- A data contract is a promise that machines can check and people can read.
- Schema is the easiest part to automate; semantics is the part that prevents the worst errors.
- Contracts belong in the producer’s repository and are checked in every build.
- Consumer declarations turn unknown dependencies into named ones.
- Breaking changes need versions, notice and overlap, never a silent Monday switch.
- Both sides have duties; a contract without consequences for breaches decays.
- Start with a small core and the data sets that break most often.

<a id="sec_12_7_2"></a>

### 12.7.2 Review Questions

1.  Why are semantic breaks more dangerous than structural ones (<a href="#sec-breaking-changes">Section 12.3</a>)?
2.  How do consumer-driven contract tests help a producer with many consumers (<a href="#sec-contracts-in-ci">Section 12.2</a>)?
3.  What does expand and contract change about a field rename (<a href="#sec-breaking-changes">Section 12.3</a>)?
4.  Which duties does a consumer accept when it builds on a contracted data set (<a href="#sec-duties-producers-consumers">Section 12.4</a>)?
5.  What did the rounding change reveal about the store sales contract (<a href="#sec-contract-for-store-sales">Section 12.6</a>)?

<a id="sec_12_8"></a>

## 12.8 Further Reading

<!-- library:further-reading ch12 -->

- Jones, A. *Driving Data Quality with Data Contracts*. Packt, 2023.
- Bitol project, Linux Foundation AI and Data. Open Data Contract Standard and Open Data Product Standard. bitol.io.
- Robinson, I. “Consumer-Driven Contracts: A Service Evolution Pattern”. martinfowler.com, 2006.
- Sato, D. “Parallel Change”. martinfowler.com, 2014.
- Kleppmann, M. and Riccomini, C. *Designing Data-Intensive Applications*, 2nd ed. O’Reilly Media,
  2026. 
- Dehghani, Z. *Data Mesh: Delivering Data-Driven Value at Scale*. O’Reilly Media, 2022.
- Preston-Werner, T. *Semantic Versioning*, version 2.0.0.
- Data Contract CLI. *Documentation*. cli.datacontract.com.
- dbt Labs. *Model Contracts*. docs.getdbt.com.
- Apicurio. *Apicurio Registry Documentation*. apicur.io.
- Amazon Web Services. *AWS Glue Schema Registry*. docs.aws.amazon.com.
- Microsoft. *Azure Schema Registry in Azure Event Hubs*. learn.microsoft.com.
- Confluent. *Schema Registry Documentation*. docs.confluent.io.
- SQLMesh project. *SQLMesh*. Linux Foundation. github.com/SQLMesh/sqlmesh.

<!-- /library -->

---

← [11. Data Testing and Quality Engineering](ch11-data-testing-and-quality-engineering.md) · [Contents](../../README.md) · [13. Building Data Products](ch13-building-data-products.md) →
