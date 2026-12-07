---
type: definition
title: "Compact Casimir value of an integral weight"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "HCParam.casimirKValue"
  module: "Lib.DiscreteSeries.Rigidity.CasimirBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Rigidity/CasimirBound.lean"
  lines: "25-25"
  statement_hash: "e62650cf98a3"
  proof_hash: "3715a93bd2e0"
---

## Statement

Let $`I`$ be a finite index set and let $`\varepsilon\colon I\to\mathbb Z^\times=\{-1,1\}`$ be a sign assignment. For any two integer vectors $`l,\nu\colon I\to\mathbb Z`$, we write $`\mathrm{cas}_{\mathfrak k,l}(\nu)`$ for the compact Casimir value

```math
\mathrm{cas}_{\mathfrak k,l}(\nu)=\sum_{a\in I}\nu_a\bigl(\nu_a+d_a\bigr),
```

where

```math
d_a=\#\{b\in I:\varepsilon_b=\varepsilon_a,\ l_b< l_a\}-\#\{b\in I:\varepsilon_b=\varepsilon_a,\ l_a< l_b\},
```

that is, $`d_a=2\rho_r(a)`$ is the difference of counts for the relation $`r(a,b)\colon\varepsilon_a=\varepsilon_b`$ and the level $`l`$. The difference of counts is taken in $`\mathbb Z`$. Indices with equal $`l`$-coordinates contribute to neither count, and an empty index set gives value zero. Here $`l`$ supplies the ordering for the compact roots and $`\nu`$ is the integral weight. Writing $`\rho_{c,a}=d_a/2`$, the value is equivalently $`\lVert\nu+\rho_c\rVert^2-\lVert\rho_c\rVert^2`$ for the Euclidean norm on $`\mathbb R^I`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Rigidity/CasimirBound.lean#L25-L25)

```lean
/-- The integer Σ_a ν_a(ν_a + 2ρ_{c,a}) = |ν + ρ_c|² − |ρ_c|², with ρ_c the half sum of the
compact roots that are positive for l. -/
def HCParam.casimirKValue := ∑ a, ν a * (ν a + twoRho l (ε · = ε ·) a)
```
