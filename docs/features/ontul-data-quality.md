# Data Quality Gate (Ontul)

*Available from kiok 1.1.0, with Ontul 1.1.0 or later.*

A DAG often should not go on when the data a task just wrote is wrong. An `ontul` task with
`ontul.jobType: DQ` is that gate: it asks [Ontul](https://cloudcheflabs.github.io/ontul-docs) to check a
table against its data quality rules, waits for the verdict, and fails when a blocking rule fails — so the
tasks that require it are skipped.

kiok owns none of it. The rules, the run history, the quarantine table and the notifications are Ontul's,
and Ontul's Data Quality works without kiok. The DAG holds no validation SQL: a rule belongs to a table,
not to the job that writes it. This task is only a trigger with a verdict.

| Ontul's verdict | The kiok task |
|---|---|
| `PASSED` — every rule passed | succeeds |
| `WARNED` — only `warn` rules failed | succeeds; the failed warning rules are in its log |
| `FAILED` — a `fail` (blocking) rule failed | **fails**; its dependants are skipped |
| `ERROR` — a rule or the run could not be evaluated | **fails** |

!!! warning "Do not use `CALL dq.run(...)` in a BATCH task as a gate"
    A check that `FAILED` is still a SQL statement that succeeded: the verdict is in the result row. The
    Ontul job would be `COMPLETED` and the kiok task green. Use `ontul.jobType: DQ`, which reads the
    verdict.

## A check

```yaml
tasks:
  - id: load_orders
    type: livy
    config: { livy.url: "http://livy:8998", livy.file: "s3a://jobs/load-orders.jar", livy.className: "com.example.LoadOrders" }

  - id: orders_quality
    type: ontul
    requires: [load_orders]
    config:
      ontul.url:      "https://ontul-master.example:9090"
      ontul.token:    "${secret.ontulToken}"
      ontul.jobType:  "DQ"
      ontul.dq.table: "ice.sales.orders"

  - id: publish_report        # skipped when the check fails
    type: trino
    requires: [orders_quality]
    config: { trino.url: "https://trino.example:8443", trino.user: "etl" }
    script: INSERT INTO ice.sales.orders_daily SELECT ...
```

The worker sends `POST /admin/dq/run` with `{"table": "ice.sales.orders"}`, gets the run back at once, and
polls `GET /admin/dq/runs/{runId}` every `ontul.pollIntervalMs` until the run is no longer `RUNNING`. The
task log then has every rule and the verdict:

```
[out] POST https://ontul-master.example:9090/admin/dq/run (table=ice.sales.orders, auth=token)
[out] Ontul DQ run started: runId=6c1f…
[out] Ontul DQ status: RUNNING
[err]   [FAILED] amount_ok (sql, fail) violations=1/5: 1 of 5 rows break amount >= 0
[out]   [PASSED] status_ok (accepted_values, warn) violations=0/5: 5 rows are one of OPEN,PAID
[out] Ontul DQ run 6c1f… on ice.sales.orders (main, snapshot 7125537527394927838) finished with status=FAILED: 1 of 2 rules passed
```

The task's failure message is `Ontul DQ status=FAILED: 1 blocking rule(s) failed: amount_ok`. A failed
warning rule is an `[out]` line, followed by `Ontul DQ warning: 1 warn rule(s) failed: …`.

Add `ontul.dq.branch` to check an Iceberg branch instead of `main`, and `ontul.dq.quarantine: "true"` to
have Ontul copy the rows that break a blocking row rule to the quarantine table
(`<table>_dq_quarantine` unless Ontul is configured otherwise); the log then says how many rows went where.

## The publish gate (Write-Audit-Publish)

Write the batch to a branch, and let the gate decide whether `main` moves:

```yaml
  - id: load_orders                 # writes to the branch `audit`, not to main
    type: livy
    config:
      livy.url:  "http://livy:8998"
      livy.file: "s3a://jobs/load-orders.jar"
      livy.conf: { spark.wap.branch: "audit" }

  - id: orders_quality
    type: ontul
    requires: [load_orders]
    config:
      ontul.url:        "https://ontul-master.example:9090"
      ontul.token:      "${secret.ontulToken}"
      ontul.jobType:    "DQ"
      ontul.dq.table:   "ice.sales.orders"
      ontul.dq.branch:  "audit"
      ontul.dq.publish: "true"
```

With `ontul.dq.publish: "true"` the worker sends `POST /admin/dq/publish` with the table and the branch.
Ontul checks the branch at its current snapshot and

- **no blocking rule fails** → fast-forwards `main` to it. The task succeeds:
  `Ontul DQ publish: published=true (main fast-forwarded to snapshot … of branch audit)`;
- **a blocking rule fails or errors** → leaves `main` untouched and copies the violating rows to the
  quarantine table. The task fails: `Ontul DQ publish: published=false (…)`.

The task succeeds **only when Ontul says it published**. If the checks pass but nothing was published —
the branch moved while it was being checked, or the commit failed — the task fails with Ontul's reason;
run it again. Publishing a branch `main` already points at counts as published.

`ontul.dq.publish` needs `ontul.dq.branch`; a DAG without it is refused when it is registered.

## Python and Java

=== "Python"

    ```python
    from kiok import Dag

    dag = Dag("orders_quality_gate", schedule="30 2 * * *")
    dag.livy("load_orders", "http://livy:8998", file="s3a://jobs/load-orders.jar",
             conf={"spark.wap.branch": "audit"})
    dag.ontul_dq("orders_quality", "https://ontul-master.example:9090", "ice.sales.orders",
                 branch="audit", publish=True, token="${secret.ontulToken}",
                 requires=["load_orders"])
    ```

    `ontul_dq(task_id, url, table, *, branch=None, publish=False, quarantine=False, requires=None,
    timeout=None, token=None, poll_interval_ms=None, ssl_…)`.

=== "Java"

    ```java
    dag.task("orders_quality")
       .ontulDq("https://ontul-master.example:9090", "ice.sales.orders")
       .ontulDqPublish("audit")                 // or .ontulDqBranch("audit") for a check only
       .ontulToken("${secret.ontulToken}")
       .requires("load_orders");
    ```

    Also `.ontulDqQuarantine(true)`.

## Configuration

| Key | Meaning |
|---|---|
| `ontul.url` | Ontul master base URL (required) |
| `ontul.token` | Ontul user token (`OTOK…`), sent as `Authorization: Token <token>`; use `${secret.…}` |
| `ontul.jobType` | `DQ` |
| `ontul.dq.table` | `catalog.schema.table` — an Iceberg table (required) |
| `ontul.dq.branch` | Branch to check instead of `main`; required for the publish gate |
| `ontul.dq.publish` | `"true"`: check the branch and publish it to `main` when no blocking rule fails |
| `ontul.dq.quarantine` | `"true"`: copy violating rows to the quarantine table on a plain check too (a publish gate always does) |
| `ontul.pollIntervalMs` | How often the run is polled; default 2000 |
| `ontul.ssl.*` | As for every `ontul` task — see [Task Types](task-types.md) |

`script`, `ontul.jobName`, `ontul.deps` and the other job keys are not used by a `DQ` task.

## What you need in Ontul

- **Rules** on the table: Ontul Admin UI → *Analytics → Data Quality*, `PUT /admin/dq/rules`, or
  `CALL dq.add_rule(table => 'ice.sales.orders', rule_name => 'amount_ok', expression => 'amount >= 0')`.
  A table with no rules passes with `0 of 0 rules passed`.
- **Permissions** for the token's user on `data:table:<catalog>.<schema>.<table>`: `data:Select` and
  `dq:RunCheck`; `dq:Publish` for the publish gate. Without them Ontul answers `403` and the task fails
  with Ontul's message, e.g. `run HTTP 403: etl may not dq:RunCheck on data:table:ice.sales.orders`.
- The same goes for anything else Ontul refuses — a table or branch that does not exist (`404`), a publish asked of a table that is not Iceberg (`400`): the task fails and its log carries Ontul's reason.

See Ontul's *Data Quality* page for rule types, triggers, notifications and the quarantine table.

## Timeouts, cancelling, restarts

- **Timeout** — the task's `timeout` bounds the wait. A check that outlives it ends the task as a timeout;
  the run goes on in Ontul and stays in its history.
- **Cancel** — cancelling the run stops the waiting at once. Ontul has no call to stop a check, so the
  check (or a publish already requested) may still complete on Ontul's side.
- **Worker restart** — a check keeps Ontul's run id as the task's external id, so a restarted worker goes
  on polling the same run instead of starting another. A publish gate is one request with no run id until
  Ontul answers; if the worker restarts while it waits, the task cannot be resumed and fails — run it
  again (publishing a branch that was already published succeeds).
- **Retries** — a retry starts a new check. That is safe: a check changes nothing, and a publish only
  moves `main` forward to a snapshot that passed.

## Limits

- Iceberg tables only (Ontul's limit).
- One table per task. To gate on several tables, use one task each; they can run in parallel.
- kiok does not show Ontul's run history or rules; open Ontul's Data Quality page for those. The task log
  carries the run id to look for.
