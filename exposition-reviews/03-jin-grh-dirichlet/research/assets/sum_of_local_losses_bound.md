---
type: lemma
title: "Bound for the summed local losses"
status: draft
source:
  kind: "original"
  location: "sections/short-comparison.tex, lines 204-206 (\\label{lem:sum-local-loss})"
depends_on: []
uses_definitions: ["def_comparison_scales", "def_level_prime_n", "def_main_term_and_error_allowance"]
tags: ["grh-manuscript", "sec-short-comparison"]
manuscript_label: "lem:sum-local-loss"
---

\label{lem:sum-local-loss}
The summed losses satisfy \(\sum_p c_p\log p\le\calB\).

## Proof

*Transcribed from the proof environment, sections/short-comparison.tex lines 207-222.*

To bound the sum of \(\xi_p/p\) over the nonsplit primes,
extend the ordinary terms to all integers below \(x_1\).
For the two special classes use
\(m/(mj-1)\le2/j\) and \(m/(mj+1)\le1/j\) for \(j\ge1\);
in either class \(j\le x_1\). The resulting sum is at most
\(4(1+\log x_1)\). Using \(\log N\le30m\log b\) and
\(m^2\le4x\) gives
\[
\sum_p c_p\log p
\le12fa(\log b)^2(1+\log x_1)\log x_1
+480fa\log b.
\]
Divide by \(fa(\log b)^3\) and use
\(\log x_1=(\log b)^{1/6}\). The ratio tends to zero.
