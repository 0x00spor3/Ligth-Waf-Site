---
layout: ../../layouts/BlogLayout.astro
title: "Light WAF 1.0.6: tautologies made of constants, and a cliff in the regex engine"
description: "1.0.6 is a security release. The native SQL injection module missed tautologies like OR NOT 0 or OR 1 IN (1), built only of constants. Fixing them led us to a performance cliff in the content prefilter, which is now closed too. What was missed, what changed, and what it means for memory sizing."
date: "2026-12-09"
author: "0x00spor3"
---

<!-- SPDX-FileCopyrightText: 2026 0x00spor3
     SPDX-License-Identifier: Apache-2.0 -->

# Light WAF 1.0.6: tautologies made of constants, and a cliff in the regex engine

<p class="lede">1.0.6 is a security release. The native SQL injection module missed tautologies made of
an <code>OR</code> followed by a condition built only of constants, such as <code>OR NOT 0</code> or
<code>OR 1 IN (1)</code>. Those attacks reached the application at every paranoia level. If you rely on
Light WAF's native SQLi detection, upgrade.</p>

> **Affected:** every release up to 1.0.5 · **fixed in 1.0.6.** Only the native `sqli` module is
> concerned; the other modules and the curated CRS content are unchanged.

## What was missed

A tautology is the oldest trick in SQL injection: close the application's value, add `OR` and a
condition that is always true, and the `WHERE` clause matches every row. `sqli-tautology-or` caught
the classic shapes, numeric comparisons like `' OR 1=1` and quoted ones like `' OR 'a'='a'`. But a
condition does not need a comparison to be true. Any predicate built only of constants will do:

```
?id=1 OR NOT 0
?id=1 OR true
?q=x' OR 1 IS NOT NULL-- -
?q=x' OR 1 IN (1)-- -
?q=x') OR (1)<(2)-- -
?q=x' || 'b'>'a
```

The last one uses `||`, which MySQL reads as `OR` by default. None of these fired a rule. The
adversarial search that 1.0.5 introduced found them from the shipped seeds, one mutation away, and
they were the largest family in its SQLi baseline.

**Fix.** `sqli-tautology-or` has a new branch: `OR` or `||` followed by a predicate made **only of
literals** (numbers, quoted strings, `NULL`, `TRUE` / `FALSE`, nested in parentheses), with `NOT`,
`IS [NOT] NULL`, `IN (…)`, `BETWEEN` and the comparison operators. Prose uses `or` too, so the branch
is anchored the way an injection is shaped: after a quote or a `)` that closes the application's value,
or at the start of a numeric value (`1 OR NOT 0`). An `OR` followed by a word stays ordinary text:
`true or false`, `is null or empty`, `"x" or not "y"`. Two precision guards on `NOT` and on bare
booleans come from measuring the branch on 870,000 lines of benign text. `sqli-tautology-and` gains
the same forms with `AND` / `&&`.

Rule ids, severities and paranoia levels are unchanged, so scores, thresholds and any exclusions you
wrote against these rules keep working.

## The cliff we found on the way

Light WAF's fast path is a content prefilter: one `RegexSet` that unions every content rule, so a
request that matches none of them skips the modules entirely. Like every pattern in Light WAF, it runs
on the linear-time `regex` crate, which by default executes a set like this one on a *lazy DFA*, an
automaton built on the fly into a cache with a budget of 2 MiB.

What we had not seen is what happens when the automaton outgrows that budget. `regex` does not fail:
it switches, silently, to a different engine that gives the same matches about **a thousand times
slower**. The union of every content rule already needed 1.7 MiB of the 2 MiB. The tautology fix took
it to 2.3 MiB, and a benign 1 MB request went from about 1.3 ms in the prefilter to 2–3 seconds. Every
existing test passed, because none of them measured it. The adversarial benchmark on 1 MB inputs did.

**Fix.** Before the detection fix could land:

- The prefilter's rule unions are built with an explicit lazy-DFA budget of 8 MiB
  (`waf_detection::LAZY_DFA_CACHE_BYTES`) instead of the default 2 MiB. Since the tautology branch,
  the `sqli` module's own rule set needs more than half of the default too, so it gets the same
  budget.
- A new test computes how much cache every rule set on the datapath needs, the way the `regex` engine
  does, and fails if any of them needs more than **half** of its budget. The next rule that would push
  a set towards the cliff now fails CI, long before it reaches a release.

## What it means for memory

The cache is allocated on demand, one per thread that uses it, and a scan fills only the states it
meets. On ordinary traffic it stays small: about 1.8 MiB per cache. The budget matters in the worst
case, an input built to churn through as many states as possible.

There are three such caches (the two prefilter unions and the `sqli` module), per Tokio worker thread,
and Tokio runs one worker per CPU core by default. We measured the heap with a counting allocator
on 1 MB inputs: about **11 MiB per cache** on the churning input. **Size containers for about
270 MiB on 8 cores**; the nominal budget says 192 MiB, but it counts the length of the engine's tables,
not their capacity. In exchange, that worst-case input now takes 30 ms instead of 68 ms, and no
amount of benign data can fall off the cliff.

## How we checked it

- **Corpus.** 28 new attack cases (25 `OR`, 3 `AND`), every one red before the fix and green after,
  and 12 new benign traps next to the branch, green before and after: `true or false`,
  `is null or empty`, and their relatives.
- **No existing outcome moved.** Every case already in the corpus gives the same rules, score and
  verdict as before, on the full path and the fast path, at PL1–3: 1,548 rows, compared one by one.
- **The adversarial PR gate.** 53 entries left the SQLi baseline, every tautology it held, and none
  was added. The XSS gate passes unchanged.
- **gotestwaf.** The same requests blocked and allowed as with 1.0.5.

## Also in 1.0.6

- **Advisories:** `serde_json` 1.0.157 (RUSTSEC-2026-0649, RUSTSEC-2026-0650).
- **WASM plugins:** the `wasmi` interpreter moved to 2.0.4. The isolation, fuel and memory-cap tests
  that validated the previous pin pass unchanged, and we checked that the fuel and memory limits still
  stop a runaway guest for the intended reason.
- **Dependencies:** `hyper` 1.13, `hickory-resolver` 0.26.4, `jsonschema` 0.63.2; on the dashboard,
  `react-router` 8.5.3, `recharts` 3.11.3 and `vite` 8.4.
- **Container images:** CVE-2026-107494 is no longer reported for the distroless base and its
  exception is gone. CVE-2026-84782 (`libssl3`) and the new CVE-2026-136270 (`libc6`) are accepted
  until the base image is rebuilt with Debian's fixes. Neither applies: no Light WAF binary links
  OpenSSL (TLS is rustls), and the base image has no setuid program for the `libc6` issue to reach;
  every image runs one entrypoint as a non-root user.

The full list is in the [CHANGELOG](https://github.com/0x00spor3/Light-WAF/blob/main/CHANGELOG.md).

## Upgrading

```sh
cargo install waf-proxy --version 1.0.6      # or bump the crates you depend on
docker pull ghcr.io/0x00spor3/waf-enterprise:1.0.6
helm upgrade myapp-waf oci://ghcr.io/0x00spor3/charts/waf --version 1.0.6
```

Images, charts and release assets are signed; [the docs](/docs) show how to verify them. There are no
migrations and no configuration changes. Two things to check:

- **Memory limits.** If your containers run with a tight memory limit, leave room for the larger regex
  caches: about 270 MiB in the worst case on 8 cores, less on fewer (see above).
- **`OR` / `||` after a quote in values you accept.** A value that closes a quote and continues with
  `OR` and constants, like `it's' OR 1 IN (1)`, now scores. That is rare outside an attack, but if
  your application accepts SQL-like text, run in detection-only mode first and check the log for
  `sqli-tautology-or` and `sqli-tautology-and`.

Found a request that gets through? Please report it privately through
[GitHub security advisories](https://github.com/0x00spor3/Light-WAF/security/advisories/new).
