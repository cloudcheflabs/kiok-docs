# Configuration Management

kiok resolves configuration through a priority chain, so the same distribution runs unchanged across laptops, containers, and production hosts. The bundled `kiok.properties` ships every key with its default and an explanatory comment; this page mirrors that file as a complete reference.

## Priority order

Every key is resolved highest-to-lowest:

1. **System property** — a `-D` flag on the command line, e.g. `-Dkiok.master.admin.port=8080`.
2. **Environment variable** — the property name uppercased with dots replaced by underscores: `kiok.master.admin.port` → `KIOK_MASTER_ADMIN_PORT`.
3. **Properties file** — the `kiok.properties` defaults shipped inside the distribution (classpath), then any external `--config` file.
4. **Hard-coded default** — the fallback baked into `KiokConfig`.

A value set at a higher level overrides the same key set lower down.

## Variable substitution

Properties may reference other properties with `${...}`. Most on-disk stores derive from a single base directory, and `${user.dir}` expands to the process working directory:

```properties
kiok.base.data.dir=./data
kiok.metadata.rocksdb.path=${kiok.base.data.dir}/metadata
kiok.log.path=${user.dir}/logs
```

!!! note "Optional keys"
    Keys marked **optional** below are commented out (or blank) in the shipped file. They take effect only when you set them via the properties file, an environment variable, or a `-D` system property. The `kiok.user.*` client credentials are supplied by **clients** (the Java/Python SDKs and `submit.sh`) at submit time and are never read from the server-side file.

## Base

| Property | Default | Description |
|---|---|---|
| `kiok.base.data.dir` | `./data` | Root directory for all local on-disk node state. Most paths below default to a subdirectory of this. Point it at a persistent volume — ephemeral storage loses all node state on restart. |

## ZooKeeper

ZooKeeper backs master leader election, the node registry, the cluster-ready flag and SAML assertion replay protection. Every master and worker in a cluster must point at the same ensemble.

| Property | Default | Description |
|---|---|---|
| `kiok.zk.serverList` | `localhost:2181` | Comma-separated ZooKeeper connect string (`host:port,...`). |
| `kiok.zk.rootPath` | `/kiok` | ZooKeeper namespace (chroot) for all kiok znodes, so multiple clusters can share one ensemble. |
| `kiok.zk.sessionTimeoutMs` | `30000` | Session timeout (ms). On expiry, ephemeral znodes (e.g. leadership) drop and re-election triggers. Larger tolerates GC/network pauses but detects failures slower. |
| `kiok.zk.connectionTimeoutMs` | `10000` | Maximum time (ms) to wait when first establishing the TCP connection to ZooKeeper. |
| `kiok.zk.topology.probe.timeout.ms` | `2000` | Connect and read timeout (ms) of the `srvr` / `conf` probes the admin **Topology** page sends to each ZooKeeper server (`conf` reads the server id; whitelist it — see [Server ids](topology.md#server-ids-myid)); a server that does not answer within it is shown `down`. Servers are probed in parallel. See [Cluster Topology](topology.md#zookeeper-ensemble). |

## Master

| Property | Default | Description |
|---|---|---|
| `kiok.master.host` | `0.0.0.0` | Bind address for the master's listeners. `0.0.0.0` listens on all interfaces; set a specific IP to restrict exposure. |
| `kiok.master.admin.port` | `8080` | TCP port for the admin HTTP server (REST API + admin UI + auth). Operators and the admin UI connect here. |
| `kiok.master.admin.context.path` | `/` | HTTP context-path prefix the admin server is mounted under. Set e.g. `/kiok` to serve behind a reverse-proxy path prefix. |
| `kiok.master.internal.port` | `19999` | TCP port for the internal node-to-node binary NIO protocol. Workers and other masters connect here; keep it firewalled to the cluster. |
| `kiok.master.admin.worker.threads` | `8` | Thread-pool size serving admin HTTP requests. Raise for higher concurrent admin/API load. |
| `kiok.master.admin.ui.static.path` | `./admin-ui` | Filesystem path to the static admin UI assets served by the admin HTTP server. |
| `kiok.master.broadcast.timeout.ms` | `5000` | Timeout (ms) for a leader's fan-out RPC to all registered nodes. |
| `kiok.master.leader.deference.window.ms` | `3000` | Sticky-incumbent election: on restart a former leader defers joining the election this long if a prior leader still appears alive, so the incumbent reclaims leadership without a disruptive toggle. `0` disables. |
| `kiok.master.startup.leader.timeout.ms` | `30000` | Startup gate (ms): how long a master waits at boot for leadership to resolve before proceeding (logs a warning and continues on timeout). |
| `kiok.master.startup.follower.timeout.ms` | `60000` | Startup gate (ms): how long a follower master waits for the leader to become ready before fetching cluster state. Should exceed the leader's own startup time. |
| `kiok.master.startup.poll.interval.ms` | `100` | Poll interval (ms) inside master startup wait-loops. Lower wakes faster but burns more idle CPU. Floored to 1 ms. |

## Worker

| Property | Default | Description |
|---|---|---|
| `kiok.worker.host` | `0.0.0.0` | Bind address for the worker's internal NIO listener. `0.0.0.0` = all interfaces. |
| `kiok.worker.internal.port` | `19998` | TCP port for the worker's internal node-to-node binary NIO protocol. The leader connects here to assign DAG runs and push state. |
| `kiok.worker.shutdown.drain.timeout.seconds` | `60` | Graceful-shutdown drain window (seconds): on shutdown the worker stops accepting new work and waits up to this long for in-flight tasks before forcing exit. |
| `kiok.worker.task.slots` | `8` | Maximum tasks this worker runs concurrently (its task-slot capacity). Raising it increases per-worker throughput at the cost of CPU/memory/IO contention. |
| `kiok.worker.startup.leader.timeout.ms` | `120000` | Startup gate (ms): how long a worker waits at boot for the master leader to become ready before fetching cluster state (logs a warning and continues on timeout). |
| `kiok.worker.startup.poll.interval.ms` | `1000` | Poll interval (ms) inside the worker's await-leader-ready loop. Floored to 1 ms. |

## Internal Protocol (custom NIO)

| Property | Default | Description |
|---|---|---|
| `kiok.internal.nio.worker.threads` | `4` | I/O worker threads for each node's internal NIO server (used by both master and worker), sizing the event-loop pool handling node-to-node RPC. |
| `kiok.internal.nio.max.frame.bytes` | `67108864` | The largest message (frame) a node sends or accepts on its internal port, in bytes. A peer that announces a longer one, or bytes that are not the protocol at all, only has its own connection closed, with a `WARN`. Raise it only if a `WARN` or an error names this key for a real message; use the same value on every node. New in 1.1.0. See [Network](network.md#what-reaches-the-internal-ports). |
| `kiok.protocol.internal.connect.timeout.seconds` | `10` | Limit (seconds) for opening an internal connection to another node. Raise it on a slow or lossy network. Before 1.1.0 it could only be set as a JVM system property of the same name; that still works and wins over the file. |
| `kiok.protocol.internal.write.timeout.seconds` | `10` | Limit (seconds) for writing one request or response to another node over the internal protocol. Same note as above. |

## KMS

The built-in KMS performs envelope encryption of at-rest stores and, optionally, the internal protocol.

| Property | Default | Description |
|---|---|---|
| `kiok.kms.enabled` | `true` | Master switch for the built-in KMS. When `true`, a `KIOK_MASTER_KEY` must be available to unseal it. Disabling turns off encryption of metadata/IAM/connection/job-log data, and backups are refused (they would carry every secret in the clear). |
| `kiok.kms.rocksdb.path` | `${kiok.base.data.dir}/kms` | RocksDB directory where the KMS persists wrapped data-encryption keys. Must be persistent and protected. |
| `kiok.kms.master.key.env` | `KIOK_MASTER_KEY` | Name of the environment variable holding the KMS master-key passphrase (the var name, not the key). Stretched via PBKDF2 to derive the key that unseals the KMS. |
| `kiok.kms.pbkdf2.iterations` | `200000` | PBKDF2 iteration count for deriving the KMS root key. Higher is stronger but slows unseal at startup; changing it after keys are written may break unsealing of existing data. |
| `kiok.kms.encrypt.internal.protocol` | `true` | When `true`, internal node-to-node NIO payloads are KMS-encrypted in transit. Set `false` only on a fully trusted network. Effective only when KMS is enabled. |
| `kiok.kms.internal.protocol.key.id` | `internal-protocol` | KMS key id used to encrypt/decrypt internal-protocol payloads. All nodes must agree on this id. |
| `kiok.kms.fetch.max.retries` | `60` | Worker state-fetch retry budget: attempts a worker makes to fetch KMS/IAM/connection/metadata snapshots from a ready master at startup before giving up. |
| `kiok.kms.fetch.retry.interval.ms` | `1000` | Delay (ms) between worker state-fetch retry attempts. |

## IAM

| Property | Default | Description |
|---|---|---|
| `kiok.iam.rocksdb.path` | `${kiok.base.data.dir}/iam` | RocksDB directory for the IAM store (users, roles, credentials). Persistent; contents are envelope-encrypted by KMS. |
| `kiok.iam.admin.user` | `admin` | Bootstrap admin username created on first startup if no users exist. |
| `kiok.iam.admin.password` | `admin` | Bootstrap admin password seeded on first startup. **Change this** in any real deployment (or reset later via the admin recovery socket). |
| `kiok.auth.password.hash.iterations` | `600000` | PBKDF2-HMAC-SHA256 iteration count for local passwords. The count travels inside each stored hash, so raising it does not invalidate existing passwords — a password is rewritten at the new cost on its owner's next successful login. Lower it only for tests. |

## Admin Recovery Socket

Used by `bin/kiok-cli.sh` (`ping`, `iam:reset-password`). Local Unix domain socket
only — never exposed on the network; the socket's mode `600` is the authentication.
See [Admin Password Recovery](admin-password-recovery.md).

| Property | Default | Description |
|---|---|---|
| `kiok.admin.socket.enabled` | `true` | Whether the master exposes the local recovery socket. `false` removes the local recovery path entirely. |
| `kiok.admin.socket.path` | `${kiok.base.data.dir}/admin.sock` | Filesystem path of the socket. Must be on a local filesystem that supports Unix domain sockets (not a networked mount); recreated on every master start. |
| `kiok.admin.socket.forward.timeout.ms` | `30000` | How long `kiok-cli iam:reset-password` on a **follower** waits for the leader to apply the forwarded reset. No leader, or no answer in time, makes the CLI exit 1 naming the leader; the leader discards a forwarded reset that reaches it after a third of this window. |
| `kiok.admin.socket.marker.file` | `master.socket` | Name of the file under `<kiok.home>/bin` where the master writes the socket path it actually bound to. `bin/kiok-cli.sh` prefers that published path over re-deriving one from this file, since `kiok.base.data.dir` can be overridden with `-D` at launch or edited after startup. Removed on shutdown. |
| `kiok.iam.audit.dir` | `${kiok.base.data.dir}/iam-audit` | Directory holding the append-only audit log of socket operations (`reset.log`, mode `600`). The plaintext password is never written there. |

## Single Sign-On (OIDC / SAML / LDAP)

Every key here can also be set from the console under **Settings → SSO**, which stores
it in the replicated metadata store and applies it on every master with no restart.
**Stored settings win over this file**: the file brings a cluster up, and the console is
how it is changed afterwards — if the file won, a console change would be reverted by
the next restart, silently. See [Single Sign-On](sso.md).

### Identity mapping (all three providers)

| Property | Default | Description |
|---|---|---|
| `kiok.sso.group.mappings` | *(empty)* | `idpGroup:localGroup,idpGroup2:localGroup2`. Empty uses provider group names as they are. Once set the mapping is **exhaustive** — a group not named here is dropped, so creating a group at the provider cannot grant access on this cluster by itself. |
| `kiok.sso.allow.unmapped.groups` | `false` | Whether an identity whose groups all map to nothing may still sign in. Off deliberately: such a session has no policies and is denied every action, so admitting it produces someone signed in who can do nothing. |
| `kiok.sso.federated.session.seconds` | `3600` | Lifetime of a federated session. Bounds how long access outlives a revocation at the provider, which this cluster is not told about. A federated session gets no refresh token for the same reason. |

### OpenID Connect

| Property | Default | Description |
|---|---|---|
| `kiok.sso.oidc.enabled` | `false` | Whether the console offers an OIDC button and the callback route accepts a code. |
| `kiok.sso.oidc.issuer` | *(empty)* | Issuer URL. Endpoints and the signing key set are read from its discovery document, so they are not configured individually. |
| `kiok.sso.oidc.client.id` | *(empty)* | Client id registered at the provider. |
| `kiok.sso.oidc.client.secret` | *(empty)* | Client secret. Redacted when the settings are read back through the API. |
| `kiok.sso.oidc.redirect.uri` | `http://localhost:8080/api/v1/auth/sso/oidc/callback` | Must match the registered redirect URI exactly, and must be the address browsers reach — the load balancer's, not one master's. |
| `kiok.sso.oidc.scopes` | `openid profile email` | Scopes requested. Deliberately excludes `groups`: it is not a standard scope, and a provider that does not define it rejects the whole authorization request with `invalid_scope`. |
| `kiok.sso.oidc.username.claim` | `preferred_username` | ID-token claim used as the caller's name. |
| `kiok.sso.oidc.groups.claim` | `groups` | ID-token claim carrying group membership. |
| `kiok.sso.oidc.audience` | *(empty)* | Expected audience; empty falls back to the client id. A token issued for another application is refused even though it is genuine and correctly signed. |

### SAML 2.0

| Property | Default | Description |
|---|---|---|
| `kiok.sso.saml.enabled` | `false` | Whether the console offers a SAML button and the ACS route accepts an assertion. |
| `kiok.sso.saml.idp.entity.id` | *(empty)* | Provider's entity ID. Filled automatically when its metadata is imported from the console. |
| `kiok.sso.saml.idp.sso.url` | *(empty)* | Provider's sign-on URL. Filled by metadata import. |
| `kiok.sso.saml.idp.certificate` | *(empty)* | Base64 certificate every assertion signature is verified against. Filled by metadata import. |
| `kiok.sso.saml.sp.entity.id` | `kiok` | This cluster's identity, as it appears in the SP metadata the provider imports. |
| `kiok.sso.saml.sp.acs.url` | `http://localhost:8080/api/v1/auth/sso/saml/acs` | Assertion Consumer Service URL — again the address browsers reach. |
| `kiok.sso.saml.sp.private.key` | *(empty)* | SP private key, for decrypting encrypted assertions and signing requests. Generated from the console; never returned by the API. |
| `kiok.sso.saml.sp.certificate` | *(empty)* | SP certificate matching that key, published in the SP metadata. |
| `kiok.sso.saml.nameid.format` | *(empty)* | Requested NameID format. Empty omits the request entirely and lets the provider issue what it is configured for — naming one breaks more integrations than it fixes. |
| `kiok.sso.saml.sign.requests` | `false` | Sign authentication requests. Needs the SP keypair above; re-import the SP metadata at the provider afterwards. |
| `kiok.sso.saml.username.attribute` | `uid` | Assertion attribute used as the caller's name; the NameID is the fallback. |
| `kiok.sso.saml.groups.attribute` | `groups` | Assertion attribute carrying group membership. |

### LDAP / Active Directory

| Property | Default | Description |
|---|---|---|
| `kiok.sso.ldap.enabled` | `false` | Whether directory credentials are accepted at `/api/v1/auth/sso/ldap/login` and at the ordinary login route. |
| `kiok.sso.ldap.url` | `ldap://ldap.example.com:389` | Directory URL. Use `ldaps://` or enable StartTLS below — otherwise the bind password crosses the network in the clear. |
| `kiok.sso.ldap.bind.dn` | *(empty)* | Service account that searches for user entries. Authentication is search **then** bind: a user's DN cannot be constructed, since Active Directory puts people under `CN=John Doe,OU=Staff,…` where neither component is the login name. |
| `kiok.sso.ldap.bind.password` | *(empty)* | Service account password. Redacted when read back through the API. |
| `kiok.sso.ldap.user.base.dn` | *(empty)* | Subtree searched for user entries. |
| `kiok.sso.ldap.user.filter` | `(uid={0})` | `{0}` is the login name, escaped per RFC 4515 before substitution. Active Directory usually wants `(sAMAccountName={0})`. |
| `kiok.sso.ldap.group.base.dn` | *(empty)* | Subtree searched for groups. |
| `kiok.sso.ldap.group.filter` | `(member={0})` | `{0}` is the user's DN. Membership is read from this search **and** from the user's `memberOf`, because directories disagree about which side records it. |
| `kiok.sso.ldap.group.name.attribute` | `cn` | Attribute taken as the group's name before mapping. |
| `kiok.sso.ldap.starttls` | `false` | Upgrade a plain `ldap://` connection with StartTLS. |

## Metadata (DAGs, runs, schedules)

| Property | Default | Description |
|---|---|---|
| `kiok.metadata.rocksdb.path` | `${kiok.base.data.dir}/metadata` | RocksDB directory storing DAG definitions, run history, task states, and schedules. Persistent. |
| `kiok.metadata.kms.key.id` | `metadata-encryption` | KMS key id used to envelope-encrypt the metadata store at rest. Effective when KMS is enabled. |

## Connections (git creds, S3 creds, etc.)

| Property | Default | Description |
|---|---|---|
| `kiok.connection.rocksdb.path` | `${kiok.base.data.dir}/connections` | RocksDB directory for the connection store (named git/S3 credentials referenced by DAGs/operators by id). Persistent; contents are KMS-encrypted. |
| `kiok.connection.kms.key.id` | `connection-encryption` | KMS key id used to envelope-encrypt the connection store at rest. |

## RPC Timeouts

| Property | Default | Description |
|---|---|---|
| `kiok.master.rpc.timeout.ms` | `30000` | Default timeout (ms) for master-level RPCs. |
| `kiok.internal.rpc.timeout.ms` | `10000` | Timeout (ms) for each internal node-to-node NIO request/response (state fetches, run assignments, metrics, leader pushes). Raise on slow/loaded networks. |

## Worker Health Check

| Property | Default | Description |
|---|---|---|
| `kiok.worker.health.check.interval.ms` | `10000` | Interval (ms) at which worker health/liveness is probed. |
| `kiok.worker.health.check.timeout.ms` | `5000` | Per-probe timeout (ms) before a health check counts as a failure. |
| `kiok.worker.health.max.consecutive.failures` | `3` | Consecutive failed health checks after which a worker is treated as unhealthy/dead and its work can be reassigned. |

## Scheduler

| Property | Default | Description |
|---|---|---|
| `kiok.scheduler.tick.interval.ms` | `1000` | Scheduler-loop tick interval (ms): how often pending schedules are evaluated and the run driver advances state. Lower is snappier but uses more CPU. |
| `kiok.scheduler.catchup.max.runs` | `24` | Upper bound on how many runs a single catch-up may create for one DAG after an outage. Only applies to DAGs with `catchup: true`. When the gap is larger, the **most recent** intervals are run and the older ones are dropped with a `WARN` naming the range &mdash; releasing an unbounded backlog at once is an outage of its own. See [Scheduler &amp; Triggers](scheduler.md#catchup-recovering-intervals-missed-during-an-outage). |
| `kiok.cluster.maintenance.retry.after.seconds` | `30` | How long a client is told to wait (`Retry-After`, seconds) before retrying a run trigger that was refused because the cluster is in maintenance mode. The window itself is a runtime switch stored in the replicated metadata store, not a property &mdash; toggle it from **Topology** in the admin UI or `POST /api/v1/admin/maintenance`. While it is on the scheduler creates no runs, pending runs are not dispatched, git sync does not register DAGs, and manual triggers are refused; runs already executing are not killed and cancel stays available. See [Cluster Maintenance Mode](cluster-maintenance.md). |
| `kiok.scheduler.max.global.concurrency` | `100` | Upper bound on globally concurrent task assignments cluster-wide, independent of per-worker slots. |
| `kiok.scheduler.default.task.timeout.ms` | `1800000` | Default per-task execution timeout (ms; 30 min) applied when a DAG/task sets no timeout of its own. |

## Git Sync

When enabled, the leader periodically pulls DAG repositories so DAG definitions can be managed in git.

| Property | Default | Description |
|---|---|---|
| `kiok.gitsync.enabled` | `false` | When `true`, the leader runs the git-sync loop pulling DAG repositories. When `false` nothing is pulled, **Sync now** (`POST /api/v1/admin/gitsync/sync`) is refused with `409`, and repositories can still be registered. See [Git Sync](git-sync.md#turning-it-on). |
| `kiok.gitsync.interval.ms` | `60000` | Interval (ms) between git pulls when git sync is enabled. |
| `kiok.gitsync.python.compile.timeout.ms` | `60000` | Limit (ms) for compiling one Python DAG file of a synced repository. A file that runs out is reported as a compile error of that file; the other files are still synced. |
| `kiok.gitsync.repos` | *(empty)* | **Optional, read once.** Seeds the repository list when a leader finds none stored; afterwards repositories are managed in the admin UI / API and this value is ignored. Comma-separated entries `<name>|<url>|<ref>|<subpath>|<credentialConnectionId>` (only name and url required; `ref` may be `tag:<name>`). Without a credential connection id, a connection named `<name>` is used if it exists. See [Git Sync](git-sync.md#seeding-from-kiokproperties). |
| `kiok.gitsync.checkout.dir` | `${kiok.base.data.dir}/gitsync` | Local directory where synced repositories are checked out. |

## Job Logs

Per-task logs buffer on the worker and leader, then optionally archive to S3.

| Property | Default | Description |
|---|---|---|
| `kiok.joblog.temp.rocksdb.path` | `${kiok.base.data.dir}/joblog-temp` | RocksDB temp directory on the leader where per-task log bytes buffer before being flushed to S3. |
| `kiok.joblog.flush.interval.ms` | `10000` | Interval (ms) at which the leader flushes buffered log parts to S3 via multipart upload (a final flush also occurs on task completion). |
| `kiok.joblog.s3.endpoint` | *(blank)* | **Optional.** S3 endpoint for archived logs. Leave blank to disable S3 archival. |
| `kiok.joblog.s3.region` | `us-east-1` | **Optional.** S3 region for archived logs. |
| `kiok.joblog.s3.bucket` | *(blank)* | **Optional.** S3 bucket for archived logs (the shipped file's commented example is `kiok-joblogs`). Blank disables S3 archival. |
| `kiok.joblog.s3.prefix` | `joblogs` | Key prefix (folder) under the bucket where job logs are written. |
| `kiok.joblog.s3.path.style` | `false` | **Optional.** Use path-style addressing for non-AWS / MinIO-style endpoints. |
| `kiok.joblog.s3.access.key` | *(blank)* | **Optional.** S3 access key for log archival. |
| `kiok.joblog.s3.secret.key` | *(blank)* | **Optional.** S3 secret key for log archival. |
| `kiok.joblog.worker.batch.bytes` | `65536` | Worker-side max in-flight log bytes (64 KiB) accumulated for a task before force-pushing to the leader. |
| `kiok.joblog.worker.batch.interval.ms` | `2000` | Worker-side max time (ms) to hold buffered task log bytes before pushing to the leader even if the byte threshold is not met. |
| `kiok.joblog.kms.key.id` | `joblog-encryption` | KMS key id used to envelope-encrypt archived job logs at rest in S3. |

## Backup

Backup of metadata/KMS/IAM/connection/job-log state to S3 — on demand or on a cron schedule (see [Backup &amp; Restore](backup.md)) — to the job-log S3 target under a separate prefix, or to a stored S3 connection.

| Property | Default | Description |
|---|---|---|
| `kiok.backup.enabled` | `false` | Initial default only — the live on/off toggle is persisted in the metadata store and changed at runtime from the admin UI, not by editing this file. |
| `kiok.backup.s3.prefix` | `backups` | Key prefix (folder) under the shared bucket where backup objects are written. |
| `kiok.backup.kms.key.id` | `backup-encryption` | KMS key id used to envelope-encrypt the backed-up stores at rest. The keystore itself (`kms.bin`) is sealed with the master key, so a backup restores onto a new cluster with the same `KIOK_MASTER_KEY`. |

The schedule, the S3 target and [retention](backup.md#retention) (keep the newest *N* / delete older than *D* days, both `0` = no limit by default) have no keys here: they are set on the Backup &amp; Restore page and stored in the replicated metadata store.

## Logging

| Property | Default | Description |
|---|---|---|
| `kiok.log.path` | `${user.dir}/logs` | Directory for log output. Also read directly as a `-Dkiok.log.path` system property when configuring logging. |
| `kiok.log.file.name` | `kiok.log` | Application log file name; must match what `logback.xml` expects. |
| `kiok.log.output.name` | *(unset)* | **Optional.** Per-role log file base name (e.g. `master` vs `worker`) so co-located processes write to distinct files. |

## Admin

| Property | Default | Description |
|---|---|---|
| `kiok.admin.token.access.expiry.ms` | `900000` | Lifetime (ms; 15 min) of issued JWT access tokens for the admin API. Shorter is more secure but refreshes more often. |
| `kiok.admin.token.refresh.expiry.ms` | `86400000` | Lifetime (ms; 24 h) of issued JWT refresh tokens — how long a session can be silently renewed before re-login. |
| `kiok.admin.http.max.content.size.bytes` | `10485760` | Maximum admin HTTP request body size (10 MiB). Raise to upload large DAG bundles via HTTP. |
| `kiok.admin.forward.timeout.ms` | `30000` | Per-request HTTP timeout (ms) when a follower master transparently forwards a write to the current leader. Must comfortably exceed the leader's processing time. |

## Metrics Collector

| Property | Default | Description |
|---|---|---|
| `kiok.metrics.collect.interval.seconds` | `10` | Period (seconds) at which the master snapshots local + remote node metrics over the internal protocol. |
| `kiok.metrics.retention.seconds` | `3600` | Retention window (seconds; 1 h) for the in-memory sliding metrics history. Larger keeps more history at more memory. |

## S3 Multipart

| Property | Default | Description |
|---|---|---|
| `kiok.s3.multipart.part.size.bytes` | `8388608` | Part size (bytes; 8 MiB) for S3 multipart uploads used by both job-log archival and backups. Must be ≥ 5 MiB (S3's minimum); smaller values are rejected by S3. |

## Task: HTTP runner

| Property | Default | Description |
|---|---|---|
| `kiok.task.http.connect.timeout.ms` | `10000` | TCP connect timeout (ms) for the HTTP task runner. Bounds only connection establishment; the overall request is still bounded by the DAG/task execution timeout. |
| `kiok.task.http.request.timeout.ms` | `0` | Limit (ms) of one control request a `trino`, `ontul` or `livy` task makes: submit, status poll, log fetch, cancel. `0` keeps each call's built-in limit (10 to 30 seconds). Raise it when the engine answers slowly under load: a status poll that runs out is retried at the next poll interval, a submit that runs out fails the task. It does not bound the task itself (that is the task timeout). |
| `kiok.task.ontul.dq.settle.timeout.ms` | `60000` | [Ontul data quality gate](ontul-data-quality.md): Ontul decides a run's status first, then copies the violating rows to the quarantine table, and only then marks the run finished. The gate waits for that mark; this is how long (ms) it waits after it has seen the verdict before judging the run as it is. |
| `kiok.task.ssl.trust.store` | *(empty)* | Worker-wide trust store (PEM / JKS / PKCS12) for HTTPS `trino`, `ontul`, `livy` and `http` tasks, so tasks need no `<prefix>.ssl.trustStore`. Trusted in addition to the JVM's default CAs; host names are still verified; a task's own `ssl.*` keys override it. Read on the workers. Env `KIOK_TASK_SSL_TRUST_STORE`. |
| `kiok.task.ssl.trust.store.password` | *(empty)* | Password of a JKS / PKCS12 default trust store. Env `KIOK_TASK_SSL_TRUST_STORE_PASSWORD`. |
| `kiok.task.ssl.trust.store.type` | *(empty = detect)* | `PEM` / `JKS` / `PKCS12`. |

## Python (shell + python task execution)

| Property | Default | Description |
|---|---|---|
| `kiok.python.path` | `python3` | Path to the Python interpreter used to run python tasks and compile python DAGs. May be a bare command on `PATH` or an absolute path. |
| `kiok.python.lib.dir` | `lib/python` | Directory containing the bundled Python SDK used when compiling python DAGs to a DagSpec. |

## Client / SDK properties (`kiok.user.*`)

These carry the caller's credentials/identity and are supplied by **clients** — the Java SDK, Python SDK, and `submit.sh` — at submit time via `-D` system properties or environment variables. They are **not** read from the server-side `kiok.properties` and are listed here for reference only. All are **optional** (supply whichever your authentication method requires).

| Property | Default | Description |
|---|---|---|
| `kiok.user.accessKey` | *(unset)* | **Optional.** Client access key for access-key/secret-key authentication. |
| `kiok.user.secretKey` | *(unset)* | **Optional.** Client secret key paired with the access key. |
| `kiok.user.token` | *(unset)* | **Optional.** Client JWT bearer token. |
| `kiok.user.stsToken` | *(unset)* | **Optional.** Client STS / session token. |
