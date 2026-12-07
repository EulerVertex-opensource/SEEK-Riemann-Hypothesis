---
type: definition
title: "Product of edge characters evaluated at determinant ratios"
status: draft
depends_on: [grh_data_node, grh_edge_char, grh_m_fold_twist, grh_grid_modulus, grh_grid_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.edgeCharProd"
  module: "New.Exchange.GridMove"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridMove.lean"
  lines: "48-49"
  statement_hash: "9e4fc7e1c697"
  proof_hash: "d596e37add15"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record, $`D'\in\mathrm{Data}(P)`$, and $`\vartheta'\in\mathrm{Twist}^{(m)}(D')`$ an $`m`$-fold [twist](grh_m_fold_twist.md) of $`D'`$. Let $`E`$ be the CM field of $`D'`$, let $`\mathfrak m_{\vartheta'}`$ be the [grid modulus](grh_grid_modulus.md) of $`\vartheta'`$, and write $`R=\mathcal O_E/\mathfrak m_{\vartheta'}`$. The node set is $`\mathcal N=\{\mathrm{false},\mathrm{true}\}\times\mathbb N\times\mathbb N`$. For $`p=(z,i,j)\in\mathcal N`$, let $`I_p=I_z(i,j)`$ be its finite [basis index set](grh_grid_index.md). Take a family $`g`$ with $`g(p)\in\mathrm{GL}_{I_p}(R)`$ for every $`p\in\mathcal N`$, and let $`W\subseteq\mathcal N\times\mathcal N`$ be any finite set of ordered node pairs.

For $`e=(p,q)`$ with $`p=(z,i,j)`$ and $`q=(z',i',j')`$, set $`a_e=j`$ if $`i=i'`$ and $`a_e=i`$ otherwise. Use the twisted local character exactly when the condition $`(z=\mathrm{true})\Longleftrightarrow(i\ne i')`$ holds. At each finite place $`v`$ dividing $`\mathfrak m_{\vartheta'}`$, the local character is then $`(\omega_v\vartheta'_v)^{a_e+1}`$, and in the other case it is $`\omega_v^{a_e+1}`$, where $`\omega_v`$ is the base residue-field character and $`\vartheta'_v`$ is the local tame character of the twist. The [edge character](grh_edge_char.md) $`\chi_e`$ evaluates a residue class by multiplying these local character values on its reductions at all such $`v`$. Write $`\chi_e^\times:R^\times\to\mathbb C^\times`$ for the induced homomorphism on units.

We write $`\chi_W(g)`$ for the complex number

```math
\chi_W(g)=\prod_{e=(p,q)\in W}\chi_e^\times\!\left(\det(g(q))\,\det(g(p))^{-1}\right).
```

Each determinant is a unit in $`R`$, so the quotient is taken in $`R^\times`$. The character values are viewed as complex numbers, and the empty product is $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridMove.lean#L48-L49)

```lean
/-- The product over the edges e in w of the character `Data.edgeChar` of e at det g(target)/det
g(source). -/
def edgeCharProd (w : Finset (Node × Node)) : ℂ := ∏ e ∈ w,
  (edgeChar ϑ' e).toUnitHom ((g e.2).det / (g e.1).det)
```
