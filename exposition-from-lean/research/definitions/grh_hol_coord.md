---
type: definition
title: "Coordinatewise conjugation on positive signs"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "holCoord"
  module: "Lib.General.LinearAlgebra.HuaIntegral"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/HuaIntegral.lean"
  lines: "38-38"
  statement_hash: "5b39810e418e"
  proof_hash: "7af7d5ee75dd"
---

## Statement

Let $`\iota`$ be a finite index set and let $`\varepsilon\colon\iota\to\mathbb Z^\times=\{1,-1\}`$ be a sign assignment. We write $`\zeta_\varepsilon`$ for the continuous $`\mathbb R`$-linear map from $`\mathbb C^\iota`$ to $`\mathbb C^\iota`$, with the product topology and pointwise real scalar multiplication, given for every $`x\in\mathbb C^\iota`$ and $`i\in\iota`$ by

```math
\zeta_\varepsilon(x)_i
=\begin{cases}
\overline{x_i}, & \varepsilon_i=1,\\
x_i, & \varepsilon_i=-1.
\end{cases}
```

By definition $`\zeta_\varepsilon=I+P_+\circ(C-I)`$, where $`I`$ is the identity, $`C`$ is coordinatewise complex conjugation, and $`P_+`$ is the diagonal projection onto the positive coordinates, acting by multiplication by the diagonal matrix with entry $`1`$ at $`i`$ if $`\varepsilon_i=1`$ and $`0`$ otherwise.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/HuaIntegral.lean#L38-L38)

```lean
/-- For signs ε and x in ℂ^ι, the vector whose i-th coordinate is the conjugate of xᵢ if εᵢ = 1
and xᵢ otherwise. -/
def holCoord := (1 + (posProj ε).mulVecBilin ℝ ℝ * ((starL' ℝ).1.1 - 1)).toContinuousLinearMap
```
