---
type: lemma
title: "Injectivity of each column of a standard tableau family"
status: draft
source:
  kind: note
depends_on: [grh_is_std_tableau_set_epsilon]
uses_definitions: [grh_std_tableau, grh_is_std_tableau_set, grh_tableau_poly]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "tableau_col_injective"
  module: "Lib.GLn.SchurModule.Hook"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/Hook.lean"
  lines: "18-20"
  statement_hash: "0731bff235a6"
  proof_hash: "d7bfa65751ed"
---

## Statement

Let $`\Phi`$ be a finite set, let $`n_\tau`$ be a finite set for each $`\tau\in\Phi`$, and let $`\kappa\colon\Phi\times\mathbb N\to\mathbb N`$. Write $`[r]=\{0,\ldots,r-1\}`$, with $`[0]=\varnothing`$. Let $`i`$ be a family that assigns to every $`\tau\in\Phi`$ an element of $`\mathcal T^{\mathrm{std}}(n_\tau,|n_\tau|,\kappa(\tau,\cdot))`$. Here $`\mathcal T^{\mathrm{std}}`$ is the set of [chosen standard tableaux](../definitions/grh_std_tableau.md), the fillings belonging to the finite set chosen by Hilbert's $`\varepsilon`$-operator for the condition of being a [standard tableau set](../definitions/grh_is_std_tableau_set.md). Write $`T_\tau`$ for the underlying filling of $`i(\tau)`$. Then for every $`\tau\in\Phi`$, every $`h\in[|n_\tau|]`$, and every $`j\in[\kappa(\tau,h)]`$, the column map $`T_\tau(h,j)\colon[h]\to n_\tau`$ is injective.

## Proof

Fix $`\tau\in\Phi`$, $`h\in[|n_\tau|]`$, and $`j\in[\kappa(\tau,h)]`$, and suppose for contradiction that $`T_\tau(h,j)\colon[h]\to n_\tau`$ is not injective, so there exist distinct $`a_1,a_2\in[h]`$ with $`T_\tau(h,j)(a_1)=T_\tau(h,j)(a_2)`$. Consider the [tableau polynomial](../definitions/grh_tableau_poly.md) $`\Delta_T\in\mathbb Z[Y_{u,b}\mid u\in n_\tau,\ b\in\mathbb N]`$ over $`\mathbb Z`$ (with the identity row map, as in condition 1 of a [standard tableau set](../definitions/grh_is_std_tableau_set.md)), namely

```math
\Delta_T=\prod_{0\le h'<|n_\tau|}\prod_{0\le j'<\kappa(\tau,h')}\det\bigl(Y_{T(h',j')(a),b}\bigr)_{0\le a,b< h'}.
```

For $`T=T_\tau`$, the matrix $`\bigl(Y_{T_\tau(h,j)(a),b}\bigr)_{0\le a,b< h}`$ in the $`(h,j)`$-factor has equal rows $`a_1`$ and $`a_2`$, so its determinant vanishes over $`\mathbb Z`$ and hence $`\Delta_{T_\tau}=0`$. On the other hand, since $`n_\tau`$ is finite, [the chosen standard tableaux form a standard tableau set](grh_is_std_tableau_set_epsilon.md) implies that the $`\varepsilon`$-chosen finite set $`S_*=\mathcal T^{\mathrm{std}}(n_\tau,|n_\tau|,\kappa(\tau,\cdot))`$ is a [standard tableau set](../definitions/grh_is_std_tableau_set.md) for $`(n_\tau,|n_\tau|,\kappa(\tau,\cdot))`$. Applying condition 1 of that definition over the commutative ring $`\mathbb Z`$, the family $`(\Delta_T)_{T\in S_*}`$ is linearly independent over $`\mathbb Z`$. Since $`T_\tau\in S_*`$, taking coefficient $`1`$ on $`T_\tau`$ and $`0`$ on all other elements of $`S_*`$ yields a nontrivial $`\mathbb Z`$-linear relation $`1\cdot\Delta_{T_\tau}=0`$, a contradiction.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/Hook.lean#L18-L20)

```lean
lemma tableau_col_injective τ h j : ((i τ).1 h j).Injective := fun _ _ _ ↦
  by_contra ((@linearIndependent_nablaBasis _ ℤ).ne_zero i <| by simpa [nablaBasis,
  prod_eq_zero_iff] using ⟨τ, h, j, det_zero_of_row_eq · (by aesop)⟩)
```
