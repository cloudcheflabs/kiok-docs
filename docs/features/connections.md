# Connections

A **connection** is a named, encrypted bag of credentials and endpoint settings. Connections keep secrets out of DAG definitions, git-sync configuration, and the backup configuration — so a DAG file stays safe to commit to a public repository.

## What connections hold

Each connection has a name (its id) and a set of key/value properties. Typical uses:

- **Git credentials** — an SSH `privateKey`, or `username` + `password`/token, for a private repository synced by [Git Sync](git-sync.md).
- **S3 credentials** — `endpoint`, `region`, `bucket`, `accessKey`, `secretKey`, `pathStyle` — for a [Backup &amp; Restore](backup.md) destination.
- **Database / API credentials** — anything a task needs to reach an external system.

## Registering a connection

Open **Settings → Connections** in the admin UI and fill in **Add connection**:

| Field | Meaning |
|---|---|
| Connection id | Unique id you reference from DAGs (e.g. `analytics_db`). It may not contain `.`, `}`, `/`, `\` or whitespace — a reference `${conn.<id>.<key>}` could not name it |
| Masking | `generic` (the default) or `secret`. `generic` masks the values whose key looks like a secret (see below); `secret` masks every value of the connection |
| Description | Free text |
| Properties | One `key=value` per line. A key may appear once in a connection |

**Example — a database connection** `analytics_db`:

```
host=db.internal
port=5432
username=reporter
password=p4ssw0rd-...
```

**Example — a standalone secret** `api_token` — choose `secret` and give it a single property named `value`:

```
value=ghp_xxxxxxxxxxxxxxxx
```

Two things are checked when a connection is saved:

- **The name is unique.** Adding a name that already exists is refused — change a stored connection with **Edit** on its row.
- **A key is unique within its connection.** The same key on two lines is refused instead of the last line silently winning.

!!! note "Upgrading from 1.0.0"
    The type used to be a list (`s3`, `git`, `secret`, `jdbc`, `kafka`, `generic`). Only `secret` ever changed
    anything — the others were labels — so the list is now `generic` / `secret`. Stored connections keep the label
    they have and behave as before, and DAG references (`${conn.<id>.<key>}`, `${secret.<name>}`) are unchanged.
    The API still accepts a `type` field and treats a missing one as `generic`. `POST /api/v1/connections` on a
    stored name still merges into it; add `?create=true` to have an existing name refused with 409.

Connections are stored in a dedicated **KMS-encrypted RocksDB store** on the leader and synchronised to followers and workers. The leader's copy is authoritative: a connection deleted on the leader is deleted on every follower too (snapshots used to only add, so a deleted connection — credentials included — stayed on the followers and came back if one became leader).

### What the list shows

Secret values never leave the master: any property whose key contains `secret`, `password`, `passwd`,
`token`, `credential`, `apikey` / `api_key`, `accesskey` / `access_key`, `private`, `jaas` or
`authheadervalue` (case-insensitive) — and every value of a `secret` connection — is returned as `***`.
Everything else (endpoint, bucket, host, port, user name) is shown as stored, so you can see what a
connection points at.

### Editing a connection

**Edit** fills the form with the connection as stored, secrets as `***`. Saving an existing id
**merges** into it:

| You send | Result |
|---|---|
| `key=***` | the stored value is kept — edit an endpoint without re-typing the password |
| `key=` (empty) | the key is removed |
| `key=new value` | the value is replaced |
| a key left out | kept as it was |

Only administrators can list, create, edit or delete connections. DAG tasks use them through the
worker, not through this API.

## Referencing a connection from a DAG

A DAG references a connection **indirectly** — it carries only the reference, never the secret. Two forms:

| Reference | Resolves to |
|---|---|
| `${conn.<id>.<key>}` | One property of a connection — e.g. `${conn.analytics_db.password}` |
| `${secret.<name>}` | The `value` property of connection `<name>` — `${secret.api_token}` is shorthand for `${conn.api_token.value}` |

References work **inside a task's `script` body and inside any task `config` value**. A worker substitutes them in-memory **immediately before running the task** — the real value exists only transiently in the worker process, never in stored metadata, git, or the admin UI. A reference to an unknown connection or property fails the task.

> The reference is resolved at **task-execution time**, not when the DAG is authored or compiled. You cannot read a credential's actual value from YAML or from Python/Java SDK code — by design, so the secret never enters the stored DAG definition.

## SDK reference helpers

When authoring a DAG in **Python or Java code**, build the reference with the SDK helper instead of hand-typing the `${...}` literal — it is typo-safe and self-documenting. The helper only constructs the reference string; it does not read the value.

| | Python (`kiok` SDK) | Java (`kiok` SDK) |
|---|---|---|
| Connection property | `conn("analytics_db", "password")` | `Conn.ref("analytics_db", "password")` |
| Standalone secret | `secret("api_token")` | `Conn.secret("api_token")` |

Both return the same literal kiok resolves at run time — e.g. `${conn.analytics_db.password}`.

## Examples

The same DAG below — a DB export that then calls an API — is shown in all three authoring formats. Each references the `analytics_db` connection and the `api_token` secret registered above.

### YAML

YAML carries the `${...}` reference literally:

```yaml
dag:
  id: db_export
  schedule: "0 4 * * *"
tasks:
  - id: dump
    type: shell
    script: |
      #!/bin/bash
      export PGPASSWORD="${conn.analytics_db.password}"
      psql -h "${conn.analytics_db.host}" -U "${conn.analytics_db.username}" \
           -c "\copy report TO STDOUT CSV"
  - id: notify
    type: http
    requires: [dump]
    config:
      url: https://api.example.com/ingest
      method: POST
      body: '{"token":"${secret.api_token}","status":"done"}'
```

### Python

Use the `conn` / `secret` helpers from the `kiok` SDK:

```python
from kiok import Dag, conn, secret

dag = Dag("db_export", schedule="0 4 * * *")

dag.task("dump", script=f"""#!/bin/bash
export PGPASSWORD="{conn('analytics_db', 'password')}"
psql -h "{conn('analytics_db', 'host')}" \\
     -U "{conn('analytics_db', 'username')}" \\
     -c "\\copy report TO STDOUT CSV"
""")

dag.task("notify", task_type="python", requires=["dump"], script=f"""
import urllib.request
req = urllib.request.Request(
    "https://api.example.com/ingest",
    headers={{"Authorization": "Bearer {secret('api_token')}"}})
print(urllib.request.urlopen(req).status)
""")
```

### Java

Use the `Conn` helper from the `kiok` SDK:

```java
import com.cloudcheflabs.kiok.sdk.Conn;
import com.cloudcheflabs.kiok.sdk.Dag;
import com.cloudcheflabs.kiok.sdk.KiokDag;

public class DbExportDag implements KiokDag {
    @Override
    public Dag define() {
        Dag dag = new Dag("db_export").schedule("0 4 * * *");

        dag.task("dump").shell(
            "#!/bin/bash\n" +
            "export PGPASSWORD=\"" + Conn.ref("analytics_db", "password") + "\"\n" +
            "psql -h \"" + Conn.ref("analytics_db", "host") + "\" \\\n" +
            "     -U \"" + Conn.ref("analytics_db", "username") + "\" \\\n" +
            "     -c \"\\copy report TO STDOUT CSV\"");

        dag.task("notify").requires("dump")
           .http("https://api.example.com/ingest")
           .config("method", "POST")
           .config("body", "{\"token\":\"" + Conn.secret("api_token") + "\"}");

        return dag;
    }
}
```

In every case the registered DAG — the `DagSpec` stored in kiok — contains only the literal `${conn.analytics_db.password}` and `${secret.api_token}` strings. The credentials never leave the encrypted connection store until a worker resolves them for that single task execution.
