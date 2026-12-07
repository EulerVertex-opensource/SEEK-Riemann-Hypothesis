---
type: definition
title: "Heisenberg differential operator on complex polynomials"
status: draft
depends_on: [grh_raise_op, grh_lower_op]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "heisDeriv"
  module: "Lib.General.LinearAlgebra.HuaIntegral"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/HuaIntegral.lean"
  lines: "61-61"
  statement_hash: "8992e40f4d5a"
  proof_hash: "df5cfbdb42a0"
---

## Statement

Let $`\iota`$ be a finite index set, let $`\varepsilon:\iota\to\mathbb Z^\times`$ be a family of signs, and let $`x:\iota\to\mathbb C`$. Write $`P=\mathbb C[X_i\mid i\in\iota]`$. For each $`i\in\iota`$, let $`M_i:P\to P`$ be multiplication by $`X_i`$ and let $`D_i:P\to P`$ be formal partial differentiation with respect to $`X_i`$. The [raising operators](grh_raise_op.md) $`R_i`$ and the [lowering operators](grh_lower_op.md) $`L_i`$ are

```math
(R_i,L_i)=\begin{cases}
(M_i,D_i), & \varepsilon_i=1,\\
(-D_i,M_i), & \varepsilon_i=-1.
\end{cases}
```

We write $`d\varrho_\varepsilon(x):P\to P`$ for the complex-linear map given, for every $`p\in P`$, by

```math
d\varrho_\varepsilon(x)(p)
=\sum_{i\in\iota}\bigl(x_i R_i(p)-\overline{x_i\varepsilon_i}\,L_i(p)\bigr).
```

In the coefficient $`\overline{x_i\varepsilon_i}`$, the integer unit $`\varepsilon_i`$ is viewed as a complex number and the bar denotes complex conjugation. The empty sum gives the zero operator.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/HuaIntegral.lean#L61-L61)

```lean
/-- With ζ = `holCoord` ε, for x in ℂ^ι the operator Σᵢ (conj(ζᵢ(x))·Xᵢ − ζᵢ(x)·∂/∂Xᵢ) on complex
polynomials. -/
def heisDeriv := ∑ i, (x i • raiseOp ε i - star (x i * ε i) • lowerOp ε i)
```
