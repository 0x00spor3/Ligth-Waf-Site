---
layout: ../../layouts/BlogLayout.astro
title: "Light WAF 1.0.10: twenty seconds for one request, and a limit checked too late"
description: "1.0.10 is a security release. One crafted request could cost 20 seconds of CPU, and one oversized body could exhaust the memory of the process. What happened, how it was fixed, and which new defaults to check before you upgrade."
date: "2026-12-21"
author: "0x00spor3"
---

<!-- SPDX-FileCopyrightText: 2026 0x00spor3
     SPDX-License-Identifier: Apache-2.0 -->

# Light WAF 1.0.10: twenty seconds for one request, and a limit checked too late

<p class="lede">1.0.10 is a security release about availability. With the default configuration, any client
could keep the WAF busy for 20 seconds with one request, or get it killed for lack of memory with another.
Every deployment should upgrade. The release also changes some defaults, so read the last section first if
your clients upload slowly.</p>

> **Affected:** every release up to 1.0.9 · **fixed in 1.0.10.** Two advisories, both rated High (7.5):
> [GHSA-fhf7-9w55-9525](https://github.com/0x00spor3/Light-WAF/security/advisories/GHSA-fhf7-9w55-9525)
> (CPU) and
> [GHSA-9cqr-hcgx-75j4](https://github.com/0x00spor3/Light-WAF/security/advisories/GHSA-9cqr-hcgx-75j4)
> (memory). Neither lets an attack past the detection. We found both internally.

## 1. No rule is slow alone

This is the third time we write about the same cliff. Light WAF uses the linear-time `regex` engine, and
its fast path is a lazy DFA: it builds its states while it reads, and keeps them in a cache of fixed size.
When the cache overflows too often, the engine falls back to one about 1000 times slower. In
[1.0.6](/blog/light-waf-1-0-6) the cause was the size of the cache, in [1.0.9](/blog/light-waf-1-0-9) the
Unicode word boundary. This time it was the rules together.

The prefilter compiled all its rules into one automaton, and each module did the same with its own. A state
of that automaton records how far *every* rule has got. Many rules, once started, stay half-matched for a
long time. A body that mixes the short tokens they look for leaves many of them half-way at once, in a
combination never seen before, at almost every byte. Each rule, tested alone, was fast.

We measured the worst 1 MB body we found on the container image, with two CPUs:

| Paranoia level | 1.0.9 | 1.0.10 |
|---|---:|---:|
| 1 | 18.4 s | 0.12 s |
| 2 | 18.8 s | 0.12 s |
| 3 | 19.8 s | 0.12 s |

The damage also outlived the request. The overflowed cache was kept and reused, so an ordinary 1 MB
request right after a hostile one took 2.1 s at paranoia level 1, instead of 0.04 s.

**Fix.** The rules are now split into small groups, each with its own automaton, chosen so that hostile
input does not overflow any of them. If one overflows anyway, its patterns are scanned one by one, with the
same result. A cache that has overflowed is thrown away.

The worst body we found for the *new* version costs 0.22 s. Ordinary text gained too: prose and source code
also overflowed the old cache, and the prefilter now reads them at 14–23 ms per MB at paranoia level 1,
down from 265.

A new test generates hostile bodies from the rules themselves, and fails if a group overflows. So the next
rule we add cannot quietly bring the problem back.

## 2. A slow request should be slow alone

Even a fair cost can be paid in the wrong place. Inspection ran on the async workers, one per CPU, the same
threads that accept connections and answer health probes. A few expensive bodies were enough to make
everyone wait.

Now only small requests, up to 4 KiB, are inspected there. Larger ones go to two bounded groups of threads:
one for medium requests and one for large ones, so a form of a few dozen KB never queues behind a 1 MB
upload.

To see the effect of this change alone, we compared two builds that both have the fix of section 1. Two
CPUs, four hostile 1 MB bodies in parallel, 99th percentile:

| Everyone else | Before | After |
|---|---:|---:|
| Small requests | 16.9 s | 4.3 ms |
| Health probes | 1.3 s | 5.7 ms |
| A 35 KB form | 1.6 s | 10 ms |

The hostile bodies are not faster, because the CPU is still the limit. They just stopped being everyone's
problem.

## 3. A limit checked too late

`max_body_size` is 1 MiB by default. The proxy did enforce it, but only after reading the whole body into
memory. The limit decided the answer, not the memory used. We sent one oversized request to 1.0.9 in a
container limited to 256 MiB: the process was killed in about a second.

**Fix.** Reading stops as soon as a body passes the limit. If the request declares a length over the limit,
nothing is read at all. The answer is the same 400 as before.

That left a slower version of the same attack. A body within the limit is also held in memory until it is
complete, and nothing said how long that could take, or how many there could be. A client could send every
body except its last byte, and wait. With that first fix in place, 32 HTTP/2 connections still got a 6 GiB
container killed in under 30 seconds. Until that moment, latency looked perfectly normal.

**Fix.** Two rules, both on by default:

- **A budget.** The request bodies held by the whole process share a fixed amount of memory: a quarter of
  the container's limit, at most 256 MiB. A body is charged as its bytes arrive. The same HTTP/2 attack now
  peaks at 361 MiB.
- **A pace.** A body must arrive at 4 KiB/s on average, after a grace period of 5 seconds. While other
  requests are waiting for room, the slowest body below 32 KiB/s is cut to make some.

Our first version of the budget had a hole. It reserved room for a body before any of it had arrived, and
our own audit filled a 64 MiB budget by sending only request heads, at less than 6 KiB/s. The released
version charges HTTP/2 for what has arrived, and HTTP/1 for at most one small read ahead.

## 4. Headers, one byte at a time

HTTP/1 request heads were supposed to arrive within 30 seconds. The HTTP library has that timeout on by
default, but it works only if the server gives it a timer, and we never did. So a client could send its
headers one at a time and keep the connection open forever: the classic slowloris.

**Fix.** The timer is set. The same timeout also closes keep-alive connections that stay idle for 30
seconds.

## How we checked it

- **Same detection.** 3687 of 3687 corpus results have the same rules and the same scores, and 0 of 816
  gotestwaf requests have a different outcome.
- **Ordinary speed.** Moving large inspections to their own threads costs at most 1% of maximum throughput
  on our benchmark, with the same latency. Large HTTP/1 uploads are up to 14% slower, because each read is
  now capped at 64 KiB.
- **Real uploads under attack.** With a 64 MiB budget held by an attacker for eight minutes, 960 of 960
  legitimate uploads got through. With the 4 KiB/s minimum alone, 13 did.

## Known limits

- **There is no connection limit yet.** The budget counts body bytes, but each connection has a cost of its
  own. In our tests a 256 MiB container survived 208 connections holding large bodies, and was killed at
  224. Limit connections on the load balancer in front of the WAF.
- **Silent connections.** A connection that never sends anything, an unfinished TLS handshake and an idle
  HTTP/2 connection are not timed out yet.
- **A determined attacker can still crowd out uploads.** One that abandons each body just before it would
  be cut, and starts again, let only 103 of 960 uploads through, for about 2.4 MB/s of traffic. Requests
  without a body are not affected.

## Upgrading

```sh
cargo install waf-proxy --version 1.0.10     # or bump the crates you depend on
docker pull ghcr.io/0x00spor3/waf-enterprise:1.0.10
helm upgrade myapp-waf oci://ghcr.io/0x00spor3/charts/waf --version 1.0.10
```

Images, charts and release assets are signed; [the docs](/docs) show how to verify them. There are no
migrations and your configuration keeps working, but the new limits are on by default. Check these:

- **503.** In blocking mode, an overloaded WAF answers 503 with `Retry-After: 1`. It does not forward what
  it could not inspect. In detection-only mode the request is forwarded without inspection, with a warning
  in the log.
- **408.** A body below the minimum pace, or silent for 30 seconds, is cut. If you use gRPC client
  streaming, or clients that pause during an upload, set `body_min_rate_bytes_per_s` and
  `body_pressure_min_rate_bytes_per_s` to 0 and raise `body_idle_timeout_ms`.
- **Large uploads.** If you raised `max_body_size`, check that the budget holds enough bodies of that size.
  The WAF warns at startup when it holds fewer than 16.
- **Container memory.** The budget follows the container's memory limit, so set one.

The [configuration page](/docs/configuration#request-bodies-in-flight-the-budget-and-the-pace) explains
every key, and the Helm chart has new alerts for all of this. The full list of changes is in the
[CHANGELOG](https://github.com/0x00spor3/Light-WAF/blob/main/CHANGELOG.md).

If you cannot upgrade right away, put a proxy in front of the WAF that limits the body size, buffers the
whole request and limits connections. Lowering `max_body_size` in Light WAF reduces the CPU cost of
section 1, but **does not** help against section 3: before 1.0.10 it is checked too late.

Found a way to make it slow, or to get past it? Please report it privately through
[GitHub security advisories](https://github.com/0x00spor3/Light-WAF/security/advisories/new).
