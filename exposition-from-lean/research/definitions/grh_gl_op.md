---
type: definition
title: "Composition of sign-dependent raising and lowering operators on polynomials"
status: draft
depends_on: [grh_raise_op, grh_lower_op]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "glOp"
  module: "Lib.General.LinearAlgebra.HuaIntegral"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/HuaIntegral.lean"
  lines: "53-53"
  statement_hash: "79b56d748d48"
  proof_hash: "2b810d0f3473"
---

## Statement

Let $`\iota`$ be any index set, let $`\varepsilon:\iota\to\mathbb Z^\times`$ assign an integer unit (either $`+1`$ or $`-1`$) to each index, and let $`a,b\in\iota`$. Write $`P=\mathbb C[X_i\mid i\in\iota]`$ for the ring of multivariate polynomials, and let $`\partial_i`$ denote formal partial differentiation with respect to $`X_i`$. Let $`R_a,L_b:P\to P`$ be the $`\mathbb C`$-linear [raising operator](grh_raise_op.md) and [lowering operator](grh_lower_op.md), given by

```math
R_a(f)=\begin{cases}X_af,&\varepsilon(a)=1,\\-\partial_a f,&\varepsilon(a)=-1,\end{cases}
\qquad
L_b(f)=\begin{cases}\partial_b f,&\varepsilon(b)=1,\\X_bf,&\varepsilon(b)=-1.\end{cases}
```

We write $`R_aL_b:P\to P`$ for the $`\mathbb C`$-linear map defined, for every $`f\in P`$, by

```math
(R_aL_b)(f)=R_a(L_b(f)).
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/HuaIntegral.lean#L53-L53)

```lean
/-- For indices a, b, the composite A_a∘B_b on polynomials, with A_a = X_a or −∂_a and B_b = ∂_b
or X_b according as the sign is positive or negative. -/
def glOp := raiseOp ε a * lowerOp ε b
```
