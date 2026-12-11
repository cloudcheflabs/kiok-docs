# Network &amp; Internal Communication

kiok cleanly separates its two kinds of traffic onto two surfaces.

## Admin HTTP

A single HTTP port (default 8080) on the Master serves the Admin UI, the JWT-authenticated REST API, and the `/healthz` / `/readyz` probes. This is the **only** HTTP surface in the cluster — clients, the SDKs, and `submit.sh` all talk to it.

## Internal protocol

All inter-node traffic — leader state fan-out, run assignment, task status, and log streaming — runs over a custom **NIO protocol** on dedicated internal ports (default 19999 for Masters, 19998 for Workers), never over HTTP.

- Lightweight, concurrent request/reply between nodes, designed for low overhead at high fan-out.
- Optionally **KMS-encrypted** end to end (`kiok.kms.encrypt.internal.protocol`), so cluster traffic is protected on untrusted networks.
- Separated from the admin port so cluster coordination never contends with API or UI traffic.

### What reaches the internal ports

The internal ports are for the cluster's own nodes. Keep them reachable **only from the other kiok nodes** (firewall or security group), and do not point health probes, load balancers or browsers at them — use the admin port's `/healthz` and `/readyz` for that.

**Who a node listens to.** With internal encryption on (`kiok.kms.enabled` and `kiok.kms.encrypt.internal.protocol`, both `true` by default), every node encrypts what it sends with the cluster's internal-protocol key, and from 1.1.0 every node **acts only on requests that arrive encrypted with that key**. A request that is not, or that cannot be decrypted, is answered with an error, its connection is closed, and the node logs:

```text
WARN  InternalNioServer - Refused DAG_RUN_ASSIGN from /10.0.0.9:51234: not encrypted with this cluster's internal-protocol key
```

Nothing is run or changed for it. A few requests are answered without the key because they have to be: health and readiness checks, the KMS key exchange (the keystore it carries is sealed with the master key), requests that only read state (their answers are encrypted) and the git sync trigger. A captured, encrypted request can still be sent again — one more reason to keep the ports closed to everything but the nodes.

If internal encryption is turned off, nothing on the internal port tells a node of the cluster from anyone else: a node then accepts every request, including the ones that run tasks or replace users, and says so in a `WARN` at startup. Leave it on.

!!! warning "Before 1.1.0"
    A 1.0.0 node handles a request that is simply not encrypted like any other, even with internal encryption on. Anyone who can reach an internal port can have a Worker run commands as the account kiok runs under, or replace the users on a Master, without any key. On 1.0.0 the only protection is the network: close the internal ports to everything but the kiok nodes, and upgrade.

A node protects itself from bytes that are not the protocol. Each message announces its length first; a length shorter than a message header or longer than `kiok.internal.nio.max.frame.bytes` (default 64 MiB) closes that one connection and writes a `WARN` naming the sender and the length:

```text
WARN  InternalNioServer - Closing internal connection from /10.0.0.9:51234: invalid frame length 1195725856 (allowed 11..67108864 bytes; not the kiok internal protocol, or kiok.internal.nio.max.frame.bytes is too small)
```

Nothing else is affected: the other connections, the node and the cluster keep working. `1195725856` is what an HTTP request looks like when read as a length (`GET `), the usual sign of a probe or a browser aimed at the internal port. A Master's `/readyz` also answers `503` if its internal server is ever not running.

!!! warning "Upgrade from 1.0.0"
    Before 1.1.0 a single HTTP request to an internal port (for example `curl http://<node>:19999/`) made the node try to allocate about 1.1 GB, and the resulting `OutOfMemoryError` stopped the thread that serves the internal port while the process stayed up and registered. Other nodes then timed out connecting to it and requests such as registering a DAG hung. If a `.out` log of a 1.0.0 node shows `Exception in thread "internal-nio-server" java.lang.OutOfMemoryError`, restart that node and upgrade.

## Tunables

RPC timeouts (`kiok.master.rpc.timeout.ms`, `kiok.internal.rpc.timeout.ms`) and Worker health-check intervals (`kiok.worker.health.*`) are configurable for throughput- or latency-sensitive deployments.
