---
type: definition
title: "Linear combination of the indexed products of minors"
status: draft
depends_on: [grh_nabla_basis, grh_is_std_tableau_set, grh_minor_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "PolyRep.nablaCombination"
  module: "Lib.General.Algebra.ZerosCostDegree"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/ZerosCostDegree.lean"
  lines: "149-149"
  statement_hash: "598cf1b50872"
  proof_hash: "a9b214fbdf82"
uses_definitions: []
---

## Statement

Let $`R`$ be a commutative ring, let $`\Phi`$ be a finite set, and let $`n_\tau`$ be a finite set for each $`\tau\in\Phi`$. Fix $`\kappa\colon\Phi\to\mathbb N\to\mathbb N`$. Write $`r_\tau=|n_\tau|`$ and $`A=\bigsqcup_{\tau\in\Phi}n_\tau`$, with elements of $`A`$ written as pairs $`(\tau,a)`$. Let $`P=R[y_{a,c}\mid a\in A,\ c\in\mathbb N]`$ be the multivariate polynomial ring in those variables.

A tableau at $`\tau`$ is a family of maps $`T_{h,j}\colon\{0,\ldots,h-1\}\to n_\tau`$ for natural numbers $`h< r_\tau`$ and $`j<\kappa(\tau,h)`$. Let $`S_\tau`$ be the finite set of tableaux at $`\tau`$ fixed by a choice for the property of being a [standard tableau set](grh_is_std_tableau_set.md) for $`(n_\tau,r_\tau,\kappa(\tau,\cdot))`$: it is a standard tableau set if one exists, and an arbitrary finite set of tableaux otherwise. Put $`I=\prod_{\tau\in\Phi}S_\tau`$. Thus $`i\in I`$ gives at each place a tableau $`T_\tau`$ that belongs to $`S_\tau`$.

We write $`\mathbf b^{R,n,\kappa}`$ for the $`R`$-linear map $`R^I\to P`$, with pointwise module operations on the space $`R^I`$ of all functions $`I\to R`$, defined by

```math
\xi\longmapsto\sum_{i\in I}\xi(i)\left(\prod_{\tau\in\Phi}\prod_{0\le h< r_\tau}\prod_{0\le j<\kappa(\tau,h)}\Delta_{(\tau,(T_\tau)_{h,j}),< h}\right).
```

Here $`T_\tau`$ is the tableau underlying $`i_\tau`$, and $`\Delta_{(\tau,(T_\tau)_{h,j}),< h}`$ is the [minor](grh_minor_2.md) of the generic matrix over $`R`$ with rows indexed by $`A`$ on the ordered row tuple $`a\mapsto(\tau,(T_\tau)_{h,j}(a))`$ from $`\{0,\ldots,h-1\}`$ to $`A`$ and the first $`h`$ columns. The product in parentheses is the [blockwise product of tableau minors](grh_nabla_basis.md) $`b_i^{R,n,\kappa}`$, so $`\mathbf b^{R,n,\kappa}(\xi)=\sum_{i\in I}\xi(i)\,b_i^{R,n,\kappa}`$. Each coefficient $`\xi(i)`$ acts by scalar multiplication in $`P`$. Empty sums are $`0`$ and empty products are $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/ZerosCostDegree.lean#L149-L149)

```lean
/-- The R-linear map sending a coordinate vector ξ to the polynomial Σ_i ξ_i b_i, where the b_i
are the basis products of minors `nablaBasis`. -/
abbrev PolyRep.nablaCombination := Fintype.linearCombination R (nablaBasis R n κ)
```
