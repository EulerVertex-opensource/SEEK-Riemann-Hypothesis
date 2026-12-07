---
type: definition
title: "Compact form of a Harish–Chandra parameter"
status: draft
depends_on: [grh_hc_param_2, grh_to_hc_param]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "HCParam.compactForm"
  module: "Lib.DiscreteSeries.FlenstedJensen.RepresentationDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean"
  lines: "79-79"
  statement_hash: "208dde2f1a17"
  proof_hash: "c7e290b66c34"
---

## Statement

Let $`I`$ be any index set, let $`\varepsilon\colon I\to\mathbb Z^\times`$ be a family of signs, and let $`l`$ be a [Harish-Chandra parameter](grh_hc_param_2.md) for $`\varepsilon`$. For every sign family $`\eta`$, a Harish-Chandra parameter for $`\eta`$ is just an integer-valued function $`I\to\mathbb Z`$. Write $`\mathbf 1\colon I\to\mathbb Z^\times`$ for the constant family with value $`+1`$. The compact form of $`l`$ is the same integer vector regarded as a parameter for $`\mathbf 1`$, that is, for the compact group; we denote it again by $`l`$. Thus the compact form is the identity map

```math
\mathbb Z^I\longrightarrow\mathbb Z^I,\qquad l\longmapsto l,\qquad\text{so that its value at }i\text{ is }l(i)\text{ for every }i\in I,
```

from parameters for $`\varepsilon`$ to parameters for $`\mathbf 1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean#L79-L79)

```lean
/-- The same integer vector l, regarded for the signs all equal to 1, that is for the compact
group U(n). -/
abbrev HCParam.compactForm (l : HCParam ε) := toHCParam 1 l
```
