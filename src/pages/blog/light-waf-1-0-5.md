---
layout: ../../layouts/BlogLayout.astro
title: "Light WAF 1.0.5: XSS and SQL injection that hid in plain syntax"
description: "1.0.5 is a security release. The native XSS module missed some event-handler attributes and javascript: URLs, and the SQL injection module could be bypassed with a line comment between keywords. What was missed, how it was fixed, and the adversarial search that now guards both modules."
date: "2026-12-07"
author: "0x00spor3"
---

<!-- SPDX-FileCopyrightText: 2026 0x00spor3
     SPDX-License-Identifier: Apache-2.0 -->

# Light WAF 1.0.5: XSS and SQL injection that hid in plain syntax

<p class="lede">1.0.5 is a security release. The native XSS module missed some inline event handlers
and some <code>javascript:</code> URLs, and the native SQL injection module could be bypassed with a SQL
line comment between two keywords. Those attacks reached the application. If you rely on Light WAF's
native XSS or SQLi detection, upgrade.</p>

> **Affected:** every release up to 1.0.4 · **fixed in 1.0.5.** Only the native `xss` and `sqli`
> modules are concerned; the other modules and the curated CRS content are unchanged.

## How we found them

After 1.0.4 we stopped relying on payloads we write by hand alone. Light WAF now has an adversarial
search, the new `waf-adversarial` crate: it starts from the attacks in the detection corpus, mutates
them with SQL- and HTML-aware mutators, sends every candidate through the real normalizer and pipeline,
and climbs towards the variants that score lowest. A variant that the browser or the database would
still execute, but that the WAF lets through, is a bypass.

The search found four families. Each one is below, with the rule that missed it and what changed.

## What was missed

### Event handlers outside the list

`xss-event-handler` matched a fixed list of handler names: `onerror`, `onload`, `onclick`, `onfocus`
and about thirty more. Browsers have many more. `onpageshow`, `onfocusin`, the SVG animation `onbegin`
and others run code just the same, and they were not on the list:

```html
<body onpageshow="alert(1)">
```

The list was there for a reason: the old `on\w+=` matched ordinary parameters like `?online=true` and
`?onsale=1`, at Critical severity. So we did not go back to it.

**Fix.** The rule has a second branch: *any* `on…=` attribute, as long as it sits in an attribute name
position inside an open HTML tag. The branch reads the tag the way the HTML tokenizer does: the tag
name, then attribute after attribute, a quoted value consumed whole. So `?online=1`, `data-online=`,
`alt="online = yes"` or `href=/p/online=1` never reach the handler position. The list branch stays as
it was, because it also covers the attribute-context breakout without a tag (`" onfocus=… autofocus`).

### A filler attribute in front of the handler

The first version of that branch read attribute names as letters, digits and a few punctuation marks.
HTML does not: in an attribute name, everything except whitespace, `/`, `>` and `=` is part of the name.
`x?y` is a parse error, not a boundary, and the browser carries on to the next attribute. So the search
put one strange attribute in front of the handler, and the rule stopped reading there:

```html
<body x?y onpageshow=alert(1)>
```

**Fix.** Tag names and attribute names now use the same character classes as the HTML5 tokenizer. That
made the branch broader: in code snippets and prose, `?` and `:` can now look like attribute names. To
keep the false positives away, the tag branch now also requires the handler to *do* something: an
operator or a call. A bare number or a bare word (`onload=1`, `onclick=yes`) runs no code, and no longer
triggers the rule on its own. Three benign traps that were false positives in 1.0.4 are clean now.

### `javascript:` URLs without a call

`xss-javascript-proto` matched the scheme followed by a function call, `javascript:alert(1)`. The bare
`javascript:` was too broad: it blocked prose like "JavaScript: the good parts". But JavaScript does not
need parentheses to do damage:

```html
<a href="javascript:alert`1`">x</a>
<a href=javascript:location='//evil'>x</a>
<form action="javascript:throw 1">…</form>
```

and the same goes for a parameter that the application reflects into a link, like
`?next=javascript:location=name`.

**Fix.** Two new branches, in the same rule:

- **In a URL attribute** (`href`, `xlink:href`, `src`, `action`, `formaction`, `data`, the SVG animation
  values, the meta-refresh `url`), a value that *starts* with the scheme matches whatever follows. There,
  the scheme alone is the danger. The attribute list is closed, so `title="javascript: tips"` stays clean.
- **At the start of a parameter value**, the scheme matches when code follows it. "javascript: the good
  parts", or `{"skills":"javascript: 5 years"}`, stays clean.

Both branches read the scheme the way the browser URL parser does: tabs and line breaks anywhere in it
are ignored (`java%09script:`), and so are leading control characters.

### A SQL line comment between keywords

Since 1.0, the `sqli` module also scans a copy of the input with every `/* … */` comment replaced by a
space, so `UNION/**/SELECT` cannot hide. Line comments, `#…` and `-- …`, were left alone: a line comment
runs to the end of the line, so it seemed that it could not sit *between* two keywords. It can, when a
line break follows it, and a line break is one `%0a` away:

```
?id=1 UNION#x%0aSELECT 1,2
```

To MySQL that is `1 UNION SELECT 1,2`. At paranoia level 1 no rule fired.

**Fix.** The comment-free copy now also replaces a line comment *followed by a line break* (the comment
and that one break) with a space. A comment at the very end of a value, with nothing after it, is left as
it is, so the rules that look for a trailing comment see exactly what they saw before.

---

For all four fixes, rule ids, severities and paranoia levels are unchanged, so scores, thresholds and
any exclusions you wrote against these rules keep working. The patterns stay on the linear-time `regex`
engine, and the prefilter is built from the same rule tables (the SQL comment copy included), so the
fast path cannot skip what the rules now catch.

## How we checked it

- **Corpus.** 66 new attack cases and 47 new benign traps, run through the real normalizer and pipeline.
  Every attack case failed before its fix. Every trap stands next to a pattern that got broader:
  `?online=1`, `alt="online = yes"`, "javascript: the good parts", a code snippet like `a <b ? online = 1`.
- **No existing outcome moved.** Every case already in the corpus gives the same rules, score and verdict
  as before, on the full path and the fast path, at PL1–3.
- **Per-paranoia-level tests.** Each XSS attack must block at PL1, PL2 and PL3 through the XSS rule
  alone, not through an unrelated rule that happens to fire. Long and padded tags are covered too: no
  number of attributes in front of a handler pushes it out of reach.
- **The adversarial PR gates.** The search now runs on every pull request for SQLi and XSS, against a
  baseline of known findings. A change that opens a new bypass fails CI. The four families are gone from
  the baselines.

## Also in 1.0.5

- **`waf-adversarial`**, the search described above, as an offline tool: `cargo run -p waf-adversarial`.
  It covers SQLi and XSS, in the query, headers, cookies, JSON, multipart and form bodies, and writes a
  report of what it found. It is never linked by the WAF itself. See its
  [README](https://github.com/0x00spor3/Light-WAF/tree/main/crates/waf-adversarial).
- **A `Harness` API in `waf-corpus`**, to evaluate one field through the corpus pipeline without
  rebuilding it on every call.
- **The operator moved to kube 5.2**, and schema enforcement to `jsonschema` 0.63.
- **Advisories:** `curve25519-dalek` 5.1.0 and `kube-client` 5.2.0 (RUSTSEC-2026-0600,
  RUSTSEC-2026-0620).
- **Container images:** CVE-2026-107494, in the `libssl3` of the distroless base image, is accepted for
  now. It has no upstream fix, and it does not apply: no Light WAF binary links OpenSSL (TLS is rustls).

The full list is in the [CHANGELOG](https://github.com/0x00spor3/Light-WAF/blob/main/CHANGELOG.md).

## Upgrading

```sh
cargo install waf-proxy --version 1.0.5      # or bump the crates you depend on
docker pull ghcr.io/0x00spor3/waf-enterprise:1.0.5
helm upgrade myapp-waf oci://ghcr.io/0x00spor3/charts/waf --version 1.0.5
```

Images, charts and release assets are signed; [the docs](/docs) show how to verify them. There are no
migrations and no configuration changes. One thing to check:

- **`javascript:` links in HTML you accept.** HTML content that contains `javascript:` links, including
  no-op ones like `href="javascript:void(0)"`, is now blocked consistently at paranoia level 1. If your
  users submit HTML (a CMS, a rich-text editor) that can contain such links, run in detection-only mode
  first and check the log for `xss-javascript-proto`.

Found a request that gets through? Please report it privately through
[GitHub security advisories](https://github.com/0x00spor3/Light-WAF/security/advisories/new).
