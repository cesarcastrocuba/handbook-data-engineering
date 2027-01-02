← [7. Distributed Processing with Spark and Hadoop](ch07-distributed-processing-spark-hadoop.md) · [Contents](../../README.md) · [9. Orchestration and Workflows](ch09-orchestration-and-workflows.md) →

<a id="sec-stream-processing"></a>

# 8. Stream Processing

A batch job sees a finished day. A stream processor sees a day that never finishes. Events keep arriving, some late, some twice, some out of order. The processor must give answers that are correct enough now and correct in the end. That difference changes how engineers think about time, state and failure. A sale at 10:59 that arrives at 11:20 belongs to the hour that has already been reported. A process that crashes must remember exactly what it had counted. The *Software Architecture Handbook* ([Section 14.4](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch14-messaging-events.md#sec-event-streams)) introduces event streams inside a system. This chapter builds pipelines on them. It covers streams and topics, the engines that process them, windows, time and watermarks, exactly-once processing with state, and streaming into tables. The closing example builds live stock from store sales and finds that a store which goes quiet is not a store that sells nothing.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Consumers need results within seconds or minutes of an event.
> - Batch jobs are being run every few minutes and keep overlapping.
> - Results from a stream differ from the batch results for the same period.
> - Stream jobs lose or duplicate results after restarts.
> - Late or out-of-order events are dropped without anyone counting them.

> [!TIP]
>
> ### Key Takeaway
>
> Stream processing is batch processing with an unfinished input. Make time explicit, keep state recoverable, decide what happens to late events and reconcile with a batch view of the same data.

<a id="sec-streams-and-topics"></a>

## 8.1 Streams and Topics

A stream is an unbounded sequence of events. Topics on a broker store streams durably, so that many consumers can read them at their own pace (<a href="#fig-8-1">Figure 8.1</a>).



<a id="fig-8-1"></a>

![A topic split into partitions, read by consumer groups at their own offsets](../../assets/diagrams/rendered/ch08-topics.png)

*Figure 8.1: A topic split into partitions, read by consumer groups at their own offsets*



<a id="sec_8_1_1"></a>

### 8.1.1 Events and Streams

**Definition.** An event is an immutable record that something happened at a point in time, and a stream is an unbounded sequence of events.

**Purpose.** Events let systems react to changes as they happen and keep a history of what happened.

**What it includes.** An event carries a key, a value, an event time and metadata such as a source and identifier. Events state facts in the past tense: “sale recorded”, “parcel delivered”. They are never changed. A correction is a new event. Streams are produced by applications, change data capture, devices and other streams. The *Software Architecture Handbook* distinguishes notification, state transfer and event sourcing ([Section 14.3](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch14-messaging-events.md#sec-event-forms)), and each kind suits different consumers.

**Why it is needed.** Treating events as mutable records, or sending commands disguised as events, confuses consumers. A clear event model, with immutable facts and explicit times, is the foundation of reliable stream processing.

<a id="sec_8_1_2"></a>

### 8.1.2 Topics and Partitions

**Definition.** A topic is a named stream on a broker, divided into partitions that each hold an ordered sequence of events.

**Purpose.** Partitions allow parallel production and consumption while keeping order where it matters.

**What it includes.** Producers choose a partition by the event’s key, so that all events of one key land in the same partition, in order. Each event gets an offset in its partition. Order is guaranteed within a partition, not across partitions. The number of partitions limits how many consumers in a group can read in parallel. Changing the number of partitions later changes which partition each key maps to, which breaks per-key order during the change.

**Why it is needed.** The choice of key decides what stays in order. Keying sales by store keeps a store’s sales in order. Keying by product keeps a product’s sales in order. A stock calculation per product and store needs one of those, and the wrong one forces expensive reshuffling downstream.

<a id="sec_8_1_3"></a>

### 8.1.3 Retention and Compaction

**Definition.** Retention determines how long a topic keeps events, and compaction keeps only the latest event for each key.

**Purpose.** They balance the ability to replay against storage cost.

**What it includes.** Time-based retention deletes events older than a limit, such as seven days. Size-based retention deletes when a topic exceeds a size. Compacted topics keep the latest value per key indefinitely, which makes them act as a changelog of current state. Tiered storage moves older segments to object storage and makes long retention affordable. Retention is set per topic, from the needs of consumers and the policy of the *Data Governance Handbook*, [Chapter 16 (Retention Schedules and Legal Hold)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold).

**Why it is needed.** A consumer that falls behind by more than the retention loses events for good. A stream used to rebuild state must keep enough history or a compacted copy. Retention is a contract with consumers, not a storage setting.

<a id="sec_8_1_4"></a>

### 8.1.4 Consumer Groups and Offsets

**Definition.** A consumer group is a set of consumers that share the partitions of a topic, and an offset records how far each has read.

**Purpose.** Groups allow parallel consumption, and offsets allow restarts without losing or rereading events.

**What it includes.** In a classic consumer group, each partition is assigned to one consumer. Newer share groups, in recent broker versions, let several consumers share a partition with queue semantics. When consumers join or leave, partitions are reassigned. Consumers commit offsets after processing. Committing before processing risks loss, and committing after risks duplicates on restart. Lag, the distance between the latest offset and the committed one, is the main health measure of a consumer.

**Why it is needed.** Lag shows trouble before results go stale. A consumer whose lag grows steadily will eventually exceed retention. Monitoring lag per group is the first alert every streaming platform needs.

<a id="sec_8_1_5"></a>

### 8.1.5 Event Schemas on Streams

**Definition.** Event schemas define the structure of events on a topic and how it may change.

**Purpose.** They keep producers and consumers in agreement as both evolve.

**What it includes.** Binary formats with a registry, as <a href="ch02-data-formats-serialization.md#sec-data-formats-serialization">Chapter 2</a> describes, and compatibility rules per subject. Events with explicit event time, a unique identifier for deduplication and a version. One event type per topic, or a clear rule when several share one. Contracts, described in <a href="ch12-data-contracts-in-code.md#sec-data-contracts-in-code">Chapter 12</a>, for streams that many consumers depend on.

**Why it is needed.** A stream without schemas works until the first change. Then consumers fail at once, often at night, and the stream cannot be replayed because old events no longer match the new code.

<a id="tbl-8-1"></a>



Table 8.1: Market examples of streaming brokers and services (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Open-source and source-available brokers | <span data-product="apache-kafka">Apache Kafka</span>, <span data-product="apache-pulsar">Apache Pulsar</span>, <span data-product="redpanda">Redpanda</span> | Run in house; Pulsar separates storage and serving; Redpanda offers a Kafka-compatible interface |
| Managed Kafka services | <span data-product="amazon-msk">Amazon MSK</span>, <span data-product="confluent-cloud">Confluent Cloud</span> | Kafka operated by a provider; tiered storage and connectors |
| Cloud streaming services | <span data-product="amazon-kinesis">Amazon Kinesis Data Streams</span>, <span data-product="azure-event-hubs">Azure Event Hubs</span>, <span data-product="google-pub-sub">Google Cloud Pub/Sub</span> | Native to one cloud; Event Hubs also accepts Kafka clients |



Examples, not recommendations; check the provider’s current documentation.

<a id="sec_8_1_6"></a>

### 8.1.6 Choosing Keys and Partition Counts

**Definition.** Choosing keys and partition counts sets how a stream is divided and ordered.

**Purpose.** It decides parallelism, ordering and the risk of hot partitions.

**What it includes.** Choose the key from the order that consumers need, such as product and store for stock. Check the distribution of keys: a dominant key creates a hot partition. Choose partition counts for expected peak throughput and consumer parallelism, with room to grow, because changing them later is disruptive. Avoid keys that are null or constant.

**Why it is needed.** A topic keyed by store, where the online channel is one store, puts a large share of events in one partition. Its consumer falls behind at peak, as <a href="ch07-distributed-processing-spark-hadoop.md#sec-distributed-processing-spark-hadoop">Chapter 7</a> showed for batch skew. Key design for streams deserves the same care as key design for stores.

**Example.** The retailer’s store sales were first published to a topic keyed by store. Stock needed order per product and store, so the stock job reshuffled every event. The team added a second topic keyed by product and store, produced from the first by a small job. Later, the till systems published directly with the new key, and the reshuffle disappeared.

> [!WARNING]
>
> ### Common Pitfall
>
> Retention shorter than recovery. A consumer that is down for a long weekend comes back to find its events deleted. Set retention longer than the longest plausible outage of any consumer, or give consumers a way to rebuild from the lake.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how long a topic retains events.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Short retention, a few days | High volume, consumers rebuild from the lake | Cheap; replays limited to days |
> | Long retention with tiered storage | Replays and new consumers common | Flexible; storage and operations cost |
> | Compacted topic for current state | Consumers need latest value per key | Small; no full history |

<a id="sec-stream-processing-engines"></a>

## 8.2 Stream Processing Engines

Engines read streams, transform them, keep state and write results. They differ in model, latency and operation (<a href="#fig-8-2">Figure 8.2</a>).



<a id="fig-8-2"></a>

![Three kinds of stream processing engines](../../assets/diagrams/rendered/ch08-engines.png)

*Figure 8.2: Three kinds of stream processing engines*



<a id="sec_8_2_1"></a>

### 8.2.1 Operators and Dataflow Graphs

**Definition.** A stream processing job is a dataflow graph of operators that consume and produce streams.

**Purpose.** The graph describes the computation in a form the engine can distribute and recover.

**What it includes.** Sources read from topics or other inputs. Operators filter, map, join, aggregate and window. Sinks write to topics, tables or stores. The engine runs several parallel instances of each operator, connected by network channels. Keyed operators receive all events of a key on the same instance, which allows per-key state. Data moves between operators continuously, not in stages as in batch.

**Why it is needed.** Engineers coming from batch expect stages and finished inputs. A stream job is always running. Understanding it as a graph of operators that never stop helps with diagnosis, scaling and recovery.

<a id="sec_8_2_2"></a>

### 8.2.2 Distributed Stream Engines

**Definition.** A distributed stream engine runs dataflow graphs across a cluster with managed state and fault tolerance.

**Purpose.** It handles high-volume, stateful processing with low latency.

**What it includes.** Engines that process events one at a time with per-key state and event-time windows. Engines that process streams as micro-batches, such as Spark’s structured streaming, with simpler semantics and somewhat higher latency. Both checkpoint state to durable storage and recover from failures. Both offer SQL interfaces as well as programming interfaces. Unified programming models allow the same pipeline code to run on several engines.

**Why it is needed.** Low-latency stateful processing is hard to build by hand. Distributed engines solve recovery and scaling, at the price of a platform that needs expertise. They suit pipelines with large state or volume.

<a id="sec_8_2_3"></a>

### 8.2.3 Stream Processing Libraries

**Definition.** A stream processing library runs inside an ordinary application and processes streams from a broker.

**Purpose.** It brings stream processing to services without a separate cluster.

**What it includes.** Libraries that use the broker’s consumer groups for parallelism and its topics for state changelogs. They scale by running more instances of the application. They fit well when the processing belongs to one service and volumes are moderate. They are tied to one broker.

**Why it is needed.** A separate cluster for a small aggregation adds operations without adding value. A library inside the owning service keeps the logic close to its team. The trade-off is less flexibility for large, shared pipelines.

<a id="sec_8_2_4"></a>

### 8.2.4 Streaming SQL and Streaming Databases

**Definition.** Streaming SQL expresses continuous queries over streams in SQL, and streaming databases maintain query results incrementally as data changes.

**Purpose.** They make stream processing accessible to people who write SQL.

**What it includes.** Continuous queries that filter, join and aggregate streams and write results to topics or tables. Materialized views that stay current as new events arrive and can be queried like tables. Window functions for time-based aggregation. Many engines and managed services offer such interfaces. Some systems also maintain views over change data capture streams from databases.

**Why it is needed.** Much stream processing is simple: filter, enrich, aggregate. Writing it in SQL lowers the bar and speeds delivery. Complex state and custom logic still need programming interfaces.

<a id="sec_8_2_5"></a>

### 8.2.5 Choosing an Engine

**Definition.** Choosing an engine means matching latency, state size, operations and skills to the needs of the pipelines.

**Purpose.** It avoids running a heavy platform for light work, or a light tool for heavy work.

**What it includes.** Several questions decide. What latency is required, and how large is the state? How many pipelines will run, and who will operate the engine? Which languages does the team use, and what does the platform already provide? A common pattern combines a distributed engine for heavy shared pipelines with libraries or SQL services for light ones.

<a id="tbl-8-2"></a>



Table 8.2: Choosing a stream processing engine by need

| Need | Library in service | Distributed engine | Streaming SQL service |
|:---|:---|:---|:---|
| Latency in milliseconds | Yes | Yes | Usually seconds |
| Large state per key | Limited | Yes | Depends |
| Many shared pipelines | No | Yes | Yes |
| Operations effort | Low | High unless managed | Low |
| Skills needed | Application developers | Stream specialists | SQL users |



**Why it is needed.** Engine choice locks in skills and operations for years. Teams that choose by benchmarks often find that operations, not speed, decides their success.

<a id="tbl-8-3"></a>



Table 8.3: Market examples of stream processing engines and services (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Open-source engines and libraries | <span data-product="apache-beam">Apache Beam</span>, <span data-product="apache-flink">Apache Flink</span>, <span data-product="apache-kafka-streams">Kafka Streams</span>, <span data-product="apache-spark">Spark Structured Streaming</span> | Run in house; Beam is a programming model with several runners; Kafka Streams is a library |
| Managed stream processing services | <span data-product="amazon-managed-service-for-apache-flink">Amazon Managed Service for Apache Flink</span>, <span data-product="azure-stream-analytics">Azure Stream Analytics</span>, <span data-product="confluent-cloud">Confluent Cloud</span> for Apache Flink, Google Cloud <span data-product="google-cloud-dataflow">Dataflow</span> | Operated by a provider; Dataflow runs Beam pipelines; Stream Analytics uses SQL |
| Streaming databases | <span data-product="materialize">Materialize</span>, <span data-product="risingwave">RisingWave</span> | Incrementally maintained views queried with SQL |



Examples, not recommendations; check the provider’s current documentation.

<a id="sec_8_2_6"></a>

### 8.2.6 Scaling and Backpressure

**Definition.** Scaling adjusts the parallelism of a stream job, and backpressure slows upstream operators when downstream ones cannot keep up.

**Purpose.** They keep a job stable under changing load.

**What it includes.** Parallelism per operator, limited by the number of partitions of the source. Rescaling, which redistributes keyed state across a new number of instances, usually from a checkpoint. Backpressure that propagates from a slow sink to the sources, raising lag instead of crashing. Autoscaling in some managed services, based on lag and processing time.

**Why it is needed.** Peaks are where streaming pipelines fail. Black Friday raises the retailer’s online orders about fivefold, as the *Data Architecture Handbook*, [Chapter 10 (Distributed Data Systems)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch10-distributed-data-systems.md#sec-distributed-data-systems), notes. A job that cannot scale or that crashes under backpressure fails exactly when its results matter most.

**Example.** The retailer ran its first streaming pipelines on a library inside the services that owned them. As the number of pipelines grew to 30, several needed joins across domains and large state. The platform team introduced a managed distributed engine for shared pipelines. Light pipelines stayed in their services. Two years later, about a third of the pipelines ran on the engine and two thirds in services.

> [!WARNING]
>
> ### Common Pitfall
>
> One engine for every stream. A heavy distributed engine for a filter that one service could run adds a platform dependency and an on-call team for nothing. Match the tool to the pipeline.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where a new stream pipeline runs.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Library inside the owning service | One domain, moderate state | Close to the team; tied to the broker |
> | Shared distributed engine | Cross-domain, large state, high volume | Powerful; specialist operations |
> | Streaming SQL service | Simple filters, joins and aggregations | Fast to build; limited custom logic |

<a id="sec-windows-time-watermarks"></a>

## 8.3 Windows, Time and Watermarks

Streams never end, so aggregations need boundaries. Windows provide them, and watermarks decide when a window is complete enough (<a href="#fig-8-3">Figure 8.3</a>).



<a id="fig-8-3"></a>

![Event time, processing time and a watermark deciding when a window closes, with the retailer’s example](../../assets/diagrams/rendered/ch08-windows.png)

*Figure 8.3: Event time, processing time and a watermark deciding when a window closes, with the retailer’s example*



<a id="sec_8_3_1"></a>

### 8.3.1 Event Time and Processing Time

**Definition.** Event time is when an event happened, and processing time is when the engine processes it.

**Purpose.** The distinction decides whether results reflect the world or the pipeline’s speed.

**What it includes.** A sale at 10:59 in a store whose connection fails arrives at 11:20. In processing time, it belongs to the 11:00 to 12:00 hour. In event time, it belongs to 10:00 to 11:00. Processing-time results are simple and fast but change when the pipeline slows or replays. Event-time results are reproducible and correct but need rules for waiting. Most business results need event time.

**Why it is needed.** A replay after an outage processes a day of events in minutes. In processing time, all of them land in one window, and the hourly chart shows one enormous spike. In event time, the replay reproduces the original hours.

<a id="sec_8_3_2"></a>

### 8.3.2 Window Types

**Definition.** A window groups events of a stream into finite sets by time or by count.

**Purpose.** It allows aggregations over unbounded streams.

**What it includes.** Tumbling windows are fixed and do not overlap, such as each hour. Sliding windows overlap, such as the last 60 minutes computed every five minutes. Session windows group events of a key separated by gaps of inactivity, such as a browsing session. Global windows with custom triggers serve special cases.

<a id="tbl-8-4"></a>



Table 8.4: Window types

| Window | Shape | Typical use | Note |
|:---|:---|:---|:---|
| Tumbling | Fixed, no overlap | Sales per hour, readings per 5 minutes | Simplest |
| Sliding | Fixed length, overlapping | Rolling averages, alert thresholds | Each event in several windows |
| Session | Gap-based per key | Visits, shopping sessions | Lengths vary |
| Global with trigger | Whole stream per key | Running totals, custom rules | State grows unless cleared |



**Why it is needed.** The window decides what the number means. “Sales in the last hour” computed as tumbling hours and as a sliding hour are different numbers. Consumers must know which one they receive.

<a id="sec_8_3_3"></a>

### 8.3.3 Watermarks

**Definition.** A watermark is the engine’s estimate that no more events older than a given event time will arrive.

**Purpose.** It decides when windows can produce results and when state can be cleaned up.

**What it includes.** Watermarks are generated from event times seen, minus an allowed delay, such as five minutes. When the watermark passes the end of a window, the window fires. Sources with idle partitions can hold watermarks back, so engines offer idleness detection. A watermark that is too aggressive produces early, incomplete results. One that is too conservative delays results and keeps more state.

``` sql
-- Streaming SQL: sales per store in one-minute event-time windows.
-- The watermark trails the latest event time by five minutes, measured lateness.
CREATE TABLE sales_events (
  store_id STRING, amount_eur DECIMAL(12,2), event_time TIMESTAMP(3),
  WATERMARK FOR event_time AS event_time - INTERVAL '5' MINUTE
) WITH (...);

SELECT store_id, window_start, window_end, sum(amount_eur) AS sales_eur
FROM TABLE(TUMBLE(TABLE sales_events, DESCRIPTOR(event_time), INTERVAL '1' MINUTE))
GROUP BY store_id, window_start, window_end;
-- In SQL, events behind the watermark are dropped; to count or route them,
-- use the programming interface's side output or a separate late-data query.
```

**Why it is needed.** Watermarks are the dial between freshness and completeness. Setting them requires knowing how late events really arrive, which means measuring, as <a href="ch06-transformation-and-elt.md#sec-transformation-and-elt">Chapter 6</a> recommends for lookback windows.

<a id="sec_8_3_4"></a>

### 8.3.4 Late Events

**Definition.** Late events arrive after the watermark has passed their window.

**Purpose.** Deciding their treatment keeps results honest.

**What it includes.** Three options. Update the window’s result and emit a correction, within an allowed lateness. Send late events to a side output for separate handling. Drop them, counting how many. The choice depends on consumers: a dashboard may accept corrections, while an alert cannot be withdrawn. Every option needs a counter, so the team knows how much lateness occurs.

**Why it is needed.** Dropping late events silently makes results quietly wrong. Measuring them shows whether the watermark fits the data. Some data, such as stock, must never drop an event, which changes the design entirely, as the closing example shows.

<a id="sec_8_3_5"></a>

### 8.3.5 Triggers and Updates

**Definition.** A trigger decides when a window emits results, and an update mode decides how later results replace earlier ones.

**Purpose.** They allow early, on-time and late results for the same window.

**What it includes.** Triggers can fire early at intervals, on the watermark and again for late events. Results are emitted as complete values, as deltas or as retractions followed by new values. Sinks must handle the chosen mode: a table that receives updates by key, or a topic that consumers read as a changelog.

**Why it is needed.** An early result that is later corrected is useful only if consumers apply the correction. A sink that appends every update creates duplicates. Triggers and sinks are designed together.

<a id="sec_8_3_6"></a>

### 8.3.6 Joins over Streams

**Definition.** Stream joins combine events from two streams, or a stream and a table, by key and time.

**Purpose.** They enrich events and correlate related events.

**What it includes.** Stream-stream joins work within a time interval, such as matching a payment to an order within 30 minutes. They keep both sides in state for that interval. Stream-table joins enrich events with the current value of a table, such as the product’s category. Temporal joins use the table’s value as of the event’s time. Without time bounds, join state grows forever.

**Why it is needed.** Enriching an old event with today’s product category gives one answer. Enriching it with the category valid at the time gives another. Replays then change history. Temporal joins keep results reproducible.

**Example.** The retailer’s refrigeration monitoring receives a reading from each of about 4,000 cabinets every 30 seconds. Alerts use a sliding window of ten minutes with a watermark of two minutes. Readings later than that go to a side output and are stored for the five-minute aggregates kept for two years. During one network incident, 6 % of readings arrived late. Alerts were delayed, but the stored aggregates were complete.

> [!WARNING]
>
> ### Common Pitfall
>
> Processing time by default. Many examples use processing time because it is simple. Results then depend on how fast the pipeline ran. Use event time for anything that a person will compare with another report.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how late events are treated.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Update results within allowed lateness | Consumers apply corrections, such as tables | Correct over time; more state, more updates |
> | Side output for separate handling | Results must not change after emission | Stable results; late data handled elsewhere |
> | Drop and count | Late data has no value, such as live alerts | Simple; results slightly incomplete |

<a id="sec-exactly-once-and-state"></a>

## 8.4 Exactly Once and State

Stream processors keep state across events. Recovering that state without losing or duplicating effects is the core difficulty (<a href="#fig-8-4">Figure 8.4</a>).



<a id="fig-8-4"></a>

![Checkpoints capture state and source positions together](../../assets/diagrams/rendered/ch08-state.png)

*Figure 8.4: Checkpoints capture state and source positions together*



<a id="sec_8_4_1"></a>

### 8.4.1 Keyed State

**Definition.** Keyed state is data that an operator keeps per key, such as a running count or the contents of a window.

**Purpose.** It allows aggregations, joins and pattern detection over streams.

**What it includes.** State lives in memory or in an embedded store on local disk, partitioned by key across operator instances. It can be large: millions of keys with history. Time-to-live settings remove state for keys that are no longer active. State schemas evolve with code, which needs care when restoring old checkpoints. State size drives memory, disk and recovery time.

**Why it is needed.** Unbounded state is the most common cause of stream jobs that slow down over weeks and finally crash. Every state needs a rule for when it is removed.

<a id="sec_8_4_2"></a>

### 8.4.2 Checkpoints and Snapshots

**Definition.** A checkpoint is a consistent snapshot of all operator state and source positions, written to durable storage.

**Purpose.** It allows a job to restart after a failure as if the failure had not happened.

**What it includes.** The engine injects markers into the streams. Each operator saves its state when markers from all inputs have arrived, which yields a consistent cut across the graph. The approach derives from a classic algorithm for distributed snapshots. Incremental checkpoints save only changed state. Savepoints are checkpoints taken by hand, for upgrades and rescaling. Checkpoint interval and duration are monitored.

**Why it is needed.** A job without checkpoints restarts from scratch or from the latest offsets, losing or repeating state. Checkpoints that take longer than their interval pile up and eventually stall the job. Both need attention.

<a id="sec_8_4_3"></a>

### 8.4.3 Delivery Guarantees

**Definition.** Delivery guarantees state whether each event affects results at most once, at least once or exactly once.

**Purpose.** They tell consumers what errors to expect and handle.

**What it includes.** At most once may lose events on failure. At least once may duplicate them. Exactly-once processing within an engine combines checkpoints with replayable sources, so that state reflects each event once. End-to-end exactly once additionally needs sinks that commit atomically with checkpoints or that accept idempotent writes. Brokers support transactions that commit consumed offsets and produced events together.

**Why it is needed.** “Exactly once” is often claimed and rarely end to end. A job with exactly-once state that writes to a sink with plain inserts produces duplicates after every restart. The guarantee is only as strong as its weakest boundary.

<a id="sec_8_4_4"></a>

### 8.4.4 Transactional and Idempotent Sinks

**Definition.** A transactional sink commits its writes together with the engine’s checkpoint, and an idempotent sink makes repeated writes harmless.

**Purpose.** They extend exactly-once effects to the systems that receive results.

**What it includes.** Two-phase commit sinks that prepare writes during a checkpoint and commit when it completes. Broker transactions for topic sinks. Upserts by key into tables and stores, which make replays overwrite rather than duplicate. Open table formats that commit files atomically, as Chapter 10 describes. Deduplication downstream by event identifier as a fallback.

**Why it is needed.** Most sinks are not transactional. Upserts by key are the practical answer for many, and the design of keys makes them possible.

<a id="sec_8_4_5"></a>

### 8.4.5 Upgrading and Rescaling Stateful Jobs

**Definition.** Upgrading and rescaling stateful jobs change their code or parallelism while preserving their state.

**Purpose.** They let pipelines evolve without losing history.

**What it includes.** Stop the job with a savepoint. Deploy the new version. Restore from the savepoint, with state mapped to operators by stable identifiers. Changes to state schemas need migrations or compatible serializers. Rescaling redistributes key groups to the new number of instances. Some changes, such as a new key, require rebuilding state from the source or from the lake.

**Why it is needed.** Teams that never practice upgrades discover on their first real one that operator identifiers were generated and have changed. The job then cannot restore its state. Stable identifiers and a rehearsal in a test environment avoid a weekend of rebuilding.

<a id="sec_8_4_6"></a>

### 8.4.6 Testing Stream Jobs

**Definition.** Testing stream jobs checks their logic, time handling and recovery with controlled inputs.

**Purpose.** It catches the errors that only appear with late events, restarts and peaks.

**What it includes.** Unit tests of operators with test harnesses that control time and watermarks. Tests with out-of-order and late events. Tests that restart from a checkpoint in the middle and compare results with an uninterrupted run. Load tests at expected peak plus margin. Comparison of stream results with batch results over the same data, which is the most powerful test of all.

**Why it is needed.** Stream jobs pass happy-path tests easily. Their defects live in time and failure. Tests that do not control time and do not restart jobs miss most of them.

<a id="tbl-8-5"></a>



Table 8.5: Tests for stream jobs

| Test | Catches | Effort |
|:---|:---|:---|
| Operator tests with controlled time | Window and watermark logic errors | Low |
| Late and out-of-order event tests | Dropped or misassigned events | Low |
| Restart from checkpoint mid-stream | Lost or duplicated state | Medium |
| Peak load test | Backpressure, lag, state growth | Medium |
| Batch comparison over the same data | Any systematic difference | Medium |



**Example.** The retailer’s online order counter, a stream job, showed slightly higher counts than the nightly batch every day. A restart test reproduced it. The sink appended counts to a table on every checkpoint, and restarts replayed the last interval. The sink was changed to upsert by window and key. Counts matched the batch to the order from then on.

> [!WARNING]
>
> ### Common Pitfall
>
> State that never expires. A session job that keeps every visitor’s state forever grows until it fails. Set a time-to-live on every state, and monitor state size per operator.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how strong the delivery guarantee must be.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | At least once with idempotent sinks | Most pipelines | Simple, robust; sinks need keys |
> | Exactly once with transactional sinks | Financial counts, no tolerance for duplicates | Strong; latency and sink constraints |
> | At most once | Telemetry where loss is acceptable | Lowest cost; results may miss events |

<a id="sec-streaming-into-tables"></a>

## 8.5 Streaming into Tables

Most streams end in tables. Writing them well decides whether analysts and applications can use the results (<a href="#fig-8-5">Figure 8.5</a>).



<a id="fig-8-5"></a>

![Streams written into tables with commits, compaction and a batch view](../../assets/diagrams/rendered/ch08-sink.png)

*Figure 8.5: Streams written into tables with commits, compaction and a batch view*



<a id="sec_8_5_1"></a>

### 8.5.1 Appending Events to Tables

**Definition.** Appending events to tables writes each micro-batch or interval of events as new rows.

**Purpose.** It makes stream data available for analysis with low delay.

**What it includes.** Writers buffer events and commit files at intervals, such as every minute. Each commit creates new files and a new table version. Partitioning by event date keeps queries efficient. Small commits create small files, which compaction must merge, as <a href="ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">Chapter 10</a> explains. Exactly-once appends rely on the table format’s atomic commits and the engine’s checkpoints.

**Why it is needed.** The commit interval sets freshness and file count at the same time. One-second commits give fresh data and millions of files. A balance, often one to five minutes, with compaction, suits most analysis.

<a id="sec_8_5_2"></a>

### 8.5.2 Upserts and Changelogs into Tables

**Definition.** Upserting into tables applies inserts, updates and deletes from a changelog stream by key.

**Purpose.** It keeps a table equal to the current state of a source or a computation.

**What it includes.** Change data capture streams and stream aggregations produce changelogs. Writers merge them into tables by key. Table formats support merges with row-level deletes, either by rewriting files or by writing delete files that readers apply. Frequent merges on large tables need maintenance to keep reads fast.

**Why it is needed.** Tables kept current by upserts are where streaming and batch meet. Analysts query them like any table, and applications can read the latest state. The cost lies in maintenance, which must be planned.

<a id="sec_8_5_3"></a>

### 8.5.3 Freshness and Latency Budgets

**Definition.** A latency budget divides the allowed end-to-end delay among the steps of a streaming pipeline.

**Purpose.** It shows where time is spent and where it can be saved.

**What it includes.** From event to broker, broker to processor, processing and windowing, processor to sink, sink commit and reader refresh. Each step gets a share of the target, such as 60 seconds for available stock. Each is measured with timestamps carried on the events. The 95th percentile matters more than the average.

**Why it is needed.** An end-to-end target without a budget leads to optimizing the wrong step. Teams spend weeks on processing speed while the sink commits every five minutes.

<a id="tbl-8-6"></a>



Table 8.6: A 60-second freshness budget by step

| Step | Typical share of a 60-second budget | Measured by |
|:---|:---|:---|
| Till to broker | 5 s | Event time vs broker time |
| Broker to processor | 2 s | Consumer lag |
| Processing and state update | 3 s | Operator latency |
| Processor to serving store | 5 s | Sink time |
| Serving store to web shop read | 5 s | Cache refresh |
| Margin for peaks | 40 s | 95th percentile at peak |



<a id="sec_8_5_4"></a>

### 8.5.4 The Batch View of a Stream

**Definition.** The batch view of a stream is a complete, reprocessable version of the same data, built from the stream’s archive.

**Purpose.** It provides a reference to reconcile stream results and to correct them.

**What it includes.** Streams archived to the lake as raw data, as <a href="ch05-ingestion.md#sec-ingestion">Chapter 5</a> describes. Batch jobs that compute the same measures over complete periods. Daily comparison of stream and batch results with thresholds. A procedure to correct stream-derived tables from batch results when they diverge.

**Why it is needed.** Stream results drift for many reasons: late events, bugs, restarts. Without a batch view, nobody knows. With it, drift is measured and corrected daily.

<a id="sec_8_5_5"></a>

### 8.5.5 Serving Stream Results to Applications

**Definition.** Serving stream results writes them to stores that applications read with low latency.

**Purpose.** It turns stream processing into features that customers see.

**What it includes.** Key-value or document stores keyed for the application’s access pattern, as <a href="ch04-data-modeling-in-practice.md#sec-data-modeling-in-practice">Chapter 4</a> describes. Versions or timestamps on each value, so that applications detect staleness. Caches with short lifetimes. Fallback behavior when results are stale, such as showing “check availability in store”. <a href="ch15-serving-data.md#sec-serving-data">Chapter 15</a> treats serving in depth.

**Why it is needed.** An application that shows stale data as current misleads customers. One that knows the age of its data can decide what to show. The age travels with the value.

<a id="sec_8_5_6"></a>

### 8.5.6 Operating Streaming Pipelines

**Definition.** Operating streaming pipelines means monitoring, alerting and responding to their failures around the clock.

**Purpose.** It keeps continuous pipelines continuous.

**What it includes.** Monitors for lag, checkpoint duration and failures, state size, throughput, late events and end-to-end latency. Alerts routed to on-call engineers with runbooks. Procedures for restarts, replays from offsets or the lake, and rescaling. Regular drills, as <a href="ch19-dataops-delivery-observability-and-cost.md#sec-dataops-delivery-observability-cost">Chapter 19</a> describes for incidents.

**Why it is needed.** Batch jobs fail once a night. Stream jobs can fail at any minute, and their consumers notice quickly. A streaming pipeline without on-call ownership is a promise nobody keeps.

**Example.** The retailer’s web shop shows stock per store for click-and-collect. The stock job writes to a key-value store keyed by product and store, with the event time of the latest update. Each store’s till system also sends a heartbeat event every minute, with or without sales, and the job records the latest one per store. If a store’s heartbeat is more than five minutes old, the shop shows “availability to be confirmed” for that store instead of a number. In the first month, this appeared for 0.2 % of views, mostly for stores with network problems. A product that simply has not sold for hours keeps its number.

> [!WARNING]
>
> ### Common Pitfall
>
> Commit intervals of seconds into tables. Very frequent commits create millions of small files and table versions. Queries slow down and maintenance cannot keep up. Choose the interval from the freshness that table readers need, which is rarely seconds.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where streaming results are served from.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Key-value store fed by the stream | Applications need milliseconds | Fast; another store to run |
> | Open table updated every few minutes | Analysts and tools | One copy; minutes of delay |
> | Streaming database view | Mixed queries on fresh state | Fresh and queryable; newer technology to operate |

<a id="sec-live-stock-from-store-sales"></a>

## 8.6 Worked Example — Live Stock from Store Sales

**Context and constraints.** The retailer’s web shop and app promised click-and-collect and delivery from stores. Store stock per product was computed nightly, so customers bought items that had sold out in the morning. Only the web shop’s own warehouse feed was fresher, at about 15 minutes. About 4 % of click-and-collect orders failed at picking. The *Enterprise Architecture Handbook* ([Section 10.3](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch10-enterprise-information-and-data-architecture.md#sec-data-strategy-products)) had named available stock the first enterprise data product, with a freshness of 60 seconds from a store sale. This chapter shows the stream processing. The data product itself is built in Chapter 13, and the *Data Architecture Handbook*, [Chapter 14 (Data Integration and Streaming)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch14-data-integration-streaming.md#sec-data-integration-streaming), describes its architecture.

**Alternatives considered.** Three designs were compared.

<a id="tbl-8-7"></a>



Table 8.7: Options considered for live stock

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Micro-batch every five minutes from the lake | Simple, reuses batch code | Rejected: could not meet 60 seconds |
| Windowed aggregation of sales per minute subtracted from a nightly count | Familiar windowing | Rejected after the failure below |
| Keyed state per product and store, updated by every movement event | Exact, event by event | Chosen in the second version |



**Outcome.** The first version went live after ten weeks, with windowed aggregation. The second version, with keyed state, followed six weeks later.

<a id="tbl-8-8"></a>



Table 8.8: Live stock before and after the stream

| Measure | Nightly batch | Stream, second version |
|:---|:---|:---|
| Freshness, 95th percentile | ~18 hours | 41 seconds |
| Click-and-collect orders failing at picking | ~4 % | ~0.7 % |
| Peak stock movements per second (sales, receipts, transfers, counts) | n/a | ~3,000 |
| Product-location pairs kept in state | n/a | ~19 million |





<a id="fig-8-6"></a>

![Live store stock as keyed state, and the late sales that version one dropped (dashed arrows: the failure path)](../../assets/diagrams/rendered/ch08-retailer-stock.png)

*Figure 8.6: Live store stock as keyed state, and the late sales that version one dropped (dashed arrows: the failure path)*



**Costs and measures.** The stream pipeline took about 140 engineer-days in total, including the redesign. It runs on the shared stream engine with about 60 gigabytes of state. A nightly reconciliation compares computed stock with the stock count of the store systems (<a href="#fig-8-6">Figure 8.6</a>).

**Failure scenario.** In the third week of the first version, a store in a mountain town lost its network. It was a busy Saturday, and the outage lasted three hours. Its tills kept selling and buffered the sales. When the connection returned, about 1,900 sales events arrived at once.

The first version computed sales per minute in tumbling windows with a watermark of two minutes and dropped late events, as many examples do. Every buffered sale was more than two minutes late, so all of them were dropped. The windowed totals for those three hours showed no sales at all for that store. Stock for its products stayed at the morning level.

The web shop promised those products for collection that afternoon and the next day. Staff could not find 140 items that customers had ordered. The store manager reported it on Monday. The late-event counter existed in the job’s metrics, but nobody had set an alert on it.

The team recognized that stock is not an aggregate over time windows. It is a state that every movement changes, however late the movement arrives. The second version keeps a stock value per product and store and applies movements regardless of lateness, with no windows. Movements are deltas, applied in any order. Stock counts are absolute and carry their event time. A late delta older than the last applied count is already in that count, so it is logged and skipped. A late count is applied as of its event time, and the deltas after it are reapplied. An alert fires when any store’s heartbeat is more than five minutes old during opening hours. The shop uses the same threshold, and the alert would have caught the outage. The nightly reconciliation against store counts now runs per store, and differences above 2 % open a ticket.

> [!NOTE]
>
> ### Review Checklist — Stream Processing
>
> - □ Streams carry event time, a unique identifier and a schema from a registry.
> - □ Topic keys match the order that consumers need, with no dominant key.
> - □ Retention exceeds the longest plausible consumer outage.
> - □ Consumer lag is monitored and alerted for every group.
> - □ Results that people compare use event time, not processing time.
> - □ Watermarks and allowed lateness are set from measured lateness.
> - □ Late events are counted, and their treatment is a written decision.
> - □ Every state has a time-to-live and a size monitor.
> - □ Sinks are idempotent or transactional.
> - □ Stream results are reconciled daily with a batch view.

<a id="sec_8_7"></a>

## 8.7 Chapter Review

<a id="sec_8_7_1"></a>

### 8.7.1 Key Takeaways

- Stream processing is batch processing with an input that never finishes.
- Event time makes results reproducible; processing time makes them depend on speed.
- Watermarks trade freshness against completeness, so measure lateness first.
- Never drop late events silently; count them and decide.
- Exactly once is only as strong as the weakest sink.
- Some results are states, not windows: stock must apply every movement.
- Reconcile every stream with a batch view of the same data.

<a id="sec_8_7_2"></a>

### 8.7.2 Review Questions

1.  Why does the choice of topic key matter for consumers (<a href="#sec-streams-and-topics">Section 8.1</a>)?
2.  When is a library inside a service a better choice than a distributed engine (<a href="#sec-stream-processing-engines">Section 8.2</a>)?
3.  What do watermarks decide, and how should they be set (<a href="#sec-windows-time-watermarks">Section 8.3</a>)?
4.  Why can a job with exactly-once state still produce duplicates (<a href="#sec-exactly-once-and-state">Section 8.4</a>)?
5.  Why was windowed aggregation the wrong model for stock (<a href="#sec-live-stock-from-store-sales">Section 8.6</a>)?

<a id="sec_8_8"></a>

## 8.8 Further Reading

<!-- library:further-reading ch08 -->

- Akidau, T., Chernyak, S. and Lax, R. *Streaming Systems*. O’Reilly, 2018.
- Akidau, T. et al. “The Dataflow Model: A Practical Approach to Balancing Correctness, Latency, and Cost in Massive-Scale, Unbounded, Out-of-Order Data Processing”. *Proceedings of the VLDB Endowment* 8(12), 2015.
- Carbone, P. et al. “Apache Flink: Stream and Batch Processing in a Single Engine”. *Bulletin of the IEEE Computer Society Technical Committee on Data Engineering* 38(4), 2015.
- Carbone, P. et al. “Lightweight Asynchronous Snapshots for Distributed Dataflows”. arXiv 1506.08603, 2015.
- Chandy, K. M. and Lamport, L. “Distributed Snapshots: Determining Global States of Distributed Systems”. *ACM Transactions on Computer Systems* 3(1), 1985.
- Kreps, J., Narkhede, N. and Rao, J. “Kafka: A Distributed Messaging System for Log Processing”. *Proceedings of NetDB*, 2011.
- Shapira, G. et al. *Kafka: The Definitive Guide*, 2nd ed. O’Reilly Media, 2021.
- Hueske, F. and Kalavri, V. *Stream Processing with Apache Flink*. O’Reilly Media, 2019.
- Wang, G. et al. “Consistency and Completeness: Rethinking Distributed Stream Processing in Apache Kafka”. *Proceedings of ACM SIGMOD*, 2021.
- Apache Software Foundation. *Apache Kafka Documentation*. kafka.apache.org.
- Apache Software Foundation. *Apache Pulsar Documentation*. pulsar.apache.org.
- Redpanda Data. *Redpanda Documentation*. docs.redpanda.com.
- Amazon Web Services. *Amazon Managed Streaming for Apache Kafka (MSK)*. docs.aws.amazon.com.
- Confluent. *Confluent Cloud Documentation*. docs.confluent.io.
- Amazon Web Services. *Amazon Kinesis Data Streams*. docs.aws.amazon.com.
- Microsoft. *Azure Event Hubs Documentation*. learn.microsoft.com.
- Google Cloud. *Pub/Sub Documentation*. cloud.google.com.
- Apache Software Foundation. *Apache Flink Documentation*. flink.apache.org.
- Apache Software Foundation. *Apache Beam Documentation*. beam.apache.org.
- Apache Software Foundation. *Kafka Streams*. kafka.apache.org.
- Apache Software Foundation. *Structured Streaming Programming Guide*. spark.apache.org.
- Amazon Web Services. *Amazon Managed Service for Apache Flink*. docs.aws.amazon.com.
- Microsoft. *Azure Stream Analytics Documentation*. learn.microsoft.com.
- Google Cloud. *Dataflow Documentation*. cloud.google.com.
- Materialize. *Materialize Documentation*. materialize.com/docs.
- RisingWave Labs. *RisingWave Documentation*. docs.risingwave.com.

<!-- /library -->

---

← [7. Distributed Processing with Spark and Hadoop](ch07-distributed-processing-spark-hadoop.md) · [Contents](../../README.md) · [9. Orchestration and Workflows](ch09-orchestration-and-workflows.md) →
