---
type: lemma
title: "The height is invariant under relabelling the coordinates"
status: draft
source:
  kind: note
depends_on: [grh_move_vec_at_point]
uses_definitions: [grh_cm_type_2, grh_space_2, grh_g, grh_space_reindex, grh_space_height, grh_first_minimum, grh_base_lattice, grh_arch_coords, grh_vec_at_point]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.height_reindex"
  module: "Lib.Weil.CompactLift.RallisFormula"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/CompactLift/RallisFormula.lean"
  lines: "124-127"
  statement_hash: "59ccb3d3ad4d"
  proof_hash: "d8f0b9c3ce24"
---

## Statement

Let $`E`$ be a [CM field with a chosen CM type](../definitions/grh_cm_type_2.md), let $`n`$ and $`m`$ be finite index sets, and let $`s\colon n\to\mathbb Z^\times`$ and $`t\colon m\to\mathbb Z^\times`$ be sign functions. Let $`S`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$. Let $`e\colon n\to m`$ be a bijection with $`s\circ e^{-1}=t`$, and let $`g\in G(E,s)`$, the [adelic unitary group](../definitions/grh_g.md). Write $`e_*S`$ for the space for $`(E,m,t)`$ obtained by [relabelling](../definitions/grh_space_reindex.md) both indices of the Gram matrix and of the point along $`e`$, and $`e_*g\in G(E,t)`$ for the element obtained by the same relabelling. Then
```math
\mathrm{ht}_{e_*S}(e_*g)=\mathrm{ht}_S(g),
```
where $`\mathrm{ht}`$ is the [height](../definitions/grh_space_height.md): the inverse (with $`0^{-1}=0`$) of the [first minimum capped at one](../definitions/grh_first_minimum.md) of the moved space, that is, of the infimum of $`1`$ and the Euclidean lengths of the [archimedean coordinates](../definitions/grh_arch_coords.md) of the nonzero vectors of its [base lattice](../definitions/grh_base_lattice.md).

## Proof

For a vector $`v`$ indexed by $`n`$ put $`(P_ev)_a=v_{e^{-1}(a)}`$, and relabel square matrices in the same way on both indices. Relabelling commutes with matrix products (reindex the middle summation), with inversion, and with the entrywise diagonal embedding $`\iota`$. By the definition of the [relabelled space](../definitions/grh_space_reindex.md) and of $`e_*g`$, the point of the moved space $`(e_*S)\cdot(e_*g)`$ is the relabelling of the point $`x_Sg`$ of $`S\cdot g`$. Hence, for every $`y\in E^n`$,

```math
\bigl((x_Sg)_e\bigr)^{-1}\iota(P_ey)=P_e\bigl((x_Sg)^{-1}\iota(y)\bigr).
```

By the definition of the [base lattice](../definitions/grh_base_lattice.md), $`y`$ lies in $`L_{S\cdot g}`$ if and only if $`P_ey`$ lies in $`L_{(e_*S)\cdot(e_*g)}`$, and $`P_e`$ is a bijection $`E^n\to E^m`$ fixing $`0`$, so it matches the nonzero lattice vectors of the two moved spaces. By the displayed identity the [archimedean coordinates](../definitions/grh_arch_coords.md) of $`P_ey`$ are those of $`y`$, with the coordinate at $`(w,e^{-1}(a))`$ moved to $`(w,a)`$; their Euclidean lengths agree. So the two sets whose infimum (together with $`1`$) defines the [first minimum capped at one](../definitions/grh_first_minimum.md) coincide, also when there are no nonzero lattice vectors, and the two [heights](../definitions/grh_space_height.md) are equal.

## Formalization

```lean
lemma Space.height_reindex e he g : (S.reindex e he).height (.reindex (t := t) e he g) =
  S.height g :=
```
