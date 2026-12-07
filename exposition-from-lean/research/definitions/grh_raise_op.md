---
type: definition
title: "Raising operator on complex polynomials"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "raiseOp"
  module: "Lib.General.LinearAlgebra.HuaIntegral"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/HuaIntegral.lean"
  lines: "45-45"
  statement_hash: "300a0f33470e"
  proof_hash: "553d0b3542c8"
---

## Statement

Let $`\iota`$ be an arbitrary index set, with no finiteness hypothesis, and let $`\varepsilon\colon\iota\to\mathbb Z^\times`$ be a sign function, so each $`\varepsilon_i`$ is $`1`$ or $`-1`$. Let $`a\in\iota`$. Write $`\mathbb C[X_i]_{i\in\iota}`$ for the ring of complex polynomials in the variables $`X_i`$, $`i\in\iota`$. We write $`R_a`$ for the raising operator, the $`\mathbb C`$-linear endomorphism of $`\mathbb C[X_i]_{i\in\iota}`$ (depending on $`\varepsilon`$) defined as left multiplication by $`X_a`$ if $`\varepsilon_a=1`$, and as $`-\partial/\partial X_a`$ otherwise. Explicitly: if $`\varepsilon_a=1`$, then $`R_a(f)=X_a f`$. Otherwise, so $`\varepsilon_a=-1`$, $`R_a(f)=-\partial f/\partial X_a`$. Here $`\varepsilon`$ is the sign assignment and $`a`$ is the index selecting the variable. In the second case, $`\partial/\partial X_a`$ is the formal partial derivative, viewed as a $`\mathbb C`$-linear map, and the minus sign negates that linear map. The condition $`\varepsilon_a=1`$ is an equality in $`\mathbb Z^\times`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/HuaIntegral.lean#L45-L45)

```lean
/-- For signs ε and index a, the linear operator on complex polynomials: multiplication by X_a
if ε_a = 1, otherwise −∂/∂X_a. -/
def raiseOp := ite (ε a = 1) (.mulLeft ℂ (X a)) (-(pderiv a).1)
```
