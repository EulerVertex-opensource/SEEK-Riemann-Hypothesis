---
type: definition
title: "Lowering operator on complex multivariate polynomials"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "lowerOp"
  module: "Lib.General.LinearAlgebra.HuaIntegral"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/HuaIntegral.lean"
  lines: "49-49"
  statement_hash: "a5e59349adb4"
  proof_hash: "ee621b7268c7"
---

## Statement

Let $`\iota`$ be any index set, let $`\varepsilon\colon \iota\to\mathbb Z^\times`$ assign an integer unit to each index, and let $`a\in\iota`$. Write $`\mathbb C[X_i\mid i\in\iota]`$ for the ring of complex multivariate polynomials in these variables. We write $`L_a`$ for the lowering operator, the $`\mathbb C`$-linear endomorphism of this polynomial ring (depending on $`\varepsilon`$) defined on every polynomial $`P`$ by

```math
L_a(P)=
\begin{cases}
\dfrac{\partial P}{\partial X_a}, & \varepsilon(a)=1,\\
X_aP, & \varepsilon(a)\ne 1.
\end{cases}
```

The derivative is the formal polynomial partial derivative. Since the integer units are $`1`$ and $`-1`$, the second branch is the case $`\varepsilon(a)=-1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/HuaIntegral.lean#L49-L49)

```lean
/-- For signs ε and index a, the linear operator on complex polynomials: ∂/∂X_a if ε_a = 1,
otherwise multiplication by X_a. -/
def lowerOp := ite (ε a = 1) (pderiv a).1 (.mulLeft ℂ (X a))
```
