---
layout: ../../layouts/BlogLayout.astro
title: "Light WAF 1.0.9: slow accents, invisible characters, and a lone quote"
description: "1.0.9 is a security release. One request with a body of accented or CJK text could cost seconds of CPU, invisible characters in a host name evaded SSRF detection, and some XSS payloads got through. What happened, how it was fixed, and what to check when you upgrade."
date: "2026-12-17"
author: "0x00spor3"
---

<!-- SPDX-FileCopyrightText: 2026 0x00spor3
     SPDX-License-Identifier: Apache-2.0 -->

# Light WAF 1.0.9: slow accents, invisible characters, and a lone quote

<p class="lede">1.0.9 is a security release. A request body of non-ASCII text, such as French or Japanese,
could cost seconds of CPU: a denial of service that needs no attack payload at all. The release also
closes bypasses in the native SSRF and XSS modules. Every deployment should upgrade.</p>

> **Affected:** every release up to 1.0.8 · **fixed in 1.0.9.** The denial of service concerns the
> content prefilter and the native detection modules; the bypasses concern `ssrf` and `xss`. There are no
> configuration or public API changes.

## 1. The cost of an accent

Light WAF uses the linear-time `regex` engine, so no pattern can backtrack forever. In
[1.0.6](/blog/light-waf-1-0-6) we learned that linear time still has a cliff: when the fast engine, the
lazy DFA, gives up, a much slower one takes over. Then, the cause was the size of its cache. This time it
was two characters in our rules: `\b`.

`\b` is a word boundary, and by default it is a Unicode one. The lazy DFA cannot decide a Unicode
boundary next to a non-ASCII byte, so at the first byte above `0x7F` it stops, and the slow engine scans
the text again. The prefilter checks all the rules as one set, so a single `\b` in a single rule was
enough to slow down the whole set. Fifty rules had one.

We sent 1 MB of plain text through the container image built before and after the fix, at paranoia level 2:

| Body, 1 MB | Before | After |
|---|---:|---:|
| ASCII text | 19–21 ms | 18–20 ms |
| Accented Latin text | 3.51–3.54 s | 20–21 ms |
| Chinese, Japanese, Korean text | 2.15–2.27 s | 14–15 ms |
| Accented Latin text, with a SQL injection at the end | 4.54–4.68 s | 25 ms |

At paranoia level 3, with the default `max_body_size` of 1 MiB, the worst case was about **6 seconds of
CPU for one request**. One such request per core is enough to keep a machine busy.

**Fix.** The rules now use the ASCII word boundary, `(?-u:\b)`, which the fast engine handles on any
text. Every rule set now scans the same text in 1.2–1.9 ms per MB.

The two boundaries are not the same thing, though. To the ASCII one, `é` is not a letter, so in
`; idées` it sees the command `id`. Four rules would have started flagging French and Spanish prose, so
they spell out the Unicode boundary in a form the fast engine accepts.

A new test now fails if a detection rule contains a Unicode word boundary, if the fast engine gives up on
Latin, CJK, invalid or mixed text, or if such a scan takes too long.

## 2. Invisible characters in a host name

The SSRF rules look for `localhost`, loopback and private addresses, and cloud metadata endpoints. An
internationalized host name goes through a clean-up before the lookup, and that clean-up deletes some
characters that nobody can see:

```
?url=http://169.254.169%E2%80%8D.254/               zero-width joiner
?url=http://169.254.169%C2%AD.254/                  soft hyphen
?url=http://169.254.169%EF%BB%BF.254/               byte order mark
?url=http://169%E3%80%82254%E3%80%82169%E3%80%82254/    ideographic full stops
```

The WAF saw a strange name. The client saw `169.254.169.254`, the address where cloud providers serve
instance credentials. The same trick worked on `localhost` and on private addresses. The last line uses `。`, the full stop of Chinese and Japanese, which every version of the standard turns into a
normal dot.

We did not stop at reading the standards: we pointed real clients at a local listener. Node, .NET and curl
on Windows deleted the soft hyphen, the zero-width space and the variation selectors and connected to
loopback. Windows curl and Python's resolver did the same with the zero-width joiners. Which characters
disappear depends on the client, so Light WAF covers the union.

**Fix.** The `ssrf` module now also scans a second copy of each value, read the way a host-name lookup
reads it: the invisible characters removed, the ideographic full stops turned into dots. The prefilter
scans the same copy, so the fast path cannot skip it. The original value is still scanned as it is.

The scoring has not changed: a metadata address is Critical and is blocked on its own, while a loopback or
private address is a Warning, which adds to the score of the request.

We kept this inside the SSRF module on purpose. The same characters are ordinary text elsewhere: Persian
needs the zero-width non-joiner, and many emoji are built with the joiner. Those, German soft hyphens and
real internationalized domain names stay clean.

## 3. XSS: a quote is enough

In [1.0.5](/blog/light-waf-1-0-5) the XSS rule learned to recognize any `on…=` handler inside an HTML tag.
But an attacker does not always need a tag. If the application reflects the value inside an attribute, a
quote closes it, and the handler lands on the application's own element:

```
" onpageshow=print()
'/onfocusin=print()
" x?y onbegin="print()"
```

The well-known handlers, like `onerror` and `onfocus`, were caught. The others were not. A second shape
used a space after `javascript:`, and then a function in parentheses:

```
javascript: (alert)(1)
javascript: (0,print)(1)
```

**Fix.** `xss-event-handler` now also starts from a quote, and reads the attributes after it as it does
inside a tag. As before, the handler must *do* something, so `" online="yes"` stays clean.
`xss-javascript-proto` accepts a parenthesized function followed by a call.

The adversarial search found both shapes. The XSS baseline of our pull request gate had 21 known
bypasses; now it is empty.

## 4. One character with two meanings

The last family came from the WAF's own bookkeeping. When a byte is not valid UTF-8, Light WAF replaces it
with `U+FFFD`, the replacement character. When a multipart body is malformed, it inspects the raw text,
and there it used the same `U+FFFD` to mark a line break. So some rules read it as "the value ends here":

```
javascript: (x="%FF",alert)(1)
" onpageshow=a%FF;print()
```

To a browser, the invalid byte is just one more character in the script. To the rules, the script was over
before the interesting part.

**Fix.** Line breaks in that text now have a marker of their own, and only the marker ends a value. A
marker is useful only if nobody else can write it, so the normalizer replaces any copy that arrives in a
request, in whatever encoding. A test checks that on 19 places of a request, raw and encoded.

This also corrected a SQL rule that was too strict. An invalid byte used to end a `#` or `--` comment too,
so the WAF saw a `UNION SELECT` where the database sees only a comment. Databases end a line comment only
at a real line break, so that harmless request **is no longer blocked**. With a real line break it still is.

## How we checked it

- **Corpus.** 347 new attack cases and 86 new benign ones. Most are for section 2: every invisible
  character at the start, middle and end of the name, in the query, form, JSON and multipart.
- **Real text stays clean.** The benign cases include French, Spanish, Italian, German, Japanese, Persian
  and Thai text, emoji, and international domain names.
- **gotestwaf.** 141 of 141 legitimate requests allowed, and 0 of 816 requests with a different outcome,
  for each of the detection changes.
- **Ordinary speed.** On our worst-case ASCII benchmark, the changes of sections 1, 2 and 4 cost between
  2% and 4% each, within the 10% we allow.

## Known limits

- **Some contexts look like code.** A few ways to reflect a value into HTML cannot be told apart from
  ordinary source code by a pattern. Escape output for the context it lands in; the WAF is the layer in
  front of that, not a replacement.
- **New false positives we accept.** Code with a string followed by a live handler-like assignment
  (`s = "a"; online = poll();`), and a value that starts with `javascript:` and two groups in parentheses
  (`javascript: (ES6) (2nd ed.)`).

## Also in 1.0.9

- **Container build.** `Dockerfile.enterprise` could package a binary left in the build cache by another
  source tree. It now always recompiles the workspace. If you build your own images, rebuild them.
- **Build identity.** The `waf-enterprise` image now carries a file with its version, commit and source
  fingerprint: `/usr/local/share/waf-enterprise/build-info`.
- **Benchmark tooling.** Every image is pinned by digest, and a new A/B mode compares two builds request
  by request. It refuses to run when the two builds are the same.
- **Adversarial fuzzer** (offline tooling): minimized findings keep the meaning of the attack, and a new
  mutator covers keywords glued to numbers.

The full list is in the [CHANGELOG](https://github.com/0x00spor3/Light-WAF/blob/main/CHANGELOG.md).

## Upgrading

```sh
cargo install waf-proxy --version 1.0.9      # or bump the crates you depend on
docker pull ghcr.io/0x00spor3/waf-enterprise:1.0.9
helm upgrade myapp-waf oci://ghcr.io/0x00spor3/charts/waf --version 1.0.9
```

Images, charts and release assets are signed; [the docs](/docs) show how to verify them. There are no
migrations and no configuration changes. Two things to check:

- **Your own CRS rules.** If you import a rule file with `[crs]`, a `\b` in its patterns still has the
  cost of section 1 on non-ASCII text. The fix covers the built-in rules only.
- **Code in values you accept.** If your application takes source code or templates as input, run in
  detection-only mode first and check the log for `xss-event-handler` and `xss-javascript-proto`.

If you cannot upgrade right away, a lower `max_body_size` reduces the cost of a slow request in
proportion.

Found a request that gets through? Please report it privately through
[GitHub security advisories](https://github.com/0x00spor3/Light-WAF/security/advisories/new).
