---
type: definition
title: "Open orbit for a sign vector and an integer-valued ordering"
status: draft
depends_on: []
uses_definitions: [grh_u_sign]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "openOrbit"
  module: "Lib.DiscreteSeries.Character.SectorBound"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Character/SectorBound.lean"
  lines: "16-16"
  statement_hash: "cdaa87c6f01d"
  proof_hash: "9afce0c7fd6e"
---

## Statement

Let $`n`$ be a finite index set, let $`\varepsilon\colon n\to\mathbb Z^\times`$ be a vector of signs, and let $`o\colon n\to\mathbb Z`$ be any function. Write $`J_\varepsilon=\mathrm{diag}(\varepsilon)`$, with the signs viewed as complex numbers. We write $`U(J_\varepsilon)\mathsf B_o`$ for the set of matrices $`y\in\mathbb C^{n\times n}`$ for which there exist an invertible complex matrix $`g`$ satisfying $`g^*J_\varepsilon g=J_\varepsilon`$, that is, $`g`$ in the indefinite unitary group $`U(J_\varepsilon)`$, and a complex matrix $`b`$ satisfying
```math
\det b\ne 0,\qquad b_{ij}=0\quad\text{whenever }o(j)< o(i),\qquad y=gb.
```
Here $`g^*`$ is the conjugate transpose. The conditions on $`b`$ say that $`b`$ is invertible and $`o`$-upper triangular, $`b\in\mathsf B_o`$. The strict inequality in the zero condition permits entries within a block of indices having the same $`o`$-value.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Character/SectorBound.lean#L16-L16)

```lean
/-- The set of matrices gb with g in U(diag ε) and b invertible and upper triangular for the
order o. -/
def openOrbit o := {y | ∃ g : USign ε, ∃ b, IsBorelMatrix o b ∧ y = g.1.1 * b}
```
