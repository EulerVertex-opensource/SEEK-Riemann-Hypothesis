---
type: definition
title: "Evaluation of Weyl basis minor products"
status: draft
depends_on: [grh_nabla_basis, grh_weyl_index_fam, grh_std_tableau, grh_is_std_tableau_set, grh_minor_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "weylEval"
  module: "Lib.General.Algebra.ZerosCostDegree"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/ZerosCostDegree.lean"
  lines: "203-203"
  statement_hash: "c75a85d4574f"
  proof_hash: "e9ec8111c159"
uses_definitions: []
---

## Statement

Let $`R`$ be a commutative ring, let $`\Phi`$ be a finite set, and let $`n_\tau`$ be a finite row set for each $`\tau\in\Phi`$. Fix $`\kappa:\Phi\to\mathbb N\to\mathbb N`$, and write $`A=\bigsqcup_{\tau\in\Phi}n_\tau`$ for the row set of pairs $`(\tau,a)`$ with $`a\in n_\tau`$. Given an array $`y:A\times\mathbb N\to R`$, the definition returns an $`R`$-valued function on the set $`I_{n,\kappa}`$ of [families of chosen standard tableaux](grh_weyl_index_fam.md).

An index $`i\in I_{n,\kappa}`$ gives, for each $`\tau`$, an element of the set $`\mathcal T^{\mathrm{std}}(n_\tau,|n_\tau|,\kappa_\tau)`$ of [chosen standard tableaux](grh_std_tableau.md), where $`\kappa_\tau=\kappa(\tau,\cdot)`$. That element is a filling $`T_\tau`$ that belongs to the finite set chosen by Hilbert's $`\varepsilon`$-operator for the condition of being a [standard tableau set](grh_is_std_tableau_set.md) with these parameters. A filling assigns an entry $`T_\tau(h,j,a)\in n_\tau`$ for each $`h\in\mathrm{Fin}(|n_\tau|)`$, $`j\in\mathrm{Fin}(\kappa(\tau,h))`$, and $`a\in\mathrm{Fin}(h)`$. Here $`\mathrm{Fin}(r)=\{0,\ldots,r-1\}`$, with $`\mathrm{Fin}(0)=\varnothing`$. The set of fillings itself imposes no ordering on their entries.

Let $`\mathrm{ev}_y:R[X_{u,c}\mid (u,c)\in A\times\mathbb N]\to R`$ be polynomial evaluation, sending $`X_{u,c}`$ to $`y(u,c)`$ and fixing the coefficients. We write $`b^{n,\kappa}(y)`$ for the resulting vector in $`R^{I_{n,\kappa}}`$. Its coordinate at $`i`$ is

```math
b^{n,\kappa}(y)_i
=\mathrm{ev}_y\!\left(b_i^{R,n,\kappa}\right)
=\mathrm{ev}_y\!\left(
\prod_{\tau\in\Phi}
\prod_{h\in\mathrm{Fin}(|n_\tau|)}
\prod_{j\in\mathrm{Fin}(\kappa(\tau,h))}
\det\bigl(X_{(\tau,T_\tau(h,j,a)),c}\bigr)_{a,c\in\mathrm{Fin}(h)}
\right),
```

where $`b_i^{R,n,\kappa}`$ is the [blockwise product of tableau minors](grh_nabla_basis.md). Each factor is the [polynomial](grh_minor_2.md) $`h\times h`$ minor for the indicated row map $`a\mapsto(\tau,T_\tau(h,j,a))`$ from $`\mathrm{Fin}(h)`$ to $`A`$ and the first $`h`$ columns. Empty products equal $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/ZerosCostDegree.lean#L203-L203)

```lean
/-- For an array y over R, the vector whose i-th entry is the value b_i(y) of the basis minor
product at y. -/
def weylEval := (nablaBasis R n κ i).eval y
```
