← [22. Working with Vector and Search Stores](ch22-working-with-vector-and-search-stores.md) · [Contents](../../README.md) · [Conclusions](../back-matter/conclusions.md) →

<a id="sec-evolving-data-platforms"></a>

# 23. Evolving Data Platforms

No data platform is finished. Sources change, tools age, teams grow and new ways of working arrive. The pipelines written in the first year will be migrated, rewritten or retired in the fifth. A platform that cannot change becomes the legacy that the next team must escape. The *Software Architecture Handbook* ([Chapter 23](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch23-evolving-architecture.md#sec-evolving-architecture)) treats the evolution of software systems. The *Data Architecture Handbook*, [Chapter 23 (Evolving Data Architectures)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch23-evolving-data-architectures.md#sec-evolving-data-architectures), plans the evolution of stores and platforms. This chapter treats the engineering of change: migrating pipelines, retiring legacy ETL, working with AI agents in data engineering, growing the team and watching the directions that will shape the next years. It closes with the retailer’s retirement of its old ETL tool, a sixteen-month effort that ended with a switch nobody noticed.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A large share of your pipelines run on a tool or platform you plan to leave.
> - Migrations start with enthusiasm and stall at eighty percent.
> - Engineers use AI agents to write pipeline code, and nobody has set rules for it.
> - The data team must grow, and its practices depend on a few people.
> - You must decide which new technologies deserve attention and which can wait.

> [!TIP]
>
> ### Key Takeaway
>
> Evolve the platform in small, reversible steps, with parallel running and measured equivalence. Retire the old as deliberately as you build the new, or you will run both forever.

<a id="sec-migrating-pipelines"></a>

## 23.1 Migrating Pipelines

Migrations move pipelines from one tool, engine or platform to another. Most fail not on technology but on the long tail of pipelines that nobody owns (<a href="#fig-23-1">Figure 23.1</a>).



<a id="fig-23-1"></a>

![A migration in waves with parallel running and equivalence checks](../../assets/diagrams/rendered/ch23-migrate.png)

*Figure 23.1: A migration in waves with parallel running and equivalence checks*



<a id="sec_23_1_1"></a>

### 23.1.1 Inventory and Usage

**Definition.** The migration inventory lists every pipeline, job and output to be migrated, with owners, dependencies and usage.

**Purpose.** It defines the real size of the migration and finds what need not be migrated at all.

**What it includes.** Jobs and schedules from the old tool. Inputs and outputs from lineage, as <a href="ch14-metadata-lineage-and-catalog-engineering.md#sec-metadata-lineage-catalog-engineering">Chapter 14</a> describes. Consumers of each output from access logs. Owners from contracts or interviews. Complexity estimates, such as lines of logic or number of steps. Last use and last change dates. The inventory is data, kept in a table and updated as the migration progresses.

**Why it is needed.** Migrations planned from memory underestimate their size by half. An inventory shows the true count. It also shows the outputs that nobody has read for a year, which can be retired instead of migrated.

<a id="sec_23_1_2"></a>

### 23.1.2 Retire, Rehost or Rebuild

**Definition.** The retire, rehost or rebuild decision is made for each pipeline. It drops the pipeline, moves it with minimal change or redesigns it on the new platform.

**Purpose.** It focuses effort where redesign brings value.

**What it includes.** Retire: outputs without consumers, or duplicates of others. Rehost: pipelines whose logic is sound, translated with tools or by hand into the new platform with the same behavior. Rebuild: pipelines whose logic is tangled, wrong or due for a new model. Criteria per decision. A target mix, such as a third retired, half rehosted and the rest rebuilt.

**Why it is needed.** Rebuilding everything doubles the migration and invites endless redesign. Rehosting everything carries old mistakes into the new platform. Deciding per pipeline keeps the migration finite and still improves what matters.

<a id="sec_23_1_3"></a>

### 23.1.3 Waves and Sequencing

**Definition.** Waves and sequencing group pipelines into migration batches ordered by dependencies, value and risk.

**Purpose.** They let the migration deliver value early and keep the old and new platforms consistent.

**What it includes.** Dependencies respected: sources and shared tables move before their consumers, or bridges are built. Early waves with visible value and moderate risk to prove the path. Critical pipelines after the method is proven. A final wave for the long tail, with a fixed end date. Each wave with an owner, a plan and success criteria.

**Why it is needed.** Migrating the hardest pipeline first stalls the migration for months. Migrating only the easy ones leaves the hard ones forever. Waves balance learning, value and risk.

<a id="sec_23_1_4"></a>

### 23.1.4 Parallel Running of Old and New Pipelines

**Definition.** Parallel running operates the old and new pipelines side by side on the same inputs for a period before cut-over; <a href="ch12-data-contracts-in-code.md#sec_12_3_4">Section 12.3.4</a> covers the related case of two versions of one data set.

**Purpose.** It proves that the new pipeline produces the same results under real conditions.

**What it includes.** Both pipelines fed by the same sources. Outputs written to separate tables. Daily comparisons of counts, keys and totals. A defined period, such as a month including a month-end. Costs of running both, budgeted. Consumers left on the old outputs until equivalence is shown.

**Why it is needed.** Tests on sample data miss what real months contain: closures, corrections, late files. Parallel running exposes the new pipeline to all of them while the old one still serves consumers.

<a id="sec_23_1_5"></a>

### 23.1.5 Equivalence Checks

**Definition.** Equivalence checks compare outputs of old and new pipelines and classify differences as expected, explained or errors.

**Purpose.** They turn “it looks the same” into evidence.

**What it includes.** Row-level comparison by key, with counts of matches, mismatches and rows only on one side. Column-level comparison with tolerances for rounding and floating point. Aggregate comparison by business dimensions. Classification of each difference, with old-pipeline bugs documented rather than reproduced. Sign-off by the output’s owner. Automated reports, as <a href="ch19-dataops-delivery-observability-and-cost.md#sec-dataops-delivery-observability-cost">Chapter 19</a> describes for output comparisons.

``` sql
-- Equivalence check between the old and the new output for one closing period.
-- Run first on each side: keys must be unique, or the comparison is meaningless.
--   SELECT account, count(*) FROM <table> WHERE period = :period
--   GROUP BY account HAVING count(*) > 1;
SELECT coalesce(o.account, n.account) AS account,
       o.amount_eur AS old_amount, n.amount_eur AS new_amount,
       coalesce(n.amount_eur, 0) - coalesce(o.amount_eur, 0) AS difference
FROM (SELECT * FROM old_etl.finance_closing WHERE period = :period) o
FULL OUTER JOIN (SELECT * FROM modeled.finance_closing WHERE period = :period) n
  ON o.account = n.account
WHERE o.account IS NULL OR n.account IS NULL
   OR o.amount_eur IS DISTINCT FROM n.amount_eur;
-- Finance outputs must return no rows; every other difference is explained or fixed.
```

**Why it is needed.** Some differences are fixes: the old pipeline was wrong. Others are new bugs. Without classification, teams either reproduce old bugs to make numbers match or ship new ones because “the old one was wrong too”. Owners decide with evidence.

<a id="sec_23_1_6"></a>

### 23.1.6 Cutting Over Consumers

**Definition.** Cutting over consumers is moving reports, applications and downstream pipelines from old outputs to new ones.

**Purpose.** It completes the migration from the consumer’s point of view.

**What it includes.** Views or aliases that point to old outputs and are switched to new ones, so that consumers change nothing. Where names change, migration notices with dates, as <a href="ch12-data-contracts-in-code.md#sec-data-contracts-in-code">Chapter 12</a> describes for breaking changes. Usage monitoring of old outputs until it reaches zero. Rollback by switching back during a short window. Communication when the switch happens.

**Why it is needed.** A migration that rebuilds every pipeline but leaves consumers on old tables has not finished. Aliases make cut-over a switch. Usage monitoring proves that no consumer is left behind.

<a id="tbl-23-1"></a>



Table 23.1: Decisions for each legacy job

| Decision | Choose when | Effort | Risk |
|:---|:---|:---|:---|
| Retire | No consumers or duplicate | Low | Low, if usage is verified |
| Rehost | Logic sound, platform change only | Medium | Medium, translation errors |
| Rebuild | Logic tangled or wrong | High | Higher, but improves quality |
| Bridge | Consumers cannot move yet | Low to medium | Two paths to maintain |



**Example.** One wave of the retailer’s Hadoop retirement took 46 jobs to the lakehouse. It started with an inventory. Lineage and access logs showed that 14 jobs fed outputs nobody had read in a year. They were retired after notice. Twenty-two were rehosted by translating their queries to the lakehouse engine. Ten were rebuilt, because their logic duplicated rules already in the modeled core. Parallel running for one month found 31 differences. Nineteen were bugs in the old jobs, documented and accepted by owners. Twelve were translation errors, fixed before cut-over.

> [!WARNING]
>
> ### Common Pitfall
>
> Migrating everything. Moving every job to the new platform carries dead pipelines and their costs along. Check usage first, retire what nobody reads and migrate only what is used.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how a pipeline is moved to a new platform.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Retire | No reader in a year, or a duplicate | Saves effort and cost; verify with usage data |
> | Rehost with translation | Logic is sound | Faster; carries old design |
> | Rebuild on the new platform | Logic is tangled or duplicated | Better result; longest effort |

<a id="sec-retiring-legacy-etl"></a>

## 23.2 Retiring Legacy ETL

Legacy ETL tools hold years of business logic in a form few people can read. Retiring them is a project of its own, with knowledge, licenses and risk at stake (<a href="#fig-23-2">Figure 23.2</a>).



<a id="fig-23-2"></a>

![Retiring a legacy ETL tool: extract knowledge, move jobs, switch off, with the retailer’s example](../../assets/diagrams/rendered/ch23-legacy.png)

*Figure 23.2: Retiring a legacy ETL tool: extract knowledge, move jobs, switch off, with the retailer’s example*



<a id="sec_23_2_1"></a>

### 23.2.1 Why Legacy ETL Lingers

**Definition.** Legacy ETL lingers when old tools keep running long after a new platform exists.

**Purpose.** Understanding why lets teams plan against the causes.

**What it includes.** Business logic hidden in graphical mappings that only the tool can show. Jobs that run without owners and seem to work. Fear of breaking finance or regulatory outputs. License contracts renewed by default. Teams busy building new things rather than retiring old ones. Each year of delay adds license cost and keeps two skill sets alive.

**Why it is needed.** Many companies run two or three generations of ETL tools at once. Each generation costs licenses, servers and specialists. A retirement plan with a date and an owner is the only thing that ends the overlap.

<a id="sec_23_2_2"></a>

### 23.2.2 Extracting Logic from the Old Tool

**Definition.** Extracting logic from the old tool is turning its mappings, transformations and schedules into a readable and analysable form.

**Purpose.** It makes hidden business rules visible for migration.

**What it includes.** Metadata exports of jobs, mappings and expressions in the tool’s format. Parsers that convert exports into a catalog of rules, sources and targets. Lineage derived from mappings, joined with the platform’s lineage. Documentation written with the remaining experts, focused on business rules. Language models used to summarize and translate mappings, with review by engineers.

**Why it is needed.** A business rule buried in a graphical mapping is locked inside the tool. Only people who know the tool can review, test or migrate it. Extracting it into text and lineage opens it to the whole team.

<a id="sec_23_2_3"></a>

### 23.2.3 Freezing New Development

**Definition.** Freezing new development forbids new jobs and major changes on the legacy tool once retirement is decided.

**Purpose.** It stops the migration target from growing while the team migrates.

**What it includes.** A date after which no new jobs may be created on the old tool. Exceptions only for urgent fixes, approved by the migration lead. New needs built on the new platform from the start. Reporting of the job count over time, which must only fall. Communication to all teams that use the tool.

**Why it is needed.** Without a freeze, teams keep adding jobs to the old tool because it is familiar. The migration chases a moving target. A freeze makes the count shrink, and the end becomes visible.

<a id="sec_23_2_4"></a>

### 23.2.4 Translation with Tools and Agents

**Definition.** Translation with tools and agents is the automated or assisted conversion of legacy jobs into code for the new platform.

**Purpose.** It speeds up rehosting of large numbers of jobs.

**What it includes.** Converters that translate known tool formats into SQL or code. AI coding agents that read exported mappings and propose equivalent models, as the next section describes. Generated code reviewed, tested and compared with the old outputs. Tracking of which jobs were translated how. Converters and agents used for the bulk; experts for the complex remainder.

**Why it is needed.** Translating a thousand jobs by hand takes years. Tools and agents can produce first drafts in days. Their output still needs equivalence checks, because a plausible translation can be subtly wrong.

<a id="sec_23_2_5"></a>

### 23.2.5 Switching Off

**Definition.** Switching off is the final shutdown of the legacy tool, its servers and its licenses.

**Purpose.** It realizes the savings and removes the risk of the old platform.

**What it includes.** A final check that no job ran for a set period, such as 30 days. Archive of metadata exports and documentation for audit. Shutdown of servers and removal of credentials. Notice to the vendor and end of license. Removal of the tool from the architecture inventory. A short celebration, because retirements rarely get one.

**Why it is needed.** A tool that is “no longer used” but still installed keeps its license, its servers and its security exposure. Switching off is a deliberate act with a date, not a slow fade.

<a id="tbl-23-2"></a>



Table 23.2: Phases of switching off a legacy platform

| Phase | Main work | Exit criterion |
|:---|:---|:---|
| Inventory | Jobs, owners, usage, rules | Complete list with decisions |
| Freeze | No new jobs on old tool | Job count only falls |
| Extract | Metadata, lineage, documentation | Rules readable outside the tool |
| Migrate | Waves of retire, rehost, rebuild | All used outputs on new platform |
| Switch off | Shutdown, archive, license end | Tool gone from inventory |



**Example.** The retailer’s on-premises warehouse had been retired over fourteen months, as the *Data Architecture Handbook*, [Chapter 23 (Evolving Data Architectures)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch23-evolving-data-architectures.md#sec-evolving-data-architectures), describes. Its ETL tool remained, because it also fed finance and partner exports. The tool’s metadata export showed about 1,150 jobs. The team parsed the export into a table of sources, targets and expressions and joined it with lineage. About 380 jobs had not produced any read output for a year. That single query reduced the migration by a third before any code was written.

> [!WARNING]
>
> ### Common Pitfall
>
> Retirement without a freeze. Teams keep adding jobs to the old tool because it is familiar. Freeze new development on a date, and report a job count that only falls.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how legacy jobs are translated.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Automated converters | Tool format supported, many similar jobs | Fast drafts; equivalence checks essential |
> | AI agents with review | Varied jobs, readable exports | Flexible drafts; review and testing effort |
> | Manual rebuild by experts | Complex or critical jobs | Highest quality; slowest |

*Developed as a case:* [Nothing failed, everything was late](https://cesarcastrocuba.github.io/docforge-data-engineering/site/night-batch/index.html).

<a id="sec-agents-in-data-engineering"></a>

## 23.3 Agents in Data Engineering

AI agents now write SQL, build models, diagnose failures and answer questions about data. Used well, they speed up engineering. Used carelessly, they spread errors and expose data (<a href="#fig-23-3">Figure 23.3</a>).



<a id="fig-23-3"></a>

![Agents in the data engineering loop with human review and guardrails](../../assets/diagrams/rendered/ch23-agents.png)

*Figure 23.3: Agents in the data engineering loop with human review and guardrails*



<a id="sec_23_3_1"></a>

### 23.3.1 Coding Agents for Pipelines

**Definition.** Coding agents for pipelines are AI systems that read a repository and write or change pipeline code, tests and documentation on request.

**Purpose.** They speed up routine engineering work under human direction.

**What it includes.** Writing transformation models from specifications. Adding tests and expectations to existing models. Translating legacy jobs, as the previous section describes. Writing documentation and contracts from code. Refactoring repeated logic. Agents run in sandboxes with branches and masked data, and propose changes as pull requests. The *AI Software Engineering Handbook* treats coding agents in depth.

**Why it is needed.** Much of data engineering is repetitive: boilerplate models, tests, documentation. Agents do it quickly. Engineers then spend their time on design, review and the problems that need judgment.

<a id="sec_23_3_2"></a>

### 23.3.2 Context for Agents

**Definition.** Context for agents is the information that agents receive to do data work correctly: schemas, definitions, lineage, conventions and examples.

**Purpose.** It decides whether agents write correct code or plausible nonsense.

**What it includes.** Catalog access through tool interfaces, such as servers of the Model Context Protocol, as <a href="ch14-metadata-lineage-and-catalog-engineering.md#sec-metadata-lineage-catalog-engineering">Chapter 14</a> describes. Certified definitions and metrics from the semantic layer, as <a href="ch15-serving-data.md#sec-serving-data">Chapter 15</a> describes. Repository instructions with conventions, such as naming and testing rules. Example models that follow the team’s patterns. Lineage to understand the effect of changes. No direct access to production data with personal fields.

**Why it is needed.** An agent that guesses column meanings writes queries that run and give wrong numbers. With certified definitions and lineage, the same agent writes code that matches the team’s rules. Context is the main lever on agent quality.

<a id="sec_23_3_3"></a>

### 23.3.3 Guardrails for Agents

**Definition.** Guardrails for agents are the limits that keep agents from harming data, systems or privacy.

**Purpose.** They let teams use agents without giving them dangerous powers.

**What it includes.** Read-only access to production metadata, not to production data. Write access only to sandboxes and branches. No secrets in agent context; workload identities with narrow scopes, as <a href="ch17-encryption-and-secrets-in-data-code.md#sec-encryption-secrets-data-code">Chapter 17</a> describes. All changes through pull requests and continuous integration. Cost limits on queries agents run. Logs of agent actions. Policies from the *Enterprise AI Governance Handbook* on which agents may be used for which data.

**Why it is needed.** An agent with production write access can drop a table as easily as it can create one. An agent that reads personal data may send it to an external model. Guardrails make agents safe enough to be useful.

<a id="sec_23_3_4"></a>

### 23.3.4 Agents for Operations

**Definition.** Agents for operations are AI systems that help diagnose failures, propose fixes and run routine operational tasks.

**Purpose.** They reduce toil and shorten incidents.

**What it includes.** Diagnosis of failed runs from logs, lineage and recent changes, with a summary for the on-call engineer. Proposed fixes as pull requests or runbook steps. Routine tasks such as backfills and access requests, executed after human approval. Answers to “why is this table late?” from operational metadata. Every action logged and reversible.

**Why it is needed.** At night, an on-call engineer may face an unfamiliar failure. A summary of what changed and of similar incidents helps. Agents produce that summary in seconds. Final decisions stay with the engineer.

<a id="sec_23_3_5"></a>

### 23.3.5 Data Agents for Business Users

**Definition.** Data agents for business users are assistants that answer questions about data in natural language by querying governed sources.

**Purpose.** They widen access to data without bypassing governance.

**What it includes.** Queries through the semantic layer and governed metrics, not raw tables. The user’s permissions applied to every query. Answers that show the metric definition and the query used. Limits on cost and on the data that can be returned. Evaluation with known questions, as <a href="ch22-working-with-vector-and-search-stores.md#sec-vector-and-search-stores">Chapter 22</a> describes. Feedback that flags wrong answers to the data team.

**Why it is needed.** Business users wait for analysts to answer simple questions. A data agent answers them directly. Without the semantic layer and permissions, it also answers them inconsistently and sometimes with data the user should not see.

<a id="sec_23_3_6"></a>

### 23.3.6 Measuring the Effect of Agents

**Definition.** Measuring the effect of agents is the tracking of what agents change in speed, quality and cost of data work.

**Purpose.** It replaces enthusiasm or fear with evidence.

**What it includes.** Share of merged changes written with agent help. Review time and rework for agent-written changes. Change failure rate of agent-written changes compared with others. Time spent on toil before and after. Cost of agent usage. Surveys of engineers. Results reviewed quarterly to adjust rules.

**Why it is needed.** Claims about agents range from “ten times faster” to “useless”. The truth for a given team is somewhere between and changes with each tool generation. Measuring it lets the team invest where agents help and stop where they do not.

<a id="tbl-23-3"></a>



Table 23.3: Market examples of agents for data work (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Coding agents used for data code | <span data-product="claude-code">Claude Code</span>, <span data-product="cursor">Cursor</span>, <span data-product="github-copilot">GitHub Copilot</span>, <span data-product="openai-codex">OpenAI Codex</span> | Work in repositories and terminals; data context through tools and instructions |
| Data agents in data platforms | <span data-product="google-bigquery">BigQuery</span> data agents (Google Cloud), <span data-product="databricks">Databricks</span> Genie, <span data-product="microsoft-fabric">Microsoft Fabric</span> data agents, <span data-product="snowflake">Snowflake</span> Intelligence | Close to the platform’s catalog, metrics and permissions; tied to that platform |
| Catalog and warehouse tool servers | <span data-source="agentic-ai-foundation-2026-model-context-protocol">Model Context Protocol</span> servers from catalog and database vendors | Expose metadata and queries to any agent; permissions set per server |



Examples, not recommendations; check the provider’s current documentation.

<a id="tbl-23-4"></a>



Table 23.4: Agent uses in data engineering

| Agent use | Value | Main risk | Guardrail |
|:---|:---|:---|:---|
| Writing models and tests | Speed on routine work | Plausible but wrong logic | Review, CI, output comparison |
| Translating legacy jobs | Large-scale drafts | Subtle translation errors | Equivalence checks |
| Diagnosing failures | Shorter incidents | Wrong diagnosis acted on | Human approval of actions |
| Answering business questions | Wider access | Inconsistent or leaked data | Semantic layer, permissions |
| Documentation | Coverage | Confident inaccuracies | Owner review |



**Example.** The retailer allowed coding agents for pipeline work in the second year, with rules. Agents worked in branches with masked data and read the catalog through a tool server. All changes went through pull requests. After six months, about 40 % of merged changes had agent help. Their change failure rate was about the same as for other changes. Review time per change rose by about 15 %, because reviewers checked agent code more carefully. The largest gain came from tests: the share of models with tests rose from 71 % to 89 %, mostly written by agents and reviewed by engineers.

> [!WARNING]
>
> ### Common Pitfall
>
> Agents with production access. An agent that can write to production tables or read personal data can cause damage at machine speed. Give agents sandboxes, branches and masked data, and route every change through review.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how far agents act on their own.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Draft only, humans commit | Early use, critical pipelines | Safe; less speed gain |
> | Open pull requests, humans review and merge | Routine changes with good CI | Good balance; review load grows |
> | Act directly on low-risk tasks | Well-tested, reversible tasks such as documentation | Fastest; needs strong monitoring and rollback |

<a id="sec-growing-the-team"></a>

## 23.4 Growing the Team

Platforms evolve only as fast as the people who build them. Growing a data team means hiring, onboarding, spreading knowledge and keeping practices alive as people change (<a href="#fig-23-4">Figure 23.4</a>).



<a id="fig-23-4"></a>

![Growing a data team: paved paths, onboarding, guilds and career paths, with the retailer’s example](../../assets/diagrams/rendered/ch23-team.png)

*Figure 23.4: Growing a data team: paved paths, onboarding, guilds and career paths, with the retailer’s example*



<a id="sec_23_4_1"></a>

### 23.4.1 Skills for the Next Years

**Definition.** Skills for the next years are the abilities a data team needs as platforms and tools evolve.

**Purpose.** They guide hiring, training and career development.

**What it includes.** Software engineering basics: version control, testing, review, delivery. SQL and one general language, often Python. Distributed processing and streaming concepts. Data modeling. Privacy and security in code. Cost awareness. Working with AI agents: giving context, reviewing output, setting guardrails. Communication with business owners. Depth in some areas, breadth in all.

**Why it is needed.** Tools change every few years; fundamentals last decades. A team strong in fundamentals adopts new tools quickly. A team that knows only one tool’s interface is stuck when the tool goes.

<a id="sec_23_4_2"></a>

### 23.4.2 Onboarding

**Definition.** Onboarding is the process by which new team members become productive and adopt the team’s practices.

**Purpose.** It shortens the time to first contribution and spreads standards.

**What it includes.** A first task chosen to touch the whole path: a small pipeline from source to product with tests and a contract. A buddy for the first weeks. Documentation of the platform, its paved paths and its rules. Access granted on the first day through standard roles. A target, such as the first change in production within a week. Feedback from each new member to improve onboarding.

**Why it is needed.** A new engineer who spends a month waiting for access and reading outdated pages learns that the platform is hard. One who ships a small pipeline in the first week learns how things are done here. First impressions shape habits.

<a id="sec_23_4_3"></a>

### 23.4.3 Paved Paths

**Definition.** Paved paths are the supported, documented ways of doing common tasks on the platform: templates, libraries and default tools.

**Purpose.** They make the right way the easy way.

**What it includes.** Templates for pipelines and data products, as <a href="ch13-building-data-products.md#sec-building-data-products">Chapter 13</a> describes. Shared libraries for lineage, privacy, encryption and quality. Standard orchestration patterns and alerts. Documentation with examples. Support from the platform team for paved paths, and freedom with responsibility for teams that leave them.

**Why it is needed.** Rules that make the right way harder than the wrong way are ignored. Paved paths make standards attractive. They also let a growing team stay consistent without constant policing.

<a id="sec_23_4_4"></a>

### 23.4.4 Knowledge Sharing

**Definition.** Knowledge sharing is the set of practices that spread expertise across people and teams.

**Purpose.** It reduces dependence on individuals and raises the team’s average skill.

**What it includes.** Code review across teams for shared components. Guilds or communities of practice for topics such as streaming or privacy. Written decision records for platform choices. Post-incident reviews shared openly, as <a href="ch19-dataops-delivery-observability-and-cost.md#sec-dataops-delivery-observability-cost">Chapter 19</a> describes. Internal talks and pairing sessions. Rotation of engineers between domain teams and the platform team.

**Why it is needed.** When one engineer is the only one who understands a critical pipeline, the company depends on that engineer’s health and loyalty. Sharing knowledge spreads that risk. It also makes work more interesting for everyone.

<a id="sec_23_4_5"></a>

### 23.4.5 Career Paths

**Definition.** Career paths are the routes by which data engineers grow in responsibility and recognition.

**Purpose.** They keep experienced people and give everyone a direction.

**What it includes.** A technical track with levels to principal engineer, equal in standing to management. A management track for those who want to lead people. Expectations per level, written down. Recognition of platform work, migrations and retirements, not only new features. Movement between specialties, such as from pipelines to machine learning engineering.

**Why it is needed.** Engineers leave when the only way up is to stop engineering. A technical track keeps their expertise. Recognizing unglamorous work, such as retiring legacy tools, keeps it from being avoided.

<a id="tbl-23-5"></a>



Table 23.5: Practices for growing the team

| Practice | Purpose | Measure |
|:---|:---|:---|
| Onboarding with a first pipeline | Fast, correct start | Days to first production change |
| Paved paths | Consistency at scale | Share of pipelines on templates |
| Guilds | Spread expertise | Participation, shared components |
| Decision records | Explain past choices | Records per platform decision |
| Career tracks | Retain experience | Attrition of senior engineers |



**Example.** When the retailer’s domain teams grew from about 30 to about 45 data engineers in a year, onboarding became a bottleneck. New engineers took about five weeks to their first production change. The platform team built an onboarding path: access by role on day one, a starter repository with a small pipeline, and a buddy. The target was one week. In the second half of the year, the median was six working days. New engineers also filed 23 improvements to documentation, which the platform team merged.

> [!WARNING]
>
> ### Common Pitfall
>
> Knowledge in one head. A critical pipeline understood by one person is a risk that grows quietly. Review across teams, write decision records and rotate engineers before that person leaves.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how the team grows its skills.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Hire for fundamentals and train on tools | Long horizon, changing tools | Durable skills; slower start |
> | Hire for current tool expertise | Urgent delivery on a fixed stack | Fast start; harder to change later |
> | Grow from within, with rotation and mentoring | Strong existing team | Loyalty and context; slower scaling |

<a id="sec-emerging-directions"></a>

## 23.5 Emerging Directions

Some changes now visible will shape data engineering over the next years. Watching them, testing a few and ignoring the rest is part of the job (<a href="#fig-23-5">Figure 23.5</a>).



<a id="fig-23-5"></a>

![The retailer’s technology radar and its three experiments](../../assets/diagrams/rendered/ch23-trends.png)

*Figure 23.5: The retailer’s technology radar and its three experiments*



<a id="sec_23_5_1"></a>

### 23.5.1 Convergence of Open Table Formats

**Definition.** Convergence of open table formats is the trend toward interoperable tables that many engines and catalogs can read and write.

**Purpose.** It reduces lock-in and makes the choice of engine more flexible.

**What it includes.** Catalog interfaces shared across engines, such as REST catalog specifications. Translation layers that expose a table in several formats. New format versions adding features such as row lineage and deletion vectors. Engines from many vendors supporting the main formats. Chapter 10 describes the formats in practice.

**Why it is needed.** A table written once and read by any engine changes how platforms are built. It lets teams choose engines per workload. Watching the convergence helps teams avoid features that would tie them to one engine.

<a id="sec_23_5_2"></a>

### 23.5.2 Single-Node Engines and Smaller Data

**Definition.** Single-node engines are fast analytical engines that run on one machine, often embedded in applications or notebooks.

**Purpose.** They serve the many data sets that do not need a distributed cluster.

**What it includes.** Embedded analytical databases that query columnar files and open tables directly. Data frame libraries with columnar memory formats. Laptops and single servers with large memory handling hundreds of gigabytes. Use for development, small pipelines and analysis at the edge. Distributed engines kept for truly large workloads.

**Why it is needed.** Many pipelines run on clusters out of habit, though their data would fit on one machine. Single-node engines can cut cost and complexity for them. The choice follows data size and concurrency, not prestige.

<a id="sec_23_5_3"></a>

### 23.5.3 Fewer Copies

**Definition.** Fewer copies is the trend toward sharing data in place rather than copying it between systems.

**Purpose.** It reduces cost, latency and the risk of inconsistent or forgotten copies.

**What it includes.** Sharing protocols and open tables read by other engines, as <a href="ch13-building-data-products.md#sec-building-data-products">Chapter 13</a> describes. Integrations that replicate operational data into analytical stores without custom pipelines, often called zero-ETL. Federation that queries sources in place for some uses. Limits: performance, cost on the source and governance of shared access.

**Why it is needed.** Every copy is a pipeline to maintain and a place for personal data to hide. Fewer copies mean fewer deletion targets and fewer disagreements. They also move some work from data engineers to platform features, which changes the team’s role.

<a id="sec_23_5_4"></a>

### 23.5.4 AI in Every Step

**Definition.** AI in every step is the spread of machine learning and language models into ingestion, transformation, quality, cataloguing and serving.

**Purpose.** It changes what data engineers build and how they build it.

**What it includes.** Extraction of structure from documents and images, as <a href="ch21-building-ingestion-for-retrieval.md#sec-building-ingestion-retrieval">Chapter 21</a> describes. Generation and review of code by agents, as this chapter describes. Detection of anomalies and personal data with models. Descriptions and classifications proposed for catalogs. Natural language interfaces to data. Pipelines that feed models, as Chapters <a href="ch20-data-pipelines-for-machine-learning.md#sec-data-pipelines-machine-learning">20</a> to 22 describe. Each use with tests, guardrails and evaluation.

**Why it is needed.** AI is becoming part of the toolbox rather than a separate topic. Data engineers who know how to test, govern and evaluate AI components will build the next platforms. Those who treat AI as magic or as a threat will struggle with both.

<a id="sec_23_5_5"></a>

### 23.5.5 Regulation of Data Sharing and Portability

**Definition.** Regulation of data sharing and portability is the growing body of law that sets rights to access, share and switch data and services.

**Purpose.** It creates new duties and new possibilities for data platforms.

**What it includes.** In the European Union, the <span data-source="eu-regulation-2023-2854">Data Act</span>, applicable since 12 September 2025, sets rules for access to data from connected products. It also sets rules for switching between data processing services, with switching charges phased out by January 2027. The Data Governance Act sets rules for data intermediaries and data altruism. Common European data spaces create shared infrastructure for sectors. The <span data-source="eu-regulation-2024-1689">AI Act</span> sets data quality and documentation duties for high-risk AI systems, with obligations applying in phases. The 2026 amendment moved high-risk duties to 2 December 2027 for Annex III systems and 2 August 2028 for Annex I systems. The *Data Governance Handbook*, [Chapter 20 (The Regulatory Landscape for Data)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch20-the-regulatory-landscape-for-data.md#sec-the-regulatory-landscape-for-data), treats these laws; engineers build the interfaces and exports they require.

**Why it is needed.** Portability and switching rules affect how platforms are built: data must leave in usable formats, and services must be replaceable. Teams that build on open formats and documented interfaces meet these duties more easily.

<a id="sec_23_5_6"></a>

### 23.5.6 Choosing What to Adopt

**Definition.** Choosing what to adopt is the process by which a team decides which new technologies to try, adopt or ignore.

**Purpose.** It balances learning with stability.

**What it includes.** A short list of directions relevant to the company’s problems. Small experiments with clear questions and time limits. Criteria for adoption: open formats, testability, skills, exit path and cost, as <a href="ch01-data-engineering-foundations.md#sec-data-engineering-foundations">Chapter 1</a> describes. Decision records for adoptions and rejections. A review of the platform’s technology radar at least once a year.

**Why it is needed.** Every month brings a new tool that promises to change everything. A team that chases each one never finishes anything. A team that ignores all of them falls behind. A deliberate process does neither.

<a id="tbl-23-6"></a>



Table 23.6: Directions in data engineering and how to treat them

| Direction | What changes | Treat as |
|:---|:---|:---|
| Open table format convergence | Engine choice per workload | Adopt standards, avoid engine-only features |
| Single-node engines | Clusters for fewer jobs | Test for small pipelines and development |
| Fewer copies, zero-ETL | Fewer pipelines to maintain | Adopt where governance allows |
| AI in every step | Tools and roles of engineers | Adopt with tests and guardrails |
| Data sharing regulation | Interfaces, exports, switching | Build on open formats and interfaces |



**Example.** The retailer’s platform team kept a technology radar reviewed twice a year. In the second year, it ran three experiments. An embedded analytical engine replaced a small cluster for 120 nightly pipelines on data under 50 gigabytes, cutting their compute cost by about 70 %. A zero-ETL integration replicated the order database into the lakehouse and replaced a change data capture pipeline. A trial of a data agent for buyers was paused after evaluation showed 18 % wrong answers on questions outside the semantic layer. It resumed after the agent was limited to governed metrics.

> [!WARNING]
>
> ### Common Pitfall
>
> Chasing every new tool. Adopting each promising technology spreads the team thin and leaves half-finished migrations. Run small experiments with clear questions and adopt only what passes.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how a new technology is evaluated.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Time-boxed experiment with a clear question | Relevant to a real problem | Learning at low cost; may delay adoption |
> | Pilot with one team in production | Experiment succeeded | Real evidence; support burden |
> | Wait and watch | No current problem it solves | No cost; risk of falling behind if it matters |

<a id="sec-retiring-the-old-etl-tool"></a>

## 23.6 Worked Example — Retiring the Old ETL Tool

**Context and constraints.** After the on-premises warehouse was retired, its ETL tool still ran about 1,150 jobs. They fed finance closings, partner exports, some lakehouse tables and a few reports. Two specialists knew the tool well; one planned to retire within two years. The license cost about 380,000 euros a year, plus servers. The governance office required that finance outputs reconcile exactly through any change. The chief data officer set a goal: switch off the tool within eighteen months.

**Alternatives considered.** The team considered three paths.

<a id="tbl-23-7"></a>



Table 23.7: Options considered for retiring the old ETL tool

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Upgrade the tool and keep it | No migration | Rejected: license and skills risk remained |
| Rebuild all jobs by hand on the lakehouse | Clean result | Rejected: estimated at three years |
| Inventory, retire unused, translate with agents and converters, rebuild critical jobs | Finite and fast | Chosen |



**Outcome.** The inventory parsed the tool’s metadata export and joined it with lineage and access logs. About 380 jobs had no read outputs in a year and were retired after notice. A freeze stopped new jobs. About 600 jobs were translated into transformation models by coding agents reading the exported mappings, with engineers reviewing each. About 170 jobs, including all finance closings, were rebuilt by engineers with the specialists. Every migrated job ran in parallel for at least a month, with equivalence checks signed by owners. Finance outputs ran in parallel through two month-end closings.

<a id="tbl-23-8"></a>



Table 23.8: Results of retiring the old ETL tool

| Measure | Value |
|:---|:---|
| Jobs at start | ~1,150 |
| Retired unused | ~380 |
| Translated with agents, reviewed | ~600 |
| Rebuilt by engineers | ~170 |
| Differences found in parallel runs | 214 (131 old bugs, 83 translation errors) |
| Duration | 16 months |
| License and server savings | ~380 k EUR/yr license, plus servers |





<a id="fig-23-6"></a>

![Retiring the old ETL tool: three routes for 1,150 jobs, the gates before switch-off, and the yearly job the usage window missed](../../assets/diagrams/rendered/ch23-retailer-etl.png)

*Figure 23.6: Retiring the old ETL tool: three routes for 1,150 jobs, the gates before switch-off, and the yearly job the usage window missed*



**Costs and measures.** The project used four engineers full time and the two specialists part time. Agent usage cost about 9,000 euros over the project. Parallel running added about 25,000 euros of compute. Equivalence checks found translation errors in about one agent-translated job in seven, about 83 jobs, mostly in date handling and null semantics. Engineers fixed each one, and none reached cut-over. The tool was switched off on a Sunday in the sixteenth month. On Monday, no consumer noticed anything (<a href="#fig-23-6">Figure 23.6</a>).

**Failure scenario.** In the project’s second May, a partner reported that an annual file had not arrived. The file was produced by a job that ran only once a year, at the end of May, for an annual rebate statement. It had been in the inventory. The partner collected the file through a file transfer service whose downloads did not appear in the platform’s access logs. The wave’s usage check ran in March. The last recorded read was then an internal test, made about fourteen months earlier when the job was changed. The 365-day usage window marked it unused, and it was retired. Nobody in the business had been asked, because no read had been recorded.

The team rebuilt the job from the archived metadata export in two days, and the partner received the file a week late. The retirement checklist gained a rule: jobs with yearly, quarterly or irregular schedules are checked against their schedule, not only against a fixed usage window. Owners of partner exports confirm every retirement in writing. The lesson was that usage data measures the past, and calendars must be read too before something is declared unused.

> [!NOTE]
>
> ### Review Checklist — Evolving Data Platforms
>
> - □ Every migration starts with an inventory of jobs, owners, dependencies and usage.
> - □ Each pipeline is retired, rehosted or rebuilt by stated criteria.
> - □ Waves are sequenced by dependencies, value and risk, with a fixed end date.
> - □ Migrated pipelines run in parallel, and equivalence checks are signed by owners.
> - □ Legacy tools are frozen for new development once retirement is decided.
> - □ Jobs with yearly or irregular schedules are checked against their calendar before retirement.
> - □ Coding agents work in sandboxes with masked data and propose changes through pull requests.
> - □ Agent use is measured for speed, quality and cost, and rules are reviewed quarterly.
> - □ Onboarding gets new engineers to a production change within a week on paved paths.
> - □ New technologies are tried in time-boxed experiments and adopted by recorded decision.

*Developed as a case:* [Nothing failed, everything was late](https://cesarcastrocuba.github.io/docforge-data-engineering/site/night-batch/index.html).

<a id="sec_23_7"></a>

## 23.7 Chapter Review

<a id="sec_23_7_1"></a>

### 23.7.1 Key Takeaways

- Platforms evolve in small, reversible steps with parallel running and measured equivalence.
- Inventory and usage data shrink migrations before any code is written.
- Freeze legacy tools and switch them off deliberately, or you will run both forever.
- Agents speed up data engineering when they have context, sandboxes and review.
- Growing a team depends on paved paths, onboarding and shared knowledge.
- Watch emerging directions, experiment with few, and adopt by decision.
- Usage data measures the past; read calendars before declaring something unused.

<a id="sec_23_7_2"></a>

### 23.7.2 Review Questions

1.  Why should usage data guide the retire, rehost or rebuild decision (<a href="#sec-migrating-pipelines">Section 23.1</a>)?
2.  What does a freeze change in the retirement of a legacy tool (<a href="#sec-retiring-legacy-etl">Section 23.2</a>)?
3.  Which context and guardrails make coding agents safe for pipeline work (<a href="#sec-agents-in-data-engineering">Section 23.3</a>)?
4.  How do paved paths help a growing data team stay consistent (<a href="#sec-growing-the-team">Section 23.4</a>)?
5.  Why was the annual rebate job retired by mistake, and what rule followed (<a href="#sec-retiring-the-old-etl-tool">Section 23.6</a>)?

<a id="sec_23_8"></a>

## 23.8 Further Reading

<!-- library:further-reading ch23 -->

- Feathers, M. *Working Effectively with Legacy Code*. Prentice Hall, 2004.
- Fowler, M. “Strangler Fig Application”. martinfowler.com, 2004, revised 2024.
- Ford, N., Parsons, R., Kua, P. and Sadalage, P. *Building Evolutionary Architectures*. O’Reilly Media, 2nd edition, 2022.
- Skelton, M. and Pais, M. *Team Topologies: Organizing Business and Technology Teams for Fast Flow*, 2nd ed. IT Revolution, 2025.
- Raasveldt, M. and Mühleisen, H. “DuckDB: an Embeddable Analytical Database”. *SIGMOD*, 2019.
- Regulation (EU) 2023/2854. *Data Act*. 2023.
- Agentic AI Foundation. *Model Context Protocol Specification*, version 2026-07-28.
- Reis, J. and Housley, M. *Fundamentals of Data Engineering*. O’Reilly Media, 2022.
- Anthropic. *Claude Code Documentation*. code.claude.com/docs.
- Anysphere. *Cursor Documentation*. cursor.com/docs.
- GitHub. *GitHub Copilot Documentation*. docs.github.com.
- OpenAI. *Codex Documentation*. developers.openai.com.
- Google Cloud. *Conversational Analytics in BigQuery*. docs.cloud.google.com.
- Databricks. *What is a Genie Space?*. docs.databricks.com.
- Microsoft. *Fabric Data Agent Concepts*. learn.microsoft.com.
- Snowflake. *Snowflake Intelligence*. docs.snowflake.com.

<!-- /library -->

---

← [22. Working with Vector and Search Stores](ch22-working-with-vector-and-search-stores.md) · [Contents](../../README.md) · [Conclusions](../back-matter/conclusions.md) →
