---
id: orc-0001
title: "Airflow basics: DAG, task, operator, sensor and scheduler"
topic: orchestration/airflow-basics
level: [fresher, 1-3y]
difficulty: easy
roles: [data-engineer, dataops-engineer, aws-data-engineer, gcp-data-engineer]
rounds: [screening]
platforms: [airflow, python]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Airflow basics: DAG, task, operator, sensor and scheduler

## Question

Explain what a DAG, a task, an operator, a sensor and the scheduler are in Apache Airflow. Write a small DAG that waits for a file, validates it and loads it every day.

## 30-second answer

A DAG is a pipeline defined in Python: a set of tasks with dependencies and no cycles, plus a schedule. An operator is a template for one kind of work, such as running a Bash command or a Python function. A task is an operator used inside a DAG with its own ID, and a task instance is that task for one particular run date. A sensor is an operator that waits until something is true, such as a file arriving. The scheduler reads the DAG files, creates a DAG run when each schedule interval is due, and queues task instances whose upstream tasks have finished, which the executor then runs.

## Full answer

| Term | What it is |
|---|---|
| DAG | Directed acyclic graph of tasks, with a `dag_id`, a `start_date` and a schedule. Written as a Python file in the DAGs folder. |
| Operator | A class that defines one kind of work: `BashOperator`, `PythonOperator`, and many more from provider packages (SQL, cloud services, Databricks). |
| Task | An instance of an operator inside a DAG, with a `task_id`. |
| Task instance | One task for one DAG run. It has a state such as queued, running, success, failed or up_for_retry. |
| Sensor | An operator that checks a condition again and again until it is true or it times out: a file, a table partition, another DAG's task. |
| Scheduler | The process that parses DAG files, creates DAG runs when they are due, and queues tasks whose dependencies are met. |
| Executor and workers | Run the queued tasks. The executor decides where: in local processes, on Celery workers or as Kubernetes pods. |
| Metadata database | Stores DAG runs, task states, connections and variables. |
| Webserver | The UI to see runs, logs and to trigger or clear tasks. |

**Schedule and logical date.** Airflow runs a DAG for an interval after that interval ends. A daily DAG's run for 13 December starts on 14 December. Its logical date (`{{ ds }}`) is 13 December. That is the date the job should process.

**Sensor modes.** In `poke` mode a sensor holds a worker slot the whole time it waits. In `reschedule` mode it frees the slot between checks. For long waits use `reschedule`, or a deferrable sensor if your version and provider offer one, which hands the wait to the triggerer process.

**Example DAG** (Airflow 2.x style; the `schedule` argument needs Airflow 2.4 or later):

```python
from datetime import timedelta

import pendulum
from airflow import DAG
from airflow.operators.bash import BashOperator
from airflow.operators.python import PythonOperator
from airflow.sensors.filesystem import FileSensor


def validate_file(ds, **context):
    # ds is the logical date as YYYY-MM-DD, passed in by Airflow
    print(f"Validating the store sales file for {ds}")


with DAG(
    dag_id="daily_store_sales",
    start_date=pendulum.datetime(2026, 12, 1, tz="Asia/Kolkata"),
    schedule="0 6 * * *",          # every day at 06:00 IST
    catchup=False,
    default_args={"retries": 2, "retry_delay": timedelta(minutes=5)},
    tags=["sales"],
) as dag:

    wait_for_file = FileSensor(
        task_id="wait_for_sales_file",
        filepath="/data/landing/store_sales_{{ ds_nodash }}.csv",
        fs_conn_id="fs_default",
        poke_interval=300,          # check every 5 minutes
        timeout=3 * 60 * 60,        # give up after 3 hours
        mode="reschedule",
    )

    validate = PythonOperator(
        task_id="validate_file",
        python_callable=validate_file,
    )

    load = BashOperator(
        task_id="load_to_warehouse",
        bash_command="python /opt/jobs/load_store_sales.py --run-date {{ ds }}",
    )

    wait_for_file >> validate >> load
```

What it does:

- `wait_for_sales_file` waits for the file for the logical date, for example `store_sales_20261213.csv`.
- `validate_file` runs a Python function. Airflow passes `ds` because the function asks for it by name.
- `load_to_warehouse` runs the load script for that date, so a rerun of the same run loads the same day.
- `>>` sets the order. `catchup=False` stops Airflow from creating runs for every missed day since `start_date`.

This DAG has not been run here; it is a template to explain the parts.

## Follow-ups they ask

- **What is the difference between a task and a task instance?** The task is the definition in the DAG. The task instance is that task for one specific DAG run, with its own state, tries and logs.
- **What does `catchup` do?** With `catchup=True`, the scheduler creates a run for every interval between `start_date` and now that has not run yet. With `False`, it only creates the latest one.
- **How do tasks pass small values to each other?** Through XCom, which stores small values in the metadata database. Large data should go through storage, with only a path passed in XCom.
- **Why should DAG files have no heavy top-level code?** The scheduler parses DAG files again and again. A database query at the top of the file runs on every parse and slows the scheduler.

## Common mistakes

- Thinking the run for 13 December happens on 13 December. It starts after the interval ends.
- Using `datetime.now()` inside the job instead of the logical date, which breaks reruns and backfills.
- Leaving a sensor in `poke` mode for hours, which uses up worker slots.
- Putting a dynamic `start_date` such as "today" in the DAG.

## Related questions

- [Dependencies, retries, SLAs and failure alerts in an orchestrator](orc-0002-dependencies-retries-slas-alerts.md)
- [Azure Data Factory pipelines: activities, linked services, datasets, integration runtimes and triggers](orc-0003-adf-pipelines-activities-linked-services-triggers.md)
- [Idempotent pipelines and safe reruns](../etl-elt-pipelines/etl-0004-idempotent-pipelines-safe-reruns.md)

---

**Darunz** · Darun N · Chennai
