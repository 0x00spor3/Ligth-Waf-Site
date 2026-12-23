---
layout: ../../layouts/DocsLayout.astro
title: "Configuration"
description: "The Light WAF core configuration reference — proxy and backend, TLS, scoring and the block threshold, rate limiting, client-IP resolution, request limits and the request-body budget, inspection threads, detection modules, CRS rules, WASM plugins and the resilience posture."
---

<!-- SPDX-FileCopyrightText: 2026 0x00spor3
     SPDX-License-Identifier: Apache-2.0 -->

# Configuration

<p class="lede">The proxy reads one TOML file (<code>--config</code>). This page covers the core sections, read by both the <code>waf</code> and the <code>waf-enterprise</code> binary. The <code>[enterprise.*]</code> tables are on <a href="/docs/components">At-scale components</a>.</p>

The core sections are `[proxy]`, `[tls]`, `[waf]`, `[rate_limit]`, `[network]`, `[limits]`,
`[inspection]`, `[resilience]` and `[modules.*]`. The component tables live in the same file. The repository's
[`examples/`](https://github.com/0x00spor3/Light-WAF/tree/main/examples) folder has complete,
commented profiles — from *detection-only* to *strict*, behind a CDN, JSON APIs.

## Proxy & backend

```toml
[proxy]
listen  = "0.0.0.0:8080"          # where the WAF accepts client traffic
backend = "http://127.0.0.1:8000" # your origin; the WAF forwards allowed requests here
```

## TLS

TLS termination is **off by default** — the listener serves cleartext (HTTP/1.1 + h2c). When you turn
it on, the listener serves **only** TLS on that port (no cleartext fallback), and an unreadable
certificate at boot is **fatal** (fail-closed, never a silent downgrade).

```toml
[tls]
enabled   = true
cert_path = "/etc/waf/tls/cert.pem"   # PEM chain, leaf first
key_path  = "/etc/waf/tls/key.pem"    # PKCS#8 / PKCS#1 / SEC1
alpn      = ["h2", "http/1.1"]
```

Automatic certificates (ACME) and client-certificate authentication (mTLS) are provided by the
[managed TLS component](/docs/components#managed-tls).

## Detection & the block threshold

```toml
[waf]
mode            = "blocking"   # "blocking" (enforce) | "detection-only" (observe and log)
block_threshold = 5            # deny when the anomaly score reaches this
paranoia_level  = 1            # 1..=4 — higher activates more (and noisier) rules
```

### Severity scores

This table maps each rule's severity to the points it adds to the score. **This, together with
`block_threshold`, is your main tuning surface** (see [Concepts](/docs/concepts#points-come-from-severity)).

```toml
[waf.severity_scores]
critical = 6   # a single critical (6) blocks on its own at threshold 5
error    = 4
warning  = 3   # two warnings (3+3) also block
notice   = 2   # a lone notice never blocks
```

To make the WAF stricter, lower `block_threshold` or raise severities. To reduce false positives on a
noisy rule class, lower that severity so it only contributes in combination.

## Rate limiting

An L7 token bucket applied at connection time, keyed per client.

```toml
[rate_limit]
enabled          = true
key              = "client_ip"
requests         = 100        # tokens per window
window_seconds   = 60
burst            = 100        # bucket capacity (default = requests)
action           = "block"    # "block" → 429 | "score" → add `score` points instead
score            = 5          # points when action = "score"
max_tracked_keys = 100000     # memory cap; idle buckets are swept
```

`[rate_limit]` sets the **policy** (capacity/refill). *Where* the bucket state lives — single-node
memory or a cluster-wide Redis — is decided by the
[Redis state component](/docs/components#cluster-wide-rate-limiting).

## Client-IP resolution

The client IP is derived **once** and reused by rate limiting, logging, and reputation. It is
fail-safe: with `trusted_proxies` empty, the `X-Forwarded-For` header is **always ignored** and the
peer socket address is used — an unconfigured deploy cannot be spoofed.

```toml
[network]
trusted_proxies  = ["10.0.0.0/8", "::1"]   # CIDRs of YOUR proxies/LBs/CDNs
client_ip_header = "X-Forwarded-For"
trusted_hops     = 1                        # hops to trust counting from the RIGHT (never the first IP)
```

> If your WAF sits behind a load balancer or CDN and you do **not** set `trusted_proxies`, every
> request appears to come from the LB's IP — and per-IP rate limiting throttles everyone together.
> Set `trusted_proxies` to your infrastructure's ranges.

## Request limits

Structural caps that reject malformed or oversized requests before content inspection (a `rejected`
verdict).

```toml
[limits]
max_body_size   = 1048576   # 1 MiB
max_header_size = 8192      # per header
max_headers     = 100
max_params      = 100
max_cookies     = 50
max_json_depth  = 20
```

The body is read up to `max_body_size` and no further. A larger one gets a 400 under
`on_parser_limit = "fail_closed"` (the default), or is streamed to the backend uninspected under
`"fail_open"`; it is never held in memory whole. Inspection cost grows with the body: where no
endpoint needs large bodies, a lower `max_body_size` lowers the worst case in proportion.

### Request bodies in flight: the budget and the pace

A body is read whole before it is inspected, so every request with a body holds memory until it is
forwarded. Without a bound across requests, one client holding many unfinished bodies (h2 lets it
open dozens of streams per connection) could make the WAF use `connections x streams x
max_body_size` and get it OOM-killed. These limits are on by default:

```toml
[limits]
# body_budget_bytes          = 268435456 # absent = automatic (below); 0 = no budget
body_budget_per_client_bytes = 0         # 0 = off; see below before enabling
body_budget_wait_ms          = 2000      # longest total wait for room in the budget
body_min_rate_bytes_per_s    = 4096      # 0 = no minimum rate
body_min_rate_grace_ms       = 5000      # before the rate is checked
body_pressure_min_rate_bytes_per_s = 32768 # while a request waits for room; 0 = off
body_idle_timeout_ms         = 30000     # longest silence between two body frames; 0 = none
body_first_byte_timeout_ms   = 2000      # h1: longest wait for a body's first byte; 0 = none
header_read_timeout_ms       = 30000     # h1 request head, and idle keep-alive; 0 = none
h2_max_concurrent_streams    = 100       # per h2 connection
```

- **The budget** bounds the request-body bytes the whole process holds: being read, waiting for an
  inspection thread, being forwarded. A body is charged as its bytes arrive. An HTTP/1 body is
  also charged the next chunk before it is read: 64 KiB, the most one read of a client
  connection hands over (never more than what is left of a declared length), so a request that
  waits for room holds no chunk of its body it has not paid for. An h2 body is charged each frame once it has
  it, with no advance: a stream that sends no data holds nothing.
  - When the budget stays full for `body_budget_wait_ms` (counted over the whole body):
    `mode = "blocking"` answers **503** with `Retry-After: 1` and forwards nothing;
    `mode = "detection-only"` forwards the request **without inspection**, its body streamed
    (what was read, then the rest as it arrives), with a warning. Never a 503 in detection-only.
  - Requests without a body (GET, HEAD) never touch it.
  - **Sizing.** Absent, the budget is a quarter of the container's memory limit, at most 256 MiB,
    read from the cgroup at startup (v2 `memory.max`, v1 `memory.limit_in_bytes`); with no limit
    found (none set, or not Linux) it is 256 MiB. It is never below `max_body_size + 1`. The
    startup log line `request-body budget` gives the value and where it came from, and warns when
    it is above half the container limit. To set it yourself: the memory the container can give
    to bodies in flight, about a quarter of its limit, and room for as many bodies of
    `max_body_size` as you expect large uploads at once (256 MiB = 256 bodies of 1 MiB, but only
    2 of 100 MiB: raise it, and the container limit, with `max_body_size`). The startup log warns
    when the budget holds fewer than 16 bodies of `max_body_size`.
  - A value between 1 and `max_body_size` is refused at load. The size is fixed at startup (a
    reload logs a warning and keeps it), and a reload that raises `max_body_size` to the budget
    or above is refused, the running configuration kept: such bodies could never get room.
- **The pace** frees the budget from clients that stop sending. After `body_min_rate_grace_ms`, a
  body must have arrived at an average of `body_min_rate_bytes_per_s` since it started, and no two
  frames may be more than `body_idle_timeout_ms` apart. The first byte of an HTTP/1 body must come
  within `body_first_byte_timeout_ms` of its head. Time spent waiting for the budget does not
  count. A body too slow gets **408** in blocking mode (nothing forwarded); in detection-only it is
  forwarded uninspected and the rest streamed.
  - It is an average, not a total time: a legitimate upload at the minimum rate always completes,
    whatever `max_body_size` (measured with a 32 KiB/s minimum: a 100 MiB upload at 35.5 KiB/s
    took 48 minutes and passed).
  - The defaults are lenient on purpose: 4 KiB/s (32 kbit/s), 30 s of silence. The trade-off: a
    lower rate makes holding the budget cheaper. Holding it with bodies costs about `budget x rate
    / max_body_size` of upload bandwidth, in proportion to the rate (measured with the minimum
    rate alone: 378 KiB/s of 1 MiB bodies, each held 256 s, kept a 64 MiB budget full). With a
    large `max_body_size` that cost falls: see the per-client share.
  - What remains without a connection limit: request heads that declare a body and send one byte
    of it hold their read credit until the grace period ends, so enough of them, renewed often
    enough (about `budget / 64 KiB / grace` requests per second), keep the budget full (measured,
    64 MiB budget: 1100 connections, 223 requests/s, 22 KiB/s kept it nearly full, and 34 to 39
    of 60 legitimate uploads passed). Heads with no body byte are cut after
    `body_first_byte_timeout_ms` (measured: 500 requests/s from 1100 connections held 63 MiB on
    average, and 60 of 60 uploads passed).
  - **Streaming clients** (a body sent with long pauses, gRPC client streaming): bodies are read
    whole before inspection, so such requests are subject to the pace. Turn the rate off
    (`body_min_rate_bytes_per_s = 0`), and the pressure rate (`body_pressure_min_rate_bytes_per_s
    = 0`), raise `body_idle_timeout_ms` to the longest pause, and keep the budget: it still bounds
    what they hold.
- **The pace under pressure** makes holding the budget expensive without cutting slow links when
  nothing is at stake. While at least one request waits for room in the budget, the body that
  holds budget at the lowest average rate since it started is cut, if that rate is under
  `body_pressure_min_rate_bytes_per_s` and its grace period (`body_min_rate_grace_ms`) is over:
  **408** in blocking mode, the rest streamed uninspected in detection-only (its room is freed
  once what it had read is handed to the backend). One body at a time, as many as the waiting
  requests need. A body read whole (waiting for inspection, being inspected or forwarded) is
  never cut. Metric: `reason="pressure"`; each cut is logged (`request-body budget under
  pressure`, with the rate, then the request's 408 or uninspected warning).
  - **The trade-off.** Without anyone waiting, nothing changes: a legitimate upload slower than
    the pressure rate but above the minimum rate completes (measured: 300 KB at 8, 16, 24 and 40
    KiB/s, all 200). When the budget is full and others wait, such an upload can lose its place
    to them: it is the slowest body, so it is cut first. An HTTP/1 body stays paid 64 KiB ahead of
    what it received, so it needs new room as it reads, and `body_budget_wait_ms` counts over the
    whole body: in a budget kept full, a slow upload gets 503 for no room, whatever its rate
    (measured: 300 KB at 8, 16 and 40 KiB/s during the attack below, the attacker sending
    2010 KiB/s, all 503 within 7 s). This is a known limit. A
    higher pressure rate makes the attack dearer and cuts faster links under load; 0 turns it
    off.
  - **What it costs an attacker** (measured, 64 MiB budget, `max_body_size` 1 MiB, 64
    connections each sending a 1 MiB body but its last bytes, then holding it, and reconnecting
    when cut, while legitimate 300 KB uploads came at 2/s for 480 s): with the pressure rate,
    960 of 960 uploads passed (p50 0.19 s), and the attacker had to send 2010 KiB/s to keep the
    budget full, each body cut after 32 s; without it (minimum rate only), 13 of 960 passed and
    378 KiB/s was enough. An attacker that gives each body up after 28 s, before it can be cut,
    and starts another still denies (103 of 960 passed), for 2394 KiB/s. In general about
    `budget x pressure_rate / max_body_size`.
- **The per-client share** (off by default) is the most one client may hold of the budget, the
  client being the IP resolved with `[network]` (an IPv6 client by its /64: one subscriber usually
  has a whole /64). A client over it gets 503 at once (detection-only:
  forwarded uninspected); others are not affected. At least `max_body_size + 1`. **Enable it only
  with `[network] trusted_proxies` set when the WAF is behind a load balancer or CDN**: otherwise
  every client is the load balancer's IP and they all share one share.
- **Memory outside the budget, and container size.** The budget counts body bytes, not the WAF's
  memory. Each connection that sends a body costs more: the WAF's own memory beyond the bytes
  charged (hyper's read buffers, connection state, memory the allocator keeps after refused
  connections; measured: 160 to 190 KiB per connection 25 s into an attack of 32 to 256
  connections, 280 to 320 KiB at the end of the 90 s runs below), and the kernel's socket
  buffers of the connections waiting for room, which the container's memory limit counts too.
  So a container survives only so many such connections. Measured with the automatic budget,
  `max_body_size` 1 MiB, two CPUs, and an attacker whose HTTP/1 connections each send a 1 MiB
  body but its last bytes and hold it, reconnecting when refused or cut, for 90 s; "sustained"
  is the largest number with no OOM kill in 2 runs of 2:

  | Container memory limit | Automatic budget | Connections sustained | OOM-killed | At the sustained number, peak `anon` / `sock` |
  |---|---|---|---|---|
  | 256 MiB | 64 MiB | 208 | 224 | 136-141 MiB / 113-114 MiB |
  | 512 MiB | 128 MiB | 448 | 480 | 254-264 MiB / 256-283 MiB |
  | 1 GiB | 256 MiB | 1088 | 1152 in 1 run of 2, 1280, 1536 in 1 run of 2, 2048 | 577-584 MiB / 448-500 MiB |

  These are what this attacker reached on one host, not a guarantee: a faster attacker fills the
  socket buffers sooner. **Until the WAF has its own connection limit, limit concurrent
  connections on the load balancer in front of it**, per client and in total, well below the row
  of its container size, leaving room for legitimate traffic.
- **Connections.** `header_read_timeout_ms` closes an HTTP/1 connection whose request head is not
  complete in time (slowloris), and a keep-alive connection idle for as long between two requests.
  `h2_max_concurrent_streams` is announced to h2 clients (RFC 9113 recommends at least 100); it is
  fixed at startup. A cleartext connection that sends nothing at all is closed by the same timeout.
  An unfinished TLS handshake and an idle h2 connection are not timed out yet. Each connection also
  takes a file descriptor: see [Open files and connections](/docs/operations#open-files-and-connections).
- Metrics: `waf_body_budget_bytes`, `waf_body_budget_in_use_bytes`,
  `waf_body_rejected_total{reason="budget|client_share|min_rate|idle|first_byte|pressure", action="rejected|skipped"}`;
  the 503s count as `waf_requests_total{decision="overloaded"}`, the 408s as `bad_request`.

## Inspection threads

Inspecting a request costs CPU in proportion to its size: microseconds for an ordinary request, up
to about 0.3 s for a hostile 1 MiB body. Small requests are inspected inline; larger ones on a
bounded set of threads, so that a few expensive bodies cannot delay everything else (health probes
included). On by default; the defaults need no tuning.

```toml
[inspection]
pool_threads     = 0       # large lane: 0 = one thread per CPU
medium_threads   = 0       # medium lane: 0 = half the large lane, at least 1
inline_max_bytes = 4096    # up to this many inspected bytes: inline, no handoff
large_min_bytes  = 65536   # from this size: the large lane; in between: the medium lane
queue_timeout_ms = 2000    # longest wait for a thread
max_queue        = 256     # requests waiting per lane; the next one is refused at once
```

- *Inspected bytes* are path + query + headers + body, as received.
- Two lanes keep a form of a few dozen KB from queuing behind 1 MiB uploads.
- When a lane stays full (the wait expires, or `max_queue` requests already wait):
  - `mode = "blocking"`: **503** with `Retry-After: 1`. The request is never forwarded
    uninspected: that would let anyone switch the WAF off by sending a few large bodies first.
  - `mode = "detection-only"`: the request is forwarded **without inspection**, with the warning
    `inspection skipped` in the log. Never a 503.
- Under such a load, large legitimate uploads wait with the attacker's bodies and can get the 503;
  small and medium requests are not affected.
- Every value is valid. `queue_timeout_ms = 0` or `max_queue = 0`: never wait.
  `inline_max_bytes` at or above `large_min_bytes`: a single lane. A very large
  `inline_max_bytes` inspects everything inline, as earlier releases did — not recommended.
- Thread counts take effect at startup (a reload logs a warning and keeps them); the other values
  follow a reload.
- Metrics: `waf_inspection_queue_depth`, `waf_inspection_in_flight`, `waf_inspection_threads`,
  `waf_inspection_queue_wait_seconds` (all per `lane`), `waf_inspection_rejected_total{lane,
  reason="timeout|queue_full", action="rejected|skipped"}`, `waf_inspection_inline_total`, and
  `waf_requests_total{decision="overloaded"}` for the 503s.

## Detection modules

Native rule modules, each toggled on its own table. All are on by default in the sample config. They
contribute to the anomaly score by severity — none blocks unilaterally. See the
[module catalogue](/docs/modules) for what each one catches.

```toml
[modules.sqli]
enabled = true

[modules.xss]
enabled = true

# …and likewise: path_traversal, rce, lfi_rfi, ssrf, ldap, nosql, mail, ssti,
#   scanner, ssi, xxe, header_injection, request_smuggling
```

### Structural protocol protections (opt-in)

GraphQL and gRPC caps guard the **shape** of an operation (depth/aliases/fields/batch), not its
content — like `request_smuggling`. They are endpoint-specific, so they default off and need tuning.

```toml
[modules.graphql]
enabled             = false
paths               = ["/graphql"]
max_depth           = 15
max_aliases         = 30
max_fields          = 1000
max_directives      = 50
max_batch           = 10
block_introspection = false        # true → __schema/__type return 403

[modules.grpc]
enabled           = false
max_message_bytes = 4194304        # 4 MiB
max_fields        = 4096
max_depth         = 16
on_compressed     = "reject"       # opaque compressed payload: "reject" | "passthrough"
```

To validate operations against your app's real schema (unknown fields, types, methods), add
[schema enforcement](/docs/components#graphql--grpc-schema-enforcement).

## CRS rules

The CRS engine loads SecRule `.conf` files — OWASP CRS or your own. A boot-time report lists any
rules skipped as outside the supported subset. This is also the file the
[node agent](/docs/rule-management) manages when you use governed rule management.

```toml
[modules.crs]
enabled = true
files   = ["/etc/waf/managed.conf"]   # one or more SecRule .conf files
```

## WASM plugins

The Proxy-Wasm runtime loads `.wasm` filters as detection modules, with per-request fuel and memory
caps and a fail-closed posture. A plugin that fails to compile is logged and skipped at boot.

```toml
[modules.wasm]
enabled = true

[[modules.wasm.plugins]]
path   = "/etc/waf/denylist.wasm"
config = "block=/admin"            # optional, passed to the plugin
```

To accept only plugins signed with a key you trust, use
[signed WASM plugins](/docs/components#signed-wasm-plugins).

## Resilience

Explicit posture for when the **WAF itself** is in trouble — see also
[Operations](/docs/operations#resilience-posture).

```toml
[resilience]
on_upstream_error   = "fail_closed"   # origin down/timeout → 502 (closed) | 503 (open, retryable)
on_internal_error   = "fail_open"     # a module panic must not take down the site
on_config_error     = "fail_open"     # a bad reload → keep last-good config
on_parser_limit     = "fail_closed"   # normalization failed → 400 (closed) | forward un-inspected (open)
upstream_timeout_ms = 30000
```
