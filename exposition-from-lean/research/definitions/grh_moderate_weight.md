---
type: definition
title: "Moderate weights between adelic unitary groups"
status: draft
depends_on: [grh_space_is_moderate, grh_space_height, grh_space_2, grh_to_adele_2, grh_space_move, grh_first_minimum, grh_base_lattice, grh_arch_coords]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.ModerateWeight"
  module: "Lib.Weil.DualPair.Lift"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/Lift.lean"
  lines: "27-29"
  statement_hash: "177fe5dfb311"
  proof_hash: "8f31e3a235ad"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`n`$ and $`n'`$ be finite index sets, let $`s:n\to\mathbb Z^\times`$ and $`t:n'\to\mathbb Z^\times`$ be sign functions, and let $`S`$ and $`T`$ be [Hermitian spaces with a chosen adelic point](grh_space_2.md) for $`(E,n,s)`$ and $`(E,n',t)`$. For $`S`$, this means a matrix $`J_S`$ over $`E`$ and a point $`x_S\in\mathrm{GL}_n(\mathbb A_E)`$ such that $`x_S^*\iota(J_S)x_S`$ equals $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places. Here the [diagonal embedding](grh_to_adele_2.md) $`\iota:E\to\mathbb A_E`$ is applied entrywise. The data for $`T`$ satisfy the corresponding condition with $`n'`$ and $`t`$.

Write $`G(E,s)`$ for the product of one copy of $`U(\mathrm{diag}(s))`$ at each infinite place and the finite adelic unitary group $`\{g_f\in\mathrm{GL}_n(\mathbb A_{E,f}):g_f^*g_f=I\}`$. Define $`G(E,t)`$ in the same way using $`n'`$ and $`t`$. For either space $`V`$ and an element $`g`$ of its corresponding group, write $`V\cdot g`$ for the [moved space](grh_space_move.md) with the same matrix and adelic point $`x_Vg`$. Its [height](grh_space_height.md) is

```math
\mathrm{ht}_V(g)=\lambda_{V\cdot g}^{-1},
\qquad
\lambda_W=\inf\Bigl(\{1\}\cup\{\|(x_W^{-1}y)_\infty\|:y\in L_W,\ y\ne 0\}\Bigr),
```

where $`\lambda_W`$ is the [first minimum capped at one](grh_first_minimum.md), $`L_W`$ is the [base lattice](grh_base_lattice.md) of $`W`$, and $`y\mapsto(x_W^{-1}y)_\infty`$ is its [archimedean coordinate map](grh_arch_coords.md). The real reciprocal is taken with $`0^{-1}=0`$.

A moderate weight $`w`$ from $`S`$ to $`T`$ consists of the following data, subject to the following requirements.

- A continuous function $`M_w:G(E,s)\to\mathbb C`$, the weight function.
- A continuous map $`j_w:G(E,s)\to G(E,t)`$, the group map.
- It is required that $`M_w`$ has [moderate growth](grh_space_is_moderate.md) relative to $`S`$:

  $`\displaystyle \exists A\in\mathbb R\;\exists B\in\mathbb N\;\forall g\in G(E,s),\quad |M_w(g)|\le A\,\mathrm{ht}_S(g)^B.`$

- It is required that the height is controlled along the group map:

  $`\displaystyle \exists C\in\mathbb R\;\forall g\in G(E,s),\quad \mathrm{ht}_T(j_w(g))\le \mathrm{ht}_S(g)\,C.`$


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/Lift.lean#L27-L29)

```lean
/-- A continuous function M of moderate growth on the adelic group of S, and a continuous map j
to that of T with ht(j g) ≤ C·ht(g) for some C. -/
structure Space.ModerateWeight where
  (weightFn : C(G E s, ℂ)) (groupMap : C(G E s, G E t)) isModerate : S.IsModerate weightFn
  height_le : ∃ C, ∀ g, T.height (groupMap g) ≤ S.height g * C
```
