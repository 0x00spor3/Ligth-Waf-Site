---
layout: ../../layouts/BlogLayout.astro
title: "Light WAF 1.0.11: a thousand silent connections"
description: "1.0.11 is a security release. A client that opened about a thousand connections, without sending a byte, could stop the whole process. What happened, what the fix does, and what it does not do."
date: "2026-12-23"
author: "0x00spor3"
---

<!-- SPDX-FileCopyrightText: 2026 0x00spor3
     SPDX-License-Identifier: Apache-2.0 -->

# Light WAF 1.0.11: a thousand silent connections

<p class="lede">1.0.11 is a security release about availability. Where the limit on open files is low, a
client could stop Light WAF by opening about a thousand connections and saying nothing. Ordinary traffic
could do it too. Every deployment should upgrade; no configuration change is needed.</p>

> **Affected:** every release up to 1.0.10 · **fixed in 1.0.11.** One advisory, rated High (7.5):
> [GHSA-jfhj-pv5f-5x73](https://github.com/0x00spor3/Light-WAF/security/advisories/GHSA-jfhj-pv5f-5x73).
> It does not let an attack past the detection. We found it internally.

## One error ended everything

Every connection takes a file descriptor, and the operating system limits how many a process may have. When
none is left, the next `accept`, the call that takes a new connection, fails with "Too many open files".

That error is temporary: close one connection and `accept` works again. Our accept loop did not make the
distinction. Any error ended the loop, the end of the loop ended the process, and every open connection
went with it. The line was there from 0.1.0.

With a limit of 1024 open files, a common default, we opened connections to 1.0.10 and sent nothing. At
about 1010 the process exited. No request was needed, so there was nothing to inspect and nothing to block.
About as many ordinary clients, each with one GET and an open keep-alive connection, had the same effect.

Whether you were exposed depends on that limit:

- **Limit of 1024**, typical of shells and system services: a thousand connections were enough.
- **Very high limit**, which Docker often sets: this exit is not reached in practice. Memory runs out first,
  which is a different problem (see below).

## The fix

- **A failed `accept` is retried.** If only the pending connection failed, at once. If the process is out of
  descriptors or memory, after 50 ms. Only a listening socket that no longer works ends the process, and then
  open requests get up to 30 seconds to finish.
- **The limit is raised at startup.** Many systems set a low *soft* limit and a much higher *hard* one, and a
  process may move the first up to the second. The `waf` and `waf-enterprise` binaries now do, and log both.
- **You can see it.** `waf_accept_errors_total` counts the failures by reason. The log gets at most one line
  every 10 seconds per listener, so a client cannot flood it.

The pause matters. The metrics and health listeners already survived this error, but they retried without
waiting. While descriptors were exhausted, the two of them used more than two CPUs doing nothing (measured
on a debug build). All the listeners now share the same logic.

We held 1100 silent connections against the old and the new version, in a container with 512 MiB and two
CPUs:

| Open files, soft / hard | 1.0.10 | 1.0.11 |
|---|---|---|
| 1024 / 1024 | exits at about 1010 | stays up; new connections wait |
| 1024 / 524288 | exits at about 1010 | limit raised; everything is served |

In the first row, the new version keeps answering on the connections it already has, uses under 1% of a CPU,
and accepts again within 11 ms of the others closing.

## Known limits

- **Out of descriptors, new clients still wait.** So do the health probes, and an orchestrator may restart
  the WAF. It no longer stops by itself, but it is not reachable for newcomers either.
- **There is still no connection limit.** With a high limit on open files, memory is the bound. That bound got
  lower for silent connections: about 25,000 of them, opened in quick succession, get a 512 MiB container
  killed, against 57,000 in 1.0.10. The cause is not this fix but an update of the HTTP library, which now prepares each
  connection sooner.
- **The same update closes a gap.** We wrote about 1.0.10 that a connection that never sends anything was not
  timed out. In cleartext it now is, by `header_read_timeout_ms` (30 seconds by default). An unfinished TLS
  handshake and an idle HTTP/2 connection still are not.

So the advice from [the last release](/blog/light-waf-1-0-10) stands: limit connections on the load balancer
in front of the WAF, per client and in total.

## Also in 1.0.11

- **Post-quantum plugin signatures.** Signed WASM plugins can use minisign signatures made with SLH-DSA, as
  well as Ed25519. Existing keys and signatures stay valid, and `trusted_keys` may mix both, so you can move
  from one to the other gradually.
- **Dependencies:** `tokio` 1.54.2, `rustls` 0.23.49, `wasmi` 2.0.6, `jsonschema` 0.66 and others.
- **Same detection.** 0 of 816 gotestwaf requests have a different outcome.

**If you scan our images**, you will see three High findings in the base system: CVE-2026-146838 and
CVE-2026-136270 in `libc6`, CVE-2026-84782 in `libssl3`. We reviewed each one, and none applies to how the
images use those libraries. The reasons are written down, with an expiry date, in
[`.trivyignore`](https://github.com/0x00spor3/Light-WAF/blob/52b8c4b/.trivyignore).

The full list is in the [CHANGELOG](https://github.com/0x00spor3/Light-WAF/blob/main/CHANGELOG.md).

## Upgrading

```sh
cargo install waf-proxy --version 1.0.11     # or bump the crates you depend on
docker pull ghcr.io/0x00spor3/waf-enterprise:1.0.11
helm upgrade myapp-waf oci://ghcr.io/0x00spor3/charts/waf --version 1.0.11
```

Images, charts and release assets are signed; [the docs](/docs) show how to verify them. There are no
migrations and no configuration changes. Two things to check:

- **The hard limit.** Look for `open file limit` in the startup log. If the hard limit is low, raise it:
  [the operations page](/docs/operations#open-files-and-connections) shows how on systemd, Docker and
  Kubernetes.
- **An alert.** `waf_accept_errors_total{reason="resources"}` above zero means that clients had to wait.

If you cannot upgrade right away, raise the limit on open files (`LimitNOFILE=` in the systemd unit,
`--ulimit nofile=` with Docker), and limit connections on the load balancer below it.

Found a way to make it stop, or to get past it? Please report it privately through
[GitHub security advisories](https://github.com/0x00spor3/Light-WAF/security/advisories/new).
