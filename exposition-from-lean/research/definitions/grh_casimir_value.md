---
type: definition
title: "Casimir value of a doubled Harish-Chandra parameter"
status: draft
depends_on: [grh_hc_param_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "HCParam.casimirValue"
  module: "Lib.DiscreteSeries.FlenstedJensen.RepresentationDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean"
  lines: "102-102"
  statement_hash: "c484ff1cc771"
  proof_hash: "891f1e935726"
---

## Statement

Let $`I`$ be a finite index set and let $`\varepsilon\colon I\to\mathbb Z^\times`$ be a choice of signs. A [Harish-Chandra parameter](grh_hc_param_2.md) $`l`$ for $`\varepsilon`$ is an arbitrary integer vector $`l\colon I\to\mathbb Z`$, viewed as a doubled Harish-Chandra parameter. Let $`\top`$ be the relation on $`I`$ that holds for every pair. For each $`i\in I`$, let $`2\rho_\top(i)`$ be the integer

```math
2\rho_\top(i)=\#\{j\in I:l_j< l_i\}-\#\{j\in I:l_i< l_j\}.
```

Both counts range over all of $`I`$, and tied entries contribute to neither count. We write $`\mathrm{cas}(l)`$ for the Casimir value of $`l`$, the real number

```math
\mathrm{cas}(l)=\frac14\sum_{i\in I}\bigl(l_i^2-(2\rho_\top(i))^2\bigr),
```

where the entries are viewed as real numbers in the formula. The value is independent of the signs $`\varepsilon`$ and equals zero when $`I`$ is empty.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean#L102-L102)

```lean
/-- For l = 2λ, the real number c(λ) = |λ|² − |ρ|², with ρ the half sum of the roots positive
for λ. -/
def HCParam.casimirValue (l : HCParam ε) := ∑ i, (l i ^ 2 - twoRho l ⊤ i ^ 2 : ℝ) / 4
```
