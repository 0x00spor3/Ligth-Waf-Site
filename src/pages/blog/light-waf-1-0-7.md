---
layout: ../../layouts/BlogLayout.astro
title: "Light WAF 1.0.7: set operators, glued keywords, and the middle of the value"
description: "1.0.7 is a security release. The native SQL injection module missed INTERSECT / EXCEPT / MINUS, UNION VALUES and UNION TABLE, keywords glued to a number, numbers written as .5 or 1E+5, and an operator placed after a constant predicate. What was missed, how it was fixed without flagging prose, and a denial of service we caught on the way."
date: "2026-12-11"
author: "0x00spor3"
---

<!-- SPDX-FileCopyrightText: 2026 0x00spor3
     SPDX-License-Identifier: Apache-2.0 -->

# Light WAF 1.0.7: set operators, glued keywords, and the middle of the value

<p class="lede">1.0.7 is a security release. The native SQL injection module missed four families of
SQL injection: the set operators <code>INTERSECT</code>, <code>EXCEPT</code> and <code>MINUS</code>
(and <code>UNION VALUES</code> / <code>UNION TABLE</code>), a keyword glued to a number, numbers written
as <code>.5</code> or <code>1E+5</code>, and an operator placed after a constant predicate in the middle
of the value. All of them reached the application. If you rely on Light WAF's native SQLi detection,
upgrade.</p>

> **Affected:** every release up to 1.0.6 · **fixed in 1.0.7.** Only the native `sqli` module is
> concerned; the other modules and the curated CRS content are unchanged. There are no configuration
> or API changes.

All four were found by the adversarial search that 1.0.5 introduced: each fix gave the search new
ground, and the search found the next family next to it.

## 1. Set operators

`UNION SELECT` is the textbook way to read data through an injection, and Light WAF has always caught
it. `UNION` is not the only set operator, though:

```
?id=1 INTERSECT SELECT 1 FROM users WHERE substr(password,1,1)='a'
?id=1 EXCEPT SELECT 1,2
?id=1 MINUS SELECT 1 FROM dual
?id=1 UNION VALUES (1,2)
?id=1 UNION TABLE users
```

`INTERSECT` and `EXCEPT` return a row or no row depending on a condition the attacker writes, which is
a true/false oracle: enough to extract a database one bit at a time. They work in PostgreSQL, SQLite,
SQL Server, MariaDB 10.3+, MySQL 8.0.31+, and in Oracle as `MINUS`. None of them fired a rule, at any
paranoia level.

**Fix.** A new rule, `sqli-set-operator` (Critical, paranoia level 1), and `sqli-union-select` now
also takes `UNION VALUES (…)`, `UNION VALUES ROW(…)` and `UNION TABLE <name>` at the end of the
statement.

The hard part is that these are English words. "All stores **except select** locations" is a sentence,
not an attack. So the new rule wants a SQL-shaped list after `SELECT`, and, right before the operator,
something an injection has and a sentence does not: a quote, a backtick or a `)` that closes the
application's value, or a number that is the whole start of the value. A date or a price earlier in a
sentence ("valid until 12/31 except select styles from Adidas") does not count.

## 2. A keyword glued to a number

The rules looked for `UNION`, `OR` and `AND` after a word boundary. There is no word boundary between
a digit and a letter, and PostgreSQL 14 and older do not need one: they read `1union` as `1 UNION`.

```
?id=1union select 1,2
?q=x' and 1=0union select null,version()-- -
?q=x' and 1=2or 1=1-- -
?id=1 EXCEPT SELECT 1from users
```

PostgreSQL 14 reached end-of-life in November, but every server still running it is exposed.

**Fix.** The four rules concerned now accept the keyword right after a number. A number inside a word
(`abc1union`, `v1.2or`) does not count. MySQL and MariaDB read `1union` as a name, so for them nothing
changes.

## 3. Numbers, written every way SQL allows

While fixing the glue, the search found that the rules did not agree on what a number is. Several of
them knew `1` and `1.5`, but not `.5`, `1.` or an exponent with a sign:

```
?id=1E+5 EXCEPT SELECT 1,2
?id=.5 UNION TABLE users
?q=x' OR .5=.5-- -
?id=1 UNION VALUES (.5,2)
```

**Fix.** There is now one definition of a SQL number, with every documented form, and every SQL rule
that anchors on a number or compares numbers uses it. A dedicated test checks every form against every
rule that uses the definition, so the next rule that writes its own number fails CI.

## 4. The middle of the value

To keep dates and prices out, the rules from 1.0.6 and from section 1 accepted a number before the
operator only at the *start* of the value. But the classic blind injection puts the operator in the
middle: close the quote, write a constant comparison, then the operator.

```
?q=x' and 1=0 INTERSECT select null,version()-- -
?id=1 and 1=0 or NOT 0
?q=x' and 1=2 or 'b'>'a'-- -
?q=x' and 1=0 or(1)=(1)-- -
?q=x') and 1=2||1=1-- -
?q=x' and 1=0 UNION TABLE users-- -
```

These got through at paranoia level 1. At levels 2 and 3 only the `AND` rule scored, below the
blocking threshold.

**Fix.** A new anchor: the *end of a constant predicate*. That means two literals and a comparison
between them (numbers, short quoted strings, `NULL`, `TRUE`, `FALSE`, optionally in parentheses). It
now counts before `INTERSECT` / `EXCEPT` / `MINUS`, before `UNION TABLE`, and before `OR` / `||` /
`AND` / `&&` followed by another constant predicate. A number alone is still not enough: "Total 935
or …" and "valid until 12/31 except select …" stay clean.

## The denial of service we caught on the way

In 1.0.6 we found that the linear-time `regex` engine has a cliff: when the lazy DFA outgrows its
cache, it falls back to an engine a thousand times slower. We gave the prefilter an 8 MiB budget and a
test that fails when a rule set needs more than half of it.

The first version of the section 4 anchor passed that test with room to spare: it needed 35% of the
budget. But it allowed quoted strings of up to 32 characters, and on a hostile 1 MB input the engine
had to *clear* its cache 22 times. A scan took 4.2 seconds instead of 43 ms. Needing little cache is
not the same as never running out of it.

**Fix.** The anchor takes strings of at most 8 characters, and the cache is never cleared: 59 ms for a
first scan of the hostile input, 2.5 ms warm. A new test, `hostile_inputs_never_clear_the_lazy_dfa_cache`,
requires zero clears on that input and on 1 MB of near misses, for every rule set on the datapath.
With the 32-character anchor it fails with 15, 20 and 22 clears at PL1, PL2 and PL3.

## What it means for memory

The prefilter's rule union now needs 2.6 MiB of its 8 MiB cache at PL3. The worst case grows a
little: about **12.3 MiB per cache** on the cache-churning input (11 MiB in 1.0.6), so **size containers
for about 295 MiB on 8 cores** (270 MiB before). As in 1.0.6 that is three caches per Tokio worker
thread, one worker per core. On ordinary traffic the caches stay around 2 MiB.

## How we checked it

- **Corpus.** 106 new attack cases, every one red before its fix and green after, and 58 new benign
  traps next to the new patterns, green before and after: shop prose like "except select styles",
  dates, prices, version numbers, maths.
- **No existing outcome moved.** Every case already in the corpus gives the same rules, score and
  verdict as before, on the full path and the fast path, at PL1–3, compared row by row after each fix.
- **Benign text.** The new patterns were measured on more than 3 million lines of real-world text
  (documentation, source code, dependencies) and on 1.25 million generated lines, with 0 new matches
  from the section 4 anchor.
- **The adversarial PR gate.** The SQLi baseline lost all 46 entries it had in 1.0.6. Two new seeds put
  a number in the middle of the value, which no seed did before. They found 28 more bypasses, and the
  section 4 fix removed them. The baseline is empty, and the XSS gate passes unchanged.
- **gotestwaf.** 141 of 141 legitimate requests allowed, and 0 of 816 requests with a different
  outcome than in 1.0.6.

## Known remaining false positives

Two shapes of ordinary text now score, and we would rather say so than have you find them:

- "except select &lt;noun&gt; from &lt;brand&gt;" at the end of a value, right after a quote or `)`,
  or when the value is just a number followed by that phrase.
- Text that is itself two constant comparisons joined by `or` / `and`, like `"max" = 10 or "min" > 0`
  or `2>1 or not 0`.

## Also in 1.0.7

- **Adversarial fuzzer** (offline tooling): its SQL lexer now reads `--` followed by any character as a
  line comment, as PostgreSQL, SQL Server, SQLite and Oracle do. This removed 4 false findings.
  The tests of the PR gate's own mechanics now run on a fixture gate, so they no longer need an open gap
  in the real WAF.

The full list is in the [CHANGELOG](https://github.com/0x00spor3/Light-WAF/blob/main/CHANGELOG.md).

## Upgrading

```sh
cargo install waf-proxy --version 1.0.7      # or bump the crates you depend on
docker pull ghcr.io/0x00spor3/waf-enterprise:1.0.7
helm upgrade myapp-waf oci://ghcr.io/0x00spor3/charts/waf --version 1.0.7
```

Images, charts and release assets are signed; [the docs](/docs) show how to verify them. There are no
migrations and no configuration changes. Two things to check:

- **Memory limits.** Leave room for about 295 MiB of regex caches in the worst case on 8 cores, less
  on fewer cores (see above).
- **Text that looks like SQL in values you accept.** If your application takes SQL-like or
  formula-like input, or shop copy with "except select", run in detection-only mode first and check
  the log for `sqli-set-operator`, `sqli-union-select`, `sqli-tautology-or` and `sqli-tautology-and`.

Found a request that gets through? Please report it privately through
[GitHub security advisories](https://github.com/0x00spor3/Light-WAF/security/advisories/new).
