---
type: definition
title: "Harish-Chandra parameter with a large gap (relative to A)"
status: draft
depends_on: [grh_hc_param_2, grh_hc_param_has_gap, grh_gap_threshold]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "HCParam.HasLargeGap"
  module: "Lib.DiscreteSeries.FlenstedJensen.RepresentationDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean"
  lines: "93-93"
  statement_hash: "70e6ee570084"
  proof_hash: "e46377fb47c3"
---

## Statement

A [Harish-Chandra parameter](grh_hc_param_2.md) $`l`$ has a large gap relative to $`A\in\mathbb{N}`$ when it [has gap](grh_hc_param_has_gap.md) $`h=500\,|n|^3+A`$.

**Setting.** Let $`n`$ be a finite set with cardinality $`|n|`$. Let $`\varepsilon : n\to\mathbb{Z}^\times=\{\pm1\}`$ be a sign assignment. A Harish-Chandra parameter for $`\varepsilon`$ is a function $`l : n\to\mathbb{Z}`$.

The threshold is the [gap threshold](grh_gap_threshold.md)
```math
500\,|n|^3+A\in\mathbb{R},
```
where $`|n|`$ and $`A`$ are viewed as real numbers.

For $`l : n\to\mathbb{Z}`$ and $`h\in\mathbb{R}`$, we say that $`l`$ has gap $`h`$ if the following three conditions hold.

1. Injectivity: $`l`$ is injective.
2. Parity: for all $`i\in n`$, $`l(i)+|n|-1`$ is even.
3. Gap: for all $`i,j\in n`$, if $`\varepsilon(i)\neq\varepsilon(j)`$ then $`2h\le |l(i)-l(j)|`$, as an inequality in $`\mathbb{R}`$.

We say that $`l`$ has a large gap relative to $`A`$ if
```math
l \text{ has gap } 500\,|n|^3+A.
```
Explicitly, this consists of three facts about $`l`$.

- $`l`$ is injective.
- $`l(i)+|n|-1`$ is even for every $`i`$.
- $`|l(i)-l(j)|\ge 2\,(500|n|^3+A)`$ whenever $`\varepsilon(i)\neq\varepsilon(j)`$.

The gap is a lower bound, not an equality. Whether the absolute value is taken before or after viewing $`l(i)-l(j)`$ as a real number does not change the inequality.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean#L93-L93)

```lean
abbrev HCParam.HasLargeGap (l : HCParam ε) A := l.HasGap (gapThreshold n A)
```
