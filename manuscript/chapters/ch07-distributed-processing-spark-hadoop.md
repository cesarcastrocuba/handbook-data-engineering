← [6. Transformation and ELT](ch06-transformation-and-elt.md) · [Contents](../../README.md) · [8. Stream Processing](ch08-stream-processing.md) →

<a id="sec-distributed-processing-spark-hadoop"></a>

# 7. Distributed Processing with Spark and Hadoop

Some data does not fit on one machine, and some work cannot finish on one machine in time. Distributed processing splits both across many machines and puts the pieces back together. Two decades ago, a paper on MapReduce showed how to do this with simple functions over cheap servers, and Hadoop brought the idea to everyone. Spark followed, keeping data in memory and offering a richer model. Both left a mark on every platform in use today, even those that never ran a cluster. The *Solutions Architecture Handbook* ([Section 9.2.6](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch09-data-architecture.md#sec_9_2_6)) places data platforms in a solution. This chapter goes inside the engine. It explains the path from MapReduce to Spark, the execution model, partitions, shuffles and skew, tuning and cost, and what remains of Hadoop. The closing example follows a nightly job that took nine hours because one key was far heavier than all the others.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Jobs run for hours, and nobody can say where the time goes.
> - Clusters are sized by habit, and their bills keep growing.
> - One task in a job runs long after all the others have finished.
> - The organization still runs Hadoop workloads and plans to move them.
> - Engineers write distributed code without knowing what makes it distributed.

> [!TIP]
>
> ### Key Takeaway
>
> Distributed engines are fast when work is spread evenly and data moves little. Most slow jobs are slow because of one of three things: a shuffle that moves too much, a partition that holds too much or a plan that does more than the question needs.

<a id="sec-mapreduce-to-spark"></a>

## 7.1 From MapReduce to Spark

Each generation of engines solved the main limit of the previous one. Knowing that history explains why the engines work as they do (<a href="#fig-7-1">Figure 7.1</a>).



<a id="fig-7-1"></a>

![From MapReduce on disks to Spark in memory to engines on object storage](../../assets/diagrams/rendered/ch07-history.png)

*Figure 7.1: From MapReduce on disks to Spark in memory to engines on object storage*



<a id="sec_7_1_1"></a>

### 7.1.1 MapReduce

**Definition.** MapReduce is a programming model that processes data in two phases: a map function applied to each record and a reduce function applied to all values of one key.

**Purpose.** It made large-scale parallel processing possible for programmers who were not experts in distributed systems.

**What it includes.** The map phase reads input splits in parallel and emits key-value pairs. The framework sorts and groups pairs by key, moving them across the network in a shuffle. The reduce phase processes each key’s values. Intermediate results are written to disk between phases, which makes the model fault tolerant: a failed task is simply rerun. Multi-step jobs chain several MapReduce jobs, each writing its full output to disk before the next begins.

**Why it is needed.** MapReduce’s ideas survive in every distributed engine: splits, shuffles by key and rerunning failed tasks. Its limits explain what came next. Writing to disk between every step made iterative and interactive work slow.

<a id="sec_7_1_2"></a>

### 7.1.2 The Hadoop Distributed File System

**Definition.** The Hadoop Distributed File System stores large files as blocks replicated across the disks of a cluster.

**Purpose.** It provided cheap, fault-tolerant storage close to the computation.

**What it includes.** Files are split into blocks of 128 megabytes or more. Each block is replicated, usually three times, on different machines. A name node keeps the metadata of all files and blocks. Computation is scheduled on machines that hold the data, to avoid network transfer. The design assumes large files read sequentially, and it handles very many small files poorly, because each consumes name node memory.

**Why it is needed.** HDFS defined how a generation stored data. Its triple replication explains why the retailer’s 370 terabytes occupied about 1.1 petabytes of raw disk. Object storage in the cloud has since taken over most of its role, separating storage from compute.

<a id="sec_7_1_3"></a>

### 7.1.3 Resource Management

**Definition.** Resource management allocates the processors and memory of a cluster among the jobs that run on it.

**Purpose.** It lets many users share one cluster fairly and efficiently.

**What it includes.** Hadoop introduced a resource manager, YARN, that grants containers to applications. Spark can run on that manager, on container orchestrators such as Kubernetes or on its own standalone manager. Managed services allocate resources per job or per workspace. Queues and quotas divide capacity between teams. Autoscaling adds and removes machines with load.

**Why it is needed.** Shared clusters without resource rules are run by whoever submits the biggest job. Others wait. Queues with quotas, or separate compute per workload, make waiting times predictable.

<a id="sec_7_1_4"></a>

### 7.1.4 Spark’s Model

**Definition.** Spark is a distributed engine that represents computations as plans over partitioned data sets, executed in memory where possible.

**Purpose.** It made iterative, interactive and multi-step processing fast while keeping fault tolerance.

**What it includes.** The original abstraction was the resilient distributed data set: an immutable, partitioned collection with a record of how it was derived. Lost partitions are recomputed from that lineage instead of being replicated. Higher-level interfaces followed: data frames, SQL and structured streaming, all optimized by one query planner. Libraries for machine learning and graph processing run on the same engine. Programs are written in Scala, Java, Python or SQL; the R interface is deprecated in recent releases, which also make standard SQL error behavior, called ANSI mode, the default.

**Why it is needed.** Spark became the general-purpose engine of data platforms because one model served batch, SQL, streaming and machine learning. Understanding its model explains its performance, which surprises many engineers who treat it as an ordinary library.

<a id="sec_7_1_5"></a>

### 7.1.5 Lazy Evaluation and Plans

**Definition.** Lazy evaluation means that transformations build a plan and execute only when an action requests a result.

**Purpose.** It lets the engine optimize the whole computation before running it.

**What it includes.** Transformations such as select, filter and join return new data frames without computing anything. Actions such as writing, counting or collecting trigger execution. The planner turns the logical plan into an optimized physical plan. It pushes filters to the source, prunes columns, reorders joins and chooses join strategies. Explaining a data frame shows the plan before it runs.

**Why it is needed.** Engineers who expect line-by-line execution misread errors and timings. An error in line 10 appears when line 50 writes the result. A filter written last is applied first. Reading plans is the main skill of a Spark engineer.

<a id="sec_7_1_6"></a>

### 7.1.6 Beyond Spark

**Definition.** Other distributed engines specialize in particular workloads or offer different trade-offs.

**Purpose.** They give teams alternatives where Spark is not the best fit.

**What it includes.** Distributed SQL engines that query object storage and databases interactively. Stream processors built for continuous work, described in <a href="ch08-stream-processing.md#sec-stream-processing">Chapter 8</a>. Python-native frameworks that scale data frames and machine learning across machines. Single-machine engines that handle surprisingly large data through columnar processing. Engines that run Spark’s interface on faster native code. The choice of platform belongs to the *Data Architecture Handbook*, [Chapter 12 (Data Lakes and the Hadoop Ecosystem)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch12-data-lakes-and-the-hadoop-ecosystem.md#sec-data-lakes-hadoop).

**Why it is needed.** Spark is often used for work that a SQL engine or a single machine would do faster and cheaper. Knowing the alternatives prevents a cluster from becoming the default answer to every question.

<a id="tbl-7-1"></a>



Table 7.1: Distributed engines beyond Spark

| Engine kind | Strength | Typical use | Limit |
|:---|:---|:---|:---|
| MapReduce | Simple, robust | Legacy batch jobs | Slow multi-step work |
| General distributed engine | Batch, SQL, streaming in one model | Large transformations, machine learning | Tuning effort |
| Distributed SQL engine | Interactive queries | Analysis on lake and lakehouse | Long batch jobs |
| Stream processor | Low latency, state | Continuous pipelines | Batch is secondary |
| Single-machine columnar engine | Speed, simplicity | Data up to hundreds of gigabytes | One machine |



**Example.** The retailer’s online division wrote its first recommendation jobs in MapReduce in 2016. One job chained seven MapReduce steps and ran for six hours. Rewritten in Spark, it ran in 50 minutes on the same cluster, mostly because intermediate results stayed in memory. Later, after the move to the lakehouse, the same logic ran as SQL on a distributed SQL engine in 12 minutes.

> [!WARNING]
>
> ### Common Pitfall
>
> A cluster for a gigabyte. Teams that start every job on a cluster pay start-up time and overhead for data that fits on a laptop. Measure the data first. Below a few hundred gigabytes, a single-machine engine is often faster.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide which engine runs a new batch workload.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | General distributed engine | Large data, complex logic, mixed languages | Powerful; tuning and operation |
> | Distributed SQL engine | Logic fits SQL, interactive use | Simple; less suited to long jobs |
> | Single-machine engine | Data up to a few hundred gigabytes | Fast, cheap; does not scale beyond one machine |

<a id="sec-spark-execution-model"></a>

## 7.2 The Spark Execution Model

A Spark program becomes jobs, stages and tasks running on executors. Each level explains a different kind of problem (<a href="#fig-7-2">Figure 7.2</a>).



<a id="fig-7-2"></a>

![From application to job, stages and tasks on executors](../../assets/diagrams/rendered/ch07-execution.png)

*Figure 7.2: From application to job, stages and tasks on executors*



<a id="sec_7_2_1"></a>

### 7.2.1 Driver and Executors

**Definition.** The driver is the process that plans and coordinates a Spark application, and executors are the processes that run its tasks.

**Purpose.** The split separates planning from parallel work.

**What it includes.** The driver holds the program, builds plans, schedules tasks and collects results. Executors run on worker machines, each with a number of cores and an amount of memory. Each core runs one task at a time. Executors cache data and hold shuffle files. A newer client-server mode lets thin clients send plans to a remote driver, which isolates user code from the cluster.

**Why it is needed.** Collecting a large result to the driver crashes it, because the driver is one process with limited memory. Giving executors too many cores starves each task of memory. Both are common errors with simple causes.

<a id="sec_7_2_2"></a>

### 7.2.2 Jobs, Stages and Tasks

**Definition.** A job is the work triggered by one action. A stage is a set of tasks that run without a shuffle. A task processes one partition in one stage.

**Purpose.** The hierarchy shows where time is spent and where data moves.

**What it includes.** Each action creates a job. The planner splits the job into stages at each shuffle boundary, such as a join or aggregation by key. Each stage runs one task per partition. The user interface and logs show durations per stage and per task, data read and written, shuffle sizes and spills. A stage with one slow task points to skew. A stage with large shuffle writes points to data movement.

**Why it is needed.** “The job is slow” is not a diagnosis. “Stage 7 spends 80 % of its time in one task that reads 40 gigabytes while the others read 200 megabytes” is. The hierarchy turns complaints into causes.

<a id="sec_7_2_3"></a>

### 7.2.3 Narrow and Wide Transformations

**Definition.** A narrow transformation computes each output partition from one input partition, and a wide transformation needs data from many input partitions.

**Purpose.** The distinction shows which operations require shuffles.

**What it includes.** Filters, projections and maps are narrow. They run in the same stage without moving data. Grouping, joins on non-co-partitioned data, distinct and repartitioning are wide. They require a shuffle. Chains of narrow transformations are pipelined within one stage. Reducing the number and size of wide transformations is the main lever for performance.

**Why it is needed.** Two programs with the same result can differ tenfold in runtime because one shuffles three times and the other once. Knowing which operations are wide lets engineers design for fewer shuffles.

<a id="sec_7_2_4"></a>

### 7.2.4 Memory and Spills

**Definition.** Executor memory is divided between execution, storage and overhead, and a spill writes data to disk when execution memory runs out.

**Purpose.** Understanding memory explains failures and slowdowns that look random.

**What it includes.** Execution memory holds data for shuffles, joins, sorts and aggregations. Storage memory holds cached data. Overhead memory covers the process itself and native libraries, including Python workers. When execution memory is full, data spills to disk, which slows tasks. When overhead is too small, the container is killed. Python code that runs outside the engine’s optimized paths, such as row-by-row user functions, moves data between processes and uses extra memory.

**Why it is needed.** Out-of-memory errors are often fixed by adding memory, which costs money and hides the cause. The usual causes are oversized partitions, skewed keys and collecting results to the driver. Fixing them is cheaper than buying bigger machines.

<a id="sec_7_2_5"></a>

### 7.2.5 Adaptive Query Execution

**Definition.** Adaptive query execution re-optimizes a query plan during execution using statistics from completed stages.

**Purpose.** It corrects plans that were based on wrong estimates.

**What it includes.** After a shuffle, the engine knows the real size of each partition. It can merge small partitions to reduce task overhead. It can switch a join to a broadcast join when one side turned out small. It can split skewed partitions in joins into several tasks. These features are enabled by default in recent versions of Spark. They reduce, but do not remove, the need for tuning.

**Why it is needed.** Static plans fail when estimates are wrong, which they often are after filters and joins. Adaptive execution fixes many of these cases automatically. Engineers should know what it does, so that they do not fight it with manual settings copied from older guides.

<a id="sec_7_2_6"></a>

### 7.2.6 Fault Tolerance and Speculation

**Definition.** Fault tolerance in Spark recovers from failed tasks and lost executors, and speculation starts copies of slow tasks.

**Purpose.** They let long jobs finish despite failures of individual machines.

**What it includes.** Failed tasks are retried on other executors. Lost partitions are recomputed from lineage, or read again from shuffle files where they survive. External shuffle services and decommissioning keep shuffle data when executors leave. Speculative execution runs a second copy of a task that is much slower than its peers, and uses whichever finishes first. Speculation helps with slow machines but not with skew, since the copy has the same data.

**Why it is needed.** Jobs on preemptible machines lose executors often. Without settings that preserve shuffle data, every loss triggers recomputation of earlier stages. Understanding recovery helps teams use cheap machines without long tail runtimes.

**Example.** An engineer at the retailer complained that a daily job “sometimes takes three hours instead of one”. The stage view showed that the slow days had one stage where a few tasks spilled heavily to disk. Those were days with large promotions, when one product category held many more rows. Adaptive execution was disabled in the job’s configuration, copied from an old template. Enabling it split the skewed partitions, and the job ran in about one hour every day.

> [!WARNING]
>
> ### Common Pitfall
>
> Collecting to the driver. Calling collect or converting a large data frame to a local object pulls all data into one process. It works in tests and fails in production. Write results to storage, or take an explicit sample.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how executors are sized.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Few large executors | Large joins, much cached data | Fewer shuffle connections; long garbage collection pauses |
> | Many small executors | Many independent tasks | Fine-grained scheduling; more overhead per executor |
> | Medium executors with four to five cores | General default | Balanced; adjust after observing stages |

<a id="sec-partitions-shuffles-skew"></a>

## 7.3 Partitions, Shuffles and Skew

Data is processed in partitions and moved in shuffles. Uneven partitions, called skew, are the most common cause of slow jobs (<a href="#fig-7-3">Figure 7.3</a>).



<a id="fig-7-3"></a>

![A shuffle spreads keys over partitions, and one heavy key makes one task slow](../../assets/diagrams/rendered/ch07-skew.png)

*Figure 7.3: A shuffle spreads keys over partitions, and one heavy key makes one task slow*



<a id="sec_7_3_1"></a>

### 7.3.1 Partitions

**Definition.** A partition is a slice of a data set that one task processes.

**Purpose.** Partitions are the unit of parallelism; their number and size decide how well work spreads.

**What it includes.** Input partitions come from file splits, typically around 128 megabytes each. After a shuffle, the number of partitions is set by configuration or by adaptive execution. Too few partitions leave cores idle and create large tasks that spill. Too many create overhead and tiny output files. A useful target is partitions of 100 to 200 megabytes after shuffles, adjusted by observation.

**Why it is needed.** The default number of shuffle partitions in Spark has been 200 for many years. For a small job it is too many, for a large one far too few. Engineers who never change it run most jobs at the wrong size.

<a id="sec_7_3_2"></a>

### 7.3.2 Shuffles

**Definition.** A shuffle redistributes data across partitions by key, writing it from one stage and reading it in the next.

**Purpose.** It brings together records that must be processed together, such as all rows of a key for a join.

**What it includes.** Each task of the writing stage splits its output by target partition and writes shuffle files. Each task of the reading stage fetches its blocks from all writers over the network. Shuffles cost disk, network and serialization. Their size appears in the stage view. Techniques that avoid shuffles include broadcast joins, pre-partitioned or bucketed tables, and combining aggregations so that data is reduced before it moves.

**Why it is needed.** Shuffles dominate the runtime of most heavy jobs. A job that moves two terabytes across the network will be slow on any cluster. Reducing what is shuffled, by filtering and aggregating early, often speeds jobs more than any configuration.

<a id="sec_7_3_3"></a>

### 7.3.3 Join Strategies

**Definition.** A join strategy is the method an engine uses to combine two data sets by key.

**Purpose.** Choosing the right one avoids unnecessary shuffles and memory problems.

**What it includes.** A broadcast hash join sends the small side to every executor and joins without shuffling the large side. It suits dimensions of up to a few hundred megabytes. A sort-merge join shuffles and sorts both sides by key, and suits two large sides. A shuffle hash join builds hash tables per partition. Engines choose automatically from size estimates, and hints can override them. Joining on columns with many nulls or one dominant value creates skew.

<a id="tbl-7-2"></a>



Table 7.2: Join strategies of distributed engines

| Strategy | Suits | Moves | Risk |
|:---|:---|:---|:---|
| Broadcast hash join | One small side | Small side to every executor | Driver or executor memory if side too large |
| Sort-merge join | Two large sides | Both sides shuffled and sorted | Skew on heavy keys |
| Shuffle hash join | Medium sides, unsorted | Both sides shuffled | Memory per partition |
| Bucketed join | Tables pre-partitioned on the key | Nothing at join time | Bucketing must match |



**Why it is needed.** A large fact joined to a small dimension with a sort-merge join shuffles the whole fact for nothing. A broadcast that turns out larger than expected crashes executors. Checking the chosen strategy in the plan prevents both.

<a id="sec_7_3_4"></a>

### 7.3.4 Data Skew

**Definition.** Data skew is an uneven distribution of data across keys, which makes some partitions far larger than others.

**Purpose.** Recognizing skew explains why a job waits for one task while the cluster is idle.

**What it includes.** Typical heavy keys are a default value such as “unknown”, nulls, a dominant customer or store, and popular products. Skew shows in the stage view as a few tasks with much larger input and duration. Remedies include filtering or handling heavy keys separately, broadcasting the other side, letting adaptive execution split skewed join partitions and salting. Aggregations suffer less, because partial aggregation reduces data before the shuffle.

**Why it is needed.** A cluster of a hundred machines finishes a skewed stage only as fast as its slowest task. Doubling the cluster does nothing for that task. Skew is the reason why adding hardware so often fails to speed up a job.

<a id="sec_7_3_5"></a>

### 7.3.5 Salting

**Definition.** Salting spreads a heavy key over several partitions by adding a random or computed suffix, and replicates the matching rows of the other side.

**Purpose.** It breaks one oversized task into several normal ones.

**What it includes.** For a join, heavy rows of the large side get a salt value added to their key. The value runs from zero to n minus one. The small side’s matching rows are replicated n times, once for each salt value. The join then spreads the heavy key over n partitions. Salting only heavy keys keeps replication small. For aggregations, a two-step aggregation by salted key and then by original key achieves the same. Some work needs whole groups, such as all lines of a receipt. There, the salt comes from a hash of the group’s key instead of a random value.

``` python
# Before: lines.groupBy("store_id").applyInPandas(...), because the pair builder
# needs whole receipts. The online "store" became one huge group and one task.
# After: a salt from a hash of the receipt splits the heavy store into groups;
# since the salt depends only on the receipt, every receipt stays in one group.
from pyspark.sql import functions as F

salted = lines.withColumn("salt",
    F.when(F.col("store_id") == "ONLINE", F.pmod(F.hash("receipt_id"), F.lit(SALTS)))
     .otherwise(F.lit(0)))
partial = (salted.groupBy("store_id", "salt")
                 .applyInPandas(build_pair_counts, schema=PAIR_COUNT_SCHEMA))
counts = (partial.groupBy("store_id", "product_a", "product_b")   # recombine salts
                 .agg(F.sum("n").alias("n")))
```

**Why it is needed.** Salting is a manual technique with a cost in complexity. Adaptive execution handles many skewed joins today. Salting remains useful where automatic handling does not apply, such as some aggregations and window functions, and for keys whose weight is known in advance.

<a id="sec_7_3_6"></a>

### 7.3.6 Partitioning Output for Readers

**Definition.** Partitioning output means organizing written data into folders or table partitions by the values of chosen columns.

**Purpose.** It lets later readers skip data and keeps files at sensible sizes.

**What it includes.** Partition by columns that readers filter on and that have moderate cardinality, such as date. Avoid partitioning by high-cardinality columns, which produces many tiny files. Control the number of files per partition by repartitioning before writing. Open table formats, described in <a href="ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">Chapter 10</a>, offer hidden partitioning and clustering that reduce the need for manual design.

**Why it is needed.** A job that writes 200 files of one megabyte into each of 1,000 date partitions creates 200,000 files every run. Readers then spend minutes listing and opening them. Output layout is part of the job’s design, not an afterthought.

**Example.** The retailer’s returns analysis joined returns to orders by order identifier. About 3 % of returns had no order identifier because they were made in stores without a receipt. All of them carried an empty key. One task received all empty keys and ran for 70 minutes while the others took two. The team filtered empty keys out of the join and handled them in a separate step. The stage took four minutes.

> [!WARNING]
>
> ### Common Pitfall
>
> Joining on nulls and defaults. Rows with placeholder keys, or with null keys in outer joins, all hash to the same partition. They make one task huge and usually produce no matches anyway. Filter them before the join, and handle them separately if they matter.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to handle a skewed join.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Let adaptive execution split skewed partitions | Recent engine, skew in sort-merge joins | No code change; limited to supported cases |
> | Broadcast the smaller side | Smaller side fits in memory | Removes shuffle of large side; memory risk |
> | Salt heavy keys explicitly | Known heavy keys, automatic handling insufficient | Reliable; more code and replication |

*Developed as a case:* [Nothing failed, everything was late](https://cesarcastrocuba.github.io/docforge-data-engineering/site/night-batch/index.html).

<a id="sec-tuning-and-cost"></a>

## 7.4 Tuning and Cost

Tuning makes jobs faster, and cost control makes them cheaper. They overlap but are not the same (<a href="#fig-7-4">Figure 7.4</a>).



<a id="fig-7-4"></a>

![A tuning loop: measure, find the bottleneck, change one thing, measure again](../../assets/diagrams/rendered/ch07-tuning.png)

*Figure 7.4: A tuning loop: measure, find the bottleneck, change one thing, measure again*



<a id="sec_7_4_1"></a>

### 7.4.1 A Method for Tuning

**Definition.** A tuning method is a repeatable process for finding and removing the main bottleneck of a job.

**Purpose.** It replaces trial and error with evidence.

**What it includes.** Measure the job: duration per stage, bytes read, shuffled and spilled, task time distribution. Find the stage that dominates. Identify its bottleneck: input scan, shuffle size, skew, memory or user code. Change one thing. Measure again, including cost. Record the change and its effect. Stop when the job meets its target, not when it is as fast as possible.

**Why it is needed.** Engineers often change ten settings at once, copied from a blog. The job gets faster or slower, and nobody knows why. A method with one change at a time builds knowledge that the team keeps.

<a id="sec_7_4_2"></a>

### 7.4.2 Reading Less

**Definition.** Reading less means reducing the data a job scans through pruning, pushdown and selective columns.

**Purpose.** It is usually the cheapest and largest speed-up available.

**What it includes.** Partition pruning, which skips folders or table partitions that the filter excludes. Predicate pushdown into file statistics, as <a href="ch02-data-formats-serialization.md#sec-data-formats-serialization">Chapter 2</a> explains. Selecting only needed columns from columnar files. Filtering early in the plan. Incremental processing of only new data, as <a href="ch06-transformation-and-elt.md#sec-transformation-and-elt">Chapter 6</a> describes. The plan shows which filters were pushed down and which partitions were read.

**Why it is needed.** A job that reads a year to compute a day is common and avoidable. Every byte not read is a byte that need not be decompressed, shuffled or paid for.

<a id="sec_7_4_3"></a>

### 7.4.3 Caching and Reuse

**Definition.** Caching keeps an intermediate data set in memory or on local disk for reuse by later actions.

**Purpose.** It avoids recomputing data that several steps need.

**What it includes.** Cache a data set that is used several times and is expensive to compute. Release it when no longer needed. Do not cache data used once, because caching itself costs memory and time. For reuse across jobs, write intermediate results to storage in a columnar format instead.

**Why it is needed.** Caching everything fills memory and causes spills. Caching nothing recomputes the same join five times. Caching is a targeted tool, not a habit.

<a id="sec_7_4_4"></a>

### 7.4.4 User Code and Built-In Functions

**Definition.** User code in a distributed engine is custom logic run inside tasks, and built-in functions are operations the engine implements and optimizes itself.

**Purpose.** Preferring built-in functions keeps work inside the optimized engine.

**What it includes.** Row-by-row user functions in Python move data between the engine and Python processes and are opaque to the planner. Vectorized user functions process batches through columnar memory and are much faster. Built-in functions are the fastest of all and are visible to the optimizer. Many operations people write as user functions exist as built-ins.

**Why it is needed.** A single row-by-row Python function can make a job ten times slower. Replacing it with built-in expressions or a vectorized function is often a ten-minute change with a large effect.

<a id="sec_7_4_5"></a>

### 7.4.5 Cluster Sizing and Autoscaling

**Definition.** Cluster sizing chooses the number and type of machines for a workload, and autoscaling adjusts them with demand.

**Purpose.** It balances runtime against cost.

**What it includes.** Machine types that fit the workload: memory-heavy for joins and caching, compute-heavy for parsing. Autoscaling that adds executors when tasks wait and removes them when idle. Job clusters that exist only for one job, rather than long-running shared clusters. Preemptible or spot machines for fault-tolerant batch work, with on-demand machines for the driver. Limits on maximum size to cap costs.

**Why it is needed.** Long-running clusters sized for the peak are idle most of the day. Job clusters with autoscaling pay for what each job uses. The *Data Architecture Handbook*, [Chapter 19 (Performance, Scale and Cost)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch19-performance-scale-cost.md#sec-performance-scale-cost), reports that idle clusters were among the largest items in the retailer’s analytics bill.

<a id="sec_7_4_6"></a>

### 7.4.6 Cost per Job

**Definition.** Cost per job attributes compute and storage costs to individual jobs and their owners.

**Purpose.** It makes cost visible to the people who can reduce it.

**What it includes.** Tags on clusters and jobs with owner, domain and data product. Reports of cost per job and per run, with trends. Alerts on jobs whose cost grows faster than their data. Targets for expensive jobs. <a href="ch19-dataops-delivery-observability-and-cost.md#sec-dataops-delivery-observability-cost">Chapter 19</a> extends this to all pipelines.

<a id="tbl-7-3"></a>



Table 7.3: Levers for the cost per job

| Lever | Typical effect | Effort | Note |
|:---|:---|:---|:---|
| Reading less (pruning, columns) | Large | Low | First to try |
| Removing skew | Large for affected jobs | Medium | Check stage view |
| Built-in instead of user functions | Large for affected jobs | Low | Look for row-by-row code |
| Right-sizing shuffle partitions | Medium | Low | Adaptive execution helps |
| Job clusters, autoscaling, spot | Medium to large on cost | Medium | Mostly cost, not speed |
| Caching | Small to medium | Low | Only for reused data |



**Why it is needed.** When nobody sees the cost of a job, nobody optimizes it. The most expensive jobs are often old, forgotten and simple to fix once someone looks.

**Example.** The retailer’s data platform team tagged every job with an owner for the first time. The ten most expensive jobs accounted for 31 % of Spark compute. Four of them read full history every night to produce daily results. Changing them to read only recent partitions cut their cost by 85 %. One expensive job had no consumer at all and was switched off.

> [!WARNING]
>
> ### Common Pitfall
>
> Tuning without a target. Tuning can go on forever. Each job needs a target for runtime and cost from its consumers. When the job meets it, stop, and spend the effort on the next job.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how batch compute is provisioned.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Shared long-running clusters | Interactive use, many small jobs | Fast start; idle cost, noisy neighbors |
> | Job clusters per run | Scheduled batch jobs | Pay per use, isolation; start-up time |
> | Serverless compute of a platform | Variable workloads, small team | No sizing; less control, provider pricing |

<a id="sec-hadoop-workloads-today"></a>

## 7.5 Hadoop Workloads Today

Many organizations still run Hadoop clusters. Most are moving their workloads to object storage, open tables and managed engines (<a href="#fig-7-5">Figure 7.5</a>).



<a id="fig-7-5"></a>

![Hadoop components and where their workloads move](../../assets/diagrams/rendered/ch07-hadoop.png)

*Figure 7.5: Hadoop components and where their workloads move*



<a id="sec_7_5_1"></a>

### 7.5.1 What Remains of Hadoop

**Definition.** Hadoop workloads are the storage, tables, jobs and tools that run on Hadoop clusters. They range from HDFS and YARN to Hive, HBase and older job languages.

**Purpose.** Inventorying them is the first step towards keeping, moving or retiring them.

**What it includes.** HDFS directories with data and their owners. Hive metastore tables with schemas and partitions. Jobs written in MapReduce, Pig, Hive queries or Spark. Workflow schedulers that chain them. NoSQL tables on HBase. Security with Kerberos and access policies. Many clusters also hold data that nobody has read for years. The retailer’s online division cluster held about 370 terabytes, of which roughly 40 % had not been read in 18 months.

**Why it is needed.** Hadoop clusters age. Hardware reaches end of life, distributions change their terms and skills grow scarce. A migration without an inventory moves everything, including data nobody needs, at full cost.

<a id="sec_7_5_2"></a>

### 7.5.2 Mapping Components to Modern Equivalents

**Definition.** Mapping components means identifying for each Hadoop component the target that will take over its role.

**Purpose.** It turns a migration into a list of concrete moves.

**What it includes.** HDFS maps to object storage. Hive tables map to open table formats with a catalog, as <a href="ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">Chapter 10</a> describes. Hive queries map to a distributed SQL engine or Spark SQL. MapReduce and Pig jobs are rewritten in Spark or SQL. Workflow schedulers map to an orchestrator, as <a href="ch09-orchestration-and-workflows.md#sec-orchestration-and-workflows">Chapter 9</a> explains. HBase maps to a managed wide-column or key-value store chosen in the *Data Architecture Handbook*, <a href="ch06-transformation-and-elt.md#sec-transformation-and-elt">Chapter 6</a> (Key-Value, Document and Wide-Column Stores). Kerberos and policies map to the platform’s identity and access controls.

<a id="tbl-7-4"></a>



Table 7.4: Hadoop components and their modern equivalents

| Hadoop component | Role | Common target | Migration note |
|:---|:---|:---|:---|
| HDFS | Distributed storage | Object storage | Rewrite small files, check permissions |
| Hive metastore and tables | Table metadata | Open table formats with a catalog | Convert or rewrite data files |
| Hive queries | Batch SQL | Distributed SQL engine or Spark SQL | Dialect differences, user functions |
| MapReduce, Pig | Batch jobs | Spark or SQL | Rewrite; often simplifies logic |
| Workflow scheduler | Job chains | Orchestrator | Make dependencies explicit |
| HBase | Wide-column store | Managed wide-column or key-value store | Key design review |



**Why it is needed.** A component-by-component map reveals where effort lies. Data copying is mechanical. Rewriting jobs and translating security models take the time.

<a id="tbl-7-5"></a>



Table 7.5: Market examples of Spark and Hadoop engines and services (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Open-source engines run in house | <span data-product="apache-hadoop">Apache Hadoop</span>, <span data-product="apache-spark">Apache Spark</span> (on Kubernetes or standalone) | Full control; the team operates clusters and upgrades |
| Managed Spark and Hadoop services of cloud providers | <span data-product="amazon-emr">Amazon EMR</span>, <span data-product="azure-hdinsight">Azure HDInsight</span>, <span data-product="google-cloud-dataproc">Google Cloud Managed Service for Apache Spark</span> | Clusters provisioned on demand; integrated with the provider’s storage and identities |
| Data platforms with Spark at their core | <span data-product="cloudera-data-platform">Cloudera Data Platform</span>, <span data-product="databricks">Databricks</span>, <span data-product="microsoft-fabric">Microsoft Fabric</span> | Workspaces, catalogs and governance around the engine; in cloud, on premises or both |



Examples, not recommendations; check the provider’s current documentation.

<a id="sec_7_5_3"></a>

### 7.5.3 Moving Data off HDFS

**Definition.** Moving data off HDFS copies files from the cluster to object storage and converts them where needed.

**Purpose.** It frees the data from the cluster so that the cluster can be retired.

**What it includes.** Bulk copy tools that run in parallel on the cluster. Verification by file counts, sizes and checksums. Conversion of row formats and small files into columnar files of good size. Registration in the new catalog. Ordering by priority: data in active use first, archives later, and data nobody reads reviewed for deletion before copying.

**Why it is needed.** Copying a petabyte takes weeks over a network link. Copying the 40 % that nobody reads wastes most of that time. Reviewing usage first can shorten the move dramatically.

<a id="sec_7_5_4"></a>

### 7.5.4 Rewriting Jobs

**Definition.** Rewriting jobs translates Hadoop-era jobs into the languages and engines of the target platform.

**Purpose.** It moves logic while removing its accidental complexity.

**What it includes.** Read each job’s purpose and outputs before its code. Check whether outputs are still used. Rewrite in SQL where possible, in Spark otherwise. Compare outputs between old and new jobs on the same input, as <a href="ch06-transformation-and-elt.md#sec-transformation-and-elt">Chapter 6</a> describes for regression tests. Many jobs chain steps that a modern engine expresses in one query.

**Why it is needed.** A literal translation preserves workarounds for limits that no longer exist. A rewrite from purpose often produces shorter, faster code. It needs output comparison to prove equivalence.

<a id="sec_7_5_5"></a>

### 7.5.5 Running Hadoop and the Lakehouse in Parallel

**Definition.** Parallel running keeps old and new platforms active until consumers have moved and outputs agree.

**Purpose.** It reduces the risk of a migration.

**What it includes.** Both platforms receive the same inputs. Outputs are compared daily. Consumers move one by one, with a date for each. The old platform becomes read-only, then is switched off. Parallel running has a planned end, because two platforms cost twice as much and create confusion about which is right.

**Why it is needed.** Migrations without parallel running surprise consumers. Migrations with endless parallel running never finish. A schedule with comparison criteria and a switch-off date avoids both.

<a id="sec_7_5_6"></a>

### 7.5.6 Retiring the Cluster

**Definition.** Retiring a cluster is the final shutdown of its services, the deletion of its data and the disposal of its hardware.

**Purpose.** It realizes the savings of a migration and removes old risks.

**What it includes.** Confirm that no jobs run and no users connect, using logs over several weeks. Archive what retention requires. Delete the rest according to policy, with evidence. Wipe disks before disposal, following the sanitization rules that the *Security Architecture Handbook* describes ([Section 16.4](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch16-privacy-engineering-architecture.md#sec-retention-deletion)). Update the inventory and catalog.

**Why it is needed.** Clusters “turned off” but not retired keep data on disks in a data center. Some are turned back on years later by someone who needed one old table. Retirement with evidence closes the chapter.

**Example.** The *Data Architecture Handbook*, [Chapter 12 (Data Lakes and the Hadoop Ecosystem)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch12-data-lakes-and-the-hadoop-ecosystem.md#sec-data-lakes-hadoop), describes the retirement of the retailer’s Hadoop cluster from the architecture side: of 370 terabytes, about 150 moved to the lakehouse, 70 were archived and the rest deleted. On the engineering side, 412 jobs were found. Usage logs showed that 252 had no consumer. Of the remaining 160, 109 became SQL models and 51 became Spark jobs. The job count fell by 61 %, and total runtime by about 70 %.

> [!WARNING]
>
> ### Common Pitfall
>
> Migrating jobs before asking who uses them. Teams translate every job and only then discover that a third of the outputs are never read. Check consumers first. A job with no consumer is not migrated. It is retired.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how Hadoop jobs are moved.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Lift and shift to managed Hadoop or Spark | Deadline short, jobs complex | Fast; keeps old design and costs |
> | Rewrite from purpose into SQL and Spark | Time available, many unused jobs | Smaller, faster platform; more effort |
> | Retire and rebuild only what consumers need | Consumers known and few | Cleanest; requires strong consumer analysis |

*Developed as a case:* [Nothing failed, everything was late](https://cesarcastrocuba.github.io/docforge-data-engineering/site/night-batch/index.html).

<a id="sec-a-job-that-took-nine-hours"></a>

## 7.6 Worked Example — A Job that Took Nine Hours

**Context and constraints.** Every night, the retailer computed basket affinity: which products are bought together, per store, over the last 13 weeks. The results fed product recommendations in the app and store planning. The job read about 300 million sales lines from all channels. A pair builder, run on each group, paired products bought on the same receipt and counted the pairs. It needed whole receipts, so the code grouped the lines by store. It ran on a job cluster of 40 machines and took about nine hours. It often finished after the 07:00 deadline, and the app then showed yesterday’s recommendations. Its compute cost was about 140,000 euros a year.

**Alternatives considered.** The team had three ideas.

<a id="tbl-7-6"></a>



Table 7.6: Options considered for the nine-hour job

| Option | Advantage | Reason for the decision |
|:---|:---|:---|
| Double the cluster to 80 machines | No code change | Rejected: a test run took eight hours, the slow stage did not improve |
| Run weekly instead of nightly | Simple | Rejected: planning accepted it, the app did not |
| Diagnose the slow stage and fix its cause | Lasting | Chosen |



**Outcome.** The stage view showed one stage taking seven of the nine hours, and within it one task. The online channel was represented as a single “store” in the sales data. Online receipts were far larger, and the online store had about 28 % of all lines. Partitioning by store put almost all online data into one partition. The team salted the online store with a hash of the receipt number, so each receipt stayed whole in one partition.

<a id="tbl-7-7"></a>



Table 7.7: Changes to the job and their effect on runtime

| Change | Effect on runtime |
|:---|:---|
| Filter lines to products sold at least 20 times in the period | 9 h to 6 h 40 min |
| Salt the online store’s rows over 64 partitions by receipt hash | 6 h 40 min to 1 h 30 min |
| Broadcast the small product filter table | 1 h 30 min to 1 h 10 min |
| Enable adaptive execution, remove copied settings | 1 h 10 min to 50 min |





<a id="fig-7-6"></a>

![The basket job’s one huge task, the four changes that took it to 50 minutes and the reset that brought it back (dashed arrows: the failure path)](../../assets/diagrams/rendered/ch07-retailer-nine-hours.png)

*Figure 7.6: The basket job’s one huge task, the four changes that took it to 50 minutes and the reset that brought it back (dashed arrows: the failure path)*



**Costs and measures.** The diagnosis and changes took about eight engineer-days. Runtime fell from about nine hours to 50 minutes on a cluster of 20 machines. Annual compute cost for the job fell to about 7,000 euros. The app had fresh recommendations every morning from the first week (<a href="#fig-7-6">Figure 7.6</a>).

**Failure scenario.** Five months later, the job was back at seven hours. Nothing in its code had changed. A platform engineer had upgraded the shared job template to a newer engine version. The template included a default configuration file, and the upgrade had replaced the job’s custom configuration with the template’s. Adaptive execution was still on, but the salt count was read from configuration, and the new file did not have it. The code used a default of one, which meant no salting at all.

Adaptive execution could not save the job, because the stage grouped whole stores for a function over each group, a case it does not split. For four nights, recommendations were late. Nobody alerted, because the job did not fail. It only finished late, and the app silently kept the old data.

The team took three steps. The salt count moved from configuration into code. A test runs the job on a sample containing a heavy key and checks the maximum task input. The job got a runtime alert at twice its median. The product team’s dashboard now shows the age of the app’s recommendations. The platform team changed its template upgrades so that they merge settings instead of replacing them, and announce every change of defaults.

> [!NOTE]
>
> ### Review Checklist — Distributed Processing with Spark and Hadoop
>
> - □ Jobs are diagnosed from stage and task metrics, not from total runtime.
> - □ Heavy keys, nulls and defaults are found before they reach a join.
> - □ Join strategies are checked in the plan for every large job.
> - □ Shuffle partition sizes are tuned or left to adaptive execution.
> - □ Row-by-row user functions are replaced by built-in or vectorized ones.
> - □ Jobs read only the partitions and columns they need.
> - □ Batch jobs run on job clusters with autoscaling and size limits.
> - □ Every job has an owner tag, a cost report and a runtime alert.
> - □ Hadoop workloads are inventoried with their consumers before migration.
> - □ Settings that protect performance live in code with tests.

*Developed as a case:* [Nothing failed, everything was late](https://cesarcastrocuba.github.io/docforge-data-engineering/site/night-batch/index.html).

<a id="sec_7_7"></a>

## 7.7 Chapter Review

<a id="sec_7_7_1"></a>

### 7.7.1 Key Takeaways

- Distributed jobs are slow because of shuffles, skew or plans that do too much.
- Read plans and stage metrics before changing settings.
- More machines do not help a skewed stage.
- Reading less is the cheapest speed-up.
- Built-in functions beat user code.
- Hadoop migrations start with consumers, not with copying.
- Protect performance fixes with tests and alerts, or they will be undone.

<a id="sec_7_7_2"></a>

### 7.7.2 Review Questions

1.  Why did MapReduce’s design make multi-step jobs slow (<a href="#sec-mapreduce-to-spark">Section 7.1</a>)?
2.  How do stages relate to shuffles (<a href="#sec-spark-execution-model">Section 7.2</a>)?
3.  Why does doubling a cluster not speed up a skewed stage (<a href="#sec-partitions-shuffles-skew">Section 7.3</a>)?
4.  Which tuning levers usually give the largest effect for the least effort (<a href="#sec-tuning-and-cost">Section 7.4</a>)?
5.  Why did the basket job become slow again, and what prevents it now (<a href="#sec-a-job-that-took-nine-hours">Section 7.6</a>)?

<a id="sec_7_8"></a>

## 7.8 Further Reading

<!-- library:further-reading ch07 -->

- Dean, J. and Ghemawat, S. “MapReduce: Simplified Data Processing on Large Clusters”. *OSDI*, 2004.
- Shvachko, K. et al. “The Hadoop Distributed File System”. *IEEE MSST*, 2010.
- Vavilapalli, V. K. et al. “Apache Hadoop YARN: Yet Another Resource Negotiator”. *SoCC*, 2013.
- Zaharia, M. et al. “Resilient Distributed Datasets: A Fault-Tolerant Abstraction for In-Memory Cluster Computing”. *NSDI*, 2012.
- Armbrust, M. et al. “Spark SQL: Relational Data Processing in Spark”. *Proceedings of ACM SIGMOD*,
  2015. 
- Chambers, B. and Zaharia, M. *Spark: The Definitive Guide*. O’Reilly Media, 2018.
- Damji, J. S. et al. *Learning Spark*, 2nd ed. O’Reilly Media, 2020.
- Karau, H. and Warren, R. *High Performance Spark*. O’Reilly Media, 2017.
- White, T. *Hadoop: The Definitive Guide*, 4th ed. O’Reilly, 2015.
- Apache Software Foundation. *Apache Spark Documentation: Performance Tuning and Adaptive Query Execution*. spark.apache.org.
- Apache Software Foundation. *Apache Hadoop Documentation*. hadoop.apache.org.
- Amazon Web Services. *Amazon EMR Management Guide*. docs.aws.amazon.com.
- Microsoft. *Azure HDInsight Documentation*. learn.microsoft.com.
- Google Cloud. *Dataproc Documentation*. cloud.google.com.
- Cloudera. *Cloudera Data Platform Documentation*. docs.cloudera.com.
- Databricks. *Databricks Documentation*. docs.databricks.com.
- Microsoft. *Apache Spark in Microsoft Fabric*. learn.microsoft.com.

<!-- /library -->

---

← [6. Transformation and ELT](ch06-transformation-and-elt.md) · [Contents](../../README.md) · [8. Stream Processing](ch08-stream-processing.md) →
