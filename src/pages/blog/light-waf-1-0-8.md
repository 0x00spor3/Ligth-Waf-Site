---
layout: ../../layouts/BlogLayout.astro
title: "Light WAF 1.0.8: an OR after a name, and prices that looked like attacks"
description: "1.0.8 is a security release. The native SQL injection module missed OR and || placed after an identifier and followed by most constant predicates. The same release stops blocking text with quantities and prices, such as 2 or 3 = three. What was missed, what was blocked by mistake, and how we checked both."
date: "2026-12-15"
author: "0x00spor3"
---

<!-- SPDX-FileCopyrightText: 2026 0x00spor3
     SPDX-License-Identifier: Apache-2.0 -->

# Light WAF 1.0.8: an OR after a name, and prices that looked like attacks

<p class="lede">1.0.8 is a security release. The native SQL injection module missed an <code>OR</code>
(or <code>||</code>) placed after an identifier and followed by a condition built only of constants, such
as <code>admin or 1 IS NOT NULL</code>. Those attacks reached the application. The same two rules also
blocked ordinary text with quantities and prices, and that is fixed too. If you rely on Light WAF's
native SQLi detection, upgrade.</p>

> **Affected:** every release up to 1.0.7 · **fixed in 1.0.8.** Only the native `sqli` module is
> concerned; the other modules and the curated CRS content are unchanged. There are no configuration
> or API changes.

## 1. An identifier before the OR

[1.0.6](/blog/light-waf-1-0-6) and [1.0.7](/blog/light-waf-1-0-7) taught the tautology rules to
recognize a constant predicate: `NOT 0`, `1 IN (1)`, `1 IS NOT NULL`. To keep prose out, they wanted
something SQL-shaped right before the `OR`: a quote, a `)`, a number at the start of the value, or
another constant comparison.

A plain name was not on that list. But when the application puts the value in the query without quotes
(`WHERE id = <value>`), a name is a perfectly good column reference:

```
?id=admin or 1 IS NOT NULL
?id=x or(0x1)=(0x1)
?id=col or NOT 0
?id=admin||1=1
?id=name or'ab'='ab'
```

The textbook form, `admin or 1=1`, was always caught: a shorter branch of the rule looks for it with no
condition on what comes before. Everything else above passed at every paranoia level.

**Fix.** `sqli-tautology-or` (Critical, paranoia level 1) and `sqli-tautology-and` (paranoia level 2) now
also accept a whole identifier, such as `admin` or `t.col`, before the operator, followed by the same
constant predicates.

A word followed by "or" is also how English works, and code is full of `||`. So a bare `NOT <number>`,
`TRUE` or `FALSE` needs more evidence around it than a full comparison does. "Whether or not 3 people
come" is a sentence, "returns false or true" is documentation, and `opts.flag || false;` is JavaScript:
none of them triggers these rules.

## 2. Prices and quantities that were blocked

The opposite mistake was in the same two rules. They compared two operands, but did not check that the
right one was *finished*. The first digit of `3kg` is a number, and the first letter of `three` is a
character, so this was an injection at paranoia level 1:

```
Total 935 or 85.14 = same price
2 or 3 = three
Weight 2 or 3 = 3kg
4 or 5 = 5pcs
"Size M" or 3 = 3XL
"Winner" or not 1st place
```

**Fix.** The right operand must now be a complete token: the value ends there, or the next character
cannot continue a word. `3kg` is not the number `3`, and `three` is not the character `t`.

There was a trap in our own fix. PostgreSQL 14 and older read `x' or 1=1and 1=1-- -` as if there were
a space before the `and`: the glued keywords of the previous release. A strict "the token must end here" would have turned that blocked
attack into a bypass, so on the longer form of the rules an operand followed by a glued SQL keyword
still counts.

We generated 100 000 lines of prices and quantities in text and counted the matches of the two rules:

| | Before | After |
|---|---:|---:|
| Short form (`OR 1=1`), quantities inside text | 4 966 | 323 |
| Longer form (`OR NOT 0`, `OR 1 IN (1)`…), quantities alone | 421 | 176 |

The two rows use different sets of 100 000 lines. Most of what is left compares two whole numbers, like
"Pack of 81 and 65.83 = 602". That is also exactly what an injection looks like.

## What it means for memory

The identifier form makes the prefilter's regex automaton a little larger. It needs about 35% of its
8 MiB cache at PL3, and the cache is never cleared on the hostile inputs of our tests. The worst case
grows from 12.3 to 12.7 MiB per cache, so **size containers for about 305 MiB on 8 cores** (295 MiB in
1.0.7).

## How we checked it

- **Corpus.** 33 new attack cases and 34 new benign ones. 19 of the attacks are the family of section 1:
  each one passed before the fix and is blocked after it. The other 14 pin attacks that were already
  blocked, so that the false-positive fixes could not lose them.
- **No existing outcome moved.** Every case already in the corpus gives the same rules, score and verdict
  as before, on the full path and the fast path, at PL1–3.
- **The precision fixes open nothing.** For the second fix, the adversarial search tried about a million
  distinct attack variants on the rules before and after it. None was more open after.
- **Benign text.** The identifier form adds no match on the real-world prose and SQL documentation we
  measure on, and 2 matches in 2.79 million lines of source code, both on the `AND` rule.
- **The adversarial PR gate.** No seed of the SQLi gate had an identifier before `OR`. We added one, and
  it found 13 bypasses. The fix removed all 13, and the baseline is empty again.
- **gotestwaf.** 141 of 141 legitimate requests allowed, and 0 of 816 requests with a different outcome.

## Known limits

A value that consists of a name, `OR` and very little else can look exactly like text or code, and there
we chose not to block. No pattern-based rule separates the two perfectly. Parameterized queries remain
the real fix for SQL injection; a WAF is the layer in front of them.

## Also in 1.0.8

- **Security update:** `ecdsa` 0.17.1.
- **Dependencies:** `rustls` 0.23.48, `hyper` 1.13.1, `redis` 1.8.5, `wasmi` 2.0.5, `kube` 5.3,
  `jsonschema` 0.65 and others, plus new base image digests.
- **Adversarial fuzzer** (offline tooling): new fixtures that keep the old rules, so a test can prove that
  the search still finds these families when the fix is taken away.

The full list is in the [CHANGELOG](https://github.com/0x00spor3/Light-WAF/blob/main/CHANGELOG.md).

## Upgrading

1.0.11 is already out, and it is a security release too: [read about it](/blog/light-waf-1-0-11) and
upgrade straight to it.

```sh
cargo install waf-proxy --version 1.0.11     # or bump the crates you depend on
docker pull ghcr.io/0x00spor3/waf-enterprise:1.0.11
helm upgrade myapp-waf oci://ghcr.io/0x00spor3/charts/waf --version 1.0.11
```

There are no migrations and no configuration changes. If you had excluded `sqli-tautology-or` or
`sqli-tautology-and` because of prices or quantities, try removing the exclusion in detection-only mode.

Found a request that gets through? Please report it privately through
[GitHub security advisories](https://github.com/0x00spor3/Light-WAF/security/advisories/new).
