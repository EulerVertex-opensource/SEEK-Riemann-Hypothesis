---
type: definition
title: "Complex dimension of the row space"
status: draft
depends_on: [grh_data_rows, grh_good_forms, grh_space_y]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.rowDim"
  module: "New.Trace.GoodIdempotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Trace/GoodIdempotent.lean"
  lines: "121-121"
  statement_hash: "48dee74235e5"
  proof_hash: "a95d4cda8d3a"
uses_definitions: []
---

## Statement

For a parameter $`P`$ and admissible data $`D`$ for $`P`$, the row dimension is the natural-number-valued complex dimension of the space of good forms on the chosen space $`Y_0`$, with infinite dimension assigned the value $`0`$. We write $`\dim_{\mathbb C}\mathcal R_D`$ for it:
```math
\dim_{\mathbb C}\mathcal R_D
:=\begin{cases}d,&\text{if the cardinal dimension }d\text{ of }\mathcal R_D\text{ over }\mathbb C\text{ is finite},\\0,&\text{otherwise},\end{cases}
\qquad
\mathcal R_D=\mathcal F_D^{\mathrm{good}}(Y_0).
```
Here $`\mathcal R_D`$ is the [space of rows](grh_data_rows.md), the [good forms](grh_good_forms.md) on the [chosen space](grh_space_y.md) $`Y_0`$. The dimension of a complex vector space is a cardinal; a finite cardinal is identified with the corresponding natural number, and every infinite cardinal is sent to $`0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Trace/GoodIdempotent.lean#L121-L121)

```lean
abbrev rowDim := Module.finrank ℂ D.rows
```
