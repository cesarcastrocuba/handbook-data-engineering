← [1. Data Engineering Foundations](ch01-data-engineering-foundations.md) · [Contents](../../README.md) · [3. Working with Databases from Code](ch03-working-with-databases-from-code.md) →

<a id="sec-data-formats-serialization"></a>

# 2. Data Formats and Serialization

A file format looks like a detail until the bill arrives. The same year of sales can occupy six hundred gigabytes or forty. A query can read every byte of it or one percent. A message can carry its meaning with it or depend on a schema that someone deleted last week. Formats decide what can be read later, by whom and at what cost. They are among the few data engineering choices that outlive the code that made them, because data written today is read for years. This chapter compares row and columnar layouts and explains Parquet and ORC from the inside. It sets Avro, Protocol Buffers and JSON side by side and shows how compression and encoding work. It ends with schemas and registries, which keep producers and consumers in agreement. The closing example shrinks the retailer’s sales files and finds a decimal that had quietly lost a cent.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - You choose a format for a new data set, an event stream or an interface.
> - Queries scan far more data than they return.
> - Storage costs grow faster than the data that is actually used.
> - Consumers break when a producer adds or renames a field.
> - A team still exchanges large volumes as comma-separated text.

> [!TIP]
>
> ### Key Takeaway
>
> Choose the format by how data will be read, not by how it was written. Columnar files serve analysis, row formats serve records in motion, and every format needs a schema that someone owns.

<a id="sec-row-columnar-formats"></a>

## 2.1 Row and Columnar Formats

Data can be laid out record by record or column by column. The choice decides which questions are cheap (<a href="#fig-2-1">Figure 2.1</a>).



<a id="fig-2-1"></a>

![The same table stored by rows and by columns, with the retailer’s example](../../assets/diagrams/rendered/ch02-layouts.png)

*Figure 2.1: The same table stored by rows and by columns, with the retailer’s example*



<a id="sec_2_1_1"></a>

### 2.1.1 Row-Oriented Layout

**Definition.** A row-oriented layout stores all values of one record next to each other.

**Purpose.** It makes writing a record and reading a whole record fast.

**What it includes.** Comma-separated files, JSON Lines, Avro container files and the pages of most operational databases. Appending a record is one write. Fetching a customer by key reads one place. The cost appears in analysis. A query that sums one amount column over a billion rows must still read every other column of every row. Row layouts also compress less well, because neighboring values have different types and meanings. A string sits next to a date, which sits next to a number.

**Why it is needed.** Operational systems need row layouts, and so do messages that carry one event at a time. Teams go wrong when they keep the operational layout for analysis. The data set grows, queries slow down and storage costs rise, while the columns that are actually read form a small fraction.

<a id="sec_2_1_2"></a>

### 2.1.2 Column-Oriented Layout

**Definition.** A column-oriented layout stores the values of each column next to each other.

**Purpose.** It lets analytical queries read only the columns they need and compress them well.

**What it includes.** Files such as Parquet and ORC, analytical databases and in-memory formats such as Apache Arrow. A query that sums amounts reads only the amount column. Values of the same type sit together, so they compress well and can be processed in batches by modern processors. Statistics per block of values let engines skip blocks that cannot match a filter. Writing single records is slow, because each record touches every column. Columnar files are therefore written in larger batches.

**Why it is needed.** Analytical workloads read few columns over many rows. A sales table may have 60 columns while a typical query uses six. Reading a tenth of the data is a tenfold saving in input. The saving in time is often larger, because compressed columns also travel faster over the network.

<a id="sec_2_1_3"></a>

### 2.1.3 Hybrid Layouts

**Definition.** A hybrid layout groups rows into blocks and stores each block by column.

**Purpose.** It combines the scan efficiency of columns with the ability to process data in independent pieces.

**What it includes.** Parquet row groups and ORC stripes are such blocks. Each block holds a few hundred thousand to millions of rows, stored column by column inside. Engines distribute blocks across workers, and each worker reads only the columns it needs from its blocks. Some databases use a similar design with row groups in memory. The block size is a tuning parameter: large blocks compress better, and small ones parallelize better.

**Why it is needed.** Pure columnar storage of a whole data set would make parallel processing hard. Pure row storage would waste input. The hybrid is why columnar files work in distributed engines.

<a id="sec_2_1_4"></a>

### 2.1.4 In-Memory Columnar Data

**Definition.** In-memory columnar data is a standard layout of columns in memory that several programs can share without conversion.

**Purpose.** It removes the cost of converting data between libraries, languages and processes.

**What it includes.** Apache Arrow defines such a layout, with buffers for values, validity and offsets. Libraries in many languages read and write it. Engines exchange Arrow batches through files, inter-process communication and network protocols. Without a shared layout, data moving from a database driver to a data frame library to a machine learning library is converted at each step. Arrow lets the same memory be passed along.

**Why it is needed.** Conversion between libraries can take more time than the computation itself. Data engineers notice it when a query returns in one second and the result takes thirty to load into a data frame. A shared layout makes that cost disappear.

<a id="sec_2_1_5"></a>

### 2.1.5 Choosing a Layout

**Definition.** Choosing a layout means matching the physical arrangement of data to its main access pattern.

**Purpose.** It avoids paying for flexibility that no reader uses.

**What it includes.** The questions are simple. Is data read record by record or column by column? Is it written once and read many times, or updated often? Does it travel as messages or rest as files? The usual answer for a data platform is row formats in motion, columnar formats at rest and Arrow in memory.

<a id="tbl-2-1"></a>



Table 2.1: Layouts and formats by need

| Need | Layout | Typical formats | Note |
|:---|:---|:---|:---|
| Events in motion | Row | Avro, Protocol Buffers, JSON | One record per message |
| Raw landing of files | As received | CSV, JSON, XML, vendor formats | Keep unchanged |
| Analytical storage | Columnar in blocks | Parquet, ORC | Under open table formats |
| Exchange between libraries | In-memory columnar | Arrow | No conversion |
| Small configuration and reference | Text | JSON, YAML, CSV | Readable by people |



**Why it is needed.** A single format for everything forces one access pattern to subsidize the others. Two or three formats, each where it fits, are simpler in practice than one that fits badly everywhere.

**Example.** The retailer’s finance team queried order lines through files written as JSON Lines, one file per hour. A monthly margin query read 410 gigabytes and ran for 47 minutes. The team rewrote the same data as Parquet with the same partitions. The query read 22 gigabytes, because it touched 7 of 58 columns and skipped blocks by date. It ran in four minutes. The JSON files were kept in the raw zone for 90 days and then deleted.

> [!WARNING]
>
> ### Common Pitfall
>
> Converting too early. Some teams convert files to a columnar format during ingestion and discard the original. When a parsing bug appears, the original is gone. Keep raw data as received, then write columnar copies for use.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the layout for a new analytical data set.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Columnar files under an open table format | Shared analysis by several engines | Fast scans, open; needs maintenance |
> | Tables inside one analytical database | One engine, high concurrency | Simple to operate; tied to that engine |
> | Row-oriented files | Small data, record access | Simple; slow and costly at scale |

<a id="sec-parquet-orc"></a>

## 2.2 Parquet and ORC

Parquet and ORC are the two common columnar file formats. Understanding their inside explains most tuning advice (<a href="#fig-2-2">Figure 2.2</a>).



<a id="fig-2-2"></a>

![Inside a Parquet file: row groups, column chunks, pages and the footer](../../assets/diagrams/rendered/ch02-parquet.png)

*Figure 2.2: Inside a Parquet file: row groups, column chunks, pages and the footer*



<a id="sec_2_2_1"></a>

### 2.2.1 Parquet’s Structure

**Definition.** Parquet is an open columnar file format that stores data in row groups, column chunks and pages, with metadata in a footer.

**Purpose.** Its structure lets readers fetch only needed columns and skip blocks that cannot match.

**What it includes.** A file contains one or more row groups. Each row group holds one column chunk per column. Each chunk is divided into pages, the unit of encoding and compression. The footer holds the schema, the location of every chunk and statistics such as minimum, maximum and null count. A reader first reads the footer and then only the chunks it needs. Optional page indexes and Bloom filters allow finer skipping. Nested data, such as lists and structs, is stored using repetition and definition levels, a technique first described for Google’s Dremel system.

**Why it is needed.** Every tuning rule for Parquet follows from this structure. Sort by a filtered column, and statistics become selective. Make row groups too small, and the footer and seek overhead dominate. Make files tiny, and the engine spends its time opening files.

<a id="sec_2_2_2"></a>

### 2.2.2 ORC’s Structure

**Definition.** ORC is an open columnar file format that stores data in stripes with lightweight indexes and a footer.

**Purpose.** It serves the same purpose as Parquet and grew up with the Hive ecosystem.

**What it includes.** A file holds stripes, each with index data, row data and a stripe footer. Indexes record statistics for groups of rows within each stripe, by default every 10,000 rows. A file footer lists stripes and column statistics. ORC supports Bloom filters per column and has strong type support, including decimals and timestamps. It has long been used for transactional tables in Hive.

**Why it is needed.** Teams inheriting Hadoop platforms often find ORC. It performs comparably to Parquet. The main reason to prefer one is support across the engines the team uses, not raw speed.

<a id="tbl-2-2"></a>



Table 2.2: Parquet and ORC compared

| Aspect | Parquet | ORC |
|:---|:---|:---|
| Block unit | Row group | Stripe |
| Skipping | Statistics, page index, Bloom filters | Row-group indexes, Bloom filters |
| Nested data | Repetition and definition levels | Struct, list and map types |
| Origin | Twitter and Cloudera, 2013 | Hortonworks and Facebook for Hive, 2013 |
| Typical use today | Most lakehouse tables and engines | Hive heritage, some engines |



<a id="sec_2_2_3"></a>

### 2.2.3 Statistics and Predicate Pushdown

**Definition.** Predicate pushdown is the use of file and block statistics to skip data that cannot satisfy a query’s filter.

**Purpose.** It turns a filter on a large table into a read of a few blocks.

**What it includes.** A query filters on sale date between two values. The engine reads the minimum and maximum date of each row group from the footer. Row groups outside the range are skipped. Pushdown works well when values are clustered, for example when data is sorted or partitioned by the filtered column. It works badly when every block contains every value, as with random identifiers. Bloom filters help for equality filters on such columns.

**Why it is needed.** Many teams believe their files are fast because they are columnar. Without clustering, the statistics of every block cover the whole range, and every block is read. Sorting by the most common filter column is often the cheapest optimization available.

<a id="sec_2_2_4"></a>

### 2.2.4 File and Row Group Sizes

**Definition.** File and row group sizes are the physical dimensions of columnar data.

**Purpose.** They balance parallelism, compression and the overhead of opening files.

**What it includes.** Common guidance is files of a few hundred megabytes up to about one gigabyte. Row groups range from 64 megabytes to 1 gigabyte, depending on engine and memory. Streaming ingestion and frequent small writes create many tiny files, sometimes thousands of a few kilobytes. Each file costs a request to object storage and a footer read. Compaction, described in <a href="ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">Chapter 10</a>, rewrites small files into large ones. Writers can also buffer data to reach a target size.

``` python
# Write a day of sales as Parquet: sorted for skipping, sized row groups,
# explicit codec and statistics instead of engine defaults.
import pyarrow.compute as pc
import pyarrow.parquet as pq

def write_day(table, path):
    order = pc.sort_indices(table, sort_keys=[("store_id", "ascending"),
                                              ("product_id", "ascending")])
    pq.write_table(table.take(order), path,
                   compression="zstd", compression_level=3,
                   row_group_size=4_000_000,      # rows; check written size, aim 64 MB-1 GB
                   write_statistics=True)
```

**Why it is needed.** The small-files problem is the most common performance problem in data lakes. A table with a million tiny files may take longer to plan than to read. Sizes are not set once. They are monitored.

<a id="sec_2_2_5"></a>

### 2.2.5 Types and Logical Types

**Definition.** Logical types give meaning to physical storage types, such as a decimal stored as an integer or a timestamp stored as a number.

**Purpose.** They preserve precision and meaning across writers and readers.

**What it includes.** Parquet stores few physical types, such as 32- and 64-bit integers, floating point and byte arrays. Logical types annotate them: decimal with precision and scale, date, timestamp with unit and time zone semantics, string and universally unique identifier. Amounts of money belong in decimals, never in floating point. Timestamps need an explicit decision about time zones. Different engines have historically interpreted some timestamp types differently.

**Why it is needed.** Type errors are silent. A floating-point amount sums to 0.30000000000000004. A timestamp written as local time and read as universal time shifts every sale by an hour. Neither raises an error. Both appear in a reconciliation weeks later.

**Example.** The online division’s clickstream table in Parquet had 210,000 files for three years, most below 5 megabytes. Planning a query took longer than running it. The data was compacted into files of about 512 megabytes, sorted by store and date within each partition. Daily files dropped from about 190 to 2. A typical store-level query read 3 % of the bytes it had read before.

> [!WARNING]
>
> ### Common Pitfall
>
> Trusting the defaults. Writers choose row group sizes, encodings and timestamp types by default. Defaults differ between libraries and versions. Set the important ones explicitly, and test that another engine reads the result as intended.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how columnar files are laid out.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Partition by date, sort by main filter column | Most queries filter by date and one key | Strong skipping; sorting costs at write time |
> | Partition only | Filters vary widely | Simple writes; less skipping inside partitions |
> | Clustering managed by the table format | Table format supports it | Good skipping, adapts; needs maintenance jobs |

*Developed as a case:* [The cent that came back](https://cesarcastrocuba.github.io/docforge-data-engineering/site/store-sales-pipeline/index.html).

<a id="sec-avro-protobuf-json"></a>

## 2.3 Avro, Protocol Buffers and JSON

Records in motion need row formats. The three common ones differ in how they carry their schema (<a href="#fig-2-3">Figure 2.3</a>).



<a id="fig-2-3"></a>

![Three row formats and where each carries its schema, with the retailer’s example](../../assets/diagrams/rendered/ch02-rowformats.png)

*Figure 2.3: Three row formats and where each carries its schema, with the retailer’s example*



<a id="sec_2_3_1"></a>

### 2.3.1 Avro

**Definition.** Avro is a row-oriented binary serialization format whose data is always written and read with a schema.

**Purpose.** It makes compact records possible while supporting schema evolution.

**What it includes.** Schemas are written in JSON and define records, fields, types and defaults. Avro container files store the schema once in the header, followed by blocks of records. In messages, the schema is usually kept in a registry, and each message carries a small schema identifier. Readers resolve the writer’s schema against their own: new fields with defaults are filled, and removed fields are ignored. Avro is common in event streaming and change data capture.

``` json
{
  "type": "record", "name": "SaleLine", "namespace": "retail.sales",
  "fields": [
    {"name": "sale_line_id", "type": "string"},
    {"name": "store_id", "type": "string"},
    {"name": "net_amount_eur",
     "type": {"type": "bytes", "logicalType": "decimal", "precision": 12, "scale": 2}},
    {"name": "event_time",
     "type": {"type": "long", "logicalType": "timestamp-millis"}},
    {"name": "channel", "type": ["null", "string"], "default": null}
  ]
}
```

**Why it is needed.** Binary records without names are compact but unreadable without the schema. Avro’s rule that the writer’s schema must be available makes the format safe to evolve. It also makes the registry critical: losing schemas means losing the ability to read old data.

<a id="sec_2_3_2"></a>

### 2.3.2 Protocol Buffers

**Definition.** Protocol Buffers is a binary serialization format in which fields are identified by numbers defined in a schema file compiled into code.

**Purpose.** It gives small, fast messages for services and events with generated types in many languages.

**What it includes.** A schema file defines messages with numbered fields. Code generators produce classes that read and write them. Each field on the wire carries its number and wire type, not its name. Unknown fields are kept and passed on. Evolution rules are strict and simple: never reuse a field number, never change a field’s type, and add new fields with new numbers. Reserved numbers prevent accidental reuse. Schema files declare proto2, proto3 or, since 2024, editions such as 2023 and 2024, which set behavior through features.

**Why it is needed.** Protocol Buffers suit systems that share code and generate types, such as services that call each other. For analytics, the reliance on compiled schemas means a data platform must have the schema files to decode messages. Teams that publish events in this format must also publish their schema files.

<a id="sec_2_3_3"></a>

### 2.3.3 JSON and JSON Lines

**Definition.** JSON is a text format for structured data, and JSON Lines places one JSON document on each line of a file.

**Purpose.** It is readable by people and supported by nearly every tool and language.

**What it includes.** Objects, arrays, strings, numbers, true, false and null. No dates, no decimals and no binary type: these are conventions on top. Field names are repeated in every record, so files are large. JSON Lines makes files splittable and streamable. <span data-source="json-schema-2020-json-schema-specification">JSON Schema</span> can describe and validate documents. Interfaces of many software-as-a-service tools return JSON.

**Why it is needed.** JSON is the common language of the web, so it will arrive. The question is how far it travels. Kept in the raw zone and converted to typed columnar data, it is harmless. Passed through a platform as the main format, it costs storage, compute and type errors at every step.

<a id="sec_2_3_4"></a>

### 2.3.4 Nested and Semi-Structured Data

**Definition.** Nested data contains structures inside records, such as lists of order lines. Semi-structured data has fields that vary between records.

**Purpose.** The distinction decides whether such data is flattened, kept nested or stored as text.

**What it includes.** Three approaches exist. Flattening explodes lists into rows and maps into columns, which suits relational queries but multiplies rows. Keeping nested types, which Parquet, ORC and Avro support, preserves the structure and lets engines read single nested fields. Storing documents as text columns keeps everything but pushes parsing into every query. Some engines offer a variant type that stores semi-structured values in a binary form with field statistics. Table formats have started to standardize this middle way.

**Why it is needed.** Order events often contain lists of lines, discounts and payments. A team that flattens everything at ingestion loses the link between a discount and its line. A team that keeps everything as text pays the parsing cost on every query. Typed nesting for known structures and a variant type for the truly variable parts usually serve best.

<a id="sec_2_3_5"></a>

### 2.3.5 Text Files with Delimiters

**Definition.** Delimited text files store records as lines and fields separated by a character such as a comma or a tab.

**Purpose.** They are the lowest common denominator for exchanging tabular data.

**What it includes.** The common rules are described in a short specification for comma-separated values. In practice, files differ in delimiters, quoting, escaping, encodings, line endings, header rows and decimal separators. No types travel with the data, so every reader guesses. A comma inside an address or a line break inside a comment field can break a naive parser.

**Why it is needed.** Partners and legacy systems will keep sending such files for years. Each one needs a written description of its dialect and a parser with tests for awkward cases. A file that “just works” today often contains its first quoted line break next spring.

<a id="tbl-2-3"></a>



Table 2.3: Row formats for exchange compared

| Format | Schema | Size | Evolution | Best use |
|:---|:---|:---|:---|:---|
| Avro | Required, in file or registry | Small | Reader and writer resolution | Events, change data capture |
| Protocol Buffers | Compiled, numbered fields | Smallest | Add fields, never reuse numbers | Service messages, events |
| JSON | Optional, <span data-source="json-schema-2020-json-schema-specification">JSON Schema</span> | Large | Informal | Interfaces, raw landing |
| CSV | None | Medium | Breaks easily | Exchange with partners |



<a id="sec_2_3_6"></a>

### 2.3.6 Choosing a Format for Messages

**Definition.** Choosing a message format means selecting how records are encoded on streams and interfaces.

**Purpose.** It balances size, speed, readability and the ability to change schemas safely.

**What it includes.** Inside a platform with a registry, Avro or Protocol Buffers are the usual choices. For public interfaces and partner integration, JSON with a published schema is often more practical. A company benefits from one default for internal events, with exceptions written down. The decision includes where schemas live and who approves changes.

**Why it is needed.** Mixed formats on one streaming platform multiply the work of every consumer. A consumer that must handle three encodings will eventually handle one of them wrongly.

**Example.** The retailer’s store systems published sales events in JSON, one message per sale. Each message averaged 1.9 kilobytes, of which 60 % were field names. The events were moved to Avro with a registry. Messages shrank to about 380 bytes. Broker storage for seven days of events fell by 78 %, and consumers lost a whole class of type errors.

> [!WARNING]
>
> ### Common Pitfall
>
> Readable means debuggable. Teams keep JSON on streams because they can read messages in a console. A small tool that decodes binary messages with the registry gives the same readability. It costs an afternoon to build, while JSON costs storage and type errors for years.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the encoding of internal events.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Avro with a registry | Analytics and change data capture are main consumers | Compact, evolvable; registry is critical |
> | Protocol Buffers with published schemas | Service-to-service events, shared generated code | Smallest, typed; schemas needed to decode |
> | JSON with <span data-source="json-schema-2020-json-schema-specification">JSON Schema</span> | Few consumers, external partners | Readable; larger, weaker typing |

*Developed as a case:* [The cent that came back](https://cesarcastrocuba.github.io/docforge-data-engineering/site/store-sales-pipeline/index.html).

<a id="sec-compression-encoding"></a>

## 2.4 Compression and Encoding

Encoding exploits the structure of values, and compression removes remaining redundancy. Columnar formats use both (<a href="#fig-2-4">Figure 2.4</a>).



<a id="fig-2-4"></a>

![Values pass through encoding, then compression, before they reach storage, with the retailer’s example](../../assets/diagrams/rendered/ch02-encoding.png)

*Figure 2.4: Values pass through encoding, then compression, before they reach storage, with the retailer’s example*



<a id="sec_2_4_1"></a>

### 2.4.1 Encodings

**Definition.** An encoding represents column values in a more compact form by exploiting their structure.

**Purpose.** It reduces size before general-purpose compression and often speeds up processing.

**What it includes.** Dictionary encoding replaces repeated values by small integers that point to a dictionary. Run-length encoding stores a value once with the count of its repetitions. Delta encoding stores the differences between consecutive values, which suits sorted numbers and timestamps. Bit packing stores small integers in few bits. Byte-stream splitting rearranges floating-point bytes to compress better. Writers choose encodings per column and page, often automatically.

**Why it is needed.** A store identifier with about 280 distinct values over millions of rows becomes a few bits per row with dictionary encoding. Sorted, it becomes a few runs. Encoding is why sorting data changes file size so dramatically.

<a id="sec_2_4_2"></a>

### 2.4.2 Compression Codecs

**Definition.** A compression codec is an algorithm that reduces the size of encoded data blocks.

**Purpose.** It trades processor time for storage and network savings.

**What it includes.** Snappy and LZ4 are fast, with moderate ratios. Gzip compresses well but slowly. Zstandard offers a range of levels, from fast to strong. Brotli appears in some contexts. Columnar formats compress each page separately, so readers decompress only what they read. The codec is recorded in the file, and readers must support it.

<a id="tbl-2-4"></a>



Table 2.4: Compression codecs compared

| Codec | Speed | Ratio | Typical use |
|:---|:---|:---|:---|
| Snappy | Very fast | Moderate | Common default in many engines, hot data |
| LZ4 | Very fast | Moderate | Streams, low latency |
| gzip | Slow | Good | Compatibility, archives of text |
| Zstandard | Tunable | Good to very good | Modern default for files and streams |
| Brotli | Slow to write | Very good | Web content, some file uses |



**Why it is needed.** For most analytical data, storage and network time cost more than decompression. Zstandard at a moderate level is a sensible default in many engines today. The exact choice matters less than measuring it on your own data.

<a id="sec_2_4_3"></a>

### 2.4.3 Splittable and Non-Splittable Files

**Definition.** A splittable file can be divided into parts that separate workers read independently.

**Purpose.** It allows parallel processing of large files.

**What it includes.** Columnar files are splittable by row group or stripe. Avro container files are splittable at block boundaries. Plain text compressed with gzip as one stream is not splittable: one worker must read the whole file. Bzip2 text is splittable but slow. JSON Lines without compression is splittable at line boundaries. Large raw files from partners are often gzip-compressed text.

**Why it is needed.** A single 40-gigabyte gzip file means one worker for the whole ingestion while the rest of the cluster waits. Ask partners for several smaller files or for a splittable format, or plan a first step that splits and converts the file.

<a id="sec_2_4_4"></a>

### 2.4.4 Sorting and Clustering for Compression

**Definition.** Sorting and clustering arrange rows so that similar values sit together.

**Purpose.** They improve encoding, compression and skipping at once.

**What it includes.** Sort by low-cardinality columns first, then by columns used in filters. Store, then date, then product often works for retail sales. Multi-dimensional clustering techniques, such as space-filling curves, interleave several columns for tables filtered in different ways. Sorting costs time at write. It is usually done during compaction rather than in every small write.

**Why it is needed.** The same data can differ in size by a factor of three or more depending on row order. Teams compare codecs for hours and never try sorting, which often saves more.

<a id="sec_2_4_5"></a>

### 2.4.5 Dates, Times and Time Zones in Files

**Definition.** Temporal values in files are dates, times and timestamps together with the convention that says which clock they refer to.

**Purpose.** A written convention keeps every engine and every reader on the same clock.

**What it includes.** Two kinds of timestamp matter. An instant is a point on the universal timeline, stored in universal time. A local date and time records what a clock on a wall showed, for example the opening hour of a store. Formats distinguish them with flags or separate types. Precision varies, from milliseconds to nanoseconds, and some older engines used an obsolete 96-bit timestamp type in Parquet. The convention states the type, unit and zone for every temporal column.

**Why it is needed.** The retailer operates in nine countries and three time zones. A sale at 23:30 in one country falls on the next day in universal time. Daily figures per store must use the store’s local date, while event processing uses instants. Mixing them moves sales between days in every report that crosses midnight.

<a id="sec_2_4_6"></a>

### 2.4.6 Measuring Size and Speed

**Definition.** Measuring size and speed means testing formats, encodings and codecs on representative data and queries.

**Purpose.** It replaces folklore with numbers for the team’s own data.

**What it includes.** Take a week of real data. Write it with two or three settings. Measure file size, write time and the time of the five most common queries. Record the results with versions of libraries and engines. Repeat when engines change. Small benchmarks are cheap and often surprising.

**Why it is needed.** Advice from blogs is measured on someone else’s data. Text-heavy columns, high-cardinality identifiers or nested structures change the outcome. One afternoon of measurement can settle a debate that would otherwise last months.

**Example.** The retailer tested three codecs on one week of order lines. Snappy produced 41 gigabytes, Zstandard at level 3 produced 29 and gzip produced 27. Query times were within 5 % of each other, and Zstandard wrote twice as fast as gzip. Sorting by store and date before writing reduced the Zstandard size further to 19 gigabytes.

> [!WARNING]
>
> ### Common Pitfall
>
> Maximum compression levels. The highest levels of a codec can multiply write time for a few percent of size. Writes then fall behind, and compaction jobs miss their windows. Use moderate levels unless data is written once and archived.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the default codec for analytical files.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Zstandard, moderate level | Most analytical tables | Good balance; requires support in all engines |
> | Snappy | Old engines, very hot data | Fast; larger files |
> | gzip or high Zstandard | Archives rarely read | Smallest; slow writes |

<a id="sec-schemas-registries"></a>

## 2.5 Schemas and Registries

A schema says what data means and how it is encoded. A registry keeps schemas and enforces rules for changing them (<a href="#fig-2-5">Figure 2.5</a>).



<a id="fig-2-5"></a>

![A schema registry between producers and consumers](../../assets/diagrams/rendered/ch02-registry.png)

*Figure 2.5: A schema registry between producers and consumers*



<a id="sec_2_5_1"></a>

### 2.5.1 Schema on Write and Schema on Read

**Definition.** Schema on write validates data against a schema when it is stored, and schema on read applies a schema only when data is queried.

**Purpose.** The distinction decides where errors are found.

**What it includes.** Databases and typed formats enforce schemas on write. Raw zones of data lakes often store data first and interpret it later. Schema on read gives flexibility when sources are unknown. It moves every type error to the moment of the query, where it appears as a wrong number or a failed report. A common compromise keeps raw data on read and enforces schemas from the first cleaned layer onward.

**Why it is needed.** Schema on read was once promoted as a freedom. Many teams learned that it was a delay. Errors that a write would have rejected surfaced months later in a board report.

<a id="sec_2_5_2"></a>

### 2.5.2 Compatibility Rules

**Definition.** Compatibility rules state which schema changes are allowed without breaking producers or consumers.

**Purpose.** They let schemas evolve while old and new programs keep working.

**What it includes.** Backward compatibility means new readers can read data written with the old schema. Forward compatibility means old readers can read data written with the new schema. Full compatibility means both. Transitive variants check against all earlier versions, not only the last. Adding an optional field with a default is usually compatible. Removing a required field or changing a type usually is not.

<a id="tbl-2-5"></a>



Table 2.5: Schema compatibility rules

| Rule | Guarantee | Allowed change, typical | Upgrade order |
|:---|:---|:---|:---|
| Backward | New readers read old data | Delete field, add optional field | Consumers first |
| Forward | Old readers read new data | Add field, delete optional field | Producers first |
| Full | Both directions | Add or delete optional fields | Any order |
| None | No checks | Anything | Coordinated release |



**Why it is needed.** Without rules, every schema change is a negotiation, and many are discovered only in production. Rules turn the question “will this break anyone?” into an automated check.

<a id="sec_2_5_3"></a>

### 2.5.3 Schema Registries

**Definition.** A schema registry is a service that stores versioned schemas and checks new versions against compatibility rules.

**Purpose.** It is the shared memory of what every stream and topic contains.

**What it includes.** Producers register a schema before publishing and include its identifier in each message. Consumers fetch the schema by identifier and cache it. The registry rejects incompatible versions. Subjects group versions, typically one per topic or per record type. The registry must be highly available, backed up and protected, since without it binary messages cannot be read.

**Why it is needed.** A registry stops breaking changes at the moment they are attempted, not when a consumer fails at night. It also documents what data flows where, which helps the catalog of Chapter 14.

<a id="tbl-2-6"></a>



Table 2.6: Market examples of schema registries (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Open-source registries run in house | <span data-product="apicurio-registry">Apicurio Registry</span>, <span data-product="karapace">Karapace</span> | Self-operated; Apicurio also stores interface definitions; Karapace offers an interface compatible with Confluent’s |
| Registries of streaming vendors | <span data-product="confluent-schema-registry">Confluent Schema Registry</span> | Source available or managed; the reference interface many tools expect |
| Registries in cloud streaming services | <span data-product="aws-glue">AWS Glue</span> Schema Registry, <span data-product="azure-schema-registry">Azure Schema Registry</span> (Event Hubs) | Nothing to operate; tied to the provider’s streams and identities |



Examples, not recommendations; check the provider’s current documentation.

<a id="sec_2_5_4"></a>

### 2.5.4 Schemas for Files and Tables

**Definition.** Schemas for files and tables describe columns, types and constraints of data at rest.

**Purpose.** They let every engine read the same table the same way.

**What it includes.** Columnar files carry their schema in the footer. Open table formats, described in <a href="ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">Chapter 10</a>, keep the table schema in metadata and track its evolution with column identifiers. Catalogs expose schemas to engines and people. Contracts, described in <a href="ch12-data-contracts-in-code.md#sec-data-contracts-in-code">Chapter 12</a>, add meaning, owners and service levels to the structural schema.

**Why it is needed.** A file’s schema says what one writer wrote. A table’s schema says what all writers must write. Without the table schema, two jobs can write the same column with different types into the same folder, and readers fail at random.

<a id="sec_2_5_5"></a>

### 2.5.5 Owning Schemas

**Definition.** Owning schemas means assigning responsibility for each schema to the producer of the data.

**Purpose.** It makes the people who change data responsible for the consequences of the change.

**What it includes.** The producing team owns the schema and its documentation. Changes go through review, with consumers notified. Compatibility checks run in the producer’s continuous integration, before deployment. Breaking changes, when unavoidable, follow the process of <a href="ch12-data-contracts-in-code.md#sec-data-contracts-in-code">Chapter 12</a>: a new version, a period of parallel publishing and a retirement date.

**Why it is needed.** When the data team owns schemas of data it does not produce, it learns of changes last. Ownership at the source moves the check to where the change is made.

**Example.** A developer in the returns team renamed the field “reason” to “returnReason” in the returns event. The producer’s build called the registry’s compatibility check. It failed under the backward rule, because the new field had no default, so readers with the new schema could not read old events. The developer added the new field with a default, kept the old one for two releases and announced the change. Nothing broke.

> [!WARNING]
>
> ### Common Pitfall
>
> Disabling compatibility to ship. Under pressure, teams switch a subject to “none” to publish a change. They forget to switch it back. Treat a change of compatibility mode as a change that needs approval and a record.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the default compatibility rule for event schemas.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Backward, transitive | Consumers replay old data, analytics heavy | Old data always readable; consumers upgrade first |
> | Full, transitive | Many independent producers and consumers | Safest; slower evolution |
> | Forward | Producers move faster than consumers | Producers upgrade first; old data may need care |

<a id="sec-shrinking-the-sales-files"></a>

## 2.6 Worked Example — Shrinking the Sales Files

**Context and constraints.** The retailer’s stores produced about 2.4 million sales lines a day. Each store’s till system sent a daily semicolon-separated file at night. The platform stored them as received and converted them into a table of comma-separated files that analysts queried. Seven years of history occupied about 4.6 terabytes. A typical query on one month and a few stores ran for 12 minutes. The storage review of the *Data Governance Handbook*, [Chapter 18 (Storage Strategy and Cost Governance)](https://github.com/cesarcastrocuba/handbook-data-governance/blob/read/manuscript/chapters/ch18-storage-strategy-and-cost-governance.md#sec-storage-strategy-and-cost-governance), targeted a third less storage. The data team had three weeks and could not change the till systems.

**Alternatives considered.** The team compared three designs on one month of data.

<a id="tbl-2-7"></a>



Table 2.7: Options considered for shrinking the sales history

| Option | Size for one month | Reason for the decision |
|:---|:---|:---|
| Keep text, compress with gzip | 15 GB | Rejected: not splittable, no column skipping |
| Parquet with Snappy, partitioned by date | 7.1 GB | Rejected as final: little skipping within a date |
| Parquet with Zstandard, partitioned by date, sorted by store and product | 4.2 GB | Chosen |



**Outcome.** History was rewritten in the chosen layout. Raw files stayed in the raw zone for 13 months, as required by the retention policy. The move of the analysis table to an open table format followed later, as <a href="ch10-building-on-open-table-formats.md#sec-building-on-open-table-formats">Chapter 10</a> describes.

<a id="tbl-2-8"></a>



Table 2.8: The sales history before and after the change of format

| Measure                            | Before     | After    |
|:-----------------------------------|:-----------|:---------|
| History size, analysis table       | 4.6 TB     | 0.35 TB  |
| Typical month query                | 12 min     | 40 s     |
| Bytes read by typical query        | 54 GB      | 1.3 GB   |
| Daily files in the table           | 220        | 4        |
| Storage cost of the table per year | ~4,100 EUR | ~310 EUR |





<a id="fig-2-6"></a>

![Till files to sorted columnar history, the rounding path that lost 1,184 euros, the reconciliation that found it and the test added after](../../assets/diagrams/rendered/ch02-retailer-sales.png)

*Figure 2.6: Till files to sorted columnar history, the rounding path that lost 1,184 euros, the reconciliation that found it and the test added after*



**Costs and measures.** The work took 13 engineer-days. Rewriting seven years of history took 31 hours of cluster time. The parser for the till files received 42 tests for dialect cases, including quoted semicolons and a store whose system wrote decimal commas (<a href="#fig-2-6">Figure 2.6</a>).

**Failure scenario.** Two weeks after the switch, a finance analyst reconciled annual sales against the general ledger. The new table was 1,184 euros lower over seven years. The difference was tiny in proportion, but finance did not accept unexplained differences of any size.

The cause was the parser. Discount lines from the acquired chain’s tills carried amounts with three decimals. The first version read them as floating-point numbers and rounded to two decimals afterward. A halfway value such as 0.145 is stored in binary slightly below 0.145, so it became 0.14 instead of 0.15. The tills rounded half up. About 118,400 halfway values whose binary form fell just below the decimal came out one cent short; the others rounded correctly. The old text table had kept amounts as strings.

The tests had compared sample rows by eye and checked row counts per day. They had not compared sums. The parser was changed to read amounts directly as decimals and round half up to two decimals, as the tills did. A new test compared the total amount per store and day between raw files and the table, to the cent. History was rewritten again over a weekend: from raw files for the last 13 months and from the strings of the old text table for earlier years. The 1,184 euros reappeared, and the reconciliation matched to the cent for the first time in seven years. The old text table had been off as well, by 37 euros, through a different rounding in the reporting tool. The test now runs after every load. It caught a second problem three months later, when one store’s new till firmware began writing amounts with three decimals.

> [!NOTE]
>
> ### Review Checklist — Data Formats and Serialization
>
> - □ Raw data is kept as received before any conversion.
> - □ Analytical data is stored in columnar files of a few hundred megabytes.
> - □ Data is sorted or clustered by the most common filter columns.
> - □ Monetary amounts are decimals from the first parse onward.
> - □ Timestamps have an explicit, documented time-zone convention.
> - □ The codec and its level were chosen by measurement on real data.
> - □ Events use one default binary format with a registry.
> - □ Compatibility rules are set per subject and checked in the producer’s build.
> - □ Each schema has an owning team.
> - □ Loads are reconciled by sums as well as counts.

*Developed as a case:* [The cent that came back](https://cesarcastrocuba.github.io/docforge-data-engineering/site/store-sales-pipeline/index.html).

<a id="sec_2_7"></a>

## 2.7 Chapter Review

<a id="sec_2_7_1"></a>

### 2.7.1 Key Takeaways

- Choose formats by how data will be read: rows in motion, columns at rest, Arrow in memory.
- Columnar files are fast only when statistics can skip blocks, which needs clustering.
- Small files are the most common performance problem in lakes.
- Money is never a floating-point number, not even for a moment.
- Encoding and sorting often save more than the choice of codec.
- A registry with compatibility rules turns breaking changes into failed builds.
- Reconcile by sums, not only by counts.

<a id="sec_2_7_2"></a>

### 2.7.2 Review Questions

1.  Why does a columnar layout make analytical queries cheaper (<a href="#sec-row-columnar-formats">Section 2.1</a>)?
2.  When does predicate pushdown fail to skip data (<a href="#sec-parquet-orc">Section 2.2</a>)?
3.  How do Avro and Protocol Buffers differ in carrying their schema (<a href="#sec-avro-protobuf-json">Section 2.3</a>)?
4.  Why can a single large gzip file slow down a whole cluster (<a href="#sec-compression-encoding">Section 2.4</a>)?
5.  Which test would have caught the decimal error earlier (<a href="#sec-shrinking-the-sales-files">Section 2.6</a>)?

<a id="sec_2_8"></a>

## 2.8 Further Reading

<!-- library:further-reading ch02 -->

- Apache Software Foundation. Apache Parquet format specification. parquet.apache.org.
- Apache Software Foundation. *Apache ORC Specification*. orc.apache.org.
- Apache Software Foundation. *Apache Avro Specification*. avro.apache.org.
- Apache Software Foundation. *Apache Arrow Columnar Format*. arrow.apache.org.
- Google. *Protocol Buffers Documentation: Language Guide (editions)*. protobuf.dev.
- Melnik, S. et al. “Dremel: Interactive Analysis of Web-Scale Datasets”. *PVLDB*, 2010.
- Abadi, D. et al. “The Design and Implementation of Modern Column-Oriented Database Systems”. *Foundations and Trends in Databases*, 2013.
- Bray, T., ed. *The JavaScript Object Notation (JSON) Data Interchange Format*. RFC 8259, IETF,
  2017. 
- Shafranovich, Y. *Common Format and MIME Type for Comma-Separated Values (CSV) Files*. RFC 4180, IETF, 2005.
- Collet, Y. and Kucherawy, M. *Zstandard Compression and the ‘application/zstd’ Media Type*. RFC 8878, IETF, 2021.
- JSON Schema. *JSON Schema Specification*, Draft 2020-12.
- Apicurio. *Apicurio Registry Documentation*. apicur.io.
- Amazon Web Services. *AWS Glue Schema Registry*. docs.aws.amazon.com.
- Microsoft. *Azure Schema Registry in Azure Event Hubs*. learn.microsoft.com.
- Confluent. *Schema Registry Documentation*. docs.confluent.io.
- Aiven. *Karapace*. github.com/Aiven-Open/karapace.

<!-- /library -->

---

← [1. Data Engineering Foundations](ch01-data-engineering-foundations.md) · [Contents](../../README.md) · [3. Working with Databases from Code](ch03-working-with-databases-from-code.md) →
