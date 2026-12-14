---
id: orc-0002
title: Dependencies, retries, SLAs and failure alerts in an orchestrator
topic: orchestration/reliability
level: [3-5y, 5-8y]
difficulty: medium
roles: [data-engineer, dataops-engineer, azure-data-engineer, lakehouse-platform-engineer]
rounds: [scenario, screening]
platforms: [airflow, azure-data-factory, databricks]
companies: []
seen_in: []
source_type: darunz-core
updated: 2026-12-14
---

# Dependencies, retries, SLAs and failure alerts in an orchestrator

## Question

Your daily pipeline has twenty tasks, two of which depend on another team's DAG. How do you handle dependencies, retries, SLAs and failure alerts so that problems are caught early and on-call is not flooded?

## 30-second answer

Inside a DAG, I set dependencies explicitly and use trigger rules for special tasks, such as a cleanup that runs whether or not the others failed. Across DAGs, I wait on data, not on clock time: a sensor on the other DAG's task or a dataset-based trigger. Retries go on every task that can hit a transient error, with a delay and backoff, and a hard execution timeout so nothing hangs. For timeliness I set an SLA or a freshness check on the final output. Alerts go out once per failed task after retries are used up, with the run date and a log link, to a channel that someone actually watches.

## Full answer

**1. Dependencies.**

- *Within a DAG:* `extract >> transform >> load`, or `chain()` for long lists.
- *Trigger rules* decide when a task runs based on its upstream states. The default is `all_success`. Others: `all_done` (run after all upstream tasks finish, whatever the result, useful for cleanup), `one_failed` (run as soon as one upstream fails, useful for an alert task), `none_failed` (run if nothing failed, skipped is fine).
- *Across DAGs:* `ExternalTaskSensor` waits for a task in another DAG for the matching logical date. From Airflow 2.4, data-aware scheduling lets a DAG run when a dataset it depends on is updated by another DAG.
- *Across runs:* `depends_on_past=True` makes a task wait for its own previous run to succeed. Use it when day N needs day N-1, such as a running balance. `max_active_runs` limits parallel runs of the DAG.

**2. Retries and timeouts.**

- `retries` and `retry_delay` on each task, often through `default_args`.
- `retry_exponential_backoff=True` with `max_retry_delay` for APIs that throttle.
- `execution_timeout` fails a task that runs too long, so a hung connection does not block the DAG forever.
- Raise `AirflowFailException` for errors that will never fix themselves, such as a missing column, so Airflow fails the task without retrying.
- Retries are only safe if the task is idempotent.

**3. SLAs and freshness.** In Airflow 2.x a task can have `sla=timedelta(hours=2)`. If the task has not succeeded within that time after the scheduled run time, Airflow records an SLA miss and calls the DAG's `sla_miss_callback` or sends an email. An SLA miss only notifies; it does not stop or fail anything. The SLA feature was removed in Airflow 3, so on newer versions use the replacement your version offers, or a separate check. A data freshness check is often better anyway: a task or monitor that asserts "the sales table has rows for yesterday by 08:00 IST" catches problems that job states miss.

**4. Alerts.**

- `on_failure_callback` on tasks or the DAG runs a function when a task fails after its last retry. Use it to post to Teams, Slack or a paging tool.
- `on_retry_callback` exists too, but alerting on every retry creates noise.
- Include the DAG, task, logical date, try number and log URL.
- Route by severity: a failure in a revenue report pages on-call; a failure in a weekly internal extract only posts to a channel.

**Example** (Airflow 2.x style, not run here; the `send_to_chat` helper is a placeholder for your own notifier):

```python
from datetime import timedelta

import pendulum
from airflow import DAG
from airflow.operators.bash import BashOperator
from airflow.utils.trigger_rule import TriggerRule


def notify_failure(context):
    ti = context["task_instance"]
    message = (
        f"FAILED: {ti.dag_id}.{ti.task_id} "
        f"for {context['ds']} (try {ti.try_number}). Logs: {ti.log_url}"
    )
    send_to_chat(message)  # placeholder: post to your team's alert channel


default_args = {
    "retries": 3,
    "retry_delay": timedelta(minutes=5),
    "retry_exponential_backoff": True,
    "max_retry_delay": timedelta(minutes=30),
    "execution_timeout": timedelta(hours=1),
    "on_failure_callback": notify_failure,
}

with DAG(
    dag_id="daily_gmv_report",
    start_date=pendulum.datetime(2026, 12, 1, tz="Asia/Kolkata"),
    schedule="0 5 * * *",
    catchup=False,
    max_active_runs=1,
    default_args=default_args,
) as dag:

    extract = BashOperator(task_id="extract_orders", bash_command="python /opt/jobs/extract.py {{ ds }}")
    transform = BashOperator(task_id="build_gmv", bash_command="python /opt/jobs/gmv.py {{ ds }}")
    publish = BashOperator(
        task_id="publish_report",
        bash_command="python /opt/jobs/publish.py {{ ds }}",
        sla=timedelta(hours=3),                 # Airflow 2.x only
    )
    cleanup = BashOperator(
        task_id="cleanup_temp_files",
        bash_command="rm -rf /tmp/gmv/{{ ds_nodash }}",
        trigger_rule=TriggerRule.ALL_DONE,      # runs even if earlier tasks failed
    )

    extract >> transform >> publish >> cleanup
```

**The same ideas in other tools.**

- *Azure Data Factory:* activities link with dependency conditions Succeeded, Failed, Completed and Skipped. Each activity's policy has a retry count, retry interval and timeout. Alerts are set up in Azure Monitor on metrics such as failed pipeline runs.
- *Databricks Jobs:* tasks declare which tasks they depend on and a run-if condition, and have retries, timeouts and email or webhook notifications.

## Follow-ups they ask

- **How many retries are right?** Enough to ride out the common blips, often two or three with a few minutes between them. More retries only delay the alert when the error is real.
- **The other team's DAG is late every day. What do you do?** Use a sensor in `reschedule` mode with a timeout and an alert when it times out, so you know the cause is upstream. Then agree a delivery time with that team.
- **What is the difference between `execution_timeout` and an SLA?** `execution_timeout` fails the task when it runs too long. An SLA only reports that the work was late.
- **How do you avoid alert fatigue?** Alert after the final retry only, group alerts per DAG run, send low-priority failures to a channel instead of paging, and remove alerts nobody acts on.

## Common mistakes

- Waiting for an upstream DAG by scheduling "one hour later" and hoping it has finished.
- Turning on retries for a task that appends data, which creates duplicates on every retry.
- Setting no `execution_timeout`, so a stuck task blocks the DAG for a day.
- Alerting on job failure only, and never on data that is missing or late.

## Related questions

- [Airflow basics: DAG, task, operator, sensor and scheduler](orc-0001-airflow-dag-task-operator-sensor-scheduler.md)
- [Azure Data Factory pipelines: activities, linked services, datasets, integration runtimes and triggers](orc-0003-adf-pipelines-activities-linked-services-triggers.md)
- [Idempotent pipelines and safe reruns](../etl-elt-pipelines/etl-0004-idempotent-pipelines-safe-reruns.md)
- [Backfill a year of history without breaking the daily job](../etl-elt-pipelines/etl-0006-backfill-a-year-without-breaking-daily-job.md)

---

**Darunz** · Darun N · Chennai
