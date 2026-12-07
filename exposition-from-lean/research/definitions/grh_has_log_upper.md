---
type: definition
title: "Logarithmic upper bound on a real magnitude"
status: draft
depends_on: [grh_has_log_bound]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.HasLogUpper"
  module: "New.Data.Magnitudes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Magnitudes.lean"
  lines: "38-38"
  statement_hash: "d5177b76d691"
  proof_hash: "66785f2274da"
---

## Statement

Let $`P`$ be a parameter record, let $`D`$ be admissible data for $`P`$, and let $`F,\ell\in\mathbb R`$. We say that $`F`$ has the logarithmic upper bound $`\ell`$, written $`\lvert F\rvert\le e^{\ell}`$, if $`F`$ satisfies the [upper case of the logarithmic-scale bound](grh_has_log_bound.md) for $`D`$ with exponent $`\ell`$. It is required that

```math
|F|\le \exp(\ell).
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Magnitudes.lean#L38-L38)

```lean
/-- For reals F and l, the statement that |F| ≤ exp(l). -/
abbrev HasLogUpper := D.HasLogBound true
```
