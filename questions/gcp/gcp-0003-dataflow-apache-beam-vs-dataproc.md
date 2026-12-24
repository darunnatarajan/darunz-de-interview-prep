---
id: gcp-0003
title: "Dataflow and Apache Beam: PCollections, transforms, windowing, and Dataflow vs Dataproc"
topic: gcp/dataflow-beam
level: [3-5y]
difficulty: medium
roles: [data-engineer, gcp-data-engineer, streaming-engineer, big-data-engineer]
rounds: [screening, scenario]
platforms: [dataflow, bigquery, spark]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-24
---

# Dataflow and Apache Beam: PCollections, transforms, windowing, and Dataflow vs Dataproc

## Question

What is Apache Beam and how does Dataflow relate to it? Explain PCollection, PTransform and windowing. When would you choose Dataflow over Dataproc on GCP?

## 30-second answer

Apache Beam is an open source programming model where you write one pipeline that can run as batch or streaming. A PCollection is the data set flowing through the pipeline, either bounded (a file) or unbounded (a Pub/Sub stream). A PTransform is a step that turns one or more PCollections into new ones, such as ParDo for element-wise logic, GroupByKey and Combine for aggregation. Windowing splits an unbounded stream into finite groups by event time: fixed, sliding or session windows, with watermarks and triggers deciding when results are emitted. Dataflow is Google's fully managed runner for Beam, with autoscaling and no cluster to manage. I pick Dataflow for new pipelines, especially streaming from Pub/Sub. I pick Dataproc when the team already has Spark or Hadoop code, or needs the Spark ecosystem.

## Full answer

**Beam concepts**

| Concept | Meaning | Example |
|---|---|---|
| Pipeline | The whole graph of steps | Read orders, count per city, write to BigQuery |
| PCollection | An immutable, distributed data set; bounded or unbounded | Stream of order events from Pub/Sub |
| PTransform | A step that takes PCollections and outputs PCollections | `Map`, `Filter`, `ParDo`, `GroupByKey`, `CombinePerKey` |
| ParDo and DoFn | Runs your function on each element; can output zero or more elements | Parse JSON, drop test orders |
| GroupByKey, Combine | Group by key and merge values | Total INR per restaurant |
| Window | Groups elements by event time | 1-minute fixed windows |
| Watermark | The system's estimate that all data up to a time has arrived | Lets a window close |
| Trigger | When to emit a window's result | At the watermark, plus early or late firings |
| Runner | The engine that executes the pipeline | Dataflow, Flink, Spark, Direct runner for tests |
| I/O connectors | Sources and sinks | `ReadFromPubSub`, `WriteToBigQuery`, Kafka IO |

**Windowing types**

- **Fixed (tumbling):** non-overlapping, for example every 1 minute.
- **Sliding:** overlapping, for example 10-minute windows every 1 minute.
- **Session:** per key, closes after a gap of inactivity, for example a user's app session ends after 30 minutes of no clicks.
- **Global:** one window for everything; the default, useful in batch, and needs a trigger in streaming.

Beam also has allowed lateness: how long after the watermark passes a window that late data can still update it. Late firings then emit a corrected result. The sink must handle that update, for example with a `MERGE` downstream or by writing each firing with a pane marker.

**A small streaming pipeline (Python SDK, not run here)**

```python
import json
import apache_beam as beam
from apache_beam.options.pipeline_options import PipelineOptions
from apache_beam.transforms import window


class AddWindowStart(beam.DoFn):
    def process(self, element, win=beam.DoFn.WindowParam):
        city, orders = element
        yield {
            "window_start": win.start.to_utc_datetime().isoformat(),
            "city": city,
            "orders": orders,
        }


options = PipelineOptions(streaming=True)

with beam.Pipeline(options=options) as p:
    (p
     | "ReadOrders" >> beam.io.ReadFromPubSub(
           subscription="projects/my-project/subscriptions/orders-sub")
     | "Parse" >> beam.Map(lambda msg: json.loads(msg.decode("utf-8")))
     | "KeyByCity" >> beam.Map(lambda o: (o["city"], 1))
     | "OneMinuteWindows" >> beam.WindowInto(window.FixedWindows(60))
     | "CountPerCity" >> beam.CombinePerKey(sum)
     | "AddWindow" >> beam.ParDo(AddWindowStart())
     | "WriteBQ" >> beam.io.WriteToBigQuery(
           "my-project:analytics.orders_per_minute",
           schema="window_start:TIMESTAMP,city:STRING,orders:INTEGER",
           write_disposition=beam.io.BigQueryDisposition.WRITE_APPEND,
           create_disposition=beam.io.BigQueryDisposition.CREATE_IF_NEEDED))
```

Notes: `ReadFromPubSub` uses the publish time as each element's timestamp unless you pass `timestamp_attribute` with the event time. To run on Dataflow, add pipeline options such as `--runner=DataflowRunner`, project, region and a temp location in Cloud Storage.

**What Dataflow adds as a managed runner**

- No cluster to create; it starts workers for the job and removes them after.
- Horizontal autoscaling of workers based on backlog and CPU.
- Streaming Engine moves streaming state and shuffle off the worker VMs into the service, which helps autoscaling.
- Exactly-once processing in streaming by default, with an optional at-least-once mode that can be cheaper and lower latency when duplicates are acceptable.
- Templates (classic and Flex) so others can launch a pipeline with parameters, and Google-provided templates like Pub/Sub to BigQuery.
- Job graph, metrics and logs in the console.

**Dataflow vs Dataproc**

Dataproc is Google's managed Spark and Hadoop service. Recent Google docs call it Managed Service for Apache Spark, with both cluster and serverless options.

| | Dataflow | Dataproc |
|---|---|---|
| Engine | Apache Beam | Apache Spark, Hadoop, Hive and similar |
| Operations | Fully managed, serverless | You choose cluster size and settings, or use the serverless option |
| Streaming | First-class: event time, windows, watermarks, autoscaling | Spark Structured Streaming |
| Code reuse | Need to write or port to Beam | Lift and shift existing Spark or Hadoop jobs |
| Notebooks and ad hoc | Less suited | Good with Spark notebooks |
| Team skills | Beam (Java, Python, Go) | Spark (PySpark, Scala, SQL) |

How I decide:

- New streaming pipeline from Pub/Sub to BigQuery: Dataflow.
- Moving 200 existing PySpark jobs from an on-prem Hadoop cluster: Dataproc.
- Heavy ML or data science work in Spark, or the team knows Spark well: Dataproc.
- Simple SQL transforms already in BigQuery: neither; use BigQuery SQL with scheduled queries, Dataform or dbt.

Docs: https://docs.cloud.google.com/dataflow/docs/concepts/beam-programming-model · https://docs.cloud.google.com/dataflow/docs/guides/streaming-modes · https://docs.cloud.google.com/managed-spark/docs/reference

## Follow-ups they ask

- **What is the difference between ParDo and Map?** `Map` is a shortcut for one output per input. `ParDo` with a `DoFn` can output zero, one or many elements, use side inputs and access the window or timestamp.
- **What is a side input?** A small extra PCollection, like a list of blocked restaurant ids, made available to every worker inside a `ParDo`. It is similar to a broadcast variable in Spark.
- **How do you test a Beam pipeline?** Run it locally with the Direct runner on small data, and use Beam's testing utilities to assert the output PCollection.
- **How do you update a running streaming job?** Launch a replacement job with the update option if the change is compatible, or drain the old job (finish in-flight data, stop reading) and start a new one.
- **What is a hot key in Dataflow?** One key with far more data than others, so one worker does most of the work. Use `Combine` (which can pre-combine before the shuffle) or add a fan-out to spread the key.

## Common mistakes

- Saying Dataflow is "Google's version of Spark". It runs Beam pipelines.
- Using the default global window on an unbounded stream and then wondering why a `GroupByKey` never emits.
- Using publish time when the business wants event time.
- Choosing Dataflow for a team with a large Spark code base and no Beam skills, without counting the rewrite cost.
- Forgetting that late firings write updated results, so the sink must handle them.

## Related questions

- [Watermarks and late data in stateful streaming aggregations](../streaming/st-0004-watermarks-late-data-windowed-aggregation.md)
- [Pub/Sub basics and how it compares to Kafka](gcp-0004-pubsub-basics-vs-kafka.md)
- [Design a GCP batch and streaming pipeline](gcp-0005-design-gcp-batch-and-streaming-pipeline.md)
- [Spark architecture: driver, executors, cluster manager, jobs, stages and tasks](../spark-pyspark/sp-0002-spark-architecture.md)

---

**Darunz** · Darun N · Chennai
