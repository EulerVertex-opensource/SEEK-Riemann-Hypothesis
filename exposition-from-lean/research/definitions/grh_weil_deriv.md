---
type: definition
title: "The Weil derivative as a complex-linear map on matrices"
status: draft
depends_on: [grh_gl_op, grh_raise_op, grh_lower_op]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weilDeriv"
  module: "Lib.General.LinearAlgebra.HuaIntegral"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/HuaIntegral.lean"
  lines: "57-57"
  statement_hash: "ea7ec6b771e0"
  proof_hash: "e75ec62c8af8"
uses_definitions: []
---

## Statement

Let $`\iota`$ be a finite index set, let $`\varepsilon:\iota\to\mathbb Z^\times=\{1,-1\}`$ be a choice of signs, and let $`P=\mathbb C[X_i\mid i\in\iota]`$. Write $`M_a`$ for multiplication by $`X_a`$ on $`P`$ and $`\partial_a`$ for formal partial differentiation with respect to $`X_a`$. For each $`a\in\iota`$, the [raising operator](grh_raise_op.md) $`R_a`$ and the [lowering operator](grh_lower_op.md) $`L_a`$ are the complex-linear operators

```math
R_a=\begin{cases}M_a&\text{if }\varepsilon(a)=1,\\-\partial_a&\text{if }\varepsilon(a)=-1,\end{cases}
\qquad
L_a=\begin{cases}\partial_a&\text{if }\varepsilon(a)=1,\\M_a&\text{if }\varepsilon(a)=-1.\end{cases}
```

We write $`d\omega_\varepsilon`$ for the Weil derivative, the complex-linear map from the space of $`\iota\times\iota`$ complex matrices to $`\mathrm{End}_{\mathbb C}(P)`$ given by

```math
d\omega_\varepsilon(u)=\sum_{a\in\iota}\sum_{b\in\iota}u_{ab}\,R_aL_b,
```

where $`R_aL_b=R_a\circ L_b`$ is the [composite of the raising and lowering operators](grh_gl_op.md). Here $`u_{ab}`$ is the entry in row $`a`$ and column $`b`$. The operator in each summand applies $`L_b`$ first and then $`R_a`$, and the scalar $`u_{ab}`$ multiplies the resulting polynomial. Both sums range over all indices, with the empty sum giving the zero endomorphism.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/HuaIntegral.lean#L57-L57)

```lean
/-- For signs ε, the complex-linear map from ι×ι matrices to operators on polynomials, u ↦
Σ_{a,b} u_{ab} A_a B_b. -/
def weilDeriv := ∑ a, ∑ b, (entryLinearMap ℂ ℂ a b).smulRight (glOp ε a b)
```
